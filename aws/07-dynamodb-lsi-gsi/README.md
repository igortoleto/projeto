# Laboratório AWS: DynamoDB com índices LSI e GSI

**Serviços:** Amazon DynamoDB, AWS CLI, AWS CloudShell
**Publicação original:** https://www.linkedin.com/posts/toledoigor_lab-aws-dynamodb-lsi-e-gsi-tecnologias-ugcPost-7471214416684826624-Yv5u/

## Objetivo

Modelar uma tabela NoSQL de pedidos no DynamoDB e comparar o desempenho de consultas com **Scan**, **Query** e índices secundários (**LSI** e **GSI**).

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

## O que eu fiz

### 1. Criei a tabela

Criei a tabela `Pedido-igortoledo` com:

- chave de partição **ID do Usuário** (String);
- chave de classificação **Data do Pedido** (String);
- classe DynamoDB Standard e capacidade provisionada.

![Chaves da tabela](imagens/02-tabela-chaves.jpg)
![Capacidade](imagens/03-tabela-capacidade.jpg)
![Primeira consulta](imagens/04-consulta-inicial.jpg)

### 2. Inseri dados

- Criei um item manualmente com atributos de vários tipos: String, Number, **Map** (endereço com rua, bairro, cidade, estado e número) e **List** (tags).
- Importei vários pedidos em lote pelo **CloudShell**, usando o arquivo `pedidos_import.json` no formato do DynamoDB e a AWS CLI.

![Criação de item](imagens/05-criacao-item.jpg)
![Importação via JSON](imagens/06-importacao-json.jpg)

### 3. Comparei Scan, LSI e GSI

| Consulta | Como funciona | Resultado |
|---|---|---|
| **Scan** buscando pedidos do usuário U001 | Lê a tabela inteira e só depois aplica o filtro | Leu 26 registros para devolver 3: eficiência de **11,54%** |
| **Query no LSI** (`ID do Usuário` + `Status`), filtrando ValorTotal ≥ 80 | Usa o índice para ir direto aos itens do usuário | Analisa bem menos dados que o Scan |
| **Query no GSI** `GSI-Status-ValorTotal`, buscando Status "Entregue" e ValorTotal ≥ 60 | Consulta por atributos que não são a chave principal da tabela | Eficiência de **100%** |

![Scan](imagens/07-scan.jpg)
![Consulta no LSI](imagens/08-consulta-lsi.jpg)
![Consulta no GSI](imagens/09-consulta-gsi.jpg)

## O que aprendi

- O **Scan** percorre todos os registros, então é lento e caro para consultas frequentes.
- A **Query** usa as chaves da tabela ou de um índice e encontra os dados muito mais rápido.
- O **LSI** mantém a mesma chave de partição e oferece outra chave de classificação.
- O **GSI** permite consultar por atributos totalmente diferentes, sem mudar a estrutura da tabela.
- Planejar bem as chaves e os índices é essencial para desempenho e custo no DynamoDB.

![Conclusão](imagens/10-conclusao.jpg)
