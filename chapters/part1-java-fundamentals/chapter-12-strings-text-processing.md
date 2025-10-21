# Chapter 12: Strings, StringBuilder, and Text Processing

> "Strings are everywhere in programming. User input, file contents, error messages, API responses - it's all text. Java has powerful tools for manipulating strings, from simple concatenation to complex pattern matching with regular expressions. Just remember: strings are immutable, so if you're building strings in a loop, use StringBuilder or you'll make the garbage collector very, very busy."

## String Basics (Revisited)

We covered strings briefly in Chapter 2, but let's go deeper.

### String Immutability

**Strings are immutable** - once created, they can't be changed:

```java
String text = "Hello";
text.toUpperCase();  // Creates new string, doesn't modify text!

System.out.println(text);  // Still "Hello"

// To actually use the uppercase version:
String upper = text.toUpperCase();
System.out.println(upper);  // "HELLO"
```

**Why immutable?**
- Thread safety
- String pooling (memory efficiency)
- Security (can't modify strings passed to security-sensitive methods)

### String Pool

Java interns string literals to save memory:

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1 == s2);  // true - same object in string pool
System.out.println(s1 == s3);  // false - s3 is a new object
System.out.println(s1.equals(s3));  // true - same content
```

## Common String Methods

```java
String text = "  Hello, World!  ";

// Length
text.length();  // 17 (including spaces)

// Character access
text.charAt(2);  // 'H'

// Substring
text.substring(2, 7);  // "Hello"
text.substring(2);     // "Hello, World!  " (from index 2 to end)

// Trimming
text.trim();  // "Hello, World!" (removes leading/trailing whitespace)
text.strip();  // "Hello, World!" (better trim, handles Unicode whitespace)

// Case conversion
text.toUpperCase();  // "  HELLO, WORLD!  "
text.toLowerCase();  // "  hello, world!  "

// Checking content
text.isEmpty();           // false
text.isBlank();          // false (has non-whitespace characters)
"   ".isBlank();         // true

// Starts/Ends with
text.startsWith("  He");  // true
text.endsWith("!  ");     // true

// Contains
text.contains("World");  // true

// Replace
text.replace("World", "Java");  // "  Hello, Java!  "
text.replaceAll("\\s+", " ");   // " Hello, World! " (regex)
text.replaceFirst("l", "L");    // "  HeLlo, World!  "

// Split
String csv = "apple,banana,cherry";
String[] fruits = csv.split(",");  // ["apple", "banana", "cherry"]

// Join
String joined = String.join(", ", fruits);  // "apple, banana, cherry"
```

## String Formatting

### String.format()

```java
String name = "Alice";
int age = 30;
double height = 1.65;

// Format string
String formatted = String.format("Name: %s, Age: %d, Height: %.2fm", name, age, height);
System.out.println(formatted);
// Output: Name: Alice, Age: 30, Height: 1.65m

// Common format specifiers:
// %s - String
// %d - integer (decimal)
// %f - floating point
// %b - boolean
// %c - character
// %n - newline (platform-independent)

// Width and alignment
String.format("|%10s|", "Hi");    // "|        Hi|" (right-aligned, width 10)
String.format("|%-10s|", "Hi");   // "|Hi        |" (left-aligned)
String.format("|%010d|", 42);     // "|0000000042|" (zero-padded)

// Precision
String.format("%.2f", 3.14159);   // "3.14" (2 decimal places)
String.format("%.5s", "Hello!");  // "Hello" (first 5 characters)
```

### Text Blocks (Java 15+)

Multi-line strings without escape characters:

```java
String json = """
    {
        "name": "Alice",
        "age": 30,
        "email": "alice@example.com"
    }
    """;

String html = """
    <html>
        <body>
            <h1>Hello, World!</h1>
        </body>
    </html>
    """;

String sql = """
    SELECT id, name, email
    FROM users
    WHERE age > 18
      AND active = true
    ORDER BY name
    """;
```

Much cleaner than:

```java
String json = "{\n" +
              "    \"name\": \"Alice\",\n" +
              "    \"age\": 30,\n" +
              "    \"email\": \"alice@example.com\"\n" +
              "}";
```

## StringBuilder: Efficient String Building

When concatenating strings in loops, use `StringBuilder`:

```java
// BAD - creates many temporary strings
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i + ",";  // Creates a new string each iteration!
}

// GOOD - uses StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i).append(",");
}
String result = sb.toString();
```

### StringBuilder Methods

```java
StringBuilder sb = new StringBuilder();

// Append
sb.append("Hello");
sb.append(" ");
sb.append("World");

// Method chaining
sb.append("!").append(" ").append("Java");

// Insert
sb.insert(5, ",");  // "Hello, World! Java"

// Delete
sb.delete(5, 6);  // Remove comma

// Replace
sb.replace(0, 5, "Hi");  // "Hi World! Java"

// Reverse
sb.reverse();  // "avaJ !dlroW iH"
sb.reverse();  // Back to normal

// Convert to String
String result = sb.toString();

// Capacity and length
sb.length();    // Current length
sb.capacity();  // Current capacity
sb.setLength(10);  // Truncate or extend
```

### When to Use StringBuilder

**Use StringBuilder when**:
- Building strings in loops
- Many concatenations
- Performance matters

**String concatenation is fine when**:
- Simple, one-time concatenation
- Literal strings: `"Hello" + " " + "World"`
- The compiler optimizes this to StringBuilder anyway

## Regular Expressions

Pattern matching with regex:

### Basic Matching

```java
String text = "The quick brown fox";

// Check if pattern matches
if (text.matches(".*brown.*")) {
    System.out.println("Contains 'brown'");
}

// Replace with regex
String result = text.replaceAll("\\b\\w{5}\\b", "[5]");  // Replace 5-letter words
System.out.println(result);  // "The [5] [5] fox"

// Split with regex
String data = "apple,banana,,cherry,";
String[] parts = data.split(",");  // ["apple", "banana", "", "cherry", ""]
```

### Pattern and Matcher

For more control:

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

String text = "Email me at alice@example.com or bob@test.org";
Pattern pattern = Pattern.compile("\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}\\b");
Matcher matcher = pattern.matcher(text);

// Find all matches
while (matcher.find()) {
    System.out.println("Found: " + matcher.group());
}
// Output:
// Found: alice@example.com
// Found: bob@test.org
```

### Common Regex Patterns

```java
// Email (simple)
"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}$"

// Phone number (US)
"^\\(? \\d{3}\\)?[- ]?\\d{3}[- ]?\\d{4}$"

// URL
"^https?://[\\w\\.-]+(:\\d+)?(/.*)?$"

// Date (YYYY-MM-DD)
"^\\d{4}-\\d{2}-\\d{2}$"

// IPv4 address
"^\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}$"

// Hexadecimal color
"^#?[0-9A-Fa-f]{6}$"
```

### Regex Character Classes

```java
\\d  // Digit [0-9]
\\D  // Not a digit
\\w  // Word character [A-Za-z0-9_]
\\W  // Not a word character
\\s  // Whitespace [ \t\n\r]
\\S  // Not whitespace
.    // Any character (except newline)
^    // Start of line
$    // End of line
\\b  // Word boundary

// Quantifiers
*    // 0 or more
+    // 1 or more
?    // 0 or 1
{n}  // Exactly n
{n,} // n or more
{n,m} // Between n and m

// Groups and alternation
()   // Capturing group
|    // Or
[]   // Character class
[^]  // Negated character class
```

### Validation Examples

```java
public class Validator {
    public static boolean isValidEmail(String email) {
        return email.matches("^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}$");
    }

    public static boolean isValidPhone(String phone) {
        return phone.matches("^\\d{3}-\\d{3}-\\d{4}$");
    }

    public static boolean isValidZipCode(String zip) {
        return zip.matches("^\\d{5}(-\\d{4})?$");
    }

    public static boolean isStrongPassword(String password) {
        // At least 8 chars, 1 uppercase, 1 lowercase, 1 digit, 1 special char
        return password.matches("^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[@$!%*?&])[A-Za-z\\d@$!%*?&]{8,}$");
    }
}
```

## Text Processing Patterns

### Parsing CSV

```java
String csv = "name,age,email\nAlice,30,alice@example.com\nBob,25,bob@test.org";

String[] lines = csv.split("\n");

for (int i = 1; i < lines.length; i++) {  // Skip header
    String[] fields = lines[i].split(",");
    String name = fields[0];
    int age = Integer.parseInt(fields[1]);
    String email = fields[2];

    System.out.printf("%s is %d years old (%s)%n", name, age, email);
}
```

### Parsing Key-Value Pairs

```java
String config = "name=MyApp\nversion=1.0\nport=8080";

Map<String, String> settings = new HashMap<>();

for (String line : config.split("\n")) {
    String[] parts = line.split("=", 2);
    if (parts.length == 2) {
        settings.put(parts[0], parts[1]);
    }
}

System.out.println(settings.get("port"));  // "8080"
```

### Word Count

```java
String text = "The quick brown fox jumps over the lazy dog";

String[] words = text.toLowerCase().split("\\s+");
Map<String, Integer> wordCount = new HashMap<>();

for (String word : words) {
    wordCount.put(word, wordCount.getOrDefault(word, 0) + 1);
}

wordCount.forEach((word, count) ->
    System.out.println(word + ": " + count)
);
```

## StringJoiner and Collectors.joining()

Joining strings with delimiters:

### StringJoiner

```java
import java.util.StringJoiner;

StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.add("apple");
sj.add("banana");
sj.add("cherry");

System.out.println(sj);  // [apple, banana, cherry]
```

### Stream.joining()

```java
List<String> fruits = Arrays.asList("apple", "banana", "cherry");

String joined = fruits.stream()
                      .collect(Collectors.joining(", "));
System.out.println(joined);  // apple, banana, cherry

// With prefix and suffix
String withBrackets = fruits.stream()
                            .collect(Collectors.joining(", ", "[", "]"));
System.out.println(withBrackets);  // [apple, banana, cherry]
```

## 🎯 Mini-Project: Text Analyzer

Create a comprehensive text analysis tool.

**Requirements**:
1. Count words, sentences, paragraphs
2. Find longest word
3. Calculate average word length
4. Count occurrences of specific words
5. Generate readability statistics
6. Find all email addresses and URLs

**Template**:

```java
import java.util.*;
import java.util.regex.*;

public class TextAnalyzer {
    private final String text;

    public TextAnalyzer(String text) {
        this.text = text;
    }

    public int countWords() {
        return text.split("\\s+").length;
    }

    public int countSentences() {
        return text.split("[.!?]+").length;
    }

    public int countParagraphs() {
        return text.split("\n\n+").length;
    }

    public String findLongestWord() {
        String[] words = text.split("\\s+");
        return Arrays.stream(words)
                     .max(Comparator.comparingInt(String::length))
                     .orElse("");
    }

    public double averageWordLength() {
        String[] words = text.split("\\s+");
        return Arrays.stream(words)
                     .mapToInt(String::length)
                     .average()
                     .orElse(0.0);
    }

    public Map<String, Integer> wordFrequency() {
        Map<String, Integer> freq = new HashMap<>();
        String[] words = text.toLowerCase()
                            .replaceAll("[^a-z ]", "")
                            .split("\\s+");

        for (String word : words) {
            freq.put(word, freq.getOrDefault(word, 0) + 1);
        }

        return freq;
    }

    public List<String> findEmails() {
        List<String> emails = new ArrayList<>();
        Pattern pattern = Pattern.compile("\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Z|a-z]{2,}\\b");
        Matcher matcher = pattern.matcher(text);

        while (matcher.find()) {
            emails.add(matcher.group());
        }

        return emails;
    }

    public void printReport() {
        System.out.println("=== Text Analysis Report ===");
        System.out.println("Words: " + countWords());
        System.out.println("Sentences: " + countSentences());
        System.out.println("Paragraphs: " + countParagraphs());
        System.out.println("Longest word: " + findLongestWord());
        System.out.printf("Average word length: %.2f%n", averageWordLength());

        System.out.println("\nTop 10 words:");
        wordFrequency().entrySet().stream()
            .sorted((e1, e2) -> e2.getValue().compareTo(e1.getValue()))
            .limit(10)
            .forEach(e -> System.out.printf("  %s: %d%n", e.getKey(), e.getValue()));

        List<String> emails = findEmails();
        if (!emails.isEmpty()) {
            System.out.println("\nEmail addresses found:");
            emails.forEach(e -> System.out.println("  " + e));
        }
    }

    public static void main(String[] args) {
        String sampleText = """
            Java is a powerful programming language. It was created by James Gosling.
            Many developers use Java for enterprise applications. Java is also used
            for Android development.

            Contact me at info@example.com for more information.
            """;

        TextAnalyzer analyzer = new TextAnalyzer(sampleText);
        analyzer.printReport();
    }
}
```

## Common Pitfalls

### Pitfall #1: Using + in Loops

```java
// Bad - quadratic time complexity
String result = "";
for (int i = 0; i < 10000; i++) {
    result += i;  // Creates new string each time
}

// Good - linear time
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

### Pitfall #2: Forgetting String is Immutable

```java
String text = "hello";
text.toUpperCase();  // Does nothing!

// Correct:
text = text.toUpperCase();
```

### Pitfall #3: Not Escaping Regex Special Characters

```java
String text = "Price: $10.99";
String[] parts = text.split(".");  // Wrong! . matches ANY character

// Correct:
String[] parts = text.split("\\.");  // Escape the dot
```

### Pitfall #4: Using == Instead of equals()

```java
String s1 = new String("hello");
String s2 = new String("hello");

if (s1 == s2) {  // false - different objects
    // Won't execute
}

if (s1.equals(s2)) {  // true - same content
    // Will execute
}
```

## What We Learned

In this chapter, we:

- ✅ Mastered string manipulation methods
- ✅ Understood string immutability and the string pool
- ✅ Used StringBuilder for efficient string building
- ✅ Formatted strings with String.format() and text blocks
- ✅ Matched patterns with regular expressions
- ✅ Processed and analyzed text data
- ✅ Joined strings with StringJoiner and Collectors.joining()

## Up Next

In **Chapter 13: Lambdas and Functional Interfaces**, we'll dive into modern Java's functional programming features. Get ready for concise, expressive code!

## 💡 Pro Tips

1. **Use StringBuilder for loops**: Avoid + concatenation in loops
2. **Remember strings are immutable**: Always capture the result
3. **Use text blocks**: For multi-line strings (Java 15+)
4. **Learn regex basics**: Incredibly powerful for text processing
5. **Use Pattern.quote()**: To escape regex special characters

## 📚 Further Reading

- **String API**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html
- **Regular Expressions**: https://docs.oracle.com/javase/tutorial/essential/regex/
- **StringBuilder**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StringBuilder.html

---

**Next Chapter**: [Chapter 13: Lambdas and Functional Interfaces (Java's functional side) →](chapter-13-lambdas-functional-interfaces.md)

**Previous Chapter**: [← Chapter 11: File I/O and NIO](chapter-11-file-io-nio.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
