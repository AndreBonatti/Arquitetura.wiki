> Vamos utilizar como base, os principais soluções de projetos open source (RabbitMQ, Kafka).

Obs.: Todas as clouds tem suas próprias soluções de serviço de mensageria (Amazon Simple Queue Service 'SQS' / Google Cloud PubSub /  Azure Service Bus Topic).

## Mensagerias

A integração entre diferentes sistemas nem sempre é simples, já que, em muitos casos, são plataformas, tecnologias e protocolos distintos trabalhando de forma única. Há uma troca de mensagens ou de eventos entre sistemas, por isso ganhou o nome de mensageria. Padrão utilizado na arquitetura orientada a serviço [SOA](https://github.com/AndreBonatti/Arquitetura/wiki/Arquitetura-Software#arquitetura-orientada-a-servi%C3%A7o-vis%C3%83o-solu%C3%87%C3%83o) 

### Fila

O que é o RabbitMQ

O RabbitMQ é uma aplicação de código aberto que suporta o protocolo AMQP para receber mensagens organizá-las em filas e as disponibiliza para que outras aplicações possam recebê-las. Chamamos o RabbitMQ de um Message Broker(Intermediador de mensagens). Quando trabalhamos com o RabbitMQ a nossa aplicação envia as mensagens para uma Exchange e ele se encarrega de organizar as mensagens nas filas. Neste momento novos jargões apareceram, jargões não comuns para desenvolvedores web mas não se preocupe vamos explicá-los.

AMQP

O AMQP é um acronimo de Advanced Message Queuing Protocol traduzindo é Protocolo avançado de enfileiramento de mensagens. Ele serve para troca de mensagens entre aplicações independente da linguagem. Fazendo uma analogia podemos dizer que o AMQP é como o HTTP é para aplicações web convencionais.

Exchange

Uma Exchange é quem vai definir para qual fila as mensagens recebidas vão. Fazendo uma analogia podemos dizer que uma Exchange é como um roteador de internet. No RabbitMQ a sua aplicação somente envia mensagens para uma Exchange, nunca para uma fila diretamente. O RabbitMQ possui quatro tipos de Exchange, são elas direct, fanout, headers e topic e uma Exchange coringa chamada AMQP default. Falaremos mais sobre essas Exchanges nos próximos artigos onde vamos demonstrar um exemplo de implementação com o PHP para cada uma delas.

Filas(Queue)

Uma fila basicamente é a onde as mensagens enviadas vão ser armazenadas para serem consumidas por outras aplicações. No RabbitMQ as mensagens não podem ser ordenadas estamos se falando de uma fila, a primeira que entra é a primeira a sair. E também não podemos apagar uma mensagens individualmente, só existe a opção de limpar a fila inteira.

Mensagem

Uma Message(mensagem) é nada mais que os dados enviados pela sua aplicação. Fazendo uma analogia a mensagem é como uma requisição HTTP.

<br />

Tipos de propagação de mensagem:

* Direct: A mensagem é roteada para as filas cuja chave de ligação corresponde exatamente à chave de roteamento da mensagem. Por exemplo, se a fila estiver 
* Fanout: Uma troca de fanout roteia mensagens para todas as filas vinculadas a ela (Broadcast).
* Topic: A troca de tópicos faz uma correspondência curinga entre a chave de roteamento e o padrão de roteamento especificado na ligação.
* Headers: As trocas de cabeçalhos usam os atributos do cabeçalho da mensagem para roteamento.

![image](https://user-images.githubusercontent.com/20371636/183744172-e280f02f-feda-46d1-82e6-08d6e5edd6a9.png)

<br />

Conceitos envolvidos no RabbitMQ:

* Producer: Aplicativo que envia as mensagens.
* Consumer: Aplicativo que recebe as mensagens.
* Queue: Buffer que armazena mensagens.
* Message: Informação que é enviada do produtor para um consumidor através do RabbitMQ.
* Connection: Uma conexão TCP entre seu aplicativo e o broker RabbitMQ.
* Channel: Uma conexão virtual dentro de uma conexão. Ao publicar ou consumir mensagens de uma fila - tudo é feito em um canal.
* Exchange: Recebe mensagens de produtores e as envia para filas dependendo das regras definidas pelo tipo de troca. Para receber mensagens, uma fila precisa estar vinculada a pelo menos uma troca.
* Binding: Uma ligação é um link entre uma fila e uma troca.
* Routing key: Uma chave que a central analisa para decidir como encaminhar a mensagem para as filas. Pense na chave de roteamento como um endereço para a mensagem.
* AMQP: Advanced Message Queuing Protocol é o protocolo usado pelo RabbitMQ para mensagens.
* Users: É possível se conectar ao RabbitMQ com um determinado nome de usuário e senha. Cada usuário pode receber permissões, como direitos de leitura, gravação e configuração de privilégios na instância. Os usuários também podem receber permissões para hosts virtuais específicos.
* Vhost, host virtual: Fornece uma maneira de segregar aplicativos usando a mesma instância do RabbitMQ. Diferentes usuários podem ter diferentes permissões para diferentes vhosts e filas e trocas podem ser criadas, então elas só existem em um vhost.


<br />

Aplicação de gerenciador RabbitMQ https://www.rabbitmq.com/management.html

![image](https://user-images.githubusercontent.com/20371636/183750715-532f3977-f7fa-4659-b88b-6184dd50f99e.png)


<br />

![image](https://user-images.githubusercontent.com/20371636/183740128-89ceabaf-6320-458c-a764-3fbf9d41f566.png)

<br />

### Tópico

o que é Apache Kafka

O Apache Kafka é uma plataforma de software de código fonte aberto para processamento de fluxo de mensagens escrita em Scala com Java. Entre as vantagens da plataforma podemos enfatizar sua forma de unificar os seus componentes e Plugins externos, baixa latência e alto rendimento se aproximando e muito do Feed de dados em tempo real.

Conceitos envolvidos no Kafka:

* Mensagens – Entenda por mensagens toda a informação que trafega sobre o Apache Kafka, seja uma frase, uma palavra, um array de bytes etc..
* Streaming – O Streaming aplicado nesta plataforma se trata de todo fluxo de uma mensagem até a captura pelo Apache Kafka e o consumo desta mensagem, onde temos o seguinte cenário: Ator -> Ação -> Gera x mensagens, ou seja, um fluxo de pedido por exemplo: Operador de caixa->Criação->Pedido e deste fluxo pode existir uma serie de mensagens.
* Tópico – Um tópico é uma forma de rotular ou categorizar uma mensagem, imagine um armário com 10 gavetas, cada gaveta pode ser um tópico e o armário é a plataforma Apache Kafka, portanto alem de categorizar ele agrupa as mensagens, uma outra analogia melhor sobre o tópico seria tabelas em banco de dados relacionais.
* Producer – O producer ou produtor é quem se conecta a uma plataforma de mensagens e envia uma ou mais mensagens para um tópico especifico.
* Consumer – O consumer ou consumidor é quem se conecta a uma plataforma de mensagens e consome uma ou mais mensagens de um tópico especifico.
* Broker – O conceito de broker na plataforma do Kafka é nada mais do que praticamente o proprio Kafka, ele é quem gerencia os tópicos, define a forma de armazenamento das mensagens, logs etc.
* Cluster – O conceito de cluster é nada mais do que um conjunto de Brokers que se comunicam entre si ou não para uma melhor escalabilidade e tolerância a falhas.
* Log file – Cada tópico armazena seus registros em um formato de log, ou seja, de forma estrutura e sequencial, o log file portanto são os arquivos que contem a informação de um tópico.
* Partitions – As partitions ou partições como o próprio nome disse é a camada de partição das mensagens dentro de um tópico, este particionamento garante a elasticidade, tolerância a falha e escalabilidade do Apache Kafka, portanto cada tópico pode ter varias partições em diferentes localidades.
* Replicas – As replicas são como partições das partições, elas tem o mesmo papel da partição mas como uma forma de redundância de determinada partição, portanto as partições Kafka são altamente disponíveis e replicadas, quando os dados do fluxo são persistentes no Kafka, eles ficam disponíveis mesmo que o aplicativo falhe
* Segmentos – Os segmentos ficam dentro das partições e segmentam as informações contidas nos logs files daquela partição, todo tópico possui sua partição e sua segmentação, a segmentação serve para gerenciar a ordenação da informação do log file bem como o tempo que ela ira ficar persistida.


<br />

![image](https://user-images.githubusercontent.com/20371636/183742914-1d5d3fd6-613d-4ab9-87e7-06469883df47.png)

<br />

![image](https://user-images.githubusercontent.com/20371636/183740802-e8e0a8a4-0b96-472b-930e-abcaf37347a2.png)

<br />

![image](https://user-images.githubusercontent.com/20371636/183743171-0dff1ac3-eaa0-4a38-92d0-f8365bf8e4e6.png)

<br />

![image](https://user-images.githubusercontent.com/20371636/183740203-bb7dcbda-c0e0-4e87-8b6e-ed6003d87671.png)

<br />


## Kafka x RabbitMQ

![image](https://user-images.githubusercontent.com/20371636/183740434-5ba5fb12-106f-491a-abcf-5cd3755ec427.png)



Referencais

https://aws.amazon.com/pt/messaging/

https://medium.com/@gcbrandao/google-cloud-pubsub-mensageria-no-gcp-com-java-springboot-e-spring-cloud-8319d37df977

https://diogobemfica.com.br/Introducao-ao-rabbitmq#:~:text=Uma%20fila%20basicamente%20%C3%A9%20a,%C3%A9%20a%20primeira%20a%20sair.

https://imasters.com.br/software/apache-kafka-entenda-conceitos-arquiteturas-e-componentes#:~:text=T%C3%B3pico%20%E2%80%93%20Um%20t%C3%B3pico%20%C3%A9%20uma,em%20banco%20de%20dados%20relacionais.

https://ivanqueiroz.dev/2020/06/2020-06-14-conceitos-kafka.html

https://www.cloudamqp.com/blog/part1-rabbitmq-for-beginners-what-is-rabbitmq.html