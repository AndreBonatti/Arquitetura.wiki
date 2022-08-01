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


<br /><br /><br />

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
![image](https://user-images.githubusercontent.com/20371636/182240484-7236f18b-e7a3-43e3-9492-dbacfd86f357.png)
<br /><br /><br />

## `Conceito SOA`

![image](https://user-images.githubusercontent.com/20371636/181388183-3e09e8d7-70c3-4a55-92ce-e955aa4e71d7.png)
<br /><br /><br />

## `Conceito Serverless`

‍> A solução Serverless consiste basicamente em uma estrutura de servidor web — uma camada FaaS (Função como Serviço). Quando se fala em datacenters e servidores, a arquitetura Serverless passou a ser uma das tendências, definição dada inicialmente para aplicações que rodam em serviços terceirizados na nuvem.

Vantagens:

* Gerenciamento operacional simplificado 
* Rápida inovação
* Custo operacional reduzido
* Flexibilidade
* Redução ameaças diretas à infraestrutura
* Integração dos diferentes setores da empresa

Desvantagens:

* Dificuldade de debug
* Dependência de terceiro
* Complexidade de arquitetura
* "Delay" ou atraso na primeira requisição (normalmente provisionamento de estrutura é dinâmico, então como não há provisionamento constante geralmente há uma demora para subir o sistema e atender a requisição)



<br /><br /><br />

## `Docker`

> Docker é um conjunto de produtos de plataforma como serviço que usam virtualização de nível de sistema operacional para entregar software em pacotes chamados contêineres. Os contêineres são isolados uns dos outros e agrupam seus próprios softwares, bibliotecas e arquivos de configuração.

Uma das qualidades mais apreciadas do docker é que os ambientes são transformado em uma imagem que pode ser replicado em diferentes sistemas e formatos, com praticamente a mesmas configurações, coloco uma observação "não da pra medir ou testar completamente ambiente localhost, de um ambiente on premise corporativo e um ambiente cloud", mas conseguimos afastar problemas como versão de sistema operacional, versão de software, etc.

<br /><br /><br />

## `Kubernetes X Openshift`
<br /><br /><br />

## `Observability`
<br /><br /><br />