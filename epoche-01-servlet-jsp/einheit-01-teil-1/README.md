# Unit 1, Part 1 – My First Java Servlet

## Purpose

In this exercise, I created my first Java servlet class, an automated `build.xml` for Apache Ant, and a `web.xml` to configure the servlet's URL mapping.

My goal was to understand and control the compilation process using Docker and JDK 17, without installing Java or Ant locally on my Mac. By setting `release="8"`, I generated Java 8-compatible bytecode.

I also wanted to understand how to include the Servlet API 2.3 as a compile-time dependency and how Java packages, class files, and servlet URL mappings relate to each other.

This exercise is my first step towards exploring historical servlet technologies using a modern build environment.

The separate `../umgebung/` directory contains the reference environment. I did not modify it for this exercise.

## Tested

- **Environment:** Docker 29.0.1 on macOS; JDK 17 and Apache Ant 1.10.15 inside Docker.
- **Ant build:** I successfully ran `ant compile` inside Docker. After correcting an XML syntax error and setting `includeantruntime="false"`, the build finished with `BUILD SUCCESSFUL` without the previous warning.
- **Java 8 class-file format:** I verified my current `zeitreise.test.HelloServlet` class using `javap -verbose`. The filtered output showed `major version: 52`.
- **Java package:** I moved my servlet into the `zeitreise.test` package, recompiled it, and verified its fully qualified class name and output path.
- **Git exclusions:** I checked that Git ignores generated build files and downloaded JAR files.

I successfully tested the instructions in a separate working copy assembled from the committed repository files and my four new exercise files. Both Servlet API JARs were downloaded separately. The Docker image build succeeded using cached build steps, and I successfully compiled my servlet and verified its Java 8 class-file format. I have not tested a completely new Git clone or a Docker build without cache.

## Not proven

- I have not independently validated my `web.xml` against the Servlet 2.3 DTD.
- I have not yet packaged my own servlet as a WAR file.
- I have not yet deployed my own servlet to Tomcat.
- I have not yet tested my servlet's response to an HTTP request.

WAR packaging, Tomcat deployment, and HTTP testing are planned for a later part of the exercise. Independent DTD validation remains an open verification question.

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

I used the build stage of the reference Dockerfile because this exercise focuses on compiling my own servlet.

From the repository root, run:

```bash
docker build --target build -t java-zeitreise-ant \
  epoche-01-servlet-jsp/umgebung/
```

This creates the reusable `java-zeitreise-ant` image with JDK 17 and Apache Ant. In my build, the installed Ant version was 1.10.15. The reference Dockerfile also builds its example application with `ant war` during this stage; that is **not** a WAR build of my own servlet.

The Tomcat runtime stage is not needed for my current compilation exercise.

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

## Historical scope

My exercise uses Servlet API 2.3 as a compile-time dependency, but the compiler runs on JDK 17 with `release="8"`. This produces Java 8-compatible class files, not Java 1.3 or 1.4 class files.

The reference environment includes Tomcat 9 for later deployment experiments. I have not yet deployed my own servlet there.
