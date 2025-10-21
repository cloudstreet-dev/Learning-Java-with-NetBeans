# Chapter 27: Lookup and Services - The Glue That Holds Everything Together

> "Lookup is the mechanism that allows you to find objects without knowing where they are or who created them. It's like dependency injection, but more flexible." - Tim Boudreau, NetBeans Platform Architect

Welcome to Chapter 27, where we'll explore one of the most important concepts in the NetBeans Platform: **Lookup**. If modules are the building blocks, Lookup is the glue that holds them together.

Lookup is the platform's answer to:
- How do modules communicate without tight coupling?
- How do I find services without hardcoding dependencies?
- How do I make my application extensible?
- How do I implement dependency injection?

In this chapter, we'll explore:
- What Lookup is and why it exists
- The Lookup API in depth
- Service providers and consumers
- Different types of Lookups
- Lookup listeners and dynamic discovery
- Practical patterns and use cases
- Building extensible applications with Lookup

## 27.1 What Is Lookup?

**Lookup** is a generic registry where you can:
- **Store** objects (providers register objects)
- **Find** objects (consumers look up objects)
- **Listen** for changes (get notified when objects appear/disappear)

Think of Lookup as:
- **Dictionary/Map**: Key → Value, but the key is a Class
- **Service Registry**: Like OSGi services or Spring's ApplicationContext
- **Dependency Injection**: But more dynamic and flexible

### The Problem Lookup Solves

Without Lookup:

```java
// Module A provides a service
public class UserServiceImpl implements UserService { }

// Module B wants to use it - but how?
UserService service = ???  // Where do I get it from?
                          // new UserServiceImpl()? That's tight coupling!
```

With Lookup:

```java
// Module A registers the service
@ServiceProvider(service = UserService.class)
public class UserServiceImpl implements UserService { }

// Module B finds the service
UserService service = Lookup.getDefault().lookup(UserService.class);
```

**No coupling!** Module B doesn't know about `UserServiceImpl` at all. It only knows the `UserService` interface.

## 27.2 The Lookup API

The Lookup API is simple but powerful.

### Core Concepts

```java
// Lookup interface (simplified)
public abstract class Lookup {
    // Look up a single object of the given type
    public abstract <T> T lookup(Class<T> clazz);

    // Look up all objects of the given type
    public abstract <T> Result<T> lookupAll(Class<T> clazz);

    // Look up using a template (more advanced)
    public abstract <T> Result<T> lookup(Template<T> template);

    // Get the default global Lookup
    public static Lookup getDefault() { ... }
}
```

### Basic Usage

```java
import org.openide.util.Lookup;

// Look up a single object
UserService service = Lookup.getDefault().lookup(UserService.class);

if (service != null) {
    service.doSomething();
}

// Look up all objects of a type
Collection<UserService> allServices = Lookup.getDefault().lookupAll(UserService.class);

for (UserService s : allServices) {
    s.doSomething();
}
```

### The Global Lookup

`Lookup.getDefault()` returns the **global Lookup**—a singleton that searches all modules for registered objects.

```java
Lookup globalLookup = Lookup.getDefault();

// This searches EVERY module for implementations of UserService
UserService service = globalLookup.lookup(UserService.class);
```

The global Lookup aggregates all `@ServiceProvider` registrations across all modules.

## 27.3 Service Providers

The easiest way to register services is via `@ServiceProvider`.

### Registering a Service

```java
package com.example.mymodule;

import com.example.api.UserService;
import org.openide.util.lookup.ServiceProvider;

@ServiceProvider(service = UserService.class)
public class UserServiceImpl implements UserService {

    @Override
    public User getUser(String id) {
        return new User(id, "John Doe");
    }

    @Override
    public List<User> getAllUsers() {
        return Arrays.asList(
            new User("1", "Alice"),
            new User("2", "Bob"),
            new User("3", "Charlie")
        );
    }
}
```

That's it! The `@ServiceProvider` annotation:
1. Generates a service registration file
2. Registers the service in the global Lookup
3. Handles instantiation automatically

### Multiple Implementations

You can have **multiple implementations** of the same interface:

```java
// Module A
@ServiceProvider(service = PaymentProcessor.class)
public class CreditCardProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing credit card: " + payment.getAmount());
    }
}

// Module B
@ServiceProvider(service = PaymentProcessor.class)
public class PayPalProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing PayPal: " + payment.getAmount());
    }
}

// Module C
@ServiceProvider(service = PaymentProcessor.class)
public class BitcoinProcessor implements PaymentProcessor {
    @Override
    public void process(Payment payment) {
        System.out.println("Processing Bitcoin: " + payment.getAmount());
    }
}
```

Consumer can find all of them:

```java
Collection<PaymentProcessor> processors =
    Lookup.getDefault().lookupAll(PaymentProcessor.class);

System.out.println("Found " + processors.size() + " payment processors");

for (PaymentProcessor processor : processors) {
    processor.process(new Payment(100.0));
}

// Output:
// Found 3 payment processors
// Processing credit card: 100.0
// Processing PayPal: 100.0
// Processing Bitcoin: 100.0
```

This is the **plugin pattern** in action!

### Service Positioning

When you have multiple implementations, you can control their order:

```java
@ServiceProvider(service = PaymentProcessor.class, position = 100)
public class CreditCardProcessor implements PaymentProcessor { }

@ServiceProvider(service = PaymentProcessor.class, position = 200)
public class PayPalProcessor implements PaymentProcessor { }

@ServiceProvider(service = PaymentProcessor.class, position = 300)
public class BitcoinProcessor implements PaymentProcessor { }
```

Lower position = higher priority. They'll be returned in order:
1. CreditCardProcessor (100)
2. PayPalProcessor (200)
3. BitcoinProcessor (300)

### Superseding Implementations

You can replace another module's implementation:

```java
// Module A provides default implementation
@ServiceProvider(service = Logger.class)
public class DefaultLogger implements Logger {
    public void log(String msg) {
        System.out.println(msg);
    }
}

// Module B supersedes it with a better implementation
@ServiceProvider(service = Logger.class, supersedes = "com.example.DefaultLogger")
public class AdvancedLogger implements Logger {
    public void log(String msg) {
        // Better logging with timestamps, levels, etc.
        System.out.printf("[%tF %<tT] %s%n", new Date(), msg);
    }
}
```

When both modules are present, only `AdvancedLogger` is used.

## 27.4 Service Consumers

Now let's look at how to **consume** services from Lookup.

### Basic Lookup

```java
// Look up single service
UserService service = Lookup.getDefault().lookup(UserService.class);

if (service != null) {
    User user = service.getUser("123");
}
```

**Important**: `lookup()` returns `null` if no service is found! Always check.

### Lookup All Implementations

```java
// Look up all services
Collection<UserService> services = Lookup.getDefault().lookupAll(UserService.class);

if (services.isEmpty()) {
    System.out.println("No UserService implementations found");
} else {
    System.out.println("Found " + services.size() + " implementations");
    services.forEach(s -> s.doSomething());
}
```

### Using Lookup Result

For more control, use `Lookup.Result`:

```java
Lookup.Result<UserService> result =
    Lookup.getDefault().lookupResult(UserService.class);

// Get all instances
Collection<? extends UserService> services = result.allInstances();

// Get all classes
Collection<? extends Class<? extends UserService>> classes = result.allClasses();

// Get all items (class + instance)
Collection<? extends Lookup.Item<UserService>> items = result.allItems();

for (Lookup.Item<UserService> item : items) {
    System.out.println("Found: " + item.getDisplayName());
    UserService service = item.getInstance();
}
```

## 27.5 Listening for Changes

One of Lookup's most powerful features is **dynamic discovery**: you can listen for services appearing and disappearing at runtime.

### Adding a Listener

```java
import org.openide.util.LookupEvent;
import org.openide.util.LookupListener;

Lookup.Result<PaymentProcessor> result =
    Lookup.getDefault().lookupResult(PaymentProcessor.class);

result.addLookupListener(new LookupListener() {
    @Override
    public void resultChanged(LookupEvent ev) {
        Collection<? extends PaymentProcessor> processors = result.allInstances();

        // For logging/console output, no EDT required
        System.out.println("Payment processors changed! Now have: " + processors.size());

        // IMPORTANT: If updating UI, use SwingUtilities.invokeLater()
        // Lookup listeners can fire on any thread!
        SwingUtilities.invokeLater(() -> {
            // Safe to update UI components here
            for (PaymentProcessor processor : processors) {
                System.out.println("  - " + processor.getClass().getSimpleName());
                // If you had a JList, JTable, or other Swing component:
                // processorListModel.addElement(processor);
            }
        });
    }
});

// Initial population
Collection<? extends PaymentProcessor> processors = result.allInstances();
System.out.println("Initially found: " + processors.size());
```

Now:
- When a module providing `PaymentProcessor` is **enabled**, the listener fires
- When a module is **disabled**, the listener fires
- Your code adapts to available services dynamically!

### Practical Example: Dynamic Menu

Let's build a menu that dynamically populates based on available actions:

```java
public class DynamicActionMenu extends JMenu {

    private final Lookup.Result<MyAction> result;

    public DynamicActionMenu() {
        super("Actions");

        // Look up all actions
        result = Lookup.getDefault().lookupResult(MyAction.class);

        // Listen for changes
        result.addLookupListener(e -> updateMenu());

        // Initial population
        updateMenu();
    }

    private void updateMenu() {
        // Clear existing items
        removeAll();

        // Add items for each action
        Collection<? extends MyAction> actions = result.allInstances();

        if (actions.isEmpty()) {
            JMenuItem noActions = new JMenuItem("No actions available");
            noActions.setEnabled(false);
            add(noActions);
        } else {
            for (MyAction action : actions) {
                JMenuItem item = new JMenuItem(action.getName());
                item.addActionListener(e -> action.execute());
                add(item);
            }
        }
    }
}

// Actions can be provided by any module
@ServiceProvider(service = MyAction.class)
public class SaveAction implements MyAction {
    @Override
    public String getName() {
        return "Save";
    }

    @Override
    public void execute() {
        System.out.println("Saving...");
    }
}

@ServiceProvider(service = MyAction.class)
public class LoadAction implements MyAction {
    @Override
    public String getName() {
        return "Load";
    }

    @Override
    public void execute() {
        System.out.println("Loading...");
    }
}
```

The menu automatically updates when modules are enabled/disabled!

## 27.6 Different Types of Lookup

So far we've used the **global Lookup**. But there are many other types.

### 1. Global Lookup

The default, singleton Lookup that searches all modules:

```java
Lookup.getDefault()
```

### 2. Instance Content (Node Lookup)

TopComponents, Nodes, and other objects can have their own Lookup:

```java
public class MyTopComponent extends TopComponent {

    public MyTopComponent() {
        // Create instance content
        InstanceContent content = new InstanceContent();

        // Associate it with this component's Lookup
        associateLookup(new AbstractLookup(content));

        // Add objects to the Lookup
        content.add(new User("Alice"));
        content.add(new Order("ORD-123"));
    }
}

// Later, other code can query this component's Lookup:
MyTopComponent tc = ...; // Get reference to component
User user = tc.getLookup().lookup(User.class);
Order order = tc.getLookup().lookup(Order.class);
```

This is how the platform implements **context sensitivity**: actions can check the active window's Lookup to see what objects are available.

### 3. Proxy Lookup

Combine multiple Lookups into one:

```java
Lookup lookup1 = Lookups.singleton(new User("Alice"));
Lookup lookup2 = Lookups.singleton(new Order("ORD-123"));

// Proxy lookup searches both
Lookup combined = new ProxyLookup(lookup1, lookup2);

User user = combined.lookup(User.class);    // Found in lookup1
Order order = combined.lookup(Order.class);  // Found in lookup2
```

### 4. Fixed Lookup

A simple Lookup with fixed contents:

```java
// Singleton lookup (one object)
Lookup lookup = Lookups.singleton(new User("Alice"));

// Fixed lookup (multiple objects)
Lookup lookup = Lookups.fixed(
    new User("Alice"),
    new Order("ORD-123"),
    new Product("PROD-456")
);
```

### 5. Path Lookup

Search for services registered in a specific folder:

```java
// Look for objects registered in Services/MyService/
Lookup lookup = Lookups.forPath("Services/MyService");

MyService service = lookup.lookup(MyService.class);
```

This is useful for organizing services hierarchically.

## 27.7 Context-Sensitive Actions

One of the most powerful patterns in the NetBeans Platform is **context-sensitive actions** that operate on objects in the active window's Lookup.

### The Pattern

1. Window provides objects via its Lookup
2. Action listens to the active window's Lookup
3. Action enables/disables based on whether objects are available
4. When triggered, action operates on the objects

### Example: Context-Sensitive Delete Action

```java
package com.example.actions;

import com.example.api.User;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

@ActionID(
    category = "Edit",
    id = "com.example.actions.DeleteUserAction"
)
@ActionRegistration(
    displayName = "#CTL_DeleteUserAction"
)
@ActionReference(path = "Menu/Edit", position = 200)
@Messages("CTL_DeleteUserAction=Delete User")
public final class DeleteUserAction implements ActionListener {

    private final User user;

    // Constructor receives the User from context
    public DeleteUserAction(User user) {
        this.user = user;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Deleting user: " + user.getName());
        // Actually delete the user...
    }
}
```

**How it works:**

1. The action has a constructor that takes `User`
2. The platform automatically:
   - Looks for `User` in the active window's Lookup
   - If found, creates the action (enabled)
   - If not found, doesn't create the action (disabled)
3. When the user clicks the menu item, `actionPerformed` is called with the `User` from context

### Providing Context

The window provides the `User`:

```java
public class UserDetailsTopComponent extends TopComponent {

    private final InstanceContent content = new InstanceContent();
    private User currentUser;

    public UserDetailsTopComponent() {
        associateLookup(new AbstractLookup(content));
    }

    public void setUser(User user) {
        // Remove old user from Lookup
        if (currentUser != null) {
            content.remove(currentUser);
        }

        // Add new user to Lookup
        this.currentUser = user;
        if (user != null) {
            content.add(user);
        }

        // Update UI
        updateUI(user);
    }

    private void updateUI(User user) {
        // Display user details...
    }
}
```

Now:
- When this window is active and has a User, "Delete User" is enabled
- When this window is active but no User, "Delete User" is disabled
- When another window is active, "Delete User" is disabled

**Magic!** No manual enable/disable code needed.

## 27.8 Lookup Templates

For advanced use cases, use `Lookup.Template` to filter results:

```java
// Look up with ID filtering
Lookup.Template<UserService> template = new Lookup.Template<>(
    UserService.class,
    "Services/UserService",  // Path
    "premium"                 // ID
);

Lookup.Result<UserService> result = Lookup.getDefault().lookup(template);
```

This is rarely needed, but powerful when you need it.

## 27.9 Practical Patterns

### Pattern 1: Plugin Architecture

```java
// Define plugin interface
public interface Plugin {
    String getName();
    void execute();
}

// Modules provide plugins
@ServiceProvider(service = Plugin.class)
public class MyPlugin implements Plugin {
    @Override
    public String getName() {
        return "My Plugin";
    }

    @Override
    public void execute() {
        System.out.println("Executing My Plugin");
    }
}

// Application discovers plugins
public class PluginManager {
    public void loadPlugins() {
        Collection<? extends Plugin> plugins =
            Lookup.getDefault().lookupAll(Plugin.class);

        System.out.println("Found " + plugins.size() + " plugins:");
        for (Plugin plugin : plugins) {
            System.out.println("  - " + plugin.getName());
        }
    }

    public void executeAll() {
        Collection<? extends Plugin> plugins =
            Lookup.getDefault().lookupAll(Plugin.class);

        for (Plugin plugin : plugins) {
            plugin.execute();
        }
    }
}
```

### Pattern 2: Strategy Pattern

```java
// Strategy interface
public interface ExportStrategy {
    String getFormat();
    void export(Data data, File file);
}

// Implementations
@ServiceProvider(service = ExportStrategy.class)
public class CsvExportStrategy implements ExportStrategy {
    @Override
    public String getFormat() { return "CSV"; }

    @Override
    public void export(Data data, File file) {
        // Export to CSV
    }
}

@ServiceProvider(service = ExportStrategy.class)
public class JsonExportStrategy implements ExportStrategy {
    @Override
    public String getFormat() { return "JSON"; }

    @Override
    public void export(Data data, File file) {
        // Export to JSON
    }
}

// Client code
public class Exporter {
    public void export(Data data, File file, String format) {
        Collection<? extends ExportStrategy> strategies =
            Lookup.getDefault().lookupAll(ExportStrategy.class);

        ExportStrategy strategy = strategies.stream()
            .filter(s -> s.getFormat().equals(format))
            .findFirst()
            .orElseThrow(() -> new IllegalArgumentException("Unknown format: " + format));

        strategy.export(data, file);
    }
}
```

### Pattern 3: Observer/Listener Registry

```java
// Event interface
public interface DataChangeListener {
    void dataChanged(DataChangeEvent event);
}

// Event source
public class DataModel {
    private final InstanceContent content = new InstanceContent();
    private final Lookup lookup = new AbstractLookup(content);

    public void fireDataChanged() {
        DataChangeEvent event = new DataChangeEvent(this);

        Collection<? extends DataChangeListener> listeners =
            lookup.lookupAll(DataChangeListener.class);

        for (DataChangeListener listener : listeners) {
            listener.dataChanged(event);
        }
    }

    public void addListener(DataChangeListener listener) {
        content.add(listener);
    }

    public void removeListener(DataChangeListener listener) {
        content.remove(listener);
    }
}
```

### Pattern 4: Capability Query

```java
// Capability interface
public interface Printable {
    void print();
}

// Objects can optionally support capabilities
public class Document {
    private final InstanceContent content = new InstanceContent();
    private final Lookup lookup = new AbstractLookup(content);

    public Document() {
        // This document is printable
        content.add(new Printable() {
            @Override
            public void print() {
                System.out.println("Printing document...");
            }
        });
    }

    public Lookup getLookup() {
        return lookup;
    }
}

// Client code checks capabilities
public void printIfPossible(Object obj) {
    if (obj instanceof Lookup.Provider) {
        Lookup lookup = ((Lookup.Provider) obj).getLookup();
        Printable printable = lookup.lookup(Printable.class);

        if (printable != null) {
            printable.print();
        } else {
            System.out.println("Object is not printable");
        }
    }
}
```

## 27.10 Mini-Project: Plugin-Based Calculator

Let's build a calculator where operations are plugins!

### Step 1: Define the API

```java
// com/example/calc/api/Operation.java
package com.example.calc.api;

public interface Operation {
    String getSymbol();
    String getDescription();
    double calculate(double a, double b);
}
```

### Step 2: Implement Operations as Plugins

```java
// com/example/calc/plugins/AddOperation.java
package com.example.calc.plugins;

import com.example.calc.api.Operation;
import org.openide.util.lookup.ServiceProvider;

@ServiceProvider(service = Operation.class, position = 100)
public class AddOperation implements Operation {
    @Override
    public String getSymbol() { return "+"; }

    @Override
    public String getDescription() { return "Addition"; }

    @Override
    public double calculate(double a, double b) {
        return a + b;
    }
}

// com/example/calc/plugins/SubtractOperation.java
@ServiceProvider(service = Operation.class, position = 200)
public class SubtractOperation implements Operation {
    @Override
    public String getSymbol() { return "-"; }

    @Override
    public String getDescription() { return "Subtraction"; }

    @Override
    public double calculate(double a, double b) {
        return a - b;
    }
}

// com/example/calc/plugins/MultiplyOperation.java
@ServiceProvider(service = Operation.class, position = 300)
public class MultiplyOperation implements Operation {
    @Override
    public String getSymbol() { return "*"; }

    @Override
    public String getDescription() { return "Multiplication"; }

    @Override
    public double calculate(double a, double b) {
        return a * b;
    }
}

// com/example/calc/plugins/DivideOperation.java
@ServiceProvider(service = Operation.class, position = 400)
public class DivideOperation implements Operation {
    @Override
    public String getSymbol() { return "/"; }

    @Override
    public String getDescription() { return "Division"; }

    @Override
    public double calculate(double a, double b) {
        if (b == 0) {
            throw new ArithmeticException("Division by zero");
        }
        return a / b;
    }
}
```

### Step 3: Build the Calculator UI

```java
// com/example/calc/ui/CalculatorTopComponent.java
package com.example.calc.ui;

import com.example.calc.api.Operation;
import org.openide.util.Lookup;
import org.openide.util.LookupEvent;
import org.openide.util.LookupListener;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;
import java.util.Collection;

@TopComponent.Description(
    preferredID = "CalculatorTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "editor", openAtStartup = true)
public class CalculatorTopComponent extends TopComponent {

    private JTextField operand1Field;
    private JTextField operand2Field;
    private JLabel resultLabel;
    private JPanel operationsPanel;

    private final Lookup.Result<Operation> operationResult;

    public CalculatorTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Calculator");

        // Listen for operation changes
        operationResult = Lookup.getDefault().lookupResult(Operation.class);
        operationResult.addLookupListener(new LookupListener() {
            @Override
            public void resultChanged(LookupEvent ev) {
                updateOperations();
            }
        });

        initUI();
        updateOperations();
    }

    private void initUI() {
        JPanel inputPanel = new JPanel(new GridLayout(2, 2, 5, 5));
        inputPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        inputPanel.add(new JLabel("Operand 1:"));
        operand1Field = new JTextField("10");
        inputPanel.add(operand1Field);

        inputPanel.add(new JLabel("Operand 2:"));
        operand2Field = new JTextField("5");
        inputPanel.add(operand2Field);

        add(inputPanel, BorderLayout.NORTH);

        operationsPanel = new JPanel();
        operationsPanel.setLayout(new BoxLayout(operationsPanel, BoxLayout.Y_AXIS));
        operationsPanel.setBorder(BorderFactory.createTitledBorder("Operations"));

        JScrollPane scrollPane = new JScrollPane(operationsPanel);
        add(scrollPane, BorderLayout.CENTER);

        resultLabel = new JLabel(" ", JLabel.CENTER);
        resultLabel.setFont(resultLabel.getFont().deriveFont(Font.BOLD, 16f));
        resultLabel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));
        add(resultLabel, BorderLayout.SOUTH);
    }

    private void updateOperations() {
        operationsPanel.removeAll();

        Collection<? extends Operation> operations = operationResult.allInstances();

        if (operations.isEmpty()) {
            operationsPanel.add(new JLabel("No operations available"));
        } else {
            for (Operation operation : operations) {
                JButton button = new JButton(
                    operation.getSymbol() + " (" + operation.getDescription() + ")"
                );

                button.addActionListener(e -> {
                    try {
                        double a = Double.parseDouble(operand1Field.getText());
                        double b = Double.parseDouble(operand2Field.getText());
                        double result = operation.calculate(a, b);

                        resultLabel.setText(String.format("%.2f %s %.2f = %.2f",
                            a, operation.getSymbol(), b, result));

                    } catch (NumberFormatException ex) {
                        resultLabel.setText("Error: Invalid input");
                    } catch (ArithmeticException ex) {
                        resultLabel.setText("Error: " + ex.getMessage());
                    }
                });

                button.setAlignmentX(Component.LEFT_ALIGNMENT);
                operationsPanel.add(button);
            }
        }

        operationsPanel.revalidate();
        operationsPanel.repaint();
    }
}
```

### Step 4: Add More Operations Later

Want to add more operations? Just create a new module:

```java
// Power operation (in a separate module)
@ServiceProvider(service = Operation.class, position = 500)
public class PowerOperation implements Operation {
    @Override
    public String getSymbol() { return "^"; }

    @Override
    public String getDescription() { return "Power"; }

    @Override
    public double calculate(double a, double b) {
        return Math.pow(a, b);
    }
}

// Modulo operation (in yet another module)
@ServiceProvider(service = Operation.class, position = 600)
public class ModuloOperation implements Operation {
    @Override
    public String getSymbol() { return "%"; }

    @Override
    public String getDescription() { return "Modulo"; }

    @Override
    public double calculate(double a, double b) {
        return a % b;
    }
}
```

When these modules are enabled, the calculator UI **automatically** updates with new buttons! This is the power of Lookup.

## Common Pitfalls

### 1. Forgetting to Check for Null

```java
// BAD: Assumes service exists
UserService service = Lookup.getDefault().lookup(UserService.class);
service.doSomething();  // NullPointerException if no service!

// GOOD: Always check
UserService service = Lookup.getDefault().lookup(UserService.class);
if (service != null) {
    service.doSomething();
} else {
    System.err.println("UserService not available");
}
```

### 2. Not Removing Lookup Listeners

```java
// BAD: Listener never removed (memory leak!)
Lookup.Result<Operation> result = Lookup.getDefault().lookupResult(Operation.class);
result.addLookupListener(e -> { /* ... */ });

// GOOD: Remove when no longer needed
LookupListener listener = e -> { /* ... */ };
result.addLookupListener(listener);

// Later...
result.removeLookupListener(listener);
```

### 3. Using new Instead of Lookup

```java
// BAD: Tight coupling
UserService service = new UserServiceImpl();

// GOOD: Loose coupling via Lookup
UserService service = Lookup.getDefault().lookup(UserService.class);
```

### 4. InstanceContent Thread Safety

```java
// GOOD: InstanceContent is thread-safe - can modify on any thread
content.add(object);
content.remove(object);

// The real concern is UI updates triggered by Lookup listeners
// Ensure listeners update UI on EDT:
result.addLookupListener(evt -> {
    SwingUtilities.invokeLater(() -> {
        // Update UI components here
        refreshUI();
    });
});

// If you're doing both - adding to Lookup AND updating UI:
SwingUtilities.invokeLater(() -> {
    content.add(newObject);  // Safe on EDT
    updateUIComponents();     // Also on EDT
});
```

## Pro Tips

### 1. Use Lookup.Provider Interface

Make your objects provide their own Lookup:

```java
public class MyObject implements Lookup.Provider {
    private final InstanceContent content = new InstanceContent();
    private final Lookup lookup = new AbstractLookup(content);

    @Override
    public Lookup getLookup() {
        return lookup;
    }

    public void addCapability(Object capability) {
        content.add(capability);
    }
}
```

### 2. Cache Lookup Results

```java
public class MyComponent extends TopComponent {
    // Cache the result
    private final Lookup.Result<MyService> result =
        Lookup.getDefault().lookupResult(MyService.class);

    public void doSomething() {
        // Reuse cached result (efficient!)
        Collection<? extends MyService> services = result.allInstances();
    }
}
```

### 3. Use Utilities.actionsGlobalContext()

For context-sensitive actions, use the utilities class:

```java
Lookup context = Utilities.actionsGlobalContext();
User user = context.lookup(User.class);
```

This gives you the Lookup of the active TopComponent.

### 4. Implement toString() in Service Providers

```java
@ServiceProvider(service = MyService.class)
public class MyServiceImpl implements MyService {
    @Override
    public String toString() {
        return "MyServiceImpl version 1.0";
    }
}
```

This helps with debugging Lookup contents.

## Further Reading

- **Lookup API Javadoc**: https://bits.netbeans.org/dev/javadoc/org-openide-util-lookup/org/openide/util/Lookup.html
  Complete API documentation

- **Lookup Tutorial**: https://netbeans.apache.org/tutorials/nbm-selection-1.html
  Official tutorial on selection management and Lookup

- **NetBeans Platform Cookbook**: https://leanpub.com/nbp-cookbook
  Practical Lookup recipes and patterns

## Summary

In this chapter, you learned:

- **What Lookup is**: A generic registry for finding objects without coupling
- **Service providers**: Using `@ServiceProvider` to register implementations
- **Service consumers**: Using `lookup()` and `lookupAll()` to find services
- **Listening for changes**: Dynamic discovery with `LookupListener`
- **Different Lookup types**: Global, instance content, proxy, fixed, path
- **Context-sensitive actions**: Actions that operate on objects in context
- **Practical patterns**: Plugins, strategies, listeners, capabilities
- **Mini-project**: Built a plugin-based calculator

Lookup is the foundation of loose coupling in the NetBeans Platform. It's what allows modules to communicate without knowing about each other. Master Lookup, and you've mastered the secret sauce that makes the platform extensible.

Think of Lookup as a universal phonebook: anyone can register their number (service), and anyone can look up numbers (find services), but nobody needs to know who else is in the phonebook!

## Up Next

In **Chapter 28: Window System**, we'll explore how to create and manage windows, docking, tabs, modes, and building professional multi-window UIs!

---

**Navigation:**
- [Previous: Chapter 26 - Module System Basics](chapter-26-module-system-basics.md)
- [Next: Chapter 28 - Window System](chapter-28-window-system.md)
- [Back to README](../../README.md)
