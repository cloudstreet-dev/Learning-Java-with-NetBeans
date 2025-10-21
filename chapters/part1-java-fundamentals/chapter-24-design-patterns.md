# Chapter 24: Design Patterns - Standing on the Shoulders of Giants

> "Each pattern describes a problem which occurs over and over again in our environment, and then describes the core of the solution to that problem, in such a way that you can use this solution a million times over, without ever doing it the same way twice." - Christopher Alexander

Welcome to Chapter 24, the final chapter of Part I! We've learned Java from the ground up, and now it's time to learn the battle-tested solutions to common programming problems: **design patterns**.

Design patterns are like recipes for code. They're not libraries or frameworks you can download—they're proven solutions to recurring problems. They're the collective wisdom of thousands of developers who've said, "Hey, this problem keeps coming up, and here's the best way to solve it."

Think of design patterns as the difference between:
- "I need to build a chair" → reinventing furniture from scratch
- "I'll use this proven chair design" → using a time-tested pattern

In this chapter, we'll explore:
- What design patterns are and why they matter
- Creational patterns (how to create objects elegantly)
- Structural patterns (how to compose objects)
- Behavioral patterns (how objects communicate)
- Modern Java approaches to classic patterns
- When to use each pattern (and when NOT to)

## 24.1 What Are Design Patterns?

Design patterns were popularized by the "Gang of Four" (GoF) book in 1994, which catalogued 23 fundamental patterns. These patterns fall into three categories:

1. **Creational**: How to create objects
2. **Structural**: How to compose objects into larger structures
3. **Behavioral**: How objects communicate and interact

### Why Learn Design Patterns?

- **Common vocabulary**: Say "Singleton" instead of "that class that only has one instance"
- **Proven solutions**: These patterns have been tested in countless projects
- **Better design**: They promote loose coupling, high cohesion, and maintainability
- **Interview prep**: Design patterns are interview gold

### A Word of Caution

Don't overuse patterns! Not every problem needs a pattern. Sometimes a simple solution is better than a clever one. As the saying goes:

> "When all you have is a hammer, everything looks like a nail."

Use patterns when they genuinely solve a problem, not just to show off that you know them.

## 24.2 Creational Patterns

Creational patterns deal with object creation mechanisms.

### Singleton: One Instance to Rule Them All

**Problem**: You need exactly one instance of a class throughout your application.

**Examples**: Database connection, configuration manager, logging service.

#### Basic Singleton

```java
public class DatabaseConnection {
    // Static instance (created once)
    private static DatabaseConnection instance;

    // Private constructor (can't be instantiated externally)
    private DatabaseConnection() {
        System.out.println("Database connection established");
    }

    // Public accessor (lazy initialization)
    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }

    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}

// Usage:
DatabaseConnection db1 = DatabaseConnection.getInstance();
DatabaseConnection db2 = DatabaseConnection.getInstance();

System.out.println(db1 == db2);  // true - same instance!
```

**Problem with basic Singleton**: Not thread-safe! Two threads could create two instances.

#### Thread-Safe Singleton (Eager Initialization)

```java
public class DatabaseConnection {
    // Instance created at class loading time
    private static final DatabaseConnection INSTANCE = new DatabaseConnection();

    private DatabaseConnection() {
        System.out.println("Database connection established");
    }

    public static DatabaseConnection getInstance() {
        return INSTANCE;
    }

    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}
```

**Pros**: Simple, thread-safe (JVM guarantees this)
**Cons**: Created even if never used (eager initialization)

#### Thread-Safe Singleton (Lazy Initialization with Double-Check Locking)

```java
public class DatabaseConnection {
    // volatile ensures visibility across threads
    private static volatile DatabaseConnection instance;

    private DatabaseConnection() {
        System.out.println("Database connection established");
    }

    public static DatabaseConnection getInstance() {
        if (instance == null) {  // First check (no locking)
            synchronized (DatabaseConnection.class) {
                if (instance == null) {  // Second check (with locking)
                    instance = new DatabaseConnection();
                }
            }
        }
        return instance;
    }
}
```

**Pros**: Lazy initialization, thread-safe
**Cons**: Complex, easy to get wrong

#### Modern Singleton (Enum - Recommended!)

```java
public enum DatabaseConnection {
    INSTANCE;

    public void query(String sql) {
        System.out.println("Executing: " + sql);
    }
}

// Usage:
DatabaseConnection.INSTANCE.query("SELECT * FROM users");
```

**Pros**: Simple, thread-safe, serialization-safe, prevents reflection attacks
**Cons**: None! This is the best way.

**When to use**: When you truly need one instance (logger, config, connection pool).
**When NOT to use**: When you just want a namespace for utility methods (use a class with a private constructor instead).

### Factory Method: Let Subclasses Decide

**Problem**: You want to create objects without specifying their exact class.

**Example**: Creating different types of notifications.

```java
// Product interface
interface Notification {
    void send(String message);
}

// Concrete products
class EmailNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

class SmsNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

class PushNotification implements Notification {
    @Override
    public void send(String message) {
        System.out.println("Push: " + message);
    }
}

// Factory
class NotificationFactory {
    public static Notification createNotification(String type) {
        return switch (type.toLowerCase()) {
            case "email" -> new EmailNotification();
            case "sms" -> new SmsNotification();
            case "push" -> new PushNotification();
            default -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}

// Usage:
Notification notification = NotificationFactory.createNotification("email");
notification.send("Hello, World!");  // Email: Hello, World!

notification = NotificationFactory.createNotification("sms");
notification.send("Hello, World!");  // SMS: Hello, World!
```

**When to use**: When you have multiple implementations of an interface and want to centralize creation logic.

### Abstract Factory: Factory of Factories

**Problem**: You need to create families of related objects.

**Example**: UI components for different operating systems.

```java
// Abstract products
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

// Windows products
class WindowsButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering Windows button");
    }
}

class WindowsCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering Windows checkbox");
    }
}

// Mac products
class MacButton implements Button {
    @Override
    public void render() {
        System.out.println("Rendering Mac button");
    }
}

class MacCheckbox implements Checkbox {
    @Override
    public void render() {
        System.out.println("Rendering Mac checkbox");
    }
}

// Abstract factory
interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

// Concrete factories
class WindowsFactory implements UIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

class MacFactory implements UIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

// Client code
class Application {
    private final UIFactory factory;

    public Application(UIFactory factory) {
        this.factory = factory;
    }

    public void render() {
        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();

        button.render();
        checkbox.render();
    }
}

// Usage:
String os = System.getProperty("os.name").toLowerCase();
UIFactory factory = os.contains("win") ? new WindowsFactory() : new MacFactory();

Application app = new Application(factory);
app.render();
```

**When to use**: When you need to create families of related objects that must be used together.

### Builder: Construct Complex Objects Step by Step

**Problem**: You have a class with many optional parameters, and constructor telescoping is getting out of hand.

**Example**: Building a complex object like a User or HttpRequest.

#### The Problem (Constructor Hell)

```java
// This gets ugly fast!
public class User {
    public User(String name, String email) { ... }
    public User(String name, String email, int age) { ... }
    public User(String name, String email, int age, String phone) { ... }
    public User(String name, String email, int age, String phone, String address) { ... }
    // Where does it end?!
}
```

#### The Solution (Builder Pattern)

```java
public class User {
    // Required fields
    private final String name;
    private final String email;

    // Optional fields
    private final int age;
    private final String phone;
    private final String address;
    private final boolean newsletter;

    // Private constructor (only Builder can call it)
    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
        this.phone = builder.phone;
        this.address = builder.address;
        this.newsletter = builder.newsletter;
    }

    // Getters
    public String getName() { return name; }
    public String getEmail() { return email; }
    public int getAge() { return age; }
    public String getPhone() { return phone; }
    public String getAddress() { return address; }
    public boolean isNewsletter() { return newsletter; }

    // Static Builder class
    public static class Builder {
        // Required fields
        private final String name;
        private final String email;

        // Optional fields (with default values)
        private int age = 0;
        private String phone = "";
        private String address = "";
        private boolean newsletter = false;

        // Constructor with required fields only
        public Builder(String name, String email) {
            this.name = name;
            this.email = email;
        }

        // Fluent setters for optional fields
        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public Builder address(String address) {
            this.address = address;
            return this;
        }

        public Builder newsletter(boolean newsletter) {
            this.newsletter = newsletter;
            return this;
        }

        // Build method
        public User build() {
            // Validation can happen here
            if (age < 0 || age > 150) {
                throw new IllegalArgumentException("Invalid age: " + age);
            }
            return new User(this);
        }
    }

    @Override
    public String toString() {
        return String.format("User{name='%s', email='%s', age=%d, phone='%s', address='%s', newsletter=%b}",
            name, email, age, phone, address, newsletter);
    }
}

// Usage (beautiful and readable!)
User user = new User.Builder("Alice", "alice@example.com")
    .age(30)
    .phone("555-1234")
    .newsletter(true)
    .build();

System.out.println(user);

// Or minimal:
User minimal = new User.Builder("Bob", "bob@example.com").build();
System.out.println(minimal);
```

**Modern Alternative: Records with Defaults**

```java
public record User(
    String name,
    String email,
    int age,
    String phone,
    String address,
    boolean newsletter
) {
    // Compact constructor with defaults
    public User {
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("Invalid age");
        }
    }

    // Constructor with defaults
    public User(String name, String email) {
        this(name, email, 0, "", "", false);
    }
}
```

**When to use**: When creating an object requires many parameters (especially optional ones).

### Prototype: Clone Yourself

**Problem**: Creating new objects is expensive, and you want to copy existing ones.

**Example**: Cloning complex objects like game characters.

```java
// Prototype interface
interface Prototype extends Cloneable {
    Prototype clone();
}

// Concrete prototype
class Character implements Prototype {
    private String name;
    private int level;
    private List<String> inventory;

    public Character(String name, int level) {
        this.name = name;
        this.level = level;
        this.inventory = new ArrayList<>();
    }

    // Deep clone
    @Override
    public Character clone() {
        try {
            Character cloned = (Character) super.clone();
            cloned.inventory = new ArrayList<>(this.inventory);  // Deep copy
            return cloned;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException("Clone failed", e);
        }
    }

    public void addItem(String item) {
        inventory.add(item);
    }

    // Getters and setters
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public int getLevel() { return level; }
    public List<String> getInventory() { return inventory; }

    @Override
    public String toString() {
        return String.format("Character{name='%s', level=%d, inventory=%s}", name, level, inventory);
    }
}

// Usage:
Character original = new Character("Warrior", 10);
original.addItem("Sword");
original.addItem("Shield");

Character copy = original.clone();
copy.setName("Warrior Copy");
copy.addItem("Potion");

System.out.println(original);  // Sword, Shield
System.out.println(copy);      // Sword, Shield, Potion
```

**When to use**: When object creation is expensive and you need many similar objects.

## 24.3 Structural Patterns

Structural patterns deal with object composition.

### Adapter: Make Incompatible Interfaces Work Together

**Problem**: You have two classes with incompatible interfaces that need to work together.

**Example**: Adapting an old payment processor to a new interface.

```java
// Target interface (what client expects)
interface PaymentProcessor {
    void processPayment(String amount);
}

// Adaptee (existing class with different interface)
class LegacyPaymentSystem {
    public void makePayment(double dollars) {
        System.out.println("Legacy system processing $" + dollars);
    }
}

// Adapter (makes LegacyPaymentSystem compatible with PaymentProcessor)
class PaymentAdapter implements PaymentProcessor {
    private final LegacyPaymentSystem legacySystem;

    public PaymentAdapter(LegacyPaymentSystem legacySystem) {
        this.legacySystem = legacySystem;
    }

    @Override
    public void processPayment(String amount) {
        // Convert String to double
        double dollars = Double.parseDouble(amount.replace("$", ""));
        legacySystem.makePayment(dollars);
    }
}

// Client code
class PaymentService {
    public void charge(PaymentProcessor processor, String amount) {
        processor.processPayment(amount);
    }
}

// Usage:
LegacyPaymentSystem legacy = new LegacyPaymentSystem();
PaymentProcessor adapter = new PaymentAdapter(legacy);

PaymentService service = new PaymentService();
service.charge(adapter, "$99.99");  // Works!
```

**When to use**: When you need to use a class with an incompatible interface.

### Decorator: Add Responsibilities Dynamically

**Problem**: You want to add functionality to objects without modifying their class.

**Example**: Adding features to a coffee order.

```java
// Component interface
interface Coffee {
    String getDescription();
    double getCost();
}

// Concrete component
class SimpleCoffee implements Coffee {
    @Override
    public String getDescription() {
        return "Simple coffee";
    }

    @Override
    public double getCost() {
        return 2.00;
    }
}

// Decorator base class
abstract class CoffeeDecorator implements Coffee {
    protected final Coffee coffee;

    public CoffeeDecorator(Coffee coffee) {
        this.coffee = coffee;
    }

    @Override
    public String getDescription() {
        return coffee.getDescription();
    }

    @Override
    public double getCost() {
        return coffee.getCost();
    }
}

// Concrete decorators
class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", milk";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.50;
    }
}

class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", sugar";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.25;
    }
}

class WhipDecorator extends CoffeeDecorator {
    public WhipDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return coffee.getDescription() + ", whip";
    }

    @Override
    public double getCost() {
        return coffee.getCost() + 0.75;
    }
}

// Usage:
Coffee coffee = new SimpleCoffee();
System.out.println(coffee.getDescription() + " $" + coffee.getCost());
// Simple coffee $2.0

coffee = new MilkDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());
// Simple coffee, milk $2.5

coffee = new SugarDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());
// Simple coffee, milk, sugar $2.75

coffee = new WhipDecorator(coffee);
System.out.println(coffee.getDescription() + " $" + coffee.getCost());
// Simple coffee, milk, sugar, whip $3.5
```

**When to use**: When you need to add responsibilities to objects dynamically and transparently.

### Facade: Provide a Simple Interface to a Complex System

**Problem**: You have a complex subsystem with many classes, and you want a simple interface.

**Example**: Simplifying a complex home theater system.

```java
// Complex subsystem classes
class Amplifier {
    public void on() { System.out.println("Amplifier on"); }
    public void setVolume(int level) { System.out.println("Volume set to " + level); }
}

class DvdPlayer {
    public void on() { System.out.println("DVD player on"); }
    public void play(String movie) { System.out.println("Playing: " + movie); }
}

class Projector {
    public void on() { System.out.println("Projector on"); }
    public void wideScreenMode() { System.out.println("Projector in widescreen mode"); }
}

class Lights {
    public void dim(int level) { System.out.println("Lights dimmed to " + level + "%"); }
}

// Facade
class HomeTheaterFacade {
    private final Amplifier amp;
    private final DvdPlayer dvd;
    private final Projector projector;
    private final Lights lights;

    public HomeTheaterFacade(Amplifier amp, DvdPlayer dvd, Projector projector, Lights lights) {
        this.amp = amp;
        this.dvd = dvd;
        this.projector = projector;
        this.lights = lights;
    }

    // Simple interface: one method to do everything!
    public void watchMovie(String movie) {
        System.out.println("Get ready to watch a movie...");
        lights.dim(10);
        projector.on();
        projector.wideScreenMode();
        amp.on();
        amp.setVolume(5);
        dvd.on();
        dvd.play(movie);
    }

    public void endMovie() {
        System.out.println("Shutting down movie theater...");
        lights.dim(100);
        // Turn off all components...
    }
}

// Usage:
Amplifier amp = new Amplifier();
DvdPlayer dvd = new DvdPlayer();
Projector projector = new Projector();
Lights lights = new Lights();

HomeTheaterFacade homeTheater = new HomeTheaterFacade(amp, dvd, projector, lights);

// Simple!
homeTheater.watchMovie("Inception");
```

**When to use**: When you want to provide a simple interface to a complex subsystem.

### Proxy: Control Access to an Object

**Problem**: You want to control access to an object (lazy loading, access control, logging, etc.).

**Example**: Lazy-loading expensive objects.

```java
// Subject interface
interface Image {
    void display();
}

// Real subject (expensive to create)
class RealImage implements Image {
    private final String filename;

    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk();  // Expensive operation!
    }

    private void loadFromDisk() {
        System.out.println("Loading image from disk: " + filename);
    }

    @Override
    public void display() {
        System.out.println("Displaying: " + filename);
    }
}

// Proxy (controls access to RealImage)
class ImageProxy implements Image {
    private final String filename;
    private RealImage realImage;  // Created lazily

    public ImageProxy(String filename) {
        this.filename = filename;
    }

    @Override
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(filename);  // Lazy initialization
        }
        realImage.display();
    }
}

// Usage:
Image image1 = new ImageProxy("photo1.jpg");
Image image2 = new ImageProxy("photo2.jpg");

// Images not loaded yet!

image1.display();  // Loading image from disk: photo1.jpg
                   // Displaying: photo1.jpg

image1.display();  // Displaying: photo1.jpg (already loaded, no disk access)

image2.display();  // Loading image from disk: photo2.jpg
                   // Displaying: photo2.jpg
```

**When to use**: When you need to control access to an object (lazy loading, caching, access control, logging).

## 24.4 Behavioral Patterns

Behavioral patterns deal with object communication and responsibility.

### Observer: Notify Multiple Objects of Changes

**Problem**: One object changes state, and you want to notify other objects automatically.

**Example**: Implementing a newsletter subscription system.

```java
import java.util.ArrayList;
import java.util.List;

// Observer interface
interface Subscriber {
    void update(String article);
}

// Subject (Observable)
class Newsletter {
    private final List<Subscriber> subscribers = new ArrayList<>();
    private String latestArticle;

    public void subscribe(Subscriber subscriber) {
        subscribers.add(subscriber);
    }

    public void unsubscribe(Subscriber subscriber) {
        subscribers.remove(subscriber);
    }

    public void publishArticle(String article) {
        this.latestArticle = article;
        notifySubscribers();
    }

    private void notifySubscribers() {
        for (Subscriber subscriber : subscribers) {
            subscriber.update(latestArticle);
        }
    }
}

// Concrete observers
class EmailSubscriber implements Subscriber {
    private final String email;

    public EmailSubscriber(String email) {
        this.email = email;
    }

    @Override
    public void update(String article) {
        System.out.println("Email to " + email + ": New article - " + article);
    }
}

class SmsSubscriber implements Subscriber {
    private final String phone;

    public SmsSubscriber(String phone) {
        this.phone = phone;
    }

    @Override
    public void update(String article) {
        System.out.println("SMS to " + phone + ": New article - " + article);
    }
}

// Usage:
Newsletter newsletter = new Newsletter();

Subscriber email1 = new EmailSubscriber("alice@example.com");
Subscriber email2 = new EmailSubscriber("bob@example.com");
Subscriber sms1 = new SmsSubscriber("555-1234");

newsletter.subscribe(email1);
newsletter.subscribe(email2);
newsletter.subscribe(sms1);

newsletter.publishArticle("Design Patterns in Java");
// Email to alice@example.com: New article - Design Patterns in Java
// Email to bob@example.com: New article - Design Patterns in Java
// SMS to 555-1234: New article - Design Patterns in Java
```

**Modern Java Alternative: Using Reactive Streams or CompletableFuture**

```java
import java.util.concurrent.Flow.*;

class ReactiveNewsletter implements Publisher<String> {
    private final List<Subscriber<? super String>> subscribers = new ArrayList<>();

    @Override
    public void subscribe(Subscriber<? super String> subscriber) {
        subscribers.add(subscriber);
        subscriber.onSubscribe(new Subscription() {
            @Override
            public void request(long n) {}
            @Override
            public void cancel() { subscribers.remove(subscriber); }
        });
    }

    public void publishArticle(String article) {
        subscribers.forEach(s -> s.onNext(article));
    }
}
```

**When to use**: When changes to one object require updating other objects, and you don't know how many objects need to be updated.

### Strategy: Define a Family of Algorithms

**Problem**: You have multiple algorithms for doing something, and you want to switch between them at runtime.

**Example**: Different payment strategies.

```java
// Strategy interface
interface PaymentStrategy {
    void pay(double amount);
}

// Concrete strategies
class CreditCardPayment implements PaymentStrategy {
    private final String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using credit card ending in " +
            cardNumber.substring(cardNumber.length() - 4));
    }
}

class PayPalPayment implements PaymentStrategy {
    private final String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using PayPal account " + email);
    }
}

class BitcoinPayment implements PaymentStrategy {
    private final String walletAddress;

    public BitcoinPayment(String walletAddress) {
        this.walletAddress = walletAddress;
    }

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using Bitcoin wallet " + walletAddress);
    }
}

// Context
class ShoppingCart {
    private double total = 0;

    public void addItem(double price) {
        total += price;
    }

    public void checkout(PaymentStrategy strategy) {
        strategy.pay(total);
        total = 0;
    }
}

// Usage:
ShoppingCart cart = new ShoppingCart();
cart.addItem(29.99);
cart.addItem(49.99);

// Pay with credit card
cart.checkout(new CreditCardPayment("1234-5678-9012-3456"));

cart.addItem(19.99);

// Pay with PayPal
cart.checkout(new PayPalPayment("user@example.com"));
```

**Modern Java Alternative: Using Lambdas**

```java
@FunctionalInterface
interface PaymentStrategy {
    void pay(double amount);
}

class ShoppingCart {
    private double total = 0;

    public void addItem(double price) {
        total += price;
    }

    public void checkout(PaymentStrategy strategy) {
        strategy.pay(total);
        total = 0;
    }
}

// Usage with lambdas:
ShoppingCart cart = new ShoppingCart();
cart.addItem(29.99);

cart.checkout(amount -> System.out.println("Paid $" + amount + " with credit card"));
cart.checkout(amount -> System.out.println("Paid $" + amount + " with PayPal"));
```

**When to use**: When you have multiple algorithms and want to select one at runtime.

### Template Method: Define the Skeleton of an Algorithm

**Problem**: You have an algorithm with steps that vary, but the overall structure stays the same.

**Example**: Processing different types of data files.

```java
// Abstract class with template method
abstract class DataProcessor {
    // Template method (defines the algorithm structure)
    public final void process(String filename) {
        String data = readData(filename);
        String processed = processData(data);
        String formatted = formatData(processed);
        saveData(formatted);
    }

    // Abstract methods (subclasses implement these)
    protected abstract String readData(String filename);
    protected abstract String processData(String data);

    // Hook methods (optional override)
    protected String formatData(String data) {
        return data.toUpperCase();
    }

    protected void saveData(String data) {
        System.out.println("Saving: " + data);
    }
}

// Concrete implementation 1
class CsvProcessor extends DataProcessor {
    @Override
    protected String readData(String filename) {
        System.out.println("Reading CSV file: " + filename);
        return "name,age\nAlice,30\nBob,25";
    }

    @Override
    protected String processData(String data) {
        System.out.println("Processing CSV data");
        return data.replace(",", " | ");
    }
}

// Concrete implementation 2
class JsonProcessor extends DataProcessor {
    @Override
    protected String readData(String filename) {
        System.out.println("Reading JSON file: " + filename);
        return "{\"users\":[{\"name\":\"Alice\",\"age\":30}]}";
    }

    @Override
    protected String processData(String data) {
        System.out.println("Processing JSON data");
        return data.replace("\"", "'");
    }

    @Override
    protected String formatData(String data) {
        // Override the hook
        return data;  // Don't uppercase JSON
    }
}

// Usage:
DataProcessor csvProcessor = new CsvProcessor();
csvProcessor.process("data.csv");

System.out.println();

DataProcessor jsonProcessor = new JsonProcessor();
jsonProcessor.process("data.json");
```

**When to use**: When you have an algorithm with a fixed structure but varying steps.

### Command: Encapsulate Requests as Objects

**Problem**: You want to parameterize objects with operations, queue operations, or support undo.

**Example**: Text editor with undo/redo.

```java
import java.util.Stack;

// Command interface
interface Command {
    void execute();
    void undo();
}

// Receiver
class TextEditor {
    private StringBuilder text = new StringBuilder();

    public void write(String text) {
        this.text.append(text);
    }

    public void delete(int length) {
        int start = Math.max(0, text.length() - length);
        text.delete(start, text.length());
    }

    public String getText() {
        return text.toString();
    }
}

// Concrete commands
class WriteCommand implements Command {
    private final TextEditor editor;
    private final String textToWrite;

    public WriteCommand(TextEditor editor, String text) {
        this.editor = editor;
        this.textToWrite = text;
    }

    @Override
    public void execute() {
        editor.write(textToWrite);
    }

    @Override
    public void undo() {
        editor.delete(textToWrite.length());
    }
}

class DeleteCommand implements Command {
    private final TextEditor editor;
    private final int length;
    private String deletedText;

    public DeleteCommand(TextEditor editor, int length) {
        this.editor = editor;
        this.length = length;
    }

    @Override
    public void execute() {
        String currentText = editor.getText();
        int start = Math.max(0, currentText.length() - length);
        deletedText = currentText.substring(start);
        editor.delete(length);
    }

    @Override
    public void undo() {
        editor.write(deletedText);
    }
}

// Invoker (with undo/redo support)
class CommandHistory {
    private final Stack<Command> history = new Stack<>();
    private final Stack<Command> redoStack = new Stack<>();

    public void execute(Command command) {
        command.execute();
        history.push(command);
        redoStack.clear();  // Clear redo stack on new command
    }

    public void undo() {
        if (!history.isEmpty()) {
            Command command = history.pop();
            command.undo();
            redoStack.push(command);
        }
    }

    public void redo() {
        if (!redoStack.isEmpty()) {
            Command command = redoStack.pop();
            command.execute();
            history.push(command);
        }
    }
}

// Usage:
TextEditor editor = new TextEditor();
CommandHistory history = new CommandHistory();

history.execute(new WriteCommand(editor, "Hello "));
System.out.println(editor.getText());  // Hello

history.execute(new WriteCommand(editor, "World"));
System.out.println(editor.getText());  // Hello World

history.execute(new DeleteCommand(editor, 5));
System.out.println(editor.getText());  // Hello

history.undo();
System.out.println(editor.getText());  // Hello World

history.undo();
System.out.println(editor.getText());  // Hello

history.redo();
System.out.println(editor.getText());  // Hello World
```

**When to use**: When you need to queue operations, support undo/redo, or log changes.

## 24.5 Modern Java and Design Patterns

Many design patterns are simplified or replaced by modern Java features.

### Singleton → Enum

```java
// Old way: Complex thread-safe singleton
public class Database {
    private static volatile Database instance;
    private Database() {}
    public static Database getInstance() { /* complex locking */ }
}

// Modern way: Simple enum
public enum Database {
    INSTANCE;
    public void query(String sql) { /* ... */ }
}
```

### Strategy → Lambda

```java
// Old way: Create classes for each strategy
interface Validator {
    boolean validate(String value);
}
class EmailValidator implements Validator { /* ... */ }
class PhoneValidator implements Validator { /* ... */ }

// Modern way: Use lambdas
Validator emailValidator = value -> value.contains("@");
Validator phoneValidator = value -> value.matches("\\d{3}-\\d{4}");
```

### Template Method → Default Methods

```java
// Old way: Abstract class with template method
abstract class DataProcessor {
    public final void process() {
        read();
        process();
        write();
    }
    protected abstract void read();
    protected abstract void process();
}

// Modern way: Interface with default methods
interface DataProcessor {
    default void process() {
        read();
        processData();
        write();
    }
    void read();
    void processData();
    default void write() { /* default implementation */ }
}
```

### Observer → Reactive Streams

```java
// Old way: Manual observer implementation
interface Observer { void update(String data); }
class Subject {
    List<Observer> observers = new ArrayList<>();
    void notifyAll() { observers.forEach(o -> o.update(data)); }
}

// Modern way: Use reactive libraries (RxJava, Project Reactor)
Flux<String> dataStream = Flux.just("data1", "data2", "data3");
dataStream.subscribe(data -> System.out.println("Received: " + data));
```

## Common Pitfalls

### 1. Using Patterns for the Sake of Patterns

```java
// BAD: Over-engineering a simple problem
public class SingletonFactoryBuilderProxyAdapter {
    // This is insane!
}

// GOOD: Use the simplest solution that works
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}
```

### 2. Not Understanding the Problem First

Don't jump to patterns without understanding the problem. Patterns are solutions, not problems.

### 3. Violating Single Responsibility

```java
// BAD: Builder doing too much
public class User {
    public static class Builder {
        public Builder validate() { /* ... */ }
        public Builder save() { /* ... */ }  // Builder shouldn't save!
        public Builder sendEmail() { /* ... */ }  // Or send emails!
    }
}

// GOOD: Builder only builds
public class User {
    public static class Builder {
        public User build() { /* ... */ }  // Just builds!
    }
}
```

### 4. Making Everything Public

```java
// BAD: Exposing internal details
public class Singleton {
    public static Singleton instance;  // Anyone can modify!
}

// GOOD: Proper encapsulation
public enum Singleton {
    INSTANCE;
    // Only INSTANCE is accessible
}
```

## Pro Tips

### 1. Prefer Composition Over Inheritance

```java
// Instead of inheritance
class Bird extends Animal { }
class FlyingBird extends Bird { }  // What about penguins?

// Use composition
class Bird {
    private FlightBehavior flightBehavior;
    void fly() {
        flightBehavior.fly();
    }
}
```

### 2. Use Interfaces for Flexibility

Patterns work best when you program to interfaces, not implementations.

### 3. Keep It Simple

Start simple. Add patterns only when you need them.

### 4. Learn the Intent

Understanding WHY a pattern exists is more important than memorizing its structure.

## Further Reading

- **Design Patterns (Gang of Four)**: https://en.wikipedia.org/wiki/Design_Patterns
  The original book that started it all

- **Refactoring Guru**: https://refactoring.guru/design-patterns
  Beautiful visual guides to all patterns

- **Head First Design Patterns**: https://www.oreilly.com/library/view/head-first-design/0596007124/
  Fun, engaging introduction to patterns

- **Effective Java (Joshua Bloch)**: https://www.oreilly.com/library/view/effective-java/9780134686097/
  Java-specific best practices and patterns

## Summary

In this chapter, you learned:

- **What design patterns are**: Proven solutions to recurring problems
- **Creational patterns**: Singleton, Factory, Builder, Prototype, Abstract Factory
- **Structural patterns**: Adapter, Decorator, Facade, Proxy
- **Behavioral patterns**: Observer, Strategy, Template Method, Command
- **Modern alternatives**: How lambdas, streams, and other Java features simplify patterns
- **When to use patterns**: And when NOT to use them!

Design patterns are tools in your toolbox. You don't use a hammer for every problem, and you don't use the Strategy pattern for every algorithm. Choose the right tool for the job.

Remember:
- **Patterns are solutions, not goals**
- **Simplicity beats cleverness**
- **Understand the problem before applying a pattern**
- **Refactor to patterns, don't force them upfront**

Congratulations! You've completed Part I: Java Fundamentals. You now have a solid foundation in Java, from basic syntax to advanced concepts like concurrency, testing, and design patterns.

## Up Next

In **Part II: NetBeans Platform**, we'll dive into the NetBeans Platform architecture and learn how to build modular applications. Get ready for a whole new world of possibilities!

---

**Navigation:**
- [Previous: Chapter 23 - HTTP Clients](chapter-23-http-clients.md)
- [Next: Part II - NetBeans Platform](../../README.md#part-ii-netbeans-platform)
- [Back to Part I Index](../README.md#part-i-java-fundamentals)
