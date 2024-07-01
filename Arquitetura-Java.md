`Conceitos bases para certificação oracle java`

## `Conceito JVM`

![](https://github.com/AndreBonatti/Arquitetura/blob/main/images/JVM_1.png)

**Young Generation**: Os objetos recém-criados começam no Young Generation. O Young Generation é ainda subdividido em um espaço Eden, onde todos os novos objetos se iniciam, e dois espaços Survivor, onde os objetos são movidos do Eden depois de sobreviver a um ciclo do garbage collection. Quando os objetos são coletados ao garbage collection da Young Generation, é um evento menor do garbage collection.

**Old Generation**: Objetos de longa duração são eventualmente movidos da Young Generation para a Old Generation. Quando os objetos são lixo coletado da Old Generation, é um grande evento de garbage collection.

**Permanent Generation**: Metadados como classes e métodos são armazenados na Permanent Generation. As classes que não estão mais em uso podem ser coletadas da Permanent Generation.
<br/>

![](https://github.com/AndreBonatti/Arquitetura/blob/main/images/JVM_3.png)


[Material GC](https://www.oodlestechnologies.com/blogs/Types-of-Garbage-Collectors-in-Java/)<br/>
> Serial Garbage Collector (-XX:+UseSerialGC)<br/>
> Parallel Garbage Collector (-XX:+UseParallelGC) - default java 7,8<br/>
> CMS Garbage Collector (-XX:+UseConcMarkSweepGC)<br/>
> G1 Garbage Collector (–XX:+UseG1GC) - default java 9,10<br/>
> Z Garbage Collector (-XX:+UseZGC) - default java 11 [doc](https://wiki.openjdk.java.net/display/zgc/Main)

<br/><br/>

## Convenções nomenclatura Java

Java adota como padrão o CamelCase: (https://pt.wikipedia.org/wiki/CamelCase)
- Classe: UpperCamelCase, ex.: 
```java
// incorreto
  commonproperties.java
// correto
  CommonProperties.java
```
- Variável: lowerCamelCase, ex.:
```java
// incorreto
  public String NoPessoa;
// correto
  public String noPessoa;
```
- Constantes: UpperCase, ex.: 
```java
// incorreto
  public static final String paramAccountId;
// correto explicitar bem a nomenclatura e colocar tudo em caixa alto
  public static final String PARAM_ACCOUNT_ID;
```
<br />


## `Conceito Orientação Objeto`

`Programação orientada a objetos (POO)`

Orientação a objeto  é um conceito que esta relacionado com a ideia de classificar , organizar e abstrair coisas. 

> O termo orientação a objetos significa organizar  o mundo real como uma coleção de objetos que incorporam estrutura de dados e um conjunto de operações que manipulam estes dados.

O que são classes e objetos?

Uma classe é um gabarito para a definição de objetos. Através da definição de uma classe, descreve-se que propriedades -- ou atributos -- o objeto terá.
Uma classe mantém dois elementos importantes : estrutura e comportamento.

* Uma estrutura representa os atributos que descrevem a classe.
* Um comportamento representa os serviços que a classe suporta.

<br />

```java
public class Carro {

    Double velocidade;
    String modelo;

    public Carro(String modelo) {
        this.modelo = modelo;
        this.velocidade = 0d;
    }

    public void acelerar() {
        /* código do carro para acelerar */
    }

    public void frear() {
        /* código do carro para frear */
    }
}

```

![image](https://user-images.githubusercontent.com/20371636/181511091-4cbee8ff-cc0a-42b9-9df6-8251a575fcde.png)


### `Encapsulamento`

Encapsular significa "ocultar informações"  ele define que cada objeto contém todos os detalhes de implementação necessários sobre como ele funciona e oculta os detalhes internos sobre como ele executa os serviços.

<br />

```java
public class Carro {

    private Double velocidade;
    private String modelo;

    public Carro(String modelo) {
        this.modelo = modelo;
        this.velocidade = 0d;
    }

    public void acelerar() {
        /* código do carro para acelerar */
    }

    public void frear() {
        /* código do carro para frear */
    }

    public Double getVelocidade() {
        return velocidade;
    }

    public String getModelo() {
        return modelo;
    }

    public void setVelocidade(Double velocidade) {
        this.velocidade = velocidade;
    }
    public void setModelo(String modelo) {
        this.modelo = modelo;
    }
}

```
<br />

![image](https://user-images.githubusercontent.com/20371636/181511622-41dbcab4-e4f0-4770-b3b3-5c46bb2f9d1f.png)
<br />

### `Modificadores de acesso`
<br />
![image](https://github.com/AndreBonatti/Arquitetura/assets/20371636/cd26b78b-4011-4ca9-a662-85e03690783a)

<br />

### `Herança`
 
Quando dizemos que uma classe A é um tipo de classe B, dizemos que a classe A herda as características da classe B e que a classe B é mãe da classe A, estabelecendo então uma relação de herança entre ela.

>Herança é um mecanismo que permite que características comuns a diversas classes sejam agrupadas em uma classe base, ou superclasse. A partir de uma classe base, outras classes podem ser especificadas. Cada classe derivada ou subclasse apresenta as características (estrutura e métodos) da classe base e acrescenta a elas o que for definido de particularidade para ela.

<br />

```java
public class Gol extends Carro{

    public Gol(String modelo) {
        super("Volkswagen Gol");
    }

    @Override
    public void acelerar() {
        super.acelerar();
    }
}

```

<br />

### `Interface`

Quando temos métodos comuns a serem implementados por várias classes com comportamentos diferentes, dizemos que a "classe comum" é uma interface, que pode ser "herdada" pelas outras classes. A diferença entre a herança e a interface, que a interface não existe implementação ela só sinaliza os métodos a serem implementados, por isso para na herança se utiliza `extends` e a classe, na interface você implementa so métodos de assinatura com `implements`.


```java
public interface Automovel {
    void acelerar();
    void frear();
}

public class Carro implements Automovel {

    @Override
    public void acelerar() {
        this.mecanismoAceleracao.acelerar();
    }

    @Override
    public void frear() {
        /* código do carro para frear */
    }
}

public class Moto implements Automovel {

    @Override
    public void acelerar() {
        /* código específico da moto para acelerar */
    }

    @Override
    public void frear() {
        /* código específico da moto para frear */
    }
}

```
<br />

### `Polimorfismo`


Polimorfismo significa muitas formas , na orientação a objetos você pode enviar uma mesma mensagem para diferentes objetos e fazê-los responder da maneira correta. Você pode enviar a mensagem de dar marcha-ré para cada objeto semelhante a um carro e cada um vai se comportar de maneira diferente para atender a sua solicitação.

> Polimorfismo (Vem do grego poli = muitas, morphos = forma), é o princípio pelo qual duas ou mais classes derivadas de uma mesma superclasse podem invocar métodos que têm a mesma identificação (assinatura) mas comportamentos distintos, especializados para cada classe derivada, usando para tanto uma referência a um objeto do tipo da superclasse.

<br />

```java

public class Main {
    public static void main(String[] args) {
        Automovel moto = new Moto("Yamaha XPTO-100", new MecanismoDeAceleracaoDeMotos())
        Automovel carro = new Carro("Honda Fit", new MecanismoDeAceleracaoDeCarros())
        List<Automovel> listaAutomoveis = Arrays.asList(moto, carro);
        for (Automovel automovel : listaAutomoveis) {
            automovel.acelerar();
        }
    }
}

```
<br />

### `Abstract`

> Pode-se dizer que as servem como “modelo” para outras classes que dela herdem, não podendo ser instanciada por si só. Para ter um objeto de uma classe abstrata é necessário criar uma classe mais especializada herdando dela e então instanciar essa nova classe. Os métodos da classe abstrata devem então serem sobrescritos nas classes filhas.

```java
/* Classe Pai */
abstract class Conta {

	private double saldo;

	public void setSaldo(double saldo) {
		this.saldo = saldo;
	}

	public double getSaldo() {
		return saldo;
	}

	public abstract void imprimeExtrato();

}

```
<br />

```java
/* Classe Filha */
public class ContaPoupanca extends Conta {

	@Override
	public void imprimeExtrato() {
		System.out.println("### Extrato da Conta ###");

	}
}
```

<br />



## `String, StringBuffer e StringBuilder`

### `String`

Conceito imutável, não há sobreescrita da variável para garantir que, não há acesso através de nenhum método, assim garantindo integridade do valor armazenado. Ponto negativo alta alocação de memória toda vez que se usa uma String diferente, coloca em memória "EDEN" ou em concatenação de String acaba sendo requerido muitos acessos diretos em memória, por isso IDE ou softwares de inspeção de código, colocam como boas práticas conteúdos com String reutilizados várias vezes no código ser transformado em uma STRING STATIC "PERM" para ser criada apenas uma vez e acessada pelas demais.

```java

public class StringTest {

    private char[] array;

    public StringTest(char[] param) {
        this.array = param;
    }

    @Override
    public String toString() {
        return String.valueOf(array);
    }

    public static void main(String[] args) {
        char[] charArray = {'r', 's', 't', 'u', 'v'};
        StringTest test = new StringTest(charArray);
        System.out.printf("Resultado :  %s", test);
    }
}


```


### `StringBuffer`

A diferença para String que o StringBuffer pode ser mutável o valor, assim consumindo menos memória.
O StringBuffer utiliza o conceito de thread safe, no caso abaixo simulamos o conceito utilizando o synchronized no método, ele garante que apenas um faça acesso por vez ao recurso, criando uma fila virtual (FIFO - first in first out), garantido a integridade do dado.
Era o padrão em Collections até o Java 7, mas devido ao overhead (criação da fila e empilhamento de memória) e utilização de Streams e conceito sistemas distribuídos com baixo acoplamento dos dados (NOSQL e BI), essa abordagem está cada vez menos sendo utilizado.

```java

public class StringBufferTest {

    private Character[] buffer = new Character[32];

    public synchronized String getBuffer() {
        return Arrays.toString(buffer);
    }

    /**
     *   Verificando por valor, não por alocação de memória(32)
     */
    private int size() {
        int count = 0;
        for (int i = 0; i < buffer.length; i++) {
            if (buffer[i] instanceof Character) count++;
            else return count;
        }
        return count;
    }

    public synchronized void simulationAppend(char buffer) {
        var size = size();
        int index = (size == 0) ? 0 : size++;
        this.buffer[index] = buffer;
    }

    public static void main(String[] args) {

        // simulação de um processo concorrente

        StringBufferTest stringBufferTest = new StringBufferTest();

        for (int i = 0; i < 5; i++) {

            new Thread(() -> {
                stringBufferTest.simulationAppend('o');
                stringBufferTest.simulationAppend('l');
                stringBufferTest.simulationAppend('a');
                System.out.println(Thread.currentThread().getName() +
                        " Result: " + stringBufferTest.getBuffer());
            }).start();
        }
    }
}


```

### `StringBuilder`

O StringBuilder tem um semelhante ao StringBuffer, a maior diferença fica que o ele não garante a integridade dos dado num ambiente de alta concorrência. Com isso torna muito mais performático que o StringBuffer, mas tem que tomar cuidado o compartilhamento de recurso em sistema distribuídos.<br />
Pelos novos padrões de programação clouds, a centralização fica em camada de serviço, é uma boa prática utilizar o conceito em forma isolado como funções lambdas onde o recurso só usado dentro de um método ou uma chamada com recurso desacoplado.<br />

```java

public class StringBuilderTest {

    private Character[] buffer = new Character[32];

    public String getBuffer() {
        return Arrays.toString(buffer);
    }

    public boolean isValue() { return (size() > 0) ? true : false; }

    private int size() {
        int count = 0;
        for (int i = 0; i < buffer.length; i++) {
            if (buffer[i] instanceof Character) count++;
            else return count;
        }
        return count;
    }

    public void simulationAppend(Character buffer) {
        var size = size();
        int index = (size == 0) ? 0 : size++;
        this.buffer[index] = buffer;
    }

}

```

## `Interface Funcional / Streams`

O paradigma funcional, foi adotado a partir do java 8 com o intuito de deixar a linguagem Java mais dinâmica e menos verbosa. Para essa abordagem foi criado o conceito de interface funcional no java, onde uma interface tem apenas uma assinatura e vincula isso a um método único que pode ser encadeado.

o que é Inteface Funcional
São todas as interfaces que possuem um método à ser implementados, ou em outras palavras, um método abstrato. Isso quer dizer que várias interfaces que já existiam e que atendiam a essa premissa, automaticamente se tornaram interfaces funcionais. 

> @FunctionalInterface<br />
> Por que existe uma anotação para isso? Essa anotação existe para que o desenvolvedor possa forçar um erro de compilação, caso a interface não atenda os requisitos de uma Functional Interface.

As principais Interfaces Funcionais apresentadas no JDK são:

### Function - (Função e BiFunção)

O caso mais simples e geral de um lambda é uma interface funcional com um método que recebe um valor e retorna outro. Esta função de um único argumento é representada pela interface Function , que é parametrizada pelos tipos de seu argumento e um valor de retorno.

> public interface Function<T, R> { … }

```java

List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        
numbers.stream().map(number -> number.doubleValue())
                .forEach(System.out::println);

```

### Supplier - (Fornecedor)

A interface funcional Supplier é outra especialização de Function que não aceita argumentos. É normalmente usado para gera valores de forma lazy. Por exemplo, vamos receber valor da data atual e armazenar chamar o get() para retornar o objeto definido.

> public interface Supplier< T > { … }

```java

Supplier<LocalDate> supplierLocalDate = () -> LocalDate.now();

System.out.println(supplierLocalDate.get());

```

### Consumer - (Consumidor e BiConsumidor)

O Consumer aceita um argumento genérico e não retorna nada. É uma função que representa efeitos colaterais. O lambda passado para o método List.forEach implementa a interface funcional Consumer :

> public interface Consumer< T > { … }

```java

List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
numbers.forEach(number -> System.out.println("Numero: "+ number) );

```
> public interface BiConsumer<T,U> { … }

```java

Map<String, Integer> map= new HashMap<>();
map.put("Pedro", 25);
map.put("Joao", 24);
map.put("Samuel", 30);

map.forEach((name, age) -> System.out.println("Seu nome é : " + name + ", sua idade: " + age));

```

### Predicate - (Predicado e BiPredicado)

A interface funcional Predicate é uma especialização de uma Function que recebe um valor genérico e retorna um booleano. Um caso de uso típico do lambda de predicado é filtrar uma coleção de valores:

> public interface Predicate < T > { … }

```java

List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

List<Integer> collect = list.stream().filter(x -> x > 5).collect(Collectors.toList());

System.out.println(collect);

```

> public interface BiPredicate <T,U> { … }

```java

BiPredicate<String, Integer> filter = (x, y) -> {
    return x.length() == y;
};

boolean result = filter.test("javascript", 6);
System.out.println(result);

boolean result2 = filter.test("java", 4);
System.out.println(result2); 

```

### UnaryOperator e BinaryOperator


> public interface UnaryOperator < T > extends Function <T, T> { … }

As interfaces Operator são casos especiais de uma função que recebe e retorna o mesmo tipo de valor. A interface UnaryOperator recebe um único argumento. 

```java
UnaryOperator<Integer> multiplicar = x -> x * 2;
UnaryOperator<Integer> somar = x -> x + 2;

System.out.println(multiplicar.apply(5));
System.out.println(somar.apply(5));
```

Um dos casos de uso mais interessantes de um BinaryOperator é uma operação de redução. Suponha que queremos agregar uma coleção de inteiros em uma soma de todos os valores.

> public interface BinaryOperator < T > extends Function <T, T, T>{ … }

```java

// Utilização simples
BinaryOperator<Integer> somar = (n1, n2) -> n1 + n2;
System.out.println(somar.apply(3, 4));
```

Especializações de UnaryOperator e BinaryOperator que podem ser usadas com valores primitivos, como DoubleUnaryOperator , IntUnaryOperator , LongUnaryOperator , DoubleBinaryOperator , IntBinaryOperator e LongBinaryOperator.



Referencias

https://www.alura.com.br/artigos/poo-programacao-orientada-a-objetos

https://www.devmedia.com.br/polimorfismo-classes-abstratas-e-interfaces-fundamentos-da-poo-em-java/26387

https://www.macoratti.net/oo_conc2.htm#:~:text=Orienta%C3%A7%C3%A3o%20a%20objeto%20%C3%A9%20um,opera%C3%A7%C3%B5es%20que%20manipulam%20estes%20dados.

***
