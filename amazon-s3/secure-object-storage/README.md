# Amazon S3 — Secure Object Storage

Laboratório prático de armazenamento de objetos e compartilhamento seguro de arquivos na AWS.

**Autor:** Leonardo Garcia  
**Formação:** AWS re/Start - Escola da Nuvem  
**Data:** 06/12/2026  
**Ambiente:** AWS Sandbox

## 1. Objetivo

Provisionar um bucket privado no Amazon S3, armazenar uma imagem, validar o bloqueio de acesso não autorizado e disponibilizar o objeto temporariamente por meio de uma URL pré-assinada (Presigned URL), sem tornar o bucket público. Ao final, remover os recursos criados.

## 2. Arquitetura

```mermaid
flowchart LR
    A[Operador - AWS Console] -->|Upload| S[Amazon S3 - Bucket privado]
    A -->|Gera URL pré-assinada| U[Navegador]
    U -->|URL padrão sem autorização| S
    S -->|AccessDenied| U
    U -->|URL pré-assinada válida| S
    S -->|Imagem PNG| U
```

O bucket permaneceu privado durante todo o laboratório. A URL pré-assinada permite que seu portador acesse o objeto enquanto a assinatura e as credenciais associadas forem válidas.

## 3. Configurações do ambiente

| Configuração | Valor |
|---|---|
| Serviço | Amazon S3 |
| Região | US West (Oregon) — `us-west-2` |
| Bucket | `ecs2-user-s3-lab-01` |
| Tipo | Propósito geral |
| Namespace | Global |
| Classe de armazenamento | S3 Standard |
| Propriedade dos objetos | Bucket owner enforced (ACLs desabilitadas) |
| Block Public Access | Ativado |
| Criptografia em repouso | SSE-S3 |
| Versionamento | Desativado |
| Object Lock | Desativado |
| Arquivo de teste | Dachshund com Traje Natalino.png (2,2 MB) |
| Validade configurada da URL pré-assinada | 5 minutos |

## 4. Implementação e evidências

### 4.1. Provisionamento do bucket

No AWS Management Console, acessei o serviço Amazon S3 e configurei um bucket de propósito geral na região Oregon. Mantive as ACLs desabilitadas e o bloqueio de acesso público ativo. Selecionei a criptografia SSE-S3 e a classe Standard.

<details>
<summary>Ver configurações e confirmação de criação</summary>

![Configuração inicial](screenshots/01-bucket-configuration.png)
![Configurações de segurança](screenshots/02-security-configuration.png)
![Criptografia e classe de armazenamento](screenshots/03-encryption-and-storage-class.png)
![Bucket criado](screenshots/04-bucket-created.png)

</details>

### 4.2. Upload e verificação do objeto

Realizei o upload de uma imagem PNG de 2,2 MB e consultei suas propriedades, incluindo a chave do objeto, a URI do S3, o ARN e a URL do objeto.

<details>
<summary>Ver evidências do upload</summary>

![Upload concluído](screenshots/05-object-upload.png)
![Propriedades do objeto](screenshots/06-object-properties.png)

</details>

### 4.3. Validação do acesso não autorizado

Copiei a URL padrão do objeto e tentei acessá-la em uma janela anônima do navegador. O S3 retornou `AccessDenied`, resultado esperado para um objeto privado sem autorização de leitura pública.

![Acesso negado](screenshots/07-access-denied.png)

### 4.4. Compartilhamento temporário

Por meio das ações do objeto no console, gerei uma URL pré-assinada com validade configurada de cinco minutos. Abri o link em uma janela anônima e confirmei a exibição da imagem sem precisar tornar o bucket público.

<details>
<summary>Ver configuração e criação da URL</summary>

![Validade da URL](screenshots/08-presigned-url-expiration.png)
![URL pré-assinada criada](screenshots/09-presigned-url-created.png)

</details>

![Validação de acesso temporário](screenshots/10-access-validation.png)

## 5. Resultados dos testes

| Teste | Resultado esperado | Resultado observado |
|---|---|---|
| Upload da imagem | Objeto armazenado | Sucesso — 1 arquivo, 2,2 MB |
| URL padrão em aba anônima | Acesso negado | `AccessDenied` |
| URL pré-assinada em aba anônima | Imagem exibida | Sucesso |
| Exclusão do objeto | Remoção sem falhas | 1 objeto excluído, 0 falhas |
| Exclusão do bucket | Bucket removido | Sucesso |

A expiração do link não foi testada separadamente. O objeto e o bucket foram excluídos ao final da prática.

## 6. Cleanup

Excluí permanentemente a imagem, confirmei a remoção do bucket e encerrei o ambiente Sandbox. A remoção dos recursos evita a continuidade de cobranças de armazenamento relacionadas ao laboratório.

<details>
<summary>Ver evidências da exclusão</summary>

![Objeto excluído](screenshots/11-object-deleted.png)
![Bucket excluído](screenshots/12-bucket-deleted.png)

</details>

## 7. Competências desenvolvidas

- Provisionamento e gerenciamento de buckets e objetos no Amazon S3.
- Configuração de controles de acesso e criptografia em repouso.
- Validação de permissões e interpretação do erro `AccessDenied`.
- Compartilhamento temporário de arquivos por URL pré-assinada.
- Gerenciamento do ciclo de vida operacional dos recursos e documentação técnica.

## 8. Conclusão

O laboratório demonstrou como armazenar e disponibilizar arquivos na nuvem com acesso controlado. A prática permitiu compreender a diferença entre uma URL comum e uma URL pré-assinada, além da importância de validar as permissões e remover recursos que não são mais necessários.

Este é um projeto educacional realizado no console da AWS. Não foram utilizados scripts, automação de infraestrutura ou serviços adicionais. Os recursos não estão mais ativos; as capturas de tela registram os resultados obtidos durante a execução.

## Referências

- [Documentação do Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Compartilhamento de objetos com URLs pré-assinadas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)
