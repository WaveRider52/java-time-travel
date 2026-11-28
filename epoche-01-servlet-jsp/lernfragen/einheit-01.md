# Einheit 1 – Verzeichnisstruktur und Build mit Ant

[Deutsch](einheit-01.md) | [English](en/unit-01.md)

## Mein Lernziel

Ich möchte verstehen, wie eine Java-Webanwendung aufgebaut ist und wie ich ihre Java-Klassen mit Apache Ant kompilieren kann.

## Teil 1 – Verzeichnisstruktur und Kompilierung

**Bisher gelesene Quellen:**
- Java Servlet Specification 2.3, SRV.9.5 und SRV.9.5.1, Seiten 60–61 (meine PDF-Ausgabe)
- *Java Development with Ant*, Abschnitt 12.1

### Verständnisfragen

**1. Welche Bedeutung hat das Verzeichnis `WEB-INF`, und weshalb ist es besonders?**

In `WEB-INF` liegen die internen Teile meiner Webanwendung. Dieses Verzeichnis befindet sich direkt unter dem Wurzelverzeichnis. Der Servlet-Container darf Dateien unter `WEB-INF` nicht direkt als Antwort auf HTTP-Anfragen an Clients ausliefern.

Meine Servlets können aber innerhalb der Anwendung auf solche Dateien zugreifen, zum Beispiel mit `getResource()` oder `getResourceAsStream()` über den `ServletContext`. Auch eine interne Weiterleitung mit einem `RequestDispatcher` kann Ressourcen unter `WEB-INF` verwenden.

Dort liegt die Konfigurationsdatei `web.xml`. Ausserdem gibt es die Unterverzeichnisse `classes` für kompilierte Java-Klassen und `lib` für JAR-Dateien.

*Quelle für den Verzeichnisschutz, den Zugriff über `ServletContext` und die Grundstruktur: SRV.9.5. Die Erklärung zu `RequestDispatcher` ist eine zusätzliche technische Ergänzung.*

**2. Was gehört in `WEB-INF/classes` und was in `WEB-INF/lib`? Worin unterscheiden sich die beiden Verzeichnisse?**

In `WEB-INF/classes` liegen die kompilierten Klassen meiner Anwendung, also beispielsweise Servlets oder Hilfsklassen. Dort können auch andere Ressourcen liegen, die zu diesen Klassen gehören, etwa `.properties`-Dateien.

In `WEB-INF/lib` liegen dagegen JAR-Dateien mit Bibliotheken. Beide Verzeichnisse gehören zum Klassenpfad meiner Webanwendung. So kann der Servlet-Container meine Klassen und die benötigten Bibliotheken laden.

*Quelle für `WEB-INF/classes`, `WEB-INF/lib` und das Laden der Klassen durch den Anwendungsklassenlader: SRV.9.5. Der Hinweis auf zusätzliche Ressourcen wie `.properties`-Dateien ist eine ergänzende technische Erklärung.*

**3. Warum muss die Paketstruktur einer Java-Klasse in der Verzeichnisstruktur wiederzufinden sein?**

Wenn ich eine Java-Klasse in einem Paket ablege, muss ich die Paketstruktur auch im Pfad der kompilierten Klasse wiederfinden. So kann der Container die Klasse unter ihrem vollständigen Namen finden.

Bei `package ch.beispiel.web;` erwarte ich deshalb die kompilierte Datei hier:

`WEB-INF/classes/ch/beispiel/web/HalloServlet.class`

Jeder Punkt im Paketnamen entspricht dabei einer weiteren Verzeichnisebene unter `WEB-INF/classes`.

*Quelle für die Paketverzeichnisstruktur: SRV.9.5.1 (Beispiel).*

**4. Welche Dateien einer Webanwendung können ausserhalb von `WEB-INF` liegen?**

Ausserhalb von `WEB-INF` liegen die Dateien, die grundsätzlich direkt über den Browser erreichbar sein können. Dazu gehören beispielsweise HTML-Seiten, JSP-Dateien, CSS-Dateien, JavaScript-Dateien und Bilder. Sie können direkt im Wurzelverzeichnis oder in weiteren Unterverzeichnissen liegen.

Bei einer JSP-Datei wird normalerweise nicht ihr Quelltext an den Browser geschickt. Der Servlet-Container verarbeitet die JSP und liefert das erzeugte Ergebnis zurück.

Ich unterscheide deshalb zwischen Ressourcen ausserhalb von `WEB-INF`, die grundsätzlich direkt angefragt werden können, und den geschützten internen Ressourcen unter `WEB-INF`. Auch ausserhalb von `WEB-INF` können zusätzliche Sicherheitsregeln den Zugriff einschränken.

*Quelle für das Wurzelverzeichnis und den Schutz von `WEB-INF`: SRV.9.5. Die Verarbeitung von JSP-Dateien und mögliche Zugriffsbeschränkungen sind zusätzliche technische Erläuterungen.*

**5. Was zeigt mir das Beispiel in SRV.9.5.1 über den Aufbau einer Webanwendung?**

Das Beispiel hilft mir, die Verzeichnisse einer Webanwendung einzuordnen. Zuerst gibt es ein Wurzelverzeichnis. Darin können HTML- oder JSP-Seiten liegen und weitere Ordner, beispielsweise für Bilder.

Daneben gibt es `WEB-INF` für die internen Teile. Dort liegt `web.xml`. Im Unterverzeichnis `lib` befinden sich JAR-Dateien, und unter `classes` liegen die kompilierten Servlet- und Hilfsklassen in ihrer Paketstruktur.

Ich sehe daran, wie öffentliche Ressourcen und interne Bestandteile in einer gemeinsamen Webanwendung getrennt organisiert sind.

*Quelle zum Verzeichnisbeispiel: SRV.9.5.1.*

**Vereinfachte Verzeichnisstruktur, angelehnt an SRV.9.5.1:**

```text
MeineWebanwendung/
├── index.html
├── beispiel.jsp
├── images/
│   └── logo.gif
└── WEB-INF/
    ├── web.xml
    ├── classes/
    │   └── ... kompilierte Java-Klassen und Ressourcen
    └── lib/
        └── ... JAR-Dateien
```

### Meine praktische Umsetzung

**Was habe ich erstellt?**

Im Rahmen meiner historischen Rekonstruktion der Java-Webentwicklung habe ich eine eigene Servlet-Klasse, eine `build.xml` für Apache Ant und einen Deployment-Deskriptor (`web.xml`) erstellt.

Meine Servlet-Klasse befindet sich im Java-Paket `zeitreise.test` und besitzt den vollständig qualifizierten Klassennamen `zeitreise.test.HelloServlet`.

Die praktische Übung befindet sich im Verzeichnis `einheit-01-teil-1/`. Die Referenzumgebung unter `umgebung/` dient als technische Grundlage für meine eigene Arbeit.

**Wie habe ich die Java-Klassen mit Ant kompiliert?**

Ich habe meine Servlet-Klasse mit Apache Ant innerhalb eines Docker-Containers kompiliert. In meinem Build wurde Apache Ant 1.10.15 verwendet. Die Build-Umgebung basiert gemäss dem Referenz-Dockerfile auf JDK 17. Eine gesonderte Versionsausgabe des JDK während dieser Kompilierung habe ich nicht als Nachweis festgehalten.

Die Servlet API 2.3 habe ich als Abhängigkeit für die Kompilierung eingebunden.

Durch die Einstellung `release="8"` in meiner `build.xml` werden Java-8-kompatible Klassendateien erzeugt.

Der Aufruf von `ant compile` wurde erfolgreich abgeschlossen. Die erzeugte Servlet-Klasse habe ich anschliessend mit `javap -verbose` überprüft.

Die gefilterte Ausgabe zeigte:

```text
public class zeitreise.test.HelloServlet extends javax.servlet.http.HttpServlet
  minor version: 0
  major version: 52
```

Die Major Version `52` entspricht dem Java-8-Class-File-Format.

**Welche technischen Beobachtungen habe ich festgehalten?**

Während der praktischen Umsetzung habe ich einen XML-Syntaxfehler in meiner `build.xml` korrigiert. Ausserdem habe ich durch die Einstellung `includeantruntime="false"` die zuvor aufgetretene Ant-Warnung beseitigt.

Wie in meiner technischen README dokumentiert, habe ich die Anleitung auch in einer separaten Arbeitskopie getestet und die Kompilierung sowie die Überprüfung der Klassendatei wiederholt.

Der Docker-Image-Build verwendete dabei vorhandene Cache-Ergebnisse. Einen vollständig neuen Git-Klon oder einen Docker-Build ohne Cache habe ich nicht getestet.

**Welche Fragen sind geblieben?**

Am Ende von Teil 1 waren die Paketierung meiner Webanwendung als WAR-Datei, das Deployment in Tomcat und die tatsächliche Verarbeitung einer HTTP-Anfrage noch offen.

Diese Arbeitsschritte habe ich anschliessend in Teil 2 durchgeführt.

Die unabhängige Validierung meiner `web.xml` gegen die Servlet-2.3-DTD bleibt Gegenstand von Einheit 2.

Die ausführliche technische Dokumentation befindet sich in der [README der praktischen Übung](../einheit-01-teil-1/README.md).

## Teil 2 – WAR erstellen und in Tomcat bereitstellen

**Fachlicher Abschluss:** 26.11.2026

### Gelesene Quellen

**Java Servlet Specification 2.3 – Final Version**

- SRV.9.5 – Directory Structure (erneute Bezugnahme auf Teil 1)
- SRV.9.5.1 – Example of Application Directory Structure (erneute Bezugnahme auf Teil 1)
- SRV.9.6 – Web Application Archive File
- SRV.11.1 – Use of URL Paths
- SRV.11.2 – Specification of Mappings

**Java Development with Ant**

- §6.6 – Creating web applications with WAR files
- §7.5 – Local deployment to Tomcat 4.x, einschliesslich §7.5.1 und §7.5.2

**Web Development with JavaServer Pages, 2. Auflage**

- §14.1 – This means WAR
- §14.2 – The art of WAR (Einleitung)
- §14.2.1 – WAR materiel

### Persönliche Lernnotiz

#### A – WAR-Archiv und Webanwendungsstruktur

Durch die theoretische Auseinandersetzung und die praktische Erstellung meines eigenen WAR-Archivs habe ich gelernt, dass eine Java-Webanwendung keine beliebige Sammlung von Dateien ist, sondern einer spezifizierten Verzeichnisstruktur folgen muss, damit ein Servlet-Container sie korrekt interpretieren kann.

Das WAR-Format dient dabei als standardisierte Verpackungseinheit für das Deployment, die die benötigten kompilierten Anwendungsklassen, Konfigurationsdateien wie die `web.xml` und gegebenenfalls statische Ressourcen portabel zusammenfasst.

Bei einer HTTP-Anfrage identifiziert der Container zunächst anhand des Context Path die zuständige Webanwendung und ordnet die Anfrage anschliessend anhand der URL-Mapping-Regeln dem entsprechenden Servlet zu.

Eine besonders wichtige Erkenntnis für mich ist, dass die Archiverstellung, das Deployment und die tatsächliche HTTP-Ausführung voneinander getrennte technische Schritte sind, deren Erfolg jeweils gesondert überprüft werden muss.

#### B – Eigenes Ant-WAR-Target und Build-Automatisierung

Durch die eigenständige Entwicklung des Ant-Targets `war` habe ich gelernt, wie wichtig ein präzise modellierter Graph von Target-Abhängigkeiten für eine effiziente Build-Automatisierung ist.

Die bewusste Entkopplung des `compile`-Targets vom `clean`-Target war eine wesentliche Entscheidung, um inkrementelle Builds zu ermöglichen. Statt bei jedem Durchlauf bereits erzeugte Artefakte zu löschen und sämtliche Klassen neu zu kompilieren, können vorhandene Klassendateien weiterverwendet und unnötige Kompilierungen vermieden werden.

Eine weitere wichtige Erkenntnis für mich ist, dass ein erfolgreicher Ant-Build nicht automatisch die korrekte Paketierung oder das fehlerfreie Zusammenspiel aller Anwendungskomponenten garantiert.

Deshalb habe ich das erzeugte WAR-Archiv anschliessend gezielt überprüft. Mit `unzip -l` konnte ich das Vorhandensein meiner kompilierten Servlet-Klasse und des Deployment-Deskriptors innerhalb der vorgesehenen Verzeichnisstruktur nachweisen. Mit `unzip -t` habe ich zusätzlich die Integrität des Archivs überprüft.

Dadurch habe ich gelernt, Build-Automatisierung und die Überprüfung ihrer Ergebnisse als zusammengehörende, aber getrennte Arbeitsschritte zu betrachten.

#### C – Deployment in Tomcat und Trennung der Umgebungen

Durch das Deployment meines eigenen WAR-Archivs in Tomcat habe ich gelernt, wie wichtig die klare Trennung zwischen Build-Umgebung und Laufzeitumgebung sowie das Verständnis ihrer Schnittstelle sind.

Das WAR-Archiv dient dabei als standardisiertes Bindeglied. Es fasst das Ergebnis meines Builds in einer definierten Verpackungseinheit zusammen, die anschliessend dem Servlet-Container für das Deployment zur Verfügung gestellt wird.

Durch den Einsatz eines schreibgeschützten Bind-Mounts habe ich diese Grenze zusätzlich technisch abgesichert. Der Container kann die auf dem Host bereitgestellte WAR-Datei über diesen Mount lesen, aber nicht verändern.

Diese Trennung zeigte sich auch beim Vergleich meiner eigenen Webanwendung mit der Referenzanwendung. Beide Anwendungen werden innerhalb derselben Tomcat-Laufzeitumgebung in unterschiedlichen Servlet-Kontexten verwaltet und sind über ihre jeweiligen Context Paths adressierbar.

Schliesslich habe ich erkannt, dass die Tomcat-Deployment-Logs ein wichtiges Diagnosewerkzeug darstellen, um den Deployment-Vorgang nachvollziehen zu können. Ein erfolgreich abgeschlossenes Deployment beweist jedoch noch nicht, dass mein Servlet eine HTTP-Anfrage korrekt verarbeitet und dem Client den erwarteten Inhalt zurückliefert.

Deployment und HTTP-Ausführung müssen deshalb als getrennte technische Vorgänge betrachtet und überprüft werden.

#### D – URL-Mapping und erfolgreiche HTTP-Ausführung

Durch die Lektüre der Servlet Specification 2.3 und den anschliessenden HTTP-Test habe ich gelernt, wie die einzelnen Bausteine einer Java-Webanwendung zur Laufzeit ineinandergreifen.

Das Zusammenspiel beginnt beim HTTP-Client. Indem ich `curl` direkt innerhalb des laufenden Docker-Containers ausgeführt habe, konnte ich eine tatsächliche HTTP-Anfrage an Tomcat senden, ohne einen Browser oder eine Host-Portveröffentlichung zu benötigen.

Gemäss den Mapping-Regeln aus SRV.11.1 und SRV.11.2 wählt der Servlet-Container zunächst anhand des Context Path (`/hello-servlet`) die zuständige Webanwendung aus. Anschliessend erfolgt anhand der im Deployment-Deskriptor (`web.xml`) definierten Zuordnung über das exakte URL-Mapping (`/hello`) die Auswahl meines Servlets `zeitreise.test.HelloServlet`.

Der entscheidende Aha-Effekt lag für mich im Unterschied zwischen Theorie und Praxis: Während die Spezifikation das Regelwerk für die Zuordnung einer HTTP-Anfrage definiert, ermöglicht mir der praktische HTTP-Test, das erwartete Verhalten meiner eigenen Anwendung zu überprüfen.

Der tatsächlich empfangene HTTP-Status 200, die Response-Header und der erwartete HTML-Antwortinhalt zeigen, dass meine Webanwendung die konkrete HTTP-GET-Anfrage erfolgreich beantwortet hat.

Damit habe ich den vollständigen technischen Weg vom selbst geschriebenen Java-Quellcode über die Kompilierung, Paketierung und das Deployment bis zur tatsächlich empfangenen HTTP-Antwort praktisch nachvollzogen.

Eine besonders wichtige Erkenntnis für mich ist, dass theoretisches Verständnis und praktische Nachweise einander ergänzen, aber nicht ersetzen.

### Praktische Nachweise

Am 24.11.2026 habe ich meine eigene Webanwendung mit dem Ant-Target `war` paketiert. Der Build wurde mit `BUILD SUCCESSFUL` abgeschlossen.

Das erzeugte WAR-Archiv befindet sich relativ zum Übungsverzeichnis unter:

```text
build/hello-servlet.war
```

Die Inhaltsprüfung mit `unzip -l` zeigte unter anderem:

```text
WEB-INF/web.xml
WEB-INF/classes/zeitreise/test/HelloServlet.class
```

Die anschliessende Integritätsprüfung mit `unzip -t` meldete keine Fehler.

Das eigene WAR wurde in Tomcat 9 bereitgestellt. Die Tomcat-Deployment-Logs dokumentierten den abgeschlossenen Deployment-Vorgang.

Am 26.11.2026 habe ich innerhalb des laufenden Docker-Containers `hello-servlet-tomcat` eine HTTP-GET-Anfrage an folgende URL gesendet:

```text
http://localhost:8080/hello-servlet/hello
```

Auszug aus der tatsächlich empfangenen HTTP-Antwort vom 26.11.2026:

```http
HTTP/1.1 200
Content-Type: text/html;charset=ISO-8859-1
Content-Length: 19
Date: Thu, 26 Nov 2026 21:33:27 GMT

<b>Hello World</b>
```

Damit ist das erwartete Verhalten für diese konkrete HTTP-Anfrage praktisch nachgewiesen.

Die internen Schritte der Servlet-Zuordnung leite ich aus der Konfiguration meiner Webanwendung, den Mapping-Regeln der Servlet Specification 2.3 und der beobachteten HTTP-Antwort ab.

### Historische Einordnung

Meine praktische Arbeit ist eine heutige Rekonstruktion historischer Java-Webtechnologien.

Ich orientiere mich an der Servlet Specification 2.3 und zeitgenössischen Fachbüchern. Die praktische Umsetzung verwendet jedoch eine moderne Build- und Laufzeitumgebung mit Apache Ant 1.10.15, JDK 17, Docker und Tomcat 9.

Die erzeugten Klassendateien entsprechen dem Java-8-Class-File-Format. Es handelt sich nicht um eine unveränderte historische Entwicklungs- oder Laufzeitumgebung aus den Jahren 2001 bis 2005.

### Offene fachliche Frage

Die Frage, unter welchen Voraussetzungen die Servlet-API-Bibliothek Bestandteil eines WAR-Archivs sein soll, habe ich im Rahmen der bisherigen Quellenlektüre noch nicht abschliessend behandelt.

Eine weiterführende Betrachtung von SRV.9.7.2 wurde bisher nicht als persönliche Lektüre durchgeführt beziehungsweise bestätigt.

Diese offene Verständnisfrage ist keine zusätzliche Abschlussvoraussetzung für Einheit 1, Teil 2.

## Mein Lernstand

### Teil 1 – Verzeichnisstruktur und Kompilierung

- [x] Ant-Buch, Abschnitt 12.1 gelesen und fünf Stichpunkte festgehalten
- [x] SRV.9.5 und SRV.9.5.1 gelesen
- [x] Verständnisfragen beantwortet
- [x] Projektverzeichnis für Einheit 1 erstellt
- [x] Eigenes Servlet und `web.xml` erstellt
- [x] Ant-Targets `clean` und `compile` umgesetzt
- [x] Kompilierung und Verzeichnisstruktur geprüft

### Teil 2 – WAR erstellen und in Tomcat bereitstellen

- [x] WAR-Format und Webanwendungsstruktur erarbeitet
- [x] Ant-Target `war` eigenständig entwickelt
- [x] `compile` von `clean` entkoppelt
- [x] Eigene WAR-Datei erfolgreich erzeugt
- [x] Inhalt und Integrität der WAR-Datei geprüft
- [x] Eigene Webanwendung in Tomcat bereitgestellt
- [x] Tomcat-Deployment-Logs geprüft
- [x] SRV.11.1 und SRV.11.2 gelesen
- [x] Verständnisfragen zum URL-Mapping beantwortet
- [x] HTTP-GET-Anfrage an das eigene Servlet ausgeführt
- [x] HTTP-Status, Response-Header und Antwortinhalt überprüft
- [x] Persönliche Lernnotiz erarbeitet

### Offene technische Nachweise und spätere Lerninhalte

- [ ] Unabhängige Validierung der `web.xml` gegen die Servlet-2.3-DTD (Einheit 2)
- [ ] Überprüfung der Struktur und Elementreihenfolge des Deployment-Deskriptors im Rahmen von Einheit 2
- [ ] Reproduktion anhand eines vollständig neuen Git-Klons
- [ ] Reproduktion mit einem Docker-Build ohne Cache

Diese noch offenen Nachweise stellen keine zusätzlichen Abschlussvoraussetzungen für Einheit 1, Teil 2 dar.

Der vereinbarte fachliche Umfang von Einheit 1, Teil 2 wurde am 26.11.2026 abgeschlossen.
