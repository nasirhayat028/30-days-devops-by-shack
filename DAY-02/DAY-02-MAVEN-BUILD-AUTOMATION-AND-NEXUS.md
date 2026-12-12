# DAY 02 — MAVEN & NEXUS

> **30-Days DevOps by Shack**

# 1. What is Maven?

**Apache Maven** is a tool used to build Java applications and manage their dependencies.

In simple words, Maven makes the work of building a Java application easier. It handles many tasks automatically, such as:

- Downloading required libraries.
- Checking and compiling code.
- Running tests.
- Creating application packages like JAR and WAR files.

**Why do we use Maven?**

A Java application often needs external libraries to work properly. Downloading and managing these libraries manually can take a lot of time.

Maven makes this easier. We simply add the required libraries to a file called `pom.xml`, and Maven manages them for us.

---

# 2. Maven Core Concepts

Maven has three important concepts:

## 2.1 Dependencies

**Dependencies are external libraries that our application needs to work properly.**

For example:

If we are developing a Java application that connects to a MySQL database, we need a MySQL connector library.

Instead of downloading it manually, we add it to `pom.xml`, and Maven downloads it automatically.

## 2.2 Artifacts

**Artifacts are the files created after building an application.**

For example, when Maven builds a Java application, it can generate a JAR file.

Common artifact types:

- `.jar` — Java application or library.
- `.war` — Java web application.
- `.pom` — Maven project information.

Example:

```text
target/
    myapp-1.0.0.jar
```

Here, `myapp-1.0.0.jar` is the generated artifact.

## 2.3 Plugins

**Plugins are tools that help Maven perform different tasks during the build process.**

Examples:

| Plugin | Purpose |
|---|---|
| Compiler Plugin | Compiles Java code |
| Surefire Plugin | Runs tests |
| JAR Plugin | Creates JAR files |
| Clean Plugin | Removes old build files |
| Deploy Plugin | Uploads artifacts to a remote repository |

### Easy Difference

- **Dependencies:** Libraries needed by our application.
- **Artifacts:** Files created after building the application.
- **Plugins:** Tools that help Maven perform build tasks.

---

# 3. Maven Build Lifecycles

**A Maven lifecycle is a sequence of steps that Maven follows to build an application.**

Maven has three main lifecycles:

1. Clean Lifecycle
2. Default Lifecycle
3. Site Lifecycle

## 3.1 Clean Lifecycle

The Clean Lifecycle is used to remove old build files before starting a fresh build.

Command:

```bash
mvn clean
```

It normally removes the `target/` directory, where Maven stores previously generated files.

## 3.2 Default Lifecycle

The Default Lifecycle is the most commonly used lifecycle in DevOps.

It handles the main build process, such as checking code, compiling, testing, packaging and publishing artifacts.

Important phases:

| Phase | What it does |
|---|---|
| validate | Checks whether the project is correctly configured |
| compile | Converts Java code into bytecode |
| test | Runs tests to check whether the code works correctly |
| package | Creates a JAR or WAR file |
| install | Saves the generated artifact in the local Maven repository |
| deploy | Uploads the artifact to a remote repository |

### How does it work?

Maven follows a fixed order when running build phases.

For example, when we run:

```bash
mvn test
```

Maven automatically performs the earlier steps first:

```text
validate
    ↓
compile
    ↓
test
```

Similarly, when we run:

```bash
mvn package
```

Maven performs:

```text
validate
    ↓
compile
    ↓
test
    ↓
package
```

**Remember:** We do not need to run every command separately. Maven automatically runs the previous phases.

### Understanding Important Phases

**1. Validate**

Checks whether the project is properly configured and ready for building.

**2. Compile**

Converts Java source code into bytecode (`.class` files). It also detects compilation errors, such as incorrect syntax or data types.

**3. Test**

Runs tests to check whether different parts of the application are working correctly.

**4. Package**

Combines the compiled application files into a package, usually a JAR or WAR file.

**5. Install**

Saves the generated package in the local Maven repository so other projects on the same machine can use it.

**6. Deploy**

Uploads the generated package to a remote repository so other developers or systems can access it.

## 3.3 Site Lifecycle

The Site Lifecycle is used to generate project documentation and reports.

Command:

```bash
mvn site
```

It helps create documentation about the project.

---

# 4. Important Maven Commands

| Command | Simple Explanation |
|---|---|
| `mvn validate` | Checks the project configuration |
| `mvn compile` | Compiles Java code |
| `mvn test` | Runs application tests |
| `mvn package` | Creates a JAR or WAR file |
| `mvn install` | Saves the artifact locally |
| `mvn deploy` | Uploads the artifact to a remote repository |
| `mvn clean` | Removes old build files |

## Understanding `mvn clean package`

This is a commonly used Maven command in DevOps.

```bash
mvn clean package
```

It performs two main operations:

**Clean:** Removes old build files.

**Package:** Builds the application and creates a new package.

Execution flow:

```text
mvn clean package
        |
        v
  Remove old files
        |
        v
     Validate
        |
        v
      Compile
        |
        v
       Test
        |
        v
      Package
        |
        v
    Generate JAR
```

Example generated file:

```text
target/myapp-1.0.0.jar
```

### Running the Generated JAR

```bash
java -jar target/myapp-1.0.0.jar
```

This command runs the Java application from its JAR file.

Note: The JAR must be configured as an executable JAR and have access to its required libraries.

---

# 5. What is Nexus?

**Nexus Repository is a tool used to store and manage build artifacts in one central location.**

For example, when Maven builds a Java application, it generates a JAR file. We can upload that JAR to Nexus so other developers and deployment pipelines can access it.

### Why do we use Nexus?

In a company, multiple developers and teams may need the same application packages or libraries.

Instead of sharing files manually, Nexus provides one central place to store and manage them.

It helps us:

- Store generated JAR and WAR files.
- Share libraries between developers.
- Manage different artifact versions.
- Store and retrieve software packages.

## GitHub vs Nexus

Both are used to store software-related files, but their purposes are different.

| GitHub | Nexus |
|---|---|
| Stores source code | Stores build artifacts |
| Manages code changes | Manages application packages |
| Tracks commits and branches | Stores different artifact versions |
| Example: `.java` files | Example: `.jar` files |

**Simple Example:**

- GitHub stores the source code.
- Maven builds the application.
- Nexus stores the generated application package.

---

# 6. Maven and Nexus in DevOps

Both tools work together in a software development and delivery process.

```text
     Developer
         |
         v
       GitHub
         |
         v
    CI/CD Pipeline
         |
         v
       Maven
         |
         v
   Build Application
         |
         v
    Generate JAR
         |
         v
       Nexus
         |
         v
   Store Artifact
         |
         v
     Deployment
```

### Remember:

| Tool | Main Purpose |
|---|---|
| GitHub | Stores and manages source code |
| Maven | Builds Java applications |
| Nexus | Stores and manages build artifacts |

**Important Difference:**

- `mvn install` saves the artifact in the local Maven repository.
- `mvn deploy` uploads the artifact to a remote Maven repository.
- Application deployment to a server is a separate process.

---

# DAY 02 — QUICK REVISION

- **Maven:** Builds Java applications and manages dependencies.
- **Dependencies:** External libraries needed by an application.
- **Artifacts:** Files generated after building an application.
- **Plugins:** Tools that perform Maven tasks.
- **Clean Lifecycle:** Removes old build files.
- **Default Lifecycle:** Handles the main application build process.
- **Site Lifecycle:** Generates project documentation.
- **Nexus:** Stores and manages build artifacts.

### Final Concept

**GitHub → Stores Code**

**Maven → Builds Code**

**Nexus → Stores Build Artifacts**

This is how Maven and Nexus help us manage the build and artifact storage parts of a DevOps pipeline.

---

**DAY 02 COMPLETED — MAVEN & NEXUS**