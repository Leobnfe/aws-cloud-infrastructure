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

As implementações documentadas neste repositório são práticas técnicas em ambiente de laboratório AWS Sandbox, realizadas durante a formação AWS re/Start — Escola da Nuvem. Não representam cargas de trabalho em produção.

O repositório será ampliado conforme novas implementações forem concluídas e validadas.
