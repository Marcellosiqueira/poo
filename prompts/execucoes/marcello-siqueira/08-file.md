# Execução do prompt 08-file

Execução de /prompts/08-file.md com o contexto de /prompts/_context.md

Aluno: Marcello Siqueira

---

## Sobre os exemplos

Todos os programas completos deste roteiro foram compilados com `javac -encoding UTF-8` e executados com Java 21, cada um em um diretório vazio, usando somente caminhos relativos (`dados.txt`, `data/...`). As saídas mostradas são as obtidas nessa execução, feita em Windows. Por isso:

- os caminhos aparecem com `\` como separador. Em Linux e macOS, o mesmo programa imprime `/`;
- a quebra de linha gravada por `Files.write`, `BufferedWriter.newLine()` e `%n` ocupa 2 bytes (`\r\n`). Em Linux e macOS ocupa 1 byte (`\n`), e os tamanhos de arquivo indicados nos pontos sinalizados ficam menores.

No Windows, para a acentuação aparecer corretamente no console, execute com `java -Dstdout.encoding=UTF-8 NomeDaClasse`.

---

## 1. Criação e Escrita em Arquivos de Texto com `java.nio`

### 1. O que é o pacote `java.nio` e como usá-lo para criar um arquivo de texto

`java.nio` (*New Input/Output*) é o conjunto de pacotes de E/S introduzido no Java 1.4 (JSR 51) para complementar o `java.io` original. Ele trouxe três abstrações:

| Abstração | Pacote | Papel |
|---|---|---|
| **Buffer** | `java.nio` | Bloco de memória com posição, limite e capacidade, usado para transferir dados (`ByteBuffer`, `CharBuffer`...) |
| **Channel** | `java.nio.channels` | Conexão com uma origem ou destino de dados (arquivo, socket) que lê e escreve **em buffers** |
| **Charset** | `java.nio.charset` | Conversão entre bytes e caracteres (`UTF-8`, `ISO-8859-1`...) |

No Java 7, a JSR 203, conhecida como **NIO.2**, acrescentou o pacote **`java.nio.file`**, que é o que se usa hoje para trabalhar com arquivos e diretórios. Quando se fala em "criar um arquivo com NIO", na prática se fala de duas peças desse pacote:

- **`Path`**: representa o caminho do arquivo;
- **`Files`**: classe utilitária com métodos `static` que executam as operações (criar, ler, gravar, copiar, apagar).

O fluxo mínimo para criar um arquivo de texto é: construir o `Path`, chamar um método de escrita de `Files` e tratar a `IOException`, que é **checada**.

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Cria um arquivo de texto com a API java.nio.file e lê o conteúdo de volta.
 */
public class PrimeiroArquivo {

    public static void main(String[] args) {
        // Path descreve O CAMINHO; ainda não existe nada no disco
        Path arquivo = Path.of("saudacao.txt");

        try {
            // Files executa a OPERAÇÃO: cria o arquivo (ou trunca, se já existir) e grava o texto
            Files.writeString(arquivo, "Olá, NIO!\nSegunda linha do arquivo.\n");

            System.out.println("Arquivo existe? " + Files.exists(arquivo));
            System.out.println("Tamanho em bytes: " + Files.size(arquivo));
            System.out.println("Conteúdo:");
            System.out.print(Files.readString(arquivo));
        } catch (IOException e) {
            // Disco cheio, falta de permissão, caminho inválido...
            System.out.println("Falha de E/S: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Arquivo existe? true
Tamanho em bytes: 37
Conteúdo:
Olá, NIO!
Segunda linha do arquivo.
```

Pontos a observar:

1. `Path.of("saudacao.txt")` é relativo: o arquivo é criado no **diretório de trabalho** (*working directory*), que é o diretório de onde o comando `java` foi executado, e não onde está o `.java` ou o `.class`.
2. `Files.writeString` cria o arquivo se ele não existir e **substitui** o conteúdo se existir. O item 8 detalha esse comportamento.
3. O texto é gravado em **UTF-8** por padrão. Por isso "Olá" ocupa 4 bytes (o `á` usa 2), e o arquivo tem 37 bytes para 36 caracteres.
4. `IOException` é checada: o compilador obriga a tratá-la ou declará-la, como visto no tema de exceções.

### 2. As classes `Path` e `Files`

**`Path`** é uma **interface** que representa um caminho no sistema de arquivos: uma sequência de nomes (diretórios e, por último, o arquivo), opcionalmente precedida de uma raiz (`C:\` no Windows, `/` no Linux). Um objeto `Path`:

- é **imutável**: métodos como `resolve` e `normalize` devolvem um **novo** `Path`;
- é **apenas descritivo**: criar um `Path` **não acessa o disco**, não verifica se o arquivo existe e não cria nada;
- é obtido com `Path.of(...)` (Java 11+) ou `Paths.get(...)` (Java 7+, equivalente).

**`Files`** é uma classe **final**, com construtor privado e somente métodos `static`. Ela é quem **consulta e altera** o sistema de arquivos. Todos os seus métodos recebem um ou mais `Path` como argumento.

A relação entre as duas é de **divisão de responsabilidades**: `Path` responde "qual arquivo?", `Files` responde "o que fazer com ele?". É a mesma ideia de separar dado de comportamento que aparece em classes de serviço sem estado. Compare com o `java.io.File` antigo, em que um único objeto acumulava as duas funções.

```java
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Mostra que um Path é apenas uma descrição de caminho:
 * criar o objeto não toca o disco. Quem consulta o disco é a classe Files.
 */
public class ExemploPath {

    public static void main(String[] args) {
        Path caminho = Path.of("relatorios", "2026", "vendas.txt");

        // Nenhuma exceção aqui, mesmo que nada disso exista
        System.out.println("Path criado: " + caminho);
        System.out.println("Nome do arquivo: " + caminho.getFileName());
        System.out.println("Diretório pai: " + caminho.getParent());

        // Agora sim o sistema de arquivos é consultado
        System.out.println("Existe no disco? " + Files.exists(caminho));
        System.out.println("É diretório? " + Files.isDirectory(caminho.getParent()));
    }
}
```

**Saída:**

```
Path criado: relatorios\2026\vendas.txt
Nome do arquivo: vendas.txt
Diretório pai: relatorios\2026
Existe no disco? false
É diretório? false
```

Nenhuma linha lançou exceção, embora `relatorios\2026\vendas.txt` não exista: até a chamada `Files.exists`, o programa só manipulou texto estruturado. Esse é um mal-entendido frequente: **ter um `Path` não significa ter um arquivo**.

### 3. Principais métodos de `Path` e `Files`

#### Métodos de `Path` (não acessam o disco)

| Método | Retorno | O que faz |
|---|---|---|
| `Path.of(String primeiro, String... resto)` | `Path` | Cria um caminho juntando as partes com o separador do sistema |
| `getFileName()` | `Path` | Último elemento do caminho |
| `getParent()` | `Path` | Caminho sem o último elemento, ou `null` se não houver |
| `getRoot()` | `Path` | Raiz (`C:\`, `/`), ou `null` em caminho relativo |
| `getNameCount()` / `getName(int)` | `int` / `Path` | Quantidade de elementos e o elemento na posição informada (base 0) |
| `isAbsolute()` | `boolean` | Se o caminho começa na raiz |
| `toAbsolutePath()` | `Path` | Caminho absoluto, a partir do diretório de trabalho |
| `normalize()` | `Path` | Remove elementos redundantes como `.` e `diretorio/..` |
| `resolve(String)` | `Path` | Junta um caminho relativo ao final deste |
| `resolveSibling(String)` | `Path` | Troca o último elemento |
| `relativize(Path)` | `Path` | Caminho relativo que leva deste até o outro |
| `startsWith` / `endsWith` | `boolean` | Compara **elementos** do caminho, não caracteres |
| `toFile()` | `File` | Converte para `java.io.File` |

```java
import java.nio.file.Path;

/**
 * Principais métodos da interface Path. Nenhum deles acessa o disco:
 * todos trabalham só com a estrutura do caminho.
 */
public class MetodosPath {

    public static void main(String[] args) {
        Path base = Path.of("data");
        Path relatorio = Path.of("data", "relatorios", "..", "vendas", "janeiro.csv");

        System.out.println("toString():      " + relatorio);
        System.out.println("getFileName():   " + relatorio.getFileName());
        System.out.println("getParent():     " + relatorio.getParent());
        System.out.println("getNameCount():  " + relatorio.getNameCount());
        System.out.println("getName(1):      " + relatorio.getName(1));
        System.out.println("isAbsolute():    " + relatorio.isAbsolute());
        System.out.println("normalize():     " + relatorio.normalize());

        // resolve: junta um caminho relativo ao final de outro
        Path backup = base.resolve("backup").resolve("janeiro.csv");
        System.out.println("resolve():       " + backup);

        // resolveSibling: troca o último elemento (útil para renomear)
        System.out.println("resolveSibling(): " + backup.resolveSibling("fevereiro.csv"));

        // relativize: o caminho para ir de um ponto a outro
        Path vendas = Path.of("data", "vendas");
        System.out.println("relativize():    " + vendas.relativize(backup));

        // startsWith e endsWith comparam elementos do caminho, não caracteres
        System.out.println("startsWith(data): " + backup.startsWith("data"));
        System.out.println("startsWith(dat):  " + backup.startsWith("dat"));
        System.out.println("endsWith(janeiro.csv): " + backup.endsWith("janeiro.csv"));
    }
}
```

**Saída:**

```
toString():      data\relatorios\..\vendas\janeiro.csv
getFileName():   janeiro.csv
getParent():     data\relatorios\..\vendas
getNameCount():  5
getName(1):      relatorios
isAbsolute():    false
normalize():     data\vendas\janeiro.csv
resolve():       data\backup\janeiro.csv
resolveSibling(): data\backup\fevereiro.csv
relativize():    ..\backup\janeiro.csv
startsWith(data): true
startsWith(dat):  false
endsWith(janeiro.csv): true
```

Destaques:

- `normalize()` resolveu `relatorios\..` puramente no texto: não verificou se `relatorios` existe.
- `startsWith("dat")` deu `false` porque a comparação é por **elemento**: `data` é um elemento e `dat` não é igual a ele. Usar `toString().startsWith(...)` daria `true` e seria um bug.
- `relativize` respondeu "para ir de `data\vendas` até `data\backup\janeiro.csv`, suba um nível e desça por `backup`".

#### Métodos de `Files` (acessam o disco)

| Categoria | Métodos | Observação |
|---|---|---|
| Verificação | `exists`, `notExists`, `isRegularFile`, `isDirectory`, `isReadable`, `isWritable`, `isHidden`, `isSameFile` | Não lançam exceção (exceto `isHidden` e `isSameFile`) |
| Atributos | `size`, `getLastModifiedTime`, `getOwner`, `readAttributes` | Lançam `IOException` |
| Criação | `createFile`, `createDirectory`, `createDirectories`, `createTempFile` | `createFile` e `createDirectory` falham se já existir |
| Escrita | `writeString`, `write(Path, byte[])`, `write(Path, Iterable)`, `newBufferedWriter`, `newOutputStream` | Por padrão criam ou truncam o arquivo |
| Leitura | `readString`, `readAllLines`, `readAllBytes`, `newBufferedReader`, `newInputStream`, `lines` | `readString`/`readAllLines` carregam tudo na memória |
| Listagem | `newDirectoryStream`, `list`, `walk`, `find` | `newDirectoryStream` é o tema da seção 2 |
| Manutenção | `copy`, `move`, `delete`, `deleteIfExists` | Tema da seção 3 |

Os métodos de escrita aceitam opções do enum `StandardOpenOption`, que controlam **como** o arquivo é aberto:

| Opção | Efeito |
|---|---|
| `CREATE` | Cria se não existir |
| `CREATE_NEW` | Cria; falha com `FileAlreadyExistsException` se já existir |
| `TRUNCATE_EXISTING` | Zera o conteúdo antes de escrever |
| `APPEND` | Escreve no fim do conteúdo existente |
| `WRITE` / `READ` | Abre para escrita / leitura |

### 4. O papel da classe `Files` e os problemas que ela resolve

`Files` concentra **todas as operações** sobre arquivos e diretórios em um único ponto, com uma assinatura consistente: recebe `Path`, sinaliza falha por **exceção específica**. Os problemas que ela resolve em relação ao `java.io.File`:

1. **Falha silenciosa.** Em `java.io.File`, `delete()`, `mkdir()`, `renameTo()` e `createNewFile()` devolvem `boolean`. Quando devolvem `false`, não há como saber se o arquivo não existia, se faltou permissão ou se ele estava em uso. Em `Files`, cada causa tem uma exceção própria.
2. **Operações ausentes.** `java.io.File` não sabe copiar arquivo. Era preciso abrir dois streams e copiar bytes num laço. `Files.copy` faz isso em uma linha.
3. **Metadados limitados.** `File` não lê permissões POSIX, dono, data de criação nem atributos estendidos. `Files.readAttributes` lê.
4. **Links simbólicos.** `File` não os distingue de arquivos comuns. `Files.isSymbolicLink`, `createSymbolicLink` e a opção `NOFOLLOW_LINKS` tratam o caso.
5. **Listagem custosa.** `File.listFiles()` monta um array com todo o diretório de uma vez e devolve `null` em caso de erro. `Files.newDirectoryStream` entrega as entradas sob demanda e lança exceção.
6. **Codificação implícita.** `FileReader` e `FileWriter`, até o Java 10, usavam sempre o charset padrão da máquina, o que fazia o mesmo programa ler acentos certo numa máquina e errado em outra. Os métodos de `Files` usam UTF-8 por padrão e aceitam um `Charset` explícito.

O programa a seguir mostra o primeiro problema na prática:

```java
import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Compara a forma como java.io.File e java.nio.file.Files informam uma falha.
 */
public class ComparaDelete {

    public static void main(String[] args) {
        // java.io: a falha vira um boolean, sem dizer o motivo
        File antigo = new File("nao-existe.txt");
        boolean apagou = antigo.delete();
        System.out.println("File.delete() retornou: " + apagou);

        // java.nio: a falha vira uma exceção com tipo e mensagem
        Path novo = Path.of("nao-existe.txt");
        try {
            Files.delete(novo);
        } catch (IOException e) {
            System.out.println("Files.delete() lançou: " + e.getClass().getName());
            System.out.println("Mensagem: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
File.delete() retornou: false
Files.delete() lançou: java.nio.file.NoSuchFileException
Mensagem: nao-existe.txt
```

O `false` de `File.delete()` não diz nada. A `NoSuchFileException` diz o tipo do problema e o arquivo envolvido, e pode ser capturada separadamente de uma `AccessDeniedException`.

### 5. `File` (java.io) versus `Path`/`Files` (java.nio)

| Aspecto | `java.io.File` | `java.nio.file.Path` + `Files` |
|---|---|---|
| Desde | Java 1.0 | Java 7 |
| Modelo | Um objeto que descreve **e** opera | `Path` descreve, `Files` opera |
| Sinalização de erro | `boolean` ou `null` | Exceções específicas (`NoSuchFileException`, `AccessDeniedException`...) |
| Copiar e mover | Não copia; `renameTo` com comportamento dependente do sistema | `copy`, `move`, com opções (`REPLACE_EXISTING`, `ATOMIC_MOVE`) |
| Atributos | Tamanho, data de modificação, permissões básicas | Conjunto completo, incluindo POSIX e DOS |
| Links simbólicos | Sem suporte | Suporte completo |
| Leitura e escrita de texto | Depende de `FileReader`, `FileWriter` | `readString`, `writeString`, `newBufferedReader`... com charset |
| Monitorar mudanças | Não existe | `WatchService` |
| Outros sistemas de arquivos | Só o padrão | `FileSystem` plugável, por exemplo para ler dentro de um `.zip` |

**Vantagens do NIO.2:** diagnóstico de erro preciso, menos código para operações comuns, controle de charset e de opções de abertura, recursos que o `java.io` não tem.

**Limitações do NIO.2:** mais tipos para aprender (`Path`, `Files`, `StandardOpenOption`, `StandardCopyOption`); várias APIs antigas, de bibliotecas e frameworks, ainda recebem `File`.

**Casos de uso de `File` hoje:** integração com APIs que só aceitam `File` (componentes Swing como `JFileChooser`, bibliotecas antigas) e manutenção de código legado. Para código novo, use `Path` e `Files`. A conversão entre os dois mundos é direta:

```java
import java.io.File;
import java.nio.file.Path;

/**
 * Converte entre java.io.File e java.nio.file.Path, para integrar código antigo e novo.
 */
public class ConversaoFilePath {

    public static void main(String[] args) {
        File legado = new File("data", "clientes.csv");

        // File -> Path: para usar os métodos de Files em código antigo
        Path moderno = legado.toPath();
        System.out.println("Path:  " + moderno + " (nome: " + moderno.getFileName() + ")");

        // Path -> File: para chamar uma API antiga que só aceita File
        File deVolta = moderno.toFile();
        System.out.println("File:  " + deVolta + " (nome: " + deVolta.getName() + ")");
    }
}
```

**Saída:**

```
Path:  data\clientes.csv (nome: clientes.csv)
File:  data\clientes.csv (nome: clientes.csv)
```

Os streams de `java.io` (`InputStream`, `OutputStream`, `Reader`, `Writer`) **não** ficaram obsoletos: o NIO.2 os usa. `Files.newBufferedReader` devolve um `java.io.BufferedReader`, e as classes `DataOutputStream` e `ObjectOutputStream`, das seções 5 e 8, continuam sendo o caminho para binário estruturado e serialização. O que foi substituído é a classe `File`.

### 6. Nome, tamanho e permissões de leitura e escrita

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Exibe nome, tamanho e permissões de leitura e escrita de um arquivo.
 * O caminho pode ser passado como argumento; o padrão é "relatorio.txt".
 */
public class InfoArquivo {

    public static void main(String[] args) {
        Path arquivo = Path.of(args.length > 0 ? args[0] : "relatorio.txt");

        try {
            // Garante que o exemplo tenha um arquivo para inspecionar
            if (Files.notExists(arquivo)) {
                Files.writeString(arquivo, "Relatório mensal de vendas\n");
                System.out.println("(arquivo de exemplo criado)");
            }

            exibirInformacoes(arquivo);
        } catch (IOException e) {
            System.out.println("Não foi possível ler os atributos: " + e.getMessage());
        }
    }

    private static void exibirInformacoes(Path arquivo) throws IOException {
        System.out.println("Nome:          " + arquivo.getFileName());
        System.out.println("Tamanho:       " + Files.size(arquivo) + " bytes");  // lança IOException
        System.out.println("Legível:       " + Files.isReadable(arquivo));
        System.out.println("Gravável:      " + Files.isWritable(arquivo));
        System.out.println("Arquivo comum: " + Files.isRegularFile(arquivo));
        System.out.println("Diretório:     " + Files.isDirectory(arquivo));
    }
}
```

**Saída:**

```
(arquivo de exemplo criado)
Nome:          relatorio.txt
Tamanho:       28 bytes
Legível:       true
Gravável:      true
Arquivo comum: true
Diretório:     false
```

Explicação por blocos:

- `args.length > 0 ? args[0] : "relatorio.txt"` permite inspecionar qualquer arquivo pela linha de comando, por exemplo `java InfoArquivo dados.txt`.
- `getFileName()` vem de `Path` e não acessa o disco. Os demais vêm de `Files` e acessam.
- `Files.size` lança `IOException`, por isso `exibirInformacoes` declara `throws IOException` e quem decide a reação é o `main`. Já `isReadable`, `isWritable`, `isRegularFile` e `isDirectory` **não lançam**: devolvem `false` quando o arquivo não existe ou não pode ser consultado.

**Erro comum:** usar `isReadable` como garantia. Entre o teste e a leitura, outro processo pode apagar o arquivo ou mudar a permissão. Esse intervalo é chamado de condição de corrida *TOCTOU* (*time of check to time of use*). O teste serve para mensagens amigáveis; a leitura em si continua precisando de `try`/`catch`.

### 7. Criar `dados.txt` e gravar três linhas

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

/**
 * Cria o arquivo dados.txt e grava três linhas de texto.
 */
public class GravarDados {

    public static void main(String[] args) {
        Path arquivo = Path.of("dados.txt");
        List<String> linhas = List.of(
                "Ana;21;Engenharia de Software",
                "Bruno;19;Ciência da Computação",
                "Carla;23;Engenharia de Software");

        try {
            // Sem opções: CREATE + TRUNCATE_EXISTING + WRITE
            Files.write(arquivo, linhas);
            System.out.println("Gravadas " + linhas.size() + " linhas em " + arquivo);

            // Confere o que ficou no disco
            List<String> lidas = Files.readAllLines(arquivo);
            for (int i = 0; i < lidas.size(); i++) {
                System.out.println((i + 1) + ": " + lidas.get(i));
            }
            System.out.println("Tamanho: " + Files.size(arquivo) + " bytes");
        } catch (IOException e) {
            System.out.println("Erro ao gravar " + arquivo + ": " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Gravadas 3 linhas em dados.txt
1: Ana;21;Engenharia de Software
2: Bruno;19;Ciência da Computação
3: Carla;23;Engenharia de Software
Tamanho: 99 bytes
```

- `Files.write(Path, Iterable)` grava cada elemento da lista seguido do separador de linha do sistema, em UTF-8.
- `Files.readAllLines` devolve uma `List<String>` sem os separadores, usada aqui para conferir o resultado.
- Os 99 bytes se explicam assim: 93 bytes de texto (`ê`, `ç` e `ã` ocupam 2 bytes cada em UTF-8) mais 3 quebras de linha de 2 bytes no Windows. Em Linux, o mesmo arquivo tem 96 bytes.

### 8. Executar o programa duas vezes

Segunda execução de `GravarDados`, no mesmo diretório:

```
Gravadas 3 linhas em dados.txt
1: Ana;21;Engenharia de Software
2: Bruno;19;Ciência da Computação
3: Carla;23;Engenharia de Software
Tamanho: 99 bytes
```

A saída é idêntica, e o arquivo continua com **3 linhas e 99 bytes**, não 6 linhas. O conteúdo anterior foi **sobrescrito**. Quando nenhuma `StandardOpenOption` é informada, `Files.write` e `Files.writeString` usam `CREATE`, `TRUNCATE_EXISTING` e `WRITE`: o arquivo é criado se não existir e **zerado** se existir, antes de receber o novo conteúdo.

Há três alternativas, conforme a intenção:

| Intenção | Opções |
|---|---|
| Substituir sempre (padrão) | nenhuma, ou `CREATE, TRUNCATE_EXISTING, WRITE` |
| Acrescentar ao fim | `CREATE, APPEND` (exemplo no item 11) |
| Nunca sobrescrever | `CREATE_NEW` |

Com `CREATE_NEW`, a segunda execução é recusada:

```java
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;

/**
 * Grava dados.txt apenas se ele ainda não existir (CREATE_NEW).
 */
public class GravarDadosSemSobrescrever {

    public static void main(String[] args) {
        Path arquivo = Path.of("dados.txt");
        List<String> linhas = List.of("linha 1", "linha 2", "linha 3");

        try {
            Files.write(arquivo, linhas, StandardOpenOption.CREATE_NEW);
            System.out.println("Arquivo criado com " + linhas.size() + " linhas.");
        } catch (FileAlreadyExistsException e) {
            // Subclasse de IOException: capturada antes da superclasse
            System.out.println("Já existe um " + e.getFile() + ". Nada foi alterado.");
        } catch (IOException e) {
            System.out.println("Erro de E/S: " + e.getMessage());
        }
    }
}
```

**Primeira execução** em diretório vazio:

```
Arquivo criado com 3 linhas.
```

**Segunda execução:**

```
Já existe um dados.txt. Nada foi alterado.
```

A verificação de existência e a criação acontecem numa **única operação atômica** do sistema operacional. Fazer `if (Files.notExists(arquivo))` seguido de `Files.write` tem o problema TOCTOU do item 6: dois processos podem passar pelo `if` ao mesmo tempo.

### 9. A importância da API NIO.2 (Java 7)

Antes do Java 7, manipular arquivos em Java exigia a classe `File`, com os problemas do item 4, ou bibliotecas externas como o Apache Commons IO. A NIO.2 (JSR 203, lançada em 2011 com o Java 7) modernizou a área em cinco frentes:

1. **Modelo de caminho abstrato.** `Path` e `FileSystem` separam o caminho do sistema de arquivos concreto. O mesmo código funciona no disco local e dentro de um arquivo `.zip` aberto com `FileSystems.newFileSystem`.
2. **Erros como exceções tipadas.** `NoSuchFileException`, `FileAlreadyExistsException`, `DirectoryNotEmptyException`, `AccessDeniedException`, todas subclasses de `FileSystemException`, que é subclasse de `IOException`.
3. **Operações completas.** Cópia, movimentação atômica, links simbólicos e atributos por plataforma (`PosixFileAttributes`, `DosFileAttributes`).
4. **Percorrer e observar diretórios.** `DirectoryStream`, `Files.walkFileTree` (com o padrão de projeto *Visitor* via `FileVisitor`) e `WatchService`, que avisa quando arquivos são criados, alterados ou apagados.
5. **E/S assíncrona.** `AsynchronousFileChannel` e `AsynchronousSocketChannel` (item 10).

As versões seguintes continuaram a evolução na mesma linha: Java 8 trouxe `Files.lines`, `Files.list` e `Files.walk`, integrados com streams; Java 11 trouxe `Files.readString`, `Files.writeString` e `Path.of`; Java 18 (JEP 400) tornou o UTF-8 o charset padrão da plataforma, eliminando a diferença de acentuação entre máquinas.

### 10. Operações síncronas e assíncronas

**Operação síncrona** (ou bloqueante): a thread que chama o método **espera** a operação terminar. Quando `Files.readString` retorna, o conteúdo está pronto. É o modelo de quase todos os métodos de `Files` e dos streams de `java.io`.

**Operação assíncrona**: a chamada **agenda** a operação e retorna imediatamente. O resultado chega depois, por um de dois mecanismos:

- um `Future<Integer>`, que o chamador consulta com `isDone()` ou espera com `get()`;
- um `CompletionHandler`, objeto cujo método `completed` é chamado por outra thread quando a operação termina.

No NIO.2, a classe para arquivos é `AsynchronousFileChannel`. Dependendo do sistema operacional, a implementação usa E/S assíncrona nativa ou um pool de threads interno.

```java
import java.io.IOException;
import java.nio.ByteBuffer;
import java.nio.channels.AsynchronousFileChannel;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.Future;

/**
 * Compara uma leitura síncrona (Files.readString) com uma assíncrona
 * (AsynchronousFileChannel), em que a chamada devolve um Future imediatamente.
 */
public class LeituraAssincrona {

    public static void main(String[] args) throws IOException, InterruptedException, ExecutionException {
        Path arquivo = Path.of("mensagem.txt");
        Files.writeString(arquivo, "Conteúdo lido de forma assíncrona.");

        // 1) Síncrono: a thread main fica parada até a leitura terminar
        String texto = Files.readString(arquivo);
        System.out.println("[síncrono] " + texto);

        // 2) Assíncrono: read() agenda a operação e devolve na hora
        try (AsynchronousFileChannel canal =
                     AsynchronousFileChannel.open(arquivo, StandardOpenOption.READ)) {

            ByteBuffer buffer = ByteBuffer.allocate((int) Files.size(arquivo));
            Future<Integer> resultado = canal.read(buffer, 0);   // posição 0 do arquivo

            // Enquanto o sistema operacional lê o arquivo, a main segue executando
            System.out.println("[assíncrono] read() devolveu o controle antes de a leitura terminar");

            int bytesLidos = resultado.get();                     // bloqueia só se ainda não terminou
            buffer.flip();                                        // prepara o buffer para leitura
            String lido = StandardCharsets.UTF_8.decode(buffer).toString();
            System.out.println("[assíncrono] " + bytesLidos + " bytes: " + lido);
        }
    }
}
```

**Saída:**

```
[síncrono] Conteúdo lido de forma assíncrona.
[assíncrono] read() devolveu o controle antes de a leitura terminar
[assíncrono] 36 bytes: Conteúdo lido de forma assíncrona.
```

Pontos importantes:

- `canal.read(buffer, 0)` retorna um `Future` **antes** de os dados estarem no buffer. A linha que imprime "read() devolveu o controle" executa enquanto a leitura ainda pode estar em andamento.
- `resultado.get()` é o ponto de sincronização: devolve o número de bytes lidos (36 bytes para 34 caracteres, porque `ú` e `í` ocupam 2 bytes cada) e bloqueia se a leitura ainda não terminou.
- `buffer.flip()` troca o buffer do modo escrita para o modo leitura (limite = posição atual, posição = 0). Esquecer o `flip` faz o `decode` ler a parte vazia do buffer.
- O `main` declara `throws ... ExecutionException` porque `get()` embrulha numa `ExecutionException` qualquer falha ocorrida na outra thread. A causa original fica em `getCause()`, o mesmo mecanismo de encadeamento visto em exceções.

**Quando usar cada uma:**

| Situação | Modelo |
|---|---|
| Programa de console, leitura de configuração, relatório | Síncrono: mais simples e suficiente |
| Servidor que atende muitas requisições e não pode deixar threads paradas esperando disco ou rede | Assíncrono |
| Interface gráfica que não pode congelar durante uma leitura longa | Assíncrono, ou síncrono numa thread separada |

Não confunda com o NIO original do Java 1.4: lá, canais de **socket** podiam operar em modo **não bloqueante** com um `Selector`, mas `FileChannel` nunca foi não bloqueante. Para arquivos, a alternativa ao bloqueio veio só com a NIO.2.

### 11. Exemplos das operações de `Files`

#### Criação e deleção com `Files.createFile()` e `Files.delete()`

```java
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;

/**
 * Files.createFile e Files.delete, incluindo as exceções de cada um.
 */
public class CriarDeletar {

    public static void main(String[] args) {
        Path arquivo = Path.of("temporario.txt");

        try {
            Files.createFile(arquivo);                    // cria vazio; falha se já existir
            System.out.println("Criado: " + arquivo + " (" + Files.size(arquivo) + " bytes)");

            Files.createFile(arquivo);                    // segunda vez: FileAlreadyExistsException
        } catch (FileAlreadyExistsException e) {
            System.out.println("createFile recusou: " + e.getFile() + " já existe");
        } catch (IOException e) {
            System.out.println("Erro: " + e);
        }

        try {
            Files.delete(arquivo);                        // apaga; falha se não existir
            System.out.println("Apagado: " + arquivo);

            Files.delete(arquivo);                        // segunda vez: NoSuchFileException
        } catch (NoSuchFileException e) {
            System.out.println("delete recusou: " + e.getFile() + " não existe");
        } catch (IOException e) {
            System.out.println("Erro: " + e);
        }

        try {
            // deleteIfExists não lança exceção quando o arquivo não existe
            boolean apagou = Files.deleteIfExists(arquivo);
            System.out.println("deleteIfExists retornou " + apagou);
        } catch (IOException e) {
            System.out.println("Erro: " + e);
        }
    }
}
```

**Saída:**

```
Criado: temporario.txt (0 bytes)
createFile recusou: temporario.txt já existe
Apagado: temporario.txt
delete recusou: temporario.txt não existe
deleteIfExists retornou false
```

`createFile` e `delete` são **estritos**: falham se o estado não for o esperado. `deleteIfExists` é **tolerante** e informa o resultado pelo `boolean`. Escolha conforme a regra de negócio: se o arquivo **deveria** existir e não existe, isso é um problema a ser relatado, e `delete` é o correto.

#### Leitura e escrita com `readString`, `write`, `newBufferedReader` e `newBufferedWriter`

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Locale;

/**
 * Quatro formas de ler e escrever texto com a classe Files.
 */
public class LeituraEscrita {

    public static void main(String[] args) {
        Path disciplinas = Path.of("disciplinas.txt");
        Path notas = Path.of("notas.txt");

        try {
            // 1) Files.write: grava uma lista de linhas de uma vez
            Files.write(disciplinas, List.of("POO", "Banco de Dados", "Estruturas de Dados"));

            // 2) Files.readString: lê o arquivo inteiro numa única String
            String conteudo = Files.readString(disciplinas);
            System.out.println("readString leu " + conteudo.length() + " caracteres:");
            System.out.print(conteudo);

            // 3) newBufferedWriter: escrita em partes, com buffer e charset explícito
            try (BufferedWriter escritor = Files.newBufferedWriter(notas, StandardCharsets.UTF_8)) {
                escritor.write("Ana;9.5");
                escritor.newLine();                       // separador de linha do sistema
                escritor.write("Bruno;7.0");
                escritor.newLine();
                escritor.write("Carla;8.25");
                escritor.newLine();
            }                                             // close() descarrega o buffer no disco

            // 4) newBufferedReader: leitura linha a linha, sem carregar o arquivo todo
            System.out.println("newBufferedReader, linha a linha:");
            try (BufferedReader leitor = Files.newBufferedReader(notas, StandardCharsets.UTF_8)) {
                String linha;
                while ((linha = leitor.readLine()) != null) {     // null indica fim do arquivo
                    String[] partes = linha.split(";");
                    System.out.printf(Locale.US, "  %-6s nota %5.2f%n", partes[0], Double.parseDouble(partes[1]));
                }
            }
        } catch (IOException e) {
            System.out.println("Erro de E/S: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
readString leu 42 caracteres:
POO
Banco de Dados
Estruturas de Dados
newBufferedReader, linha a linha:
  Ana    nota  9.50
  Bruno  nota  7.00
  Carla  nota  8.25
```

Os 42 caracteres são 36 letras e espaços mais 3 quebras `\r\n` do Windows. Em Linux seriam 39.

| Método | Carrega tudo na memória? | Indicado para |
|---|---|---|
| `Files.readString` / `Files.readAllLines` | Sim | Arquivos pequenos: configuração, entrada de exercício |
| `Files.write` / `Files.writeString` | Sim (o conteúdo já está pronto) | Gravar de uma vez o que já está em memória |
| `Files.newBufferedReader` | Não, uma linha por vez | Arquivos grandes: logs, exportações |
| `Files.newBufferedWriter` | Não, escreve em partes | Gerar saída à medida que é produzida |

O `BufferedWriter` acumula o texto em memória e só grava no disco quando o buffer enche ou quando `flush()`/`close()` é chamado. Por isso ele está no `try-with-resources`: sem o `close()`, as últimas linhas podem nunca chegar ao arquivo.

#### Criação de diretórios com `createDirectory()` e `createDirectories()`

```java
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;

/**
 * Diferença entre Files.createDirectory e Files.createDirectories.
 */
public class CriarDiretorios {

    public static void main(String[] args) {
        // createDirectory cria UM nível; o pai precisa existir
        tentarCriarDiretorio(Path.of("data"));                       // funciona
        tentarCriarDiretorio(Path.of("data"));                       // já existe
        tentarCriarDiretorio(Path.of("backup", "2026", "dezembro")); // pai inexistente

        // createDirectories cria a cadeia inteira e não reclama se já existir
        try {
            Path profundo = Path.of("backup", "2026", "dezembro");
            Files.createDirectories(profundo);
            System.out.println("createDirectories criou " + profundo);
            Files.createDirectories(profundo);
            System.out.println("createDirectories de novo: sem erro");
        } catch (IOException e) {
            System.out.println("Erro: " + e);
        }
    }

    private static void tentarCriarDiretorio(Path dir) {
        try {
            Files.createDirectory(dir);
            System.out.println("createDirectory criou " + dir);
        } catch (FileAlreadyExistsException e) {
            System.out.println("createDirectory: " + dir + " já existe");
        } catch (NoSuchFileException e) {
            System.out.println("createDirectory: o diretório pai de " + dir + " não existe");
        } catch (IOException e) {
            System.out.println("Erro: " + e);
        }
    }
}
```

**Saída:**

```
createDirectory criou data
createDirectory: data já existe
createDirectory: o diretório pai de backup\2026\dezembro não existe
createDirectories criou backup\2026\dezembro
createDirectories de novo: sem erro
```

- `createDirectory` cria **um nível** e exige que o pai exista; falha se o diretório já existir.
- `createDirectories` cria **todos os níveis que faltam**, como o `mkdir -p` do Linux, e **não falha** se o diretório já existir. Por isso é a escolha comum para preparar a pasta de saída de um programa.

#### Escrita sem sobrescrever, com `StandardOpenOption.APPEND`

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;

/**
 * Acrescenta uma linha a acessos.log a cada execução, sem apagar as anteriores.
 */
public class RegistrarLog {

    public static void main(String[] args) {
        Path log = Path.of("acessos.log");
        String usuario = args.length > 0 ? args[0] : "anonimo";

        try {
            // CREATE: cria se não existir. APPEND: escreve no fim, sem truncar
            Files.writeString(log, "login de " + usuario + System.lineSeparator(),
                    StandardOpenOption.CREATE, StandardOpenOption.APPEND);

            System.out.println("Conteúdo atual de " + log + ":");
            for (String linha : Files.readAllLines(log)) {
                System.out.println("  " + linha);
            }
        } catch (IOException e) {
            System.out.println("Não foi possível registrar o acesso: " + e.getMessage());
        }
    }
}
```

Três execuções seguidas no mesmo diretório, com os argumentos `ana`, `bruno` e nenhum:

```
Conteúdo atual de acessos.log:
  login de ana
```

```
Conteúdo atual de acessos.log:
  login de ana
  login de bruno
```

```
Conteúdo atual de acessos.log:
  login de ana
  login de bruno
  login de anonimo
```

Cada execução **preserva** as linhas anteriores. Dois detalhes:

1. `APPEND` sozinho falha com `NoSuchFileException` na primeira execução, quando o arquivo ainda não existe. Por isso vai junto com `CREATE`.
2. `writeString` não acrescenta quebra de linha. Ela foi incluída explicitamente com `System.lineSeparator()`; sem ela, os registros ficariam emendados na mesma linha.

#### Listagem de diretório com `Files.newDirectoryStream()`

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Lista o conteúdo de um diretório com Files.newDirectoryStream.
 */
public class ListarDiretorio {

    public static void main(String[] args) throws IOException {
        Path dir = Path.of("projeto");
        prepararExemplo(dir);

        System.out.println("Conteúdo de " + dir + ":");
        // DirectoryStream é Closeable: try-with-resources libera o handle do diretório
        try (DirectoryStream<Path> entradas = Files.newDirectoryStream(dir)) {
            for (Path entrada : entradas) {
                String tipo = Files.isDirectory(entrada) ? "[DIR]" : "[ARQ]";
                System.out.println("  " + tipo + " " + entrada.getFileName());
            }
        }
    }

    // Cria uma estrutura pequena para o exemplo ter o que listar
    private static void prepararExemplo(Path dir) throws IOException {
        Files.createDirectories(dir.resolve("src"));
        Files.writeString(dir.resolve("README.md"), "# Projeto\n");
        Files.writeString(dir.resolve("notas.txt"), "9.5\n");
        Files.writeString(dir.resolve("src").resolve("App.java"), "public class App {}\n");
    }
}
```

**Saída:**

```
Conteúdo de projeto:
  [ARQ] notas.txt
  [ARQ] README.md
  [DIR] src
```

A listagem mostra só o primeiro nível: `App.java`, que está dentro de `src`, não aparece. A seção 2 detalha a classe e mostra a versão recursiva.

#### Erro comum: ler um arquivo inexistente

**Primeiro erro: nem compila.** `Files.readString` declara `throws IOException`, e `IOException` é checada:

```java
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * ERRO DE COMPILAÇÃO PROPOSITAL: readString declara throws IOException,
 * que é checada, e o main não trata nem declara.
 */
public class LerInexistente {

    public static void main(String[] args) {
        String texto = Files.readString(Path.of("config.txt"));
        System.out.println(texto);
    }
}
```

**Saída do `javac`:**

```
LerInexistente.java:11: error: unreported exception IOException; must be caught or declared to be thrown
        String texto = Files.readString(Path.of("config.txt"));
                                       ^
1 error
```

**Segundo erro: compila, mas não trata.** Declarar `throws IOException` no `main` satisfaz o compilador, mas só empurra o problema para a JVM:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Compila porque o main declara throws IOException,
 * mas ninguém trata a exceção: o programa termina com stack trace.
 */
public class LerInexistentePropaga {

    public static void main(String[] args) throws IOException {
        String texto = Files.readString(Path.of("config.txt"));
        System.out.println(texto);
    }
}
```

**Saída** (código de saída 1):

```
Exception in thread "main" java.nio.file.NoSuchFileException: config.txt
	at java.base/sun.nio.fs.WindowsException.translateToIOException(WindowsException.java:85)
	at java.base/sun.nio.fs.WindowsException.rethrowAsIOException(WindowsException.java:103)
	at java.base/sun.nio.fs.WindowsException.rethrowAsIOException(WindowsException.java:108)
	at java.base/sun.nio.fs.WindowsFileSystemProvider.newByteChannel(WindowsFileSystemProvider.java:234)
	at java.base/java.nio.file.Files.newByteChannel(Files.java:380)
	at java.base/java.nio.file.Files.newByteChannel(Files.java:432)
	at java.base/java.nio.file.Files.readAllBytes(Files.java:3281)
	at java.base/java.nio.file.Files.readString(Files.java:3359)
	at java.base/java.nio.file.Files.readString(Files.java:3318)
	at LerInexistentePropaga.main(LerInexistentePropaga.java:12)
```

A leitura do stack trace segue o mesmo método visto no tema de exceções: o tipo é `java.nio.file.NoSuchFileException`, a mensagem é o caminho `config.txt`, e a última linha aponta o código do programa, `LerInexistentePropaga.java:12`, que é a chamada a `Files.readString`. As linhas acima dela são internas da JDK; as que começam com `sun.nio.fs.Windows...` mudam para `sun.nio.fs.Unix...` em Linux e macOS.

**Versão correta:** capturar a exceção mais específica primeiro e definir uma reação útil.

```java
import java.io.IOException;
import java.nio.file.AccessDeniedException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;

/**
 * Leitura de arquivo de configuração com tratamento adequado:
 * cada falha recebe uma reação específica e o programa continua.
 */
public class LerInexistenteTratado {

    private static final String CONFIG_PADRAO = "idioma=pt-BR";

    public static void main(String[] args) {
        String config = carregarConfiguracao(Path.of("config.txt"));
        System.out.println("Configuração em uso: " + config);
        System.out.println("Programa seguiu normalmente.");
    }

    private static String carregarConfiguracao(Path arquivo) {
        try {
            return Files.readString(arquivo);
        } catch (NoSuchFileException e) {
            // Mais específica primeiro: arquivo ausente tem reação própria
            System.out.println("Aviso: " + e.getFile() + " não encontrado, usando o padrão.");
            return CONFIG_PADRAO;
        } catch (AccessDeniedException e) {
            System.out.println("Aviso: sem permissão para ler " + e.getFile() + ", usando o padrão.");
            return CONFIG_PADRAO;
        } catch (IOException e) {
            // Qualquer outra falha de E/S
            System.out.println("Aviso: falha ao ler " + arquivo + " (" + e.getMessage() + "), usando o padrão.");
            return CONFIG_PADRAO;
        }
    }
}
```

**Saída:**

```
Aviso: config.txt não encontrado, usando o padrão.
Configuração em uso: idioma=pt-BR
Programa seguiu normalmente.
```

A ordem dos `catch` importa: `NoSuchFileException` e `AccessDeniedException` são subclasses de `IOException` e precisam vir antes dela, senão o compilador acusa `exception NoSuchFileException has already been caught`. Usar um valor padrão é uma decisão de projeto válida para configuração opcional; para um arquivo obrigatório, como a entrada de um processamento, o correto seria relatar o erro e encerrar.

### Erros comuns desta seção

1. **Achar que `Path.of` cria o arquivo.** Só `Files` toca o disco.
2. **Usar caminho absoluto da própria máquina** (`C:\Users\...` ou `/home/...`). O programa quebra em qualquer outro computador. Prefira caminhos relativos ao diretório de trabalho, ou receba o caminho por argumento.
3. **Esquecer que a escrita padrão trunca.** `Files.write` sem opções apaga o conteúdo anterior.
4. **Ler arquivo grande com `readString` ou `readAllLines`.** Um log de 2 GB vira 2 GB (ou mais) de `String` na memória. Use `newBufferedReader`.
5. **Não fechar `BufferedWriter`, `BufferedReader` ou `DirectoryStream`.** Sem `close()`, dados se perdem no buffer e o sistema operacional esgota os descritores de arquivo. Use `try-with-resources`.
6. **Comparar caminhos como texto.** `caminho.toString().startsWith("dat")` dá resultado errado; `caminho.startsWith("data")` compara elementos.
7. **Capturar `IOException` antes das subclasses.** Não compila, e a mensagem genérica esconde a causa real.

### Síntese da seção

- `java.nio.file` é a API atual para arquivos: `Path` descreve o caminho, `Files` executa as operações.
- `Path` é imutável e não acessa o disco. `Files` acessa e sinaliza falhas com subclasses de `IOException`.
- A escrita padrão é `CREATE + TRUNCATE_EXISTING + WRITE`: sobrescreve. Use `APPEND` para acrescentar e `CREATE_NEW` para nunca sobrescrever.
- Métodos que carregam tudo (`readString`, `readAllLines`) são para arquivos pequenos; os `newBuffered...` são para arquivos grandes.
- A NIO.2 trouxe exceções precisas, cópia, atributos, links, observação de diretórios e E/S assíncrona.

### Referências

- ORACLE. *The Java Tutorials: File I/O (Featuring NIO.2)*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/fileio.html](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html)
- ORACLE. *Java SE 21 API: java.nio.file.Files*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html)
- ORACLE. *Java SE 21 API: java.nio.file.Path*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Path.html)
- ORACLE. *Java SE 21 API: java.nio.channels.AsynchronousFileChannel*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/AsynchronousFileChannel.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/channels/AsynchronousFileChannel.html)
- ORACLE. *The Java Tutorials: Legacy File I/O Code*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/legacy.html](https://docs.oracle.com/javase/tutorial/essential/io/legacy.html)
- JAVA COMMUNITY PROCESS. *JSR 203: More New I/O APIs for the Java Platform ("NIO.2")*. Disponível em: [https://jcp.org/en/jsr/detail?id=203](https://jcp.org/en/jsr/detail?id=203)
- OPENJDK. *JEP 400: UTF-8 by Default*. Disponível em: [https://openjdk.org/jeps/400](https://openjdk.org/jeps/400)
- DEITEL, P.; DEITEL, H. *Java: How to Program, Early Objects*. 11. ed. Hoboken: Pearson, 2018. Cap. 15 (Files, Input/Output Streams, NIO and XML Serialization).

---

## 2. Listagem de Diretórios com `DirectoryStream`

### 1. Como listar todos os arquivos de um diretório com NIO.2

`DirectoryStream<T>` é uma **interface** que representa as entradas de **um** diretório. Ela estende duas outras interfaces, e cada uma explica uma parte do uso:

- **`Iterable<T>`**: pode ser percorrida com o `for` aprimorado (*for-each*), como uma `ArrayList`;
- **`Closeable`**: mantém um recurso do sistema operacional aberto (o *handle* do diretório) e precisa ser fechada, o que pede `try-with-resources`.

Ela é obtida por três sobrecargas de `Files.newDirectoryStream`:

| Chamada | Entradas devolvidas |
|---|---|
| `newDirectoryStream(dir)` | Todas |
| `newDirectoryStream(dir, "*.txt")` | As que casam com o padrão **glob** |
| `newDirectoryStream(dir, filtro)` | As que um `DirectoryStream.Filter<Path>` aceitar |

Características que causam surpresa:

1. **Um nível só.** A listagem não entra em subdiretórios.
2. **Sem ordem garantida.** A documentação não define ordem. No NTFS do Windows as entradas costumam vir em ordem alfabética sem distinguir maiúsculas; em sistemas de arquivos Linux como o ext4, a ordem pode parecer aleatória. Se a ordem importa, copie as entradas para uma `List` e ordene.
3. **Percorre uma vez.** O método `iterator()` só pode ser chamado uma vez por stream; um segundo `for` sobre o mesmo objeto lança `IllegalStateException`.
4. **Entrega sob demanda.** Diferente de `File.listFiles()`, que monta um array com todas as entradas, o `DirectoryStream` lê o diretório à medida que o laço avança. Em diretórios com centenas de milhares de arquivos, isso faz diferença de memória.
5. **Exceções.** Se o caminho não existe, `NoSuchFileException`; se não é diretório, `NotDirectoryException`. Uma falha de E/S **durante** a iteração vira `DirectoryIteratorException`, não checada, porque o método `hasNext()` de `Iterator` não pode declarar `IOException`.

O exemplo `ListarDiretorio`, do item 11 da seção 1, mostra a listagem de um nível. Para listar também os subdiretórios, basta aplicar **recursão**: para cada entrada que for diretório, o método chama a si mesmo.

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Lista um diretório e todos os subdiretórios, com recuo por nível.
 * DirectoryStream lista um nível só; a recursão desce na árvore.
 */
public class ListarRecursivo {

    public static void main(String[] args) throws IOException {
        Path raiz = Path.of("biblioteca");
        prepararExemplo(raiz);

        System.out.println(raiz.getFileName() + "/");
        listar(raiz, 1);
    }

    private static void listar(Path dir, int nivel) throws IOException {
        try (DirectoryStream<Path> entradas = Files.newDirectoryStream(dir)) {
            for (Path entrada : entradas) {
                String recuo = "  ".repeat(nivel);
                if (Files.isDirectory(entrada)) {
                    System.out.println(recuo + entrada.getFileName() + "/");
                    listar(entrada, nivel + 1);              // chamada recursiva para o subdiretório
                } else {
                    System.out.println(recuo + entrada.getFileName()
                            + " (" + Files.size(entrada) + " bytes)");
                }
            }
        }
    }

    private static void prepararExemplo(Path raiz) throws IOException {
        Files.createDirectories(raiz.resolve("livros").resolve("java"));
        Files.createDirectories(raiz.resolve("revistas"));
        Files.writeString(raiz.resolve("catalogo.txt"), "3 itens\n");
        Files.writeString(raiz.resolve("livros").resolve("java").resolve("deitel.txt"), "Java How to Program\n");
        Files.writeString(raiz.resolve("livros").resolve("budd.txt"), "Budd\n");
        Files.writeString(raiz.resolve("revistas").resolve("ieee.txt"), "IEEE Software\n");
    }
}
```

**Saída:**

```
biblioteca/
  catalogo.txt (8 bytes)
  livros/
    budd.txt (5 bytes)
    java/
      deitel.txt (20 bytes)
  revistas/
    ieee.txt (14 bytes)
```

O método `listar` resolve um nível e delega os níveis de baixo a novas chamadas de si mesmo, com `nivel + 1` para aumentar o recuo. O caso base é implícito: um diretório sem subdiretórios não gera nova chamada. Cada chamada abre e fecha o **seu** `DirectoryStream`, então o número de diretórios abertos ao mesmo tempo é igual à profundidade da árvore, não ao total de diretórios.

Para percorrer árvores, a API também oferece `Files.walkFileTree`, com um `FileVisitor`, e `Files.walk`, que devolve um `Stream<Path>`. Ambos fazem a recursão por você. A versão com `DirectoryStream` foi mostrada porque deixa explícito o que essas APIs fazem por dentro.

### 2. Imprimir os arquivos `.txt` de um diretório especificado

O diretório é recebido como argumento de linha de comando. Sem argumento, o programa cria um diretório `documentos` de exemplo e lista esse.

```java
import java.io.IOException;
import java.nio.file.DirectoryStream;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.NotDirectoryException;
import java.nio.file.Path;

/**
 * Imprime todos os arquivos .txt de um diretório informado como argumento
 * (padrão: "documentos"). Mostra duas técnicas: padrão glob e DirectoryStream.Filter.
 */
public class ListarTxt {

    public static void main(String[] args) throws IOException {
        Path dir = Path.of(args.length > 0 ? args[0] : "documentos");
        if (args.length == 0) {
            prepararExemplo(dir);
        }

        try {
            System.out.println("Com glob \"*.txt\":");
            listarComGlob(dir);

            System.out.println("Com filtro que ignora maiúsculas:");
            listarComFiltro(dir);
        } catch (NoSuchFileException e) {
            System.out.println("Diretório não encontrado: " + e.getFile());
        } catch (NotDirectoryException e) {
            System.out.println("Não é um diretório: " + e.getFile());
        }
    }

    // O segundo argumento é um padrão glob: * casa qualquer sequência de caracteres
    private static void listarComGlob(Path dir) throws IOException {
        try (DirectoryStream<Path> txts = Files.newDirectoryStream(dir, "*.txt")) {
            for (Path arquivo : txts) {
                System.out.println("  " + arquivo.getFileName());
            }
        }
    }

    // Filtro escrito em Java: critério explícito, igual em qualquer sistema operacional
    private static void listarComFiltro(Path dir) throws IOException {
        DirectoryStream.Filter<Path> somenteTxt = new DirectoryStream.Filter<Path>() {
            @Override
            public boolean accept(Path entrada) {
                String nome = entrada.getFileName().toString().toLowerCase();
                return nome.endsWith(".txt") && Files.isRegularFile(entrada);
            }
        };

        try (DirectoryStream<Path> txts = Files.newDirectoryStream(dir, somenteTxt)) {
            for (Path arquivo : txts) {
                System.out.println("  " + arquivo.getFileName());
            }
        }
    }

    private static void prepararExemplo(Path dir) throws IOException {
        Files.createDirectories(dir);
        Files.writeString(dir.resolve("ata.txt"), "Ata da reunião\n");
        Files.writeString(dir.resolve("LEIAME.TXT"), "Leia antes de usar\n");
        Files.writeString(dir.resolve("orcamento.csv"), "item;valor\n");
        Files.writeString(dir.resolve("tarefas.txt"), "Estudar NIO.2\n");
        Files.writeString(dir.resolve("foto.png"), "não é imagem de verdade");
    }
}
```

**Saída** sem argumento:

```
Com glob "*.txt":
  ata.txt
  LEIAME.TXT
  tarefas.txt
Com filtro que ignora maiúsculas:
  ata.txt
  LEIAME.TXT
  tarefas.txt
```

**Saída** com `java ListarTxt relatorios`, diretório que não existe:

```
Com glob "*.txt":
Diretório não encontrado: relatorios
```

**Saída** com `java ListarTxt documentos/ata.txt`, um arquivo no lugar de um diretório:

```
Com glob "*.txt":
Não é um diretório: documentos\ata.txt
```

As duas técnicas:

**Glob.** O texto `"*.txt"` é um padrão de nomes, o mesmo estilo usado no terminal. Os símbolos principais:

| Símbolo | Significado | Exemplo |
|---|---|---|
| `*` | Qualquer sequência de caracteres, sem cruzar diretório | `*.txt` |
| `?` | Exatamente um caractere | `nota?.txt` casa `nota1.txt` |
| `{a,b}` | Uma das alternativas | `*.{txt,csv}` |
| `[abc]` | Um caractere do conjunto | `relatorio[0-9].txt` |

**Filtro.** `DirectoryStream.Filter<Path>` é uma interface com um único método, `accept`. O exemplo a implementa com uma **classe anônima**: uma classe sem nome, declarada e instanciada no mesmo ponto, que sobrescreve `accept` com `@Override`. É polimorfismo por interface: `newDirectoryStream` chama `accept` para cada entrada sem saber qual implementação recebeu. O filtro permite critérios que o glob não expressa, como "só arquivos comuns" (`Files.isRegularFile`), "maiores que 1 MB" ou "modificados hoje".

**Atenção ao resultado no Windows:** o glob `*.txt` listou `LEIAME.TXT`, porque o sistema de arquivos do Windows não diferencia maiúsculas de minúsculas e o glob segue essa regra. **Em Linux e macOS, o mesmo glob não lista `LEIAME.TXT`.** O filtro, por converter o nome com `toLowerCase()`, dá o mesmo resultado em qualquer sistema. Quando o programa precisa se comportar igual em todas as plataformas, o critério explícito em Java é mais seguro que o glob.

Note também que `foto.png` e `orcamento.csv` foram corretamente ignorados pelas duas técnicas.

### Erros comuns desta seção

1. **Não fechar o `DirectoryStream`.** Em laços que listam muitos diretórios, os handles se acumulam até o sistema recusar novas aberturas (`Too many open files` no Linux).
2. **Esperar ordem alfabética.** Funciona por acaso no Windows e quebra no Linux. Ordene explicitamente quando a ordem fizer parte do requisito.
3. **Esperar listagem recursiva.** `newDirectoryStream` lista um nível; use recursão, `walkFileTree` ou `walk`.
4. **Usar `entrada.toString().endsWith(".txt")` num diretório chamado `backup.txt`.** O teste aceitaria um diretório. Combine com `Files.isRegularFile`.
5. **Supor que o glob tem a mesma sensibilidade a maiúsculas em todo sistema.** Ela depende do sistema de arquivos.

### Síntese da seção

- `DirectoryStream` é `Iterable` e `Closeable`: percorra com for-each dentro de `try-with-resources`.
- Lista um nível, sem ordem garantida, e só pode ser percorrida uma vez.
- Filtre com glob para casos simples e com `DirectoryStream.Filter` para critérios em Java, que se comportam igual em qualquer sistema.
- Recursão sobre `DirectoryStream` percorre a árvore inteira; `walkFileTree` e `walk` fazem o mesmo prontos.

### Referências

- ORACLE. *The Java Tutorials: Listing a Directory's Contents*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/dirs.html#listdir](https://docs.oracle.com/javase/tutorial/essential/io/dirs.html#listdir)
- ORACLE. *Java SE 21 API: java.nio.file.DirectoryStream*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/DirectoryStream.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/DirectoryStream.html)
- ORACLE. *Java SE 21 API: FileSystem.getPathMatcher* (sintaxe glob). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/FileSystem.html#getPathMatcher(java.lang.String)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/FileSystem.html#getPathMatcher(java.lang.String))
- ORACLE. *The Java Tutorials: Walking the File Tree*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/walk.html](https://docs.oracle.com/javase/tutorial/essential/io/walk.html)

---

## 3. Criação, Cópia, Movimentação e Exclusão com NIO.2

### 1. Criar diretórios e arquivos com `Files.createFile` e `Files.createDirectory`

Os dois métodos têm o mesmo contrato:

- criam **exatamente um** item;
- exigem que o **diretório pai exista**, senão lançam `NoSuchFileException`;
- **falham se o item já existir**, com `FileAlreadyExistsException`;
- fazem a verificação e a criação numa operação atômica do sistema operacional.

`createFile` cria um arquivo **vazio** (0 bytes). Para criar já com conteúdo, use `Files.writeString` ou `Files.write`, que criam e gravam de uma vez.

O programa abaixo monta a estrutura de um projeto, respeitando a ordem: primeiro o pai, depois os filhos.

```java
import java.io.IOException;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Monta a estrutura de pastas e arquivos de um projeto com
 * Files.createDirectory e Files.createFile, verificando cada passo.
 */
public class CriarEstrutura {

    public static void main(String[] args) {
        Path projeto = Path.of("loja");
        Path src = projeto.resolve("src");
        Path principal = src.resolve("Main.java");

        try {
            Files.createDirectory(projeto);             // loja
            Files.createDirectory(src);                 // loja/src (o pai já existe)
            Files.createFile(principal);                // loja/src/Main.java, vazio
            Files.createFile(projeto.resolve("README.md"));

            System.out.println("Estrutura criada:");
            System.out.println("  " + projeto + " é diretório? " + Files.isDirectory(projeto));
            System.out.println("  " + src + " é diretório? " + Files.isDirectory(src));
            System.out.println("  " + principal + " é arquivo? " + Files.isRegularFile(principal)
                    + ", tamanho " + Files.size(principal));
        } catch (FileAlreadyExistsException e) {
            System.out.println("Já existe: " + e.getFile() + ". Apague a pasta loja e rode de novo.");
        } catch (IOException e) {
            System.out.println("Falha ao criar a estrutura: " + e);
        }
    }
}
```

**Primeira execução:**

```
Estrutura criada:
  loja é diretório? true
  loja\src é diretório? true
  loja\src\Main.java é arquivo? true, tamanho 0
```

**Segunda execução**, com a pasta `loja` já existente:

```
Já existe: loja. Apague a pasta loja e rode de novo.
```

Na segunda execução, a primeira chamada, `Files.createDirectory(projeto)`, já falha, e as seguintes não chegam a rodar. Esse é o comportamento desejado quando criar a estrutura do zero é a regra: a exceção impede que um projeto existente seja misturado com um novo.

Se a regra fosse "garantir que a estrutura exista", sem se importar se já existia, o certo seria `Files.createDirectories(src)`, que não falha, seguido de `createFile` apenas para arquivos ainda ausentes. A diferença entre os dois métodos, com o caso do pai inexistente, foi mostrada no programa `CriarDiretorios`, item 11 da seção 1.

### 2. Copiar, mover e excluir arquivos

| Operação | Método | Comportamento padrão | Opções principais |
|---|---|---|---|
| Copiar | `Files.copy(origem, destino, opções...)` | Falha se o destino existir | `REPLACE_EXISTING`, `COPY_ATTRIBUTES` |
| Mover ou renomear | `Files.move(origem, destino, opções...)` | Falha se o destino existir | `REPLACE_EXISTING`, `ATOMIC_MOVE` |
| Excluir | `Files.delete(caminho)` | Falha se não existir ou se for diretório não vazio | (nenhuma) |
| Excluir se existir | `Files.deleteIfExists(caminho)` | Devolve `false` se não existir | (nenhuma) |

As opções de cópia e movimentação estão no enum `StandardCopyOption`.

```java
import java.io.IOException;
import java.nio.file.DirectoryNotEmptyException;
import java.nio.file.DirectoryStream;
import java.nio.file.FileAlreadyExistsException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

/**
 * Cópia, movimentação e exclusão de arquivos e diretórios com NIO.2.
 */
public class GerenciarArquivos {

    public static void main(String[] args) throws IOException {
        Path entrada = Path.of("entrada");
        Path arquivados = Path.of("arquivados");
        Files.createDirectories(entrada);
        Files.createDirectories(arquivados);

        Path pedido = entrada.resolve("pedido.txt");
        Files.writeString(pedido, "Pedido 1001: 2 cadernos\n");

        // 1) COPIAR: o destino é o caminho do NOVO arquivo, não a pasta
        Path copia = arquivados.resolve("pedido-copia.txt");
        Files.copy(pedido, copia);
        System.out.println("Copiado para " + copia);

        try {
            Files.copy(pedido, copia);                  // destino já existe
        } catch (FileAlreadyExistsException e) {
            System.out.println("copy sem opção recusou: " + e.getFile() + " já existe");
        }

        Files.writeString(pedido, "Pedido 1001: 3 cadernos\n");
        Files.copy(pedido, copia, StandardCopyOption.REPLACE_EXISTING);
        System.out.println("Cópia atualizada: " + Files.readString(copia).strip());

        // 2) MOVER: dentro da mesma pasta, move funciona como renomear
        Path renomeado = pedido.resolveSibling("pedido-1001.txt");
        Files.move(pedido, renomeado);
        System.out.println("Renomeado: existe " + pedido.getFileName() + "? " + Files.exists(pedido)
                + " | existe " + renomeado.getFileName() + "? " + Files.exists(renomeado));

        // Para outra pasta: resolve monta o caminho de destino com o mesmo nome
        Path destino = arquivados.resolve(renomeado.getFileName());
        Files.move(renomeado, destino, StandardCopyOption.REPLACE_EXISTING);
        System.out.println("Movido para " + destino);

        // 3) EXCLUIR: diretório só pode ser apagado vazio
        try {
            Files.delete(arquivados);
        } catch (DirectoryNotEmptyException e) {
            System.out.println("delete recusou: " + e.getFile() + " não está vazio");
        }

        apagarRecursivo(arquivados);
        apagarRecursivo(entrada);
        System.out.println("Após a limpeza: arquivados existe? " + Files.exists(arquivados)
                + " | entrada existe? " + Files.exists(entrada));
    }

    // Apaga primeiro o conteúdo (de baixo para cima) e por último o próprio diretório
    private static void apagarRecursivo(Path caminho) throws IOException {
        if (Files.isDirectory(caminho)) {
            try (DirectoryStream<Path> filhos = Files.newDirectoryStream(caminho)) {
                for (Path filho : filhos) {
                    apagarRecursivo(filho);
                }
            }
        }
        Files.delete(caminho);
    }
}
```

**Saída:**

```
Copiado para arquivados\pedido-copia.txt
copy sem opção recusou: arquivados\pedido-copia.txt já existe
Cópia atualizada: Pedido 1001: 3 cadernos
Renomeado: existe pedido.txt? false | existe pedido-1001.txt? true
Movido para arquivados\pedido-1001.txt
delete recusou: arquivados não está vazio
Após a limpeza: arquivados existe? false | entrada existe? false
```

Acompanhando por blocos:

1. **Cópia.** O segundo argumento de `copy` é o **caminho completo do novo arquivo**, não a pasta de destino. `Files.copy(pedido, arquivados)` tentaria criar um arquivo chamado `arquivados`, que já existe como diretório, e falharia. A segunda cópia, sem opção, foi recusada; com `REPLACE_EXISTING`, a cópia foi atualizada com o novo conteúdo.
2. **Renomear.** `resolveSibling` troca só o nome final; `move` para o mesmo diretório equivale a renomear. Depois dele, a origem deixa de existir.
3. **Mover para outra pasta.** `arquivados.resolve(renomeado.getFileName())` monta `arquivados\pedido-1001.txt`, mantendo o nome.
4. **Excluir.** `delete` recusou `arquivados` com `DirectoryNotEmptyException`. Não existe um "apagar diretório com tudo dentro" em `Files`: é preciso apagar o conteúdo primeiro. O método `apagarRecursivo` faz isso em **pós-ordem**: desce até as folhas, apaga os arquivos e só então apaga o diretório que ficou vazio. É a mesma recursão da seção 2, com a ação executada depois de visitar os filhos.

Outros pontos sobre essas operações:

- `Files.copy` de um **diretório** cria apenas um diretório vazio no destino; o conteúdo não é copiado. Copiar uma árvore exige percorrê-la, como em `apagarRecursivo`.
- `ATOMIC_MOVE` garante que, para quem observa o sistema de arquivos, o arquivo aparece no destino inteiro ou não aparece. É usado em gravação segura: grava-se num arquivo temporário e, ao final, move-se atomicamente para o nome definitivo, de modo que nenhum leitor encontre o arquivo pela metade. Mover entre discos diferentes com `ATOMIC_MOVE` lança `AtomicMoveNotSupportedException`.
- `REPLACE_EXISTING` não substitui um diretório **não vazio** no destino.

### Erros comuns desta seção

1. **Passar a pasta como destino de `copy` ou `move`.** O destino é o caminho do arquivo final; use `pasta.resolve(origem.getFileName())`.
2. **Tentar apagar diretório não vazio com `delete`.** Apague o conteúdo antes, em pós-ordem.
3. **Usar `REPLACE_EXISTING` por reflexo.** Ele apaga em silêncio o arquivo que estava no destino. Use quando substituir é de fato a regra.
4. **Checar com `exists` antes de criar.** `createFile`, `createDirectory` e `CREATE_NEW` já fazem a verificação atomicamente; o `if` antes delas cria a janela TOCTOU.
5. **Ignorar o resultado de `deleteIfExists`.** O `boolean` diz se havia algo para apagar e pode indicar inconsistência no fluxo do programa.

### Síntese da seção

- `createFile` e `createDirectory` criam um item, exigem o pai e falham se o item existir.
- `copy` e `move` falham se o destino existir; `REPLACE_EXISTING` muda isso. O destino é sempre o caminho completo.
- `move` dentro do mesmo diretório é a forma de renomear.
- `delete` não apaga diretório com conteúdo: a exclusão recursiva é feita em pós-ordem.

### Referências

- ORACLE. *The Java Tutorials: Copying a File or Directory*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/copy.html](https://docs.oracle.com/javase/tutorial/essential/io/copy.html)
- ORACLE. *The Java Tutorials: Moving a File or Directory*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/move.html](https://docs.oracle.com/javase/tutorial/essential/io/move.html)
- ORACLE. *The Java Tutorials: Deleting a File or Directory*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/delete.html](https://docs.oracle.com/javase/tutorial/essential/io/delete.html)
- ORACLE. *Java SE 21 API: java.nio.file.StandardCopyOption*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/StandardCopyOption.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/StandardCopyOption.html)

---

## 4. Diferença entre Arquivos Texto e Binários

### 1. Qual a diferença

No disco, **todo arquivo é uma sequência de bytes**. A diferença entre texto e binário está em **como esses bytes devem ser interpretados**:

| | Arquivo texto | Arquivo binário |
|---|---|---|
| Os bytes representam | Caracteres, segundo uma codificação (UTF-8, ISO-8859-1) | Valores no formato interno da máquina ou de uma especificação (int de 4 bytes, double IEEE 754, pixels, amostras de áudio) |
| Legível em editor de texto | Sim | Não, aparece como símbolos sem sentido |
| Estrutura | Linhas separadas por quebras (`\n` ou `\r\n`), campos separados por delimitadores | Definida pelo formato: posição e tamanho de cada campo |
| Leitura em Java | `Reader`, `BufferedReader`, `Scanner`, `Files.readString` | `InputStream`, `DataInputStream`, `ObjectInputStream`, `Files.readAllBytes` |
| Escrita em Java | `Writer`, `BufferedWriter`, `Formatter`, `Files.writeString` | `OutputStream`, `DataOutputStream`, `ObjectOutputStream` |

A hierarquia de `java.io` segue essa divisão: classes terminadas em **`Reader`/`Writer`** trabalham com **caracteres**; classes terminadas em **`InputStream`/`OutputStream`** trabalham com **bytes**. As pontes entre os dois mundos são `InputStreamReader` e `OutputStreamWriter`, que aplicam um charset.

O programa a seguir grava os **mesmos quatro números** nos dois formatos e mostra os bytes resultantes em hexadecimal:

```java
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

/**
 * Grava os mesmos números como texto e como binário e compara
 * o tamanho e os bytes de cada arquivo.
 */
public class TextoVsBinario {

    public static void main(String[] args) throws IOException {
        int[] valores = {7, 1500, 2026, 1234567890};

        // Texto: cada número vira a sequência de caracteres que o representa
        StringBuilder texto = new StringBuilder();
        for (int v : valores) {
            texto.append(v).append('\n');
        }
        Files.writeString(Path.of("numeros.txt"), texto.toString());

        // Binário: cada int vira exatamente 4 bytes (representação interna)
        try (DataOutputStream saida = new DataOutputStream(new FileOutputStream("numeros.bin"))) {
            for (int v : valores) {
                saida.writeInt(v);
            }
        }

        mostrar(Path.of("numeros.txt"));
        mostrar(Path.of("numeros.bin"));
    }

    // Imprime o tamanho e cada byte em hexadecimal
    private static void mostrar(Path arquivo) throws IOException {
        byte[] bytes = Files.readAllBytes(arquivo);
        System.out.println(arquivo + ": " + bytes.length + " bytes");
        StringBuilder hex = new StringBuilder("  ");
        for (int i = 0; i < bytes.length; i++) {
            hex.append(String.format("%02X ", bytes[i]));
            if ((i + 1) % 12 == 0) {
                hex.append("\n  ");
            }
        }
        System.out.println(hex.toString().stripTrailing());
    }
}
```

**Saída:**

```
numeros.txt: 23 bytes
  37 0A 31 35 30 30 0A 32 30 32 36 0A 
  31 32 33 34 35 36 37 38 39 30 0A
numeros.bin: 16 bytes
  00 00 00 07 00 00 05 DC 00 00 07 EA 
  49 96 02 D2
```

Lendo os bytes:

- **Texto:** `37` é o código do caractere `'7'`; `0A` é a quebra de linha; `31 35 30 30` são os caracteres `'1' '5' '0' '0'`. O número `1234567890` ocupou **11 bytes** (10 dígitos e a quebra). O tamanho de cada número depende de quantos dígitos ele tem.
- **Binário:** cada `int` ocupou **exatamente 4 bytes**, com o byte mais significativo primeiro (*big-endian*). `00 00 05 DC` é 1500 em hexadecimal (5 × 256 + 220); `49 96 02 D2` é 1234567890. O valor 7 ocupa os mesmos 4 bytes que o bilhão.

O programa usou `'\n'` explicitamente para que o tamanho do arquivo texto seja o mesmo em qualquer sistema.

### 2. Exemplos reais

| Arquivos texto | Arquivos binários |
|---|---|
| Código-fonte (`.java`, `.py`, `.html`) | Bytecode Java (`.class`) |
| Dados tabulares (`.csv`, `.tsv`) | Pacotes e compactados (`.jar`, `.zip`) |
| Configuração (`.properties`, `.yml`, `.json`, `.xml`) | Imagens (`.png`, `.jpg`), áudio (`.mp3`), vídeo (`.mp4`) |
| Logs de aplicação (`.log`) | Documentos com formato próprio (`.pdf`, `.docx`, `.xlsx`) |
| Documentação (`.md`, `.txt`) | Arquivos de banco de dados (`.db` do SQLite, data files do PostgreSQL) |
| Scripts SQL de criação de banco | Objetos Java serializados (`.ser`, seção 8) |

Alguns formatos combinam os dois: `.docx` e `.xlsx` são arquivos ZIP (binário) que contêm XML (texto). E `.json` é texto, mas há equivalentes binários, como BSON e Protocol Buffers, usados quando o tamanho e a velocidade importam mais que a legibilidade.

### 3. Por que binários são mais eficientes para dados estruturados

1. **Sem conversão.** Para ler `1234567890` de um arquivo texto, o programa lê 10 caracteres e converte para `int` (`Integer.parseInt`), o que envolve laço, multiplicação e validação. No binário, `readInt()` junta 4 bytes com deslocamentos de bits: o valor já está no formato da memória.
2. **Tamanho fixo e previsível.** Todo `int` ocupa 4 bytes e todo `double` ocupa 8. No exemplo, os quatro números ocuparam 16 bytes contra 23 em texto. Com números grandes, a economia cresce; com números pequenos (um dígito), o texto pode até ser menor. A eficiência está mais na previsibilidade do que no tamanho.
3. **Acesso direto.** Com registros de tamanho fixo, o registro `i` está no byte `i × tamanho`. É possível pular direto para ele com `RandomAccessFile.seek` ou `FileChannel.position`, sem ler os anteriores. Em texto, as linhas têm tamanhos diferentes e é preciso ler tudo até chegar à linha desejada. Bancos de dados usam esse princípio nas páginas de disco.
4. **Sem ambiguidade de formato.** Texto depende de convenções: separador decimal (`1500.50` ou `1500,50`), delimitador de campo, charset, quebra de linha. Um `double` gravado com `writeDouble` é lido igual em qualquer máquina e qualquer `Locale`. A seção 7 mostra um programa que falha justamente por causa do separador decimal.
5. **Representação exata.** `writeDouble` grava os 64 bits do `double`; a leitura devolve exatamente o mesmo valor. Converter para texto com 2 casas decimais perde precisão.

O custo dessa eficiência é a **legibilidade** e a **interoperabilidade**: não se abre um binário no editor para conferir ou corrigir, e o leitor precisa conhecer o formato exato, campo por campo. Por isso formatos de troca entre sistemas diferentes costumam ser texto (CSV, JSON), e formatos internos de alto desempenho costumam ser binários.

### Erros comuns desta seção

1. **Ler binário com `Reader`/`Scanner`.** O charset tenta interpretar bytes que não são caracteres, e o resultado é lixo ou exceção.
2. **Abrir `.class`, `.jar` ou `.ser` no editor e salvar.** O editor pode alterar bytes (quebra de linha, charset) e corromper o arquivo.
3. **Achar que binário é sempre menor.** Para números de um dígito, `'7'` mais a quebra ocupa 2 bytes e o `int` ocupa 4. A vantagem é tamanho fixo, conversão nula e acesso direto.

### Síntese da seção

- Todo arquivo é feito de bytes; texto e binário diferem na interpretação.
- `Reader`/`Writer` trabalham com caracteres; `InputStream`/`OutputStream` trabalham com bytes.
- Binário é eficiente para dados estruturados por dispensar conversão, ter tamanho fixo, permitir acesso direto e não depender de `Locale`.
- Texto vence em legibilidade e interoperabilidade.

### Referências

- ORACLE. *The Java Tutorials: Byte Streams* e *Character Streams*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/bytestreams.html](https://docs.oracle.com/javase/tutorial/essential/io/bytestreams.html)
- ORACLE. *Java SE 21 API: java.io.RandomAccessFile*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/RandomAccessFile.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/RandomAccessFile.html)
- BRYANT, R. E.; O'HALLARON, D. R. *Computer Systems: A Programmer's Perspective*. 3. ed. Boston: Pearson, 2016. Cap. 2 (Representing and Manipulating Information).

---

## 5. Leitura e Escrita de Arquivos Binários com `DataInputStream` e `DataOutputStream`

### 1. Funcionamento das classes

`DataOutputStream` grava **tipos primitivos Java** e `String` como bytes, num formato portátil e definido pela especificação. `DataInputStream` faz o caminho inverso. Elas implementam as interfaces `DataOutput` e `DataInput`.

**Elas não sabem onde os bytes vão parar.** As duas são **decoradores** (padrão de projeto *Decorator*): recebem outro stream no construtor e acrescentam a ele a capacidade de lidar com tipos. É composição aplicada à E/S:

```
DataOutputStream          converte int, double, boolean... em bytes
   └── BufferedOutputStream   acumula bytes em memória e grava em blocos
          └── FileOutputStream   escreve os bytes no arquivo
```

Trocar o `FileOutputStream` por um `ByteArrayOutputStream` grava na memória, e por um stream de socket envia pela rede, sem mudar uma linha da parte que chama `writeInt`.

Métodos principais e tamanho de cada valor:

| Escrita (`DataOutputStream`) | Leitura (`DataInputStream`) | Bytes |
|---|---|---|
| `writeBoolean(boolean)` | `readBoolean()` | 1 |
| `writeByte(int)` | `readByte()` | 1 |
| `writeShort(int)` / `writeChar(int)` | `readShort()` / `readChar()` | 2 |
| `writeInt(int)` | `readInt()` | 4 |
| `writeLong(long)` | `readLong()` | 8 |
| `writeFloat(float)` | `readFloat()` | 4 |
| `writeDouble(double)` | `readDouble()` | 8 |
| `writeUTF(String)` | `readUTF()` | 2 de tamanho + o texto em UTF-8 modificado |

Regras de funcionamento:

1. **Ordem big-endian.** O byte mais significativo vem primeiro, em qualquer plataforma. É isso que torna o arquivo portátil entre máquinas diferentes.
2. **O arquivo não guarda tipos.** Não há marcação dizendo "aqui começa um int". Quem lê precisa chamar os métodos **na mesma ordem e com os mesmos tipos** de quem gravou. Esse acordo é o **formato do arquivo**, e deve ser documentado.
3. **Fim do arquivo por exceção.** `readInt()` e os demais lançam `EOFException` quando não há bytes suficientes. Diferente de `BufferedReader.readLine()`, que devolve `null`, não existe valor especial possível: qualquer combinação de 4 bytes é um `int` válido.
4. **`writeUTF` é para `String`, não `writeChars`.** `writeUTF` grava o tamanho antes do texto, então `readUTF` sabe onde a `String` termina. `writeChars` grava só os caracteres, sem tamanho, e não tem método de leitura correspondente.

### 2. Gravar uma lista de inteiros e ler em outro programa

O formato escolhido é: **um `int` com a quantidade**, seguido dos valores. Gravar a quantidade no início é uma técnica comum, chamada de cabeçalho ou prefixo de tamanho: o leitor sabe de antemão quantos valores esperar.

```java
import java.io.BufferedOutputStream;
import java.io.DataOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/**
 * Grava uma lista de inteiros no arquivo binário inteiros.bin.
 * Formato: primeiro um int com a quantidade, depois cada valor (4 bytes cada).
 */
public class GravarInteiros {

    public static void main(String[] args) {
        List<Integer> notas = new ArrayList<>();
        notas.add(85);
        notas.add(-3);
        notas.add(100);
        notas.add(2147483647);      // Integer.MAX_VALUE
        notas.add(0);

        // Cadeia de decoradores: DataOutputStream -> BufferedOutputStream -> FileOutputStream
        try (DataOutputStream saida = new DataOutputStream(
                new BufferedOutputStream(new FileOutputStream("inteiros.bin")))) {

            saida.writeInt(notas.size());               // cabeçalho: quantos valores vêm a seguir
            for (int nota : notas) {                    // auto-unboxing de Integer para int
                saida.writeInt(nota);
            }
            System.out.println("Gravados " + notas.size() + " inteiros: " + notas);
            System.out.println("Bytes escritos: " + saida.size());
        } catch (IOException e) {
            System.out.println("Erro ao gravar inteiros.bin: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Gravados 5 inteiros: [85, -3, 100, 2147483647, 0]
Bytes escritos: 24
```

24 bytes = 4 do cabeçalho + 5 valores × 4 bytes. `saida.size()` devolve o total de bytes escritos pelo `DataOutputStream` até o momento. Esse número não depende do sistema operacional.

```java
import java.io.BufferedInputStream;
import java.io.DataInputStream;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

/**
 * Lê o arquivo inteiros.bin gerado por GravarInteiros, respeitando o mesmo formato:
 * um int com a quantidade, seguido dos valores.
 */
public class LerInteiros {

    public static void main(String[] args) {
        List<Integer> lidos = new ArrayList<>();

        try (DataInputStream entrada = new DataInputStream(
                new BufferedInputStream(new FileInputStream("inteiros.bin")))) {

            int quantidade = entrada.readInt();         // lê o cabeçalho primeiro
            for (int i = 0; i < quantidade; i++) {
                lidos.add(entrada.readInt());           // auto-boxing de int para Integer
            }

            System.out.println("Quantidade no cabeçalho: " + quantidade);
            System.out.println("Valores lidos: " + lidos);

            int soma = 0;
            for (int valor : lidos) {
                soma += valor;                          // estoura: MAX_VALUE + 85 + 100 - 3
            }
            System.out.println("Soma em int:  " + soma);

            long somaLong = 0;
            for (int valor : lidos) {
                somaLong += valor;
            }
            System.out.println("Soma em long: " + somaLong);
        } catch (FileNotFoundException e) {
            System.out.println("Arquivo não encontrado. Rode GravarInteiros antes.");
        } catch (IOException e) {
            System.out.println("Erro de leitura: " + e);
        }
    }
}
```

**Saída:**

```
Quantidade no cabeçalho: 5
Valores lidos: [85, -3, 100, 2147483647, 0]
Soma em int:  -2147483467
Soma em long: 2147483829
```

O programa leitor reproduz o formato: primeiro `readInt()` para o cabeçalho, depois um laço com `quantidade` leituras. Os valores voltaram idênticos, incluindo o negativo e o `Integer.MAX_VALUE`.

A soma ilustra um erro clássico que **não tem relação com o arquivo**: somar em `int` valores próximos do limite estoura silenciosamente. `2147483647 + 182` passa do maior `int` possível e "dá a volta" para o lado negativo, resultando em `-2147483467`. Acumular em `long` resolve.

Se o leitor for executado antes do gravador, o arquivo ainda não existe:

```
Arquivo não encontrado. Rode GravarInteiros antes.
```

**Leitura sem cabeçalho, até o fim do arquivo.** Quando o formato não traz a quantidade, a leitura continua até a `EOFException`. O programa abaixo lê o mesmo `inteiros.bin` dessa forma:

```java
import java.io.BufferedInputStream;
import java.io.DataInputStream;
import java.io.EOFException;
import java.io.FileInputStream;
import java.io.IOException;

/**
 * Lê inteiros.bin sem usar o cabeçalho: lê até o fim do arquivo.
 * Em DataInputStream, o fim do arquivo é sinalizado por EOFException.
 */
public class LerAteFim {

    public static void main(String[] args) {
        int contador = 0;

        try (DataInputStream entrada = new DataInputStream(
                new BufferedInputStream(new FileInputStream("inteiros.bin")))) {

            while (true) {
                int valor = entrada.readInt();
                System.out.println("int nº " + contador + ": " + valor);
                contador++;
            }
        } catch (EOFException e) {
            // Esperado: readInt não encontrou mais 4 bytes
            System.out.println("Fim do arquivo após " + contador + " inteiros.");
        } catch (IOException e) {
            System.out.println("Erro de leitura: " + e);
        }
    }
}
```

**Saída:**

```
int nº 0: 5
int nº 1: 85
int nº 2: -3
int nº 3: 100
int nº 4: 2147483647
int nº 5: 0
Fim do arquivo após 6 inteiros.
```

Foram lidos **6** inteiros, não 5: o primeiro, `5`, é o cabeçalho, que esse leitor não conhece e trata como dado. É a demonstração prática da regra 2: o arquivo não sabe o que é cabeçalho e o que é valor, só o formato combinado sabe. Um leitor que ignora o formato produz resultado errado **sem nenhuma exceção**.

**Erro comum: ler fora de ordem.** O exemplo a seguir grava `int`, `double` e `boolean`, e depois lê começando pelo `double`:

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

/**
 * Mostra que o arquivo binário não guarda tipos: quem lê precisa
 * usar a mesma ordem e os mesmos métodos de quem gravou.
 */
public class LeituraForaDeOrdem {

    public static void main(String[] args) throws IOException {
        // Gravação: int (matrícula), double (média), boolean (aprovado)
        try (DataOutputStream saida = new DataOutputStream(new FileOutputStream("aluno.bin"))) {
            saida.writeInt(2026001);
            saida.writeDouble(8.75);
            saida.writeBoolean(true);
        }

        // Leitura correta: mesma ordem, mesmos tipos
        try (DataInputStream entrada = new DataInputStream(new FileInputStream("aluno.bin"))) {
            System.out.println("Correta:  matrícula " + entrada.readInt()
                    + ", média " + entrada.readDouble()
                    + ", aprovado " + entrada.readBoolean());
        }

        // Leitura errada: double antes do int. Nenhuma exceção, só lixo
        try (DataInputStream entrada = new DataInputStream(new FileInputStream("aluno.bin"))) {
            System.out.println("Errada:   média " + entrada.readDouble()
                    + ", matrícula " + entrada.readInt()
                    + ", aprovado " + entrada.readBoolean());
        }
    }
}
```

**Saída:**

```
Correta:  matrícula 2026001, média 8.75, aprovado true
Errada:   média 4.29916612607508E-308, matrícula 0, aprovado true
```

O arquivo tem 13 bytes: 4 do `int`, 8 do `double`, 1 do `boolean`. A leitura errada fez `readDouble()` consumir os 8 primeiros bytes, ou seja, o `int` inteiro e metade do `double`, e montar com eles um número sem sentido. Em seguida, `readInt()` leu os 4 bytes finais do `double` 8.75, que são zeros, e `readBoolean()` leu o último byte, que por coincidência é o `true` correto. **Nenhuma exceção foi lançada**: para o `DataInputStream`, qualquer sequência de bytes é um valor válido. Por isso formatos binários reais costumam começar com um número mágico e uma versão, que o leitor confere antes de prosseguir: o `.class` do Java começa com `CA FE BA BE`.

### Erros comuns desta seção

1. **Ler em ordem ou tipo diferente da gravação.** Produz lixo silencioso, como mostrado.
2. **Usar `while (entrada.available() > 0)` para detectar o fim.** `available()` informa quantos bytes podem ser lidos **sem bloquear**, não quantos faltam no arquivo; em streams de rede ou com buffer, pode devolver 0 antes do fim. Use cabeçalho de quantidade ou `EOFException`.
3. **Esquecer o `BufferedOutputStream`.** Sem buffer, cada `writeInt` pode virar uma chamada ao sistema operacional para gravar 4 bytes. Em milhões de valores, a diferença de desempenho é grande.
4. **Não fechar o stream de saída.** Com buffer, os últimos bytes ficam na memória e o arquivo termina truncado, e o leitor recebe `EOFException` antes do previsto.
5. **Usar `writeChars` para `String`.** Não há como ler de volta sem saber o tamanho; use `writeUTF`/`readUTF`.

### Síntese da seção

- `DataOutputStream`/`DataInputStream` convertem primitivos e `String` em bytes, em big-endian, com tamanhos fixos.
- São decoradores: o destino real é o stream que recebem no construtor.
- O arquivo não guarda tipos; leitor e gravador precisam seguir o mesmo formato, na mesma ordem.
- O fim do arquivo é sinalizado por `EOFException`. Um cabeçalho com a quantidade evita depender dela.

### Referências

- ORACLE. *The Java Tutorials: Data Streams*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/datastreams.html](https://docs.oracle.com/javase/tutorial/essential/io/datastreams.html)
- ORACLE. *Java SE 21 API: java.io.DataOutputStream*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/DataOutputStream.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/DataOutputStream.html)
- ORACLE. *Java SE 21 API: java.io.DataInput* (formato UTF-8 modificado). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/DataInput.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/DataInput.html)
- GAMMA, E.; HELM, R.; JOHNSON, R.; VLISSIDES, J. *Design Patterns: Elements of Reusable Object-Oriented Software*. Reading: Addison-Wesley, 1994. Padrão Decorator.
- ORACLE. *The Java Virtual Machine Specification, Java SE 21 Edition*, seção 4.1 (The ClassFile Structure). Disponível em: [https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.1](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html#jvms-4.1)

---

## 6. Escrita com `Formatter`

### 1. O que é a classe `Formatter` e quais suas vantagens

`java.util.Formatter` é um **interpretador de strings de formato** no estilo do `printf` da linguagem C. Ele recebe um texto com **especificadores** (`%s`, `%d`, `%.2f`...) e uma lista de argumentos, converte cada argumento conforme o especificador correspondente e envia o resultado para um **destino**. O destino é definido no construtor:

| Construtor | Destino |
|---|---|
| `new Formatter()` | Um `StringBuilder` interno, lido com `toString()` |
| `new Formatter(String nomeArquivo)` | Arquivo, criado ou truncado |
| `new Formatter(String nomeArquivo, String charset, Locale locale)` | Arquivo, com charset e `Locale` explícitos |
| `new Formatter(File arquivo)` / `new Formatter(OutputStream saida)` | Arquivo ou qualquer stream de bytes |
| `new Formatter(Appendable destino)` | Qualquer objeto que aceite texto, como `StringBuilder` |

`System.out.printf` e `String.format` usam um `Formatter` internamente, então a sintaxe é a mesma já conhecida do console. A estrutura de um especificador é:

```
%[índice$][flags][largura][.precisão]conversão
```

| Especificador | Resultado para o argumento | Observação |
|---|---|---|
| `%s` | `"Ana"` → `Ana` | Qualquer objeto, via `toString()` |
| `%-10s` | `"Ana"` → `Ana       ` | Largura 10, alinhado à esquerda (`-`) |
| `%5d` | `21` → `   21` | Inteiro, largura 5, alinhado à direita |
| `%12.2f` | `1500.5` → `     1500.50` | Real, largura 12, 2 casas decimais |
| `%,d` | `1234567` → `1,234,567` (US) | Separador de milhar, conforme o `Locale` |
| `%08.3f` | `3.14159` → `0003.142` | Preenche com zeros |
| `%x` / `%e` | `255` → `ff` / `12345.6` → `1.234560e+04` | Hexadecimal / notação científica |
| `%n` | | Quebra de linha do sistema |
| `%%` | | O caractere `%` |

**Vantagens:**

1. **Colunas alinhadas** com largura fixa, sem calcular espaços à mão.
2. **Controle de precisão** numérica, com arredondamento correto (`98765.432` com `%.2f` vira `98765.43`).
3. **`Locale` explícito**, que decide separador decimal e de milhar.
4. **Um único texto de formato** descreve a linha inteira, o que deixa o código mais legível que uma concatenação longa.
5. **Mesmo código para destinos diferentes**: console, `String`, arquivo, stream.

**Diferenças em relação aos outros escritores:** os métodos de `Formatter` **não lançam `IOException`**. Erros de E/S durante a escrita ficam guardados e podem ser consultados com `ioException()`. O construtor com nome de arquivo lança `FileNotFoundException` (checada), e um especificador incompatível com o argumento lança uma subclasse de `IllegalFormatException` (não checada). Depois de `close()`, qualquer chamada a `format` lança `FormatterClosedException`. `Formatter` implementa `Closeable`, então funciona com `try-with-resources`.

### 2. Gravar um arquivo com dados tabulados (nome, idade, saldo)

```java
import java.io.FileNotFoundException;
import java.io.UnsupportedEncodingException;
import java.util.Formatter;
import java.util.Locale;

/**
 * Grava clientes.txt com colunas alinhadas (nome, idade, saldo) usando Formatter.
 */
public class GravarClientes {

    public static void main(String[] args) {
        String[] nomes = {"Ana", "Bruno", "Carla", "Diego"};
        int[] idades = {21, 19, 34, 47};
        double[] saldos = {1500.5, -230.0, 98765.432, 0.0};

        // Locale.US fixa o ponto como separador decimal, qualquer que seja o idioma da máquina
        try (Formatter arquivo = new Formatter("clientes.txt", "UTF-8", Locale.US)) {
            arquivo.format("%-10s %5s %12s%n", "NOME", "IDADE", "SALDO");     // cabeçalho
            for (int i = 0; i < nomes.length; i++) {
                arquivo.format("%-10s %5d %12.2f%n", nomes[i], idades[i], saldos[i]);
            }
            System.out.println("Gravados " + nomes.length + " clientes em clientes.txt");
        } catch (FileNotFoundException e) {
            // Não foi possível abrir/criar o arquivo (caminho inválido, sem permissão)
            System.out.println("Não foi possível abrir clientes.txt: " + e.getMessage());
        } catch (UnsupportedEncodingException e) {
            System.out.println("Codificação não suportada: " + e.getMessage());
        }
    }
}
```

**Saída no console:**

```
Gravados 4 clientes em clientes.txt
```

**Conteúdo de `clientes.txt`:**

```
NOME       IDADE        SALDO
Ana           21      1500.50
Bruno         19      -230.00
Carla         34     98765.43
Diego         47         0.00
```

Explicação por blocos:

- **Arrays paralelos** (`nomes`, `idades`, `saldos`) mantêm o exemplo focado no `Formatter`. Num sistema real, os dados estariam numa `List<Cliente>`, com uma classe de domínio, e o laço chamaria os getters.
- **`Locale.US`** fixa o **ponto** como separador decimal. Sem ele, o `Formatter` usaria o `Locale` padrão da máquina; numa máquina configurada em português, o arquivo sairia com `1500,50`, e um programa de leitura configurado de outra forma falharia. O arquivo passa a ter **um formato só**, independente de onde foi gerado.
- **`"%-10s %5s %12s%n"`** formata o cabeçalho com as **mesmas larguras** das linhas de dados, o que mantém as colunas alinhadas. O nome fica à esquerda (`-`); os números ficam à direita, como é convenção em tabelas.
- **`%12.2f`** arredondou `98765.432` para `98765.43` e completou `-230.0` e `0.0` com duas casas.
- **`%n`** usa a quebra de linha do sistema. Por isso cada linha deste arquivo ocupa 2 bytes a mais no Windows.
- **Os dois `catch`** tratam as exceções checadas do construtor. Nenhum `catch` de `IOException` é necessário para `format`, pelos motivos explicados no item 1.

**Erro comum: especificador incompatível com o tipo.** A string de formato é texto comum para o compilador, que não confere se `%d` recebe um número:

```java
import java.util.Formatter;
import java.util.Locale;

/**
 * Erro comum: especificador de formato incompatível com o tipo do argumento.
 * O compilador não confere a String de formato; o erro só aparece em execução.
 */
public class FormatoInvalido {

    public static void main(String[] args) throws Exception {
        try (Formatter arquivo = new Formatter("saida.txt", "UTF-8", Locale.US)) {
            String idade = "21";                         // veio de um campo de texto
            arquivo.format("%-10s %5d%n", "Ana", idade); // %d exige número inteiro
        }
    }
}
```

**Saída** (código de saída 1):

```
Exception in thread "main" java.util.IllegalFormatConversionException: d != java.lang.String
	at java.base/java.util.Formatter$FormatSpecifier.failConversion(Formatter.java:4515)
	at java.base/java.util.Formatter$FormatSpecifier.printInteger(Formatter.java:3066)
	at java.base/java.util.Formatter$FormatSpecifier.print(Formatter.java:3021)
	at java.base/java.util.Formatter.format(Formatter.java:2791)
	at java.base/java.util.Formatter.format(Formatter.java:2728)
	at FormatoInvalido.main(FormatoInvalido.java:13)
```

A mensagem `d != java.lang.String` diz que a conversão `d` recebeu uma `String`. A última linha do stack trace aponta a linha 13 do programa, a chamada a `format`. A correção é converter antes (`Integer.parseInt(idade)`) ou usar `%5s`. Como o erro só aparece em execução, testar a saída formatada com dados reais é a única garantia. IDEs como o IntelliJ IDEA e ferramentas de análise estática como o Error Prone também alertam sobre esses casos.

### Síntese da seção

- `Formatter` aplica especificadores `%[flags][largura][.precisão]conversão` e envia o resultado a um destino escolhido no construtor.
- Largura e alinhamento produzem colunas; precisão controla casas decimais com arredondamento.
- Defina o `Locale` explicitamente ao gravar arquivos que outro programa vai ler.
- `format` não lança `IOException` (consulte `ioException()`); erros de especificador são `IllegalFormatException`, detectados só em execução.

### Referências

- ORACLE. *Java SE 21 API: java.util.Formatter* (sintaxe completa dos especificadores). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html)
- ORACLE. *The Java Tutorials: Formatting Numeric Print Output*. Disponível em: [https://docs.oracle.com/javase/tutorial/java/data/numberformat.html](https://docs.oracle.com/javase/tutorial/java/data/numberformat.html)
- DEITEL, P.; DEITEL, H. *Java: How to Program, Early Objects*. 11. ed. Hoboken: Pearson, 2018. Cap. 15, seção sobre arquivos de texto sequenciais com `Formatter` e `Scanner`.

---

## 7. Leitura com `Scanner`

### 1. Ler o arquivo gerado pelo `Formatter` e imprimir no console

`java.util.Scanner` divide a entrada em **tokens**, separados por um delimitador (por padrão, qualquer sequência de espaços, tabulações e quebras de linha), e converte cada token para o tipo pedido. É a mesma classe usada para ler do teclado; apenas a origem muda no construtor.

Os métodos aparecem em pares, um que **consulta** e outro que **consome**:

| Consulta (não avança) | Consome (avança) | Lê |
|---|---|---|
| `hasNext()` | `next()` | O próximo token, como `String` |
| `hasNextInt()` | `nextInt()` | O próximo token, como `int` |
| `hasNextDouble()` | `nextDouble()` | O próximo token, como `double`, segundo o `Locale` |
| `hasNextLine()` | `nextLine()` | O restante da linha atual |

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.Locale;
import java.util.Scanner;

/**
 * Lê clientes.txt (gerado por GravarClientes) com Scanner e imprime os dados.
 */
public class LerClientes {

    // Locale de EXIBIÇÃO: independente do Locale em que o arquivo foi gravado
    private static final Locale BRASIL = Locale.of("pt", "BR");

    public static void main(String[] args) {
        // Scanner(Path, String) lança IOException; try-with-resources fecha o arquivo
        try (Scanner entrada = new Scanner(Path.of("clientes.txt"), "UTF-8")) {
            entrada.useLocale(Locale.US);               // o mesmo Locale usado na gravação

            entrada.nextLine();                         // descarta a linha de cabeçalho

            System.out.printf(BRASIL, "%-10s %6s %14s%n", "Cliente", "Idade", "Saldo (R$)");
            double total = 0;
            int quantidade = 0;
            while (entrada.hasNext()) {
                String nome = entrada.next();           // token até o próximo espaço
                int idade = entrada.nextInt();
                double saldo = entrada.nextDouble();

                System.out.printf(BRASIL, "%-10s %6d %14.2f%n", nome, idade, saldo);
                total += saldo;
                quantidade++;
            }
            System.out.printf(BRASIL, "%d clientes, saldo total %.2f%n", quantidade, total);
        } catch (IOException e) {
            System.out.println("Não foi possível abrir clientes.txt: " + e.getMessage());
        }
    }
}
```

**Saída** (com `clientes.txt` gerado pelo `GravarClientes` da seção anterior):

```
Cliente     Idade     Saldo (R$)
Ana            21        1500,50
Bruno          19        -230,00
Carla          34       98765,43
Diego          47           0,00
4 clientes, saldo total 100035,93
```

Explicação por blocos:

- **`new Scanner(Path.of("clientes.txt"), "UTF-8")`** abre o arquivo com o mesmo charset da gravação. Esse construtor lança `IOException` se o arquivo não puder ser aberto. Com `Scanner(File)`, a exceção seria `FileNotFoundException`.
- **`useLocale(Locale.US)`** espelha a decisão do gravador. É isso que faz `nextDouble()` aceitar `1500.50`. O formato do arquivo é um **contrato entre dois programas**, e o `Locale` faz parte dele.
- **`entrada.nextLine()`** consome a linha de cabeçalho inteira antes do laço, sem tentar converter `NOME IDADE SALDO` em dados.
- **`while (entrada.hasNext())`** repete enquanto houver tokens. Cada volta consome exatamente três tokens (`next`, `nextInt`, `nextDouble`), na mesma ordem em que o `Formatter` os gravou: a mesma regra de ordem vista em arquivos binários, agora em texto.
- **As colunas extras de espaço são irrelevantes** para o `Scanner`: o delimitador padrão trata qualquer quantidade de espaços como um único separador. O alinhamento serve aos humanos; o `Scanner` só enxerga tokens.
- **A exibição usa `Locale` brasileiro** (`BRASIL`), por isso aparece `1500,50`. O arquivo está em formato americano e o console em formato brasileiro: o `Locale` de leitura e o de exibição são decisões independentes. Isso é a separação entre o **formato de armazenamento**, fixo e técnico, e o **formato de apresentação**, voltado ao usuário.

### 2. Como lidar com erros de leitura e formatação

Os erros possíveis ao ler um arquivo com `Scanner`:

| Exceção | Quando ocorre | Checada? |
|---|---|---|
| `NoSuchFileException` / `FileNotFoundException` | O arquivo não existe (construtor com `Path` / com `File`) | Sim |
| `InputMismatchException` | O token existe, mas não é do tipo pedido (`"dezenove"` em `nextInt`) | Não |
| `NoSuchElementException` | Não há mais tokens (linha ou arquivo terminou antes do esperado) | Não |
| `IllegalStateException` | O `Scanner` já foi fechado | Não |

`InputMismatchException` é **subclasse** de `NoSuchElementException`, o que obriga a capturá-la primeiro quando as duas estiverem no mesmo `try`.

**Erro comum 1: `Locale` diferente entre gravação e leitura.** O programa abaixo lê o mesmo `clientes.txt` com `Locale` brasileiro:

```java
import java.io.IOException;
import java.nio.file.Path;
import java.util.Locale;
import java.util.Scanner;

/**
 * Erro comum: ler com um Locale diferente do usado na gravação.
 * Em pt-BR o separador decimal é a vírgula, e "1500.50" não é um double válido.
 */
public class LerClientesLocaleErrado {

    public static void main(String[] args) throws IOException {
        try (Scanner entrada = new Scanner(Path.of("clientes.txt"), "UTF-8")) {
            entrada.useLocale(Locale.of("pt", "BR"));
            entrada.nextLine();

            String nome = entrada.next();
            int idade = entrada.nextInt();
            double saldo = entrada.nextDouble();        // InputMismatchException aqui
            System.out.println(nome + " " + idade + " " + saldo);
        }
    }
}
```

**Saída** (código de saída 1):

```
Exception in thread "main" java.util.InputMismatchException
	at java.base/java.util.Scanner.throwFor(Scanner.java:947)
	at java.base/java.util.Scanner.next(Scanner.java:1602)
	at java.base/java.util.Scanner.nextDouble(Scanner.java:2573)
	at LerClientesLocaleErrado.main(LerClientesLocaleErrado.java:19)
```

O stack trace aponta a linha 19, o `nextDouble()`. Em `pt-BR`, o separador decimal é a vírgula e o ponto é separador de **milhar**, então `1500.50` não forma um número válido. O caso oposto é mais perigoso: com `Locale.US`, o token `1,500` é aceito como **1500.0**, porque a vírgula é lida como separador de milhar. Um saldo gravado como `1,500` em notação brasileira, ou seja, um e meio, não quebra o programa: vira mil e quinhentos. Esse é o motivo de fixar o `Locale` nos dois lados.

Omitir o `useLocale` cria o mesmo problema de forma mais escondida: sem ele, o `Scanner` usa o `Locale` padrão da máquina. O mesmo programa funcionaria numa máquina configurada em inglês e falharia numa configurada em português, o tipo de erro que só aparece na máquina do usuário.

**Erro comum 2: um `Scanner` único para um arquivo com linhas defeituosas.** Quando `nextInt()` lança `InputMismatchException`, o token problemático **não é consumido**. Se o programa capturar a exceção e seguir no laço, a próxima leitura encontra o mesmo token, e as leituras seguintes ficam desalinhadas: a idade de uma linha é lida como nome da próxima.

A solução é ler **uma linha por vez** e analisar cada linha com um `Scanner` próprio. Um erro fica confinado à sua linha:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;
import java.util.InputMismatchException;
import java.util.List;
import java.util.Locale;
import java.util.NoSuchElementException;
import java.util.Scanner;

/**
 * Leitura tolerante a falhas: cada linha é analisada separadamente,
 * linhas com erro são relatadas e ignoradas, e as válidas são processadas.
 */
public class LerClientesRobusto {

    public static void main(String[] args) throws IOException {
        Path arquivo = Path.of("clientes-com-erros.txt");

        // Preparação do cenário: arquivo com três linhas defeituosas
        Files.write(arquivo, List.of(
                "Ana        21      1500.50",
                "Bruno      dezenove -230.00",      // idade não numérica
                "Carla      34",                    // falta o saldo
                "Diego      47     12,5",           // vírgula decimal
                "Elisa      28       410.00"));

        processar(arquivo);
        processar(Path.of("nao-existe.txt"));
    }

    private static void processar(Path arquivo) {
        System.out.println("== " + arquivo);
        try (Scanner arquivoScanner = new Scanner(arquivo, "UTF-8")) {
            int numeroLinha = 0;
            int validas = 0;
            while (arquivoScanner.hasNextLine()) {
                String linha = arquivoScanner.nextLine();
                numeroLinha++;

                // Um Scanner por linha: um erro não desalinha a leitura das próximas
                try (Scanner campos = new Scanner(linha)) {
                    campos.useLocale(Locale.US);
                    String nome = campos.next();
                    int idade = campos.nextInt();
                    double saldo = campos.nextDouble();
                    System.out.printf(Locale.US, "  linha %d ok: %s, %d anos, saldo %.2f%n",
                            numeroLinha, nome, idade, saldo);
                    validas++;
                } catch (InputMismatchException e) {
                    // Subclasse de NoSuchElementException: precisa vir antes
                    System.out.println("  linha " + numeroLinha + " ignorada: campo com tipo errado -> " + linha);
                } catch (NoSuchElementException e) {
                    System.out.println("  linha " + numeroLinha + " ignorada: campo faltando -> " + linha);
                }
            }
            System.out.println("  " + validas + " de " + numeroLinha + " linhas válidas");
        } catch (NoSuchFileException e) {
            System.out.println("  arquivo não encontrado: " + e.getFile());
        } catch (IOException e) {
            System.out.println("  erro de E/S: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
== clientes-com-erros.txt
  linha 1 ok: Ana, 21 anos, saldo 1500.50
  linha 2 ignorada: campo com tipo errado -> Bruno      dezenove -230.00
  linha 3 ignorada: campo faltando -> Carla      34
  linha 4 ignorada: campo com tipo errado -> Diego      47     12,5
  linha 5 ok: Elisa, 28 anos, saldo 410.00
  2 de 5 linhas válidas
== nao-existe.txt
  arquivo não encontrado: nao-existe.txt
```

Cada linha defeituosa recebeu um diagnóstico específico:

- **Linha 2:** `dezenove` não é `int` → `InputMismatchException`.
- **Linha 3:** faltou o saldo; `nextDouble()` não encontrou token → `NoSuchElementException`.
- **Linha 4:** `12,5` não é `double` em `Locale.US` → `InputMismatchException`. Não houve leitura silenciosa como `125` porque o separador de milhar exige grupos de três dígitos depois da vírgula.
- **Arquivo inexistente:** `NoSuchFileException`, tratada no `try` externo, sem afetar o processamento do primeiro arquivo.

Decisões de projeto envolvidas:

1. **Dois níveis de `try`.** O externo trata falhas do **arquivo** (não abre); o interno trata falhas de **uma linha**. Cada nível decide o escopo do que é abandonado.
2. **Relatar, não esconder.** Cada linha ignorada é informada com número e conteúdo. Descartar dados em silêncio é pior que parar o programa.
3. **Alternativa sem exceção.** Para validação simples, `hasNextInt()` e `hasNextDouble()` permitem testar antes de consumir, seguindo o princípio de não usar exceção no lugar de uma validação que cabe antes da operação. A versão com exceções foi escolhida aqui por cobrir de uma vez os três tipos de falha.

### Erros comuns desta seção

1. **Não fixar o `Locale`** de `Scanner` e `Formatter`. O programa passa a depender da configuração da máquina.
2. **Continuar com o mesmo `Scanner` após `InputMismatchException`** sem descartar o token. Gera laço infinito ou leitura desalinhada.
3. **Misturar `nextInt()` e `nextLine()`.** `nextInt()` não consome a quebra de linha, então o `nextLine()` seguinte devolve uma linha vazia.
4. **Capturar `NoSuchElementException` antes de `InputMismatchException`.** Não compila, porque a subclasse ficaria inalcançável.
5. **Nomes com espaço em arquivos separados por espaço.** `"Ana Maria"` vira dois tokens. Use um delimitador próprio, como `useDelimiter(";")`, ou leia a linha e use `split`.

### Síntese da seção

- `Scanner` divide o texto em tokens e converte cada um; os pares `hasNextX`/`nextX` consultam e consomem.
- A leitura deve espelhar a gravação: mesma ordem, mesmo charset, mesmo `Locale`.
- `InputMismatchException` (tipo errado) é subclasse de `NoSuchElementException` (token ausente) e não consome o token.
- Para arquivos com linhas possivelmente defeituosas, leia linha a linha e analise cada uma isoladamente.

### Referências

- ORACLE. *Java SE 21 API: java.util.Scanner*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Scanner.html)
- ORACLE. *The Java Tutorials: Scanning*. Disponível em: [https://docs.oracle.com/javase/tutorial/essential/io/scanning.html](https://docs.oracle.com/javase/tutorial/essential/io/scanning.html)
- ORACLE. *Java SE 21 API: java.util.Locale*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Locale.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Locale.html)
- SCHILDT, H. *Java: The Complete Reference*. 12. ed. New York: McGraw Hill, 2021. Capítulos sobre `java.util` (Formatter e Scanner) e sobre E/S.

---

## 8. Serialização de Objetos

### 1. O que é serialização em Java

**Serialização** é o processo de converter o **estado de um objeto** em uma **sequência de bytes**, que pode ser gravada em arquivo, enviada pela rede ou guardada em memória. **Desserialização** é o processo inverso: a partir dos bytes, criar na memória um novo objeto com o mesmo estado.

As seções anteriores gravavam **valores**: texto com `Formatter`, primitivos com `DataOutputStream`. Para gravar um objeto `Conta` com esses recursos, seria preciso escrever cada atributo à mão e, na leitura, reconstruir o objeto chamando o construtor. A serialização automatiza esse trabalho e vai além: grava também o **nome da classe**, os **tipos** dos atributos e os **objetos referenciados**.

As peças:

| Elemento | Papel |
|---|---|
| `java.io.Serializable` | **Interface marcadora**: não tem nenhum método. Implementá-la é a autorização para que objetos da classe sejam serializados |
| `ObjectOutputStream.writeObject(Object)` | Serializa o objeto e todo o **grafo** de objetos alcançáveis a partir dele |
| `ObjectInputStream.readObject()` | Desserializa e devolve `Object`, que precisa de *cast* |
| `transient` | Modificador de atributo: o valor **não** é gravado e volta com o padrão do tipo (`null`, `0`, `false`) |
| `static` | Atributos de classe não fazem parte do estado do objeto e não são gravados |
| `serialVersionUID` | Constante `private static final long` que identifica a versão da classe |

`ObjectOutputStream` e `ObjectInputStream` são decoradores, como `DataOutputStream`. Elas inclusive implementam `DataOutput` e `DataInput`, então também gravam primitivos.

O exemplo usa duas classes de domínio com **composição**: uma `Conta` tem um `Titular`.

```java
import java.io.Serializable;

/**
 * Titular de uma conta. Precisa ser Serializable porque Conta o referencia:
 * a serialização grava o grafo inteiro de objetos.
 */
public class Titular implements Serializable {

    private static final long serialVersionUID = 1L;

    private final String nome;
    private final String cpf;

    public Titular(String nome, String cpf) {
        this.nome = nome;
        this.cpf = cpf;
    }

    public String getNome() {
        return nome;
    }

    @Override
    public String toString() {
        return nome + " (" + cpf + ")";
    }
}
```

```java
import java.io.Serializable;

/**
 * Conta bancária serializável.
 * - serialVersionUID: identifica a versão da classe no arquivo.
 * - transient: o campo não é gravado; volta com o valor padrão do tipo.
 * - static: pertence à classe, não ao objeto, e também não é gravado.
 */
public class Conta implements Serializable {

    private static final long serialVersionUID = 1L;

    private static int contasCriadas = 0;      // contador da classe, fora do arquivo

    private final int numero;
    private final Titular titular;             // composição: também será serializado
    private double saldo;
    private transient String senha;            // dado sensível: nunca vai para o disco

    public Conta(int numero, Titular titular, double saldo, String senha) {
        this.numero = numero;
        this.titular = titular;
        this.saldo = saldo;
        this.senha = senha;
        contasCriadas++;
    }

    public static int getContasCriadas() {
        return contasCriadas;
    }

    public Titular getTitular() {
        return titular;
    }

    @Override
    public String toString() {
        return String.format("Conta %d | %s | saldo %.2f | senha %s", numero, titular, saldo, senha);
    }
}
```

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

/**
 * Grava uma lista de contas em contas.ser e lê de volta.
 */
public class SerializarContas {

    public static void main(String[] args) {
        Locale.setDefault(Locale.US);                     // formatação estável dos números

        Titular ana = new Titular("Ana", "111.222.333-44");
        List<Conta> contas = new ArrayList<>();
        contas.add(new Conta(1001, ana, 1500.50, "s3nh@"));
        contas.add(new Conta(1002, ana, 320.00, "0utr@"));      // mesmo titular nas duas
        contas.add(new Conta(2001, new Titular("Bruno", "555.666.777-88"), 0.0, "abc123"));

        System.out.println("Antes de gravar:");
        for (Conta c : contas) {
            System.out.println("  " + c);
        }

        // SERIALIZAÇÃO: objeto -> sequência de bytes
        try (ObjectOutputStream saida = new ObjectOutputStream(new FileOutputStream("contas.ser"))) {
            saida.writeObject(contas);                    // grava a lista e tudo o que ela alcança
        } catch (IOException e) {
            System.out.println("Erro ao serializar: " + e);
            return;
        }

        // DESSERIALIZAÇÃO: sequência de bytes -> novos objetos na memória
        try (ObjectInputStream entrada = new ObjectInputStream(new FileInputStream("contas.ser"))) {
            @SuppressWarnings("unchecked")
            List<Conta> lidas = (List<Conta>) entrada.readObject();   // devolve Object: precisa de cast

            System.out.println("Depois de ler:");
            for (Conta c : lidas) {
                System.out.println("  " + c);
            }

            System.out.println("Mesmo objeto da memória original? " + (lidas.get(0) == contas.get(0)));
            System.out.println("Titular compartilhado preservado? "
                    + (lidas.get(0).getTitular() == lidas.get(1).getTitular()));
            System.out.println("Construtor chamado na leitura? contasCriadas = " + Conta.getContasCriadas());
        } catch (IOException e) {
            System.out.println("Erro ao desserializar: " + e);
        } catch (ClassNotFoundException e) {
            System.out.println("Classe do objeto gravado não está no classpath: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Antes de gravar:
  Conta 1001 | Ana (111.222.333-44) | saldo 1500.50 | senha s3nh@
  Conta 1002 | Ana (111.222.333-44) | saldo 320.00 | senha 0utr@
  Conta 2001 | Bruno (555.666.777-88) | saldo 0.00 | senha abc123
Depois de ler:
  Conta 1001 | Ana (111.222.333-44) | saldo 1500.50 | senha null
  Conta 1002 | Ana (111.222.333-44) | saldo 320.00 | senha null
  Conta 2001 | Bruno (555.666.777-88) | saldo 0.00 | senha null
Mesmo objeto da memória original? false
Titular compartilhado preservado? true
Construtor chamado na leitura? contasCriadas = 3
```

O que a saída demonstra:

1. **Uma chamada grava tudo.** `writeObject(contas)` gravou a `ArrayList` (que é `Serializable`), as três `Conta` e os dois `Titular`. O mecanismo percorre o grafo de referências automaticamente.
2. **`transient` funcionou.** Saldo, número e titular voltaram; a senha voltou `null`. Dado sensível não deve ir para o disco em texto recuperável, e `transient` é a forma de excluí-lo.
3. **Objetos novos.** `lidas.get(0) == contas.get(0)` é `false`: a desserialização cria **outros** objetos, com o mesmo estado. Serialização copia estado, não identidade entre execuções.
4. **Referências compartilhadas preservadas.** As contas 1001 e 1002 apontavam para o **mesmo** `Titular` antes de gravar, e continuam apontando para um único objeto depois de ler. O `ObjectOutputStream` grava cada objeto uma vez e usa referências internas nas repetições. Por isso ciclos (A aponta para B, B aponta para A) também funcionam sem laço infinito.
5. **O construtor de `Conta` não foi chamado.** O contador `static` continuou em 3, o número de contas criadas antes da gravação. A desserialização preenche os atributos diretamente a partir dos bytes. A consequência é importante: **validações feitas no construtor não são aplicadas a objetos desserializados**. Um arquivo adulterado com saldo inválido seria aceito sem passar pelo construtor.
6. **`readObject` exige tratar `ClassNotFoundException`**, que ocorre quando o arquivo menciona uma classe ausente no classpath de quem lê. A anotação `@SuppressWarnings("unchecked")` está ali porque o *cast* para `List<Conta>` não pode ser verificado em tempo de execução: o tipo genérico não existe no bytecode.

**Erro comum 1: objeto do grafo que não é `Serializable`.** `Cliente` implementa `Serializable`, mas tem um atributo `Endereco`, que não implementa:

```java
/**
 * Classe que NÃO implementa Serializable.
 */
public class Endereco {

    private final String cidade;

    public Endereco(String cidade) {
        this.cidade = cidade;
    }
}
```

```java
import java.io.Serializable;

/**
 * Cliente é Serializable, mas referencia um Endereco que não é.
 */
public class Cliente implements Serializable {

    private static final long serialVersionUID = 1L;

    private final String nome;
    private final Endereco endereco;

    public Cliente(String nome, Endereco endereco) {
        this.nome = nome;
        this.endereco = endereco;
    }
}
```

```java
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectOutputStream;

/**
 * Erro comum: um objeto do grafo não implementa Serializable.
 */
public class ErroNaoSerializavel {

    public static void main(String[] args) throws IOException {
        Cliente cliente = new Cliente("Ana", new Endereco("Brasília"));

        try (ObjectOutputStream saida = new ObjectOutputStream(new FileOutputStream("cliente.ser"))) {
            saida.writeObject(cliente);
        }
    }
}
```

**Saída** (código de saída 1):

```
Exception in thread "main" java.io.NotSerializableException: Endereco
	at java.base/java.io.ObjectOutputStream.writeObject0(ObjectOutputStream.java:1200)
	at java.base/java.io.ObjectOutputStream.defaultWriteFields(ObjectOutputStream.java:1585)
	at java.base/java.io.ObjectOutputStream.writeSerialData(ObjectOutputStream.java:1542)
	at java.base/java.io.ObjectOutputStream.writeOrdinaryObject(ObjectOutputStream.java:1451)
	at java.base/java.io.ObjectOutputStream.writeObject0(ObjectOutputStream.java:1194)
	at java.base/java.io.ObjectOutputStream.writeObject(ObjectOutputStream.java:358)
	at ErroNaoSerializavel.main(ErroNaoSerializavel.java:14)
```

A mensagem é o nome da classe que falhou, `Endereco`. A última linha aponta a linha 14 de `ErroNaoSerializavel.java`, o `writeObject`. As linhas intermediárias mostram o mecanismo percorrendo o grafo: `writeObject0` do `Cliente`, `defaultWriteFields` gravando seus atributos, e um novo `writeObject0`, agora do `Endereco`, que falha. Implementar `Serializable` numa classe não torna serializáveis os objetos que ela referencia. As correções possíveis são fazer `Endereco implements Serializable` ou, se o endereço não deve ser gravado, declarar o atributo como `transient`.

**Erro comum 2: alterar a classe depois de gravar.** O `serialVersionUID` é gravado junto com o objeto. Na leitura, se o valor no arquivo for diferente do valor da classe carregada, a leitura é recusada. No exemplo, `produto.ser` foi gravado com a versão 1 de `Produto`:

```java
import java.io.Serializable;

public class Produto implements Serializable {

    private static final long serialVersionUID = 1L;    // versão 1

    private final String nome;

    public Produto(String nome) {
        this.nome = nome;
    }

    @Override
    public String toString() {
        return "Produto " + nome;
    }
}
```

```java
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectOutputStream;

public class GravarProduto {

    public static void main(String[] args) throws IOException {
        try (ObjectOutputStream saida = new ObjectOutputStream(new FileOutputStream("produto.ser"))) {
            saida.writeObject(new Produto("Caderno"));
        }
        System.out.println("produto.ser gravado com a versão 1 da classe Produto");
    }
}
```

```
produto.ser gravado com a versão 1 da classe Produto
```

Depois, a classe evoluiu para a versão 2, com um atributo novo, e o arquivo antigo foi lido por ela:

```java
import java.io.Serializable;

public class Produto implements Serializable {

    private static final long serialVersionUID = 2L;    // versão 2: mudança incompatível declarada

    private final String nome;
    private double preco;                               // campo novo

    public Produto(String nome, double preco) {
        this.nome = nome;
        this.preco = preco;
    }

    @Override
    public String toString() {
        return "Produto " + nome + " por " + preco;
    }
}
```

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InvalidClassException;
import java.io.ObjectInputStream;

public class LerProduto {

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        try (ObjectInputStream entrada = new ObjectInputStream(new FileInputStream("produto.ser"))) {
            Produto p = (Produto) entrada.readObject();
            System.out.println("Lido: " + p);
        } catch (InvalidClassException e) {
            System.out.println("Versão incompatível:");
            System.out.println("  " + e.getMessage());
        }
    }
}
```

```
Versão incompatível:
  Produto; local class incompatible: stream classdesc serialVersionUID = 1, local class serialVersionUID = 2
```

Se a classe **não declarar** `serialVersionUID`, o compilador calcula um a partir da estrutura da classe (nome, atributos, métodos). Aí qualquer mudança, até acrescentar um método, muda o valor e invalida os arquivos antigos, inclusive entre compiladores diferentes. Por isso a recomendação é **sempre declarar** o `serialVersionUID` e só alterá-lo quando a mudança for de fato incompatível. Mantido o mesmo valor, acrescentar um atributo é uma mudança compatível: objetos antigos são lidos e o atributo novo recebe o valor padrão do tipo.

### 2. Benefícios da serialização

1. **Persistência com pouco código.** Salvar e restaurar o estado de uma estrutura inteira de objetos (a lista de contas de um banco, o progresso de um jogo) exige uma chamada de cada lado, sem escrever cada atributo nem definir um formato de arquivo.
2. **Grafo completo e fiel.** Composição, coleções, referências compartilhadas e ciclos são preservados automaticamente, o que seria trabalhoso e propenso a erro fazer à mão com `DataOutputStream`.
3. **Transporte entre JVMs.** Os mesmos bytes podem ir pela rede em vez de para o disco. Foi a base do RMI (*Remote Method Invocation*) e é usada na replicação de sessões HTTP entre servidores de aplicação e em caches distribuídos.
4. **Cópia profunda.** Serializar e desserializar em memória (com `ByteArrayOutputStream`) produz uma cópia independente de todo o grafo.
5. **Integração com a linguagem.** Funciona com qualquer classe que implemente `Serializable`, inclusive as coleções da API (`ArrayList`, `HashMap`) e classes como `String` e `LocalDate`.

**Limitações e riscos**, que todo uso real precisa considerar:

- **Segurança.** Desserializar dados de origem não confiável é uma das vulnerabilidades mais graves da plataforma: um arquivo ou pacote de rede manipulado pode fazer o `readObject` instanciar classes do classpath numa sequência que executa código arbitrário. Diversos incidentes em servidores de aplicação a partir de 2015 exploraram isso. O Java 9 introduziu filtros de desserialização (`ObjectInputFilter`, JEP 290), e o Java 17 os ampliou (JEP 415). Bloch, no *Effective Java*, item 85, recomenda não usar a serialização nativa em sistemas novos.
- **Formato exclusivo de Java.** Um programa em Python ou JavaScript não lê um `.ser`.
- **Acoplamento à estrutura da classe.** A forma serializada passa a fazer parte da interface pública da classe: atributos privados ficam expostos no arquivo, e mudanças na classe exigem cuidado com compatibilidade.
- **Construtor ignorado.** Invariantes garantidos pelo construtor podem ser violados por bytes adulterados, como visto no item 1.

Por esses motivos, sistemas atuais costumam usar formatos neutros, como **JSON** (com bibliotecas como Jackson e Gson) ou **Protocol Buffers**, para troca de dados, e **bancos de dados** para persistência, tema das aulas de JDBC e JPA. A serialização nativa continua importante para entender o funcionamento de frameworks e para cenários controlados, em que quem grava e quem lê são o mesmo sistema.

### Erros comuns desta seção

1. **Esquecer `Serializable` em uma classe referenciada.** `NotSerializableException`, como mostrado.
2. **Não declarar `serialVersionUID`.** Qualquer recompilação com mudança pode invalidar os arquivos gravados.
3. **Gravar senhas e tokens sem `transient`.** Ficam recuperáveis no arquivo.
4. **Esperar que o construtor rode na leitura.** Validações e inicializações do construtor não acontecem; atributos `transient` precisam ser reinicializados de outra forma.
5. **Esperar que `static` seja gravado.** Atributo de classe não faz parte do estado do objeto.
6. **Desserializar dados de origem desconhecida.** Risco de execução de código; use filtros ou outro formato.

### Síntese da seção

- Serializar é transformar o estado de um objeto, e de todo o grafo alcançável, em bytes; desserializar é recriar objetos a partir deles.
- `Serializable` é uma interface marcadora; `ObjectOutputStream.writeObject` e `ObjectInputStream.readObject` fazem o trabalho.
- `transient` e `static` não são gravados. Referências compartilhadas são preservadas. O construtor não é executado na leitura.
- Declare `serialVersionUID` para controlar a compatibilidade entre versões da classe.
- Os benefícios são persistência simples, fidelidade do grafo e transporte entre JVMs. Os riscos de segurança e acoplamento levam sistemas novos a preferir JSON ou banco de dados.

### Referências

- ORACLE. *Java Object Serialization Specification* (Java SE 21). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/index.html](https://docs.oracle.com/en/java/javase/21/docs/specs/serialization/index.html)
- ORACLE. *Java SE 21 API: java.io.Serializable*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Serializable.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Serializable.html)
- ORACLE. *Serialization Filtering* (Java SE 21 Core Libraries). Disponível em: [https://docs.oracle.com/en/java/javase/21/core/serialization-filtering1.html](https://docs.oracle.com/en/java/javase/21/core/serialization-filtering1.html)
- OPENJDK. *JEP 290: Filter Incoming Serialization Data*. Disponível em: [https://openjdk.org/jeps/290](https://openjdk.org/jeps/290)
- OPENJDK. *JEP 415: Context-Specific Deserialization Filters*. Disponível em: [https://openjdk.org/jeps/415](https://openjdk.org/jeps/415)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Cap. 12 (Serialization), itens 85 a 90.
- DEITEL, P.; DEITEL, H. *Java: How to Program, Early Objects*. 11. ed. Hoboken: Pearson, 2018. Cap. 15, seção sobre serialização de objetos.

---

## Fechamento do roteiro

O roteiro completo cobriu este caminho:

| Seção | Ideia central |
|---|---|
| Criação e escrita com `java.nio` | `Path` descreve, `Files` executa. A escrita padrão sobrescreve; `APPEND` acrescenta, `CREATE_NEW` protege |
| `DirectoryStream` | Lista um nível, sem ordem garantida, e precisa ser fechada. Recursão percorre a árvore |
| Criar, copiar, mover, excluir | Operações estritas por padrão; o destino é sempre o caminho completo; diretório só se apaga vazio |
| Texto x binário | Todo arquivo é byte; texto é legível e portável, binário é compacto, previsível e de acesso direto |
| `DataInputStream`/`DataOutputStream` | Primitivos em big-endian; leitor e gravador seguem o mesmo formato, na mesma ordem |
| `Formatter` | Colunas, precisão e `Locale` explícito na gravação de texto |
| `Scanner` | Tokens convertidos por tipo; mesmo `Locale` da gravação; erro confinado à linha |
| Serialização | Grafo de objetos em bytes com uma chamada; `transient`, `serialVersionUID` e cuidado com segurança |

O fio condutor entre as seções é o **formato do arquivo como contrato**: quem grava e quem lê precisam concordar sobre caminho, charset, quebra de linha, `Locale`, ordem dos campos e versão da classe. Quase todos os erros mostrados aqui, do `InputMismatchException` ao `InvalidClassException`, são quebras desse contrato.
