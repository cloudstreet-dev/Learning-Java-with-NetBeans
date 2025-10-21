# Chapter 5: Inheritance and Polymorphism (when objects get fancy)

> "Inheritance is like genetics for code. Your `Cat` class can inherit from `Animal`, getting all the animal behaviors for free. Then you can add cat-specific stuff like knocking things off tables. Polymorphism is what lets you treat a `Cat` as an `Animal` when you don't care about the table-knocking details."

## Inheritance: Building on What Exists

Inheritance allows you to create new classes based on existing ones. The new class (subclass/child) inherits fields and methods from the existing class (superclass/parent) and can add its own.

### Why Inheritance?

- **Code reuse**: Don't repeat yourself
- **Logical hierarchy**: Model real-world relationships
- **Polymorphism**: Treat related objects uniformly (more on this soon)

### Your First Inheritance Example

Let's create an `Animal` superclass and a `Dog` subclass:

```java
package com.learningjava;

// Superclass (parent class)
public class Animal {
    protected String name;
    protected int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void eat() {
        System.out.println(name + " is eating");
    }

    public void sleep() {
        System.out.println(name + " is sleeping");
    }

    public void makeSound() {
        System.out.println(name + " makes a sound");
    }
}
```

```java
package com.learningjava;

// Subclass (child class)
public class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, String breed) {
        super(name, age);  // Call parent constructor
        this.breed = breed;
    }

    // Dog-specific method
    public void fetch() {
        System.out.println(name + " is fetching the ball!");
    }

    // Override parent method
    @Override
    public void makeSound() {
        System.out.println(name + " barks: Woof! Woof!");
    }
}
```

Usage:

```java
public class InheritanceDemo {
    public static void main(String[] args) {
        Dog buddy = new Dog("Buddy", 3, "Golden Retriever");

        // Methods inherited from Animal
        buddy.eat();      // Buddy is eating
        buddy.sleep();    // Buddy is sleeping

        // Overridden method
        buddy.makeSound(); // Buddy barks: Woof! Woof!

        // Dog-specific method
        buddy.fetch();     // Buddy is fetching the ball!
    }
}
```

### The `extends` Keyword

`public class Dog extends Animal` means:
- `Dog` is a subclass of `Animal`
- `Dog` inherits all non-private fields and methods from `Animal`
- `Dog` **is-a** `Animal` (this is important for polymorphism)

### The `super` Keyword

`super` refers to the parent class:

```java
public Dog(String name, int age, String breed) {
    super(name, age);  // Call Animal's constructor
    this.breed = breed;
}
```

**Important**: If the superclass has a constructor with parameters, you **must** call it with `super()`. This call must be the first statement in the subclass constructor.

You can also use `super` to access parent methods:

```java
@Override
public void makeSound() {
    super.makeSound();  // Call Animal's makeSound()
    System.out.println("  (that's dog language for 'hello')");
}
```

## Method Overriding: Customizing Behavior

**Overriding** means providing a new implementation of a method in the subclass:

```java
public class Cat extends Animal {
    public Cat(String name, int age) {
        super(name, age);
    }

    @Override
    public void makeSound() {
        System.out.println(name + " meows: Meow!");
    }

    @Override
    public void sleep() {
        System.out.println(name + " sleeps 16 hours a day");
    }
}
```

### The `@Override` Annotation

Always use `@Override` when overriding methods:

```java
@Override
public void makeSound() {
    System.out.println(name + " meows: Meow!");
}
```

**Why?**
- The compiler checks that you're actually overriding something
- Catches typos (e.g., `makeSOund()` won't compile)
- Documents your intent

### Overriding Rules

1. **Signature must match**: Same name, same parameters, same return type (or covariant)
2. **Access level can't be more restrictive**: If parent method is `public`, child must be `public`
3. **Can't override `static` methods**: They belong to the class, not instances
4. **Can't override `final` methods**: They're locked down
5. **Can't override `private` methods**: You can't see them to override them

## Polymorphism: One Interface, Many Forms

Polymorphism lets you treat objects of different classes uniformly if they share a common superclass:

```java
public class PolymorphismDemo {
    public static void main(String[] args) {
        // All are of type Animal, but different implementations
        Animal animal1 = new Dog("Buddy", 3, "Golden Retriever");
        Animal animal2 = new Cat("Whiskers", 2);
        Animal animal3 = new Animal("Generic", 5);

        // Polymorphic method calls
        animal1.makeSound();  // Buddy barks: Woof! Woof!
        animal2.makeSound();  // Whiskers meows: Meow!
        animal3.makeSound();  // Generic makes a sound

        // Works with arrays too
        Animal[] animals = {animal1, animal2, animal3};

        for (Animal animal : animals) {
            animal.makeSound();  // Calls the appropriate version
        }
    }
}
```

**Key insight**: The *actual* method called is determined at runtime based on the object's actual type, not the reference type. This is called **dynamic dispatch**.

### Polymorphism with Methods

```java
public class AnimalShelter {
    public static void feedAnimal(Animal animal) {
        System.out.println("Feeding " + animal.name);
        animal.eat();
    }

    public static void main(String[] args) {
        feedAnimal(new Dog("Buddy", 3, "Golden Retriever"));
        feedAnimal(new Cat("Whiskers", 2));

        // Both work! Method accepts any Animal
    }
}
```

## Type Casting with Inheritance

Sometimes you need to cast between types:

### Upcasting (Automatic)

Going from subclass to superclass is automatic:

```java
Dog dog = new Dog("Buddy", 3, "Golden Retriever");
Animal animal = dog;  // Upcasting - always safe
```

### Downcasting (Explicit)

Going from superclass to subclass requires a cast:

```java
Animal animal = new Dog("Buddy", 3, "Golden Retriever");

// Downcast to access Dog-specific methods
Dog dog = (Dog) animal;
dog.fetch();  // Now we can call Dog methods
```

**Danger**: Downcasting can fail at runtime:

```java
Animal animal = new Cat("Whiskers", 2);
Dog dog = (Dog) animal;  // ClassCastException at runtime!
```

### The `instanceof` Operator

Check an object's type before casting:

```java
Animal animal = getAnimal();  // Returns some Animal

if (animal instanceof Dog) {
    Dog dog = (Dog) animal;
    dog.fetch();
} else if (animal instanceof Cat) {
    Cat cat = (Cat) animal;
    cat.sleep();
}
```

**Modern Java (Java 16+)** has pattern matching:

```java
if (animal instanceof Dog dog) {
    dog.fetch();  // dog is automatically cast and available
} else if (animal instanceof Cat cat) {
    cat.sleep();  // cat is automatically cast
}
```

Much cleaner!

## The `Object` Class: Mother of All

Every class in Java implicitly extends `Object`. It's the root of the class hierarchy.

```java
public class Person {
    // Implicitly: public class Person extends Object
}
```

`Object` provides several methods all classes inherit:

### `toString()`: String Representation

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}

// Usage:
Person p = new Person("Alice", 30);
System.out.println(p);  // Calls toString() automatically
// Output: Person{name='Alice', age=30}
```

Without overriding `toString()`, you get something like `Person@4aa298b7` (class name + hash code).

### `equals()`: Object Equality

```java
public class Person {
    private String name;
    private int age;

    // Constructor omitted for brevity

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;

        Person other = (Person) obj;
        return age == other.age && name.equals(other.name);
    }
}

// Usage:
Person p1 = new Person("Alice", 30);
Person p2 = new Person("Alice", 30);

System.out.println(p1 == p2);        // false (different objects)
System.out.println(p1.equals(p2));   // true (same content)
```

**Contract**: If you override `equals()`, you should also override `hashCode()` (important for hash-based collections).

### `hashCode()`: Hash Value

```java
@Override
public int hashCode() {
    return Objects.hash(name, age);  // Utility method from java.util.Objects
}
```

## The `final` Keyword with Inheritance

### Final Classes

Can't be extended:

```java
public final class ImmutableString {
    // No one can extend this class
}

// This won't compile:
// public class MyString extends ImmutableString { }
```

Example: `String` is final - you can't extend it.

### Final Methods

Can't be overridden:

```java
public class Animal {
    public final void breathe() {
        System.out.println("Breathing...");
    }
}

// Can't override breathe() in subclasses
```

### Final Variables

We covered this in Chapter 2 - they're constants.

## Abstract Classes: Partially Implemented

Sometimes you want a class that can't be instantiated directly, only extended:

```java
package com.learningjava;

public abstract class Shape {
    protected String color;

    public Shape(String color) {
        this.color = color;
    }

    // Abstract method - no implementation
    public abstract double area();

    // Abstract method
    public abstract double perimeter();

    // Concrete method - has implementation
    public void display() {
        System.out.println(color + " shape");
        System.out.println("Area: " + area());
        System.out.println("Perimeter: " + perimeter());
    }
}
```

```java
public class Circle extends Shape {
    private double radius;

    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }

    @Override
    public double perimeter() {
        return 2 * Math.PI * radius;
    }
}
```

```java
public class Rectangle extends Shape {
    private double width;
    private double height;

    public Rectangle(String color, double width, double height) {
        super(color);
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }

    @Override
    public double perimeter() {
        return 2 * (width + height);
    }
}
```

Usage:

```java
// Can't do this:
// Shape shape = new Shape("red");  // Error! Can't instantiate abstract class

// Must use concrete subclasses:
Shape circle = new Circle("red", 5.0);
Shape rectangle = new Rectangle("blue", 4.0, 6.0);

circle.display();
rectangle.display();
```

**Abstract classes** are useful when:
- You want to provide some common implementation
- You want to force subclasses to implement certain methods
- You want to prevent direct instantiation

## 🎯 Mini-Project: Vehicle Hierarchy

Create a class hierarchy for vehicles:

**Requirements**:

1. **Abstract class `Vehicle`**:
   - Fields: `make`, `model`, `year`
   - Abstract method: `double calculateMaintenanceCost()`
   - Concrete method: `void displayInfo()`

2. **Class `Car` extends `Vehicle`**:
   - Additional field: `numDoors`
   - Implement `calculateMaintenanceCost()` based on age and doors

3. **Class `Motorcycle` extends `Vehicle`**:
   - Additional field: `hasS iddcar`
   - Implement `calculateMaintenanceCost()` differently

4. **Override `toString()` and `equals()` in all classes**

**Template**:

```java
public abstract class Vehicle {
    protected String make;
    protected String model;
    protected int year;

    public Vehicle(String make, String model, int year) {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    public abstract double calculateMaintenanceCost();

    public void displayInfo() {
        System.out.println(year + " " + make + " " + model);
        System.out.println("Estimated maintenance: $" + calculateMaintenanceCost());
    }
}
```

## Common Pitfalls

### Pitfall #1: Forgetting `super()` in Constructors

```java
public class Dog extends Animal {
    public Dog(String name, int age) {
        // Error! Must call super(name, age) if Animal has no default constructor
        this.breed = "Unknown";
    }
}
```

### Pitfall #2: Trying to Override Static Methods

```java
public class Animal {
    public static void info() {
        System.out.println("I'm an animal");
    }
}

public class Dog extends Animal {
    public static void info() {  // This is NOT overriding! It's hiding
        System.out.println("I'm a dog");
    }
}
```

Static methods belong to classes, not instances. This is method **hiding**, not overriding.

### Pitfall #3: Breaking the `equals()` Contract

When overriding `equals()`, remember:
- Reflexive: `x.equals(x)` should be true
- Symmetric: `x.equals(y)` == `y.equals(x)`
- Transitive: if `x.equals(y)` and `y.equals(z)`, then `x.equals(z)`
- Always override `hashCode()` when you override `equals()`

## What We Learned

In this chapter, we:

- ✅ Used inheritance to create class hierarchies
- ✅ Overrode methods to customize behavior
- ✅ Understood polymorphism and dynamic dispatch
- ✅ Learned about the `Object` class and its methods
- ✅ Used abstract classes for partial implementation
- ✅ Implemented `toString()` and `equals()` properly

## Up Next

In **Chapter 6: Interfaces and Abstract Classes**, we'll explore Java's interfaces, which are like contracts that classes can implement. They're even more flexible than inheritance!

## 💡 Pro Tips

1. **Favor composition over inheritance**: Don't inherit just to reuse code; inherit when there's a true "is-a" relationship
2. **Always use `@Override`**: Catches mistakes at compile time
3. **Override `toString()` for debugging**: Makes your objects readable
4. **Override `equals()` and `hashCode()` together**: Required for proper behavior in collections

## 📚 Further Reading

- **Inheritance**: https://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html
- **Polymorphism**: https://docs.oracle.com/javase/tutorial/java/IandI/polymorphism.html
- **Object Class**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html

---

**Next Chapter**: [Chapter 6: Interfaces and Abstract Classes (contracts are everything) →](chapter-06-interfaces-abstract-classes.md)

**Previous Chapter**: [← Chapter 4: Methods, Classes, and Objects](chapter-04-methods-classes-objects.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
