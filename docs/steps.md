# Build steps

The order the environment was actually built in, with the values that were used. Region: us-east-1.

## Phase 1 - network and two servers by hand

1. **Create the VPC.** `project-VPC`, CIDR `10.0.0.0/16`, DNS resolution enabled.
2. **Create four subnets**, two per Availability Zone:
   - `project public 1` `10.0.10.0/24` in us-east-1a
   - `project public 2` `10.0.20.0/24` in us-east-1b
   - `project private 1` `10.0.100.0/24` in us-east-1a
   - `project private 2` `10.0.200.0/24` in us-east-1b
3. **Create and attach the internet gateway.** `project-IGW`, attached to `project-VPC`.
4. **Allocate two Elastic IPs**, one for each NAT gateway.
5. **Create two NAT gateways**, each in the public subnet of its own zone and each with one of the Elastic IPs:
   - `project-NAT-gwy1` in `project public 1` (us-east-1a)
   - `project-NAT-gwy2` in `project public 2` (us-east-1b)
6. **Route the public subnets.** The VPC's main route table (`default-projectVPC`) carries `0.0.0.0/0` to `project-IGW`, and both public subnets use it.
7. **Create one route table per private subnet** and point each at the NAT gateway in the same zone:
   - `project-private-1`: `0.0.0.0/0` to `project-NAT-gwy1`, associated with `project private 1`
   - `project-private-2`: `0.0.0.0/0` to `project-NAT-gwy2`, associated with `project private 2`
8. **Create the two security groups.**
   - `project-ALBSG`: inbound HTTP 80 from `0.0.0.0/0`
   - `project-webSG`: inbound HTTP 80 from `project-ALBSG` only
9. **Launch two test web servers** into the private subnets, one per zone, with `project-webSG` and no public IP, and confirm they could reach the internet through their NAT gateway and that nothing on the internet could reach them.

## Phase 2 - load balancer and Auto Scaling group

10. **Create the launch template** `project-template`: Amazon Linux 2023 AMI, `project-webSG`, and user data that installs httpd, starts it, and writes the instance ID into `index.html`. The instance type is not set in the template: it comes from the Auto Scaling group's mixed instance types policy (step 13), which is why the group launches `t3a.micro`.
11. **Create the target group** `project-webTG`: HTTP, port 80, VPC `project-VPC`, health check `GET /` expecting 200.
12. **Create the load balancer** `project-ALB`: application, internet-facing, HTTP:80, both public subnets, `project-ALBSG`, forwarding to `project-webTG`.
13. **Create the Auto Scaling group** `project-ASG` from `project-template`: the two private subnets, min 2, max 6, desired 4, mixed instance types from `t3.micro` to `t3a.large` on a lowest-price on-demand policy, attached to `project-webTG`, ELB health checks with a 300 second grace period.
14. **Confirm the group launched four instances**, two per private subnet, and that all four targets report healthy.
15. **Terminate the two hand-built servers** from phase 1 so that all traffic arrives through the load balancer.
16. **Verify end to end.** Request the load balancer DNS name, confirm HTTP 200, and confirm that repeated requests are answered by different instances in both zones.

## Verification checks used

```bash
# response from the load balancer
curl -s http://<load-balancer-dns-name>/
# expected: <h1>My Instance ID: i-...</h1>, with the ID changing between requests
```

```bash
# target health, from the CLI
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
# expected: four targets, each with state "healthy"
```

## After the build

17. **Housekeeping pass.** Added the tags `Project`, `Environment` and `Repo` to the VPC, the four subnets, the three route tables, both security groups, both NAT gateways, the internet gateway, the four running instances, the launch template, the target group, the load balancer and the Auto Scaling group (the group propagates them to instances it launches). Added `Name` tags `project-web-1` to `project-web-4` to the running instances, and enabled DNS hostnames on the VPC. Nothing was deleted, stopped, resized or replaced.
