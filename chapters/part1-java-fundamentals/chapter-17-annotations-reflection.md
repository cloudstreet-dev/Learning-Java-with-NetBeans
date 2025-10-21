# Chapter 17: Annotations and Reflection (Java's introspection powers)

> "Annotations are like sticky notes for your code. You attach metadata saying 'this method is deprecated' or 'this class should be serialized' or 'hey framework, inject a database connection here!' And reflection? That's the X-ray vision that lets you peek inside classes at runtime, see what methods they have, and even call them dynamically. Together, they power frameworks like Spring, Hibernate, and JUnit. Magic? No. Metaprogramming? Absolutely."

## What Are Annotations?

**Annotations** are metadata attached to Java code elements. They don't directly affect program execution, but they can be:

- Read by the compiler (like `@Override`)
- Processed at compile-time (code generation)
- Read at runtime via reflection (dependency injection, testing frameworks)

You've already seen them:

```java
@Override
public String toString() {
    return "My object";
}

@Deprecated
public void oldMethod() {
    // Don't use this!
}

@SuppressWarnings("unchecked")
public List getRawList() {
    return new ArrayList();
}
```

But you can create your own!

## Built-in Annotations

### @Override

Ensures you're actually overriding a parent method:

```java
class Animal {
    public void makeSound() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    public void makeSound() {  // Compiler checks this exists in parent
        System.out.println("Woof!");
    }

    @Override
    public void makeSond() {  // Compile error! Typo caught
        System.out.println("Woof!");
    }
}
```

### @Deprecated

Marks code as outdated:

```java
public class OldAPI {
    @Deprecated
    public void oldMethod() {
        // Old implementation
    }

    @Deprecated(since = "2.0", forRemoval = true)
    public void veryOldMethod() {
        // Will be removed in future version
    }

    public void newMethod() {
        // Use this instead
    }
}

// Usage triggers warning
OldAPI api = new OldAPI();
api.oldMethod();  // Warning: method is deprecated
```

### @SuppressWarnings

Tells compiler to ignore specific warnings:

```java
@SuppressWarnings("unchecked")
public void rawTypes() {
    List list = new ArrayList();  // No warning about raw type
    list.add("item");
}

@SuppressWarnings({"unchecked", "deprecation"})
public void multipleWarnings() {
    // Suppress multiple warning types
}
```

Common warning types:
- `"unchecked"` - Unchecked generic operations
- `"deprecation"` - Using deprecated code
- `"rawtypes"` - Using raw types
- `"all"` - All warnings (use sparingly!)

### @FunctionalInterface

Documents that an interface is functional (single abstract method):

```java
@FunctionalInterface
public interface Calculator {
    int calculate(int a, int b);

    // Can have default methods
    default int square(int n) {
        return calculate(n, n);
    }

    // Can have static methods
    static int add(int a, int b) {
        return a + b;
    }

    // But can't have second abstract method!
    // int anotherMethod();  // Compile error!
}

// Usage with lambda
Calculator multiply = (a, b) -> a * b;
```

### @SafeVarargs

Suppresses warnings about varargs with generics:

```java
@SafeVarargs
public static <T> List<T> asList(T... elements) {
    List<T> list = new ArrayList<>();
    for (T element : elements) {
        list.add(element);
    }
    return list;
}

// Usage
List<String> names = asList("Alice", "Bob", "Charlie");
```

## Creating Custom Annotations

### Basic Annotation

```java
// Define the annotation
public @interface Author {
    String name();
    String date();
    int version() default 1;
}

// Use it
@Author(name = "Alice", date = "2024-01-15")
public class MyClass {
    @Author(name = "Bob", date = "2024-01-16", version = 2)
    public void myMethod() {
    }
}
```

### Annotation Elements

```java
public @interface TaskInfo {
    String assignedTo();               // Required
    String description() default "";   // Optional (has default)
    Priority priority() default Priority.MEDIUM;
    String[] tags() default {};        // Array element

    enum Priority {
        LOW, MEDIUM, HIGH, CRITICAL
    }
}

// Usage
@TaskInfo(
    assignedTo = "Alice",
    description = "Fix login bug",
    priority = TaskInfo.Priority.HIGH,
    tags = {"bug", "security", "urgent"}
)
public void fixLoginBug() {
}
```

Valid element types:
- Primitives (`int`, `double`, etc.)
- `String`
- `Class`
- `enum`
- Other annotations
- Arrays of above types

**Not allowed**: Collections, Objects, null values

### Meta-Annotations

Annotations that annotate other annotations:

#### @Retention - How long the annotation lasts

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.SOURCE)  // Discarded by compiler
public @interface SourceOnly {
}

@Retention(RetentionPolicy.CLASS)  // In .class file, not at runtime (default)
public @interface ClassOnly {
}

@Retention(RetentionPolicy.RUNTIME)  // Available at runtime via reflection
public @interface RuntimeAccessible {
}
```

Most custom annotations use `RUNTIME` to be processed by frameworks.

#### @Target - Where the annotation can be used

```java
@Target(ElementType.METHOD)  // Only on methods
public @interface Test {
}

@Target({ElementType.TYPE, ElementType.METHOD})  // On classes and methods
public @interface Logged {
}

@Target(ElementType.FIELD)  // Only on fields
public @interface Inject {
}
```

Element types:
- `TYPE` - class, interface, enum
- `METHOD` - methods
- `FIELD` - fields
- `PARAMETER` - method parameters
- `CONSTRUCTOR` - constructors
- `LOCAL_VARIABLE` - local variables
- `ANNOTATION_TYPE` - annotations
- `PACKAGE` - packages
- `TYPE_PARAMETER` - type parameters (generics)
- `TYPE_USE` - any use of a type

#### @Documented - Include in Javadoc

```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ImportantMethod {
    String description();
}
```

#### @Inherited - Inherited by subclasses

```java
@Inherited
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Entity {
}

@Entity
class BaseEntity {
}

class User extends BaseEntity {
    // Inherits @Entity annotation
}
```

#### @Repeatable - Can be used multiple times

```java
@Repeatable(Authors.class)
public @interface Author {
    String name();
}

// Container annotation
public @interface Authors {
    Author[] value();
}

// Usage
@Author(name = "Alice")
@Author(name = "Bob")
public class CollaborativeClass {
}
```

## Reflection API

**Reflection** lets you inspect and manipulate code at runtime. You can:

- Get class information
- Inspect fields, methods, constructors
- Create instances dynamically
- Invoke methods dynamically
- Modify field values

### Getting Class Objects

```java
// Three ways to get Class object
Class<?> clazz1 = String.class;                    // Class literal
Class<?> clazz2 = "Hello".getClass();              // From object
Class<?> clazz3 = Class.forName("java.lang.String"); // By name

System.out.println(clazz1.getName());         // java.lang.String
System.out.println(clazz1.getSimpleName());   // String
System.out.println(clazz1.getPackage());      // package java.lang
```

### Inspecting Classes

```java
import java.lang.reflect.*;

public class ReflectionDemo {
    public static void main(String[] args) {
        Class<?> clazz = ArrayList.class;

        // Class info
        System.out.println("Name: " + clazz.getName());
        System.out.println("Simple name: " + clazz.getSimpleName());
        System.out.println("Package: " + clazz.getPackage().getName());
        System.out.println("Modifiers: " + Modifier.toString(clazz.getModifiers()));

        // Superclass and interfaces
        System.out.println("Superclass: " + clazz.getSuperclass());
        System.out.println("Interfaces: ");
        for (Class<?> iface : clazz.getInterfaces()) {
            System.out.println("  " + iface.getName());
        }

        // Check type
        System.out.println("Is interface? " + clazz.isInterface());
        System.out.println("Is enum? " + clazz.isEnum());
        System.out.println("Is annotation? " + clazz.isAnnotation());
        System.out.println("Is array? " + clazz.isArray());
    }
}
```

### Inspecting Fields

```java
class Person {
    public String name;
    private int age;
    protected String email;
    String address;  // Package-private
}

public class FieldReflection {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = Person.class;

        // Get all public fields (including inherited)
        Field[] publicFields = clazz.getFields();

        // Get all declared fields (only in this class)
        Field[] allFields = clazz.getDeclaredFields();

        System.out.println("All fields:");
        for (Field field : allFields) {
            System.out.println("  " + field.getName() +
                " (" + field.getType().getSimpleName() + ")" +
                " - " + Modifier.toString(field.getModifiers()));
        }

        // Access specific field
        Field nameField = clazz.getField("name");  // Public field
        Field ageField = clazz.getDeclaredField("age");  // Any field

        // Get and set values
        Person person = new Person();
        nameField.set(person, "Alice");
        System.out.println("Name: " + nameField.get(person));

        // Access private field (need to make accessible)
        ageField.setAccessible(true);
        ageField.set(person, 30);
        System.out.println("Age: " + ageField.get(person));
    }
}
```

### Inspecting Methods

```java
class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    private double multiply(double a, double b) {
        return a * b;
    }

    public String toString() {
        return "Calculator";
    }
}

public class MethodReflection {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = Calculator.class;

        // Get all public methods (including inherited from Object)
        Method[] publicMethods = clazz.getMethods();

        // Get declared methods (only in this class)
        Method[] declaredMethods = clazz.getDeclaredMethods();

        System.out.println("Declared methods:");
        for (Method method : declaredMethods) {
            System.out.print("  " + method.getName() + "(");

            // Parameters
            Parameter[] params = method.getParameters();
            for (int i = 0; i < params.length; i++) {
                System.out.print(params[i].getType().getSimpleName() + " " + params[i].getName());
                if (i < params.length - 1) System.out.print(", ");
            }

            System.out.println("): " + method.getReturnType().getSimpleName());
        }

        // Invoke method
        Calculator calc = new Calculator();
        Method addMethod = clazz.getMethod("add", int.class, int.class);
        Object result = addMethod.invoke(calc, 5, 3);
        System.out.println("5 + 3 = " + result);

        // Invoke private method
        Method multiplyMethod = clazz.getDeclaredMethod("multiply", double.class, double.class);
        multiplyMethod.setAccessible(true);
        Object result2 = multiplyMethod.invoke(calc, 4.5, 2.0);
        System.out.println("4.5 * 2.0 = " + result2);
    }
}
```

### Inspecting Constructors

```java
class Book {
    private String title;
    private String author;

    public Book() {
        this("Unknown", "Unknown");
    }

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }
}

public class ConstructorReflection {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = Book.class;

        // Get all constructors
        Constructor<?>[] constructors = clazz.getDeclaredConstructors();

        System.out.println("Constructors:");
        for (Constructor<?> constructor : constructors) {
            System.out.print("  Book(");
            Parameter[] params = constructor.getParameters();
            for (int i = 0; i < params.length; i++) {
                System.out.print(params[i].getType().getSimpleName());
                if (i < params.length - 1) System.out.print(", ");
            }
            System.out.println(")");
        }

        // Create instance using specific constructor
        Constructor<?> twoArgConstructor = clazz.getConstructor(String.class, String.class);
        Object book = twoArgConstructor.newInstance("1984", "George Orwell");
        System.out.println("Created: " + book);
    }
}
```

### Creating Instances

```java
// Method 1: newInstance() on Class (deprecated in Java 9+)
Class<?> clazz = ArrayList.class;
Object list = clazz.getDeclaredConstructor().newInstance();

// Method 2: newInstance() on Constructor
Constructor<?> constructor = ArrayList.class.getConstructor(int.class);
Object listWithCapacity = constructor.newInstance(100);

// Method 3: With parameters
Class<?> stringClass = String.class;
Constructor<?> stringConstructor = stringClass.getConstructor(String.class);
String copy = (String) stringConstructor.newInstance("Hello");
```

## Reading Annotations at Runtime

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Test {
    String description() default "";
    int timeout() default 1000;
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface TestClass {
    String author();
}

@TestClass(author = "Alice")
class MyTests {
    @Test(description = "Test addition", timeout = 500)
    public void testAdd() {
        // Test code
    }

    @Test
    public void testSubtract() {
        // Test code
    }

    public void helperMethod() {
        // Not a test
    }
}

public class AnnotationProcessor {
    public static void main(String[] args) throws Exception {
        Class<?> clazz = MyTests.class;

        // Read class annotation
        if (clazz.isAnnotationPresent(TestClass.class)) {
            TestClass testClass = clazz.getAnnotation(TestClass.class);
            System.out.println("Test class by: " + testClass.author());
        }

        // Find all test methods
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(Test.class)) {
                Test test = method.getAnnotation(Test.class);
                System.out.println("\nRunning test: " + method.getName());
                System.out.println("  Description: " + test.description());
                System.out.println("  Timeout: " + test.timeout() + "ms");

                // Run the test
                try {
                    Object instance = clazz.getDeclaredConstructor().newInstance();
                    method.invoke(instance);
                    System.out.println("  Result: PASSED");
                } catch (Exception e) {
                    System.out.println("  Result: FAILED - " + e.getCause());
                }
            }
        }
    }
}
```

## Real-World Example: Simple Dependency Injection

Let's build a mini dependency injection container!

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;

// Annotations
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Component {
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
@interface Inject {
}

// Simple DI Container
class DIContainer {
    private Map<Class<?>, Object> instances = new HashMap<>();

    public void register(Class<?> clazz) throws Exception {
        if (clazz.isAnnotationPresent(Component.class)) {
            Object instance = clazz.getDeclaredConstructor().newInstance();
            injectDependencies(instance);
            instances.put(clazz, instance);
        }
    }

    private void injectDependencies(Object instance) throws Exception {
        for (Field field : instance.getClass().getDeclaredFields()) {
            if (field.isAnnotationPresent(Inject.class)) {
                Class<?> fieldType = field.getType();
                Object dependency = instances.get(fieldType);

                if (dependency == null) {
                    throw new IllegalStateException(
                        "No instance found for " + fieldType.getName()
                    );
                }

                field.setAccessible(true);
                field.set(instance, dependency);
            }
        }
    }

    @SuppressWarnings("unchecked")
    public <T> T get(Class<T> clazz) {
        return (T) instances.get(clazz);
    }
}

// Example usage
@Component
class Database {
    public void connect() {
        System.out.println("Connected to database");
    }
}

@Component
class EmailService {
    public void sendEmail(String to, String message) {
        System.out.println("Email sent to " + to + ": " + message);
    }
}

@Component
class UserService {
    @Inject
    private Database database;

    @Inject
    private EmailService emailService;

    public void createUser(String name, String email) {
        database.connect();
        System.out.println("User created: " + name);
        emailService.sendEmail(email, "Welcome!");
    }
}

public class DIDemo {
    public static void main(String[] args) throws Exception {
        DIContainer container = new DIContainer();

        // Register components
        container.register(Database.class);
        container.register(EmailService.class);
        container.register(UserService.class);

        // Use injected service
        UserService userService = container.get(UserService.class);
        userService.createUser("Alice", "alice@example.com");
    }
}
```

## 🎯 Mini-Project: Simple Testing Framework

Build a JUnit-like testing framework using annotations and reflection!

**Requirements**:
1. `@TestClass` annotation for test classes
2. `@Test` annotation for test methods
3. `@BeforeEach` and `@AfterEach` for setup/teardown
4. Run all tests and report results
5. Handle assertions and exceptions

**Template**:

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.util.*;

// Annotations
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface TestClass {
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Test {
    String description() default "";
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface BeforeEach {
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface AfterEach {
}

// Test Runner
class SimpleTestRunner {
    public void run(Class<?> testClass) throws Exception {
        if (!testClass.isAnnotationPresent(TestClass.class)) {
            throw new IllegalArgumentException("Class must be annotated with @TestClass");
        }

        // Find setup and teardown methods
        Method beforeEach = findMethodWithAnnotation(testClass, BeforeEach.class);
        Method afterEach = findMethodWithAnnotation(testClass, AfterEach.class);

        // Find all test methods
        List<Method> testMethods = findMethodsWithAnnotation(testClass, Test.class);

        int passed = 0;
        int failed = 0;

        System.out.println("Running tests in " + testClass.getSimpleName());
        System.out.println("=" .repeat(50));

        for (Method testMethod : testMethods) {
            Object instance = testClass.getDeclaredConstructor().newInstance();

            Test test = testMethod.getAnnotation(Test.class);
            String description = test.description().isEmpty()
                ? testMethod.getName()
                : test.description();

            try {
                // Run beforeEach
                if (beforeEach != null) {
                    beforeEach.invoke(instance);
                }

                // Run test
                testMethod.invoke(instance);

                // Run afterEach
                if (afterEach != null) {
                    afterEach.invoke(instance);
                }

                System.out.println("✓ " + description);
                passed++;

            } catch (InvocationTargetException e) {
                System.out.println("✗ " + description);
                System.out.println("  Error: " + e.getCause().getMessage());
                failed++;
            }
        }

        System.out.println("=" .repeat(50));
        System.out.println("Tests run: " + (passed + failed));
        System.out.println("Passed: " + passed);
        System.out.println("Failed: " + failed);
    }

    private Method findMethodWithAnnotation(Class<?> clazz, Class<? extends Annotation> annotation) {
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(annotation)) {
                return method;
            }
        }
        return null;
    }

    private List<Method> findMethodsWithAnnotation(Class<?> clazz, Class<? extends Annotation> annotation) {
        List<Method> methods = new ArrayList<>();
        for (Method method : clazz.getDeclaredMethods()) {
            if (method.isAnnotationPresent(annotation)) {
                methods.add(method);
            }
        }
        return methods;
    }
}

// Assertions
class Assert {
    public static void assertEquals(Object expected, Object actual) {
        if (!Objects.equals(expected, actual)) {
            throw new AssertionError("Expected: " + expected + ", but got: " + actual);
        }
    }

    public static void assertTrue(boolean condition) {
        if (!condition) {
            throw new AssertionError("Expected true, but got false");
        }
    }

    public static void assertFalse(boolean condition) {
        if (condition) {
            throw new AssertionError("Expected false, but got true");
        }
    }
}

// Example test class
@TestClass
class CalculatorTests {
    private Calculator calc;

    @BeforeEach
    public void setup() {
        calc = new Calculator();
        System.out.println("  Setup complete");
    }

    @AfterEach
    public void teardown() {
        calc = null;
        System.out.println("  Teardown complete");
    }

    @Test(description = "Addition should work")
    public void testAddition() {
        Assert.assertEquals(5, calc.add(2, 3));
    }

    @Test(description = "Subtraction should work")
    public void testSubtraction() {
        Assert.assertEquals(1, calc.subtract(3, 2));
    }

    @Test(description = "This test fails")
    public void testFailure() {
        Assert.assertEquals(10, calc.add(2, 3));
    }
}

class Calculator {
    public int add(int a, int b) { return a + b; }
    public int subtract(int a, int b) { return a - b; }
}

// Main
public class TestFrameworkDemo {
    public static void main(String[] args) throws Exception {
        SimpleTestRunner runner = new SimpleTestRunner();
        runner.run(CalculatorTests.class);
    }
}
```

## Common Pitfalls

### Pitfall #1: Not Setting Accessible on Private Members

```java
Field privateField = clazz.getDeclaredField("privateData");
// privateField.get(instance);  // IllegalAccessException!

// Correct:
privateField.setAccessible(true);
Object value = privateField.get(instance);
```

### Pitfall #2: Wrong Retention Policy

```java
@Retention(RetentionPolicy.SOURCE)  // Won't be available at runtime!
public @interface MyAnnotation {
}

// Correct for runtime processing:
@Retention(RetentionPolicy.RUNTIME)
public @interface MyAnnotation {
}
```

### Pitfall #3: Forgetting to Handle Exceptions

```java
// Bad - swallows InvocationTargetException
method.invoke(instance);

// Good - handle the underlying exception
try {
    method.invoke(instance);
} catch (InvocationTargetException e) {
    Throwable cause = e.getCause();  // The actual exception
    // Handle appropriately
}
```

### Pitfall #4: Performance Issues with Reflection

```java
// Bad - reflection in tight loop
for (int i = 0; i < 1_000_000; i++) {
    Method method = clazz.getMethod("getValue");  // Slow!
    method.invoke(instance);
}

// Good - cache the Method
Method method = clazz.getMethod("getValue");
for (int i = 0; i < 1_000_000; i++) {
    method.invoke(instance);
}
```

## When to Use (and Not Use) Reflection

### ✅ Good Use Cases:

1. **Frameworks** (Spring, Hibernate, JUnit)
2. **Dependency injection containers**
3. **Testing frameworks**
4. **Serialization libraries**
5. **Plugin architectures**
6. **Development tools** (IDEs, debuggers)

### ❌ Avoid When:

1. **Performance is critical** - Reflection is slow
2. **Security is paramount** - Bypasses access controls
3. **Simple solutions exist** - Don't over-engineer
4. **Type safety matters** - Lose compile-time checking

## What We Learned

In this chapter, we:

- ✅ Used built-in annotations (`@Override`, `@Deprecated`, etc.)
- ✅ Created custom annotations with meta-annotations
- ✅ Inspected classes, methods, and fields with reflection
- ✅ Read annotations at runtime
- ✅ Built a simple dependency injection container
- ✅ Created a mini testing framework
- ✅ Understood when to use (and avoid) reflection

## Up Next

In **Chapter 18: Modules**, we'll explore Java's module system (JPMS) for better encapsulation and dependency management in large applications!

## 💡 Pro Tips

1. **Cache reflection results**: Don't look up methods/fields repeatedly
2. **Use `@Retention(RUNTIME)`**: For annotations you want to read at runtime
3. **Check accessibility**: Use `setAccessible(true)` for private members
4. **Handle `InvocationTargetException`**: Extract the cause for actual exception
5. **Consider alternatives**: Annotations + code generation often beats runtime reflection

## 📚 Further Reading

- **Annotations Tutorial**: https://docs.oracle.com/javase/tutorial/java/annotations/
- **Reflection API**: https://docs.oracle.com/javase/tutorial/reflect/
- **Annotation Processing**: https://docs.oracle.com/javase/8/docs/api/javax/annotation/processing/package-summary.html

---

**Next Chapter**: [Chapter 18: Modules (Java 9+ module system) →](chapter-18-modules.md)

**Previous Chapter**: [← Chapter 16: Concurrency Basics](chapter-16-concurrency-basics.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
