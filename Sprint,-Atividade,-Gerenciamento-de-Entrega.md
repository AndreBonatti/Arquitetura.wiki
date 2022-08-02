## `SCRUM`

> Estamos em transição do paradigma produto final e acabado, para um de sistema de forma que ele seja mais um teste funcional. Para não haver um alto custo de desenvolvimento em produto que não se sabe o retorno, tem se adotado paradigmas de desenvolvimento rápido e escalável, e a cloud acaba sendo uma das chaves do sucesso dessa nova metodologia pois acaba flexibilizando os custos dos serviços e infraestrutura periférica necessária para os projetos, pagando apenas por demanda de uso (banco de dados, armazenamento, backup, DNS, gateway, load balancer, middleware, NoSQL, SMTP, push notification, Oauth, BPM, BI, etc...), deixando as equipes de desenvolvimento menos focados nos serviços periféricos e mais focadas em core bussines.


## `Gestão`

A gestão da equipe está cada vez mais minimalista, squads ou equipe com poucas pessoas, mas muito especializados nas tecnologias adotadas para desenvolvimento back (Python, Rails, Java, C#, PHP, JavaScript) e front (React, Vue, Angular, Flutter, Ionic) e a equipe acaba sendo imerso pelo core business do projeto.

Para que isso ocorra de forma possível, precisamos que todos os membros da equipe estejam alinhados em questão de objetivo do projeto, direcionamento, construção de etapas, impedimentos atuais ou riscos futuros, enfim o mapeamento de toda a necessidade do projeto. Para a construção de uma base de onde estamos no projeto, e para onde queremos chegar, com isso começamos a construir tarefas e definir entregáveis, dentro de janelas de tempo, ao qual o scrum denomina de SPIRNT.


## `Descrição da atividade`

Temos visões distintas aqui, afinal temos a visão de quem 'stakeholder', pessoa que usa ou vai usar o sistema, temos a visão do PO 'product owner', pessoa que vai analisar o que stakeholder está demandando, e repassar para equipe técnica que vai executar o planejamento e execução da demanda levantada.


> O cenário ideal seria que na atividade final esteja com maior informação possível e detalhada sobre o problema e que considera a solução ideal.


Exemplo de cenário:

`Necessidade do stakeholder` O sistema antes não exigia CPF na nota e agora é obrigatório.

Prints das telas relacionadas, links ou documentação.

***

**Refinamento business com stakeholder**

`Analise do PO` No sistema de vendas, preciso que seja o CPF um campo obrigatório e válido a partir de agora, com a propagação no relatório de vendas, gráfico xyz de BI na tela incial do projeto.

Prints das telas relacionadas, links ou documentação.

***

**Refinamento téncico junto com PO**

`Visão Desenvolvedor` Alteração de microservice de venda, microservice de gestão de clientes, não pode alterar campo CPF no banco de dados pois existe clientes com CPF nulo, validar entrada de CPF nos dois microservice tornar as entradas "obrigatória e válida", O que fazer no relatório se não existe CPF, trocar null por vazio ou sem descrição, no gráfico BI agrupar as vendas por CPF, aqueles que não tiverem vendas.

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/181764697-f1c2e004-6dc3-43a4-bbce-7f0e37ce5587.png)

<br /><br />

## `GitFlow` 

O fluxo de trabalho do git, foi pensado em ser decentralizado e distribuído, podendo assim cada desenvolvedor ter a seu próprio repositório local, suas branchs, tags e viver sem um repositório remoto. Porém para o compartilhamento e distribuição do seu código ou fontes seja "opensouce, corportativo, didático", foi pensando em alguns fluxos de projeto para viabilizar de maneira mais prática e fluída a entregas de tarefas ou demandas.

> `Modelo lobo solitário` <br />
> Nela tem apenas um único responsável pelo projeto, ele cria as atividades e pela comodidade de ter poucos ou somente um desenvolvedor relacionado, tudo parte da ramo principal chamada "branch master ou main", cria as ramificações apenas com bugfix "erro ou problema do projeto", feature seria uma atividade pensada para criação ou evolução do projeto.

<br /><br />

![image](https://user-images.githubusercontent.com/20371636/181774671-15fdc20b-1be1-4e1b-b884-94d478ddf0bc.png)


<br /><br />

> `Modelo equipe` <br />
> Nesse modelo já temos maior complexidade no projeto, temos as denominações de hotfix "erro ou problema do projeto que esteja em produção e precisa ter correção rápida" essa inclusive por ser de caráter emergencial é única que pode derivar do ramo principal "branch master ou main", e a feature seria uma demanda programada. Nesse modelo por ter uma equipe, acaba demandando trabalho de composição do que vai se tornar a próxima versão e demanda maior possiblidade de erro na hora de gerir esse código, para blindar o que existe em produção, se faz boa prática não pegar nada direto da ramo principal para melhoria e evolução do projeto, criar um ramo secundária "branch develop", onde a equipe vai reunir as partes desenvolvidas, e entregar um possível versão final "release", podemos ver que temos maior complexidade conforme tem mais pessoas envolvidas no mesmo projeto.

<br /><br /><br />
![image](https://user-images.githubusercontent.com/20371636/181769363-ba911e60-1bfb-43d0-9d2f-24aec88f65ca.png)
<br /><br /><br />


## `CI/CD`

> CI/CD combina o modelo gestão e planejamento de equipe com entrega do código em no ambiente da empresa seja (desenvolvimento / homologação / produção), a ideia é deixar equalizado e rastreavel a atividade, o desenvolvimento, os testes, até chegar nos ambientes para entrega da nova versão. Com isso ficou mais fácil aplicar o metodologia agile, num ambiente complexo, automatizando os processos para dar mais agilidade ao core business dando maior atratividade e competividade para empresa.

<br /><br /><br />
![image](https://user-images.githubusercontent.com/20371636/181774861-e4516ec4-9a8f-4e95-bea0-2afbe261260d.png)
<br /><br /><br />





