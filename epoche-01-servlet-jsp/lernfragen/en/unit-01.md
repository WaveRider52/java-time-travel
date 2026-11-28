# Unit 1 – Directory Structure and Building with Ant

[Deutsch](../einheit-01.md) | [English](unit-01.md)

## My Learning Goal

I want to understand how a Java web application is structured and how to compile its Java classes using Apache Ant.

## Part 1 – Directory Structure and Compilation

**Sources I have read so far:**
- Java Servlet Specification 2.3, SRV.9.5 and SRV.9.5.1, pages 60–61 (in my PDF edition)
- *Java Development with Ant*, Section 12.1

### Comprehension Questions

**1. What is the purpose of the `WEB-INF` directory, and why is it special?**

`WEB-INF` contains the internal parts of my web application. This directory sits directly below the application's root directory. The servlet container must not serve files located under `WEB-INF` directly to clients in response to HTTP requests.

My servlets can access these files from within the application, for example through `getResource()` or `getResourceAsStream()` on the `ServletContext`. An internal dispatch through a `RequestDispatcher` can also use resources under `WEB-INF`.

This directory contains the `web.xml` configuration file. It also has the `classes` subdirectory for compiled Java classes and `lib` for JAR files.

*Source for directory protection, access through `ServletContext`, and the basic structure: SRV.9.5. The explanation concerning `RequestDispatcher` is an additional technical note.*

**2. What belongs in `WEB-INF/classes` and what in `WEB-INF/lib`? How do these directories differ?**

`WEB-INF/classes` contains my application's compiled classes, such as servlets and helper classes. It can also contain other resources associated with these classes, such as `.properties` files.

`WEB-INF/lib`, by contrast, contains JAR files with libraries. Both directories contribute to my web application's classpath. This allows the servlet container to load my classes and the libraries they need.

*Source for `WEB-INF/classes`, `WEB-INF/lib`, and class loading by the web application's class loader: SRV.9.5. The note about additional resources such as `.properties` files is a supplementary technical explanation.*

**3. Why must the package structure of a Java class be reflected in the directory structure?**

When I place a Java class in a package, its compiled class file must also reflect that package structure in its path. This allows the container to find the class by its fully qualified name.

For `package ch.beispiel.web;`, I therefore expect the compiled file at:

`WEB-INF/classes/ch/beispiel/web/HalloServlet.class`

Each dot in the package name corresponds to another directory level under `WEB-INF/classes`.

*Source for the package directory structure: SRV.9.5.1 (example).*

**4. What files in a web application can be located outside `WEB-INF`?**

Outside `WEB-INF` are files that can, in principle, be accessed directly through a browser. Examples include HTML pages, JSP files, CSS files, JavaScript files, and images. These can be placed in the root directory or in additional subdirectories.

For a JSP file, the source code is not normally sent to the browser. The servlet container processes the JSP and returns the generated output.

I therefore distinguish between resources outside `WEB-INF`, which can in principle be requested directly, and protected internal resources under `WEB-INF`. Additional security rules can also restrict access to resources outside `WEB-INF`.

*Source for the root directory and protection of `WEB-INF`: SRV.9.5. JSP processing and possible access restrictions are additional technical explanations.*

**5. What does the example in SRV.9.5.1 show me about the structure of a web application?**

The example helps me understand where the various directories of a web application belong. There is a root directory, which can contain HTML or JSP pages, as well as other directories such as one for images.

There is also `WEB-INF` for internal components. It contains `web.xml`. The `lib` subdirectory holds JAR files, while `classes` contains compiled servlet and helper classes arranged according to their package structure.

This shows me how publicly accessible resources and internal components are organized separately within the same web application.

*Source for the directory example: SRV.9.5.1.*

**Simplified directory structure, based on SRV.9.5.1:**

The example uses the German directory name `MeineWebanwendung` ("MyWebApplication").

```text
MeineWebanwendung/
├── index.html
├── beispiel.jsp
├── images/
│   └── logo.gif
└── WEB-INF/
    ├── web.xml
    ├── classes/
    │   └── ... compiled Java classes and resources
    └── lib/
        └── ... JAR files
```

### My Practical Work

**What have I created?**

As part of my historical reconstruction of Java web development, I created my own servlet class, a `build.xml` file for Apache Ant, and a deployment descriptor (`web.xml`).

My servlet class belongs to the Java package `zeitreise.test` and has the fully qualified class name `zeitreise.test.HelloServlet`.

The practical exercise is located in the `einheit-01-teil-1/` directory. The reference environment under `umgebung/` serves as the technical foundation for my own work.

**How did I compile the Java classes with Ant?**

I compiled my servlet class using Apache Ant inside a Docker container. Apache Ant 1.10.15 was used in my build. According to the reference Dockerfile, the build environment is based on JDK 17. I did not record a separate JDK version output during this compilation as evidence.

I included the Servlet API 2.3 as a compile-time dependency.

The `release="8"` setting in my `build.xml` produces Java 8-compatible class files.

The `ant compile` command completed successfully. I then examined the generated servlet class using `javap -verbose`.

The filtered output showed:

```text
public class zeitreise.test.HelloServlet extends javax.servlet.http.HttpServlet
  minor version: 0
  major version: 52
```

Major version `52` corresponds to the Java 8 class file format.

**What technical observations did I record?**

During the practical implementation, I corrected an XML syntax error in my `build.xml`. I also eliminated the previous Ant warning by setting `includeantruntime="false"`.

As documented in my technical README, I also tested the instructions in a separate working copy and repeated both the compilation and the class file inspection.

The Docker image build used existing cached build results. I have not tested a completely new Git clone or a Docker build without cache.

**What questions remain?**

At the end of Part 1, packaging my web application as a WAR file, deploying it to Tomcat, and actually processing an HTTP request were still pending.

I subsequently completed these steps in Part 2.

Independent validation of my `web.xml` against the Servlet 2.3 DTD remains a topic for Unit 2.

The detailed technical documentation is available in the [README for the practical exercise](../../einheit-01-teil-1/README.md).

## Part 2 – Creating a WAR and Deploying to Tomcat

**Completion of learning objectives:** November 26, 2026

### Sources I Have Read

**Java Servlet Specification 2.3 – Final Version**

- SRV.9.5 – Directory Structure (revisited from Part 1)
- SRV.9.5.1 – Example of Application Directory Structure (revisited from Part 1)
- SRV.9.6 – Web Application Archive File
- SRV.11.1 – Use of URL Paths
- SRV.11.2 – Specification of Mappings

**Java Development with Ant**

- §6.6 – Creating web applications with WAR files
- §7.5 – Local deployment to Tomcat 4.x, including §7.5.1 and §7.5.2

**Web Development with JavaServer Pages, Second Edition**

- §14.1 – This means WAR
- §14.2 – The art of WAR (introduction)
- §14.2.1 – WAR materiel

### Personal Learning Notes

#### A – Web Application Archives and Directory Structure

Through theoretical study and the practical creation of my own WAR file, I learned that a Java web application is not an arbitrary collection of files. Instead, it must follow a specified directory hierarchy so that a servlet container can interpret it correctly.

A web application archive (WAR file) serves as a standardized deployment package containing the required compiled application classes, configuration files such as the web application deployment descriptor (`web.xml`), and static resources where applicable, in a portable form.

When an HTTP request arrives, the web container first determines the appropriate web application based on its context path. It then maps the request to the corresponding servlet according to the URL path mapping rules.

A particularly important insight for me is that creating the WAR file, deploying the web application, and processing actual HTTP requests are separate technical steps, the success of each of which must be verified independently.

#### B – My Own Ant WAR Target and Build Automation

By developing my own Ant target named `war`, I learned how important a carefully designed dependency graph of targets is for efficient build automation.

Deliberately removing the `compile` target's dependency on the `clean` target was an essential decision to enable incremental builds. Instead of deleting previously generated files and recompiling all classes during every build, existing class files can be reused and unnecessary compilation can be avoided.

Another important insight for me is that a successful Ant build does not automatically guarantee correct packaging or the error-free interaction of all application components.

For this reason, I subsequently examined the contents of the generated WAR file. Using `unzip -l`, I was able to verify the presence of my compiled servlet class and the web application deployment descriptor within the intended directory hierarchy. Using `unzip -t`, I also checked the integrity of the archive.

This taught me to regard build automation and the verification of its results as related but distinct activities.

#### C – Deployment to Tomcat and Separation of Environments

By deploying my own WAR file to Tomcat, I learned the importance of clearly separating the build environment from the runtime environment and understanding the interface between them.

The WAR file serves as a standardized link between these environments. It packages the result of my build into a defined deployment package that is subsequently made available to the servlet container.

By using a read-only bind mount, I reinforced this boundary technically. The container can read the WAR file provided on the host through this mount, but it cannot modify it through that mount.

This separation also became apparent when comparing my own web application with the reference application. Both web applications are managed in separate servlet contexts within the same Tomcat runtime environment and can be addressed through their respective context paths.

Finally, I learned that Tomcat's deployment logs are an important diagnostic tool for understanding the deployment process. However, a successfully completed deployment does not yet demonstrate that my servlet processes an HTTP request correctly and returns the expected content to the client.

Deployment and the actual processing of HTTP requests must therefore be regarded and verified as separate technical processes.

#### D – Mapping Requests to Servlets and Successful HTTP Execution

By reading the Java Servlet Specification 2.3 and subsequently performing the HTTP test, I learned how the individual components of a Java web application work together at runtime.

This interaction begins with the HTTP client. By running `curl` directly inside the running Docker container, I was able to send an actual HTTP request to Tomcat without requiring a browser or host port publishing.

According to the URL path mapping rules defined in SRV.11.1 and SRV.11.2, the web container first determines the web application based on its context path (`/hello-servlet`). It then uses the mapping defined in the web application deployment descriptor (`web.xml`) to select my servlet, `zeitreise.test.HelloServlet`, by finding an exact match for the remaining request path (`/hello`).

The key moment of understanding for me was recognizing the difference between theory and practice. While the specification defines the rules for mapping requests to servlets, the practical HTTP test allows me to verify the expected behavior of my own application.

The actual HTTP status code 200, the response headers, and the expected HTML response body demonstrate that my web application successfully responded to the specific HTTP GET request.

In this way, I gained practical experience of the complete technical path from my own Java source code through compilation, packaging, and deployment to the actual HTTP response received.

A particularly important insight for me is that theoretical understanding and practical evidence complement each other, but neither replaces the other.

### Practical Evidence

On November 24, 2026, I packaged my own web application using the Ant target `war`. The build completed with `BUILD SUCCESSFUL`.

The generated WAR file is located at the following path relative to the exercise directory:

```text
build/hello-servlet.war
```

The archive listing obtained with `unzip -l` included the following entries:

```text
WEB-INF/web.xml
WEB-INF/classes/zeitreise/test/HelloServlet.class
```

The subsequent integrity check using `unzip -t` reported no errors.

My own WAR file was deployed to Tomcat 9. The Tomcat deployment logs documented the completed deployment process.

On November 26, 2026, I sent an HTTP GET request to the following URL from within the running Docker container `hello-servlet-tomcat`:

```text
http://localhost:8080/hello-servlet/hello
```

Excerpt from the actual HTTP response received on November 26, 2026:

```http
HTTP/1.1 200
Content-Type: text/html;charset=ISO-8859-1
Content-Length: 19
Date: Thu, 26 Nov 2026 21:33:27 GMT

<b>Hello World</b>
```

This demonstrates the expected behavior for this specific HTTP request in practice.

I infer the internal servlet mapping steps from my web application's configuration, the mapping rules defined in the Java Servlet Specification 2.3, and the observed HTTP response.

### Historical Context

My practical work is a present-day reconstruction of historical Java web technologies.

I follow the Java Servlet Specification 2.3 and technical books from that period. However, the practical implementation uses a modern build and runtime environment with Apache Ant 1.10.15, JDK 17, Docker, and Tomcat 9.

The generated class files conform to the Java 8 class file format. This is not an unchanged historical development or runtime environment from the years 2001 to 2005.

### Open Technical Question

I have not yet fully addressed, through my reading of the sources so far, the question of under what circumstances the Servlet API library should be included in a WAR file.

Further study of SRV.9.7.2 has not yet been undertaken or confirmed as part of my personal reading.

This open comprehension question is not an additional requirement for completing Unit 1, Part 2.

## My Progress

### Part 1 – Directory Structure and Compilation

- [x] Read Section 12.1 of the Ant book and recorded five notes
- [x] Read SRV.9.5 and SRV.9.5.1
- [x] Answered the comprehension questions
- [x] Created the project directory structure for Unit 1
- [x] Created my own servlet and `web.xml`
- [x] Implemented the Ant targets `clean` and `compile`
- [x] Checked compilation and the directory structure

### Part 2 – Creating a WAR and Deploying to Tomcat

- [x] Studied the WAR format and web application structure
- [x] Developed the Ant target `war` independently
- [x] Removed the `compile` target's dependency on `clean`
- [x] Successfully created my own WAR file
- [x] Checked the contents and integrity of the WAR file
- [x] Deployed my own web application to Tomcat
- [x] Examined the Tomcat deployment logs
- [x] Read SRV.11.1 and SRV.11.2
- [x] Answered the comprehension questions on URL mapping
- [x] Sent an HTTP GET request to my own servlet
- [x] Verified the HTTP status code, response headers, and response body
- [x] Developed my personal learning notes

### Outstanding Technical Verification and Future Learning Topics

- [ ] Independent validation of `web.xml` against the Servlet 2.3 DTD (Unit 2)
- [ ] Examination of the deployment descriptor's structure and element order as part of Unit 2
- [ ] Reproduction using a completely new Git clone
- [ ] Reproduction using a Docker build without cache

These outstanding verification tasks are not additional requirements for completing Unit 1, Part 2.

The agreed learning objectives of Unit 1, Part 2 were completed on November 26, 2026.
