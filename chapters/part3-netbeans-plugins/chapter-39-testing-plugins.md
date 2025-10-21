# Chapter 39: Testing Plugins

> "Testing leads to failure, and failure leads to understanding." — Burt Rutan

Welcome to the chapter where we learn to make sure our plugins actually work! You've built amazing NetBeans plugins throughout this book—code generators, debugger extensions, VCS integrations—but how do you know they work correctly? More importantly, how do you make sure they *keep* working when you make changes?

That's where testing comes in. Testing NetBeans plugins is a bit different from testing regular Java applications because plugins interact with the NetBeans Platform, which is a complex beast. But don't worry—NetBeans provides excellent testing infrastructure to make this easier.

In this chapter, we'll explore:
- NetBeans plugin testing architecture
- Unit testing with NbJUnit
- Functional testing with NbTestCase
- Testing UI components
- Testing actions and services
- Mocking the NetBeans Platform
- Integration testing
- A comprehensive testing strategy for our TODO plugin

Let's make sure our code works!

## Understanding NetBeans Testing Architecture

NetBeans plugins run inside the NetBeans Platform, which means testing them requires more than just JUnit. NetBeans provides special testing infrastructure that lets you:

1. **Run tests in a minimal NetBeans environment**
2. **Access Platform APIs** during tests
3. **Mock file systems** and other Platform services
4. **Test UI components** without a full IDE

### The Testing Stack

```
┌─────────────────────────────────┐
│   Your Test Code                │  <- What you write
├─────────────────────────────────┤
│   NbJUnit / NbTestCase          │  <- NetBeans test base
├─────────────────────────────────┤
│   JUnit                         │  <- Standard testing framework
├─────────────────────────────────┤
│   NetBeans Platform (minimal)   │  <- Running during tests
└─────────────────────────────────┘
```

The key difference: your tests run *inside* a minimal NetBeans environment, so Platform APIs work just like in the real IDE!

## Setting Up Testing Dependencies

First, add testing dependencies to your `pom.xml`:

```xml
<dependencies>
    <!-- NetBeans Testing Framework -->
    <dependency>
        <groupId>org.netbeans.api</groupId>
        <artifactId>org-netbeans-modules-nbjunit</artifactId>
        <version>${netbeans.version}</version>
        <scope>test</scope>
    </dependency>

    <!-- JUnit -->
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>

    <!-- Hamcrest for better assertions -->
    <dependency>
        <groupId>org.hamcrest</groupId>
        <artifactId>hamcrest</artifactId>
        <version>2.2</version>
        <scope>test</scope>
    </dependency>

    <!-- Mockito for mocking -->
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.2.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

## Writing Your First Plugin Test

Let's start with a simple unit test using `NbTestCase`:

```java
package com.example.todo;

import org.netbeans.junit.NbTestCase;

public class TodoItemTest extends NbTestCase {

    public TodoItemTest(String name) {
        super(name);
    }

    @Override
    protected void setUp() throws Exception {
        super.setUp();
        // Setup code runs before each test
    }

    @Override
    protected void tearDown() throws Exception {
        super.tearDown();
        // Cleanup code runs after each test
    }

    public void testCreateTodoItem() {
        TodoItem item = new TodoItem("Test TODO");

        assertEquals("Test TODO", item.getTitle());
        assertEquals(Priority.MEDIUM, item.getPriority());
        assertFalse(item.isCompleted());
        assertNotNull(item.getCreatedAt());
    }

    public void testCompleteTodoItem() {
        TodoItem item = new TodoItem("Test TODO");
        assertFalse(item.isCompleted());

        item.setCompleted(true);
        assertTrue(item.isCompleted());
    }

    public void testTodoItemPriority() {
        TodoItem item = new TodoItem("Urgent task");
        item.setPriority(Priority.URGENT);

        assertEquals(Priority.URGENT, item.getPriority());
    }
}
```

Notice we extend `NbTestCase` instead of just using JUnit's `@Test`. This is the old-school JUnit 3 style, which NetBeans still uses for compatibility. You can also use JUnit 4/5 annotations with `NbModuleSuite`.

## Testing with Mock File Systems

One of the most powerful features is `FileUtil.createMemoryFileSystem()`, which creates an in-memory file system for testing:

```java
package com.example.todo;

import java.io.OutputStream;
import org.netbeans.junit.NbTestCase;
import org.openide.filesystems.*;

public class TodoFileManagerTest extends NbTestCase {

    private FileSystem memoryFS;
    private FileObject root;

    public TodoFileManagerTest(String name) {
        super(name);
    }

    @Override
    protected void setUp() throws Exception {
        super.setUp();

        // Create in-memory file system
        memoryFS = FileUtil.createMemoryFileSystem();
        root = memoryFS.getRoot();
    }

    @Override
    protected void tearDown() throws Exception {
        super.tearDown();

        // Clean up
        if (memoryFS != null) {
            memoryFS.getRoot().delete();
        }
    }

    public void testCreateTodoFile() throws Exception {
        // Create a TODO file
        FileObject todoFile = root.createData("todos.txt");

        // Write content
        try (OutputStream out = todoFile.getOutputStream()) {
            out.write("TODO: Test this feature\n".getBytes());
        }

        // Verify
        assertTrue(todoFile.isValid());
        assertEquals("todos.txt", todoFile.getNameExt());

        // Read content back
        String content = todoFile.asText();
        assertTrue(content.contains("TODO: Test this feature"));
    }

    public void testTodoFileParser() throws Exception {
        // Create test file with TODOs
        FileObject todoFile = root.createData("test.java");

        String javaCode = """
            public class Test {
                // TODO: Implement this method
                public void foo() {
                    // FIXME: This is broken
                }
            }
            """;

        try (OutputStream out = todoFile.getOutputStream()) {
            out.write(javaCode.getBytes());
        }

        // Parse TODOs
        TodoParser parser = new TodoParser();
        List<TodoItem> todos = parser.parse(todoFile);

        assertEquals(2, todos.size());
        assertEquals("Implement this method", todos.get(0).getTitle());
        assertEquals("This is broken", todos.get(1).getTitle());
    }

    public void testTodoFileListener() throws Exception {
        // Test that file changes trigger updates
        FileObject todoFile = root.createData("todos.txt");

        TodoFileListener listener = new TodoFileListener();
        todoFile.addFileChangeListener(listener);

        // Modify file
        try (OutputStream out = todoFile.getOutputStream()) {
            out.write("New content".getBytes());
        }

        // Verify listener was called
        assertTrue(listener.wasChanged());
    }
}
```

The memory file system is incredibly useful—it's fast, doesn't touch the actual disk, and gets cleaned up automatically.

## Testing Lookup and Services

Testing services registered in the Lookup requires special setup:

```java
package com.example.todo.services;

import org.netbeans.junit.NbTestCase;
import org.openide.util.Lookup;
import org.openide.util.lookup.*;

public class TodoServiceTest extends NbTestCase {

    public TodoServiceTest(String name) {
        super(name);
    }

    public void testServiceRegistration() {
        // Check service is registered
        TodoService service = Lookup.getDefault().lookup(TodoService.class);
        assertNotNull("TodoService should be registered", service);
    }

    public void testServiceFunctionality() {
        TodoService service = Lookup.getDefault().lookup(TodoService.class);

        // Add a TODO
        TodoItem item = new TodoItem("Test item");
        service.addTodo(item);

        // Verify it was added
        List<TodoItem> todos = service.getAllTodos();
        assertEquals(1, todos.size());
        assertEquals("Test item", todos.get(0).getTitle());
    }

    public void testServiceWithMockLookup() {
        // Create a custom Lookup for testing
        TodoService mockService = new MockTodoService();

        InstanceContent content = new InstanceContent();
        content.add(mockService);

        Lookup testLookup = new AbstractLookup(content);

        // Use the mock service
        TodoService service = testLookup.lookup(TodoService.class);
        assertNotNull(service);
        assertTrue(service instanceof MockTodoService);
    }

    private static class MockTodoService implements TodoService {
        private final List<TodoItem> todos = new ArrayList<>();

        @Override
        public void addTodo(TodoItem item) {
            todos.add(item);
        }

        @Override
        public List<TodoItem> getAllTodos() {
            return new ArrayList<>(todos);
        }

        @Override
        public void removeTodo(TodoItem item) {
            todos.remove(item);
        }
    }
}
```

## Testing Actions

Actions need special testing because they interact with the UI and Platform:

```java
package com.example.todo.actions;

import java.awt.event.ActionEvent;
import javax.swing.Action;
import org.netbeans.junit.NbTestCase;
import org.openide.cookies.EditorCookie;
import org.openide.filesystems.*;
import org.openide.loaders.DataObject;
import org.openide.util.Lookup;
import org.openide.util.lookup.Lookups;

public class AddTodoActionTest extends NbTestCase {

    private FileSystem memoryFS;
    private FileObject testFile;

    public AddTodoActionTest(String name) {
        super(name);
    }

    @Override
    protected void setUp() throws Exception {
        super.setUp();

        memoryFS = FileUtil.createMemoryFileSystem();
        testFile = memoryFS.getRoot().createData("Test.java");

        // Write test content
        FileLock lock = testFile.lock();
        try (OutputStream out = testFile.getOutputStream(lock)) {
            out.write("public class Test {}".getBytes());
        } finally {
            lock.releaseLock();
        }
    }

    public void testActionEnabled() throws Exception {
        DataObject dob = DataObject.find(testFile);

        // Create action with context
        Lookup context = Lookups.fixed(dob);
        AddTodoAction action = new AddTodoAction(context);

        // Action should be enabled for Java files
        assertTrue("Action should be enabled for Java files",
                   action.isEnabled());
    }

    public void testActionPerformed() throws Exception {
        DataObject dob = DataObject.find(testFile);

        Lookup context = Lookups.fixed(dob);
        AddTodoAction action = new AddTodoAction(context);

        // Perform action
        action.actionPerformed(new ActionEvent(this, 0, "test"));

        // Verify TODO was added
        String content = testFile.asText();
        assertTrue("File should contain TODO comment",
                   content.contains("// TODO:"));
    }

    public void testActionOnNonJavaFile() throws Exception {
        FileObject textFile = memoryFS.getRoot().createData("test.txt");
        DataObject dob = DataObject.find(textFile);

        Lookup context = Lookups.fixed(dob);
        AddTodoAction action = new AddTodoAction(context);

        // Action should be disabled for non-Java files
        assertFalse("Action should be disabled for text files",
                    action.isEnabled());
    }
}
```

## Testing UI Components (TopComponents)

Testing UI requires showing and closing components in the test environment:

```java
package com.example.todo.ui;

import javax.swing.JButton;
import org.netbeans.junit.NbTestCase;
import org.openide.windows.WindowManager;

public class TodoWindowTest extends NbTestCase {

    private TodoWindow window;

    public TodoWindowTest(String name) {
        super(name);
    }

    @Override
    protected void setUp() throws Exception {
        super.setUp();

        window = new TodoWindow();
    }

    @Override
    protected void tearDown() throws Exception {
        if (window != null && window.isOpened()) {
            window.close();
        }

        super.tearDown();
    }

    public void testWindowCreation() {
        assertNotNull("Window should be created", window);
        assertEquals("TODO Window", window.getName());
    }

    public void testWindowComponents() {
        // Verify window has expected components
        JButton addButton = findButton(window, "Add TODO");
        assertNotNull("Window should have Add button", addButton);

        JButton removeButton = findButton(window, "Remove");
        assertNotNull("Window should have Remove button", removeButton);
    }

    public void testAddTodo() {
        window.open();
        window.requestActive();

        // Simulate adding a TODO
        int initialCount = window.getTodoCount();

        TodoItem newItem = new TodoItem("Test TODO");
        window.addTodoItem(newItem);

        assertEquals("TODO count should increase",
                     initialCount + 1,
                     window.getTodoCount());
    }

    public void testRemoveTodo() {
        window.open();

        TodoItem item = new TodoItem("Test TODO");
        window.addTodoItem(item);

        int countBefore = window.getTodoCount();
        window.removeTodoItem(item);

        assertEquals("TODO count should decrease",
                     countBefore - 1,
                     window.getTodoCount());
    }

    private JButton findButton(java.awt.Container container, String text) {
        for (java.awt.Component comp : container.getComponents()) {
            if (comp instanceof JButton) {
                JButton button = (JButton) comp;
                if (text.equals(button.getText())) {
                    return button;
                }
            }
            if (comp instanceof java.awt.Container) {
                JButton found = findButton((java.awt.Container) comp, text);
                if (found != null) {
                    return found;
                }
            }
        }
        return null;
    }
}
```

## Integration Testing with NbModuleSuite

For full integration tests that load multiple modules:

```java
package com.example.todo;

import junit.framework.Test;
import org.netbeans.junit.NbModuleSuite;
import org.netbeans.junit.NbTestCase;

public class TodoIntegrationTest extends NbTestCase {

    public TodoIntegrationTest(String name) {
        super(name);
    }

    public static Test suite() {
        return NbModuleSuite.createConfiguration(TodoIntegrationTest.class)
            .addTest("testModuleLoads")
            .addTest("testServiceIntegration")
            .clusters("platform.*")
            .clusters("ide.*")
            .enableModules("com.example.todo.*")
            .gui(false)  // Run without GUI
            .suite();
    }

    public void testModuleLoads() {
        // Verify our module loads successfully
        assertTrue("Module should load", true);
    }

    public void testServiceIntegration() {
        // Test that services from different modules work together
        TodoService service = Lookup.getDefault().lookup(TodoService.class);
        assertNotNull("TodoService should be available", service);

        // Test integration with file system
        FileObject root = FileUtil.createMemoryFileSystem().getRoot();
        assertNotNull("File system should be available", root);
    }
}
```

`NbModuleSuite` is powerful—it actually loads your module and its dependencies, creating a mini NetBeans environment!

## Mocking with Mockito

Sometimes you need to mock complex Platform objects:

```java
package com.example.todo;

import org.junit.Test;
import org.junit.Before;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataObject;

import static org.junit.Assert.*;
import static org.mockito.Mockito.*;

public class TodoParserMockTest {

    @Mock
    private FileObject mockFile;

    @Mock
    private DataObject mockDataObject;

    private TodoParser parser;

    @Before
    public void setUp() {
        MockitoAnnotations.openMocks(this);
        parser = new TodoParser();
    }

    @Test
    public void testParseWithMockFile() throws Exception {
        // Setup mock behavior
        String testContent = """
            public class Test {
                // TODO: Implement this
                // FIXME: Fix this bug
            }
            """;

        when(mockFile.asText()).thenReturn(testContent);
        when(mockFile.getMIMEType()).thenReturn("text/x-java");
        when(mockFile.isValid()).thenReturn(true);

        // Parse
        List<TodoItem> todos = parser.parse(mockFile);

        // Verify
        assertEquals(2, todos.size());
        verify(mockFile, times(1)).asText();
        verify(mockFile, times(1)).getMIMEType();
    }

    @Test
    public void testParseInvalidFile() throws Exception {
        when(mockFile.isValid()).thenReturn(false);

        List<TodoItem> todos = parser.parse(mockFile);

        assertTrue("Should return empty list for invalid file",
                   todos.isEmpty());
        verify(mockFile, never()).asText();
    }

    @Test
    public void testParseNonJavaFile() throws Exception {
        when(mockFile.getMIMEType()).thenReturn("text/plain");
        when(mockFile.isValid()).thenReturn(true);

        List<TodoItem> todos = parser.parse(mockFile);

        assertTrue("Should skip non-Java files",
                   todos.isEmpty());
    }
}
```

## Testing Asynchronous Code

Many NetBeans operations are asynchronous. Test them with proper waiting:

```java
package com.example.todo;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import org.netbeans.junit.NbTestCase;
import org.openide.util.RequestProcessor;

public class AsyncTodoServiceTest extends NbTestCase {

    private static final RequestProcessor RP = new RequestProcessor("Test", 10);

    public AsyncTodoServiceTest(String name) {
        super(name);
    }

    public void testAsyncTodoLoad() throws Exception {
        TodoService service = new TodoService();

        CountDownLatch latch = new CountDownLatch(1);
        final List<TodoItem> result = new ArrayList<>();

        // Start async load
        RP.post(() -> {
            result.addAll(service.loadTodosAsync());
            latch.countDown();
        });

        // Wait for completion (with timeout)
        boolean completed = latch.await(5, TimeUnit.SECONDS);
        assertTrue("Async operation should complete", completed);

        // Verify results
        assertFalse("Should load some TODOs", result.isEmpty());
    }

    public void testAsyncTodoSave() throws Exception {
        TodoService service = new TodoService();
        TodoItem item = new TodoItem("Test");

        CountDownLatch latch = new CountDownLatch(1);
        final boolean[] success = { false };

        RP.post(() -> {
            success[0] = service.saveTodoAsync(item);
            latch.countDown();
        });

        assertTrue(latch.await(5, TimeUnit.SECONDS));
        assertTrue("Save should succeed", success[0]);
    }
}
```

## Performance Testing

Test that your plugin performs well:

```java
package com.example.todo;

import org.netbeans.junit.NbTestCase;

public class TodoPerformanceTest extends NbTestCase {

    public TodoPerformanceTest(String name) {
        super(name);
    }

    public void testLargeTodoList() {
        TodoService service = new TodoService();

        // Add 10,000 TODOs
        long startTime = System.currentTimeMillis();

        for (int i = 0; i < 10_000; i++) {
            TodoItem item = new TodoItem("TODO " + i);
            service.addTodo(item);
        }

        long elapsed = System.currentTimeMillis() - startTime;

        // Should complete in under 1 second
        assertTrue("Adding 10k TODOs should be fast (was " + elapsed + "ms)",
                   elapsed < 1000);
    }

    public void testSearchPerformance() {
        TodoService service = new TodoService();

        // Add 1,000 TODOs
        for (int i = 0; i < 1_000; i++) {
            service.addTodo(new TodoItem("TODO " + i));
        }

        // Search
        long startTime = System.currentTimeMillis();

        List<TodoItem> results = service.search("500");

        long elapsed = System.currentTimeMillis() - startTime;

        // Search should be instant
        assertTrue("Search should be fast (was " + elapsed + "ms)",
                   elapsed < 100);
        assertFalse("Should find results", results.isEmpty());
    }

    public void testMemoryUsage() {
        TodoService service = new TodoService();

        Runtime runtime = Runtime.getRuntime();
        runtime.gc();  // Force GC

        long memBefore = runtime.totalMemory() - runtime.freeMemory();

        // Add 10,000 TODOs
        for (int i = 0; i < 10_000; i++) {
            service.addTodo(new TodoItem("TODO " + i));
        }

        long memAfter = runtime.totalMemory() - runtime.freeMemory();
        long memUsed = memAfter - memBefore;

        // Should use less than 10MB for 10k items
        long maxMemory = 10 * 1024 * 1024;  // 10MB
        assertTrue("Memory usage should be reasonable (used " + (memUsed / 1024 / 1024) + "MB)",
                   memUsed < maxMemory);
    }
}
```

## Comprehensive Test Suite

Here's a complete test suite structure for a plugin:

```java
package com.example.todo;

import junit.framework.Test;
import junit.framework.TestSuite;
import org.netbeans.junit.NbTestSuite;

public class AllTests {

    public static Test suite() {
        TestSuite suite = new NbTestSuite("All TODO Plugin Tests");

        // Unit tests
        suite.addTestSuite(TodoItemTest.class);
        suite.addTestSuite(TodoParserTest.class);
        suite.addTestSuite(TodoServiceTest.class);

        // File system tests
        suite.addTestSuite(TodoFileManagerTest.class);
        suite.addTestSuite(TodoFileListenerTest.class);

        // Action tests
        suite.addTestSuite(AddTodoActionTest.class);
        suite.addTestSuite(RemoveTodoActionTest.class);

        // UI tests
        suite.addTestSuite(TodoWindowTest.class);
        suite.addTestSuite(TodoTableModelTest.class);

        // Performance tests
        suite.addTestSuite(TodoPerformanceTest.class);

        // Integration tests
        suite.addTest(TodoIntegrationTest.suite());

        return suite;
    }
}
```

## Test Data Management

Create reusable test data:

```java
package com.example.todo.testutil;

import java.util.*;
import org.openide.filesystems.*;

public class TodoTestData {

    public static TodoItem createSampleTodoItem() {
        TodoItem item = new TodoItem("Sample TODO");
        item.setPriority(Priority.MEDIUM);
        item.setDescription("This is a sample TODO for testing");
        return item;
    }

    public static List<TodoItem> createMultipleTodos(int count) {
        List<TodoItem> items = new ArrayList<>();
        for (int i = 0; i < count; i++) {
            TodoItem item = new TodoItem("TODO " + i);
            item.setPriority(getPriority(i));
            items.add(item);
        }
        return items;
    }

    public static FileObject createTestJavaFile(FileSystem fs, String name, String content)
            throws Exception {
        FileObject file = fs.getRoot().createData(name + ".java");

        FileLock lock = file.lock();
        try (OutputStream out = file.getOutputStream(lock)) {
            out.write(content.getBytes());
        } finally {
            lock.releaseLock();
        }

        return file;
    }

    public static FileObject createTodoFile(FileSystem fs) throws Exception {
        String content = """
            public class TodoTest {
                // TODO: Implement method one
                public void methodOne() {}

                // TODO: Implement method two
                // FIXME: This needs fixing
                public void methodTwo() {}
            }
            """;

        return createTestJavaFile(fs, "TodoTest", content);
    }

    private static Priority getPriority(int index) {
        Priority[] priorities = Priority.values();
        return priorities[index % priorities.length];
    }

    public static String createSampleJavaClass(String className, int todoCount) {
        StringBuilder sb = new StringBuilder();
        sb.append("public class ").append(className).append(" {\n\n");

        for (int i = 0; i < todoCount; i++) {
            sb.append("    // TODO: Implement feature ").append(i).append("\n");
            sb.append("    public void method").append(i).append("() {}\n\n");
        }

        sb.append("}\n");
        return sb.toString();
    }
}
```

## Common Pitfalls

### Pitfall 1: Not Cleaning Up Resources

**Problem**: Tests leave files, windows, or listeners active.

**Solution**: Always clean up in `tearDown()`:

```java
@Override
protected void tearDown() throws Exception {
    if (window != null && window.isOpened()) {
        window.close();
    }
    if (memoryFS != null) {
        memoryFS.getRoot().delete();
    }
    super.tearDown();
}
```

### Pitfall 2: Tests That Depend on Order

**Problem**: Test B only works if Test A runs first.

**Solution**: Make each test independent:

```java
// Bad
public void testA() {
    service.addTodo(item);  // Side effect!
}

public void testB() {
    assertEquals(1, service.getAllTodos().size());  // Assumes testA ran
}

// Good
public void testB() {
    service.addTodo(item);  // Set up own data
    assertEquals(1, service.getAllTodos().size());
}
```

### Pitfall 3: Ignoring Timing Issues

**Problem**: Tests fail randomly due to async operations.

**Solution**: Use proper waiting:

```java
// Bad
service.loadAsync();
assertEquals(10, service.size());  // Might not be loaded yet!

// Good
CountDownLatch latch = new CountDownLatch(1);
service.loadAsync(() -> latch.countDown());
latch.await(5, TimeUnit.SECONDS);
assertEquals(10, service.size());
```

### Pitfall 4: Testing Implementation Details

**Problem**: Tests break when refactoring internals.

**Solution**: Test behavior, not implementation:

```java
// Bad
public void testInternalDataStructure() {
    assertEquals(HashMap.class, service.getInternalMap().getClass());
}

// Good
public void testServiceStoresAndRetrievesData() {
    service.addTodo(item);
    assertTrue(service.getAllTodos().contains(item));
}
```

## Pro Tips

### Tip 1: Use Test Categories

Separate fast unit tests from slow integration tests:

```java
public interface FastTests {} // Marker interface
public interface SlowTests {}

@Category(FastTests.class)
public class TodoItemTest { /* ... */ }

@Category(SlowTests.class)
public class TodoIntegrationTest { /* ... */ }
```

### Tip 2: Test Edge Cases

Don't just test the happy path:

```java
public void testEmptyTodoTitle() {
    assertThrows(IllegalArgumentException.class, () -> {
        new TodoItem("");  // Empty title should fail
    });
}

public void testNullTodoTitle() {
    assertThrows(NullPointerException.class, () -> {
        new TodoItem(null);
    });
}

public void testVeryLongTodoTitle() {
    String longTitle = "x".repeat(10_000);
    TodoItem item = new TodoItem(longTitle);
    assertEquals(longTitle, item.getTitle());
}
```

### Tip 3: Use Parameterized Tests

Test multiple scenarios efficiently:

```java
@RunWith(Parameterized.class)
public class TodoPriorityTest {

    @Parameters
    public static Collection<Object[]> data() {
        return Arrays.asList(new Object[][] {
            { Priority.LOW, 1 },
            { Priority.MEDIUM, 2 },
            { Priority.HIGH, 3 },
            { Priority.URGENT, 4 }
        });
    }

    private Priority priority;
    private int expectedLevel;

    public TodoPriorityTest(Priority priority, int expectedLevel) {
        this.priority = priority;
        this.expectedLevel = expectedLevel;
    }

    @Test
    public void testPriorityLevel() {
        assertEquals(expectedLevel, priority.getLevel());
    }
}
```

### Tip 4: Golden File Testing

Compare output against known-good files:

```java
public void testCodeGeneration() throws Exception {
    String generated = codeGenerator.generate();

    File goldenFile = getGoldenFile();
    if (!goldenFile.exists()) {
        // Create golden file on first run
        Files.writeString(goldenFile.toPath(), generated);
    }

    String expected = Files.readString(goldenFile.toPath());
    assertEquals(expected, generated);
}
```

### Tip 5: Coverage-Driven Testing

Use JaCoCo to find untested code:

```xml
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
```

Run `mvn test` then check `target/site/jacoco/index.html` for coverage report.

## Further Reading

- **NbJUnit Documentation**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-nbjunit/overview-summary.html
- **NetBeans Testing Best Practices**: https://netbeans.apache.org/wiki/DevFaqTestUsingSystemFileSystem
- **JUnit Documentation**: https://junit.org/junit4/
- **Mockito Guide**: https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html

## What We've Learned

In this chapter, we've mastered plugin testing:

1. **Testing Architecture**: Understanding NbJUnit and NbTestCase
2. **File System Testing**: Using memory file systems
3. **Service Testing**: Testing Lookup and services
4. **Action Testing**: Testing user actions
5. **UI Testing**: Testing TopComponents
6. **Integration Testing**: Using NbModuleSuite
7. **Mocking**: Using Mockito for complex objects
8. **Async Testing**: Testing asynchronous operations
9. **Performance Testing**: Ensuring plugins are fast
10. **Best Practices**: Writing maintainable tests

Testing is your safety net. It lets you refactor fearlessly, catch bugs early, and document how your code should behave. Good tests are an investment that pays dividends every time you make a change.

Remember: Untested code is broken code waiting to be discovered. Write tests, run them often, and sleep better at night!

## Up Next

In **Chapter 40: Plugin Distribution and Updates**, we'll learn how to package our plugins, distribute them to users, and provide automatic updates!
