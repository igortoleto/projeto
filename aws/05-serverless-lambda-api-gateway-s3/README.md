# Laboratório AWS: jogo de adivinhação serverless (Lambda, API Gateway e S3)

**Serviços:** AWS Lambda, Amazon API Gateway (HTTP API), Amazon S3, Amazon CloudWatch
**Linguagem:** Python 3.13
**Publicação original:** https://www.linkedin.com/posts/toledoigor_aws-cloudcomputing-serverless-ugcPost-7477125483017646080-VLLl/

## Objetivo

Construir uma aplicação 100% serverless: um jogo em que o usuário tenta adivinhar um número de 1 a 10.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

O site fica hospedado no S3. Ele chama uma API no API Gateway, que executa a função Lambda com a lógica do jogo.

## O que eu fiz

### 1. Criei a função Lambda

Criei a função `LambdaGame-igortoledo` em Python, subi o código em `.zip` e implementei a lógica:

- sorteia um número de 1 a 10 com `random.randint`;
- lê o palpite enviado na URL (`queryStringParameters`);
- responde se o número é maior, menor ou se o usuário acertou.

![Criação da Lambda](imagens/02-lambda-criacao.jpg)
![Upload do código](imagens/03-lambda-upload-zip.jpg)
![Código da Lambda](imagens/04-lambda-codigo.jpg)

### 2. Criei a API no API Gateway

- Criei uma **HTTP API** (`Api-igortoledo`) integrada à Lambda.
- Rota `GET /jogo` apontando para a função.
- Estágio `prod` com implantação automática.
- Configurei **CORS** (origem `*`, método `GET`, cabeçalho `content-type`) para o site conseguir chamar a API.
- Ativei os logs no CloudWatch para acompanhar as requisições.

![Integração com a Lambda](imagens/05-api-integracao.jpg)
![Rotas](imagens/06-api-rotas.jpg)
![Estágios](imagens/07-api-estagios.jpg)
![Detalhes da API](imagens/08-api-detalhes.jpg)
![CORS](imagens/09-api-cors.jpg)

### 3. Hospedei o site no S3

- Criei o bucket `3-website-igortoledo` e subi o `index.html`.
- Adicionei uma política de bucket liberando `s3:GetObject` publicamente, para o site poder ser acessado.

![Criação do bucket](imagens/10-s3-bucket.jpg)
![Upload do site](imagens/11-s3-upload.jpg)
![Política do bucket](imagens/12-s3-politica.jpg)

### 4. Testei o jogo

Abri o site pelo endpoint do S3, digitei um palpite e a resposta veio da Lambda pela API.

![Tela inicial](imagens/13-jogo-tela-inicial.jpg)
![Resultado](imagens/14-jogo-resultado.jpg)

## O que aprendi

- Dá para montar uma aplicação inteira sem gerenciar servidores, pagando só pelo uso.
- O API Gateway é a ponte entre o frontend e a Lambda.
- Sem CORS configurado, o navegador bloqueia a chamada do site para a API.
- Para hospedar um site estático no S3, o bucket precisa de uma política que permita a leitura pública.

---

*Observação: nas imagens, o ID da conta AWS, o e-mail e os ARNs foram borrados.*
