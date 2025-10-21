# Chapter 3: Control Flow (if you've programmed before, this'll be familiar)

> "Program flow control is like giving directions to a very literal robot. 'If you see a red light, stop. While the light is red, wait. For each person in the crosswalk, continue waiting.' The robot will do *exactly* what you say, so you better be precise."

## You Already Know This (Kind Of)

If you've programmed in C, C++, C#, JavaScript, or any C-family language, Java's control flow will feel like coming home. If you're from Python, it's similar but with curly braces and parentheses. If you're from some exotic language nobody's heard of... well, you'll figure it out.

The basics are the same across most languages: make decisions, repeat things, jump around. Java just has its own syntax and a few quirks worth knowing about.

## If Statements: Making Decisions

The humble `if` statement. You know it, you love it, you can't live without it.

```java
package com.learningjava;

public class IfStatements {
    public static void main(String[] args) {
        int age = 25;

        if (age >= 18) {
            System.out.println("You're an adult!");
        }

        // if-else
        if (age >= 21) {
            System.out.println("You can drink in the US!");
        } else {
            System.out.println("No drinks for you yet.");
        }

        // if-else-if chain
        if (age < 13) {
            System.out.println("You're a kid");
        } else if (age < 20) {
            System.out.println("You're a teenager");
        } else if (age < 65) {
            System.out.println("You're an adult");
        } else {
            System.out.println("You're a senior");
        }
    }
}
```

### The Syntax

```java
if (condition) {
    // code to execute if condition is true
}
```

**Key points**:
- Condition must be a `boolean` (not `1` or `0`, not `null` or not-null, just `true` or `false`)
- Parentheses around the condition are required
- Curly braces are technically optional for single statements, but **don't skip them** (trust me on this)

### Single-Line If Statements (The Dangerous Way)

```java
if (age >= 18)
    System.out.println("Adult");
    System.out.println("This always runs!");  // Not part of the if!
```

See the problem? The indentation lies. Only the first statement is controlled by the `if`. This is a source of bugs.

**Always use braces**:
```java
if (age >= 18) {
    System.out.println("Adult");
    System.out.println("Seriously, you're an adult");
}
```

## Comparison and Logical Operators

You'll use these in conditions constantly:

### Comparison Operators

```java
int a = 10;
int b = 20;

boolean isEqual = (a == b);          // false
boolean isNotEqual = (a != b);       // true
boolean isGreater = (a > b);         // false
boolean isLess = (a < b);            // true
boolean isGreaterOrEqual = (a >= b); // false
boolean isLessOrEqual = (a <= b);    // true
```

**Remember**: `==` for comparison, `=` for assignment. Mix them up and you'll have a bad time.

### Logical Operators

```java
boolean hasLicense = true;
boolean hasInsurance = true;
int age = 25;

// AND - both must be true
if (age >= 16 && hasLicense) {
    System.out.println("Can drive");
}

// OR - at least one must be true
if (hasLicense || age >= 18) {
    System.out.println("Can rent a car maybe");
}

// NOT - inverts the boolean
if (!hasInsurance) {
    System.out.println("Get insurance!");
}

// Combining operators
if ((age >= 16 && hasLicense) || age >= 25) {
    System.out.println("Eligible for rental");
}
```

**Operator precedence**:
1. `!` (NOT)
2. `&&` (AND)
3. `||` (OR)

Use parentheses to make your intentions clear!

### Short-Circuit Evaluation

Java uses **short-circuit** evaluation for `&&` and `||`:

```java
boolean result = expensiveCheck() && quickCheck();
// If expensiveCheck() returns false, quickCheck() never runs!

boolean result2 = quickCheck() || expensiveCheck();
// If quickCheck() returns true, expensiveCheck() never runs!
```

This is useful for avoiding null pointer exceptions:

```java
String text = null;

// Safe!
if (text != null && text.length() > 0) {
    System.out.println(text);
}

// Would crash:
// if (text.length() > 0 && text != null) {  // NullPointerException!
```

## The Ternary Operator

A compact if-else for simple cases:

```java
int age = 20;
String status = (age >= 18) ? "adult" : "minor";
System.out.println(status);  // "adult"

// Equivalent to:
String status2;
if (age >= 18) {
    status2 = "adult";
} else {
    status2 = "minor";
}
```

**Syntax**: `condition ? valueIfTrue : valueIfFalse`

**Use it for**: Simple assignments
**Don't use it for**: Complex logic (it becomes unreadable fast)

## Switch Statements: Multiple Choices

When you have multiple possible values to check, `switch` can be cleaner than a chain of if-else-if:

```java
package com.learningjava;

public class SwitchStatements {
    public static void main(String[] args) {
        int dayOfWeek = 3;
        String dayName;

        switch (dayOfWeek) {
            case 1:
                dayName = "Monday";
                break;
            case 2:
                dayName = "Tuesday";
                break;
            case 3:
                dayName = "Wednesday";
                break;
            case 4:
                dayName = "Thursday";
                break;
            case 5:
                dayName = "Friday";
                break;
            case 6:
                dayName = "Saturday";
                break;
            case 7:
                dayName = "Sunday";
                break;
            default:
                dayName = "Invalid day";
                break;
        }

        System.out.println(dayName);  // "Wednesday"
    }
}
```

### The Break Statement

**Important**: The `break` statement is crucial! Without it, execution "falls through" to the next case:

```java
int number = 1;

switch (number) {
    case 1:
        System.out.println("One");
        // No break! Falls through...
    case 2:
        System.out.println("Two");
        // Falls through...
    case 3:
        System.out.println("Three");
        break;
}

// Output:
// One
// Two
// Three
```

Sometimes fall-through is intentional:

```java
String month = "February";

switch (month) {
    case "December":
    case "January":
    case "February":
        System.out.println("Winter");
        break;
    case "March":
    case "April":
    case "May":
        System.out.println("Spring");
        break;
    // etc...
}
```

### Switch Expressions (Java 14+)

Modern Java has a better switch that doesn't require `break` and can return values:

```java
int dayOfWeek = 3;

String dayName = switch (dayOfWeek) {
    case 1 -> "Monday";
    case 2 -> "Tuesday";
    case 3 -> "Wednesday";
    case 4 -> "Thursday";
    case 5 -> "Friday";
    case 6 -> "Saturday";
    case 7 -> "Sunday";
    default -> "Invalid day";
};

System.out.println(dayName);  // "Wednesday"
```

Much cleaner! The `->` arrow automatically prevents fall-through.

You can also use multiple values per case:

```java
String month = "February";

String season = switch (month) {
    case "December", "January", "February" -> "Winter";
    case "March", "April", "May" -> "Spring";
    case "June", "July", "August" -> "Summer";
    case "September", "October", "November" -> "Fall";
    default -> "Unknown";
};
```

## While Loops: Repeat While True

The `while` loop executes as long as the condition is true:

```java
package com.learningjava;

public class WhileLoops {
    public static void main(String[] args) {
        int count = 0;

        while (count < 5) {
            System.out.println("Count: " + count);
            count++;
        }

        // Output:
        // Count: 0
        // Count: 1
        // Count: 2
        // Count: 3
        // Count: 4
    }
}
```

**Danger**: Infinite loops are easy to create:

```java
while (true) {
    System.out.println("This will run forever!");
    System.out.println("Hope you know how to Ctrl+C...");
}
```

Sometimes infinite loops are intentional (like in server applications), but usually they're bugs.

### Do-While Loops

Similar to `while`, but the condition is checked *after* the first execution:

```java
int count = 0;

do {
    System.out.println("Count: " + count);
    count++;
} while (count < 5);

// The loop body runs at least once, even if the condition is initially false
```

Use `do-while` when you need to execute the loop body at least once.

## For Loops: Counting Made Easy

The classic `for` loop for counting:

```java
package com.learningjava;

public class ForLoops {
    public static void main(String[] args) {
        // Basic for loop
        for (int i = 0; i < 5; i++) {
            System.out.println("i: " + i);
        }

        // Counting backwards
        for (int i = 10; i > 0; i--) {
            System.out.println("Countdown: " + i);
        }
        System.out.println("Blastoff!");

        // Step by 2
        for (int i = 0; i < 10; i += 2) {
            System.out.println("Even: " + i);
        }
    }
}
```

### For Loop Anatomy

```java
for (initialization; condition; update) {
    // loop body
}
```

1. **Initialization**: Runs once before the loop starts
2. **Condition**: Checked before each iteration
3. **Update**: Runs after each iteration

This is equivalent to:

```java
{
    initialization;
    while (condition) {
        // loop body
        update;
    }
}
```

### Multiple Variables

You can declare multiple variables in a for loop:

```java
for (int i = 0, j = 10; i < j; i++, j--) {
    System.out.println("i: " + i + ", j: " + j);
}
```

### Enhanced For Loop (For-Each)

When you just want to iterate over every element in an array or collection:

```java
String[] fruits = {"Apple", "Banana", "Cherry"};

// Enhanced for loop (for-each)
for (String fruit : fruits) {
    System.out.println(fruit);
}

// Equivalent traditional for loop:
for (int i = 0; i < fruits.length; i++) {
    System.out.println(fruits[i]);
}
```

**Syntax**: `for (Type variable : collection)`

The for-each loop is cleaner and less error-prone. Use it when you don't need the index.

## Break and Continue

Control statements to modify loop behavior:

### Break: Exit the Loop

```java
for (int i = 0; i < 10; i++) {
    if (i == 5) {
        break;  // Exit the loop entirely
    }
    System.out.println(i);
}
// Output: 0, 1, 2, 3, 4
```

### Continue: Skip to Next Iteration

```java
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) {
        continue;  // Skip even numbers
    }
    System.out.println(i);
}
// Output: 1, 3, 5, 7, 9
```

### Labeled Breaks (Rare but Useful)

Break out of nested loops:

```java
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) {
            break outer;  // Breaks out of BOTH loops
        }
        System.out.println("i=" + i + ", j=" + j);
    }
}
```

## 🎯 Mini-Project: FizzBuzz

The classic programming interview question! Write a program that prints numbers from 1 to 100, but:

- For multiples of 3, print "Fizz" instead of the number
- For multiples of 5, print "Buzz" instead of the number
- For multiples of both 3 and 5, print "FizzBuzz"

**Example output**:
```
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
16
...
```

**Template**:

```java
package com.learningjava;

public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 100; i++) {
            // Your code here!
            // Hint: Check divisibility by both 3 and 5 first
        }
    }
}
```

**Bonus Challenge**: Make it configurable - take the max number as a command-line argument.

## 🎯 Mini-Project: Prime Number Checker

Write a program that checks if a number is prime (only divisible by 1 and itself).

**Requirements**:
1. Use a loop to check divisibility
2. Use `break` to exit early when you find a divisor
3. Print whether the number is prime or not

**Template**:

```java
package com.learningjava;

public class PrimeChecker {
    public static void main(String[] args) {
        int number = 29;
        boolean isPrime = true;

        // Your code here!
        // Hint: Check if number is divisible by any number from 2 to number-1
        // Optimization: Only need to check up to sqrt(number)

        if (isPrime) {
            System.out.println(number + " is prime");
        } else {
            System.out.println(number + " is not prime");
        }
    }
}
```

## Common Pitfalls

### Pitfall #1: Off-by-One Errors

```java
// Want to print 1 to 10
for (int i = 1; i < 10; i++) {  // Wrong! Only goes to 9
    System.out.println(i);
}

// Correct:
for (int i = 1; i <= 10; i++) {
    System.out.println(i);
}
```

### Pitfall #2: Infinite Loops

```java
int i = 0;
while (i < 10) {
    System.out.println(i);
    // Forgot to increment i!
}
```

### Pitfall #3: Modifying Loop Variable in For-Each

```java
int[] numbers = {1, 2, 3, 4, 5};

for (int num : numbers) {
    num = num * 2;  // This does NOT modify the array!
}

System.out.println(Arrays.toString(numbers));  // Still [1, 2, 3, 4, 5]
```

For-each gives you a *copy* of each element. To modify an array, use a traditional for loop with index.

### Pitfall #4: Using == to Compare Strings

```java
String input = "yes";

if (input == "yes") {  // WRONG! Might not work
    System.out.println("Confirmed");
}

// Correct:
if (input.equals("yes")) {
    System.out.println("Confirmed");
}

// Even better (null-safe):
if ("yes".equals(input)) {
    System.out.println("Confirmed");
}
```

## What We Learned

In this chapter, we:

- ✅ Mastered if-else statements and conditions
- ✅ Learned comparison and logical operators
- ✅ Used the ternary operator for simple conditions
- ✅ Worked with switch statements (both classic and modern)
- ✅ Controlled repetition with while, do-while, and for loops
- ✅ Used break and continue to modify loop behavior
- ✅ Wrote FizzBuzz (now you can pass that interview!)

## Up Next

In **Chapter 4: Methods, Classes, and Objects**, we dive into object-oriented programming. This is where Java really shines. We'll create our own classes, define methods, and start building reusable, organized code.

## 💡 Pro Tips

1. **Always use braces** with if statements, even for single lines
2. **Prefer for-each loops** when you don't need the index
3. **Use switch expressions** (Java 14+) instead of old-style switch when possible
4. **Be careful with infinite loops** - always make sure your loop condition will eventually become false

## 📚 Further Reading

- **Control Flow Statements**: https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html
- **Switch Expressions**: https://openjdk.org/jeps/361
- **Java Operators**: https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html

---

**Next Chapter**: [Chapter 4: Methods, Classes, and Objects (OOP: The Java Way) →](chapter-04-methods-classes-objects.md)

**Previous Chapter**: [← Chapter 2: Variables, Types, and the JVM's Type System](chapter-02-variables-types-jvm.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
