# Execução do prompt 09-jdbc

Execução de /prompts/09-jdbc.md com o contexto de /prompts/_context.md

Aluno: Marcello Siqueira

---

## Sobre os exemplos

Todos os programas completos deste roteiro foram compilados com `javac -encoding UTF-8` e executados com Java 21 contra um PostgreSQL 16 com o banco `dvdrental` restaurado a partir do arquivo original `dvdrental.tar`, usando o driver `postgresql-42.7.15.jar`. As saídas mostradas são as obtidas nessa execução. Os programas ficam no pacote padrão (sem `package`) e leem a conexão de um arquivo `db.properties` no diretório de execução, no padrão da disciplina:

```properties
url=jdbc:postgresql://localhost:5432/dvdrental
user=postgres
password=postgres
```

Para compilar e executar, com o `.jar` do driver no mesmo diretório:

```powershell
javac -encoding UTF-8 -cp postgresql-42.7.15.jar *.java
java -Dstdout.encoding=UTF-8 -cp ".;postgresql-42.7.15.jar" NomeDaClasse
```

Em Linux e macOS o separador do classpath é `:` em vez de `;` (`-cp ".:postgresql-42.7.15.jar"`), e a opção `-Dstdout.encoding=UTF-8`, necessária no console do Windows para a acentuação, pode ser omitida.

Três observações sobre as saídas:

- **Mensagens em dois idiomas.** O texto principal dos erros vem do servidor PostgreSQL, configurado em inglês (`ERROR: relation "filme" does not exist`). Os rótulos acrescentados pelo driver (`Detalhe:`, `Posição:`) e as mensagens geradas pelo próprio driver saem em português, porque o pgJDBC usa o `Locale` da JVM, que nesta execução era `pt_BR`.
- **Tempos variam.** Os milissegundos medidos dependem da máquina, da rede e do momento. Compare as ordens de grandeza, não os números exatos.
- **O banco termina como começou.** Todo exemplo que insere, altera ou cria algo desfaz o que fez, com `DELETE`, `DROP TABLE`, tabela temporária ou `rollback`. A única marca que fica é o avanço da sequência `actor_actor_id_seq` no exemplo de CRUD, e a seção 5 explica por que nenhuma transação desfaz isso.

---

## 1. Introdução aos Bancos de Dados Relacionais

### 1.1 O que é um banco de dados relacional

Um **banco de dados relacional** organiza os dados em **relações**, que na prática chamamos de **tabelas**. O modelo foi proposto por Edgar F. Codd em 1970 e se apoia em teoria de conjuntos e lógica de predicados. Os termos formais e os do dia a dia se correspondem assim:

| Termo formal (Codd) | Termo usual | Significado |
|---|---|---|
| Relação | Tabela | Conjunto de fatos do mesmo tipo, por exemplo "filmes" |
| Tupla | Linha (registro) | Um fato: um filme específico |
| Atributo | Coluna (campo) | Uma propriedade com nome e tipo: `title VARCHAR(255)` |
| Domínio | Tipo da coluna | Conjunto de valores permitidos para o atributo |
| Chave primária | `PRIMARY KEY` | Atributo(s) que identificam cada linha de forma única |
| Chave estrangeira | `FOREIGN KEY` | Atributo que referencia a chave primária de outra relação |

O ponto central é que **as linhas não apontam umas para as outras por endereço de memória**, como objetos Java fazem com referências. A ligação entre um filme e seu idioma é um **valor**: a coluna `film.language_id` guarda o mesmo número que está em `language.language_id`. Quem junta os dois é a consulta, com `JOIN`. Isso desacopla o armazenamento físico da forma como os dados são consultados, e é o que permite fazer perguntas que ninguém previu quando o banco foi projetado.

A linguagem padrão para definir e consultar esses dados é a **SQL** (*Structured Query Language*), padronizada pela ISO/IEC 9075.

**Por que o modelo continua dominante em sistemas corporativos:**

1. **Transações ACID.** Uma transferência bancária, uma baixa de estoque ou a emissão de uma nota fiscal precisam acontecer por inteiro ou não acontecer. Bancos relacionais garantem isso há décadas (seções 7 e 8).
2. **Integridade declarativa.** Chaves, `UNIQUE`, `CHECK` e `NOT NULL` são regras que o próprio banco aplica a todo programa que o acessa, em qualquer linguagem. Uma regra escrita só no código Java vale apenas para o código Java.
3. **Consultas ad hoc.** SQL permite cruzar dados de formas não planejadas: relatórios, auditorias, análises.
4. **Padronização e ecossistema.** SQL é conhecida por desenvolvedores, analistas e ferramentas de BI; APIs como JDBC funcionam com qualquer fornecedor.
5. **Maturidade.** Otimizadores de consulta, recuperação após falha, replicação e backup são tecnologias estáveis e bem compreendidas.

### 1.2 Bancos relacionais e bancos NoSQL

**NoSQL** ("*not only SQL*") é o nome coletivo de bancos que abandonam o modelo de tabelas em favor de outros formatos, em geral para ganhar escala horizontal ou flexibilidade de esquema. Os dois tipos mais comuns:

- **Documentos** (MongoDB, CouchDB): cada registro é um documento JSON/BSON, possivelmente aninhado. Um pedido pode conter seus itens dentro dele.
- **Chave-valor** (Redis, DynamoDB no uso básico): um mapa gigante, distribuído, de chave para valor opaco. Leitura e escrita por chave em tempo quase constante.

| Critério | Relacional | Documentos | Chave-valor |
|---|---|---|---|
| Esquema | Rígido, definido antes (`CREATE TABLE`) | Flexível; cada documento pode ter campos diferentes | Nenhum; o valor é opaco para o banco |
| Relacionamentos | Nativos, com `JOIN` e chaves estrangeiras | Por aninhamento ou referência manual; junções limitadas | Inexistentes |
| Consultas | SQL completo, ad hoc | Ricas dentro do documento; fracas entre coleções | Só por chave |
| Transações | ACID entre várias tabelas | ACID por documento; multi-documento em versões recentes, com custo | Em geral por chave |
| Escala | Vertical por natureza; horizontal exige réplicas e particionamento | Horizontal (particionamento automático) | Horizontal, muito alta |
| Integridade | Garantida pelo banco | Responsabilidade da aplicação | Responsabilidade da aplicação |

**Onde cada um se encaixa:**

- **Relacional:** dados com muitos relacionamentos e regras (ERP, bancos, e-commerce, matrículas acadêmicas), em que consistência é inegociável.
- **Documentos:** catálogo de produtos com atributos muito variáveis (um livro tem ISBN, uma camiseta tem tamanho), conteúdo de CMS, perfis de usuário. A limitação aparece quando surge a necessidade de cruzar coleções.
- **Chave-valor:** cache, sessão de usuário, carrinho temporário, contadores. Não serve como fonte principal de dados relacionados.

Na prática, sistemas grandes combinam os modelos (**persistência poliglota**): PostgreSQL para pedidos e pagamentos, Redis para sessão e cache, um banco de documentos para o catálogo. O teorema CAP (Brewer, formalizado por Gilbert e Lynch) explica parte da escolha: em sistemas distribuídos sujeitos a partição de rede, é preciso escolher entre consistência e disponibilidade, e muitos bancos NoSQL optam por disponibilidade com consistência eventual.

### 1.3 Esquema Livro, Autor e Editora

Regras do domínio:

- cada **livro** é publicado por exatamente **uma editora**; uma editora publica muitos livros (1:N);
- um livro pode ter **vários autores** e um autor escreve **vários livros** (N:N). Em modelo relacional, N:N exige uma **tabela associativa**, `livro_autor`.

Diagrama textual:

```
+-----------------+        +---------------------+        +------------------+
| EDITORA         |        | LIVRO               |        | AUTOR            |
+-----------------+        +---------------------+        +------------------+
| PK editora_id   |1      N| PK isbn             |        | PK autor_id      |
|    nome (UQ)    |<-------| FK editora_id       |        |    nome          |
+-----------------+        |    titulo           |        |    email (UQ)    |
                           |    preco (>= 0)     |        +------------------+
                           +---------------------+                 ^ 1
                                     ^ 1                           |
                                     |                             |
                                     | N   +-------------------+ N |
                                     +-----| LIVRO_AUTOR       |---+
                                           +-------------------+
                                           | PK,FK isbn        |
                                           | PK,FK autor_id    |
                                           +-------------------+
```

Descrição formal (notação relacional, chave primária sublinhada com `_`):

- EDITORA(_editora_id_, nome) com `nome` único;
- AUTOR(_autor_id_, nome, email) com `email` único;
- LIVRO(_isbn_, titulo, preco, editora_id), `editora_id` referencia EDITORA, `preco >= 0`;
- LIVRO_AUTOR(_isbn_, _autor_id_), `isbn` referencia LIVRO, `autor_id` referencia AUTOR.

Decisões que merecem justificativa:

- **`isbn` como chave natural de livro.** É único por definição e estável. Uma chave substituta (`livro_id SERIAL`) também seria válida; a escolha aqui mostra que chave primária não precisa ser numérica.
- **`ON DELETE RESTRICT` em `livro.editora_id`.** Apagar uma editora com livros cadastrados deixaria livros órfãos, então o banco recusa.
- **`ON DELETE CASCADE` em `livro_autor.isbn`.** A associação não tem sentido sem o livro: apagar o livro apaga suas linhas de autoria.

O programa abaixo cria esse esquema **dentro de uma transação**, cadastra dois livros, tenta quatro operações que violam regras de integridade e, no fim, executa `rollback`. Como no PostgreSQL até `CREATE TABLE` é transacional, o rollback apaga as tabelas, e o banco termina como estava.

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Savepoint;
import java.sql.Statement;
import java.util.Properties;

/**
 * Cria o esquema Editora/Autor/Livro, mostra o banco recusando dados que violam
 * a integridade e, no fim, desfaz tudo com rollback (no PostgreSQL, DDL também é transacional).
 */
public class EsquemaLivraria {

    private static final String[] DDL = {
        """
        CREATE TABLE editora (
            editora_id  INTEGER      PRIMARY KEY,
            nome        VARCHAR(100) NOT NULL UNIQUE
        )""",
        """
        CREATE TABLE autor (
            autor_id    INTEGER      PRIMARY KEY,
            nome        VARCHAR(100) NOT NULL,
            email       VARCHAR(120) UNIQUE
        )""",
        """
        CREATE TABLE livro (
            isbn        CHAR(13)      PRIMARY KEY,
            titulo      VARCHAR(200)  NOT NULL,
            preco       NUMERIC(8,2)  NOT NULL CHECK (preco >= 0),
            editora_id  INTEGER       NOT NULL REFERENCES editora (editora_id) ON DELETE RESTRICT
        )""",
        """
        CREATE TABLE livro_autor (
            isbn        CHAR(13) REFERENCES livro (isbn) ON DELETE CASCADE,
            autor_id    INTEGER  REFERENCES autor (autor_id) ON DELETE RESTRICT,
            PRIMARY KEY (isbn, autor_id)
        )"""
    };

    public static void main(String[] args) throws IOException, SQLException {
        Properties config = new Properties();
        try (InputStream entrada = Files.newInputStream(Path.of("db.properties"))) {
            config.load(entrada);
        }

        try (Connection conexao = DriverManager.getConnection(
                config.getProperty("url"), config.getProperty("user"), config.getProperty("password"));
             Statement comando = conexao.createStatement()) {

            conexao.setAutoCommit(false); // tudo a seguir faz parte de uma única transação

            for (String ddl : DDL) {
                comando.execute(ddl);
            }
            comando.executeUpdate("INSERT INTO editora VALUES (1, 'Novatec'), (2, 'Bookman')");
            comando.executeUpdate("INSERT INTO autor VALUES (1, 'Deitel', 'deitel@exemplo.com'), (2, 'Bloch', NULL)");
            comando.executeUpdate("INSERT INTO livro VALUES ('9788543004792', 'Java: como programar', 389.90, 2)");
            comando.executeUpdate("INSERT INTO livro VALUES ('9788550804620', 'Java Efetivo', 129.00, 1)");
            comando.executeUpdate("INSERT INTO livro_autor VALUES ('9788543004792', 1), ('9788550804620', 2)");
            System.out.println("Esquema criado e 2 livros cadastrados.");

            tentar(conexao, comando, "Livro de editora inexistente",
                    "INSERT INTO livro VALUES ('9780000000001', 'Livro órfão', 10.00, 99)");
            tentar(conexao, comando, "Excluir editora que ainda tem livros",
                    "DELETE FROM editora WHERE editora_id = 1");
            tentar(conexao, comando, "Livro com preço negativo",
                    "INSERT INTO livro VALUES ('9780000000002', 'Preço inválido', -5.00, 1)");
            tentar(conexao, comando, "Autor com e-mail repetido",
                    "INSERT INTO autor VALUES (3, 'Outro', 'deitel@exemplo.com')");

            System.out.println();
            System.out.println("Catálogo (junção das quatro tabelas):");
            String sql = """
                SELECT l.titulo, a.nome AS autor, e.nome AS editora, l.preco
                  FROM livro l
                  JOIN editora e     ON e.editora_id = l.editora_id
                  JOIN livro_autor la ON la.isbn = l.isbn
                  JOIN autor a       ON a.autor_id = la.autor_id
                 ORDER BY l.titulo""";
            try (ResultSet rs = comando.executeQuery(sql)) {
                while (rs.next()) {
                    System.out.printf("  %-22s %-8s %-8s R$ %s%n", rs.getString("titulo"),
                            rs.getString("autor"), rs.getString("editora"), rs.getBigDecimal("preco"));
                }
            }

            conexao.rollback(); // desfaz CREATE TABLE e INSERTs: o banco volta ao estado original
            try (ResultSet rs = comando.executeQuery("SELECT to_regclass('livro')")) {
                rs.next();
                System.out.println();
                System.out.println("Após o rollback, a tabela livro existe? " + (rs.getString(1) != null));
            }
        }
    }

    /**
     * Executa um comando que deve ser recusado. O savepoint permite desfazer só esse comando,
     * porque no PostgreSQL um erro invalida a transação inteira (detalhes na seção de Savepoint).
     */
    private static void tentar(Connection conexao, Statement comando, String descricao, String sql)
            throws SQLException {
        Savepoint antes = conexao.setSavepoint();
        try {
            comando.executeUpdate(sql);
            System.out.println("ACEITO (não deveria): " + descricao);
        } catch (SQLException e) {
            conexao.rollback(antes);
            System.out.println();
            System.out.println("RECUSADO: " + descricao + " [SQLState " + e.getSQLState() + "]");
            System.out.println("  " + e.getMessage().replace("\n", "\n  "));
        }
    }
}
```

**Saída:**

```
Esquema criado e 2 livros cadastrados.

RECUSADO: Livro de editora inexistente [SQLState 23503]
  ERROR: insert or update on table "livro" violates foreign key constraint "livro_editora_id_fkey"
    Detalhe: Key (editora_id)=(99) is not present in table "editora".

RECUSADO: Excluir editora que ainda tem livros [SQLState 23503]
  ERROR: update or delete on table "editora" violates foreign key constraint "livro_editora_id_fkey" on table "livro"
    Detalhe: Key (editora_id)=(1) is still referenced from table "livro".

RECUSADO: Livro com preço negativo [SQLState 23514]
  ERROR: new row for relation "livro" violates check constraint "livro_preco_check"
    Detalhe: Failing row contains (9780000000002, Preço inválido, -5.00, 1).

RECUSADO: Autor com e-mail repetido [SQLState 23505]
  ERROR: duplicate key value violates unique constraint "autor_email_key"
    Detalhe: Key (email)=(deitel@exemplo.com) already exists.

Catálogo (junção das quatro tabelas):
  Java: como programar   Deitel   Bookman  R$ 389.90
  Java Efetivo           Bloch    Novatec  R$ 129.00

Após o rollback, a tabela livro existe? false
```

Cada tentativa inválida foi barrada pelo banco com um **SQLState** diferente, o código padronizado do erro: `23503` (violação de chave estrangeira), `23514` (violação de `CHECK`) e `23505` (violação de unicidade). Nenhuma linha de Java validou esses dados: as regras estão no esquema e valem para qualquer programa. O método `tentar` usa um *savepoint*, recurso detalhado na seção 8, porque no PostgreSQL um erro dentro de uma transação a invalida por inteiro.

### 1.4 Entidades, relacionamentos e regras de uma livraria on-line

Expandindo o esquema anterior para uma loja que vende pela internet:

| Entidade | Atributos principais | Observação |
|---|---|---|
| Livro | isbn, título, preço, estoque, editora | Núcleo do catálogo |
| Autor | id, nome, e-mail | |
| Editora | id, nome, CNPJ | |
| Categoria | id, nome, categoria_pai | Auto-relacionamento para subcategorias |
| Cliente | id, nome, e-mail, CPF, hash da senha | Nunca a senha em texto puro |
| Endereço | id, cliente, logradouro, CEP, cidade, UF | Um cliente tem vários |
| Pedido | id, cliente, endereço de entrega, data, status, total | |
| ItemPedido | pedido, livro, quantidade, preço unitário | Associativa entre Pedido e Livro |
| Pagamento | id, pedido, forma, valor, status | |
| Avaliação | cliente, livro, nota, comentário | Associativa com atributos |

Relacionamentos:

- Editora 1:N Livro; Livro N:N Autor (via LivroAutor); Livro N:N Categoria (via LivroCategoria);
- Cliente 1:N Endereço; Cliente 1:N Pedido; Pedido 1:N ItemPedido; Livro 1:N ItemPedido;
- Pedido 1:N Pagamento (permite nova tentativa após pagamento recusado);
- Cliente N:N Livro via Avaliação.

Regras de integridade indispensáveis:

1. **Entidade:** toda tabela com chave primária; nenhuma parte dela nula.
2. **Referencial:** todo `ItemPedido.livro` existe em Livro; todo `Pedido.cliente` existe em Cliente. Livro que já foi vendido não pode ser apagado (`RESTRICT`); o correto é marcá-lo como indisponível.
3. **Domínio:** `quantidade > 0`, `preco >= 0`, `nota BETWEEN 1 AND 5`, `status IN ('ABERTO', 'PAGO', 'ENVIADO', 'ENTREGUE', 'CANCELADO')`, UF com 2 letras.
4. **Unicidade:** e-mail e CPF de cliente únicos; ISBN único; um cliente avalia um livro uma única vez (`UNIQUE (cliente_id, isbn)`).
5. **Preço histórico:** `ItemPedido.preco_unitario` é copiado do livro no momento da compra. Se o pedido apontasse só para `Livro.preco`, uma alteração de preço amanhã mudaria o valor de pedidos antigos.
6. **Regras de transação:** baixar o estoque e registrar o item do pedido acontecem na mesma transação, com bloqueio da linha do livro, para dois clientes não comprarem o último exemplar ao mesmo tempo.

### 1.5 Por que a integridade referencial evita inconsistências

Sem integridade referencial, o banco aceitaria um `ItemPedido` apontando para o livro 9999, que não existe. O relatório de vendas faria `JOIN` com Livro e esse item simplesmente sumiria da soma: o faturamento ficaria errado sem nenhum erro aparecer. Ou apagaria uma editora e deixaria seus livros apontando para o nada. A saída da seção 1.3 mostra o banco recusando exatamente esses dois casos.

Validar no Java não substitui a restrição no banco: outro programa, um script de importação ou um comando manual no `psql` contornariam a validação. Além disso, entre o `SELECT` que verifica se a editora existe e o `INSERT` do livro, outra conexão pode apagar a editora; só o banco verifica as duas coisas de forma atômica.

**Sinais de que o modelo precisa de revisão:**

- a mesma informação gravada em vários lugares (nome do cliente em Pedido e em Cliente) e divergindo;
- colunas numeradas (`autor1`, `autor2`, `autor3`), indício de N:N mal modelado;
- colunas com valores separados por vírgula (`categorias = 'ficção,drama'`), que violam a primeira forma normal e impedem chave estrangeira;
- muitas colunas quase sempre nulas, indicando entidades diferentes misturadas na mesma tabela;
- consultas que precisam de `DISTINCT` para remover duplicatas que não deveriam existir;
- relatórios que "perdem" linhas em `JOIN`, sintoma de referências órfãs;
- código da aplicação cheio de verificações que poderiam ser `FOREIGN KEY`, `UNIQUE` ou `CHECK`.

### Erros comuns desta seção

1. **Confiar só na validação da aplicação.** Regra de integridade pertence ao esquema.
2. **Modelar N:N com uma coluna na tabela errada.** Um livro com `autor_id` só comporta um autor.
3. **`ON DELETE CASCADE` em tudo.** Apagar um cliente não deveria apagar os pedidos e pagamentos dele; cascata é para dependências que não fazem sentido sozinhas.
4. **Usar o preço atual para calcular pedidos antigos.** Valores históricos precisam ser copiados.

### Síntese da seção

- O modelo relacional organiza dados em tabelas ligadas por **valores** de chave, consultadas com SQL.
- Bancos relacionais dominam onde há relacionamentos, regras e transações; NoSQL atende escala, flexibilidade e acesso por chave, e os dois costumam coexistir.
- Chaves primárias, estrangeiras, `UNIQUE` e `CHECK` transferem regras para o banco, onde valem para todos os programas.

### Referências

- CODD, E. F. A relational model of data for large shared data banks. *Communications of the ACM*, v. 13, n. 6, p. 377-387, 1970.
- ELMASRI, R.; NAVATHE, S. B. *Sistemas de Banco de Dados*. 7. ed. São Paulo: Pearson, 2018. Caps. 5 (modelo relacional) e 3 (modelo ER).
- SILBERSCHATZ, A.; KORTH, H. F.; SUDARSHAN, S. *Database System Concepts*. 7. ed. New York: McGraw-Hill, 2019. Caps. 2 e 6.
- SADALAGE, P. J.; FOWLER, M. *NoSQL Distilled*. Upper Saddle River: Addison-Wesley, 2012.
- GILBERT, S.; LYNCH, N. Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services. *ACM SIGACT News*, v. 33, n. 2, p. 51-59, 2002.
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: Constraints* (seção 5.4). Disponível em: [https://www.postgresql.org/docs/16/ddl-constraints.html](https://www.postgresql.org/docs/16/ddl-constraints.html)

---

## 2. Introdução ao JDBC

### 2.1 O papel do JDBC e a arquitetura de drivers

**JDBC** (*Java Database Connectivity*) é a API padrão do Java para acesso a bancos relacionais, presente desde o JDK 1.1 (1997) nos pacotes `java.sql` e `javax.sql`. Ela define **interfaces** (`Connection`, `Statement`, `ResultSet`...), e não implementações. Quem implementa é o **driver JDBC** de cada fornecedor, distribuído como um `.jar`.

```
+------------------------------------------------------+
| Aplicação Java (seu código)                          |
|   usa apenas java.sql.Connection, Statement, ...     |
+------------------------------------------------------+
| JDBC API (java.sql / javax.sql)                      |  <- interfaces, no JDK
+------------------------------------------------------+
| DriverManager / DataSource                           |  <- escolhe o driver pela URL
+--------------------+-------------------+-------------+
| Driver PostgreSQL  | Driver MySQL      | Driver ...  |  <- .jar do fornecedor
| (org.postgresql)   | (com.mysql.cj)    |             |
+--------------------+-------------------+-------------+
          | protocolo de rede próprio de cada banco
+--------------------+-------------------+-------------+
| Servidor PostgreSQL| Servidor MySQL    | ...         |
+--------------------+-------------------+-------------+
```

Isso é o padrão **Bridge/Strategy** aplicado em larga escala: o código da aplicação depende de abstrações (interfaces), e a implementação concreta é escolhida em tempo de execução, a partir da URL de conexão. Trocar de PostgreSQL para MySQL exige outro `.jar` e outra URL; o código que usa `Connection` e `PreparedStatement` continua o mesmo. O que **não** muda sozinho é o dialeto SQL: funções, tipos e sintaxes específicas de cada banco continuam sendo problema da aplicação.

A especificação classifica os drivers em quatro tipos:

| Tipo | Nome | Funcionamento | Situação |
|---|---|---|---|
| 1 | Ponte JDBC-ODBC | Traduz JDBC para ODBC, que acessa o banco | Removido do JDK no Java 8 |
| 2 | API nativa | Chama a biblioteca cliente nativa (C) do banco | Raro; exige instalação nativa |
| 3 | Protocolo de rede | Fala com um servidor intermediário, que fala com o banco | Raro |
| 4 | Java puro (*thin*) | Implementa em Java o protocolo de rede do banco | **Padrão atual**; o pgJDBC é tipo 4 |

Um driver tipo 4 é só um `.jar` no classpath: não exige instalação de software nativo e funciona em qualquer sistema operacional com JVM.

### 2.2 Carregar o driver e imprimir a versão suportada

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DatabaseMetaData;
import java.sql.Driver;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.Properties;

public class VersaoDriver {

    public static void main(String[] args) throws ClassNotFoundException, SQLException, IOException {
        // Carrega a classe do driver. Desde o JDBC 4.0 isso é opcional: o DriverManager encontra
        // o driver sozinho pelo arquivo META-INF/services/java.sql.Driver dentro do .jar.
        Class.forName("org.postgresql.Driver");

        // Pede ao DriverManager o driver que aceita URLs "jdbc:postgresql:". Não abre conexão.
        Driver driver = DriverManager.getDriver("jdbc:postgresql://localhost:5432/dvdrental");

        // Versão da implementação (o .jar), informada pelo próprio driver
        System.out.println("Driver: " + driver.getClass().getName());
        System.out.println("Versão do driver: " + driver.getMajorVersion() + "." + driver.getMinorVersion());

        // jdbcCompliant() indica se o driver passou nos testes de conformidade da especificação
        System.out.println("Compatível com JDBC: " + driver.jdbcCompliant());

        // Lê url, user e password do arquivo de configuração (nunca escreva a senha no código)
        Properties config = new Properties();
        try (InputStream entrada = Files.newInputStream(Path.of("db.properties"))) {
            config.load(entrada);
        }

        // A versão da ESPECIFICAÇÃO JDBC suportada vem dos metadados de uma conexão aberta
        try (Connection conexao = DriverManager.getConnection(
                config.getProperty("url"), config.getProperty("user"), config.getProperty("password"))) {
            DatabaseMetaData meta = conexao.getMetaData();
            System.out.println("Especificação JDBC suportada: "
                    + meta.getJDBCMajorVersion() + "." + meta.getJDBCMinorVersion());
            System.out.println("Banco: " + meta.getDatabaseProductName() + " "
                    + meta.getDatabaseProductVersion());
        } // o try-with-resources fecha a conexão aqui
    }
}
```

**Saída:**

```
Driver: org.postgresql.Driver
Versão do driver: 42.7
Compatível com JDBC: false
Especificação JDBC suportada: 4.2
Banco: PostgreSQL 16.11 (Debian 16.11-1.pgdg13+1)
```

Leitura da saída:

- **Versão do driver 42.7** é a versão do `.jar` (`postgresql-42.7.15.jar`). **Especificação JDBC 4.2** é a versão da API que o driver declara implementar. São números independentes.
- **`jdbcCompliant()` retornou `false`.** O contrato desse método diz que só se pode responder `true` quem passou em todos os testes de conformidade da especificação, incluindo suporte completo ao SQL-92 *entry level*. O pgJDBC responde `false` por cautela. Isso não impede o uso: é o driver oficial do PostgreSQL e o mais usado.
- **`Class.forName` é opcional desde o JDBC 4.0 (Java 6).** O `.jar` do driver traz o arquivo `META-INF/services/java.sql.Driver`, e o `DriverManager` usa o mecanismo `ServiceLoader` para registrar o driver automaticamente. A linha continua aparecendo em código antigo e em tutoriais.

**Erro comum: driver fora do classpath.** O mesmo programa, executado com `-cp .` (sem o `.jar`):

```
Exception in thread "main" java.lang.ClassNotFoundException: org.postgresql.Driver
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:526)
	at java.base/java.lang.Class.forName0(Native Method)
	at java.base/java.lang.Class.forName(Class.java:423)
	at java.base/java.lang.Class.forName(Class.java:414)
	at VersaoDriver.main(VersaoDriver.java:17)
```

A última linha do *stack trace* aponta `VersaoDriver.java:17`, a linha do `Class.forName`. Sem essa linha, o erro apareceria um pouco depois, como `SQLException: No suitable driver found for jdbc:postgresql://...`, que tem a mesma causa: nenhum driver registrado aceita aquela URL.

### Erros comuns desta seção

1. **`.jar` do driver só na compilação.** O código JDBC compila sem o driver (só usa interfaces do JDK), mas falha ao executar se o `.jar` não estiver no classpath de execução.
2. **Confundir versão do driver com versão do JDBC ou do banco.** São três números diferentes.
3. **Esperar que JDBC traduza SQL entre bancos.** Ele padroniza a API, não o dialeto.

### Síntese da seção

- JDBC é um conjunto de interfaces; o driver do fornecedor as implementa.
- Drivers tipo 4 são Java puro e são o padrão atual.
- O `DriverManager` registra drivers automaticamente via `ServiceLoader`.

### Referências

- ORACLE. *JDBC Basics* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/index.html)
- ORACLE. *Java SE 21 API: java.sql.Driver*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Driver.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Driver.html)
- JCP. *JSR 221: JDBC 4.0 API Specification* (versão de manutenção 4.3). Disponível em: [https://jcp.org/en/jsr/detail?id=221](https://jcp.org/en/jsr/detail?id=221)
- PGJDBC. *PostgreSQL JDBC Driver Documentation*. Disponível em: [https://jdbc.postgresql.org/documentation/](https://jdbc.postgresql.org/documentation/)
- DEITEL, P.; DEITEL, H. *Java: How to Program, Early Objects*. 11. ed. Hoboken: Pearson, 2018. Cap. 24 (Accessing Databases with JDBC).

---

## 3. Principais classes da JDBC API

### 3.1 Papéis de cada tipo

| Tipo | Pacote | Papel |
|---|---|---|
| `DriverManager` | `java.sql` | Classe com métodos `static` que mantém a lista de drivers registrados e abre conexões a partir de uma URL. Cada chamada a `getConnection` abre uma conexão física nova |
| `DataSource` | `javax.sql` | Interface de **fábrica de conexões** configurada fora do código. Implementações podem oferecer pool de conexões e transações distribuídas. É a forma recomendada em aplicações corporativas |
| `Connection` | `java.sql` | Uma sessão com o banco. Cria comandos, controla a transação (`setAutoCommit`, `commit`, `rollback`) e fornece metadados. Recurso caro: precisa ser fechada |
| `Statement` | `java.sql` | Executa SQL **montado como texto**, sem parâmetros. Adequado para comandos fixos (DDL, consultas sem entrada do usuário) |
| `PreparedStatement` | `java.sql` | Subinterface de `Statement`. SQL **pré-compilado com marcadores `?`**, preenchidos com `setInt`, `setString`... Evita SQL injection e permite reaproveitar o plano de execução |
| `CallableStatement` | `java.sql` | Subinterface de `PreparedStatement`. Chama **funções e procedimentos armazenados** no banco, com parâmetros de entrada e de saída |
| `ResultSet` | `java.sql` | O resultado tabular de uma consulta, percorrido por um **cursor**. Também é um recurso a fechar |

Todos, exceto `DriverManager`, são **interfaces**. O objeto concreto que você recebe de `conexao.prepareStatement(...)` é da classe `org.postgresql.jdbc.PgPreparedStatement`, mas o código nunca precisa saber disso: é polimorfismo por interface.

### 3.2 `DriverManager` e `DataSource`

| Critério | `DriverManager` | `DataSource` |
|---|---|---|
| Onde fica a configuração | No código, que monta URL, usuário e senha | Num objeto configurado fora da lógica (servidor de aplicação, framework, JNDI) |
| Pool de conexões | Não. Cada chamada abre conexão física | Depende da implementação: `PGSimpleDataSource` não; HikariCP, Apache DBCP, Tomcat JDBC sim |
| Custo por conexão | Handshake TCP, autenticação e criação de processo no servidor, toda vez | Com pool, a conexão é reaproveitada: custo quase zero |
| Testabilidade | Acoplado a uma classe estática | A interface pode ser substituída em testes |
| Uso típico | Programas didáticos, scripts, ferramentas de linha de comando | Aplicações web, serviços, qualquer sistema com várias requisições simultâneas |

O exemplo abaixo usa `PGSimpleDataSource`, que vem no driver do PostgreSQL. Ele **não** faz pooling, e a saída mostra isso: cada conexão é atendida por um processo diferente do servidor.

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

import javax.sql.DataSource;

import org.postgresql.ds.PGSimpleDataSource;

/**
 * Obtém conexões por um DataSource em vez do DriverManager.
 * PGSimpleDataSource NÃO faz pooling: cada getConnection() abre uma sessão nova no servidor.
 */
public class DataSourceDemo {

    public static void main(String[] args) throws SQLException {
        DataSource dataSource = criarDataSource();

        for (int i = 1; i <= 3; i++) {
            long inicio = System.nanoTime();
            try (Connection conexao = dataSource.getConnection();
                 Statement comando = conexao.createStatement();
                 ResultSet rs = comando.executeQuery("SELECT pg_backend_pid()")) {
                rs.next();
                long ms = (System.nanoTime() - inicio) / 1_000_000;
                System.out.printf("Conexão %d: processo do servidor %d, obtida em %d ms%n", i, rs.getInt(1), ms);
            }
        }
    }

    /**
     * A configuração fica num único lugar. Numa aplicação corporativa, este objeto é criado pelo
     * servidor de aplicação ou pelo framework e entregue pronto ao código, que só conhece a interface.
     */
    private static DataSource criarDataSource() throws SQLException {
        Properties config = JdbcUtils.carregarConfiguracao();
        PGSimpleDataSource ds = new PGSimpleDataSource();
        ds.setURL(config.getProperty("url"));
        ds.setUser(config.getProperty("user"));
        ds.setPassword(config.getProperty("password"));
        ds.setApplicationName("datasource-demo");
        return ds;
    }
}
```

**Saída:**

```
Conexão 1: processo do servidor 400, obtida em 242 ms
Conexão 2: processo do servidor 401, obtida em 32 ms
Conexão 3: processo do servidor 402, obtida em 21 ms
```

Os três números de processo diferentes provam que foram três conexões físicas. A primeira demorou mais porque inclui o carregamento e a inicialização das classes do driver; as seguintes mostram o custo real de abrir uma conexão local, na casa de dezenas de milissegundos. Numa aplicação web que atende centenas de requisições por segundo, abrir uma conexão por requisição seria inviável.

Com um **pool**, o `DataSource` mantém um conjunto de conexões abertas. `getConnection()` entrega uma conexão livre do pool, e `close()` **não fecha** a conexão física: devolve-a ao pool. O código da aplicação é idêntico; muda só a implementação de `DataSource`. Trecho de configuração com HikariCP, o pool mais usado em Java (exige a biblioteca `com.zaxxer:HikariCP` no classpath, por isso não é um programa completo deste roteiro):

```java
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:postgresql://localhost:5432/dvdrental");
config.setUsername("postgres");
config.setPassword("postgres");
config.setMaximumPoolSize(10);        // no máximo 10 conexões físicas
config.setConnectionTimeout(3_000);   // espera até 3 s por uma conexão livre
DataSource dataSource = new HikariDataSource(config); // criado UMA vez, na inicialização
```

### 3.3 Ciclo de vida de uma consulta

```
  +---------------------------+
  | 1. Obter conexão          |  DriverManager.getConnection(url, user, pass)
  |    Connection             |  ou dataSource.getConnection()
  +-------------+-------------+
                |
                v
  +---------------------------+
  | 2. Criar o comando        |  conexao.createStatement()
  |    Statement /            |  conexao.prepareStatement(sql)
  |    PreparedStatement      |  conexao.prepareCall("{call ...}")
  +-------------+-------------+
                |  (PreparedStatement: setInt, setString, ... nos ?)
                v
  +---------------------------+
  | 3. Executar               |  executeQuery()  -> ResultSet   (SELECT)
  |                           |  executeUpdate() -> int linhas  (INSERT/UPDATE/DELETE/DDL)
  |                           |  execute()       -> boolean     (qualquer comando)
  +-------------+-------------+
                |
                v
  +---------------------------+
  | 4. Processar o resultado  |  while (rs.next()) { rs.getXxx("coluna") }
  +-------------+-------------+
                |
                v
  +---------------------------+
  | 5. Fechar os recursos     |  ResultSet -> Statement -> Connection
  |    em ordem inversa       |  (try-with-resources faz isso sozinho)
  +---------------------------+

  Em qualquer etapa pode ocorrer SQLException; a etapa 5 precisa acontecer mesmo assim.
```

### 3.4 Classe utilitária `JdbcUtils`

`JdbcUtils` reúne o que todo programa JDBC repete: ler a configuração, abrir a conexão e fechar recursos com segurança. Os programas das seções seguintes a usam.

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.Properties;

/**
 * Centraliza a obtenção de conexões e o fechamento seguro de recursos JDBC.
 * É final e tem construtor privado: só oferece métodos static e não deve ser instanciada.
 */
public final class JdbcUtils {

    private static final Path ARQUIVO_CONFIG = Path.of("db.properties");
    private static final String[] CHAVES_OBRIGATORIAS = {"url", "user", "password"};

    private JdbcUtils() {
    }

    /** Lê o db.properties e confere se url, user e password estão preenchidos. */
    public static Properties carregarConfiguracao() throws SQLException {
        Properties config = new Properties();
        try (InputStream entrada = Files.newInputStream(ARQUIVO_CONFIG)) {
            config.load(entrada);
        } catch (IOException e) {
            // Converte a falha de leitura em SQLException: quem chama trata um único tipo de erro
            throw new SQLException("Não foi possível ler " + ARQUIVO_CONFIG + ": " + e, e);
        }
        for (String chave : CHAVES_OBRIGATORIAS) {
            String valor = config.getProperty(chave);
            if (valor == null || valor.isBlank()) {
                throw new SQLException("Chave obrigatória ausente em " + ARQUIVO_CONFIG + ": " + chave);
            }
        }
        return config;
    }

    /** Abre uma conexão nova com a configuração padrão. Quem chama é responsável por fechá-la. */
    public static Connection getConnection() throws SQLException {
        return getConnection(new Properties());
    }

    /**
     * Abre uma conexão acrescentando propriedades do driver, como ApplicationName
     * ou reWriteBatchedInserts. Usuário e senha sempre vêm do arquivo.
     */
    public static Connection getConnection(Properties extras) throws SQLException {
        Properties config = carregarConfiguracao();
        Properties propriedadesDriver = new Properties();
        propriedadesDriver.putAll(extras);
        propriedadesDriver.setProperty("user", config.getProperty("user"));
        propriedadesDriver.setProperty("password", config.getProperty("password"));
        return DriverManager.getConnection(config.getProperty("url"), propriedadesDriver);
    }

    /**
     * Fecha os recursos na ordem recebida (passe ResultSet, Statement e Connection, nessa ordem).
     * Ignora nulos, e a falha ao fechar um recurso não impede o fechamento dos seguintes.
     */
    public static void fecharSilenciosamente(AutoCloseable... recursos) {
        for (AutoCloseable recurso : recursos) {
            if (recurso == null) {
                continue;
            }
            try {
                recurso.close();
            } catch (Exception e) { // AutoCloseable.close() declara Exception
                System.err.println("Aviso: falha ao fechar " + recurso.getClass().getSimpleName()
                        + ": " + e.getMessage());
            }
        }
    }

    /** Desfaz a transação sem deixar uma falha do rollback esconder a exceção original. */
    public static void rollbackSilencioso(Connection conexao) {
        if (conexao == null) {
            return;
        }
        try {
            conexao.rollback();
        } catch (SQLException e) {
            System.err.println("Aviso: falha no rollback: " + e.getMessage());
        }
    }
}
```

Responsabilidades de cada método:

| Método | Responsabilidade |
|---|---|
| `carregarConfiguracao()` | Lê `db.properties`, valida as três chaves obrigatórias e converte `IOException` em `SQLException`, para o chamador tratar um tipo só |
| `getConnection()` | Abre uma conexão com a configuração padrão |
| `getConnection(Properties)` | Idem, acrescentando propriedades do driver (nome da aplicação, otimizações de lote) |
| `fecharSilenciosamente(...)` | Fecha vários recursos, ignorando nulos, sem que a falha de um impeça os demais. Útil no estilo com `finally` |
| `rollbackSilencioso(Connection)` | Desfaz a transação sem que uma falha no rollback esconda a exceção original |

Decisões de projeto:

- **Classe `final` com construtor `private`:** é um conjunto de funções sem estado, não um tipo de objeto. Instanciar ou estender não faz sentido.
- **`catch (Exception e)` em `fecharSilenciosamente`:** é a exceção a uma regra geral. `AutoCloseable.close()` declara `throws Exception`, e o objetivo do método é justamente não deixar uma falha de fechamento interromper os outros fechamentos.
- **Não há um `Connection` estático compartilhado.** Seria um *singleton* de conexão: um único canal usado por todas as partes do programa, sem isolamento de transações e inseguro com threads. A classe entrega conexões; quem pede, fecha.

Uso nas três interfaces de comando, incluindo o fechamento manual (anterior ao Java 7) e com try-with-resources:

```java
import java.sql.CallableStatement;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.sql.Types;

/**
 * Percorre o ciclo de vida de uma consulta com as três interfaces de comando:
 * Statement, PreparedStatement e CallableStatement.
 */
public class CicloDeVidaConsulta {

    public static void main(String[] args) {
        contarComFinally();
        listarMaisLongos("PG-13");
        verificarEstoque(1);
        verificarEstoque(2047);
    }

    /** Estilo anterior ao Java 7: os recursos são fechados à mão, no finally. */
    private static void contarComFinally() {
        Connection conexao = null;
        Statement comando = null;
        ResultSet resultado = null;
        try {
            conexao = JdbcUtils.getConnection();                          // 1. obter conexão
            comando = conexao.createStatement();                          // 2. criar o comando
            resultado = comando.executeQuery("SELECT COUNT(*) FROM film"); // 3. executar
            if (resultado.next()) {                                       // 4. processar
                System.out.println("[Statement] Total de filmes: " + resultado.getInt(1));
            }
        } catch (SQLException e) {
            System.err.println("Erro na contagem: " + e.getMessage());
        } finally {
            JdbcUtils.fecharSilenciosamente(resultado, comando, conexao); // 5. fechar, ordem inversa
        }
    }

    /** Mesmo ciclo com try-with-resources: o fechamento é automático e na ordem inversa. */
    private static void listarMaisLongos(String classificacao) {
        String sql = """
            SELECT title, length
              FROM film
             WHERE rating = CAST(? AS mpaa_rating)
             ORDER BY length DESC, title
             LIMIT 3""";
        try (Connection conexao = JdbcUtils.getConnection();
             PreparedStatement consulta = conexao.prepareStatement(sql)) {
            consulta.setString(1, classificacao);
            try (ResultSet resultado = consulta.executeQuery()) {
                System.out.println("[PreparedStatement] Filmes " + classificacao + " mais longos:");
                while (resultado.next()) {
                    System.out.printf("  %-20s %3d min%n",
                            resultado.getString("title"), resultado.getInt("length"));
                }
            }
        } catch (SQLException e) {
            System.err.println("Erro na listagem: " + e.getMessage());
        }
    }

    /** CallableStatement chama a função inventory_in_stock, que já existe no dvdrental. */
    private static void verificarEstoque(int inventarioId) {
        String chamada = "{? = call inventory_in_stock(?)}";
        try (Connection conexao = JdbcUtils.getConnection();
             CallableStatement funcao = conexao.prepareCall(chamada)) {
            funcao.registerOutParameter(1, Types.BOOLEAN); // retorno da função
            funcao.setInt(2, inventarioId);                // p_inventory_id
            funcao.execute();
            System.out.println("[CallableStatement] Cópia " + inventarioId + " disponível na loja? "
                    + funcao.getBoolean(1));
        } catch (SQLException e) {
            System.err.println("Erro na função: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
[Statement] Total de filmes: 1000
[PreparedStatement] Filmes PG-13 mais longos:
  Chicago North        185 min
  Gangs Pride          185 min
  Pond Seattle         185 min
[CallableStatement] Cópia 1 disponível na loja? true
[CallableStatement] Cópia 2047 disponível na loja? false
```

`inventory_in_stock` é uma função PL/pgSQL do próprio `dvdrental`: a cópia 1 está na loja, a 2047 está locada. A sintaxe `{? = call funcao(?)}` é o **escape JDBC**, que o driver traduz para a sintaxe do banco; o primeiro `?` é o retorno, registrado com `registerOutParameter`. Vale notar que nem toda função do `dvdrental` original funciona no PostgreSQL: `get_customer_balance` usa a função `IF()`, herdada da versão MySQL do banco, e falha com `function if(boolean, interval, integer) does not exist`. Por isso o exemplo usa `inventory_in_stock`.

### Erros comuns desta seção

1. **Abrir uma conexão por consulta numa aplicação web sem pool.** Cada abertura custa dezenas de milissegundos e um processo no servidor.
2. **Guardar uma `Connection` em atributo `static` e reutilizá-la em todo o programa.** Mistura transações e quebra com várias threads.
3. **Esquecer de fechar no `finally`, ou fechar na ordem errada.** O try-with-resources resolve as duas coisas.
4. **Usar `Statement` com dados vindos do usuário.** Ver seção 5.5.

### Síntese da seção

- `DriverManager` e `DataSource` fornecem conexões; `Connection` representa a sessão; os três tipos de comando executam SQL; `ResultSet` traz o resultado.
- `DataSource` é a forma corporativa: configuração externa e, com a implementação certa, pool.
- Todo recurso JDBC é fechado, em ordem inversa à abertura.

### Referências

- ORACLE. *Java SE 21 API: javax.sql.DataSource*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/javax/sql/DataSource.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/javax/sql/DataSource.html)
- ORACLE. *Connecting with DataSource Objects* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/sqldatasources.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/sqldatasources.html)
- PGJDBC. *Connection Pools and Data Sources*. Disponível em: [https://jdbc.postgresql.org/documentation/datasource/](https://jdbc.postgresql.org/documentation/datasource/)
- WOOLDRIDGE, B. *HikariCP: a solid, high-performance, JDBC connection pool*. Disponível em: [https://github.com/brettwooldridge/HikariCP](https://github.com/brettwooldridge/HikariCP)
- FOWLER, M. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002. Cap. 10 (Data Source Architectural Patterns).

---

## 4. Como conectar a um banco de dados

### 4.1 URL JDBC e propriedades da conexão

A URL JDBC diz ao `DriverManager` **qual driver** usar e **onde** está o banco:

```
jdbc:postgresql://localhost:5432/dvdrental?ApplicationName=relatorios&connectTimeout=5
\__/ \________/   \_______/ \__/ \_______/ \_____________________________________/
 |       |            |       |       |                       |
 |   subprotocolo    host   porta   banco          propriedades opcionais
 |   (escolhe o driver)
 protocolo (sempre jdbc)
```

Exemplos de outros bancos: `jdbc:mysql://host:3306/banco`, `jdbc:sqlserver://host:1433;databaseName=banco`, `jdbc:oracle:thin:@host:1521:sid`.

Propriedades podem ir na URL (`?chave=valor&...`) ou num objeto `Properties` passado a `getConnection(url, props)`. As mais relevantes no pgJDBC:

| Propriedade | Função |
|---|---|
| `user`, `password` | Credenciais. Preferir `Properties` à URL, para a senha não aparecer em logs que imprimem a URL |
| `sslmode` | `disable`, `prefer`, `require`, `verify-ca`, `verify-full`. Em produção, `verify-full` garante criptografia e confere o certificado e o nome do servidor |
| `connectTimeout` | Segundos para desistir de estabelecer a conexão |
| `socketTimeout` | Segundos para desistir de esperar uma resposta; evita threads presas para sempre |
| `ApplicationName` | Nome que aparece no `pg_stat_activity`, útil para diagnosticar quem está conectado |
| `options` | Parâmetros de sessão enviados ao servidor, como `-c TimeZone=America/Sao_Paulo` |
| `reWriteBatchedInserts` | Reescreve lotes de `INSERT` como `INSERT` de várias linhas (seção 5.4) |

**Fuso horário:** colunas `timestamp without time zone` (como as do `dvdrental`) não carregam fuso; colunas `timestamptz` são convertidas para o fuso da sessão. O pgJDBC envia o fuso da JVM ao conectar, a menos que outro seja configurado. Fixar o fuso explicitamente evita que o mesmo programa mostre horários diferentes em servidores configurados de forma diferente.

**Etapas para abrir uma conexão:** (1) ter o driver no classpath; (2) obter URL e credenciais de configuração externa; (3) chamar `DriverManager.getConnection` ou `dataSource.getConnection`; (4) usar dentro de try-with-resources; (5) tratar `SQLException`, que é **checada**.

### 4.2 `DataSource` com pool e thread-safety

Uma `Connection` **não deve ser compartilhada entre threads**. A especificação não exige que implementações sejam seguras para uso concorrente, e mesmo que o driver sincronize internamente, a conexão carrega estado de sessão: a transação corrente, o modo de autocommit, o nível de isolamento. Se a thread A faz `setAutoCommit(false)` e a thread B executa um comando na mesma conexão, o comando de B entra na transação de A, e um `rollback` de A desfaz o trabalho de B.

O modelo correto, adotado por todo servidor de aplicação:

- o **pool** (o `DataSource`) é **thread-safe** e compartilhado pela aplicação inteira;
- cada **requisição** (ou unidade de trabalho) pega uma conexão do pool, usa-a numa única thread e a devolve com `close()`;
- `Statement` e `ResultSet` vivem dentro dessa unidade de trabalho e nunca são guardados em atributos.

Implicações práticas do pool: o **tamanho máximo** limita quantas operações simultâneas chegam ao banco (pool pequeno demais gera fila; grande demais sobrecarrega o servidor); conexões devolvidas devem estar **limpas** (o pool restaura autocommit e desfaz transações abertas, mas isso não desculpa o código que esqueceu um `commit`); e um **vazamento** (conexão não devolvida) esgota o pool, travando a aplicação depois de algum tempo, sem erro no ponto onde o vazamento aconteceu.

### 4.3 Conexão a partir de arquivo de propriedades

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DatabaseMetaData;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

/**
 * Lê as credenciais de db.properties e abre a conexão com timeouts, nome de aplicação,
 * fuso horário da sessão e política de TLS definidos explicitamente.
 */
public class ConexaoSegura {

    private static final Path ARQUIVO = Path.of("db.properties");

    public static void main(String[] args) {
        Properties config;
        try {
            config = lerConfiguracao(ARQUIVO);
        } catch (IOException | IllegalStateException e) {
            System.err.println("Configuração inválida: " + e.getMessage());
            return;
        }

        Properties propriedades = new Properties();
        propriedades.setProperty("user", config.getProperty("user"));
        propriedades.setProperty("password", config.getProperty("password"));
        // TLS: "prefer" tenta criptografar e aceita sem; em produção use "verify-full"
        propriedades.setProperty("sslmode", config.getProperty("sslmode", "prefer"));
        propriedades.setProperty("connectTimeout", "5");  // segundos para estabelecer a conexão
        propriedades.setProperty("socketTimeout", "30");  // segundos esperando uma resposta
        propriedades.setProperty("ApplicationName", "conexao-segura"); // aparece no pg_stat_activity
        propriedades.setProperty("options", "-c TimeZone=America/Sao_Paulo"); // fuso da sessão

        try (Connection conexao = DriverManager.getConnection(config.getProperty("url"), propriedades)) {
            DatabaseMetaData meta = conexao.getMetaData();
            System.out.println("Conectado como: " + meta.getUserName());
            System.out.println("Servidor: " + meta.getDatabaseProductName() + " " + meta.getDatabaseProductVersion());
            System.out.println("Conexão válida: " + conexao.isValid(2));

            String sql = """
                SELECT current_setting('application_name'),
                       current_setting('TimeZone'),
                       ssl
                  FROM pg_stat_ssl
                 WHERE pid = pg_backend_pid()""";
            try (Statement comando = conexao.createStatement();
                 ResultSet rs = comando.executeQuery(sql)) {
                rs.next();
                System.out.println("Aplicação: " + rs.getString(1));
                System.out.println("Fuso horário da sessão: " + rs.getString(2));
                System.out.println("Tráfego criptografado (TLS): " + rs.getBoolean(3));
            }
        } catch (SQLException e) {
            // Nunca imprima a senha nem o objeto Properties com ela
            System.err.println("Falha na conexão [SQLState " + e.getSQLState() + "]: " + e.getMessage());
        }
    }

    private static Properties lerConfiguracao(Path arquivo) throws IOException {
        Properties config = new Properties();
        try (InputStream entrada = Files.newInputStream(arquivo)) {
            config.load(entrada);
        }
        for (String chave : new String[] {"url", "user", "password"}) {
            if (config.getProperty(chave, "").isBlank()) {
                throw new IllegalStateException("chave '" + chave + "' ausente em " + arquivo);
            }
        }
        return config;
    }
}
```

**Saída:**

```
Conectado como: postgres
Servidor: PostgreSQL 16.11 (Debian 16.11-1.pgdg13+1)
Conexão válida: true
Aplicação: conexao-segura
Fuso horário da sessão: America/Sao_Paulo
Tráfego criptografado (TLS): false
```

Pontos de segurança do código:

- **Credenciais fora do código-fonte.** O `db.properties` não deve ir para o controle de versão: ele entra no `.gitignore`, e o repositório guarda um `db.properties.exemplo` sem a senha real.
- **A senha nunca é impressa.** Nem a senha, nem o objeto `Properties` que a contém, nem a exceção com a URL completa, se a URL tiver credenciais embutidas.
- **Timeouts explícitos.** Sem eles, um banco fora do ar ou uma rede instável deixam a aplicação esperando indefinidamente.
- **TLS.** A última linha da saída mostra `false`: o servidor local de desenvolvimento não tem certificado, e `sslmode=prefer` aceitou a conexão sem criptografia. Isso é aceitável apenas em `localhost`. Em produção, defina `sslmode=verify-full` no arquivo do ambiente: se o servidor não oferecer TLS com certificado válido, a conexão é recusada em vez de seguir em texto puro.

### 4.4 Configurar a conexão local com PostgreSQL

Passos com Docker, que evitam instalar o PostgreSQL na máquina:

```powershell
# 1. Subir o servidor PostgreSQL 16 na porta 5432, com a senha postgres
docker run -d --name postgres-poo -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16

# 2. Baixar e extrair o banco de exemplo
curl.exe -L -o dvdrental.zip https://neon.com/postgresqltutorial/dvdrental.zip
tar -xf dvdrental.zip

# 3. Copiar o arquivo para o container, criar o banco e restaurar
docker cp dvdrental.tar postgres-poo:/tmp/dvdrental.tar
docker exec postgres-poo psql -U postgres -c "CREATE DATABASE dvdrental"
docker exec postgres-poo pg_restore -U postgres -d dvdrental /tmp/dvdrental.tar

# 4. Baixar o driver JDBC
curl.exe -L -o postgresql-42.7.15.jar https://jdbc.postgresql.org/download/postgresql-42.7.15.jar
```

Testes de verificação, do mais externo para o mais interno:

1. **O container está de pé?** `docker ps` deve listar `postgres-poo` com `0.0.0.0:5432->5432/tcp`.
2. **O banco foi restaurado?**

   ```powershell
   docker exec postgres-poo psql -U postgres -d dvdrental -c "SELECT COUNT(*) AS filmes FROM film;"
   ```

   ```
    filmes 
   --------
      1000
   (1 row)
   ```

   E `\dt` deve listar 15 tabelas, de `actor` a `store`.
3. **O Java alcança o banco?** Execute `ConexaoSegura` (seção 4.3). Se a saída mostrar `Conexão válida: true`, URL, credenciais, driver e rede estão corretos.

Quando o teste 3 falha, o **SQLState** indica a causa: `08001` (servidor inalcançável: container parado, porta errada), `28P01` (senha errada), `3D000` (banco inexistente: nome errado na URL ou restauração não feita).

### 4.5 Alternar entre ambientes dev, stage e prod

O mesmo binário precisa rodar em desenvolvimento, homologação e produção, mudando só a configuração. O princípio, popularizado pelo *Twelve-Factor App*, é: **configuração fica no ambiente, não no código**. Estratégia em três camadas:

1. um arquivo por ambiente: `db-dev.properties`, `db-stage.properties`, `db-prod.properties`;
2. o ambiente escolhido por uma propriedade de sistema (`-Dapp.env=prod`) ou variável de ambiente (`APP_ENV=prod`);
3. **segredos** vindos de variável de ambiente (`DB_PASSWORD`) ou de um cofre de segredos, com precedência sobre o arquivo. Assim o arquivo de produção pode ir para o servidor sem conter a senha.

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.NoSuchFileException;
import java.nio.file.Path;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

/**
 * Escolhe o arquivo db-<ambiente>.properties pela propriedade de sistema app.env
 * (ou pela variável de ambiente APP_ENV). A variável DB_PASSWORD, se existir, substitui a senha do arquivo.
 */
public class ConexaoPorAmbiente {

    public static void main(String[] args) {
        String ambiente = System.getProperty("app.env", System.getenv().getOrDefault("APP_ENV", "dev"));
        Path arquivo = Path.of("db-" + ambiente + ".properties");
        System.out.println("Ambiente: " + ambiente + " (" + arquivo + ")");

        Properties config = new Properties();
        try (InputStream entrada = Files.newInputStream(arquivo)) {
            config.load(entrada);
        } catch (NoSuchFileException e) {
            System.err.println("Arquivo de configuração não encontrado: " + e.getFile());
            return;
        } catch (IOException e) {
            System.err.println("Erro ao ler " + arquivo + ": " + e.getMessage());
            return;
        }

        // Segredo vindo do ambiente tem precedência: o arquivo de produção nem precisa conter a senha
        String senhaAmbiente = System.getenv("DB_PASSWORD");
        String senha = (senhaAmbiente != null) ? senhaAmbiente : config.getProperty("password");

        try (Connection conexao = DriverManager.getConnection(
                config.getProperty("url"), config.getProperty("user"), senha);
             Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT COUNT(*) FROM film")) {
            rs.next();
            System.out.println("Conectado. Filmes no catálogo: " + rs.getInt(1));
        } catch (SQLException e) {
            System.err.println("Falha ao conectar [SQLState " + e.getSQLState() + "]");
            System.err.println(e.getClass().getName() + ": " + e.getMessage());
        }
    }
}
```

Arquivos usados na demonstração. O de `stage` simula uma configuração com senha incorreta; o de `prod` propositalmente não existe:

```properties
# db-dev.properties
url=jdbc:postgresql://localhost:5432/dvdrental
user=postgres
password=postgres

# db-stage.properties
url=jdbc:postgresql://localhost:5432/dvdrental
user=postgres
password=senha-incorreta
```

**Saída** de `java -Dapp.env=dev ... ConexaoPorAmbiente`:

```
Ambiente: dev (db-dev.properties)
Conectado. Filmes no catálogo: 1000
```

**Saída** com `-Dapp.env=stage`, um erro real de autenticação:

```
Ambiente: stage (db-stage.properties)
Falha ao conectar [SQLState 28P01]
org.postgresql.util.PSQLException: FATAL: password authentication failed for user "postgres"
```

**Saída** com `-Dapp.env=prod`:

```
Ambiente: prod (db-prod.properties)
Arquivo de configuração não encontrado: db-prod.properties
```

O SQLState `28P01` (*invalid_password*) é o código padronizado para senha errada. Observe que a mensagem não revela a senha tentada, e o programa também não a imprime. Para diagnóstico, o SQLState é mais confiável que o texto da mensagem, que muda com o idioma e a versão.

### 4.6 Garantir e confirmar que as conexões são fechadas

**Garantir** é papel do **try-with-resources** (Java 7): todo objeto declarado nos parênteses do `try` que implemente `AutoCloseable` é fechado ao sair do bloco, normalmente ou por exceção, em ordem inversa à declaração. Se `close()` também lançar exceção, ela é anexada à original como *suprimida* (`getSuppressed()`), sem escondê-la.

**Confirmar** exige olhar do lado do servidor. No PostgreSQL, a visão `pg_stat_activity` lista as sessões abertas. Marcando as conexões do programa com `ApplicationName`, dá para contá-las:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

/**
 * Confere, pelo próprio servidor (pg_stat_activity), quantas sessões o programa deixou abertas:
 * primeiro com uma conexão esquecida, depois com try-with-resources e uma exceção no meio.
 */
public class VerificaFechamento {

    private static final String APLICACAO = "verifica-fechamento";

    public static void main(String[] args) throws SQLException, InterruptedException {
        Properties extras = new Properties();
        extras.setProperty("ApplicationName", APLICACAO); // marca as sessões que serão contadas

        // A conexão de monitoramento não usa o nome acima, portanto não entra na contagem
        try (Connection monitor = JdbcUtils.getConnection()) {
            System.out.println("Sessões abertas no início: " + contarSessoes(monitor));

            Connection esquecida = JdbcUtils.getConnection(extras); // sem try-with-resources
            System.out.println("Após abrir sem fechar: " + contarSessoes(monitor));
            esquecida.close(); // conserta o vazamento para não interferir no restante

            try {
                consultarTabelaInexistente(extras);
            } catch (SQLException e) {
                System.out.println("Exceção recebida no main:");
                e.printStackTrace(System.out);
            }
            System.out.println("Após a exceção: " + contarSessoes(monitor));
        }
    }

    private static void consultarTabelaInexistente(Properties extras) throws SQLException {
        try (Connection conexao = JdbcUtils.getConnection(extras);
             Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT title FROM filme")) { // a tabela é film
            while (rs.next()) {
                System.out.println(rs.getString(1));
            }
        } // mesmo com a exceção, ResultSet, Statement e Connection são fechados aqui
    }

    private static int contarSessoes(Connection monitor) throws SQLException, InterruptedException {
        // O processo do servidor termina logo depois do close(); uma pausa curta evita contar um que está saindo
        Thread.sleep(300);
        String sql = "SELECT COUNT(*) FROM pg_stat_activity WHERE application_name = ?";
        try (PreparedStatement consulta = monitor.prepareStatement(sql)) {
            consulta.setString(1, APLICACAO);
            try (ResultSet rs = consulta.executeQuery()) {
                rs.next();
                return rs.getInt(1);
            }
        }
    }
}
```

**Saída:**

```
Sessões abertas no início: 0
Após abrir sem fechar: 1
Exceção recebida no main:
org.postgresql.util.PSQLException: ERROR: relation "filme" does not exist
  Posição: 19
	at org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse(QueryExecutorImpl.java:3050)
	at org.postgresql.core.v3.QueryExecutorImpl.processResults(QueryExecutorImpl.java:2709)
	at org.postgresql.core.v3.QueryExecutorImpl.execute(QueryExecutorImpl.java:467)
	at org.postgresql.jdbc.PgStatement.executeInternal(PgStatement.java:533)
	at org.postgresql.jdbc.PgStatement.execute(PgStatement.java:449)
	at org.postgresql.jdbc.PgStatement.executeWithFlags(PgStatement.java:371)
	at org.postgresql.jdbc.PgStatement.executeCachedSql(PgStatement.java:356)
	at org.postgresql.jdbc.PgStatement.executeWithFlags(PgStatement.java:332)
	at org.postgresql.jdbc.PgStatement.executeQuery(PgStatement.java:282)
	at VerificaFechamento.consultarTabelaInexistente(VerificaFechamento.java:41)
	at VerificaFechamento.main(VerificaFechamento.java:29)
Após a exceção: 0
```

Leitura da saída:

- a conexão aberta sem `try-with-resources` aparece no servidor (contagem 1) até alguém chamar `close()`. Em um programa real, esse "alguém" não existiria e a sessão ficaria aberta até o processo Java terminar;
- a exceção de **tabela inexistente** (`relation "filme" does not exist`, a tabela se chama `film`) foi lançada pela linha 41, dentro do try-with-resources, e propagada até o `main` pela chamada da linha 29, como mostra o *stack trace*;
- mesmo assim a contagem final é **0**: o try-with-resources fechou `ResultSet`, `Statement` e `Connection` antes de a exceção sair do método. Na verdade, `executeQuery` falhou, então o `ResultSet` nem chegou a existir; os recursos já criados foram fechados.

Em produção, a mesma verificação é feita pelo pool: o HikariCP tem a opção `leakDetectionThreshold`, que registra no log o *stack trace* de onde saiu uma conexão que ficou emprestada tempo demais.

### Erros comuns desta seção

1. **Senha no código-fonte ou commitada no repositório.** Mesmo apagada depois, continua no histórico do Git.
2. **Imprimir a URL ou o `Properties` em logs.** Vazam credenciais.
3. **Compartilhar uma `Connection` entre threads.**
4. **Fechar a conexão só no caminho feliz.** Sem `finally` ou try-with-resources, qualquer exceção vaza a conexão.
5. **Diagnosticar pela mensagem em vez do SQLState.**

### Síntese da seção

- A URL JDBC identifica driver, servidor, porta e banco; propriedades controlam segurança, timeouts e sessão.
- Configuração e segredos ficam fora do código, separados por ambiente.
- Pool é compartilhado; conexão pertence a uma unidade de trabalho numa thread.
- Try-with-resources garante o fechamento; `pg_stat_activity` permite confirmá-lo.

### Referências

- PGJDBC. *Connecting to the Database* (parâmetros de conexão). Disponível em: [https://jdbc.postgresql.org/documentation/use/](https://jdbc.postgresql.org/documentation/use/)
- PGJDBC. *Using SSL*. Disponível em: [https://jdbc.postgresql.org/documentation/ssl/](https://jdbc.postgresql.org/documentation/ssl/)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: The Cumulative Statistics System* (pg_stat_activity). Disponível em: [https://www.postgresql.org/docs/16/monitoring-stats.html](https://www.postgresql.org/docs/16/monitoring-stats.html)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: Appendix A. PostgreSQL Error Codes*. Disponível em: [https://www.postgresql.org/docs/16/errcodes-appendix.html](https://www.postgresql.org/docs/16/errcodes-appendix.html)
- ORACLE. *The try-with-resources Statement* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- WIGGINS, A. *The Twelve-Factor App: III. Config*. Disponível em: [https://12factor.net/config](https://12factor.net/config)

---

## 5. Como executar comandos SQL

### 5.1 DQL, DML e a escolha entre `Statement` e `PreparedStatement`

SQL se divide em sublinguagens:

| Sigla | Nome | Comandos | Método JDBC | Retorno |
|---|---|---|---|---|
| DQL | *Data Query Language* | `SELECT` | `executeQuery()` | `ResultSet` |
| DML | *Data Manipulation Language* | `INSERT`, `UPDATE`, `DELETE` | `executeUpdate()` | `int`: linhas afetadas |
| DDL | *Data Definition Language* | `CREATE`, `ALTER`, `DROP` | `execute()` ou `executeUpdate()` | `0` / `boolean` |
| DCL/TCL | Controle de acesso e de transação | `GRANT`; `COMMIT`, `ROLLBACK` | Em JDBC, transação se controla pelos métodos de `Connection` | |

**`Statement` ou `PreparedStatement`?**

- **`PreparedStatement` sempre que houver valor variável**, principalmente vindo do usuário. O SQL vai ao servidor com marcadores, e os valores viajam separados, sempre tratados como dados: SQL injection deixa de ser possível. Bônus: conversão de tipos correta (datas, decimais, apóstrofos) e reaproveitamento do plano de execução quando o comando se repete. O pgJDBC passa a usar um comando preparado no servidor a partir da quinta execução do mesmo `PreparedStatement` (propriedade `prepareThreshold`).
- **`Statement` só para SQL totalmente fixo**: DDL, `SELECT COUNT(*) FROM film`, comandos administrativos.
- Nomes de tabela e coluna **não** podem ser parâmetros `?`. Se precisarem variar, escolha-os de uma lista fixa no código (*whitelist*), nunca concatene texto do usuário.

### 5.2 Execução síncrona e em lote (*batch*)

Na execução **síncrona** comum, cada `executeUpdate()` envia um comando e espera a resposta: uma **ida e volta** (*round trip*) de rede por linha. Em **lote**, `addBatch()` acumula comandos no cliente e `executeBatch()` os envia juntos, numa única comunicação; o retorno é um `int[]` com as linhas afetadas por comando.

| Aspecto | Síncrono, um por vez | Lote |
|---|---|---|
| Idas e voltas | Uma por comando | Uma por lote |
| Desempenho | Dominado pela latência de rede | Muito melhor para muitas linhas |
| Retorno | Imediato, comando a comando | Ao fim do lote, `int[]` |
| Erro | Sabe-se exatamente qual comando falhou | `BatchUpdateException`; comandos seguintes do lote são abortados |
| Atomicidade | Dada pela transação, não pelo modo de envio | **Idem.** Lote não é transação |

Esse último ponto é o mais mal entendido: **lote é otimização de rede, não garantia de atomicidade**. Se o autocommit estiver ligado, cada comando do lote é confirmado; se um lote falhar no meio de uma importação, os lotes anteriores já estão gravados. Atomicidade vem de `setAutoCommit(false)` com `commit`/`rollback`. O exemplo da seção 5.4 mostra os dois casos.

### 5.3 SELECT, INSERT, UPDATE e DELETE na mesma classe

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * SELECT, INSERT, UPDATE e DELETE na tabela actor, todos com PreparedStatement.
 * O ator inserido é removido no fim: o banco termina como começou.
 */
public class CrudAtor {

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            System.out.println("SELECT: atores com sobrenome iniciado por 'WI'");
            listarPorSobrenome(conexao, "WI");

            int id = inserir(conexao, "ADA", "LOVELACE");
            System.out.println("INSERT: ator criado com id " + id);
            imprimir(conexao, id);

            int alteradas = atualizarSobrenome(conexao, id, "BYRON");
            System.out.println("UPDATE: " + alteradas + " linha(s) alterada(s)");
            imprimir(conexao, id);

            System.out.println("UPDATE do id 99999: " + atualizarSobrenome(conexao, 99999, "X") + " linha(s) alterada(s)");

            try {
                excluir(conexao, 1); // o ator 1 participa de filmes (tabela film_actor)
            } catch (SQLException e) {
                System.out.println("DELETE do id 1 recusado [SQLState " + e.getSQLState() + "]");
                System.out.println("  " + e.getMessage().replace("\n", "\n  "));
            }

            System.out.println("DELETE: " + excluir(conexao, id) + " linha(s) removida(s)");
            imprimir(conexao, id);
        } catch (SQLException e) {
            System.err.println("Erro de banco [SQLState " + e.getSQLState() + "]: " + e.getMessage());
        }
    }

    private static void listarPorSobrenome(Connection conexao, String prefixo) throws SQLException {
        String sql = "SELECT actor_id, first_name, last_name FROM actor WHERE last_name LIKE ? ORDER BY actor_id";
        try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
            consulta.setString(1, prefixo + "%");
            try (ResultSet rs = consulta.executeQuery()) {
                while (rs.next()) {
                    System.out.printf("  %3d %s %s%n", rs.getInt("actor_id"),
                            rs.getString("first_name"), rs.getString("last_name"));
                }
            }
        }
    }

    /** Retorna a chave gerada pela sequência do banco. */
    private static int inserir(Connection conexao, String nome, String sobrenome) throws SQLException {
        String sql = "INSERT INTO actor (first_name, last_name) VALUES (?, ?)";
        try (PreparedStatement insercao = conexao.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            insercao.setString(1, nome);
            insercao.setString(2, sobrenome);
            insercao.executeUpdate();
            try (ResultSet chaves = insercao.getGeneratedKeys()) {
                chaves.next();
                return chaves.getInt("actor_id");
            }
        }
    }

    /** executeUpdate devolve quantas linhas o comando afetou. */
    private static int atualizarSobrenome(Connection conexao, int id, String sobrenome) throws SQLException {
        String sql = "UPDATE actor SET last_name = ? WHERE actor_id = ?";
        try (PreparedStatement atualizacao = conexao.prepareStatement(sql)) {
            atualizacao.setString(1, sobrenome);
            atualizacao.setInt(2, id);
            return atualizacao.executeUpdate();
        }
    }

    private static int excluir(Connection conexao, int id) throws SQLException {
        try (PreparedStatement exclusao = conexao.prepareStatement("DELETE FROM actor WHERE actor_id = ?")) {
            exclusao.setInt(1, id);
            return exclusao.executeUpdate();
        }
    }

    private static void imprimir(Connection conexao, int id) throws SQLException {
        String sql = "SELECT first_name, last_name FROM actor WHERE actor_id = ?";
        try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
            consulta.setInt(1, id);
            try (ResultSet rs = consulta.executeQuery()) {
                if (rs.next()) {
                    System.out.println("  SELECT id " + id + ": " + rs.getString(1) + " " + rs.getString(2));
                } else {
                    System.out.println("  SELECT id " + id + ": nenhuma linha");
                }
            }
        }
    }
}
```

**Saída:**

```
SELECT: atores com sobrenome iniciado por 'WI'
INSERT: ator criado com id 201
  SELECT id 201: ADA LOVELACE
UPDATE: 1 linha(s) alterada(s)
  SELECT id 201: ADA BYRON
UPDATE do id 99999: 0 linha(s) alterada(s)
DELETE do id 1 recusado [SQLState 23503]
  ERROR: update or delete on table "actor" violates foreign key constraint "film_actor_actor_id_fkey" on table "film_actor"
    Detalhe: Key (actor_id)=(1) is still referenced from table "film_actor".
DELETE: 1 linha(s) removida(s)
  SELECT id 201: nenhuma linha
```

O que observar:

- **`RETURN_GENERATED_KEYS`** devolve a chave criada pela sequência do banco, sem precisar de um segundo `SELECT MAX(actor_id)`, que além de lento estaria errado com usuários simultâneos.
- **O retorno de `executeUpdate`** é a única forma de saber se o `UPDATE` encontrou a linha. `UPDATE` de id inexistente não é erro em SQL: apenas afeta 0 linhas. Código que ignora esse número trata como sucesso uma operação que não fez nada.
- **O DELETE do ator 1 foi recusado** com SQLState `23503`: a chave estrangeira `film_actor_actor_id_fkey` é `ON DELETE RESTRICT`, e o ator participa de filmes. O erro foi tratado localmente com `try/catch`, e o programa seguiu.
- **O ator inserido foi removido no fim**, e o `SELECT` final confirma. Um detalhe: a sequência `actor_actor_id_seq` avançou para 201 e **não volta**, nem com `DELETE` nem com `rollback`. Sequências são deliberadamente não transacionais, para que duas transações simultâneas nunca recebam o mesmo número sem precisar esperar uma pela outra. Por isso chaves geradas podem ter "buracos", e isso é normal.

### 5.4 Inserção em lote e medição de desempenho

O programa grava 5.000 linhas em uma tabela **temporária** (`CREATE TEMPORARY TABLE`), que só existe durante a conexão e some ao fechá-la. A primeira execução, de aquecimento, não é mostrada: ela carrega classes e deixa o compilador JIT otimizar o código antes das medições.

```java
import java.math.BigDecimal;
import java.sql.BatchUpdateException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Properties;

/**
 * Compara quatro formas de inserir 5.000 linhas e mostra o efeito de uma linha inválida
 * num lote com e sem transação. Usa uma tabela TEMPORARY: ela some quando a conexão fecha.
 */
public class BatchInsert {

    private static final int TOTAL = 5_000;
    private static final int TAMANHO_LOTE = 500;
    private static final String CRIAR_TABELA = """
        CREATE TEMPORARY TABLE pagamento_importado (
            id          SERIAL PRIMARY KEY,
            cliente_id  INTEGER      NOT NULL,
            valor       NUMERIC(6,2) NOT NULL CHECK (valor >= 0)
        )""";
    private static final String INSERIR = "INSERT INTO pagamento_importado (cliente_id, valor) VALUES (?, ?)";

    /** Uma forma de gravar as linhas; cada estratégia abaixo é um método com essa assinatura. */
    @FunctionalInterface
    private interface Estrategia {
        void gravar(Connection conexao, int linhaInvalida) throws SQLException;
    }

    public static void main(String[] args) throws SQLException {
        Properties padrao = new Properties();
        Properties reescrita = new Properties();
        reescrita.setProperty("reWriteBatchedInserts", "true"); // o driver junta o lote em INSERTs multi-linha

        medir("Aquecimento da JVM (descartado)", padrao, BatchInsert::emLotes, -1, false);
        medir("1. Um INSERT por vez, autocommit", padrao, BatchInsert::umPorVez, -1, true);
        medir("2. Um INSERT por vez, uma transação", padrao, BatchInsert::umPorVezEmTransacao, -1, true);
        medir("3. Lotes de 500, uma transação", padrao, BatchInsert::emLotes, -1, true);
        medir("4. Lotes de 500 + reWriteBatchedInserts", reescrita, BatchInsert::emLotes, -1, true);

        System.out.println();
        System.out.println("Linha 2.501 com valor negativo:");
        medir("5. Lotes em autocommit", padrao, BatchInsert::emLotesAutocommit, 2_501, true);
        medir("6. Lotes em uma transação", padrao, BatchInsert::emLotes, 2_501, true);
    }

    private static void medir(String titulo, Properties extras, Estrategia estrategia, int linhaInvalida,
            boolean imprimir) throws SQLException {
        try (Connection conexao = JdbcUtils.getConnection(extras);
             Statement comando = conexao.createStatement()) {
            comando.execute(CRIAR_TABELA);
            long inicio = System.nanoTime();
            String situacao = "ok";
            try {
                estrategia.gravar(conexao, linhaInvalida);
            } catch (BatchUpdateException e) {
                // a causa vinda do servidor fica encadeada em getNextException()
                SQLException causa = (e.getNextException() != null) ? e.getNextException() : e;
                situacao = "SQLState " + causa.getSQLState() + ": " + causa.getMessage().lines().findFirst().orElse("");
            }
            long ms = (System.nanoTime() - inicio) / 1_000_000;
            try (ResultSet rs = comando.executeQuery("SELECT COUNT(*) FROM pagamento_importado")) {
                rs.next();
                if (imprimir) {
                    System.out.printf("%-40s %5d ms %5d linhas gravadas (%s)%n", titulo, ms, rs.getInt(1), situacao);
                }
            }
        }
    }

    private static void preencher(PreparedStatement insercao, int linha, int linhaInvalida) throws SQLException {
        insercao.setInt(1, linha % 599 + 1);
        insercao.setBigDecimal(2, linha == linhaInvalida ? new BigDecimal("-1.00") : new BigDecimal("4.99"));
    }

    private static void umPorVez(Connection conexao, int linhaInvalida) throws SQLException {
        try (PreparedStatement insercao = conexao.prepareStatement(INSERIR)) {
            for (int linha = 1; linha <= TOTAL; linha++) {
                preencher(insercao, linha, linhaInvalida);
                insercao.executeUpdate(); // uma ida e volta ao servidor e um commit por linha
            }
        }
    }

    private static void umPorVezEmTransacao(Connection conexao, int linhaInvalida) throws SQLException {
        conexao.setAutoCommit(false);
        umPorVez(conexao, linhaInvalida); // ainda 5.000 idas e voltas, mas um único commit
        conexao.commit();
    }

    private static void emLotesAutocommit(Connection conexao, int linhaInvalida) throws SQLException {
        try (PreparedStatement insercao = conexao.prepareStatement(INSERIR)) {
            for (int linha = 1; linha <= TOTAL; linha++) {
                preencher(insercao, linha, linhaInvalida);
                insercao.addBatch();                 // acumula no cliente, não envia
                if (linha % TAMANHO_LOTE == 0) {
                    insercao.executeBatch();         // envia 500 comandos de uma vez
                }
            }
        }
    }

    private static void emLotes(Connection conexao, int linhaInvalida) throws SQLException {
        conexao.setAutoCommit(false);
        try {
            emLotesAutocommit(conexao, linhaInvalida); // mesmo laço, agora dentro de uma transação
            conexao.commit();
        } catch (SQLException e) {
            conexao.rollback(); // desfaz também os lotes que já tinham sido enviados
            throw e;
        } finally {
            conexao.setAutoCommit(true);
        }
    }
}
```

**Saída:**

```
1. Um INSERT por vez, autocommit          6588 ms  5000 linhas gravadas (ok)
2. Um INSERT por vez, uma transação       2508 ms  5000 linhas gravadas (ok)
3. Lotes de 500, uma transação              57 ms  5000 linhas gravadas (ok)
4. Lotes de 500 + reWriteBatchedInserts     72 ms  5000 linhas gravadas (ok)

Linha 2.501 com valor negativo:
5. Lotes em autocommit                      64 ms  2500 linhas gravadas (SQLState 23514: ERROR: new row for relation "pagamento_importado" violates check constraint "pagamento_importado_valor_check")
6. Lotes em uma transação                   48 ms     0 linhas gravadas (SQLState 23514: ERROR: new row for relation "pagamento_importado" violates check constraint "pagamento_importado_valor_check")
```

**Resultados de desempenho.** Enviar em lotes foi de **40 a mais de 100 vezes mais rápido** que um comando por vez, mesmo com o banco na mesma máquina. O ganho vem quase todo da redução de idas e voltas: 5.000 comunicações contra 10. Com o banco em outro servidor, onde cada ida e volta custa milissegundos de rede em vez de frações de milissegundo, a diferença cresce ainda mais.

Duas observações sobre os números, que a própria medição ensina:

- **Transação única versus autocommit (linhas 1 e 2).** A transação única foi cerca de 2,6 vezes mais rápida, porque substitui 5.000 commits, cada um com gravação no log do banco, por um só. Ainda assim, continuou muito mais lenta que os lotes: as 5.000 idas e voltas permanecem. Em execuções repetidas, a razão entre as linhas 1 e 2 variou bastante, enquanto a vantagem dos lotes se manteve sempre.
- **`reWriteBatchedInserts` (linhas 3 e 4).** A opção junta o lote em `INSERT ... VALUES (...), (...), ...`. Ela traz ganho real quando há latência de rede ou lotes muito grandes; com o banco local e o lote já sendo enviado numa só comunicação, as duas variantes ficaram na mesma faixa. Medir antes de adotar uma otimização é a lição.

**Atomicidade (linhas 5 e 6).** A linha 2.501, com valor negativo, viola o `CHECK`. Ela é a primeira do sexto lote, por isso o driver a identifica como *entrada 0* do lote em que falhou. Com **autocommit**, os cinco lotes anteriores (2.500 linhas) ficaram gravados: a importação terminou pela metade. Com **transação**, o `rollback` desfez também os lotes já enviados, e 0 linhas ficaram gravadas: tudo ou nada. Para corrigir e reprocessar um arquivo, o segundo comportamento é quase sempre o desejado.

### 5.5 Erros comuns: SQL injection e parâmetros faltando

**SQL injection** acontece quando um texto vindo de fora é **concatenado** no comando SQL: o banco não tem como distinguir o que era comando do que era dado. Com a entrada `x' OR '1'='1`, a consulta montada vira:

```sql
SELECT COUNT(*) FROM customer WHERE email = 'x' OR '1'='1'
```

e a condição `'1'='1'` é verdadeira para todas as linhas. Numa tela de login, isso significa entrar sem senha; com entradas mais elaboradas, apagar tabelas ou extrair dados.

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * A mesma busca de cliente por e-mail feita com concatenação (Statement) e com parâmetro
 * (PreparedStatement), alimentada com entradas normais, maliciosas e com apóstrofo.
 */
public class SqlInjectionDemo {

    private static final String[] ENTRADAS = {
        "mary.smith@sakilacustomer.org", // e-mail que existe
        "x' OR '1'='1",                  // tentativa de injeção
        "joana.d'arc@exemplo.com"        // apóstrofo legítimo
    };

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            System.out.println("== Statement com concatenação ==");
            for (String email : ENTRADAS) {
                try {
                    System.out.println("[" + email + "] -> " + contarConcatenando(conexao, email) + " cliente(s)");
                } catch (SQLException e) {
                    System.out.println("[" + email + "] -> ERRO " + e.getSQLState() + ": "
                            + e.getMessage().lines().findFirst().orElse(""));
                }
            }

            System.out.println("== PreparedStatement ==");
            for (String email : ENTRADAS) {
                System.out.println("[" + email + "] -> " + contarComParametro(conexao, email) + " cliente(s)");
            }

            System.out.println("== Parâmetro esquecido ==");
            String sql = "SELECT COUNT(*) FROM customer WHERE first_name = ? AND last_name = ?";
            try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
                consulta.setString(1, "MARY"); // o segundo ? ficou sem valor
                consulta.executeQuery();
            } catch (SQLException e) {
                System.out.println("ERRO " + e.getSQLState() + ": " + e.getMessage());
            }
        } catch (SQLException e) {
            System.err.println("Erro de conexão: " + e.getMessage());
        }
    }

    /** VULNERÁVEL: o texto digitado vira parte do comando SQL. */
    private static int contarConcatenando(Connection conexao, String email) throws SQLException {
        String sql = "SELECT COUNT(*) FROM customer WHERE email = '" + email + "'";
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery(sql)) {
            rs.next();
            return rs.getInt(1);
        }
    }

    /** SEGURO: o comando é fixo e o e-mail viaja separado, sempre como valor. */
    private static int contarComParametro(Connection conexao, String email) throws SQLException {
        try (PreparedStatement consulta = conexao.prepareStatement("SELECT COUNT(*) FROM customer WHERE email = ?")) {
            consulta.setString(1, email);
            try (ResultSet rs = consulta.executeQuery()) {
                rs.next();
                return rs.getInt(1);
            }
        }
    }
}
```

**Saída:**

```
== Statement com concatenação ==
[mary.smith@sakilacustomer.org] -> 1 cliente(s)
[x' OR '1'='1] -> 599 cliente(s)
[joana.d'arc@exemplo.com] -> ERRO 42601: Unterminated string literal started at position 68 in SQL SELECT COUNT(*) FROM customer WHERE email = 'joana.d'arc@exemplo.com'. Expected  char
== PreparedStatement ==
[mary.smith@sakilacustomer.org] -> 1 cliente(s)
[x' OR '1'='1] -> 0 cliente(s)
[joana.d'arc@exemplo.com] -> 0 cliente(s)
== Parâmetro esquecido ==
ERRO 22023: Nenhum valor especificado para parâmetro 2.
```

Comparação linha a linha:

| Entrada | `Statement` concatenado | `PreparedStatement` |
|---|---|---|
| E-mail existente | 1 (correto) | 1 (correto) |
| `x' OR '1'='1` | **599: todos os clientes vazaram** | 0: procurou literalmente esse texto como e-mail |
| `joana.d'arc@exemplo.com` | **Erro de sintaxe**: o apóstrofo encerrou a string | 0: o apóstrofo é só um caractere |

A terceira linha mostra que concatenação é um defeito mesmo sem atacante: um sobrenome como D'Ávila ou O'Brien quebra o programa. "Escapar aspas à mão" é frágil; a solução é o parâmetro.

O último erro, **parâmetro esquecido** (SQLState `22023`), é detectado pelo driver antes de enviar o comando: há dois `?` e só o primeiro recebeu valor. Para evitá-lo, mantenha o número de `?` e de `setXxx` visualmente próximos, e prefira métodos pequenos com uma consulta cada.

Outros erros frequentes:

1. **Índice de parâmetro começando em 0.** Parâmetros JDBC começam em **1**: `setString(0, ...)` lança `SQLException`.
2. **`executeQuery` com `INSERT`, ou `executeUpdate` com `SELECT`.** Use o método adequado à sublinguagem (tabela da seção 5.1).
3. **Criar o `PreparedStatement` dentro do laço.** Prepare uma vez, preencha e execute várias.
4. **Ignorar o retorno de `executeUpdate`.**
5. **Lote gigante sem `executeBatch` periódico.** Acumula tudo na memória; envie a cada algumas centenas ou milhares.

### Síntese da seção

- `executeQuery` para DQL, `executeUpdate` para DML; `PreparedStatement` sempre que houver valor variável.
- Lote reduz idas e voltas e acelera muito as cargas; atomicidade vem da transação, não do lote.
- Concatenação de entrada em SQL causa injection e quebra com apóstrofos.

### Referências

- ORACLE. *Using Prepared Statements* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html)
- ORACLE. *Java SE 21 API: java.sql.Statement* (`addBatch`, `executeBatch`). Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Statement.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Statement.html)
- OWASP. *SQL Injection Prevention Cheat Sheet*. Disponível em: [https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: Sequence Manipulation Functions*. Disponível em: [https://www.postgresql.org/docs/16/functions-sequence.html](https://www.postgresql.org/docs/16/functions-sequence.html)
- PGJDBC. *Server Prepared Statements*. Disponível em: [https://jdbc.postgresql.org/documentation/server-prepare/](https://jdbc.postgresql.org/documentation/server-prepare/)

---

## 6. Como processar os resultados de uma query

### 6.1 O cursor e os tipos de `ResultSet`

Um `ResultSet` é acessado por um **cursor**, um marcador que aponta para uma linha do resultado. Ao ser criado, o cursor está **antes da primeira linha**; `next()` avança uma linha e retorna `false` quando passa da última. Os métodos `getXxx` sempre leem a linha onde o cursor está, por nome de coluna (`getString("title")`) ou por posição a partir de 1 (`getString(1)`).

Ao criar o comando, escolhem-se duas características:

| Tipo de rolagem | Comportamento |
|---|---|
| `TYPE_FORWARD_ONLY` (padrão) | Só `next()`. O mais leve; permite ler em blocos com `setFetchSize` |
| `TYPE_SCROLL_INSENSITIVE` | Rolável em qualquer direção; não enxerga alterações feitas no banco depois da consulta |
| `TYPE_SCROLL_SENSITIVE` | Rolável e reflete alterações posteriores. O pgJDBC não oferece; trata como *insensitive* |

| Concorrência | Comportamento |
|---|---|
| `CONCUR_READ_ONLY` (padrão) | Somente leitura |
| `CONCUR_UPDATABLE` | Permite `updateXxx` + `updateRow()` pelo próprio `ResultSet`; pouco usado, prefira `UPDATE` explícito |

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * Movimenta o cursor de um ResultSet rolável e mostra o erro de tentar voltar num FORWARD_ONLY.
 */
public class CursorDemo {

    private static final String SQL = "SELECT actor_id, first_name FROM actor ORDER BY actor_id LIMIT 10";

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            rolavel(conexao);
            somenteParaFrente(conexao);
        } catch (SQLException e) {
            System.err.println("Erro: " + e.getMessage());
        }
    }

    private static void rolavel(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement(
                     ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_READ_ONLY);
             ResultSet rs = comando.executeQuery(SQL)) {
            System.out.println("Antes do primeiro next(): isBeforeFirst = " + rs.isBeforeFirst());
            rs.next();
            mostrar("next()", rs);
            rs.absolute(5);
            mostrar("absolute(5)", rs);
            rs.previous();
            mostrar("previous()", rs);
            rs.relative(3);
            mostrar("relative(3)", rs);
            rs.last();
            mostrar("last()", rs);
            rs.absolute(-2);
            mostrar("absolute(-2)", rs);
            rs.first();
            mostrar("first()", rs);
            System.out.println("absolute(50) encontrou linha? " + rs.absolute(50)
                    + " | isAfterLast = " + rs.isAfterLast());
        }
    }

    private static void somenteParaFrente(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement(); // padrão: TYPE_FORWARD_ONLY
             ResultSet rs = comando.executeQuery(SQL)) {
            rs.next();
            rs.next();
            mostrar("FORWARD_ONLY next() x2", rs);
            try {
                rs.previous();
            } catch (SQLException e) {
                System.out.println("previous() no FORWARD_ONLY: " + e.getMessage());
            }
        }
    }

    private static void mostrar(String movimento, ResultSet rs) throws SQLException {
        System.out.printf("%-24s -> linha %2d: ator %3d %s%n", movimento, rs.getRow(),
                rs.getInt("actor_id"), rs.getString("first_name"));
    }
}
```

**Saída:**

```
Antes do primeiro next(): isBeforeFirst = true
next()                   -> linha  1: ator   1 Penelope
absolute(5)              -> linha  5: ator   5 Johnny
previous()               -> linha  4: ator   4 Jennifer
relative(3)              -> linha  7: ator   7 Grace
last()                   -> linha 10: ator  10 Christian
absolute(-2)             -> linha  9: ator   9 Joe
first()                  -> linha  1: ator   1 Penelope
absolute(50) encontrou linha? false | isAfterLast = true
FORWARD_ONLY next() x2   -> linha  2: ator   2 Nick
previous() no FORWARD_ONLY: Operação requer um ResultSet rolável, mas este ResultSet é FORWARD_ONLY (somente para frente).
```

`absolute(n)` vai para a linha *n*; `absolute(-2)` conta a partir do fim (penúltima); `relative(3)` anda três linhas a partir da atual; `absolute(50)` numa consulta de 10 linhas retorna `false` e deixa o cursor depois da última. No `ResultSet` padrão, qualquer movimento para trás lança `SQLException`.

Um detalhe do pgJDBC com consequência prática: um `ResultSet` rolável **carrega todas as linhas na memória** do cliente, porque precisa poder voltar. Num `ResultSet` só para frente, com autocommit desligado e `setFetchSize(n)`, o driver busca as linhas em blocos de *n*, o que permite percorrer milhões de linhas com memória constante.

### 6.2 `ResultSet` conectado e `RowSet` desconectado

O `ResultSet` é **conectado**: depende da conexão e do comando abertos. Fechou a conexão, acabou o acesso aos dados. A interface `RowSet` (`javax.sql.rowset`) estende `ResultSet` e acrescenta variantes:

- `JdbcRowSet`: conectado, mas com interface de JavaBean (pode ser configurado com URL e comando e executado sozinho);
- `CachedRowSet`: **desconectado**. Copia as linhas para a memória e dispensa a conexão. Também é rolável, serializável (pode ser enviado pela rede) e permite alterações locais, gravadas depois com `acceptChanges(conexao)`;
- `WebRowSet`, `FilteredRowSet`, `JoinRowSet`: derivados de `CachedRowSet`, com XML, filtro e junção em memória.

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

import javax.sql.rowset.CachedRowSet;
import javax.sql.rowset.RowSetProvider;

/**
 * Copia o resultado de uma consulta para um CachedRowSet, fecha a conexão
 * e continua navegando pelos dados, agora desconectados.
 */
public class RowSetDemo {

    public static void main(String[] args) throws SQLException {
        CachedRowSet categorias = RowSetProvider.newFactory().createCachedRowSet();

        try (Connection conexao = JdbcUtils.getConnection();
             Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery(
                     "SELECT category_id, name FROM category ORDER BY name LIMIT 5")) {
            categorias.populate(rs); // copia todas as linhas para a memória
        } // ResultSet, Statement e Connection fechados aqui

        System.out.println("Conexão fechada. Linhas em memória: " + categorias.size());
        while (categorias.next()) {
            System.out.println("  " + categorias.getInt("category_id") + " " + categorias.getString("name"));
        }

        categorias.absolute(2); // o CachedRowSet é rolável mesmo sem conexão
        categorias.updateString("name", "Animação");
        categorias.updateRow(); // altera só a cópia em memória
        categorias.absolute(2);
        System.out.println("Linha 2 alterada em memória: " + categorias.getString("name"));
        System.out.println("(no banco continua 'Animation'; gravar exigiria acceptChanges(conexao))");
        categorias.close();
    }
}
```

**Saída:**

```
Conexão fechada. Linhas em memória: 5
  1 Action
  2 Animation
  3 Children
  4 Classics
  5 Comedy
Linha 2 alterada em memória: Animação
(no banco continua 'Animation'; gravar exigiria acceptChanges(conexao))
```

**Critérios de escolha:**

| Use `ResultSet` quando | Use `CachedRowSet` quando |
|---|---|
| O volume é grande ou desconhecido | O volume é pequeno e cabe na memória |
| O processamento é imediato, linha a linha | Os dados precisam sobreviver à conexão (enviados a outra camada, exibidos numa tela) |
| Você quer liberar recursos rapidamente lendo e convertendo em objetos | Você quer navegação rolável sem manter conexão |

Na prática moderna, o mais comum é uma terceira via: **percorrer o `ResultSet` e convertê-lo em objetos de domínio ou DTOs**, liberando a conexão em seguida (seções 6.3 e 6.4). Uma `List<Filme>` é tão desconectada quanto um `CachedRowSet`, e é tipada.

### 6.3 Conversão em objetos de domínio com tratamento de nulos

O ponto delicado é o `NULL` do SQL. `getInt`, `getDouble`, `getBoolean` e os demais métodos que retornam **tipos primitivos** não têm como devolver `null`: para `NULL` eles devolvem `0`, `0.0` ou `false`. O valor `0` fica indistinguível de "não informado". Há duas saídas:

- chamar `wasNull()` **logo depois** do `getXxx`; ele informa se a última coluna lida era `NULL`;
- usar `getObject(coluna, Integer.class)` (JDBC 4.1), que devolve `null` diretamente, e guardar o valor num tipo **wrapper** (`Integer`, `Long`, `BigDecimal`).

Métodos que retornam objetos (`getString`, `getBigDecimal`, `getObject(..., LocalDateTime.class)`) já devolvem `null`.

Na tabela `rental`, uma locação ainda não devolvida tem `return_date` nulo. A classe de domínio:

```java
import java.time.LocalDateTime;

/**
 * Objeto de domínio: uma locação de DVD. A data de devolução e os dias com o cliente
 * são opcionais, porque uma locação em aberto ainda não tem esses valores.
 */
public class Locacao {

    private final int id;
    private final String tituloFilme;
    private final LocalDateTime dataLocacao;
    private final LocalDateTime dataDevolucao; // null enquanto o DVD não volta
    private final Integer diasComCliente;     // Integer, e não int, para poder ser null

    public Locacao(int id, String tituloFilme, LocalDateTime dataLocacao,
            LocalDateTime dataDevolucao, Integer diasComCliente) {
        this.id = id;
        this.tituloFilme = tituloFilme;
        this.dataLocacao = dataLocacao;
        this.dataDevolucao = dataDevolucao;
        this.diasComCliente = diasComCliente;
    }

    public boolean estaEmAberto() {
        return dataDevolucao == null;
    }

    public int getId() {
        return id;
    }

    public String getTituloFilme() {
        return tituloFilme;
    }

    @Override
    public String toString() {
        String situacao = estaEmAberto()
                ? "EM ABERTO"
                : "devolvido em " + dataDevolucao.toLocalDate() + " (" + diasComCliente + " dias)";
        return String.format("#%d %-20s locado em %s, %s", id, tituloFilme, dataLocacao.toLocalDate(), situacao);
    }
}
```

O programa que consulta e converte:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

/**
 * Percorre um ResultSet, converte cada linha em um objeto Locacao e trata colunas nulas.
 */
public class ListarLocacoes {

    private static final String SQL = """
        SELECT r.rental_id,
               f.title,
               r.rental_date,
               r.return_date,
               EXTRACT(DAY FROM r.return_date - r.rental_date)::int AS dias
          FROM rental r
          JOIN inventory i ON i.inventory_id = r.inventory_id
          JOIN film f      ON f.film_id = i.film_id
         WHERE r.customer_id = ?
         ORDER BY r.rental_date DESC, r.rental_id
         LIMIT 4""";

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            demonstrarArmadilhaDoGetInt(conexao, 155);

            List<Locacao> locacoes = buscarPorCliente(conexao, 155);
            System.out.println();
            System.out.println("Últimas locações do cliente 155:");
            for (Locacao locacao : locacoes) {
                System.out.println("  " + locacao);
            }
            long emAberto = locacoes.stream().filter(Locacao::estaEmAberto).count();
            System.out.println("Em aberto: " + emAberto);
        } catch (SQLException e) {
            System.err.println("Erro ao consultar locações: " + e.getMessage());
        }
    }

    public static List<Locacao> buscarPorCliente(Connection conexao, int clienteId) throws SQLException {
        List<Locacao> locacoes = new ArrayList<>();
        try (PreparedStatement consulta = conexao.prepareStatement(SQL)) {
            consulta.setInt(1, clienteId);
            try (ResultSet rs = consulta.executeQuery()) {
                while (rs.next()) {           // cada next() avança o cursor uma linha
                    locacoes.add(mapear(rs)); // converte a linha ATUAL em objeto
                }
            }
        }
        return locacoes;
    }

    /** Lê só a linha em que o cursor está. Não chama next(): isso é responsabilidade de quem percorre. */
    private static Locacao mapear(ResultSet rs) throws SQLException {
        return new Locacao(
                rs.getInt("rental_id"),
                rs.getString("title"),
                rs.getObject("rental_date", LocalDateTime.class),
                rs.getObject("return_date", LocalDateTime.class), // null se a coluna for NULL
                rs.getObject("dias", Integer.class));             // null, e não 0, se for NULL
    }

    /** getInt() não tem como devolver null: para NULL ele devolve 0, e só wasNull() revela a diferença. */
    private static void demonstrarArmadilhaDoGetInt(Connection conexao, int clienteId) throws SQLException {
        try (PreparedStatement consulta = conexao.prepareStatement(SQL)) {
            consulta.setInt(1, clienteId);
            try (ResultSet rs = consulta.executeQuery()) {
                rs.next(); // primeira linha: uma locação em aberto
                int id = rs.getInt("rental_id");
                int dias = rs.getInt("dias");
                boolean eraNulo = rs.wasNull(); // refere-se à ÚLTIMA coluna lida: chame logo após o get
                Integer diasObjeto = rs.getObject("dias", Integer.class);
                System.out.println("Locação #" + id + ": getInt(\"dias\") = " + dias
                        + ", wasNull() = " + eraNulo + ", getObject(\"dias\", Integer.class) = " + diasObjeto);
            }
        }
    }
}
```

**Saída:**

```
Locação #11496: getInt("dias") = 0, wasNull() = true, getObject("dias", Integer.class) = null

Últimas locações do cliente 155:
  #11496 Hyde Doctor          locado em 2006-02-14, EM ABERTO
  #12352 Chasing Fight        locado em 2006-02-14, EM ABERTO
  #15106 Borrowers Bedazzled  locado em 2005-08-22, devolvido em 2005-08-27 (5 dias)
  #14909 Horror Reign         locado em 2005-08-22, devolvido em 2005-08-25 (3 dias)
Em aberto: 2
```

A primeira linha é a armadilha registrada: `getInt` devolveu **0** para uma locação em aberto, o que um relatório leria como "devolvido no mesmo dia". `wasNull()` e `getObject(..., Integer.class)` revelam que o valor era `NULL`.

Decisões de projeto:

- **`mapear` não chama `next()`.** Ele converte a linha atual; quem percorre é o laço. Isso permite reaproveitar o mesmo método numa consulta de uma linha (com `if (rs.next())`) ou de muitas (com `while`).
- **`LocalDateTime` em vez de `java.sql.Timestamp`.** Desde o JDBC 4.2, `getObject(coluna, LocalDateTime.class)` converte direto para a API `java.time`, evitando as classes antigas de data.
- **Atributos opcionais como wrappers e comportamento no domínio.** `estaEmAberto()` encapsula a regra "sem data de devolução significa em aberto"; o restante do programa não precisa conhecer essa convenção do banco.
- **Ordenação estável.** `ORDER BY r.rental_date DESC, r.rental_id` desempata locações feitas no mesmo instante; sem o segundo critério, a ordem entre elas não seria garantida.

### 6.4 Mapper genérico de `ResultSet` para DTO

Toda consulta repete o mesmo esqueleto: preparar, ligar parâmetros, executar, percorrer, converter, fechar. Só duas coisas mudam: **o SQL** e **como uma linha vira objeto**. Isolando a segunda numa interface, o esqueleto pode ser escrito uma única vez, com **genéricos**. É o padrão *Template Method* na forma de *callback*, o mesmo que o `JdbcTemplate` do Spring usa.

A interface:

```java
import java.sql.ResultSet;
import java.sql.SQLException;

/**
 * Converte a linha ATUAL de um ResultSet em um objeto do tipo T.
 * Interface funcional: pode ser implementada por uma lambda ou por uma referência a construtor/método.
 */
@FunctionalInterface
public interface RowMapper<T> {

    T mapear(ResultSet rs) throws SQLException;
}
```

O esqueleto genérico:

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

/**
 * Concentra a parte repetitiva de toda consulta (preparar, ligar parâmetros, percorrer, fechar).
 * O que muda de uma consulta para outra, o SQL e a conversão da linha, chega como argumento.
 */
public final class ConsultaGenerica {

    private ConsultaGenerica() {
    }

    public static <T> List<T> listar(Connection conexao, String sql, RowMapper<T> mapper, Object... parametros)
            throws SQLException {
        try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
            for (int i = 0; i < parametros.length; i++) {
                consulta.setObject(i + 1, parametros[i]); // parâmetros JDBC começam em 1
            }
            try (ResultSet rs = consulta.executeQuery()) {
                List<T> resultado = new ArrayList<>();
                while (rs.next()) {
                    resultado.add(mapper.mapear(rs));
                }
                return resultado;
            }
        }
    }

    /** Para consultas que devem devolver no máximo uma linha, como a busca por chave primária. */
    public static <T> Optional<T> buscarUm(Connection conexao, String sql, RowMapper<T> mapper, Object... parametros)
            throws SQLException {
        List<T> resultado = listar(conexao, sql, mapper, parametros);
        if (resultado.size() > 1) {
            throw new SQLException("Esperava no máximo 1 linha, veio " + resultado.size());
        }
        return resultado.stream().findFirst();
    }
}
```

Uso com três DTOs diferentes. Os DTOs (*Data Transfer Objects*) são `record`s (Java 16+): classes imutáveis só com dados, com construtor, *getters*, `equals`, `hashCode` e `toString` gerados pelo compilador. O mapper pode ser um **método estático** referenciado com `::`, ou uma **lambda** escrita no local da chamada:

```java
import java.math.BigDecimal;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.List;
import java.util.Optional;

/**
 * Usa ConsultaGenerica com três DTOs diferentes. Cada DTO traz seu próprio RowMapper.
 */
public class MapperDemo {

    /** DTO de filme. O mapper é um método estático compatível com RowMapper<FilmeDTO>. */
    record FilmeDTO(int id, String titulo, BigDecimal preco) {
        static FilmeDTO deLinha(ResultSet rs) throws SQLException {
            return new FilmeDTO(rs.getInt("film_id"), rs.getString("title"), rs.getBigDecimal("rental_rate"));
        }
    }

    record ClienteDTO(String nome, String email, boolean ativo) {
    }

    record TotalPorCategoriaDTO(String categoria, long filmes) {
    }

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            List<FilmeDTO> filmes = ConsultaGenerica.listar(conexao,
                    "SELECT film_id, title, rental_rate FROM film WHERE title LIKE ? ORDER BY title",
                    FilmeDTO::deLinha, "Ali%");
            System.out.println("Filmes que começam com 'Ali': " + filmes);

            // mapper escrito como lambda, ali mesmo
            RowMapper<ClienteDTO> clienteMapper = rs -> new ClienteDTO(
                    rs.getString("first_name") + " " + rs.getString("last_name"),
                    rs.getString("email"),
                    rs.getBoolean("activebool"));
            Optional<ClienteDTO> cliente = ConsultaGenerica.buscarUm(conexao,
                    "SELECT first_name, last_name, email, activebool FROM customer WHERE customer_id = ?",
                    clienteMapper, 155);
            System.out.println("Cliente 155: " + cliente.orElse(null));

            Optional<ClienteDTO> inexistente = ConsultaGenerica.buscarUm(conexao,
                    "SELECT first_name, last_name, email, activebool FROM customer WHERE customer_id = ?",
                    clienteMapper, 9999);
            System.out.println("Cliente 9999 encontrado? " + inexistente.isPresent());

            List<TotalPorCategoriaDTO> totais = ConsultaGenerica.listar(conexao, """
                    SELECT c.name, COUNT(*) AS filmes
                      FROM category c JOIN film_category fc ON fc.category_id = c.category_id
                     GROUP BY c.name
                    HAVING COUNT(*) >= ?
                     ORDER BY filmes DESC, c.name""",
                    rs -> new TotalPorCategoriaDTO(rs.getString("name"), rs.getLong("filmes")), 70);
            System.out.println("Categorias com 70 filmes ou mais:");
            for (TotalPorCategoriaDTO total : totais) {
                System.out.println("  " + total);
            }
        } catch (SQLException e) {
            System.err.println("Erro: " + e.getMessage());
        }
    }
}
```

**Saída:**

```
Filmes que começam com 'Ali': [FilmeDTO[id=14, titulo=Alice Fantasia, preco=0.99], FilmeDTO[id=15, titulo=Alien Center, preco=2.99], FilmeDTO[id=13, titulo=Ali Forever, preco=4.99]]
Cliente 155: ClienteDTO[nome=Gail Knight, email=gail.knight@sakilacustomer.org, ativo=true]
Cliente 9999 encontrado? false
Categorias com 70 filmes ou mais:
  TotalPorCategoriaDTO[categoria=Sports, filmes=74]
  TotalPorCategoriaDTO[categoria=Foreign, filmes=73]
```

O que o genérico `<T>` garante: `listar(..., FilmeDTO::deLinha, ...)` retorna `List<FilmeDTO>` sem nenhum *cast*, e o compilador recusaria atribuir o resultado a `List<ClienteDTO>`. O método `buscarUm` devolve `Optional`, que torna explícito no tipo que o cliente pode não existir, em vez de retornar `null` e esperar que o chamador lembre de testar.

Uma alternativa mais automática é o mapper por **reflexão**, que associa colunas a atributos pelo nome (o `BeanPropertyRowMapper` do Spring faz isso). Ele economiza código, mas troca erros de compilação por erros em tempo de execução quando um nome não bate. Para um projeto didático, o mapper explícito deixa a conversão visível e verificável.

### 6.5 Paginação no backend

Telas e APIs raramente mostram mil linhas de uma vez. Três abordagens:

1. **`LIMIT ? OFFSET ?`:** o banco devolve só as linhas da página. Simples e permite pular para qualquer página. Custo: para a página 200, o banco ainda percorre e descarta as 995 linhas anteriores; páginas profundas ficam lentas. Exige `ORDER BY` determinístico, ou a mesma linha pode aparecer em duas páginas.
2. **Keyset (ou *seek*):** `WHERE film_id > :ultimo_visto ORDER BY film_id LIMIT ?`. Usa o índice para ir direto ao ponto, com custo constante em qualquer profundidade, e não pula nem repete linhas quando há inserções entre uma página e outra. Limitação: só "próxima página", não "ir para a página 137". É o modelo de rolagem infinita.
3. **`ResultSet` rolável com `absolute()`:** traz o resultado inteiro e posiciona o cursor. No pgJDBC isso carrega todas as linhas na memória (seção 6.1), então serve apenas para resultados pequenos, já carregados por outro motivo.

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;

/**
 * Três formas de buscar uma página de filmes: LIMIT/OFFSET, keyset e ResultSet rolável.
 */
public class Paginacao {

    private static final int TAMANHO_PAGINA = 5;

    public static void main(String[] args) {
        try (Connection conexao = JdbcUtils.getConnection()) {
            int total = contarFilmes(conexao);
            int paginas = (total + TAMANHO_PAGINA - 1) / TAMANHO_PAGINA; // divisão arredondando para cima
            System.out.println("Total: " + total + " filmes, " + paginas + " páginas de " + TAMANHO_PAGINA);

            System.out.println("LIMIT/OFFSET, página 2:      " + porLimitOffset(conexao, 2));
            System.out.println("LIMIT/OFFSET, página " + paginas + ":    " + porLimitOffset(conexao, paginas));
            System.out.println("Keyset, depois do id 5:      " + porKeyset(conexao, 5));
            System.out.println("ResultSet rolável, página 2: " + porResultSetRolavel(conexao, 2));
        } catch (SQLException e) {
            System.err.println("Erro: " + e.getMessage());
        }
    }

    private static int contarFilmes(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT COUNT(*) FROM film")) {
            rs.next();
            return rs.getInt(1);
        }
    }

    /** O banco devolve só as linhas da página. ORDER BY é obrigatório para a ordem ser estável. */
    private static List<Integer> porLimitOffset(Connection conexao, int pagina) throws SQLException {
        String sql = "SELECT film_id FROM film ORDER BY film_id LIMIT ? OFFSET ?";
        try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
            consulta.setInt(1, TAMANHO_PAGINA);
            consulta.setInt(2, (pagina - 1) * TAMANHO_PAGINA);
            return lerIds(consulta);
        }
    }

    /** Continua a partir da última chave vista; usa o índice e não descarta linhas. */
    private static List<Integer> porKeyset(Connection conexao, int ultimoIdVisto) throws SQLException {
        String sql = "SELECT film_id FROM film WHERE film_id > ? ORDER BY film_id LIMIT ?";
        try (PreparedStatement consulta = conexao.prepareStatement(sql)) {
            consulta.setInt(1, ultimoIdVisto);
            consulta.setInt(2, TAMANHO_PAGINA);
            return lerIds(consulta);
        }
    }

    /** Traz a consulta inteira e posiciona o cursor no início da página com absolute(). */
    private static List<Integer> porResultSetRolavel(Connection conexao, int pagina) throws SQLException {
        List<Integer> ids = new ArrayList<>();
        try (Statement comando = conexao.createStatement(
                     ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_READ_ONLY);
             ResultSet rs = comando.executeQuery("SELECT film_id FROM film ORDER BY film_id")) {
            int primeiraLinha = (pagina - 1) * TAMANHO_PAGINA + 1;
            if (rs.absolute(primeiraLinha)) {
                do {
                    ids.add(rs.getInt(1));
                } while (ids.size() < TAMANHO_PAGINA && rs.next());
            }
        }
        return ids;
    }

    private static List<Integer> lerIds(PreparedStatement consulta) throws SQLException {
        List<Integer> ids = new ArrayList<>();
        try (ResultSet rs = consulta.executeQuery()) {
            while (rs.next()) {
                ids.add(rs.getInt(1));
            }
        }
        return ids;
    }
}
```

**Saída:**

```
Total: 1000 filmes, 200 páginas de 5
LIMIT/OFFSET, página 2:      [6, 7, 8, 9, 10]
LIMIT/OFFSET, página 200:    [996, 997, 998, 999, 1000]
Keyset, depois do id 5:      [6, 7, 8, 9, 10]
ResultSet rolável, página 2: [6, 7, 8, 9, 10]
```

As três abordagens devolvem os mesmos filmes para a página 2; a diferença está no custo. A conta `(total + TAMANHO_PAGINA - 1) / TAMANHO_PAGINA` é a divisão inteira arredondada para cima, para que 1001 filmes resultem em 201 páginas, e não 200.

### 6.6 Como evitar `ResultSet` aberto sem fechamento

- **Declare o `ResultSet` num try-with-resources**, próprio ou junto do comando. Com `PreparedStatement`, como os parâmetros precisam ser ligados antes de executar, o padrão é um try aninhado, como em `ListarLocacoes.buscarPorCliente`.
- **Nunca retorne um `ResultSet` de um método.** Quem recebe não sabe que precisa fechá-lo, nem fechar o `Statement` e a `Connection` por trás dele. Retorne `List<T>`, `Optional<T>` ou um `CachedRowSet`.
- **Saiba as regras de fechamento em cascata.** Fechar o `Statement` fecha seu `ResultSet`; fechar a `Connection` fecha seus comandos. E executar outra consulta no **mesmo** `Statement` fecha o `ResultSet` anterior: dois `ResultSet` abertos ao mesmo tempo exigem dois comandos.
- **Não guarde `ResultSet` em atributo de objeto.** Ele não deve viver mais que a unidade de trabalho.

### 6.7 Checklist de boas práticas

- [ ] `PreparedStatement` para todo valor variável; nenhuma concatenação de entrada externa.
- [ ] Recursos em try-with-resources; nenhum `ResultSet` retornado por método.
- [ ] Colunas listadas no `SELECT`, em vez de `SELECT *`: o mapeamento não quebra quando alguém acrescenta uma coluna, e menos dados trafegam.
- [ ] Leitura por nome de coluna (`getString("title")`), mais legível e resistente a mudanças na ordem.
- [ ] Colunas anuláveis lidas com `getObject(..., Wrapper.class)` ou `wasNull()`, e guardadas em wrapper.
- [ ] `BigDecimal` para dinheiro (`getBigDecimal`), nunca `double`.
- [ ] `java.time` (`LocalDate`, `LocalDateTime`) via `getObject`, em vez de `java.sql.Date`/`Timestamp`.
- [ ] `ORDER BY` determinístico em qualquer consulta paginada ou cuja ordem importe.
- [ ] `TYPE_FORWARD_ONLY` como padrão; rolável só com volume pequeno.
- [ ] `setFetchSize` (com autocommit desligado) para percorrer volumes grandes.
- [ ] Conversão linha a linha em objetos, com um método de mapeamento por tipo, reaproveitado entre consultas.
- [ ] Erros tratados pelo SQLState, sem engolir a exceção.

### Erros comuns desta seção

1. **Ler antes de chamar `next()`.** O cursor começa antes da primeira linha; `getString` lança `SQLException`.
2. **`if (rs.next())` quando se esperava várias linhas, ou `while` quando se esperava uma.**
3. **`getInt` em coluna anulável sem `wasNull()`.** O `0` mente.
4. **`wasNull()` depois de ler outra coluna.** Ele se refere sempre à última leitura.
5. **Índice de coluna começando em 0.** Começa em 1.

### Síntese da seção

- O cursor começa antes da primeira linha; `next()` avança; `ResultSet` rolável permite saltos, mas custa memória.
- `ResultSet` é conectado; `CachedRowSet` e listas de objetos são desconectados.
- Converter linhas em objetos de domínio isola o resto do programa do JDBC; um `RowMapper<T>` genérico elimina a repetição.
- Paginação: `LIMIT/OFFSET` para acesso aleatório, keyset para desempenho constante.

### Referências

- ORACLE. *Retrieving and Modifying Values from Result Sets* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/retrieving.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/retrieving.html)
- ORACLE. *Using CachedRowSetObjects* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/cachedrowset.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/cachedrowset.html)
- PGJDBC. *Issuing a Query and Processing the Result* (cursores e `fetchSize`). Disponível em: [https://jdbc.postgresql.org/documentation/query/](https://jdbc.postgresql.org/documentation/query/)
- FOWLER, M. *Patterns of Enterprise Application Architecture*. Boston: Addison-Wesley, 2002. Padrões Data Mapper e Data Transfer Object.
- GAMMA, E. et al. *Padrões de Projeto: soluções reutilizáveis de software orientado a objetos*. Porto Alegre: Bookman, 2000. Padrão Template Method.
- WINAND, M. *SQL Performance Explained*. Viena: Markus Winand, 2012. Cap. 7 (paginação e o método *seek*).

---

## 7. O que é controle de transação

### 7.1 Transação, propriedades ACID, commit automático e manual

Uma **transação** é uma sequência de operações que o banco trata como **uma unidade lógica de trabalho**: ou todas têm efeito, ou nenhuma tem. O exemplo clássico é a transferência bancária, com um débito e um crédito; se o sistema cair entre os dois, o dinheiro não pode sumir.

As garantias de uma transação são resumidas pela sigla **ACID**, cunhada por Haerder e Reuter (1983):

| Propriedade | Significado | Mecanismo típico |
|---|---|---|
| **Atomicidade** | Tudo ou nada. Uma falha no meio desfaz o que já foi feito | Log de transações e `ROLLBACK` |
| **Consistência** | A transação leva o banco de um estado válido a outro estado válido, respeitando todas as restrições | Restrições (`CHECK`, chaves) e regras da aplicação |
| **Isolamento** | Transações simultâneas não interferem umas nas outras além do permitido pelo nível de isolamento | Bloqueios ou MVCC (múltiplas versões das linhas) |
| **Durabilidade** | Depois do `COMMIT`, o resultado sobrevive a queda de energia ou travamento | Log gravado em disco (WAL) antes de confirmar |

**Commit automático e manual em JDBC:**

- Toda `Connection` nasce em **autocommit**: cada comando é uma transação própria, confirmada logo depois de executar. Simples e adequado para comandos isolados.
- Com `setAutoCommit(false)`, a conexão passa ao **modo manual**: os comandos se acumulam numa transação, que termina com `commit()` (confirma tudo) ou `rollback()` (desfaz tudo). A próxima instrução já abre uma nova transação.

O programa a seguir usa duas conexões, uma que escreve e outra que lê, para mostrar **quando** uma alteração fica visível para os outros:

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * Duas conexões, uma que escreve e outra que lê, mostram quando uma alteração se torna visível:
 * imediatamente em autocommit, só depois do commit em modo manual, e nunca depois de um rollback.
 */
public class AutoCommitDemo {

    public static void main(String[] args) throws SQLException {
        try (Connection escritor = JdbcUtils.getConnection();
             Connection leitor = JdbcUtils.getConnection();
             Statement ddl = escritor.createStatement()) {
            ddl.execute("CREATE TABLE demo_autocommit (id INTEGER PRIMARY KEY, descricao TEXT)");
            try {
                System.out.println("Autocommit ligado por padrão? " + escritor.getAutoCommit());
                inserir(escritor, 1, "gravada em autocommit");
                mostrar("Após INSERT 1 em autocommit", escritor, leitor);

                escritor.setAutoCommit(false); // a partir daqui, o escritor decide quando confirmar
                inserir(escritor, 2, "gravada e confirmada");
                mostrar("Após INSERT 2, antes do commit", escritor, leitor);
                escritor.commit();
                mostrar("Após commit()", escritor, leitor);

                inserir(escritor, 3, "gravada e desfeita");
                mostrar("Após INSERT 3, antes do rollback", escritor, leitor);
                escritor.rollback();
                mostrar("Após rollback()", escritor, leitor);
            } finally {
                escritor.rollback();
                escritor.setAutoCommit(true);
                ddl.execute("DROP TABLE demo_autocommit"); // deixa o banco como estava
            }
        }
    }

    private static void inserir(Connection conexao, int id, String descricao) throws SQLException {
        try (Statement comando = conexao.createStatement()) {
            comando.executeUpdate("INSERT INTO demo_autocommit VALUES (" + id + ", '" + descricao + "')");
        }
    }

    private static void mostrar(String momento, Connection escritor, Connection leitor) throws SQLException {
        System.out.printf("%-34s escritor vê %d linha(s) | leitor vê %d linha(s)%n",
                momento, contar(escritor), contar(leitor));
    }

    private static int contar(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT COUNT(*) FROM demo_autocommit")) {
            rs.next();
            return rs.getInt(1);
        }
    }
}
```

**Saída:**

```
Autocommit ligado por padrão? true
Após INSERT 1 em autocommit        escritor vê 1 linha(s) | leitor vê 1 linha(s)
Após INSERT 2, antes do commit     escritor vê 2 linha(s) | leitor vê 1 linha(s)
Após commit()                      escritor vê 2 linha(s) | leitor vê 2 linha(s)
Após INSERT 3, antes do rollback   escritor vê 3 linha(s) | leitor vê 2 linha(s)
Após rollback()                    escritor vê 2 linha(s) | leitor vê 2 linha(s)
```

A coluna do leitor é a prova: a linha 2 só aparece para ele depois do `commit()`, e a linha 3, desfeita com `rollback()`, nunca aparece. Já o escritor enxerga as próprias alterações não confirmadas. No fim, o programa apaga a tabela que criou.

### 7.2 Níveis de isolamento

Isolamento total (executar as transações uma de cada vez) seria seguro e lento. O padrão SQL define níveis que trocam isolamento por concorrência, caracterizados por quais **anomalias** cada um permite:

- **Leitura suja (*dirty read*):** ler dados que outra transação alterou e ainda não confirmou. Se ela fizer rollback, você leu algo que nunca existiu.
- **Leitura não repetível (*non-repeatable read*):** ler a mesma linha duas vezes na mesma transação e obter valores diferentes, porque outra transação alterou e confirmou entre as leituras.
- **Leitura fantasma (*phantom read*):** repetir uma consulta com filtro e receber **linhas novas** que outra transação inseriu e confirmou.
- **Anomalia de serialização:** o resultado de transações concorrentes não corresponde a nenhuma ordem em que elas pudessem ter executado uma de cada vez.

| Nível (constante em `Connection`) | Leitura suja | Não repetível | Fantasma | Anomalia de serialização |
|---|---|---|---|---|
| `TRANSACTION_READ_UNCOMMITTED` | Permitida pelo padrão; **impossível no PostgreSQL** | Possível | Possível | Possível |
| `TRANSACTION_READ_COMMITTED` (padrão no PostgreSQL) | Impossível | Possível | Possível | Possível |
| `TRANSACTION_REPEATABLE_READ` | Impossível | Impossível | Permitida pelo padrão; **impossível no PostgreSQL** | Possível |
| `TRANSACTION_SERIALIZABLE` | Impossível | Impossível | Impossível | Impossível |

O PostgreSQL implementa isolamento com **MVCC**: cada transação lê uma fotografia (*snapshot*) dos dados confirmados. Em `READ COMMITTED`, a fotografia é tirada a **cada comando**; em `REPEATABLE READ`, uma única vez, no primeiro comando da transação. Em `SERIALIZABLE`, o banco ainda monitora dependências entre transações (técnica SSI) e aborta uma delas se o resultado não for serializável. Nos dois níveis mais altos, a aplicação **precisa estar preparada para repetir a transação** quando receber o SQLState `40001`.

O nível é definido com `conexao.setTransactionIsolation(...)`, antes de a transação começar.

### 7.3 Demonstração: leitura suja e efeitos de cada nível

```java
import java.math.BigDecimal;
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * Duas transações concorrentes (A e B) sobre a mesma linha, com níveis de isolamento diferentes.
 * A tabela demo_isolamento é criada no início e apagada no fim.
 */
public class IsolamentoDemo {

    public static void main(String[] args) throws SQLException {
        try (Connection a = JdbcUtils.getConnection();
             Connection b = JdbcUtils.getConnection();
             Statement ddl = a.createStatement()) {
            ddl.execute("CREATE TABLE demo_isolamento (id INTEGER PRIMARY KEY, saldo NUMERIC(10,2))");
            ddl.execute("INSERT INTO demo_isolamento VALUES (1, 100.00)");
            a.setAutoCommit(false);
            b.setAutoCommit(false);
            try {
                tentarLeituraSuja(a, b);
                leituraNaoRepetivel(a, b);
                leituraRepetivel(a, b);
            } finally {
                a.rollback();
                b.rollback();
                a.setAutoCommit(true);
                ddl.execute("DROP TABLE demo_isolamento");
            }
        }
    }

    private static void tentarLeituraSuja(Connection a, Connection b) throws SQLException {
        System.out.println("== 1. READ UNCOMMITTED: tentativa de leitura suja ==");
        b.setTransactionIsolation(Connection.TRANSACTION_READ_UNCOMMITTED);
        executar(a, "UPDATE demo_isolamento SET saldo = 999.00 WHERE id = 1");
        System.out.println("A alterou o saldo para 999.00 e NÃO confirmou");
        System.out.println("A lê: " + saldo(a));
        System.out.println("B (" + nivel(b) + ") lê: " + saldo(b));
        a.rollback();
        b.commit();
        System.out.println("A fez rollback; o 999.00 nunca existiu para ninguém além de A");
    }

    private static void leituraNaoRepetivel(Connection a, Connection b) throws SQLException {
        System.out.println();
        System.out.println("== 2. READ COMMITTED: leitura não repetível ==");
        b.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
        System.out.println("B (" + nivel(b) + ") lê: " + saldo(b));
        executar(a, "UPDATE demo_isolamento SET saldo = 150.00 WHERE id = 1");
        a.commit();
        System.out.println("A alterou para 150.00 e confirmou");
        System.out.println("B lê de novo, na MESMA transação: " + saldo(b));
        b.commit();
    }

    private static void leituraRepetivel(Connection a, Connection b) throws SQLException {
        System.out.println();
        System.out.println("== 3. REPEATABLE READ: leitura estável e conflito de escrita ==");
        b.setTransactionIsolation(Connection.TRANSACTION_REPEATABLE_READ);
        System.out.println("B (" + nivel(b) + ") lê: " + saldo(b));
        executar(a, "UPDATE demo_isolamento SET saldo = 200.00 WHERE id = 1");
        a.commit();
        System.out.println("A alterou para 200.00 e confirmou");
        System.out.println("B lê de novo, na MESMA transação: " + saldo(b));
        try {
            executar(b, "UPDATE demo_isolamento SET saldo = saldo + 10 WHERE id = 1");
        } catch (SQLException e) {
            System.out.println("B tenta atualizar a mesma linha -> SQLState " + e.getSQLState() + ": " + e.getMessage());
            b.rollback();
        }
        System.out.println("Depois do rollback, B lê: " + saldo(b));
        b.commit();
    }

    private static void executar(Connection conexao, String sql) throws SQLException {
        try (Statement comando = conexao.createStatement()) {
            comando.executeUpdate(sql);
        }
    }

    private static BigDecimal saldo(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT saldo FROM demo_isolamento WHERE id = 1")) {
            rs.next();
            return rs.getBigDecimal(1);
        }
    }

    /** Pergunta ao servidor qual nível a transação atual realmente usa. */
    private static String nivel(Connection conexao) throws SQLException {
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SHOW transaction_isolation")) {
            rs.next();
            return rs.getString(1);
        }
    }
}
```

**Saída:**

```
== 1. READ UNCOMMITTED: tentativa de leitura suja ==
A alterou o saldo para 999.00 e NÃO confirmou
A lê: 999.00
B (read uncommitted) lê: 100.00
A fez rollback; o 999.00 nunca existiu para ninguém além de A

== 2. READ COMMITTED: leitura não repetível ==
B (read committed) lê: 100.00
A alterou para 150.00 e confirmou
B lê de novo, na MESMA transação: 150.00

== 3. REPEATABLE READ: leitura estável e conflito de escrita ==
B (repeatable read) lê: 150.00
A alterou para 200.00 e confirmou
B lê de novo, na MESMA transação: 150.00
B tenta atualizar a mesma linha -> SQLState 40001: ERROR: could not serialize access due to concurrent update
Depois do rollback, B lê: 200.00
```

O que cada parte mostra:

1. **Leitura suja não acontece no PostgreSQL.** B pediu `READ UNCOMMITTED`, e o servidor confirmou o nível (`read uncommitted`), mas leu `100.00`, o valor confirmado, e não o `999.00` pendente de A. O PostgreSQL aceita o nome do nível, porque o padrão SQL permite que um nível ofereça **mais** proteção que o mínimo, e o executa como `READ COMMITTED`. Bancos que implementam o nível literalmente, como SQL Server e MySQL/InnoDB, mostrariam `999.00` nessa linha e entregariam a B um valor que o rollback de A fez desaparecer. É exatamente esse risco que torna a leitura suja perigosa.
2. **`READ COMMITTED` permite leitura não repetível.** B leu `100.00` e, na mesma transação, depois do commit de A, leu `150.00`. Um relatório que somasse a mesma conta duas vezes daria valores incoerentes.
3. **`REPEATABLE READ` mantém a fotografia.** B continuou lendo `150.00` mesmo depois de A confirmar `200.00`. Quando B tentou **alterar** a linha que mudou depois de sua fotografia, o banco recusou com `40001` (*could not serialize access due to concurrent update*), em vez de deixar B sobrescrever a alteração de A com base num valor antigo, o que seria uma **atualização perdida**. Depois do rollback, uma nova transação de B enxerga `200.00`.

### 7.4 Quais propriedades ACID são mais desafiadoras

**Isolamento** é a mais difícil de manter, por três motivos. Primeiro, ele está em tensão direta com desempenho: cada nível mais forte reduz concorrência (mais bloqueios ou mais transações abortadas). Segundo, é a propriedade que mais exige do programador: o banco escolhe um nível padrão que **permite** anomalias (`READ COMMITTED`), e cabe à aplicação perceber onde isso é um problema e usar `SELECT ... FOR UPDATE`, um nível mais alto ou repetição em caso de `40001`. Terceiro, os nomes enganam: o mesmo `REPEATABLE READ` tem comportamentos diferentes em PostgreSQL, MySQL e Oracle, e o padrão SQL foi criticado justamente por definir os níveis de forma ambígua (Berenson *et al.*, 1995).

**Consistência** vem em segundo lugar, porque é a única que o banco **não** garante sozinho: ele garante as restrições declaradas, mas a regra "o total debitado é igual ao total creditado" é da aplicação. Uma transação atômica, isolada e durável que debita sem creditar é perfeitamente "válida" para o banco.

**Atomicidade e durabilidade** são as mais bem resolvidas num servidor único, com log de escrita antecipada (*write-ahead log*). Ficam difíceis em **sistemas distribuídos**, quando uma operação envolve dois bancos ou um banco e um serviço externo: aí entram protocolos como o *two-phase commit* ou padrões como *Saga*, com ações de compensação.

### Síntese da seção

- Transação é uma unidade de trabalho com garantias ACID.
- JDBC começa em autocommit; `setAutoCommit(false)` passa o controle para `commit()` e `rollback()`, e a outra conexão só enxerga o que foi confirmado.
- Níveis de isolamento trocam proteção contra anomalias por concorrência; o PostgreSQL nunca permite leitura suja e usa `READ COMMITTED` como padrão.

### Referências

- HAERDER, T.; REUTER, A. Principles of transaction-oriented database recovery. *ACM Computing Surveys*, v. 15, n. 4, p. 287-317, 1983.
- BERENSON, H. et al. A critique of ANSI SQL isolation levels. In: *Proceedings of the 1995 ACM SIGMOD International Conference on Management of Data*. San Jose: ACM, 1995. p. 1-10.
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: Transaction Isolation* (seção 13.2). Disponível em: [https://www.postgresql.org/docs/16/transaction-iso.html](https://www.postgresql.org/docs/16/transaction-iso.html)
- KLEPPMANN, M. *Designing Data-Intensive Applications*. Sebastopol: O'Reilly, 2017. Cap. 7 (Transactions).
- PORTS, D. R. K.; GRITTNER, K. Serializable snapshot isolation in PostgreSQL. *Proceedings of the VLDB Endowment*, v. 5, n. 12, p. 1850-1861, 2012.

---

## 8. Como implementar controle de transação em Java

### 8.1 O fluxo `setAutoCommit(false)`, `commit()` e `rollback()`

O esqueleto de toda transação JDBC tem quatro partes: desligar o autocommit, executar os comandos, confirmar no caminho feliz e desfazer em **qualquer** falha:

```java
try (Connection conexao = JdbcUtils.getConnection()) {   // (1) recurso garantido
    conexao.setAutoCommit(false);                         // (2) início da transação
    try {
        // ... comandos da unidade de trabalho ...
        conexao.commit();                                 // (3) tudo certo: confirma
    } catch (SQLException | RuntimeException e) {
        conexao.rollback();                               // (4) qualquer falha: desfaz
        throw e;                                          //     e avisa quem chamou
    }
}
```

Por que dois blocos `try`:

- o **externo** (try-with-resources) garante que a conexão será fechada. Ele não faz rollback;
- o **interno** decide o destino da transação. O `rollback` precisa acontecer **enquanto a conexão ainda está aberta**, e o `catch` do try-with-resources externo já recebe a conexão fechada.

Detalhes que costumam escapar:

- **Não engula a exceção depois do rollback.** Relance-a (ou embrulhe numa exceção da aplicação) para quem chamou saber que a operação falhou.
- **Capture também `RuntimeException`.** Um `NullPointerException` ou `IllegalStateException` no meio da transação deve desfazê-la tanto quanto uma `SQLException`.
- **O que acontece se ninguém chamar `commit` nem `rollback`?** A especificação deixa o comportamento de `close()` com transação aberta a cargo do driver; o PostgreSQL descarta a transação. Contar com isso é frágil, e com pool de conexões é pior ainda: a conexão volta ao pool no meio de uma transação.
- **Uma conexão de pool deve ser devolvida no estado em que foi recebida.** Se o código mudou autocommit ou isolamento, restaure-os, ou confie num pool que faça isso (o HikariCP faz).

### 8.2 `Savepoint` e exceções verificadas e não verificadas

Um **savepoint** é um marcador **dentro** de uma transação. `rollback(savepoint)` desfaz apenas o que veio depois dele; o que veio antes continua pendente e será confirmado ou desfeito junto com a transação. `releaseSavepoint` descarta o marcador quando ele não é mais necessário.

**Quando usar:**

- processamento em que alguns itens podem falhar sem invalidar os outros: importar um arquivo pulando linhas ruins, gravar um pedido descartando itens sem estoque;
- tentativa e alternativa: tentar inserir e, se violar `UNIQUE`, desfazer só a tentativa e atualizar;
- no PostgreSQL, há um motivo a mais: depois de **qualquer** erro, a transação fica **abortada** e recusa todos os comandos seguintes até um rollback. O savepoint é a única forma de continuar a transação depois de um erro esperado.

**Quando não usar:** como substituto de validação simples (verificar `quantidade > 0` em Java é mais barato que provocar o erro no banco), ou em transações em que qualquer falha deve desfazer tudo.

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Savepoint;
import java.sql.Statement;

/**
 * Grava os itens de um pedido numa transação. Sem savepoint, um item inválido inutiliza
 * a transação inteira; com savepoint, só aquele item é desfeito.
 */
public class SavepointDemo {

    private static final String[] PRODUTOS = {"Teclado", "Mouse", "Monitor"};
    private static final int[] QUANTIDADES = {2, 0, 1}; // o Mouse viola o CHECK (quantidade > 0)

    public static void main(String[] args) throws SQLException {
        try (Connection conexao = JdbcUtils.getConnection();
             Statement comando = conexao.createStatement()) {
            comando.execute("""
                CREATE TEMPORARY TABLE item_pedido (
                    produto    VARCHAR(40) NOT NULL,
                    quantidade INTEGER     NOT NULL CHECK (quantidade > 0)
                )""");
            conexao.setAutoCommit(false);

            System.out.println("== Sem savepoint ==");
            try (PreparedStatement insercao = conexao.prepareStatement("INSERT INTO item_pedido VALUES (?, ?)")) {
                for (int i = 0; i < PRODUTOS.length; i++) {
                    try {
                        inserir(insercao, PRODUTOS[i], QUANTIDADES[i]);
                        System.out.println("  " + PRODUTOS[i] + ": gravado");
                    } catch (SQLException e) {
                        System.out.println("  " + PRODUTOS[i] + ": SQLState " + e.getSQLState() + " - "
                                + e.getMessage().lines().findFirst().orElse(""));
                    }
                }
            }
            conexao.rollback();
            System.out.println("  rollback; itens gravados: " + contar(comando));

            System.out.println("== Com savepoint por item ==");
            try (PreparedStatement insercao = conexao.prepareStatement("INSERT INTO item_pedido VALUES (?, ?)")) {
                for (int i = 0; i < PRODUTOS.length; i++) {
                    Savepoint antesDoItem = conexao.setSavepoint("item_" + i);
                    try {
                        inserir(insercao, PRODUTOS[i], QUANTIDADES[i]);
                        conexao.releaseSavepoint(antesDoItem); // item aceito: o marcador não é mais necessário
                        System.out.println("  " + PRODUTOS[i] + ": gravado");
                    } catch (SQLException e) {
                        conexao.rollback(antesDoItem); // desfaz só este item; a transação continua válida
                        System.out.println("  " + PRODUTOS[i] + ": recusado e desfeito até o savepoint");
                    }
                }
            }
            conexao.commit();
            System.out.println("  commit; itens gravados: " + contar(comando));
            conexao.commit(); // encerra a transação aberta pela contagem
        }
    }

    private static void inserir(PreparedStatement insercao, String produto, int quantidade) throws SQLException {
        insercao.setString(1, produto);
        insercao.setInt(2, quantidade);
        insercao.executeUpdate();
    }

    private static String contar(Statement comando) throws SQLException {
        try (ResultSet rs = comando.executeQuery("SELECT string_agg(produto, ', ') FROM item_pedido")) {
            rs.next();
            String produtos = rs.getString(1);
            return produtos == null ? "nenhum" : produtos;
        }
    }
}
```

**Saída:**

```
== Sem savepoint ==
  Teclado: gravado
  Mouse: SQLState 23514 - ERROR: new row for relation "item_pedido" violates check constraint "item_pedido_quantidade_check"
  Monitor: SQLState 25P02 - ERROR: current transaction is aborted, commands ignored until end of transaction block
  rollback; itens gravados: nenhum
== Com savepoint por item ==
  Teclado: gravado
  Mouse: recusado e desfeito até o savepoint
  Monitor: gravado
  commit; itens gravados: Teclado, Monitor
```

Na primeira parte, o Monitor, um item **válido**, foi recusado com `25P02` (*current transaction is aborted*): o erro do Mouse contaminou a transação, e só restou o rollback total. Na segunda, cada item tem seu savepoint; o Mouse foi desfeito isoladamente, e o commit gravou Teclado e Monitor.

**Exceções verificadas e não verificadas dentro da transação:**

| Tipo | Exemplos | Tratamento na transação |
|---|---|---|
| Verificada de infraestrutura | `SQLException`, `BatchUpdateException` | O compilador obriga a declarar ou capturar. Rollback e relançamento |
| Verificada de negócio | `SaldoInsuficienteException` (criada pela aplicação) | Também obriga tratamento, o que é desejável para regras que o chamador deve conhecer. Rollback e relançamento |
| Não verificada | `IllegalStateException`, `NullPointerException`, `ArithmeticException` | O compilador **não** avisa. Se o `catch` só tiver `SQLException`, ela escapa sem rollback. Por isso o `catch` inclui `RuntimeException` |

O *multi-catch* `catch (SQLException | SaldoInsuficienteException | RuntimeException e)` seguido de `throw e` usa o **relançamento preciso** (Java 7): o compilador sabe que `e` só pode ser um desses tipos e aceita que o método declare apenas `throws SQLException, SaldoInsuficienteException`, sem generalizar para `Exception`.

Em frameworks como Spring, `@Transactional` aplica a mesma lógica de forma declarativa, com um detalhe que confunde muitos desenvolvedores: por padrão, ele faz rollback só para exceções **não verificadas**, e confirma a transação quando sai uma exceção verificada, a menos que se configure `rollbackFor`.

### 8.3 Exemplo completo: transferência bancária com rollback

A exceção de negócio, verificada:

```java
import java.math.BigDecimal;

/** Exceção checada de regra de negócio: quem chama transferir() é obrigado a tratá-la. */
public class SaldoInsuficienteException extends Exception {

    private static final long serialVersionUID = 1L;

    public SaldoInsuficienteException(int conta, BigDecimal saldo, BigDecimal valor) {
        super("saldo insuficiente na conta " + conta + ": saldo " + saldo + ", pedido " + valor);
    }
}
```

O programa cria a tabela `conta_demo`, executa três transferências e apaga a tabela no fim. Os saldos são sempre lidos por **outra conexão**, a de auditoria, que só enxerga o que foi confirmado. É a prova de que o commit e o rollback de fato aconteceram no banco:

```java
import java.math.BigDecimal;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

/**
 * Transferência entre contas: débito e crédito na mesma transação.
 * Os saldos são sempre lidos por uma SEGUNDA conexão, que só enxerga o que foi confirmado.
 */
public class TransferenciaBancaria {

    public static void main(String[] args) throws SQLException {
        try (Connection auditoria = JdbcUtils.getConnection();
             Statement ddl = auditoria.createStatement()) {
            ddl.execute("""
                CREATE TABLE conta_demo (
                    numero   INTEGER       PRIMARY KEY,
                    titular  VARCHAR(40)   NOT NULL,
                    saldo    NUMERIC(10,2) NOT NULL CHECK (saldo >= 0)
                )""");
            ddl.execute("INSERT INTO conta_demo VALUES (1, 'Ana', 1000.00), (2, 'Bruno', 200.00)");
            try {
                imprimirSaldos(auditoria, "Saldos iniciais");
                executar(auditoria, 1, 2, new BigDecimal("300.00"));  // deve confirmar
                executar(auditoria, 2, 1, new BigDecimal("5000.00")); // regra de negócio recusa
                executar(auditoria, 1, 99, new BigDecimal("50.00"));  // conta de destino inexistente
            } finally {
                ddl.execute("DROP TABLE conta_demo"); // deixa o banco como estava
            }
        }
    }

    private static void executar(Connection auditoria, int origem, int destino, BigDecimal valor)
            throws SQLException {
        System.out.println();
        System.out.println("Transferir " + valor + " da conta " + origem + " para a conta " + destino);
        try {
            transferir(origem, destino, valor);
            System.out.println("  COMMIT");
        } catch (SaldoInsuficienteException | IllegalStateException e) {
            System.out.println("  ROLLBACK: " + e.getMessage());
        }
        imprimirSaldos(auditoria, "  Saldos vistos por outra conexão");
    }

    /**
     * Ou as duas atualizações são confirmadas, ou nenhuma. Qualquer exceção, checada
     * (SQLException, SaldoInsuficienteException) ou não checada (RuntimeException), desfaz a transação.
     */
    public static void transferir(int origem, int destino, BigDecimal valor)
            throws SQLException, SaldoInsuficienteException {
        try (Connection conexao = JdbcUtils.getConnection()) {
            conexao.setAutoCommit(false);
            try {
                BigDecimal saldo = saldoComBloqueio(conexao, origem);
                if (saldo.compareTo(valor) < 0) {
                    throw new SaldoInsuficienteException(origem, saldo, valor);
                }
                movimentar(conexao, origem, valor.negate());
                System.out.println("  débito feito; dentro da transação a conta " + origem
                        + " já tem " + saldoComBloqueio(conexao, origem));
                movimentar(conexao, destino, valor);
                conexao.commit();
            } catch (SQLException | SaldoInsuficienteException | RuntimeException e) {
                conexao.rollback();
                throw e; // relança a exceção original, com o tipo preservado
            }
        } // close() encerra a sessão; uma transação ainda aberta seria descartada pelo servidor
    }

    /** SELECT ... FOR UPDATE trava a linha até o fim da transação: ninguém altera o saldo no meio. */
    private static BigDecimal saldoComBloqueio(Connection conexao, int numero) throws SQLException {
        try (PreparedStatement consulta = conexao.prepareStatement(
                "SELECT saldo FROM conta_demo WHERE numero = ? FOR UPDATE")) {
            consulta.setInt(1, numero);
            try (ResultSet rs = consulta.executeQuery()) {
                if (!rs.next()) {
                    throw new IllegalStateException("conta " + numero + " não existe");
                }
                return rs.getBigDecimal(1);
            }
        }
    }

    private static void movimentar(Connection conexao, int numero, BigDecimal valor) throws SQLException {
        try (PreparedStatement atualizacao = conexao.prepareStatement(
                "UPDATE conta_demo SET saldo = saldo + ? WHERE numero = ?")) {
            atualizacao.setBigDecimal(1, valor);
            atualizacao.setInt(2, numero);
            if (atualizacao.executeUpdate() != 1) {
                throw new IllegalStateException("conta " + numero + " não existe");
            }
        }
    }

    private static void imprimirSaldos(Connection conexao, String titulo) throws SQLException {
        try (Statement comando = conexao.createStatement();
             ResultSet rs = comando.executeQuery("SELECT numero, titular, saldo FROM conta_demo ORDER BY numero")) {
            StringBuilder linha = new StringBuilder(titulo).append(":");
            while (rs.next()) {
                linha.append(" [").append(rs.getInt(1)).append(" ").append(rs.getString(2))
                        .append(" = ").append(rs.getBigDecimal(3)).append("]");
            }
            System.out.println(linha);
        }
    }
}
```

**Saída:**

```
Saldos iniciais: [1 Ana = 1000.00] [2 Bruno = 200.00]

Transferir 300.00 da conta 1 para a conta 2
  débito feito; dentro da transação a conta 1 já tem 700.00
  COMMIT
  Saldos vistos por outra conexão: [1 Ana = 700.00] [2 Bruno = 500.00]

Transferir 5000.00 da conta 2 para a conta 1
  ROLLBACK: saldo insuficiente na conta 2: saldo 500.00, pedido 5000.00
  Saldos vistos por outra conexão: [1 Ana = 700.00] [2 Bruno = 500.00]

Transferir 50.00 da conta 1 para a conta 99
  débito feito; dentro da transação a conta 1 já tem 650.00
  ROLLBACK: conta 99 não existe
  Saldos vistos por outra conexão: [1 Ana = 700.00] [2 Bruno = 500.00]
```

Os três cenários:

1. **Commit.** Débito e crédito executados, `commit()` na linha 65, e a conexão de auditoria passa a ver 700 e 500.
2. **Rollback por regra de negócio.** O saldo foi lido com `SELECT ... FOR UPDATE`, que **trava** a linha até o fim da transação: nenhuma outra transferência simultânea pode alterar o saldo entre a verificação e o débito. Como 500 é menor que 5000, `SaldoInsuficienteException` foi lançada antes de qualquer alteração, e o rollback apenas encerrou a transação.
3. **Rollback depois de uma alteração.** Este é o caso que justifica a transação. O débito da conta 1 **foi executado** (dentro da transação, o saldo já era 650), mas o crédito falhou porque a conta 99 não existe, com uma `IllegalStateException`, não verificada. O `rollback()` da linha 67 desfez o débito, e a conta de auditoria continua vendo 700: os 50 não desapareceram. Sem a transação, com autocommit, o débito teria sido confirmado sozinho.

Decisões de projeto:

- **A conexão é aberta e fechada dentro de `transferir`.** A transação tem exatamente o escopo do método: a unidade de trabalho de negócio. Num sistema maior, essa responsabilidade fica numa camada de serviço, que abre a transação e chama vários DAOs com a mesma conexão.
- **`BigDecimal` para dinheiro.** `double` não representa 0,10 exatamente, e erros de arredondamento se acumulam.
- **`executeUpdate() != 1` vira exceção.** Atualizar zero linhas não é erro para o SQL, mas é para a regra de negócio.
- **Restrição `CHECK (saldo >= 0)` no banco.** É a última linha de defesa: mesmo que um bug na aplicação pulasse a verificação de saldo, o banco recusaria deixar a conta negativa, e a exceção levaria ao rollback.

### Erros comuns desta seção

1. **Esquecer `setAutoCommit(false)`.** Cada comando é confirmado sozinho e o `rollback()` não tem o que desfazer.
2. **Rollback no `catch` só de `SQLException`.** Exceções não verificadas escapam sem desfazer nada.
3. **Engolir a exceção depois do rollback.** O chamador acha que a operação deu certo.
4. **Verificar o saldo com `SELECT` comum e debitar depois.** Duas transações simultâneas leem o mesmo saldo e as duas debitam. Use `FOR UPDATE` ou um `UPDATE ... WHERE saldo >= ?` com verificação de linhas afetadas.
5. **Transações longas, com espera por usuário ou chamada de rede no meio.** Seguram bloqueios e conexões. Uma transação deve conter só o trabalho de banco necessário.
6. **No PostgreSQL, continuar usando a transação depois de um erro.** Sem savepoint, tudo o que vier depois falha com `25P02`.

### Síntese da seção

- Fluxo: `setAutoCommit(false)`, comandos, `commit()` no sucesso, `rollback()` em qualquer exceção, relançando-a; try-with-resources por fora para fechar a conexão.
- `Savepoint` desfaz parte de uma transação e, no PostgreSQL, é o que permite continuar depois de um erro.
- O `catch` da transação cobre exceções verificadas e não verificadas.
- A transferência mostrou o rollback desfazendo um débito já executado, confirmado por uma segunda conexão.

### Referências

- ORACLE. *Using Transactions* (The Java Tutorials). Disponível em: [https://docs.oracle.com/javase/tutorial/jdbc/basics/transactions.html](https://docs.oracle.com/javase/tutorial/jdbc/basics/transactions.html)
- ORACLE. *Java SE 21 API: java.sql.Savepoint*. Disponível em: [https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Savepoint.html](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Savepoint.html)
- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL 16 Documentation: SAVEPOINT* e *Explicit Locking* (`SELECT ... FOR UPDATE`). Disponível em: [https://www.postgresql.org/docs/16/sql-savepoint.html](https://www.postgresql.org/docs/16/sql-savepoint.html) e [https://www.postgresql.org/docs/16/explicit-locking.html](https://www.postgresql.org/docs/16/explicit-locking.html)
- BLOCH, J. *Effective Java*. 3. ed. Boston: Addison-Wesley, 2018. Item 9 (prefira try-with-resources) e itens 70 a 77 (exceções).
- GRAY, J.; REUTER, A. *Transaction Processing: Concepts and Techniques*. San Francisco: Morgan Kaufmann, 1993.
- SPRING. *Spring Framework Reference: Declarative Transaction Management* (regras de rollback). Disponível em: [https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)

---

## Fechamento do roteiro

| Seção | Ideia central |
|---|---|
| Bancos relacionais | Tabelas ligadas por valores de chave; regras de integridade declaradas no esquema valem para todos os programas |
| Introdução ao JDBC | Interfaces no JDK, implementação no driver do fornecedor; drivers tipo 4 são Java puro |
| Principais classes | `DataSource`/`DriverManager` fornecem `Connection`; comandos executam; `ResultSet` traz o resultado; tudo se fecha |
| Conexão | URL e credenciais em configuração externa por ambiente; pool compartilhado, conexão por unidade de trabalho |
| Comandos SQL | `PreparedStatement` sempre que houver valor variável; lote para desempenho, transação para atomicidade |
| Resultados | Cursor, nulos com wrappers, conversão em objetos com um `RowMapper<T>`, paginação por keyset ou `LIMIT/OFFSET` |
| Controle de transação | ACID; autocommit por padrão; níveis de isolamento e suas anomalias |
| Transação em Java | `setAutoCommit(false)`, `commit`, `rollback` em qualquer exceção, `Savepoint` para falhas parciais |

O fio condutor do roteiro é a **responsabilidade por recursos e por consistência**. Do lado dos recursos, toda conexão, comando e resultado aberto precisa ser fechado, e o try-with-resources transforma essa obrigação em estrutura de código. Do lado da consistência, o banco protege o que é declarado no esquema e confirmado numa transação; o que fica fora disso, como uma validação só em Java, uma concatenação de texto num comando ou uma sequência de comandos em autocommit, é exatamente onde os erros das saídas acima apareceram.
