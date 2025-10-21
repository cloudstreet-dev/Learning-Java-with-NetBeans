# Chapter 2: Variables, Types, and the JVM's Type System

> "In Java, everything has a type. Your variables have types. Your methods return types. Even `void` is a type. Java really, *really* wants you to be explicit about what kind of data you're dealing with."

## Welcome to Type Country

If you're coming from Python or JavaScript, Java's type system might feel restrictive at first. "Why can't I just assign a string to a variable that used to hold a number?" you might ask. Well, Java has opinions about that, and those opinions are enforced by the compiler.

But here's the thing: once you get used to it, Java's type system is actually kind of nice. It catches errors before your code even runs, your IDE can give you better autocomplete suggestions, and when you come back to code you wrote six months ago, you actually know what type of data each variable contains.

## Primitive Types: The Building Blocks

Java has eight primitive types. These are the fundamental data types baked into the language itself. They're not objects (we'll get to objects in Chapter 4), they're just... data.

### The Eight Primitives

Let's meet the cast:

```java
package com.learningjava;

public class PrimitiveTypes {
    public static void main(String[] args) {
        // Integer types (whole numbers)
        byte smallNumber = 127;              // 8-bit: -128 to 127
        short mediumNumber = 32000;          // 16-bit: -32,768 to 32,767
        int normalNumber = 2_147_483_647;    // 32-bit: about -2B to 2B
        long bigNumber = 9_223_372_036_854_775_807L; // 64-bit: really big

        // Floating-point types (decimal numbers)
        float singlePrecision = 3.14159f;    // 32-bit decimal
        double doublePrecision = 3.14159265358979; // 64-bit decimal

        // Other types
        char letter = 'A';                   // 16-bit Unicode character
        boolean isJavaFun = true;            // true or false

        System.out.println("byte: " + smallNumber);
        System.out.println("short: " + mediumNumber);
        System.out.println("int: " + normalNumber);
        System.out.println("long: " + bigNumber);
        System.out.println("float: " + singlePrecision);
        System.out.println("double: " + doublePrecision);
        System.out.println("char: " + letter);
        System.out.println("boolean: " + isJavaFun);
    }
}
```

### Wait, Why So Many Integer Types?

Good question! The reason is **memory efficiency** and **range**.

- **`byte`**: Use when you're dealing with raw binary data or need to save memory
- **`short`**: Rarely used these days (memory is cheap)
- **`int`**: The default. Use this for most integer operations
- **`long`**: When `int` isn't big enough (timestamps, large counts, etc.)

**Pro Tip**: Did you notice the underscores in `2_147_483_647`? Java lets you use underscores in numeric literals for readability. `1_000_000` is way easier to read than `1000000`.

### Floating-Point Numbers: The Decimal Dilemma

Two choices here:

- **`float`**: 32-bit, must end with `f` (like `3.14f`)
- **`double`**: 64-bit, the default for decimal numbers

**Real Talk**: Just use `double`. The memory difference is negligible on modern systems, and `double` has better precision. The only time you use `float` is when you're working with APIs that specifically require it (like graphics programming).

### Characters and Strings (Wait, Where's String?)

**`char`**: Holds a single Unicode character. Note the single quotes:

```java
char letterA = 'A';
char emoji = '😀';  // Yes, Java supports Unicode emojis!
char unicode = '\u0041';  // 'A' in Unicode escape sequence
```

**Where's `String`?**

`String` is *not* a primitive type. It's a class (an object). We'll talk more about it soon, but here's a sneak peek:

```java
String text = "Hello";  // This is an object, not a primitive!
```

### Booleans: True or False (Nothing Else)

Unlike C or JavaScript, Java's `boolean` can *only* be `true` or `false`. Not `1` or `0`, not `"true"` or `null`. Just `true` or `false`.

```java
boolean isValid = true;
boolean isEmpty = false;

// This won't compile:
// boolean wrong = 1;  // Error! int can't be converted to boolean
```

This is actually great for code clarity and prevents a whole class of bugs.

## Reference Types: Objects and More

Everything that's not a primitive type is a **reference type**. This includes:

- **Classes** (like `String`, `ArrayList`, your own classes)
- **Interfaces** (we'll cover these in Chapter 6)
- **Arrays** (yep, arrays are objects in Java)
- **Enums** (special type of class)

Here's the key difference:

- **Primitive types** store the actual value
- **Reference types** store a reference (memory address) to an object

### The String Class

`String` is the most commonly used reference type. It's so common that Java gives it special treatment:

```java
package com.learningjava;

public class StringExamples {
    public static void main(String[] args) {
        // Creating strings
        String greeting = "Hello";
        String name = "Java";

        // String concatenation
        String message = greeting + ", " + name + "!";
        System.out.println(message);  // Hello, Java!

        // String length
        System.out.println("Length: " + message.length());

        // String methods
        System.out.println("Uppercase: " + message.toUpperCase());
        System.out.println("Lowercase: " + message.toLowerCase());
        System.out.println("Starts with 'Hello': " + message.startsWith("Hello"));

        // Strings are immutable
        String original = "Java";
        String modified = original.toUpperCase();
        System.out.println("Original: " + original);   // Still "Java"
        System.out.println("Modified: " + modified);   // "JAVA"
    }
}
```

**Key Point**: Strings in Java are **immutable**. When you "modify" a string, you're actually creating a new string. The original never changes.

### Null: The Billion-Dollar Mistake

Reference types can be `null`, which means "no object here." Primitives cannot be `null`.

```java
String text = null;  // Valid
int number = null;   // Error! Primitives can't be null
```

Null references are a common source of errors (the infamous `NullPointerException`). We'll learn how to handle them safely in Chapter 15 when we cover `Optional`.

## Type Inference with var (Java 10+)

Modern Java has a `var` keyword that lets the compiler infer the type for you:

```java
package com.learningjava;

public class VarExamples {
    public static void main(String[] args) {
        // Instead of this:
        String message = "Hello, Java!";
        int count = 42;
        double price = 19.99;

        // You can write this:
        var messageVar = "Hello, Java!";     // Inferred as String
        var countVar = 42;                    // Inferred as int
        var priceVar = 19.99;                 // Inferred as double

        // The compiler figures out the types
        System.out.println(messageVar.getClass().getName());  // java.lang.String
    }
}
```

**Important `var` Rules**:

1. **Must be initialized**: `var x;` won't compile. The compiler needs to infer the type from something.
2. **Can't be `null`**: `var x = null;` won't work. What type would it be?
3. **Local variables only**: No `var` for fields, parameters, or return types.

**When to use `var`**:

- ✅ When the type is obvious: `var list = new ArrayList<String>();`
- ✅ When the type is long and ugly: `var connection = DriverManager.getConnection(url);`
- ❌ When it reduces clarity: `var data = getData();` (what type is `data`?)

## Type Casting and Conversion

Sometimes you need to convert between types.

### Widening Conversion (Automatic)

Going from a smaller type to a larger type is automatic:

```java
int smallNumber = 100;
long bigNumber = smallNumber;  // Automatic conversion, no problem

float floatNumber = 3.14f;
double doubleNumber = floatNumber;  // Automatic conversion
```

### Narrowing Conversion (Manual Casting)

Going from a larger type to a smaller type requires an explicit cast:

```java
long bigNumber = 100L;
int smallNumber = (int) bigNumber;  // Explicit cast required

double doubleValue = 3.14159;
int intValue = (int) doubleValue;  // intValue = 3 (truncated, not rounded!)

// Be careful with this!
int tooBig = (int) 3_000_000_000L;  // Result: -1294967296 (overflow!)
```

**Warning**: Narrowing conversions can lose data. Use them carefully!

### String Conversions

Converting to and from strings is super common:

```java
// Number to String
int number = 42;
String str1 = String.valueOf(number);
String str2 = Integer.toString(number);
String str3 = "" + number;  // Concatenation trick (not recommended)

// String to number
String text = "42";
int parsed = Integer.parseInt(text);
double parsedDouble = Double.parseDouble("3.14");

// Handling parse errors (we'll cover exceptions in Chapter 8)
try {
    int invalid = Integer.parseInt("not a number");
} catch (NumberFormatException e) {
    System.out.println("That's not a number!");
}
```

## Wrapper Classes: Primitives as Objects

Sometimes you need primitives to behave like objects (for example, when working with collections). Java provides **wrapper classes**:

| Primitive | Wrapper Class |
|-----------|---------------|
| `byte`    | `Byte`        |
| `short`   | `Short`       |
| `int`     | `Integer`     |
| `long`    | `Long`        |
| `float`   | `Float`       |
| `double`  | `Double`      |
| `char`    | `Character`   |
| `boolean` | `Boolean`     |

```java
// Boxing: primitive to wrapper
int primitive = 42;
Integer wrapped = Integer.valueOf(primitive);

// Unboxing: wrapper to primitive
Integer wrappedNumber = 100;
int primitiveNumber = wrappedNumber.intValue();

// Autoboxing (Java 5+) - happens automatically
Integer auto = 42;               // Autoboxing
int primitiveAuto = auto;        // Auto-unboxing
```

**Real Talk**: You'll mostly encounter wrapper classes when working with collections (which we'll cover in Chapter 10). For now, just know they exist.

## Constants: Final Variables

Use the `final` keyword to create constants:

```java
package com.learningjava;

public class Constants {
    public static void main(String[] args) {
        final int MAX_USERS = 100;
        final double PI = 3.14159265358979;
        final String APP_NAME = "My Awesome App";

        System.out.println("Max users: " + MAX_USERS);

        // This won't compile:
        // MAX_USERS = 200;  // Error! Can't modify final variable
    }
}
```

**Convention**: Constants are usually named in `SCREAMING_SNAKE_CASE`.

## Default Values

If you don't initialize a field (instance variable), Java gives it a default value:

```java
public class DefaultValues {
    // Instance variables (fields) get default values
    int number;          // 0
    double decimal;      // 0.0
    boolean flag;        // false
    String text;         // null

    public static void main(String[] args) {
        DefaultValues obj = new DefaultValues();
        System.out.println(obj.number);   // 0
        System.out.println(obj.decimal);  // 0.0
        System.out.println(obj.flag);     // false
        System.out.println(obj.text);     // null
    }
}
```

**But**: Local variables inside methods **must** be initialized before use. The compiler will complain if you don't:

```java
public static void main(String[] args) {
    int x;
    // System.out.println(x);  // Error! Variable might not have been initialized
}
```

## 🎯 Mini-Project: Temperature Converter

Create a program that converts temperatures between Celsius, Fahrenheit, and Kelvin.

**Requirements**:
1. Store temperatures as `double` values
2. Use constants for conversion formulas
3. Print the results with appropriate labels
4. Use `var` where it makes sense

**Conversion formulas**:
- Celsius to Fahrenheit: `F = C × 9/5 + 32`
- Celsius to Kelvin: `K = C + 273.15`
- Fahrenheit to Celsius: `C = (F - 32) × 5/9`

**Template**:

```java
package com.learningjava;

public class TemperatureConverter {
    public static void main(String[] args) {
        // Define your temperature constants
        final double CELSIUS_TEMP = 25.0;

        // Perform conversions
        var fahrenheit = CELSIUS_TEMP * 9/5 + 32;
        var kelvin = CELSIUS_TEMP + 273.15;

        // Print results
        System.out.println(CELSIUS_TEMP + "°C is:");
        System.out.println("  " + fahrenheit + "°F");
        System.out.println("  " + kelvin + "K");

        // Bonus: Convert back to verify
    }
}
```

**Bonus Challenge**: Create a temperature converter that takes user input from the command line arguments (`String[] args`) and converts it.

## Common Pitfalls

### Pitfall #1: Integer Division

```java
double result = 5 / 2;  // result is 2.0, not 2.5!
```

Why? Because `5` and `2` are integers, so Java does integer division (truncating the decimal part). The result is then converted to `double`.

**Fix**:
```java
double result = 5.0 / 2;  // Now result is 2.5
// or
double result = (double) 5 / 2;
```

### Pitfall #2: Comparing Strings with ==

```java
String str1 = "Hello";
String str2 = "Hello";
String str3 = new String("Hello");

System.out.println(str1 == str2);   // true (string interning)
System.out.println(str1 == str3);   // false! (different objects)
System.out.println(str1.equals(str3));  // true (correct way)
```

**Rule**: Always use `.equals()` to compare strings, not `==`. We'll cover why in Chapter 4.

### Pitfall #3: Null Pointer Exceptions

```java
String text = null;
System.out.println(text.length());  // NullPointerException!
```

Always check for `null` before calling methods on reference types (or use `Optional` in Chapter 15).

### Pitfall #4: Floating-Point Precision

```java
double a = 0.1;
double b = 0.2;
double c = a + b;
System.out.println(c);  // 0.30000000000000004 (wat.)
System.out.println(c == 0.3);  // false!
```

Floating-point arithmetic is imprecise. For money calculations, use `BigDecimal` (which we'll cover later).

## What We Learned

In this chapter, we:

- ✅ Explored Java's eight primitive types
- ✅ Understood the difference between primitives and reference types
- ✅ Learned about `String` and its immutability
- ✅ Discovered `var` for type inference
- ✅ Learned about type casting and conversions
- ✅ Met wrapper classes for primitives
- ✅ Created constants with `final`

## Up Next

In **Chapter 3: Control Flow**, we'll learn how to make decisions and repeat operations using if statements, loops, and more. You know this stuff from other languages, but Java has its own syntax and idioms we'll explore.

## 💡 Pro Tips

1. **Use `var` judiciously**: It's convenient, but clarity > brevity
2. **Prefer `double` over `float`**: Unless you have a specific reason not to
3. **Always use `.equals()` for String comparison**: Not `==`
4. **Watch out for integer division**: Cast to `double` if you need decimal results

## 📚 Further Reading

- **Java Primitives**: https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html
- **String Documentation**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html
- **Type Inference with var**: https://openjdk.org/jeps/286

---

**Next Chapter**: [Chapter 3: Control Flow (if you've programmed before, this'll be familiar) →](chapter-03-control-flow.md)

**Previous Chapter**: [← Chapter 1: Hello Java World](chapter-01-hello-java-world.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
