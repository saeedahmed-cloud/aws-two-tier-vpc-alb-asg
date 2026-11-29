# Architecture

## Address plan

The VPC uses `10.0.0.0/16`, split into four `/24` subnets so that each Availability Zone gets one public and one private subnet.

| Subnet | CIDR | Availability Zone | Purpose |
| --- | --- | --- | --- |
| `project public 1` | `10.0.10.0/24` | us-east-1a | Internet gateway path, NAT gateway A |
| `project public 2` | `10.0.20.0/24` | us-east-1b | Internet gateway path, NAT gateway B |
| `project private 1` | `10.0.100.0/24` | us-east-1a | Web servers |
| `project private 2` | `10.0.200.0/24` | us-east-1b | Web servers |

The private ranges are kept well apart from the public ranges so that a route mistake is obvious when reading the route tables.

## Routing

| Route table | Associated with | Routes |
| --- | --- | --- |
| `default-projectVPC` (main) | Both public subnets, implicitly | `10.0.0.0/16` local, `0.0.0.0/0` to `project-IGW` |
| `project-private-1` | `project private 1` | `10.0.0.0/16` local, `0.0.0.0/0` to `project-NAT-gwy1` |
| `project-private-2` | `project private 2` | `10.0.0.0/16` local, `0.0.0.0/0` to `project-NAT-gwy2` |

Two things make this design work:

1. Each private route table points at the NAT gateway in its **own** Availability Zone. The NAT gateway itself lives in the public subnet of that zone, so the path out is: private subnet to NAT gateway in the same zone to internet gateway.
2. The public subnets have no explicit route table of their own; they fall through to the VPC's main route table, which already carries the default route to the internet gateway. This is correct but implicit, and naming a dedicated public route table is the improvement I would make first.

## NAT gateways

Each NAT gateway is created in a public subnet and given an Elastic IP, which is the address the internet sees for outbound traffic from that zone.

| NAT gateway | Subnet | Availability Zone |
| --- | --- | --- |
| `project-NAT-gwy1` | `project public 1` | us-east-1a |
| `project-NAT-gwy2` | `project public 2` | us-east-1b |

A single NAT gateway shared by both zones would be cheaper, but it would also make one zone a dependency of the other and add cross-zone data charges. One per zone is the standard highly available pattern, at roughly double the hourly cost.

## Security groups

| Security group | Inbound | Outbound |
| --- | --- | --- |
| `project-ALBSG` | TCP 80 from `0.0.0.0/0` | TCP 80 to `project-webSG` |
| `project-webSG` | TCP 80 from `project-ALBSG` | All traffic |

The web tier is reachable only from the load balancer, and only because the load balancer's security group is referenced by group ID. Adding another instance behind the same load balancer needs no CIDR change. There is no SSH rule: the web servers have no public addresses and no bastion, so there is currently no shell access path, which is deliberate for this build and would be replaced by Session Manager in a real environment.

## Load balancing

- `project-ALB`: application load balancer, internet-facing, listener on HTTP:80, attached to both public subnets so it has a node in each zone.
- `project-webTG`: HTTP:80 target group, health check `GET /` expecting HTTP 200 every 5 seconds, 2 consecutive successes required.
- The listener forwards to the target group; the four web servers are registered by the Auto Scaling group.

## Compute

- Launch template `project-template`: Amazon Linux 2023 AMI, `project-webSG`, no public IP, and user data that installs `httpd`, enables it, and writes the instance ID into `/var/www/html/index.html`.
- Auto Scaling group `project-ASG`: min 2, max 6, desired 4, the two private subnets only, ELB health check with a 300 second grace period, mixed instance types centred on `t3a.micro`.
- No scaling policy is attached, so the group holds at its desired capacity of 4; the maximum of 6 is only reachable by changing the desired capacity by hand.

## Naming and tagging

The 21 networking and compute resources in the project carry the same three tags:

| Tag key | Value |
| --- | --- |
| `Project` | `aws-two-tier-vpc-alb-asg` |
| `Environment` | `lab` |
| `Repo` | the URL of this repository |

The Auto Scaling group applies the same tags to the instances it launches, so a replacement instance arrives already labelled. The four EBS volumes and the two Elastic IPs are not tagged. The four running instances also carry `Name` tags `project-web-1` to `project-web-4`, which is how the console and this document refer to them.

DNS hostnames are enabled on the VPC. They were off during the build and are now on, which matches how a VPC created in the console behaves by default. It changes nothing in the request path here, because the web servers have no public addresses and nothing resolves their names.

## Request path

```
client -> internet -> project-IGW -> project-ALB (public subnet, either zone)
       -> project-webTG (healthy target) -> web server (private subnet)
       -> response back through the load balancer
```

## Outbound path

```
web server (private subnet) -> project-private-N route table
       -> project-NAT-gwyN in the same zone (public subnet)
       -> project-IGW -> internet
```

## Failure behaviour

- **One web server fails a health check:** the target group takes it out of rotation, and the Auto Scaling group replaces it.
- **One Availability Zone is lost:** the load balancer keeps its node in the surviving zone and the Auto Scaling group keeps its instances there, so requests continue to be served. Outbound traffic from the surviving zone uses its own NAT gateway.
