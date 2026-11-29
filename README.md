# Highly Available Two-Tier VPC on AWS

A custom AWS network built from scratch: one VPC across two Availability Zones, public and private subnets, a NAT gateway in each zone, and a web tier of EC2 instances that live only in the private subnets behind an internet-facing Application Load Balancer and an Auto Scaling group.

Everything here was built in the AWS console and verified against the live account: the load balancer serves traffic, all targets report healthy, and each response comes from a different web server.

![Architecture](diagram.svg)

## What is in the environment

| Component | What was built |
| --- | --- |
| Region | us-east-1 |
| VPC | `project-VPC`, CIDR `10.0.0.0/16` |
| Availability Zones | us-east-1a and us-east-1b |
| Public subnets | `project public 1` `10.0.10.0/24` (1a), `project public 2` `10.0.20.0/24` (1b) |
| Private subnets | `project private 1` `10.0.100.0/24` (1a), `project private 2` `10.0.200.0/24` (1b) |
| Internet gateway | `project-IGW`, attached to the VPC |
| NAT gateways | `project-NAT-gwy1` in public subnet 1, `project-NAT-gwy2` in public subnet 2, each with its own Elastic IP |
| Route tables | main route table `default-projectVPC` (used by both public subnets), `project-private-1`, `project-private-2` |
| Security groups | `project-ALBSG` (HTTP 80 from the internet), `project-webSG` (HTTP 80 only from `project-ALBSG`) |
| Load balancer | `project-ALB`, application, internet-facing, HTTP:80, both Availability Zones |
| Target group | `project-webTG`, HTTP:80, health check `GET /` expecting 200 |
| Launch template | `project-template`, Amazon Linux 2023, `project-webSG`, user data that installs and starts httpd |
| Auto Scaling group | `project-ASG`, min 2, max 6, desired 4, spread over both private subnets, ELB health checks |
| Web servers | 4 × t3a.micro, no public IP addresses |
| Instance names | `project-web-1` to `project-web-4`, two per Availability Zone |
| Tags | `Project`, `Environment` and `Repo` on all 21 networking and compute resources, propagated to instances by the Auto Scaling group; the four EBS volumes and the two Elastic IPs are not tagged |
| DNS hostnames | enabled on the VPC |

## How a request flows

1. A client resolves the load balancer's public DNS name and connects on port 80.
2. The load balancer accepts the request in a public subnet of the Availability Zone it chose, then forwards it to a healthy target in the target group.
3. The web server in the private subnet answers. Its security group accepts port 80 only from the load balancer's security group, so nothing else on the internet can reach it.
4. The response goes back through the load balancer to the client. Because the Auto Scaling group places instances in both zones and the load balancer is attached to both, losing one Availability Zone still leaves healthy targets in the other.

Outbound traffic from the web servers takes the other path: the private route table sends `0.0.0.0/0` to the NAT gateway in the same Availability Zone, and that NAT gateway uses its Elastic IP to reach the internet through the internet gateway.

## Build phases

**Phase 1 - the network and two web servers by hand.**
The VPC, four subnets, internet gateway, two NAT gateways with their Elastic IPs, the three route tables and the two security groups were created in the console. Two EC2 instances were launched manually into the private subnets to prove that the routing and the security groups worked.

**Phase 2 - load balancing and elasticity.**
A launch template captured the server configuration (AMI, security group, user data); the instance type is not in the template but comes from the Auto Scaling group's mixed instances policy. A target group, the internet-facing load balancer and the Auto Scaling group replaced the hand-built servers: the group launched four instances across both private subnets, the original two manual instances were terminated, and traffic now arrives only through the load balancer.

## Verification

- Target group: 4 of 4 targets healthy, health checks passing on port 80.
- Auto Scaling group: "At desired capacity", 4 of 4 instances healthy.
- Request to the load balancer DNS name returns HTTP 200 with the page written by the user data, and repeated requests return different instance IDs from both Availability Zones.

Screenshots of each step are in [`screenshots/`](screenshots) and are reproduced below.

### The four web servers

![EC2 instances list showing project-web-1 to project-web-4 running across two Availability Zones](screenshots/01-instances.png)

*Four running `t3a.micro` instances, two per Availability Zone, all passing their status checks. They live in the private subnets, so none of them has a public address.*

### The subnets

![Subnets of project-VPC: two public and two private across us-east-1a and us-east-1b](screenshots/02-subnets.png)

*The four `/24` subnets of `project-VPC`: two public for the load balancer and the NAT gateways, two private for the web servers.*

### Route tables

![The three route tables of the VPC, with the routes of project-private-1](screenshots/03-route-tables.png)

*The VPC has three route tables: the main table and one private table per zone. `project-private-1` sends `0.0.0.0/0` to the NAT gateway in its own zone (`nat-02471be13735aeb46`) and keeps the local route for `10.0.0.0/16`.*

### NAT gateways

![Two NAT gateways in project-VPC, each with its own Elastic IP](screenshots/04-nat-gateways.png)

*Two NAT gateways, both `Available`, each with its own Elastic IP. One per zone, so outbound traffic never crosses zones and one zone failing leaves the other zone's egress intact.*

### Security group rules

![project-ALBSG inbound rule: TCP 80 from 0.0.0.0/0](screenshots/08-sg-rules-alb.png)

*`project-ALBSG` accepts TCP 80 from anywhere. This is the only rule in the project that admits internet traffic.*

![project-webSG inbound rule: TCP 80 from project-ALBSG](screenshots/09-sg-rules-web.png)

*`project-webSG` accepts TCP 80 from `project-ALBSG` by group reference, not by CIDR, and has no SSH rule.*

### Load balancer

![project-ALB internet-facing application load balancer with nodes in both Availability Zones](screenshots/05-load-balancer.png)

*`project-ALB`: internet-facing, listener on HTTP:80, with a node in each public subnet.*

### Auto Scaling group

![project-ASG at desired capacity with all instances healthy](screenshots/06-auto-scaling.png)

*`project-ASG` holding at its desired capacity of 4, with min 2 and max 6, instances healthy, and a node in each of two Availability Zones.*

![Auto Scaling group network settings: both private subnets, one per Availability Zone, and the mixed instance types](screenshots/06b-asg-network.png)

*The group launches into both private subnets, one per zone, with a balanced best-effort distribution. The instance type is not fixed in the launch template: the group's mixed instances policy allows `t3` and `t3a` from `micro` to `large`.*

![Auto Scaling group health checks: type EC2, ELB, with a 300 second grace period](screenshots/06c-asg-health.png)

*Health checks use both EC2 and ELB, with a 300-second grace period, so a new instance is only marked unhealthy after the load balancer has had time to see it.*

### A response through the load balancer

![The live page served by the web tier, showing the ID of the instance that answered](screenshots/07-live-page.png)

*The live page, served through the load balancer: the user data wrote the answering server's instance ID into `index.html`.*

## Design notes

- **One NAT gateway per Availability Zone.** Each private route table points at the NAT gateway in its own zone, so traffic never crosses zones on its way out and one zone failing does not break the other zone's egress. The trade-off is cost: NAT gateways bill per hour whether or not traffic passes through them.
- **The web tier has no public addresses.** Instances sit in private subnets with no public IP and no route to the internet gateway. The only way in is through the load balancer.
- **Security groups are chained, not opened.** `project-webSG` accepts port 80 from `project-ALBSG` only, by group reference rather than by CIDR. There is no SSH rule on the web tier at all.
- **The Auto Scaling group spans both private subnets.** Combined with ELB health checks, an instance that stops answering is replaced automatically.
- **Server configuration lives in the launch template.** User data installs httpd, starts it, and writes the instance ID into `index.html`, which makes it easy to see which server answered a request.
- **The public subnets use the VPC's main route table.** It carries the `0.0.0.0/0` route to the internet gateway. A separate, explicitly named public route table would make the intent easier to read, and is the first thing I would change.

## Cost

The pieces that bill by the hour, at us-east-1 on-demand prices:

| Resource | Approximate monthly cost |
| --- | --- |
| 2 NAT gateways | about $66 |
| Application Load Balancer | about $16 plus usage |
| 4 × t3a.micro instances | about $27 |
| Public IPv4 addresses (2 NAT Elastic IPs, 2 load balancer addresses) | about $15 |
| EBS volumes, 4 × 8 GB gp3 | about $3 |
| **Total, before usage charges** | **about $126** |

Stopping the instances does not stop the NAT gateways, the load balancer or their addresses, so the environment keeps billing while it exists. Tearing it down means deleting the Auto Scaling group, the load balancer, the target group, both NAT gateways and their Elastic IPs, then the VPC.

## What I would add next

- HTTPS on the load balancer with an ACM certificate, and HTTP redirected to HTTPS.
- AWS WAF in front of the load balancer, and access logs to S3.
- VPC flow logs, and EBS encryption enabled by default.
- Session Manager access to the web servers through an instance profile instead of SSH.
- A scaling policy so the group reacts to load instead of sitting at a fixed desired capacity.

## Note

The architecture follows a lab from a DolfinED AWS course; the build, the verification and this documentation are mine.
