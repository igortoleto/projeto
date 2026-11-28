# Laboratório AWS: monitoramento e auditoria com CloudWatch e CloudTrail

**Serviços:** Amazon EC2, Amazon CloudWatch, Amazon SNS, AWS CloudTrail, Amazon S3, AWS KMS
**Publicação original:** https://www.linkedin.com/posts/toledoigor_aws-cloudcomputing-cloudwatch-ugcPost-7474987387421515776-SPP_/

## Objetivo

Monitorar o uso de CPU de uma instância EC2, receber um alerta por e-mail quando passar do limite e registrar a atividade da conta para auditoria.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

A EC2 envia métricas ao CloudWatch. Um alarme dispara uma notificação pelo SNS, que manda um e-mail. Em paralelo, o CloudTrail grava as ações da conta em um bucket S3.

## O que eu fiz

### 1. Criei a instância EC2

Criei a instância `Instancia-Teste-CloudWatch-igortoledo` com Amazon Linux 2023.

![Criando EC2](imagens/02-criando-ec2.jpg)

### 2. Criei o alarme no CloudWatch

- Selecionei a métrica **CPUUtilization** da instância.
- Configurei o limite **estático**: alarme quando a CPU ficar **maior que 70%**.

![Tipo do alarme](imagens/03-alarme-tipo.jpg)
![Métrica CPUUtilization](imagens/04-alarme-metrica.jpg)
![Limite de 70%](imagens/05-alarme-limite.jpg)

### 3. Configurei a notificação por e-mail (SNS)

Criei o tópico `AlarmeCPU-Instancia-igortoledo` e uma assinatura com protocolo **E-mail**, para receber o aviso quando o alarme disparar.

![Tópico SNS](imagens/06-topico-sns.jpg)
![Assinatura por e-mail](imagens/07-assinatura-email.jpg)

### 4. Habilitei o CloudTrail

- Criei a trilha `trilha-auditoria-igortoledo`, com os logs salvos em um novo bucket S3.
- Ativei a criptografia **SSE-KMS** com uma chave gerenciada pelo cliente (`alias/CloudTrailKey-igortoledo`).
- Registrei os **eventos de gerenciamento** de leitura e gravação, para rastrear criação, alteração e exclusão de recursos.

![Criação da trilha](imagens/08-trilha-cloudtrail.jpg)
![Eventos registrados](imagens/09-trilha-eventos.jpg)

### 5. Testei o alarme com stress-ng

Acessei a instância, atualizei os pacotes e instalei o **stress-ng**. Depois rodei `stress-ng --cpu 8 --timeout 600s --metrics` para forçar o uso de CPU por 10 minutos e verificar se o alarme e o e-mail funcionavam.

![Instalação do stress-ng](imagens/10-stress-ng-instalacao.jpg)
![Execução do stress-ng](imagens/11-stress-ng-execucao.jpg)

## O que aprendi

- O CloudWatch permite reagir automaticamente a métricas, como avisar quando a CPU passa de um limite.
- O SNS é uma forma simples de transformar um alarme em notificação.
- O CloudTrail dá rastreabilidade: quem fez o quê na conta, e quando.
- Gerar carga de propósito é um bom jeito de validar se o monitoramento funciona de verdade.

---

*Observação: nas imagens, o ID da conta AWS e o ARN do tópico foram borrados.*
