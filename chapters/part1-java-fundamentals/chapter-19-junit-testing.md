# Chapter 19: JUnit and Testing (write code that works)

> "Writing code without tests is like building a bridge without checking if it can hold weight. Sure, it might work... until someone drives a truck across it. Testing isn't just about catching bugs - it's about confidence, documentation, and sleep. Good tests mean you can refactor fearlessly, deploy confidently, and actually go home at 5 PM instead of staying late to fix production issues."

## Why Test?

**Reality check**: Most bugs are found by users. Embarrassing bugs. Expensive bugs. Bugs that make you wonder "how did this even get to production?"

**Testing benefits**:
- **Catch bugs early**: Before users do
- **Prevent regressions**: Old bugs don't come back
- **Enable refactoring**: Change code confidently
- **Document behavior**: Tests show how code should work
- **Improve design**: Testable code is usually better code

**The testing pyramid**:
```
       /\
      /  \  E2E Tests (few)
     /____\
    /      \ Integration Tests (some)
   /________\
  /          \ Unit Tests (many)
 /__________\
```

We'll focus on **unit tests** - testing individual components in isolation.

## JUnit 5 Basics

JUnit is the de facto testing framework for Java. Version 5 (Jupiter) is modern and feature-rich.

### Setup with Maven

```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.9.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.22.2</version>
        </plugin>
    </plugins>
</build>
```

### Project Structure

```
myproject/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── com/example/
│   │           └── Calculator.java
│   └── test/
│       └── java/
│           └── com/example/
│               └── CalculatorTest.java
└── pom.xml
```

### Your First Test

```java
// src/main/java/com/example/Calculator.java
package com.example;

public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public double divide(int a, int b) {
        if (b == 0) {
            throw new IllegalArgumentException("Cannot divide by zero");
        }
        return (double) a / b;
    }
}
```

```java
// src/test/java/com/example/CalculatorTest.java
package com.example;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    @Test
    void testAddition() {
        Calculator calc = new Calculator();
        assertEquals(5, calc.add(2, 3));
        assertEquals(0, calc.add(-1, 1));
        assertEquals(-5, calc.add(-2, -3));
    }

    @Test
    void testSubtraction() {
        Calculator calc = new Calculator();
        assertEquals(1, calc.subtract(3, 2));
        assertEquals(-2, calc.subtract(-1, 1));
    }

    @Test
    void testMultiplication() {
        Calculator calc = new Calculator();
        assertEquals(6, calc.multiply(2, 3));
        assertEquals(0, calc.multiply(0, 5));
        assertEquals(-10, calc.multiply(-2, 5));
    }

    @Test
    void testDivision() {
        Calculator calc = new Calculator();
        assertEquals(2.0, calc.divide(4, 2), 0.001);
        assertEquals(2.5, calc.divide(5, 2), 0.001);
    }

    @Test
    void testDivisionByZero() {
        Calculator calc = new Calculator();
        assertThrows(IllegalArgumentException.class, () -> {
            calc.divide(10, 0);
        });
    }
}
```

Run tests:
```bash
mvn test
```

## Assertions

JUnit provides many assertion methods:

### Equality

```java
@Test
void testEquality() {
    assertEquals(expected, actual);
    assertEquals(expected, actual, "Custom error message");
    assertEquals(3.14, actual, 0.01);  // Delta for floating point

    assertNotEquals(5, 10);
}
```

### Boolean

```java
@Test
void testBoolean() {
    assertTrue(condition);
    assertTrue(condition, "Should be true");

    assertFalse(condition);
}
```

### Null Checks

```java
@Test
void testNull() {
    assertNull(object);
    assertNotNull(object);
}
```

### Reference Equality

```java
@Test
void testReferences() {
    String s1 = "hello";
    String s2 = "hello";
    String s3 = new String("hello");

    assertSame(s1, s2);  // Same object reference
    assertNotSame(s1, s3);  // Different objects
}
```

### Arrays and Iterables

```java
@Test
void testArrays() {
    int[] expected = {1, 2, 3};
    int[] actual = {1, 2, 3};
    assertArrayEquals(expected, actual);
}

@Test
void testIterables() {
    List<String> expected = Arrays.asList("a", "b", "c");
    List<String> actual = Arrays.asList("a", "b", "c");
    assertIterableEquals(expected, actual);
}
```

### Exceptions

```java
@Test
void testException() {
    assertThrows(IllegalArgumentException.class, () -> {
        throw new IllegalArgumentException("Error");
    });

    // Capture exception for further assertions
    Exception exception = assertThrows(IllegalArgumentException.class, () -> {
        throw new IllegalArgumentException("Invalid input");
    });
    assertEquals("Invalid input", exception.getMessage());
}
```

### Multiple Assertions

```java
@Test
void testMultiple() {
    Person person = new Person("Alice", 30);

    // All assertions execute even if some fail
    assertAll(
        () -> assertEquals("Alice", person.getName()),
        () -> assertEquals(30, person.getAge()),
        () -> assertNotNull(person.getEmail())
    );
}
```

### Timeout

```java
@Test
void testTimeout() {
    assertTimeout(Duration.ofSeconds(2), () -> {
        // Operation that should complete within 2 seconds
        Thread.sleep(1000);
    });

    // Abort after timeout
    assertTimeoutPreemptively(Duration.ofSeconds(1), () -> {
        // This is interrupted if it takes too long
        Thread.sleep(500);
    });
}
```

## Test Lifecycle

### Setup and Teardown

```java
import org.junit.jupiter.api.*;

class DatabaseTest {
    private Database db;

    @BeforeAll  // Run once before all tests
    static void setupClass() {
        System.out.println("Setting up test class");
    }

    @BeforeEach  // Run before each test
    void setup() {
        db = new Database();
        db.connect();
        System.out.println("Test setup complete");
    }

    @Test
    void testInsert() {
        db.insert("data");
        assertTrue(db.contains("data"));
    }

    @Test
    void testDelete() {
        db.insert("data");
        db.delete("data");
        assertFalse(db.contains("data"));
    }

    @AfterEach  // Run after each test
    void teardown() {
        db.disconnect();
        System.out.println("Test teardown complete");
    }

    @AfterAll  // Run once after all tests
    static void teardownClass() {
        System.out.println("Tearing down test class");
    }
}
```

Execution order:
```
1. setupClass() - once
2. setup() → testInsert() → teardown()
3. setup() → testDelete() → teardown()
4. teardownClass() - once
```

## Display Names

Make test output more readable:

```java
@DisplayName("Calculator Tests")
class CalculatorTest {

    @Test
    @DisplayName("Adding two positive numbers should return their sum")
    void testAddition() {
        assertEquals(5, calc.add(2, 3));
    }

    @Test
    @DisplayName("Division by zero should throw IllegalArgumentException")
    void testDivisionByZero() {
        assertThrows(IllegalArgumentException.class, () -> calc.divide(10, 0));
    }
}
```

## Conditional Test Execution

### Assumptions

Skip test if condition isn't met:

```java
import org.junit.jupiter.api.Assumptions;

@Test
void testOnlyOnLinux() {
    assumeTrue(System.getProperty("os.name").toLowerCase().contains("linux"));
    // Test only runs on Linux
    assertTrue(someLinuxSpecificFeature());
}

@Test
void testWithDatabaseAvailable() {
    assumingThat(isDatabaseAvailable(), () -> {
        // Only runs if database is available
        testDatabaseFeature();
    });

    // This always runs
    testLocalFeature();
}
```

### Conditional Annotations

```java
import org.junit.jupiter.api.condition.*;

@Test
@EnabledOnOs(OS.LINUX)
void testLinuxOnly() {
    // Runs only on Linux
}

@Test
@DisabledOnOs(OS.WINDOWS)
void testNotOnWindows() {
    // Runs everywhere except Windows
}

@Test
@EnabledOnJre(JRE.JAVA_17)
void testJava17Feature() {
    // Only on Java 17
}

@Test
@EnabledIf("customCondition")
void testWithCustomCondition() {
    // Runs if condition method returns true
}

boolean customCondition() {
    return System.getenv("INTEGRATION_TESTS") != null;
}
```

## Parameterized Tests

Run same test with different inputs:

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.*;

class ParameterizedTests {

    @ParameterizedTest
    @ValueSource(ints = {1, 2, 3, 4, 5})
    void testWithInts(int number) {
        assertTrue(number > 0);
    }

    @ParameterizedTest
    @ValueSource(strings = {"Hello", "World", "JUnit"})
    void testWithStrings(String word) {
        assertFalse(word.isEmpty());
    }

    @ParameterizedTest
    @NullSource
    @EmptySource
    @ValueSource(strings = {" ", "   "})
    void testNullEmptyAndBlank(String input) {
        assertTrue(input == null || input.isBlank());
    }

    @ParameterizedTest
    @EnumSource(Month.class)
    void testWithEnums(Month month) {
        assertNotNull(month);
    }

    @ParameterizedTest
    @MethodSource("stringProvider")
    void testWithMethodSource(String argument) {
        assertNotNull(argument);
    }

    static Stream<String> stringProvider() {
        return Stream.of("apple", "banana", "cherry");
    }

    @ParameterizedTest
    @CsvSource({
        "1, 2, 3",
        "10, 20, 30",
        "-1, -2, -3"
    })
    void testAddition(int a, int b, int expected) {
        assertEquals(expected, a + b);
    }

    @ParameterizedTest
    @CsvFileSource(resources = "/test-data.csv")
    void testWithCsvFile(String name, int age) {
        assertNotNull(name);
        assertTrue(age > 0);
    }
}
```

## Nested Tests

Organize related tests:

```java
@DisplayName("Calculator Tests")
class CalculatorTest {
    Calculator calc;

    @BeforeEach
    void setup() {
        calc = new Calculator();
    }

    @Nested
    @DisplayName("Addition Tests")
    class AdditionTests {
        @Test
        @DisplayName("Positive numbers")
        void testPositive() {
            assertEquals(5, calc.add(2, 3));
        }

        @Test
        @DisplayName("Negative numbers")
        void testNegative() {
            assertEquals(-5, calc.add(-2, -3));
        }
    }

    @Nested
    @DisplayName("Division Tests")
    class DivisionTests {
        @Test
        @DisplayName("Valid division")
        void testValid() {
            assertEquals(2.0, calc.divide(4, 2), 0.001);
        }

        @Test
        @DisplayName("Division by zero throws exception")
        void testByZero() {
            assertThrows(IllegalArgumentException.class, () -> calc.divide(10, 0));
        }
    }
}
```

## Test-Driven Development (TDD)

**Red-Green-Refactor** cycle:

### 1. Red - Write Failing Test

```java
@Test
void testPalindromeChecker() {
    assertTrue(isPalindrome("racecar"));
    assertTrue(isPalindrome("A man a plan a canal Panama"));
    assertFalse(isPalindrome("hello"));
}
```

Test fails (method doesn't exist yet).

### 2. Green - Make It Pass

```java
public boolean isPalindrome(String text) {
    String cleaned = text.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();
    String reversed = new StringBuilder(cleaned).reverse().toString();
    return cleaned.equals(reversed);
}
```

Test passes!

### 3. Refactor - Improve Code

```java
public boolean isPalindrome(String text) {
    String cleaned = text.replaceAll("[^a-zA-Z0-9]", "").toLowerCase();
    int left = 0;
    int right = cleaned.length() - 1;

    while (left < right) {
        if (cleaned.charAt(left) != cleaned.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

Tests still pass! Refactoring successful.

## Mocking with Mockito

Sometimes you need to fake dependencies:

### Setup

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>5.2.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>5.2.0</version>
    <scope>test</scope>
</dependency>
```

### Basic Mocking

```java
import org.mockito.*;
import static org.mockito.Mockito.*;

class UserService {
    private UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public String getUserName(int id) {
        User user = repository.findById(id);
        return user != null ? user.getName() : "Unknown";
    }
}

class UserServiceTest {
    @Test
    void testGetUserName() {
        // Create mock
        UserRepository mockRepo = mock(UserRepository.class);

        // Define behavior
        User mockUser = new User(1, "Alice");
        when(mockRepo.findById(1)).thenReturn(mockUser);

        // Test
        UserService service = new UserService(mockRepo);
        assertEquals("Alice", service.getUserName(1));

        // Verify interaction
        verify(mockRepo).findById(1);
    }
}
```

### Mockito Annotations

```java
import org.mockito.junit.jupiter.MockitoExtension;
import org.junit.jupiter.api.extension.ExtendWith;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock
    private UserRepository repository;

    @InjectMocks
    private UserService service;

    @Test
    void testGetUserName() {
        User mockUser = new User(1, "Alice");
        when(repository.findById(1)).thenReturn(mockUser);

        assertEquals("Alice", service.getUserName(1));
        verify(repository).findById(1);
    }
}
```

### Stubbing

```java
@Test
void testStubbing() {
    UserRepository mock = mock(UserRepository.class);

    // Return value
    when(mock.findById(1)).thenReturn(new User(1, "Alice"));

    // Return different values on successive calls
    when(mock.count()).thenReturn(1L, 2L, 3L);

    // Throw exception
    when(mock.findById(999)).thenThrow(new NotFoundException());

    // Return based on argument
    when(mock.findById(anyInt())).thenAnswer(invocation -> {
        int id = invocation.getArgument(0);
        return new User(id, "User" + id);
    });
}
```

### Verification

```java
@Test
void testVerification() {
    UserRepository mock = mock(UserRepository.class);

    // Use the mock
    mock.findById(1);
    mock.findById(1);
    mock.delete(5);

    // Verify calls
    verify(mock).findById(1);  // Called at least once
    verify(mock, times(2)).findById(1);  // Called exactly twice
    verify(mock, atLeast(1)).findById(1);
    verify(mock, atMost(3)).findById(1);
    verify(mock, never()).findById(999);

    // Verify in order
    InOrder inOrder = inOrder(mock);
    inOrder.verify(mock).findById(1);
    inOrder.verify(mock).delete(5);
}
```

### Argument Matchers

```java
@Test
void testArgumentMatchers() {
    UserRepository mock = mock(UserRepository.class);

    // Any integer
    when(mock.findById(anyInt())).thenReturn(new User());

    // Specific value or matcher
    when(mock.findByName(eq("Alice"))).thenReturn(new User());
    when(mock.findByName(startsWith("A"))).thenReturn(new User());

    // Custom matcher
    when(mock.findByAge(intThat(age -> age >= 18))).thenReturn(new User());

    // Argument captor
    ArgumentCaptor<Integer> captor = ArgumentCaptor.forClass(Integer.class);
    mock.findById(42);
    verify(mock).findById(captor.capture());
    assertEquals(42, captor.getValue());
}
```

## Code Coverage

Measure what percentage of code is tested:

### JaCoCo Setup

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.8</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Generate report:
```bash
mvn clean test jacoco:report
```

View report: `target/site/jacoco/index.html`

**Coverage metrics**:
- **Line coverage**: % of lines executed
- **Branch coverage**: % of if/else branches taken
- **Method coverage**: % of methods called

**Target**: Aim for 70-80% coverage. 100% is often impractical and can lead to meaningless tests.

## Best Practices

### Good Test Characteristics (F.I.R.S.T.)

- **Fast**: Tests should run quickly
- **Independent**: Tests shouldn't depend on each other
- **Repeatable**: Same result every time
- **Self-validating**: Pass or fail, no manual checking
- **Timely**: Write tests as you write code (or before!)

### Test Naming

```java
// Good: Describes what's being tested
@Test
void withdrawFromAccount_WithSufficientFunds_ReducesBalance() {}

@Test
void withdrawFromAccount_WithInsufficientFunds_ThrowsException() {}

// Bad: Vague names
@Test
void test1() {}

@Test
void testWithdraw() {}
```

### AAA Pattern

Arrange-Act-Assert:

```java
@Test
void testTransfer() {
    // Arrange
    BankAccount from = new BankAccount(100);
    BankAccount to = new BankAccount(50);

    // Act
    from.transferTo(to, 30);

    // Assert
    assertEquals(70, from.getBalance());
    assertEquals(80, to.getBalance());
}
```

### One Assertion Per Test?

**No!** Test one *concept* per test:

```java
// Good: Tests one concept (person creation)
@Test
void testPersonCreation() {
    Person person = new Person("Alice", 30);

    assertAll(
        () -> assertEquals("Alice", person.getName()),
        () -> assertEquals(30, person.getAge()),
        () -> assertNotNull(person.getId())
    );
}

// Bad: Multiple concepts
@Test
void testEverything() {
    testPersonCreation();
    testPersonUpdate();
    testPersonDeletion();
}
```

### Test Data Builders

```java
class PersonBuilder {
    private String name = "Default Name";
    private int age = 25;
    private String email = "default@example.com";

    public PersonBuilder withName(String name) {
        this.name = name;
        return this;
    }

    public PersonBuilder withAge(int age) {
        this.age = age;
        return this;
    }

    public PersonBuilder withEmail(String email) {
        this.email = email;
        return this;
    }

    public Person build() {
        return new Person(name, age, email);
    }
}

// Usage in tests
@Test
void testMinor() {
    Person minor = new PersonBuilder()
        .withAge(15)
        .build();

    assertFalse(minor.isAdult());
}
```

## 🎯 Mini-Project: Library System Tests

Write comprehensive tests for the library system from Chapter 18:

```java
import org.junit.jupiter.api.*;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LibraryServiceTest {
    private LibraryService library;

    @BeforeEach
    void setup() {
        library = new LibraryServiceImpl();
    }

    @Nested
    @DisplayName("Adding Books")
    class AddingBooks {
        @Test
        @DisplayName("Should add book successfully")
        void testAddBook() {
            Book book = new Book("978-1234567890", "Test Book", "Test Author");
            library.addBook(book);

            assertTrue(library.findByIsbn("978-1234567890").isPresent());
        }

        @Test
        @DisplayName("Should handle duplicate ISBN")
        void testDuplicateIsbn() {
            Book book1 = new Book("978-1234567890", "Book 1", "Author 1");
            Book book2 = new Book("978-1234567890", "Book 2", "Author 2");

            library.addBook(book1);
            library.addBook(book2);

            // Second book should replace first
            Optional<Book> found = library.findByIsbn("978-1234567890");
            assertTrue(found.isPresent());
            assertEquals("Book 2", found.get().getTitle());
        }
    }

    @Nested
    @DisplayName("Finding Books")
    class FindingBooks {
        @BeforeEach
        void addTestBooks() {
            library.addBook(new Book("978-1111111111", "Java Basics", "Alice"));
            library.addBook(new Book("978-2222222222", "Advanced Java", "Alice"));
            library.addBook(new Book("978-3333333333", "Python Intro", "Bob"));
        }

        @Test
        @DisplayName("Should find book by ISBN")
        void testFindByIsbn() {
            Optional<Book> book = library.findByIsbn("978-1111111111");
            assertTrue(book.isPresent());
            assertEquals("Java Basics", book.get().getTitle());
        }

        @Test
        @DisplayName("Should return empty for non-existent ISBN")
        void testFindNonExistent() {
            Optional<Book> book = library.findByIsbn("978-9999999999");
            assertFalse(book.isPresent());
        }

        @ParameterizedTest
        @CsvSource({
            "Alice, 2",
            "Bob, 1",
            "Charlie, 0"
        })
        @DisplayName("Should find books by author")
        void testFindByAuthor(String author, int expectedCount) {
            List<Book> books = library.findByAuthor(author);
            assertEquals(expectedCount, books.size());
        }
    }

    @Test
    @DisplayName("Should get all books")
    void testGetAllBooks() {
        library.addBook(new Book("1", "Book 1", "Author 1"));
        library.addBook(new Book("2", "Book 2", "Author 2"));
        library.addBook(new Book("3", "Book 3", "Author 3"));

        List<Book> all = library.getAllBooks();
        assertEquals(3, all.size());
    }
}
```

## Common Pitfalls

### Pitfall #1: Testing Implementation, Not Behavior

```java
// Bad: Tests internal implementation
@Test
void testSort() {
    List<Integer> list = sorter.sort(Arrays.asList(3, 1, 2));
    // Checking internal sorting algorithm used
    verify(sorter).useQuickSort();
}

// Good: Tests behavior
@Test
void testSort() {
    List<Integer> list = sorter.sort(Arrays.asList(3, 1, 2));
    assertEquals(Arrays.asList(1, 2, 3), list);
}
```

### Pitfall #2: Interdependent Tests

```java
// Bad: Tests depend on execution order
static List<String> data = new ArrayList<>();

@Test
void test1() {
    data.add("item");
}

@Test
void test2() {
    assertEquals(1, data.size());  // Fails if test1 hasn't run!
}

// Good: Independent tests
@BeforeEach
void setup() {
    data = new ArrayList<>();
}
```

### Pitfall #3: Over-Mocking

```java
// Bad: Everything is mocked
@Test
void testCalculation() {
    Calculator calc = mock(Calculator.class);
    when(calc.add(2, 3)).thenReturn(5);

    assertEquals(5, calc.add(2, 3));  // We're testing the mock!
}

// Good: Test real code
@Test
void testCalculation() {
    Calculator calc = new Calculator();
    assertEquals(5, calc.add(2, 3));  // Testing real implementation
}
```

## What We Learned

In this chapter, we:

- ✅ Wrote unit tests with JUnit 5
- ✅ Used assertions to verify behavior
- ✅ Organized tests with lifecycle methods and nesting
- ✅ Created parameterized tests
- ✅ Mocked dependencies with Mockito
- ✅ Measured code coverage
- ✅ Learned testing best practices
- ✅ Applied TDD principles

## Up Next

In **Chapter 20: Maven and Dependency Management**, we'll master building Java projects, managing dependencies, and creating multi-module applications!

## 💡 Pro Tips

1. **Write tests first**: TDD leads to better design
2. **Test behavior, not implementation**: Tests should survive refactoring
3. **Keep tests fast**: Slow tests don't get run
4. **Use descriptive names**: Tests are documentation
5. **Mock external dependencies**: Database, network, filesystem

## 📚 Further Reading

- **JUnit 5 User Guide**: https://junit.org/junit5/docs/current/user-guide/
- **Mockito Documentation**: https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html
- **Test-Driven Development**: Kent Beck's "Test Driven Development: By Example"

---

**Next Chapter**: [Chapter 20: Maven and Dependency Management (build automation the Apache way) →](chapter-20-maven-dependency-management.md)

**Previous Chapter**: [← Chapter 18: Modules](chapter-18-modules.md)

**Back to**: [Part I Overview](../part1-java-fundamentals/) | [Table of Contents](../../README.md)
