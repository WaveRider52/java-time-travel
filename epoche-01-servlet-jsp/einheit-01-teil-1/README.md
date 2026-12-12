# Unit 1, Parts 1 and 2 – Java Servlet 2.3: A Historical Reconstruction

[Deutsch](README.de.md) | [English](README.md)

## Purpose

This exercise reconstructs the structure and build process of a historical Java web application using my own servlet, `build.xml`, and `web.xml`. My goal is to understand the structure of a Java web application and how to compile its Java classes using Apache Ant. I use a modern Docker environment without installing Java or Ant locally on my Mac. Part 2 extends the practical work to WAR packaging, deployment, and HTTP execution. The reference environment in `../umgebung/` remains separate and was not modified for this exercise.

## Tested

- Docker 29.0.1 on macOS; Apache Ant 1.10.15 in my build. JDK 17 is documented by the reference Dockerfile, not independently measured during compilation.
- Successful `ant compile` after correcting an XML syntax error and setting `includeantruntime="false"`; verified package name, output path, and class-file major version 52. Git exclusions for generated build files and downloaded JARs were checked.
- Repeated compilation and class-file inspection in a separate working copy assembled from committed files and four new exercise files; both Servlet API JARs were downloaded separately, and Docker used cached build steps.
- November 24, 2026: own WAR build, archive listing and integrity check, Tomcat deployment.
- November 26, 2026: successful container-internal HTTP GET request. Parts 1 and 2 are complete.

The commands below document the earlier procedure; they have not been rerun as a complete sequence from a fresh clone. Run only when the prerequisites and container state are appropriate.

## Requirements

Docker must be installed and running. Java and Apache Ant do not need to be installed locally because they run inside the build container.

Clone the `java-time-travel` repository. Run the following commands from the repository root unless stated otherwise.

The build image `java-zeitreise-ant` is created from the reference environment. The Servlet API 2.3 JAR is excluded from Git, so the necessary JAR files must be supplied separately (see Step 1).

## Step 1 – Download the Servlet API

My `build.xml` expects the Servlet API JAR at the relative path `lib/servlet-api-2.3.jar`.

From the repository root, run:

```bash
mkdir -p epoche-01-servlet-jsp/einheit-01-teil-1/lib

curl -fL \
  -o epoche-01-servlet-jsp/einheit-01-teil-1/lib/servlet-api-2.3.jar \
  https://repo1.maven.org/maven2/javax/servlet/servlet-api/2.3/servlet-api-2.3.jar
```

The JAR I used was 77,977 bytes. The file must be inside the exercise directory because that directory is mounted into the Docker container. Ant resolves the JAR's relative path from its project directory.

Before the next step, prepare the **separate reference-environment dependency** as described in the [reference README](../umgebung/README.md). Downloading the JAR for this exercise alone does not populate `umgebung/lib/`.

## Step 2 – Build the Docker image

I used the build stage of the reference Dockerfile to compile my own servlet.

From the repository root, run:

```bash
docker build --target build -t java-zeitreise-ant \
  epoche-01-servlet-jsp/umgebung/
```

This creates the reusable `java-zeitreise-ant` image with JDK 17 and Apache Ant. In my build, the installed Ant version was 1.10.15. The reference Dockerfile also builds its example application with `ant war` during this stage; that is **not** a WAR build of my own servlet.

The Tomcat runtime stage is not needed for compilation, but is required for deployment.

## Step 3 – Compile my servlet

From the repository root, run:

```bash
docker run --rm \
  --mount type=bind,source="$(pwd)/epoche-01-servlet-jsp/einheit-01-teil-1",target=/uebung \
  -w /uebung \
  java-zeitreise-ant \
  ant compile
```

The Docker options have different purposes:

- `--rm` removes the container automatically when the command finishes.
- `--mount` makes my local exercise directory available inside the container at `/uebung`.
- `-w /uebung` sets the working directory so Ant can find the `build.xml`.

Although the container is removed afterwards, the generated class files remain on the host because the build directory is part of the bind mount.

## Step 4 – Check the result

My Ant build finished with:

```text
BUILD SUCCESSFUL
```

The compiled servlet is located at:

```text
epoche-01-servlet-jsp/einheit-01-teil-1/build/classes/zeitreise/test/HelloServlet.class
```

To repeat the class-file inspection from the repository root, run this command with a read-only bind mount:

```bash
docker run --rm \
  --mount type=bind,source="$(pwd)/epoche-01-servlet-jsp/einheit-01-teil-1",target=/uebung,readonly \
  -w /uebung \
  java-zeitreise-ant \
  javap -verbose build/classes/zeitreise/test/HelloServlet.class \
  | grep -E "^public class|minor version|major version"
```

The filtered output from my earlier inspection showed:

```text
public class zeitreise.test.HelloServlet extends javax.servlet.http.HttpServlet
  minor version: 0
  major version: 52
```

The major version `52` corresponds to the Java 8 class-file format. I successfully repeated this inspection using a read-only bind mount in my separate test copy under `/tmp`. The complete setup worked with Docker's existing build cache; a cache-free build and a completely new Git clone have not yet been tested.

## Step 5 – Package and inspect my WAR

From the repository root, change to the exercise directory as shown below. Remain there for the deployment commands. The `war` target depends on `compile`; `compile` no longer depends on `clean`. This enables incremental compilation, but incremental WAR packaging has not been independently demonstrated. The WAR uses `web/WEB-INF/web.xml` and `build/classes`; the Servlet API JAR is a compile-time dependency.

```bash
cd epoche-01-servlet-jsp/einheit-01-teil-1
docker run --rm -v "$PWD:/app" -w /app java-zeitreise-ant:latest ant war
unzip -l build/hello-servlet.war
unzip -t build/hello-servlet.war
```

The build finished with `BUILD SUCCESSFUL`. The archive listing included `WEB-INF/web.xml` and `WEB-INF/classes/zeitreise/test/HelloServlet.class`. All eight entries passed `unzip -t`. This verifies archive contents and ZIP integrity, not descriptor validity.

## Step 6 – Deploy to Tomcat

The runtime image `zeitreise-test:latest` was already available in the tested environment. Prepare the runtime image using the [reference instructions](../umgebung/README.md); ensure that the image tag matches before using these recorded commands. The runtime image was checked with:

```bash
docker run --rm --entrypoint /usr/local/tomcat/bin/version.sh zeitreise-test:latest
```

Recorded runtime: Apache Tomcat 9.0.123, JVM 17.0.20.1+1 (Eclipse Adoptium), Linux aarch64. This is the measured runtime JVM, not an independent measurement of the build JDK.

With the WAR present and the container name available, the recorded deployment was:

```bash
docker run -d \
  --name hello-servlet-tomcat \
  -v "$PWD/build/hello-servlet.war:/usr/local/tomcat/webapps/hello-servlet.war:ro" \
  zeitreise-test:latest
docker logs hello-servlet-tomcat
```

The own WAR is mounted read-only; the separate reference `hallo.war` remains in the image. The mount protects this WAR through that mount, not all files in the container. Tomcat logged completed deployments for both applications and startup of `http-nio-8080`. The applications have separate contexts, not proven complete security isolation. No host port was published. Deployment logs alone do not establish HTTP success.

## Step 7 – Test the HTTP response

With the container running, I executed the following command on November 26, 2026:

```bash
docker exec hello-servlet-tomcat curl -i http://localhost:8080/hello-servlet/hello
```

Recorded response excerpt:

```http
HTTP/1.1 200
Content-Type: text/html;charset=ISO-8859-1
Content-Length: 19
Date: Thu, 26 Nov 2026 21:33:27 GMT

<b>Hello World</b>
```

This confirms the expected response to this specific GET request. The web application context `/hello-servlet` and exact mapping `/hello` identify the servlet according to SRV.11.1 and SRV.11.2. Selection of `zeitreise.test.HelloServlet` and invocation of `doGet()` are inferred from configuration, specification, and response, not directly traced.

## Historical scope and limitations

Servlet API 2.3 is the compile-time dependency; JDK 17 is the documented build environment and `release="8"` produces Java 8 class files, not Java 1.3 or 1.4 class files. Tomcat 9 is a modern runtime, not a historical Tomcat 4 installation.

Not independently verified: Servlet 2.3 DTD validity, descriptor element order, a completely fresh Git clone, a cache-free Docker build, incremental WAR packaging, a browser or published-host-port request, or an internal execution trace. The general question of Servlet API packaging remains open. DTD validation and detailed descriptor structure belong to Unit 2, which has not started. These limitations do not reopen the completed Unit 1.

## Learning documentation

[English](../lernfragen/en/unit-01.md) | [Deutsch](../lernfragen/einheit-01.md)

## Related article

The article [Directory structure and build with Ant](https://odabas.ch/en/blog/zeitreise-verzeichnisstruktur-ant-build/) ([Deutsch](https://odabas.ch/blog/zeitreise-verzeichnisstruktur-ant-build/)), published on December 8, 2026, presents the structure and build of this exercise in five diagrams. It covers the state of Parts 1 and 2. This guide remains the technical description of the commands.
