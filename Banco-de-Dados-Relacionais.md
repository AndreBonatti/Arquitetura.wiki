
## RDBMS (Relational Database Management System)

> RDBMS (Relational Database Management System) ou SGBDR (Sistema de Gerencimento de Banco Dados Relacional) 

> Banco de dados relacionais são baseados no modelo relacional, uma maneira intuitiva e direta de representar dados em tabelas. Em um banco de dados relacional, cada linha na tabela é um registro com uma ID exclusiva chamada chave. As colunas da tabela contêm atributos dos dados e cada registro geralmente tem um valor para cada atributo, facilitando o estabelecimento das relações entre os pontos de dados.

O modelo relacional significa que as estruturas de dados lógicas - tabelas de dados, exibições e índices - são separadas das estruturas de armazenamento físico. Essa separação significa que os administradores de banco de dados podem gerenciar o armazenamento de dados físicos sem afetar o acesso a esses dados como uma estrutura lógica.

## Modelo relacional e consistência de dados
O modelo relacional é o melhor em manter a consistência de dados entre aplicativos e cópias de banco de dados (chamadas de instâncias). Por exemplo, quando um cliente deposita dinheiro em um caixa eletrônico e analisa o saldo da conta em um celular, o cliente espera ver esse depósito refletido imediatamente em um saldo atualizado da conta. Os bancos de dados relacionais se destacam nesse tipo de consistência de dados, garantindo que várias instâncias de um banco de dados tenham os mesmos dados o tempo todo.

É difícil para outros tipos de bancos de dados manter esse nível de consistência oportunamente com grandes quantidades de dados. Alguns bancos de dados recentes, como NoSQL, podem fornecer apenas "consistência eventual". Sob este princípio, quando o banco de dados é dimensionado ou quando vários usuários acessam os mesmos dados ao mesmo tempo, os dados precisam de algum tempo para "recuperar o atraso". A consistência eventual é aceitável para alguns usos, como para manter listagens em um catálogo de produtos, mas para operações críticas de negócios, como transações de carrinho de compras, o banco de dados relacional ainda é o padrão ouro.

![image](https://user-images.githubusercontent.com/20371636/182409080-eac09996-957c-45c9-a595-4cc979dc917f.png)

Compromisso e atomicidade
Os bancos de dados relacionais lidam com regras e políticas de negócios em um nível muito granular, com políticas rígidas sobre compromisso (isto é, fazer uma alteração no banco de dados permanente). Por exemplo, considere um banco de dados de inventário que rastreie três peças que são sempre usadas juntas. Quando uma peça é retirada do inventário, as outras duas também devem ser retiradas. Se uma das três partes não estiver disponível, nenhuma das partes deve ser retirada - todas as três partes devem estar disponíveis antes que o banco de dados assuma qualquer compromisso. Um banco de dados relacional não assumirá o compromisso por uma peça até que saiba que pode confirmar todas as três. Essa capacidade de compromisso multifacetada é chamada atomicidade. A atomicidade é a chave para manter os dados precisos no banco de dados e garantir que eles estejam em conformidade com regras, regulamentos e políticas da empresa.

Propriedades ACID e RDBMS
Quatro propriedades essenciais definem as transações do banco de dados relacional: atomicidade, consistência, isolamento e durabilidade, normalmente denominados ACID.

* A atomicidade define todos os elementos que compõem uma transação completa do banco de dados.
* A consistência define as regras para manter os pontos de dados em um estado correto após uma transação.
* O isolamento mantém o efeito de uma transação invisível para outras pessoas até ser confirmada, para evitar confusão.
* A durabilidade garante que as alterações de dados se tornem permanentes quando a transação for confirmada.

## SQL convenções

> Existem vários banco de dados relacionais opensource (MariaDB, MySQL, PostgreSQL, SQLite, Firebird) e pagos (SQL Server, Oracle, DB2), cada um tem suas particularidades, mas tem uma convenção de comandos para facilitação dos usuários ou administradores do banco de dados possam manipular e utilizar o básico de forma facilitada.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182420443-5942bd0b-1cd1-48dd-9241-480322d30723.png)
<br /><br />

DQL: linguagem de consulta de dados
O DQL (Data Query Language) é o conjunto SQL que define o comando mais popular da linguagem, o SELECT. Esse comando é essencial para que possamos consultar os dados que armazenamos em nosso banco.

DDL: linguagem de definição de dados
O DDL (Data Definition Language) é o subconjunto SQL que apresenta comandos usados para gerenciar as estruturas do banco de dados. Com ele, podemos criar, atualizar e remover objetos da base, como tabelas e índices. Os comandos definidos pelo DDL são: CREATE, DROP e ALTER.

DCL: linguagem de controle de dados
O DCL (Data Control Language) é o subconjunto no qual encontramos comandos para controlar o acesso aos dados da nossa base. Utilizando esse conjunto, conseguimos estabelecer restrições e permissões para quem acessa o banco por meio dos comandos GRANT e REVOKE.

DTL ou TCL: linguagem de transação de dados
O DTL (Data Transaction Language) — também conhecido como TCL (Transaction Control Language) — é o subconjunto SQL que define comandos que utilizamos quando é necessário gerenciar transações feitas no banco. Isso significa que eles permitem iniciar, confirmar e desfazer determinadas alterações. Os comandos estabelecidos pelo conjunto são COMMIT, BEGIN e ROLLBACK.

<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182422141-7d6930a9-f4b7-40ec-8348-4abe028a72fa.png)
<br /><br />
![image](https://user-images.githubusercontent.com/20371636/182422219-2bc01b8b-dfc9-4698-9534-9b54d49e9f9f.png)
<br /><br />

Link Referencia:

https://www.oracle.com/br/database/what-is-a-relational-database/

https://www.dataquest.io/blog/sql-commands/

http://fgsl.blogspot.com/2017/02/guia-rapido-de-comandos-sql.html
