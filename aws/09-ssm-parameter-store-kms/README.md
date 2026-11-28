# Laboratório AWS: SSM Parameter Store com KMS (via CLI)

**Serviços:** AWS Systems Manager Parameter Store, AWS KMS, AWS CLI, AWS CloudShell
**Publicação original:** https://www.linkedin.com/posts/toledoigor_aws-cloudcomputing-awssystemsmanager-ugcPost-7473380887078940672-cQys/

## Objetivo

Guardar configurações e senhas de uma aplicação de forma centralizada e segura, usando o Parameter Store e criptografia com KMS.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

## O que eu fiz

### 1. Criei parâmetros do tipo String

Criei dois parâmetros com a URL do banco de dados, separados por ambiente:

- `/meu-app-igortoledo/dev/db-url`
- `/meu-app-igortoledo/prod/db-url`

![Parâmetro de dev](imagens/02-parametro-dev-url.jpg)
![Parâmetro de prod](imagens/03-parametro-prod-url.jpg)

### 2. Criei uma chave no KMS

Criei a chave gerenciada pelo cliente com o alias `IgorToledo-key`.

![Chave KMS](imagens/04-chave-kms.jpg)

### 3. Criei parâmetros do tipo SecureString

Criei os parâmetros de senha do banco (`/meu-app-igortoledo/dev/db-password` e `/meu-app-igortoledo/prod/db-password`) como **SecureString**, que ficam criptografados com KMS. No fim, o Parameter Store tinha os quatro parâmetros.

![Parâmetro SecureString](imagens/05-parametro-securestring.jpg)
![Parâmetros criados](imagens/06-parametros-criados.jpg)

### 4. Consultei os parâmetros pela AWS CLI

No CloudShell, usei `aws ssm get-parameters`:

- **sem** `--with-decryption`: os parâmetros String aparecem em texto simples, e o SecureString aparece criptografado;
- **com** `--with-decryption`: o KMS descriptografa e a senha aparece em texto.

![Consulta pela CLI](imagens/07-consulta-cli.jpg)

## O que aprendi

- O Parameter Store centraliza configurações por aplicação e ambiente (dev, prod) usando uma hierarquia de nomes.
- SecureString e KMS trabalham juntos: a senha só aparece para quem tem permissão de descriptografar.
- Tirar senhas do código e guardar no Parameter Store é uma boa prática de segurança.

---

*Observação: nas imagens, o ID da conta AWS nos ARNs foi borrado. A senha mostrada é um valor de teste do laboratório.*
