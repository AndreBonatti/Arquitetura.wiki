`Conceito Random`


O conceito de "random/aleatório" em computação refere-se à geração de valores ou eventos que não podem ser previstos com precisão e que não seguem um padrão previsível. A aleatoriedade é uma característica fundamental em várias áreas da computação, incluindo segurança, simulações, jogos e algoritmos de otimização.

* Aleatoriedade Pseudoaleatória: Essa forma de aleatoriedade é produzida por algoritmos que geram sequências de números aparentemente aleatórios, mas que na verdade são determinísticas e reproduzíveis. As Pseudoaleatórias são amplamente utilizados em aplicações onde a aleatoriedade verdadeira não é necessária, como simulações, jogos e criptografia.

* Aleatoriedade Verdadeira: Esse tipo de aleatoriedade é baseado em fontes de aleatoriedade física, como ruído atmosférico, movimento térmico ou outros fenômenos imprevisíveis. A aleatoriedade verdadeira é frequentemente usada em aplicações onde a segurança e a imprevisibilidade são críticas, como na geração de chaves criptográficas.

Obs.: Mesmo usando eventos aleatórios como eventos naturais e outros dados reais para a criação da semente 'seed' de um algoritmo pseudo, não o torna aleatório pois se fizer o input/entrada com o mesmo dado, haverá novamente a sequencia e numa representação de aleatoriedade, teria que o input podesse gerar N output/saídas diferentes tornando aleatório.

Mais exemplos matemáticos [random.org](https://www.random.org/)

Exemplo abaixo utilizando java 

```
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Random;
import java.util.Set;

public class Main {

    public static void main(String... args) {

        System.out.println(LocalDateTime.now());
        Set<String> lista = new HashSet<>();
        for (int i = 0; i < 500_000; i++) {
            lista.add(handleRandom(15L, 5, 1_000));
        }
        System.out.println("Lista gerada: " + lista.size());
        System.out.println(LocalDateTime.now());

    }

    public static String handleRandom(Long seed, int loop, int limit) {
        Random random = new Random();
        random.setSeed(seed);
        Integer[] geracao = new Integer[loop];
        for (int i = 0; i < loop; i++) {
            geracao[i] = random.nextInt(limit);
        }
        return geracao.toString();
    }

}
```

`Conceito Lista LIFO x FIFO`

* LIFO

O conceito de LIFO (Last In, First Out) é comumente associado a uma estrutura de dados chamada de pilha. Uma pilha é uma coleção de elementos na qual o último elemento adicionado é o primeiro a ser removido.

Exemplo abaixo usando java e a classe Stack, mas pode ser usado ArrayDeque e LinkedList.

```
import java.util.Stack;

public class Main {

    public static void main(String... args) {
        Stack<Integer> pilha = new Stack<>();

        pilha.push(10);
        pilha.push(20);
        pilha.push(30);

        System.out.println("Elemento do topo: " + pilha.peek());

        System.out.println("Tamanho da pilha: " + pilha.size());
        
        System.out.println("Numero processado : " + pilha.pop());

        System.out.println("Novo elemento do topo: " + pilha.peek());

        System.out.println("Tamanho da pilha: " + pilha.size());
    }
}
```

* FIFO

O conceito de FIFO (First In, First Out) é comumente associado a uma estrutura de dados chamada fila. Em uma fila, o primeiro elemento adicionado é o primeiro a ser removido.

[Lista de prioridades](https://www.freecodecamp.org/portuguese/news/filas-de-prioridades-em-java-explicadas-e-com-exemplos/)

```
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {

        Queue<String> fila = new LinkedList<>();

        fila.add("a");
        fila.add("b");
        fila.add("c");

        fila.forEach((elemento) -> System.out.println("elemento: " + elemento));

        System.out.println(" item processado: " + fila.poll());

        System.out.println("tamanho da fila: " + fila.size());

    }
}
```

`Conceito criptografia simétrica e assimétrica. O que é hash afinal?`
