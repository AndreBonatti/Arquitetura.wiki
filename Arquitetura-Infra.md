`Conceito Arquitetura Infra`

>Conforme a complexidade e o volume de dados dos softwares core business vem aumentando, estamos vendo toda a infra estrutura está tendo que acompanhar esse ritmo passando por evoluções que demanda cada vez mais capacidade "desde da equipe de desenvolvimento, quanto implantação e sustentação" para conseguir aumentar de forma sustentável seus serviços "Seja no paradigma on-premise, híbrida ou cloud".

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/181388009-e26a9b79-e66b-4e76-a394-329c9e84e29b.png)

`PARADIGMAS E DESAFIOS (CLOUD & ONPREMISE)`

* Segurança
* Escalabilidade
* Interoperabilidade
* Confiabilidade
* Disponibilidade

<br /><br />

## `Conceito Monolíto`

Arquitetura Monolítica é um sistema único, não dividido, que roda em um único processo, uma aplicação de software em que diferentes componentes estão ligados a um único programa dentro de uma única plataforma.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181387701-947a209a-51de-494e-b484-b7449f67821e.png)
<br /><br /><br />
![image](https://user-images.githubusercontent.com/20371636/181613591-eb393e7e-fb6f-42af-9254-eb0dddba5011.png)
<br /><br /><br />

## `Conceito FRONT & BACK`

Devido ao novo conceito de internet, a camada de front e back tiverem que ser unificada para resolver problemas de primordiais como (autenticação autorização) e possíveis ataques de html injection e sql injection através da interface. Acabando toda a lógica e carga e dinamismo de tela estar no backend para garantir todos esses problemas guardando cada usuário em sessões no servidor. Hj com tecnologias é técnicas mais modernas, foi desacoplando partes dos processos para interface para ser mais fluída e não sobrecarregar o processamento em servidores backend. assim começou a separação do que antes era chamada "cliente/servidor" em desktop, foi separado em "front/back" na parte web.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/181387757-4531c550-a156-4682-8c65-8a7e173ad3c7.png)
<br /><br />


## `Conceito Microservice`

Arquitetura de microservice é um conceito ligado à arquitetura de uma aplicação no qual pequenos serviços autônomos se comunicam usando APIs (Application Programming Interface ou Interface de Programação de Aplicações). Conforme o conceito da internet foi aumentando a quantidade de usuários que interagem no sistema, foi necessário criar novos paradigmas para conseguir da vazão a demandas e "aumentar e ou diminuir" quando não mais necessário, para isso começou a divisão de serviços menores com domínios mais especializados, mais maleáveis e fáceis de dar manutenção olhando por serviço, mas complexo para infraestrutura com muitos mais nós "malhas de apis" e muito mais aplicações, pois agora um pequeno micro serviço pode ter N instancias para dar vazão as requisições.

<br /><br /><br />
![image](https://user-images.githubusercontent.com/20371636/181613679-e17a453a-c576-48e9-bb24-51540461fbce.png)
<br /><br /><br />
![image](https://user-images.githubusercontent.com/20371636/182258586-502b14fa-eacf-4568-9d6c-df2fe641ec40.png)
<br /><br /><br />

`Vantagens e Desvantagens, melhores aplicações para cada`

`Monolíto`
>Podemos dizer que para um sistema interno de empresa, ou sistema de pequeno porte ou MVP, um monolíto se torna uma solução fácil, rápida e viável.

**Vantagens**:
* Desenvolver: No primeiro momento fácil de contruir e colocar no ar, pois tudo fica concentrado em uma única aplicação;
* Testar: fazer o teste como um todo, a lógica fica concentrado no mesmo código;
* Escalar: até certo ponto é fácil aumentar a demanda de um servidor único á mais fácil escalar, memória, CPU, etc.

**Desvantagens**:
* Manutenção: Quanto mais cresce, mais difícil manter;
* Alterações: necessário buildar tudo toda vez;
* Código: um erro pode deixar o sistema todo fora do ar;
* Linguagens de programação: sem flexibilidade de linguagem e ou integrações.

<br /><br />

`Microservice`
>Podemos dizer que para um sistema de alta demanda, com mais equipes de desenvolvimento, com maior complexidade de transações e escalanamento, já pensando em trazer um sistema para utilização de milhares ou milhões de pessoas, tem que pensar em microservice. Pensando nas boas práticas hj de cloud onde temos serverless genéricos escaláveis, precisamos pensar como escalar todo o core business da empresa junto.

**Vantagens**:
* Altamente testável e manutenível: tudo é feito de forma separada e mais rápida;
* Independência e agilidade: os deploys de cada microsserviço são totalmente independentes e mais rápidos;
* Objetividade: a organização é feita de acordo com a organização do produto e do negócio;
* Flexibilidade: é possível dividir em equipes para trabalhar de forma separada e totalmente independente em cada serviço.

**Desvantagens**:
* Quando a arquitetura do sistema é feita, a divisão dos serviços(ponto de atenção): isso pode fazer com que se leve um pouco mais de tempo para chegar na divisão perfeita, de forma que no futuro a aplicação não sejam vários sistemas monolíticos separados e com funções que até se repetem;
* Há replicação de código de resposta ou de infraestrutura: o que existe de padrão em um serviço provavelmente existirá nos outros serviços também;
* Complexidade no gerenciamento da aplicação: é um ponto a se tomar muito cuidado para que a organização sempre exista mesmo que novas features sejam implementadas no futuro.

<br /><br /><br />

## `Conceito Serverless`

> A solução Serverless consiste basicamente em uma estrutura de servidor web — uma camada FaaS (Função como Serviço). Quando se fala em datacenters e servidores, a arquitetura Serverless passou a ser uma das tendências, definição dada inicialmente para aplicações que rodam em serviços terceirizados na nuvem.

**Vantagens**:

* Gerenciamento operacional simplificado 
* Rápida inovação
* Custo operacional reduzido
* Flexibilidade
* Redução ameaças diretas à infraestrutura
* Integração dos diferentes setores da empresa

**Desvantagens**:

* Dificuldade de debug
* Dependência de terceiro
* Complexidade de arquitetura
* "Delay" ou atraso na primeira requisição (normalmente provisionamento de estrutura é dinâmico, então como não há provisionamento constante geralmente há uma demora para subir o sistema e atender a requisição)

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/224407368-38d93c01-3240-47ff-8f36-f95ef6f2087f.png)

<br /><br />


## `POD`

Um pod é um grupo de um ou mais containers, com recursos de armazenamento, rede compartilhada e uma especificação de como executar os contêineres. O conteúdo de um pod é sempre colocado e programado conjuntamente e executado em um contexto compartilhado. Um pod modela um "host lógico" específico do aplicativo. Ele contém um ou mais containers de aplicativo que são acoplados de forma relativamente forte. Em contexto fora da nuvem, os aplicativos executados na mesma máquina física ou virtual são análogos aos aplicativos da nuvem executados no mesmo host lógico.

O contexto compartilhado de um Pod é um conjunto de namespaces, cgroups e potencialmente outras facetas de isolamento do Linux, as mesmas coisas que isolam um contêiner Docker. Dentro do contexto de um pod, os aplicativos individuais podem ter outros subisolamentos aplicados.

Em termos de conceitos do Docker, um Pod é semelhante a um grupo de contêineres do Docker com namespaces compartilhados e volumes de sistema de arquivos compartilhados.

<br /><br />

## `Docker`

> Docker é um conjunto de produtos de plataforma como serviço que usam virtualização de nível de sistema operacional para entregar software em pacotes chamados contêineres. Os contêineres são isolados uns dos outros e agrupam seus próprios softwares, bibliotecas e arquivos de configuração.

Uma das qualidades mais apreciadas do docker é que os ambientes são transformado em uma imagem que pode ser replicado em diferentes sistemas e formatos, com praticamente a mesmas configurações, coloco uma observação "não da pra medir ou testar completamente ambiente localhost, de um ambiente on premise corporativo e um ambiente cloud", mas conseguimos afastar problemas como versão de sistema operacional, versão de software, etc.

<br /><br />

## `Docker Compose`

Docker compose é uma ferramenta para definição e execução de múltiplos containers Docker. Com ela é possível configurar todos os parâmetros necessários para executar cada container a partir de um arquivo de definição. Dentro desse arquivo, definimos cada container como serviço, ou seja, sempre que esse texto citar serviço de agora em diante, imagine que é a definição que será usada para iniciar um container, tal como portas expostas, variáveis de ambiente e afins.

Com o Docker Compose podemos também especificar quais volumes e rede serão criados para serem utilizados nos parâmetros dos serviços, ou seja, isso quer dizer que não preciso criá-los manualmente para que os serviços utilizem recursos adicionais de rede e volume.

O arquivo de definição do Docker Compose é o local onde é especificado todo o ambiente (rede, volume e serviços), ele é escrito seguindo o formato [YAML](https://en.wikipedia.org/wiki/YAML). Esse arquivo por padrão tem como nome [docker-compose.yml](https://docs.docker.com/compose/compose-file/).

<br /><br />

## `Kubernetes X Openshift`

**Kubernetes é o "kernel"**

No CoreOS, considerávamos o Kubernetes como o "kernel" dos sistemas distribuídos. Reconhecemos que um agendamento de tarefas bem projetado, operado em várias máquinas e capaz de reconciliar o estado de cargas de trabalho gerenciadas, promoveria naturalmente a colaboração - da mesma forma como o kernel do Linux fez com o agendamento das cargas de trabalho em um host único. Seguindo essa lógica, sabíamos que as soluções se diferenciariam entre si com base na importância atribuída às preocupações de seus usuários.

**OpenShift é a distribuição**

Essa é uma diferença importante. A equipe responsável pelo OpenShift produziu uma distribuição do Kubernetes que se concentrava na experiência de desenvolvedores que precisavam criar a próxima geração de aplicações nativas em nuvem. A equipe responsável pelo Tectonic (a distribuição do CoreOS do Kubernetes) se concentrou na experiência de equipes de operações e administradores que precisavam resolver problemas no sistema operacional e no próprio Kubernetes rapidamente. Com a próxima versão do OpenShift 4.0, ofereceremos interfaces para esses dois públicos. Assim, teremos uma plataforma que atenderá a essas necessidades especializadas.

<br /><br />

## `Observability`

As plataformas de observabilidade descobrem e coletam telemetria de desempenho continuamente integrando-se à instrumentação existente embutida nos componentes de aplicativos e infraestrutura e fornecendo ferramentas para adicionar instrumentação a esses componentes. A observabilidade se concentra em quatro tipos principais de telemetria:

* **Logs**. Logs são registros granulares, com carimbo de data / hora, completos e imutáveis ​​de eventos de aplicativos. Entre outras coisas, os logs podem ser usados ​​para criar um registro de alta fidelidade, milissegundo por milissegundo, de cada evento, completo com o contexto circundante, que os desenvolvedores podem ‘reproduzir’ para fins de solução de problemas e depuração.
* **Métricas**. As métricas (às vezes chamadas de métricas de série temporal) são medidas fundamentais da integridade do aplicativo e do sistema durante um determinado período de tempo, como quanta memória ou capacidade de CPU um aplicativo usa em um intervalo de cinco minutos ou quanta latência um aplicativo experimenta durante um pico no uso.
* **Rastreamento**. Os rastreamentos registram a ‘jornada’ ponta a ponta de cada solicitação do usuário, desde a interface do usuário ou aplicativo móvel por meio de toda a arquitetura distribuída e de volta ao usuário.
* **Dependências **(também chamadas de mapas de dependência) revelam como cada componente do aplicativo depende de outros componentes, aplicativos e recursos de TI.

`Benefícios da Observabilidade`

O benefício abrangente da observabilidade é que, com todas as outras coisas sendo iguais, um sistema mais observável é mais fácil de entender (em geral e em grandes detalhes), mais fácil de monitorar, mais fácil e seguro de atualizar com o novo código e mais fácil de reparar do que um sistema menos observável. Mais especificamente, a capacidade de observação oferece suporte direto às metas Agile / DevOps / SRE de fornecer software de alta qualidade mais rápido, permitindo que uma organização:

* **Descubra e resolva ‘desconhecidos’**– questões que você não sabe que existem. A principal limitação das ferramentas de monitoramento é que elas observam apenas ‘desconhecidos conhecidos’ – condições excepcionais que você já conhece para observar. A capacidade de observação descobre condições que você talvez nunca saiba ou pense em procurar e, em seguida, rastreia a sua relação com problemas de desempenho específicos e fornece o contexto para identificar as causas básicas para acelerar a resolução.
* **Identifique e resolva problemas no início do desenvolvimento**. A capacidade de observação leva o monitoramento às fases iniciais do processo de desenvolvimento de software. As equipes de DevOps podem identificar e corrigir problemas no novo código antes que afetem a experiência do cliente ou os SLAs.
* **Dimensione a observabilidade automaticamente**. Por exemplo, você pode especificar a instrumentação e a agregação de dados como parte de uma configuração de cluster do Kubernetes e começar a reunir telemetria a partir do momento em que ela aumenta até diminuir.
* **Ative a correção automatizada e a infraestrutura de aplicativos de autocorreção**. Combine observabilidade com recursos de automação e aprendizado de máquina AIOps para prever problemas com base nas saídas do sistema e resolvê-los sem intervenção do gerenciamento.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182257924-a1b1f7ed-9d4b-45f2-963a-e2700f622b36.png)
<br /><br />

Referencias

https://www.redhat.com/pt-br/topics/microservices/what-are-microservices

https://www.opus-software.com.br/micro-servicos-arquietura-monolitica/

https://docs.microsoft.com/pt-br/dotnet/architecture/microservices/container-docker-introduction/docker-defined

https://blog.4linux.com.br/docker-compose-explicado/

https://www.gocache.com.br/nao-categorizado/o-que-e-observability/

