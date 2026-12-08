# AWS Cloud Infrastructure

Portfólio técnico de infraestrutura em nuvem com Amazon Web Services (AWS), voltado ao provisionamento de recursos, armazenamento, redes, segurança e gerenciamento de acesso.

**Autor:** Leonardo Garcia

## Implementações documentadas

| Serviço | Implementação | Competências aplicadas |
| --- | --- | --- |
| Amazon S3 | [Armazenamento seguro de objetos](./amazon-s3/secure-object-storage/README.md) | Bucket privado, Block Public Access, SSE-S3, Presigned URL, validação de acesso e cleanup |
| Amazon EC2 | [Configuração e gerenciamento de servidor web](./amazon-ec2/web-server/README.md) | Amazon Linux 2023, Apache, User Data, Security Groups, CloudWatch, EBS, Vertical Scaling e Termination Protection |

## Competências demonstradas

- Provisionamento e configuração de recursos no AWS Management Console.
- Gerenciamento de armazenamento de objetos no Amazon S3.
- Controle de acesso, bloqueio de acesso público e criptografia em repouso.
- Compartilhamento temporário de objetos por URL pré-assinada.
- Validação de acesso autorizado e não autorizado.
- Remoção de recursos após a utilização.
- Provisionamento e gerenciamento de instâncias Amazon EC2.
- Configuração de servidores web Apache em Amazon Linux 2023.
- Automatização da configuração inicial de instâncias com User Data e Bash.
- Configuração de Security Groups e controle de tráfego HTTP.
- Monitoramento de instâncias com Amazon CloudWatch e Status Checks.
- Escalabilidade vertical por meio da alteração do tipo de instância.
- Redimensionamento de volumes Amazon EBS.
- Configuração e validação da proteção contra encerramento de instâncias.
- Gerenciamento do ciclo de vida de instâncias EC2.

## Roadmap de implementações

Roadmap de desenvolvimento técnico em infraestrutura AWS, contemplando computação, armazenamento, redes, segurança, monitoramento, automação e gerenciamento de recursos. As atividades abaixo estão planejadas e não representam competências já demonstradas. A documentação será disponibilizada progressivamente, conforme a execução e validação de cada implementação. As competências previstas poderão ser ajustadas após a execução.

<details>
<summary>Visualizar roadmap técnico</summary>

| Serviço | Implementação | Competências técnicas previstas | Status |
| --- | --- | --- | --- |
| Amazon S3 | Armazenamento seguro de objetos | Bucket privado, Block Public Access, SSE-S3, Presigned URLs | Concluído |
| Amazon S3 | Hospedagem de site estático | Static Website Hosting, Bucket Policies, configuração de acesso | Planejado |
| Amazon S3 | Gerenciamento de objetos | Object Storage, operações de upload, download e exclusão | Planejado |
| Amazon S3 | Versionamento de objetos | S3 Versioning, recuperação de versões de objetos | Planejado |
| Amazon S3 | Políticas de ciclo de vida | Lifecycle Rules, Storage Classes, expiração de objetos | Planejado |
| Amazon S3 | Replicação entre regiões | Cross-Region Replication, redundância de dados, IAM Roles | Planejado |
| Amazon EC2 | Configuração de servidor web | Amazon Linux 2023, Apache, HTTP, User Data, Security Groups, CloudWatch, EBS, Vertical Scaling e Termination Protection | Concluído |
| Amazon EC2 | Provisionamento e acesso remoto | Linux, SSH, Key Pairs, Security Groups | Planejado |
| Amazon EC2 | Criação e configuração de instâncias | AMI, Instance Types, Key Pairs, configuração de instâncias | Planejado |
| Amazon EC2 | Monitoramento de instância | Métricas de instâncias, Status Checks, monitoramento | Planejado |
| Amazon EC2 | Escalabilidade automática | Auto Scaling Groups, Launch Templates, Scaling Policies | Planejado |
| Amazon VPC | Configuração de rede virtual | CIDR, Subnets, Route Tables, Internet Gateway | Planejado |
| Amazon VPC | Rede virtual com servidor web | VPC, EC2, Subnets, Security Groups, conectividade HTTP | Planejado |
| AWS IAM | Gerenciamento de identidades e acessos | IAM Users, Groups, Roles, Policies, Least Privilege | Planejado |
| Amazon EBS | Armazenamento em blocos | EBS Volumes, anexação de volumes, sistemas de arquivos | Planejado |
| Amazon EFS | Armazenamento compartilhado | EFS, NFS, Mount Targets, acesso compartilhado | Planejado |
| Amazon RDS | Provisionamento e acesso a banco relacional | RDS, SQL, conectividade, configuração de acesso | Planejado |
| Amazon RDS | Migração de banco de dados | Migração de dados, conectividade, validação de dados | Planejado |
| Amazon Aurora | Introdução ao Amazon Aurora | Clusters Aurora, endpoints, conectividade SQL | Planejado |
| Amazon DynamoDB | Banco de dados NoSQL | NoSQL, Partition Keys, operações de leitura e escrita | Planejado |
| AWS Lambda | Execução de funções serverless | Funções Lambda, eventos, permissões de execução | Planejado |
| Amazon API Gateway | Gerenciamento de APIs | APIs REST, endpoints, integração e controle de acesso | Planejado |
| Elastic Load Balancing | Balanceamento de carga | Load Balancers, Listeners, Target Groups, Health Checks | Planejado |
| Amazon Route 53 | Roteamento por failover | DNS, Failover Routing, Health Checks | Planejado |
| Amazon CloudWatch | Monitoramento de infraestrutura | CloudWatch Metrics, Logs, Alarms | Planejado |
| AWS CloudTrail | Auditoria de atividades | CloudTrail, eventos de API, trilhas de auditoria | Planejado |
| AWS Systems Manager | Administração de recursos | Systems Manager, Managed Nodes, administração remota | Planejado |
| AWS CloudFormation | Implantação automatizada | IaC, YAML/JSON, Templates, Stacks | Planejado |
| Storage Management | Gerenciamento de armazenamento | Serviços de armazenamento, configuração e gestão de recursos | Planejado |
| Resource Management | Gerenciamento por tags | Resource Tags, organização, identificação de recursos | Planejado |
| Resource Management | Otimização de utilização | Utilização de recursos, dimensionamento, otimização de custos | Planejado |

</details>

Projetos que integram diversos serviços AWS em soluções independentes poderão receber repositórios próprios, conforme forem desenvolvidos e validados.

## Organização

As implementações são agrupadas por serviço AWS. Cada implementação possui documentação independente com objetivo, arquitetura, configurações, procedimento técnico, evidências, resultados e conclusão.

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

## Contexto

As implementações documentadas neste repositório foram realizadas em ambientes de laboratório AWS Sandbox, durante a formação AWS re/Start — Escola da Nuvem, incluindo atividades curriculares e práticas complementares. Não representam cargas de trabalho em produção.

O repositório será ampliado conforme novas implementações forem concluídas e validadas. Apenas implementações com documentação publicada recebem links na seção de implementações documentadas.
