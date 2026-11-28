# Laboratório AWS: mensageria com SNS, SQS e Dead-Letter Queue

**Serviços:** Amazon SNS, Amazon SQS
**Publicação original:** https://www.linkedin.com/posts/toledoigor_aws-cloudcomputing-amazonsqs-ugcPost-7465398874778718208-XkIY/

## Objetivo

Montar a comunicação entre microsserviços com SNS e SQS e usar uma Dead-Letter Queue (DLQ) para não perder mensagens que falham no processamento.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

Uma mensagem publicada no tópico SNS vai para a fila SQS principal. Se falhar no processamento várias vezes, ela é movida para a DLQ.

## O que eu fiz

### 1. Criei a DLQ

Criei a fila `minha-dlq-lab-igortoledo-20260125`, do tipo Standard, com as configurações padrão. Ela guarda as mensagens que falharam várias vezes.

![Fila DLQ](imagens/02-fila-dlq.jpg)

### 2. Criei a fila principal

Criei a fila `minha-fila-principal-lab-igortoledo-20260125`, também Standard, habilitei a DLQ usando o ARN da fila anterior e defini o **número máximo de recebimentos como 3**. Se uma mensagem falhar três vezes, ela vai automaticamente para a DLQ.

![Fila principal](imagens/03-fila-principal.jpg)

### 3. Criei o tópico SNS

Criei o tópico `meu-topico-lab-igortoledo-20260125`, tipo Standard, e copiei o ARN para usar nas próximas etapas.

![Tópico SNS](imagens/04-topico-sns.jpg)

### 4. Liguei o SNS ao SQS

- Criei uma **assinatura** no tópico com o protocolo **Amazon SQS**, apontando para a fila principal. Deixei a entrega de mensagem bruta desabilitada para ver a estrutura completa da mensagem do SNS.
- Editei a **política de acesso** da fila principal em JSON, informando o ID da conta e os ARNs da fila e do tópico, para permitir que o SNS envie mensagens para a fila.

![Assinatura](imagens/05-assinatura.jpg)
![Política e mensagem](imagens/06-politica-e-mensagem.jpg)

### 5. Testei o envio e a DLQ

- Publiquei no tópico uma mensagem simulando a criação de um pedido e confirmei que ela chegou na fila principal.
- Para testar a DLQ, recebi a mensagem sem excluí-la. A cada nova leitura, depois do tempo limite de visibilidade, o contador de recebimentos aumentava.
- Ao passar de 3 tentativas, a mensagem saiu da fila principal e foi para a DLQ, onde ficou guardada para análise.

![Teste da DLQ](imagens/07-teste-dlq.jpg)

## O que aprendi

- SNS e SQS juntos permitem uma arquitetura desacoplada: quem publica não precisa saber quem consome.
- A fila precisa de uma política de acesso que autorize o tópico SNS a enviar mensagens.
- A DLQ evita perda de mensagens e facilita a análise de erros.

---

*Observação: nas imagens, o ID da conta AWS e os ARNs foram borrados.*
