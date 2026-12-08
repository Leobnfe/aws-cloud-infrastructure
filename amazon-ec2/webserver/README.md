# Amazon EC2 — Web Server Deployment and Management

Hands-on implementation of an Apache web server on Amazon EC2, covering instance provisioning, network access control, infrastructure monitoring, vertical scaling and termination protection.

**Author:** Leonardo Garcia  
**Training:** AWS re/Start — Escola da Nuvem  
**Date:** December 8, 2026  
**Environment:** AWS educational sandbox  
**Region:** US West (Oregon) — `us-west-2`

## 1. Objective

Deploy a Linux-based web server on Amazon EC2 using EC2 User Data, validate HTTP access before and after configuring a security group, inspect instance health and monitoring metrics, resize compute and storage resources, and test protection against accidental instance termination.

## 2. Architecture

```mermaid
flowchart LR
    U[Web browser] -->|HTTP TCP 80| SG
    subgraph AWS[AWS Cloud - us-west-2]
        subgraph VPC[Lab VPC]
            SG[Security Group] --> EC2[Amazon EC2 - Amazon Linux 2023]
            EC2 --> AP[Apache HTTP Server]
            EC2 --- EBS[Amazon EBS - gp3]
        end
        EC2 -->|Instance metrics| CW[Amazon CloudWatch]
    end
```

The instance initially had no inbound security group rules. HTTP access was subsequently enabled on TCP port 80 for the web server validation. No SSH access or key pair was required for this implementation. The diagram represents the logical components used in the lab, not a complete VPC topology.

## 3. Environment Configuration

| Setting | Configuration |
|---|---|
| Instance name | `Web Server` |
| AMI | Amazon Linux 2023 (x86_64) |
| Initial instance type | `t3.micro` |
| Resized instance type | `t3.small` |
| Availability Zone | `us-west-2b` |
| VPC | `Lab VPC` (existing lab resource) |
| Public IPv4 | Enabled |
| Key pair | None |
| Security group | `Web Server security group` |
| Initial inbound rules | None |
| Final inbound rule | HTTP, TCP 80, `0.0.0.0/0` |
| Root volume | Amazon EBS, `gp3`, 8 GiB initially |
| Resized root volume | 10 GiB |
| Termination protection | Enabled initially; disabled before termination |
| Web server | Apache HTTP Server (`httpd`) |
| Monitoring | Amazon CloudWatch basic monitoring |
| Management interface | AWS Management Console |

## 4. Implementation and Evidence

> The initial configuration screenshots (01–04) were captured separately after the first execution. The remaining screenshots (04a–18) document the original execution. See the [evidence index](EVIDENCE-INDEX.md) for capture details. Identifiers and addresses have been redacted for public sharing.

### 4.1. EC2 provisioning and initial configuration

I configured an EC2 instance using the Amazon Linux 2023 AMI and the `t3.micro` instance type in the existing Lab VPC. The initial configuration used an 8 GiB gp3 root volume, a public IPv4 address and a security group without inbound rules. Termination protection was enabled to prevent accidental deletion.

I used EC2 User Data to configure Apache during the initial boot. The Bash script installed the `httpd` package, enabled the service to start on boot, started the service and created a simple HTML page in `/var/www/html/index.html`. This avoided the need for an interactive SSH session.

<details>
<summary>View instance configuration and launch evidence</summary>

![Instance configuration](screenshots/01-instance-configuration.png)
![Network and storage configuration](screenshots/02-network-configuration.png)
![Termination protection enabled](screenshots/03-termination-protection.png)
![User Data configuration](screenshots/04-user-data.png)
![Instance launch accepted](screenshots/04a-instance-launch-success.png)

</details>

The instance reached the Running state and passed all three EC2 status checks.

![EC2 instance running with status checks passed](screenshots/05-instance-running.png)

### 4.2. Instance health and monitoring

I reviewed the EC2 status checks for the underlying AWS infrastructure, instance reachability and attached EBS storage. All three checks passed during the initial execution.

I also inspected the available CloudWatch metrics through the EC2 monitoring tab and used the instance screenshot feature to review the operating system console. The sandbox restricted access to automatic recovery events, but the individual status checks remained visible and successful.

<details>
<summary>View monitoring and troubleshooting evidence</summary>

![EC2 status checks](screenshots/06-status-checks.png)
![CloudWatch monitoring](screenshots/07-cloudwatch-monitoring.png)
![Instance console screenshot](screenshots/08-instance-screenshot.png)

</details>

### 4.3. Security group configuration and HTTP validation

Before enabling inbound HTTP traffic, I attempted to access the public IPv4 address using the browser. The request timed out, which was consistent with the absence of inbound security group rules.

![HTTP access blocked](screenshots/09-http-access-blocked.png)

I then updated the security group to allow inbound HTTP traffic using TCP port 80 from `0.0.0.0/0`. After applying the rule, I repeated the browser test and successfully accessed the page displaying `Hello From Your Web Server!`.

<details>
<summary>View the HTTP security group rule</summary>

![HTTP inbound rule](screenshots/10-security-group-inbound-rules.png)

</details>

![Apache web server validation](screenshots/11-web-server-validation.png)

Public HTTP access was intentional for this temporary demonstration. This configuration does not provide HTTPS encryption and should not be treated as a production security design.

### 4.4. Vertical scaling and EBS volume resizing

I stopped the instance before changing its type from `t3.micro` to `t3.small`. I also increased the provisioned capacity of the gp3 root EBS volume from 8 GiB to 10 GiB and started the instance again.

| Resource | Before | After | Change |
|---|---:|---:|---|
| Instance type | `t3.micro` | `t3.small` | Vertical scaling |
| vCPUs | 2 | 2 | Unchanged |
| Memory | 1 GiB | 2 GiB | +100% |
| EBS volume capacity | 8 GiB | 10 GiB | +25% |

<details>
<summary>View compute and storage resizing evidence</summary>

![Instance stopped](screenshots/12-instance-stopped.png)
![New instance type selected](screenshots/13-instance-type-changed.png)
![EBS volume resized](screenshots/14-ebs-volume-resized.png)

</details>

![Resized EC2 instance running](screenshots/15-resized-instance-running.png)

The EBS console reported the new 10 GiB capacity while the modification was optimizing. The resized instance was Running, with status checks still initializing at the time of capture. Filesystem expansion inside the operating system, completion of EBS optimization and a second HTTP test were not independently verified in the supplied evidence.

### 4.5. Termination protection

I attempted to terminate the instance while termination protection was enabled. AWS rejected the request, demonstrating that the protection prevented deletion through the management interface.

![Termination request blocked](screenshots/16-termination-blocked.png)

I then disabled termination protection and successfully terminated the instance.

<details>
<summary>View protection settings and termination result</summary>

![Termination protection disabled](screenshots/17-termination-protection-disabled.png)
![Instance terminated](screenshots/18-instance-terminated.png)

</details>

## 5. Test Results

| Test | Expected result | Observed result |
|---|---|---|
| Initial EC2 provisioning | Instance Running | Passed |
| Initial EC2 health checks | All applicable checks passed | Passed — 3/3 |
| HTTP access without inbound rules | Request blocked | Passed — browser timeout |
| HTTP access after security group update | Apache page displayed | Passed |
| Instance type change | `t3.small` | Confirmed |
| EBS volume modification | 10 GiB provisioned | Reported — optimization in progress |
| Restart after resizing | Instance Running | Confirmed — status checks initializing |
| Termination with protection enabled | Request rejected | Passed |
| Termination after disabling protection | Instance Terminated | Confirmed |

## 6. Cleanup

The first EC2 instance was successfully terminated after termination protection was disabled. The available screenshots do not independently confirm deletion of the associated EBS volume, removal of the security group, the outcome of any second launch or final sandbox submission/closure. These actions are not presented as verified results.

## 7. Skills Demonstrated

- Amazon EC2 provisioning and instance lifecycle management.
- Amazon Linux and Apache service initialization using Bash and EC2 User Data.
- Network traffic control using security groups and HTTP connectivity testing.
- Instance health checks, CloudWatch metric inspection and basic troubleshooting.
- Vertical scaling through instance type changes and Amazon EBS volume modification.
- Resource protection using EC2 termination protection.
- Technical documentation, evidence collection and validation of expected outcomes.

## 8. Conclusion

This educational implementation demonstrated the lifecycle of an EC2-based web server, from initial provisioning to network access validation, monitoring, resource resizing and termination. The practical results showed how security group rules affect connectivity and how termination protection can prevent accidental deletion.

The work was performed using the AWS Management Console in a training sandbox. It does not represent a production deployment, a highly available architecture, an SSH administration exercise or an infrastructure-as-code implementation.

## References

- [Amazon EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [EC2 User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html)
- [Security groups for EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
- [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html)
- [EC2 CloudWatch metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)
- [Change the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-resize.html)
- [Modify an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/requesting-ebs-volume-modifications.html)
- [EC2 termination protection](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_ChangingDisableAPITermination.html)
