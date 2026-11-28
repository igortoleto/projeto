# Laboratório AWS: arquitetura Fan-Out com SNS, SQS e Lambda

**Serviços:** Amazon SNS, Amazon SQS, AWS Lambda, IAM, Amazon CloudWatch Logs
**Publicação original:** https://www.linkedin.com/feed/update/urn:li:activity:7485302608161779712/

## Objetivo

Montar uma arquitetura orientada a eventos para processar pedidos de um e-commerce em paralelo. Um único evento publicado no SNS é distribuído (fan-out) para várias funções Lambda: inventário, pagamento, notificação e análise de fraude.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

O pedido é publicado em um tópico SNS. O SNS entrega a mensagem para as Lambdas assinantes e para uma fila SQS de análise de fraude, que tem uma Dead-Letter Queue (DLQ) para mensagens com erro.

## O que eu fiz

### 1. Criei as filas de análise de fraude

- Primeiro criei a **DLQ**, a fila de segurança que guarda mensagens que falharam várias vezes. Assim nada se perde e dá para analisar o erro depois.
- Depois criei a **fila principal de análise de fraude** e configurei a DLQ como destino das mensagens que não forem processadas.

![DLQ](imagens/02-dlq-fraude.jpg)
![Fila principal](imagens/03-fila-fraude-config.jpg)
![Redirecionamento para a DLQ](imagens/04-fila-fraude-redrive.jpg)

### 2. Criei o tópico SNS

Criei o tópico `topico-pedidos-ecommerce-igortoledo`, tipo Padrão, que recebe os eventos de pedido.

![Tópico SNS](imagens/05-topico-sns.jpg)

### 3. Criei as roles IAM

- **Role genérica** para as Lambdas de inventário, pagamento e notificação, com a política `AWSLambdaBasicExecutionRole` para gravar logs no CloudWatch.
- **Role da Lambda de fraude**, com `AWSLambdaBasicExecutionRole` e `AmazonSQSFullAccess`, para a função conseguir consumir mensagens da fila.

![Role genérica](imagens/06-role-generica-entidade.jpg)
![Permissões da role genérica](imagens/07-role-generica-permissoes.jpg)
![Role de fraude](imagens/08-role-fraude-entidade.jpg)
![Permissões da role de fraude](imagens/09-role-fraude-permissoes.jpg)

### 4. Criei as funções Lambda

- `lambda-inventario`: em Python 3.12, recebe o evento do SNS e simula a atualização do estoque do pedido.
- `lambda-pagamento`: em Python 3.12, identifica o ID do pedido e o tipo de pagamento e simula o processamento.
- Também criei as Lambdas de notificação e de análise de fraude. Na de fraude, adicionei um **gatilho SQS** ligado à fila principal.

![Lambda inventário](imagens/10-lambda-inventario.jpg)
![Código da Lambda inventário](imagens/11-lambda-inventario-codigo.jpg)
![Lambda pagamento](imagens/12-lambda-pagamento.jpg)
![Código da Lambda pagamento](imagens/13-lambda-pagamento-codigo.jpg)
![Gatilho SQS](imagens/14-gatilho-sqs.jpg)

### 5. Criei as assinaturas com filtro

Cada assinatura do tópico tem uma **Subscription Filter Policy** baseada nos atributos da mensagem (`EventType`, `PaymentType` etc.). Assim, cada Lambda ou fila recebe só os eventos que interessam a ela.

![Assinatura com filtro](imagens/15-assinatura-filtro-1.jpg)
![Assinatura com filtro](imagens/16-assinatura-filtro-2.jpg)

### 6. Testei o fluxo

Publiquei uma mensagem no tópico com atributos como `EventType`, `OrderID`, `PaymentType`, `CustomerEmail` e `TransactionValue`. As quatro assinaturas estavam confirmadas, e os assinantes que batiam com os filtros receberam a mensagem. Validei o processamento pelos logs no CloudWatch.

![Publicação de teste](imagens/17-publicacao-teste.jpg)

## O que aprendi

- Com fan-out, um único evento dispara vários processamentos em paralelo, sem um serviço depender do outro.
- Políticas de filtro evitam que cada consumidor receba mensagens que não são dele.
- A DLQ protege contra perda de mensagens e ajuda a investigar falhas.
- Cada função deve ter só as permissões de que precisa.

---

*Observação: nas imagens, o ID da conta AWS e os ARNs foram borrados.*
