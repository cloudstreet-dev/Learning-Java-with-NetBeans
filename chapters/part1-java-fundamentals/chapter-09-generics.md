# Chapter 9: Generics (type safety without the pain)

> "Remember when you had to cast everything and hope it was the right type? Pepperidge Farm remembers. Gen

erics let you write `ArrayList<String>` instead of `ArrayList` (which could hold literally anything) and worry about type safety at compile time instead of runtime. It's like having a type-checking assistant that works for free."

## The Problem Generics Solve

Before generics (Java 5), collections held `Object`:

```java
// The bad old days (pre-Java 5)
ArrayList list = new ArrayList();
list.add("Hello");
list.add(Integer.valueOf(42));
list.add(new Dog());

// Get an element - requires casting
String text = (String) list.get(0);  // Cast required, might fail!
Integer number = (Integer) list.get(1);

// Runtime error!
String oops = (String) list.get(2);  // ClassCastException! It's a Dog!
```

**Problems**:
1. No compile-time type checking
2. Lots of casting
3. Runtime errors instead of compile-time errors

**With generics**:

```java
// Modern Java (Java 5+)
ArrayList<String> list = new ArrayList<>();
list.add("Hello");
list.add("World");
// list.add(42);  // Compile error! Can't add int to ArrayList<String>

String text = list.get(0);  // No cast needed!
```

**Benefits**:
1. Type safety at compile time
2. No casting
3. Clearer code - you know what's in the collection

## Generic Classes

Create classes that work with any type:

```java
// A generic Box that can hold any type
public class Box<T> {
    private T content;

    public void set(T content) {
        this.content = content;
    }

    public T get() {
        return content;
    }
}
```

Usage:

```java
// Box of String
Box<String> stringBox = new Box<>();
stringBox.set("Hello");
String text = stringBox.get();  // No cast needed

// Box of Integer
Box<Integer> intBox = new Box<>();
intBox.set(42);
Integer number = intBox.get();

// Box of Dog
Box<Dog> dogBox = new Box<>();
dogBox.set(new Dog("Buddy", 3));
Dog dog = dogBox.get();
```

### Type Parameter Naming Conventions

Common conventions for type parameters:

- `E` - Element (used by collections)
- `K` - Key (used by maps)
- `V` - Value (used by maps)
- `T` - Type (generic type)
- `R` - Return type
- `N` - Number

```java
public class Pair<K, V> {
    private K key;
    private V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() { return key; }
    public V getValue() { return value; }
}
```

Usage:

```java
Pair<String, Integer> pair = new Pair<>("Age", 30);
String key = pair.getKey();      // "Age"
Integer value = pair.getValue(); // 30
```

## Generic Methods

Methods can be generic independently of their class:

```java
public class Utils {
    // Generic method
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.println(element);
        }
    }

    // Generic method with return value
    public static <T> T getFirst(T[] array) {
        if (array.length > 0) {
            return array[0];
        }
        return null;
    }
}
```

Usage:

```java
String[] strings = {"A", "B", "C"};
Integer[] numbers = {1, 2, 3};

Utils.printArray(strings);  // Type inferred as String
Utils.printArray(numbers);  // Type inferred as Integer

String first = Utils.getFirst(strings);    // Returns String
Integer firstNum = Utils.getFirst(numbers); // Returns Integer
```

### Multiple Type Parameters

```java
public class Utils {
    public static <T, U> void printPair(T first, U second) {
        System.out.println("First: " + first);
        System.out.println("Second: " + second);
    }
}

// Usage:
Utils.printPair("Name", 30);        // T=String, U=Integer
Utils.printPair(42, 3.14);          // T=Integer, U=Double
Utils.printPair("Hello", "World");  // T=String, U=String
```

## Bounded Type Parameters

Restrict what types can be used:

### Upper Bounds (`extends`)

```java
// T must be a Number or subclass
public class NumberBox<T extends Number> {
    private T number;

    public void set(T number) {
        this.number = number;
    }

    public double doubleValue() {
        return number.doubleValue();  // Can call Number methods!
    }
}
```

Usage:

```java
NumberBox<Integer> intBox = new NumberBox<>();  // OK - Integer extends Number
NumberBox<Double> doubleBox = new NumberBox<>(); // OK - Double extends Number
// NumberBox<String> stringBox = new NumberBox<>(); // Error! String is not a Number
```

### Multiple Bounds

```java
// T must implement both Comparable and Serializable
public class SortableBox<T extends Comparable<T> & Serializable> {
    private T value;

    public boolean isGreaterThan(T other) {
        return value.compareTo(other) > 0;  // Can use Comparable methods
    }
}
```

**Note**: You can have one class and multiple interfaces, but the class must come first:

```java
<T extends SomeClass & Interface1 & Interface2>  // OK
<T extends Interface1 & SomeClass>  // Error! Class must be first
```

## Wildcards

Sometimes you don't care about the exact type:

### Unbounded Wildcard (`?`)

```java
public static void printList(List<?> list) {
    for (Object element : list) {  // Elements are Objects
        System.out.println(element);
    }
}

// Works with any List
printList(new ArrayList<String>());
printList(new ArrayList<Integer>());
printList(new ArrayList<Dog>());
```

### Upper Bounded Wildcard (`? extends Type`)

"Any type that extends/implements Type":

```java
public static double sumNumbers(List<? extends Number> numbers) {
    double sum = 0;
    for (Number num : numbers) {
        sum += num.doubleValue();
    }
    return sum;
}

// Works with Number or any subclass
sumNumbers(Arrays.asList(1, 2, 3));        // List<Integer>
sumNumbers(Arrays.asList(1.5, 2.5, 3.5));  // List<Double>
sumNumbers(Arrays.asList(1L, 2L, 3L));     // List<Long>
```

**Limitation**: You can read from the list but not write to it (except `null`):

```java
List<? extends Number> numbers = new ArrayList<Integer>();
Number n = numbers.get(0);  // OK - reading
// numbers.add(42);         // Error! Can't add to ? extends Number
```

**Why?** The compiler doesn't know the exact type. It could be `List<Integer>`, `List<Double>`, etc.

### Lower Bounded Wildcard (`? super Type`)

"Any type that is a superclass of Type":

```java
public static void addNumbers(List<? super Integer> list) {
    list.add(1);    // OK - can add Integers
    list.add(2);
    list.add(3);
}

// Works with Integer or any superclass
addNumbers(new ArrayList<Integer>());  // OK
addNumbers(new ArrayList<Number>());   // OK
addNumbers(new ArrayList<Object>());   // OK
// addNumbers(new ArrayList<Double>()); // Error! Double is not super of Integer
```

**Use case**: When you want to add elements to a collection.

### PECS Principle

**Producer Extends, Consumer Super**:

- Use `? extends T` when you **get** values (producer)
- Use `? super T` when you **put** values (consumer)

```java
// Producer - extends
public static void copy(List<? extends Number> source, List<? super Number> dest) {
    for (Number num : source) {  // Read from source (producer)
        dest.add(num);            // Write to dest (consumer)
    }
}
```

## Type Erasure

Java generics are implemented using **type erasure**:

```java
// What you write:
List<String> list = new ArrayList<>();

// What the compiler sees after type erasure:
List list = new ArrayList();  // Types are removed!
```

At runtime, generic type information is **erased**. This means:

### You Can't Create Generic Arrays

```java
// Error! Can't create array of generic type
T[] array = new T[10];

// Workaround:
@SuppressWarnings("unchecked")
T[] array = (T[]) new Object[10];
```

### You Can't Check instanceof with Generics

```java
// Error!
if (obj instanceof List<String>) {  // Can't check the String part
}

// OK:
if (obj instanceof List) {  // Can check if it's a List
}
```

### No Static Generic Fields

```java
public class Box<T> {
    // Error! Can't have static field of type T
    private static T value;
}
```

**Why?** Static fields are shared across all instances, but each instance might have a different `T`.

## Real-World Examples

### Generic Repository Pattern

```java
public interface Repository<T, ID> {
    T findById(ID id);
    List<T> findAll();
    void save(T entity);
    void delete(ID id);
}

public class UserRepository implements Repository<User, Long> {
    private Map<Long, User> database = new HashMap<>();

    @Override
    public User findById(Long id) {
        return database.get(id);
    }

    @Override
    public List<User> findAll() {
        return new ArrayList<>(database.values());
    }

    @Override
    public void save(User entity) {
        database.put(entity.getId(), entity);
    }

    @Override
    public void delete(Long id) {
        database.remove(id);
    }
}
```

### Generic Builder Pattern

```java
public class Builder<T> {
    private T object;

    public Builder(T object) {
        this.object = object;
    }

    public Builder<T> with(Consumer<T> setter) {
        setter.accept(object);
        return this;
    }

    public T build() {
        return object;
    }
}

// Usage:
Person person = new Builder<>(new Person())
    .with(p -> p.setName("Alice"))
    .with(p -> p.setAge(30))
    .with(p -> p.setEmail("alice@example.com"))
    .build();
```

## Common Generic Patterns

### Optional<T>

```java
public class Optional<T> {
    private final T value;

    private Optional(T value) {
        this.value = value;
    }

    public static <T> Optional<T> of(T value) {
        return new Optional<>(value);
    }

    public static <T> Optional<T> empty() {
        return new Optional<>(null);
    }

    public boolean isPresent() {
        return value != null;
    }

    public T get() {
        if (value == null) {
            throw new NoSuchElementException();
        }
        return value;
    }
}
```

We'll cover the real `Optional` in Chapter 15.

### Result<T, E>

```java
public class Result<T, E> {
    private final T value;
    private final E error;
    private final boolean success;

    private Result(T value, E error, boolean success) {
        this.value = value;
        this.error = error;
        this.success = success;
    }

    public static <T, E> Result<T, E> success(T value) {
        return new Result<>(value, null, true);
    }

    public static <T, E> Result<T, E> failure(E error) {
        return new Result<>(null, error, false);
    }

    public boolean isSuccess() {
        return success;
    }

    public T getValue() {
        return value;
    }

    public E getError() {
        return error;
    }
}
```

## 🎯 Mini-Project: Generic Cache

Create a generic caching system with expiration.

**Requirements**:

1. **Class `Cache<K, V>`**:
   - Store key-value pairs
   - Get/Put/Remove operations
   - Maximum size limit
   - LRU eviction (remove least recently used)

2. **Class `CacheEntry<V>`**:
   - Stores value and timestamp

3. **Method to clear expired entries**

**Template**:

```java
public class CacheEntry<V> {
    private final V value;
    private final long timestamp;

    public CacheEntry(V value) {
        this.value = value;
        this.timestamp = System.currentTimeMillis();
    }

    public V getValue() {
        return value;
    }

    public boolean isExpired(long ttlMillis) {
        return System.currentTimeMillis() - timestamp > ttlMillis;
    }
}

public class Cache<K, V> {
    private final Map<K, CacheEntry<V>> cache;
    private final int maxSize;
    private final long ttlMillis;

    public Cache(int maxSize, long ttlMillis) {
        this.cache = new LinkedHashMap<>(maxSize, 0.75f, true); // access-order
        this.maxSize = maxSize;
        this.ttlMillis = ttlMillis;
    }

    public void put(K key, V value) {
        // Implement: add to cache, evict if over maxSize
    }

    public V get(K key) {
        // Implement: return value if exists and not expired
    }

    public void remove(K key) {
        // Implement
    }

    public void clearExpired() {
        // Implement: remove all expired entries
    }
}

// Test code
public class CacheDemo {
    public static void main(String[] args) throws InterruptedException {
        Cache<String, String> cache = new Cache<>(3, 2000); // 3 items, 2s TTL

        cache.put("key1", "value1");
        cache.put("key2", "value2");

        System.out.println(cache.get("key1"));  // value1

        Thread.sleep(3000);  // Wait 3 seconds
        System.out.println(cache.get("key1"));  // null (expired)
    }
}
```

## Common Pitfalls

### Pitfall #1: Using Raw Types

```java
List list = new ArrayList();  // Raw type - avoid!
list.add("String");
list.add(42);
String s = (String) list.get(1);  // ClassCastException!

// Use generics:
List<String> list = new ArrayList<>();  // Type safe!
```

### Pitfall #2: Confusing `? extends` and `? super`

```java
List<? extends Number> numbers = new ArrayList<Integer>();
// numbers.add(42);  // Error! Can't add to ? extends

List<? super Integer> numbers = new ArrayList<Number>();
numbers.add(42);  // OK! Can add to ? super
```

### Pitfall #3: Type Erasure Surprises

```java
// These are the SAME at runtime (type erasure)
List<String> strings = new ArrayList<>();
List<Integer> ints = new ArrayList<>();

System.out.println(strings.getClass() == ints.getClass());  // true!
```

## What We Learned

In this chapter, we:

- ✅ Understood why generics exist
- ✅ Created generic classes and methods
- ✅ Used bounded type parameters
- ✅ Worked with wildcards (`?`, `? extends`, `? super`)
- ✅ Learned the PECS principle
- ✅ Understood type erasure and its limitations

## Up Next

In **Chapter 10: Collections Framework**, we'll explore Java's built-in collection classes: ArrayList, HashMap, HashSet, and more. Generics make them type-safe and powerful!

## 💡 Pro Tips

1. **Always use generics with collections**: `List<String>`, not `List`
2. **Remember PECS**: Producer Extends, Consumer Super
3. **Use `<>` diamond operator**: `new ArrayList<>()` infers the type
4. **Be specific when possible**: `List<String>` is better than `List<?>`

## 📚 Further Reading

- **Generics Tutorial**: https://docs.oracle.com/javase/tutorial/java/generics/
- **Effective Java on Generics**: Item 26-31
- **Type Erasure**: https://docs.oracle.com/javase/tutorial/java/generics/erasure.html

---

**Next Chapter**: [Chapter 10: Collections Framework (Lists, Sets, Maps, oh my!) →](chapter-10-collections-framework.md)

**Previous Chapter**: [← Chapter 8: Exception Handling](chapter-08-exception-handling.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
