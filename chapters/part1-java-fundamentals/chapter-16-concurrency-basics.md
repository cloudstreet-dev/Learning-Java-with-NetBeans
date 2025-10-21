# Chapter 16: Concurrency Basics (threads, executors, and not shooting yourself in the foot)

> "Concurrency is like juggling chainsaws while riding a unicycle. Sure, it looks impressive when it works, but one small mistake and things get messy fast. Java gives you powerful tools for concurrent programming, but with great power comes great responsibility (and great potential for race conditions, deadlocks, and mysterious bugs that only happen in production)."

## Why Concurrency?

Your computer has multiple CPU cores sitting there, twiddling their thumbs while your single-threaded program uses just one. Concurrency lets you:

- **Use all CPU cores**: Run tasks in parallel for better performance
- **Keep UI responsive**: Do background work while the user interface stays interactive
- **Handle multiple requests**: Web servers handling thousands of concurrent connections
- **Improve throughput**: Process multiple files, requests, or tasks simultaneously

But concurrency is **hard**. Really hard. It introduces challenges that don't exist in single-threaded code:

- **Race conditions**: Two threads modifying the same data
- **Deadlocks**: Threads waiting for each other forever
- **Memory visibility**: Changes in one thread not visible in another
- **Thread safety**: Ensuring your code works correctly with multiple threads

Let's learn how to juggle those chainsaws safely!

## Thread Basics

A **thread** is like a separate path of execution within your program. Think of it as a worker in a factory - multiple workers can work on different tasks simultaneously.

### Creating Threads the Old Way

```java
// Method 1: Extend Thread class
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Thread running: " + Thread.currentThread().getName());
        for (int i = 0; i < 5; i++) {
            System.out.println(Thread.currentThread().getName() + ": " + i);
            try {
                Thread.sleep(1000);  // Sleep for 1 second
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

// Usage
MyThread thread = new MyThread();
thread.start();  // Don't call run() directly!
```

```java
// Method 2: Implement Runnable (preferred)
class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task running: " + Thread.currentThread().getName());
        for (int i = 0; i < 5; i++) {
            System.out.println(Thread.currentThread().getName() + ": " + i);
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

// Usage
Thread thread = new Thread(new MyTask());
thread.start();
```

### Creating Threads the Modern Way (with Lambdas)

```java
// Much cleaner!
Thread thread = new Thread(() -> {
    System.out.println("Lambda thread running");
    for (int i = 0; i < 5; i++) {
        System.out.println(i);
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
});
thread.start();

// Or even more concise for simple tasks
new Thread(() -> System.out.println("Quick task")).start();
```

### Thread Lifecycle

Threads go through several states:

```
NEW → RUNNABLE → RUNNING → TERMINATED
           ↓
       BLOCKED / WAITING / TIMED_WAITING
```

```java
Thread thread = new Thread(() -> {
    System.out.println("Running!");
    try {
        Thread.sleep(1000);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
});

System.out.println(thread.getState());  // NEW

thread.start();
System.out.println(thread.getState());  // RUNNABLE

thread.join();  // Wait for thread to finish
System.out.println(thread.getState());  // TERMINATED
```

### Why You Shouldn't Create Threads Manually

Creating threads is expensive:
- Each thread takes memory (stack space)
- Thread creation/destruction has overhead
- Too many threads = context switching overhead

**Better approach**: Use thread pools via the Executor framework!

## The Executor Framework

Instead of managing threads manually, use **executors** - they manage a pool of threads for you.

### ExecutorService Basics

```java
import java.util.concurrent.*;

public class ExecutorDemo {
    public static void main(String[] args) {
        // Create a thread pool with 4 threads
        ExecutorService executor = Executors.newFixedThreadPool(4);

        // Submit tasks
        for (int i = 0; i < 10; i++) {
            final int taskNumber = i;
            executor.submit(() -> {
                System.out.println("Task " + taskNumber + " running on " +
                    Thread.currentThread().getName());
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            });
        }

        // Shutdown executor when done
        executor.shutdown();  // No new tasks accepted
        try {
            executor.awaitTermination(1, TimeUnit.MINUTES);  // Wait for tasks to complete
        } catch (InterruptedException e) {
            e.printStackTrace();
        }

        System.out.println("All tasks completed");
    }
}
```

### Types of Executors

```java
// Fixed thread pool - reuses fixed number of threads
ExecutorService fixed = Executors.newFixedThreadPool(4);

// Cached thread pool - creates threads as needed, reuses idle threads
ExecutorService cached = Executors.newCachedThreadPool();

// Single thread executor - executes tasks sequentially
ExecutorService single = Executors.newSingleThreadExecutor();

// Scheduled executor - for delayed or periodic tasks
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(2);
```

### Callable and Future

**Runnable** doesn't return a value. **Callable** does:

```java
import java.util.concurrent.*;

public class CallableDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);

        // Callable returns a value
        Callable<Integer> task = () -> {
            Thread.sleep(1000);
            return 42;
        };

        // Submit returns a Future
        Future<Integer> future = executor.submit(task);

        System.out.println("Task submitted, doing other work...");

        // Get result (blocks until available)
        Integer result = future.get();
        System.out.println("Result: " + result);

        // Check if done
        System.out.println("Is done? " + future.isDone());

        executor.shutdown();
    }
}
```

### Future Methods

```java
Future<String> future = executor.submit(someCallable);

// Get result (blocks)
String result = future.get();

// Get with timeout
try {
    String result = future.get(5, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    System.out.println("Task took too long!");
}

// Cancel task
boolean cancelled = future.cancel(true);  // true = interrupt if running

// Check status
boolean isDone = future.isDone();
boolean isCancelled = future.isCancelled();
```

## Thread Safety and Synchronization

When multiple threads access shared data, chaos ensues:

```java
public class UnsafeCounter {
    private int count = 0;

    public void increment() {
        count++;  // Not atomic! Can have race conditions
    }

    public int getCount() {
        return count;
    }

    public static void main(String[] args) throws InterruptedException {
        UnsafeCounter counter = new UnsafeCounter();

        // Create 10 threads, each incrementing 1000 times
        Thread[] threads = new Thread[10];
        for (int i = 0; i < 10; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < 1000; j++) {
                    counter.increment();
                }
            });
            threads[i].start();
        }

        // Wait for all threads
        for (Thread thread : threads) {
            thread.join();
        }

        // Expected: 10,000
        // Actual: probably less due to race conditions!
        System.out.println("Count: " + counter.getCount());
    }
}
```

### synchronized Keyword

Make methods thread-safe with `synchronized`:

```java
public class SafeCounter {
    private int count = 0;

    // synchronized method - only one thread at a time
    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }

    // Or synchronize a block
    public void incrementWithBlock() {
        synchronized(this) {
            count++;
        }
    }
}
```

Now the count will be correct!

### Lock Interface

More flexible than `synchronized`:

```java
import java.util.concurrent.locks.*;

public class CounterWithLock {
    private int count = 0;
    private final Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();  // Always unlock in finally!
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }

    // Try lock with timeout
    public boolean tryIncrement() {
        try {
            if (lock.tryLock(1, TimeUnit.SECONDS)) {
                try {
                    count++;
                    return true;
                } finally {
                    lock.unlock();
                }
            }
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        return false;
    }
}
```

### ReadWriteLock

Multiple readers OR one writer:

```java
import java.util.concurrent.locks.*;

public class CachedData {
    private String data;
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public String getData() {
        readLock.lock();  // Multiple threads can read simultaneously
        try {
            return data;
        } finally {
            readLock.unlock();
        }
    }

    public void setData(String newData) {
        writeLock.lock();  // Only one thread can write
        try {
            this.data = newData;
        } finally {
            writeLock.unlock();
        }
    }
}
```

## Atomic Variables

For simple operations, use atomic classes:

```java
import java.util.concurrent.atomic.*;

public class AtomicCounter {
    private AtomicInteger count = new AtomicInteger(0);

    public void increment() {
        count.incrementAndGet();  // Thread-safe, no lock needed!
    }

    public int getCount() {
        return count.get();
    }

    // Atomic operations
    public void demo() {
        count.set(10);
        int oldValue = count.getAndIncrement();  // Get then increment
        int newValue = count.incrementAndGet();  // Increment then get
        count.addAndGet(5);  // Add 5
        count.compareAndSet(15, 20);  // Set to 20 if current value is 15
    }
}
```

Other atomic classes:
- `AtomicLong`
- `AtomicBoolean`
- `AtomicReference<T>`
- `AtomicIntegerArray`, `AtomicLongArray`, `AtomicReferenceArray<T>`

## Concurrent Collections

Thread-safe collections without manual synchronization:

### ConcurrentHashMap

```java
import java.util.concurrent.*;

Map<String, Integer> map = new ConcurrentHashMap<>();

// Thread-safe operations
map.put("key", 1);
map.putIfAbsent("key", 2);  // Only puts if key doesn't exist
map.compute("key", (k, v) -> v == null ? 1 : v + 1);  // Atomic compute
map.merge("key", 1, Integer::sum);  // Atomic merge

// Bulk operations
map.forEach((k, v) -> System.out.println(k + ": " + v));
map.replaceAll((k, v) -> v * 2);
```

### CopyOnWriteArrayList

Great for read-heavy, write-rare scenarios:

```java
import java.util.concurrent.*;

List<String> list = new CopyOnWriteArrayList<>();

// Writes create a new copy - expensive!
list.add("item");

// Reads are fast and don't require locking
for (String item : list) {  // Iterator won't throw ConcurrentModificationException
    System.out.println(item);
}
```

### BlockingQueue

Producer-consumer pattern made easy:

```java
import java.util.concurrent.*;

public class ProducerConsumer {
    public static void main(String[] args) {
        BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(10);

        // Producer thread
        Thread producer = new Thread(() -> {
            try {
                for (int i = 0; i < 20; i++) {
                    queue.put(i);  // Blocks if queue is full
                    System.out.println("Produced: " + i);
                    Thread.sleep(100);
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        // Consumer thread
        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    Integer item = queue.take();  // Blocks if queue is empty
                    System.out.println("Consumed: " + item);
                    Thread.sleep(200);
                }
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

Other blocking queues:
- `LinkedBlockingQueue` - optionally bounded
- `PriorityBlockingQueue` - ordered by priority
- `DelayQueue` - elements available after delay
- `SynchronousQueue` - no storage, direct handoff

## CompletableFuture

Modern asynchronous programming:

```java
import java.util.concurrent.*;

public class CompletableFutureDemo {
    public static void main(String[] args) {
        // Simple async task
        CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
            sleep(1000);
            return "Hello";
        });

        // Chain operations
        future.thenApply(s -> s + " World")
              .thenApply(String::toUpperCase)
              .thenAccept(System.out::println);  // HELLO WORLD

        // Combine multiple futures
        CompletableFuture<String> future1 = CompletableFuture.supplyAsync(() -> "Hello");
        CompletableFuture<String> future2 = CompletableFuture.supplyAsync(() -> "World");

        CompletableFuture<String> combined = future1.thenCombine(future2, (s1, s2) -> s1 + " " + s2);
        combined.thenAccept(System.out::println);  // Hello World

        // Wait for any
        CompletableFuture<Object> any = CompletableFuture.anyOf(future1, future2);

        // Wait for all
        CompletableFuture<Void> all = CompletableFuture.allOf(future1, future2);

        // Exception handling
        CompletableFuture<String> withError = CompletableFuture.supplyAsync(() -> {
            if (Math.random() > 0.5) {
                throw new RuntimeException("Oops!");
            }
            return "Success";
        }).exceptionally(ex -> {
            System.out.println("Error: " + ex.getMessage());
            return "Default";
        });
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) {}
    }
}
```

### CompletableFuture Chaining

```java
CompletableFuture.supplyAsync(() -> fetchUser(userId))
    .thenApply(user -> fetchOrders(user))
    .thenApply(orders -> calculateTotal(orders))
    .thenAccept(total -> System.out.println("Total: " + total))
    .exceptionally(ex -> {
        System.err.println("Error: " + ex.getMessage());
        return null;
    });
```

## Scheduled Tasks

Run tasks after a delay or periodically:

```java
import java.util.concurrent.*;

public class ScheduledTaskDemo {
    public static void main(String[] args) {
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

        // Run after 5 seconds
        scheduler.schedule(() -> {
            System.out.println("Delayed task executed");
        }, 5, TimeUnit.SECONDS);

        // Run every 2 seconds, starting after 1 second
        scheduler.scheduleAtFixedRate(() -> {
            System.out.println("Periodic task: " + System.currentTimeMillis());
        }, 1, 2, TimeUnit.SECONDS);

        // Run with fixed delay between executions
        scheduler.scheduleWithFixedDelay(() -> {
            System.out.println("Task with delay");
            sleep(3000);  // Task takes 3 seconds
        }, 0, 2, TimeUnit.SECONDS);  // 2 seconds AFTER previous task completes

        // Shutdown after 20 seconds
        scheduler.schedule(() -> {
            scheduler.shutdown();
        }, 20, TimeUnit.SECONDS);
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) {}
    }
}
```

## Volatile Keyword

Ensures visibility of changes across threads:

```java
public class VolatileExample {
    private volatile boolean running = true;  // volatile ensures visibility

    public void start() {
        new Thread(() -> {
            while (running) {
                // Do work
            }
            System.out.println("Thread stopped");
        }).start();
    }

    public void stop() {
        running = false;  // Change will be visible to other thread
    }
}
```

Without `volatile`, the reading thread might cache `running` and never see the change!

**When to use volatile**:
- Simple flag variables
- Single writer, multiple readers
- No compound operations (like `count++`)

## Thread Pools Best Practices

### Choosing Pool Size

```java
// CPU-intensive tasks: cores + 1
int cpuCores = Runtime.getRuntime().availableProcessors();
ExecutorService cpuBound = Executors.newFixedThreadPool(cpuCores + 1);

// I/O-intensive tasks: more threads
ExecutorService ioBound = Executors.newFixedThreadPool(cpuCores * 2);

// Custom thread pool
ThreadPoolExecutor custom = new ThreadPoolExecutor(
    4,  // core pool size
    8,  // max pool size
    60, TimeUnit.SECONDS,  // keep alive time
    new LinkedBlockingQueue<>(100),  // work queue
    new ThreadPoolExecutor.CallerRunsPolicy()  // rejection policy
);
```

### Proper Shutdown

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

// ... use executor ...

// Graceful shutdown
executor.shutdown();  // Stop accepting new tasks

try {
    // Wait for existing tasks to complete
    if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
        executor.shutdownNow();  // Force shutdown
        if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
            System.err.println("Executor did not terminate");
        }
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
    Thread.currentThread().interrupt();
}
```

## 🎯 Mini-Project: Parallel File Processor

Create a multi-threaded file processing system.

**Requirements**:
1. Process multiple files concurrently
2. Use thread pool with appropriate size
3. Report progress
4. Handle errors gracefully
5. Support cancellation

**Template**:

```java
import java.io.*;
import java.nio.file.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ParallelFileProcessor {
    private final ExecutorService executor;
    private final AtomicInteger processedCount = new AtomicInteger(0);
    private final AtomicInteger errorCount = new AtomicInteger(0);

    public ParallelFileProcessor(int threads) {
        this.executor = Executors.newFixedThreadPool(threads);
    }

    public void processFiles(List<Path> files) {
        List<CompletableFuture<Void>> futures = new ArrayList<>();

        for (Path file : files) {
            CompletableFuture<Void> future = CompletableFuture.runAsync(() -> {
                try {
                    processFile(file);
                    int count = processedCount.incrementAndGet();
                    System.out.println("Processed (" + count + "/" + files.size() + "): " + file.getFileName());
                } catch (Exception e) {
                    errorCount.incrementAndGet();
                    System.err.println("Error processing " + file + ": " + e.getMessage());
                }
            }, executor);

            futures.add(future);
        }

        // Wait for all tasks
        CompletableFuture<Void> allOf = CompletableFuture.allOf(
            futures.toArray(new CompletableFuture[0])
        );

        try {
            allOf.get();
            System.out.println("\nProcessing complete!");
            System.out.println("Processed: " + processedCount.get());
            System.out.println("Errors: " + errorCount.get());
        } catch (Exception e) {
            System.err.println("Error waiting for tasks: " + e.getMessage());
        } finally {
            shutdown();
        }
    }

    private void processFile(Path file) throws IOException {
        // Simulate processing
        List<String> lines = Files.readAllLines(file);

        // Word count
        long wordCount = lines.stream()
            .mapToLong(line -> line.split("\\s+").length)
            .sum();

        // Simulate some work
        try {
            Thread.sleep(100);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        // Could write results to file, database, etc.
        System.out.println(file.getFileName() + ": " + wordCount + " words");
    }

    public void shutdown() {
        executor.shutdown();
        try {
            if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
            Thread.currentThread().interrupt();
        }
    }

    public static void main(String[] args) throws IOException {
        // Create test files
        Path testDir = Paths.get("test_files");
        Files.createDirectories(testDir);

        List<Path> files = new ArrayList<>();
        for (int i = 0; i < 20; i++) {
            Path file = testDir.resolve("file" + i + ".txt");
            Files.writeString(file, "Test content for file " + i + "\n".repeat(100));
            files.add(file);
        }

        // Process files
        int threads = Runtime.getRuntime().availableProcessors();
        ParallelFileProcessor processor = new ParallelFileProcessor(threads);
        processor.processFiles(files);
    }
}
```

## Common Pitfalls

### Pitfall #1: Not Shutting Down Executors

```java
// Bad - executor never shuts down, program hangs!
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(() -> System.out.println("Task"));
// Missing: executor.shutdown();

// Good
ExecutorService executor = Executors.newFixedThreadPool(4);
try {
    executor.submit(() -> System.out.println("Task"));
} finally {
    executor.shutdown();
}
```

### Pitfall #2: Calling run() Instead of start()

```java
Thread thread = new Thread(() -> System.out.println("Hello"));
thread.run();  // Wrong! Runs on current thread
thread.start();  // Correct! Runs on new thread
```

### Pitfall #3: Shared Mutable State Without Synchronization

```java
// Bad - race condition!
class BadCounter {
    private int count = 0;
    public void increment() { count++; }  // NOT thread-safe
}

// Good
class GoodCounter {
    private AtomicInteger count = new AtomicInteger(0);
    public void increment() { count.incrementAndGet(); }
}
```

### Pitfall #4: Holding Locks While Doing I/O

```java
// Bad - holds lock during slow I/O
public synchronized void saveData() {
    // This blocks all other threads!
    writeToDatabase();  // Slow operation
}

// Good - minimize lock scope
public void saveData() {
    Data dataCopy;
    synchronized(this) {
        dataCopy = this.data.clone();  // Quick
    }
    writeToDatabase(dataCopy);  // Slow, but no lock held
}
```

### Pitfall #5: Ignoring InterruptedException

```java
// Bad
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    // Swallowed! Thread's interrupt status lost
}

// Good
try {
    Thread.sleep(1000);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();  // Restore interrupt status
    // Or handle appropriately
}
```

## Deadlock Example and Prevention

```java
// Deadlock example
class Account {
    private double balance;

    public synchronized void transfer(Account to, double amount) {
        this.balance -= amount;
        synchronized(to) {  // Potential deadlock!
            to.balance += amount;
        }
    }
}

// Thread 1: account1.transfer(account2, 100)
// Thread 2: account2.transfer(account1, 50)
// Deadlock! Each holds their own lock and waits for the other

// Solution: Lock ordering
class SafeAccount {
    private double balance;
    private final int id;

    public void transfer(SafeAccount to, double amount) {
        SafeAccount first = this.id < to.id ? this : to;
        SafeAccount second = this.id < to.id ? to : this;

        synchronized(first) {
            synchronized(second) {
                this.balance -= amount;
                to.balance += amount;
            }
        }
    }
}
```

## What We Learned

In this chapter, we:

- ✅ Created and managed threads
- ✅ Used ExecutorService and thread pools
- ✅ Understood Future and CompletableFuture
- ✅ Implemented thread-safe code with synchronization
- ✅ Used atomic variables and concurrent collections
- ✅ Handled scheduled and periodic tasks
- ✅ Avoided common concurrency pitfalls

## Up Next

In **Chapter 17: Annotations and Reflection**, we'll explore Java's powerful metaprogramming capabilities. You'll learn to inspect and modify code at runtime!

## 💡 Pro Tips

1. **Use ExecutorService, not raw threads**: Better resource management
2. **Prefer concurrent collections**: Over synchronized wrappers
3. **Keep synchronized blocks small**: Minimize lock contention
4. **Use CompletableFuture for async**: Modern, composable asynchrony
5. **Always shutdown executors**: In finally blocks or try-with-resources

## 📚 Further Reading

- **Java Concurrency in Practice**: The definitive book by Brian Goetz
- **Concurrency Tutorial**: https://docs.oracle.com/javase/tutorial/essential/concurrency/
- **ExecutorService**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ExecutorService.html
- **CompletableFuture**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/CompletableFuture.html

---

**Next Chapter**: [Chapter 17: Annotations and Reflection (Java's introspection powers) →](chapter-17-annotations-reflection.md)

**Previous Chapter**: [← Chapter 15: Optional and Null Safety](chapter-15-optional-null-safety.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
