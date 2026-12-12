# DAY 02 — MAVEN, BUILD AUTOMATION & NEXUS REPOSITORY

> **30-Days DevOps by Shack**
> **Learning Focus:** Build Automation → Dependency Management → Maven Lifecycle → Artifact Management → Nexus Repository

---

# 1. Understanding Maven

## What is Maven?

**Apache Maven** is a build automation and dependency management tool primarily used for Java-based projects.

It helps developers automate the process of:

- Managing project dependencies.
- Compiling source code.
- Running unit tests.
- Packaging applications.
- Installing build artifacts locally.
- Deploying artifacts to remote repositories.

### Why do we need Maven?

Imagine you are developing a Java application.

Your application depends on several external libraries:

- Spring Boot
- MySQL Connector
- Jackson
- Log4j

Without a dependency management tool, you might need to:

1. Download each library manually.
2. Add JAR files to your project.
3. Manage different library versions.
4. Resolve dependency conflicts.
5. Configure the compilation process manually.

This becomes difficult when a project has hundreds of dependencies.

**Maven automates this process.**

You simply declare the dependencies in a configuration file called `pom.xml`, and Maven downloads and manages them.

### Real-world DevOps example

A developer pushes Java application code to GitHub.

A CI/CD pipeline can execute:

```bash
mvn clean package
```

Maven then:

1. Removes previous build output.
2. Compiles the Java source code.
3. Runs tests.
4. Packages the application.
5. Generates a JAR file.

That JAR can subsequently be used to build a Docker image and deploy the application.

**DevOps workflow:**

```text
Developer
    |
    v
GitHub Repository
    |
    v
CI/CD Pipeline
    |
    v
Maven Build
    |
    v
Compile + Test + Package
    |
    v
JAR Artifact
    |
    v
Nexus Repository
    |
    v
Docker Image / Deployment
    |
    v
Production Environment
```

---

# 2. Understanding Maven's Core Concepts

There are three important concepts to understand:

1. Dependencies
2. Artifacts
3. Plugins

## 2.1 Dependencies

### What are dependencies?

Dependencies are external libraries or packages that our application needs to work correctly.

For example, if a Java application communicates with MySQL, it needs a MySQL JDBC driver.

Instead of downloading the driver manually, we declare it in `pom.xml`.

Example:

```xml
<dependencies>

    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>9.2.0</version>
    </dependency>

</dependencies>
```

Maven downloads the dependency from a configured repository.

### Important dependency concepts

**1. Direct dependency**

A library explicitly declared in your `pom.xml`.

**2. Transitive dependency**

A library required by another dependency.

Example:

```text
Your Application
      |
      v
Spring Boot
      |
      v
Other Required Libraries
```

You may declare Spring Boot directly, while Maven resolves its required libraries automatically.

**3. Dependency version**

The version of a library your project uses.

Version management is important because different versions can contain different features, bug fixes and security vulnerabilities.

### Dependency scopes

Maven supports different dependency scopes.

| Scope    | Purpose                                                          |
| -------- | ---------------------------------------------------------------- |
| compile  | Default scope; available during compilation and runtime          |
| provided | Available for compilation, expected from the runtime environment |
| runtime  | Needed at runtime, not compilation                               |
| test     | Only needed for testing                                          |
| system   | Uses a local JAR path; generally avoid                           |
| import   | Used with POM dependencies of type `pom`                         |

Example:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

This dependency is available for testing but is not included as a normal runtime dependency.

---

## 2.2 Artifacts

### What is an artifact?

An artifact is a file produced by a build process or published to a repository for reuse.

Examples:

- `.jar`
- `.war`
- `.pom`
- `.zip`

Suppose Maven builds your Java application.

It may generate:

```text
target/
    myapp-1.0.0.jar
```

This JAR is a build artifact.

### Maven artifact coordinates

Maven identifies artifacts using coordinates.

The three primary coordinates are:

| Coordinate | Meaning                          |
| ---------- | -------------------------------- |
| groupId    | Organization or project identity |
| artifactId | Application or library name      |
| version    | Artifact version                 |

Example:

```xml
<groupId>com.example</groupId>
<artifactId>myapp</artifactId>
<version>1.0.0</version>
```

The generated artifact might be:

```text
myapp-1.0.0.jar
```

A complete Maven coordinate is:

```text
com.example:myapp:1.0.0
```

Other coordinate elements can include packaging and classifier.

### Why are artifacts important in DevOps?

Artifacts allow us to separate the build stage from the deployment stage.

For example:

```text
Source Code
    |
    v
Maven Build
    |
    v
application-1.0.0.jar
    |
    v
Artifact Repository
    |
    v
Deployment Pipeline
```

We build the application once and promote the same tested artifact through different environments.

This improves consistency and traceability.

---

## 2.3 Plugins

### What are Maven plugins?

Maven plugins provide the functionality that performs build tasks.

Maven itself coordinates the lifecycle, while plugins implement the actual work associated with lifecycle phases.

Examples:

| Plugin                  | Purpose                                    |
| ----------------------- | ------------------------------------------ |
| maven-compiler-plugin   | Compiles Java source code                  |
| maven-surefire-plugin   | Runs unit tests                            |
| maven-jar-plugin        | Creates JAR files                          |
| maven-clean-plugin      | Removes build output                       |
| maven-deploy-plugin     | Publishes artifacts to remote repositories |
| maven-checkstyle-plugin | Checks coding standards                    |

### Dependencies vs Artifacts vs Plugins

| Concept      | Purpose                               | Example         |
| ------------ | ------------------------------------- | --------------- |
| Dependencies | Libraries your application needs      | MySQL Connector |
| Artifacts    | Files produced or published by builds | myapp.jar       |
| Plugins      | Tools that perform build tasks        | Compiler Plugin |

**Remember:**

- Dependencies help your application work.
- Plugins help Maven build your application.
- Artifacts are the outputs of the build.

---

# 3. Understanding POM.xml

## What is POM?

POM stands for **Project Object Model**.

`pom.xml` is the main configuration file of a Maven project.

It defines:

- Project information.
- Dependencies.
- Plugins.
- Build configuration.
- Java version.
- Packaging type.
- Repository configuration.
- Project version.

Example:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.shack</groupId>
    <artifactId>devops-demo</artifactId>
    <version>1.0.0</version>

    <packaging>jar</packaging>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```

### Important POM elements

| Element      | Explanation                    |
| ------------ | ------------------------------ |
| modelVersion | POM model version              |
| groupId      | Project organization identity  |
| artifactId   | Project name                   |
| version      | Project version                |
| packaging    | JAR, WAR, POM, etc.            |
| properties   | Reusable configuration values  |
| dependencies | External libraries             |
| build        | Build and plugin configuration |

### Maven default project structure

```text
my-project/
│
├── pom.xml
│
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/example/
    │   │       └── App.java
    │   │
    │   └── resources/
    │
    └── test/
        ├── java/
        │   └── com/example/
        │
        └── resources/
```

Important directories:

- `src/main/java`: Application source code.
- `src/main/resources`: Application resources and configuration.
- `src/test/java`: Test source code.
- `src/test/resources`: Test resources.
- `target`: Generated build output.

---

# 4. Maven Repositories

## What is a Maven repository?

A Maven repository is a location where Maven stores and retrieves dependencies, plugins and build artifacts.

Maven primarily works with three repository types.

### 4.1 Local Repository

The local repository exists on your own machine.

Default location:

```bash
~/.m2/repository
```

When Maven downloads a dependency, it normally caches it here.

Example:

```text
~/.m2/
    repository/
        org/
        com/
        junit/
```

Check its location:

```bash
mvn help:evaluate \
-Dexpression=settings.localRepository \
-q -DforceStdout
```

### 4.2 Central Repository

Maven Central is the default public repository used by Maven to retrieve many Java dependencies and plugins.

Official website:

[https://central.sonatype.com/](https://central.sonatype.com/)

For example, when Maven needs a library that is not already available locally, it can retrieve it from Maven Central.

### 4.3 Remote Repository

A remote repository is a repository hosted on another server.

Examples:

- Nexus Repository
- JFrog Artifactory
- Private Maven repositories

Organizations use remote repositories to manage internal libraries, control dependency access and distribute build artifacts.

### Repository workflow

```text
             Maven Project
                  |
                  v
            Local Repository
              (~/.m2)
                  |
          Dependency Missing?
                  |
                  v
          Remote Repository
                  |
          +-------+-------+
          |               |
          v               v
     Maven Central      Nexus
```

---

# 5. Maven Build Lifecycles

## What is a Maven lifecycle?

A Maven lifecycle is a predefined sequence of build phases.

It defines the order in which Maven performs build operations.

Maven has three built-in lifecycles:

1. Clean Lifecycle
2. Default Lifecycle
3. Site Lifecycle

## 5.1 Clean Lifecycle

The clean lifecycle is responsible for removing files generated by previous builds.

Its important phases are:

| Phase      | Purpose                        |
| ---------- | ------------------------------ |
| pre-clean  | Runs before cleaning           |
| clean      | Removes generated build output |
| post-clean | Runs after cleaning            |

Example:

```bash
mvn clean
```

Normally, this removes the project's `target/` directory.

**Why is it important?**

Old build files can sometimes cause confusion or interfere with a fresh build.

Cleaning ensures that the next build starts without previously generated project output.

Note: Maven's local dependency cache in `~/.m2/repository` is not deleted by `mvn clean`.

---

## 5.2 Default Lifecycle

The default lifecycle is the most important lifecycle for Java application builds.

It handles:

- Validation.
- Compilation.
- Testing.
- Packaging.
- Installation.
- Deployment.

### Important Maven phases

| Phase    | Purpose                                               |
| -------- | ----------------------------------------------------- |
| validate | Checks whether the project is correctly configured    |
| compile  | Compiles main source code                             |
| test     | Compiles and runs tests                               |
| package  | Packages compiled code into JAR/WAR                   |
| verify   | Performs additional checks on the packaged artifact   |
| install  | Installs the artifact into the local Maven repository |
| deploy   | Publishes the artifact to a remote repository         |

### Understanding the execution sequence

```text
validate
    |
    v
compile
    |
    v
test
    |
    v
package
    |
    v
verify
    |
    v
install
    |
    v
deploy
```

**Very important Maven rule:**

When you execute a lifecycle phase, Maven executes all preceding phases in that lifecycle.

For example:

```bash
mvn package
```

Maven executes the preceding phases, including:

```text
validate
compile
test
package
```

Similarly:

```bash
mvn install
```

Executes the lifecycle through install.

And:

```bash
mvn deploy
```

Executes the lifecycle through deploy.

You do not need to execute every phase separately.

### Understanding each phase

**1. Validate**

```bash
mvn validate
```

Checks whether the project is properly configured and ready for the build.

**2. Compile**

```bash
mvn compile
```

Compiles Java source files into bytecode (`.class` files).

It catches Java compilation problems, including syntax errors, incompatible types and unresolved symbols.

It does not execute application tests.

**3. Test**

```bash
mvn test
```

Compiles the test source code and executes unit tests using the configured testing plugins.

For example:

- JUnit tests.
- Application logic tests.
- Method-level tests.

If tests fail, Maven normally fails the build.

**4. Package**

```bash
mvn package
```

Packages the compiled application into its configured format.

For example:

```text
target/
    devops-demo-1.0.0.jar
```

**5. Verify**

```bash
mvn verify
```

Runs the earlier lifecycle phases and additional verification checks configured for the project.

For example, integration-test checks or quality verification.

**6. Install**

```bash
mvn install
```

Builds the project and places its artifact in the local Maven repository.

Other local Maven projects can then use that artifact as a dependency.

**7. Deploy**

```bash
mvn deploy
```

Builds and publishes the artifact to a configured remote Maven repository.

For example, a company Nexus repository.

Important: Maven deploy is not the same as deploying an application to a production server. It publishes an artifact to a repository.

---

## 5.3 Site Lifecycle

The site lifecycle generates project documentation and reports.

Its phases include:

| Phase       | Purpose                           |
| ----------- | --------------------------------- |
| pre-site    | Runs before site generation       |
| site        | Generates project documentation   |
| post-site   | Runs after site generation        |
| site-deploy | Publishes generated documentation |

Example:

```bash
mvn site
```

Maven can generate documentation containing project information and configured reports.

The generated site is generally placed inside:

```text
target/site/
```

---

# 6. Important Maven Commands

| Command             | Purpose                               |
| ------------------- | ------------------------------------- |
| `mvn validate`      | Validates project configuration       |
| `mvn compile`       | Compiles source code                  |
| `mvn test`          | Executes unit tests                   |
| `mvn package`       | Packages the application              |
| `mvn verify`        | Performs verification checks          |
| `mvn install`       | Installs the artifact locally         |
| `mvn deploy`        | Publishes the artifact remotely       |
| `mvn clean`         | Removes generated build output        |
| `mvn clean package` | Cleans and builds a fresh package     |
| `mvn clean install` | Cleans, builds and installs locally   |
| `mvn clean deploy`  | Cleans, builds and publishes remotely |

### Important command: mvn clean package

```bash
mvn clean package
```

Execution:

```text
1. Clean previous build output.
2. Validate project.
3. Compile source code.
4. Compile and run tests.
5. Package the application.
```

Expected output:

```text
BUILD SUCCESS
```

Generated JAR:

```text
target/devops-demo-1.0.0.jar
```

### Running a JAR file

```bash
java -jar target/devops-demo-1.0.0.jar
```

Important:

This command works only if the JAR is executable and contains the necessary runtime configuration and dependencies.

For example, a Spring Boot executable JAR normally includes its runtime dependencies.

A standard Maven JAR may not include its dependencies. It may require a classpath, dependency packaging plugin or another execution arrangement.

---

# 7. Understanding Nexus Repository

## What is Nexus?

**Sonatype Nexus Repository** is an artifact repository manager.

It stores, manages, and distributes software components and build artifacts.

Examples of artifacts:

- Java JAR files.
- WAR files.
- Maven dependencies.
- Docker images (depending on Nexus edition and configuration).
- Internal company libraries.
- Other supported package formats.

Official website:

[https://www.sonatype.com/products/sonatype-nexus-repository](https://www.sonatype.com/products/sonatype-nexus-repository)

### Why do we need Nexus?

Imagine an organization has 20 developers working on different Java applications.

All developers require common libraries and internal company packages.

Without a centralized repository:

- Developers may download the same dependencies repeatedly.
- Internal libraries are difficult to distribute.
- Artifact version management becomes complicated.
- Dependency availability can depend on external repositories.
- Access control and artifact governance become harder.

Nexus solves many of these problems by providing a centralized repository management platform.

### GitHub vs Nexus

This is an important distinction.

| GitHub                             | Nexus                          |
| ---------------------------------- | ------------------------------ |
| Stores source code                 | Stores build artifacts         |
| Manages Git repositories           | Manages software repositories  |
| Supports branches and commits      | Supports artifact versions     |
| Used for source-code collaboration | Used for artifact distribution |
| Example: `.java` source files      | Example: `.jar`, `.war` files  |

**Simple example:**

GitHub stores the recipe.

Maven builds the application.

Nexus stores the finished package.

### Types of Nexus repositories

Nexus commonly supports three Maven repository types.

**1. Hosted Repository**

Stores artifacts uploaded by your organization.

Example:

```text
company-application-1.0.0.jar
```

**2. Proxy Repository**

Acts as a proxy to an external repository.

For example:

```text
Maven Project
     |
     v
    Nexus
     |
     v
Maven Central
```

Nexus can cache retrieved components to reduce repeated external downloads.

**3. Group Repository**

Combines multiple repositories behind a single repository URL.

Example:

```text
Maven Group Repository
       |
       +---- Maven Central Proxy
       |
       +---- Company Releases
       |
       +---- Company Snapshots
```

Developers can use one group URL to retrieve components from the configured repositories.

### Nexus in a DevOps pipeline

```text
Developer
    |
    v
GitHub
    |
    v
Jenkins / GitHub Actions
    |
    v
Maven Build
    |
    v
Unit Tests
    |
    v
JAR Artifact
    |
    v
Nexus Repository
    |
    v
Deployment Pipeline
    |
    v
Application Environment
```

The build pipeline can publish the application artifact to Nexus using Maven's deploy mechanism.

---

# 8. Maven + Nexus Integration

Maven and Nexus work together.

Maven handles the build and dependency management.

Nexus manages the storage and distribution of artifacts.

### Example Maven distribution configuration

A project's `pom.xml` can define where release and snapshot artifacts should be deployed.

```xml
<distributionManagement>

    <repository>
        <id>nexus-releases</id>
        <url>https://nexus.example.com/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>https://nexus.example.com/repository/maven-snapshots/</url>
    </snapshotRepository>

</distributionManagement>
```

The URLs above are illustrative. Replace them with your actual Nexus repository URLs.

### Configure credentials

Credentials should not be hardcoded in `pom.xml`.

Instead, configure them in:

```text
~/.m2/settings.xml
```

Example:

```xml
<settings>

    <servers>

        <server>
            <id>nexus-releases</id>
            <username>${env.NEXUS_USERNAME}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>

        <server>
            <id>nexus-snapshots</id>
            <username>${env.NEXUS_USERNAME}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>

    </servers>

</settings>
```

The server IDs must match the corresponding IDs in `distributionManagement`.

Set credentials through your environment or a secure CI/CD secret manager.

Never commit credentials to GitHub.

### Deploying an artifact

```bash
mvn clean deploy
```

Maven will:

1. Clean the previous build.
2. Validate the project.
3. Compile source code.
4. Run tests.
5. Package the application.
6. Install the artifact locally.
7. Publish the artifact to the configured remote repository.

---

# 9. HANDS-ON LAB 01 — Install and Verify Maven

**Objective:** Install Java and Maven on Ubuntu and verify the environment.

### Step 1: Update Ubuntu

```bash
sudo apt update
```

### Step 2: Install Java JDK

```bash
sudo apt install openjdk-17-jdk -y
```

### Step 3: Verify Java

```bash
java -version
```

Expected output should identify Java 17.

### Step 4: Install Maven

```bash
sudo apt install maven -y
```

### Step 5: Verify Maven

```bash
mvn -version
```

Expected output:

```text
Apache Maven 3.x.x
Maven home: ...
Java version: 17...
```

Your exact Maven version may differ.

### Step 6: Check environment

```bash
echo $JAVA_HOME
which java
which mvn
```

Note: `JAVA_HOME` may not be set automatically. Maven can still work if Java is available through PATH, but setting JAVA_HOME is useful for consistent build environments.

---

# 10. HANDS-ON LAB 02 — Create Your First Maven Project

**Objective:** Create, compile, test and package a Java application using Maven.

### Step 1: Create a project directory

```bash
mkdir maven-devops-lab
cd maven-devops-lab
```

### Step 2: Create project structure

```bash
mkdir -p src/main/java/com/shack
mkdir -p src/test/java/com/shack
```

### Step 3: Create pom.xml

```bash
nano pom.xml
```

Add:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.shack</groupId>
    <artifactId>maven-devops-lab</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.11.4</junit.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <release>17</release>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.2</version>
            </plugin>

        </plugins>
    </build>

</project>
```

### Step 4: Create Java application

```bash
nano src/main/java/com/shack/App.java
```

Add:

```java
package com.shack;

public class App {

    public static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        System.out.println("Hello DevOps Engineer!");

        int result = add(10, 20);

        System.out.println("Result: " + result);
    }
}
```

### Step 5: Create a unit test

```bash
nano src/test/java/com/shack/AppTest.java
```

Add:

```java
package com.shack;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class AppTest {

    @Test
    void testAddition() {
        assertEquals(30, App.add(10, 20));
    }
}
```

### Step 6: Validate the project

```bash
mvn validate
```

Expected:

```text
BUILD SUCCESS
```

### Step 7: Compile the project

```bash
mvn compile
```

Check compiled files:

```bash
find target/classes -type f
```

Expected:

```text
target/classes/com/shack/App.class
```

### Step 8: Run unit tests

```bash
mvn test
```

Check reports:

```bash
ls target/surefire-reports/
```

Expected test report:

```text
com.shack.AppTest.txt
TEST-com.shack.AppTest.xml
```

### Step 9: Package the project

```bash
mvn package
```

Check the generated JAR:

```bash
ls -lh target/*.jar
```

### Step 10: Run the application

Our example JAR is not configured as an executable JAR, so run it using Java's classpath:

```bash
java -cp target/classes com.shack.App
```

Expected output:

```text
Hello DevOps Engineer!
Result: 30
```

### Step 11: Clean the project

```bash
mvn clean
```

Verify:

```bash
ls target
```

Expected:

```text
No such file or directory
```

The generated build directory has been removed.

### Step 12: Complete build

```bash
mvn clean package
```

Expected:

```text
BUILD SUCCESS
```

---

# 11. HANDS-ON LAB 03 — Understand Maven Lifecycle Execution

**Objective:** Understand how Maven executes preceding phases automatically.

Run the following commands individually:

```bash
mvn validate
```

```bash
mvn compile
```

```bash
mvn test
```

```bash
mvn package
```

```bash
mvn verify
```

```bash
mvn install
```

Observe the Maven output.

### Important experiment

Run:

```bash
mvn clean package
```

Observe:

- Clean lifecycle execution.
- Validation.
- Compilation.
- Testing.
- Packaging.

Now run:

```bash
mvn install
```

Check the local Maven repository:

```bash
find ~/.m2/repository/com/shack/maven-devops-lab/ \
-type f
```

You should find your installed artifact and associated Maven metadata.

**Learning outcome:** Understand the difference between building an artifact and installing it into the local repository.

---

# 12. HANDS-ON LAB 04 — Build Failure Troubleshooting

**Objective:** Understand how CI/CD pipelines react to build failures.

### Scenario 1: Java compilation error

Open:

```bash
nano src/main/java/com/shack/App.java
```

Temporarily introduce an error:

```java
public static void main(String[] args) {

    int number = "Hello";

}
```

Run:

```bash
mvn clean package
```

Expected:

```text
BUILD FAILURE
```

Reason:

A String cannot be assigned to an integer variable.

Fix the code and execute:

```bash
mvn clean package
```

### Scenario 2: Unit test failure

Change the test:

```java
assertEquals(100, App.add(10, 20));
```

Run:

```bash
mvn clean package
```

Expected:

```text
BUILD FAILURE
```

Reason:

The expected result does not match the actual result.

Fix:

```java
assertEquals(30, App.add(10, 20));
```

Run again:

```bash
mvn clean package
```

Expected:

```text
BUILD SUCCESS
```

**Real-world lesson:**

A properly configured CI/CD pipeline should stop when required compilation or testing stages fail.

Never bypass failing tests simply to produce a successful build.

---

# 13. Real-World DevOps Scenario — Maven in CI/CD

Imagine you work in a company that develops a Java application.

A developer pushes code to GitHub.

Your responsibility as a DevOps engineer is to automate the build.

Example GitHub Actions workflow:

```yaml
name: Maven CI

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: maven

      - name: Build and test
        run: mvn -B clean verify

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: java-application
          path: target/*.jar
```

### Workflow explanation

**1. Checkout**

Downloads source code from GitHub.

**2. Set up Java**

Installs the required Java environment.

**3. Maven cache**

Caches Maven dependencies to improve build efficiency.

**4. Build and test**

Executes:

```bash
mvn -B clean verify
```

The build fails if required compilation or test stages fail.

**5. Upload artifact**

Stores the generated JAR as a GitHub Actions workflow artifact.

Note: GitHub Actions artifacts and Nexus repositories serve different purposes. The former is useful for workflow outputs; Nexus is designed for centralized artifact management and distribution.

### Production improvement

For production CI/CD:

- Pin action versions to trusted full commit SHAs.
- Use Maven Wrapper (`./mvnw`) to control the Maven version.
- Keep credentials in GitHub Secrets or an appropriate secret manager.
- Run security and dependency vulnerability scans.
- Publish versioned artifacts to Nexus.
- Avoid deploying artifacts from untrusted pull-request workflows.

---

# 14. Common Maven Errors and Troubleshooting

| Error                                | Possible cause                                          | Solution                           |
| ------------------------------------ | ------------------------------------------------------- | ---------------------------------- |
| `mvn: command not found`             | Maven not installed or PATH issue                       | Install Maven and check PATH       |
| `JAVA_HOME is not defined correctly` | Invalid Java environment                                | Configure JAVA_HOME                |
| `BUILD FAILURE`                      | Compilation or test failure                             | Read the first relevant error      |
| Dependency resolution failed         | Repository/network issue                                | Check repository access            |
| Could not transfer artifact          | Remote repository unavailable or authentication failure | Check URL, credentials and network |
| Test failures                        | Application logic or test issue                         | Inspect Surefire reports           |
| JAR not found                        | Package phase not completed                             | Run `mvn package`                  |

Useful troubleshooting commands:

```bash
mvn -version
```

```bash
mvn dependency:tree
```

```bash
mvn help:effective-pom
```

```bash
mvn clean package -e
```

```bash
mvn clean package -X
```

Explanation:

- `dependency:tree` shows dependency relationships.
- `help:effective-pom` shows the effective project configuration.
- `-e` provides error details and stack traces.
- `-X` enables detailed debug logging.

Do not share debug logs publicly without checking for sensitive information.

---

# 15. Security Best Practices

As a DevOps engineer, you must consider security during the build process.

### Dependency security

- Use maintained dependency versions.
- Avoid unnecessary dependencies.
- Scan dependencies for known vulnerabilities.
- Review dependency updates.
- Avoid downloading JARs from untrusted websites.

### Repository security

- Use authentication for private repositories.
- Apply least-privilege permissions.
- Use HTTPS.
- Protect release repositories from unauthorized modification.
- Keep credentials outside source control.

### Artifact security

- Use immutable release versions where possible.
- Avoid overwriting published release artifacts.
- Track artifact versions.
- Generate checksums and provenance where appropriate.
- Consider signing artifacts.
- Promote the same tested artifact between environments.

### CI/CD security

- Do not expose Nexus credentials to untrusted pull requests.
- Use secret managers.
- Restrict deployment permissions.
- Separate build and production deployment permissions.

---

# 16. Important Interview Questions

### Q1. What is Maven?

Maven is a Java build automation and dependency management tool that automates compilation, testing, packaging and artifact distribution.

### Q2. What is POM.xml?

POM stands for Project Object Model. It defines project configuration, dependencies, plugins and build settings.

### Q3. What are Maven dependencies?

Dependencies are external libraries required by an application.

### Q4. What is an artifact?

An artifact is a build output or published component, such as a JAR or WAR file.

### Q5. What are Maven plugins?

Plugins provide the functionality that performs specific build tasks.

### Q6. What are the three Maven lifecycles?

- Clean
- Default
- Site

### Q7. Which Maven lifecycle is most commonly used for application builds?

The Default lifecycle.

### Q8. What happens when we execute `mvn package`?

Maven executes preceding phases of the default lifecycle, including validation, compilation, testing and packaging.

### Q9. What is the difference between install and deploy?

- Install places the artifact in the local Maven repository.
- Deploy publishes the artifact to a configured remote repository.

### Q10. What is Nexus?

Nexus is an artifact repository manager used to store, manage and distribute software components.

### Q11. What is the difference between GitHub and Nexus?

GitHub manages source code, while Nexus manages build artifacts and software packages.

### Q12. What is a transitive dependency?

A dependency required by another dependency and resolved automatically by Maven.

### Q13. What happens if unit tests fail?

Maven normally reports build failure and stops the lifecycle before packaging is completed.

### Q14. Does `mvn clean` delete downloaded dependencies?

No. It removes generated project build output, normally the `target/` directory. The local Maven dependency cache remains intact.

### Q15. Is Maven deploy the same as production deployment?

No. Maven deploy publishes artifacts to a remote repository. Production deployment is a separate application delivery operation.

---

# 17. Active Recall — Test Your Understanding

Try answering without looking at the notes.

1. What problem does Maven solve?
2. What is the difference between a dependency and a plugin?
3. What is an artifact?
4. What is POM.xml?
5. Where does Maven store downloaded dependencies locally?
6. What are the three Maven lifecycles?
7. Why does `mvn test` execute compilation first?
8. What is the difference between package and install?
9. What happens when we execute `mvn clean package`?
10. What is Nexus Repository?
11. Why would an organization use a Nexus proxy repository?
12. What is the difference between hosted, proxy and group repositories?
13. Why should credentials never be stored directly in pom.xml?
14. Why should the same tested artifact be promoted between environments?
15. What should happen in a CI/CD pipeline when a unit test fails?

---

# 18. Practical Challenge — Build Engineer Mission

**Scenario:**

You have joined a company as a Junior DevOps Engineer.

The development team gives you a Java application and asks you to prepare its automated build process.

Your mission:

### Task 1 — Environment

- Install Java 17.
- Install Maven.
- Verify both installations.

### Task 2 — Project

- Create a Maven project.
- Configure `pom.xml`.
- Add a dependency.
- Write a Java application.
- Write a unit test.

### Task 3 — Build

Execute:

```bash
mvn validate
mvn compile
mvn test
mvn package
mvn verify
mvn install
```

### Task 4 — Troubleshooting

- Introduce a Java compilation error.
- Observe the failure.
- Fix the error.
- Introduce a failing unit test.
- Observe the failure.
- Fix the test.

### Task 5 — CI/CD

Create a GitHub Actions workflow that:

- Checks out the repository.
- Installs Java.
- Runs Maven.
- Executes unit tests.
- Uploads the generated JAR.

### Task 6 — Artifact Management

Explain how you would:

- Publish the JAR to Nexus.
- Store internal dependencies.
- Retrieve artifacts from Nexus.
- Protect repository credentials.

### Definition of Done

- [ ] Java installed and verified.
- [ ] Maven installed and verified.
- [ ] Maven project created.
- [ ] Dependencies resolved.
- [ ] Application compiled.
- [ ] Unit tests passed.
- [ ] JAR generated.
- [ ] Maven lifecycle understood.
- [ ] GitHub Actions pipeline successful.
- [ ] Nexus integration understood.

---

# 19. Final Revision — The Complete Picture

Remember this complete DevOps workflow:

```text
          DEVELOPER
              |
              v
       GITHUB REPOSITORY
              |
              v
        CI/CD PIPELINE
              |
              v
            MAVEN
              |
       +------+------+
       |             |
       v             v
  DEPENDENCIES     PLUGINS
       |             |
       +------+------+
              |
              v
       BUILD LIFECYCLE
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
    COMPILE  TEST  PACKAGE VERIFY
              |
              v
         JAR ARTIFACT
              |
              v
       NEXUS REPOSITORY
              |
              v
      DOCKER IMAGE BUILD
              |
              v
         DEPLOYMENT
              |
              v
         APPLICATION
```

## One-line definitions to memorize

| Term              | Remember                                     |
| ----------------- | -------------------------------------------- |
| Maven             | Build automation and dependency management   |
| POM               | Maven project configuration file             |
| Dependency        | External library required by the application |
| Plugin            | Tool that performs a Maven task              |
| Artifact          | Build output or published software component |
| Lifecycle         | Predefined sequence of build phases          |
| Local Repository  | Dependencies and artifacts stored locally    |
| Maven Central     | Public Maven artifact repository             |
| Nexus             | Centralized artifact repository manager      |
| Hosted Repository | Stores internally published artifacts        |
| Proxy Repository  | Proxies and caches external repositories     |
| Group Repository  | Combines multiple repositories               |
| `mvn clean`       | Removes generated build output               |
| `mvn package`     | Creates the application package              |
| `mvn install`     | Stores the artifact locally                  |
| `mvn deploy`      | Publishes the artifact remotely              |

---

**DAY 02 COMPLETE — MAVEN & NEXUS**

**Engineering mindset:** A successful build is not just about generating a JAR. It is about producing a tested, traceable, reproducible and secure artifact that can reliably move through the software delivery pipeline.
