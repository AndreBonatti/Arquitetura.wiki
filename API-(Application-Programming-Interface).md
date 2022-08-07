## APIs

> A sigla API deriva da expressão inglesa Application Programming Interface, que traduzida para o português significa: interface de programação de aplicação. 

Nada mais é do que um conjunto de normas, ou seja, um contrato definido entre ambos os sistemas para facilitar a comunicação entre o usuário e o software. Por meio delas é possível obter e enviar dados de uma maneira ágil, simples e segura.

Tipos de API:

Públicas
Como o próprio nome já diz, as APIs públicas ou abertas ficam disponíveis para todos os usuários que desejarem acessar um sistema.

Privadas
As APIs internas, também conhecidas como APIs privadas, limitam o seu uso apenas para pessoas autorizadas. Esta interface dá acesso a sistemas e dados internos, e são mais utilizadas em ambientes empresariais para estimular a produtividade, integrar diferentes departamentos e aumentar a comunicação interna.

Parceiros
Usadas para facilitar a integração e a comunicação entre parceiros de negócios, as principais vantagens de usar essas APIs são: mais chance de expandir o negócio por meio de parcerias, mais controle sobre quem utiliza o sistema, assim como elevar o nível de sistemas existentes e monetizar os dados adquiridos.

Compostas
As APIs compostas combinam várias informações e sistemas, e são mais usadas em arquiteturas de microsserviços, onde o usuário terá acesso a diferentes dados para executar uma tarefa. O uso dessas APIs pode auxiliar na redução da carga horária de colaboradores e, inclusive, melhorar a performance do aplicativo.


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

## RPC

> O RPC (Remote Procedure Call) define um protocolo para execução remota de procedures em computadores ligados em rede. O protocolo RPC pode ser implementado sobre diferentes protocolos de transporte. Não cabe ao RPC especificar como a mensagem é enviada de um processo para outro, mas somente especificá-la (com XDR) e interpretá-la. A sua implementação depende, portanto, de sobre qual protocolo de transporte vai operar.

O modelo de Chamada Remota de Procedimento é similar ao modelo de chamadas locais de procedimentos, no qual a rotina que invoca o procedimento coloca os argumentos em uma área de memória bem conhecida e transfere o controle para o procedimento em execução, que lê os argumentos e os processa. Em algum momento, a rotina retoma o controle, extraindo o resultado da execução de uma área bem conhecida da memória. Após isso, a rotina prossegue com a execução normal.

No modelo RPC, o processo de invocação ocorre de maneira similar. Uma Thread é responsável pelo controle de dois processos: invocador e servidor. O processo invocador primeiro manda uma mensagem para o processo servidor e aguarda (autobloqueia) uma mensagem de resposta. A mensagem de invocação contém os parâmetros do procedimento e a mensagem de resposta contém o resultado da execução do procedimento. Uma vez que a mensagem de resposta é recebida, os resultados da execução do procedimento são coletados e a execução do invocador prossegue.

Do lado do servidor, um processo permanece em espera até a chegada de uma mensagem de invocação. Quando uma mensagem de invocação é recebida, o servidor extrai os parâmetros, processa-os e produz os resultados, que são enviados na mensagem de resposta. O servidor, então, volta a esperar por uma nova mensagem de invocação.

Uma chamada remota de procedimento difere das chamadas locais em alguns pontos:

* Tratamento de erros: falhas do servidor ou da rede devem ser tratadas.
* Variáveis globais e efeitos colaterais: Uma vez que o servidor não possui acesso ao espaço de endereços do cliente, argumentos protegidos não podem ser passados como variáveis globais ou retornados.
* Desempenho: chamadas remotas geralmente operam a velocidades inferiores em uma ou mais ordens de grandeza em relação às chamadas locais.
* Autenticação: uma vez que chamadas remotas de procedimento podem ser transportadas em redes sem segurança, autenticação pode ser necessário.

Do lado do servidor, um processo permanece em espera até a chegada de uma mensagem de invocação. Quando uma mensagem de invocação é recebida, o servidor extrai os parâmetros, processa-os e produz os resultados, que são enviados na mensagem de resposta. O servidor, então, volta a esperar por uma nova mensagem de invocação.

`Implementações:`

* CORBA — padrão RPC independente de plataforma
* Sun RPC — RPC para as plataformas Unix e Linux
* DCOM — RPC para Windows
* RMI — RPC para Java
* SOAP — padrão RPC para web service
* gRPC — Google Remote Procedure Call

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/183304263-8fc17d62-d4f6-4307-a24f-b89749694443.png)
<br /><br />

## SOAP

> SOAP (Simple Object Access Protocol) SOAP é um protocolo baseado em XML para troca de informações em um ambiente distribuído. É utilizado para troca de mensagens entre aplicativos distribuidos pela rede. Estes aplicativos, ou “Web services”, possuem uma interface de acesso simples e bem definida "comparado as tecnologias da época". 

Obs.: Apesar de parecer não tem ligação direta nenhuma entre SOA e SOAP, apenas a nomenclatura parecida.

As especificações de serviço web comuns incluem:

* Segurança de serviços web (WS-Security): padroniza como as mensagens são protegidas e transferidas por meio de identificadores exclusivos chamados de tokens.
* WS-ReliableMessaging: padroniza o processamento de erros entre as mensagens transferidas por uma infraestrutura de TI não confiável.
* Endereçamento de serviços web (WS-Addressing): empacota informações de roteamento como metadados em cabeçalhos SOAP, em vez de armazená-las em camadas mais a fundo na rede.
* Linguagem de descrição de serviços web (WSDL): descreve a atividade de um serviço web e onde ele é iniciado e finalizado.

<br /><br />
`Diagrama protocolo`
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182600356-c0cb38b4-d936-461b-8ebf-d03f38c012cc.png)
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182600378-7d3b8acb-db6d-4084-aa62-c14972c0379e.png)
<br /><br />

> Foi a primeira grande geração de integração após abertura das empresas para a internet, ainda utilizado em grandes empresas mas com sistema legados. Novas projetos dificilmente vão começar com o pensando de implementar o SOAP como padrão, por ser verboso, difícil implementar devido as características e definições do protocolo, e o volume/tamanho dos dados trafegados que acaba sendo grande por conta do XML.

## REST

![image](https://user-images.githubusercontent.com/20371636/182678854-7e2b6d03-21dd-4e38-b1f3-58d82434470b.png)
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182859172-315a84ad-f8f5-48e4-b595-6b7e11b5856d.png)
<br /><br />

> REST é um estilo de arquitetura. Ele fornece padrões para a comunicação entre sistemas. REST não é um padrão exclusivo para HTTP. Na arquitetura REST, os clientes enviam solicitações para recuperar ou modificar recursos e os servidores enviam respostas para essas solicitações. Suporta diversos formatos de entrada ou saída de dados na especificação rest como: HTML, XML, texto simples e JSON, o mais comum e utilizado é o json.
<br />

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

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/182856913-eca1b4ac-6d8d-41df-b1b7-12da14cb8a96.png)
<br /><br />

![image](https://user-images.githubusercontent.com/20371636/182858638-c4be264d-a2b5-41a6-bc8a-fef0181e4a70.png)
<br /><br />

## GRAPHQL

GraphQL se refere a uma linguagem de consulta e tempo de execução para interfaces de programação de aplicativos, conhecidas por fornecer aos usuários os dados precisos que procuram. GraphQL permite que os desenvolvedores criem APIs flexíveis e rápidas e pode ser implantado em um ambiente de desenvolvimento integrado conhecido como GraphiQL. GraphQL é amplamente considerado uma alternativa viável ao REST. Os desenvolvedores que usam GraphQL podem criar solicitações capazes de buscar dados de várias fontes em uma chamada de API.

Os usuários do GraphQL podem adicionar ou remover campos em uma API sem fazer nenhuma alteração nas consultas existentes. Os usuários podem usar seus métodos de desenvolvimento de API escolhidos e confiar no GraphQL para manter a funcionalidade desejada para os clientes.

Arqutitetura:

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182850372-5df733ea-8123-488a-968f-028fdcdf7b30.png)
<br /><br />

Abordagens de uso, BFF (back for front), com integração com outros sistemas em rest:

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182875355-43f846b7-39da-40a9-98ae-b588821926be.png)
<br /><br />


## GraphQL x REST 

Diferenças:

`Códigos de status HTTP`
O código de status comum para cada solicitação, erro ou sucesso GraphQL é 200. É bastante diferente das APIs REST, onde diferentes códigos de status apontam para diferentes respostas, ou seja, 200, 400 e 401 representam sucesso, solicitação incorreta e não autorizado, respectivamente.

`Monitoramento`
O monitoramento é mais conveniente com códigos de status HTTP e APIs REST. Executar uma verificação de saúde em um determinado endpoint dá aos usuários uma ideia do status do tempo de atividade da API. Por exemplo, um código de status 200 significa que uma API está em execução. Isso é um grande contraste com o GraphQL, já que a análise do corpo de resposta deve ser realizada por meio de uma ferramenta de monitoramento para detectar possíveis erros que estão sendo retornados.

`Cache`
Na API REST, é possível armazenar em cache todos os terminais GET do lado do servidor com uma rede de entrega de conteúdo. Os endpoints são armazenados em cache por navegadores e marcados para chamadas regulares no futuro. GraphQL não é compatível com as especificações HTTP e é disponibilizado por meio de um único terminal. Como resultado, as consultas não são armazenadas em cache de maneira semelhante às APIs REST.

`Schema`
APIs REST não dependem de sistemas de tipo de um esquema. Por outro lado, GraphQL usa um sistema de tipos para criar definições de API. Os campos mapeados para tipos definem um esquema, que é um acordo de classificação entre cliente e servidor.

<br />

  | GraphQL | REST
-- | -- | --
Tecnologia | Nova | Madura
Ideal para | Apps maiores | Apps pequenos e medios
Arquitetura | Arquitetura orientada para o cliente | Arquitetura baseada em servidor
Operacoes | Mutation, query, subscription | CRUD
Vantagens | Sem overfetching | Os dados não estão vinculados a recursos ou métodos
Tipo de organização | Schema | Endpoints
Data fetching | Chamada de API única para busca de dados específicos | Várias chamadas de API com dados fixos
Comunidade | Crescendo | Grande
Performance | Desempenho rápido | Mais tempo necessário para várias chamadas
Velocidade de desenvolvimento | Desenvolvimento rápido | Desempenho lento
Complexidade de aprendizagem | Alta | Baixa
Autodocumentado | Sim | Nao
Opção de upload de arquivo | Nao | Sim
Opção de cache da web | Só com bibliotecas | Sim
Estabilidade | Menos erros, validação automática e verificação de tipo | Mais adequado para consultas complexas

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182875058-d0877a78-753b-48b2-bfd0-bae54140d6a9.png)
<br /><br />

## Comparação entre arquiteturas de API

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182850850-1c1059d1-80d6-42f5-a840-d0a198408350.png)
<br /><br />


Referencia

https://www.brunobrito.net.br/padrao-rest/

https://xuenqui.medium.com/idempot%C3%AAncia-uma-boa-pr%C3%A1tica-a-se-utilizar-em-servi%C3%A7os-rest-633c38f4d7c0

http://www2.decom.ufop.br/terralab/documentando-sua-api-rest-com-swagger/

https://blog.back4app.com/pt/graphql-vs-rest-quais-sao-as-diferencas/

https://alisonmiazaki.medium.com/graphql-rest-rpc-e-soap-79a361e1a59e

http://penta2.ufrgs.br/rc952/trab1/rpc.html

https://pt.wikipedia.org/wiki/Chamada_de_procedimento_remoto

https://kenzie.com.br/blog/o-que-e-api

https://jelvix.com/blog/rest-vs-soap