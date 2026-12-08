# Evidence index — Amazon EC2 Web Server Deployment and Management

Lab execution: December 8, 2026. Images 01–04 show a separate recapture of the launch configuration after the first execution. Images 04a–18 document the first execution. The screenshots were cropped and redacted for public sharing; technical results were not recreated.

The EBS screenshot shows 10 GiB while optimization is in progress. The post-resize EC2 screenshot shows t3.small running while checks are initializing. The final screenshot shows the first instance terminated; no screenshot confirms EBS deletion, second-instance creation or deletion, or lab submission.

| Image | Original capture (local time) | Phase | Evidence |
|---|---|---|---|
| `01-instance-configuration.png` | 03:29:35 | Configuration recapture | Name, Amazon Linux 2023 x86 and t3.micro. |
| `02-network-configuration.png` | 03:31:48 | Configuration recapture | No key pair, Lab VPC, public IPv4 enabled, no inbound rules and 8 GiB gp3 root volume. |
| `03-termination-protection.png` | 03:32:55 | Configuration recapture | Termination protection enabled in launch form. |
| `04-user-data.png` | 03:33:19 | Configuration recapture | User data as entered in the launch form. |
| `04a-instance-launch-success.png` | 02:59:18 | Execution 1 | Launch request accepted. |
| `05-instance-running.png` | 03:03:10 | Execution 1 | t3.micro running, 3/3 status checks passed. |
| `06-status-checks.png` | 03:04:14 | Execution 1 | System, instance and attached EBS checks passed; AWS recovery events permission warning. |
| `07-cloudwatch-monitoring.png` | 03:10:33 | Execution 1 | Initial EC2 basic monitoring metrics. |
| `08-instance-screenshot.png` | 03:07:59 | Execution 1 | EC2 console screenshot showing Amazon Linux boot. |
| `09-http-access-blocked.png` | 03:12:11 | Execution 1 | Browser timeout before HTTP inbound rule. |
| `10-security-group-inbound-rules.png` | 03:14:09 | Execution 1 | HTTP TCP port 80 from 0.0.0.0/0. |
| `11-web-server-validation.png` | 03:15:26 | Execution 1 | Expected Apache page loaded after HTTP rule was added. |
| `12-instance-stopped.png` | 03:17:44 | Execution 1 | Instance stopped before resizing. |
| `13-instance-type-changed.png` | 03:19:30 | Execution 1 | Comparison and selection of t3.small; execution confirmed in 15. |
| `14-ebs-volume-resized.png` | 03:21:16 | Execution 1 | gp3 volume reported 10 GiB; modification optimizing, not proof of filesystem expansion or completion. |
| `15-resized-instance-running.png` | 03:22:24 | Execution 1 | t3.small running; checks still initializing at capture; additional monitoring data. |
| `16-termination-blocked.png` | 03:22:59 | Execution 1 | Termination request rejected because disableApiTermination was enabled. |
| `17-termination-protection-disabled.png` | 03:23:34 | Execution 1 | Protection unchecked in confirmation dialog; termination result shown in 18. |
| `18-instance-terminated.png` | 03:25:18 | Execution 1 | Instance state Encerrado (terminated). |
