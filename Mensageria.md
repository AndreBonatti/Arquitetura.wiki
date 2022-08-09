> Vamos utilizar como base, os principais soluções de projetos open source (RabbitMQ, Kafka).

Obs.: Todas as clouds tem suas próprias soluções de serviço de mensageria (Amazon Simple Queue Service 'SQS' / Google Cloud PubSub /  Azure Service Bus Topic).

## MENSAGERIAS

A integração entre diferentes sistemas nem sempre é simples, já que, em muitos casos, são plataformas, tecnologias e protocolos distintos trabalhando de forma única. Há uma troca de mensagens ou de eventos entre sistemas, por isso ganhou o nome de mensageria. Padrão utilizado na arquitetura orientada a serviço [SOA](https://github.com/AndreBonatti/Arquitetura/wiki/Arquitetura-Software#arquitetura-orientada-a-servi%C3%A7o-vis%C3%83o-solu%C3%87%C3%83o) 

### FILA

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

![image](https://user-images.githubusercontent.com/20371636/183740128-89ceabaf-6320-458c-a764-3fbf9d41f566.png)

<br />

### TÓPICO

<br />

![image](https://user-images.githubusercontent.com/20371636/183740203-bb7dcbda-c0e0-4e87-8b6e-ed6003d87671.png)

<br />

![image](https://user-images.githubusercontent.com/20371636/183740802-e8e0a8a4-0b96-472b-930e-abcaf37347a2.png)

<br />

## Kafka x RabbitMQ

![image](https://user-images.githubusercontent.com/20371636/183740434-5ba5fb12-106f-491a-abcf-5cd3755ec427.png)



Referencais

https://aws.amazon.com/pt/messaging/

https://medium.com/@gcbrandao/google-cloud-pubsub-mensageria-no-gcp-com-java-springboot-e-spring-cloud-8319d37df977

https://diogobemfica.com.br/Introducao-ao-rabbitmq#:~:text=Uma%20fila%20basicamente%20%C3%A9%20a,%C3%A9%20a%20primeira%20a%20sair.