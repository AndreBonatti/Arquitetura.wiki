## `CONCEITO JVM`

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
> Z Garbage Collector (-XX:+UseZGC) - default java 11 [doc](https://wiki.openjdk.java.net/display/zgc/Main)<br/>
<br/><br/>


## `CONCEITO ORIENTAÇÃO OBJETO`


## `CONCEITO SRING, STRINGBUFFER E STRINGBUILDER`

### `String`

Conceito imutável, não há sobreescrita da variável para garantir que, não há acesso através de nenhum método, assim garantindo integridade do valor armazenado.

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

### `StringBuilder`


![](https://github.com/AndreBonatti/Arquitetura/blob/main/images/JVM_2.png)



## `CONCEITO STREAMS`
Conceito do paradigma funcional, foi adotado a partir do java 8, com o intuito de deixar a linguagem mais dinâmica e menos verbosa. Para essa abordagem foi criado o conceito de interface funcional no java, onde uma interface tem apenas uma assinatura e vincula isso a um método único que pode ser encadeado.

***
