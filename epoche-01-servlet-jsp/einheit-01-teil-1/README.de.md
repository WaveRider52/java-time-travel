# Einheit 1, Teil 1 und 2 – Java Servlet 2.3: Eine historische Rekonstruktion

[Deutsch](README.de.md) | [English](README.md)

## Zweck

Diese Übung rekonstruiert Aufbau und Build einer historischen Java-Webanwendung mit meinem eigenen Servlet, `build.xml` und `web.xml`. Ich möchte verstehen, wie eine Java-Webanwendung aufgebaut ist und wie ich ihre Java-Klassen mit Apache Ant kompilieren kann. Dazu verwende ich eine moderne Docker-Umgebung, ohne Java oder Ant lokal auf meinem Mac zu installieren. Teil 2 erweitert die praktische Umsetzung um WAR-Paketierung, Deployment und HTTP-Ausführung. Die separate Referenzumgebung in `../umgebung/` blieb für diese Übung unverändert.

## Geprüft

- Docker 29.0.1 unter macOS; Apache Ant 1.10.15 in meinem Build. JDK 17 ist aus dem Referenz-Dockerfile abgeleitet, nicht separat während der Kompilierung gemessen.
- Erfolgreiches `ant compile` nach Korrektur eines XML-Syntaxfehlers und Setzen von `includeantruntime="false"`; Paketname, Ausgabepfad und Major Version 52 geprüft. Git-Ausschlüsse für erzeugte Build-Dateien und heruntergeladene JARs geprüft.
- Kompilierung und Class-File-Prüfung in separater Arbeitskopie aus bereits eingecheckten Dateien und vier neuen Übungsdateien wiederholt; beide Servlet-API-JARs separat heruntergeladen, Docker verwendete bestehende Cache-Schritte.
- 24.11.2026: eigener WAR-Build, Archivliste und Integritätsprüfung, Tomcat-Deployment.
- 26.11.2026: erfolgreicher containerinterner HTTP-GET-Aufruf. Teil 1 und 2 sind abgeschlossen.

Die folgenden Befehle dokumentieren das bisherige Vorgehen. Die gesamte Sequenz wurde nicht erneut aus einem frischen Klon ausgeführt. Nur bei passenden Voraussetzungen und passendem Containerzustand ausführen.

## Voraussetzungen

Docker muss installiert sein und laufen. Java und Ant laufen im Build-Container. Die Befehle beginnen im Wurzelverzeichnis des Repositories, sofern nicht anders angegeben. Das Build-Image `java-zeitreise-ant` entsteht aus der Referenzumgebung; die nicht in Git enthaltenen Servlet-API-JARs müssen separat bereitgestellt werden.

## Schritt 1 – Servlet API herunterladen

Meine `build.xml` erwartet `lib/servlet-api-2.3.jar` relativ zum Übungsverzeichnis.

```bash
mkdir -p epoche-01-servlet-jsp/einheit-01-teil-1/lib

curl -fL \
  -o epoche-01-servlet-jsp/einheit-01-teil-1/lib/servlet-api-2.3.jar \
  https://repo1.maven.org/maven2/javax/servlet/servlet-api/2.3/servlet-api-2.3.jar
```

Die verwendete JAR-Datei hatte 77'977 Bytes. Ant löst den relativen Pfad im Projektverzeichnis auf. Vor dem nächsten Schritt auch die separate Abhängigkeit der Referenzumgebung gemäss deren [README](../umgebung/README.md) bereitstellen; der Download für die Übung füllt `umgebung/lib/` nicht.

## Schritt 2 – Docker-Image bauen

```bash
docker build --target build -t java-zeitreise-ant \
  epoche-01-servlet-jsp/umgebung/
```

Das Build-Image enthält gemäss Referenz-Dockerfile JDK 17 und Ant. In meinem Build wurde Ant 1.10.15 verwendet. Das Referenz-Dockerfile baut mit `ant war` seine eigene Beispielanwendung, nicht mein Servlet. Für die Kompilierung wird die Tomcat-Laufzeitstufe nicht benötigt, für das Deployment hingegen schon.

## Schritt 3 – Eigenes Servlet kompilieren

```bash
docker run --rm \
  --mount type=bind,source="$(pwd)/epoche-01-servlet-jsp/einheit-01-teil-1",target=/uebung \
  -w /uebung \
  java-zeitreise-ant \
  ant compile
```

`--rm` entfernt den Container nach dem Befehl, `--mount` bindet das Übungsverzeichnis nach `/uebung` ein und `-w` setzt das Arbeitsverzeichnis. Die erzeugten Klassen bleiben über den Bind-Mount auf dem Host erhalten.

## Schritt 4 – Ergebnis prüfen

```text
BUILD SUCCESSFUL
```

Die kompilierte Klasse liegt hier:

```text
epoche-01-servlet-jsp/einheit-01-teil-1/build/classes/zeitreise/test/HelloServlet.class
```

Prüfung mit schreibgeschütztem Bind-Mount:

```bash
docker run --rm \
  --mount type=bind,source="$(pwd)/epoche-01-servlet-jsp/einheit-01-teil-1",target=/uebung,readonly \
  -w /uebung \
  java-zeitreise-ant \
  javap -verbose build/classes/zeitreise/test/HelloServlet.class \
  | grep -E "^public class|minor version|major version"
```

Auszug aus der früheren Ausgabe:

```text
public class zeitreise.test.HelloServlet extends javax.servlet.http.HttpServlet
  minor version: 0
  major version: 52
```

Major Version 52 entspricht dem Java-8-Class-File-Format. Diese Prüfung wurde in der separaten Arbeitskopie wiederholt. Ein vollständig neuer Git-Klon und ein cachefreier Docker-Build wurden nicht getestet.

## Schritt 5 – Eigenes WAR paketieren und prüfen

Vom Repository-Wurzelverzeichnis ins Übungsverzeichnis wechseln und dort auch für die Deployment-Befehle bleiben. `war` hängt von `compile` ab, `compile` nicht mehr von `clean`. Das ermöglicht inkrementelle Kompilierung; inkrementelle WAR-Paketierung wurde nicht separat nachgewiesen. Das WAR verwendet `web/WEB-INF/web.xml` und `build/classes`. Die Servlet API ist eine Compile-Abhängigkeit.

```bash
cd epoche-01-servlet-jsp/einheit-01-teil-1
docker run --rm -v "$PWD:/app" -w /app java-zeitreise-ant:latest ant war
unzip -l build/hello-servlet.war
unzip -t build/hello-servlet.war
```

Der Build endete mit `BUILD SUCCESSFUL`. Die Archivliste enthielt `WEB-INF/web.xml` und `WEB-INF/classes/zeitreise/test/HelloServlet.class`. Alle acht Einträge bestanden `unzip -t`. Das belegt Archivinhalt und ZIP-Integrität, nicht die Gültigkeit des Deskriptors.

## Schritt 6 – In Tomcat bereitstellen

Das Laufzeit-Image `zeitreise-test:latest` war in der getesteten Umgebung bereits vorhanden. Das Laufzeit-Image gemäss [Referenzanleitung](../umgebung/README.md) vorbereiten und vor Verwendung der dokumentierten Befehle auf den passenden Image-Tag achten. Die Laufzeitversion wurde so geprüft:

```bash
docker run --rm --entrypoint /usr/local/tomcat/bin/version.sh zeitreise-test:latest
```

Gemessene Laufzeit: Apache Tomcat 9.0.123, JVM 17.0.20.1+1 (Eclipse Adoptium), Linux aarch64. Dies ist die gemessene Laufzeit-JVM, keine unabhängige Messung des Build-JDK.

Bei vorhandenem WAR und freiem Containernamen lautete das dokumentierte Deployment:

```bash
docker run -d \
  --name hello-servlet-tomcat \
  -v "$PWD/build/hello-servlet.war:/usr/local/tomcat/webapps/hello-servlet.war:ro" \
  zeitreise-test:latest
docker logs hello-servlet-tomcat
```

Das eigene WAR wird schreibgeschützt eingebunden; die separate Referenzanwendung `hallo.war` bleibt im Image. Der Mount schützt dieses WAR über diesen Mount, nicht sämtliche Containerdateien. Tomcat protokollierte beide abgeschlossenen Deployments und den Start von `http-nio-8080`. Separate Kontexte belegen keine vollständige Sicherheitsisolation. Kein Host-Port wurde veröffentlicht. Deployment-Logs allein belegen keinen HTTP-Erfolg.

## Schritt 7 – HTTP-Antwort prüfen

Am 26.11.2026 führte ich im laufenden Container folgenden Befehl aus:

```bash
docker exec hello-servlet-tomcat curl -i http://localhost:8080/hello-servlet/hello
```

Dokumentierter Antwortauszug:

```http
HTTP/1.1 200
Content-Type: text/html;charset=ISO-8859-1
Content-Length: 19
Date: Thu, 26 Nov 2026 21:33:27 GMT

<b>Hello World</b>
```

Dies belegt die erwartete Antwort auf genau diese GET-Anfrage. Der Kontext `/hello-servlet` und das exakte Mapping `/hello` bestimmen gemäss SRV.11.1 und SRV.11.2 die Servlet-Zuordnung. Die Auswahl von `zeitreise.test.HelloServlet` und der Aufruf von `doGet()` sind aus Konfiguration, Spezifikation und Antwort abgeleitet, nicht direkt mittels Trace beobachtet.

## Historische Einordnung und Nachweisgrenzen

Servlet API 2.3 ist die Compile-Abhängigkeit; JDK 17 ist die dokumentierte Build-Umgebung und `release="8"` erzeugt Java-8-Klassendateien, keine Java-1.3- oder Java-1.4-Klassendateien. Tomcat 9 ist eine moderne Laufzeit, keine historische Tomcat-4-Installation.

Nicht unabhängig nachgewiesen: Servlet-2.3-DTD-Gültigkeit, Elementreihenfolge im Deskriptor, vollständig neuer Git-Klon, cachefreier Docker-Build, inkrementelle WAR-Paketierung, Browser- oder veröffentlichter Host-Port-Aufruf sowie interner Ausführungstrace. Die allgemeine Frage zur Servlet-API-Paketierung bleibt offen. DTD-Validierung und vertiefte Deskriptorstruktur gehören zu Einheit 2, die noch nicht begonnen wurde. Diese Grenzen öffnen die abgeschlossene Einheit 1 nicht erneut.

## Lerndokumentation

[Deutsch](../lernfragen/einheit-01.md) | [English](../lernfragen/en/unit-01.md)

## Zugehöriger Beitrag

Der Beitrag [Verzeichnisstruktur und Build mit Ant](https://odabas.ch/blog/zeitreise-verzeichnisstruktur-ant-build/) ([English](https://odabas.ch/en/blog/zeitreise-verzeichnisstruktur-ant-build/)) vom 08.12.2026 stellt Aufbau und Build dieser Übung in fünf Diagrammen dar. Er behandelt den Stand von Teil 1 und Teil 2. Diese Anleitung bleibt die technische Beschreibung der Befehle.
