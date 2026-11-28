# Laboratório AWS: S3 com versionamento, ciclo de vida, URLs pré-assinadas e logs de acesso

**Serviços:** Amazon S3, S3 Glacier Instant Retrieval
**Publicação original:** https://www.linkedin.com/posts/toledoigor_aws-amazons3-cloudcomputing-ugcPost-7473528595533946880-aNWt/

## Objetivo

Explorar recursos do S3 para armazenamento seguro, controle de versões, redução de custos e auditoria de acessos.

## Arquitetura

![Arquitetura](imagens/01-arquitetura.jpg)

Um bucket principal guarda os arquivos, e um segundo bucket recebe os logs de acesso do primeiro.

## O que eu fiz

### 1. Criei o bucket e enviei um arquivo

Criei o bucket `bucket-edn-igortoledo` seguindo as boas práticas (ACLs desabilitadas) e subi um arquivo de texto com o conteúdo "Versão 1".

![Criação do bucket](imagens/02-criacao-bucket.jpg)
![Upload do objeto](imagens/03-upload-objeto.jpg)

### 2. Ativei e testei o versionamento

- Ativei o **versionamento** no bucket.
- Alterei o arquivo no meu computador para "Versão 2" e subi de novo.
- O S3 passou a mostrar as duas versões do mesmo arquivo.
- Para restaurar, baixei a versão anterior e enviei de novo para o bucket.

![Ativando versionamento](imagens/04-ativando-versionamento.jpg)
![Arquivo alterado](imagens/05-versao-2-local.jpg)
![Upload da versão 2](imagens/06-upload-versao-2.jpg)
![Versões do objeto](imagens/07-versoes-do-objeto.jpg)
![Restaurando a versão anterior](imagens/08-restaurando-versao.jpg)

### 3. Criei uma regra de ciclo de vida

Criei a regra `MoverParaGlacierApos30Dias`, aplicada a todos os objetos do bucket:

- após **30 dias**, os objetos vão para a classe **S3 Glacier Instant Retrieval**, que é mais barata;
- após **31 dias**, os objetos expiram.

![Regra de ciclo de vida](imagens/09-ciclo-de-vida-regra.jpg)
![Transição e expiração](imagens/10-ciclo-de-vida-transicao.jpg)

### 4. Gerei uma URL pré-assinada

Criei uma URL pré-assinada válida por **1 minuto**. Durante esse tempo o arquivo abriu no navegador. Depois, o acesso foi negado com o erro "Request has expired", sem precisar deixar o bucket público.

![URL pré-assinada](imagens/11-url-pre-assinada.jpg)
![URL expirada](imagens/12-url-expirada.jpg)

### 5. Configurei os logs de acesso

Criei um segundo bucket, `s3-access-logs-igortoledo`, e habilitei o **registro em log de acesso ao servidor** no bucket principal. Depois de enviar um arquivo, o registro apareceu no bucket de logs em cerca de 1 hora.

![Configuração dos logs](imagens/13-logs-acesso-config.jpg)
![Registro de log gerado](imagens/14-logs-acesso-registro.jpg)

## O que aprendi

- O versionamento protege contra alterações e exclusões acidentais.
- Regras de ciclo de vida reduzem custos movendo dados para classes de armazenamento mais baratas.
- URLs pré-assinadas permitem compartilhar arquivos por tempo limitado sem deixar o bucket público.
- Logs de acesso dão rastreabilidade e ajudam na governança dos dados.

---

*Observação: nas imagens, a URL pré-assinada e os identificadores da requisição foram borrados.*
