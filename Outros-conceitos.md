`Conceito Random`


O conceito de "random/aleatório" em computação refere-se à geração de valores ou eventos que não podem ser previstos com precisão e que não seguem um padrão previsível. A aleatoriedade é uma característica fundamental em várias áreas da computação, incluindo segurança, simulações, jogos e algoritmos de otimização.

* Aleatoriedade Pseudoaleatória: Essa forma de aleatoriedade é produzida por algoritmos que geram sequências de números aparentemente aleatórios, mas que na verdade são determinísticas e reproduzíveis. As Pseudoaleatórias são amplamente utilizados em aplicações onde a aleatoriedade verdadeira não é necessária, como simulações, jogos e criptografia.

* Aleatoriedade Verdadeira: Esse tipo de aleatoriedade é baseado em fontes de aleatoriedade física, como ruído atmosférico, movimento térmico ou outros fenômenos imprevisíveis. A aleatoriedade verdadeira é frequentemente usada em aplicações onde a segurança e a imprevisibilidade são críticas, como na geração de chaves criptográficas.

Obs.: Mesmo usando eventos aleatórios como eventos naturais e outros dados reais para a criação da semente 'seed' de um algoritmo pseudo não o torna aleatório pois se fizer o input com o mesmo dado novamente terá a sequencia 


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