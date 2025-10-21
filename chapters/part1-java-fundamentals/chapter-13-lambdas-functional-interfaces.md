# Chapter 13: Lambdas and Functional Interfaces (Java's functional side)

> "Remember when implementing interfaces meant creating whole new classes or awkward anonymous inner classes? Java 8 introduced lambdas, and suddenly you could write `list.sort((a, b) -> a.compareTo(b))` instead of... well, a lot more code. Lambdas make Java feel less verbose and more expressive. Your code becomes clearer, your fingers get less tired, and everyone wins."

## Before Lambdas: The Old Way

Before Java 8, here's how you'd sort a list with custom logic:

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

// Using anonymous inner class (verbose!)
Collections.sort(names, new Comparator<String>() {
    @Override
    public int compare(String s1, String s2) {
        return s1.compareTo(s2);
    }
});
```

That's a lot of boilerplate for one line of actual logic!

## After Lambdas: The Modern Way

With lambdas:

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

// Using lambda (concise!)
Collections.sort(names, (s1, s2) -> s1.compareTo(s2));

// Even shorter with method reference
Collections.sort(names, String::compareTo);

// Or using List.sort()
names.sort(String::compareTo);
```

Much better!

## Lambda Syntax

A lambda expression has this structure:

```
(parameters) -> expression

or

(parameters) -> { statements; }
```

### Examples

```java
// No parameters
() -> System.out.println("Hello")
() -> 42
() -> { return 42; }

// One parameter (parentheses optional)
x -> x * x
x -> System.out.println(x)
(x) -> x * x  // Parentheses optional but allowed

// Multiple parameters
(x, y) -> x + y
(x, y) -> {
    int sum = x + y;
    return sum;
}

// With type declarations (usually inferred)
(int x, int y) -> x + y
(String s) -> s.length()
```

### Lambda vs. Anonymous Inner Class

```java
// Anonymous inner class
Runnable r1 = new Runnable() {
    @Override
    public void run() {
        System.out.println("Running");
    }
};

// Lambda (much shorter!)
Runnable r2 = () -> System.out.println("Running");

new Thread(r1).start();
new Thread(r2).start();

// Inline
new Thread(() -> System.out.println("Running")).start();
```

## Functional Interfaces

A **functional interface** has exactly one abstract method. Lambdas implement functional interfaces.

### Common Functional Interfaces

Java provides many functional interfaces in `java.util.function`:

#### Predicate<T> - Test a condition

```java
import java.util.function.Predicate;

Predicate<String> isEmpty = s -> s.isEmpty();
Predicate<Integer> isEven = n -> n % 2 == 0;
Predicate<String> isLong = s -> s.length() > 10;

System.out.println(isEmpty.test(""));      // true
System.out.println(isEven.test(4));        // true
System.out.println(isLong.test("Hello"));  // false
```

#### Function<T, R> - Transform input to output

```java
import java.util.function.Function;

Function<String, Integer> length = s -> s.length();
Function<Integer, Integer> square = n -> n * n;
Function<String, String> upper = s -> s.toUpperCase();

System.out.println(length.apply("Hello"));   // 5
System.out.println(square.apply(5));         // 25
System.out.println(upper.apply("hello"));    // HELLO
```

#### Consumer<T> - Accept input, no output

```java
import java.util.function.Consumer;

Consumer<String> print = s -> System.out.println(s);
Consumer<String> printUpper = s -> System.out.println(s.toUpperCase());

print.accept("Hello");        // Hello
printUpper.accept("Hello");   // HELLO
```

#### Supplier<T> - Provide output, no input

```java
import java.util.function.Supplier;

Supplier<Double> random = () -> Math.random();
Supplier<String> greeting = () -> "Hello!";

System.out.println(random.get());    // Random number
System.out.println(greeting.get());  // Hello!
```

#### BiFunction<T, U, R> - Two inputs, one output

```java
import java.util.function.BiFunction;

BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
BiFunction<String, String, String> concat = (a, b) -> a + b;

System.out.println(add.apply(5, 3));           // 8
System.out.println(concat.apply("Hello", " World"));  // Hello World
```

### Summary of Common Functional Interfaces

| Interface | Method | Parameters | Return | Use Case |
|-----------|--------|------------|--------|----------|
| `Predicate<T>` | `test(T)` | 1 | boolean | Testing conditions |
| `Function<T,R>` | `apply(T)` | 1 | R | Transforming values |
| `Consumer<T>` | `accept(T)` | 1 | void | Side effects |
| `Supplier<T>` | `get()` | 0 | T | Providing values |
| `UnaryOperator<T>` | `apply(T)` | 1 | T | Same type transformation |
| `BinaryOperator<T>` | `apply(T,T)` | 2 | T | Combining two values |
| `BiPredicate<T,U>` | `test(T,U)` | 2 | boolean | Testing two inputs |
| `BiFunction<T,U,R>` | `apply(T,U)` | 2 | R | Transforming two inputs |
| `BiConsumer<T,U>` | `accept(T,U)` | 2 | void | Two-input side effects |

## Creating Custom Functional Interfaces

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
}
```

Usage:

```java
Calculator add = (a, b) -> a + b;
Calculator multiply = (a, b) -> a * b;
Calculator max = (a, b) -> a > b ? a : b;

System.out.println(add.calculate(5, 3));       // 8
System.out.println(multiply.calculate(5, 3));  // 15
System.out.println(max.calculate(5, 3));       // 5
```

## Method References

Shorthand for lambdas that just call a method:

### Static Method Reference

```java
// Lambda
Function<String, Integer> parser1 = s -> Integer.parseInt(s);

// Method reference
Function<String, Integer> parser2 = Integer::parseInt;

System.out.println(parser2.apply("42"));  // 42
```

### Instance Method Reference

```java
String text = "Hello";

// Lambda
Supplier<Integer> length1 = () -> text.length();

// Method reference
Supplier<Integer> length2 = text::length;

System.out.println(length2.get());  // 5
```

### Instance Method Reference (Arbitrary Object)

```java
// Lambda
Function<String, String> upper1 = s -> s.toUpperCase();

// Method reference
Function<String, String> upper2 = String::toUpperCase;

System.out.println(upper2.apply("hello"));  // HELLO
```

### Constructor Reference

```java
// Lambda
Supplier<ArrayList<String>> list1 = () -> new ArrayList<>();

// Constructor reference
Supplier<ArrayList<String>> list2 = ArrayList::new;

ArrayList<String> myList = list2.get();
```

```java
// With parameters
Function<Integer, ArrayList<String>> listWithCapacity = ArrayList::new;

ArrayList<String> list = listWithCapacity.apply(100);  // Capacity 100
```

## Lambdas with Collections

Lambdas shine when working with collections:

### forEach

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

// Lambda
names.forEach(name -> System.out.println(name));

// Method reference
names.forEach(System.out::println);
```

### removeIf

```java
List<String> names = new ArrayList<>(Arrays.asList("Alice", "Bob", "Charlie", "David"));

// Remove names starting with 'A'
names.removeIf(name -> name.startsWith("A"));

System.out.println(names);  // [Bob, Charlie, David]
```

### sort

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

// Sort by length
names.sort((a, b) -> Integer.compare(a.length(), b.length()));

// Or using Comparator methods
names.sort(Comparator.comparingInt(String::length));

System.out.println(names);  // [Bob, Alice, Charlie]
```

### replaceAll

```java
List<String> names = Arrays.asList("alice", "bob", "charlie");

names.replaceAll(name -> name.toUpperCase());

System.out.println(names);  // [ALICE, BOB, CHARLIE]

// Or with method reference
names.replaceAll(String::toUpperCase);
```

## Composing Functions

Functional interfaces provide methods to combine lambdas:

### Predicate Composition

```java
Predicate<String> startsWithA = s -> s.startsWith("A");
Predicate<String> endsWithE = s -> s.endsWith("e");

// AND
Predicate<String> startsWithAAndEndsWithE = startsWithA.and(endsWithE);

// OR
Predicate<String> startsWithAOrEndsWithE = startsWithA.or(endsWithE);

// NOT
Predicate<String> doesNotStartWithA = startsWithA.negate();

System.out.println(startsWithAAndEndsWithE.test("Alice"));  // true
System.out.println(startsWithAOrEndsWithE.test("Bob"));     // false
System.out.println(doesNotStartWithA.test("Bob"));          // true
```

### Function Composition

```java
Function<String, String> trim = String::trim;
Function<String, String> upper = String::toUpperCase;

// Compose: apply trim, then upper
Function<String, String> trimThenUpper = trim.andThen(upper);

// Or: apply upper, then trim (different order)
Function<String, String> upperThenTrim = trim.compose(upper);

System.out.println(trimThenUpper.apply("  hello  "));  // "HELLO"
```

## Variable Capture and Effectively Final

Lambdas can access variables from enclosing scope, but they must be **effectively final**:

```java
int factor = 2;

Function<Integer, Integer> multiply = n -> n * factor;  // OK

System.out.println(multiply.apply(5));  // 10

// factor = 3;  // Error! factor must be effectively final

// This would break:
// System.out.println(multiply.apply(5));  // What would this print?
```

**Effectively final** means the variable is not declared `final`, but it's never modified after initialization.

```java
int x = 10;  // Effectively final

Runnable r = () -> System.out.println(x);  // OK

// x = 20;  // Error! Would make x not effectively final
```

## 🎯 Mini-Project: Data Processor Pipeline

Create a flexible data processing pipeline using lambdas.

**Requirements**:
1. Filter, transform, and validate data
2. Composable processing steps
3. Error handling
4. Logging

**Template**:

```java
import java.util.*;
import java.util.function.*;

public class DataProcessor<T> {
    private final List<T> data;

    public DataProcessor(List<T> data) {
        this.data = new ArrayList<>(data);
    }

    // Filter data
    public DataProcessor<T> filter(Predicate<T> predicate) {
        data.removeIf(predicate.negate());
        return this;
    }

    // Transform data
    public <R> DataProcessor<R> map(Function<T, R> mapper) {
        List<R> transformed = new ArrayList<>();
        data.forEach(item -> transformed.add(mapper.apply(item)));
        return new DataProcessor<>(transformed);
    }

    // Apply action to each element
    public DataProcessor<T> peek(Consumer<T> action) {
        data.forEach(action);
        return this;
    }

    // Get results
    public List<T> toList() {
        return new ArrayList<>(data);
    }

    // Reduce to single value
    public Optional<T> reduce(BinaryOperator<T> accumulator) {
        return data.stream().reduce(accumulator);
    }

    public static void main(String[] args) {
        List<String> words = Arrays.asList("hello", "world", "java", "lambda", "functional");

        // Process data
        List<String> result = new DataProcessor<>(words)
            .filter(s -> s.length() > 4)           // Keep long words
            .peek(s -> System.out.println("Processing: " + s))
            .map(String::toUpperCase)               // Uppercase
            .filter(s -> s.contains("A"))          // Contains 'A'
            .toList();

        System.out.println("Result: " + result);
        // Output: [LAMBDA]

        // Example with numbers
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        Integer sum = new DataProcessor<>(numbers)
            .filter(n -> n % 2 == 0)                // Even numbers
            .peek(n -> System.out.println("Even: " + n))
            .map(n -> n * n)                        // Square
            .reduce((a, b) -> a + b)                // Sum
            .orElse(0);

        System.out.println("Sum of squares of evens: " + sum);  // 220
    }
}
```

## Common Pitfalls

### Pitfall #1: Modifying Captured Variables

```java
int count = 0;

Consumer<String> counter = s -> {
    // count++;  // Error! Can't modify captured variable
};
```

Use an array or AtomicInteger as a workaround:

```java
int[] count = {0};

Consumer<String> counter = s -> count[0]++;  // Works (modifying array content, not variable)
```

### Pitfall #2: Overusing Lambdas

```java
// Too complex - hard to read
list.stream()
    .filter(x -> x != null && x.length() > 0 && x.startsWith("A") && !x.contains("X"))
    .forEach(x -> {
        String processed = x.trim().toUpperCase();
        if (processed.length() > 10) {
            System.out.println("Long: " + processed);
        } else {
            System.out.println("Short: " + processed);
        }
    });

// Better - extract to methods
list.stream()
    .filter(this::isValid)
    .forEach(this::processAndPrint);
```

### Pitfall #3: Forgetting Lambdas Create New Scope

```java
int x = 10;

Runnable r = () -> {
    int x = 20;  // Error! Variable 'x' is already defined
};
```

## What We Learned

In this chapter, we:

- ✅ Mastered lambda syntax
- ✅ Used functional interfaces (Predicate, Function, Consumer, Supplier)
- ✅ Leveraged method references
- ✅ Composed functions and predicates
- ✅ Applied lambdas to collections
- ✅ Understood variable capture and effectively final

## Up Next

In **Chapter 14: Streams API**, we'll take lambdas to the next level with Java's Stream API for powerful, declarative collection processing. Filter, map, reduce, and more!

## 💡 Pro Tips

1. **Use method references when possible**: More concise than lambdas
2. **Keep lambdas short**: If it's complex, extract to a method
3. **Remember effectively final**: Captured variables can't be modified
4. **Use built-in functional interfaces**: Don't create custom ones unless needed

## 📚 Further Reading

- **Lambda Tutorial**: https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html
- **Functional Interfaces**: https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html
- **Method References**: https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html

---

**Next Chapter**: [Chapter 14: Streams API (collection processing, declaratively) →](chapter-14-streams-api.md)

**Previous Chapter**: [← Chapter 12: Strings, StringBuilder, and Text Processing](chapter-12-strings-text-processing.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
