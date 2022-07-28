`Conceitos de Arquitetura e planejamento de software`

## Domain Driver Design - DDD | “VISÃO GESTÃO” (Eric Evans)

O conceito de DDD é uma abordagem de modelagem de software que segue um conjunto de práticas com objetivo de facilitar a implementação de complexas regras e processos de negócios que tratamos como domínio.

### Os 3 princípios do DDD

**O que é domínio?**
Domínio é o coração do negócio em que você está trabalhando. É baseado em um conjunto de ideias, conhecimento e processos de negócio. É a razão de o negócio existir. Sem o domínio todo o sistema, todos os processos auxiliares, não servirá para nada. Se uma empresa existe, é porque ela tem um core business e, normalmente, esse core business é composto pelo domínio principal.
Resumindo, sempre que se falar em domínio, estaremos falando da razão daquele software existir. Sem aquele ponto principal, não há razão para o desenvolvimento do software.

**Exploração de Modelos e Formas Criativas**
Quando falamos em DDD — Domain Driven Design, não falamos apenas em desenvolver um software, mas sim em entender a modelagem do projeto como um todo. Se você não souber modelar o software, não conseguirá fazê-lo crescer e ser mantido a médio e longo prazo.
O DDD preza que a equipe de desenvolvimento faça parte do processo, entendendo o negócio e todos os seus modelos nos diferentes ângulos e não somente participando de reuniões com especialistas.
Fazendo um relacionamento com o mundo dos serviços, o novo perfil dos desenvolvedores faz com que o time participe de todo o processo, desde o levantamento de requisitos até o contato com o Domain Expert. Antigamente apenas o codificava.
Suponha que você irá desenvolver um ERP, um sistema bem grande, que tenha diversas áreas e contextos. Quando esse sistema começa a crescer, pode ficar impossível mantê-lo, não necessariamente devido ao código, mas sim pelo fato de não saber mais a relação de uma entidade com a outra, de um ponto com o outro e suas relações de negócio.

**Linguagem Ubíqua**
Um dos pontos importantes do DDD, onde 99% das pessoas acabam ignorando, que é falar e extrair a linguagem Ubíqua. A Linguagem Ubíqua é a linguagem falada no dia a dia, no contexto da empresa. É a linguagem que utiliza as terminologias da realidade do negócio.
Num sistema de gestão empresarial ERP, tem que se dominar as termologias utilizada B2B, B2C, brainstorm, marketing, público alvo, etc. As vezes cada área interna da empresa, tem suas próprias termologias, e ou falar uma palavra que tenha significados ou objetivos diferentes em determinadas áreas, como meta, na venda pode ser mensurado em valor monetário e na marketing captação de clientes novos “leads” para fechar negócio. Ou cliente para área de TI são todos que tem acesso aos sistemas, cliente para os demais funcionários são quem traz dinheiro a empresa, compra seus produtos ou serviços.
São termos que você, desenvolvedor, ignora e é fundamental conhecê-los, pois a falta de entendimento dessa terminologia do dia a dia é o primeiro passo para o software dar errado.

**O contexto é tudo quando falamos em DDD**
Podemos falar do termo usuário. Alguns entenderão como alguém logado no sistema. Outros poderão chamar de cliente e ainda terão aqueles que entenderão como qualquer aplicação que se conecta com o sistema.
Veja que utilizamos a mesma palavra com significados diferentes e não estão errados. Esse termo terá um significado diferente, dependendo de cada negócio ou realidade empresarial. Por esse motivo é importante extrair essa linguagem Ubíqua. O time de desenvolvimento falará diretamente com o Domain Expert, que é a pessoa que trabalha na empresa e conhece o negócio, utiliza seus sistemas e opera muitas vezes seus processos.

### Exemplo prático

**Linguagem Ubíqua**
A ideia principal é você fazer a ligação da Linguagem Ubíqua entre os Experts no Negócio e a equipe desenvolvimento. Quando eles conseguem definir quais são os termos que eles mais irão utilizar, essa extração fará toda a diferença no processo de desenvolvimento e comunicação na aplicação. Quando utilizamos a Linguagem Ubíqua é muito importante que esteja tudo organizado e extraído.
Iniciaremos trazendo um exemplo de glossário do projeto que iremos simular aqui. O grande ponto é que existem diversas maneiras de você criar esse glossário. Alguns criam um documento no docs, outros fazem uma planilha no excel, criam uma página na intranet, enfim, o importante é criar este documento que será utilizado na interação com o Domain Expert e até para codificar, evitando qualquer problema de comunicação.
As palavras abaixo, isoladas, podem ter diferentes significados e até podemos utilizar alguns sinônimos. Por isso a importância da Linguagem Ubíqua, que coloca o preto no branco. Por isso a importância da Linguagem Ubíqua, que coloca o preto no branco. A ideia é fazermos uma modelagem de uma mini ERP.

**Glossário** 

**Contrato**: É um documento formal assinado entre a Organização e seus clientes e/ou Fornecedores que estabelece regras de responsabilidades entre as partes para a execução dos serviços, sob condições previamente determinadas.

**Empresa**: É uma organização que realiza atividades econômicas com finalidades comerciais, por meio da produção e venda de bens ou serviços.

**ERP**: (Enterprise Resource Planning) É um conjunto de módulos e sistemas de informação integrados de Gestão Empresarial, que registram todos os processos de uma Organização.

**Gestão**: Nada mais é que o gerenciamento ou administração, onde existe uma instituição, uma empresa, uma entidade social de pessoas ou um conjunto de dados a serem geridos ou administrados.

**Gestão da Informação**: A Gestão da Informação é um processo que consiste nas atividades de busca, identificação, classificação, processamento, armazenamento e disseminação de informações.

**Nota Fiscal**: É um documento oficial que registra as vendas da sua empresa. Sempre que você recebe algum pagamento, é preciso que você emita uma NF para o seu cliente.

**Usuário**: São colaboradores que utilizam o sistema em suas atividades de trabalho.

**Vantagem Competitiva**: Fatores, características ou qualidades, que possibilitam a uma empresa que supere seus concorrentes.

**Imposto**: É o tributo cuja obrigação tem por fato gerador uma situação independente de qualquer atividade estatal específica, relativa ao contribuinte.

**Bounded Contexts**

Os Bounded Contexts ou contextos delimitados. Cada contexto possui suas responsabilidades claramente definidas que por sua vez pode ter sua própria linguagem Ubíqua. A utilização de histórias e levantamento do escopo do projeto com o Domain Expert auxilia no processo de delimitação de contexto.

* Cria uma conta para acessar o sistema
* Faz o login
* Seleciona o plano e realiza a assinatura
* Cria um cadastro da empresa
* Cria um perfil de acesso de usuário 
* Navega pelos produtos ou serviços da empresa
* Cria uma nota fiscal
* Finaliza a venda
* Emite os impostos

**Modelagem Estratégica**

A Modelagem Estratégica é a definição dos contextos que utilizaremos no sistema.
 
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181244945-eb9fdd5b-7dff-48e1-ac80-8decb6816d03.png)
<br /><br />

Os itens acima são contextos delimitados, que têm as suas regras, suas operações e muitas vezes a sua própria Linguagem Ubíqua. Perceba que os itens estão separados por cor e estão relacionados.
Autenticação e Autorização nos sistemas é a garantia de segurança entre todos os sistemas inclusiva de infraestrutura, então todos os sistemas periféricos acabam passando nele para funcionar corretamente.
O core principal de um ERP é a compra de insumos, a venda (produto/serviço), a disponibilização em um catálogo, para seus clientes consumirem, foi colocado essas divisões macros, que podem ser aprofundados por áreas e divididos conforme necessidade do negócio.
Temos áreas genéricas, onde podemos compartilhar com outros serviços, terceirizar através de integração. Nela temos a logística, pagamento (gateways), pedido interno (site/aplicativo), pedido externo (marketplace), cliente podendo compartilhar os cadastros para não haver várias redundâncias.
Por último ficou com uma parte mais técnica, onde acaba fazendo o monitoramento dos serviços e centralização, uma parte mais reativa da TI, muito usado no conceito cloud, para aumento ou redução de carga de trabalho e alertas de limites, para não haver colapsos nos serviços e garantir disponibilidade.

**Context Map**
 
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181244991-b76e36da-ab2f-424e-b010-f40feab3db6f.png)
<br /><br />

Observando o Context Map que organizamos, concluímos que o DDD é uma questão de relacionamento e de entendimento de linguagem ubíqua, assim como o funcionamento dos contextos e seus relacionamentos.

**Arquitetura Contextual**
A partir do momento que temos o Context Map definido, podemos avançar para a arquitetura, que já é uma forma mais técnica de entendimento.
 
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181245022-7f5991a3-0910-41fd-8a95-e118e99f03bd.png)
<br /><br />

É importante observar que começa ficar mais claro a forma que estamos arquitetando a aplicação. Qualquer pessoa que visualizar, terá uma visão macro do sistema e saberá como cada contexto será tratado.
Depois de ter entendido a linguagem ubíqua, a delimitação dos contextos, ter tido um exemplo de mapa de contexto e a arquitetura contextual da aplicação, começaremos a falar sobre os pontos de implementação. Vale ressaltar que muitas pessoas começam a trabalhar com DDD desse passo em diante, ignorando todos os passos anteriores, o que não é correto.

## Clean Architecture / Clean Code | “VISÃO SOFTWARE” (Robert Cecil Martin)

A Clean Architecture foi criada por Robert C. Martin e promovida em seu livro Clean Architecture: A Craftsman’s Guide to Software Structure. Assim como outras filosofias de design de software, a Clean Architecture tenta fornecer uma metodologia a ser usado na codificação, a fim de facilitar o desenvolvimento códigos, permitir uma melhor manutenção, atualização e menos dependências. Um objetivo importante é organizar o código de forma que encapsule a lógica de negócios, mas mantenha-o separado do mecanismo de entrega.
As vantagens de utilizar uma arquitetura em camadas são muitas, porém podemos pontuar algumas:

**Testável**. As regras de negócios podem ser testadas sem a interface do usuário, banco de dados, servidor ou qualquer outro elemento externo.

**Independente da interface do usuário**. A interface do usuário pode mudar facilmente, sem alterar o restante do sistema. Uma UI da Web pode ser substituída por uma UI do console, por exemplo, sem alterar as regras de negócios.

**Independente de banco de dados**. Você pode trocar o Oracle ou SQL Server, por Mongo, BigTable, CouchDB ou qualquer outro. Suas regras de negócios não estão vinculadas ao banco de dados.

**Independente de qualquer agente externo**. Na verdade, suas regras de negócios simplesmente não sabem nada sobre o mundo exterior, não estão ligadas a nenhum Framework.

**Descomplicando**
Uma solução arquitetural dessas se mostra muito eficiente, porém para cada bônus há um ônus, na prática a criação de um modelo estrutural desse porte mostra-se um trabalho e tanto no início, ainda mais com as aplicações se reduzindo cada vez mais a níveis de micro serviços. Também não podemos permitir que qualquer aplicação seja construída sem o mínimo de estrutura e respeito aos princípios do SOLID.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181245233-e0a6d3e4-53fc-491d-bc8b-1641a809488c.png)
<br /><br />

Modelo design comum pastas utilizados por desenvolvedores.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181245256-904ac47c-0360-463d-b5c4-ea94137bdad6.png)
<br /><br /> 

Custos grandes de acoplamento, onde a lógica de business pode estar em várias partes do código se tornando de difícil legibilidade e alto custo de manutenibilidade.

## Hexagonal Architecture “VISÃO SOFTWARE” (Alistair Cockburn)

O conceito de Arquitetura Hexagonal foi proposto por Alistair Cockburn, em meados dos anos 90. Os objetivos de uma Arquitetura Hexagonal tem pontos parecidos com os de uma Arquitetura Limpa, a ideia é construir sistemas que favorecem reusabilidade de código, alta coesão, baixo acoplamento, independência de tecnologia e que são mais fáceis de serem testados.

A arquitetura hexagonal é compartilhada em 3 partes:
* Centro do Hexágono
* Lado esquerdo do hexágono
* Lado direito do hexágono

Neste cenário, temos os atores que irão interagir com o centro do hexágono:
* O ator principal, que conduzirá uma ação;
* O ator secundário a ser liderado.

<br /><br /> 
![image](https://user-images.githubusercontent.com/20371636/181245358-15b1c6b7-5d58-41f1-aa70-0a3af1aa11e3.png)
<br /><br /> 

Nos atores primários de nossa aplicação temos os condutores da ação, que utilizarão os adaptadores primários, e isto "baterá" nas portas primárias. Assim, as portas secundárias e os adaptadores conduzirão a ação até o ator secundário no fluxo contínuo da aplicação.

Inversão de Controle (IoC)

Em um fluxo real, usando como exemplo o simples registro de dados, teríamos o seguinte:
* O lado esquerdo (o condutor) entrega as informações, usando um adaptador e através da porta principal, ao centro do hexágono (domínio).
* O centro do hexágono, então, recebe dados através da porta, depois os processa usando uma porta secundária e chama o lado direito.
* O lado direito (o conduzido) chama um banco de dados para registrá-los.

No final, teríamos isto como o fluxo do Hexágono:
`Lado esquerdo -> Centro -> Lado direito`

Mas este cenário impacta os conceitos da Arquitetura Hexagonal, que é que o domínio deve ser isolado e responsável apenas pela regra de negócio, pois no exemplo acima, teria que ser responsável por chamar a entidade responsável pela gravação.

Surge o conceito de Inversão de Controle (IoC).
Inversão de Controle (IoC) é um padrão que defende o uso de instâncias de uma determinada classe, tratando-a externamente e não dentro da classe em questão, ou seja, delegando o controle de uma classe para outra. Ela pode ser uma interface, componente, serviço, etc.
Em nosso caso, ele inverterá precisamente a ordem de fluxo, assegurando que, ainda usando o exemplo, nosso banco de dados vá para nosso centro e não para o outro lado, deixando nosso domínio realmente isolado.

No final, este seria o nosso fluxo correto:
`Left side -> Center <- Ioc- Right side`

## Arquitetura orientada a serviço “VISÃO SOLUÇÃO”

Arquitetura orientada a serviços (SOA) é um tipo de design de software que torna os componentes reutilizáveis usando interfaces de serviços com uma linguagem de comunicação comum em uma rede. Um serviço é uma unidade ou conjunto de funcionalidades de software independente, que foi desenvolvido para concluir uma tarefa específica, como recuperar determinadas informações ou executar uma operação. Ele contém as integrações de dados e o código necessários para executar uma função de negócios completa. Esses serviços podem ser acessados remotamente e é possível interagir com eles e atualizá-los de maneira independente.
Em outras palavras, a SOA integra os componentes de software que foram implantados e são mantidos separadamente, permitindo que eles se comuniquem e trabalhem juntos para formar aplicações que funcionam em sistemas diferentes.

Vantagens em comparação com a abordagem monolítica
* Time to market acelerado e maior flexibilidade: a reutilização de serviços faz com que seja mais fácil e rápido montar aplicações. Os desenvolvedores não precisam sempre começar do zero, como no caso das aplicações monolíticas.
* Uso de infraestrutura legada em novos mercados: com a SOA, é mais fácil para os desenvolvedores escalar ou ampliar o uso de uma funcionalidade para plataformas ou ambientes novos. Redução de custos resultante da maior agilidade e eficiência no desenvolvimento.
* Fácil manutenção: como todos os serviços são autossuficientes e independentes é possível modificá-los e atualizá-los conforme a necessidade, sem afetar os outros serviços.
* Escalabilidade: como a SOA permite executar serviços usando vários serviços, plataformas e linguagens de programação diferentes, há uma grande melhoria na escalabilidade. Além disso, a SOA usa um protocolo de comunicação padronizado, o que permite às empresas reduzir a interação entre clientes e serviços. Com a redução no nível de interação, é possível escalar aplicações com menos urgência e aborrecimentos.
* Maior confiabilidade: por ser mais fácil fazer o debug de serviços menores do que um grande código, a SOA permite criar aplicações mais confiáveis.
* Maior disponibilidade: os recursos da SOA estão disponíveis para todos.

**Funções da SOA**
A base de uma arquitetura orientada a serviço é constituída de três funções:
* Provedor de serviços, um provedor de serviços cria serviços web e os oferece para um registro de serviços. Ele é responsável pelos termos de uso desse serviço.
* Broker ou registro de serviços, um broker de serviços ou registro de serviços é responsável por oferecer informações solicitadas sobre o serviço. O broker pode ser público ou privado.
* Solicitante ou cliente de serviços, um solicitante de serviços encontra um serviço no broker ou no registro de serviços. Então, conecta-se ao provedor de serviços para recebê-lo.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181239708-c3b95159-3a36-4d0d-ac6d-199cec0fdf7d.png)
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181239654-7f59de62-3d81-4f37-9b69-caea978d7ea0.png)
<br /><br />
 

**Arquiteturas orientadas a serviços x microsserviços**
O conceito de serviços introduzido pela SOA agora é um aspecto central da cloud computing e da virtualização modernas, sendo aplicado a elementos como o middleware e os microsserviços.
Devido às similaridades entre ambos, muitas vezes as pessoas acham que SOA e arquitetura de microsserviços são a mesma coisa. A principal característica que os diferencia é o escopo: a SOA é uma abordagem de arquitetura adotada pela empresa como um todo, enquanto os microsserviços são uma estratégia de implementação da equipe de desenvolvimento para cada aplicação.
A comunicação entre os componentes também é diferente. A SOA usa ESB, enquanto os microsserviços comunicam-se uns com os outros de maneira stateless, por meio de APIs independentes de linguagem. Devido a esse aspecto das APIs nos microsserviços, as equipes de desenvolvimento também podem escolher as ferramentas com que preferem trabalhar. Assim, os microsserviços são mais tolerantes e flexíveis.
Às vezes, a SOA também é confundida com software como serviço. SaaS é uma forma de cloud computing que fornece aos usuários uma aplicação em nuvem com a infraestrutura de TI e plataformas subjacentes a ela. Serviços web na SOA podem ser oferecidos por provedores como aplicações SaaS. Geralmente, um provedor de serviços de nuvem, como a AWS, o Azure ou o IBM Cloud, gerencia o ambiente de nuvem que hospeda a aplicação SaaS.
Os usuários interagem com o software por meio de um navegador da web no computador ou em dispositivos mobile. Eles também podem usar APIs, como REST ou SOAP, para conectar o software a outras funções.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181239451-30034855-315b-4b0d-8c41-8c1da5bde1b2.png)
<br /><br />


## Arquitetura orientada a eventos “VISÃO SOLUÇÃO”

A arquitetura orientada a eventos é um modelo de arquitetura de software para o design de aplicações. Em um sistema orientado a eventos, os componentes de captura, comunicação, processamento e persistência de eventos formam a estrutura básica da solução. Isso é diferente do modelo tradicional orientado a solicitações.
Vários designs de aplicações modernos são direcionados para eventos, como os frameworks de mecanismo do cliente, que devem utilizar dados do cliente em tempo real. É possível criar aplicações orientadas a eventos em qualquer linguagem porque esse tipo de arquitetura é uma abordagem de programação. Com a arquitetura orientada a eventos, você usa uma quantidade mínima de acoplamentos, o que a torna uma boa opção para arquiteturas de aplicações distribuídas modernas.
Esse tipo de arquitetura é levemente acoplado porque os produtores de eventos não sabem que os consumidores estão detectando um evento. Além disso, esse evento não sabe as consequências da sua ocorrência.

**Evento**
Um evento é qualquer ocorrência ou mudança de estado significativa no software ou hardware de um sistema. Uma notificação de evento é uma mensagem enviada pelo sistema para avisar outra parte do mesmo sistema que algo ocorreu. Ela não é o evento em si.
A origem de um evento pode ser interna ou externa. Os eventos podem ser gerados por um usuário que, por exemplo, clica no botão do mouse ou pressiona uma tecla no teclado, por uma fonte externa, como uma saída de sensor, ou por um componente interno do sistema, como o carregamento de um programa.

**Modelos de arquitetura orientada a eventos**
A arquitetura orientada a eventos pode ser baseada em um modelo de publicação/subscrição (pub/sub) ou de transmissão de eventos. Trata-se de uma infraestrutura de mensageria baseada em subscrições em um fluxo de eventos. Nesse modelo, após um evento ocorrer ou ser publicado, ele é enviado aos subscritores que precisam ser informados.

**Modelo de transmissão de eventos**
No modelo de transmissão, os eventos são gravados em um log. Os consumidores não precisam se inscrever em uma transmissão de evento. Na verdade, eles podem ler a partir de qualquer parte da transmissão e ingressar nela a qualquer momento. 

Há alguns tipos de transmissão de eventos:
* Processamento do fluxo do evento: usa uma plataforma de transmissão, como o Apache Kafka, para ingerir e processar eventos ou transformar seu fluxo. Esse método pode ser usado para detectar padrões significativos em fluxos de eventos.
* Processamento de evento simples: é quando um evento aciona imediatamente uma ação no consumidor.
* Processamento de evento complexo: requer que um consumidor processe uma série de eventos para detectar padrões.

**Benefícios da arquitetura orientada a eventos**
Ao adotar uma arquitetura orientada a eventos, as organizações conquistam um sistema flexível capaz de se adaptar a mudanças e tomar decisões em tempo real. Ser capaz de reconhecer situações em tempo real significa que a tomada de decisões de negócios, seja esse processo manual ou automatizado, é feita usando todos os dados disponíveis que reflitam o estado atual dos sistemas. 
À medida que ocorrem, os eventos são capturados em origens como redes, aplicações e dispositivos de Internet das Coisas (IoT). Isso permite que produtores e consumidores de eventos compartilhem informações sobre status e resposta em tempo real. 
As organizações podem agregar a arquitetura orientada a eventos aos seus sistemas e aplicações para aprimorar a escalabilidade e a capacidade de resposta, além de acessar os dados e o contexto necessários para um processo de tomada de decisões empresariais mais eficiente.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181239281-af14d8da-64bf-4cbe-8b17-c30920bddf9d.png)
<br /><br />


## Estudo de caso trazendo para utilização prática


> Com as abordagens acima, fez necessário uma abordagem menos verbosa, mas aderente ao proposto, visando o "core business", construção de software em micro service java, chegando na modelagem abaixo:

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181599221-90f8b363-180c-4b29-8dd0-049bac80f666.png)
<br /><br />


```
src/main
|- configuration	                -> Configuração comunicação entrada e saída do projeto
|- filter	                        -> Interceptação (autenticação e autorização, uuid rastreio, auditoria, html injection, 
                                           tratamento retry mensagem, etc)
in					-> Entrada (FACADE) “rest, fila, grpc, soap”
- | - controller				-> Validação de dados.
- | - listener				-> Fila ou tópico, consumer de evento
out					-> Saída (FACADE) “rest, bd, fila”
- | - repositories			-> Acesso ao armazenamento dados
- | - rest				-> Chamada a serviços externo/interno 
| - service				-> Business core, conecta entrada e saída.
| - data				->Pacote de dados
- | - model				-> modelos dados (bo/dto/vo/po)
- | - entities				-> entidades BD orm
|- resource 	                        -> arquivos de configuração/mensagem/etc

src/test  (teste unitário / cobertura de código)
|- service				-> Business test
|- resource	                        -> arquivos de configuração/json modelo entrada

```


## Fontes de referência

https://medium.com/beelabacademy/domain-driven-design-vs-arquitetura-em-camadas-d01455698ec5

https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

https://medium.com/luizalabs/descomplicando-a-clean-architecture-cf4dfc4a1ac6

https://engsoftmoderna.info/artigos/arquitetura-hexagonal.html#:~:text=Uma%20Arquitetura%20Hexagonal%20divide%20as,tais%20como%20bancos%20de%20dados).

https://br.sensedia.com/post/use-of-the-hexagonal-architecture-pattern

https://www.redhat.com/pt-br/topics/integration/what-is-event-driven-
architecture#:~:text=A%20arquitetura%20orientada%20a%20eventos,a%20estrutura%20b%C3%A1sica%20da%20solu%C3%A7%C3%A3o.

https://alexribeiro.com.br/eda-arquitetura-orientada-a-eventos-ff197b2b429c

https://www.redhat.com/pt-br/topics/cloud-native-apps/what-is-service-oriented-architecture

https://www.linkedin.com/pulse/o-que-%C3%A9-arquitetura-orientada-servi%C3%A7os-soa-gil-belei/?originalSubdomain=pt

 
