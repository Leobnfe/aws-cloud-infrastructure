# AWS Cloud Infrastructure

Portfólio técnico de infraestrutura em nuvem com Amazon Web Services (AWS), voltado ao provisionamento de recursos, armazenamento, redes, segurança e gerenciamento de acesso.

**Autor:** Leonardo Garcia

## Implementações documentadas

| Serviço | Implementação | Competências aplicadas |
| --- | --- | --- |
| Amazon S3 | [Armazenamento seguro de objetos](./amazon-s3/secure-object-storage/README.md) | Bucket privado, Block Public Access, SSE-S3, Presigned URL, validação de acesso e cleanup |

## Competências demonstradas

- Provisionamento e configuração de recursos no AWS Management Console.
- Gerenciamento de armazenamento de objetos no Amazon S3.
- Controle de acesso, bloqueio de acesso público e criptografia em repouso.
- Compartilhamento temporário de objetos por URL pré-assinada.
- Validação de acesso autorizado e não autorizado.
- Remoção de recursos após a utilização.

## Roteiro de implementações futuras

O roteiro a seguir é uma seleção de práticas do AWS re/Start e propostas complementares. As atividades planejadas ainda não estão documentadas neste repositório e não representam competências já demonstradas. Os IDs identificam os laboratórios da grade fornecida; os detalhes e a organização podem ser ajustados após a execução. Atividades relacionadas podem compartilhar a mesma documentação.

<details>
<summary>Expandir roteiro por serviço AWS (30 implementações previstas)</summary>

| Serviço | Implementação | Caminho previsto | Referência | Status |
| --- | --- | --- | --- | --- |
| Amazon S3 | Hospedagem de site estático | `amazon-s3/static-website/` | Lab 170 | Planejado |
| Amazon S3 | Gerenciamento de objetos | `amazon-s3/object-management/` | Lab 184, 185 | Planejado |
| Amazon S3 | Versionamento de objetos | `amazon-s3/bucket-versioning/` | Complementar | Planejado |
| Amazon S3 | Políticas de ciclo de vida | `amazon-s3/lifecycle-management/` | Complementar | Planejado |
| Amazon S3 | Replicação entre regiões | `amazon-s3/cross-region-replication/` | Complementar | Planejado |
| Amazon EC2 | Provisionamento e acesso remoto | `amazon-ec2/remote-access/` | Lab 11 | Planejado |
| Amazon EC2 | Criação e configuração de instâncias | `amazon-ec2/instance-provisioning/` | Lab 171, 172 | Planejado |
| Amazon EC2 | Configuração de servidor web | `amazon-ec2/web-server/` | Complementar | Planejado |
| Amazon EC2 | Monitoramento de instância | `amazon-ec2/monitoring/` | Lab 281 | Planejado |
| Amazon EC2 | Escalabilidade automática | `amazon-ec2/auto-scaling/` | Lab 175 | Planejado |
| Amazon VPC | Configuração de rede virtual | `amazon-vpc/networking/` | Lab 263, 264, 180 | Planejado |
| Amazon VPC | Rede virtual com servidor web | `amazon-vpc/web-server/` | Lab 267 | Planejado |
| AWS IAM | Gerenciamento de identidades e acessos | `aws-iam/access-control/` | Lab 279 | Planejado |
| Amazon EBS | Armazenamento em blocos | `amazon-ebs/block-storage/` | Lab 182 | Planejado |
| Amazon EFS | Armazenamento compartilhado | `amazon-efs/shared-storage/` | Complementar | Planejado |
| Amazon RDS | Provisionamento e acesso a banco relacional | `amazon-rds/database/` | Lab 162 | Planejado |
| Amazon RDS | Migração de banco de dados | `amazon-rds/database-migration/` | Lab 179 | Planejado |
| Amazon Aurora | Introdução ao Amazon Aurora | `amazon-aurora/database/` | Lab 274 | Planejado |
| Amazon DynamoDB | Banco de dados NoSQL | `amazon-dynamodb/nosql/` | Lab 275 | Planejado |
| AWS Lambda | Execução de funções serverless | `aws-lambda/serverless/` | Lab 177, 178 | Planejado |
| Amazon API Gateway | Gerenciamento de APIs | `amazon-api-gateway/api-management/` | Complementar | Planejado |
| Elastic Load Balancing | Balanceamento de carga | `elastic-load-balancing/load-balancing/` | Lab 174 | Planejado |
| Amazon Route 53 | Roteamento por failover | `amazon-route-53/failover-routing/` | Lab 176 | Planejado |
| Amazon CloudWatch | Monitoramento de infraestrutura | `amazon-cloudwatch/monitoring/` | Lab 186 | Planejado |
| AWS CloudTrail | Auditoria de atividades | `aws-cloudtrail/auditing/` | Lab 187 | Planejado |
| AWS Systems Manager | Administração de recursos | `aws-systems-manager/administration/` | Lab 169 | Planejado |
| AWS CloudFormation | Implantação automatizada | `aws-cloudformation/infrastructure-as-code/` | Lab 190, 192 | Planejado |
| Storage Management | Gerenciamento de armazenamento | `storage-management/resource-management/` | Lab 183 | Planejado |
| Resource Management | Gerenciamento por tags | `resource-management/tagging/` | Lab 188 | Planejado |
| Resource Management | Otimização de utilização | `resource-management/utilization-optimization/` | Lab 189 | Planejado |

</details>

As práticas de Linux, redes gerais, segurança de sistemas, AWS CLI, scripts, SQL, IA e troubleshooting terão documentação nos repositórios temáticos correspondentes, conforme o escopo. Projetos integrando serviços AWS em soluções independentes (por exemplo, arquitetura de três camadas, alta disponibilidade, aplicação serverless e hospedagem com CloudFront) poderão ter repositórios próprios. O repositório atual não contém essas soluções.

## Organização

As implementações são agrupadas por serviço AWS. Cada implementação possui documentação independente com objetivo, arquitetura, configurações, procedimento técnico, evidências, resultados e conclusão.

```text
aws-cloud-infrastructure/
├── README.md
└── amazon-s3/
    └── secure-object-storage/
        ├── README.md
        └── screenshots/
```

## Contexto

A implementação atualmente documentada foi realizada em ambiente de laboratório AWS Sandbox, como prática complementar à formação AWS re/Start — Escola da Nuvem. Não representa uma carga de trabalho em produção.

O repositório será ampliado conforme novas implementações forem concluídas e validadas. Apenas implementações com documentação publicada recebem links na seção de implementações documentadas.
