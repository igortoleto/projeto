# Projetos de Cloud AWS | Igor Toledo

Laboratórios práticos que fiz na AWS. Cada pasta tem os prints do que fiz e um README explicando o passo a passo, os problemas que apareceram e o que aprendi.

## Projetos

| # | Projeto | Serviços | Resumo |
|---|---|---|---|
| 01 | [IAM Roles e credenciais temporárias (STS)](aws/01-iam-roles-sts/) | IAM, STS, CloudShell, AWS CLI, boto3, S3, Lambda | Criei uma role com acesso só ao S3, gerei credenciais temporárias e confirmei: S3 permitido, Lambda negado. |
| 02 | [Aplicação web com Elastic Beanstalk](aws/02-elastic-beanstalk/) | Elastic Beanstalk, IAM, EC2, CloudFormation | Implantei uma aplicação Node.js e acompanhei o provisionamento automático da infraestrutura. |
| 03 | [Arquitetura Fan-Out com SNS, SQS e Lambda](aws/03-fan-out-sns-sqs-lambda/) | SNS, SQS, Lambda, IAM, CloudWatch | Processamento paralelo de pedidos de e-commerce com filtros de assinatura e DLQ. |
| 04 | [Monitoramento e auditoria com CloudWatch e CloudTrail](aws/04-cloudwatch-cloudtrail/) | EC2, CloudWatch, SNS, CloudTrail, S3, KMS | Alarme de CPU com aviso por e-mail, testado com stress-ng, e trilha de auditoria criptografada. |
| 05 | [Jogo serverless com Lambda, API Gateway e S3](aws/05-serverless-lambda-api-gateway-s3/) | Lambda, API Gateway, S3, CloudWatch | Jogo de adivinhação com site estático no S3, API HTTP com CORS e lógica em Python. |
| 06 | [S3: versionamento, ciclo de vida e URLs pré-assinadas](aws/06-s3-versionamento-ciclo-de-vida/) | S3, S3 Glacier | Versionamento, transição para Glacier, URL temporária e logs de acesso. |
| 07 | [DynamoDB com índices LSI e GSI](aws/07-dynamodb-lsi-gsi/) | DynamoDB, AWS CLI, CloudShell | Comparei Scan e Query com índices: de 11,54% para 100% de eficiência. |
| 08 | [Mensageria com SNS, SQS e DLQ](aws/08-sns-sqs-dlq/) | SNS, SQS | Integração SNS → SQS com Dead-Letter Queue, testando o envio de mensagens com falha. |
| 09 | [SSM Parameter Store com KMS](aws/09-ssm-parameter-store-kms/) | Systems Manager, KMS, AWS CLI | Configurações e senhas centralizadas, com SecureString descriptografado via CLI. |

## Contato

[LinkedIn](https://www.linkedin.com/in/toledoigor/)
