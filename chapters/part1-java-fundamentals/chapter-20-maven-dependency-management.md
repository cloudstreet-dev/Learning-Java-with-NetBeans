# Chapter 20: Maven and Dependency Management (build automation the Apache way)

> "Maven is like having a really organized project manager who insists everything has its place. Your source code goes here, your tests go there, your configuration files go over there. And dependencies? Maven downloads them, manages their versions, handles their transitive dependencies, and makes sure everything plays nicely together. Sure, the XML can be verbose, but once you get the hang of it, you'll never want to manage JAR files manually again."

## Why Maven?

Before build tools, Java projects were chaos:

**The bad old days**:
```
myproject/
├── lib/
│   ├── commons-lang-2.4.jar
│   ├── some-library.jar
│   ├── another-library-with-dependencies.jar
│   ├── wait-what-version-is-this.jar
│   └── ... (hundreds of JARs)
├── src/
└── build.sh  # "Works on my machine!"
```

**Problems**:
- Manual dependency management
- Version conflicts
- "Works on my machine" syndrome
- No standard project structure
- Complex build scripts

**Maven's solution**:
- **Convention over configuration**: Standard project layout
- **Declarative builds**: Say what you want, not how to do it
- **Dependency management**: Automatic download and version resolution
- **Plugin ecosystem**: Compile, test, package, deploy, etc.
- **Repository system**: Central repository of libraries

## Installing Maven

**Check if installed**:
```bash
mvn -version
```

**Install**:
- **macOS**: `brew install maven`
- **Linux**: `sudo apt install maven` or `sudo yum install maven`
- **Windows**: Download from https://maven.apache.org/ and add to PATH
- **NetBeans**: Comes bundled!

**Verify**:
```bash
mvn -version
# Should show Maven version, Java version, and paths
```

## Project Structure

Maven enforces a standard structure:

```
myproject/
├── pom.xml                 # Project Object Model (build configuration)
├── src/
│   ├── main/
│   │   ├── java/           # Application source code
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── App.java
│   │   ├── resources/      # Application resources (config, properties)
│   │   │   └── application.properties
│   │   └── webapp/         # Web application files (if applicable)
│   │       └── WEB-INF/
│   └── test/
│       ├── java/           # Test source code
│       │   └── com/
│       │       └── example/
│       │           └── AppTest.java
│       └── resources/      # Test resources
├── target/                 # Build output (generated)
│   ├── classes/
│   ├── test-classes/
│   └── myproject-1.0.jar
└── .gitignore
```

**Benefits**:
- Everyone knows where things are
- IDEs understand it automatically
- Tools work out of the box

## The POM File

**pom.xml** (Project Object Model) is the heart of Maven:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <!-- Project Coordinates -->
    <groupId>com.example</groupId>
    <artifactId>myproject</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- Project Metadata -->
    <name>My Project</name>
    <description>A sample Maven project</description>
    <url>https://example.com</url>

    <!-- Properties -->
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <!-- Dependencies -->
    <dependencies>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.12.0</version>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.9.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <!-- Build Configuration -->
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.10.1</version>
            </plugin>
        </plugins>
    </build>
</project>
```

### Project Coordinates

**GAV** (GroupId-ArtifactId-Version) uniquely identifies your project:

```xml
<groupId>com.example</groupId>        <!-- Organization/company -->
<artifactId>myproject</artifactId>    <!-- Project name -->
<version>1.0-SNAPSHOT</version>       <!-- Version -->
```

**Conventions**:
- `groupId`: Reverse domain name (com.mycompany, org.apache)
- `artifactId`: Project name (lowercase, hyphen-separated)
- `version`: Semantic versioning (MAJOR.MINOR.PATCH)
  - `-SNAPSHOT`: Development version (not stable)
  - No suffix: Release version

### Packaging

```xml
<packaging>jar</packaging>  <!-- Default -->
<!-- Other options: war, ear, pom, maven-plugin -->
```

## Creating a Maven Project

### From Command Line

```bash
mvn archetype:generate \
    -DgroupId=com.example \
    -DartifactId=myproject \
    -DarchetypeArtifactId=maven-archetype-quickstart \
    -DarchetypeVersion=1.4 \
    -DinteractiveMode=false

cd myproject
```

### From NetBeans

1. File → New Project
2. Maven → Java Application
3. Set Group ID, Artifact ID, Version
4. Click Finish

Project created with proper structure!

## Build Lifecycle

Maven has three built-in lifecycles:

### 1. Default Lifecycle (Build)

```
validate → compile → test → package → verify → install → deploy
```

**Phases**:
- `validate`: Check project is correct
- `compile`: Compile source code
- `test`: Run unit tests
- `package`: Package compiled code (JAR/WAR)
- `verify`: Run integration tests
- `install`: Install package to local repository
- `deploy`: Deploy to remote repository

**Run a phase**:
```bash
mvn compile  # Compiles code (and runs all previous phases)
mvn test     # Compiles, then tests
mvn package  # Compiles, tests, then packages
mvn install  # Compiles, tests, packages, then installs locally
```

### 2. Clean Lifecycle

```bash
mvn clean  # Deletes target/ directory
```

### 3. Site Lifecycle

```bash
mvn site  # Generates project documentation
```

### Common Commands

```bash
# Clean and compile
mvn clean compile

# Clean and package
mvn clean package

# Clean, test, and install
mvn clean install

# Skip tests (not recommended!)
mvn clean install -DskipTests

# Run specific test
mvn test -Dtest=MyTest

# Verbose output
mvn clean install -X
```

## Dependencies

### Adding Dependencies

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.12.0</version>
    </dependency>
</dependencies>
```

**Finding dependencies**: Search on https://search.maven.org/

### Dependency Scopes

```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.13.2</version>
    <scope>test</scope>  <!-- Scope -->
</dependency>
```

**Scopes**:

| Scope | Available When | Transitive | Example Use Case |
|-------|---------------|------------|------------------|
| `compile` | Everywhere | Yes | Main dependencies (default) |
| `test` | Test only | No | JUnit, Mockito |
| `provided` | Compile & test, not runtime | No | Servlet API (provided by server) |
| `runtime` | Runtime & test, not compile | Yes | JDBC drivers |
| `system` | Like provided, explicit path | No | Non-Maven JARs (avoid!) |
| `import` | Dependency management only | N/A | BOM imports |

**Examples**:

```xml
<!-- Available everywhere -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
    <version>3.12.0</version>
    <scope>compile</scope>  <!-- Or omit (it's default) -->
</dependency>

<!-- Test only -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.0</version>
    <scope>test</scope>
</dependency>

<!-- Provided by runtime environment -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>

<!-- Runtime only (not needed for compilation) -->
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.30</version>
    <scope>runtime</scope>
</dependency>
```

### Transitive Dependencies

Maven automatically resolves transitive dependencies:

```
Your Project
└── commons-dbcp (dependency)
    └── commons-pool (transitive dependency)
        └── commons-logging (transitive dependency)
```

You only declare `commons-dbcp`, Maven gets the rest!

**View dependency tree**:
```bash
mvn dependency:tree
```

Output:
```
[INFO] com.example:myproject:jar:1.0-SNAPSHOT
[INFO] +- org.apache.commons:commons-dbcp2:jar:2.9.0:compile
[INFO] |  +- org.apache.commons:commons-pool2:jar:2.11.1:compile
[INFO] |  \- commons-logging:commons-logging:jar:1.2:compile
[INFO] \- org.junit.jupiter:junit-jupiter:jar:5.9.0:test
```

### Excluding Transitive Dependencies

Sometimes you need to exclude a transitive dependency:

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>5.3.23</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

### Dependency Management

Centralize version management:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>2.7.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- No version specified - uses version from dependencyManagement -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

## Multi-Module Projects

Large projects are organized as multiple modules:

```
parent-project/
├── pom.xml                 # Parent POM
├── module-api/
│   ├── pom.xml
│   └── src/
├── module-core/
│   ├── pom.xml
│   └── src/
└── module-web/
    ├── pom.xml
    └── src/
```

**Parent POM**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>parent-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>  <!-- Important! -->

    <modules>
        <module>module-api</module>
        <module>module-core</module>
        <module>module-web</module>
    </modules>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <junit.version>5.9.0</junit.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit.jupiter</groupId>
                <artifactId>junit-jupiter</artifactId>
                <version>${junit.version}</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

**Child Module POM** (module-core/pom.xml):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>

    <artifactId>module-core</artifactId>

    <dependencies>
        <!-- Depend on sibling module -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>module-api</artifactId>
            <version>${project.version}</version>
        </dependency>

        <!-- Inherit version from parent's dependencyManagement -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

**Build all modules**:
```bash
cd parent-project
mvn clean install
```

Maven builds modules in correct order based on dependencies!

## Plugins

Plugins extend Maven's functionality:

### Compiler Plugin

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.10.1</version>
            <configuration>
                <source>17</source>
                <target>17</target>
                <compilerArgs>
                    <arg>-parameters</arg>
                </compilerArgs>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Surefire Plugin (Tests)

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>2.22.2</version>
    <configuration>
        <includes>
            <include>**/*Test.java</include>
            <include>**/*Tests.java</include>
        </includes>
    </configuration>
</plugin>
```

### JAR Plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.3.0</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.example.Main</mainClass>
                <addClasspath>true</addClasspath>
            </manifest>
        </archive>
    </configuration>
</plugin>
```

### Shade Plugin (Fat JAR)

Create executable JAR with all dependencies:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.4.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.example.Main</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Build:
```bash
mvn clean package
java -jar target/myproject-1.0-SNAPSHOT.jar
```

### Exec Plugin (Run Application)

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>exec-maven-plugin</artifactId>
    <version>3.1.0</version>
    <configuration>
        <mainClass>com.example.Main</mainClass>
    </configuration>
</plugin>
```

Run:
```bash
mvn exec:java
```

## Profiles

Different configurations for different environments:

```xml
<profiles>
    <profile>
        <id>development</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env>dev</env>
            <database.url>jdbc:mysql://localhost:3306/devdb</database.url>
        </properties>
    </profile>

    <profile>
        <id>production</id>
        <properties>
            <env>prod</env>
            <database.url>jdbc:mysql://prod-server:3306/proddb</database.url>
        </properties>
        <build>
            <plugins>
                <!-- Production-specific plugins -->
            </plugins>
        </build>
    </profile>

    <profile>
        <id>windows</id>
        <activation>
            <os>
                <family>windows</family>
            </os>
        </activation>
        <properties>
            <script.extension>.bat</script.extension>
        </properties>
    </profile>
</profiles>
```

**Activate profile**:
```bash
mvn clean package -Pproduction
```

**List active profiles**:
```bash
mvn help:active-profiles
```

## Properties

Centralize values:

```xml
<properties>
    <!-- Java version -->
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>

    <!-- Encoding -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

    <!-- Dependency versions -->
    <spring.version>5.3.23</spring.version>
    <junit.version>5.9.0</junit.version>

    <!-- Custom properties -->
    <app.name>My Application</app.name>
    <app.version>${project.version}</app.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

**Built-in properties**:
- `${project.version}` - Project version
- `${project.artifactId}` - Artifact ID
- `${project.build.directory}` - target/ directory
- `${maven.build.timestamp}` - Build timestamp

## Repositories

### Maven Central

Default repository:https://repo.maven.apache.org/maven2/

Maven searches here automatically.

### Adding Custom Repositories

```xml
<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
</repositories>
```

### Local Repository

Maven caches downloaded dependencies locally:

**Location**: `~/.m2/repository/`

```
~/.m2/repository/
└── org/
    └── apache/
        └── commons/
            └── commons-lang3/
                └── 3.12.0/
                    ├── commons-lang3-3.12.0.jar
                    ├── commons-lang3-3.12.0.pom
                    └── ...
```

**Clear local cache**:
```bash
rm -rf ~/.m2/repository
```

### Installing to Local Repository

```bash
mvn install
```

Now other local projects can depend on it!

## Useful Maven Commands

```bash
# Clean build output
mvn clean

# Compile
mvn compile

# Test
mvn test

# Package
mvn package

# Install to local repository
mvn install

# Deploy to remote repository
mvn deploy

# Generate project site
mvn site

# Display dependency tree
mvn dependency:tree

# Display effective POM
mvn help:effective-pom

# Display active profiles
mvn help:active-profiles

# Analyze dependencies
mvn dependency:analyze

# Update dependencies
mvn versions:display-dependency-updates

# Skip tests
mvn clean install -DskipTests

# Offline mode (use only local repository)
mvn clean install -o

# Run single test
mvn test -Dtest=MyTest#testMethod

# Debug Maven
mvn clean install -X

# Quiet output
mvn clean install -q
```

## 🎯 Mini-Project: Multi-Module Maven Project

Create a complete multi-module project:

```
library-system/
├── pom.xml
├── library-api/
├── library-core/
├── library-persistence/
└── library-web/
```

**Parent POM** (library-system/pom.xml):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>library-system</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>library-api</module>
        <module>library-core</module>
        <module>library-persistence</module>
        <module>library-web</module>
    </modules>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <!-- Dependency versions -->
        <junit.version>5.9.0</junit.version>
        <slf4j.version>2.0.3</slf4j.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- JUnit -->
            <dependency>
                <groupId>org.junit.jupiter</groupId>
                <artifactId>junit-jupiter</artifactId>
                <version>${junit.version}</version>
                <scope>test</scope>
            </dependency>

            <!-- Logging -->
            <dependency>
                <groupId>org.slf4j</groupId>
                <artifactId>slf4j-api</artifactId>
                <version>${slf4j.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.10.1</version>
                </plugin>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>2.22.2</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
```

**API Module** (library-api/pom.xml):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>library-system</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>

    <artifactId>library-api</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

**Core Module** (library-core/pom.xml):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>library-system</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>

    <artifactId>library-core</artifactId>

    <dependencies>
        <!-- Depend on API module -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>library-api</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

**Build all**:
```bash
cd library-system
mvn clean install
```

## Common Pitfalls

### Pitfall #1: Dependency Conflicts

```bash
mvn dependency:tree
```

Look for `[WARNING] Conflict` messages.

**Solution**: Use exclusions or `dependencyManagement`.

### Pitfall #2: SNAPSHOT Dependencies in Production

```xml
<!-- Bad for production! -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>unstable-lib</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

SNAPSHOTs can change - use release versions in production.

### Pitfall #3: Not Using Properties

```xml
<!-- Bad: Duplicated version -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-core</artifactId>
    <version>5.3.23</version>
</dependency>
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-web</artifactId>
    <version>5.3.23</version>  <!-- Duplicated! -->
</dependency>

<!-- Good: Use property -->
<properties>
    <spring.version>5.3.23</spring.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

### Pitfall #4: Building Module Instead of Parent

```bash
# Bad: In library-core/
mvn clean install  # Doesn't build dependencies!

# Good: In library-system/
mvn clean install  # Builds all modules in order
```

## What We Learned

In this chapter, we:

- ✅ Understood Maven's purpose and benefits
- ✅ Created Maven projects with standard structure
- ✅ Managed dependencies and versions
- ✅ Built multi-module projects
- ✅ Used Maven plugins
- ✅ Worked with profiles and properties
- ✅ Mastered the Maven build lifecycle

## Up Next

In **Chapter 21: Logging**, we'll learn proper logging practices with SLF4J and Logback. Because `System.out.println()` is not production-ready!

## 💡 Pro Tips

1. **Use dependencyManagement**: Centralize versions in parent POM
2. **Check for updates**: `mvn versions:display-dependency-updates`
3. **Analyze dependencies**: `mvn dependency:analyze` finds unused deps
4. **Use properties**: Never hardcode versions
5. **Build from parent**: Always build multi-module projects from parent

## 📚 Further Reading

- **Maven Documentation**: https://maven.apache.org/guides/
- **Maven by Example**: https://books.sonatype.com/mvnex-book/reference/
- **Search Maven Central**: https://search.maven.org/

---

**Next Chapter**: [Chapter 21: Logging (System.out.println is not a strategy) →](chapter-21-logging.md)

**Previous Chapter**: [← Chapter 19: JUnit and Testing](chapter-19-junit-testing.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
