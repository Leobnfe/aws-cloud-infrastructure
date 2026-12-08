# AWS Cloud Infrastructure

Technical portfolio focused on cloud infrastructure with Amazon Web Services (AWS), covering resource provisioning, storage, networking, security, and access management.

**Author:** Leonardo Garcia

## Documented implementations

| Service | Implementation | Applied skills |
| --- | --- | --- |
| Amazon S3 | [Secure object storage](https://github.com/Leobnfe/aws-cloud-infrastructure/blob/main/amazon-s3/secure-object-storage/README.md) | Private bucket, S3 Block Public Access, SSE-S3, presigned URLs, access validation, and resource cleanup |
| Amazon EC2 | [Web server deployment and management](https://github.com/Leobnfe/aws-cloud-infrastructure/blob/main/amazon-ec2/web-server/README.md) | Amazon Linux 2023, Apache, user data, security groups, CloudWatch, EBS, vertical scaling, and termination protection |

## Skills demonstrated

- Resource provisioning and configuration using the AWS Management Console.
- Object storage management with Amazon S3.
- Access control, public access blocking, and encryption at rest.
- Temporary object sharing using presigned URLs.
- Validation of authorized and unauthorized access.
- Resource cleanup after use.
- Amazon EC2 instance provisioning and management.
- Apache web server configuration on Amazon Linux 2023.
- Automated initial instance configuration using user data and Bash.
- Security group configuration and HTTP traffic control.
- Instance monitoring with Amazon CloudWatch and EC2 status checks.
- Vertical scaling by changing the EC2 instance type.
- Amazon EBS volume resizing.
- Configuration and validation of EC2 termination protection.
- EC2 instance lifecycle management.

## Implementation roadmap

This technical roadmap covers AWS computing, storage, networking, security, monitoring, automation, and resource management. Items marked as Planned represent future activities rather than demonstrated skills. Documentation will be published progressively as each implementation is completed and validated. Planned technical skills may be refined after implementation.

<details>
<summary>View technical roadmap</summary>

| Service | Implementation | Technical skills | Status |
| --- | --- | --- | :---: |
| Amazon S3 | Secure object storage | Private bucket, S3 Block Public Access, SSE-S3, presigned URLs | Done |
| Amazon S3 | Static website hosting | Static website hosting, bucket policies, access configuration | Planned |
| Amazon S3 | Object management | Object storage, upload, download, and deletion operations | Planned |
| Amazon S3 | Object versioning | S3 Versioning, object version recovery | Planned |
| Amazon S3 | Lifecycle policies | Lifecycle rules, storage classes, object expiration | Planned |
| Amazon S3 | Cross-Region replication | Cross-Region Replication, data redundancy, IAM roles | Planned |
| Amazon EC2 | Web server deployment and management | Amazon Linux 2023, Apache, HTTP, user data, security groups, CloudWatch, EBS, vertical scaling, and termination protection | Done |
| Amazon EC2 | Provisioning and remote access | Linux, SSH, key pairs, security groups | Planned |
| Amazon EC2 | Instance creation and configuration | AMIs, instance types, key pairs, instance configuration | Planned |
| Amazon EC2 | Instance monitoring | Instance metrics, status checks, monitoring | Planned |
| Amazon EC2 | Automatic scaling | Auto Scaling groups, launch templates, scaling policies | Planned |
| Amazon VPC | Virtual network configuration | CIDR, subnets, route tables, internet gateway | Planned |
| Amazon VPC | Virtual network with a web server | VPC, EC2, subnets, security groups, HTTP connectivity | Planned |
| AWS IAM | Identity and access management | IAM users, groups, roles, policies, least privilege | Planned |
| Amazon EBS | Block storage | EBS volumes, volume attachment, file systems | Planned |
| Amazon EFS | Shared file storage | EFS, NFS, mount targets, shared access | Planned |
| Amazon RDS | Relational database provisioning and access | RDS, SQL, connectivity, access configuration | Planned |
| Amazon RDS | Database migration | Data migration, connectivity, data validation | Planned |
| Amazon Aurora | Introduction to Amazon Aurora | Aurora clusters, endpoints, SQL connectivity | Planned |
| Amazon DynamoDB | NoSQL database | NoSQL, partition keys, read and write operations | Planned |
| AWS Lambda | Serverless function execution | Lambda functions, events, execution permissions | Planned |
| Amazon API Gateway | API management | REST APIs, endpoints, integration, access control | Planned |
| Elastic Load Balancing | Load balancing | Load balancers, listeners, target groups, health checks | Planned |
| Amazon Route 53 | Failover routing | DNS, failover routing, health checks | Planned |
| Amazon CloudWatch | Infrastructure monitoring | CloudWatch metrics, logs, alarms | Planned |
| AWS CloudTrail | Activity auditing | CloudTrail, API events, audit trails | Planned |
| AWS Systems Manager | Resource administration | Systems Manager, managed nodes, remote administration | Planned |
| AWS CloudFormation | Automated deployment | Infrastructure as code (IaC), YAML/JSON, templates, stacks | Planned |
| Storage Management | Storage management | Storage services, resource configuration and management | Planned |
| Resource Management | Tag-based resource management | Resource tags, organization, resource identification | Planned |
| Resource Management | Resource utilization optimization | Resource utilization, sizing, cost optimization | Planned |

**Status:** Done = completed and documented; Planned = future implementation.

</details>

Projects that integrate multiple AWS services into standalone solutions may have their own repositories as they are developed and validated.

## Repository organization

Implementations are grouped by AWS service. Each implementation has its own documentation covering objectives, architecture, configurations, technical procedures, evidence, results, and conclusions. A separate evidence index is included where available.

```text
aws-cloud-infrastructure/
├── README.md
├── amazon-s3/
│   └── secure-object-storage/
│       ├── README.md
│       └── screenshots/
└── amazon-ec2/
    └── web-server/
        ├── README.md
        ├── Evidence-index.md
        └── screenshots/
```

## Context

The implementations documented in this repository were carried out in AWS sandbox lab environments during the AWS re/Start program at Escola da Nuvem, including curricular activities and supplementary hands-on practice. They do not represent production workloads.

The repository will expand as new implementations are completed and validated. Only implementations with published documentation are linked in the documented implementations section.
