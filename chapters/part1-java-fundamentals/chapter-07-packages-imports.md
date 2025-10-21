# Chapter 7: Packages and Imports (organizing your code like a pro)

> "Packages are like folders for your code. Except instead of organizing cat photos, you're organizing classes. And instead of slashes, you use dots. And instead of 'My Documents/Photos/Cats', you get 'com.mycompany.project.cats'. Yep, totally like folders."

## What Are Packages?

**Packages** are Java's way of organizing classes into namespaces. They serve several purposes:

1. **Organization**: Group related classes together
2. **Namespace management**: Avoid naming conflicts
3. **Access control**: Package-private visibility
4. **Distribution**: Bundle related classes for reuse

Every class in Java belongs to a package. If you don't specify one, it goes into the unnamed "default package" (which you should avoid in real projects).

### Package Declaration

The package declaration goes at the very top of your `.java` file:

```java
package com.learningjava.animals;

public class Dog {
    // Class implementation
}
```

This means:
- The class `Dog` belongs to the package `com.learningjava.animals`
- The fully qualified name is `com.learningjava.animals.Dog`
- The file must be in the directory `com/learningjava/animals/`

### Package Naming Conventions

By convention, packages use reverse domain names to ensure global uniqueness:

```
com.company.project.module
└── └──────── └─────── └──────
    │         │        └─ Specific module/feature
    │         └────────── Project name
    └──────────────────── Reversed domain (com.company)
```

**Examples**:
- `com.google.gson` - Google's Gson library
- `org.apache.commons.lang` - Apache Commons Lang
- `com.learningjava.netbeans.plugins` - Our hypothetical NetBeans plugin

**Rules**:
- All lowercase (convention, not enforced)
- Separate words with dots, not underscores
- Avoid Java keywords as package names

## Directory Structure

Packages mirror the directory structure:

```
src/
└── com/
    └── learningjava/
        └── animals/
            ├── Dog.java
            ├── Cat.java
            └── Bird.java
        └── vehicles/
            ├── Car.java
            └── Motorcycle.java
```

Each `.java` file declares its package at the top:

```java
// com/learningjava/animals/Dog.java
package com.learningjava.animals;

public class Dog {
    public void bark() {
        System.out.println("Woof!");
    }
}
```

```java
// com/learningjava/animals/Cat.java
package com.learningjava.animals;

public class Cat {
    public void meow() {
        System.out.println("Meow!");
    }
}
```

## Importing Classes

To use a class from another package, you either use its fully qualified name or import it.

### Fully Qualified Names

```java
package com.learningjava.demo;

public class Demo {
    public static void main(String[] args) {
        // Use fully qualified name
        com.learningjava.animals.Dog dog = new com.learningjava.animals.Dog();
        dog.bark();
    }
}
```

This gets verbose quickly!

### Import Statements

Import the class to use its simple name:

```java
package com.learningjava.demo;

import com.learningjava.animals.Dog;
import com.learningjava.animals.Cat;

public class Demo {
    public static void main(String[] args) {
        Dog dog = new Dog();  // Much cleaner!
        Cat cat = new Cat();
        dog.bark();
        cat.meow();
    }
}
```

### Wildcard Imports

Import all classes from a package:

```java
import com.learningjava.animals.*;

public class Demo {
    public static void main(String[] args) {
        Dog dog = new Dog();
        Cat cat = new Cat();
        Bird bird = new Bird();  // All imported!
    }
}
```

**Note**: `*` imports all *classes* from the package, not subpackages.

```java
import com.learningjava.*;  // Only imports classes in com.learningjava
                             // NOT classes in com.learningjava.animals
```

**Controversy**: Some argue wildcard imports reduce clarity. Others say it's fine for well-known packages. NetBeans and most IDEs manage imports for you anyway.

## Static Imports

Import static members (methods, fields, constants) directly:

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
import static java.lang.Math.pow;

public class MathDemo {
    public static void main(String[] args) {
        double radius = 5.0;

        // Without static import:
        // double circumference = 2 * Math.PI * radius;

        // With static import:
        double circumference = 2 * PI * radius;
        double area = PI * pow(radius, 2);

        System.out.println("Circumference: " + circumference);
        System.out.println("Area: " + area);
    }
}
```

**Wildcard static imports**:

```java
import static java.lang.Math.*;

public class MathDemo {
    public static void main(String[] args) {
        System.out.println(sqrt(16));    // 4.0
        System.out.println(abs(-10));    // 10
        System.out.println(max(5, 10));  // 10
    }
}
```

**Best Practice**: Use static imports sparingly. They can make code less clear about where methods come from.

## Package-Private Access

Members without an access modifier are **package-private** (also called "default access"):

```java
package com.learningjava.animals;

class Helper {  // Package-private class
    void helpMethod() {  // Package-private method
        System.out.println("Helping!");
    }
}
```

```java
package com.learningjava.animals;

public class Dog {
    String name;  // Package-private field

    void internalMethod() {  // Package-private method
        Helper helper = new Helper();  // OK - same package
        helper.helpMethod();
    }
}
```

```java
package com.learningjava.vehicles;

public class Car {
    public void test() {
        com.learningjava.animals.Helper helper = new Helper();  // Error! Can't access package-private class
    }
}
```

Package-private is useful for:
- Helper classes that shouldn't be used outside the package
- Implementation details you want to hide

## Common Standard Packages

Java comes with tons of built-in packages:

### java.lang (Automatic Import)

The only package imported automatically:

```java
// Don't need to import these:
String text = "hello";      // java.lang.String
System.out.println(text);   // java.lang.System
Math.sqrt(16);              // java.lang.Math
Integer.parseInt("42");     // java.lang.Integer
```

### java.util (Collections, Utilities)

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Scanner;
import java.util.Random;

ArrayList<String> list = new ArrayList<>();
HashMap<String, Integer> map = new HashMap<>();
Scanner scanner = new Scanner(System.in);
Random random = new Random();
```

### java.io (Input/Output)

```java
import java.io.File;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
```

### java.nio (New I/O)

```java
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
```

### java.time (Date/Time API)

```java
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
```

### java.net (Networking)

```java
import java.net.URL;
import java.net.HttpURLConnection;
import java.net.URI;
```

## Creating Your Own Package Structure

Let's create a mini project with proper package organization:

```
src/
└── com/
    └── learningjava/
        └── library/
            ├── model/
            │   ├── Book.java
            │   ├── Author.java
            │   └── Member.java
            ├── service/
            │   ├── LibraryService.java
            │   └── LoanService.java
            └── Main.java
```

**Model Classes**:

```java
// com/learningjava/library/model/Book.java
package com.learningjava.library.model;

public class Book {
    private String isbn;
    private String title;
    private Author author;

    public Book(String isbn, String title, Author author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
    }

    // Getters
    public String getIsbn() { return isbn; }
    public String getTitle() { return title; }
    public Author getAuthor() { return author; }
}
```

```java
// com/learningjava/library/model/Author.java
package com.learningjava.library.model;

public class Author {
    private String name;

    public Author(String name) {
        this.name = name;
    }

    public String getName() { return name; }
}
```

**Service Classes**:

```java
// com/learningjava/library/service/LibraryService.java
package com.learningjava.library.service;

import com.learningjava.library.model.Book;
import com.learningjava.library.model.Author;
import java.util.ArrayList;
import java.util.List;

public class LibraryService {
    private List<Book> books = new ArrayList<>();

    public void addBook(Book book) {
        books.add(book);
    }

    public List<Book> getAllBooks() {
        return new ArrayList<>(books);  // Return copy
    }

    public Book findByIsbn(String isbn) {
        return books.stream()
                   .filter(b -> b.getIsbn().equals(isbn))
                   .findFirst()
                   .orElse(null);
    }
}
```

**Main Class**:

```java
// com/learningjava/library/Main.java
package com.learningjava.library;

import com.learningjava.library.model.Author;
import com.learningjava.library.model.Book;
import com.learningjava.library.service.LibraryService;

public class Main {
    public static void main(String[] args) {
        LibraryService library = new LibraryService();

        Author author1 = new Author("Joshua Bloch");
        Author author2 = new Author("Robert Martin");

        library.addBook(new Book("978-0134685991", "Effective Java", author1));
        library.addBook(new Book("978-0132350884", "Clean Code", author2));

        for (Book book : library.getAllBooks()) {
            System.out.println(book.getTitle() + " by " + book.getAuthor().getName());
        }
    }
}
```

## JAR Files: Packaging for Distribution

**JAR** (Java Archive) files bundle compiled classes and resources for distribution:

```bash
# Create a JAR file
jar cvf mylibrary.jar com/

# Create a JAR with a manifest (for executable JARs)
jar cvfe myapp.jar com.learningjava.Main com/

# Run a JAR
java -jar myapp.jar
```

NetBeans makes this easy - just right-click your project and choose "Clean and Build". The JAR appears in the `target/` or `dist/` directory.

## Module System (Java 9+)

Java 9 introduced the **module system** for better encapsulation and dependency management. We'll cover this in depth in Chapter 18, but here's a preview:

A module is a group of packages with explicit dependencies:

```java
// module-info.java
module com.learningjava.library {
    requires java.sql;
    exports com.learningjava.library.model;
    exports com.learningjava.library.service;
}
```

This declares:
- Module name: `com.learningjava.library`
- Depends on: `java.sql` module
- Exports: `model` and `service` packages (others are private to the module)

## NetBeans and Package Management

NetBeans makes packages easy:

### Creating a Package

1. Right-click "Source Packages"
2. New → Java Package
3. Enter package name (e.g., `com.learningjava.utils`)
4. Click Finish

### Creating a Class in a Package

1. Right-click the package
2. New → Java Class
3. NetBeans automatically adds the package declaration

### Organizing Imports

- **Ctrl+Shift+I** (or Cmd+Shift+I on Mac): Fix imports
- NetBeans automatically adds missing imports and removes unused ones
- Configurable in Tools → Options → Editor → On Save → Organize imports

### Refactoring Packages

1. Right-click a package
2. Refactor → Rename/Move
3. NetBeans updates all references automatically

## 🎯 Mini-Project: E-commerce Package Structure

Create a small e-commerce system with proper package organization.

**Requirements**:

Create packages for:
1. `com.learningjava.ecommerce.model` - `Product`, `Customer`, `Order`
2. `com.learningjava.ecommerce.service` - `ProductService`, `OrderService`
3. `com.learningjava.ecommerce.util` - `PriceCalculator` (static methods)
4. `com.learningjava.ecommerce` - `Main` class

**Template**:

```java
// Product.java
package com.learningjava.ecommerce.model;

public class Product {
    private String id;
    private String name;
    private double price;

    // Constructor and getters
}

// ProductService.java
package com.learningjava.ecommerce.service;

import com.learningjava.ecommerce.model.Product;
import java.util.*;

public class ProductService {
    private Map<String, Product> products = new HashMap<>();

    public void addProduct(Product product) { /* ... */ }
    public Product getProduct(String id) { /* ... */ }
}

// PriceCalculator.java
package com.learningjava.ecommerce.util;

public class PriceCalculator {
    public static double calculateTax(double price, double taxRate) {
        return price * taxRate;
    }

    public static double applyDiscount(double price, double discountPercent) {
        return price * (1 - discountPercent / 100);
    }
}

// Main.java
package com.learningjava.ecommerce;

import com.learningjava.ecommerce.model.*;
import com.learningjava.ecommerce.service.*;
import static com.learningjava.ecommerce.util.PriceCalculator.*;

public class Main {
    public static void main(String[] args) {
        // Use your classes here
    }
}
```

## Common Pitfalls

### Pitfall #1: Package and Directory Mismatch

```java
// File is in: com/learningjava/animals/Dog.java
package com.learningjava.pets;  // WRONG! Doesn't match directory

public class Dog {
}
```

The package declaration must match the directory structure.

### Pitfall #2: Circular Dependencies

```java
// package com.example.a
import com.example.b.ClassB;

public class ClassA {
    ClassB b;
}

// package com.example.b
import com.example.a.ClassA;

public class ClassB {
    ClassA a;
}
```

While not illegal, circular package dependencies indicate poor design. Consider refactoring.

### Pitfall #3: Default Package

```java
// No package declaration - goes into default package
public class MyClass {  // Avoid this!
}
```

**Never use the default package** in real projects:
- Can't import classes from the default package
- Causes issues with modules
- Poor organization

### Pitfall #4: Overusing Static Imports

```java
import static java.util.Arrays.*;
import static java.util.Collections.*;
import static java.lang.Math.*;

// Now good luck figuring out where sort() comes from!
sort(array);
```

Static imports can make code harder to understand. Use them sparingly.

## What We Learned

In this chapter, we:

- ✅ Organized code into packages
- ✅ Used import statements effectively
- ✅ Understood package-private access
- ✅ Explored common Java packages
- ✅ Created multi-package projects
- ✅ Learned about JAR files and modules

## Up Next

In **Chapter 8: Exception Handling**, we'll learn how to handle errors gracefully using try-catch blocks, create custom exceptions, and write robust code that doesn't crash when things go wrong.

## 💡 Pro Tips

1. **Follow package naming conventions**: Reverse domain name, all lowercase
2. **Keep packages focused**: Each package should have a clear purpose
3. **Use meaningful names**: `service`, `model`, `util`, `controller`, etc.
4. **Let your IDE manage imports**: Ctrl+Shift+I in NetBeans

## 📚 Further Reading

- **Packages Tutorial**: https://docs.oracle.com/javase/tutorial/java/package/index.html
- **Module System**: https://openjdk.org/projects/jigsaw/quick-start
- **JAR File Specification**: https://docs.oracle.com/javase/tutorial/deployment/jar/index.html

---

**Next Chapter**: [Chapter 8: Exception Handling (because things go wrong) →](chapter-08-exception-handling.md)

**Previous Chapter**: [← Chapter 6: Interfaces and Abstract Classes](chapter-06-interfaces-abstract-classes.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
