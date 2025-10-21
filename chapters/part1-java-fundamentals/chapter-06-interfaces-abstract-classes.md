# Chapter 6: Interfaces and Abstract Classes (contracts are everything)

> "If inheritance is like saying 'A dog IS-A animal', then interfaces are like saying 'This thing CAN-BE serialized' or 'This thing CAN-BE compared'. It's about capabilities, not identity. Think of interfaces as contracts: 'I promise this class can do these things.'"

## Interfaces: Defining Contracts

An **interface** is a contract that specifies what a class *can do* without specifying *how* it does it. It's all signature, no implementation (mostly - we'll get to default methods).

### Your First Interface

```java
package com.learningjava;

public interface Flyable {
    // All methods are implicitly public and abstract
    void fly();
    void land();
    double getMaxAltitude();
}
```

Now let's implement it:

```java
public class Airplane implements Flyable {
    private String model;
    private double maxAltitude;

    public Airplane(String model, double maxAltitude) {
        this.model = model;
        this.maxAltitude = maxAltitude;
    }

    @Override
    public void fly() {
        System.out.println(model + " is taking off!");
    }

    @Override
    public void land() {
        System.out.println(model + " is landing smoothly");
    }

    @Override
    public double getMaxAltitude() {
        return maxAltitude;
    }
}
```

```java
public class Bird implements Flyable {
    private String species;

    public Bird(String species) {
        this.species = species;
    }

    @Override
    public void fly() {
        System.out.println(species + " flaps wings and flies");
    }

    @Override
    public void land() {
        System.out.println(species + " lands on a branch");
    }

    @Override
    public double getMaxAltitude() {
        return 10000;  // Meters
    }
}
```

Usage:

```java
public class InterfaceDemo {
    public static void main(String[] args) {
        Flyable plane = new Airplane("Boeing 747", 13000);
        Flyable bird = new Bird("Eagle");

        // Polymorphism with interfaces!
        Flyable[] flyingThings = {plane, bird};

        for (Flyable thing : flyingThings) {
            thing.fly();
            System.out.println("Max altitude: " + thing.getMaxAltitude() + "m");
            thing.land();
            System.out.println();
        }
    }
}
```

## Interfaces vs. Abstract Classes

When do you use which? Here's the breakdown:

| Feature                    | Interface                      | Abstract Class               |
|----------------------------|--------------------------------|------------------------------|
| Multiple inheritance       | ✅ Class can implement many    | ❌ Class can extend only one |
| Implementation             | ✅ Since Java 8 (default/static) | ✅ Can have concrete methods |
| Fields                     | Only `public static final`     | ✅ Can have instance fields  |
| Constructors               | ❌ No constructors             | ✅ Can have constructors     |
| When to use                | Define a capability/contract   | Share code among related classes |

**Rule of thumb**:
- Use **interfaces** to define what a class *can do* (capabilities)
- Use **abstract classes** when classes share a common *base* and implementation

### Multiple Interfaces

A class can implement multiple interfaces (but can only extend one class):

```java
public interface Swimmable {
    void swim();
}

public interface Flyable {
    void fly();
}

// Duck can both swim and fly!
public class Duck implements Swimmable, Flyable {
    @Override
    public void swim() {
        System.out.println("Duck is swimming");
    }

    @Override
    public void fly() {
        System.out.println("Duck is flying");
    }
}

// Combining inheritance and interfaces
public class Penguin extends Bird implements Swimmable {
    @Override
    public void swim() {
        System.out.println("Penguin is swimming");
    }

    @Override
    public void fly() {
        System.out.println("Penguins can't fly!");
    }
}
```

## Interface Features (Java 8+)

Modern Java interfaces can have more than just abstract methods:

### Default Methods

Provide a default implementation that classes can override:

```java
public interface Playable {
    void play();
    void pause();
    void stop();

    // Default method - provides implementation
    default void replay() {
        stop();
        play();
    }

    default void info() {
        System.out.println("This is a playable item");
    }
}
```

```java
public class MusicPlayer implements Playable {
    @Override
    public void play() {
        System.out.println("Playing music");
    }

    @Override
    public void pause() {
        System.out.println("Music paused");
    }

    @Override
    public void stop() {
        System.out.println("Music stopped");
    }

    // Can use default replay(), or override it:
    @Override
    public void replay() {
        System.out.println("Rewinding...");
        Playable.super.replay();  // Call the default implementation
    }
}
```

**Why default methods?**
- You can add methods to interfaces without breaking existing implementations
- Provide common behavior that most implementations can use

### Static Methods

Utility methods related to the interface:

```java
public interface Calculator {
    int calculate(int a, int b);

    // Static utility method
    static int add(int a, int b) {
        return a + b;
    }

    static int multiply(int a, int b) {
        return a * b;
    }
}

// Usage:
int result = Calculator.add(5, 3);  // Call via interface name
```

### Private Methods (Java 9+)

Help organize code within interfaces:

```java
public interface Logger {
    default void logInfo(String message) {
        log("INFO", message);
    }

    default void logError(String message) {
        log("ERROR", message);
    }

    // Private method - can't be called from outside
    private void log(String level, String message) {
        System.out.println("[" + level + "] " + message);
    }
}
```

## Constants in Interfaces

All fields in interfaces are implicitly `public static final`:

```java
public interface GameConstants {
    int MAX_PLAYERS = 4;          // public static final
    String GAME_NAME = "My Game"; // public static final
    double VERSION = 1.0;         // public static final
}

// Usage:
System.out.println(GameConstants.GAME_NAME);
```

This is often used for defining constants that multiple classes need.

## Functional Interfaces

An interface with exactly **one abstract method** is a **functional interface**:

```java
@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);  // Single abstract method

    // Can have default and static methods too
    default Comparator<T> reversed() {
        return (o1, o2) -> compare(o2, o1);
    }
}
```

The `@FunctionalInterface` annotation is optional but recommended - it causes a compiler error if the interface doesn't meet the requirements.

**Why special?** Functional interfaces can be implemented with lambda expressions (Chapter 13):

```java
Comparator<String> byLength = (s1, s2) -> s1.length() - s2.length();
```

We'll explore this much more in Chapter 13 on Lambdas.

## Marker Interfaces

Interfaces with no methods at all, used to "mark" classes as having a property:

```java
public interface Serializable {
    // No methods!
}
```

Classes implement marker interfaces to indicate they have a certain capability:

```java
public class Person implements Serializable {
    // Now Person objects can be serialized
}
```

Modern Java tends to use annotations instead of marker interfaces, but you'll still see some in the standard library (`Serializable`, `Cloneable`, etc.).

## Interface Inheritance

Interfaces can extend other interfaces:

```java
public interface Animal {
    void eat();
    void sleep();
}

public interface Mammal extends Animal {
    void giveBirth();
}

public interface Flyable {
    void fly();
}

// Multiple interface inheritance
public interface Bat extends Mammal, Flyable {
    void echolocate();
}
```

A class implementing `Bat` must implement all methods from `Animal`, `Mammal`, `Flyable`, and `Bat`.

## Real-World Example: Comparable Interface

One of the most useful standard interfaces is `Comparable`:

```java
public class Person implements Comparable<Person> {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public int compareTo(Person other) {
        // Compare by age
        return Integer.compare(this.age, other.age);

        // Or compare by name:
        // return this.name.compareTo(other.name);
    }

    @Override
    public String toString() {
        return name + " (age " + age + ")";
    }
}
```

Now `Person` objects can be sorted:

```java
import java.util.ArrayList;
import java.util.Collections;

public class ComparableDemo {
    public static void main(String[] args) {
        var people = new ArrayList<Person>();
        people.add(new Person("Alice", 30));
        people.add(new Person("Bob", 25));
        people.add(new Person("Charlie", 35));

        Collections.sort(people);  // Uses compareTo()

        for (Person p : people) {
            System.out.println(p);
        }
        // Output (sorted by age):
        // Bob (age 25)
        // Alice (age 30)
        // Charlie (age 35)
    }
}
```

## Abstract Classes Revisited

We touched on abstract classes in Chapter 5. Let's go deeper.

### When to Use Abstract Classes

Use abstract classes when:
1. You want to share code among closely related classes
2. You expect classes that extend your abstract class to have many common methods or fields
3. You want to declare non-static or non-final fields

```java
public abstract class Employee {
    protected String name;
    protected String id;
    protected double baseSalary;

    public Employee(String name, String id, double baseSalary) {
        this.name = name;
        this.id = id;
        this.baseSalary = baseSalary;
    }

    // Abstract method - subclasses must implement
    public abstract double calculatePay();

    // Concrete method - shared by all employees
    public void displayInfo() {
        System.out.println("Employee: " + name + " (ID: " + id + ")");
        System.out.println("Pay: $" + calculatePay());
    }

    // Another concrete method
    public String getName() {
        return name;
    }
}
```

```java
public class SalariedEmployee extends Employee {
    public SalariedEmployee(String name, String id, double annualSalary) {
        super(name, id, annualSalary);
    }

    @Override
    public double calculatePay() {
        return baseSalary / 12;  // Monthly pay
    }
}
```

```java
public class HourlyEmployee extends Employee {
    private double hoursWorked;

    public HourlyEmployee(String name, String id, double hourlyRate) {
        super(name, id, hourlyRate);
        this.hoursWorked = 0;
    }

    public void logHours(double hours) {
        this.hoursWorked += hours;
    }

    @Override
    public double calculatePay() {
        double pay = baseSalary * hoursWorked;
        hoursWorked = 0;  // Reset for next pay period
        return pay;
    }
}
```

## Combining Interfaces and Abstract Classes

The most powerful approach often combines both:

```java
// Interface defines the contract
public interface Drawable {
    void draw();
    void setColor(String color);
}

// Abstract class provides shared implementation
public abstract class Shape implements Drawable {
    protected String color;
    protected int x, y;

    public Shape(int x, int y) {
        this.x = x;
        this.y = y;
        this.color = "black";
    }

    @Override
    public void setColor(String color) {
        this.color = color;
    }

    // Abstract method for subclasses
    public abstract double area();

    // Concrete method
    public void move(int newX, int newY) {
        this.x = newX;
        this.y = newY;
    }
}
```

```java
public class Circle extends Shape {
    private double radius;

    public Circle(int x, int y, double radius) {
        super(x, y);
        this.radius = radius;
    }

    @Override
    public void draw() {
        System.out.println("Drawing " + color + " circle at (" + x + "," + y + ")");
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}
```

## 🎯 Mini-Project: Payment System

Create a flexible payment system using interfaces and abstract classes.

**Requirements**:

1. **Interface `Payable`**:
   - `double getPaymentAmount()`
   - `String getPaymentDescription()`

2. **Abstract class `Employee` implements `Payable`**:
   - Fields: `firstName`, `lastName`, `socialSecurityNumber`
   - Abstract method: `double earnings()`
   - Implement `getPaymentAmount()` to return `earnings()`

3. **Class `SalariedEmployee extends Employee`**:
   - Field: `weeklySalary`
   - Implement `earnings()`

4. **Class `HourlyEmployee extends Employee`**:
   - Fields: `wage`, `hours`
   - Implement `earnings()` (wage * hours, with overtime)

5. **Class `Invoice implements Payable`** (not an employee!):
   - Fields: `partNumber`, `partDescription`, `quantity`, `pricePerItem`
   - Implement both interface methods

**Template**:

```java
public interface Payable {
    double getPaymentAmount();
    String getPaymentDescription();
}

public abstract class Employee implements Payable {
    private final String firstName;
    private final String lastName;
    private final String socialSecurityNumber;

    public Employee(String firstName, String lastName, String ssn) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.socialSecurityNumber = ssn;
    }

    public abstract double earnings();

    @Override
    public double getPaymentAmount() {
        return earnings();
    }

    @Override
    public String getPaymentDescription() {
        return "Payment for employee: " + firstName + " " + lastName;
    }
}

// Implement the rest!
```

## Common Pitfalls

### Pitfall #1: Confusing Abstract Classes and Interfaces

```java
// Can't do this - interfaces can't have instance fields
public interface Broken {
    private String name;  // Error!
}

// Use abstract class if you need instance fields
public abstract class Fixed {
    protected String name;  // OK
}
```

### Pitfall #2: Forgetting to Implement All Methods

```java
public class Broken implements Flyable {
    public void fly() {
        System.out.println("Flying");
    }
    // Error! Didn't implement land() and getMaxAltitude()
}

// Must either implement all methods or declare class abstract
public abstract class PartiallyImplemented implements Flyable {
    public void fly() {
        System.out.println("Flying");
    }
    // OK as abstract class
}
```

### Pitfall #3: Interface Diamond Problem

```java
interface A {
    default void hello() { System.out.println("A"); }
}

interface B extends A {
    default void hello() { System.out.println("B"); }
}

interface C extends A {
    default void hello() { System.out.println("C"); }
}

// Conflict! Which hello()?
class D implements B, C {
    // Must override to resolve conflict
    @Override
    public void hello() {
        B.super.hello();  // Choose which one to call
    }
}
```

## What We Learned

In this chapter, we:

- ✅ Understood interfaces as contracts
- ✅ Learned when to use interfaces vs. abstract classes
- ✅ Explored default, static, and private methods in interfaces
- ✅ Used functional interfaces
- ✅ Combined interfaces and abstract classes effectively
- ✅ Implemented real interfaces like `Comparable`

## Up Next

In **Chapter 7: Packages and Imports**, we'll learn how to organize our code into packages, manage dependencies, and understand Java's module system.

## 💡 Pro Tips

1. **Program to interfaces**: Write methods that accept interfaces, not concrete classes
2. **Use `@FunctionalInterface`**: Documents intent and prevents mistakes
3. **Prefer interfaces over abstract classes**: More flexible for callers
4. **Combine both**: Abstract class implements interface for best of both worlds

## 📚 Further Reading

- **Interfaces**: https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html
- **Abstract Classes**: https://docs.oracle.com/javase/tutorial/java/IandI/abstract.html
- **Comparable Interface**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html

---

**Next Chapter**: [Chapter 7: Packages and Imports (organizing your code like a pro) →](chapter-07-packages-imports.md)

**Previous Chapter**: [← Chapter 5: Inheritance and Polymorphism](chapter-05-inheritance-polymorphism.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
