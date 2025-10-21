# Chapter 11: File I/O and NIO (reading, writing, and not losing data)

> "Working with files is like being a digital librarian. You need to read documents, write new ones, organize them into directories, and occasionally delete that file you accidentally named 'ajsdlkfjasdf.txt'. Java gives you the tools for all of this - from the classic `java.io` package to the modern `java.nio.file` API."

## The Two File I/O APIs

Java has two main APIs for file I/O:

1. **`java.io`** - The original API (since Java 1.0)
   - Stream-based
   - More verbose
   - Still widely used

2. **`java.nio.file`** - The modern API (since Java 7)
   - Path-based
   - More convenient
   - Better error handling
   - **Use this one for new code!**

We'll cover both, but focus on `java.nio.file`.

## Modern File I/O with NIO.2

### Working with Paths

`Path` represents a file or directory path:

```java
import java.nio.file.Path;
import java.nio.file.Paths;

public class PathDemo {
    public static void main(String[] args) {
        // Create a Path
        Path path = Paths.get("data", "users", "info.txt");
        System.out.println(path);  // data/users/info.txt (or data\users\info.txt on Windows)

        // Path information
        System.out.println("File name: " + path.getFileName());  // info.txt
        System.out.println("Parent: " + path.getParent());       // data/users
        System.out.println("Root: " + path.getRoot());           // null (relative path)

        // Absolute path
        Path absolutePath = path.toAbsolutePath();
        System.out.println("Absolute: " + absolutePath);

        // Resolve (combine paths)
        Path base = Paths.get("/home/user");
        Path resolved = base.resolve("documents/file.txt");
        System.out.println(resolved);  // /home/user/documents/file.txt
    }
}
```

### Reading Files

**Read entire file as String**:

```java
import java.nio.file.*;
import java.io.IOException;

public class ReadFileDemo {
    public static void main(String[] args) {
        try {
            Path path = Paths.get("data.txt");

            // Read entire file as String
            String content = Files.readString(path);
            System.out.println(content);

        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
    }
}
```

**Read all lines**:

```java
try {
    List<String> lines = Files.readAllLines(Paths.get("data.txt"));

    for (String line : lines) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

**Read large files line-by-line** (memory efficient):

```java
try (Stream<String> lines = Files.lines(Paths.get("largefile.txt"))) {
    lines.filter(line -> line.contains("important"))
         .forEach(System.out::println);
} catch (IOException e) {
    e.printStackTrace();
}
```

**Read binary data**:

```java
try {
    byte[] bytes = Files.readAllBytes(Paths.get("image.png"));
    System.out.println("File size: " + bytes.length + " bytes");
} catch (IOException e) {
    e.printStackTrace();
}
```

### Writing Files

**Write String to file**:

```java
try {
    Path path = Paths.get("output.txt");
    String content = "Hello, File I/O!";

    Files.writeString(path, content);
    System.out.println("File written successfully");
} catch (IOException e) {
    e.printStackTrace();
}
```

**Write lines to file**:

```java
List<String> lines = Arrays.asList(
    "Line 1",
    "Line 2",
    "Line 3"
);

try {
    Files.write(Paths.get("output.txt"), lines);
} catch (IOException e) {
    e.printStackTrace();
}
```

**Append to file**:

```java
try {
    String newLine = "Appended line\n";
    Files.writeString(
        Paths.get("output.txt"),
        newLine,
        StandardOpenOption.APPEND  // Append instead of overwrite
    );
} catch (IOException e) {
    e.printStackTrace();
}
```

**Write binary data**:

```java
byte[] data = {0x48, 0x65, 0x6C, 0x6C, 0x6F};  // "Hello" in ASCII

try {
    Files.write(Paths.get("binary.dat"), data);
} catch (IOException e) {
    e.printStackTrace();
}
```

### File Operations

**Check if file/directory exists**:

```java
Path path = Paths.get("data.txt");

if (Files.exists(path)) {
    System.out.println("File exists");
}

if (Files.notExists(path)) {
    System.out.println("File does not exist");
}

if (Files.isDirectory(path)) {
    System.out.println("It's a directory");
}

if (Files.isRegularFile(path)) {
    System.out.println("It's a regular file");
}
```

**File attributes**:

```java
try {
    Path path = Paths.get("data.txt");

    System.out.println("Size: " + Files.size(path) + " bytes");
    System.out.println("Is readable: " + Files.isReadable(path));
    System.out.println("Is writable: " + Files.isWritable(path));
    System.out.println("Is executable: " + Files.isExecutable(path));
    System.out.println("Last modified: " + Files.getLastModifiedTime(path));
} catch (IOException e) {
    e.printStackTrace();
}
```

**Copy, move, delete**:

```java
try {
    Path source = Paths.get("original.txt");
    Path target = Paths.get("copy.txt");

    // Copy
    Files.copy(source, target, StandardCopyOption.REPLACE_EXISTING);

    // Move/Rename
    Files.move(target, Paths.get("renamed.txt"), StandardCopyOption.REPLACE_EXISTING);

    // Delete
    Files.delete(Paths.get("renamed.txt"));

    // Delete if exists (doesn't throw exception if file doesn't exist)
    Files.deleteIfExists(Paths.get("maybe_exists.txt"));

} catch (IOException e) {
    e.printStackTrace();
}
```

**Create files and directories**:

```java
try {
    // Create file
    Path file = Paths.get("newfile.txt");
    Files.createFile(file);

    // Create directory
    Path dir = Paths.get("new_directory");
    Files.createDirectory(dir);

    // Create directories (including parents)
    Path nestedDir = Paths.get("a/b/c/d");
    Files.createDirectories(nestedDir);

} catch (IOException e) {
    e.printStackTrace();
}
```

### Listing Directory Contents

```java
try {
    Path dir = Paths.get(".");

    // List files and directories
    try (DirectoryStream<Path> stream = Files.newDirectoryStream(dir)) {
        for (Path entry : stream) {
            System.out.println(entry.getFileName());
        }
    }

    // With glob pattern
    try (DirectoryStream<Path> stream = Files.newDirectoryStream(dir, "*.txt")) {
        for (Path entry : stream) {
            System.out.println(entry);
        }
    }

} catch (IOException e) {
    e.printStackTrace();
}
```

**Walking directory tree**:

```java
try {
    Files.walk(Paths.get("."))
         .filter(Files::isRegularFile)
         .filter(p -> p.toString().endsWith(".java"))
         .forEach(System.out::println);
} catch (IOException e) {
    e.printStackTrace();
}
```

## Classic I/O with java.io

Sometimes you need the classic API (especially when working with older code or streams).

### Reading Text Files

```java
import java.io.*;

// BufferedReader - line-by-line reading
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

### Writing Text Files

```java
// BufferedWriter - efficient writing
try (BufferedWriter writer = new BufferedWriter(new FileWriter("output.txt"))) {
    writer.write("Line 1");
    writer.newLine();
    writer.write("Line 2");
    writer.newLine();
} catch (IOException e) {
    e.printStackTrace();
}

// PrintWriter - convenient writing
try (PrintWriter writer = new PrintWriter("output.txt")) {
    writer.println("Line 1");
    writer.println("Line 2");
    writer.printf("Formatted: %d, %.2f%n", 42, 3.14159);
} catch (IOException e) {
    e.printStackTrace();
}
```

### Reading Binary Files

```java
try (FileInputStream fis = new FileInputStream("image.png");
     BufferedInputStream bis = new BufferedInputStream(fis)) {

    byte[] buffer = new byte[1024];
    int bytesRead;

    while ((bytesRead = bis.read(buffer)) != -1) {
        // Process bytes
        System.out.println("Read " + bytesRead + " bytes");
    }
} catch (IOException e) {
    e.printStackTrace();
}
```

### Writing Binary Files

```java
try (FileOutputStream fos = new FileOutputStream("output.dat");
     BufferedOutputStream bos = new BufferedOutputStream(fos)) {

    byte[] data = {0x01, 0x02, 0x03, 0x04};
    bos.write(data);

} catch (IOException e) {
    e.printStackTrace();
}
```

## Object Serialization

Save objects to files and load them back:

```java
import java.io.*;

// Make class serializable
public class Person implements Serializable {
    private static final long serialVersionUID = 1L;

    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}
```

**Write object to file**:

```java
Person person = new Person("Alice", 30);

try (ObjectOutputStream oos = new ObjectOutputStream(
        new FileOutputStream("person.ser"))) {

    oos.writeObject(person);
    System.out.println("Object saved");

} catch (IOException e) {
    e.printStackTrace();
}
```

**Read object from file**:

```java
try (ObjectInputStream ois = new ObjectInputStream(
        new FileInputStream("person.ser"))) {

    Person loaded = (Person) ois.readObject();
    System.out.println("Loaded: " + loaded);

} catch (IOException | ClassNotFoundException e) {
    e.printStackTrace();
}
```

**Warning**: Serialization has issues (security, versioning). For modern applications, prefer JSON or other formats.

## Working with Temporary Files

```java
try {
    // Create temporary file
    Path tempFile = Files.createTempFile("myapp_", ".tmp");
    System.out.println("Temp file: " + tempFile);

    // Write to it
    Files.writeString(tempFile, "Temporary data");

    // Delete on exit
    tempFile.toFile().deleteOnExit();

    // Or delete immediately
    // Files.delete(tempFile);

} catch (IOException e) {
    e.printStackTrace();
}
```

## File Watching

Monitor directories for changes:

```java
import java.nio.file.*;

public class FileWatcherDemo {
    public static void main(String[] args) {
        try {
            WatchService watchService = FileSystems.getDefault().newWatchService();
            Path dir = Paths.get(".");

            dir.register(watchService,
                StandardWatchEventKinds.ENTRY_CREATE,
                StandardWatchEventKinds.ENTRY_MODIFY,
                StandardWatchEventKinds.ENTRY_DELETE);

            System.out.println("Watching directory: " + dir);

            while (true) {
                WatchKey key = watchService.take();

                for (WatchEvent<?> event : key.pollEvents()) {
                    System.out.println("Event: " + event.kind() + " - " + event.context());
                }

                if (!key.reset()) {
                    break;
                }
            }
        } catch (IOException | InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

## 🎯 Mini-Project: Log File Analyzer

Create a program that analyzes log files and generates reports.

**Requirements**:
1. Read a log file line by line
2. Count occurrences of ERROR, WARN, INFO
3. Find the most common error message
4. Save report to a new file

**Sample log file** (`app.log`):
```
2024-01-15 10:23:45 INFO Application started
2024-01-15 10:23:50 ERROR Database connection failed
2024-01-15 10:24:00 WARN Slow query detected
2024-01-15 10:24:10 ERROR Database connection failed
2024-01-15 10:24:20 INFO User logged in
```

**Template**:

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.*;

public class LogAnalyzer {
    public static void main(String[] args) {
        try {
            Map<String, Integer> levels = new HashMap<>();
            Map<String, Integer> errorMessages = new HashMap<>();

            // Read log file
            List<String> lines = Files.readAllLines(Paths.get("app.log"));

            for (String line : lines) {
                // Parse log level
                if (line.contains("ERROR")) {
                    levels.put("ERROR", levels.getOrDefault("ERROR", 0) + 1);
                    // Extract error message
                    String message = line.substring(line.indexOf("ERROR") + 6).trim();
                    errorMessages.put(message, errorMessages.getOrDefault(message, 0) + 1);
                } else if (line.contains("WARN")) {
                    levels.put("WARN", levels.getOrDefault("WARN", 0) + 1);
                } else if (line.contains("INFO")) {
                    levels.put("INFO", levels.getOrDefault("INFO", 0) + 1);
                }
            }

            // Generate report
            StringBuilder report = new StringBuilder();
            report.append("=== Log Analysis Report ===\n\n");
            report.append("Log Levels:\n");
            levels.forEach((level, count) ->
                report.append(String.format("  %s: %d\n", level, count))
            );

            report.append("\nMost Common Errors:\n");
            errorMessages.entrySet().stream()
                .sorted((e1, e2) -> e2.getValue().compareTo(e1.getValue()))
                .limit(5)
                .forEach(e ->
                    report.append(String.format("  %s (%d times)\n", e.getKey(), e.getValue()))
                );

            // Write report
            Files.writeString(Paths.get("log_report.txt"), report.toString());
            System.out.println("Report generated: log_report.txt");

            // Also print to console
            System.out.println(report);

        } catch (IOException e) {
            System.err.println("Error analyzing log: " + e.getMessage());
        }
    }
}
```

## Common Pitfalls

### Pitfall #1: Not Closing Resources

```java
// Bad - resource leak!
FileReader reader = new FileReader("file.txt");
// ... use reader
reader.close();  // What if exception occurs above?

// Good - try-with-resources
try (FileReader reader = new FileReader("file.txt")) {
    // ... use reader
}  // Automatically closed
```

### Pitfall #2: Using Wrong Encoding

```java
// Platform-dependent encoding (bad!)
Files.readAllLines(path);

// Explicit encoding (good!)
Files.readAllLines(path, StandardCharsets.UTF_8);
```

### Pitfall #3: Not Checking if File Exists

```java
// Bad - might throw exception
Files.delete(path);

// Better
if (Files.exists(path)) {
    Files.delete(path);
}

// Best
Files.deleteIfExists(path);
```

### Pitfall #4: Reading Entire Large File into Memory

```java
// Bad for large files!
String content = Files.readString(Paths.get("huge.log"));  // OutOfMemoryError!

// Better - stream it
try (Stream<String> lines = Files.lines(Paths.get("huge.log"))) {
    lines.forEach(System.out::println);
}
```

## What We Learned

In this chapter, we:

- ✅ Worked with modern NIO.2 API (`Path`, `Files`)
- ✅ Read and wrote files (text and binary)
- ✅ Performed file operations (copy, move, delete)
- ✅ Listed and walked directory trees
- ✅ Used classic `java.io` streams
- ✅ Serialized objects
- ✅ Monitored file system changes

## Up Next

In **Chapter 12: Strings, StringBuilder, and Text Processing**, we'll dive deep into string manipulation, regular expressions, and efficient text processing.

## 💡 Pro Tips

1. **Use NIO.2 for new code**: `Files` and `Paths` are simpler and better
2. **Always use try-with-resources**: For automatic resource cleanup
3. **Specify encoding**: Use `StandardCharsets.UTF_8` explicitly
4. **Stream large files**: Don't load everything into memory
5. **Check Files.exists()**: Before operations that might fail

## 📚 Further Reading

- **File I/O Tutorial**: https://docs.oracle.com/javase/tutorial/essential/io/
- **Files class**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Files.html
- **Path interface**: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/file/Path.html

---

**Next Chapter**: [Chapter 12: Strings, StringBuilder, and Text Processing →](chapter-12-strings-text-processing.md)

**Previous Chapter**: [← Chapter 10: Collections Framework](chapter-10-collections-framework.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
