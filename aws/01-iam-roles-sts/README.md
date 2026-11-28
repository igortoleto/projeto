# Laboratório AWS: IAM Roles e credenciais temporárias (STS)

**Autor:** Igor Toledo
**Tipo:** laboratório prático
**Ferramentas:** AWS IAM, AWS STS (Security Token Service), AWS CloudShell, AWS CLI, Python, boto3, Amazon S3, AWS Lambda
**Publicação original:** https://www.linkedin.com/feed/update/urn:li:activity:7482766021339230210/

## Objetivo

Praticar o uso de IAM Roles e de credenciais temporárias na AWS. A ideia foi criar uma role com acesso apenas ao S3, assumir essa role e confirmar, na prática, que ela libera só o que está nas permissões dela.

## Arquitetura

![Arquitetura do laboratório](imagens/01-arquitetura.jpg)

O usuário IAM acessa o CloudShell, que pede credenciais temporárias ao STS. Com essas credenciais, o acesso ao S3 é permitido e o acesso ao Lambda é negado.

## O que eu fiz

### 1. Preparei o ambiente no CloudShell

Atualizei os pacotes do sistema e instalei o Python e a biblioteca boto3 (SDK da AWS para Python).

![Atualização do CloudShell](imagens/02-cloudshell-atualizacao.jpg)
![Instalação do boto3](imagens/03-instalacao-boto3.jpg)

### 2. Criei a role

- Escolhi uma **política de confiança personalizada** com a ação `sts:AssumeRole`.
- Adicionei o meu usuário IAM como **entidade principal**, ou seja, quem pode assumir a role.
- Anexei a política **AmazonS3FullAccess**, dando acesso total ao S3 e a nenhum outro serviço.
- Revisei e criei a role.

![Política de confiança](imagens/04-role-entidade-confiavel.jpg)
![Entidade principal](imagens/05-role-entidade-principal.jpg)
![Permissão S3](imagens/06-role-permissao-s3.jpg)
![Revisão da role](imagens/07-role-revisao.jpg)

### 3. Troquei para a role no console

Usei a opção **Alternar função (Switch Role)** no console da AWS e confirmei que, com a role ativa, conseguia acessar os buckets do S3.

![Alternar função](imagens/08-alternar-funcao.jpg)
![Switch Role](imagens/09-switch-role.jpg)
![Acesso ao S3 com a role](imagens/10-acesso-s3-com-role.jpg)

### 4. Gerei credenciais temporárias com Python

Fiz upload do script `credenciais_temporarias.py` para o CloudShell. O script usa o STS para assumir a role e devolve Access Key, Secret Key e Session Token.

![Upload do script](imagens/11-upload-script.jpg)
![Script no CloudShell](imagens/12-script-no-cloudshell.jpg)

### 5. Ajustei a duração da sessão

A primeira tentativa pediu 7200 segundos (2 horas) e falhou, porque passava do limite máximo configurado na role. Corrigi a sintaxe e reduzi o tempo para 1800 segundos (30 minutos), e o comando funcionou.

![Duração da sessão](imagens/13-duracao-sessao.jpg)

### 6. Testei o acesso

- Configurei a AWS CLI com `aws configure`, informando Access Key, Secret Key, região e formato JSON.
- O primeiro `aws s3 ls` deu erro: credenciais temporárias exigem também o Session Token.
- Editei o arquivo `~/.aws/credentials` com o nano e adicionei `aws_session_token`.
- Depois disso, `aws s3 ls` funcionou.
- Com `aws sts get-caller-identity`, confirmei que a sessão ativa era a role assumida.
- `aws lambda list-functions` retornou **AccessDenied**, porque a role não tem permissão para o Lambda.

![Teste no S3](imagens/14-teste-s3.jpg)
![Teste no Lambda](imagens/15-teste-lambda.jpg)

## Resultado

| Teste | Resultado |
|---|---|
| Listar buckets do S3 | Permitido |
| Listar funções do Lambda | Negado (AccessDenied) |

## O que aprendi

- A AWS controla o acesso a cada serviço pelas permissões definidas na role. O que não está liberado é negado.
- Credenciais temporárias têm três partes (Access Key, Secret Key e Session Token) e não funcionam sem o token.
- A duração de uma sessão não pode passar do limite máximo configurado na role.
- `aws sts get-caller-identity` é um jeito rápido de conferir com qual identidade a sessão está rodando.

---

*Observação: nas imagens, o ID da conta AWS, o e-mail, os nomes de buckets e as chaves temporárias foram borrados.*
