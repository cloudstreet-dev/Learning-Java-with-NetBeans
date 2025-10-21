# Chapter 4: Methods, Classes, and Objects (OOP: The Java Way)

> "Object-oriented programming is like building with LEGO blocks. Each block (object) has specific properties and capabilities, and you combine them to build something awesome. Except in Java, you have to write an instruction manual for each block first."

## Welcome to Object-Oriented Programming

Java is an object-oriented language. Not "supports OOP" or "can do OOP if you want" - it **is** OOP. Everything in Java (except those eight primitive types) is an object. Your code lives in classes. Your data lives in objects. Even the `main` method you've been writing lives inside a class.

If you're coming from a procedural language, this might feel weird at first. But stick with it - OOP is powerful, and Java does it well.

## What Is a Class?

Think of a class as a blueprint or template. It defines:
- **What data** an object can hold (fields/attributes)
- **What actions** an object can perform (methods)

Then you create objects (instances) from that blueprint.

### Your First Class

Let's create a simple `Person` class:

```java
package com.learningjava;

public class Person {
    // Fields (instance variables)
    String name;
    int age;
    String email;

    // Method to introduce the person
    void introduce() {
        System.out.println("Hi, I'm " + name + " and I'm " + age + " years old.");
    }

    // Method with parameters
    void sendEmail(String message) {
        System.out.println("Sending email to " + email + ": " + message);
    }

    // Method that returns a value
    boolean isAdult() {
        return age >= 18;
    }
}
```

### Creating and Using Objects

Now let's use our `Person` class:

```java
package com.learningjava;

public class PersonDemo {
    public static void main(String[] args) {
        // Create a Person object
        Person alice = new Person();

        // Set the fields
        alice.name = "Alice";
        alice.age = 30;
        alice.email = "alice@example.com";

        // Call methods
        alice.introduce();  // Hi, I'm Alice and I'm 30 years old.
        alice.sendEmail("Hello there!");

        if (alice.isAdult()) {
            System.out.println(alice.name + " is an adult");
        }

        // Create another Person
        Person bob = new Person();
        bob.name = "Bob";
        bob.age = 17;
        bob.email = "bob@example.com";

        bob.introduce();  // Hi, I'm Bob and I'm 17 years old.

        if (!bob.isAdult()) {
            System.out.println(bob.name + " is a minor");
        }
    }
}
```

### Understanding Objects

Each `Person` object has its own copy of the fields (`name`, `age`, `email`). Changing `alice.name` doesn't affect `bob.name`. They're separate objects created from the same blueprint.

The `new` keyword:
1. Allocates memory for the object
2. Initializes the object
3. Returns a reference to the object

## Constructors: Initialize Your Objects

Setting fields manually (like `alice.name = "Alice"`) gets tedious. **Constructors** let you initialize objects when you create them:

```java
package com.learningjava;

public class Person {
    String name;
    int age;
    String email;

    // Constructor
    public Person(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }

    void introduce() {
        System.out.println("Hi, I'm " + name + " and I'm " + age + " years old.");
    }

    boolean isAdult() {
        return age >= 18;
    }
}
```

Now you can create objects like this:

```java
Person alice = new Person("Alice", 30, "alice@example.com");
Person bob = new Person("Bob", 17, "bob@example.com");

alice.introduce();  // Hi, I'm Alice and I'm 30 years old.
bob.introduce();    // Hi, I'm Bob and I'm 17 years old.
```

Much cleaner!

### The `this` Keyword

Notice `this.name = name` in the constructor? `this` refers to the current object. It's necessary when parameter names shadow field names:

```java
public Person(String name, int age, String email) {
    this.name = name;  // this.name is the field, name is the parameter
    this.age = age;
    this.email = email;
}
```

Without `this`, you'd be assigning the parameter to itself (which does nothing):

```java
public Person(String name, int age, String email) {
    name = name;  // Wrong! Parameter = parameter
    age = age;    // Does nothing useful
    email = email;
}
```

### Multiple Constructors (Overloading)

You can have multiple constructors with different parameters:

```java
public class Person {
    String name;
    int age;
    String email;

    // Constructor with all fields
    public Person(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }

    // Constructor with just name and age
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
        this.email = "unknown@example.com";  // Default email
    }

    // Constructor with just name
    public Person(String name) {
        this.name = name;
        this.age = 0;
        this.email = "unknown@example.com";
    }
}
```

Now you can create `Person` objects in different ways:

```java
Person alice = new Person("Alice", 30, "alice@example.com");
Person bob = new Person("Bob", 17);
Person charlie = new Person("Charlie");
```

### Constructor Chaining

You can call one constructor from another using `this()`:

```java
public class Person {
    String name;
    int age;
    String email;

    // Main constructor
    public Person(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }

    // Delegates to main constructor
    public Person(String name, int age) {
        this(name, age, "unknown@example.com");
    }

    // Also delegates to main constructor
    public Person(String name) {
        this(name, 0, "unknown@example.com");
    }
}
```

**Important**: The `this()` call must be the first statement in the constructor.

## Methods: Giving Objects Behavior

Methods define what objects can do. Let's look at method anatomy in detail:

```java
public int calculateAge(int birthYear) {
    int currentYear = 2024;
    return currentYear - birthYear;
}
```

Breaking it down:
- **`public`**: Access modifier (who can call this method)
- **`int`**: Return type (what the method gives back)
- **`calculateAge`**: Method name (camelCase by convention)
- **`(int birthYear)`**: Parameters (input to the method)
- **`return ...`**: Returns a value to the caller

### Method Return Types

Methods can return any type, or nothing:

```java
// Returns an int
public int add(int a, int b) {
    return a + b;
}

// Returns a String
public String getFullName() {
    return name + " (age " + age + ")";
}

// Returns a boolean
public boolean isAdult() {
    return age >= 18;
}

// Returns nothing (void)
public void printInfo() {
    System.out.println("Name: " + name + ", Age: " + age);
}
```

**Void methods** don't return anything. They do something (like print) but don't give back a value.

### Method Parameters

Methods can take zero or more parameters:

```java
// No parameters
public void sayHello() {
    System.out.println("Hello!");
}

// One parameter
public void greet(String name) {
    System.out.println("Hello, " + name + "!");
}

// Multiple parameters
public void sendMessage(String recipient, String subject, String body) {
    System.out.println("To: " + recipient);
    System.out.println("Subject: " + subject);
    System.out.println("Body: " + body);
}
```

### Method Overloading

You can have multiple methods with the same name but different parameters:

```java
public class Calculator {
    // Add two integers
    public int add(int a, int b) {
        return a + b;
    }

    // Add three integers
    public int add(int a, int b, int c) {
        return a + b + c;
    }

    // Add two doubles
    public double add(double a, double b) {
        return a + b;
    }
}
```

Java chooses the right method based on the arguments you pass:

```java
Calculator calc = new Calculator();
System.out.println(calc.add(5, 10));        // Calls add(int, int) → 15
System.out.println(calc.add(5, 10, 15));    // Calls add(int, int, int) → 30
System.out.println(calc.add(5.5, 10.5));    // Calls add(double, double) → 16.0
```

**Overloading rules**:
- Methods must have different parameter lists (number or types)
- Return type alone is not enough to distinguish overloads

## Access Modifiers: Who Can See What?

Access modifiers control visibility:

| Modifier    | Class | Package | Subclass | World |
|-------------|-------|---------|----------|-------|
| `public`    | ✅    | ✅      | ✅       | ✅    |
| `protected` | ✅    | ✅      | ✅       | ❌    |
| (default)   | ✅    | ✅      | ❌       | ❌    |
| `private`   | ✅    | ❌      | ❌       | ❌    |

### Public

Accessible from anywhere:

```java
public class Person {
    public String name;  // Anyone can access this

    public void introduce() {  // Anyone can call this
        System.out.println("Hi, I'm " + name);
    }
}
```

### Private

Only accessible within the same class:

```java
public class Person {
    private String socialSecurityNumber;  // Only Person class can access this

    private void processSSN() {  // Only Person class can call this
        // Sensitive operations
    }
}
```

### Default (No Modifier)

Accessible within the same package:

```java
class Helper {  // Only visible in this package
    void helpMethod() {  // Only visible in this package
    }
}
```

### Protected

Accessible within the package and by subclasses (we'll cover inheritance in Chapter 5):

```java
public class Person {
    protected int age;  // Subclasses can access this
}
```

### Best Practice: Encapsulation

**Best practice**: Make fields `private` and provide public methods to access them:

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.setAge(age);  // Use setter for validation
    }

    // Getter
    public String getName() {
        return name;
    }

    // Setter with validation
    public void setAge(int age) {
        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
        this.age = age;
    }

    public int getAge() {
        return age;
    }
}
```

**Why?**
- You can validate input in setters
- You can change internal implementation without breaking code that uses your class
- You control how fields are accessed and modified

## Static: Belonging to the Class

**Static** members belong to the class itself, not to instances:

```java
public class Counter {
    private static int totalCount = 0;  // Shared by all instances
    private int instanceCount = 0;       // Each instance has its own

    public Counter() {
        totalCount++;
        instanceCount++;
    }

    public static int getTotalCount() {  // Static method
        return totalCount;
    }

    public int getInstanceCount() {
        return instanceCount;
    }
}
```

Usage:

```java
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();

System.out.println(Counter.getTotalCount());  // 3 (class method)
System.out.println(c1.getInstanceCount());    // 1 (instance method)
System.out.println(c2.getInstanceCount());    // 1
System.out.println(c3.getInstanceCount());    // 1
```

**Static members**:
- Can be accessed without creating an instance
- Use the class name: `Counter.getTotalCount()`
- Shared across all instances
- Cannot access non-static members directly (because there's no instance)

**Common use case**: Utility methods

```java
public class MathUtils {
    public static int square(int n) {
        return n * n;
    }

    public static double average(double a, double b) {
        return (a + b) / 2;
    }
}

// Usage:
int result = MathUtils.square(5);  // No need to create an instance!
```

## 🎯 Mini-Project: Bank Account Class

Create a `BankAccount` class with the following features:

**Requirements**:
1. Private fields: `accountNumber`, `owner`, `balance`
2. Constructor that initializes all fields
3. Methods:
   - `deposit(amount)` - adds money to the balance
   - `withdraw(amount)` - removes money (if sufficient balance)
   - `getBalance()` - returns the current balance
   - `toString()` - returns account info as a string
4. Static field: `totalAccounts` to track how many accounts exist
5. Validation: Can't deposit/withdraw negative amounts

**Template**:

```java
package com.learningjava;

public class BankAccount {
    private static int totalAccounts = 0;

    private String accountNumber;
    private String owner;
    private double balance;

    public BankAccount(String accountNumber, String owner, double initialBalance) {
        // Initialize fields
        // Increment totalAccounts
    }

    public void deposit(double amount) {
        // Validate amount
        // Add to balance
    }

    public boolean withdraw(double amount) {
        // Validate amount
        // Check if sufficient balance
        // Subtract from balance
        // Return true if successful, false otherwise
    }

    public double getBalance() {
        return balance;
    }

    public static int getTotalAccounts() {
        return totalAccounts;
    }

    @Override
    public String toString() {
        return "Account[" + accountNumber + "]: " + owner + ", Balance: $" + balance;
    }
}
```

**Test code**:

```java
public class BankDemo {
    public static void main(String[] args) {
        BankAccount account1 = new BankAccount("12345", "Alice", 1000.0);
        BankAccount account2 = new BankAccount("67890", "Bob", 500.0);

        account1.deposit(200);
        account1.withdraw(50);

        System.out.println(account1);
        System.out.println("Total accounts: " + BankAccount.getTotalAccounts());
    }
}
```

## Common Pitfalls

### Pitfall #1: Forgetting `new`

```java
Person alice;
alice.introduce();  // NullPointerException!

// Correct:
Person alice = new Person("Alice", 30, "alice@example.com");
alice.introduce();
```

### Pitfall #2: Comparing Objects with ==

```java
Person p1 = new Person("Alice", 30, "alice@example.com");
Person p2 = new Person("Alice", 30, "alice@example.com");

System.out.println(p1 == p2);  // false! (different objects)
```

`==` compares *references*, not content. To compare content, override the `equals()` method (we'll cover this later).

### Pitfall #3: Accessing Static Members from Instances

```java
Counter c = new Counter();
c.getTotalCount();  // Works, but misleading

// Better:
Counter.getTotalCount();  // Clearly a static method
```

### Pitfall #4: Modifying Parameters

```java
public void updateAge(int newAge) {
    newAge = newAge + 1;  // This modifies the local copy, not the caller's variable
}
```

Java is **pass-by-value**. For primitives, this means changes inside the method don't affect the caller. For objects, the reference is passed by value (we can modify the object, but not change what reference the caller has).

## What We Learned

In this chapter, we:

- ✅ Created our first custom classes
- ✅ Understood fields and methods
- ✅ Used constructors to initialize objects
- ✅ Learned about method overloading
- ✅ Explored access modifiers (public, private, protected)
- ✅ Used static members for class-level functionality
- ✅ Implemented encapsulation with getters and setters

## Up Next

In **Chapter 5: Inheritance and Polymorphism**, we'll explore how classes can extend other classes, override methods, and work with object hierarchies. This is where OOP gets really powerful!

## 💡 Pro Tips

1. **Make fields private** and use getters/setters
2. **Use constructors** to ensure objects are always properly initialized
3. **Prefer static imports** for utility classes (e.g., `Math.sqrt()`)
4. **Follow naming conventions**: PascalCase for classes, camelCase for methods and variables

## 📚 Further Reading

- **Classes and Objects**: https://docs.oracle.com/javase/tutorial/java/javaOO/classes.html
- **Methods**: https://docs.oracle.com/javase/tutorial/java/javaOO/methods.html
- **Access Control**: https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html

---

**Next Chapter**: [Chapter 5: Inheritance and Polymorphism (when objects get fancy) →](chapter-05-inheritance-polymorphism.md)

**Previous Chapter**: [← Chapter 3: Control Flow](chapter-03-control-flow.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
