# Chapter 18: Modules (Java 9+ module system)

> "Before Java 9, your code was like a house with no walls - everything could access everything. Sure, you had packages and access modifiers, but they were suggestions more than rules. The module system (JPMS - Java Platform Module System) adds actual walls with doors. You explicitly say what goes in, what goes out, and what stays private. It's better encapsulation, clearer dependencies, and smaller runtime images. Welcome to modern Java architecture!"

## Why Modules?

Before Java 9, large applications faced challenges:

### The Problems

1. **JAR Hell**: Classpath chaos with conflicting versions
```
myapp.jar
├── commons-lang-2.jar
└── otherlibjar
    └── commons-lang-3.jar  // Which version wins? Nobody knows!
```

2. **No Strong Encapsulation**: Internal APIs were accessible
```java
// You could use internal APIs (sun.*, com.sun.*)
import sun.misc.Unsafe;  // Please don't!
```

3. **Monolithic JDK**: Had to ship entire JDK (even if you only need java.base)

4. **No Explicit Dependencies**: No way to declare "I need this module"

### The Module System Solution

**JPMS** (Java Platform Module System) provides:
- **Strong encapsulation**: Hide internal implementation
- **Explicit dependencies**: Declare what you need
- **Reliable configuration**: Detect missing dependencies at startup
- **Custom runtime images**: Include only needed modules

## Module Basics

A **module** is a group of related packages with:
- A name (e.g., `com.mycompany.myapp`)
- Explicit dependencies (`requires`)
- Exported packages (`exports`)
- Services provided/consumed

### module-info.java

Every module has a `module-info.java` file at its root:

```
my-module/
├── src/
│   ├── module-info.java  ← Module descriptor
│   └── com/
│       └── mycompany/
│           └── myapp/
│               └── Main.java
```

**Basic module-info.java**:

```java
module com.mycompany.myapp {
    // This module requires java.sql
    requires java.sql;

    // Export this package (make it accessible to other modules)
    exports com.mycompany.myapp.api;
}
```

### Module Types

1. **Named Modules**: Have `module-info.java`
2. **Automatic Modules**: Regular JARs on module path (get auto-generated module name)
3. **Unnamed Module**: Code on classpath (legacy code)

## Creating Your First Module

### Step 1: Directory Structure

```
myapp/
├── src/
│   ├── module-info.java
│   └── com/
│       └── example/
│           ├── App.java
│           └── util/
│               └── Helper.java
```

### Step 2: module-info.java

```java
module com.example.myapp {
    // Requires Java's logging module
    requires java.logging;

    // Export the main package (others can use it)
    exports com.example;

    // Don't export util package (internal only)
}
```

### Step 3: Code

```java
// src/com/example/App.java
package com.example;

import java.util.logging.Logger;
import com.example.util.Helper;

public class App {
    private static final Logger logger = Logger.getLogger(App.class.getName());

    public static void main(String[] args) {
        logger.info("Starting application");
        Helper.doSomething();
    }
}
```

```java
// src/com/example/util/Helper.java
package com.example.util;

public class Helper {
    public static void doSomething() {
        System.out.println("Helper doing something");
    }
}
```

### Step 4: Compile and Run

```bash
# Compile
javac -d out/com.example.myapp \
    src/module-info.java \
    src/com/example/*.java \
    src/com/example/util/*.java

# Run
java --module-path out \
    --module com.example.myapp/com.example.App
```

## Module Directives

### requires - Depend on Other Modules

```java
module com.myapp {
    // Simple requirement
    requires java.sql;

    // Transitive requirement (consumers of myapp also get java.logging)
    requires transitive java.logging;

    // Static requirement (optional dependency)
    requires static com.optional.module;
}
```

**Transitive** example:

```java
// Module A
module module.a {
    requires transitive java.sql;
    exports com.a;
}

// Module B
module module.b {
    requires module.a;  // Automatically gets java.sql too!
}
```

### exports - Make Packages Available

```java
module com.myapp {
    // Export to everyone
    exports com.myapp.api;

    // Export only to specific modules (qualified export)
    exports com.myapp.internal to com.myapp.tests, com.myapp.debug;
}
```

### opens - Allow Reflection

```java
module com.myapp {
    // Open package for reflection (frameworks like Hibernate need this)
    opens com.myapp.model;

    // Open to specific modules only
    opens com.myapp.config to com.fasterxml.jackson.databind;
}
```

**Or make entire module open**:

```java
open module com.myapp {
    // All packages are open for reflection
    requires java.sql;
    exports com.myapp.api;
}
```

### uses and provides - Services

Service provider interface pattern:

```java
// Service interface module
module com.myapp.api {
    exports com.myapp.api;
}

// Service interface
package com.myapp.api;

public interface DataService {
    String getData();
}

// Service provider module
module com.myapp.impl {
    requires com.myapp.api;

    provides com.myapp.api.DataService
        with com.myapp.impl.DataServiceImpl;
}

// Implementation
package com.myapp.impl;

import com.myapp.api.DataService;

public class DataServiceImpl implements DataService {
    @Override
    public String getData() {
        return "Data from implementation";
    }
}

// Service consumer module
module com.myapp.client {
    requires com.myapp.api;
    uses com.myapp.api.DataService;
}

// Consumer code
package com.myapp.client;

import com.myapp.api.DataService;
import java.util.ServiceLoader;

public class Client {
    public static void main(String[] args) {
        ServiceLoader<DataService> loader = ServiceLoader.load(DataService.class);

        for (DataService service : loader) {
            System.out.println(service.getData());
        }
    }
}
```

## JDK Modules

Java itself is modularized! Key modules:

```java
module myapp {
    requires java.base;      // Implicit, always available
    requires java.sql;       // JDBC
    requires java.xml;       // XML processing
    requires java.logging;   // Logging
    requires java.desktop;   // AWT/Swing
    requires java.net.http;  // HTTP Client
    requires java.prefs;     // Preferences API
    requires java.management; // JMX
}
```

List all JDK modules:

```bash
java --list-modules
```

Output includes:
```
java.base@17.0.1
java.compiler@17.0.1
java.datatransfer@17.0.1
java.desktop@17.0.1
...
```

Describe a module:

```bash
java --describe-module java.sql
```

## Multi-Module Projects

Real applications have multiple modules:

```
myproject/
├── myapp-api/
│   └── src/
│       ├── module-info.java
│       └── com/myapp/api/
├── myapp-core/
│   └── src/
│       ├── module-info.java
│       └── com/myapp/core/
├── myapp-web/
│   └── src/
│       ├── module-info.java
│       └── com/myapp/web/
└── myapp-main/
    └── src/
        ├── module-info.java
        └── com/myapp/main/
```

**API module**:

```java
module com.myapp.api {
    exports com.myapp.api;
}
```

**Core module**:

```java
module com.myapp.core {
    requires com.myapp.api;

    exports com.myapp.core;

    // Uses API interfaces
    uses com.myapp.api.Service;
}
```

**Web module**:

```java
module com.myapp.web {
    requires com.myapp.api;
    requires com.myapp.core;

    // Provides implementation
    provides com.myapp.api.Service
        with com.myapp.web.ServiceImpl;
}
```

**Main module**:

```java
module com.myapp.main {
    requires com.myapp.core;
    requires com.myapp.web;
}
```

## Maven and Modules

Maven 3.5+ supports modules:

**Project structure**:

```
myapp/
├── pom.xml (parent)
├── myapp-api/
│   ├── pom.xml
│   └── src/main/java/
│       ├── module-info.java
│       └── com/myapp/api/
└── myapp-core/
    ├── pom.xml
    └── src/main/java/
        ├── module-info.java
        └── com/myapp/core/
```

**Parent pom.xml**:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.myapp</groupId>
    <artifactId>myapp-parent</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <modules>
        <module>myapp-api</module>
        <module>myapp-core</module>
    </modules>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>
</project>
```

**Module pom.xml**:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.myapp</groupId>
        <artifactId>myapp-parent</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>myapp-core</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.myapp</groupId>
            <artifactId>myapp-api</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

## Automatic Modules

Legacy JARs without `module-info.java` become **automatic modules**:

```java
module com.myapp {
    // Reference automatic module by JAR name (without version)
    requires commons.lang3;  // From commons-lang3-3.12.0.jar
}
```

**Automatic module name**:
- Derived from JAR filename
- `commons-lang3-3.12.0.jar` → `commons.lang3`
- Or from `Automatic-Module-Name` in MANIFEST.MF

**Creating automatic module name in JAR**:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <configuration>
        <archive>
            <manifestEntries>
                <Automatic-Module-Name>com.mycompany.mylibrary</Automatic-Module-Name>
            </manifestEntries>
        </archive>
    </configuration>
</plugin>
```

## Module Path vs Classpath

### Classpath (old way)

```bash
java -cp lib/*:myapp.jar com.myapp.Main
```

- All classes visible to everyone
- No versioning
- Runtime classpath hell

### Module Path (new way)

```bash
java --module-path mods --module com.myapp/com.myapp.Main
```

- Strong encapsulation
- Explicit dependencies
- Compile-time and runtime checking

### Mixing Both

You can use both:

```bash
java --module-path mods \
     --class-path legacy.jar \
     --module com.myapp/com.myapp.Main
```

Classpath code goes into **unnamed module**.

## Custom Runtime Images with jlink

Create custom JRE with only needed modules:

```bash
# List modules your app uses
jdeps --print-module-deps myapp.jar

# Create custom runtime image
jlink --module-path $JAVA_HOME/jmods:mods \
      --add-modules com.myapp \
      --output myapp-runtime \
      --compress=2 \
      --strip-debug

# Result: Minimal JRE (could be < 50MB!)
```

Run your app with custom runtime:

```bash
myapp-runtime/bin/java --module com.myapp/com.myapp.Main
```

## Migration Strategies

### Bottom-Up Migration

1. **Start with leaf modules** (no dependencies)
2. **Add module-info.java**
3. **Test**
4. **Move up the dependency tree**

### Top-Down Migration

1. **Make your app a module**
2. **Use automatic modules for dependencies**
3. **Gradually modularize dependencies**

### Mixing Modular and Non-Modular

```java
module com.myapp {
    // Modular dependency
    requires com.myapp.api;

    // Automatic module (legacy JAR)
    requires commons.lang3;

    // Can access unnamed module (classpath)
    requires java.base;  // Unnamed module implicitly requires java.base
}
```

## Module Resolution

At startup, Java resolves modules:

```
1. Parse module-info.java
2. Resolve dependencies recursively
3. Check for conflicts
4. Build module graph
5. Verify exports/opens
```

If there's a problem:

```
Error: Module com.myapp requires module com.dependency
    but com.dependency is not found
```

This catches errors at **startup**, not at runtime when a class is first used!

## 🎯 Mini-Project: Modular Library System

Create a modular library management system:

```
library-system/
├── library-api/
├── library-core/
├── library-persistence/
└── library-app/
```

**library-api module**:

```java
// src/module-info.java
module com.library.api {
    exports com.library.api.model;
    exports com.library.api.service;
}

// src/com/library/api/model/Book.java
package com.library.api.model;

public class Book {
    private String isbn;
    private String title;
    private String author;

    // Constructor, getters, setters
    public Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
    }

    public String getIsbn() { return isbn; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }

    @Override
    public String toString() {
        return title + " by " + author + " (" + isbn + ")";
    }
}

// src/com/library/api/service/LibraryService.java
package com.library.api.service;

import com.library.api.model.Book;
import java.util.List;
import java.util.Optional;

public interface LibraryService {
    void addBook(Book book);
    Optional<Book> findByIsbn(String isbn);
    List<Book> findByAuthor(String author);
    List<Book> getAllBooks();
}
```

**library-core module**:

```java
// src/module-info.java
module com.library.core {
    requires com.library.api;
    exports com.library.core;

    provides com.library.api.service.LibraryService
        with com.library.core.LibraryServiceImpl;
}

// src/com/library/core/LibraryServiceImpl.java
package com.library.core;

import com.library.api.model.Book;
import com.library.api.service.LibraryService;
import java.util.*;
import java.util.stream.Collectors;

public class LibraryServiceImpl implements LibraryService {
    private final Map<String, Book> books = new HashMap<>();

    @Override
    public void addBook(Book book) {
        books.put(book.getIsbn(), book);
    }

    @Override
    public Optional<Book> findByIsbn(String isbn) {
        return Optional.ofNullable(books.get(isbn));
    }

    @Override
    public List<Book> findByAuthor(String author) {
        return books.values().stream()
            .filter(book -> book.getAuthor().equalsIgnoreCase(author))
            .collect(Collectors.toList());
    }

    @Override
    public List<Book> getAllBooks() {
        return new ArrayList<>(books.values());
    }
}
```

**library-app module**:

```java
// src/module-info.java
module com.library.app {
    requires com.library.api;
    requires com.library.core;

    uses com.library.api.service.LibraryService;
}

// src/com/library/app/Main.java
package com.library.app;

import com.library.api.model.Book;
import com.library.api.service.LibraryService;
import java.util.ServiceLoader;

public class Main {
    public static void main(String[] args) {
        // Load service
        ServiceLoader<LibraryService> loader = ServiceLoader.load(LibraryService.class);
        LibraryService library = loader.findFirst()
            .orElseThrow(() -> new RuntimeException("No LibraryService found"));

        // Add books
        library.addBook(new Book("978-0134685991", "Effective Java", "Joshua Bloch"));
        library.addBook(new Book("978-0132350884", "Clean Code", "Robert Martin"));
        library.addBook(new Book("978-0596009205", "Head First Java", "Kathy Sierra"));

        // Find books
        System.out.println("All books:");
        library.getAllBooks().forEach(System.out::println);

        System.out.println("\nBooks by Kathy Sierra:");
        library.findByAuthor("Kathy Sierra").forEach(System.out::println);
    }
}
```

**Build and run**:

```bash
# Compile all modules
javac -d out/library-api \
    library-api/src/module-info.java \
    library-api/src/com/library/api/**/*.java

javac -d out/library-core \
    --module-path out \
    library-core/src/module-info.java \
    library-core/src/com/library/core/**/*.java

javac -d out/library-app \
    --module-path out \
    library-app/src/module-info.java \
    library-app/src/com/library/app/**/*.java

# Run
java --module-path out \
    --module com.library.app/com.library.app.Main
```

## Common Pitfalls

### Pitfall #1: Circular Dependencies

```java
// Module A
module module.a {
    requires module.b;  // A requires B
}

// Module B
module module.b {
    requires module.a;  // B requires A - ERROR!
}
```

**Solution**: Refactor to break the cycle (extract common code to third module)

### Pitfall #2: Not Exporting Packages

```java
module com.myapp {
    // Forgot to export!
    // exports com.myapp.api;
}

// Other modules can't access com.myapp.api
```

### Pitfall #3: Split Packages

```java
// Module A
module module.a {
    exports com.shared;  // Package com.shared
}

// Module B
module module.b {
    exports com.shared;  // Same package! ERROR!
}
```

A package can only exist in one module!

### Pitfall #4: Reflection without opens

```java
// Module without opens
module com.myapp {
    exports com.myapp.api;
    // Need: opens com.myapp.model;
}

// Framework trying to use reflection
Field field = SomeClass.getDeclaredField("privateField");
field.setAccessible(true);  // ERROR! Module not open
```

## What We Learned

In this chapter, we:

- ✅ Understood why Java needed modules
- ✅ Created modules with module-info.java
- ✅ Used requires, exports, opens, provides/uses
- ✅ Built multi-module projects
- ✅ Worked with automatic modules
- ✅ Created custom runtime images with jlink
- ✅ Migrated legacy code to modules

## Up Next

In **Chapter 19: JUnit and Testing**, we'll learn to write effective tests for our code. Because untested code is broken code waiting to happen!

## 💡 Pro Tips

1. **Start with requires and exports**: Don't over-engineer with services initially
2. **Use jdeps**: Analyze dependencies before modularizing
3. **Test incrementally**: Modularize one component at a time
4. **Document module purpose**: In module-info.java comments
5. **Create thin API modules**: Separate API from implementation

## 📚 Further Reading

- **Module System Tutorial**: https://openjdk.org/projects/jigsaw/quick-start
- **Migration Guide**: https://docs.oracle.com/javase/9/migrate/
- **Understanding JPMS**: https://www.baeldung.com/java-9-modularity

---

**Next Chapter**: [Chapter 19: JUnit and Testing (write code that works) →](chapter-19-junit-testing.md)

**Previous Chapter**: [← Chapter 17: Annotations and Reflection](chapter-17-annotations-reflection.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
