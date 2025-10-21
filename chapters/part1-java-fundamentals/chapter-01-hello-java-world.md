# Chapter 1: Hello Java World

> "In the beginning, there was C. And then there was C++. And then Sun Microsystems said, 'Let there be Java!' And there was Java. And it was... verbose. But also kind of awesome."

## Welcome to Java!

So you want to learn Java? Excellent choice! Java is like that reliable friend who shows up to every party wearing business casual attire. Sure, they might not be the life of the party like Python with its one-liners, or as edgy as Rust with its memory safety obsession, but they're dependable, they get the job done, and they've been around long enough to know where all the bodies are buried.

Java has been powering enterprise applications, Android apps, and countless backend systems since 1995. That's almost 30 years of battle-tested, production-ready code. When you learn Java, you're not just learning a language; you're joining a massive ecosystem of libraries, frameworks, and tools that can help you build pretty much anything.

## Why Java (and Why Now)?

Before we dive into code, let's address the elephant in the room: "Isn't Java old and dying?"

**Short answer**: Nope.

**Longer answer**: Java is still one of the most popular programming languages in the world. It runs on billions of devices (remember "write once, run anywhere"?), it's constantly evolving with new features, and it's not going anywhere soon. Plus, learning Java opens doors to:

- **Android development** (Kotlin is great, but it's still Java under the hood)
- **Enterprise applications** (banks, insurance companies, and corporations love Java)
- **Backend services** (Spring Boot is everywhere)
- **Big data** (Hadoop, Spark, Kafka - all Java/JVM-based)
- **Desktop applications** (which is where NetBeans Platform comes in!)

Also, Java has gotten *much* better in recent years. If your last encounter with Java was in 2010, you're in for a pleasant surprise. Modern Java has lambdas, streams, var keyword, pattern matching, and even some features that make it feel almost... fun?

## What You'll Need

Before we write our first program, let's get your environment set up. Don't worry - this is way easier than it used to be.

### Step 1: Install the Java Development Kit (JDK)

The JDK is the toolkit that lets you write, compile, and run Java programs. We'll use JDK 17, which is a Long-Term Support (LTS) version, meaning it'll be supported and updated for years to come.

**Download**: Head to https://adoptium.net/ and download Eclipse Temurin JDK 17 (or later) for your operating system.

**Why Adoptium?** It's free, open-source, and backed by the Eclipse Foundation. Oracle's JDK is fine too, but Adoptium is community-friendly and doesn't come with licensing headaches.

**Installation**:
- **Windows**: Run the installer, click "Next" a bunch of times, done.
- **macOS**: Open the .pkg file, follow the prompts, maybe restart your terminal.
- **Linux**: Use your package manager or extract the tarball. You know the drill.

**Verify Installation**: Open your terminal (or Command Prompt on Windows) and type:

```bash
java -version
```

You should see something like:

```
openjdk version "17.0.9" 2023-10-17
OpenJDK Runtime Environment Temurin-17.0.9+9 (build 17.0.9+9)
OpenJDK 64-Bit Server VM Temurin-17.0.9+9 (build 17.0.9+9, mixed mode, sharing)
```

If you see version numbers, congratulations! You've got Java installed.

### Step 2: Install Apache NetBeans

NetBeans is our IDE of choice for this book (shocking, I know, given the title). It's free, open-source, and specifically designed for Java development. Plus, we'll eventually use it to build NetBeans Platform applications, which would be awkward to do in VS Code.

**Download**: Go to https://netbeans.apache.org/download/index.html and grab the latest version (13 or later).

**Installation**:
- **Windows/macOS**: Run the installer, accept the defaults, enjoy.
- **Linux**: Download the AppImage or use your package manager.

**First Launch**: When you first open NetBeans, it might take a moment to start up. That's normal - it's indexing the JDK and setting things up. Go grab a coffee.

### Step 3: Verify Everything Works

Open NetBeans and go to **Tools → Java Platforms**. You should see your JDK 17 listed there. If not, click "Add Platform" and point it to your JDK installation directory.

## Your First Java Program

Alright, enough setup. Let's write some code!

### Creating a New Project

In NetBeans:

1. Go to **File → New Project**
2. Choose **Java with Maven → Java Application**
3. Click **Next**
4. Set **Project Name** to `HelloJava`
5. Choose a **Project Location** (wherever you keep your code)
6. Set **Group ID** to `com.learningjava` (this is Maven convention - think of it like a namespace)
7. Click **Finish**

NetBeans will create a new project with a basic structure. You'll see something like this in the Projects pane:

```
HelloJava
├── Source Packages
│   └── com.learningjava
│       └── HelloJava.java
└── Dependencies
```

### The Hello World Program

Open `HelloJava.java`. You'll see some code that NetBeans generated for you. Let's replace it with this:

```java
package com.learningjava;

public class HelloJava {
    public static void main(String[] args) {
        System.out.println("Hello, Java World!");
    }
}
```

Now click the green **Run Project** button (or press F6). You should see this in the Output window:

```
Hello, Java World!
BUILD SUCCESS
```

Congratulations! You've just run your first Java program. 🎉

## Breaking It Down

Let's dissect this program line by line, because there's more going on here than meets the eye.

### Line 1: The Package Declaration

```java
package com.learningjava;
```

This declares that our class belongs to the `com.learningjava` package. Think of packages as namespaces or modules in other languages. They help organize code and prevent naming conflicts.

**Why `com.learningjava`?**
By convention, Java packages use reverse domain names. If you owned `learningjava.com`, you'd use `com.learningjava` as your package prefix. This ensures uniqueness across the entire Java ecosystem. Smart, right?

### Line 3: The Class Declaration

```java
public class HelloJava {
```

Everything in Java lives inside a class. Even this simple program. Let's break down this line:

- **`public`**: This class is accessible from anywhere. We'll talk more about access modifiers later.
- **`class`**: We're declaring a class (duh).
- **`HelloJava`**: The name of our class. It **must** match the filename (`HelloJava.java`). Java is picky about this.

**Pro Tip**: Class names in Java use PascalCase (first letter of each word capitalized). This is convention, not law, but breaking it will make other Java developers sad.

### Line 4: The Main Method

```java
public static void main(String[] args) {
```

This is the entry point of your program - where execution begins. Let's unpack this beast:

- **`public`**: The method can be called from outside the class
- **`static`**: The method belongs to the class itself, not to instances of the class
- **`void`**: The method doesn't return anything
- **`main`**: The name (this is special - the JVM looks for a method called `main`)
- **`String[] args`**: An array of Strings representing command-line arguments

**If you're coming from Python**, think of this like:
```python
if __name__ == "__main__":
    # your code here
```

**If you're coming from JavaScript**, it's like:
```javascript
function main(args) {
    // your code here
}
```

Except in Java, you **must** have this exact signature for the JVM to recognize it as an entry point.

### Line 5: The Actual Code

```java
System.out.println("Hello, Java World!");
```

Finally, we do something! This line prints text to the console. Let's dissect it:

- **`System`**: A built-in class that provides access to system-level functionality
- **`out`**: A static field in the `System` class representing standard output
- **`println`**: A method that prints a line (with a newline at the end)
- **`"Hello, Java World!"`**: A String literal - text in double quotes

**Note**: In Java, statements end with semicolons. Forget one, and the compiler will yell at you. It's like JavaScript, but not optional.

**Compare to other languages**:
```python
# Python
print("Hello, Java World!")
```

```javascript
// JavaScript
console.log("Hello, Java World!");
```

```csharp
// C#
Console.WriteLine("Hello, Java World!");
```

Java is definitely more verbose, but that's partly because it's being explicit about what's happening. `System.out` is literally the system's output stream. No ambiguity there.

## How Java Works: Compile Then Run

Here's something important to understand: Java is **not** an interpreted language like Python or JavaScript. Instead, it uses a hybrid approach:

1. **You write source code** (`.java` files)
2. **The Java compiler (`javac`) compiles it to bytecode** (`.class` files)
3. **The JVM (Java Virtual Machine) executes the bytecode**

This is why Java is "write once, run anywhere" - the bytecode is platform-independent. The same `.class` file runs on Windows, macOS, Linux, or even your toaster (if it has a JVM).

When you clicked "Run" in NetBeans, it did this behind the scenes:

```bash
# Compile
javac HelloJava.java

# Run
java com.learningjava.HelloJava
```

The compiled `.class` files are in your project's `target/classes/` directory. Go ahead, look for them!

## Making It More Interesting

Let's modify our program to do something slightly more interesting:

```java
package com.learningjava;

public class HelloJava {
    public static void main(String[] args) {
        String name = "Java Learner";
        int currentYear = 2024;

        System.out.println("Hello, " + name + "!");
        System.out.println("Welcome to Java in " + currentYear);
        System.out.println("Java has been around since 1995.");
        System.out.println("That's " + (currentYear - 1995) + " years of evolution!");
    }
}
```

Run this (F6), and you'll see:

```
Hello, Java Learner!
Welcome to Java in 2024
Java has been around since 1995.
That's 29 years of evolution!
```

### What's New Here?

- **Variables**: `String name` and `int currentYear` store data
- **String concatenation**: The `+` operator joins strings together
- **Arithmetic**: `(currentYear - 1995)` does math
- **Type inference**: Actually, we're not using it yet, but we could with `var` (coming in Chapter 2)

## 🎯 Mini-Project: Personal Greeting

Let's make this more personal. Modify the program to:

1. Store your name in a variable
2. Store your favorite programming language (before Java, obviously)
3. Print a greeting that includes both
4. Calculate and print how many years until you've been programming for 10 years (make up a start year if you need to)

Here's a template to get you started:

```java
package com.learningjava;

public class HelloJava {
    public static void main(String[] args) {
        // Your code here!
        String myName = "???";
        String favoriteLang = "???";
        int startYear = 2020;  // When you started programming
        int currentYear = 2024;

        // Print your greeting
        // Calculate years of experience
        // Calculate years until 10-year mark
    }
}
```

**Bonus Challenge**: Make the output look nice with some formatting. Can you figure out how to add line breaks (`\n`) in strings?

## Common Pitfalls

### Pitfall #1: Forgetting Semicolons

```java
System.out.println("Hello")  // Error! Missing semicolon
```

The compiler will complain. Java is not Python - semicolons are mandatory.

### Pitfall #2: Mismatched Class Names

If your file is `HelloJava.java`, your class **must** be named `HelloJava` (case-sensitive). This won't work:

```java
public class helloJava {  // Wrong! Doesn't match filename
```

### Pitfall #3: Wrong Main Method Signature

The `main` method must be exactly:

```java
public static void main(String[] args)
```

Not `public void main()`, not `static void main(String[] arguments)`, and definitely not `def main():`. The JVM is very particular about this.

### Pitfall #4: Case Sensitivity

Java is case-sensitive. `System` is not the same as `system`. `String` is not `string`. This trips up Python developers especially.

## What We Learned

In this chapter, we:

- ✅ Installed the JDK and NetBeans
- ✅ Created our first Java project
- ✅ Wrote and ran "Hello World"
- ✅ Understood packages, classes, and the main method
- ✅ Learned about Java's compile-then-run model
- ✅ Played with variables and string concatenation

## Up Next

In **Chapter 2: Variables, Types, and the JVM's Type System**, we'll dive deeper into Java's type system, explore primitive types vs objects, and understand why Java is so particular about types (spoiler: it's for your own good).

We'll also introduce `var`, which makes Java feel almost modern!

## 💡 Pro Tips

1. **Use NetBeans shortcuts**: F6 to run, Ctrl+Space for code completion, Alt+Shift+F to format code
2. **Read compiler errors**: They're actually pretty helpful once you learn to parse them
3. **Experiment**: Change the code, break it, fix it. That's how you learn.

## 📚 Further Reading

- **Official Java Tutorial**: https://docs.oracle.com/javase/tutorial/
- **NetBeans Getting Started**: https://netbeans.apache.org/tutorial/main/kb/docs/java/quickstart/
- **Apache NetBeans Wiki**: https://cwiki.apache.org/confluence/display/NETBEANS/

---

**Next Chapter**: [Chapter 2: Variables, Types, and the JVM's Type System →](chapter-02-variables-types-jvm.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
