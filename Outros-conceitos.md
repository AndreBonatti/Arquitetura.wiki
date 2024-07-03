### `Conceito Random`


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

### `Conceito Lista LIFO x FIFO`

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

### `Conceito criptografia simétrica e assimétrica. O que é hash?`

Criptografia é o processo de codificar informações de forma que apenas pessoas autorizadas possam decifrá-las. Envolve a transformação de dados em um formato ilegível usando algoritmos matemáticos e chaves, tornando os dados ininteligíveis para qualquer pessoa que não tenha a chave de descriptografia adequada. Existem duas formas principais de criptografia:

Criptografia Simétrica:
Neste método, a mesma chave é usada tanto para criptografar quanto para descriptografar os dados. O remetente e o destinatário compartilham essa chave com antecedência. Algoritmos simétricos comuns incluem AES (Advanced Encryption Standard) e DES (Data Encryption Standard).

Criptografia Assimétrica:
Também conhecida como criptografia de chave pública, utiliza um par de chaves - uma chave pública e uma chave privada. A chave pública é usada para criptografar os dados, enquanto a chave privada é usada para descriptografar os dados. As chaves são matematicamente relacionadas, mas é computacionalmente difícil derivar a chave privada da chave pública. RSA (Rivest-Shamir-Adleman) e ECC (Elliptic Curve Cryptography) são exemplos de algoritmos de criptografia assimétrica.


Exemplo utilizando chaves simétrica, a mesma chave que criptgrafa, descrigtografa a mensagem.
```
import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.util.Base64;

public class SymmetricExample {
    public static void main(String[] args) throws Exception {
        String text = "Mensagem secreta";
        String key = "chaveSecreta12345";

        Cipher cipher = Cipher.getInstance("AES");
        SecretKeySpec secretKey = new SecretKeySpec(key.getBytes(), "AES");
        cipher.init(Cipher.ENCRYPT_MODE, secretKey);
        byte[] encryptedBytes = cipher.doFinal(text.getBytes());
        String encryptedText = Base64.getEncoder().encodeToString(encryptedBytes);
        System.out.println("Texto criptografado: " + encryptedText);

        cipher.init(Cipher.DECRYPT_MODE, secretKey);
        byte[] decryptedBytes = cipher.doFinal(Base64.getDecoder().decode(encryptedText));
        String decryptedText = new String(decryptedBytes);
        System.out.println("Texto descriptografado: " + decryptedText);
    }
}
```

Exemplo utilizando chaves assimétrica, para essa existe uma chave que criptogafa e outra que descriptografa, a publica e privada. 
```
import java.security.KeyPair;
import java.security.KeyPairGenerator;
import java.security.PrivateKey;
import java.security.PublicKey;
import javax.crypto.Cipher;
import java.util.Base64;

public class AsymmetricExample {
    public static void main(String[] args) throws Exception {
        String text = "Mensagem secreta";

        // Gerar par de chaves
        KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
        keyPairGenerator.initialize(2048);
        KeyPair keyPair = keyPairGenerator.generateKeyPair();
        PublicKey publicKey = keyPair.getPublic();
        PrivateKey privateKey = keyPair.getPrivate();

        Cipher cipher = Cipher.getInstance("RSA");
        cipher.init(Cipher.ENCRYPT_MODE, publicKey);
        byte[] encryptedBytes = cipher.doFinal(text.getBytes());
        String encryptedText = Base64.getEncoder().encodeToString(encryptedBytes);
        System.out.println("Texto criptografado: " + encryptedText);

        cipher.init(Cipher.DECRYPT_MODE, privateKey);
        byte[] decryptedBytes = cipher.doFinal(Base64.getDecoder().decode(encryptedText));
        String decryptedText = new String(decryptedBytes);
        System.out.println("Texto descriptografado: " + decryptedText);
    }
}
```

Por que Hashing não é considerado uma criptografia?

O conceito de criptografia é que usando métodos de criptografar e descritografar o valor volte ao mesmo estado inicial de valor. Enquanto o hashing não tem essa premissa, ele tem um modelo matemático de ofuscamento/embaralhamento dos dados que são convertidos em um formato e padrões pré definidos, que pode ser Decimal, Hexadecimal, ou qualquer representação plausivel, com tamanho pré definido.
Com isso consegue gerar uma representação de um array de 1kbyte ou de 1giga de informação pode ser representado por um hashing de forma rápida. tendo utilidades para ofuscamneto de dados sensiveis, para validação de arquivo se tirar o hash do arquivo ele sempre tem que retornar o mesmo valor por definição, então se houver diferença estara corrompido o conteúdo, para validação de troca de mensagem, etc...

```
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;

public class SHA256Example {
    public static void main(String[] args) {
        String originalString = "Hello, world!";
        
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] hashBytes = digest.digest(originalString.getBytes());

            // Converter o array de bytes em uma representação hexadecimal
            StringBuilder hexString = new StringBuilder();
            for (byte hashByte : hashBytes) {
                String hex = Integer.toHexString(0xff & hashByte);
                if (hex.length() == 1) {
                    hexString.append('0');
                }
                hexString.append(hex);
            }
            System.out.println("Hash SHA-256 da string '" + originalString + "':");
            System.out.println(hexString.toString());
        } catch (NoSuchAlgorithmException e) {
            System.err.println("Erro: Algoritmo SHA-256 não encontrado.");
            e.printStackTrace();
        }
    }
}
```
