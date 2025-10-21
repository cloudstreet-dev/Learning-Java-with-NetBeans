# Chapter 8: Exception Handling (because things go wrong)

> "In a perfect world, your code would never encounter errors. Files would always exist, networks would never drop, and users would always enter valid data. But we don't live in that world. We live in a world where things break, connections fail, and users type 'potato' when you ask for their age. Welcome to exception handling."

## What Are Exceptions?

An **exception** is an event that disrupts the normal flow of program execution. When something goes wrong (file not found, network timeout, division by zero), Java throws an exception.

Without proper handling, exceptions crash your program:

```java
public class CrashDemo {
    public static void main(String[] args) {
        int[] numbers = {1, 2, 3};
        System.out.println(numbers[10]);  // ArrayIndexOutOfBoundsException!
        System.out.println("This never prints");  // Program crashed
    }
}
```

**Output**:
```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 10 out of bounds for length 3
    at CrashDemo.main(CrashDemo.java:4)
```

## Try-Catch: Handling Exceptions

The `try-catch` block lets you handle exceptions gracefully:

```java
public class ExceptionHandling {
    public static void main(String[] args) {
        int[] numbers = {1, 2, 3};

        try {
            System.out.println(numbers[10]);  // This throws an exception
            System.out.println("This won't print");
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Oops! Array index out of bounds");
            System.out.println("Error: " + e.getMessage());
        }

        System.out.println("Program continues...");
    }
}
```

**Output**:
```
Oops! Array index out of bounds
Error: Index 10 out of bounds for length 3
Program continues...
```

The program didn't crash! The exception was **caught** and handled.

### Try-Catch Syntax

```java
try {
    // Code that might throw an exception
} catch (ExceptionType e) {
    // Handle the exception
}
```

When an exception occurs in the `try` block:
1. The rest of the try block is skipped
2. The catch block executes
3. Program continues after the try-catch

### Multiple Catch Blocks

Handle different exceptions differently:

```java
public class MultiCatch {
    public static void main(String[] args) {
        try {
            String text = null;
            System.out.println(text.length());  // NullPointerException

            int result = 10 / 0;  // ArithmeticException

            int[] numbers = {1, 2, 3};
            System.out.println(numbers[10]);  // ArrayIndexOutOfBoundsException

        } catch (NullPointerException e) {
            System.out.println("Null pointer error: " + e.getMessage());
        } catch (ArithmeticException e) {
            System.out.println("Math error: " + e.getMessage());
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Array index error: " + e.getMessage());
        }
    }
}
```

**Order matters**: More specific exceptions must come before more general ones.

### Multi-Catch (Java 7+)

Handle multiple exceptions the same way:

```java
try {
    // Code that might throw exceptions
} catch (NullPointerException | ArithmeticException e) {
    System.out.println("Either null or math error: " + e.getMessage());
}
```

### Catch-All

Catch any exception:

```java
try {
    // Risky code
} catch (Exception e) {
    System.out.println("Something went wrong: " + e.getMessage());
    e.printStackTrace();  // Print full stack trace
}
```

**Warning**: Catching `Exception` catches *almost* everything. It's often too broad. Be specific when possible.

## The Finally Block

Code in `finally` **always** executes, whether an exception occurs or not:

```java
public class FinallyDemo {
    public static void main(String[] args) {
        try {
            System.out.println("Try block");
            int result = 10 / 0;  // Exception!
        } catch (ArithmeticException e) {
            System.out.println("Catch block");
        } finally {
            System.out.println("Finally block - always runs");
        }

        System.out.println("After try-catch-finally");
    }
}
```

**Output**:
```
Try block
Catch block
Finally block - always runs
After try-catch-finally
```

**Use case**: Clean up resources (close files, release connections):

```java
FileReader reader = null;
try {
    reader = new FileReader("data.txt");
    // Read from file
} catch (IOException e) {
    System.out.println("Error reading file");
} finally {
    if (reader != null) {
        try {
            reader.close();  // Always close the file
        } catch (IOException e) {
            // Handle close error
        }
    }
}
```

(Modern Java has a better way - try-with-resources. Coming up!)

## Try-With-Resources (Java 7+)

Automatically close resources when done:

```java
import java.io.FileReader;
import java.io.IOException;

public class TryWithResources {
    public static void main(String[] args) {
        // Resources declared here are auto-closed
        try (FileReader reader = new FileReader("data.txt")) {
            // Use the reader
            int data = reader.read();
            System.out.println("Read: " + (char) data);
        } catch (IOException e) {
            System.out.println("Error: " + e.getMessage());
        }
        // reader is automatically closed here, even if exception occurs
    }
}
```

**Requirements**: Resource must implement `AutoCloseable` or `Closeable`.

**Multiple resources**:

```java
try (FileReader reader = new FileReader("input.txt");
     FileWriter writer = new FileWriter("output.txt")) {

    int data;
    while ((data = reader.read()) != -1) {
        writer.write(data);
    }
} catch (IOException e) {
    e.printStackTrace();
}
// Both reader and writer are auto-closed
```

**This is the modern, preferred way to handle resources**.

## Throwing Exceptions

You can throw exceptions yourself:

```java
public class BankAccount {
    private double balance;

    public void withdraw(double amount) {
        if (amount > balance) {
            throw new IllegalArgumentException("Insufficient funds");
        }
        balance -= amount;
    }
}
```

```java
BankAccount account = new BankAccount();
account.withdraw(1000);  // Throws IllegalArgumentException
```

### Throwing Checked Exceptions

```java
public class FileProcessor {
    public void processFile(String filename) throws IOException {
        FileReader reader = new FileReader(filename);
        // If file doesn't exist, IOException is thrown
        // We're not handling it here, so we declare "throws"
    }
}
```

Callers must handle or declare the exception:

```java
public static void main(String[] args) {
    FileProcessor processor = new FileProcessor();

    try {
        processor.processFile("data.txt");
    } catch (IOException e) {
        System.out.println("File error: " + e.getMessage());
    }
}
```

## Exception Hierarchy

All exceptions extend `Throwable`:

```
Throwable
├── Error (serious problems - don't catch these)
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── ...
└── Exception
    ├── RuntimeException (unchecked exceptions)
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── IllegalArgumentException
    │   ├── ArithmeticException
    │   └── ...
    └── IOException (checked exceptions)
        ├── FileNotFoundException
        ├── EOFException
        └── ...
```

### Checked vs. Unchecked Exceptions

**Checked Exceptions**:
- Extend `Exception` (but not `RuntimeException`)
- Must be caught or declared with `throws`
- Represent recoverable conditions
- Examples: `IOException`, `SQLException`, `ClassNotFoundException`

```java
// Must handle IOException (checked exception)
public void readFile() throws IOException {
    FileReader reader = new FileReader("file.txt");
}
```

**Unchecked Exceptions** (Runtime Exceptions):
- Extend `RuntimeException`
- Don't need to be caught or declared
- Usually indicate programming errors
- Examples: `NullPointerException`, `IllegalArgumentException`, `ArrayIndexOutOfBoundsException`

```java
// Don't need to declare IllegalArgumentException (unchecked)
public void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("Age can't be negative");
    }
}
```

**Errors**:
- Serious problems (OutOfMemoryError, StackOverflowError)
- Don't catch these - let the application fail
- Indicate unrecoverable conditions

## Creating Custom Exceptions

Create your own exception classes:

```java
public class InvalidAgeException extends Exception {
    public InvalidAgeException(String message) {
        super(message);
    }

    public InvalidAgeException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

Usage:

```java
public class Person {
    private int age;

    public void setAge(int age) throws InvalidAgeException {
        if (age < 0 || age > 150) {
            throw new InvalidAgeException("Invalid age: " + age);
        }
        this.age = age;
    }
}
```

```java
public static void main(String[] args) {
    Person person = new Person();

    try {
        person.setAge(200);
    } catch (InvalidAgeException e) {
        System.out.println("Error: " + e.getMessage());
    }
}
```

### When to Create Custom Exceptions

Create custom exceptions when:
- The error is specific to your domain
- You want to provide additional context or methods
- You want different handling for different error types

**Good**:
- `InsufficientFundsException`
- `InvalidCredentialsException`
- `OrderNotFoundException`

**Bad** (just use built-in exceptions):
- `MyNullPointerException`
- `MyIOException`

## Best Practices

### 1. Be Specific

```java
// Bad
try {
    // lots of code
} catch (Exception e) {
    e.printStackTrace();
}

// Good
try {
    // specific operation
} catch (FileNotFoundException e) {
    System.out.println("File not found: " + e.getMessage());
} catch (IOException e) {
    System.out.println("I/O error: " + e.getMessage());
}
```

### 2. Don't Swallow Exceptions

```java
// Bad - exception is silently ignored
try {
    riskyOperation();
} catch (Exception e) {
    // Nothing here - error is hidden!
}

// Good - at least log it
try {
    riskyOperation();
} catch (Exception e) {
    System.err.println("Error: " + e.getMessage());
    e.printStackTrace();
}
```

### 3. Clean Up in Finally or Use Try-With-Resources

```java
// Bad - resource might not be closed
FileReader reader = new FileReader("file.txt");
// Use reader
reader.close();  // What if an exception occurs above?

// Good - use try-with-resources
try (FileReader reader = new FileReader("file.txt")) {
    // Use reader
}  // Automatically closed
```

### 4. Provide Context

```java
// Bad
throw new Exception("Error");

// Good
throw new IllegalArgumentException(
    "Invalid email format: '" + email + "'. Expected format: user@domain.com"
);
```

### 5. Don't Use Exceptions for Control Flow

```java
// Bad
try {
    int i = 0;
    while (true) {
        System.out.println(array[i]);
        i++;
    }
} catch (ArrayIndexOutOfBoundsException e) {
    // End of array reached
}

// Good
for (int i = 0; i < array.length; i++) {
    System.out.println(array[i]);
}
```

## Common Exception Types

### NullPointerException

```java
String text = null;
System.out.println(text.length());  // NullPointerException!
```

**Prevention**:
```java
if (text != null) {
    System.out.println(text.length());
}

// Or use Optional (Chapter 15)
```

### ArrayIndexOutOfBoundsException

```java
int[] numbers = {1, 2, 3};
System.out.println(numbers[10]);  // Out of bounds!
```

**Prevention**:
```java
if (index >= 0 && index < numbers.length) {
    System.out.println(numbers[index]);
}
```

### NumberFormatException

```java
int number = Integer.parseInt("not a number");  // NumberFormatException!
```

**Handling**:
```java
try {
    int number = Integer.parseInt(input);
} catch (NumberFormatException e) {
    System.out.println("Invalid number format");
}
```

### IOException

```java
FileReader reader = new FileReader("nonexistent.txt");  // IOException!
```

**Handling**:
```java
try {
    FileReader reader = new FileReader("data.txt");
    // Use reader
} catch (FileNotFoundException e) {
    System.out.println("File not found");
} catch (IOException e) {
    System.out.println("I/O error");
}
```

## 🎯 Mini-Project: Robust Input Parser

Create a utility class that safely parses user input.

**Requirements**:

1. Method `parseInt(String)` - returns int or default value on error
2. Method `parseDouble(String)` - returns double or default value on error
3. Method `parseBoolean(String)` - accepts "yes"/"no", "true"/"false", "1"/"0"
4. Custom exception `ParseException` for invalid formats
5. Comprehensive error messages

**Template**:

```java
package com.learningjava.util;

public class ParseException extends Exception {
    public ParseException(String message) {
        super(message);
    }

    public ParseException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class InputParser {
    public static int parseInt(String input, int defaultValue) {
        try {
            return Integer.parseInt(input.trim());
        } catch (NumberFormatException e) {
            System.err.println("Invalid integer: " + input);
            return defaultValue;
        }
    }

    public static Integer parseIntOrNull(String input) throws ParseException {
        try {
            return Integer.parseInt(input.trim());
        } catch (NumberFormatException e) {
            throw new ParseException("Cannot parse '" + input + "' as integer", e);
        }
    }

    public static double parseDouble(String input, double defaultValue) {
        // Implement this
    }

    public static boolean parseBoolean(String input) throws ParseException {
        // Implement this - accept multiple formats
    }
}

// Test code
public class ParserDemo {
    public static void main(String[] args) {
        System.out.println(InputParser.parseInt("42", 0));      // 42
        System.out.println(InputParser.parseInt("abc", 0));     // 0 (default)

        try {
            InputParser.parseIntOrNull("abc");
        } catch (ParseException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

## Common Pitfalls

### Pitfall #1: Catching Exception Too Broadly

```java
try {
    // Many operations
} catch (Exception e) {  // Catches TOO much
    System.out.println("Error");
}
```

This catches even exceptions you didn't anticipate. Be specific.

### Pitfall #2: Not Closing Resources

```java
FileReader reader = new FileReader("file.txt");
try {
    // Use reader
} catch (IOException e) {
    return;  // Reader never closed!
}
reader.close();
```

Use try-with-resources instead.

### Pitfall #3: Logging and Rethrowing

```java
try {
    riskyOperation();
} catch (Exception e) {
    e.printStackTrace();
    throw e;  // Exception is logged twice!
}
```

Either log or rethrow, not both.

### Pitfall #4: Catching Throwable

```java
try {
    // Code
} catch (Throwable t) {  // Catches EVERYTHING, including Errors
    // Bad idea
}
```

Don't catch `Throwable` or `Error`. Catch `Exception` at most.

## What We Learned

In this chapter, we:

- ✅ Handled exceptions with try-catch
- ✅ Used finally for cleanup code
- ✅ Leveraged try-with-resources for automatic resource management
- ✅ Understood checked vs. unchecked exceptions
- ✅ Created custom exceptions
- ✅ Learned exception handling best practices

## Up Next

In **Chapter 9: Generics**, we'll learn how to write type-safe, reusable code using generics. No more casting! No more `ClassCastException`!

## 💡 Pro Tips

1. **Use try-with-resources**: Always, for resources
2. **Be specific**: Catch specific exceptions, not `Exception`
3. **Provide context**: Make error messages helpful
4. **Don't swallow exceptions**: At least log them
5. **Fail fast**: Validate input early and throw exceptions immediately

## 📚 Further Reading

- **Exceptions Tutorial**: https://docs.oracle.com/javase/tutorial/essential/exceptions/
- **Exception javadoc**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Exception.html
- **Best Practices**: https://www.baeldung.com/java-exceptions

---

**Next Chapter**: [Chapter 9: Generics (type safety without the pain) →](chapter-09-generics.md)

**Previous Chapter**: [← Chapter 7: Packages and Imports](chapter-07-packages-imports.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
