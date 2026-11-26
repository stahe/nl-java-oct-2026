# Java 25 leren

📖 **Lees de tutorial: [https://stahe.github.io/nl-java-oct-2026/](https://stahe.github.io/nl-java-oct-2026/)**

Deze cursus leert u de taal [Java](https://dev.java/) 25 **aan de hand van voorbeelden**: meer dan tweehonderd programma's (320 Java-bestanden), regel voor regel toegelicht, met hun uitvoerresultaten erbij. Hij begint met de basis van de taal en behandelt databasetoegang met JDBC en Hibernate, netwerkprogrammering en webservices met Spring Boot.

Dit is de Java-port van de cursus [C# 14 leren met .NET 10](https://stahe.github.io/nl-csharp-oct-2026/) (oktober 2026), die zelf een herschrijving is van een C#-cursus uit 2008: dezelfde opzet, dezelfde voorbeelden, dezelfde rode draad, maar geschreven in modern Java. Alle programma's compileren **zonder fouten of waarschuwingen** met JDK 25 (`javac -Xlint:all`) en zijn uitgevoerd; de resultaten in de cursus zijn die van deze uitvoeringen.

| C# 14-cursus (2026) | Java 25-cursus (2026) |
|---|---|
| C# 14, .NET 10 (LTS) | Java 25 (LTS), JDK 25 |
| applicaties met één bestand (`dotnet run prog.cs`) | compacte bronbestanden (`java Prog.java`) |
| `.csproj`-projecten, `.slnx`-solutions, NuGet | Maven-projecten (`pom.xml`), Maven Central |
| properties, structs, operator-overloading | accessors, records, sealed classes, pattern matching |
| LINQ | Stream API |
| delegates en events | functionele interfaces, lambdas, listeners |
| `Task`, `async` / `await` | `CompletableFuture`, virtual threads |
| MSTest, Microsoft.Extensions.DependencyInjection | JUnit 6, Spring Framework 7 |
| System.Text.Json | Jackson 3 |
| ADO.NET, MySqlConnector | JDBC, MySQL Connector/J, HikariCP |
| Entity Framework Core | **Hibernate 7** (Jakarta Persistence 3.2) |
| `HttpClient`, `TcpClient` / `TcpListener` | `java.net.http.HttpClient`, `Socket` / `ServerSocket` |
| ASP.NET Core Minimal API | Spring Boot 4 |

## Opbouw van de cursus

| Hoofdstuk | Inhoud |
|---|---|
| Installatie | JDK 25, IntelliJ IDEA / VS Code, de opdrachten `java` en `javac`, compacte bronbestanden, Maven, multimoduleprojecten |
| Basis van de taal | typen, `var`, codeblokken, conversies, arrays, operatoren, `switch`-expressies en pattern matching, checked en unchecked exceptions, `try` met resources, enumeraties, het doorgeven van parameters |
| Klassen, records, interfaces | klassen, overerving, polymorfisme, sealed classes, `equals` / `hashCode` / `compareTo`, interfaces, abstracte klassen, generics, pakketten en modules, records, pattern matching op objecten, `Optional` |
| Veelgebruikte Java-klassen | strings, arrays, collecties (inclusief sequenced collections), **Stream API** en `Gatherers`, tekst- en binaire bestanden (`java.nio.file`), JSON met Jackson 3, reguliere expressies |
| Gelaagde architecturen | lagen [DAO] / [bedrijfslaag] / [UI], Maven-multimoduleprojecten, unittests met **JUnit 6**, **dependency injection** met Spring |
| Functionele interfaces, lambdas en gebeurtenissen | `java.util.function`, lambdas, methodereferenties, closures, compositie, event listeners, `PropertyChangeSupport` |
| Uitvoeringsthreads | `Thread`, **virtual threads**, `synchronized`, `ReentrantLock`, `Condition`, atomaire bewerkingen, `Semaphore`, `CountDownLatch`, concurrente collecties, `ExecutorService`, fork/join, `ThreadLocal`, `ScopedValue` |
| Asynchroon programmeren | `CompletableFuture` en virtual threads, compositie, exceptions, annulering en time-outs, voortgang, asynchrone I/O, `Flow`, structured concurrency (overzicht) |
| Databasetoegang met JDBC | MySQL, MySQL Connector/J, `DataSource` en HikariCP, geparametriseerde queries en SQL-injectie, transacties, batches, `CachedRowSet` |
| **Hibernate** | entiteiten, `SessionFactory` / `Session`, CRUD, persistence context, HQL en Criteria API, relaties en lazy loading, migraties, optimistische concurrency, native SQL, `StatelessSession`, Spring ORM en `@Transactional` |
| Webprogrammering | TCP/IP, IPv6, `InetAddress`, TCP-clients en -servers (één virtual thread per client), HTTP, `HttpClient`, SMTP |
| Webservices | REST / JSON met **Spring Boot 4**, Java-consoleclients, JavaScript-webclient, Node.js-client |

## De rode draad: een inkomstenbelastingcalculator in 9 versies

In de hele cursus bouwen we, versie na versie, een applicatie voor het **berekenen van inkomstenbelasting**:

- **Versie 1**: één enkel programma; **versie 2**: klassen en interfaces; **versie 3**: gegevens gelezen uit een tekst- of JSON-bestand;
- **versies 4 en 5**: een gelaagde architectuur met Maven-modules, getest met JUnit en geïntegreerd via dependency injection met Spring;
- **versies 6 en 7**: gegevens opgeslagen in een MySQL-database, gelezen met JDBC en daarna met Hibernate;
- **versie 8**: een TCP-server voor de belastingberekening en zijn client;
- **versie 9**: een REST-webservice met Spring Boot, zijn consoleclient en zijn webclient.

## Technologieën

Java 25 · JDK 25 · Maven 3.9 · IntelliJ IDEA · VS Code · JUnit 6 · Spring Framework 7 · Jackson 3 · MySQL 8 · MySQL Connector/J 9 · HikariCP · Hibernate ORM 7.4 · Jakarta Persistence 3.2 · Spring Boot 4.1 · Laragon

## Vereisten

- Eerdere programmeerervaring in een willekeurige taal.
- Een [JDK 25](https://adoptium.net) (Eclipse Temurin of een andere distributie), [Maven](https://maven.apache.org) en een IDE ([IntelliJ IDEA](https://www.jetbrains.com/idea/) of [VS Code](https://code.visualstudio.com) met het Extension Pack for Java); [Laragon](https://laragon.org) voor MySQL (hoofdstukken over databases). Installatie-instructies staan in de cursus.

## Auteur

Deze cursus en de bijbehorende code zijn geschreven door **Claude**, de AI van [Anthropic](https://www.anthropic.com) (oktober 2026), in opdracht van Serge Tahé, op basis van zijn C# 14-cursus.

Nagelezen door: [Serge Tahé](https://stahe.github.io)
