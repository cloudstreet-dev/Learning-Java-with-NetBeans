# Chapter 10: Collections Framework (Lists, Sets, Maps, oh my!)

> "Arrays are like a toolbox with fixed compartments. The Collections Framework is like a whole hardware store where you can pick exactly the right container for your data. Need a list that grows dynamically? `ArrayList`. Need fast lookups? `HashMap`. Need sorted, unique elements? `TreeSet`. There's a collection for every occasion."

## What is the Collections Framework?

The **Java Collections Framework** provides data structures for storing and manipulating groups of objects. It's a unified architecture that includes:

- **Interfaces**: Abstract data types (List, Set, Map, Queue)
- **Implementations**: Concrete classes (ArrayList, HashSet, HashMap)
- **Algorithms**: Utility methods for searching, sorting, etc.

**Why use collections instead of arrays?**
- Dynamic sizing (no need to specify capacity upfront)
- Rich API (add, remove, search, sort)
- Type safety with generics
- Better abstraction (program to interfaces)

## The Collection Hierarchy

```
                    Iterable<E>
                        |
                    Collection<E>
                   /      |      \
                  /       |       \
              List<E>  Set<E>   Queue<E>
                |        |         |
         (ArrayList) (HashSet) (LinkedList)
         (LinkedList) (TreeSet) (PriorityQueue)
```

**Note**: `Map` is separate (doesn't extend `Collection`):

```
                     Map<K,V>
                    /        \
              (HashMap)    (TreeMap)
           (LinkedHashMap)
```

## List Interface: Ordered Collections

Lists maintain insertion order and allow duplicates.

### ArrayList: Dynamic Array

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListDemo {
    public static void main(String[] args) {
        // Create an ArrayList
        List<String> fruits = new ArrayList<>();

        // Add elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Cherry");
        fruits.add("Banana");  // Duplicates allowed

        // Access by index
        System.out.println(fruits.get(0));  // Apple

        // Size
        System.out.println("Size: " + fruits.size());  // 4

        // Check if contains
        System.out.println(fruits.contains("Banana"));  // true

        // Remove
        fruits.remove("Banana");  // Removes first occurrence
        fruits.remove(0);          // Removes by index

        // Iterate
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
    }
}
```

**When to use ArrayList**:
- Fast random access by index
- Frequent reads
- Infrequent insertions/deletions (especially in the middle)

**Time complexity**:
- Get by index: O(1)
- Add at end: O(1) amortized
- Insert/Remove in middle: O(n)
- Search: O(n)

### LinkedList: Doubly-Linked List

```java
import java.util.LinkedList;
import java.util.List;

public class LinkedListDemo {
    public static void main(String[] args) {
        LinkedList<String> list = new LinkedList<>();

        // Add elements
        list.add("First");
        list.addFirst("New First");  // Add at beginning
        list.addLast("Last");        // Add at end

        // LinkedList as Queue
        list.offer("Element");  // Add at end
        String head = list.poll();  // Remove and return first

        // LinkedList as Stack
        list.push("Top");      // Add at beginning
        String top = list.pop();  // Remove and return first

        System.out.println(list);
    }
}
```

**When to use LinkedList**:
- Frequent insertions/deletions at beginning or end
- Implementing queues or stacks
- Rarely need random access

**Time complexity**:
- Get by index: O(n)
- Add at beginning/end: O(1)
- Insert/Remove in middle: O(n) to find + O(1) to modify
- Search: O(n)

### ArrayList vs. LinkedList

```java
List<String> arrayList = new ArrayList<>();     // Use this most of the time
List<String> linkedList = new LinkedList<>();   // Use when you need queue/deque operations

// ArrayList is faster for:
arrayList.get(1000);  // Random access

// LinkedList is faster for:
linkedList.addFirst("element");  // Insert at beginning
linkedList.removeFirst();        // Remove from beginning
```

**Rule of thumb**: Use `ArrayList` unless you specifically need `LinkedList` features.

## Set Interface: No Duplicates

Sets don't allow duplicate elements.

### HashSet: Unordered Set

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetDemo {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();

        set.add("Apple");
        set.add("Banana");
        set.add("Cherry");
        set.add("Apple");  // Duplicate - won't be added

        System.out.println(set);  // [Apple, Banana, Cherry] (order not guaranteed)
        System.out.println("Size: " + set.size());  // 3, not 4

        // Check membership
        if (set.contains("Banana")) {
            System.out.println("We have bananas!");
        }

        // Remove
        set.remove("Banana");

        // Iterate
        for (String item : set) {
            System.out.println(item);
        }
    }
}
```

**When to use HashSet**:
- Need to ensure uniqueness
- Fast lookups, insertions, deletions
- Don't care about order

**Time complexity**:
- Add/Remove/Contains: O(1) average

### TreeSet: Sorted Set

```java
import java.util.TreeSet;
import java.util.Set;

public class TreeSetDemo {
    public static void main(String[] args) {
        Set<Integer> numbers = new TreeSet<>();

        numbers.add(5);
        numbers.add(1);
        numbers.add(9);
        numbers.add(3);

        System.out.println(numbers);  // [1, 3, 5, 9] - sorted!

        TreeSet<Integer> treeSet = (TreeSet<Integer>) numbers;
        System.out.println("First: " + treeSet.first());  // 1
        System.out.println("Last: " + treeSet.last());    // 9
    }
}
```

**When to use TreeSet**:
- Need elements in sorted order
- Need operations like "first", "last", "headSet", "tailSet"

**Time complexity**:
- Add/Remove/Contains: O(log n)

### LinkedHashSet: Insertion-Order Set

```java
import java.util.LinkedHashSet;
import java.util.Set;

public class LinkedHashSetDemo {
    public static void main(String[] args) {
        Set<String> set = new LinkedHashSet<>();

        set.add("Zebra");
        set.add("Apple");
        set.add("Mango");

        System.out.println(set);  // [Zebra, Apple, Mango] - insertion order preserved!
    }
}
```

**When to use LinkedHashSet**:
- Need uniqueness
- Want to preserve insertion order

## Map Interface: Key-Value Pairs

Maps store key-value associations. Keys must be unique.

### HashMap: Unordered Map

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> ages = new HashMap<>();

        // Put key-value pairs
        ages.put("Alice", 30);
        ages.put("Bob", 25);
        ages.put("Charlie", 35);
        ages.put("Alice", 31);  // Updates Alice's age

        // Get value
        Integer age = ages.get("Alice");  // 31
        System.out.println("Alice's age: " + age);

        // Check if key exists
        if (ages.containsKey("Bob")) {
            System.out.println("Bob is " + ages.get("Bob"));
        }

        // Get with default value
        Integer unknown = ages.getOrDefault("David", 0);  // 0 (not found)

        // Remove
        ages.remove("Charlie");

        // Iterate over entries
        for (Map.Entry<String, Integer> entry : ages.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }

        // Iterate over keys
        for (String name : ages.keySet()) {
            System.out.println(name);
        }

        // Iterate over values
        for (Integer value : ages.values()) {
            System.out.println(value);
        }
    }
}
```

**When to use HashMap**:
- Fast lookups by key
- Don't care about order
- Most common use case

**Time complexity**:
- Get/Put/Remove: O(1) average

### TreeMap: Sorted Map

```java
import java.util.TreeMap;
import java.util.Map;

public class TreeMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> sortedAges = new TreeMap<>();

        sortedAges.put("Charlie", 35);
        sortedAges.put("Alice", 30);
        sortedAges.put("Bob", 25);

        // Sorted by key!
        for (String name : sortedAges.keySet()) {
            System.out.println(name + ": " + sortedAges.get(name));
        }
        // Output:
        // Alice: 30
        // Bob: 25
        // Charlie: 35
    }
}
```

**When to use TreeMap**:
- Need keys in sorted order
- Need operations like "firstKey", "lastKey", "headMap", "tailMap"

**Time complexity**:
- Get/Put/Remove: O(log n)

### LinkedHashMap: Insertion-Order Map

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapDemo {
    public static void main(String[] args) {
        Map<String, Integer> map = new LinkedHashMap<>();

        map.put("First", 1);
        map.put("Second", 2);
        map.put("Third", 3);

        // Preserves insertion order!
        for (String key : map.keySet()) {
            System.out.println(key);
        }
        // Output: First, Second, Third
    }
}
```

## Queue and Deque

### Queue: First-In-First-Out (FIFO)

```java
import java.util.Queue;
import java.util.LinkedList;

public class QueueDemo {
    public static void main(String[] args) {
        Queue<String> queue = new LinkedList<>();

        // Add to queue
        queue.offer("First");
        queue.offer("Second");
        queue.offer("Third");

        // Peek at head (doesn't remove)
        System.out.println("Head: " + queue.peek());  // First

        // Remove from queue
        while (!queue.isEmpty()) {
            String item = queue.poll();
            System.out.println("Processing: " + item);
        }
        // Output:
        // Processing: First
        // Processing: Second
        // Processing: Third
    }
}
```

### Deque: Double-Ended Queue

```java
import java.util.Deque;
import java.util.ArrayDeque;

public class DequeDemo {
    public static void main(String[] args) {
        Deque<String> deque = new ArrayDeque<>();

        // Add at both ends
        deque.offerFirst("First");
        deque.offerLast("Last");
        deque.offerFirst("New First");

        System.out.println(deque);  // [New First, First, Last]

        // Remove from both ends
        deque.pollFirst();  // Remove "New First"
        deque.pollLast();   // Remove "Last"

        // Use as stack
        deque.push("Top");
        deque.push("New Top");
        String top = deque.pop();  // "New Top"
    }
}
```

**Pro Tip**: Use `ArrayDeque` instead of `Stack` class. It's faster and more versatile.

## Collections Utility Class

The `Collections` class provides static utility methods:

```java
import java.util.*;

public class CollectionsUtilDemo {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>(Arrays.asList(5, 2, 8, 1, 9));

        // Sort
        Collections.sort(numbers);
        System.out.println(numbers);  // [1, 2, 5, 8, 9]

        // Reverse
        Collections.reverse(numbers);
        System.out.println(numbers);  // [9, 8, 5, 2, 1]

        // Shuffle
        Collections.shuffle(numbers);
        System.out.println(numbers);  // Random order

        // Binary search (requires sorted list)
        Collections.sort(numbers);
        int index = Collections.binarySearch(numbers, 5);
        System.out.println("Index of 5: " + index);

        // Min/Max
        System.out.println("Min: " + Collections.min(numbers));
        System.out.println("Max: " + Collections.max(numbers));

        // Frequency
        numbers.add(5);
        numbers.add(5);
        System.out.println("Frequency of 5: " + Collections.frequency(numbers, 5));

        // Fill
        Collections.fill(numbers, 0);
        System.out.println(numbers);  // All zeros

        // Create immutable collections
        List<String> immutable = Collections.unmodifiableList(Arrays.asList("A", "B", "C"));
        // immutable.add("D");  // UnsupportedOperationException!
    }
}
```

## Choosing the Right Collection

| Need | Use |
|------|-----|
| Ordered, allows duplicates, fast random access | `ArrayList<E>` |
| Ordered, allows duplicates, fast insert/delete at ends | `LinkedList<E>` |
| Unique elements, no order needed | `HashSet<E>` |
| Unique elements, sorted order | `TreeSet<E>` |
| Unique elements, insertion order | `LinkedHashSet<E>` |
| Key-value pairs, fast lookup | `HashMap<K,V>` |
| Key-value pairs, sorted by key | `TreeMap<K,V>` |
| Key-value pairs, insertion order | `LinkedHashMap<K,V>` |
| FIFO queue | `LinkedList<E>` or `ArrayDeque<E>` |
| Stack (LIFO) | `ArrayDeque<E>` |
| Priority queue | `PriorityQueue<E>` |

## 🎯 Mini-Project: Word Frequency Counter

Create a program that analyzes text and counts word frequencies.

**Requirements**:
1. Read text input
2. Count how many times each word appears
3. Print words sorted by frequency (descending)
4. Ignore case and punctuation

**Template**:

```java
import java.util.*;

public class WordFrequencyCounter {
    public static void main(String[] args) {
        String text = "The quick brown fox jumps over the lazy dog. " +
                      "The dog was not amused. The fox was quick.";

        Map<String, Integer> wordCounts = countWords(text);
        printSortedByFrequency(wordCounts);
    }

    public static Map<String, Integer> countWords(String text) {
        Map<String, Integer> counts = new HashMap<>();

        // Split into words, remove punctuation, convert to lowercase
        String[] words = text.toLowerCase().replaceAll("[^a-z ]", "").split("\\s+");

        for (String word : words) {
            counts.put(word, counts.getOrDefault(word, 0) + 1);
        }

        return counts;
    }

    public static void printSortedByFrequency(Map<String, Integer> wordCounts) {
        // Convert to list of entries and sort by value (frequency)
        List<Map.Entry<String, Integer>> entries = new ArrayList<>(wordCounts.entrySet());

        entries.sort((e1, e2) -> e2.getValue().compareTo(e1.getValue()));  // Descending

        for (Map.Entry<String, Integer> entry : entries) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
    }
}
```

**Bonus**: Read from a file, handle stopwords, show top 10 most frequent.

## Common Pitfalls

### Pitfall #1: Using == to Compare Objects

```java
List<String> list = new ArrayList<>();
list.add("Hello");

if (list.get(0) == "Hello") {  // Might work, but wrong!
    // String interning makes this unpredictable
}

// Correct:
if ("Hello".equals(list.get(0))) {  // Always use equals()
}
```

### Pitfall #2: Modifying Collection While Iterating

```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));

// Wrong - ConcurrentModificationException!
for (String item : list) {
    if (item.equals("B")) {
        list.remove(item);
    }
}

// Correct - use Iterator
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    if (iterator.next().equals("B")) {
        iterator.remove();
    }
}

// Or use removeIf (Java 8+)
list.removeIf(item -> item.equals("B"));
```

### Pitfall #3: Assuming HashMap Preserves Order

```java
Map<String, Integer> map = new HashMap<>();
map.put("C", 3);
map.put("A", 1);
map.put("B", 2);

// Order is NOT guaranteed!
for (String key : map.keySet()) {
    System.out.println(key);  // Might print: B, A, C (or any order)
}

// Use LinkedHashMap for insertion order
// Use TreeMap for sorted order
```

## What We Learned

In this chapter, we:

- ✅ Explored the Collections Framework hierarchy
- ✅ Used List implementations (ArrayList, LinkedList)
- ✅ Worked with Sets (HashSet, TreeSet, LinkedHashSet)
- ✅ Mastered Maps (HashMap, TreeMap, LinkedHashMap)
- ✅ Used Queues and Deques
- ✅ Leveraged Collections utility class
- ✅ Chose the right collection for the job

## Up Next

In **Chapter 11: File I/O and NIO**, we'll learn how to read and write files, work with the filesystem, and handle binary and text data.

## 💡 Pro Tips

1. **Program to interfaces**: Use `List<String>` not `ArrayList<String>` in declarations
2. **Use ArrayList by default**: Unless you specifically need another List implementation
3. **HashMap is your friend**: Most common Map implementation
4. **Use Collections.unmodifiable***: To create read-only views

## 📚 Further Reading

- **Collections Tutorial**: https://docs.oracle.com/javase/tutorial/collections/
- **Collection Javadocs**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html
- **Choosing Collection**: https://www.baeldung.com/java-choose-list-set-queue-map

---

**Next Chapter**: [Chapter 11: File I/O and NIO (reading, writing, and not losing data) →](chapter-11-file-io-nio.md)

**Previous Chapter**: [← Chapter 9: Generics](chapter-09-generics.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
