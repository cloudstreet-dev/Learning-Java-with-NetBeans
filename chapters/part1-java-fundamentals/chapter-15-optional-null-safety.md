# Chapter 15: Optional and Null Safety (goodbye NullPointerException... mostly)

> "NullPointerException is the billion-dollar mistake. Sir Tony Hoare, who invented null references, calls it his 'billion-dollar mistake' because of all the bugs, crashes, and security issues it's caused. Java's `Optional` won't eliminate NPEs entirely, but it makes it much clearer when a value might be absent, forcing you to handle that case explicitly. It's like defensive driving for your code."

## The Null Problem

Null is everywhere in Java:

```java
public String getUserEmail(int userId) {
    User user = database.findUser(userId);
    return user.getEmail();  // NullPointerException if user is null!
}
```

Traditional solution: null checks everywhere:

```java
public String getUserEmail(int userId) {
    User user = database.findUser(userId);
    if (user != null) {
        String email = user.getEmail();
        if (email != null) {
            return email;
        }
    }
    return "unknown@example.com";
}
```

This gets verbose quickly!

## Enter Optional

`Optional<T>` is a container that may or may not contain a non-null value:

```java
import java.util.Optional;

public Optional<String> getUserEmail(int userId) {
    Optional<User> user = database.findUser(userId);  // Returns Optional<User>
    return user.map(User::getEmail);  // Returns Optional<String>
}
```

Now callers **know** the email might be absent and must handle it:

```java
Optional<String> email = getUserEmail(42);

// Option 1: Provide a default value
String emailOrDefault = email.orElse("unknown@example.com");

// Option 2: Throw exception if absent
String emailOrThrow = email.orElseThrow(() -> new UserNotFoundException());

// Option 3: Only proceed if present
email.ifPresent(e -> System.out.println("Email: " + e));
```

## Creating Optionals

### Optional.of() - Value must not be null

```java
Optional<String> opt = Optional.of("Hello");
// Optional<String> bad = Optional.of(null);  // NullPointerException!
```

### Optional.ofNullable() - Value might be null

```java
String value = getValueThatMightBeNull();
Optional<String> opt = Optional.ofNullable(value);  // Safe
```

### Optional.empty() - Empty Optional

```java
Optional<String> empty = Optional.empty();
```

## Checking if Value is Present

### isPresent() and isEmpty()

```java
Optional<String> opt = Optional.of("Hello");

if (opt.isPresent()) {
    System.out.println("Value: " + opt.get());
}

if (opt.isEmpty()) {  // Java 11+
    System.out.println("No value");
}
```

### get() - Get value (unsafe!)

```java
Optional<String> opt = Optional.of("Hello");
String value = opt.get();  // "Hello"

Optional<String> empty = Optional.empty();
// String bad = empty.get();  // NoSuchElementException!
```

**Warning**: Only use `get()` if you're absolutely sure the value is present. Better to use other methods.

## Extracting Values Safely

### orElse() - Provide default value

```java
Optional<String> opt = Optional.empty();

String value = opt.orElse("default");
System.out.println(value);  // "default"
```

### orElseGet() - Compute default value

```java
Optional<String> opt = Optional.empty();

// orElseGet takes a Supplier - only called if value is absent
String value = opt.orElseGet(() -> expensiveComputation());

// Difference from orElse:
String value1 = opt.orElse(expensiveComputation());     // Always called
String value2 = opt.orElseGet(() -> expensiveComputation());  // Only if empty
```

### orElseThrow() - Throw exception if absent

```java
Optional<String> opt = Optional.empty();

// Throw default exception
// String value = opt.orElseThrow();  // NoSuchElementException

// Throw custom exception
String value = opt.orElseThrow(() -> new IllegalStateException("Value missing!"));
```

## Conditional Actions

### ifPresent() - Do something if present

```java
Optional<String> opt = Optional.of("Hello");

opt.ifPresent(value -> System.out.println("Found: " + value));

// Won't print anything
Optional.empty().ifPresent(value -> System.out.println("Found: " + value));
```

### ifPresentOrElse() - Do one thing if present, another if not (Java 9+)

```java
Optional<String> opt = Optional.of("Hello");

opt.ifPresentOrElse(
    value -> System.out.println("Found: " + value),
    () -> System.out.println("Not found")
);
```

## Transforming Optionals

### map() - Transform the value if present

```java
Optional<String> name = Optional.of("alice");

Optional<String> upper = name.map(String::toUpperCase);
System.out.println(upper.get());  // "ALICE"

Optional<Integer> length = name.map(String::length);
System.out.println(length.get());  // 5

// If empty, map returns empty
Optional<String> empty = Optional.empty();
Optional<String> result = empty.map(String::toUpperCase);
System.out.println(result.isEmpty());  // true
```

### flatMap() - Transform to Optional

```java
class Person {
    Optional<String> getEmail() {
        return Optional.of("person@example.com");
    }
}

Optional<Person> person = Optional.of(new Person());

// map would give Optional<Optional<String>>
// Optional<Optional<String>> nested = person.map(Person::getEmail);

// flatMap unwraps the inner Optional
Optional<String> email = person.flatMap(Person::getEmail);
System.out.println(email.get());  // "person@example.com"
```

### filter() - Keep value only if it matches condition

```java
Optional<String> name = Optional.of("Alice");

Optional<String> longName = name.filter(s -> s.length() > 10);
System.out.println(longName.isEmpty());  // true (Alice is not > 10 chars)

Optional<String> shortName = name.filter(s -> s.length() > 3);
System.out.println(shortName.isPresent());  // true
```

## Chaining Operations

Optional really shines when chaining operations:

```java
public Optional<String> findUserEmail(int userId) {
    return findUser(userId)                    // Optional<User>
        .filter(user -> user.isActive())       // Optional<User>
        .map(User::getEmail)                   // Optional<String>
        .filter(email -> email.contains("@"))  // Optional<String>
        .map(String::toLowerCase);             // Optional<String>
}

// Usage
String email = findUserEmail(42)
    .orElse("no-email@example.com");
```

## Converting to Stream (Java 9+)

```java
Optional<String> opt = Optional.of("Hello");

opt.stream()
    .map(String::toUpperCase)
    .forEach(System.out::println);  // HELLO

// Useful for combining optionals with streams
List<Optional<String>> optionals = Arrays.asList(
    Optional.of("Alice"),
    Optional.empty(),
    Optional.of("Bob"),
    Optional.empty(),
    Optional.of("Charlie")
);

List<String> names = optionals.stream()
    .flatMap(Optional::stream)  // Unwrap optionals
    .collect(Collectors.toList());

System.out.println(names);  // [Alice, Bob, Charlie]
```

## Real-World Examples

### Safe Property Access

```java
class Address {
    String street;
    String city;
    String zipCode;

    Optional<String> getZipCode() {
        return Optional.ofNullable(zipCode);
    }
}

class User {
    String name;
    Address address;

    Optional<Address> getAddress() {
        return Optional.ofNullable(address);
    }
}

// Safe chain
Optional<User> user = findUser(42);

String zipCode = user
    .flatMap(User::getAddress)
    .flatMap(Address::getZipCode)
    .orElse("00000");
```

### Configuration with Defaults

```java
class Config {
    private Map<String, String> settings = new HashMap<>();

    public Optional<String> get(String key) {
        return Optional.ofNullable(settings.get(key));
    }

    public int getPort() {
        return get("port")
            .map(Integer::parseInt)
            .orElse(8080);  // Default port
    }

    public String getHost() {
        return get("host")
            .orElse("localhost");
    }

    public boolean isDebugMode() {
        return get("debug")
            .map(Boolean::parseBoolean)
            .orElse(false);
    }
}
```

### Repository Pattern

```java
interface UserRepository {
    Optional<User> findById(int id);
    Optional<User> findByEmail(String email);
    List<User> findAll();
}

class UserService {
    private UserRepository repository;

    public String getUserName(int id) {
        return repository.findById(id)
            .map(User::getName)
            .orElse("Unknown User");
    }

    public void updateEmail(int id, String newEmail) {
        repository.findById(id)
            .ifPresentOrElse(
                user -> user.setEmail(newEmail),
                () -> System.out.println("User not found")
            );
    }

    public boolean isAdmin(int id) {
        return repository.findById(id)
            .map(User::isAdmin)
            .orElse(false);
    }
}
```

## When to Use Optional

### ✅ DO use Optional:

1. **As a return type** when a value might legitimately be absent
```java
public Optional<User> findUser(int id) { ... }
```

2. **As a method parameter** when the parameter is genuinely optional
```java
public void sendEmail(String to, Optional<String> cc) { ... }
```

3. **In streams** to handle missing values
```java
users.stream()
    .map(this::findEmail)  // Returns Optional<String>
    .flatMap(Optional::stream)
    .collect(Collectors.toList());
```

### ❌ DON'T use Optional:

1. **For fields** - Wastes memory, not serializable
```java
// Bad
class User {
    private Optional<String> email;  // Don't do this
}

// Good
class User {
    private String email;  // Can be null

    public Optional<String> getEmail() {
        return Optional.ofNullable(email);
    }
}
```

2. **For collections** - Use empty collections instead
```java
// Bad
public Optional<List<User>> getUsers() { ... }

// Good
public List<User> getUsers() {
    return users != null ? users : Collections.emptyList();
}
```

3. **For primitive types** - Use OptionalInt, OptionalLong, OptionalDouble
```java
// Bad
Optional<Integer> count = Optional.of(42);

// Good
OptionalInt count = OptionalInt.of(42);
```

## Primitive Optionals

For better performance with primitives:

```java
OptionalInt optInt = OptionalInt.of(42);
OptionalLong optLong = OptionalLong.of(42L);
OptionalDouble optDouble = OptionalDouble.of(3.14);

// Methods are similar
optInt.ifPresent(System.out::println);
int value = optInt.orElse(0);
int result = optInt.orElseThrow();
```

## 🎯 Mini-Project: Safe Data Processor

Create a data processing pipeline that safely handles missing values.

**Template**:

```java
import java.util.*;
import java.util.stream.Collectors;

class DataRecord {
    private String id;
    private String name;
    private Integer age;
    private String email;

    public DataRecord(String id, String name, Integer age, String email) {
        this.id = id;
        this.name = name;
        this.age = age;
        this.email = email;
    }

    public String getId() { return id; }

    public Optional<String> getName() {
        return Optional.ofNullable(name);
    }

    public OptionalInt getAge() {
        return age != null ? OptionalInt.of(age) : OptionalInt.empty();
    }

    public Optional<String> getEmail() {
        return Optional.ofNullable(email);
    }
}

public class DataProcessor {
    private List<DataRecord> records;

    public DataProcessor(List<DataRecord> records) {
        this.records = records;
    }

    // Get all valid email addresses
    public List<String> getValidEmails() {
        return records.stream()
            .map(DataRecord::getEmail)
            .flatMap(Optional::stream)
            .filter(email -> email.contains("@"))
            .collect(Collectors.toList());
    }

    // Get average age of records that have age
    public double getAverageAge() {
        return records.stream()
            .map(DataRecord::getAge)
            .flatMap(optAge -> optAge.stream().boxed())
            .mapToInt(Integer::intValue)
            .average()
            .orElse(0.0);
    }

    // Find record by ID
    public Optional<DataRecord> findById(String id) {
        return records.stream()
            .filter(r -> r.getId().equals(id))
            .findFirst();
    }

    // Get name or default
    public String getNameById(String id) {
        return findById(id)
            .flatMap(DataRecord::getName)
            .orElse("Unknown");
    }

    // Print summary
    public void printSummary() {
        System.out.println("Total records: " + records.size());
        System.out.println("Valid emails: " + getValidEmails().size());
        System.out.println("Average age: " + String.format("%.1f", getAverageAge()));

        long withNames = records.stream()
            .map(DataRecord::getName)
            .filter(Optional::isPresent)
            .count();

        System.out.println("Records with names: " + withNames);
    }

    public static void main(String[] args) {
        List<DataRecord> records = Arrays.asList(
            new DataRecord("1", "Alice", 30, "alice@example.com"),
            new DataRecord("2", null, 25, "bob@example.com"),
            new DataRecord("3", "Charlie", null, null),
            new DataRecord("4", "David", 35, "invalid-email"),
            new DataRecord("5", null, null, "eve@example.com")
        );

        DataProcessor processor = new DataProcessor(records);
        processor.printSummary();

        System.out.println("\nValid emails:");
        processor.getValidEmails().forEach(System.out::println);

        System.out.println("\nLookup test:");
        System.out.println(processor.getNameById("1"));  // Alice
        System.out.println(processor.getNameById("2"));  // Unknown
    }
}
```

## Common Pitfalls

### Pitfall #1: Using get() Without Checking

```java
Optional<String> opt = Optional.empty();
String value = opt.get();  // NoSuchElementException!

// Better:
String value = opt.orElse("default");
```

### Pitfall #2: Using Optional for Fields

```java
// Bad
class User {
    private Optional<String> email;
}

// Good
class User {
    private String email;

    public Optional<String> getEmail() {
        return Optional.ofNullable(email);
    }
}
```

### Pitfall #3: Using isPresent() + get()

```java
// Bad - defeats the purpose
if (opt.isPresent()) {
    String value = opt.get();
    System.out.println(value);
}

// Good - use ifPresent()
opt.ifPresent(System.out::println);
```

### Pitfall #4: Returning null instead of Optional.empty()

```java
// Bad
public Optional<String> findName(int id) {
    return null;  // Don't return null!
}

// Good
public Optional<String> findName(int id) {
    return Optional.empty();
}
```

## What We Learned

In this chapter, we:

- ✅ Understood the null problem and how Optional addresses it
- ✅ Created and checked Optionals
- ✅ Extracted values safely with orElse(), orElseGet(), orElseThrow()
- ✅ Transformed Optionals with map(), flatMap(), filter()
- ✅ Used ifPresent() and ifPresentOrElse()
- ✅ Learned when to use (and not use) Optional
- ✅ Worked with primitive Optionals

## Up Next

In **Chapter 16: Concurrency Basics**, we'll explore multi-threading in Java - running multiple tasks simultaneously without shooting yourself in the foot!

## 💡 Pro Tips

1. **Return Optional, don't store it**: Use as return type, not for fields
2. **Use orElseGet() for expensive defaults**: Lazily computed
3. **Avoid get()**: Use orElse(), orElseThrow(), or ifPresent()
4. **Chain operations**: map(), flatMap(), filter() create powerful pipelines

## 📚 Further Reading

- **Optional API**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html
- **Optional Best Practices**: https://www.baeldung.com/java-optional
- **When to use Optional**: https://stackoverflow.com/questions/26327957/should-java-8-getters-return-optional-type

---

**Next Chapter**: [Chapter 16: Concurrency Basics (threads, executors, and not shooting yourself in the foot) →](chapter-16-concurrency-basics.md)

**Previous Chapter**: [← Chapter 14: Streams API](chapter-14-streams-api.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
