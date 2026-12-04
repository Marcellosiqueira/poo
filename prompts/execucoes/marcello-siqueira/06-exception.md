# Execução do prompt 06-exception

Execução de /prompts/06-exception.md com o contexto de /prompts/_context.md

Aluno: Marcello Siqueira

---

## 1. Fundamentos e Motivação

### 1. O que é uma exceção em Java

**Exceção** é um evento que acontece durante a execução e interrompe o fluxo normal das instruções. Na prática, quando a JVM, ou o seu próprio código, encontra uma situação que impede a operação de continuar, ela cria um **objeto** que descreve o problema. Esse objeto é instância de uma classe como `ArithmeticException` ou `NullPointerException`, e a criação dele se chama **lançar a exceção**.

Alguns termos que vamos usar até o fim do roteiro:

| Termo | Significado |
|---|---|
| **Lançar** (*throw*) | Criar o objeto de exceção e interromper a execução no ponto atual |
| **Propagar** | A exceção sobe pela **pilha de chamadas** (*call stack*): sai do método atual, volta para quem o chamou, depois para quem chamou esse, e assim por diante |
| **Capturar** (*catch*) | Um trecho de código intercepta a exceção e decide o que fazer com ela |
| **Stack trace** | O relatório impresso com o tipo da exceção, a mensagem e a sequência de métodos por onde ela passou |

O ponto central é este: **se nenhum método da pilha capturar a exceção, ela chega ao topo, o `main`, e a thread termina.** Num programa de console simples, isso encerra o programa.

O tratamento estruturado (`try`, `catch`, `finally`) permite **separar o código do caminho normal do código que reage a falhas**. Em linguagens sem esse mecanismo, como C, cada função devolve um código de erro (por exemplo, `-1`), e quem chama precisa conferir esse valor em toda chamada. É fácil esquecer, e aí o erro passa em silêncio. Em Java, a exceção não pode ser ignorada sem querer: ou alguém a trata, ou o programa para e mostra onde falhou.

Isso tem ligação direta com POO: exceções são objetos, organizados em uma **hierarquia de classes** com herança. É por isso que um `catch (Exception e)` captura várias exceções diferentes, o mesmo princípio do polimorfismo que você já estudou. Vamos detalhar a hierarquia numa seção própria.

### 2. Exemplo: `ArithmeticException` sem tratamento

```java
/**
 * Demonstra uma divisão inteira por zero SEM tratamento.
 * O objetivo é observar o que a JVM faz quando ninguém captura a exceção.
 */
public class DivisaoSemTratamento {

    public static void main(String[] args) {
        int dividendo = 10;
        int divisor = 0;                       // valor que vai provocar a falha

        System.out.println("Iniciando o cálculo...");

        // Linha 14: divisão inteira por zero. A JVM lança ArithmeticException aqui.
        int resultado = dividendo / divisor;

        // As linhas abaixo NUNCA são executadas: o fluxo foi interrompido acima.
        System.out.println("Resultado: " + resultado);
        System.out.println("Programa finalizado.");
    }
}
```

**Saída no console:**

```
Iniciando o cálculo...
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at DivisaoSemTratamento.main(DivisaoSemTratamento.java:14)
```

O código de saída do processo foi **1**, que indica erro. Com término normal, seria 0.

**Lendo o stack trace por partes:**

1. `Exception in thread "main"`: a exceção não foi tratada na thread principal.
2. `java.lang.ArithmeticException`: o **tipo** da exceção, com o nome completo da classe.
3. `/ by zero`: a **mensagem**, que você obtém com `e.getMessage()`.
4. `at DivisaoSemTratamento.main(DivisaoSemTratamento.java:14)`: **onde** aconteceu, ou seja, classe, método, arquivo e linha. Se a exceção tivesse passado por vários métodos, apareceria uma linha `at ...` para cada um, do mais interno para o mais externo.

Repare que “Programa finalizado.” **não foi impresso**. Tudo o que vinha depois da linha 14 foi abandonado.

**Erro comum:** achar que qualquer divisão por zero lança exceção. Isso vale só para **inteiros** (`int`, `long`). Com `double`, o padrão IEEE 754 é seguido e não há exceção:

```java
System.out.println(10.0 / 0);   // imprime Infinity
System.out.println(0.0 / 0);    // imprime NaN
```

Esse comportamento costuma causar bug silencioso em cálculo financeiro com `double`: o valor `Infinity` segue pelo programa sem ninguém perceber.

#### A mesma operação com tratamento

Só para comparar, aqui está a versão tratada. O `try`/`catch` será detalhado nas próximas seções.

```java
public class DivisaoComTratamento {

    public static void main(String[] args) {
        int dividendo = 10;
        int divisor = 0;

        System.out.println("Iniciando o cálculo...");

        try {
            // Trecho que pode falhar
            int resultado = dividendo / divisor;
            System.out.println("Resultado: " + resultado);
        } catch (ArithmeticException e) {
            // Executado somente se uma ArithmeticException for lançada no try
            System.out.println("Não é possível dividir por zero. Informe outro divisor.");
        }

        // O programa continua normalmente depois do bloco try/catch
        System.out.println("Programa finalizado.");
    }
}
```

**Saída:**

```
Iniciando o cálculo...
Não é possível dividir por zero. Informe outro divisor.
Programa finalizado.
```

O código de saída foi 0. A falha aconteceu do mesmo jeito, mas o programa reagiu a ela e seguiu até o fim.

### 3. Três situações reais em tempo de execução

| # | Situação | Exceção típica | O que o tratamento protege |
|---|---|---|---|
| 1 | Usuário digita “dez” num campo de quantidade | `NumberFormatException` | Uma entrada errada não derruba o sistema, e o usuário pode corrigir o valor |
| 2 | Arquivo de configuração ou planilha não existe, foi movido ou está sem permissão | `FileNotFoundException` / `IOException` | O sistema usa um valor padrão ou avisa qual arquivo falta, em vez de abortar |
| 3 | Código acessa uma posição que não existe numa lista ou array | `ArrayIndexOutOfBoundsException` | A falha fica isolada numa operação, sem derrubar a aplicação inteira, e o log mostra o ponto exato |

Outros casos frequentes que vamos ver mais adiante: perda de conexão com banco de dados ou API (`SQLException`, `IOException`) e objeto não inicializado (`NullPointerException`).

```java
import java.io.FileReader;
import java.io.IOException;

/**
 * Simula três falhas comuns em tempo de execução e mostra
 * como cada uma é tratada sem interromper o programa.
 */
public class SituacoesReais {

    // Situação 1: o usuário digita texto onde se esperava número
    static int converterQuantidade(String entrada) {
        try {
            return Integer.parseInt(entrada);   // lança NumberFormatException se não for número
        } catch (NumberFormatException e) {
            System.out.println("[1] Quantidade inválida: \"" + entrada + "\". Usando 0.");
            return 0;                           // valor seguro para o programa continuar
        }
    }

    // Situação 2: o arquivo de configuração não existe no disco
    // (a sintaxe try(...) com parênteses é o try-with-resources, assunto da última seção)
    static void lerConfiguracao(String caminho) {
        try (FileReader leitor = new FileReader(caminho)) {
            System.out.println("[2] Primeiro caractere: " + (char) leitor.read());
        } catch (IOException e) {
            System.out.println("[2] Arquivo não encontrado: " + caminho + ". Usando configuração padrão.");
        }
    }

    // Situação 3: acesso a uma posição que não existe no array
    static void mostrarItem(String[] itens, int posicao) {
        try {
            System.out.println("[3] Item: " + itens[posicao]);
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("[3] Posição " + posicao + " não existe. A lista tem " + itens.length + " itens.");
        }
    }

    public static void main(String[] args) {
        converterQuantidade("dez");
        lerConfiguracao("config-inexistente.txt");
        mostrarItem(new String[] {"Caneta", "Caderno"}, 5);
        System.out.println("Os três erros foram tratados e o programa chegou ao fim.");
    }
}
```

**Saída:**

```
[1] Quantidade inválida: "dez". Usando 0.
[2] Arquivo não encontrado: config-inexistente.txt. Usando configuração padrão.
[3] Posição 5 não existe. A lista tem 2 itens.
Os três erros foram tratados e o programa chegou ao fim.
```

Uma ressalva técnica importante: a situação 3 aparece aqui só para fins didáticos. Índice fora do limite quase sempre é **bug de programação**, e o certo é corrigir a lógica ou validar com `posicao < itens.length`, não capturar a exceção. Essa distinção entre tratar e prevenir tem uma seção inteira no roteiro. As situações 1 e 2, ao contrário, dependem de fatores externos que o programa não controla, e por isso tratar a exceção é o caminho adequado.

### 4. Deixar a exceção interromper o programa ou tratá-la

| Aspecto | Sem tratamento | Com tratamento e mensagem amigável |
|---|---|---|
| **Continuidade** | A thread termina, e o trabalho em andamento se perde | O programa segue ou oferece nova tentativa |
| **O que o usuário vê** | Stack trace técnico (`java.lang.ArithmeticException: / by zero`), que não diz o que ele deve fazer | “Não é possível dividir por zero. Informe outro divisor.” |
| **Estado dos dados** | Operações pela metade podem deixar arquivo ou registro inconsistente | Dá para desfazer a operação ou liberar recursos (`finally`) |
| **Segurança** | O stack trace expõe nomes de classes, estrutura interna e às vezes caminhos do servidor | O usuário vê a mensagem, e o detalhe técnico vai para o log |
| **Depuração** | Informação técnica completa e imediata | Continua completa **se você registrar a exceção** no log |

O equilíbrio correto são **duas mensagens para dois públicos**: uma mensagem clara para o usuário e o stack trace completo para o desenvolvedor, num log.

**Erro comum mais grave:** o `catch` vazio, que “engole” a exceção.

```java
// ERRADO: o erro desaparece e ninguém fica sabendo
try {
    int resultado = dividendo / divisor;
} catch (ArithmeticException e) {
    // nada aqui
}

// CORRETO: avisa o usuário e preserva a informação técnica
try {
    int resultado = dividendo / divisor;
} catch (ArithmeticException e) {
    System.out.println("Não é possível dividir por zero.");
    System.err.println("Detalhe técnico: " + e);   // em sistemas reais, use um logger
}
```

O `catch` vazio é pior do que não tratar: o programa segue com dados errados e não deixa rastro. Sem tratamento, pelo menos ele para e mostra a linha do problema.

### Síntese da seção

- Exceção é um **objeto** que representa uma falha em tempo de execução e **propaga** pela pilha de chamadas até ser capturado.
- Se ninguém captura, a thread termina e a JVM imprime o **stack trace** (tipo, mensagem e linha).
- Divisão por zero lança `ArithmeticException` só com **inteiros**. Com `double`, o resultado é `Infinity` ou `NaN`.
- Tratar falhas **externas** (entrada do usuário, arquivos, rede) protege a aplicação. Falhas de **lógica** (índice inválido) pedem correção no código.
- A boa prática é mensagem clara para o usuário, detalhe técnico no log e nunca `catch` vazio.

### Referências

- ORACLE. *The Java Tutorials: Lesson: Exceptions*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, capítulo 11 (Exceptions). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Capítulo 10 (Exceptions), itens 69 a 77.
- DEITEL, P.; DEITEL, H. *Java: como programar*. 10. ed. São Paulo: Pearson, 2017. Capítulo 11.
- GOODENOUGH, J. B. Exception handling: issues and a proposed notation. *Communications of the ACM*, v. 18, n. 12, p. 683-696, 1975. É o artigo que originou o modelo de tratamento de exceções que as linguagens modernas adotam.

---

## 2. Delimitando Código com `try`

### 1. Para que serve o bloco `try`

O bloco `try` **marca um trecho de código como monitorado**. Com ele você diz ao compilador e à JVM: “estas instruções podem lançar exceções, e os blocos que vêm logo depois (`catch` e/ou `finally`) dizem como reagir”.

```java
try {
    // instruções monitoradas
} catch (TipoDaExcecao e) {
    // reação, executada somente se TipoDaExcecao for lançada no try
}
```

Quatro regras que definem o comportamento do `try`:

1. **Não existe `try` sozinho.** Ele precisa de pelo menos um `catch` ou de um `finally`, senão o código não compila (`error: 'try' without 'catch', 'finally' or resource declarations`).
2. **A interrupção é imediata.** Quando uma instrução dentro do `try` lança exceção, as instruções seguintes **do próprio `try` não são executadas**. Não existe “voltar e continuar de onde parou”.
3. **O alcance é dinâmico, não só textual.** O `try` monitora também tudo o que os métodos chamados dentro dele executam, em qualquer profundidade. Se você chama `dividir()` dentro do `try` e a falha acontece lá dentro, a exceção sobe até o seu `try`.
4. **Variáveis declaradas no `try` só existem dentro dele.** O bloco cria um escopo próprio, como qualquer par de chaves em Java.

**Critério para delimitar:** coloque no `try` o trecho que pode falhar **mais** as instruções que dependem do resultado dele. No exemplo abaixo, imprimir o resultado só faz sentido se a divisão funcionou, então essa linha fica dentro do `try`. Evite os dois extremos: um `try` envolvendo o `main` inteiro esconde de onde veio o erro, e um `try` muito estreito obriga você a declarar variáveis fora dele só para usá-las depois.

### 2. Exemplo com `Scanner`: leitura de dois números e divisão

```java
import java.util.Scanner;

/**
 * Lê dois inteiros do teclado e divide o primeiro pelo segundo.
 * A divisão fica dentro do try para que a divisão por zero seja tratada.
 */
public class DivisaoComScanner {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);              // linha 10

        try {                                                  // linha 12
            System.out.print("Digite o dividendo: ");          // linha 13
            int dividendo = entrada.nextInt();                 // linha 14
            System.out.print("Digite o divisor: ");            // linha 15
            int divisor = entrada.nextInt();                   // linha 16
            int resultado = dividendo / divisor;               // linha 17
            System.out.println("Resultado: " + resultado);     // linha 18
        } catch (ArithmeticException e) {                      // linha 19
            System.out.println("Erro: o divisor não pode ser zero."); // linha 20
        }                                                      // linha 21

        System.out.println("Fim do programa.");                // linha 23
        entrada.close();                                       // linha 24
    }
}
```

#### Fluxo linha a linha, cenário normal (entrada `20` e `4`)

| Linha | O que acontece |
|---|---|
| 10 | Cria o `Scanner` ligado ao teclado (`System.in`). Fica **fora** do `try` porque precisa existir também na linha 24 |
| 12 | Entra no bloco monitorado. Nada é “executado” no `try` em si, ele só abre a região |
| 13 | Mostra a pergunta |
| 14 | `nextInt()` espera o usuário digitar e converte o texto `"20"` em `int` |
| 15 a 16 | Mesma coisa para o divisor, que recebe 4 |
| 17 | `20 / 4` dá 5, sem exceção |
| 18 | Imprime o resultado |
| 19 a 21 | O `try` terminou sem exceção, então o `catch` é **pulado** |
| 23 a 24 | Segue o fluxo normal e fecha o `Scanner` |

```
Digite o dividendo: 20
Digite o divisor: 4
Resultado: 5
Fim do programa.
```

#### Fluxo linha a linha, divisor zero (entrada `20` e `0`)

| Linha | O que acontece |
|---|---|
| 10 a 16 | Igual ao cenário anterior, com `divisor = 0` |
| 17 | A JVM detecta divisão inteira por zero, cria um objeto `ArithmeticException` e o **lança** |
| 18 | **Não é executada.** O fluxo sai do `try` na hora |
| 19 | A JVM confere se o tipo lançado é compatível com o `catch`. `ArithmeticException` é compatível, então o objeto é atribuído à variável `e` |
| 20 | Executa a reação |
| 23 a 24 | O programa continua normalmente depois do bloco |

```
Digite o dividendo: 20
Digite o divisor: 0
Erro: o divisor não pode ser zero.
Fim do programa.
```

Repare que a variável `resultado` nunca chegou a receber valor. Por isso ela está declarada dentro do `try`: fora dele, o compilador exigiria que você a inicializasse com algum valor artificial.

### 3. Exceção lançada no `try` sem tratamento apropriado

O que acontece se o `try` lança uma exceção que **nenhum `catch` aceita**? Com o mesmo programa, basta digitar texto no lugar do divisor (entrada `20` e `abc`):

| Linha | O que acontece |
|---|---|
| 16 | `nextInt()` não consegue converter `"abc"` e lança `InputMismatchException` |
| 17 a 18 | Não são executadas |
| 19 | A JVM compara: `InputMismatchException` **não é** uma `ArithmeticException` (nenhuma herda da outra). O `catch` é ignorado |
| 23 a 24 | **Também não são executadas.** Como a exceção não foi capturada, ela sai do `try`, sai do `main` e chega ao topo da pilha |

```
Digite o dividendo: 20
Digite o divisor: abc
Exception in thread "main" java.util.InputMismatchException
	at java.base/java.util.Scanner.throwFor(Scanner.java:947)
	at java.base/java.util.Scanner.next(Scanner.java:1602)
	at java.base/java.util.Scanner.nextInt(Scanner.java:2267)
	at java.base/java.util.Scanner.nextInt(Scanner.java:2221)
	at DivisaoComScanner.main(DivisaoComScanner.java:16)
```

Código de saída: 1. Ter um `try` **não protege contra tudo**: ele protege apenas contra os tipos declarados nos `catch`. O stack trace também mostra algo novo em relação à seção anterior: a exceção nasceu **dentro da biblioteca** (`Scanner.throwFor`) e subiu por quatro métodos do `Scanner` até chegar à linha 16 do seu código. Ao ler um stack trace, procure a **primeira linha que pertence ao seu código**. Geralmente é ali que está o que você precisa corrigir ou tratar.

Outro detalhe: `entrada.close()` não rodou. Aqui não faz diferença, porque o processo terminou, mas num servidor que continua rodando isso seria um recurso deixado aberto. Esse é exatamente o problema que o `finally` e o `try-with-resources` resolvem, nas seções finais.

#### Propagação através de métodos chamados dentro do `try`

O segundo programa mostra a regra 3 (alcance dinâmico) e a propagação acontecendo em mais de um nível. O `catch` agora trata `InputMismatchException`, e a divisão foi movida para um método separado:

```java
import java.util.InputMismatchException;
import java.util.Scanner;

/**
 * Mostra que o try monitora também os métodos chamados dentro dele,
 * e o que acontece quando o catch existente não é do tipo lançado.
 */
public class TrySemTratamentoAdequado {

    static int dividir(int a, int b) {
        System.out.println("  [dividir] antes da divisão");
        int r = a / b;                                  // linha 12: pode lançar ArithmeticException
        System.out.println("  [dividir] depois da divisão");
        return r;
    }

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        try {
            int a = entrada.nextInt();
            int b = entrada.nextInt();
            System.out.println("[main] chamando dividir");
            int r = dividir(a, b);                      // linha 23
            System.out.println("[main] resultado: " + r);
        } catch (InputMismatchException e) {            // trata só entrada não numérica
            System.out.println("[main] digite apenas números inteiros");
        }
        System.out.println("[main] fim do programa");
    }
}
```

**Entrada `20 x`** (tipo compatível com o `catch`):

```
[main] digite apenas números inteiros
[main] fim do programa
```

**Entrada `20 0`** (tipo sem `catch` compatível):

```
[main] chamando dividir
  [dividir] antes da divisão
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at TrySemTratamentoAdequado.dividir(TrySemTratamentoAdequado.java:12)
	at TrySemTratamentoAdequado.main(TrySemTratamentoAdequado.java:23)
```

A sequência foi esta:

1. A exceção nasce na linha 12, dentro de `dividir`. Como `dividir` não tem `try`, o método é **abortado** na hora: “depois da divisão” e o `return` nunca acontecem.
2. A exceção volta para quem chamou, a linha 23 do `main`, que **está dentro de um `try`**.
3. A JVM testa o único `catch` disponível, `InputMismatchException`. Não é compatível.
4. Sem mais nada para testar, a exceção sai do `main` e a thread termina. “fim do programa” não aparece.

O stack trace agora tem dois níveis do seu código e se lê **de cima para baixo, do ponto de origem até o ponto de chamada**: a falha foi na linha 12 de `dividir`, que tinha sido chamado pela linha 23 do `main`.

#### Erros comuns nesta etapa

**1. Achar que o fluxo volta para o `try` depois do `catch`.**

```java
try {
    int r = 10 / 0;
    System.out.println("Esta linha roda depois do catch?");  // NÃO. Nunca roda.
} catch (ArithmeticException e) {
    System.out.println("Tratado.");
}
```

Depois do `catch`, a execução continua **abaixo do bloco inteiro**, nunca dentro do `try`. Se você precisa tentar de novo (pedir outro número ao usuário, por exemplo), use um laço envolvendo o `try`. Esse padrão aparece na seção sobre quando tratar ou prevenir erros.

**2. Usar fora do `try` uma variável declarada dentro dele.**

```java
// ERRADO: não compila (cannot find symbol: resultado)
try {
    int resultado = dividendo / divisor;
} catch (ArithmeticException e) {
    System.out.println("Erro.");
}
System.out.println(resultado);

// CORRETO: use a variável dentro do try, onde o valor certamente existe
try {
    int resultado = dividendo / divisor;
    System.out.println(resultado);
} catch (ArithmeticException e) {
    System.out.println("Erro.");
}
```

Declarar `int resultado = 0;` fora do `try` também compila, mas cria o risco de imprimir um 0 que não é resultado de nada. Prefira manter o uso perto do cálculo.

### Síntese da seção

- O `try` delimita um trecho monitorado e **sempre** vem acompanhado de `catch` e/ou `finally`.
- Na primeira exceção, o restante do `try` é abandonado e o fluxo nunca retorna para lá.
- O `try` cobre também os métodos chamados dentro dele: a exceção **propaga** pela pilha até encontrar um `catch` compatível.
- Se nenhum `catch` for compatível, o `try` não ajuda em nada: a exceção continua subindo e, ao sair do `main`, encerra o programa, inclusive pulando o código de limpeza que estiver depois do bloco.
- No stack trace, a primeira linha com o seu código indica onde agir.

### Referências

- ORACLE. *The Java Tutorials: The try Block*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/try.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/try.html)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 14.20 (The try statement). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20)
- ORACLE. *Java SE 21 API: java.util.Scanner*, método `nextInt()`. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html)
- DEITEL, P.; DEITEL, H. *Java: como programar*. 10. ed. São Paulo: Pearson, 2017. Seções 11.3 e 11.4.

---

## 3. Capturando Erros com `catch`

### 1. Por que o `catch` declara o tipo da exceção

Em Java, a sintaxe exige um tipo: `catch (TipoDaExcecao nome)`. Não existe `catch` sem tipo. A declaração funciona como um **filtro**. Quando uma exceção é lançada no `try`, a JVM percorre os `catch` **de cima para baixo** e entra no primeiro em que vale a condição:

```
objetoLançado instanceof TipoDeclaradoNoCatch
```

Como é um teste de `instanceof`, o `catch` aceita o tipo declarado **e todas as suas subclasses**. Isso é polimorfismo: `catch (RuntimeException e)` captura `ArithmeticException`, `InputMismatchException`, `NullPointerException` e qualquer outra subclasse.

Declarar um tipo **específico** é uma decisão de projeto, por três motivos:

1. **Cada falha pede uma reação diferente.** Divisor zero pede outro divisor. Texto no lugar de número pede que o usuário digite de novo. Uma mensagem única (“algo deu errado”) não ajuda ninguém a corrigir o problema.
2. **Você só deve capturar o que sabe tratar.** Um `catch (Exception e)` genérico também captura `NullPointerException` e outros **bugs** que você nem imaginou. O programa segue com uma mensagem errada e o defeito fica escondido.
3. **O compilador usa o tipo para checar o código.** Para exceções checadas (assunto da seção de hierarquia), o `javac` recusa um `catch` de algo que o `try` nunca lança:

```java
import java.io.IOException;

public class CatchInutil {
    public static void main(String[] args) {
        try {
            int r = 10 / 2;
        } catch (IOException e) {          // nada no try lança IOException
            System.out.println("Nunca acontece.");
        }
    }
}
```

```
CatchInutil.java:7: error: exception IOException is never thrown in body of corresponding try statement
        } catch (IOException e) {
          ^
1 error
```

A variável declarada (`e`) dá acesso ao objeto da exceção, com métodos como `e.getMessage()` (a mensagem), `e.getClass().getName()` (o tipo) e `e.printStackTrace()` (o stack trace completo). O escopo dela é apenas o próprio bloco `catch`.

### 2. Programa com dois blocos `catch`

Continuação do exemplo da seção anterior, agora tratando as duas falhas possíveis:

```java
import java.util.InputMismatchException;
import java.util.Scanner;

/**
 * Lê dois inteiros e divide o primeiro pelo segundo.
 * Trata separadamente entrada não numérica e divisão por zero.
 */
public class DivisaoDoisCatch {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);

        try {
            System.out.print("Digite o dividendo: ");
            int dividendo = entrada.nextInt();              // pode lançar InputMismatchException
            System.out.print("Digite o divisor: ");
            int divisor = entrada.nextInt();                // pode lançar InputMismatchException
            int resultado = dividendo / divisor;            // pode lançar ArithmeticException
            System.out.println("Resultado: " + resultado);
        } catch (InputMismatchException e) {
            // Primeiro filtro: o usuário digitou algo que não é inteiro
            System.out.println("Entrada inválida: digite apenas números inteiros.");
        } catch (ArithmeticException e) {
            // Segundo filtro: a leitura funcionou, mas o divisor é zero
            System.out.println("Não é possível dividir por zero. Informe outro divisor.");
        }

        // Executado em todos os cenários em que a exceção foi tratada
        System.out.println("Fim do programa.");
        entrada.close();
    }
}
```

**Pontos que demonstram o conceito:**

- Cada `catch` mapeia **um tipo de falha para uma reação**. A ordem dos blocos segue a ordem natural do fluxo (primeiro a leitura, depois o cálculo), o que facilita a leitura do código.
- No máximo **um** `catch` é executado por exceção. Depois dele, a execução vai direto para depois do último `catch`.
- Uma precisão técnica: entre `InputMismatchException` e `ArithmeticException`, a ordem **não altera o comportamento** e as duas compilam em qualquer sequência. As duas são “irmãs” na hierarquia (ambas herdam de `RuntimeException`, e nenhuma herda da outra), então um objeto nunca é instância das duas ao mesmo tempo. A ordem passa a ter efeito quando há relação de herança entre os tipos, como mostro no item 3.

### 3. Sem `catch` compatível, e o efeito da ordem

#### Quando nenhum `catch` serve

Os dois `catch` acima não cobrem todas as falhas do `nextInt()`. Se a entrada **acabar** antes da leitura (no terminal, o usuário digita `20`, Enter e depois Ctrl+D no Linux/macOS ou Ctrl+Z no Windows), o `Scanner` lança `NoSuchElementException`:

```
Digite o dividendo: 20
Digite o divisor: Exception in thread "main" java.util.NoSuchElementException
	at java.base/java.util.Scanner.throwFor(Scanner.java:945)
	at java.base/java.util.Scanner.next(Scanner.java:1602)
	at java.base/java.util.Scanner.nextInt(Scanner.java:2267)
	at java.base/java.util.Scanner.nextInt(Scanner.java:2221)
	at DivisaoDoisCatch.main(DivisaoDoisCatch.java:17)
```

A JVM testou os dois filtros, nenhum aceitou, e a exceção continuou subindo como na seção anterior: o programa terminou sem imprimir “Fim do programa.”. Com vários `catch`, a regra é a mesma de antes: **se nenhum aceitar, é como se o `try` não existisse** para aquela exceção.

#### Quando a ordem altera o resultado

Esse caso revela um detalhe da biblioteca: `InputMismatchException` **herda de** `NoSuchElementException`.

```
RuntimeException
 └── NoSuchElementException          (a entrada acabou)
      └── InputMismatchException     (havia entrada, mas não era do tipo pedido)
```

Por isso, **a subclasse precisa vir antes da superclasse**. Se a ordem for invertida, o `catch` da superclasse captura tudo, e o da subclasse nunca seria alcançado. O compilador detecta esse código inalcançável e recusa:

```java
// ERRADO: superclasse antes da subclasse
try {
    int numero = entrada.nextInt();
} catch (NoSuchElementException e) {      // já aceita InputMismatchException também
    System.out.println("Faltou entrada.");
} catch (InputMismatchException e) {      // inalcançável
    System.out.println("Entrada inválida.");
}
```

```
OrdemErrada.java:10: error: exception InputMismatchException has already been caught
        } catch (InputMismatchException e) {
          ^
1 error
```

O mesmo acontece com o erro clássico de colocar `Exception` primeiro:

```java
// ERRADO: Exception é superclasse de praticamente tudo
try {
    int r = 10 / 0;
} catch (Exception e) {
    System.out.println("Algo deu errado.");
} catch (ArithmeticException e) {
    System.out.println("Divisão por zero.");
}
```

```
Generica.java:7: error: exception ArithmeticException has already been caught
```

A versão correta, **do mais específico para o mais genérico**:

```java
import java.util.InputMismatchException;
import java.util.NoSuchElementException;
import java.util.Scanner;

public class OrdemCorreta {
    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        try {
            int numero = entrada.nextInt();
            System.out.println("Lido: " + numero);
        } catch (InputMismatchException e) {      // subclasse: mais específico primeiro
            System.out.println("Entrada inválida: digite um número inteiro.");
        } catch (NoSuchElementException e) {      // superclasse: depois
            System.out.println("Nenhum valor foi informado.");
        }
    }
}
```

| Entrada | Saída |
|---|---|
| `7` | `Lido: 7` |
| `sete` | `Entrada inválida: digite um número inteiro.` |
| (fim da entrada, sem digitar nada) | `Nenhum valor foi informado.` |

**Regra prática:** para escolher a ordem, desenhe mentalmente a árvore de herança dos tipos. Filhos antes dos pais. Tipos sem parentesco entre si, em qualquer ordem.

#### Multi-catch, quando a reação é a mesma

Desde o Java 7, se dois tipos recebem **exatamente o mesmo tratamento**, você pode juntá-los com `|`:

```java
} catch (InputMismatchException | ArithmeticException e) {
    System.out.println("Valor inválido: " + e.getClass().getSimpleName());
}
```

Duas restrições: os tipos do multi-catch **não podem ter relação de herança** entre si (`InputMismatchException | NoSuchElementException` não compila, porque seria redundante), e a variável `e` é implicitamente `final`. No nosso programa, as reações são diferentes, então os dois blocos separados são a escolha certa.

### 4. Mensagens exibidas em cada cenário

Saídas de `DivisaoDoisCatch`, no formato de terminal interativo:

**Cenário 1: valores válidos (`20` e `4`)**

```
Digite o dividendo: 20
Digite o divisor: 4
Resultado: 5
Fim do programa.
```

Nenhum `catch` executado.

**Cenário 2: divisor zero (`20` e `0`)**

```
Digite o dividendo: 20
Digite o divisor: 0
Não é possível dividir por zero. Informe outro divisor.
Fim do programa.
```

Primeiro `catch` testado e rejeitado, segundo aceito.

**Cenário 3: texto no divisor (`20` e `abc`)**

```
Digite o dividendo: 20
Digite o divisor: abc
Entrada inválida: digite apenas números inteiros.
Fim do programa.
```

**Cenário 4: texto no dividendo (`vinte`)**

```
Digite o dividendo: vinte
Entrada inválida: digite apenas números inteiros.
Fim do programa.
```

A pergunta do divisor nem aparece: a falha na primeira leitura abandona todo o resto do `try`.

**Cenário 5: entrada encerrada antes do divisor**

Stack trace de `NoSuchElementException`, mostrado no item 3. Sem tratamento.

Repare como as mensagens dos cenários 2 a 4 seguem um padrão: **dizem o que aconteceu e o que o usuário deve fazer**. Mensagens como “Erro!” ou o `e.getMessage()` cru (`/ by zero`) não cumprem esse papel. Para o desenvolvedor, o ideal é registrar também o detalhe técnico num log, como comentei na primeira seção.

### Erros comuns desta seção

1. **`catch (Exception e)` como solução padrão.** Captura bugs junto com as falhas esperadas. Use tipos específicos, e reserve o genérico para um ponto central da aplicação que registra o erro no log.
2. **Superclasse antes da subclasse.** O compilador bloqueia, mas vale entender o motivo: o primeiro `catch` compatível vence.
3. **Achar que vários `catch` podem rodar para a mesma exceção.** Roda no máximo um.
4. **Esquecer que um mesmo método lança mais de um tipo.** `nextInt()` lança `InputMismatchException` **e** `NoSuchElementException` (e `IllegalStateException` se o `Scanner` estiver fechado). A seção *Throws* da documentação oficial de cada método lista o que ele pode lançar. Consulte antes de decidir o que tratar.

### Síntese da seção

- O tipo no `catch` é um filtro do tipo `instanceof`: aceita a classe declarada e suas subclasses.
- Os `catch` são testados de cima para baixo, e só o primeiro compatível é executado.
- Com herança entre os tipos, a subclasse vem primeiro, senão o código não compila. Sem herança, a ordem não altera o comportamento.
- Se nenhum `catch` aceitar, a exceção segue propagando como se não houvesse `try`.
- Uma mensagem boa diz o que aconteceu e o que fazer a seguir.

### Referências

- ORACLE. *The Java Tutorials: The catch Blocks*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/catch.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/catch.html)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 14.20 e seção 11.2.3 (Exception Checking). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20)
- ORACLE. *Java SE 21 API: java.util.InputMismatchException*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/InputMismatchException.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/InputMismatchException.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 73 (Throw exceptions appropriate to the abstraction) e item 77 (Don’t ignore exceptions).

---

## 4. Lançando Exceções com `throw`

### 1. O que significa lançar uma exceção manualmente

Até aqui, quem lançou as exceções foi sempre a **JVM** ou uma **biblioteca**: a JVM lançou `ArithmeticException` ao detectar divisão inteira por zero, e o `Scanner` lançou `InputMismatchException` ao não conseguir converter o texto. Nos dois casos, a regra violada é técnica e o seu código só sofreu a consequência.

Com a instrução `throw`, **o seu código decide** que uma situação é inválida e interrompe o fluxo:

```java
throw new IllegalArgumentException("mensagem explicando o problema");
```

Ela faz duas coisas, nesta ordem:

1. `new IllegalArgumentException(...)` **cria um objeto** comum, como qualquer outro `new`. Criar o objeto, por si só, não lança nada.
2. `throw` **lança** esse objeto: o método é interrompido naquele ponto e a exceção começa a propagar pela pilha, exatamente como as exceções da JVM que vimos antes. A partir daí, `try`, `catch` e propagação funcionam do mesmo jeito.

| Aspecto | Lançamento automático (JVM/biblioteca) | Lançamento manual (`throw`) |
|---|---|---|
| Quem detecta | A JVM ou o código da biblioteca | O seu código, normalmente com um `if` |
| Que regra foi violada | Regra técnica da linguagem ou da API (divisão por zero, índice fora do array, conversão impossível) | **Regra de negócio** que só o seu domínio conhece (idade negativa, saldo insuficiente, CPF inválido) |
| Mensagem | Genérica (`/ by zero`) ou nenhuma | Você escreve, com o contexto do problema |
| Momento | Quando a operação inválida é executada | Antes, assim que o dado inválido é detectado |

O último item é o mais importante. A JVM não sabe que idade negativa é um absurdo: para ela, `-3` é um `int` perfeitamente válido. Se ninguém verificar, o valor entra no objeto, vai para o banco de dados e o erro só aparece muito depois, longe da origem. O `throw` aplica o princípio **fail-fast**: **falhar o mais cedo possível, no ponto onde o problema é identificável.**

Restrições da linguagem: o que vem depois de `throw` precisa ser um objeto do tipo `Throwable` ou de uma subclasse dele. `throw "erro";` ou `throw 42;` não compilam.

### 2. O método `validarIdade(int idade)`

```java
/**
 * Demonstra o lançamento manual de exceção com throw
 * para rejeitar um argumento inválido.
 */
public class ValidacaoIdade {

    /**
     * Valida uma idade.
     *
     * @param idade idade em anos
     * @throws IllegalArgumentException se a idade for negativa
     */
    public static void validarIdade(int idade) {
        if (idade < 0) {
            // Cria o objeto de exceção com uma mensagem descritiva e o lança
            throw new IllegalArgumentException(
                "Idade não pode ser negativa. Valor recebido: " + idade);
        }
        // Só chega aqui se a idade for válida
        System.out.println("Idade " + idade + " válida.");
    }

    public static void main(String[] args) {
        int[] idades = {25, 0, -3, 40};

        // Cada chamada tem seu próprio try: uma idade inválida
        // não impede a validação das seguintes
        for (int idade : idades) {
            try {
                validarIdade(idade);
            } catch (IllegalArgumentException e) {
                System.out.println("Erro: " + e.getMessage());
            }
        }

        // Chamada sem tratamento: a exceção vai até o topo da pilha
        System.out.println("--- chamada sem try ---");
        validarIdade(-7);
        System.out.println("Esta linha não é executada.");
    }
}
```

**Decisões de implementação e o porquê de cada uma:**

- **Por que `IllegalArgumentException`?** É a exceção padrão da biblioteca Java para “o argumento recebido viola o contrato do método”. Antes de criar uma exceção própria, procure uma existente que já tenha o significado certo: quem lê o código entende na hora. O próprio JDK usa essa classe, por exemplo, em `Thread.sleep(-1)` e em `new ArrayList<>(-1)`.
- **Por que validar no início do método?** É a **cláusula de guarda** (*guard clause*): verifica as pré-condições primeiro e lança logo. O restante do método trabalha sabendo que os dados são válidos, sem `if` aninhado.
- **Por que a mensagem inclui o valor recebido?** “Valor recebido: -3” dispensa o desenvolvedor de depurar para descobrir qual valor chegou. Mensagem sem contexto (“Idade inválida”) obriga a reproduzir o erro.
- **Por que `@throws` no Javadoc, mas nada na assinatura?** `IllegalArgumentException` é **não checada** (herda de `RuntimeException`), então o compilador não exige que ela seja declarada. Mesmo assim, documentar faz parte do contrato do método, e Joshua Bloch recomenda isso no *Effective Java* (item 74). A diferença entre checada e não checada é o assunto do item 4.
- **E a idade zero?** O enunciado pede rejeitar negativos, então `0` passa (um recém-nascido tem zero anos completos). Num sistema real, você provavelmente também colocaria um limite superior, como `idade > 150`, para pegar erro de digitação.

### 3. O `main` com valores válidos e inválidos

**Saída:**

```
Idade 25 válida.
Idade 0 válida.
Erro: Idade não pode ser negativa. Valor recebido: -3
Idade 40 válida.
--- chamada sem try ---
Exception in thread "main" java.lang.IllegalArgumentException: Idade não pode ser negativa. Valor recebido: -7
	at ValidacaoIdade.validarIdade(ValidacaoIdade.java:16)
	at ValidacaoIdade.main(ValidacaoIdade.java:38)
```

**O que aconteceu em cada chamada:**

| Valor | Caminho | Resultado |
|---|---|---|
| `25` | `if` falso, imprime | “Idade 25 válida.” |
| `0` | `if` falso (`0 < 0` é falso), imprime | “Idade 0 válida.” |
| `-3` | `if` verdadeiro, `throw` interrompe `validarIdade` antes do `println`. A exceção volta para o `main`, entra no `try` do laço e é capturada | “Erro: ...” e o laço **continua** |
| `40` | Validada normalmente, porque o `try` está **dentro** do `for` | “Idade 40 válida.” |
| `-7` | `throw` lança, mas essa chamada não tem `try` em volta. A exceção sai do `main` | Stack trace, código de saída 1, última linha não executada |

Dois detalhes para observar:

1. **A posição do `try` define o alcance do estrago.** Com o `try` dentro do `for`, uma idade inválida afeta só aquela iteração. Se o `for` inteiro estivesse dentro do `try`, a falha no `-3` encerraria o laço e o `40` nunca seria validado. Esse é o critério de delimitação da seção do `try` aplicado na prática.
2. **O stack trace aponta para o `throw`.** A primeira linha (`ValidacaoIdade.java:16`) é a linha do `throw new ...`, e a segunda (`:38`) é a chamada no `main`. A mensagem que você escreveu aparece inteira depois do nome da classe. Por isso vale escrever mensagens boas: elas vão para o log de produção.

### 4. Diferença entre `throw` e `throws`

As palavras são parecidas, mas têm papéis completamente diferentes:

|  | `throw` | `throws` |
|---|---|---|
| **O que é** | Uma **instrução** (comando executável) | Uma **cláusula da assinatura** do método (declaração) |
| **Onde aparece** | No corpo do método | Depois dos parênteses dos parâmetros |
| **O que faz** | Lança **um objeto** de exceção agora, em tempo de execução | Avisa que o método **pode** lançar certos **tipos**, para o compilador e para quem chama |
| **Seguido de** | Uma instância: `throw new X(...)` | Um ou mais nomes de classe: `throws X, Y` |
| **Quando age** | Execução | Compilação |

```java
//                                        declaração (tipo) ▼
static char lerPrimeiroCaractere(String caminho) throws IOException {
    if (caminho.isBlank()) {
        throw new IllegalArgumentException("Caminho vazio");   // ◄ instrução (objeto)
    }
    // ...
}
```

#### Quando o `throws` é obrigatório

O `throws` passa a ser **exigido pelo compilador** quando o método pode lançar uma **exceção checada** (como `IOException`) e não a trata internamente. A regra do Java, chamada *catch or specify*, é: **ou você captura, ou você declara.**

Sem nenhum dos dois, o código não compila:

```java
import java.io.FileReader;
import java.io.IOException;

public class SemThrows {
    static char lerPrimeiroCaractere(String caminho) {
        FileReader leitor = new FileReader(caminho);   // lança FileNotFoundException (checada)
        return (char) leitor.read();                   // lança IOException (checada)
    }
}
```

```
SemThrows.java:6: error: unreported exception FileNotFoundException; must be caught or declared to be thrown
        FileReader leitor = new FileReader(caminho);
                            ^
SemThrows.java:7: error: unreported exception IOException; must be caught or declared to be thrown
        return (char) leitor.read();
                                 ^
2 errors
```

A mensagem traduz a regra: “deve ser capturada ou declarada para ser lançada”. Com o `throws`, a responsabilidade passa para quem chama:

```java
import java.io.FileReader;
import java.io.IOException;

public class ThrowsChecada {

    // throws repassa a responsabilidade de tratar a IOException para o chamador.
    // Observação: se read() falhar, close() não é chamado. Esse vazamento
    // de recurso é corrigido com finally e try-with-resources, mais adiante.
    static char lerPrimeiroCaractere(String caminho) throws IOException {
        FileReader leitor = new FileReader(caminho);
        char c = (char) leitor.read();
        leitor.close();
        return c;
    }

    public static void main(String[] args) {
        try {
            System.out.println(lerPrimeiroCaractere("nao-existe.txt"));
        } catch (IOException e) {   // o chamador agora é obrigado a tratar ou declarar
            System.out.println("Falha ao ler: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Falha ao ler: nao-existe.txt (No such file or directory)
```

O `throws IOException` cobre também a `FileNotFoundException`, porque ela é subclasse de `IOException`. É a mesma lógica de herança do `catch`.

#### E no `validarIdade`?

`IllegalArgumentException` é **não checada**, então o `throws` é **opcional**. Escrever `public static void validarIdade(int idade) throws IllegalArgumentException` compila e serve como documentação, mas a convenção mais comum é documentar exceções não checadas só no Javadoc (`@throws`) e reservar o `throws` da assinatura para as checadas. A distinção completa entre os dois grupos vem na seção de hierarquia.

### Erros comuns desta seção

**1. Esquecer o `new`.**

```java
throw IllegalArgumentException("negativa");        // ERRADO
throw new IllegalArgumentException("negativa");    // CORRETO
```

```
Confusao.java:4: error: cannot find symbol
            throw IllegalArgumentException("negativa");
                  ^
  symbol:   method IllegalArgumentException(String)
```

Sem `new`, o compilador entende que você está chamando um **método** com esse nome. A mensagem confunde quem não conhece o motivo.

**2. Criar a exceção e não lançar.**

```java
if (idade < 0) {
    new IllegalArgumentException("negativa");   // compila, mas não faz nada
}
```

O objeto é criado e descartado, e o método segue com a idade inválida. Sem `throw`, não há lançamento.

**3. Confundir `throw` com `throws` na assinatura.**

```java
static void validar(int idade) throw IllegalArgumentException { }   // ERRADO: não compila
static void validar(int idade) throws IllegalArgumentException { }  // CORRETO
```

Para memorizar: `throws` com **s** fica na assinatura e lista tipos, no plural. `throw` sem s lança **um** objeto.

**4. Lançar `Exception` ou `RuntimeException` genéricas.**

```java
throw new RuntimeException("erro");   // quem chama não consegue tratar de forma específica
```

Um tipo genérico obriga o chamador a usar `catch (RuntimeException e)`, que captura bugs junto. Prefira um tipo com significado: `IllegalArgumentException` para argumento inválido, `IllegalStateException` para objeto em estado que não permite a operação, ou uma exceção personalizada, que é assunto de uma seção própria.

**5. Validar com `throw` e depois tratar no próprio método.**

```java
// Sem sentido: lança e captura no mesmo lugar
static void validarIdade(int idade) {
    try {
        if (idade < 0) throw new IllegalArgumentException("negativa");
    } catch (IllegalArgumentException e) {
        System.out.println("Erro");
    }
}
```

O objetivo do `throw` é **avisar quem chamou**, que tem o contexto para decidir o que fazer (pedir outro valor, cancelar o cadastro, registrar no log). Capturar no mesmo método esconde a falha de quem precisava saber dela.

### Contextos reais

- **Construtores de entidades:** `new Pessoa(nome, idade)` lança `IllegalArgumentException` se a idade for negativa, garantindo que nunca exista um objeto `Pessoa` inválido. Isso reforça o **encapsulamento**: o objeto protege as próprias regras.
- **Bibliotecas e APIs:** `Objects.requireNonNull(x, "x não pode ser nulo")`, do próprio JDK, é um `throw` pronto para o caso de nulos.
- **Frameworks web:** no Spring, uma validação que lança exceção vira uma resposta HTTP 400 (*Bad Request*) para o cliente.

### Síntese da seção

- `throw` lança manualmente um objeto de exceção: o método para ali e a exceção propaga como qualquer outra.
- A JVM detecta violações técnicas. O `throw` permite detectar violações de **regras de negócio**, o mais cedo possível (fail-fast).
- Use o tipo existente com o significado certo (`IllegalArgumentException` para argumentos) e uma mensagem com o valor recebido.
- `throw` é instrução e lança um objeto. `throws` é declaração na assinatura e lista tipos.
- Para exceções checadas, a regra é capturar ou declarar com `throws`. Para não checadas, o `throws` é opcional, e o Javadoc `@throws` documenta o contrato.

### Referências

- ORACLE. *The Java Tutorials: How to Throw Exceptions*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/throwing.html)
- ORACLE. *The Java Tutorials: Specifying the Exceptions Thrown by a Method*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/declaring.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/declaring.html)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 14.18 (The throw statement) e seção 8.4.6 (Method Throws). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.18](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.18)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 49 (Check parameters for validity), item 72 (Favor the use of standard exceptions) e item 74 (Document all exceptions thrown by each method).
- MEYER, B. Applying “Design by Contract”. *Computer*, v. 25, n. 10, p. 40-51, 1992. Base teórica das pré-condições que o `throw` faz cumprir.

---

## 5. Quando Tratar ou Prevenir Erros

### 1. Critérios para decidir

Existem duas estratégias para lidar com uma situação que pode dar errado. A literatura costuma chamá-las por siglas em inglês:

| Estratégia | Sigla | Ideia | Em Java |
|---|---|---|---|
| **Prevenir** | LBYL, *Look Before You Leap* (“olhe antes de pular”) | Verifica a condição **antes** da operação | `if (divisor != 0) { ... }` |
| **Tratar** | EAFP, *Easier to Ask Forgiveness than Permission* (“é mais fácil pedir perdão que permissão”) | Tenta a operação e reage **se** falhar | `try { ... } catch (...) { ... }` |

Para escolher, faça quatro perguntas, nesta ordem:

**1. A condição pode ser verificada de forma simples e confiável antes da operação?**

`divisor == 0`, `obj != null`, `i < array.length`, `lista.isEmpty()`. Se a resposta é sim, **prevenir** costuma ser melhor. Se verificar exigiria reimplementar a própria operação (por exemplo, checar se um texto é um inteiro válido, considerando sinal, espaços e limite de 32 bits), **tratar** é melhor, porque a operação já faz essa checagem por você.

**2. A condição depende de algo fora do controle do programa?**

Usuário, arquivo, rede, banco de dados, outro processo. O estado externo pode mudar **entre a verificação e a operação**. Um arquivo que existia no `if` pode ter sido apagado um milissegundo depois. Esse problema tem nome: **TOCTOU** (*Time Of Check to Time Of Use*). Nesses casos, a verificação prévia não elimina a falha, então você **precisa tratar** de qualquer jeito.

```java
// A verificação não garante nada: o arquivo pode sumir entre as duas linhas
if (Files.exists(caminho)) {
    String conteudo = Files.readString(caminho);   // ainda pode lançar IOException
}
```

**3. A situação é esperada no uso normal ou é um defeito?**

Divisor zero digitado pelo usuário é **esperado**: vai acontecer. Índice fora do array é quase sempre **defeito** no código. Situação esperada se resolve com lógica normal (prevenção ou tratamento local). Defeito se resolve **corrigindo o código**, não capturando a exceção.

**4. Quem tem contexto para reagir?**

Se o método atual não sabe o que fazer com a falha, ele não deve tratá-la: deve deixar propagar (ou lançar com `throw`, como na seção anterior) até um ponto que saiba. Tratar no lugar errado gera `catch` que só imprime “erro” e segue com dados inválidos.

**Resumo dos critérios:**

| Situação | Estratégia | Exemplo |
|---|---|---|
| Condição simples, sob controle do programa | Prevenir | Divisor zero, objeto nulo, lista vazia |
| Validar exigiria refazer a operação | Tratar | Converter texto em número |
| Depende de recurso externo | Tratar (obrigatório) | Ler arquivo, acessar rede ou banco |
| Defeito de programação | Corrigir o código | Índice fora do array, `NullPointerException` inesperado |
| Argumento que viola o contrato do método | Lançar (`throw`) e deixar o chamador tratar | `validarIdade(-3)` |

### 2. Cenário em que tratar é a melhor estratégia: leitura de dados do usuário

O usuário pode digitar **qualquer coisa**. Para saber se `"vinte"`, `""`, `"-5x"` ou `"99999999999"` são inteiros válidos, você teria que reescrever toda a lógica de conversão. O `Integer.parseInt` já faz isso e avisa com `NumberFormatException`. Então o caminho é tentar e tratar, **dentro de um laço** que repete a pergunta. Aqui resolvemos o problema que ficou pendente na seção do `try`: o fluxo nunca volta para dentro do `try`, então quem garante a nova tentativa é o laço.

```java
import java.util.Scanner;

/**
 * Lê um inteiro do usuário, repetindo a pergunta até receber um valor válido.
 * A conversão é tentada e, se falhar, tratada: estratégia EAFP.
 */
public class LeituraComTratamento {

    static int lerInteiro(Scanner entrada, String pergunta) {
        while (true) {                                      // repete até um return
            System.out.print(pergunta);
            String linha = entrada.nextLine();              // lê a linha inteira como texto
            try {
                return Integer.parseInt(linha.trim());      // sucesso: sai do método com o valor
            } catch (NumberFormatException e) {
                // Falha esperada: avisa e o laço pergunta de novo
                System.out.println("\"" + linha + "\" não é um número inteiro. Tente de novo.");
            }
        }
    }

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        int idade = lerInteiro(entrada, "Digite sua idade: ");
        System.out.println("Idade registrada: " + idade);
        entrada.close();
    }
}
```

**Saída** (entradas `vinte`, linha vazia, `-5x` e `32`):

```
Digite sua idade: vinte
"vinte" não é um número inteiro. Tente de novo.
Digite sua idade:
"" não é um número inteiro. Tente de novo.
Digite sua idade: -5x
"-5x" não é um número inteiro. Tente de novo.
Digite sua idade:  32
Idade registrada: 32
```

**Decisões de implementação:**

- **`while (true)` com `return` dentro do `try`:** o único jeito de sair do laço é uma conversão bem-sucedida. A falha cai no `catch` e o laço continua.
- **`nextLine()` + `Integer.parseInt()` em vez de `nextInt()`:** ler a linha inteira consome tudo o que o usuário digitou de uma vez, inclusive o lixo. Isso evita o bug mostrado logo abaixo.
- **`trim()`:** tolera espaços acidentais em volta do número. Repare que `" 32 "` foi aceito.
- **Mensagem com o valor digitado:** o usuário vê exatamente o que foi recusado.

#### O bug do laço infinito com `nextInt()`

Esse é um dos erros mais comuns de quem está aprendendo. Parece a mesma lógica, mas usando `nextInt()` direto:

```java
// ERRADO: laço infinito
while (true) {
    try {
        int n = entrada.nextInt();
        System.out.println("Lido: " + n);
        break;
    } catch (InputMismatchException e) {
        System.out.println("Inválido, tente de novo.");
    }
}
```

Quando `nextInt()` falha, **o token inválido não é consumido**: o `"abc"` continua na frente do buffer do `Scanner`. Na volta seguinte, `nextInt()` encontra o mesmo `"abc"`, falha de novo, e assim para sempre, sem esperar nova digitação. Com a entrada `abc` seguida de `42` e um contador de segurança, a saída é:

```
Inválido, tente de novo.
Inválido, tente de novo.
Inválido, tente de novo.
... 1.000.000 de tentativas sem nova digitação. Abortando.
```

O `42` nunca foi lido. **Correção** mínima, caso você queira manter o `nextInt()`: descartar o token inválido no `catch`.

```java
} catch (InputMismatchException e) {
    System.out.println("Inválido, tente de novo.");
    entrada.nextLine();   // consome e descarta o resto da linha inválida
}
```

**Observação técnica:** com `Scanner` especificamente, também dá para prevenir com `entrada.hasNextInt()`, que verifica se o próximo token é inteiro sem consumi-lo. As duas abordagens são válidas para console. Escolhi mostrar o tratamento porque o padrão `parseInt` + `NumberFormatException` vale para **qualquer** texto (campo de formulário web, linha de arquivo CSV, parâmetro de URL), situações em que não existe um `hasNextInt()` para consultar.

### 3. Caso em que validar evita o tratamento: divisor zero

Aqui a condição é simples, está totalmente sob controle do programa e não muda entre a verificação e a operação. Um `if` resolve:

```java
import java.util.Scanner;

/**
 * Previne a divisão por zero verificando o divisor antes da operação:
 * estratégia LBYL. Nenhuma ArithmeticException é lançada.
 */
public class DivisaoPrevenida {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);

        System.out.print("Digite o dividendo: ");
        int dividendo = entrada.nextInt();
        System.out.print("Digite o divisor: ");
        int divisor = entrada.nextInt();

        // Validação antecipada: a condição de erro é conhecida e barata de checar
        if (divisor == 0) {
            System.out.println("Não é possível dividir por zero. Informe outro divisor.");
        } else {
            System.out.println("Resultado: " + (dividendo / divisor));
        }

        entrada.close();
    }
}
```

**Saídas:**

```
Digite o dividendo: 20
Digite o divisor: 4
Resultado: 5
```

```
Digite o dividendo: 20
Digite o divisor: 0
Não é possível dividir por zero. Informe outro divisor.
```

**Comparando com a versão da seção do `catch`**, o resultado para o usuário é idêntico, mas a prevenção é melhor aqui:

| Aspecto | `try`/`catch (ArithmeticException)` | `if (divisor == 0)` |
|---|---|---|
| Leitura do código | A regra “divisor não pode ser zero” fica implícita no tipo da exceção | A regra está escrita explicitamente |
| Custo | Criar a exceção monta o stack trace, o que é bem mais caro que uma comparação de inteiros | Uma comparação |
| Risco | O `catch` pode capturar uma `ArithmeticException` vinda de **outro** cálculo no mesmo `try`, mascarando um bug | Nenhum |

Este programa ainda usa `nextInt()` sem tratamento, para isolar o conceito. Numa versão completa, você combinaria as duas estratégias: **tratar** a leitura (com o `lerInteiro` do item 2, porque a entrada é externa) e **prevenir** a divisão (com o `if`, porque a condição é simples). Os dois não competem: cada um cobre um tipo de risco.

### 4. Controle de fluxo versus falhas inesperadas

**Controle de fluxo** é o caminho que o programa segue de acordo com situações **previstas**, usando `if`, `switch`, laços e `return`. “O usuário escolheu a opção 2”, “a lista acabou”, “o divisor é zero” são situações previstas.

**Tratamento de exceções** existe para situações **excepcionais**: falhas que impedem a operação de cumprir seu propósito e que o código local não tem como evitar ou que não deveriam acontecer.

Usar exceção como controle de fluxo é um antipadrão bem conhecido. Exemplo executável:

```java
public class ControleDeFluxo {
    public static void main(String[] args) {
        int[] notas = {7, 9, 5};

        // ANTIPADRÃO: usa a exceção para descobrir o fim do array
        int soma1 = 0;
        try {
            int i = 0;
            while (true) {
                soma1 += notas[i++];
            }
        } catch (ArrayIndexOutOfBoundsException e) {
            // "fim do array"
        }
        System.out.println("Soma (antipadrão): " + soma1);

        // CORRETO: o fim do array é previsível, use a condição do laço
        int soma2 = 0;
        for (int nota : notas) {
            soma2 += nota;
        }
        System.out.println("Soma (correto): " + soma2);
    }
}
```

```
Soma (antipadrão): 21
Soma (correto): 21
```

O resultado é o mesmo, mas a primeira versão tem três problemas:

1. **Esconde a intenção.** Quem lê precisa deduzir que o `catch` significa “acabou o array”.
2. **Mascara bugs.** Se um dia houver um erro de índice **de verdade** dentro do laço (por exemplo, um `notas[i + 1]` escrito por engano), ele será engolido pelo mesmo `catch` e tratado como “fim normal”.
3. **É mais lenta.** Criar uma exceção captura o stack trace inteiro. A JVM otimiza o caminho normal do código, não o caminho excepcional.

**Teste prático para decidir:** se a situação faz parte do caminho normal e você consegue descrevê-la como uma condição, use controle de fluxo. Se ela significa que algo **impediu** a operação de cumprir seu propósito, é exceção.

| Situação | Natureza | Ferramenta |
|---|---|---|
| Fim de uma lista | Prevista | Condição do laço |
| Usuário escolheu “sair” no menu | Prevista | `if`/`switch` |
| Busca não encontrou o registro | Prevista (geralmente) | Retornar `Optional` ou `null`, conforme o caso |
| Divisor zero digitado | Prevista | `if` |
| Texto não numérico num campo numérico | Prevista, mas cara de validar | `try`/`catch` |
| Arquivo sumiu, rede caiu, disco cheio | Inesperada e externa | `try`/`catch` |
| Método recebeu argumento que viola o contrato | Inesperada para o método | `throw` |

Repare que “busca não encontrou” aparece como prevista: um método `buscarCliente(cpf)` que lança exceção quando o cliente não existe obriga todo chamador a usar `try`/`catch` para uma situação corriqueira. O `Optional`, que está na lista de tópicos do Java 8+, foi criado justamente para esse caso.

### Erros comuns desta seção

1. **Validar o que não precisa e não tratar o que precisa:** checar `Files.exists()` e achar que a leitura está garantida (TOCTOU), ou envolver em `try` uma divisão cujo divisor dava para checar.
2. **Capturar exceções que indicam bug** (`NullPointerException`, `ArrayIndexOutOfBoundsException`) para “o programa não cair”. O programa não cai, mas segue errado. Corrija a causa.
3. **Não consumir a entrada inválida do `Scanner`**, gerando laço infinito.
4. **Usar exceção para sair de laço ou decidir caminho**, quando uma condição resolveria.

### Síntese da seção

- **Prevenir** (`if`) quando a condição é simples, barata e está sob controle do programa.
- **Tratar** (`try`/`catch`) quando validar exigiria refazer a operação ou quando a falha depende de algo externo, que pode mudar entre a verificação e o uso.
- **Corrigir o código** quando a exceção indica defeito de programação.
- Para pedir dados de novo ao usuário, use um **laço** em volta do `try` e consuma a entrada inválida.
- Exceção não é controle de fluxo: situações previstas pertencem a `if`, `switch` e laços.

### Referências

- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 69 (Use exceptions only for exceptional conditions) e item 70 (Use checked exceptions for recoverable conditions and runtime exceptions for programming errors).
- ORACLE. *The Java Tutorials: Unchecked Exceptions, The Controversy*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html)
- ORACLE. *Java SE 21 API: java.util.Scanner*, métodos `hasNextInt()` e `nextLine()`. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html)
- MITRE. *CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition*. Disponível em: [https://cwe.mitre.org/data/definitions/367.html](https://cwe.mitre.org/data/definitions/367.html)
- MARTIN, R. C. *Código limpo: habilidades práticas do Agile Software*. Rio de Janeiro: Alta Books, 2009. Capítulo 7 (Tratamento de erro).

---

## 6. Hierarquia de Exceções

### 1. A hierarquia principal

Toda exceção em Java é um **objeto**, e todas as classes de exceção fazem parte de uma única árvore de herança. Por isso o `catch` funciona como filtro de `instanceof`, como vimos: capturar uma classe significa capturar também toda a subárvore abaixo dela.

Os quatro níveis que importam:

**`Throwable`** (`java.lang.Throwable`)

É a **raiz**. Só objetos de `Throwable` ou de subclasses podem ser usados com `throw` e `catch`. É nela que ficam os métodos que todas as exceções herdam:

- `getMessage()`: a mensagem passada no construtor.
- `printStackTrace()`: imprime o stack trace.
- `getStackTrace()`: devolve o stack trace como array, para análise programática.
- `getCause()`: a exceção que originou esta (tema da seção de encadeamento).

`Throwable` se divide em dois ramos com significados bem diferentes:

**`Error`**: problemas **graves no ambiente de execução**, dos quais a aplicação normalmente não consegue se recuperar. A JVM ficou sem memória, a pilha de chamadas estourou, uma classe necessária não foi encontrada. A documentação oficial diz que uma aplicação razoável **não deve tentar capturar** esses erros.

**`Exception`**: condições que uma aplicação **pode querer tratar**. É o ramo com que você trabalha no dia a dia. Dentro dele existe um sub-ramo especial:

**`RuntimeException`**: exceções que, na maioria dos casos, indicam **erro de programação** ou violação de contrato: acessar `null`, índice inválido, argumento ilegal, divisão inteira por zero. Elas podem acontecer em praticamente qualquer linha de código.

A distinção entre `RuntimeException` e o restante de `Exception` é o que define as exceções **checadas** e **não checadas**, assunto do item 3.

### 2. Diagrama textual com exemplos

```
Object
 └── Throwable
      ├── Error                                   (não checada)
      │    └── VirtualMachineError
      │         ├── OutOfMemoryError              (heap esgotado)
      │         └── StackOverflowError            (recursão sem fim)
      │
      └── Exception                               (CHECADA)
           ├── IOException                        (CHECADA)
           │    └── FileNotFoundException         (CHECADA)
           │
           └── RuntimeException                   (não checada)
                ├── NullPointerException
                ├── ArithmeticException
                ├── IllegalArgumentException
                │    └── NumberFormatException
                └── NoSuchElementException
                     └── InputMismatchException
```

Para confirmar que o diagrama corresponde ao JDK real, este programa percorre a cadeia de superclasses de cada exceção:

```java
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.InputMismatchException;

/**
 * Imprime a linhagem (cadeia de superclasses) de várias exceções,
 * usando reflexão: getSuperclass() devolve a classe-mãe, e null ao passar de Object.
 */
public class HierarquiaExcecoes {

    static void imprimirLinhagem(Class<?> classe) {
        StringBuilder linha = new StringBuilder(classe.getSimpleName());
        Class<?> atual = classe.getSuperclass();
        while (atual != null) {                       // sobe até passar de Object
            linha.append(" -> ").append(atual.getSimpleName());
            atual = atual.getSuperclass();
        }
        System.out.println(linha);
    }

    public static void main(String[] args) {
        imprimirLinhagem(FileNotFoundException.class);
        imprimirLinhagem(IOException.class);
        imprimirLinhagem(NullPointerException.class);
        imprimirLinhagem(InputMismatchException.class);
        imprimirLinhagem(ArithmeticException.class);
        imprimirLinhagem(OutOfMemoryError.class);
        imprimirLinhagem(StackOverflowError.class);
    }
}
```

**Saída:**

```
FileNotFoundException -> IOException -> Exception -> Throwable -> Object
IOException -> Exception -> Throwable -> Object
NullPointerException -> RuntimeException -> Exception -> Throwable -> Object
InputMismatchException -> NoSuchElementException -> RuntimeException -> Exception -> Throwable -> Object
ArithmeticException -> RuntimeException -> Exception -> Throwable -> Object
OutOfMemoryError -> VirtualMachineError -> Error -> Throwable -> Object
StackOverflowError -> VirtualMachineError -> Error -> Throwable -> Object
```

#### Exemplos associados a cada nível

| Nível | Exemplo | Quando acontece | Reação adequada |
|---|---|---|---|
| `Exception` (checada) | `IOException` | Arquivo inexistente, disco cheio, conexão interrompida | Tratar: avisar, usar padrão, tentar de novo |
| `RuntimeException` | `NullPointerException` | Chamar método em referência `null` | Corrigir o código |
| `Error` | `OutOfMemoryError` | A JVM não consegue mais alocar objetos | Não capturar. Investigar vazamento ou aumentar memória |

O `OutOfMemoryError` pode ser provocado de propósito, limitando a memória da JVM a 32 MB com a opção `-Xmx32m`:

```java
import java.util.ArrayList;
import java.util.List;

public class EstouroDeMemoria {
    public static void main(String[] args) {
        List<long[]> blocos = new ArrayList<>();
        while (true) {
            blocos.add(new long[1_000_000]);   // cerca de 8 MB por bloco, nunca liberados
        }
    }
}
```

```
$ java -Xmx32m EstouroDeMemoria
Exception in thread "main" java.lang.OutOfMemoryError: Java heap space
	at EstouroDeMemoria.main(EstouroDeMemoria.java:8)
```

Repare que o console diz “Exception in thread” mesmo para um `Error`. Esse texto da JVM é genérico e vale para qualquer `Throwable` não capturado.

#### Capturando por nível

Este programa lança um representante de cada ramo e mostra qual `catch` o recebe:

```java
import java.io.IOException;

/**
 * Lança um exemplo de cada ramo da hierarquia e mostra qual catch o captura.
 */
public class CapturaPorNivel {

    public static void main(String[] args) {
        Throwable[] falhas = {
            new IOException("disco indisponível"),
            new NullPointerException("cliente é null"),
            new ArithmeticException("/ by zero"),
            new OutOfMemoryError("Java heap space")   // criado à mão, só para demonstração
        };

        for (Throwable falha : falhas) {
            try {
                lancar(falha);
            } catch (RuntimeException e) {            // subclasse de Exception: vem ANTES
                System.out.println("caiu em RuntimeException  <- " + e.getClass().getSimpleName());
            } catch (Exception e) {
                System.out.println("caiu em Exception         <- " + e.getClass().getSimpleName());
            } catch (Error e) {
                System.out.println("caiu em Error             <- " + e.getClass().getSimpleName());
            } catch (Throwable t) {                   // exigido pelo compilador (ver abaixo)
                System.out.println("caiu em Throwable         <- " + t.getClass().getSimpleName());
            }
        }
    }

    // Método auxiliar que lança o objeto recebido
    static void lancar(Throwable t) throws Throwable {
        throw t;
    }
}
```

**Saída:**

```
caiu em Exception         <- IOException
caiu em RuntimeException  <- NullPointerException
caiu em RuntimeException  <- ArithmeticException
caiu em Error             <- OutOfMemoryError
```

Dois detalhes ligados às seções anteriores:

- `RuntimeException` vem **antes** de `Exception`, pela regra de ordem do `catch`: subclasse antes da superclasse.
- Sem o último `catch (Throwable t)`, o compilador recusa o programa: `unreported exception Throwable; must be caught or declared to be thrown`. Como `lancar` declara `throws Throwable`, e `Throwable` é **checada**, o compilador exige que o tipo inteiro seja coberto. Cobrir os três ramos conhecidos não basta, porque alguém poderia criar uma subclasse direta de `Throwable`. Esse exemplo é artificial, e o item 3 explica por que nunca se faz isso em código real.

### 3. Exceções checadas e não checadas

A definição está na especificação da linguagem (JLS, seção 11.1.1):

- **Não checadas** (*unchecked*): `RuntimeException`, `Error` e **todas as suas subclasses**.
- **Checadas** (*checked*): **todas as demais**, ou seja, `Throwable`, `Exception` e qualquer subclasse de `Exception` que não esteja abaixo de `RuntimeException`.

O nome vem de quem faz a checagem: para as **checadas**, o **compilador verifica** se cada exceção possível foi tratada ou declarada (a regra *catch or specify* da seção do `throw`). Para as não checadas, o compilador não verifica nada.

|  | Checada | Não checada |
|---|---|---|
| Exemplos | `IOException`, `SQLException`, `FileNotFoundException` | `NullPointerException`, `IllegalArgumentException`, `OutOfMemoryError` |
| Compilador exige `catch` ou `throws`? | Sim | Não |
| Representa | Falha **externa e previsível**, que um código correto ainda pode encontrar | **Bug** ou violação de contrato (`RuntimeException`), ou falha grave do ambiente (`Error`) |
| Quem deve reagir | O chamador, que tem como se recuperar | Quem escreveu o código, corrigindo a causa |

#### Por que a distinção é critério de projeto

A pergunta-chave é: **um programa escrito corretamente pode encontrar essa falha?**

- Um programa perfeito que lê um arquivo **ainda pode** encontrar o arquivo apagado, o disco cheio ou a rede fora do ar. A falha não depende da qualidade do código. Por isso `IOException` é checada: o compilador **obriga** o programador a pensar no que fazer quando ela acontecer.
- Um programa perfeito **nunca** chama método em `null` nem passa idade negativa para `validarIdade`. Se isso acontece, o código está errado. Obrigar `try`/`catch` em toda chamada de método, porque qualquer referência poderia ser `null`, tornaria o código ilegível e não resolveria nada: a solução é corrigir o bug. Por isso essas exceções são não checadas.

#### Como a distinção influencia a assinatura dos métodos

**1. A exceção checada passa a fazer parte do contrato do método.** `throws IOException` na assinatura é tão parte da interface pública quanto o tipo de retorno. Quem chama sabe, sem ler a implementação, que precisa lidar com aquela falha. O compilador garante que ninguém esqueça.

**2. Ela se propaga pelas assinaturas.** Se `a()` chama `b()`, que declara `throws IOException`, então `a()` precisa tratar ou declarar também. Se `main()` chama `a()`, o mesmo vale. Uma exceção checada declarada lá no fundo do sistema pode exigir `throws` em vários níveis acima. Isso tem um efeito sobre o design: a camada que não tem como reagir à falha **não deveria** simplesmente repassá-la para cima com `throws`. A técnica correta é o **encadeamento** (converter para uma exceção da camada atual), assunto de uma seção adiante.

**3. Ela restringe a sobrescrita de métodos.** Um método que sobrescreve outro **não pode declarar exceções checadas novas ou mais amplas** que o método original. Teste:

```java
import java.io.IOException;

class Relatorio {
    void gerar() {
        System.out.println("Relatório base");
    }
}

class RelatorioArquivo extends Relatorio {
    @Override
    void gerar() throws IOException {            // o método original não declara IOException
        throw new IOException("falha ao gravar");
    }
}
```

```
Sobrescrita.java:11: error: gerar() in RelatorioArquivo cannot override gerar() in Relatorio
    void gerar() throws IOException {
         ^
  overridden method does not throw IOException
1 error
```

Isso é uma consequência direta do **princípio da substituição de Liskov** e do polimorfismo. Um código escrito como `Relatorio r = ...; r.gerar();` foi compilado sabendo que `gerar()` não lança exceção checada. Se uma subclasse pudesse lançar `IOException`, esse código receberia uma exceção que o compilador garantiu ser impossível. A subclasse **pode** declarar menos exceções ou subclasses das originais, nunca mais. Para exceções não checadas, não há restrição nenhuma.

**4. Ela atrapalha em lambdas e streams.** As interfaces funcionais do JDK (`Function`, `Consumer`, etc.) não declaram exceções checadas. Por isso, dentro de um `lista.forEach(x -> Files.readString(x))`, o `IOException` precisa ser tratado na própria lambda. Esse é um dos motivos do debate atual sobre exceções checadas: linguagens mais novas da JVM, como Kotlin, e também C#, **não têm** exceções checadas. Em Java elas continuam existindo, e o padrão do mercado é usá-las com moderação.

### Erros comuns desta seção

1. **Capturar `Throwable` ou `Error`.** Captura `OutOfMemoryError` e `StackOverflowError`, situações em que a JVM pode estar instável. Continuar executando só piora o estado. A exceção a essa regra é um ponto central de log no topo da aplicação, que registra e encerra.
2. **Achar que `Exception` é sinônimo de “checada”.** `Exception` é checada, mas engloba `RuntimeException`, que não é. `catch (Exception e)` captura as duas.
3. **Criar exceção própria herdando de `Throwable` ou de `Error`.** Exceções da aplicação herdam de `Exception` (checada) ou `RuntimeException` (não checada). `Error` é reservado para a JVM.
4. **Usar `throws Exception` em tudo para “calar” o compilador.** Funciona, mas destrói a informação do contrato: quem chama não sabe mais quais falhas esperar e é forçado a um `catch` genérico.

### Síntese da seção

- `Throwable` é a raiz. Abaixo dela, `Error` (falhas graves do ambiente) e `Exception` (condições tratáveis), com `RuntimeException` como sub-ramo de `Exception`.
- Não checadas: `RuntimeException`, `Error` e subclasses. Checadas: todo o resto.
- Checadas representam falhas externas que um programa correto ainda pode encontrar, e o compilador obriga a tratar ou declarar.
- Não checadas representam bugs ou falhas graves, e a solução é corrigir o código, não capturar.
- Exceções checadas entram no contrato do método: se propagam pelas assinaturas e limitam a sobrescrita (a subclasse não pode declarar exceções checadas mais amplas).

### Referências

- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 11.1.1 (The Kinds of Exceptions) e seção 8.4.8.3 (Requirements in Overriding and Hiding). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html)
- ORACLE. *Java SE 21 API: java.lang.Throwable*, *java.lang.Error* e *java.lang.RuntimeException*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- ORACLE. *The Java Tutorials: The Catch or Specify Requirement*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/catchOrDeclare.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 70 (Use checked exceptions for recoverable conditions and runtime exceptions for programming errors) e item 71 (Avoid unnecessary use of checked exceptions).
- LISKOV, B.; WING, J. M. A behavioral notion of subtyping. *ACM Transactions on Programming Languages and Systems*, v. 16, n. 6, p. 1811-1841, 1994.

---

## 7. Garantindo Limpeza com `finally`

### 1. Objetivo do bloco `finally` e quando ele executa

O `finally` é um bloco opcional que vem depois do `try` (e dos `catch`, se houver). O código dentro dele **é executado sempre que o `try` termina**, qualquer que seja a forma de término:

```java
try {
    // código que pode falhar
} catch (AlgumaExcecao e) {
    // tratamento (opcional se houver finally)
} finally {
    // limpeza: executado em todos os casos
}
```

O objetivo é **liberar recursos** e **restaurar estado**: fechar arquivos, conexões de banco e sockets, liberar locks, desfazer alterações temporárias. São ações que precisam acontecer tanto no caminho de sucesso quanto no de falha.

**Por que isso é necessário?** Nas seções anteriores, vimos que uma exceção abandona o restante do `try` e, se não for capturada, também todo o código depois do bloco. Lá na seção do `try`, o `entrada.close()` não chegou a rodar quando a exceção escapou. O `finally` resolve exatamente isso.

**Situações em que o `finally` executa:**

| Como o `try` terminou | O `finally` executa? |
|---|---|
| Normalmente, sem exceção | Sim |
| Exceção lançada e capturada por um `catch` | Sim, depois do `catch` |
| Exceção lançada **sem** `catch` compatível | Sim, **antes** da exceção sair do método |
| `return` dentro do `try` ou do `catch` | Sim, antes do retorno efetivo |
| `break` ou `continue` dentro de um laço | Sim |

**Situações em que o `finally` não executa:**

- `System.exit()` chamado dentro do `try` ou do `catch`: a JVM encerra na hora.
- A JVM trava ou o processo é encerrado externamente (por exemplo, `kill -9` ou falta de energia).
- O `try` entra em laço infinito ou fica bloqueado para sempre: ele nunca termina, então o `finally` nunca chega.

### 2. Exemplo com `Scanner` e fechamento no `finally`

#### Por que ler de arquivo

`Scanner` é um recurso que **segura outro recurso por baixo**. Quando ele lê um arquivo, mantém um descritor de arquivo aberto no sistema operacional, e esses descritores são limitados por processo. Esquecer de fechar é um vazamento real.

Com o teclado (`System.in`) a situação é diferente e tem uma pegadinha: `Scanner.close()` **fecha também o `System.in`**, e depois disso nenhum outro `Scanner` do programa consegue ler do teclado. Por isso, em programas de console, a recomendação prática é criar um único `Scanner` para o teclado e fechá-lo só no fim do programa (ou não fechá-lo). O padrão de fechar no `finally` faz sentido real com arquivos, conexões e afins.

Arquivos usados no teste:

`notas-ok.txt`

```
10
20
30
```

`notas-erro.txt`

```
10
vinte
30
```

```java
import java.io.File;
import java.io.FileNotFoundException;
import java.util.InputMismatchException;
import java.util.Scanner;

/**
 * Lê inteiros de um arquivo com Scanner e soma.
 * O Scanner é fechado no finally, haja ou não exceção.
 */
public class SomaNotasFinally {

    static void somarArquivo(String caminho) {
        Scanner leitor = null;                          // declarado fora do try para ser visível no finally
        try {
            leitor = new Scanner(new File(caminho));    // pode lançar FileNotFoundException
            int soma = 0;
            while (leitor.hasNext()) {
                soma += leitor.nextInt();               // pode lançar InputMismatchException
            }
            System.out.println("  Soma: " + soma);
        } catch (FileNotFoundException e) {
            System.out.println("  Arquivo não encontrado: " + caminho);
        } catch (InputMismatchException e) {
            System.out.println("  O arquivo contém um valor que não é inteiro.");
        } finally {
            if (leitor != null) {                       // null se o construtor falhou
                leitor.close();
                System.out.println("  [finally] Scanner fechado.");
            } else {
                System.out.println("  [finally] Nada para fechar.");
            }
        }
    }

    public static void main(String[] args) {
        System.out.println("Cenário 1: arquivo válido");
        somarArquivo("notas-ok.txt");
        System.out.println("Cenário 2: arquivo com valor inválido");
        somarArquivo("notas-erro.txt");
        System.out.println("Cenário 3: arquivo inexistente");
        somarArquivo("nao-existe.txt");
    }
}
```

**Saída:**

```
Cenário 1: arquivo válido
  Soma: 60
  [finally] Scanner fechado.
Cenário 2: arquivo com valor inválido
  O arquivo contém um valor que não é inteiro.
  [finally] Scanner fechado.
Cenário 3: arquivo inexistente
  Arquivo não encontrado: nao-existe.txt
  [finally] Nada para fechar.
```

#### Comportamento em cada cenário

**Cenário 1, sem exceção:** o `try` roda inteiro, os `catch` são pulados, o `finally` fecha o `Scanner`.

**Cenário 2, exceção durante a leitura:** o `Scanner` foi criado e o arquivo está aberto. Ao encontrar `"vinte"`, `nextInt()` lança `InputMismatchException`, o laço é abandonado no meio e o `catch` correspondente executa. Depois dele, o `finally` fecha o `Scanner`. **Sem o `finally`, este é o caso em que o arquivo ficaria aberto**, porque o `close()` no fim do `try` nunca seria alcançado.

**Cenário 3, exceção na criação do recurso:** o construtor do `Scanner` falha, então a atribuição a `leitor` nunca acontece e ele continua `null`. O `finally` executa mesmo assim, e o `if (leitor != null)` evita uma `NullPointerException` dentro do próprio `finally`.

**Detalhes de implementação que vale entender:**

- **`Scanner leitor = null;` fora do `try`:** se fosse declarado dentro, a variável não existiria no `finally`, pela regra de escopo da seção do `try`. O valor inicial `null` é obrigatório, senão o compilador acusa que a variável pode não ter sido inicializada.
- **`if (leitor != null)` no `finally`:** sem ele, o cenário 3 geraria uma `NullPointerException` **dentro do `finally`**, que substituiria a falha original. Exceções lançadas no `finally` são um problema sério, como mostro no item 3.
- **Esse código é verboso**, e essa é a crítica principal ao padrão `try`/`finally`: declarar fora, inicializar com `null`, checar `null` antes de fechar. É exatamente esse incômodo que o `try-with-resources`, última seção do roteiro, elimina.

### 3. `finally` com retornos antecipados e outros desvios

O programa abaixo testa cada forma de sair do `try`:

```java
public class FinallyComReturn {

    // return dentro do try
    static int buscarNoTry() {
        try {
            System.out.println("  [try] retornando 1");
            return 1;
        } finally {
            System.out.println("  [finally] executado antes do retorno efetivo");
        }
    }

    // return dentro do catch
    static int buscarNoCatch() {
        try {
            int x = 10 / 0;
            return x;
        } catch (ArithmeticException e) {
            System.out.println("  [catch] retornando -1");
            return -1;
        } finally {
            System.out.println("  [finally] executado mesmo com return no catch");
        }
    }

    // try + finally, sem catch: a exceção não é tratada
    static void semCatch() {
        try {
            System.out.println("  [try] dividindo por zero sem catch");
            int x = 10 / 0;
        } finally {
            System.out.println("  [finally] executado antes da exceção sair do método");
        }
    }

    // break dentro de um laço
    static void dentroDeLaco() {
        for (int i = 1; i <= 3; i++) {
            try {
                if (i == 2) {
                    System.out.println("  [try] i=2, break");
                    break;
                }
                System.out.println("  [try] i=" + i);
            } finally {
                System.out.println("  [finally] i=" + i);
            }
        }
    }

    // ANTIPADRÃO: return dentro do finally
    @SuppressWarnings("finally")
    static int returnNoFinally() {
        try {
            throw new IllegalStateException("erro importante");
        } finally {
            return 0;
        }
    }

    public static void main(String[] args) {
        System.out.println("1) return no try");
        System.out.println("  valor: " + buscarNoTry());
        System.out.println("2) return no catch");
        System.out.println("  valor: " + buscarNoCatch());
        System.out.println("3) break dentro de laço");
        dentroDeLaco();
        System.out.println("4) return no finally (antipadrão)");
        System.out.println("  valor: " + returnNoFinally() + "  (a IllegalStateException sumiu)");
        System.out.println("5) exceção sem catch");
        semCatch();
    }
}
```

**Saída:**

```
1) return no try
  [try] retornando 1
  [finally] executado antes do retorno efetivo
  valor: 1
2) return no catch
  [catch] retornando -1
  [finally] executado mesmo com return no catch
  valor: -1
3) break dentro de laço
  [try] i=1
  [finally] i=1
  [try] i=2, break
  [finally] i=2
4) return no finally (antipadrão)
  valor: 0  (a IllegalStateException sumiu)
5) exceção sem catch
  [try] dividindo por zero sem catch
  [finally] executado antes da exceção sair do método
Exception in thread "main" java.lang.ArithmeticException: / by zero
	at FinallyComReturn.semCatch(FinallyComReturn.java:30)
	at FinallyComReturn.main(FinallyComReturn.java:71)
```

**Análise de cada caso:**

1. **`return` no `try`:** o valor `1` é calculado, o `finally` executa e só então o método devolve o valor. O “valor: 1” aparece depois do `[finally]`.
2. **`return` no `catch`:** mesma lógica. O `finally` roda entre o `return -1` e a devolução.
3. **`break`:** quando `i` vale 2, o `break` sai do laço, mas o `finally` daquela iteração ainda executa. O mesmo vale para `continue`.
4. **`return` no `finally`:** a `IllegalStateException` foi lançada, mas o `return 0` do `finally` **descartou** a exceção, e o método retornou normalmente. Ninguém fica sabendo do erro. Por isso o compilador avisa quando você ativa a verificação (`javac -Xlint:finally`):

```
FinallyComReturn.java:58: warning: [finally] finally clause cannot complete normally
```

O aviso foi suprimido só para demonstrar. **Nunca use `return` no `finally`.**

5. **`try` + `finally` sem `catch`:** o `finally` executou e, depois dele, a exceção **continuou propagando** e encerrou o programa. O `finally` **não trata** a exceção: ele só garante a limpeza no caminho. Essa combinação é útil quando o método atual não sabe tratar a falha, mas precisa liberar o recurso antes de repassá-la (é o critério “quem tem contexto para reagir”, da seção anterior).

#### `System.exit` impede o `finally`

```java
public class FinallyComExit {
    public static void main(String[] args) {
        try {
            System.out.println("[try] chamando System.exit(0)");
            System.exit(0);
        } finally {
            System.out.println("[finally] esta linha NÃO aparece");
        }
    }
}
```

```
[try] chamando System.exit(0)
```

A JVM encerra imediatamente e o `finally` não roda. Esse é um motivo para evitar `System.exit` no meio da lógica da aplicação.

#### Situações práticas em que o `finally` é essencial

- **Conexões com banco de dados:** os bancos têm um limite de conexões simultâneas, geralmente gerenciadas por um *pool*. Um método que retorna cedo (por exemplo, “registro não encontrado, `return null`”) sem devolver a conexão ao pool deixa uma conexão presa. Depois de algumas dezenas de chamadas, o pool esgota e **o sistema inteiro para** de acessar o banco, por causa de uma falha que aconteceu horas antes.
- **Locks em programação concorrente:** com `ReentrantLock`, o padrão oficial da documentação é `lock.lock(); try { ... } finally { lock.unlock(); }`. Se o `unlock()` não acontece por causa de uma exceção ou de um `return` antecipado, todas as outras threads que precisam do lock ficam bloqueadas para sempre. Isso aparece no tópico de concorrência do programa.
- **Arquivos temporários e gravação:** um arquivo aberto para escrita e não fechado pode ficar com dados não gravados (presos em buffer) ou bloqueado para outros programas, como acontece no Windows.
- **Restaurar estado temporário:** um método que altera algo durante a execução (desabilita um botão da interface, muda o cursor para “carregando”, ativa um modo especial) precisa desfazer a alteração mesmo que a operação falhe, senão a interface fica travada no estado intermediário.

O ponto comum é este: o **retorno antecipado** é tão perigoso quanto a exceção, porque também pula o código de limpeza escrito no fim do bloco. O `finally` cobre as duas situações.

### Erros comuns desta seção

1. **`return` dentro do `finally`:** descarta exceções e sobrescreve o valor retornado pelo `try`/`catch`. Nunca faça.
2. **Lançar exceção dentro do `finally`:** a nova exceção **substitui** a original, e a causa real do problema some do stack trace. Se o `close()` pode lançar exceção, trate-a dentro do próprio `finally`. Essa é mais uma complicação que o `try-with-resources` resolve.
3. **Esquecer a checagem de `null`:** se a criação do recurso falha, a variável continua `null` e o `close()` gera `NullPointerException` no `finally`.
4. **Achar que `finally` trata a exceção:** ele não captura nada. Sem `catch`, a exceção continua propagando depois do `finally`.
5. **Fechar o `Scanner` do teclado no meio do programa:** isso fecha o `System.in`, e leituras posteriores falham com `NoSuchElementException`.

### Síntese da seção

- O `finally` executa sempre que o `try` termina: sem exceção, com exceção tratada, com exceção não tratada, com `return`, `break` ou `continue`.
- Ele não executa com `System.exit()`, travamento da JVM ou `try` que nunca termina.
- Sua função é liberar recursos e restaurar estado. Ele não trata exceções.
- Recurso usado no `finally` deve ser declarado fora do `try`, inicializado com `null` e checado antes de fechar.
- Nunca use `return` nem deixe exceções escaparem de dentro do `finally`.
- Retornos antecipados pulam código de limpeza tanto quanto exceções, e o `finally` cobre os dois casos.

### Referências

- ORACLE. *The Java Tutorials: The finally Block*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/finally.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/finally.html)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 14.20.2 (Execution of try-finally and try-catch-finally). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.2)
- ORACLE. *Java SE 21 API: java.util.Scanner*, método `close()`, e *java.util.concurrent.locks.ReentrantLock*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 9 (Prefer try-with-resources to try-finally).
- GOETZ, B. et al. *Java Concurrency in Practice*. Boston: Addison-Wesley, 2006. Capítulo 13 (Explicit Locks).

---

## 8. Encadeamento de Exceções

### 1. O que é e por que preservar a causa

**Encadeamento de exceções** (*exception chaining*) é a técnica de capturar uma exceção e lançar outra, **guardando a primeira dentro da segunda como “causa”**. O resultado é uma cadeia: a exceção externa aponta para a que a provocou, que pode apontar para outra, e assim por diante.

```java
catch (NumberFormatException e) {
    throw new IllegalArgumentException("mensagem do nível atual", e);
    //                                                            ▲ a causa original
}
```

O suporte está na classe `Throwable`, desde o Java 1.4:

| Recurso | Função |
|---|---|
| Construtor `(String mensagem, Throwable causa)` | Cria a nova exceção já com a causa anexada |
| Construtor `(Throwable causa)` | Usa a causa e copia a mensagem dela |
| `getCause()` | Devolve a causa, ou `null` se não houver |
| `initCause(Throwable causa)` | Anexa a causa depois da criação, para classes antigas que não têm o construtor com causa. Só pode ser chamado uma vez |

#### Por que trocar a exceção, em vez de deixar a original subir?

Porque cada camada do sistema fala de um **nível de abstração** diferente. Um serviço de cadastro de clientes não deveria expor a quem o chama que internamente usa `Integer.parseInt`. Para quem chama, o fato relevante é “o cadastro falhou porque a idade é inválida”. Joshua Bloch chama isso de **tradução de exceções** (*exception translation*): lançar exceções adequadas à abstração da camada. Isso também resolve o problema visto na seção de hierarquia, em que uma exceção checada do fundo do sistema obrigaria `throws` em todas as camadas acima.

#### Por que preservar a causa?

Porque a tradução, feita sem cuidado, **destrói informação**. A exceção nova sabe o que deu errado no nível atual, mas só a original sabe **onde e por que** o problema começou. Sem a causa, o desenvolvedor que lê o log vê “idade inválida” e não sabe se veio de um espaço no meio do número, de uma letra, de um valor grande demais para `int` ou de outra parte do código. O encadeamento oferece as duas visões ao mesmo tempo:

- **Mensagem da exceção externa:** contexto de negócio, útil para o usuário e para entender o impacto.
- **Cadeia de causas:** detalhe técnico com a linha exata de origem, útil para depurar.

### 2. Conversão de texto em número com causa anexada

```java
/**
 * Demonstra encadeamento de exceções: a NumberFormatException original
 * é preservada como causa da IllegalArgumentException lançada.
 */
public class ConversaoEncadeada {

    /**
     * Converte o texto de uma idade em inteiro.
     *
     * @throws IllegalArgumentException se o texto não for um inteiro válido
     */
    static int converterIdade(String texto) {
        try {
            return Integer.parseInt(texto);
        } catch (NumberFormatException e) {
            // Segundo argumento: a exceção original vira a "causa" da nova
            throw new IllegalArgumentException(
                "Idade inválida no cadastro: \"" + texto + "\"", e);
        }
    }

    // Versão SEM encadeamento, para comparação
    static int converterIdadeSemCausa(String texto) {
        try {
            return Integer.parseInt(texto);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException(
                "Idade inválida no cadastro: \"" + texto + "\"");   // causa descartada
        }
    }

    public static void main(String[] args) {
        System.out.println("=== 1) Valor válido ===");
        System.out.println("Idade: " + converterIdade("42"));

        System.out.println("\n=== 2) Sem encadeamento ===");
        try {
            converterIdadeSemCausa("4 2");
        } catch (IllegalArgumentException e) {
            e.printStackTrace(System.out);
        }

        System.out.println("\n=== 3) Com encadeamento ===");
        try {
            converterIdade("4 2");
        } catch (IllegalArgumentException e) {
            e.printStackTrace(System.out);
        }

        System.out.println("\n=== 4) Percorrendo a cadeia com getCause() ===");
        try {
            converterIdade("vinte");
        } catch (IllegalArgumentException e) {
            Throwable atual = e;
            int nivel = 0;
            while (atual != null) {                 // getCause() devolve null no fim da cadeia
                System.out.println("nível " + nivel + ": "
                    + atual.getClass().getSimpleName() + " -> " + atual.getMessage());
                atual = atual.getCause();
                nivel++;
            }
        }
    }
}
```

**Decisões de implementação:**

- **Por que `IllegalArgumentException`?** `NumberFormatException` já é subclasse de `IllegalArgumentException` (vimos no diagrama da hierarquia). A tradução, aqui, não muda tanto o tipo quanto **adiciona contexto de negócio** (“no cadastro”). Na prática, o ganho maior aparece quando a tradução cruza camadas, como no exemplo de três níveis mais abaixo.
- **O `throw` está dentro do `catch`:** o método não engole a falha. Ele a **reformula** e devolve para quem chamou, coerente com a seção do `throw`: o chamador decide o que fazer.
- **A mensagem inclui o valor recebido entre aspas:** com aspas, espaços e caracteres invisíveis ficam visíveis no log. Repare que `"4 2"` mostra o espaço no meio.
- **`printStackTrace(System.out)`:** por padrão, `printStackTrace()` escreve em `System.err`. O `System.out` foi passado só para a saída aparecer em ordem no console junto com os outros textos.

### 3. Imprimindo o stack trace completo e lendo a cadeia

#### Sem encadeamento

```
java.lang.IllegalArgumentException: Idade inválida no cadastro: "4 2"
	at ConversaoEncadeada.converterIdadeSemCausa(ConversaoEncadeada.java:27)
	at ConversaoEncadeada.main(ConversaoEncadeada.java:38)
```

O trace aponta para a linha do `throw` (27), não para o `parseInt` que realmente falhou. A informação de que a origem foi uma `NumberFormatException`, e em que ponto do `parseInt`, foi perdida.

#### Com encadeamento

```
java.lang.IllegalArgumentException: Idade inválida no cadastro: "4 2"
	at ConversaoEncadeada.converterIdade(ConversaoEncadeada.java:17)
	at ConversaoEncadeada.main(ConversaoEncadeada.java:45)
Caused by: java.lang.NumberFormatException: For input string: "4 2"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at ConversaoEncadeada.converterIdade(ConversaoEncadeada.java:14)
	... 1 more
```

**Como ler:**

1. **Primeiro bloco:** a exceção externa, com a mensagem de negócio e o caminho até o `throw` (linha 17).
2. **`Caused by:`:** a causa, com o tipo, a mensagem técnica original e o próprio stack trace. A última linha do seu código nesse bloco (`converterIdade`, linha 14) é a chamada ao `parseInt`, ou seja, a **origem real**.
3. **`... 1 more`:** não indica informação perdida. É uma abreviação: as últimas N linhas do trace da causa são **idênticas** às do bloco de cima, então a JVM omite as repetidas. Aqui a linha omitida é `at ConversaoEncadeada.main(...)`, que já aparece no primeiro bloco.

**Regra de leitura:** em uma cadeia, o **último `Caused by`** é a **causa raiz**, onde o problema começou. Os blocos de cima explicam como ele foi interpretado em cada camada.

#### Percorrendo a cadeia por código

```
nível 0: IllegalArgumentException -> Idade inválida no cadastro: "vinte"
nível 1: NumberFormatException -> For input string: "vinte"
```

O laço com `getCause()` é útil quando o programa precisa **reagir** à causa raiz, por exemplo, para decidir se uma operação vale nova tentativa dependendo de a origem ser uma falha de rede.

#### Cadeia com três camadas

Num sistema real, a cadeia cruza várias camadas. Este exemplo simula a importação de clientes de um arquivo, em que alguém digitou a letra **O** no lugar do zero em “30”:

```java
/**
 * Cadeia com três níveis, simulando camadas de uma aplicação:
 * leitura do arquivo -> conversão do valor -> serviço de cadastro.
 */
public class CadeiaTresNiveis {

    // Exceção da camada de serviço (exceções personalizadas são a próxima seção)
    static class CadastroException extends Exception {
        CadastroException(String mensagem, Throwable causa) {
            super(mensagem, causa);                 // repassa a causa para Throwable
        }
    }

    // Camada de baixo: conversão do dado bruto
    static int lerIdadeDoArquivo(String linha) {
        try {
            return Integer.parseInt(linha);
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("Linha com idade inválida: \"" + linha + "\"", e);
        }
    }

    // Camada de serviço: fala em termos de negócio (cliente, importação)
    static void importarCliente(String nome, String linhaIdade) throws CadastroException {
        try {
            int idade = lerIdadeDoArquivo(linhaIdade);
            System.out.println("Importado: " + nome + ", " + idade);
        } catch (IllegalArgumentException e) {
            throw new CadastroException("Falha ao importar o cliente " + nome, e);
        }
    }

    public static void main(String[] args) {
        try {
            importarCliente("Ana", "3O");           // letra O no lugar do zero
        } catch (CadastroException e) {
            System.out.println("Mensagem para o usuário: " + e.getMessage());
            System.out.println("\nStack trace para o log:");
            e.printStackTrace(System.out);
        }
    }
}
```

**Saída:**

```
Mensagem para o usuário: Falha ao importar o cliente Ana

Stack trace para o log:
CadeiaTresNiveis$CadastroException: Falha ao importar o cliente Ana
	at CadeiaTresNiveis.importarCliente(CadeiaTresNiveis.java:29)
	at CadeiaTresNiveis.main(CadeiaTresNiveis.java:35)
Caused by: java.lang.IllegalArgumentException: Linha com idade inválida: "3O"
	at CadeiaTresNiveis.lerIdadeDoArquivo(CadeiaTresNiveis.java:19)
	at CadeiaTresNiveis.importarCliente(CadeiaTresNiveis.java:26)
	... 1 more
Caused by: java.lang.NumberFormatException: For input string: "3O"
	at java.base/java.lang.NumberFormatException.forInputString(NumberFormatException.java:67)
	at java.base/java.lang.Integer.parseInt(Integer.java:662)
	at java.base/java.lang.Integer.parseInt(Integer.java:778)
	at CadeiaTresNiveis.lerIdadeDoArquivo(CadeiaTresNiveis.java:17)
	... 2 more
```

Cada nível conta uma parte da história:

| Nível | Exceção | O que informa |
|---|---|---|
| Serviço | `CadastroException` | **Qual** operação de negócio falhou e para qual cliente |
| Conversão | `IllegalArgumentException` | **Qual dado** estava errado (“3O”) |
| Raiz | `NumberFormatException` | **Onde** a falha técnica ocorreu (linha 17, dentro do `parseInt`) |

Repare em duas coisas:

- **Separação de públicos:** o usuário vê só a mensagem do nível de cima (“Falha ao importar o cliente Ana”). O desenvolvedor recebe a cadeia inteira no log. É a ideia de “duas mensagens para dois públicos” da primeira seção, agora com estrutura.
- **Conversão entre checada e não checada:** a `IllegalArgumentException` (não checada) foi traduzida para `CadastroException` (checada). A camada de serviço decidiu que a falha de importação é uma situação **recuperável** que o chamador deve tratar obrigatoriamente. O caminho inverso também é comum: encapsular uma `IOException` checada numa exceção não checada (o JDK tem `UncheckedIOException` para isso), por exemplo para usá-la dentro de uma lambda.

### Erros comuns desta seção

**1. Perder a causa ao relançar.** É o erro mais frequente, e o caso 2 do exemplo mostra o efeito:

```java
// ERRADO: causa descartada
catch (NumberFormatException e) {
    throw new IllegalArgumentException("Idade inválida");
}

// ERRADO TAMBÉM: guarda só o texto da causa, perde tipo e stack trace
catch (NumberFormatException e) {
    throw new IllegalArgumentException("Idade inválida: " + e.getMessage());
}

// CORRETO
catch (NumberFormatException e) {
    throw new IllegalArgumentException("Idade inválida", e);
}
```

**2. Criar exceção personalizada sem o construtor com causa.** Se a sua classe só tem `MinhaExcecao(String mensagem)`, ninguém consegue encadear. Sempre inclua o construtor `(String mensagem, Throwable causa)` chamando `super(mensagem, causa)`, como em `CadastroException`.

**3. Registrar no log e relançar em cada camada** (*log and throw*). Se cada camada faz `log(e)` e depois `throw new ...(e)`, a mesma falha aparece três vezes no log, e parece que foram três erros. Registre **uma vez**, no ponto em que a exceção é finalmente tratada. Se o objeto tem a cadeia completa, um único log mostra tudo.

**4. Encapsular sem adicionar nada.** `throw new RuntimeException(e)` sem mensagem e sem mudança de abstração só cria um nível extra no stack trace. Encadeie quando a nova exceção acrescenta **contexto** (qual cliente, qual operação) ou **traduz a abstração** para a camada atual.

### Síntese da seção

- Encadear é lançar uma nova exceção guardando a original como **causa**, pelo construtor `(mensagem, causa)` ou por `initCause`.
- A nova exceção traz o contexto da camada atual, e a causa preserva tipo, mensagem e linha de origem.
- No stack trace, cada `Caused by:` é um nível da cadeia. O **último** é a causa raiz. `... N more` só abrevia linhas repetidas.
- `getCause()` permite percorrer a cadeia por código.
- Exceções personalizadas devem ter construtor com causa, e a mesma falha deve ser registrada no log uma vez só.

### Referências

- ORACLE. *The Java Tutorials: Chained Exceptions*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/chained.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/chained.html)
- ORACLE. *Java SE 21 API: java.lang.Throwable*, seções sobre *cause* e métodos `getCause()`, `initCause()` e `printStackTrace()`. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- ORACLE. *Java SE 21 API: java.io.UncheckedIOException*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/UncheckedIOException.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/UncheckedIOException.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 73 (Throw exceptions appropriate to the abstraction) e item 75 (Include failure-capture information in detail messages).

---

## 9. Exceções Personalizadas

### 1. Quando criar uma exceção própria

A regra padrão, das seções anteriores, é **reutilizar as exceções do JDK** sempre que uma delas tiver o significado certo: `IllegalArgumentException` para argumento inválido, `IllegalStateException` para estado que não permite a operação, `UnsupportedOperationException` para operação não suportada. Todo programador Java conhece esses tipos, então o código fica mais fácil de entender.

Criar uma exceção própria faz sentido quando pelo menos um destes critérios vale:

**1. Quem chama precisa tratar essa falha de forma diferente das outras.** Se o caixa eletrônico reage a “saldo insuficiente” de um jeito (oferecer o valor máximo disponível) e a “conta bloqueada” de outro (orientar a procurar a agência), cada uma precisa de um tipo próprio, para ter seu próprio `catch`. Com uma `IllegalStateException` genérica para as duas, o chamador teria que comparar o texto da mensagem para saber qual aconteceu, o que é frágil: basta alguém corrigir um acento na mensagem para o tratamento parar de funcionar.

**2. A falha precisa carregar dados estruturados.** Uma exceção é um objeto e pode ter atributos. `SaldoInsuficienteException` pode guardar o saldo disponível e o valor pedido como `double`, e o chamador usa esses valores para montar a resposta ao usuário, sem extrair números de dentro de uma `String`.

**3. A falha é um conceito do domínio do negócio.** “Saldo insuficiente”, “pedido já faturado”, “lote fora da validade” são regras do domínio, não da linguagem. Dar nome a elas deixa o código autoexplicativo: `throws SaldoInsuficienteException` na assinatura de `sacar` documenta uma regra de negócio, enquanto `throws Exception` não diz nada.

**4. É preciso traduzir exceções entre camadas.** Como na `CadastroException` da seção anterior: a camada de serviço converte falhas técnicas de baixo nível numa exceção da sua própria abstração.

**Quando não criar:**

- Para argumento inválido genérico (valor negativo, `null` onde não pode): use `IllegalArgumentException` ou `NullPointerException` (via `Objects.requireNonNull`).
- Quando ninguém vai capturar o tipo especificamente: se todo chamador faria `catch (Exception e)` de qualquer forma, o tipo novo só aumenta o código.
- Uma classe de exceção para cada linha que pode falhar: isso gera dezenas de classes que ninguém usa.

### 2. A classe `SaldoInsuficienteException`

#### Checada ou não checada?

A escolha aqui é **checada** (herda de `Exception`). O critério vem da seção de hierarquia: **um programa correto pode encontrar essa situação?**

- **Sim.** O código do caixa eletrônico pode estar perfeito e, mesmo assim, o cliente pede R$ 450 tendo R$ 300. Não é bug: é uma situação **previsível do negócio** que vai acontecer todos os dias.
- **É recuperável.** Há reações úteis: informar quanto falta, oferecer o saque do valor disponível, sugerir transferência de outra conta.
- **Esquecer de tratar é caro.** Se o programador do caixa esquecer esse caso, o cliente vê um stack trace ou o sistema cai. Sendo checada, o **compilador obriga** cada chamador de `sacar` a tomar uma decisão.

**O argumento a favor de não checada também é legítimo**, e você vai encontrar os dois estilos no mercado. Frameworks como o Spring adotam exceções não checadas em quase tudo, com o argumento de que exceções checadas poluem as assinaturas e não funcionam bem com lambdas (seção de hierarquia, item 4). Outro argumento: o chamador poderia consultar `getSaldo()` antes e prevenir. Esse segundo argumento falha num ponto: em um sistema real com acessos simultâneos, o saldo pode mudar entre a consulta e o saque (o problema TOCTOU da seção de prevenção), então a falha continua precisando de tratamento. Para um exercício acadêmico, em que o objetivo é deixar a regra de negócio visível no contrato, a checada é a escolha mais defensável.

#### Implementação

```java
/**
 * Lançada quando um saque ou transferência pede mais do que o saldo disponível.
 * Exceção checada: é uma condição de negócio previsível e recuperável,
 * e o compilador obriga quem chama a decidir o que fazer.
 */
public class SaldoInsuficienteException extends Exception {

    // Exceções são Serializable (herdado de Throwable); a versão evita aviso do compilador
    private static final long serialVersionUID = 1L;

    // Dados estruturados da falha: final, porque a exceção descreve um fato que já ocorreu
    private final String numeroConta;
    private final double saldoDisponivel;
    private final double valorSolicitado;

    public SaldoInsuficienteException(String numeroConta, double saldoDisponivel, double valorSolicitado) {
        // A mensagem técnica é montada aqui, uma única vez, sempre no mesmo formato
        super(String.format("Saldo insuficiente na conta %s: solicitado R$ %.2f, disponível R$ %.2f",
                numeroConta, valorSolicitado, saldoDisponivel));
        this.numeroConta = numeroConta;
        this.saldoDisponivel = saldoDisponivel;
        this.valorSolicitado = valorSolicitado;
    }

    public String getNumeroConta() {
        return numeroConta;
    }

    public double getSaldoDisponivel() {
        return saldoDisponivel;
    }

    public double getValorSolicitado() {
        return valorSolicitado;
    }

    /** Quanto falta para o saque ser possível. */
    public double getValorFaltante() {
        return valorSolicitado - saldoDisponivel;
    }
}
```

**Elementos que demonstram o conceito:**

- **`extends Exception`:** é essa linha que torna a exceção checada. Trocar por `extends RuntimeException` a tornaria não checada, sem mudar mais nada na classe.
- **Nome terminado em `Exception`:** convenção universal em Java. Quem lê `SaldoInsuficiente` sozinho pode achar que é um `enum` ou um valor.
- **Atributos `final` com getters, sem setters:** a exceção é **imutável**. Ela registra o estado no momento da falha, e ninguém deveria alterar isso depois. É encapsulamento aplicado a exceções.
- **`super(mensagem)`:** passa a mensagem para `Throwable`, que a guarda e devolve em `getMessage()` e no stack trace.
- **Mensagem montada no construtor:** quem lança só passa os dados (`new SaldoInsuficienteException(numero, saldo, valor)`) e não precisa redigir texto. Todas as ocorrências ficam com o mesmo formato, o que facilita buscar no log.
- **Sem construtor com causa:** a seção anterior recomendou incluir `(String, Throwable)`. Aqui ele fica de fora de propósito, porque esta exceção **nasce** de uma regra de negócio e não encapsula outra falha. Se fosse uma exceção de tradução de camada, como a `CadastroException`, o construtor com causa seria obrigatório.

### 3. O método `sacar(double valor)` e o tratamento em outro ponto

#### A classe `ContaBancaria`

```java
/**
 * Conta bancária simples. As regras de saque ficam encapsuladas aqui.
 */
public class ContaBancaria {

    private final String numero;
    private double saldo;

    public ContaBancaria(String numero, double saldoInicial) {
        if (saldoInicial < 0) {
            throw new IllegalArgumentException("Saldo inicial não pode ser negativo: " + saldoInicial);
        }
        this.numero = numero;
        this.saldo = saldoInicial;
    }

    /**
     * Saca um valor da conta.
     *
     * @param valor valor a sacar, maior que zero
     * @throws IllegalArgumentException se o valor for zero ou negativo (erro de quem chama)
     * @throws SaldoInsuficienteException se o valor for maior que o saldo (regra de negócio)
     */
    public void sacar(double valor) throws SaldoInsuficienteException {
        if (valor <= 0) {
            throw new IllegalArgumentException("Valor de saque deve ser positivo: " + valor);
        }
        if (valor > saldo) {
            throw new SaldoInsuficienteException(numero, saldo, valor);
        }
        saldo -= valor;     // só chega aqui se as duas regras passaram
    }

    public void depositar(double valor) {
        if (valor <= 0) {
            throw new IllegalArgumentException("Valor de depósito deve ser positivo: " + valor);
        }
        saldo += valor;
    }

    /**
     * Transfere para outra conta. Não trata a SaldoInsuficienteException:
     * apenas a declara, porque quem chama é quem sabe como avisar o usuário.
     */
    public void transferir(ContaBancaria destino, double valor) throws SaldoInsuficienteException {
        this.sacar(valor);          // se falhar, nada foi depositado no destino
        destino.depositar(valor);
    }

    public String getNumero() {
        return numero;
    }

    public double getSaldo() {
        return saldo;
    }
}
```

**Por que `sacar` lança dois tipos diferentes?** Porque são duas falhas de natureza diferente, exatamente a distinção da seção de hierarquia:

| Falha | Tipo | Motivo |
|---|---|---|
| Valor zero ou negativo | `IllegalArgumentException` (não checada) | Nenhum fluxo correto pede saque de -50. É **bug** de quem chamou |
| Valor maior que o saldo | `SaldoInsuficienteException` (checada) | Acontece com código correto. É **regra de negócio** |

**Por que `transferir` só declara, sem tratar?** Porque a conta não sabe como falar com o usuário: ela não sabe se está num caixa eletrônico, num aplicativo ou num processo noturno. Ela também se beneficia de uma propriedade importante: como `sacar` vem **antes** de `depositar`, se o saque falhar, a exceção interrompe o método e **o depósito nunca acontece**. O dinheiro não aparece do nada na conta de destino. A ordem das instruções, combinada com a interrupção do fluxo, garante a consistência.

#### O tratamento em outro ponto: `CaixaEletronico`

```java
/**
 * Camada de interface: é aqui que a SaldoInsuficienteException é tratada,
 * porque é aqui que se sabe como falar com o usuário.
 */
public class CaixaEletronico {

    static void realizarSaque(ContaBancaria conta, double valor) {
        System.out.printf("Saque de R$ %.2f na conta %s%n", valor, conta.getNumero());
        try {
            conta.sacar(valor);
            System.out.printf("  Saque realizado. Saldo atual: R$ %.2f%n", conta.getSaldo());
        } catch (SaldoInsuficienteException e) {
            // Mensagem para o usuário, montada com os dados da exceção
            System.out.printf("  Não foi possível sacar. Faltam R$ %.2f. Você pode sacar até R$ %.2f.%n",
                    e.getValorFaltante(), e.getSaldoDisponivel());
            // Mensagem técnica, para o log
            System.out.println("  [log] " + e.getMessage());
        }
    }

    public static void main(String[] args) {
        ContaBancaria conta = new ContaBancaria("12345-6", 500.00);
        ContaBancaria poupanca = new ContaBancaria("98765-4", 0.00);

        realizarSaque(conta, 200.00);
        realizarSaque(conta, 450.00);

        System.out.println("Transferência de R$ 1000,00 para a poupança");
        try {
            conta.transferir(poupanca, 1000.00);
        } catch (SaldoInsuficienteException e) {
            System.out.println("  Transferência cancelada: " + e.getMessage());
        }
        System.out.printf("  Saldos: conta R$ %.2f, poupança R$ %.2f%n", conta.getSaldo(), poupanca.getSaldo());

        System.out.println("Saque de valor negativo (erro de programação)");
        realizarSaque(conta, -50.00);
    }
}
```

**Saída:**

```
Saque de R$ 200.00 na conta 12345-6
  Saque realizado. Saldo atual: R$ 300.00
Saque de R$ 450.00 na conta 12345-6
  Não foi possível sacar. Faltam R$ 150.00. Você pode sacar até R$ 300.00.
  [log] Saldo insuficiente na conta 12345-6: solicitado R$ 450.00, disponível R$ 300.00
Transferência de R$ 1000,00 para a poupança
  Transferência cancelada: Saldo insuficiente na conta 12345-6: solicitado R$ 1000.00, disponível R$ 300.00
  Saldos: conta R$ 300.00, poupança R$ 0.00
Saque de valor negativo (erro de programação)
Saque de R$ -50.00 na conta 12345-6
Exception in thread "main" java.lang.IllegalArgumentException: Valor de saque deve ser positivo: -50.0
	at ContaBancaria.sacar(ContaBancaria.java:26)
	at CaixaEletronico.realizarSaque(CaixaEletronico.java:10)
	at CaixaEletronico.main(CaixaEletronico.java:37)
```

**O que cada cenário demonstra:**

1. **Saque de 200:** caminho normal, nenhuma exceção.
2. **Saque de 450:** a exceção foi lançada em `ContaBancaria` e tratada em `CaixaEletronico`, outra classe. A mensagem ao usuário usou os **getters** da exceção (`getValorFaltante()`, `getSaldoDisponivel()`) para oferecer uma alternativa concreta, sem extrair nada de texto. O log recebeu a mensagem técnica.
3. **Transferência de 1000:** a exceção passou por `sacar`, subiu por `transferir` (que só declarou `throws`) e foi tratada no `main`. A poupança continua com R$ 0,00: o depósito não aconteceu.
4. **Saque de -50:** a `IllegalArgumentException` **não foi capturada**, e isso é intencional. O `catch` do caixa trata só a regra de negócio. Um valor negativo indica bug no código do caixa, e o stack trace aponta direto para onde corrigir. Capturar isso esconderia o defeito, como discutido na seção de prevenção.

**O compilador garante o tratamento.** Se alguém chamar `sacar` sem `try` e sem `throws`, o código não compila:

```java
public class SemTratar {
    public static void main(String[] args) {
        ContaBancaria c = new ContaBancaria("1", 10);
        c.sacar(50);
    }
}
```

```
SemTratar.java:4: error: unreported exception SaldoInsuficienteException; must be caught or declared to be thrown
        c.sacar(50);
               ^
1 error
```

É esse o benefício que justificou a escolha por exceção checada no item 2.

#### Ressalva sobre `double` para dinheiro

O roteiro pede `sacar(double valor)`, e foi mantido para seguir o enunciado. Mas em sistema real, **nunca use `double` para valores monetários**. O `double` representa números em base 2, e muitas frações decimais não têm representação exata: `0.1 + 0.2` resulta em `0.30000000000000004`. Em milhares de operações, esses resíduos se acumulam e o saldo deixa de fechar. O correto é `java.math.BigDecimal` ou guardar o valor em centavos num `long`. A estrutura da exceção não muda em nada com essa troca.

### 4. Boas práticas para mensagens de erro

A mensagem de uma exceção tem **dois públicos**, e cada um precisa de coisas diferentes.

#### Para o desenvolvedor (mensagem da exceção, que vai para o log)

1. **Inclua os valores que causaram a falha.** “Saldo insuficiente” obriga a reproduzir o erro. “Saldo insuficiente na conta 12345-6: solicitado R$ 450.00, disponível R$ 300.00” mostra o problema na hora. Bloch chama isso de *failure-capture information* (item 75).
2. **Identifique a entidade afetada:** número da conta, id do pedido, nome do arquivo. Em produção, o log tem milhares de linhas de usuários diferentes.
3. **Use formato fixo.** Montar a mensagem no construtor da exceção garante isso e facilita buscar todas as ocorrências no log.
4. **Nunca inclua dados sensíveis:** senha, número completo de cartão, token de acesso. Logs costumam ser lidos por muita gente e guardados por muito tempo.
5. **Não termine com ponto nem escreva em caixa alta.** É convenção, porque a mensagem é concatenada pela JVM no stack trace.

#### Para o usuário (montada na camada de interface)

1. **Diga o que aconteceu, em linguagem do usuário.** “Não foi possível sacar” em vez de “SaldoInsuficienteException”.
2. **Diga o que ele pode fazer.** “Você pode sacar até R$ 300,00” é muito mais útil que “operação inválida”.
3. **Não mostre detalhes técnicos:** stack trace, nome de classe, SQL, caminho de arquivo do servidor. Além de confundir, isso revela a estrutura interna do sistema a um possível atacante.
4. **Não culpe o usuário.** “Você digitou errado” é pior que “Informe um valor entre R$ 10 e R$ 1.000”.

Por isso a mensagem ao usuário, no exemplo, é montada no `CaixaEletronico`, e não dentro da exceção. A exceção fornece os **dados**. Cada interface (caixa, aplicativo, site em outro idioma) decide como **apresentá-los**.

| Ruim | Bom |
|---|---|
| `throw new Exception("Erro")` | `throw new SaldoInsuficienteException(numero, saldo, valor)` |
| `"Erro no saque"` | `"Saldo insuficiente na conta 12345-6: solicitado R$ 450.00, disponível R$ 300.00"` |
| Usuário vê: `java.lang.Exception: Erro no saque` | Usuário vê: `Não foi possível sacar. Faltam R$ 150,00. Você pode sacar até R$ 300,00.` |

### Erros comuns desta seção

1. **Herdar de `Throwable` ou de `Error`.** Exceções da aplicação herdam de `Exception` ou de `RuntimeException`.
2. **Herdar de `Exception` sem ter decidido.** Escolha checada ou não checada pelo critério (falha recuperável que um código correto encontra ou bug), não por hábito.
3. **Exceção com setters ou atributos mutáveis.** Ela descreve um fato que já aconteceu e deve ser imutável.
4. **Comparar mensagens no `catch`** (`if (e.getMessage().contains("saldo"))`). Se a reação depende do tipo de falha, a falha precisa de um tipo próprio.
5. **Criar exceção para o que o JDK já tem.** `ValorNegativoException` para argumento inválido não acrescenta nada à `IllegalArgumentException`.
6. **Esquecer o construtor com causa** nas exceções de tradução de camada, o que quebra o encadeamento da seção anterior.

### Síntese da seção

- Reutilize as exceções do JDK por padrão. Crie uma própria quando o chamador precisar tratá-la de forma específica, quando ela carregar dados estruturados, ou quando ela representar um conceito do negócio.
- Checada (`extends Exception`) para falhas recuperáveis que um código correto encontra. Não checada (`extends RuntimeException`) para bugs e violações de contrato.
- A exceção personalizada deve ser imutável, ter nome terminado em `Exception` e montar a mensagem de forma padronizada.
- Lance onde a regra é verificada, trate onde existe contexto para reagir, e declare com `throws` nas camadas do meio.
- A mensagem técnica vai para o log com os valores da falha. A mensagem ao usuário é montada na interface, diz o que aconteceu e o que fazer.

### Referências

- ORACLE. *The Java Tutorials: Creating Exception Classes*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/creating.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/creating.html)
- ORACLE. *Java SE 21 API: java.math.BigDecimal*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 60 (Avoid float and double if exact answers are required), item 70, item 72 (Favor the use of standard exceptions) e item 75 (Include failure-capture information in detail messages).
- MARTIN, R. C. *Código limpo: habilidades práticas do Agile Software*. Rio de Janeiro: Alta Books, 2009. Capítulo 7 (Tratamento de erro), seção sobre definir classes de exceção conforme as necessidades do chamador.
- OWASP FOUNDATION. *Error Handling Cheat Sheet*. Disponível em: [https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)

---

## 10. Uso de `try-with-resources`

### 1. O que é o `try-with-resources` e o papel de `AutoCloseable`

O `try-with-resources`, criado no Java 7, é uma forma de `try` que **declara recursos entre parênteses** e garante que eles sejam **fechados automaticamente** quando o bloco termina, com ou sem exceção:

```java
try (TipoDoRecurso recurso = new TipoDoRecurso(...)) {
    // usa o recurso
}   // aqui o Java chama recurso.close() automaticamente
```

Ele resolve todos os incômodos do padrão `try`/`finally` vistos na seção do `finally`: declarar a variável fora do bloco, inicializar com `null`, checar `null` antes de fechar e não deixar o `close()` lançar exceção dentro do `finally`.

#### A interface `AutoCloseable`

Para o compilador saber **como** fechar o recurso, existe um contrato: o tipo declarado entre parênteses precisa implementar a interface `java.lang.AutoCloseable`, que tem um único método:

```java
public interface AutoCloseable {
    void close() throws Exception;
}
```

É uma aplicação direta de **interfaces e polimorfismo**: o compilador não precisa saber se o recurso é um arquivo, uma conexão de banco ou um `Scanner`. Ele só precisa saber que o objeto **é um** `AutoCloseable`, e portanto tem `close()`.

Existe também a interface mais antiga `java.io.Closeable`, que desde o Java 7 **herda** de `AutoCloseable`. A diferença é que o `close()` dela declara `throws IOException`, mais específica, e precisa poder ser chamado mais de uma vez sem efeito colateral. Classes de I/O (`Scanner`, `FileReader`, `BufferedReader`, `InputStream`) implementam `Closeable`. Conexões JDBC (`Connection`, `Statement`, `ResultSet`) implementam `AutoCloseable`. Todas funcionam no `try-with-resources`.

Se o tipo não implementar a interface, o código não compila. Teste com uma classe que tem um método `fechar()`, mas não implementa `AutoCloseable`:

```java
public class NaoCloseable {
    static class Conexao {
        void fechar() { }               // nome parecido não basta: falta o contrato
    }
    public static void main(String[] args) {
        try (Conexao c = new Conexao()) {
            System.out.println("usando");
        }
    }
}
```

```
NaoCloseable.java:6: error: incompatible types: try-with-resources not applicable to variable type
        try (Conexao c = new Conexao()) {
                     ^
    (Conexao cannot be converted to AutoCloseable)
1 error
```

A correção é declarar `class Conexao implements AutoCloseable` e implementar `public void close()`. Classes suas que gerenciam recursos devem fazer isso, para que quem as usa possa contar com o `try-with-resources`.

#### Regras de funcionamento

Estas regras estão na especificação da linguagem (JLS, seção 14.20.3):

1. **Só fecha o que foi aberto.** Se a criação do recurso lança exceção, não há o que fechar, e o `close()` não é chamado. Por isso a checagem de `null` desaparece.
2. **Fecha antes do `catch` e do `finally`.** Quando o bloco tem `catch` ou `finally`, o recurso já está fechado no momento em que eles executam.
3. **Vários recursos são fechados em ordem inversa à de abertura.** O último aberto é o primeiro fechado.
4. **Exceção no `close()` não esconde a exceção principal.** Ela é anexada como **exceção suprimida** (item 3).
5. **A variável do recurso é implicitamente `final`** e só existe dentro do bloco.

### 2. Exemplo com `Scanner`, comentado linha a linha

Mesmo cenário da seção do `finally` (somar inteiros de um arquivo, com os mesmos três casos de teste), agora com `try-with-resources`:

```java
import java.io.File;                          // representa o caminho do arquivo
import java.io.FileNotFoundException;         // lançada se o arquivo não existir (checada)
import java.util.InputMismatchException;      // lançada se um token não for inteiro
import java.util.Scanner;                     // implementa Closeable, logo AutoCloseable

public class SomaNotasTWR {

    static void somarArquivo(String caminho) {
        // Declaração do recurso entre parênteses: o Scanner abre o arquivo aqui.
        // Se o construtor lançar FileNotFoundException, nada foi aberto e nada será fechado.
        try (Scanner leitor = new Scanner(new File(caminho))) {
            int soma = 0;                     // acumulador da soma
            while (leitor.hasNext()) {        // enquanto houver tokens no arquivo
                soma += leitor.nextInt();     // pode lançar InputMismatchException
            }
            System.out.println("  Soma: " + soma);
        }                                     // fim do bloco: leitor.close() é chamado automaticamente,
                                              // em qualquer caminho, ANTES de qualquer catch executar
        catch (FileNotFoundException e) {     // trata a falha na abertura do recurso
            System.out.println("  Arquivo não encontrado: " + caminho);
        } catch (InputMismatchException e) {  // trata a falha durante o uso (recurso já fechado aqui)
            System.out.println("  O arquivo contém um valor que não é inteiro.");
        }
        // Não há finally: não há variável fora do bloco, nem null, nem close() manual
    }

    public static void main(String[] args) {
        System.out.println("Cenário 1: arquivo válido");
        somarArquivo("notas-ok.txt");
        System.out.println("Cenário 2: arquivo com valor inválido");
        somarArquivo("notas-erro.txt");
        System.out.println("Cenário 3: arquivo inexistente");
        somarArquivo("nao-existe.txt");
    }
}
```

**Saída:**

```
Cenário 1: arquivo válido
  Soma: 60
Cenário 2: arquivo com valor inválido
  O arquivo contém um valor que não é inteiro.
Cenário 3: arquivo inexistente
  Arquivo não encontrado: nao-existe.txt
```

O comportamento é o mesmo da versão com `finally`. O método de antes tinha 22 linhas, e este tem 13. Sumiram as linhas que eram só mecânica (declaração externa, `null`, `if`, `close()`), e com elas os pontos onde dava para errar.

#### Variações de sintaxe

**Vários recursos**, separados por ponto e vírgula:

```java
try (Scanner entrada = new Scanner(new File("origem.txt"));
     PrintWriter saida = new PrintWriter("destino.txt")) {
    // ...
}   // fecha saida, depois entrada
```

**Recurso já declarado fora (Java 9 ou superior)**, desde que a variável seja `final` ou efetivamente final (nunca reatribuída):

```java
import java.io.StringReader;
import java.util.Scanner;

public class Java9 {
    public static void main(String[] args) {
        Scanner leitor = new Scanner(new StringReader("7 8 9"));
        try (leitor) {                        // só o nome da variável entre parênteses
            System.out.println("Soma: " + (leitor.nextInt() + leitor.nextInt() + leitor.nextInt()));
        }
    }
}
```

```
Soma: 24
```

Útil quando o recurso é recebido como parâmetro ou criado por outro método.

### 3. Comparação com `try` + `finally`

Para observar as diferenças, usa-se uma classe de teste que imprime quando abre, usa e fecha, e que pode falhar no uso e no fechamento:

```java
/**
 * Recurso de teste que registra abertura, uso e fechamento,
 * e pode ser configurado para falhar no uso e/ou no fechamento.
 */
public class Recurso implements AutoCloseable {

    private final String nome;
    private final boolean falharAoFechar;

    public Recurso(String nome, boolean falharAoFechar) {
        this.nome = nome;
        this.falharAoFechar = falharAoFechar;
        System.out.println("  abrindo " + nome);
    }

    public void usar(boolean falhar) {
        System.out.println("  usando " + nome);
        if (falhar) {
            throw new IllegalStateException("falha ao usar " + nome);
        }
    }

    @Override
    public void close() {                    // sem "throws Exception": a sobrescrita pode declarar menos
        System.out.println("  fechando " + nome);
        if (falharAoFechar) {
            throw new IllegalStateException("falha ao fechar " + nome);
        }
    }
}
```

Repare no `close()` sem `throws Exception`: é a regra de sobrescrita da seção de hierarquia aplicada a favor do programador. O método pode declarar **menos** exceções que o da interface, e por isso quem usa `Recurso` não é obrigado a tratar `Exception`.

```java
public class OrdemESuprimidas {

    // Padrão antigo: try + finally
    static void comFinally() {
        Recurso r = null;
        try {
            r = new Recurso("conexão", true);
            r.usar(true);                     // falha 1: no uso
        } finally {
            if (r != null) {
                r.close();                    // falha 2: no fechamento
            }
        }
    }

    // Padrão moderno: try-with-resources
    static void comTryWithResources() {
        try (Recurso r = new Recurso("conexão", true)) {
            r.usar(true);                     // falha 1: no uso
        }                                     // falha 2: no close() automático
    }

    public static void main(String[] args) {
        System.out.println("1) Ordem de fechamento com dois recursos");
        try (Recurso arquivo = new Recurso("arquivo", false);
             Recurso conexao = new Recurso("conexão", false)) {
            arquivo.usar(false);
            conexao.usar(false);
        }

        System.out.println("\n2) try + finally: falha no uso E no fechamento");
        try {
            comFinally();
        } catch (IllegalStateException e) {
            System.out.println("  capturada: " + e.getMessage());
            System.out.println("  suprimidas: " + e.getSuppressed().length);
        }

        System.out.println("\n3) try-with-resources: falha no uso E no fechamento");
        try {
            comTryWithResources();
        } catch (IllegalStateException e) {
            System.out.println("  capturada: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                System.out.println("  suprimida: " + s.getMessage());
            }
        }

        System.out.println("\n4) stack trace da situação 3");
        try {
            comTryWithResources();
        } catch (IllegalStateException e) {
            e.printStackTrace(System.out);
        }
    }
}
```

**Saída:**

```
1) Ordem de fechamento com dois recursos
  abrindo arquivo
  abrindo conexão
  usando arquivo
  usando conexão
  fechando conexão
  fechando arquivo

2) try + finally: falha no uso E no fechamento
  abrindo conexão
  usando conexão
  fechando conexão
  capturada: falha ao fechar conexão
  suprimidas: 0

3) try-with-resources: falha no uso E no fechamento
  abrindo conexão
  usando conexão
  fechando conexão
  capturada: falha ao usar conexão
  suprimida: falha ao fechar conexão

4) stack trace da situação 3
  abrindo conexão
  usando conexão
  fechando conexão
java.lang.IllegalStateException: falha ao usar conexão
	at Recurso.usar(Recurso.java:19)
	at OrdemESuprimidas.comTryWithResources(OrdemESuprimidas.java:19)
	at OrdemESuprimidas.main(OrdemESuprimidas.java:51)
	Suppressed: java.lang.IllegalStateException: falha ao fechar conexão
		at Recurso.close(Recurso.java:27)
		at OrdemESuprimidas.comTryWithResources(OrdemESuprimidas.java:18)
		... 1 more
```

**Análise:**

- **Caso 1, ordem inversa:** abriu arquivo e depois conexão, e fechou conexão e depois arquivo. Isso importa quando um recurso depende do outro: um `ResultSet` depende do `Statement`, que depende da `Connection`. Fechar a conexão antes do `ResultSet` invalidaria o que ainda precisa ser fechado.
- **Caso 2, o defeito grave do `finally`:** a falha **real** foi no uso (“falha ao usar conexão”). Mas o `close()` dentro do `finally` lançou outra exceção, que **substituiu** a primeira. A exceção capturada é a do fechamento, a original **desapareceu** e não há nada suprimido. No log de produção, você investigaria o problema errado. Esse é o risco que a seção do `finally` apontou como “nunca deixe exceção escapar do `finally`”, e evitar isso manualmente exige um `try`/`catch` dentro do `finally`, com ainda mais código.
- **Caso 3, a solução do `try-with-resources`:** a exceção capturada é a **original**, do uso. A falha do `close()` não foi perdida: foi anexada como **suprimida**, acessível por `getSuppressed()`.
- **Caso 4, stack trace:** a exceção suprimida aparece indentada, com o rótulo `Suppressed:`. É diferente do `Caused by:` da seção de encadeamento: **causa** significa “esta exceção provocou aquela”. **Suprimida** significa “esta aconteceu durante a limpeza, depois da principal, e foi guardada para não se perder”.

#### Vantagens e limitações

| Aspecto | `try` + `finally` | `try-with-resources` |
|---|---|---|
| Quantidade de código | Variável fora, `null`, `if`, `close()` manual | Uma declaração entre parênteses |
| Esquecer de fechar | Possível | Impossível: o compilador gera o `close()` |
| Recurso não aberto (construtor falhou) | Exige checagem de `null` | Tratado automaticamente |
| Exceção no `close()` | **Esconde** a exceção original | Original preservada, a do `close()` vira suprimida |
| Vários recursos | `finally` aninhados ou vários `if`, com ordem manual | Fechamento automático em ordem inversa |
| Escopo da variável | Visível depois do bloco (pode ser usada já fechada) | Só dentro do bloco |
| Exige `AutoCloseable` | Não, fecha qualquer coisa | Sim |
| Disponível desde | Java 1.0 | Java 7 (variável externa: Java 9) |

**Limitações do `try-with-resources`:**

1. **Só funciona com `AutoCloseable`.** Para liberar algo que não segue o contrato, como o `unlock()` de um `ReentrantLock` ou restaurar um estado da interface, o `finally` continua sendo a ferramenta certa. O `try-with-resources` é especializado em **fechar recursos**, e o `finally` é genérico para **qualquer limpeza**.
2. **O recurso só existe dentro do bloco.** Se o recurso precisa sobreviver ao método (uma conexão guardada como atributo de uma classe, por exemplo), o fechamento passa a ser responsabilidade de outro ponto do código. Usar a variável depois do bloco nem compila:

```java
try (Scanner leitor = new Scanner(new StringReader("1"))) {
    System.out.println(leitor.nextInt());
}
leitor.nextInt();
```

```
ForaDoEscopo.java:9: error: cannot find symbol
        leitor.nextInt();
        ^
  symbol:   variable leitor
```

Isso também é uma vantagem: impede usar um recurso já fechado.

3. **Cuidado com o `Scanner` do teclado.** `try (Scanner s = new Scanner(System.in))` fecha o `System.in` no fim do bloco, com a mesma consequência discutida na seção do `finally`: nenhuma leitura de teclado funciona depois. Em programas de console, prefira um único `Scanner` de teclado criado no `main`.

4. **A variável é final.** Não dá para reatribuir o recurso dentro do bloco.

**Recomendação prática**, alinhada com o item 9 do *Effective Java*: para qualquer recurso que implemente `AutoCloseable`, use **sempre** `try-with-resources`. Reserve o `finally` para limpezas que não são fechamento de recurso.

### Erros comuns desta seção

1. **Declarar o recurso dentro do bloco em vez dos parênteses:** `try { Scanner s = new Scanner(f); ... }` é um `try` comum, e nada é fechado automaticamente.
2. **Achar que o `catch` ainda tem acesso ao recurso aberto:** quando o `catch` executa, o recurso já foi fechado, e a variável nem está no escopo dele.
3. **Criar classe que gerencia recurso sem implementar `AutoCloseable`:** impede quem a usa de aproveitar o `try-with-resources`.
4. **Ignorar exceções suprimidas no log:** frameworks de log modernos imprimem as suprimidas, mas código que registra só `e.getMessage()` perde essa informação. Registre o objeto da exceção inteiro.

### Síntese da seção

- O `try-with-resources` declara recursos entre parênteses e chama `close()` automaticamente ao fim do bloco, em qualquer caminho.
- O recurso precisa implementar `AutoCloseable` (ou `Closeable`, que herda dela).
- Recursos são fechados antes do `catch`/`finally`, em ordem inversa à de abertura, e só se foram de fato abertos.
- Uma exceção no `close()` não esconde a original: vira **suprimida**, acessível por `getSuppressed()` e visível no stack trace como `Suppressed:`.
- Use `try-with-resources` para fechar recursos. Use `finally` para limpezas que não são `AutoCloseable`.

### Referências

- ORACLE. *The Java Tutorials: The try-with-resources Statement*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- ORACLE. *The Java Language Specification, Java SE 21 Edition*, seção 14.20.3 (try-with-resources). Disponível em: [https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3](https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.3)
- ORACLE. *Java SE 21 API: java.lang.AutoCloseable*, *java.io.Closeable* e o método `Throwable.getSuppressed()`. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/AutoCloseable.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/AutoCloseable.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 9 (Prefer try-with-resources to try-finally).

---

## Fechamento do roteiro

O roteiro completo cobriu este caminho:

| Seção | Ideia central |
|---|---|
| Fundamentos | Exceção é um objeto que propaga pela pilha e, sem tratamento, encerra a thread |
| `try` | Delimita o trecho monitorado. Na primeira falha, o resto do bloco é abandonado |
| `catch` | Filtro por tipo (`instanceof`). Subclasse antes da superclasse |
| `throw` | Lança exceção para regras de negócio. `throws` declara no contrato |
| Tratar ou prevenir | `if` para condições simples e internas. `try`/`catch` para falhas externas. Bug se corrige |
| Hierarquia | Checadas para falhas recuperáveis. Não checadas para bugs e falhas graves |
| `finally` | Limpeza garantida, inclusive com `return`. Nunca `return` dentro dele |
| Encadeamento | Traduzir a exceção para a camada atual preservando a causa |
| Personalizadas | Tipo próprio quando o chamador precisa reagir de forma específica ou receber dados |
| `try-with-resources` | Fechamento automático, ordem inversa e exceções suprimidas |
