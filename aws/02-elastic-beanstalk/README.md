# Laboratório AWS: aplicação web com Elastic Beanstalk

**Serviços:** AWS Elastic Beanstalk, IAM, EC2, AWS CloudFormation
**Publicação original:** https://www.linkedin.com/feed/update/urn:li:activity:7487839415290093568/

## Objetivo

Implantar uma aplicação web com o AWS Elastic Beanstalk e ver como ele automatiza a criação da infraestrutura na nuvem.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

O Elastic Beanstalk recebe a aplicação e cria sozinho o ambiente: servidor web, plataforma e os recursos de infraestrutura por trás.

## O que eu fiz

### 1. Criei a role IAM para as instâncias EC2

O Elastic Beanstalk precisa de uma role para que as instâncias EC2 acessem outros serviços da AWS com segurança.

- Escolhi **Serviço da AWS** como entidade confiável e **EC2** como caso de uso.
- Dei o nome `role-beanstalk-ec2-igortoledo`. A política de confiança permite que o serviço `ec2.amazonaws.com` assuma a role.
- Anexei as políticas gerenciadas do Elastic Beanstalk: `AWSElasticBeanstalkEnhancedHealth`, `AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy`, `AWSElasticBeanstalkMulticontainerDocker`, `AWSElasticBeanstalkWebTier` e `AWSElasticBeanstalkWorkerTier`.

![Entidade confiável](imagens/02-role-ec2-entidade.jpg)
![Caso de uso EC2](imagens/03-role-ec2-caso-de-uso.jpg)
![Nome e política de confiança](imagens/04-role-ec2-nome-e-confianca.jpg)
![Permissões](imagens/05-role-ec2-permissoes.jpg)
![Role criada](imagens/06-role-criada.jpg)

### 2. Criei o ambiente no Elastic Beanstalk

- Escolhi o nível **Ambiente de servidor Web**.
- Criei a aplicação e o ambiente `MeuAppigortoledo`.
- Plataforma **Node.js 24** rodando em Amazon Linux 2023.
- Usei a **aplicação de amostra** como código.
- Predefinição **Instância única (qualificada para o nível gratuito)**.

![Informações do ambiente](imagens/07-ambiente-aplicacao.jpg)
![Plataforma e código](imagens/08-ambiente-plataforma.jpg)

### 3. Acompanhei a implantação pelo CloudFormation

O Elastic Beanstalk usa o AWS CloudFormation por baixo dos panos. Na linha do tempo da pilha dá para ver cada recurso sendo criado: Security Group, Launch Template, Auto Scaling Group, IP elástico e a instância EC2.

![Linha do tempo no CloudFormation](imagens/09-cloudformation-implantacao.jpg)

## O que aprendi

- O Elastic Beanstalk cria e configura a infraestrutura automaticamente; eu só escolho a plataforma e envio o código.
- Por trás dele existe uma pilha do CloudFormation, ou seja, infraestrutura como código.
- As instâncias precisam de uma role IAM com as permissões certas para o ambiente funcionar.
