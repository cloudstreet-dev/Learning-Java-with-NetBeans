# Chapter 14: Streams API (collection processing, declaratively)

> "The Stream API is like SQL for Java collections. Instead of writing loops, you declare what you want: 'Give me all the even numbers, squared, sorted, as a list.' The API figures out how to do it efficiently. It's declarative, it's expressive, and once you get used to it, you'll never want to write another for loop."

## What is the Stream API?

A **Stream** is a sequence of elements that supports sequential and parallel aggregate operations. Think of it as a pipeline for processing data.

**Key points**:
- Streams don't store data (they pull from a source like a collection)
- Streams are lazy (operations aren't executed until needed)
- Streams can be infinite
- Stream operations are composable
- Streams can be parallelized easily

### Streams vs. Collections

```java
// Collection approach
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David");
List<String> result = new ArrayList<>();

for (String name : names) {
    if (name.length() > 3) {
        String upper = name.toUpperCase();
        result.add(upper);
    }
}

Collections.sort(result);

// Stream approach
List<String> result = names.stream()
    .filter(name -> name.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```

The stream version is:
- More declarative (what, not how)
- More readable (operations are explicit)
- More composable (easy to add/remove steps)
- Potentially more efficient (lazy evaluation, parallelizable)

## Creating Streams

### From Collections

```java
List<String> list = Arrays.asList("A", "B", "C");
Stream<String> stream = list.stream();
```

### From Arrays

```java
String[] array = {"A", "B", "C"};
Stream<String> stream = Arrays.stream(array);
```

### From Values

```java
Stream<String> stream = Stream.of("A", "B", "C");
```

### From Files

```java
try (Stream<String> lines = Files.lines(Paths.get("file.txt"))) {
    lines.forEach(System.out::println);
} catch (IOException e) {
    e.printStackTrace();
}
```

### Infinite Streams

```java
// Infinite stream of random numbers
Stream<Double> randoms = Stream.generate(Math::random);

// Infinite sequence: 0, 1, 2, 3, ...
Stream<Integer> numbers = Stream.iterate(0, n -> n + 1);

// Limited infinite streams
randoms.limit(10).forEach(System.out::println);  // Only 10 numbers
```

### Ranges

```java
// 0, 1, 2, 3, 4
IntStream.range(0, 5).forEach(System.out::println);

// 0, 1, 2, 3, 4, 5
IntStream.rangeClosed(0, 5).forEach(System.out::println);
```

## Intermediate Operations

Intermediate operations return a new stream and are **lazy** (not executed until a terminal operation is called).

### filter() - Keep elements matching a condition

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

List<Integer> evens = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());

System.out.println(evens);  // [2, 4, 6, 8, 10]
```

### map() - Transform elements

```java
List<String> names = Arrays.asList("alice", "bob", "charlie");

List<String> upperNames = names.stream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

System.out.println(upperNames);  // [ALICE, BOB, CHARLIE]
```

### flatMap() - Flatten nested structures

```java
List<List<Integer>> nested = Arrays.asList(
    Arrays.asList(1, 2, 3),
    Arrays.asList(4, 5),
    Arrays.asList(6, 7, 8, 9)
);

List<Integer> flattened = nested.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList());

System.out.println(flattened);  // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### distinct() - Remove duplicates

```java
List<Integer> numbers = Arrays.asList(1, 2, 2, 3, 3, 3, 4);

List<Integer> unique = numbers.stream()
    .distinct()
    .collect(Collectors.toList());

System.out.println(unique);  // [1, 2, 3, 4]
```

### sorted() - Sort elements

```java
List<String> names = Arrays.asList("Charlie", "Alice", "Bob");

// Natural order
List<String> sorted = names.stream()
    .sorted()
    .collect(Collectors.toList());

System.out.println(sorted);  // [Alice, Bob, Charlie]

// Custom comparator
List<String> byLength = names.stream()
    .sorted(Comparator.comparingInt(String::length))
    .collect(Collectors.toList());

System.out.println(byLength);  // [Bob, Alice, Charlie]
```

### limit() and skip()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// First 5
List<Integer> first5 = numbers.stream()
    .limit(5)
    .collect(Collectors.toList());

System.out.println(first5);  // [1, 2, 3, 4, 5]

// Skip first 5, take next 3
List<Integer> middle = numbers.stream()
    .skip(5)
    .limit(3)
    .collect(Collectors.toList());

System.out.println(middle);  // [6, 7, 8]
```

### peek() - Perform action without modifying stream

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

List<Integer> result = numbers.stream()
    .filter(n -> n % 2 == 0)
    .peek(n -> System.out.println("Filtered: " + n))
    .map(n -> n * n)
    .peek(n -> System.out.println("Mapped: " + n))
    .collect(Collectors.toList());

// Output:
// Filtered: 2
// Mapped: 4
// Filtered: 4
// Mapped: 16
```

## Terminal Operations

Terminal operations produce a result or side-effect and **trigger execution** of the stream pipeline.

### collect() - Gather elements

```java
// To List
List<String> list = stream.collect(Collectors.toList());

// To Set
Set<String> set = stream.collect(Collectors.toSet());

// To Map
Map<String, Integer> map = names.stream()
    .collect(Collectors.toMap(
        name -> name,
        name -> name.length()
    ));

// Joining strings
String joined = names.stream()
    .collect(Collectors.joining(", "));
```

### forEach() - Perform action on each element

```java
numbers.stream()
    .filter(n -> n % 2 == 0)
    .forEach(System.out::println);
```

### count() - Count elements

```java
long count = numbers.stream()
    .filter(n -> n > 5)
    .count();

System.out.println(count);
```

### anyMatch(), allMatch(), noneMatch()

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

boolean hasEven = numbers.stream()
    .anyMatch(n -> n % 2 == 0);  // true

boolean allPositive = numbers.stream()
    .allMatch(n -> n > 0);  // true

boolean noNegative = numbers.stream()
    .noneMatch(n -> n < 0);  // true
```

### findFirst() and findAny()

```java
Optional<Integer> first = numbers.stream()
    .filter(n -> n > 3)
    .findFirst();  // Optional[4]

Optional<Integer> any = numbers.stream()
    .filter(n -> n > 3)
    .findAny();  // Optional[4] (or any matching element in parallel streams)
```

### reduce() - Combine elements

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Sum
int sum = numbers.stream()
    .reduce(0, (a, b) -> a + b);
System.out.println(sum);  // 15

// Or with Integer::sum
int sum2 = numbers.stream()
    .reduce(0, Integer::sum);

// Product
int product = numbers.stream()
    .reduce(1, (a, b) -> a * b);
System.out.println(product);  // 120

// Max
Optional<Integer> max = numbers.stream()
    .reduce((a, b) -> a > b ? a : b);
System.out.println(max.get());  // 5

// Or with Integer::max
Optional<Integer> max2 = numbers.stream()
    .reduce(Integer::max);
```

### min() and max()

```java
Optional<Integer> min = numbers.stream().min(Integer::compare);
Optional<Integer> max = numbers.stream().max(Integer::compare);

System.out.println(min.get());  // 1
System.out.println(max.get());  // 5
```

## Collectors

The `Collectors` class provides many useful collectors:

### Basic Collectors

```java
// To List
List<String> list = stream.collect(Collectors.toList());

// To Set
Set<String> set = stream.collect(Collectors.toSet());

// To specific collection
ArrayList<String> arrayList = stream.collect(Collectors.toCollection(ArrayList::new));
TreeSet<String> treeSet = stream.collect(Collectors.toCollection(TreeSet::new));
```

### Joining

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

String joined = names.stream()
    .collect(Collectors.joining(", "));
// "Alice, Bob, Charlie"

String withBrackets = names.stream()
    .collect(Collectors.joining(", ", "[", "]"));
// "[Alice, Bob, Charlie]"
```

### Grouping

```java
List<String> names = Arrays.asList("Alice", "Bob", "Charlie", "David", "Eve");

Map<Integer, List<String>> byLength = names.stream()
    .collect(Collectors.groupingBy(String::length));

System.out.println(byLength);
// {3=[Bob, Eve], 5=[Alice, David], 7=[Charlie]}
```

### Partitioning

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

Map<Boolean, List<Integer>> partitioned = numbers.stream()
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println(partitioned.get(true));   // [2, 4, 6, 8, 10]
System.out.println(partitioned.get(false));  // [1, 3, 5, 7, 9]
```

### Counting, Summing, Averaging

```java
long count = names.stream()
    .collect(Collectors.counting());

int totalLength = names.stream()
    .collect(Collectors.summingInt(String::length));

double avgLength = names.stream()
    .collect(Collectors.averagingInt(String::length));

IntSummaryStatistics stats = names.stream()
    .collect(Collectors.summarizingInt(String::length));

System.out.println(stats);
// IntSummaryStatistics{count=5, sum=24, min=3, average=4.800000, max=7}
```

### Mapping and Collecting

```java
Set<Integer> lengths = names.stream()
    .collect(Collectors.mapping(
        String::length,
        Collectors.toSet()
    ));

System.out.println(lengths);  // [3, 5, 7]
```

## Parallel Streams

Process streams in parallel for better performance on multi-core systems:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Sequential
int sum = numbers.stream()
    .map(n -> n * n)
    .reduce(0, Integer::sum);

// Parallel
int parallelSum = numbers.parallelStream()
    .map(n -> n * n)
    .reduce(0, Integer::sum);

// Or convert to parallel
int sum2 = numbers.stream()
    .parallel()
    .map(n -> n * n)
    .reduce(0, Integer::sum);
```

**When to use parallel streams**:
- Large datasets
- CPU-intensive operations
- Operations are stateless and independent

**When NOT to use**:
- Small datasets (overhead not worth it)
- Operations have side-effects
- Order matters
- I/O-bound operations

## Real-World Examples

### Processing User Data

```java
class User {
    String name;
    int age;
    String city;

    // Constructor, getters omitted
}

List<User> users = Arrays.asList(
    new User("Alice", 30, "NYC"),
    new User("Bob", 25, "LA"),
    new User("Charlie", 35, "NYC"),
    new User("David", 28, "SF")
);

// Find all users over 25 in NYC, sorted by name
List<String> result = users.stream()
    .filter(u -> u.age > 25)
    .filter(u -> u.city.equals("NYC"))
    .sorted(Comparator.comparing(u -> u.name))
    .map(u -> u.name)
    .collect(Collectors.toList());

// Group users by city
Map<String, List<User>> byCity = users.stream()
    .collect(Collectors.groupingBy(u -> u.city));

// Average age by city
Map<String, Double> avgAgeByCity = users.stream()
    .collect(Collectors.groupingBy(
        u -> u.city,
        Collectors.averagingInt(u -> u.age)
    ));
```

### File Processing

```java
try (Stream<String> lines = Files.lines(Paths.get("data.csv"))) {
    Map<String, Long> wordFrequency = lines
        .flatMap(line -> Arrays.stream(line.split(",")))
        .map(String::trim)
        .map(String::toLowerCase)
        .collect(Collectors.groupingBy(
            word -> word,
            Collectors.counting()
        ));

    wordFrequency.entrySet().stream()
        .sorted((e1, e2) -> e2.getValue().compareTo(e1.getValue()))
        .limit(10)
        .forEach(e -> System.out.println(e.getKey() + ": " + e.getValue()));

} catch (IOException e) {
    e.printStackTrace();
}
```

## 🎯 Mini-Project: Student Grade Analyzer

Analyze student grades using streams.

**Template**:

```java
import java.util.*;
import java.util.stream.Collectors;

class Student {
    String name;
    int grade;
    String subject;

    public Student(String name, int grade, String subject) {
        this.name = name;
        this.grade = grade;
        this.subject = subject;
    }

    public String getName() { return name; }
    public int getGrade() { return grade; }
    public String getSubject() { return subject; }
}

public class GradeAnalyzer {
    public static void main(String[] args) {
        List<Student> students = Arrays.asList(
            new Student("Alice", 85, "Math"),
            new Student("Bob", 92, "Math"),
            new Student("Alice", 78, "Science"),
            new Student("Charlie", 95, "Math"),
            new Student("Bob", 88, "Science"),
            new Student("Charlie", 90, "Science")
        );

        // Average grade per subject
        Map<String, Double> avgBySubject = students.stream()
            .collect(Collectors.groupingBy(
                Student::getSubject,
                Collectors.averagingInt(Student::getGrade)
            ));

        System.out.println("Average by subject: " + avgBySubject);

        // Top 3 students overall
        List<String> top3 = students.stream()
            .collect(Collectors.groupingBy(
                Student::getName,
                Collectors.averagingInt(Student::getGrade)
            ))
            .entrySet().stream()
            .sorted((e1, e2) -> e2.getValue().compareTo(e1.getValue()))
            .limit(3)
            .map(Map.Entry::getKey)
            .collect(Collectors.toList());

        System.out.println("Top 3 students: " + top3);

        // Students passing all subjects (grade >= 70)
        Set<String> passingStudents = students.stream()
            .collect(Collectors.groupingBy(
                Student::getName,
                Collectors.minBy(Comparator.comparingInt(Student::getGrade))
            ))
            .entrySet().stream()
            .filter(e -> e.getValue().isPresent() && e.getValue().get().getGrade() >= 70)
            .map(Map.Entry::getKey)
            .collect(Collectors.toSet());

        System.out.println("Passing all subjects: " + passingStudents);
    }
}
```

## Common Pitfalls

### Pitfall #1: Reusing Streams

```java
Stream<String> stream = names.stream();
stream.forEach(System.out::println);  // OK
// stream.count();  // Error! Stream already consumed
```

Streams can only be used once. Create a new stream if needed.

### Pitfall #2: Side Effects in Streams

```java
List<Integer> results = new ArrayList<>();

// Bad - side effect
numbers.stream()
    .filter(n -> n % 2 == 0)
    .forEach(results::add);  // Modifying external state

// Good - use collect
List<Integer> results = numbers.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
```

### Pitfall #3: Assuming Order in Parallel Streams

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

// Order not guaranteed in parallel streams
numbers.parallelStream()
    .forEach(System.out::println);  // Might print in any order

// Use forEachOrdered if order matters
numbers.parallelStream()
    .forEachOrdered(System.out::println);  // Prints in order
```

## What We Learned

In this chapter, we:

- ✅ Created streams from various sources
- ✅ Used intermediate operations (filter, map, flatMap, sorted)
- ✅ Applied terminal operations (collect, reduce, forEach)
- ✅ Leveraged collectors for grouping, partitioning, and aggregating
- ✅ Understood parallel streams
- ✅ Built real-world data processing pipelines

## Up Next

In **Chapter 15: Optional and Null Safety**, we'll learn how to handle the absence of values safely, eliminating NullPointerExceptions!

## 💡 Pro Tips

1. **Think declaratively**: What you want, not how to get it
2. **Use method references**: More concise and readable
3. **Don't overuse parallel streams**: Measure before optimizing
4. **Collect to specific types**: Use `toCollection()` for specific implementations

## 📚 Further Reading

- **Stream API**: https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html
- **Collectors**: https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collectors.html
- **Stream Tutorial**: https://docs.oracle.com/javase/tutorial/collections/streams/

---

**Next Chapter**: [Chapter 15: Optional and Null Safety (goodbye NullPointerException... mostly) →](chapter-15-optional-null-safety.md)

**Previous Chapter**: [← Chapter 13: Lambdas and Functional Interfaces](chapter-13-lambdas-functional-interfaces.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
