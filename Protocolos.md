## HTTP

> O HTTP é um protocolo de comunicação. A definição de comunicação é: "Comunicação consiste na emissão, transmissão e recepção de uma mensagem. Através de métodos convencionais ou não. Por meio da fala ou da escrita, por sinais, signos ou símbolos"

<br />

HTTP foi projetado para ser simples e legível por humanos. As mensagens podem ser lidas e entendidas. Utiliza uma estrutura bem definida, como verbos GET, POST ou substantivos como OPTIONS ou HEAD. A URL indica qual o recurso que deseja obter do servidor. O HEADER e o BODY são informações adicionais para o servidor processar a solicitação.

<br />

### Request

> A Request ou requisição traduzindo para o português, é o pedido que um cliente realiza ao servidor. Esse pedido contém uma série de dados que são usados para descrever exatamente o que o cliente precisa. Vamos pensar que um cliente precisa cadastrar um novo produto, ele deve passar todos os dados necessários para o cadastro acontecer de maneira correta, inclusive os dados que foram digitados pelo usuário em um formulário, no caso de uma aplicação web. No navegador toda vez que trocamos de página ou apertamos enter na barra de endereço uma nova request é feita. Independente se estamos apenas pedindo a exibição de uma página, cadastrando um novo recurso, atualizando ou excluindo.

<br />

* Method - É o método do HTTP. Abaixo há uma tabela com os métodos mais utilizados.
* Path - É o endereço do resource que deseja obter.
* Version of the protocol - Versão do protocolo HTTP. Atualmente o mais comum é o HTTP/1.1. Mas já há a versão 2 do HTTP. Inclusive o GRPC já suporta.
* Headers - Os headers entregam informações adicionais para o server.
* Body - É o conteúdo, geralmente é utilizado em conjunto com os verbos POST, PUT e PATCH.

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/182666201-6af405c0-20a1-4717-b8a6-7df1cd0b0789.png)

<br />

### Response

> O cliente envia uma Request (requisição) ao servidor. Essa requisição possui todas as informações acerca do que o cliente espera receber de volta. O servidor web ao receber essas informações precisa enviar uma resposta ao cliente, nesse ponto entra a Response. A Response (resposta) nada mais é do que a resposta que o servidor envia ao cliente. Essa resposta pode conter os dados que realmente o cliente esperava receber ou uma resposta informando que alguma coisa deu errado.

<br />

* Status Code - Código de status. O código de status é separado por categorias.<br />
2xx - Status de sucesso<br />
3xx - Categoria de redirecionamento<br />
4xx - Erro no Cliente<br />
5xx - Erro no server<br />
* Status Message - A frente do Status Code virá uma breve descrição do que significa o Status Code.
* Headers - Haverá informações para o Client, por exemplo o formato da resposta, se o conteúdo pode ser cacheado.
* Body - Opcionalmente, dependendo do tipo de request, haverá no body o conteúdo da resposta.

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/182666315-e7c7efc9-3831-4783-8eca-cf9e81ed8ff6.png)

<br /><br />

`Idempotência`

> Em matemática e ciência da computação, a idempotência é a propriedade que algumas operações têm de poderem ser aplicadas várias vezes sem que o valor do resultado se altere após a aplicação inicial. — Wikipedia

> Um método HTTP idempotente é um método HTTP que pode ser chamado muitas vezes sem resultados diferentes. Não importa se o método é chamado apenas uma vez ou dez vezes. O resultado deve ser o mesmo. Essencialmente, significa que o resultado de uma solicitação executada com sucesso é independente do número de vezes que ela é executada. Por exemplo, na aritmética, adicionar zero a um número é uma operação idempotente. — W3C

Obs.: Citando sobre métodos seguros e não seguros, seguros são aqueles que não alteram o estado da aplicação e não seguros que podem alterar. Se comparar com banco dados seriam método "transacionais".

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/182677906-d52edeb2-77df-4a40-9038-17f13e94ffb8.png)

<br /><br />

## SOAP

> SOAP (Simple Object Access Protocol) SOAP é um protocolo baseado em XML para troca de informações em um ambiente distribuído. É utilizado para troca de mensagens entre aplicativos distribuidos pela rede. Estes aplicativos, ou “Web services”, possuem uma interface de acesso simples e bem definida "comparado as tecnologias da época". 

Obs.: Apesar de parecer não tem ligação direta nenhuma entre SOA e SOAP, apenas a nomenclatura parecida.

<br /><br />
`Diagrama protocolo`
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182600356-c0cb38b4-d936-461b-8ebf-d03f38c012cc.png)
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182600378-7d3b8acb-db6d-4084-aa62-c14972c0379e.png)
<br /><br />

> Foi a primeira grande geração de integração após abertura das empresas para a internet, ainda utilizado em grandes empresas mas com sistema legados. Novas projetos dificilmente vão começar com o pensando de implementar o SOAP como padrão, por ser verboso, difícil implementar devido as características e definições do protocolo, e o volume/tamanho dos dados trafegados que acaba sendo grande por conta do XML.

## REST

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182678854-7e2b6d03-21dd-4e38-b1f3-58d82434470b.png)
<br /><br />

> REST é um estilo de arquitetura. Ele fornece padrões para a comunicação entre sistemas. REST não é um padrão exclusivo para HTTP. Na arquitetura REST, os clientes enviam solicitações para recuperar ou modificar recursos e os servidores enviam respostas para essas solicitações.


REST é o acrônimo de **RE**presentational **S**tate **T**ransfer. Esse padrão é descrito em seis restrições.

* Uniform Interface
* Stateless
* Cacheable
* Client-server
* Code on Demand (Opcional)

`Princípios do REST`

**Client-Server** - Separar as responsabilidade do frontend do backend. Esse é um conceito bem comum. Separar o front do back há ganhos significativos em testes, escalabilidade com reflexos até na organização dos times dentro da empresa.

**Stateless** - O servidor não mantém estado. Cada solicitação do client deve conter informações necessárias para o server entender a solicitação. O estado da sessão é mantido inteiramente no client.

**Cacheable**- A resposta de uma solicitação deve implicitamente ou explicitamente informar se o dado pode ser mantido em cache ou não.
O cache deve ser mantido e gerenciado pelo Client.

**Uniform interface** - Este principio é definido por quatro restrições:

* Identificar os recursos (URI)
* Manipular recursos através de representações (Verbos HTTP).
* Mensagens auto-descritivas, cada requisição deve conter informações suficientes para o server processar a informação.
* HATEOAS - Hypermedia As The Engine Of Application State. Esta restrição diz que a response deve conter links de conteúdos relacionados ao resource;

<br />

```json

{ 
  "userName": "bruno",
  "status":"Active",
  "links": [
    {"rel":"block", "href":"/users/10/block"},
    {"rel":"confirm-email", "href":"/users/10/confirm-email"}
  ]
}

```

<br />

**Layered system** - O sistema deve ter uma arquitetura em camadas. A camada acima não pode ver além da camada imediatamente abaixo dela.

**Code on demand (opcional)** - o REST permite que a funcionalidades do client seja estendida baixando e executando applets ou scripts.

<br />

`Documentação SWAGGER`

> Um dos sucessos pela adoção do rest, vem do conjunto de ferramentas para documentação [SWAGGER](https://swagger.io/) . 

O Swagger é um framework composto por diversas ferramentas que, independente da linguagem, auxilia a descrição, consumo e visualização de serviços de uma API REST. No framework Swagger, existem ferramentas para os seguintes tipos de tarefas a serem realizadas para o completo desenvolvimento da API de um serviço WEB: 

1) A especificação da API consiste em determinar os modelos de dados que serão entendidos pela API e as  funcionalidades presentes na mesma. Para cada funcionalidade, é preciso especificar o seu nome, os parâmetros que devem ser passados no momento de sua invocação e os valores que irão ser retornados aos usuários da API. Entre esta ferramentas, podemos citar o OpenAPI Specification.

2) Após especificar a API, o framework facilita sua implementação, com a ferramenta Swagger Codegen é possível montar o código inicial automaticamente nas principais linguagem de programação.

3) Os testes de API são extremamente importantes, pois ajudam a garantir o funcionamento, o desempenho e a confiabilidade da sua aplicação. O Swagger oferece ferramentas para teste manuais, automatizados e de desempenho 

4) Para auxiliar na utilização da API, o Swagger dispõe de ferramenta para deixar a visualização mais intuitiva, permitindo também que interajam com a API.

O Swagger permite criar a documentação da API de 3 formas:

1- Automaticamente: Simultaneamente ao desenvolvimento da API é gerada a documentação.

2- Manualmente: Permite ao desenvolvedor escrever livremente as especificações da API e as publicar posteriormente em seu próprio servidor.

3- Codegen: Converte todas as anotações contidas no código fonte das APIs REST em documentação.


<br /><br />


## SOAP x REST

![image](https://user-images.githubusercontent.com/20371636/182623642-0d76df96-76af-4d9a-a007-abbe1d17b9f5.png)


## GRAPHQL


## MENSAGERIAS

### FILA

### TÓPICO



Referencia

https://www.brunobrito.net.br/padrao-rest/

https://xuenqui.medium.com/idempot%C3%AAncia-uma-boa-pr%C3%A1tica-a-se-utilizar-em-servi%C3%A7os-rest-633c38f4d7c0