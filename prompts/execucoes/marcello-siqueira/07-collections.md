# Execução do prompt 07-collections

Execução de /prompts/07-collections.md com o contexto de /prompts/_context.md

Aluno: Marcello Siqueira

---

## Sobre os exemplos

Todos os programas completos deste roteiro foram compilados com `javac -encoding UTF-8` e executados com Java 21 (OpenJDK 21.0.12). As saídas mostradas são as obtidas nessa execução. Os programas ficam no pacote padrão (sem `package`); quando um exemplo tem mais de uma classe, todos os arquivos indicados ficam no mesmo diretório:

```powershell
javac -encoding UTF-8 *.java
java -Dstdout.encoding=UTF-8 NomeDaClasse
```

A opção `-Dstdout.encoding=UTF-8` é necessária no console do Windows para a acentuação aparecer corretamente; em Linux e macOS pode ser omitida.

Três observações sobre as saídas:

- **Ordem de `HashSet` e `HashMap`.** A ordem impressa por essas estruturas é a desta execução. Ela depende dos valores de `hashCode`, da capacidade interna e da versão do JDK, e **não é garantida pela especificação**. Ela aparece nos exemplos justamente para mostrar que não coincide com a ordem de inserção nem com a ordem alfabética.
- **Separador decimal.** Os exemplos que usam `String.format("%.2f", ...)` foram executados com `Locale` `pt_BR` e imprimem vírgula (`R$ 25,90`). Com `Locale` em inglês, a mesma linha sai com ponto. `Double.toString`, usado ao imprimir uma `List<Double>`, sempre usa ponto (`7.5`).
- **Exercícios da Parte 13.** Cada solução foi executada contra os seus 5 casos de teste, com a entrada fornecida pela entrada padrão, e a saída foi comparada caractere a caractere com a saída esperada. Os 55 casos passaram.

---

## Parte 1: Visão Geral do Framework

### 1. O que é o Java Collections Framework

Uma **coleção** é um objeto que agrupa vários elementos em uma única unidade: uma lista de alunos, um conjunto de códigos, um dicionário de palavras. O **Java Collections Framework** (JCF) é a arquitetura da biblioteca padrão para representar e manipular coleções. Ele está no pacote `java.util` e é formado por três peças:

| Peça | O que é | Exemplos |
|---|---|---|
| **Interfaces** | Tipos abstratos que definem *o que* uma coleção faz (o contrato) | `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map` |
| **Implementações** | Classes concretas que definem *como* o contrato é cumprido (a estrutura de dados) | `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `ArrayDeque` |
| **Algoritmos** | Métodos que operam sobre qualquer implementação de uma interface | `Collections.sort`, `Collections.binarySearch`, `Collections.max` |

O framework foi introduzido no Java 1.2 (1998), projetado por Joshua Bloch, e substituiu o uso ad hoc de `Vector`, `Hashtable` e arrays. Generics (Java 5) tornaram as coleções seguras quanto ao tipo: `List<String>` só aceita `String`, e o compilador verifica isso.

### 2. Por que é uma arquitetura unificada

"Unificada" quer dizer que todas as coleções seguem **o mesmo conjunto de interfaces**, organizadas em hierarquia. Isso traz quatro consequências práticas:

1. **Interoperabilidade.** Um método que recebe `Collection<String>` aceita uma `ArrayList`, um `HashSet` ou uma `ArrayDeque`. Construtores de conversão funcionam entre todas: `new TreeSet<>(umaLista)`, `new ArrayList<>(umConjunto)`.
2. **Aprendizado reaproveitado.** `add`, `remove`, `contains`, `size`, `isEmpty` e o `for` aprimorado funcionam igual em todas. Quem aprende `List` já sabe metade de `Set`.
3. **Algoritmos genéricos.** `Collections.sort(List)` ordena qualquer lista, sem precisar de uma versão para cada classe.
4. **Troca de implementação sem reescrever código.** Se o programa depende só da interface, trocar `ArrayList` por `LinkedList` é mudar uma linha.

### 3. Por que usar coleções em vez de arrays

Arrays continuam importantes: são a estrutura mais simples e mais rápida para uma quantidade fixa de elementos, e aceitam tipos primitivos diretamente (`int[]`). Mas, na maioria dos problemas de sistemas reais, as coleções resolvem limitações que o array impõe:

| Necessidade | Array | Coleção |
|---|---|---|
| Tamanho variável | Fixo na criação; crescer exige copiar | Cresce e encolhe sozinha |
| Inserir ou remover no meio | Deslocamento manual | `add(i, x)`, `remove(i)` |
| Busca por conteúdo | Laço manual | `contains`, `indexOf` |
| Evitar duplicados | Verificação manual | `Set` garante |
| Associar chave a valor | Dois arrays paralelos | `Map` |
| Fila, pilha, prioridade | Implementação manual | `Queue`, `Deque`, `PriorityQueue` |
| Tipos primitivos | Diretamente (`int[]`) | Só com wrappers (`List<Integer>`), via autoboxing |

O custo das coleções é o **autoboxing** de primitivos (cada `int` vira um objeto `Integer`) e alguma memória extra. Para problemas de cadastro, consulta e agrupamento, esse custo é irrelevante diante da clareza ganha.

### 4. Interface versus implementação

Uma **interface** é um contrato: lista operações e o comportamento esperado delas, sem dizer como são feitas. `List` promete "sequência indexada que aceita duplicados". Uma **implementação** é uma classe que cumpre o contrato com uma estrutura de dados específica: `ArrayList` usa um array redimensionável; `LinkedList` usa nós duplamente encadeados. As duas respondem a `get(3)`, mas uma vai direto à posição e a outra percorre nós.

A analogia é a tomada elétrica: o padrão da tomada é a interface; a usina que gera a energia é a implementação. O aparelho depende do padrão, não da usina.

### 5. Por que declarar pela interface

```java
List<String> nomes = new ArrayList<>();
Set<Integer> codigos = new HashSet<>();
Map<String, Aluno> alunos = new HashMap<>();
```

O tipo à esquerda é a interface; o objeto à direita é a implementação. Isso é polimorfismo aplicado: a variável enxerga apenas os métodos do contrato. Os ganhos:

- **Baixo acoplamento.** O restante do código não depende de detalhes de `ArrayList`; trocar a implementação muda uma linha.
- **Métodos mais reutilizáveis.** Um método `void imprimir(List<String> nomes)` aceita qualquer lista; `void imprimir(ArrayList<String> nomes)` rejeita uma `LinkedList` ou uma `List.of(...)`.
- **Intenção clara.** Quem lê `Set<Integer>` sabe de imediato que não há repetição.

O programa abaixo mostra as duas ideias: a limitação do array e a troca de implementação sem alterar o método que usa a lista.

**`ContratoImplementacao.java`**

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedList;
import java.util.List;

public class ContratoImplementacao {

    // O método depende só do contrato List: aceita qualquer implementação.
    static void imprimirResumo(String rotulo, List<String> nomes) {
        System.out.println(rotulo + " -> " + nomes
                + " | tamanho=" + nomes.size()
                + " | primeiro=" + nomes.get(0)
                + " | classe=" + nomes.getClass().getSimpleName());
    }

    public static void main(String[] args) {
        // Array: tamanho fixo definido na criação.
        String[] vetor = new String[2];
        vetor[0] = "Ana";
        vetor[1] = "Bruno";
        // vetor[2] = "Carla"; // ArrayIndexOutOfBoundsException: não cabe
        String[] maior = Arrays.copyOf(vetor, 3); // crescer exige copiar
        maior[2] = "Carla";
        System.out.println("Array: " + Arrays.toString(maior));

        // Coleção: cresce sozinha e já oferece operações prontas.
        List<String> nomes = new ArrayList<>();
        nomes.add("Ana");
        nomes.add("Bruno");
        nomes.add("Carla");
        nomes.remove("Bruno");
        System.out.println("contains(\"Carla\") = " + nomes.contains("Carla"));
        imprimirResumo("ArrayList", nomes);

        // Trocar a implementação muda uma única linha; o resto do código não muda.
        nomes = new LinkedList<>(nomes);
        nomes.add(0, "Zeca");
        imprimirResumo("LinkedList", nomes);
    }
}
```

Saída:

```
Array: [Ana, Bruno, Carla]
contains("Carla") = true
ArrayList -> [Ana, Carla] | tamanho=2 | primeiro=Ana | classe=ArrayList
LinkedList -> [Zeca, Ana, Carla] | tamanho=3 | primeiro=Zeca | classe=LinkedList
```

O método `imprimirResumo` foi escrito uma única vez e funcionou com as duas implementações, porque depende só de `size()` e `get(0)`, que estão no contrato `List`. A linha `nomes = new LinkedList<>(nomes)` só compila porque `nomes` foi declarada como `List<String>`; se fosse `ArrayList<String>`, a atribuição seria rejeitada.

**Quando declarar pela classe concreta?** Quando o código precisa de um método que só a implementação tem. Exemplo: `LinkedList<String> tarefas` para usar `addFirst` sem passar por `Deque`, ou `TreeMap<String, Integer>` para usar `firstKey()`. Mesmo assim, prefira a interface mais específica que tenha o método (`Deque`, `NavigableMap`) antes de recorrer à classe.

**Erro comum.** Achar que declarar pela interface deixa o programa "mais lento" ou que "perde funcionalidade". O objeto continua sendo um `ArrayList`; a chamada é despachada para a implementação real em tempo de execução. O que se perde é só o acesso a métodos fora do contrato, e isso é intencional.

### Pergunta de verificação

> Um colega escreveu `public double media(ArrayList<Double> notas)`. Em outro ponto do sistema, as notas chegam como `List<Double> notas = List.of(7.0, 8.5)`. (a) O que acontece ao chamar `media(notas)`? (b) Como você reescreveria a assinatura, e por quê?

### Gabarito comentado

(a) **Não compila.** O tipo declarado de `notas` é `List<Double>`, e o método exige `ArrayList<Double>`. Mesmo que o objeto fosse um `ArrayList`, o compilador decide pelo tipo declarado. E `List.of` nem devolve um `ArrayList`: devolve uma lista imutável de uma classe interna do JDK.

(b) `public double media(List<Double> notas)`, ou ainda `Collection<Double> notas`, já que calcular a média só precisa percorrer os elementos, sem índice. A regra é **pedir o contrato mínimo de que o método precisa**: quanto mais geral o parâmetro, mais chamadores ele aceita. Este é o ponto central da diferença entre contrato e implementação: o método depende do que a coleção *promete*, não de *como* ela é construída.

### Síntese da Parte 1

- O JCF é composto de interfaces (contratos), implementações (estruturas de dados) e algoritmos (`Collections`).
- A arquitetura é unificada porque todas as coleções seguem a mesma hierarquia de interfaces, o que permite conversão, reuso de algoritmos e troca de implementação.
- Coleções resolvem tamanho variável, busca, unicidade, associação e filas; arrays seguem úteis para tamanho fixo e primitivos.
- Declare variáveis e parâmetros pela interface mais geral que atenda à necessidade.

---

## Parte 2: Interfaces Principais

A hierarquia tem **duas raízes**: `Collection`, para grupos de elementos, e `Map`, para associações chave-valor.

```
Iterable
└── Collection
    ├── SequencedCollection (Java 21)
    │   ├── List
    │   ├── Deque  (também estende Queue)
    │   └── SequencedSet (também estende Set)
    │       └── SortedSet
    │           └── NavigableSet
    ├── Set
    └── Queue
        └── Deque

Map
└── SequencedMap (Java 21)
    └── SortedMap
        └── NavigableMap
```

### `Collection`

Raiz da hierarquia de elementos. Define o mínimo que todo grupo oferece: `add`, `remove`, `contains`, `size`, `isEmpty`, `clear`, `addAll`, `removeAll`, `retainAll`, `iterator`. Não diz nada sobre ordem nem sobre duplicados; o JDK não tem implementação direta de `Collection`, só das subinterfaces. É o tipo ideal para parâmetros de métodos que só precisam percorrer ou contar.

### `List`

**Sequência por posição.** Cada elemento tem um índice de `0` a `size() - 1`. Aceita duplicados e, nas implementações comuns, `null`. Acrescenta métodos posicionais: `get(i)`, `set(i, x)`, `add(i, x)`, `remove(int i)`, `indexOf`, `lastIndexOf`, `subList`, `sort`. A ordem de iteração é a ordem das posições.

### `Set`

**Não permite duplicados.** Duas referências `a` e `b` são duplicadas quando `a.equals(b)` (em `HashSet`/`LinkedHashSet`) ou quando a comparação devolve `0` (em `TreeSet`). Não acrescenta métodos a `Collection`; muda o contrato: `add` devolve `false` quando o elemento já existe. Corresponde ao conceito matemático de conjunto.

### `Queue`

**Fila**: elementos aguardando processamento. Define a **cabeça** (o próximo a sair) e dois estilos de operação: os que lançam exceção (`add`, `remove`, `element`) e os que devolvem valor especial (`offer`, `poll`, `peek`). Em `LinkedList` e `ArrayDeque`, a disciplina é FIFO; em `PriorityQueue`, a cabeça é o menor elemento segundo a comparação.

### `Deque`

**Fila de duas pontas** (*double-ended queue*, pronuncia-se "deck"). Permite inserir, remover e consultar nas duas extremidades: `offerFirst`/`offerLast`, `pollFirst`/`pollLast`, `peekFirst`/`peekLast`. Serve como fila (FIFO) e como pilha (LIFO, com `push`/`pop`/`peek`), e é a substituta recomendada da classe legada `Stack`.

### `Map`

**Associação de chave para valor.** Cada chave aparece no máximo uma vez e mapeia para um valor. Operações: `put`, `get`, `remove`, `containsKey`, `containsValue`, `getOrDefault`, e três visões: `keySet()`, `values()`, `entrySet()`. **`Map` faz parte do Collections Framework, mas não herda de `Collection`**: um mapa não é "um grupo de elementos", é um grupo de pares, e `add(E)` não faria sentido. As visões fazem a ponte: `keySet()` é um `Set`, `values()` é uma `Collection`.

### `SortedSet` e `NavigableSet`

`SortedSet` é um `Set` cujos elementos estão **sempre ordenados** por ordem natural (`Comparable`) ou por um `Comparator`. Acrescenta `first()`, `last()`, `headSet(x)` (menores que `x`), `tailSet(x)` (maiores ou iguais) e `subSet(a, b)`. `NavigableSet` (Java 6) estende `SortedSet` com consultas de vizinhança: `lower` (<), `floor` (<=), `ceiling` (>=), `higher` (>), `pollFirst`, `pollLast` e `descendingSet()`. `TreeSet` implementa as duas.

### `SortedMap` e `NavigableMap`

Os equivalentes para mapas, ordenados **pelas chaves**: `firstKey()`, `lastKey()`, `headMap`, `tailMap`, `subMap`; e, em `NavigableMap`, `lowerKey`, `floorKey`, `ceilingKey`, `higherKey`, `firstEntry`, `pollFirstEntry` e `descendingMap()`. `TreeMap` implementa as duas.

### `SequencedCollection`, `SequencedSet` e `SequencedMap` (Java 21)

Introduzidas pela JEP 431, representam coleções e mapas com **ordem de encontro definida**: existe um primeiro e um último elemento, e a iteração segue uma ordem previsível. Antes do Java 21, pegar o último elemento exigia formas diferentes em cada classe (`lista.get(lista.size() - 1)`, `deque.getLast()`, `sortedSet.last()`, e nada pronto em `LinkedHashSet`). As novas interfaces uniformizam:

| Interface | Métodos acrescentados | Implementada por |
|---|---|---|
| `SequencedCollection<E>` | `getFirst`, `getLast`, `addFirst`, `addLast`, `removeFirst`, `removeLast`, `reversed()` | `List`, `Deque`, `SequencedSet` |
| `SequencedSet<E>` | `reversed()` devolvendo `SequencedSet` | `LinkedHashSet`, `SortedSet`/`TreeSet` |
| `SequencedMap<K,V>` | `firstEntry`, `lastEntry`, `pollFirstEntry`, `pollLastEntry`, `putFirst`, `putLast`, `reversed()`, `sequencedKeySet()`... | `LinkedHashMap`, `SortedMap`/`TreeMap` |

`reversed()` devolve uma **visão** invertida, sem copiar. `HashSet` e `HashMap` **não** são sequenciadas, porque sua ordem não é definida. Em coleções ordenadas, `addFirst`/`addLast` lançam `UnsupportedOperationException`: num `TreeSet` quem decide a posição é a comparação, não o programador.

### Demonstração

**`InterfacesPrincipais.java`**

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Deque;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.NavigableMap;
import java.util.NavigableSet;
import java.util.Queue;
import java.util.SequencedCollection;
import java.util.SequencedMap;
import java.util.SequencedSet;
import java.util.Set;
import java.util.SortedMap;
import java.util.SortedSet;
import java.util.TreeMap;
import java.util.TreeSet;

public class InterfacesPrincipais {

    public static void main(String[] args) {
        // Collection: o contrato mais geral de um grupo de elementos.
        Collection<String> colecao = new ArrayList<>(List.of("a", "b", "a"));
        System.out.println("Collection: " + colecao + " size=" + colecao.size());

        // List: sequência por posição, aceita duplicados.
        List<String> lista = new ArrayList<>(List.of("a", "b", "a"));
        lista.set(1, "B");
        System.out.println("List: " + lista + " get(2)=" + lista.get(2));

        // Set: sem duplicados.
        Set<String> conjunto = new HashSet<>(List.of("a", "b"));
        System.out.println("Set.add(\"a\") de novo = " + conjunto.add("a"));

        // Queue: fila; offer entra no fim, poll sai da cabeça.
        Queue<String> fila = new LinkedList<>();
        fila.offer("1o");
        fila.offer("2o");
        System.out.println("Queue.poll() = " + fila.poll() + " resta " + fila);

        // Deque: duas pontas.
        Deque<String> deque = new ArrayDeque<>();
        deque.offerFirst("meio");
        deque.offerFirst("inicio");
        deque.offerLast("fim");
        System.out.println("Deque: " + deque);

        // SortedSet e NavigableSet: ordenados, com consultas por vizinhança.
        SortedSet<Integer> ordenado = new TreeSet<>(List.of(40, 10, 30, 20));
        System.out.println("SortedSet: " + ordenado + " first=" + ordenado.first()
                + " headSet(30)=" + ordenado.headSet(30));
        NavigableSet<Integer> navegavel = new TreeSet<>(ordenado);
        System.out.println("NavigableSet floor(25)=" + navegavel.floor(25)
                + " ceiling(25)=" + navegavel.ceiling(25)
                + " descendingSet=" + navegavel.descendingSet());

        // Map: chave -> valor. Não é uma Collection.
        Map<String, Integer> mapa = new HashMap<>();
        mapa.put("Ana", 8);
        System.out.println("Map get(\"Ana\")=" + mapa.get("Ana")
                + " | mapa instanceof Collection? " + (mapa instanceof Collection));

        // SortedMap e NavigableMap: ordenados pela chave.
        SortedMap<String, Integer> mapaOrdenado = new TreeMap<>(Map.of("Carla", 7, "Ana", 8, "Bruno", 9));
        System.out.println("SortedMap: " + mapaOrdenado + " firstKey=" + mapaOrdenado.firstKey());
        NavigableMap<String, Integer> mapaNavegavel = new TreeMap<>(mapaOrdenado);
        System.out.println("NavigableMap higherKey(\"Ana\")=" + mapaNavegavel.higherKey("Ana")
                + " descendingMap=" + mapaNavegavel.descendingMap());

        // Sequenced* (Java 21): primeiro, último e visão invertida.
        SequencedCollection<String> seq = new ArrayList<>(List.of("x", "y", "z"));
        System.out.println("SequencedCollection getFirst=" + seq.getFirst()
                + " getLast=" + seq.getLast() + " reversed=" + seq.reversed());
        SequencedSet<String> seqSet = new LinkedHashSet<>(List.of("c", "a", "b"));
        seqSet.addFirst("z");
        System.out.println("SequencedSet: " + seqSet + " reversed=" + seqSet.reversed());
        SequencedMap<String, Integer> seqMap = new LinkedHashMap<>();
        seqMap.put("primeiro", 1);
        seqMap.put("segundo", 2);
        seqMap.putFirst("zero", 0);
        System.out.println("SequencedMap: " + seqMap + " firstEntry=" + seqMap.firstEntry()
                + " lastEntry=" + seqMap.lastEntry());
    }
}
```

Saída:

```
Collection: [a, b, a] size=3
List: [a, B, a] get(2)=a
Set.add("a") de novo = false
Queue.poll() = 1o resta [2o]
Deque: [inicio, meio, fim]
SortedSet: [10, 20, 30, 40] first=10 headSet(30)=[10, 20]
NavigableSet floor(25)=20 ceiling(25)=30 descendingSet=[40, 30, 20, 10]
Map get("Ana")=8 | mapa instanceof Collection? false
SortedMap: {Ana=8, Bruno=9, Carla=7} firstKey=Ana
NavigableMap higherKey("Ana")=Bruno descendingMap={Carla=7, Bruno=9, Ana=8}
SequencedCollection getFirst=x getLast=z reversed=[z, y, x]
SequencedSet: [z, c, a, b] reversed=[b, a, c, z]
SequencedMap: {zero=0, primeiro=1, segundo=2} firstEntry=zero=0 lastEntry=segundo=2
```

Pontos a observar: `Collection` e `List` mantiveram o `"a"` repetido, enquanto `Set.add("a")` devolveu `false`; `headSet(30)` exclui o próprio `30`; `mapa instanceof Collection` é `false`; `LinkedHashSet.addFirst("z")` colocou o elemento no início, algo que antes do Java 21 não existia.

### Tabela-resumo

| Interface | Ideia principal | Exemplo de implementação |
|---|---|---|
| `Collection` | Grupo de elementos, sem promessa de ordem ou unicidade | (via subinterfaces) `ArrayList`, `HashSet` |
| `List` | Sequência por posição, aceita duplicados | `ArrayList`, `LinkedList` |
| `Set` | Sem duplicados | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Fila: cabeça é o próximo a sair | `ArrayDeque`, `LinkedList`, `PriorityQueue` |
| `Deque` | Fila de duas pontas; também pilha | `ArrayDeque`, `LinkedList` |
| `Map` | Chave para valor, chaves únicas; não é `Collection` | `HashMap`, `LinkedHashMap`, `TreeMap` |
| `SortedSet` | Conjunto sempre ordenado | `TreeSet` |
| `NavigableSet` | Conjunto ordenado com consultas de vizinhança | `TreeSet` |
| `SortedMap` | Mapa ordenado pelas chaves | `TreeMap` |
| `NavigableMap` | Mapa ordenado com consultas de vizinhança | `TreeMap` |
| `SequencedCollection` | Ordem de encontro definida: primeiro, último, invertida | `ArrayList`, `ArrayDeque`, `LinkedHashSet` |
| `SequencedSet` | Conjunto com ordem de encontro definida | `LinkedHashSet`, `TreeSet` |
| `SequencedMap` | Mapa com ordem de encontro definida | `LinkedHashMap`, `TreeMap` |

### Síntese da Parte 2

- Duas raízes: `Collection` (elementos) e `Map` (pares). `Map` pertence ao framework sem herdar de `Collection`.
- `List` = posição, `Set` = unicidade, `Queue` = cabeça da fila, `Deque` = duas pontas.
- `Sorted*` e `Navigable*` acrescentam ordenação e consultas por vizinhança.
- `Sequenced*` (Java 21) uniformizam primeiro, último e visão invertida para quem tem ordem definida.

---

## Parte 3: Ordem vs Ordenação

> Nem toda coleção que mantém uma ordem está ordenada. "Ordem" é como os elementos aparecem; "ordenação" é uma regra de comparação que organiza os elementos.

Três situações diferentes, que costumam ser confundidas:

| Situação | O que define a sequência de iteração | Estruturas |
|---|---|---|
| **Sem ordem garantida** | Detalhes internos (hash, capacidade). Pode mudar ao inserir mais elementos ou trocar de versão do JDK | `HashSet`, `HashMap` |
| **Ordem** (de inserção, de posição ou de acesso) | A história das operações: quem entrou antes aparece antes | `ArrayList`, `LinkedList`, `ArrayDeque`, `LinkedHashSet`, `LinkedHashMap` |
| **Ordenação** | Uma regra de comparação (`compareTo` ou `Comparator`), independente de quando cada elemento entrou | `TreeSet`, `TreeMap` |

`PriorityQueue` é um caso à parte: a regra de comparação define **quem está na cabeça**, mas não a sequência de iteração.

O programa abaixo insere as mesmas seis frutas, na mesma sequência, nas dez estruturas.

**`OrdemOrdenacao.java`**

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.PriorityQueue;
import java.util.Queue;
import java.util.TreeMap;
import java.util.TreeSet;

public class OrdemOrdenacao {

    // Mesma sequência de inserção para todas as estruturas.
    static final List<String> ENTRADA = List.of("Pera", "Uva", "Banana", "Abacaxi", "Manga", "Caju");

    static void mostrar(String nome, Collection<String> c) {
        c.addAll(ENTRADA);
        System.out.printf("%-14s %s%n", nome, c);
    }

    static void mostrar(String nome, Map<String, Integer> m) {
        for (String fruta : ENTRADA) {
            m.put(fruta, fruta.length());
        }
        System.out.printf("%-14s %s%n", nome, m.keySet());
    }

    public static void main(String[] args) {
        System.out.println("Inserção:      " + ENTRADA);
        mostrar("ArrayList", new ArrayList<>());
        mostrar("LinkedList", new LinkedList<>());
        mostrar("ArrayDeque", new ArrayDeque<>());
        mostrar("PriorityQueue", new PriorityQueue<>());
        mostrar("HashSet", new HashSet<>());
        mostrar("LinkedHashSet", new LinkedHashSet<>());
        mostrar("TreeSet", new TreeSet<>());
        mostrar("HashMap", new HashMap<>());
        mostrar("LinkedHashMap", new LinkedHashMap<>());
        mostrar("TreeMap", new TreeMap<>());

        // PriorityQueue: a iteração não é ordenada, mas poll() sempre entrega a menor.
        Queue<String> pq = new PriorityQueue<>(ENTRADA);
        System.out.print("poll() repetido:");
        while (!pq.isEmpty()) {
            System.out.print(" " + pq.poll());
        }
        System.out.println();
    }
}
```

Saída:

```
Inserção:      [Pera, Uva, Banana, Abacaxi, Manga, Caju]
ArrayList      [Pera, Uva, Banana, Abacaxi, Manga, Caju]
LinkedList     [Pera, Uva, Banana, Abacaxi, Manga, Caju]
ArrayDeque     [Pera, Uva, Banana, Abacaxi, Manga, Caju]
PriorityQueue  [Abacaxi, Banana, Caju, Uva, Manga, Pera]
HashSet        [Pera, Uva, Caju, Abacaxi, Manga, Banana]
LinkedHashSet  [Pera, Uva, Banana, Abacaxi, Manga, Caju]
TreeSet        [Abacaxi, Banana, Caju, Manga, Pera, Uva]
HashMap        [Pera, Uva, Caju, Abacaxi, Manga, Banana]
LinkedHashMap  [Pera, Uva, Banana, Abacaxi, Manga, Caju]
TreeMap        [Abacaxi, Banana, Caju, Manga, Pera, Uva]
poll() repetido: Abacaxi Banana Caju Manga Pera Uva
```

Leitura da saída, estrutura por estrutura:

| Estrutura | Ordem ou ordenação? | O que a saída mostra |
|---|---|---|
| `ArrayList` | Ordem de posição | Igual à inserção |
| `LinkedList` | Ordem de posição | Igual à inserção |
| `ArrayDeque` | Ordem da cabeça para a cauda | Igual à inserção (inserimos todos no fim) |
| `PriorityQueue` | Nenhuma das duas na iteração | Só o primeiro (`Abacaxi`) é garantido; o resto segue o layout interno do heap |
| `HashSet` | Nenhuma | Nem inserção, nem alfabética |
| `LinkedHashSet` | Ordem de inserção | Igual à inserção |
| `TreeSet` | Ordenação natural | Alfabética |
| `HashMap` | Nenhuma | Mesma sequência do `HashSet`, porque `HashSet` é implementado com um `HashMap` interno |
| `LinkedHashMap` | Ordem de inserção das chaves | Igual à inserção |
| `TreeMap` | Ordenação das chaves | Alfabética |

### 1. Por que `HashSet` e `HashMap` não servem quando a ordem importa

Essas estruturas distribuem os elementos em um array de "baldes" (*buckets*) segundo o `hashCode()` de cada um. A iteração percorre os baldes do índice 0 ao último, então a sequência reflete **o valor do hash módulo a capacidade**, não a história das inserções. Pior: quando o número de elementos passa de 75% da capacidade (fator de carga padrão 0,75), a tabela dobra de tamanho e os elementos são redistribuídos, o que pode mudar a ordem de iteração **inteira** depois de um único `add`. A documentação de `HashSet` diz explicitamente: "*It makes no guarantees as to the iteration order of the set; in particular, it does not guarantee that the order will remain constant over time.*"

O perigo maior é quando a ordem **parece** correta num teste pequeno (por coincidência, inteiros pequenos costumam sair em ordem crescente) e o programa passa a depender disso. Se a ordem importa, a escolha é `LinkedHashSet`/`LinkedHashMap` (inserção) ou `TreeSet`/`TreeMap` (ordenação).

### 2. Por que `PriorityQueue` garante a cabeça, mas não a iteração

`PriorityQueue` é implementada como um **heap binário** armazenado em array. O heap mantém uma única propriedade: cada pai é menor ou igual aos seus filhos. Isso garante que o menor elemento está na posição 0 (a cabeça), mas não diz nada sobre a ordem entre irmãos ou entre ramos diferentes. O iterador e o `toString()` percorrem o array na sequência física, por isso a saída `[Abacaxi, Banana, Caju, Uva, Manga, Pera]` tem `Uva` antes de `Manga`. Cada `poll()` remove a cabeça e reorganiza o heap em O(log n), trazendo o próximo menor para a posição 0; é por isso que a sequência de `poll()` sai ordenada. A documentação diz: "*The Iterator provided in method iterator() ... [is] not guaranteed to traverse the elements of the priority queue in any particular order.*"

### 3. Por que `TreeSet` e `TreeMap` são estruturas ordenadas por comparação

São implementadas como **árvore rubro-negra**, uma árvore binária de busca balanceada. Cada inserção compara o novo elemento (ou chave) com os nós usando `compareTo` ou o `Comparator` fornecido e desce para a esquerda ou para a direita. A iteração é um percurso em ordem (esquerda, nó, direita), que produz os elementos do menor para o maior. A posição de um elemento depende **só da comparação**, nunca do momento em que entrou. Consequência importante: a comparação também decide o que é duplicado. Se `compare(a, b) == 0`, a árvore trata `a` e `b` como o mesmo elemento (Partes 7 e 9).

### Perguntas de verdadeiro ou falso

1. `LinkedHashSet` mantém os elementos em ordem alfabética.
2. `ArrayList` mantém a ordem de inserção, mas isso não significa que a lista esteja ordenada.
3. Percorrer uma `PriorityQueue` com `for` aprimorado visita os elementos do menor para o maior.
4. `TreeMap` organiza as entradas pela ordenação das chaves, não dos valores.
5. Se um `HashSet<String>` imprimiu os elementos em ordem alfabética em um teste, é seguro contar com essa ordem no programa.

### Gabarito comentado

1. **Falso.** `LinkedHashSet` preserva a **ordem de inserção**. Na saída acima, `LinkedHashSet` imprimiu `[Pera, Uva, Banana, ...]`, exatamente como entrou. Ordem alfabética é ordenação, papel do `TreeSet`.
2. **Verdadeiro.** A lista guarda os elementos na posição em que foram colocados; ela só fica ordenada se alguém chamar `sort`. `[Pera, Uva, Banana]` tem ordem, mas não está ordenada.
3. **Falso.** Só a cabeça é garantida. A iteração segue o array interno do heap, como `[Abacaxi, Banana, Caju, Uva, Manga, Pera]` mostrou. Para obter a sequência por prioridade, use `poll()` repetidamente (consumindo a fila) ou copie para uma lista e ordene.
4. **Verdadeiro.** A comparação é aplicada às chaves; os valores não participam. Para ordenar pelo valor é preciso copiar as entradas para uma lista e ordenar com um `Comparator`.
5. **Falso.** A ordem de um `HashSet` é consequência dos códigos hash e da capacidade; uma inserção a mais, um redimensionamento ou outra versão do JDK podem mudá-la. Coincidência observada não é contrato.

### Síntese da Parte 3

- **Ordem** vem da história das operações; **ordenação** vem de uma regra de comparação.
- `HashSet`/`HashMap`: sem ordem garantida. `Linked*`: ordem de inserção. `Tree*`: ordenação.
- `PriorityQueue`: a comparação define a cabeça; a iteração não é ordenada.

---

## Parte 4: Critérios Para Escolher a Coleção

A escolha começa por **uma pergunta sobre o formato dos dados** e só depois passa ao desempenho:

1. **Os dados são pares chave-valor?** Se sim, é um `Map`. Se não, segue.
2. **Pode haver repetição?** Se a repetição deve ser eliminada ou é proibida, é um `Set`. Se é permitida, segue.
3. **O acesso é pelas extremidades (fila, pilha) ou por prioridade?** Se sim, `ArrayDeque` ou `PriorityQueue`. Se não, é uma `List`.
4. **Dentro da família escolhida, qual ordem é necessária?** Nenhuma: `Hash*`. Inserção: `Linked*`. Ordenação: `Tree*`.

### Guia de decisão

| Situação | Melhor escolha | Justificativa | Cuidado |
|---|---|---|---|
| Acesso por índice, leitura frequente | `ArrayList` | `get(i)` em O(1); array contíguo, bom uso de cache | Inserir/remover no meio é O(n) |
| Permitir duplicados, manter posição | `ArrayList` | `List` aceita repetição e guarda a posição | `contains` é O(n); para muitas buscas, considere um `Set` auxiliar |
| Inserções e remoções frequentes nas duas pontas, com uso também como lista | `LinkedList` | `addFirst`/`removeFirst`/`addLast`/`removeLast` em O(1) | `get(i)` é O(n); mais memória por elemento (dois ponteiros por nó) |
| Fila FIFO ou pilha LIFO | `ArrayDeque` | O(1) amortizado nas pontas, menos memória e mais rápido que `LinkedList` | Não aceita `null`; não tem acesso por índice |
| Sempre processar o mais urgente/menor | `PriorityQueue` | `peek` O(1), `offer`/`poll` O(log n) | Iteração não ordenada; não aceita `null`; precisa de `Comparable` ou `Comparator` |
| Remover duplicados, ordem irrelevante | `HashSet` | `add`/`contains`/`remove` O(1) em média | Exige `equals` e `hashCode` corretos; ordem não garantida |
| Remover duplicados preservando a ordem de inserção | `LinkedHashSet` | Mesmo custo do `HashSet`, mais uma lista ligada interna | Um pouco mais de memória; reinserir um elemento existente não muda sua posição |
| Manter elementos únicos e ordenados | `TreeSet` | Árvore balanceada, O(log n); oferece `floor`, `ceiling`, `headSet` | Comparação igual a 0 = duplicado; `null` não é aceito com ordem natural |
| Associar chave e valor, ordem irrelevante | `HashMap` | `get`/`put` O(1) em média | Chave com `equals`/`hashCode` corretos e imutável |
| Associar chave e valor preservando inserção (ou ordem de acesso) | `LinkedHashMap` | Custo do `HashMap` com ordem previsível; base para caches LRU | Ordem de acesso só com o construtor `(cap, fator, true)` |
| Associar chave e valor com chaves ordenadas ou busca por faixa | `TreeMap` | O(log n); `firstKey`, `floorKey`, `subMap` | O `Comparator` define a igualdade das chaves |
| Desempenho em busca por conteúdo | `HashSet`/`HashMap` | O(1) médio contra O(n) de uma lista | Só vale para busca por igualdade, não por faixa |
| Desempenho em busca por faixa ("o menor maior que x") | `TreeSet`/`TreeMap` | O(log n) com `ceiling`/`higher` | Exige uma ordenação total coerente |

### Cenários para você escolher

1. Um navegador precisa implementar o botão "Voltar": cada página visitada é guardada e o botão sempre retorna à última visitada.
2. Um evento recebe inscrições por e-mail. Não pode haver e-mail repetido, e a lista de confirmados deve ser exibida na ordem em que as pessoas se inscreveram.
3. Um torneio precisa consultar rapidamente a pontuação de um jogador pelo nome e, no fim, imprimir o placar com os nomes em ordem alfabética.
4. Uma nota fiscal tem itens que podem repetir o mesmo produto (vendido em momentos diferentes), e o sistema precisa exibir e corrigir "o item da linha 3".
5. Uma impressora compartilhada recebe documentos; os marcados como urgentes devem ser impressos antes dos normais, e entre documentos da mesma urgência vale a ordem de chegada.

### Gabarito comentado

1. **`ArrayDeque` usada como pilha** (`Deque<String> historico = new ArrayDeque<>()`, com `push` e `pop`). O acesso é sempre no topo (LIFO). `Stack` é legada e sincronizada sem necessidade; `ArrayList` funcionaria, mas `remove(size() - 1)` expressa mal a intenção.
2. **`LinkedHashSet<String>`**. `Set` elimina repetição; `Linked` preserva a ordem de inscrição. `HashSet` perderia a ordem; `TreeSet` ordenaria por e-mail; `ArrayList` exigiria `contains` O(n) antes de cada inserção.
3. **`TreeMap<String, Integer>`**. Busca pela chave em O(log n) e iteração já em ordem alfabética. Uma alternativa válida é `HashMap` durante o torneio e, no fim, `new TreeMap<>(mapa)` para imprimir: O(1) nas consultas e um único custo de ordenação.
4. **`ArrayList<ItemNota>`**. Há repetição permitida e acesso por posição (`get(2)` para a linha 3, `set` para corrigir). Um `Set` eliminaria itens legítimos; um `Map` exigiria inventar uma chave.
5. **`PriorityQueue<Documento>`** com `Comparator` (ou `Comparable`) que compara a urgência e, no empate, um número sequencial de chegada. Sem o desempate, documentos de mesma urgência saem em ordem arbitrária, porque `PriorityQueue` não é estável.

### Síntese da Parte 4

- Decida primeiro pelo formato (pares? repetição? extremidades?), depois pela ordem, por último pelo desempenho.
- `ArrayDeque` é a escolha padrão para fila e pilha; `ArrayList`, para lista.
- `Hash*` para velocidade sem ordem, `Linked*` para inserção, `Tree*` para ordenação e busca por faixa.

---
## Parte 5: Listas

### 1. `ArrayList`

`ArrayList<E>` guarda os elementos em um **array interno redimensionável**. Quando o array enche, a classe cria um novo array cerca de 50% maior e copia os elementos; por isso `add` no fim é O(1) **amortizado**: a cópia é cara, mas rara.

| Característica | Comportamento |
|---|---|
| Ordem | Por posição, de `0` a `size() - 1` |
| Duplicados | Permitidos |
| `null` | Permitido, quantas vezes quiser |
| `get(i)` / `set(i, x)` | O(1): cálculo direto do endereço no array |
| `add(x)` no fim | O(1) amortizado |
| `add(i, x)` / `remove(i)` no meio | O(n): desloca todos os elementos à direita |
| `contains` / `indexOf` / `remove(Object)` | O(n): busca linear com `equals` |
| Generics | `List<Produto>` só aceita `Produto`; o compilador rejeita outros tipos e elimina casts |

### 2. `LinkedList`

`LinkedList<E>` é uma **lista duplamente encadeada**: cada nó guarda o elemento e duas referências, para o nó anterior e para o próximo. A lista conhece o primeiro e o último nó.

| Característica | Comportamento |
|---|---|
| Interfaces | `List` **e** `Deque`: serve como lista, fila e pilha |
| `get(i)` | O(n): percorre nós a partir da ponta mais próxima |
| `addFirst`, `addLast`, `removeFirst`, `removeLast` | O(1) |
| Inserir/remover com um `Iterator`/`ListIterator` já posicionado | O(1) |
| `null` e duplicados | Permitidos |
| Memória | Cada elemento custa um objeto nó com três referências |

**Cuidado com um mito.** "LinkedList é melhor para inserir no meio" só vale se você **já estiver** no ponto de inserção (com um iterador). `lista.add(500, x)` precisa primeiro caminhar até a posição 500, o que é O(n), igual ao deslocamento do `ArrayList`, e na prática mais lento, porque percorrer nós espalhados na memória é pior para o cache do processador do que copiar um bloco contíguo. Para fila e pilha, `ArrayDeque` costuma ser melhor que as duas.

### 3. Exemplos com `ArrayList<String>` e `LinkedList<String>`

**`ListasBasicas.java`**

```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;

public class ListasBasicas {

    public static void main(String[] args) {
        // ArrayList: array interno redimensionável.
        List<String> cidades = new ArrayList<>();
        cidades.add("Brasília");
        cidades.add("Goiânia");
        cidades.add("Brasília");        // duplicado é permitido
        cidades.add(null);              // null é permitido
        cidades.add(1, "Anápolis");     // insere no meio: desloca os seguintes
        System.out.println("ArrayList: " + cidades);
        System.out.println("get(1) = " + cidades.get(1));            // acesso direto por índice
        System.out.println("indexOf(Brasília) = " + cidades.indexOf("Brasília"));
        System.out.println("lastIndexOf(Brasília) = " + cidades.lastIndexOf("Brasília"));
        cidades.remove(null);           // remove a primeira ocorrência de null
        cidades.set(0, "Taguatinga");   // substitui na posição 0
        System.out.println("Depois de remove(null) e set(0): " + cidades);

        // LinkedList: lista duplamente encadeada que também é Deque.
        LinkedList<String> tarefas = new LinkedList<>();
        tarefas.add("estudar");
        tarefas.addFirst("acordar");    // operação de extremidade
        tarefas.addLast("dormir");
        System.out.println("LinkedList: " + tarefas);
        System.out.println("getFirst = " + tarefas.getFirst() + ", getLast = " + tarefas.getLast());

        // Como fila (FIFO): entra no fim, sai do começo.
        tarefas.offer("revisar");
        System.out.println("poll (fila) = " + tarefas.poll() + " -> " + tarefas);

        // Como pilha (LIFO): push e pop trabalham no começo.
        tarefas.push("urgente");
        System.out.println("pop (pilha) = " + tarefas.pop() + " -> " + tarefas);
    }
}
```

Saída:

```
ArrayList: [Brasília, Anápolis, Goiânia, Brasília, null]
get(1) = Anápolis
indexOf(Brasília) = 0
lastIndexOf(Brasília) = 3
Depois de remove(null) e set(0): [Taguatinga, Anápolis, Goiânia, Brasília]
LinkedList: [acordar, estudar, dormir]
getFirst = acordar, getLast = dormir
poll (fila) = acordar -> [estudar, dormir, revisar]
pop (pilha) = urgente -> [estudar, dormir, revisar]
```

Observações:

- `add(1, "Anápolis")` empurrou `Goiânia` e o segundo `Brasília` uma posição para a direita.
- `remove(null)` chama `remove(Object)`. Cuidado com `List<Integer>`: `lista.remove(1)` remove a **posição** 1, e `lista.remove(Integer.valueOf(1))` remove o **valor** 1. A sobrecarga escolhida depende do tipo do argumento.
- `tarefas` foi declarada como `LinkedList<String>` porque o exemplo usa, na mesma variável, métodos de `List` (`add`), de `Deque` (`push`, `pop`, `offer`, `poll`) e de `SequencedCollection` (`getFirst`). Em código real, escolha um papel e declare pela interface correspondente.

### 4. Exemplo com tipo complexo: `Produto`

Com objetos próprios, a lista precisa saber quando dois produtos são "o mesmo" para responder a `contains`, `indexOf` e `remove(Object)`. Essas operações usam `equals`. Por isso `Produto` sobrescreve `equals` (e `hashCode`, que sempre o acompanha; ver Parte 9) usando o código, que é a identidade do produto e é `final`.

**`Produto.java`**

```java
import java.util.Objects;

public class Produto {

    private final String codigo;   // identidade: não muda depois de criado
    private String nome;
    private double preco;

    public Produto(String codigo, String nome, double preco) {
        this.codigo = codigo;
        this.nome = nome;
        this.preco = preco;
    }

    public String getCodigo() {
        return codigo;
    }

    public String getNome() {
        return nome;
    }

    public double getPreco() {
        return preco;
    }

    public void setPreco(double preco) {
        this.preco = preco;
    }

    // Dois produtos são iguais quando têm o mesmo código.
    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Produto)) {
            return false;
        }
        Produto outro = (Produto) o;
        return codigo.equals(outro.codigo);
    }

    @Override
    public int hashCode() {
        return Objects.hash(codigo);
    }

    @Override
    public String toString() {
        return String.format("%s %s R$ %.2f", codigo, nome, preco);
    }
}
```

**`CarrinhoDemo.java`**

```java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class CarrinhoDemo {

    // Busca linear: percorre a lista comparando o código.
    static Produto buscarPorCodigo(List<Produto> itens, String codigo) {
        for (Produto p : itens) {
            if (p.getCodigo().equals(codigo)) {
                return p;
            }
        }
        return null; // não encontrado
    }

    static void listar(String titulo, List<Produto> itens) {
        System.out.println(titulo);
        for (int i = 0; i < itens.size(); i++) {
            System.out.println("  [" + i + "] " + itens.get(i));
        }
    }

    public static void main(String[] args) {
        List<Produto> carrinho = new ArrayList<>();

        // Adicionar
        carrinho.add(new Produto("P1", "Caderno", 25.90));
        carrinho.add(new Produto("P2", "Caneta", 3.50));
        carrinho.add(new Produto("P3", "Mochila", 189.00));
        carrinho.add(new Produto("P4", "Borracha", 1.99));
        listar("Carrinho inicial:", carrinho);

        // Buscar
        Produto achado = buscarPorCodigo(carrinho, "P3");
        System.out.println("Busca P3: " + achado);
        System.out.println("Busca P9: " + buscarPorCodigo(carrinho, "P9"));

        // contains e indexOf usam equals: basta um objeto com o mesmo código.
        Produto chave = new Produto("P2", "qualquer nome", 0);
        System.out.println("contains(P2)? " + carrinho.contains(chave)
                + " | indexOf(P2) = " + carrinho.indexOf(chave));

        // Alterar: o objeto na lista é o mesmo que 'achado'.
        achado.setPreco(159.00);
        // Alterar por posição: substitui o elemento inteiro.
        carrinho.set(0, new Produto("P1", "Caderno 200 folhas", 32.00));
        listar("Depois de alterar:", carrinho);

        // Remover por objeto (usa equals) e por índice.
        carrinho.remove(chave);
        Produto removido = carrinho.remove(0);
        System.out.println("Removido por índice: " + removido);
        listar("Depois de remover:", carrinho);

        // Iterar e somar
        carrinho.add(new Produto("P5", "Lápis", 2.00));
        double total = 0;
        for (Produto p : carrinho) {
            total += p.getPreco();
        }
        System.out.printf("Total: R$ %.2f%n", total);

        // Remover durante a iteração: só com Iterator.remove().
        Iterator<Produto> it = carrinho.iterator();
        while (it.hasNext()) {
            Produto p = it.next();
            if (p.getPreco() < 5.00) {
                it.remove();
            }
        }
        listar("Sem itens abaixo de R$ 5,00:", carrinho);
    }
}
```

Saída:

```
Carrinho inicial:
  [0] P1 Caderno R$ 25,90
  [1] P2 Caneta R$ 3,50
  [2] P3 Mochila R$ 189,00
  [3] P4 Borracha R$ 1,99
Busca P3: P3 Mochila R$ 189,00
Busca P9: null
contains(P2)? true | indexOf(P2) = 1
Depois de alterar:
  [0] P1 Caderno 200 folhas R$ 32,00
  [1] P2 Caneta R$ 3,50
  [2] P3 Mochila R$ 159,00
  [3] P4 Borracha R$ 1,99
Removido por índice: P1 Caderno 200 folhas R$ 32,00
Depois de remover:
  [0] P3 Mochila R$ 159,00
  [1] P4 Borracha R$ 1,99
Total: R$ 162,99
Sem itens abaixo de R$ 5,00:
  [0] P3 Mochila R$ 159,00
```

Leitura por operação:

| Operação | Código usado | O que aconteceu |
|---|---|---|
| Adicionar | `add(produto)` | Inseridos no fim, na ordem de chamada |
| Buscar por atributo | Laço `for` aprimorado em `buscarPorCodigo` | Busca linear O(n); devolve `null` quando não encontra |
| Buscar por igualdade | `contains(chave)`, `indexOf(chave)` | `chave` tem outro nome e preço, mas o mesmo código: `equals` devolve `true` |
| Alterar o objeto | `achado.setPreco(159.00)` | A lista guarda **referências**: alterar `achado` altera o elemento dentro da lista |
| Alterar a posição | `set(0, novoProduto)` | Substitui o elemento inteiro da posição 0 |
| Remover por objeto | `remove(chave)` | Remove a primeira ocorrência igual segundo `equals` |
| Remover por índice | `remove(0)` | Devolve o elemento removido |
| Iterar | `for (Produto p : carrinho)` | Soma dos preços |
| Remover iterando | `Iterator.remove()` | Remove Borracha e Lápis sem `ConcurrentModificationException` |

**Por que `Iterator.remove()`?** O `for` aprimorado usa um iterador escondido. Se o laço chamar `carrinho.remove(p)`, a lista muda "pelas costas" do iterador, que detecta a alteração (pelo contador interno `modCount`) e lança `ConcurrentModificationException` na próxima chamada a `next()`. `it.remove()` remove o elemento que o próprio iterador acabou de devolver e mantém o iterador consistente. Desde o Java 8 existe também `carrinho.removeIf(p -> p.getPreco() < 5.00)`, que faz o mesmo em uma linha (Parte 12).

### Exercício prático

**Registro de temperaturas.** Leia `N` temperaturas inteiras na ordem em que foram medidas. Informe a maior temperatura, **todas as posições** em que ela ocorreu e quantas medições ficaram acima da média. A solução natural é `ArrayList<Integer>`: a posição de cada medição importa, há repetição legítima e o acesso por índice é direto. O enunciado completo, com entrada, saída esperada, restrições, dicas, 5 casos de teste e solução, é o **Exercício 1 da Parte 13**. O **Exercício 2** da mesma parte trabalha `LinkedList` como playlist manipulada pelas extremidades.

### Síntese da Parte 5

- `ArrayList`: array redimensionável; índice O(1); meio O(n). É a lista padrão.
- `LinkedList`: nós duplamente encadeados; extremidades O(1); índice O(n); também é `Deque`.
- `contains`, `indexOf` e `remove(Object)` dependem de `equals`.
- Remova durante a iteração com `Iterator.remove()` ou `removeIf`.

---

## Parte 6: Queue, Deque e PriorityQueue

### 1. O que é `Queue`

`Queue<E>` modela elementos **esperando processamento**. O conceito central é a **cabeça**: o elemento que sai no próximo `poll()`. Cada operação existe em duas versões:

| Operação | Lança exceção em caso de falha | Devolve valor especial |
|---|---|---|
| Inserir | `add(e)`: `IllegalStateException` se a fila tiver capacidade e estiver cheia | `offer(e)`: devolve `false` |
| Remover a cabeça | `remove()`: `NoSuchElementException` se vazia | `poll()`: devolve `null` |
| Consultar a cabeça | `element()`: `NoSuchElementException` se vazia | `peek()`: devolve `null` |

Use a versão que lança exceção quando a fila vazia for um **erro de programação**, e a que devolve `null` quando for uma **situação normal** do fluxo (por exemplo, "processe enquanto houver itens").

### 2. O que é `Deque`

`Deque<E>` estende `Queue` com operações nas **duas pontas**. Os mesmos métodos servem a três papéis:

| Papel | Inserir | Remover | Consultar |
|---|---|---|---|
| Fila (FIFO) | `offer` = `offerLast` | `poll` = `pollFirst` | `peek` = `peekFirst` |
| Pilha (LIFO) | `push` = `addFirst` | `pop` = `removeFirst` | `peek` = `peekFirst` |
| Duas pontas | `offerFirst`, `offerLast` | `pollFirst`, `pollLast` | `peekFirst`, `peekLast` |

### 3. Quando usar `ArrayDeque`

`ArrayDeque` é um **array circular** redimensionável: dois índices marcam a cabeça e a cauda e "dão a volta" no array. Todas as operações nas pontas são O(1) amortizado. É a implementação recomendada pela própria documentação para fila e pilha: "*This class is likely to be faster than Stack when used as a stack, and faster than LinkedList when used as a queue.*" Use quando o acesso for **apenas pelas extremidades**. Não use quando precisar de índice, de `null` ou de prioridade.

### 4. Quando usar `PriorityQueue`

Quando a pergunta for sempre "**qual é o próximo mais importante?**" e não "qual chegou primeiro?": triagem de pronto-socorro, agendador de tarefas, eventos de simulação ordenados por tempo, algoritmos como Dijkstra. O custo é O(log n) para `offer` e `poll` e O(1) para `peek`.

### 5. `ArrayDeque` como fila, pilha e deque

**`FilaPilhaDeque.java`**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Queue;

public class FilaPilhaDeque {

    public static void main(String[] args) {
        // Fila FIFO: o primeiro a entrar é o primeiro a sair.
        Queue<String> fila = new ArrayDeque<>();
        fila.offer("Ana");
        fila.offer("Bruno");
        fila.offer("Carla");
        System.out.println("Fila: " + fila + " | peek = " + fila.peek());
        System.out.println("Atendido: " + fila.poll());
        System.out.println("Atendido: " + fila.poll());
        System.out.println("Fila agora: " + fila);

        // Pilha LIFO: o último a entrar é o primeiro a sair.
        Deque<String> pilha = new ArrayDeque<>();
        pilha.push("página 1");
        pilha.push("página 2");
        pilha.push("página 3");
        System.out.println("Pilha: " + pilha + " | topo = " + pilha.peek());
        System.out.println("Voltar: " + pilha.pop());
        System.out.println("Pilha agora: " + pilha);

        // Operações nas duas extremidades.
        Deque<Integer> d = new ArrayDeque<>();
        d.offerFirst(2);
        d.offerFirst(1);
        d.offerLast(3);
        d.offerLast(4);
        System.out.println("Deque: " + d);
        System.out.println("pollFirst = " + d.pollFirst() + ", pollLast = " + d.pollLast() + " -> " + d);

        // Fila vazia: poll/peek devolvem null; remove/element lançam exceção.
        Queue<String> vazia = new ArrayDeque<>();
        System.out.println("poll em vazia = " + vazia.poll());
        try {
            vazia.remove();
        } catch (java.util.NoSuchElementException e) {
            System.out.println("remove em vazia: NoSuchElementException");
        }

        // ArrayDeque não aceita null: null é o sinal de "fila vazia" de poll().
        try {
            fila.offer(null);
        } catch (NullPointerException e) {
            System.out.println("offer(null): NullPointerException");
        }
    }
}
```

Saída:

```
Fila: [Ana, Bruno, Carla] | peek = Ana
Atendido: Ana
Atendido: Bruno
Fila agora: [Carla]
Pilha: [página 3, página 2, página 1] | topo = página 3
Voltar: página 3
Pilha agora: [página 2, página 1]
Deque: [1, 2, 3, 4]
pollFirst = 1, pollLast = 4 -> [2, 3]
poll em vazia = null
remove em vazia: NoSuchElementException
offer(null): NullPointerException
```

Note que a pilha imprime `[página 3, página 2, página 1]`: o `toString` vai da cabeça (topo) para a cauda. **Por que `ArrayDeque` rejeita `null`?** Porque `poll()` e `peek()` usam `null` para dizer "vazia". Se `null` pudesse ser elemento, `poll()` devolvendo `null` seria ambíguo. `LinkedList` aceita `null` e herda exatamente essa ambiguidade.

### 6. `PriorityQueue`

- **Cabeça:** o **menor** elemento segundo a comparação. "Menor" significa "vem primeiro"; para que o maior saia primeiro, inverta a comparação.
- **Ordem natural:** sem `Comparator`, os elementos precisam implementar `Comparable` (`String`, `Integer` e `LocalDate` já implementam). Se não implementarem, a primeira inserção lança `ClassCastException`.
- **`Comparator`:** passado no construtor, define outra regra sem alterar a classe dos elementos.
- **`Comparable`:** a classe do elemento define sua própria ordem natural em `compareTo`.
- **Iteração:** percorre o heap na ordem física do array; só a cabeça é garantida (Parte 3).
- **Não é estável:** elementos com comparação igual a 0 saem em ordem arbitrária. Para garantir "ordem de chegada no empate", inclua um número sequencial na comparação.

**`PrioridadeTexto.java`**

```java
import java.util.Collections;
import java.util.List;
import java.util.PriorityQueue;
import java.util.Queue;

public class PrioridadeTexto {

    public static void main(String[] args) {
        List<String> palavras = List.of("manga", "abacate", "uva", "caqui", "banana");

        // Ordem natural de String (compareTo): a menor fica na cabeça.
        Queue<String> pq = new PriorityQueue<>(palavras);
        System.out.println("toString (iteração): " + pq);
        System.out.println("peek (cabeça):       " + pq.peek());
        System.out.print("poll em sequência:   ");
        while (!pq.isEmpty()) {
            System.out.print(pq.poll() + " ");
        }
        System.out.println();

        // Comparator invertido: a maior fica na cabeça.
        Queue<String> maiorPrimeiro = new PriorityQueue<>(Collections.reverseOrder());
        maiorPrimeiro.addAll(palavras);
        System.out.println("reverseOrder, peek:  " + maiorPrimeiro.peek());

        // Comparator por tamanho (lambda); empate desfeito pela ordem alfabética.
        Queue<String> menorTamanho = new PriorityQueue<>((a, b) -> {
            if (a.length() != b.length()) {
                return Integer.compare(a.length(), b.length());
            }
            return a.compareTo(b);
        });
        menorTamanho.addAll(palavras);
        System.out.print("por tamanho:         ");
        while (!menorTamanho.isEmpty()) {
            System.out.print(menorTamanho.poll() + " ");
        }
        System.out.println();
    }
}
```

Saída:

```
toString (iteração): [abacate, banana, uva, caqui, manga]
peek (cabeça):       abacate
poll em sequência:   abacate banana caqui manga uva
reverseOrder, peek:  uva
por tamanho:         uva caqui manga banana abacate
```

O `Comparator` por tamanho foi escrito como expressão lambda `(a, b) -> { ... }`: é uma forma compacta de implementar a interface funcional `Comparator<String>`, cujo único método abstrato é `compare(a, b)`. Equivale a uma classe que implementa `Comparator<String>` com esse corpo. O desempate alfabético garante que `caqui` saia antes de `manga`, ambas com 5 letras.

**Tipo complexo: `Atendimento implements Comparable<Atendimento>`.** Em um pronto-socorro, a gravidade decide (1 é a mais grave) e, entre pacientes de mesma gravidade, vale a ordem de chegada. A senha de chegada é gerada por um atributo `static`, compartilhado por todos os objetos.

**`Atendimento.java`**

```java
public class Atendimento implements Comparable<Atendimento> {

    private static int proximaSenha = 1;   // contador de chegada, compartilhado

    private final String paciente;
    private final int gravidade;           // 1 = mais grave ... 5 = menos grave
    private final int senha;               // ordem de chegada

    public Atendimento(String paciente, int gravidade) {
        this.paciente = paciente;
        this.gravidade = gravidade;
        this.senha = proximaSenha++;
    }

    // Menor gravidade numérica vem primeiro; empate: quem chegou antes.
    @Override
    public int compareTo(Atendimento outro) {
        if (this.gravidade != outro.gravidade) {
            return Integer.compare(this.gravidade, outro.gravidade);
        }
        return Integer.compare(this.senha, outro.senha);
    }

    @Override
    public String toString() {
        return paciente + "(g" + gravidade + ",#" + senha + ")";
    }
}
```

**`ProntoSocorro.java`**

```java
import java.util.PriorityQueue;
import java.util.Queue;

public class ProntoSocorro {

    public static void main(String[] args) {
        Queue<Atendimento> triagem = new PriorityQueue<>();
        triagem.offer(new Atendimento("Ana", 3));
        triagem.offer(new Atendimento("Bruno", 1));
        triagem.offer(new Atendimento("Carla", 3));
        triagem.offer(new Atendimento("Davi", 2));
        triagem.offer(new Atendimento("Eva", 1));

        System.out.println("Iteração (não ordenada): " + triagem);
        System.out.println("Próximo (peek): " + triagem.peek());

        System.out.println("Ordem de atendimento:");
        int ordem = 1;
        while (!triagem.isEmpty()) {
            System.out.println("  " + ordem + ". " + triagem.poll());
            ordem++;
        }
    }
}
```

Saída:

```
Iteração (não ordenada): [Bruno(g1,#2), Eva(g1,#5), Carla(g3,#3), Ana(g3,#1), Davi(g2,#4)]
Próximo (peek): Bruno(g1,#2)
Ordem de atendimento:
  1. Bruno(g1,#2)
  2. Eva(g1,#5)
  3. Davi(g2,#4)
  4. Ana(g3,#1)
  5. Carla(g3,#3)
```

Repare em três detalhes:

1. A iteração mostrou `Carla` antes de `Ana` e `Davi` no fim, embora `Davi` seja mais grave que ambas. Só `Bruno` na cabeça é garantido.
2. Bruno e Eva têm gravidade 1; Bruno saiu antes porque tem senha menor. Sem o desempate por senha, a ordem entre os dois não seria garantida.
3. `compareTo` usa `Integer.compare(a, b)` e não `a - b`. A subtração funciona com valores pequenos, mas estoura `int` com valores grandes de sinais opostos e inverte o resultado. `Integer.compare` nunca estoura.

### Exercício proposto

**Agenda de tarefas.** Um sistema recebe comandos `ADD nome prioridade` e `NEXT`. Cada `NEXT` deve executar a tarefa de menor número de prioridade; no empate, a que foi adicionada primeiro. A solução natural é `PriorityQueue<Tarefa>` com `Tarefa implements Comparable<Tarefa>`: o sistema só precisa saber qual é a próxima, nunca a lista inteira em ordem. O enunciado completo, com casos de teste e solução, é o **Exercício 4 da Parte 13**; o **Exercício 3** usa `ArrayDeque` como pilha para validar parênteses.

### Síntese da Parte 6

- `Queue`: cabeça + duas famílias de métodos (exceção ou valor especial).
- `Deque`: duas pontas; é fila e pilha. `ArrayDeque` é a implementação padrão e rejeita `null`.
- `PriorityQueue`: heap; cabeça = menor pela comparação; iteração não ordenada; não estável.

---

## Parte 7: Set

### 1. Comparação geral

| Aspecto | `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|---|
| Estrutura interna | Tabela hash (um `HashMap` interno) | Tabela hash + lista duplamente ligada | Árvore rubro-negra (um `TreeMap` interno) |
| Como detecta duplicado | `hashCode` igual **e** `equals` verdadeiro | `hashCode` igual **e** `equals` verdadeiro | `compareTo`/`compare` igual a `0` |
| Ordem de iteração | Não garantida | Ordem de inserção | Ordenação crescente pela comparação |
| `null` | Aceita um | Aceita um | Não, com ordem natural (`NullPointerException`); só com `Comparator` que trate `null` |
| `add`, `remove`, `contains` | O(1) em média | O(1) em média | O(log n) |
| Iteração completa | O(capacidade + n) | O(n) | O(n) |
| Contrato exigido dos elementos | `equals` e `hashCode` coerentes | `equals` e `hashCode` coerentes | `Comparable` ou `Comparator`, idealmente coerente com `equals` |
| Métodos extras | nenhum | `addFirst`, `getLast`, `reversed()` (Java 21) | `first`, `last`, `floor`, `ceiling`, `lower`, `higher`, `headSet`, `tailSet`, `subSet`, `descendingSet` |

**Como o `HashSet` decide.** Para `add(x)`, ele calcula `x.hashCode()`, escolhe o balde e compara `x` com os elementos daquele balde usando `equals`. Se algum for igual, não insere. Por isso as duas peças precisam concordar: se `equals` diz "iguais" mas os `hashCode` diferem, os objetos caem em baldes diferentes e o `equals` nem chega a ser chamado.

**Como o `TreeSet` decide.** `equals` e `hashCode` **não são consultados**. A árvore desce comparando; se em algum nó `compare` devolver `0`, o elemento é considerado já presente e **não é inserido**. Para o `TreeSet`, "comparação igual a zero" é a definição de duplicado.

### 2. Exemplo com `String`

**`ConjuntosTexto.java`**

```java
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;

public class ConjuntosTexto {

    public static void main(String[] args) {
        List<String> inscricoes = List.of("java", "sql", "python", "java", "git", "sql", "c");
        System.out.println("Entrada: " + inscricoes + " (" + inscricoes.size() + " itens)");

        Set<String> hash = new HashSet<>(inscricoes);
        Set<String> linked = new LinkedHashSet<>(inscricoes);
        Set<String> tree = new TreeSet<>(inscricoes);
        System.out.println("HashSet:       " + hash + " (" + hash.size() + ")");
        System.out.println("LinkedHashSet: " + linked + " (" + linked.size() + ")");
        System.out.println("TreeSet:       " + tree + " (" + tree.size() + ")");

        // add devolve false quando o elemento já existe.
        System.out.println("add(\"git\") = " + hash.add("git") + ", add(\"rust\") = " + hash.add("rust"));

        // null: HashSet e LinkedHashSet aceitam um; TreeSet com ordem natural não.
        hash.add(null);
        linked.add(null);
        System.out.println("HashSet com null: contains(null) = " + hash.contains(null));
        try {
            tree.add(null);
        } catch (NullPointerException e) {
            System.out.println("TreeSet.add(null): NullPointerException");
        }

        // Operações de conjunto: união, interseção e diferença.
        Set<String> turmaA = new TreeSet<>(List.of("java", "sql", "git"));
        Set<String> turmaB = new TreeSet<>(List.of("sql", "python", "git"));
        Set<String> uniao = new TreeSet<>(turmaA);
        uniao.addAll(turmaB);
        Set<String> intersecao = new TreeSet<>(turmaA);
        intersecao.retainAll(turmaB);
        Set<String> diferenca = new TreeSet<>(turmaA);
        diferenca.removeAll(turmaB);
        System.out.println("União: " + uniao + " | Interseção: " + intersecao + " | A - B: " + diferenca);
    }
}
```

Saída:

```
Entrada: [java, sql, python, java, git, sql, c] (7 itens)
HashSet:       [python, java, git, c, sql] (5)
LinkedHashSet: [java, sql, python, git, c] (5)
TreeSet:       [c, git, java, python, sql] (5)
add("git") = false, add("rust") = true
HashSet com null: contains(null) = true
TreeSet.add(null): NullPointerException
União: [git, java, python, sql] | Interseção: [git, sql] | A - B: [java]
```

Os três conjuntos eliminaram as mesmas duas repetições (`java` e `sql`) e ficaram com 5 elementos; o que muda é só a ordem de iteração. As operações de conjunto usam métodos de `Collection`: `addAll` é a união, `retainAll` a interseção, `removeAll` a diferença. Elas **alteram** o conjunto sobre o qual são chamadas, por isso cada uma partiu de uma cópia.

### 3. Exemplo com tipo complexo: `Aluno`

`Aluno` define a igualdade lógica pela matrícula, em `equals` e `hashCode`, e a ordem natural também pela matrícula, em `compareTo`. As três regras usam o mesmo atributo e por isso são **coerentes**.

**`Aluno.java`**

```java
import java.util.Objects;

public class Aluno implements Comparable<Aluno> {

    private final String matricula;
    private final String nome;

    public Aluno(String matricula, String nome) {
        this.matricula = matricula;
        this.nome = nome;
    }

    public String getMatricula() {
        return matricula;
    }

    public String getNome() {
        return nome;
    }

    // Igualdade lógica: mesma matrícula.
    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Aluno)) {
            return false;
        }
        Aluno outro = (Aluno) o;
        return matricula.equals(outro.matricula);
    }

    // Mesmo atributo do equals: objetos iguais têm o mesmo hash.
    @Override
    public int hashCode() {
        return Objects.hash(matricula);
    }

    // Ordem natural: por matrícula, coerente com equals.
    @Override
    public int compareTo(Aluno outro) {
        return matricula.compareTo(outro.matricula);
    }

    @Override
    public String toString() {
        return matricula + "-" + nome;
    }
}
```

**`ConjuntosAlunos.java`**

```java
import java.util.Comparator;
import java.util.HashSet;
import java.util.LinkedHashSet;
import java.util.Set;
import java.util.TreeSet;

public class ConjuntosAlunos {

    public static void main(String[] args) {
        Aluno[] chamada = {
            new Aluno("2024003", "Carla"),
            new Aluno("2024001", "Ana"),
            new Aluno("2024002", "Bruno"),
            new Aluno("2024001", "Ana Souza"),   // mesma matrícula de Ana
            new Aluno("2024004", "Ana")          // outra Ana, outra matrícula
        };

        Set<Aluno> hash = new HashSet<>();
        Set<Aluno> linked = new LinkedHashSet<>();
        Set<Aluno> porMatricula = new TreeSet<>();   // usa compareTo
        for (Aluno a : chamada) {
            hash.add(a);
            linked.add(a);
            porMatricula.add(a);
        }
        System.out.println("HashSet:            " + hash.size() + " " + hash);
        System.out.println("LinkedHashSet:      " + linked.size() + " " + linked);
        System.out.println("TreeSet(matrícula): " + porMatricula.size() + " " + porMatricula);

        // Comparator só por nome: alunos com o mesmo nome viram "o mesmo" para o TreeSet.
        Set<Aluno> soPorNome = new TreeSet<>(Comparator.comparing(Aluno::getNome));
        for (Aluno a : chamada) {
            soPorNome.add(a);
        }
        System.out.println("TreeSet(só nome):   " + soPorNome.size() + " " + soPorNome);

        // Correção: desempatar pela matrícula quando o nome for igual.
        Set<Aluno> porNomeEMatricula = new TreeSet<>(
                Comparator.comparing(Aluno::getNome).thenComparing(Aluno::getMatricula));
        for (Aluno a : chamada) {
            porNomeEMatricula.add(a);
        }
        System.out.println("TreeSet(nome+mat.): " + porNomeEMatricula.size() + " " + porNomeEMatricula);
    }
}
```

Saída:

```
HashSet:            4 [2024002-Bruno, 2024001-Ana, 2024004-Ana, 2024003-Carla]
LinkedHashSet:      4 [2024003-Carla, 2024001-Ana, 2024002-Bruno, 2024004-Ana]
TreeSet(matrícula): 4 [2024001-Ana, 2024002-Bruno, 2024003-Carla, 2024004-Ana]
TreeSet(só nome):   4 [2024001-Ana, 2024001-Ana Souza, 2024002-Bruno, 2024003-Carla]
TreeSet(nome+mat.): 5 [2024001-Ana, 2024004-Ana, 2024001-Ana Souza, 2024002-Bruno, 2024003-Carla]
```

Análise:

- `HashSet`, `LinkedHashSet` e `TreeSet(matrícula)` ficaram com 4 alunos: o segundo `2024001` ("Ana Souza") foi rejeitado por ter a mesma matrícula. O nome não participa da igualdade, por isso o objeto mantido é o primeiro, com nome "Ana".
- `TreeSet(só nome)` também ficou com 4, mas **outros** 4: descartou `2024004-Ana` (mesmo nome que `2024001-Ana`, comparação 0) e aceitou `2024001-Ana Souza` (nome diferente). Para esse conjunto, dois alunos diferentes viraram "o mesmo", e dois registros da mesma matrícula conviveram. É a consequência de um `Comparator` **incoerente com `equals`**.
- A correção, `comparing(Aluno::getNome).thenComparing(Aluno::getMatricula)`, ordena por nome e desempata pela matrícula, então só devolve 0 quando nome e matrícula são iguais. Resultado: 5 elementos, ordenados por nome.

`Comparator.comparing(Aluno::getNome)` cria um `Comparator` que extrai o nome de cada aluno e compara os nomes. `Aluno::getNome` é uma **referência a método**, forma abreviada da lambda `a -> a.getNome()`.

### 4. Complexidade aproximada

| Operação | `HashSet` / `LinkedHashSet` | `TreeSet` |
|---|---|---|
| `add` | O(1) médio | O(log n) |
| `remove` | O(1) médio | O(log n) |
| `contains` | O(1) médio | O(log n) |
| `first` / `last` | não se aplica / O(1) em `LinkedHashSet` (Java 21) | O(log n) |
| `floor`, `ceiling`, `headSet` | não se aplica | O(log n) |

O "médio" do hash depende de uma boa distribuição de `hashCode`. Um `hashCode` que devolve sempre a mesma constante é **legal** (não quebra o contrato), mas coloca todos os elementos no mesmo balde e degrada as operações.

### Perguntas de previsão de saída

Em cada trecho, preveja exatamente o que é impresso. Os trechos supõem os `import` de `java.util`.

**Q1.**
```java
Set<String> s = new LinkedHashSet<>();
s.add("b");
s.add("a");
s.add("b");
s.add("c");
System.out.println(s + " " + s.size());
```

**Q2.**
```java
Set<String> s = new TreeSet<>(List.of("banana", "Abacaxi", "cereja", "abacate"));
System.out.println(s);
```

**Q3.**
```java
Set<Integer> s = new TreeSet<>(List.of(5, 1, 9, 3));
System.out.println(s.add(3) + " " + s.add(4) + " " + s);
```

**Q4.**
```java
Set<String> s = new TreeSet<>(String.CASE_INSENSITIVE_ORDER);
s.add("Java");
s.add("JAVA");
s.add("java");
s.add("Git");
System.out.println(s + " " + s.contains("GIT"));
```

**Q5.** `Ponto` tem dois atributos `int x, y`, um construtor e **não** sobrescreve `equals` nem `hashCode`.
```java
Set<Ponto> s = new HashSet<>();
s.add(new Ponto(1, 2));
s.add(new Ponto(1, 2));
System.out.println(s.size() + " " + s.contains(new Ponto(1, 2)));
```

### Gabarito comentado

Os cinco trechos foram executados dentro de um único programa de teste. Saídas reais:

```
Q1: [b, a, c] 3
Q2: [Abacaxi, abacate, banana, cereja]
Q3: false true [1, 3, 4, 5, 9]
Q4: [Git, Java] true
Q5: 2 false
```

1. **`[b, a, c] 3`.** O segundo `add("b")` devolve `false` e não altera nada; em particular, **não move** o `b` para o fim. `LinkedHashSet` guarda a ordem da primeira inserção.
2. **`[Abacaxi, abacate, banana, cereja]`.** A ordem natural de `String` compara códigos Unicode, e todas as maiúsculas (`A` = 65) vêm antes das minúsculas (`a` = 97). Por isso `Abacaxi` vem antes de `abacate`, mesmo que alfabeticamente "abacate" seja menor. Para ordem alfabética real em português, usa-se `java.text.Collator`.
3. **`false true [1, 3, 4, 5, 9]`.** `add(3)` encontra um elemento com comparação 0 e devolve `false`; `add(4)` insere e devolve `true`. A expressão é avaliada da esquerda para a direita, então o `s` impresso já contém o 4.
4. **`[Git, Java] true`.** Com `CASE_INSENSITIVE_ORDER`, `"JAVA"` e `"java"` comparam 0 com `"Java"` e são rejeitados; fica a **primeira** grafia inserida. `contains("GIT")` também usa o comparador, por isso é `true`, embora `"GIT".equals("Git")` seja `false`.
5. **`2 false`.** Sem sobrescrever, `equals` e `hashCode` vêm de `Object` e comparam **identidade**. Cada `new` cria um objeto distinto, então o conjunto aceita os dois e não encontra um terceiro objeto novo.

### Síntese da Parte 7

- `HashSet`: rápido, sem ordem. `LinkedHashSet`: rápido, ordem de inserção. `TreeSet`: O(log n), ordenado, com consultas de vizinhança.
- Duplicidade em `Hash*` = `hashCode` + `equals`; em `TreeSet` = comparação igual a 0.
- Um `Comparator` que devolve 0 para objetos diferentes faz o `TreeSet` descartá-los.

---

## Parte 8: Map

### 1. Chaves e valores

Um `Map<K, V>` associa cada **chave** de tipo `K` a um **valor** de tipo `V`. A chave identifica; o valor é o dado associado. Exemplos: matrícula para aluno, palavra para número de ocorrências, sigla do estado para DDD.

### 2. Chaves duplicadas

Não existem. `put(k, v)` com uma chave que já está no mapa **substitui** o valor antigo e devolve o valor anterior (ou `null` se a chave era nova). Valores podem se repetir à vontade.

### 3. `null`

| Implementação | Chave `null` | Valor `null` |
|---|---|---|
| `HashMap` | Uma | Vários |
| `LinkedHashMap` | Uma | Vários |
| `TreeMap` | Não, com ordem natural (`NullPointerException`) | Vários |
| `Map.of` | Não | Não |

Cuidado: `get(k)` devolve `null` tanto quando a chave não existe quanto quando ela existe com valor `null`. Para distinguir, use `containsKey`. `getOrDefault(k, padrão)` resolve o caso comum de "valor ausente".

### 4. Ordem ou ordenação

| Implementação | Ordem de iteração | Estrutura interna |
|---|---|---|
| `HashMap` | Não garantida | Array de baldes; baldes muito cheios viram árvore (Java 8+) |
| `LinkedHashMap` | Inserção (padrão) ou **acesso** (construtor com `accessOrder = true`) | `HashMap` + lista duplamente ligada |
| `TreeMap` | Ordenação das chaves | Árvore rubro-negra |

### 5. `keySet`, `values` e `entrySet`

São **visões** do mapa, não cópias: alterações no mapa aparecem nelas, e remover pela visão remove do mapa.

- `keySet()`: `Set<K>` com as chaves.
- `values()`: `Collection<V>` com os valores (pode ter repetidos, por isso não é `Set`).
- `entrySet()`: `Set<Map.Entry<K, V>>` com os pares. É a forma certa de percorrer chave **e** valor: `for (Map.Entry<K, V> e : mapa.entrySet())`. Percorrer `keySet()` e chamar `get(k)` a cada passo faz uma busca extra por chave.

### 6. Complexidade aproximada

| Operação | `HashMap` / `LinkedHashMap` | `TreeMap` |
|---|---|---|
| `put`, `get`, `remove`, `containsKey` | O(1) médio | O(log n) |
| `containsValue` | O(n) | O(n) |
| `firstKey`, `floorKey`, `ceilingKey`, `headMap` | não se aplica | O(log n) |

Desde o Java 8, quando muitas chaves colidem no mesmo balde de um `HashMap`, o balde vira uma árvore e o pior caso passa de O(n) para O(log n), se as chaves forem `Comparable`.

### 7. Quando usar cada uma

- **`HashMap`**: padrão para índice por chave, contagem, cache, quando a ordem de impressão não importa.
- **`LinkedHashMap`**: quando a saída deve respeitar a ordem de chegada (relatórios "na ordem do arquivo", JSON com campos em ordem), ou para cache LRU com ordem de acesso.
- **`TreeMap`**: quando a saída deve sair ordenada pela chave, ou quando há consultas por faixa: "vendas entre os dias 10 e 20", "a faixa de desconto imediatamente abaixo deste valor".

### 8. Exemplo com `Map<String, Integer>`

**`MapasBasicos.java`**

```java
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.TreeMap;

public class MapasBasicos {

    // Conta quantas vezes cada palavra aparece.
    static void contar(Map<String, Integer> contagem, String[] palavras) {
        for (String p : palavras) {
            Integer atual = contagem.get(p);          // null se a chave não existe
            if (atual == null) {
                contagem.put(p, 1);
            } else {
                contagem.put(p, atual + 1);
            }
        }
    }

    public static void main(String[] args) {
        String[] texto = "ser ou nao ser eis a questao ser".split(" ");

        Map<String, Integer> hash = new HashMap<>();
        Map<String, Integer> linked = new LinkedHashMap<>();
        Map<String, Integer> tree = new TreeMap<>();
        contar(hash, texto);
        contar(linked, texto);
        contar(tree, texto);
        System.out.println("HashMap:       " + hash);
        System.out.println("LinkedHashMap: " + linked);
        System.out.println("TreeMap:       " + tree);

        // put em chave existente substitui o valor e devolve o antigo.
        Integer antigo = tree.put("ser", 100);
        System.out.println("put(\"ser\", 100) devolveu " + antigo + " -> ser=" + tree.get("ser"));

        // getOrDefault e containsKey.
        System.out.println("get(\"java\") = " + tree.get("java")
                + ", getOrDefault(\"java\", 0) = " + tree.getOrDefault("java", 0)
                + ", containsKey(\"eis\") = " + tree.containsKey("eis"));

        // Três visões do mesmo mapa.
        System.out.println("keySet: " + linked.keySet());
        System.out.println("values: " + linked.values());
        System.out.print("entrySet:");
        for (Map.Entry<String, Integer> e : linked.entrySet()) {
            System.out.print(" " + e.getKey() + "->" + e.getValue());
        }
        System.out.println();

        // null: HashMap aceita uma chave null; TreeMap com ordem natural não.
        hash.put(null, 0);
        System.out.println("HashMap get(null) = " + hash.get(null));
        try {
            tree.put(null, 0);
        } catch (NullPointerException e) {
            System.out.println("TreeMap.put(null, ...): NullPointerException");
        }

        // LinkedHashMap em ordem de ACESSO: get move a chave para o fim.
        Map<String, Integer> recentes = new LinkedHashMap<>(16, 0.75f, true);
        recentes.put("a", 1);
        recentes.put("b", 2);
        recentes.put("c", 3);
        recentes.get("a");
        System.out.println("LinkedHashMap (acesso) depois de get(\"a\"): " + recentes);

        // TreeMap: a comparação define o que é "a mesma chave".
        Map<String, Integer> semCaixa = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        semCaixa.put("Brasil", 1);
        semCaixa.put("BRASIL", 2);
        System.out.println("TreeMap sem caixa: " + semCaixa + " size=" + semCaixa.size());
    }
}
```

Saída:

```
HashMap:       {ser=3, a=1, ou=1, questao=1, nao=1, eis=1}
LinkedHashMap: {ser=3, ou=1, nao=1, eis=1, a=1, questao=1}
TreeMap:       {a=1, eis=1, nao=1, ou=1, questao=1, ser=3}
put("ser", 100) devolveu 3 -> ser=100
get("java") = null, getOrDefault("java", 0) = 0, containsKey("eis") = true
keySet: [ser, ou, nao, eis, a, questao]
values: [3, 1, 1, 1, 1, 1]
entrySet: ser->3 ou->1 nao->1 eis->1 a->1 questao->1
HashMap get(null) = 0
TreeMap.put(null, ...): NullPointerException
LinkedHashMap (acesso) depois de get("a"): {b=2, c=3, a=1}
TreeMap sem caixa: {Brasil=2} size=1
```

Pontos a observar:

- As três contagens têm os mesmos pares; muda só a ordem de iteração.
- `put("ser", 100)` devolveu `3`, o valor substituído.
- `new LinkedHashMap<>(16, 0.75f, true)` liga a **ordem de acesso**: `get("a")` levou `a` para o fim. É a base de um cache LRU (*least recently used*): a primeira entrada é sempre a menos usada recentemente.
- `TreeMap` com `CASE_INSENSITIVE_ORDER` tratou `"BRASIL"` como a mesma chave de `"Brasil"`: substituiu o **valor** (2), mas manteve a **chave** original (`Brasil`). **Em `TreeMap`, a comparação das chaves define equivalência e duplicidade**, exatamente como em `TreeSet`.

### 9. Exemplo com `Map<String, Produto>`

Um catálogo indexado por código: a chave é a identidade, o valor é o objeto completo. Este `Produto` é uma variação mais simples do da Parte 5, com estoque em vez de preço.

**`Produto.java`**

```java
public class Produto {

    private final String codigo;
    private final String nome;
    private int estoque;

    public Produto(String codigo, String nome, int estoque) {
        this.codigo = codigo;
        this.nome = nome;
        this.estoque = estoque;
    }

    public String getCodigo() {
        return codigo;
    }

    public String getNome() {
        return nome;
    }

    public int getEstoque() {
        return estoque;
    }

    public void baixar(int quantidade) {
        estoque -= quantidade;
    }

    @Override
    public String toString() {
        return nome + " (" + estoque + " un.)";
    }
}
```

**`CatalogoDemo.java`**

```java
import java.util.Map;
import java.util.TreeMap;

public class CatalogoDemo {

    public static void main(String[] args) {
        // Índice por código: a chave é a identidade, o valor é o objeto completo.
        Map<String, Produto> catalogo = new TreeMap<>();
        Produto[] cadastro = {
            new Produto("C30", "Cabo HDMI", 12),
            new Produto("A10", "Mouse", 40),
            new Produto("B20", "Teclado", 25),
            new Produto("A10", "Mouse sem fio", 8)   // mesmo código
        };
        for (Produto p : cadastro) {
            Produto anterior = catalogo.put(p.getCodigo(), p);
            if (anterior != null) {
                System.out.println("Código " + p.getCodigo() + " já existia: " + anterior + " foi substituído");
            }
        }
        System.out.println("Catálogo: " + catalogo);

        // Busca direta pela chave, sem percorrer nada.
        Produto teclado = catalogo.get("B20");
        teclado.baixar(5);                      // altera o objeto guardado no mapa
        System.out.println("Depois da venda: " + catalogo.get("B20"));
        System.out.println("Código Z99: " + catalogo.get("Z99"));

        // Percorrer com entrySet e somar o estoque.
        int total = 0;
        for (Map.Entry<String, Produto> e : catalogo.entrySet()) {
            System.out.println("  " + e.getKey() + " -> " + e.getValue());
            total += e.getValue().getEstoque();
        }
        System.out.println("Estoque total: " + total);

        // Remover por chave devolve o valor removido.
        System.out.println("remove(\"C30\") = " + catalogo.remove("C30") + " | restam " + catalogo.keySet());
    }
}
```

Saída:

```
Código A10 já existia: Mouse (40 un.) foi substituído
Catálogo: {A10=Mouse sem fio (8 un.), B20=Teclado (25 un.), C30=Cabo HDMI (12 un.)}
Depois da venda: Teclado (20 un.)
Código Z99: null
  A10 -> Mouse sem fio (8 un.)
  B20 -> Teclado (20 un.)
  C30 -> Cabo HDMI (12 un.)
Estoque total: 40
remove("C30") = Cabo HDMI (12 un.) | restam [A10, B20]
```

Observações:

- O segundo `A10` substituiu o primeiro. Em um cadastro real, isso costuma ser erro: verifique `containsKey` antes, ou use `putIfAbsent`, que só insere se a chave for nova.
- `catalogo.get("B20").baixar(5)` alterou o objeto **dentro** do mapa, porque o mapa guarda referências. Alterar o **valor** é seguro; alterar a **chave** depois de inserida não é (Parte 9).
- Com `TreeMap`, a listagem saiu ordenada por código sem nenhuma chamada de ordenação.

### Exercício proposto

**Apuração de votos.** Leia `N` votos (nomes de candidatos) e informe quantos candidatos distintos houve e quem venceu, com quantos votos; em caso de empate, vence o nome que vem primeiro em ordem alfabética. É um ranking por contagem: `HashMap<String, Integer>` de candidato para votos, com desempate explícito para não depender da ordem do `HashMap`. O enunciado completo é o **Exercício 8 da Parte 13**. Os **Exercícios 9 e 10** trabalham `LinkedHashMap` (frequência na ordem de aparição) e `TreeMap` (totais de vendas por data, impressos em ordem cronológica).

### Síntese da Parte 8

- Chave única, valor repetível; `put` em chave existente substitui e devolve o antigo.
- `HashMap` rápido sem ordem; `LinkedHashMap` ordem de inserção ou acesso; `TreeMap` ordenado pela chave, com consultas por faixa.
- Percorra pares com `entrySet()`. Em `TreeMap`, o comparador define o que é a mesma chave.

---
## Parte 9: Contratos Importantes

### 1. `equals`

`public boolean equals(Object o)` define a **igualdade lógica**: dois objetos distintos na memória que representam a mesma coisa. A versão herdada de `Object` compara identidade (`this == o`). O contrato, definido na documentação de `Object`, exige que `equals` seja:

| Propriedade | Significado |
|---|---|
| Reflexivo | `x.equals(x)` é `true` |
| Simétrico | `x.equals(y)` se e somente se `y.equals(x)` |
| Transitivo | se `x.equals(y)` e `y.equals(z)`, então `x.equals(z)` |
| Consistente | chamadas repetidas dão o mesmo resultado, se nada mudou |
| Não nulo | `x.equals(null)` é `false` |

Padrão de implementação: testar identidade, testar o tipo com `instanceof` (que já devolve `false` para `null`), fazer o cast e comparar os atributos que definem a identidade lógica. Os exemplos `Produto` (Parte 5) e `Aluno` (Parte 7) seguem esse padrão.

### 2. `hashCode`

`public int hashCode()` devolve um número usado para escolher o balde em `HashSet`, `HashMap` e variantes. A regra que **não pode** ser quebrada:

> Se `a.equals(b)` é `true`, então `a.hashCode() == b.hashCode()`.

A recíproca não é exigida: objetos diferentes podem ter o mesmo hash (colisão), o que só custa desempenho. Por isso, **quem sobrescreve `equals` sobrescreve `hashCode`**, usando os mesmos atributos. `Objects.hash(a, b, c)` combina vários atributos de forma prática.

### 3. `Comparable`

`Comparable<T>` define a **ordem natural** de uma classe, dentro da própria classe, com um único método: `int compareTo(T outro)`. O sinal do resultado é o que importa: negativo se `this` vem antes, zero se equivalentes, positivo se `this` vem depois. `String`, `Integer`, `Double`, `LocalDate` e enums já implementam. É usado por `TreeSet`, `TreeMap`, `PriorityQueue`, `Collections.sort(lista)`, `Collections.min/max` e `binarySearch` quando nenhum `Comparator` é fornecido.

### 4. `Comparator`

`Comparator<T>` define uma ordem **fora** da classe, com `int compare(T a, T b)`. Serve quando a classe não tem ordem natural, quando não podemos alterá-la, ou quando precisamos de várias ordens (por nome, por preço, por data). Pode ser uma classe com nome, uma lambda ou ser construído com os métodos de fábrica `Comparator.comparing`, `thenComparing`, `reversed`, `Collections.reverseOrder()` e `Comparator.nullsFirst`.

**Coerência com `equals`.** A documentação de `Comparable` recomenda (sem obrigar) que `compareTo` seja **consistente com `equals`**: `a.compareTo(b) == 0` exatamente quando `a.equals(b)`. Quando não é, `TreeSet` e `TreeMap` se comportam de forma diferente de `HashSet` e `HashMap` para os mesmos objetos, como visto na Parte 7.

### 5. Demonstração dos contratos

**`Contratos.java`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;

public class Contratos {

    // 1) Sem equals/hashCode: herda de Object, que compara identidade (endereço).
    static class PontoSemContrato {
        final int x, y;
        PontoSemContrato(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }

    // 2) Com equals mas SEM hashCode: viola o contrato.
    static class PontoSoEquals {
        final int x, y;
        PontoSoEquals(int x, int y) {
            this.x = x;
            this.y = y;
        }
        @Override
        public boolean equals(Object o) {
            if (!(o instanceof PontoSoEquals)) {
                return false;
            }
            PontoSoEquals p = (PontoSoEquals) o;
            return x == p.x && y == p.y;
        }
    }

    // 3) Contrato completo: equals e hashCode sobre os mesmos atributos.
    static class Ponto {
        int x, y; // propositalmente mutáveis, para mostrar o perigo
        Ponto(int x, int y) {
            this.x = x;
            this.y = y;
        }
        @Override
        public boolean equals(Object o) {
            if (this == o) {
                return true;
            }
            if (!(o instanceof Ponto)) {
                return false;
            }
            Ponto p = (Ponto) o;
            return x == p.x && y == p.y;
        }
        @Override
        public int hashCode() {
            return Objects.hash(x, y);
        }
        @Override
        public String toString() {
            return "(" + x + "," + y + ")";
        }
    }

    // Comparable: a ordem natural fica DENTRO da classe.
    static class Disciplina implements Comparable<Disciplina> {
        final String codigo;
        final int cargaHoraria;
        Disciplina(String codigo, int cargaHoraria) {
            this.codigo = codigo;
            this.cargaHoraria = cargaHoraria;
        }
        int getCargaHoraria() {
            return cargaHoraria;
        }
        @Override
        public int compareTo(Disciplina outra) {
            return codigo.compareTo(outra.codigo);
        }
        @Override
        public String toString() {
            return codigo + "/" + cargaHoraria + "h";
        }
    }

    // Comparator: uma ordem alternativa, FORA da classe.
    static class PorCargaDecrescente implements Comparator<Disciplina> {
        @Override
        public int compare(Disciplina a, Disciplina b) {
            return Integer.compare(b.cargaHoraria, a.cargaHoraria);
        }
    }

    public static void main(String[] args) {
        Set<PontoSemContrato> s1 = new HashSet<>();
        s1.add(new PontoSemContrato(1, 2));
        s1.add(new PontoSemContrato(1, 2));
        System.out.println("1) sem equals/hashCode: size=" + s1.size());

        PontoSoEquals a = new PontoSoEquals(1, 2);
        PontoSoEquals b = new PontoSoEquals(1, 2);
        Set<PontoSoEquals> s2 = new HashSet<>();
        s2.add(a);
        s2.add(b);
        System.out.println("2) só equals: a.equals(b)=" + a.equals(b) + " mas size=" + s2.size());

        Set<Ponto> s3 = new HashSet<>();
        s3.add(new Ponto(1, 2));
        s3.add(new Ponto(1, 2));
        System.out.println("3) contrato completo: size=" + s3.size()
                + " contains((1,2))=" + s3.contains(new Ponto(1, 2)));

        // Alterar atributo usado no hashCode depois de inserir.
        Ponto p = new Ponto(5, 5);
        Set<Ponto> s4 = new HashSet<>();
        s4.add(p);
        p.x = 9;                                 // o hash mudou; o balde não
        System.out.println("4) mutado: s4=" + s4 + " contains(p)=" + s4.contains(p)
                + " contains((5,5))=" + s4.contains(new Ponto(5, 5)));
        Map<Ponto, String> m = new HashMap<>();
        Ponto chave = new Ponto(0, 0);
        m.put(chave, "origem");
        chave.y = 1;
        System.out.println("   HashMap com chave mutada: get(chave)=" + m.get(chave) + " size=" + m.size());

        // Comparable x Comparator
        List<Disciplina> grade = new ArrayList<>();
        grade.add(new Disciplina("POO", 80));
        grade.add(new Disciplina("BD", 60));
        grade.add(new Disciplina("ALG", 80));
        grade.add(new Disciplina("ES", 40));
        Collections.sort(grade);                               // ordem natural
        System.out.println("5) Comparable (código):   " + grade);
        grade.sort(new PorCargaDecrescente());                 // ordem alternativa
        System.out.println("   Comparator (carga desc): " + grade);
        grade.sort(Comparator.comparing(Disciplina::getCargaHoraria));  // forma com referência a método
        System.out.println("   Comparator.comparing:    " + grade);

        // TreeSet com Comparator incoerente com equals: perde elementos.
        Set<Disciplina> porCarga = new TreeSet<>(new PorCargaDecrescente());
        porCarga.addAll(grade);
        System.out.println("6) TreeSet por carga: " + porCarga + " size=" + porCarga.size());
    }
}
```

Saída:

```
1) sem equals/hashCode: size=2
2) só equals: a.equals(b)=true mas size=2
3) contrato completo: size=1 contains((1,2))=true
4) mutado: s4=[(9,5)] contains(p)=false contains((5,5))=false
   HashMap com chave mutada: get(chave)=null size=1
5) Comparable (código):   [ALG/80h, BD/60h, ES/40h, POO/80h]
   Comparator (carga desc): [ALG/80h, POO/80h, BD/60h, ES/40h]
   Comparator.comparing:    [ES/40h, BD/60h, ALG/80h, POO/80h]
6) TreeSet por carga: [ALG/80h, BD/60h, ES/40h] size=3
```

Linha por linha da saída:

1. **Sem `equals`/`hashCode`**: dois pontos (1,2) viram dois elementos. A identidade de `Object` vê dois objetos diferentes.
2. **Só `equals`**: `a.equals(b)` é `true`, mas o `HashSet` tem 2 elementos. Os `hashCode` herdados de `Object` são diferentes, os objetos caem em baldes diferentes e `equals` nunca é chamado entre eles. É a violação mais comum do contrato.
3. **Contrato completo**: um único elemento; `contains` encontra um objeto novo com as mesmas coordenadas.
4. **Atributo do hash alterado depois da inserção**: o ponto foi guardado no balde de `hash(5,5)`. Depois de `p.x = 9`, `contains(p)` procura no balde de `hash(9,5)` e não acha; `contains((5,5))` procura no balde certo, encontra o objeto, mas `equals` compara `(5,5)` com `(9,5)` e falha. O elemento está no conjunto e ficou **inalcançável**. O mesmo aconteceu com a chave do `HashMap`: `get(chave)` devolve `null` com `size=1`.
5. **`Comparable` x `Comparator`**: `Collections.sort(grade)` usou a ordem natural (código). `PorCargaDecrescente` é uma ordem alternativa definida fora da classe. `Comparator.comparing(Disciplina::getCargaHoraria)` gera a ordem crescente por carga em uma linha. Nas duas ordens por carga, `ALG` e `POO` (80h) mantiveram a posição relativa que tinham antes: `List.sort` é **estável** (o empate preserva a ordem anterior), diferentemente de `PriorityQueue`.
6. **`TreeSet` com `Comparator` por carga**: `ALG` e `POO` comparam 0 e o `TreeSet` guardou só o primeiro. Quatro disciplinas, três elementos.

### 6. Como os contratos afetam cada estrutura

| Estrutura | Contrato usado | O que quebra se o contrato estiver errado |
|---|---|---|
| `HashSet` | `hashCode` + `equals` dos elementos | Duplicados aceitos; `contains`/`remove` falham |
| `LinkedHashSet` | `hashCode` + `equals` dos elementos | Igual ao `HashSet` |
| `HashMap` | `hashCode` + `equals` das **chaves** | Chaves "iguais" viram entradas diferentes; `get` devolve `null` |
| `LinkedHashMap` | `hashCode` + `equals` das chaves | Igual ao `HashMap` |
| `TreeSet` | `compareTo` ou `Comparator` | Elementos diferentes descartados (comparação 0); `ClassCastException` sem `Comparable` |
| `TreeMap` | `compareTo` ou `Comparator` das chaves | Chaves diferentes fundidas; valor sobrescrito |
| `PriorityQueue` | `compareTo` ou `Comparator` | Cabeça errada; `ClassCastException` sem `Comparable` |
| `ArrayList`/`LinkedList` | `equals` (em `contains`, `indexOf`, `remove(Object)`) | Busca e remoção por objeto não encontram |

### Alertas

- **Não altere atributos usados em `equals`/`hashCode` depois de inserir o objeto em um `HashSet` ou de usá-lo como chave em um `HashMap`.** O objeto fica no balde antigo, como a linha 4 da saída mostrou. Prefira atributos `final` para a identidade; se precisar mudar, remova, altere e reinsira.
- **Não altere atributos usados na comparação depois de inserir em `TreeSet` ou como chave em `TreeMap`.** A árvore não se reorganiza sozinha; o elemento fica em uma posição que viola a ordenação, e buscas posteriores descem pelo caminho errado.
- **Mantenha a comparação coerente com a igualdade lógica.** Se dois objetos podem ser diferentes e ter o mesmo valor no critério principal, desempate por um atributo que os distinga (`thenComparing(...)`), de preferência o mesmo usado em `equals`.
- **Use `Integer.compare`, `Double.compare` e `compareTo`; não subtraia.** `a - b` estoura com valores grandes e, com `double`, perde frações (`(int) (0.3 - 0.1)` é 0).

### Mini questionário

1. Se `a.equals(b)` é `true`, o que obrigatoriamente vale para `a.hashCode()` e `b.hashCode()`? E se `a.hashCode() == b.hashCode()`, o que se pode concluir sobre `a.equals(b)`?
2. Uma classe sobrescreve `equals` mas não `hashCode`. Dois objetos iguais segundo `equals` são adicionados a um `HashSet`. Qual é o `size()` mais provável, e por quê?
3. Qual é a diferença entre `Comparable` e `Comparator`, e quando cada um é a escolha adequada?
4. Um `TreeSet<Livro>` usa um `Comparator` que compara só o ano de publicação. São adicionados três livros diferentes, dois deles de 2020. Qual é o `size()`?
5. Um `Ponto` mutável, com `equals`/`hashCode` corretos sobre `x` e `y`, é usado como chave em um `HashMap`. Depois do `put`, o programa altera `x`. Por que `get` com o mesmo objeto devolve `null`?

### Gabarito comentado

1. Os `hashCode` **têm** de ser iguais. A recíproca não vale: hash igual não prova igualdade, porque colisões são permitidas. Só se conclui que `equals` **precisa** ser consultado.
2. **2**, na prática. Os `hashCode` herdados de `Object` são, quase sempre, diferentes para objetos distintos; os objetos caem em baldes diferentes e `equals` não é chamado. A saída "2) só equals" acima mostrou exatamente isso.
3. `Comparable` é implementado **pela própria classe** e define uma única ordem natural (`compareTo`). `Comparator` é um objeto **separado** (`compare`) e permite várias ordens, inclusive para classes que não podemos alterar. Use `Comparable` para a ordem "óbvia" do domínio (matrícula, código, data); use `Comparator` para ordens de relatório ou situacionais.
4. **2**. Os dois livros de 2020 comparam 0, e o `TreeSet` mantém só o primeiro inserido. A Parte 12 mostra esse caso executado.
5. O `HashMap` guardou a entrada no balde calculado com o hash antigo. O `get` recalcula o hash com o `x` novo, procura em outro balde e não encontra. A entrada continua no mapa (`size` não muda), mas ficou inalcançável.

### Síntese da Parte 9

- `equals` define igualdade lógica; `hashCode` deve concordar com ele. Sobrescreva os dois juntos, sobre os mesmos atributos.
- `Comparable` = ordem natural, dentro da classe; `Comparator` = ordens alternativas, fora dela.
- Estruturas hash usam `hashCode`+`equals`; estruturas em árvore e `PriorityQueue` usam a comparação.
- Atributos que participam do hash ou da comparação não devem mudar enquanto o objeto está na coleção.

---

## Parte 10: Classe `Collections`

`java.util.Collections` (no plural) é uma classe utilitária: construtor privado e só métodos `static`. Não confundir com `Collection`, a interface. Ela reúne três grupos: **algoritmos** que operam sobre coleções, **wrappers** que envolvem uma coleção existente, e **fábricas** de coleções especiais.

### Algoritmos

| Método | O que faz | Observação |
|---|---|---|
| `sort(lista)` / `sort(lista, comparator)` | Ordena a lista no lugar | Estável; O(n log n). Equivale a `lista.sort(...)` |
| `binarySearch(lista, chave)` | Busca binária, O(log n) | **Exige lista ordenada pela mesma regra**; senão, o resultado é indefinido. Não encontrado: `-(ponto de inserção) - 1` |
| `reverse(lista)` | Inverte a ordem atual | Não ordena nada; só inverte |
| `shuffle(lista)` / `shuffle(lista, random)` | Embaralha | Com `Random` de semente fixa, o resultado é reproduzível |
| `min(colecao)` / `max(colecao)` | Menor/maior pela ordem natural ou por um `Comparator` | Coleção vazia: `NoSuchElementException` |
| `frequency(colecao, x)` | Quantas vezes `x` aparece (usa `equals`) | O(n) |
| `disjoint(c1, c2)` | `true` se não há elemento em comum | |
| `addAll(colecao, e1, e2, ...)` | Adiciona vários elementos de uma vez | Varargs |

### Wrappers

Um **wrapper** é um objeto que **envolve** outra coleção, repassa a ela as chamadas e acrescenta um comportamento. Não há cópia: o wrapper é uma visão da coleção original.

| Wrapper | Comportamento acrescentado |
|---|---|
| `unmodifiableList(lista)` | Métodos de alteração lançam `UnsupportedOperationException`. A lista original continua alterável, e as mudanças aparecem na visão |
| `synchronizedList(lista)` | Cada método fica `synchronized`, para uso por várias threads. A iteração ainda precisa de um bloco `synchronized (lista) { ... }` manual |
| `checkedList(lista, Tipo.class)` | Verifica o tipo de cada elemento inserido **em tempo de execução**; útil quando código sem generics pode inserir tipos errados |

### Coleções não modificáveis e `UnsupportedOperationException`

As interfaces do framework declaram operações **opcionais**: a documentação de `add`, `remove`, `set` e `clear` diz que uma implementação pode lançar `UnsupportedOperationException`. Isso permite que `List` represente também listas de tamanho fixo ou somente leitura sem criar uma hierarquia paralela (`ReadOnlyList`, `FixedSizeList`...). O preço é que o erro só aparece em tempo de execução. Lançam essa exceção, entre outras: `unmodifiableList`, `emptyList`, `singletonList`, `nCopies`, `List.of`, e o `add`/`remove` de `Arrays.asList` (que permite `set`, por ter tamanho fixo).

Distinção importante: **não modificável** (visão que bloqueia alterações por ela, mas reflete mudanças na original) não é o mesmo que **imutável** (ninguém consegue alterar). `List.of` e `List.copyOf` são imutáveis; `unmodifiableList` é só uma visão (Parte 11).

### Fábricas de coleções especiais

| Método | Devolve | Alterável? |
|---|---|---|
| `emptyList()` | Lista vazia compartilhada | Não |
| `singletonList(x)` | Lista com exatamente um elemento | Não |
| `nCopies(n, x)` | Lista com `n` referências ao mesmo `x`, sem alocar `n` posições | Não |

### Exemplo com uma lista de notas

**`NotasCollections.java`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Random;

public class NotasCollections {

    // Simula código antigo, sem generics, que o compilador não consegue checar.
    @SuppressWarnings({"unchecked", "rawtypes"})
    static void inserirSemGenerics(List lista, Object valor) {
        lista.add(valor);
    }

    public static void main(String[] args) {
        List<Double> notas = new ArrayList<>();
        Collections.addAll(notas, 7.5, 9.0, 4.5, 7.5, 6.0, 10.0, 3.0);
        System.out.println("Notas:          " + notas);

        System.out.println("min / max:      " + Collections.min(notas) + " / " + Collections.max(notas));
        System.out.println("frequency(7.5): " + Collections.frequency(notas, 7.5));

        Collections.sort(notas);
        System.out.println("sort:           " + notas);
        // binarySearch exige lista ORDENADA pela mesma regra.
        System.out.println("binarySearch(9.0) = " + Collections.binarySearch(notas, 9.0));
        System.out.println("binarySearch(8.0) = " + Collections.binarySearch(notas, 8.0)
                + "  (negativo: -(ponto de inserção) - 1)");

        Collections.reverse(notas);
        System.out.println("reverse:        " + notas);
        Collections.sort(notas, Collections.reverseOrder());
        System.out.println("sort desc:      " + notas);

        Collections.shuffle(notas, new Random(42));   // semente fixa: resultado reproduzível
        System.out.println("shuffle(42):    " + notas);

        // disjoint: true quando as duas coleções não têm nenhum elemento em comum.
        System.out.println("disjoint(notas, [9.5, 9.9]) = " + Collections.disjoint(notas, List.of(9.5, 9.9))
                + " | disjoint(notas, [3.0, 8.0]) = " + Collections.disjoint(notas, List.of(3.0, 8.0)));

        // Wrappers
        List<Double> somenteLeitura = Collections.unmodifiableList(notas);
        try {
            somenteLeitura.add(8.0);
        } catch (UnsupportedOperationException e) {
            System.out.println("unmodifiableList.add: UnsupportedOperationException");
        }
        notas.set(0, 0.0);   // mexer na original...
        System.out.println("visão reflete a original: " + somenteLeitura.get(0));

        List<Double> sincronizada = Collections.synchronizedList(new ArrayList<>(notas));
        sincronizada.add(8.0);
        System.out.println("synchronizedList size: " + sincronizada.size());

        List<Double> verificada = Collections.checkedList(new ArrayList<>(), Double.class);
        verificada.add(5.0);
        try {
            inserirSemGenerics(verificada, "dez");
        } catch (ClassCastException e) {
            System.out.println("checkedList barrou String: ClassCastException");
        }

        // Fábricas de coleções especiais
        List<Double> vazia = Collections.emptyList();
        List<Double> unica = Collections.singletonList(10.0);
        List<Double> repetida = Collections.nCopies(3, 0.0);
        System.out.println("emptyList=" + vazia + " singletonList=" + unica + " nCopies=" + repetida);
        try {
            repetida.set(0, 1.0);
        } catch (UnsupportedOperationException e) {
            System.out.println("nCopies.set: UnsupportedOperationException");
        }
        List<Double> modificavel = new ArrayList<>(Collections.nCopies(3, 0.0));
        modificavel.set(0, 1.0);
        System.out.println("cópia modificável: " + modificavel);
    }
}
```

Saída:

```
Notas:          [7.5, 9.0, 4.5, 7.5, 6.0, 10.0, 3.0]
min / max:      3.0 / 10.0
frequency(7.5): 2
sort:           [3.0, 4.5, 6.0, 7.5, 7.5, 9.0, 10.0]
binarySearch(9.0) = 5
binarySearch(8.0) = -6  (negativo: -(ponto de inserção) - 1)
reverse:        [10.0, 9.0, 7.5, 7.5, 6.0, 4.5, 3.0]
sort desc:      [10.0, 9.0, 7.5, 7.5, 6.0, 4.5, 3.0]
shuffle(42):    [7.5, 3.0, 6.0, 10.0, 4.5, 7.5, 9.0]
disjoint(notas, [9.5, 9.9]) = true | disjoint(notas, [3.0, 8.0]) = false
unmodifiableList.add: UnsupportedOperationException
visão reflete a original: 0.0
synchronizedList size: 8
checkedList barrou String: ClassCastException
emptyList=[] singletonList=[10.0] nCopies=[0.0, 0.0, 0.0]
nCopies.set: UnsupportedOperationException
cópia modificável: [1.0, 0.0, 0.0]
```

Destaques:

- `binarySearch(9.0)` devolveu `5`, a posição de 9.0 na lista ordenada. `binarySearch(8.0)` devolveu `-6`: 8.0 entraria na posição 5, e `-(5) - 1 = -6`. O valor negativo sinaliza "ausente" e ainda informa onde inserir para manter a ordem.
- `reverse` e `sort(..., reverseOrder())` deram o mesmo resultado **porque** a lista já estava ordenada. Em uma lista desordenada, `reverse` só inverteria a sequência.
- `notas.set(0, 0.0)` apareceu em `somenteLeitura.get(0)`: a visão não modificável reflete a lista original.
- `checkedList` barrou a `String` em tempo de execução. Sem ele, o `"dez"` entraria numa `List<Double>` e a exceção só apareceria muito depois, ao ler o elemento.
- `nCopies` devolve lista imutável; para editar, copie para um `ArrayList`.

### Exercício proposto

**Estatísticas de notas.** Dada uma linha de notas inteiras e uma nota a procurar, imprima as notas ordenadas, a menor, a maior, a moda (nota mais frequente; no empate, a menor), se a nota procurada existe e as notas em ordem decrescente. A solução usa seis métodos de `Collections`: `sort`, `min`, `max`, `frequency`, `binarySearch` e `reverse`. O enunciado completo é o **Exercício 11 da Parte 13**.

### Síntese da Parte 10

- `Collections` = algoritmos + wrappers + fábricas, todos `static`.
- `binarySearch` só funciona em lista ordenada pela mesma regra.
- Wrappers são visões. `unmodifiable*` bloqueia escrita pela visão; `synchronized*` serializa acessos; `checked*` verifica tipos em tempo de execução.
- Operações opcionais explicam o `UnsupportedOperationException`.

---

## Parte 11: Fábricas Modernas

Desde o Java 9 (JEP 269), as interfaces têm métodos `static` de fábrica para criar coleções pequenas: `List.of(...)`, `Set.of(...)` e `Map.of(k1, v1, k2, v2, ...)` (até 10 pares; acima disso, `Map.ofEntries(Map.entry(k, v), ...)`). O Java 10 acrescentou `List.copyOf`, `Set.copyOf` e `Map.copyOf`.

**`FabricasModernas.java`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class FabricasModernas {

    public static void main(String[] args) {
        List<String> dias = List.of("seg", "ter", "qua");
        Set<Integer> primos = Set.of(2, 3, 5, 7);
        Map<String, Integer> ddd = Map.of("DF", 61, "GO", 62, "SP", 11);
        System.out.println("List.of: " + dias + " | Set.of contains(5): " + primos.contains(5)
                + " | Map.of get(\"DF\"): " + ddd.get("DF"));

        // 1) Imutáveis: add, remove, clear e set lançam exceção.
        try {
            dias.add("qui");
        } catch (UnsupportedOperationException e) {
            System.out.println("List.of.add: UnsupportedOperationException");
        }
        try {
            ddd.clear();
        } catch (UnsupportedOperationException e) {
            System.out.println("Map.of.clear: UnsupportedOperationException");
        }

        // 2) Não aceitam null, nem para consultar em List.of/Set.of com contains(null).
        try {
            List.of("a", null);
        } catch (NullPointerException e) {
            System.out.println("List.of com null: NullPointerException");
        }
        try {
            dias.contains(null);
        } catch (NullPointerException e) {
            System.out.println("List.of.contains(null): NullPointerException");
        }

        // 3) Set.of e Map.of rejeitam duplicados na criação.
        try {
            Set.of("x", "y", "x");
        } catch (IllegalArgumentException e) {
            System.out.println("Set.of duplicado: " + e.getMessage());
        }
        try {
            Map.of("DF", 61, "DF", 62);
        } catch (IllegalArgumentException e) {
            System.out.println("Map.of chave duplicada: " + e.getMessage());
        }

        // 4) Para modificar: copiar para uma implementação modificável.
        List<String> semana = new ArrayList<>(dias);
        semana.add("qui");
        Map<String, Integer> dddEditavel = new HashMap<>(ddd);
        dddEditavel.put("RJ", 21);
        System.out.println("Cópias modificáveis: " + semana + " | " + dddEditavel.size() + " DDDs");

        // 5) List.copyOf: cópia imutável e independente; unmodifiableList: visão.
        List<String> base = new ArrayList<>(List.of("A", "B"));
        List<String> copia = List.copyOf(base);
        List<String> visao = Collections.unmodifiableList(base);
        base.add("C");
        System.out.println("base=" + base + " copyOf=" + copia + " unmodifiableList=" + visao);
    }
}
```

Saída:

```
List.of: [seg, ter, qua] | Set.of contains(5): true | Map.of get("DF"): 61
List.of.add: UnsupportedOperationException
Map.of.clear: UnsupportedOperationException
List.of com null: NullPointerException
List.of.contains(null): NullPointerException
Set.of duplicado: duplicate element: x
Map.of chave duplicada: duplicate key: DF
Cópias modificáveis: [seg, ter, qua, qui] | 4 DDDs
base=[A, B, C] copyOf=[A, B] unmodifiableList=[A, B, C]
```

Os cinco pontos que a saída comprova:

1. **Criam coleções pequenas e imutáveis.** `add` e `clear` lançaram `UnsupportedOperationException`. A imutabilidade é estrutural (não dá para incluir, remover ou trocar elementos). Se os elementos forem objetos mutáveis, eles próprios continuam alteráveis.
2. **Não aceitam `null`.** Nem como elemento, nem como chave, nem como valor; `List.of("a", null)` lançou `NullPointerException`. E mais: `contains(null)` também lança, ao contrário do `ArrayList`, que devolve `false`.
3. **Não permitem `add`, `remove` ou `clear`.** Nem `set`, nem `put`, nem `sort`.
4. **`Set.of` e `Map.of` rejeitam duplicados na criação** com `IllegalArgumentException` (`duplicate element: x`, `duplicate key: DF`). A intenção é acusar erro de digitação no código, em vez de descartar em silêncio como `new HashSet<>(...)` faria.
5. **Para modificar, copie para uma implementação modificável:** `new ArrayList<>(List.of(...))`, `new HashMap<>(Map.of(...))`.

Dois cuidados adicionais:

- **A ordem de iteração de `Set.of` e `Map.of` não é especificada e muda entre execuções da JVM**, de propósito: a implementação aplica um valor aleatório gerado na inicialização para que nenhum código passe a depender dela. Por isso o exemplo não imprime um `Set.of` inteiro. `List.of` preserva a ordem dos argumentos.
- **`List.copyOf` copia; `unmodifiableList` envolve.** Na última linha, depois de `base.add("C")`, a cópia continuou `[A, B]` e a visão passou a `[A, B, C]`.

### Comparação com os métodos de `Collections`

| Forma | Imutável ou visão? | `null` | Uso típico |
|---|---|---|---|
| `List.of(a, b, c)` | Imutável | Não | Constantes e listas pequenas literais |
| `List.copyOf(colecao)` | Imutável (cópia) | Não | Devolver uma cópia defensiva de um atributo |
| `Collections.emptyList()` | Imutável | (vazia) | Retornar "nenhum resultado" sem `null` |
| `Collections.singletonList(x)` | Imutável | Aceita | Um único elemento, quando a API exige lista |
| `Collections.nCopies(n, x)` | Imutável | Aceita | Inicializar `new ArrayList<>(nCopies(n, 0))` |
| `Collections.unmodifiableList(l)` | Visão somente leitura | Aceita (se `l` aceitar) | Expor um atributo interno sem permitir alteração externa, refletindo mudanças |

### Síntese da Parte 11

- `List.of`, `Set.of`, `Map.of`: concisos, imutáveis, sem `null`, sem duplicados em `Set`/`Map`.
- `Set.of`/`Map.of` têm ordem de iteração imprevisível entre execuções.
- Para editar, copie para `ArrayList`, `HashSet` ou `HashMap`. Para expor sem permitir edição, `copyOf` (cópia) ou `unmodifiable*` (visão).

---

## Parte 12: Casos de Borda e Erros Comuns

Os oito casos abaixo foram executados juntos no programa `ErrosComuns.java`, apresentado completo no fim desta parte, com a saída real. Cada item mostra o trecho problemático, a explicação e a versão corrigida.

### 1. Remover elementos durante o `for` aprimorado

**Problemático:**

```java
List<Integer> numeros = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
for (Integer n : numeros) {
    if (n % 2 == 0) {
        numeros.remove(n);
    }
}
```

**Explicação.** O `for` aprimorado usa um `Iterator`. `numeros.remove(n)` altera a lista sem passar pelo iterador, que percebe a alteração (contador `modCount`) no próximo `next()` e lança `ConcurrentModificationException`. Na execução, o 2 chegou a ser removido antes da exceção, deixando a lista em `[1, 3, 4, 5, 6]`: um estado intermediário, nem original nem correto. Há uma armadilha extra: se o elemento removido for o **penúltimo**, `hasNext()` devolve `false`, o laço termina sem exceção e o último elemento nunca é examinado. O erro pode passar despercebido.

**Corrigido:** usar o próprio iterador (item 2) ou `removeIf`.

### 2. Usar `Iterator.remove`

```java
Iterator<Integer> it = numeros.iterator();
while (it.hasNext()) {
    if (it.next() % 2 == 0) {
        it.remove();
    }
}
// ou, desde o Java 8:
numeros.removeIf(n -> n % 2 == 0);
```

**Explicação.** `it.remove()` remove o último elemento devolvido por `next()` e atualiza o estado do iterador. Regras: só pode ser chamado uma vez por `next()`, e nunca antes do primeiro `next()` (senão, `IllegalStateException`). `removeIf` recebe um predicado e faz o mesmo internamente, em geral de forma mais eficiente em `ArrayList`, porque compacta o array uma única vez.

### 3. Depender da ordem de `HashSet` ou `HashMap`

**Problemático:**

```java
String[] compras = {"cafe", "pao", "leite", "manteiga"};
Map<String, Integer> lista = new HashMap<>();
for (String item : compras) {
    lista.put(item, 1);
}
System.out.println(lista.keySet());   // esperava a ordem dos pedidos
```

**Explicação.** Saiu `[leite, cafe, manteiga, pao]`: nem a ordem dos pedidos, nem a alfabética. A sequência vem dos códigos hash e pode mudar com mais inserções ou outra versão do JDK.

**Corrigido:** `LinkedHashMap` para a ordem de inserção (`[cafe, pao, leite, manteiga]`) ou `TreeMap` para ordem alfabética (`[cafe, leite, manteiga, pao]`), conforme o requisito.

### 4. Achar que `PriorityQueue` itera em ordem de prioridade

**Problemático:**

```java
Queue<Integer> pq = new PriorityQueue<>(List.of(50, 10, 40, 20, 30));
for (int x : pq) {
    System.out.print(" " + x);      // 10 20 40 50 30
}
```

**Explicação.** O iterador percorre o array do heap. Só o primeiro (10) é garantido.

**Corrigido:** consumir com `poll()` (`10 20 30 40 50`) ou, para não esvaziar a fila, copiar para uma lista e ordenar: `List<Integer> copia = new ArrayList<>(pq); Collections.sort(copia);`.

### 5. Usar objetos mutáveis como chave de `HashMap`

**Problemático:**

```java
Map<Chave, String> mapa = new HashMap<>();
Chave k = new Chave("A1");          // hashCode usa o atributo codigo
mapa.put(k, "valor");
k.codigo = "B2";
mapa.get(k);                         // null
mapa.get(new Chave("A1"));           // null
```

**Explicação.** A entrada está no balde de `"A1".hashCode()`. Buscar por `k` calcula o hash de `"B2"` e vai a outro balde. Buscar por uma chave nova `"A1"` vai ao balde certo, mas `equals` compara `"A1"` com `"B2"` e falha. A entrada ficou perdida dentro do mapa (`size=1`).

**Corrigido:** chaves imutáveis. Use como chave um atributo imutável (`String`, `Integer`, um `final`) e deixe os dados mutáveis no **valor**: `Map<String, Cliente>` indexado pelo CPF, com o e-mail alterável no objeto `Cliente`.

### 6. `TreeSet` com `Comparator` que considera objetos diferentes como equivalentes

**Problemático:**

```java
Set<Livro> porAno = new TreeSet<>(Comparator.comparing(Livro::getAno));
// "Java Básico" (2020), "POO na Prática" (2020), "Estruturas de Dados" (2018)
```

**Explicação.** Os dois livros de 2020 comparam 0; o `TreeSet` mantém o primeiro e descarta o segundo, sem erro nem aviso: `size=2` para três livros distintos.

**Corrigido:** desempatar por um atributo que distinga os objetos, de preferência o da identidade:

```java
Set<Livro> porAnoEIsbn = new TreeSet<>(
        Comparator.comparing(Livro::getAno).thenComparing(Livro::getIsbn));
```

### 7. Tentar modificar coleção imutável ou não modificável

**Problemático:**

```java
List<String> fixa = List.of("a", "b");
fixa.add("c");                       // UnsupportedOperationException
```

**Explicação.** `List.of`, `Collections.unmodifiableList`, `emptyList`, `singletonList` e `nCopies` não aceitam alteração estrutural. O compilador não acusa nada porque `add` está na interface `List`.

**Corrigido:** criar uma cópia modificável quando a alteração for necessária: `List<String> editavel = new ArrayList<>(fixa);`.

### 8. Inserir `null` em coleções que não aceitam `null`

**Problemático:**

```java
Deque<String> pilha = new ArrayDeque<>();
Set<String> ordenado = new TreeSet<>();
String semValor = null;
pilha.push(semValor);                // NullPointerException
ordenado.add(semValor);              // NullPointerException
```

**Explicação.** `ArrayDeque` e `PriorityQueue` usam `null` como sinal de "vazia". `TreeSet`/`TreeMap` com ordem natural chamam `compareTo` sobre o elemento. `List.of`, `Set.of` e `Map.of` rejeitam por projeto.

**Corrigido:** validar antes de inserir (`if (semValor != null) pilha.push(semValor);`) ou, se `null` for um valor legítimo do domínio, escolher uma estrutura que o aceite (`ArrayList`, `HashSet`, `LinkedHashSet`, `HashMap`) ou um `Comparator.nullsFirst(...)` no `TreeSet`. Muitas vezes a melhor correção é não representar "ausência" com `null` dentro de coleções.

### Programa completo

**`ErrosComuns.java`**

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.ConcurrentModificationException;
import java.util.Deque;
import java.util.HashMap;
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.PriorityQueue;
import java.util.Queue;
import java.util.Set;
import java.util.TreeMap;
import java.util.TreeSet;

public class ErrosComuns {

    static class Cliente {
        private final String cpf;
        private String email;            // mutável, mas fora de equals/hashCode
        Cliente(String cpf, String email) {
            this.cpf = cpf;
            this.email = email;
        }
        String getCpf() {
            return cpf;
        }
        void setEmail(String email) {
            this.email = email;
        }
        @Override
        public boolean equals(Object o) {
            return o instanceof Cliente && cpf.equals(((Cliente) o).cpf);
        }
        @Override
        public int hashCode() {
            return Objects.hash(cpf);
        }
        @Override
        public String toString() {
            return cpf + ":" + email;
        }
    }

    static class Chave {
        String codigo;                   // mutável E usado no hashCode: perigoso
        Chave(String codigo) {
            this.codigo = codigo;
        }
        @Override
        public boolean equals(Object o) {
            return o instanceof Chave && codigo.equals(((Chave) o).codigo);
        }
        @Override
        public int hashCode() {
            return codigo.hashCode();
        }
    }

    static class Livro {
        final String isbn;
        final String titulo;
        final int ano;
        Livro(String isbn, String titulo, int ano) {
            this.isbn = isbn;
            this.titulo = titulo;
            this.ano = ano;
        }
        int getAno() {
            return ano;
        }
        String getIsbn() {
            return isbn;
        }
        @Override
        public String toString() {
            return titulo + "(" + ano + ")";
        }
    }

    public static void main(String[] args) {
        System.out.println("1) Remover durante for-each");
        List<Integer> numeros = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
        try {
            for (Integer n : numeros) {
                if (n % 2 == 0) {
                    numeros.remove(n);
                }
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("   problema: ConcurrentModificationException; lista ficou " + numeros);
        }

        System.out.println("2) Iterator.remove");
        numeros = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
        Iterator<Integer> it = numeros.iterator();
        while (it.hasNext()) {
            if (it.next() % 2 == 0) {
                it.remove();
            }
        }
        System.out.println("   corrigido: " + numeros);
        numeros = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
        numeros.removeIf(n -> n % 2 == 0);
        System.out.println("   removeIf:  " + numeros);

        System.out.println("3) Depender da ordem de HashMap");
        String[] compras = {"cafe", "pao", "leite", "manteiga"};   // ordem em que foram pedidos
        Map<String, Integer> lista = new HashMap<>();
        for (String item : compras) {
            lista.put(item, 1);
        }
        System.out.println("   HashMap:       " + lista.keySet());
        Map<String, Integer> listaOrdem = new LinkedHashMap<>();
        for (String item : compras) {
            listaOrdem.put(item, 1);
        }
        System.out.println("   LinkedHashMap: " + listaOrdem.keySet());
        System.out.println("   TreeMap:       " + new TreeMap<>(lista).keySet());

        System.out.println("4) Iterar PriorityQueue esperando ordem");
        Queue<Integer> pq = new PriorityQueue<>(List.of(50, 10, 40, 20, 30));
        System.out.print("   for-each:");
        for (int x : pq) {
            System.out.print(" " + x);
        }
        System.out.println();
        System.out.print("   poll():  ");
        while (!pq.isEmpty()) {
            System.out.print(" " + pq.poll());
        }
        System.out.println();

        System.out.println("5) Chave mutável em HashMap");
        Map<Chave, String> mapa = new HashMap<>();
        Chave k = new Chave("A1");
        mapa.put(k, "valor");
        k.codigo = "B2";
        System.out.println("   problema: get(k)=" + mapa.get(k) + " get(A1)=" + mapa.get(new Chave("A1"))
                + " size=" + mapa.size());
        Map<String, Cliente> clientes = new HashMap<>();
        Cliente c = new Cliente("111", "a@x.com");
        clientes.put(c.getCpf(), c);      // chave String: imutável
        c.setEmail("b@x.com");            // mudar o valor é seguro
        System.out.println("   corrigido: " + clientes.get("111"));

        System.out.println("6) TreeSet com Comparator que empata objetos diferentes");
        Livro[] livros = {
            new Livro("978-1", "Java Básico", 2020),
            new Livro("978-2", "POO na Prática", 2020),
            new Livro("978-3", "Estruturas de Dados", 2018)
        };
        Set<Livro> porAno = new TreeSet<>(Comparator.comparing(Livro::getAno));
        Collections.addAll(porAno, livros);
        System.out.println("   problema: " + porAno + " size=" + porAno.size());
        Set<Livro> porAnoEIsbn = new TreeSet<>(
                Comparator.comparing(Livro::getAno).thenComparing(Livro::getIsbn));
        Collections.addAll(porAnoEIsbn, livros);
        System.out.println("   corrigido: " + porAnoEIsbn + " size=" + porAnoEIsbn.size());

        System.out.println("7) Modificar coleção imutável");
        List<String> fixa = List.of("a", "b");
        try {
            fixa.add("c");
        } catch (UnsupportedOperationException e) {
            System.out.println("   problema: UnsupportedOperationException");
        }
        List<String> editavel = new ArrayList<>(fixa);
        editavel.add("c");
        System.out.println("   corrigido: " + editavel);

        System.out.println("8) null onde não é aceito");
        Deque<String> pilha = new ArrayDeque<>();
        Set<String> ordenado = new TreeSet<>();
        String semValor = null;
        try {
            pilha.push(semValor);
        } catch (NullPointerException e) {
            System.out.println("   problema: ArrayDeque.push(null) -> NullPointerException");
        }
        try {
            ordenado.add(semValor);
        } catch (NullPointerException e) {
            System.out.println("   problema: TreeSet.add(null) -> NullPointerException");
        }
        if (semValor != null) {
            pilha.push(semValor);
        }
        Set<String> aceitaNull = new LinkedHashSet<>();
        aceitaNull.add(semValor);
        System.out.println("   corrigido: valida antes (pilha=" + pilha + ") ou usa estrutura que aceita null " + aceitaNull);
    }
}
```

Saída:

```
1) Remover durante for-each
   problema: ConcurrentModificationException; lista ficou [1, 3, 4, 5, 6]
2) Iterator.remove
   corrigido: [1, 3, 5]
   removeIf:  [1, 3, 5]
3) Depender da ordem de HashMap
   HashMap:       [leite, cafe, manteiga, pao]
   LinkedHashMap: [cafe, pao, leite, manteiga]
   TreeMap:       [cafe, leite, manteiga, pao]
4) Iterar PriorityQueue esperando ordem
   for-each: 10 20 40 50 30
   poll():   10 20 30 40 50
5) Chave mutável em HashMap
   problema: get(k)=null get(A1)=null size=1
   corrigido: 111:b@x.com
6) TreeSet com Comparator que empata objetos diferentes
   problema: [Estruturas de Dados(2018), Java Básico(2020)] size=2
   corrigido: [Estruturas de Dados(2018), Java Básico(2020), POO na Prática(2020)] size=3
7) Modificar coleção imutável
   problema: UnsupportedOperationException
   corrigido: [a, b, c]
8) null onde não é aceito
   problema: ArrayDeque.push(null) -> NullPointerException
   problema: TreeSet.add(null) -> NullPointerException
   corrigido: valida antes (pilha=[]) ou usa estrutura que aceita null [null]
```

### Síntese da Parte 12

| Erro | Sintoma | Correção |
|---|---|---|
| Remover no `for` aprimorado | `ConcurrentModificationException` ou elemento pulado | `Iterator.remove()` ou `removeIf` |
| Depender da ordem de `Hash*` | Ordem "aleatória" ou que muda | `Linked*` ou `Tree*` |
| Iterar `PriorityQueue` | Ordem parcial | `poll()` ou copiar e ordenar |
| Chave mutável | `get` devolve `null` | Chave imutável; dados mutáveis no valor |
| Comparator incompleto | Elementos somem do `TreeSet` | `thenComparing` com atributo de identidade |
| Alterar coleção imutável | `UnsupportedOperationException` | `new ArrayList<>(...)` |
| `null` onde não cabe | `NullPointerException` | Validar antes ou trocar a estrutura |

---
## Parte 13: Prática Guiada

Os 11 exercícios estão em ordem crescente de dificuldade. Todos leem da **entrada padrão** (`Scanner(System.in)`) e escrevem na saída padrão, sem acentos nas mensagens, para que a saída possa ser comparada exatamente com a esperada. Nos casos de teste, cada quebra de linha da entrada e da saída aparece como uma nova linha da célula.

Tente cada exercício com as dicas antes de consultar a seção **Soluções**, no fim desta parte. Para testar uma solução com um caso, salve a entrada em um arquivo e redirecione: no PowerShell, `Get-Content caso1.txt | java NomeDaClasse`; em Linux e macOS, `java NomeDaClasse < caso1.txt`.

### Exercício 1: `ArrayList`. Registro de temperaturas

**Enunciado.** Uma estação meteorológica registra `N` temperaturas inteiras, na ordem em que foram medidas. Informe a maior temperatura, **todas** as posições (índices a partir de 0) em que ela ocorreu, em ordem crescente, e quantas medições ficaram **estritamente** acima da média.

**Entrada.** Primeira linha: `N`. Segunda linha: `N` inteiros separados por espaço.

**Saída esperada.** Três linhas: `Maior: X`, `Posicoes do maior: [i, j, ...]` e `Acima da media: K`.

**Restrições.** `1 <= N <= 1000`; temperaturas entre `-100` e `100`. A média é real: com `-5 -2 -9 -2` ela vale `-4.5`.

**Dicas.**
1. Guarde tudo em uma `List<Integer>` primeiro: as perguntas dependem de informações (maior, média) que só se conhecem depois de ler todos os valores.
2. Uma passada calcula o maior e a soma; uma segunda passada, com índice `i`, compara cada `get(i)` com o maior e com a média.
3. Converta a soma para `double` antes de dividir (`(double) soma / n`). Com divisão inteira, a média de `-4 -5` seria `-4` (o Java trunca em direção a zero) em vez de `-4.5`, e a medição `-4` deixaria de contar como acima da média.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 5<br>28 31 25 31 30 | Maior: 31<br>Posicoes do maior: [1, 3]<br>Acima da media: 3 |
| 2 | 1<br>20 | Maior: 20<br>Posicoes do maior: [0]<br>Acima da media: 0 |
| 3 | 4<br>-5 -2 -9 -2 | Maior: -2<br>Posicoes do maior: [1, 3]<br>Acima da media: 2 |
| 4 | 6<br>10 10 10 10 10 10 | Maior: 10<br>Posicoes do maior: [0, 1, 2, 3, 4, 5]<br>Acima da media: 0 |
| 5 | 5<br>1 2 3 4 100 | Maior: 100<br>Posicoes do maior: [4]<br>Acima da media: 1 |

**Por que `ArrayList`.** A posição de cada medição é informação do problema (a resposta pede índices), há repetição legítima (duas medições de 31) e o acesso por índice é O(1). Um `Set` perderia as repetições; uma `LinkedList` tornaria cada `get(i)` O(n), e a segunda passada viraria O(n²).

### Exercício 2: `LinkedList`. Playlist

**Enunciado.** Um reprodutor mantém uma playlist manipulada por comandos, um por linha, até o fim da entrada:

| Comando | Efeito |
|---|---|
| `INICIO nome` | Coloca a música no início da playlist |
| `FIM nome` | Coloca a música no fim |
| `TOCAR` | Remove a primeira música e imprime `Tocando: nome`; se a playlist estiver vazia, imprime `Playlist vazia` |
| `PULAR` | Move a primeira música para o fim, sem tocar; sem efeito se vazia |
| `DESFAZER` | Remove a última música da playlist; sem efeito se vazia |

Ao final, imprima `Restante: [...]`.

**Entrada.** Uma sequência de comandos, um por linha. Nomes de música sem espaços.

**Saída esperada.** Uma linha para cada `TOCAR`, e a linha final `Restante: [...]`, no formato do `toString` da lista.

**Restrições.** Até 10 000 comandos. Todas as operações devem ser O(1).

**Dicas.**
1. Todos os comandos atuam nas extremidades: liste quais métodos de `LinkedList` atuam no início e quais atuam no fim.
2. `PULAR` é uma remoção seguida de uma inserção: `addLast(removeFirst())`.
3. `removeFirst()` em lista vazia lança `NoSuchElementException`; teste `isEmpty()` antes, ou use `pollFirst()`, que devolve `null`.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | FIM a<br>FIM b<br>FIM c<br>TOCAR<br>PULAR<br>TOCAR | Tocando: a<br>Tocando: c<br>Restante: [b] |
| 2 | TOCAR | Playlist vazia<br>Restante: [] |
| 3 | FIM x<br>INICIO y<br>INICIO z<br>DESFAZER | Restante: [z, y] |
| 4 | PULAR<br>DESFAZER<br>FIM m<br>PULAR<br>TOCAR<br>TOCAR | Tocando: m<br>Playlist vazia<br>Restante: [] |
| 5 | FIM a<br>FIM b<br>FIM c<br>FIM d<br>PULAR<br>PULAR<br>DESFAZER<br>INICIO e<br>TOCAR | Tocando: e<br>Restante: [c, d, a] |

**Por que `LinkedList`.** Os cinco comandos usam só as pontas (`addFirst`, `addLast`, `removeFirst`, `removeLast`), todas O(1) na lista encadeada, e a saída final é uma lista. Com `ArrayList`, `INICIO` e `TOCAR` deslocariam todos os elementos (O(n)). `ArrayDeque` também resolveria com O(1); a `LinkedList` foi escolhida aqui para exercitar seu papel de lista e deque ao mesmo tempo.

### Exercício 3: `ArrayDeque`. Validação de delimitadores

**Enunciado.** Para cada expressão, informe se os delimitadores `()`, `[]` e `{}` estão balanceados: cada um que abre é fechado pelo do mesmo tipo, na ordem inversa da abertura. Os demais caracteres são ignorados.

**Entrada.** Primeira linha: `N`. Em seguida, `N` linhas, cada uma com uma expressão (pode conter espaços).

**Saída esperada.** Para cada expressão, `OK` ou `ERRO`, uma por linha.

**Restrições.** `1 <= N <= 100`; cada expressão com até 1000 caracteres.

**Dicas.**
1. Quem deve fechar primeiro é o último que abriu. Que estrutura devolve primeiro o último que entrou?
2. Ao ver um delimitador de abertura, empilhe. Ao ver um de fechamento, desempilhe e confira se o tipo corresponde.
3. Há três formas de errar: fechar com a pilha vazia, fechar com o tipo errado e terminar a expressão com a pilha não vazia.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 3<br>(a+b)\*[c-d]<br>([)]<br>{[()()]} | OK<br>ERRO<br>OK |
| 2 | 2<br>)(<br>(( | ERRO<br>ERRO |
| 3 | 1<br>sem parenteses | OK |
| 4 | 3<br>{<br>}<br>[]{}() | ERRO<br>ERRO<br>OK |
| 5 | 2<br>if (x[0] == y) { z(); }<br>(((())))] | OK<br>ERRO |

**Por que `ArrayDeque`.** O problema é LIFO puro: só o topo interessa. `ArrayDeque` com `push`/`pop` é O(1) e é a pilha recomendada pela documentação, no lugar da classe legada `Stack`. Os delimitadores nunca são `null`, então a restrição de `null` não atrapalha.

### Exercício 4: `PriorityQueue`. Agenda de tarefas

**Enunciado.** Um agendador recebe comandos até o fim da entrada. `ADD nome prioridade` registra uma tarefa (prioridade 1 é a mais urgente). `NEXT` executa a tarefa mais urgente, imprimindo `Executar: nome (pP)`; no empate de prioridade, executa a que foi registrada primeiro; sem tarefas, imprime `Nenhuma tarefa`. Ao final, imprima `Pendentes: K`.

**Entrada.** Uma sequência de comandos `ADD nome prioridade` ou `NEXT`, um por linha.

**Saída esperada.** Uma linha por `NEXT` e a linha final `Pendentes: K`.

**Restrições.** Até 100 000 comandos; prioridade entre 1 e 9; nomes sem espaços. Cada operação deve ser O(log n) ou melhor.

**Dicas.**
1. Crie uma classe `Tarefa implements Comparable<Tarefa>` com nome, prioridade e um número de chegada.
2. Em `compareTo`, compare a prioridade com `Integer.compare`; se empatar, compare o número de chegada.
3. `poll()` devolve `null` quando a fila está vazia: use isso para imprimir `Nenhuma tarefa`.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | ADD relatorio 2<br>ADD backup 1<br>ADD email 3<br>NEXT<br>NEXT | Executar: backup (p1)<br>Executar: relatorio (p2)<br>Pendentes: 1 |
| 2 | NEXT | Nenhuma tarefa<br>Pendentes: 0 |
| 3 | ADD a 2<br>ADD b 2<br>ADD c 2<br>NEXT<br>NEXT<br>NEXT | Executar: a (p2)<br>Executar: b (p2)<br>Executar: c (p2)<br>Pendentes: 0 |
| 4 | ADD x 5<br>NEXT<br>ADD y 3<br>ADD z 1<br>ADD w 3<br>NEXT<br>NEXT<br>NEXT<br>NEXT | Executar: x (p5)<br>Executar: z (p1)<br>Executar: y (p3)<br>Executar: w (p3)<br>Nenhuma tarefa<br>Pendentes: 0 |
| 5 | ADD um 1<br>ADD dois 2 | Pendentes: 2 |

**Por que `PriorityQueue`.** O sistema só pergunta "qual é a próxima?", e `offer`/`poll` custam O(log n). Uma lista ordenada a cada inserção custaria O(n) por `ADD`. O número de chegada é indispensável porque `PriorityQueue` não é estável: sem ele, o caso 3 (três tarefas de prioridade 2) poderia sair em qualquer ordem.

### Exercício 5: `HashSet`. Primeira palavra repetida

**Enunciado.** Dada uma linha de texto, sem diferenciar maiúsculas de minúsculas, informe quantas palavras distintas ela tem e qual é a **primeira palavra a reaparecer** durante a leitura, da esquerda para a direita (ou `nenhuma`).

**Entrada.** Uma linha com palavras separadas por um ou mais espaços; pode haver espaços no início e no fim.

**Saída esperada.** `Distintas: K` e `Primeira repetida: palavra` (em minúsculas) ou `Primeira repetida: nenhuma`.

**Restrições.** Até 100 000 palavras; pelo menos uma palavra por linha.

**Dicas.**
1. Normalize com `trim()`, `toLowerCase()` e `split("\\s+")`. Sem `trim()`, espaços iniciais produzem uma "palavra" vazia.
2. `Set.add` devolve `false` quando o elemento já existia. Esse retorno é a detecção da repetição.
3. Atenção à definição: em `a b c b a`, a primeira a **reaparecer** é `b` (na quarta palavra), não `a`.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | java sql java python sql | Distintas: 3<br>Primeira repetida: java |
| 2 | um dois tres | Distintas: 3<br>Primeira repetida: nenhuma |
| 3 | Java JAVA java | Distintas: 1<br>Primeira repetida: java |
| 4 | a b c b a | Distintas: 3<br>Primeira repetida: b |
| 5 | &nbsp;&nbsp;palavra&nbsp;&nbsp;&nbsp; | Distintas: 1<br>Primeira repetida: nenhuma |

**Por que `HashSet`.** A única pergunta feita à estrutura é "já vi esta palavra?", e `add`/`contains` custam O(1) em média; a ordem dos elementos não é usada. Com `ArrayList` e `contains`, o algoritmo seria O(n²). A resposta "primeira repetida" não depende da ordem do conjunto, e sim da ordem de leitura do laço.

### Exercício 6: `LinkedHashSet`. Remover duplicados mantendo a ordem

**Enunciado.** Dada uma sequência de inteiros, imprima os valores sem repetição, na ordem da **primeira** aparição de cada um, e quantos valores foram descartados.

**Entrada.** Uma linha com inteiros separados por espaço.

**Saída esperada.** `Unicos: [...]` e `Removidos: K`.

**Restrições.** Até 100 000 inteiros; pelo menos um.

**Dicas.**
1. Você precisa de duas propriedades ao mesmo tempo: unicidade e ordem de inserção.
2. Reinserir um elemento que já existe em um `LinkedHashSet` não muda a posição dele.
3. Descartados = quantidade lida menos `size()` do conjunto.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 3 1 3 2 1 | Unicos: [3, 1, 2]<br>Removidos: 2 |
| 2 | 5 | Unicos: [5]<br>Removidos: 0 |
| 3 | 7 7 7 7 | Unicos: [7]<br>Removidos: 3 |
| 4 | 1 2 3 4 | Unicos: [1, 2, 3, 4]<br>Removidos: 0 |
| 5 | -1 0 -1 10 0 -1 | Unicos: [-1, 0, 10]<br>Removidos: 3 |

**Por que `LinkedHashSet`.** `HashSet` eliminaria as repetições mas embaralharia a saída; `TreeSet` ordenaria os números, e o caso 1 sairia `[1, 2, 3]` em vez de `[3, 1, 2]`. `LinkedHashSet` tem o custo O(1) do hash e a ordem de inserção.

### Exercício 7: `TreeSet`. Vizinhos de uma pontuação

**Enunciado.** A primeira linha traz as pontuações de um ranking (podem repetir). Imprima as pontuações distintas em ordem crescente. Depois, para cada consulta `q` da segunda linha, imprima a maior pontuação **estritamente menor** que `q` e a menor **estritamente maior** que `q`, ou `-` quando não existir.

**Entrada.** Duas linhas de inteiros separados por espaço: pontuações e consultas.

**Saída esperada.** `Ordenadas: [...]` e, para cada consulta, `q: abaixo=A acima=B`.

**Restrições.** Até 100 000 pontuações e 100 000 consultas; cada consulta deve ser O(log n).

**Dicas.**
1. `NavigableSet` tem quatro métodos de vizinhança: `lower`, `floor`, `ceiling`, `higher`. Qual par é estrito?
2. Esses métodos devolvem `Integer`, e `null` quando não há vizinho. Não atribua direto a `int`, ou o *unboxing* de `null` lança `NullPointerException`.
3. Para ler duas linhas separadamente, use `nextLine()` e um segundo `Scanner` sobre cada linha.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 70 50 90 50 80<br>60 90 40 100 | Ordenadas: [50, 70, 80, 90]<br>60: abaixo=50 acima=70<br>90: abaixo=80 acima=-<br>40: abaixo=- acima=50<br>100: abaixo=90 acima=- |
| 2 | 10<br>10 | Ordenadas: [10]<br>10: abaixo=- acima=- |
| 3 | 5 15 25<br>15 20 | Ordenadas: [5, 15, 25]<br>15: abaixo=5 acima=25<br>20: abaixo=15 acima=25 |
| 4 | 3 3 3 1<br>2 3 | Ordenadas: [1, 3]<br>2: abaixo=1 acima=3<br>3: abaixo=1 acima=- |
| 5 | 100 0 50<br>0 50 100 -1 | Ordenadas: [0, 50, 100]<br>0: abaixo=- acima=50<br>50: abaixo=0 acima=100<br>100: abaixo=50 acima=-<br>-1: abaixo=- acima=0 |

**Por que `TreeSet`.** Precisa ao mesmo tempo de unicidade, ordenação e consulta por vizinhança em O(log n). Com uma lista ordenada e `binarySearch` seria possível, mas exigiria tratar duplicados e calcular o ponto de inserção à mão; `lower`/`higher` fazem isso diretamente.

### Exercício 8: `HashMap`. Apuração de votos

**Enunciado.** Dados `N` votos, cada um com o nome de um candidato, informe quantos candidatos distintos receberam votos e quem venceu, com quantos votos. Em caso de empate, vence o nome que vem primeiro na ordem natural de `String`.

**Entrada.** Primeira linha: `N`. Segunda linha: `N` nomes separados por espaço.

**Saída esperada.** `Candidatos: K` e `Vencedor: nome com V votos`.

**Restrições.** `1 <= N <= 1 000 000`; nomes sem espaços e sem acentos.

**Dicas.**
1. Contagem é o uso clássico de mapa: `votos.put(nome, votos.getOrDefault(nome, 0) + 1)`.
2. Percorra `entrySet()` guardando o melhor até o momento.
3. O desempate tem que estar **no código**: a ordem do `HashMap` é arbitrária, então "o primeiro que aparecer com o maior número" mudaria de uma versão do JDK para outra.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 5<br>Ana Bruno Ana Carla Ana | Candidatos: 3<br>Vencedor: Ana com 3 votos |
| 2 | 4<br>Bruno Ana Bruno Ana | Candidatos: 2<br>Vencedor: Ana com 2 votos |
| 3 | 1<br>Zeca | Candidatos: 1<br>Vencedor: Zeca com 1 votos |
| 4 | 6<br>c b a c b a | Candidatos: 3<br>Vencedor: a com 2 votos |
| 5 | 7<br>Maria Joao Maria Joao Pedro Joao Maria | Candidatos: 3<br>Vencedor: Joao com 3 votos |

**Por que `HashMap`.** Cada voto exige uma busca e uma atualização por nome, O(1) em média, e a saída não depende da ordem de iteração, desde que o desempate seja explícito. `TreeMap` também funcionaria (e o primeiro máximo encontrado já seria o menor nome), ao custo de O(log n) por voto.

### Exercício 9: `LinkedHashMap`. Primeiro caractere único

**Enunciado.** Dada uma palavra, imprima a frequência de cada caractere **na ordem da primeira aparição** e o primeiro caractere que aparece exatamente uma vez (ou `nenhum`).

**Entrada.** Uma linha com uma palavra.

**Saída esperada.** `Frequencias: {c=n, ...}` (formato do `toString` do mapa) e `Primeiro unico: c` ou `Primeiro unico: nenhum`.

**Restrições.** Até 100 000 caracteres, sem espaços.

**Dicas.**
1. A chave é `Character`; use `charAt(i)` para cada posição.
2. Se o mapa lembrar a ordem em que cada caractere apareceu pela primeira vez, a busca pelo primeiro único é um percurso simples de `entrySet()`.
3. Interrompa o percurso com `break` ao encontrar a primeira frequência 1.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | programacao | Frequencias: {p=1, r=2, o=2, g=1, a=3, m=1, c=1}<br>Primeiro unico: p |
| 2 | aabbcc | Frequencias: {a=2, b=2, c=2}<br>Primeiro unico: nenhum |
| 3 | x | Frequencias: {x=1}<br>Primeiro unico: x |
| 4 | arara | Frequencias: {a=3, r=2}<br>Primeiro unico: nenhum |
| 5 | abacaxi | Frequencias: {a=3, b=1, c=1, x=1, i=1}<br>Primeiro unico: b |

**Por que `LinkedHashMap`.** O problema combina contagem (mapa) e "primeiro" (ordem de inserção). Com `HashMap`, a saída `Frequencias` sairia em ordem arbitrária e o "primeiro único" exigiria percorrer o texto de novo. Com `TreeMap`, o primeiro único de `programacao` seria `c` (ordem alfabética), e não `p`.

### Exercício 10: `TreeMap`. Vendas por dia

**Enunciado.** Cada linha registra uma venda: data no formato `AAAA-MM-DD` e valor inteiro (devoluções são valores negativos). Imprima o total de cada data em ordem cronológica e o dia de maior total; no empate, o dia mais antigo.

**Entrada.** Linhas `data valor`, até o fim da entrada, em qualquer ordem.

**Saída esperada.** Uma linha `data: total` por data, em ordem cronológica, e `Melhor dia: data (total)`.

**Restrições.** Até 100 000 vendas; pelo menos uma.

**Dicas.**
1. No formato `AAAA-MM-DD`, a ordem alfabética de `String` coincide com a cronológica. Por quê? E por que isso falharia com `DD/MM/AAAA`?
2. Acumule com `getOrDefault`, como na contagem do Exercício 8.
3. Como o `TreeMap` já itera em ordem cronológica, usar `>` (estrito) na comparação do melhor total garante que o empate fique com o dia mais antigo.

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 2026-03-02 100<br>2026-03-01 50<br>2026-03-02 30<br>2026-03-03 120 | 2026-03-01: 50<br>2026-03-02: 130<br>2026-03-03: 120<br>Melhor dia: 2026-03-02 (130) |
| 2 | 2026-01-10 10 | 2026-01-10: 10<br>Melhor dia: 2026-01-10 (10) |
| 3 | 2026-05-02 40<br>2026-05-01 40 | 2026-05-01: 40<br>2026-05-02: 40<br>Melhor dia: 2026-05-01 (40) |
| 4 | 2027-01-01 5<br>2026-12-31 7<br>2026-02-28 3 | 2026-02-28: 3<br>2026-12-31: 7<br>2027-01-01: 5<br>Melhor dia: 2026-12-31 (7) |
| 5 | 2026-04-01 100<br>2026-04-01 -100<br>2026-04-02 1 | 2026-04-01: 0<br>2026-04-02: 1<br>Melhor dia: 2026-04-02 (1) |

**Por que `TreeMap`.** A saída é ordenada pela chave e chega sem nenhuma chamada de ordenação. O caso 4 mostra a importância do formato: `2026-12-31` vem antes de `2027-01-01`. Em código de produção, a chave seria um `LocalDate`, que é `Comparable` e valida a data; `String` foi usada aqui para manter o foco na coleção.

### Exercício 11: `Collections`. Estatísticas de notas

**Enunciado.** Dada uma linha de notas inteiras e, na linha seguinte, uma nota a procurar, imprima: as notas ordenadas, a menor, a maior, a moda com sua frequência (no empate, a menor nota), se a nota procurada foi encontrada e as notas em ordem decrescente.

**Entrada.** Primeira linha: notas separadas por espaço. Segunda linha: a nota procurada.

**Saída esperada.** Seis linhas: `Ordenadas: [...]`, `Menor: x`, `Maior: y`, `Moda: m (kx)`, `Busca q: encontrada` ou `Busca q: ausente`, `Decrescente: [...]`.

**Restrições.** Pelo menos uma nota; notas entre 0 e 10. Use pelo menos quatro métodos de `Collections`.

**Dicas.**
1. Ordene primeiro: `binarySearch` só é válido em lista ordenada, e a ordem crescente também resolve o empate da moda.
2. `Collections.frequency(lista, nota)` conta as ocorrências; percorrendo em ordem crescente e trocando a moda só quando a frequência for **maior**, o empate fica com a menor nota.
3. Com notas repetidas, `binarySearch` pode devolver o índice de qualquer uma das cópias. Use apenas o sinal do resultado (`>= 0`).

**Casos de teste.**

| Caso | Entrada | Saída esperada |
|---|---|---|
| 1 | 7 9 5 7 10 5 7<br>9 | Ordenadas: [5, 5, 7, 7, 7, 9, 10]<br>Menor: 5<br>Maior: 10<br>Moda: 7 (3x)<br>Busca 9: encontrada<br>Decrescente: [10, 9, 7, 7, 7, 5, 5] |
| 2 | 8<br>3 | Ordenadas: [8]<br>Menor: 8<br>Maior: 8<br>Moda: 8 (1x)<br>Busca 3: ausente<br>Decrescente: [8] |
| 3 | 4 6 4 6<br>5 | Ordenadas: [4, 4, 6, 6]<br>Menor: 4<br>Maior: 6<br>Moda: 4 (2x)<br>Busca 5: ausente<br>Decrescente: [6, 6, 4, 4] |
| 4 | 10 0 10 0 10<br>0 | Ordenadas: [0, 0, 10, 10, 10]<br>Menor: 0<br>Maior: 10<br>Moda: 10 (3x)<br>Busca 0: encontrada<br>Decrescente: [10, 10, 10, 0, 0] |
| 5 | 3 1 2<br>2 | Ordenadas: [1, 2, 3]<br>Menor: 1<br>Maior: 3<br>Moda: 1 (1x)<br>Busca 2: encontrada<br>Decrescente: [3, 2, 1] |

**Por que `Collections`.** Cada pergunta tem um algoritmo pronto e testado: `sort`, `min`, `max`, `frequency`, `binarySearch`, `reverse`. Escrever cada um à mão seria mais código e mais chance de erro. A solução usa `frequency` dentro de um laço, o que é O(n²); para listas de notas de uma turma isso é irrelevante, e um `Map` de contagem (Parte 8) seria a versão O(n) para volumes grandes.

### Soluções

As 11 soluções abaixo passaram nos 55 casos de teste.

**Exercício 1: `MaiorTemperatura.java`**

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class MaiorTemperatura {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        int n = entrada.nextInt();

        // ArrayList: a posição de cada leitura importa e há repetição.
        List<Integer> leituras = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            leituras.add(entrada.nextInt());
        }

        int maior = leituras.get(0);
        int soma = 0;
        for (int t : leituras) {
            soma += t;
            if (t > maior) {
                maior = t;
            }
        }
        double media = (double) soma / leituras.size();

        // Segunda passada: posições do maior e quantos ficam acima da média.
        List<Integer> posicoes = new ArrayList<>();
        int acimaDaMedia = 0;
        for (int i = 0; i < leituras.size(); i++) {
            if (leituras.get(i) == maior) {
                posicoes.add(i);
            }
            if (leituras.get(i) > media) {
                acimaDaMedia++;
            }
        }

        System.out.println("Maior: " + maior);
        System.out.println("Posicoes do maior: " + posicoes);
        System.out.println("Acima da media: " + acimaDaMedia);
    }
}
```

**Exercício 2: `Playlist.java`**

```java
import java.util.LinkedList;
import java.util.Scanner;

public class Playlist {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        // LinkedList: todas as operações acontecem nas extremidades.
        LinkedList<String> musicas = new LinkedList<>();

        while (entrada.hasNext()) {
            String comando = entrada.next();
            if (comando.equals("INICIO")) {
                musicas.addFirst(entrada.next());
            } else if (comando.equals("FIM")) {
                musicas.addLast(entrada.next());
            } else if (comando.equals("TOCAR")) {
                if (musicas.isEmpty()) {
                    System.out.println("Playlist vazia");
                } else {
                    System.out.println("Tocando: " + musicas.removeFirst());
                }
            } else if (comando.equals("PULAR")) {
                if (!musicas.isEmpty()) {
                    musicas.addLast(musicas.removeFirst());
                }
            } else if (comando.equals("DESFAZER")) {
                if (!musicas.isEmpty()) {
                    musicas.removeLast();
                }
            }
        }
        System.out.println("Restante: " + musicas);
    }
}
```

**Exercício 3: `Balanceamento.java`**

```java
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.Scanner;

public class Balanceamento {

    static boolean balanceada(String expressao) {
        // ArrayDeque como pilha: o último que abriu é o primeiro que deve fechar.
        Deque<Character> pilha = new ArrayDeque<>();
        for (int i = 0; i < expressao.length(); i++) {
            char c = expressao.charAt(i);
            if (c == '(' || c == '[' || c == '{') {
                pilha.push(c);
            } else if (c == ')' || c == ']' || c == '}') {
                if (pilha.isEmpty()) {
                    return false;               // fechou sem ter aberto
                }
                char aberto = pilha.pop();
                if ((c == ')' && aberto != '(')
                        || (c == ']' && aberto != '[')
                        || (c == '}' && aberto != '{')) {
                    return false;               // fechou o tipo errado
                }
            }
        }
        return pilha.isEmpty();                 // sobrou algo aberto?
    }

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        int n = Integer.parseInt(entrada.nextLine().trim());
        for (int i = 0; i < n; i++) {
            String linha = entrada.nextLine();
            System.out.println(balanceada(linha) ? "OK" : "ERRO");
        }
    }
}
```

**Exercício 4: `Tarefa.java` e `AgendaTarefas.java`**

```java
public class Tarefa implements Comparable<Tarefa> {

    private final String nome;
    private final int prioridade;   // 1 é a mais urgente
    private final int chegada;      // desempate: quem chegou antes

    public Tarefa(String nome, int prioridade, int chegada) {
        this.nome = nome;
        this.prioridade = prioridade;
        this.chegada = chegada;
    }

    @Override
    public int compareTo(Tarefa outra) {
        if (prioridade != outra.prioridade) {
            return Integer.compare(prioridade, outra.prioridade);
        }
        return Integer.compare(chegada, outra.chegada);
    }

    @Override
    public String toString() {
        return nome + " (p" + prioridade + ")";
    }
}
```

```java
import java.util.PriorityQueue;
import java.util.Queue;
import java.util.Scanner;

public class AgendaTarefas {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        // PriorityQueue: só interessa saber qual é a próxima, nunca a lista toda em ordem.
        Queue<Tarefa> agenda = new PriorityQueue<>();
        int chegada = 0;

        while (entrada.hasNext()) {
            String comando = entrada.next();
            if (comando.equals("ADD")) {
                String nome = entrada.next();
                int prioridade = entrada.nextInt();
                agenda.offer(new Tarefa(nome, prioridade, chegada));
                chegada++;
            } else if (comando.equals("NEXT")) {
                Tarefa proxima = agenda.poll();
                System.out.println(proxima == null ? "Nenhuma tarefa" : "Executar: " + proxima);
            }
        }
        System.out.println("Pendentes: " + agenda.size());
    }
}
```

**Exercício 5: `PrimeiraRepetida.java`**

```java
import java.util.HashSet;
import java.util.Scanner;
import java.util.Set;

public class PrimeiraRepetida {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        String[] palavras = entrada.nextLine().trim().toLowerCase().split("\\s+");

        // HashSet: só importa "já vi ou não", e a busca é O(1) em média.
        Set<String> vistas = new HashSet<>();
        String primeiraRepetida = null;
        for (String p : palavras) {
            boolean nova = vistas.add(p);       // add devolve false se já existia
            if (!nova && primeiraRepetida == null) {
                primeiraRepetida = p;
            }
        }

        System.out.println("Distintas: " + vistas.size());
        System.out.println("Primeira repetida: " + (primeiraRepetida == null ? "nenhuma" : primeiraRepetida));
    }
}
```

**Exercício 6: `SemDuplicados.java`**

```java
import java.util.LinkedHashSet;
import java.util.Scanner;
import java.util.Set;

public class SemDuplicados {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        // LinkedHashSet: elimina repetição e lembra a ordem da primeira aparição.
        Set<Integer> unicos = new LinkedHashSet<>();
        int lidos = 0;
        while (entrada.hasNextInt()) {
            unicos.add(entrada.nextInt());
            lidos++;
        }
        System.out.println("Unicos: " + unicos);
        System.out.println("Removidos: " + (lidos - unicos.size()));
    }
}
```

**Exercício 7: `VizinhosNota.java`**

```java
import java.util.NavigableSet;
import java.util.Scanner;
import java.util.TreeSet;

public class VizinhosNota {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        // TreeSet: mantém ordenado e responde "quem está logo abaixo/acima".
        NavigableSet<Integer> pontuacoes = new TreeSet<>();
        Scanner linha1 = new Scanner(entrada.nextLine());
        while (linha1.hasNextInt()) {
            pontuacoes.add(linha1.nextInt());
        }
        System.out.println("Ordenadas: " + pontuacoes);

        Scanner linha2 = new Scanner(entrada.nextLine());
        while (linha2.hasNextInt()) {
            int q = linha2.nextInt();
            Integer abaixo = pontuacoes.lower(q);    // maior estritamente menor que q
            Integer acima = pontuacoes.higher(q);    // menor estritamente maior que q
            System.out.println(q + ": abaixo=" + (abaixo == null ? "-" : abaixo)
                    + " acima=" + (acima == null ? "-" : acima));
        }
    }
}
```

**Exercício 8: `Votacao.java`**

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class Votacao {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        int n = entrada.nextInt();

        // HashMap: candidato -> votos; a ordem de impressão não importa.
        Map<String, Integer> votos = new HashMap<>();
        for (int i = 0; i < n; i++) {
            String candidato = entrada.next();
            votos.put(candidato, votos.getOrDefault(candidato, 0) + 1);
        }

        String vencedor = null;
        int maior = 0;
        for (Map.Entry<String, Integer> e : votos.entrySet()) {
            String nome = e.getKey();
            int qtd = e.getValue();
            // Desempate explícito: não depende da ordem do HashMap.
            if (qtd > maior || (qtd == maior && nome.compareTo(vencedor) < 0)) {
                vencedor = nome;
                maior = qtd;
            }
        }
        System.out.println("Candidatos: " + votos.size());
        System.out.println("Vencedor: " + vencedor + " com " + maior + " votos");
    }
}
```

No `if` do laço, a condição `qtd > maior` é sempre verdadeira na primeira entrada (`maior` começa em 0 e todo candidato tem ao menos um voto). Como o `||` não avalia o lado direito quando o esquerdo é verdadeiro, `nome.compareTo(vencedor)` nunca é chamado com `vencedor` ainda `null`.

**Exercício 9: `PrimeiroUnico.java`**

```java
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Scanner;

public class PrimeiroUnico {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        String texto = entrada.nextLine().trim();

        // LinkedHashMap: conta como um mapa e lembra a ordem da primeira aparição.
        Map<Character, Integer> frequencia = new LinkedHashMap<>();
        for (int i = 0; i < texto.length(); i++) {
            char c = texto.charAt(i);
            frequencia.put(c, frequencia.getOrDefault(c, 0) + 1);
        }

        Character primeiroUnico = null;
        for (Map.Entry<Character, Integer> e : frequencia.entrySet()) {
            if (e.getValue() == 1) {
                primeiroUnico = e.getKey();
                break;                           // a ordem do mapa é a do texto
            }
        }
        System.out.println("Frequencias: " + frequencia);
        System.out.println("Primeiro unico: " + (primeiroUnico == null ? "nenhum" : primeiroUnico));
    }
}
```

**Exercício 10: `VendasPorDia.java`**

```java
import java.util.Map;
import java.util.Scanner;
import java.util.TreeMap;

public class VendasPorDia {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        // TreeMap: chave data no formato AAAA-MM-DD, que ordena certo como texto.
        Map<String, Integer> totalPorDia = new TreeMap<>();
        while (entrada.hasNext()) {
            String data = entrada.next();
            int valor = entrada.nextInt();
            totalPorDia.put(data, totalPorDia.getOrDefault(data, 0) + valor);
        }

        String melhorDia = null;
        int melhorTotal = 0;
        for (Map.Entry<String, Integer> e : totalPorDia.entrySet()) {
            System.out.println(e.getKey() + ": " + e.getValue());
            if (melhorDia == null || e.getValue() > melhorTotal) {   // estrito: empate fica com a data mais antiga
                melhorDia = e.getKey();
                melhorTotal = e.getValue();
            }
        }
        System.out.println("Melhor dia: " + melhorDia + " (" + melhorTotal + ")");
    }
}
```

**Exercício 11: `EstatisticasNotas.java`**

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Scanner;

public class EstatisticasNotas {

    public static void main(String[] args) {
        Scanner entrada = new Scanner(System.in);
        List<Integer> notas = new ArrayList<>();
        Scanner linha1 = new Scanner(entrada.nextLine());
        while (linha1.hasNextInt()) {
            notas.add(linha1.nextInt());
        }
        int procurada = Integer.parseInt(entrada.nextLine().trim());

        Collections.sort(notas);
        System.out.println("Ordenadas: " + notas);
        System.out.println("Menor: " + Collections.min(notas));
        System.out.println("Maior: " + Collections.max(notas));

        // Moda: a nota com maior frequency; percorrendo em ordem crescente, o empate fica com a menor.
        int moda = notas.get(0);
        int vezes = Collections.frequency(notas, moda);
        for (int nota : notas) {
            int f = Collections.frequency(notas, nota);
            if (f > vezes) {
                moda = nota;
                vezes = f;
            }
        }
        System.out.println("Moda: " + moda + " (" + vezes + "x)");

        // binarySearch só vale na lista ordenada; com repetidos o índice não é garantido.
        boolean achou = Collections.binarySearch(notas, procurada) >= 0;
        System.out.println("Busca " + procurada + ": " + (achou ? "encontrada" : "ausente"));

        Collections.reverse(notas);
        System.out.println("Decrescente: " + notas);
    }
}
```

---

## Parte 14: Revisão Ativa

A revisão é uma entrevista: uma pergunta por vez, respondida antes de passar à seguinte. Para cada pergunta, abaixo estão a **resposta esperada**, o **contraexemplo** para mostrar a quem errar e uma **pergunta parecida** para refazer o raciocínio. Quem acertar segue para a próxima, levando o **complemento** indicado.

### Pergunta 1: escolha da coleção

> Um sistema precisa guardar as matrículas dos alunos aprovados, sem repetição, e imprimi-las em ordem crescente. Qual coleção você usa?

- **Resposta esperada:** `TreeSet<String>` (ou `TreeSet<Integer>`, se a matrícula for numérica): `Set` impede a repetição e a árvore mantém a ordenação.
- **Contraexemplo para quem errar:** com `HashSet`, a impressão sai em ordem de hash, como `[python, java, git, c, sql]` na Parte 7; com `ArrayList`, a mesma matrícula aprovada em duas disciplinas aparece duas vezes.
- **Pergunta parecida:** e se a ordem exigida fosse a de aprovação, não a numérica? (`LinkedHashSet`)
- **Complemento para quem acertar:** se a ordem só importa na impressão final, `HashSet` durante o processamento e `new TreeSet<>(conjunto)` no fim também é correto, e às vezes mais rápido.

### Pergunta 2: ordem vs ordenação

> Um `LinkedHashMap` está ordenado?

- **Resposta esperada:** não. Ele mantém **ordem** (de inserção ou de acesso), mas não **ordenação**: a posição de cada chave depende de quando ela entrou, não de uma comparação.
- **Contraexemplo:** inserindo `"cafe", "pao", "leite"`, a iteração dá `[cafe, pao, leite]`, que não é alfabética.
- **Pergunta parecida:** um `ArrayList` depois de `Collections.sort` está ordenado? Continua ordenado após um `add` qualquer? (Estava; deixa de estar, porque `add` insere no fim.)
- **Complemento:** com `new LinkedHashMap<>(16, 0.75f, true)`, a ordem passa a ser de acesso, a base de um cache LRU.

### Pergunta 3: duplicidade

> Como um `TreeSet` decide que um elemento novo é duplicado?

- **Resposta esperada:** pela comparação (`compareTo` ou `compare`) devolver 0. `equals` e `hashCode` não são consultados.
- **Contraexemplo:** `new TreeSet<>(String.CASE_INSENSITIVE_ORDER)` rejeita `"JAVA"` depois de `"Java"`, embora `"JAVA".equals("Java")` seja `false` (Parte 7, Q4).
- **Pergunta parecida:** e o `HashSet`? (`hashCode` igual e `equals` verdadeiro.)
- **Complemento:** por isso a comparação deve ser coerente com `equals`; senão, o mesmo objeto se comporta de um jeito no `HashSet` e de outro no `TreeSet`.

### Pergunta 4: `null`

> Quais aceitam `null`: elemento de `ArrayList`, elemento de `ArrayDeque`, chave de `HashMap`, chave de `TreeMap` com ordem natural, elemento de `List.of`?

- **Resposta esperada:** `ArrayList` aceita; `ArrayDeque` não; `HashMap` aceita uma chave `null`; `TreeMap` com ordem natural não; `List.of` não.
- **Contraexemplo:** `ArrayDeque.offer(null)` lança `NullPointerException` (Parte 6), porque `poll()` usa `null` para indicar fila vazia.
- **Pergunta parecida:** por que `map.get(k) == null` não prova que a chave `k` está ausente em um `HashMap`? (O valor pode ser `null`; use `containsKey`.)
- **Complemento:** `List.of(...).contains(null)` também lança exceção, diferente de `ArrayList.contains(null)`, que devolve `false`.

### Pergunta 5: desempenho

> Qual é a diferença de custo de `contains` em um `ArrayList` e em um `HashSet` com um milhão de elementos?

- **Resposta esperada:** `ArrayList.contains` é O(n): compara com `equals` até achar, até um milhão de comparações. `HashSet.contains` é O(1) em média: calcula o hash, vai ao balde e compara poucos elementos.
- **Contraexemplo:** verificar repetidos com `if (!lista.contains(x)) lista.add(x)` em um laço de n elementos é O(n²); com `Set.add`, é O(n).
- **Pergunta parecida:** e em um `TreeSet`? (O(log n), cerca de 20 comparações para um milhão.)
- **Complemento:** O(1) "em média" depende de um `hashCode` bem distribuído; um `hashCode` constante degrada a tabela.

### Pergunta 6: desempenho e `LinkedList`

> `LinkedList` é sempre a melhor escolha para inserir no meio da lista?

- **Resposta esperada:** não. `add(i, x)` precisa primeiro percorrer até a posição `i`, o que é O(n). A inserção em si só é O(1) se você já estiver posicionado com um `ListIterator`.
- **Contraexemplo:** em `lista.add(lista.size() / 2, x)` repetido, `ArrayList` desloca um bloco contíguo de memória e costuma ser mais rápida que `LinkedList` percorrendo nós.
- **Pergunta parecida:** para uma fila FIFO, `LinkedList` ou `ArrayDeque`? (`ArrayDeque`, por usar menos memória e ter melhor localidade.)
- **Complemento:** `LinkedList` gasta, por elemento, um nó com três referências.

### Pergunta 7: `equals`/`hashCode`

> Você sobrescreveu `equals` em `Produto` comparando o código. O que mais precisa fazer, e por quê?

- **Resposta esperada:** sobrescrever `hashCode` usando o mesmo atributo (código). O contrato exige que objetos iguais tenham hash igual; sem isso, `HashSet` e `HashMap` tratam produtos iguais como diferentes.
- **Contraexemplo:** "2) só equals: a.equals(b)=true mas size=2" (Parte 9).
- **Pergunta parecida:** é permitido que dois produtos diferentes tenham o mesmo `hashCode`? (Sim, é colisão; custa desempenho, não correção.)
- **Complemento:** o código deve ser `final`: alterar um atributo usado no hash com o objeto dentro de um `HashSet` o torna inalcançável.

### Pergunta 8: `Comparable`/`Comparator`

> Quando usar `Comparator` em vez de `Comparable`?

- **Resposta esperada:** quando a classe não tem uma ordem natural óbvia, quando não podemos alterá-la, ou quando precisamos de mais de uma ordem (por nome, por preço). `Comparable` define a ordem natural, dentro da classe; `Comparator` define ordens externas.
- **Contraexemplo:** `Disciplina` tem ordem natural por código, mas o relatório pede ordem por carga horária; alterar `compareTo` quebraria todo `TreeSet<Disciplina>` que depende da ordem por código.
- **Pergunta parecida:** o que acontece ao criar `new TreeSet<Ponto>()` e inserir um `Ponto` que não implementa `Comparable`? (`ClassCastException` na inserção.)
- **Complemento:** compare com `Integer.compare`, não com subtração, para evitar estouro.

### Pergunta 9: `Collections`

> O que acontece ao chamar `Collections.binarySearch` em uma lista que não está ordenada?

- **Resposta esperada:** o resultado é **indefinido**: pode devolver um índice negativo para um elemento que existe ou um índice qualquer. A busca binária pressupõe a ordenação para descartar metade da lista a cada passo.
- **Contraexemplo:** em `[7.5, 9.0, 4.5, 3.0]`, a busca olha o meio, compara e descarta a metade onde o 3.0 está.
- **Pergunta parecida:** com repetidos, qual índice `binarySearch` devolve? (Qualquer uma das ocorrências; não é garantido que seja a primeira.)
- **Complemento:** se a lista foi ordenada com um `Comparator`, a busca deve receber o mesmo `Comparator`.

### Pergunta 10: `Collections.unmodifiableList` vs `List.copyOf`

> Qual a diferença entre `Collections.unmodifiableList(base)` e `List.copyOf(base)`?

- **Resposta esperada:** `unmodifiableList` é uma **visão**: bloqueia alterações feitas por ela, mas reflete as mudanças feitas na `base`. `copyOf` é uma **cópia imutável**, independente da `base`.
- **Contraexemplo:** depois de `base.add("C")`, a visão mostrou `[A, B, C]` e a cópia continuou `[A, B]` (Parte 11).
- **Pergunta parecida:** em um getter que devolve a lista interna de uma classe, qual das duas usar? (`unmodifiableList` se o chamador deve ver as atualizações; `copyOf` para um retrato fixo.)
- **Complemento:** `copyOf` rejeita `null` nos elementos; `unmodifiableList` aceita o que a base aceitar.

### Pergunta 11: `List.of`, `Set.of`, `Map.of`

> O que acontece em `List.of("a").add("b")`, em `Set.of("x", "x")` e em `Map.of("k", null)`?

- **Resposta esperada:** `UnsupportedOperationException` (imutável); `IllegalArgumentException` (duplicado na criação); `NullPointerException` (não aceita `null`).
- **Contraexemplo:** a saída da Parte 11 mostra as três exceções.
- **Pergunta parecida:** como obter uma lista editável a partir de `List.of("a")`? (`new ArrayList<>(List.of("a"))`.)
- **Complemento:** a ordem de iteração de `Set.of` e `Map.of` muda entre execuções da JVM, de propósito.

### Pergunta 12: `PriorityQueue`

> Por que `System.out.println(filaDePrioridade)` não mostra os elementos em ordem de prioridade?

- **Resposta esperada:** porque o `toString` usa o iterador, que percorre o array do heap; o heap só garante que a cabeça é o menor elemento.
- **Contraexemplo:** `[10, 20, 40, 50, 30]` na iteração e `10 20 30 40 50` com `poll()` (Parte 12).
- **Pergunta parecida:** como listar em ordem de prioridade sem esvaziar a fila? (Copiar para uma `ArrayList` e ordenar com a mesma regra.)
- **Complemento:** `PriorityQueue` não é estável; para empates em ordem de chegada, acrescente um número sequencial à comparação.

---

## Fechamento do roteiro

| Parte | Ideia central |
|---|---|
| 1. Visão geral | Interfaces (contrato), implementações (estrutura) e algoritmos; declare pela interface |
| 2. Interfaces | `List` posição, `Set` unicidade, `Queue`/`Deque` pontas, `Map` pares; `Sequenced*` no Java 21 |
| 3. Ordem x ordenação | Ordem vem da história; ordenação vem da comparação; `Hash*` não garante nenhuma |
| 4. Escolha | Formato dos dados, depois ordem, depois desempenho |
| 5. Listas | `ArrayList` é o padrão; `LinkedList` só ganha nas pontas ou com iterador posicionado |
| 6. Filas | `ArrayDeque` para FIFO e LIFO; `PriorityQueue` garante só a cabeça |
| 7. Set | `Hash*` usa `hashCode`+`equals`; `TreeSet` usa a comparação, que define o duplicado |
| 8. Map | Chave única; `HashMap`, `LinkedHashMap` e `TreeMap` diferem na ordem e no custo |
| 9. Contratos | `equals` e `hashCode` juntos; comparação coerente; nada de alterar chaves |
| 10. `Collections` | Algoritmos prontos, wrappers como visões, operações opcionais |
| 11. Fábricas | `List.of`/`Set.of`/`Map.of` imutáveis, sem `null`, sem duplicados |
| 12. Erros comuns | Iteração com remoção, ordem presumida, chaves mutáveis, comparadores incompletos, `null` |

O fio condutor é que **cada coleção é um contrato com três cláusulas**: o que conta como duplicado, que ordem a iteração segue e o que é permitido inserir. Quase todos os erros mostrados neste roteiro, do `HashSet` com dois pontos "iguais" ao `TreeSet` que descarta um livro, são situações em que o programador presumiu uma cláusula que a estrutura não oferece.

---

## Referências

- ORACLE. *Collections Framework Overview* (Java SE 21). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-overview.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-overview.html)
- ORACLE. *Outline of the Collections Framework* (Java SE 21). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-reference.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-reference.html)
- ORACLE. *Java Collections Framework* (Java SE 21). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-index.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-index.html)
- ORACLE. *Java SE 21 API: java.util.Collections*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html)
- ORACLE. *Java SE 21 API: java.lang.Object* (contratos de `equals` e `hashCode`). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html)
- ORACLE. *Java SE 21 API: java.lang.Comparable*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html)
- ORACLE. *The Java Tutorials: Collections*. Disponível em: [https://docs.oracle.com/javase/tutorial/collections/index.html](https://docs.oracle.com/javase/tutorial/collections/index.html)
- OPENJDK. *JEP 269: Convenience Factory Methods for Collections*. Disponível em: [https://openjdk.org/jeps/269](https://openjdk.org/jeps/269)
- OPENJDK. *JEP 431: Sequenced Collections*. Disponível em: [https://openjdk.org/jeps/431](https://openjdk.org/jeps/431)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Itens 10 e 11 (`equals` e `hashCode`), 14 (`Comparable`), 54 (devolver coleções vazias em vez de `null`) e 64 (referenciar objetos por suas interfaces).
- DEITEL, P.; DEITEL, H. *Java: How to Program, Early Objects*. 11. ed. Hoboken: Pearson, 2018. Cap. 16 (Generic Collections).
- SCHILDT, H. *Java: The Complete Reference*. 12. ed. New York: McGraw-Hill, 2021. Capítulo *java.util Part 1: The Collections Framework*.
- CORMEN, T. H. et al. *Introduction to Algorithms*. 4. ed. Cambridge: MIT Press, 2022. Cap. 6 (Heapsort, heaps binários), 11 (Hash Tables) e 13 (Red-Black Trees).
- SEDGEWICK, R.; WAYNE, K. *Algorithms*. 4. ed. Boston: Addison-Wesley, 2011. Cap. 2.4 (Priority Queues) e 3 (Searching: árvores balanceadas e tabelas hash).
