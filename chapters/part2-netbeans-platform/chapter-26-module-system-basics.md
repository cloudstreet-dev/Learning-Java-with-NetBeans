# Chapter 26: Module System Basics - Building Blocks of Modular Applications

> "Modularity is not just about organizing code; it's about managing dependencies, enforcing boundaries, and enabling evolution." - Mark Reinhold, Chief Architect, Java Platform Group

Welcome to Chapter 26, where we'll dive deep into the heart of the NetBeans Platform: **the module system**. If the NetBeans Platform is a Lego set, modules are the individual bricks. Understanding modules is crucial because they're the foundation of everything you'll build.

In this chapter, we'll explore:
- What modules are and why they matter
- Module structure and metadata
- Dependencies and versioning
- The module lifecycle
- Public APIs vs. private implementation
- Creating and managing modules
- Best practices for modular design
- Common module patterns

## 26.1 What Is a Module?

A **module** in the NetBeans Platform is a JAR file with extra metadata that makes it a first-class citizen in the platform's ecosystem.

### Module = JAR + Manifest + Metadata

```
mymodule.jar
├── com/example/mymodule/
│   ├── MyClass.java
│   └── MyService.java
├── META-INF/
│   ├── MANIFEST.MF          (Module identity and dependencies)
│   └── services/            (Service registrations)
└── org/netbeans/modules/
    └── mymodule/
        └── layer.xml        (Layer contributions)
```

Every module has:
1. **Unique identity**: A code name base (like `com.example.mymodule`)
2. **Version**: Semantic versioning (1.0.0, 1.2.3, etc.)
3. **Dependencies**: What other modules it needs
4. **Public API**: What it exports for other modules
5. **Private implementation**: What it keeps hidden

### Why Modules Matter

Modules provide:

1. **True encapsulation**: Only exported packages are visible to other modules
2. **Explicit dependencies**: You declare exactly what you need
3. **Lifecycle management**: Modules can be enabled/disabled at runtime
4. **Versioning**: Multiple versions can coexist
5. **Isolation**: Each module has its own classloader
6. **Reusability**: Modules can be shared across applications

Think of it like this:
- **Without modules**: Giant ball of mud where everything can access everything
- **With modules**: Clean architecture where boundaries are enforced

## 26.2 Module Structure

Let's look at a typical module structure in detail.

### Directory Layout

```
MyModule/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/mymodule/
│       │       ├── api/              (Public API - exported)
│       │       │   └── MyService.java
│       │       └── impl/             (Implementation - private)
│       │           └── MyServiceImpl.java
│       └── resources/
│           └── com/example/mymodule/
│               ├── Bundle.properties  (I18N strings)
│               └── layer.xml         (Layer registration)
├── pom.xml                           (Maven configuration)
└── nbproject/                        (NetBeans metadata)
    └── project.xml
```

### The Manifest File

The module's identity lives in `META-INF/MANIFEST.MF`:

```
Manifest-Version: 1.0
OpenIDE-Module: com.example.mymodule
OpenIDE-Module-Localizing-Bundle: com/example/mymodule/Bundle.properties
OpenIDE-Module-Specification-Version: 1.0.0
OpenIDE-Module-Requires: org.openide.modules.ModuleFormat1
OpenIDE-Module-Public-Packages: com.example.mymodule.api.*
```

Let's break this down:

- **OpenIDE-Module**: Unique module identifier (code name base)
- **OpenIDE-Module-Localizing-Bundle**: Where to find display name and description
- **OpenIDE-Module-Specification-Version**: Module version (semantic versioning)
- **OpenIDE-Module-Requires**: Platform capabilities required
- **OpenIDE-Module-Public-Packages**: Which packages are exported (public API)

### The Bundle Properties

`Bundle.properties` contains human-readable metadata:

```properties
OpenIDE-Module-Name=My Module
OpenIDE-Module-Display-Category=Tools
OpenIDE-Module-Short-Description=A module that does something useful
OpenIDE-Module-Long-Description=\
    A longer description that can span \
    multiple lines and explain what \
    this module does in detail.
```

### The Layer File

`layer.xml` registers contributions to the system filesystem:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE filesystem PUBLIC "-//NetBeans//DTD Filesystem 1.2//EN"
    "http://www.netbeans.org/dtds/filesystem-1_2.dtd">
<filesystem>
    <folder name="Actions">
        <folder name="Tools">
            <file name="com-example-mymodule-MyAction.instance">
                <attr name="delegate" newvalue="com.example.mymodule.MyAction"/>
                <attr name="displayName" bundlevalue="com.example.mymodule.Bundle#CTL_MyAction"/>
                <attr name="iconBase" stringvalue="com/example/mymodule/icon.png"/>
            </file>
        </folder>
    </folder>

    <folder name="Menu">
        <folder name="Tools">
            <file name="com-example-mymodule-MyAction.shadow">
                <attr name="originalFile" stringvalue="Actions/Tools/com-example-mymodule-MyAction.instance"/>
                <attr name="position" intvalue="100"/>
            </file>
        </folder>
    </folder>
</filesystem>
```

This registers an action in the Tools menu.

## 26.3 Module Dependencies

Modules rarely work in isolation. They depend on other modules.

### Types of Dependencies

1. **Module Dependency**: Depends on another module
2. **Token Dependency**: Depends on a capability (token) being provided
3. **Package Dependency**: Depends on a Java package being available
4. **Java Dependency**: Requires specific Java version

### Declaring Dependencies

In `project.xml`:

```xml
<module-dependencies>
    <!-- Depend on another module -->
    <dependency>
        <code-name-base>org.openide.windows</code-name-base>
        <build-prerequisite/>
        <compile-dependency/>
        <run-dependency>
            <specification-version>6.80</specification-version>
        </run-dependency>
    </dependency>

    <!-- Depend on a token -->
    <dependency>
        <code-name-base>org.netbeans.modules.editor</code-name-base>
        <run-dependency>
            <release-version>3</release-version>
            <specification-version>1.60</specification-version>
        </run-dependency>
    </dependency>
</module-dependencies>
```

### Dependency Versioning

**Specification Version** follows semantic versioning:

```
MAJOR.MINOR.PATCH

1.0.0 → 1.0.1  (patch: backward compatible bug fixes)
1.0.1 → 1.1.0  (minor: new features, backward compatible)
1.1.0 → 2.0.0  (major: breaking changes)
```

When you depend on version `1.5.0`, you get:
- Any version `≥ 1.5.0` and `< 2.0.0`
- So `1.5.1`, `1.6.0`, `1.9.9` work
- But `2.0.0` would be a breaking change

### Dependency Resolution

The module system resolves dependencies automatically:

```
Module A (requires B ≥ 1.5)
    ↓
Module B 1.8 (requires C ≥ 2.0)
    ↓
Module C 2.3

✅ All dependencies satisfied!
```

If a dependency can't be satisfied:

```
Module A (requires B ≥ 2.0)
    ↓
Module B 1.8 ← Too old!

❌ Module A won't load
```

## 26.4 Public API vs. Private Implementation

One of the most powerful features of the module system is **true encapsulation**.

### Why It Matters

Without encapsulation:
```java
// Anyone can use this, even if you didn't intend it!
public class InternalHelper {
    public static void doSomething() { }
}
```

With modules, you control visibility:
```java
// Only visible within your module (not exported)
public class InternalHelper {
    public static void doSomething() { }
}
```

Even though it's `public` in Java, it's **private to the module** if not exported!

### Package Organization

Best practice: organize by visibility:

```
com.example.mymodule/
├── api/                  (PUBLIC - exported)
│   ├── MyService.java
│   └── MyEvent.java
├── impl/                 (PRIVATE - not exported)
│   └── MyServiceImpl.java
└── util/                 (PRIVATE - not exported)
    └── InternalHelper.java
```

### Exporting Packages

In `MANIFEST.MF`:

```
OpenIDE-Module-Public-Packages:
    com.example.mymodule.api.*
```

This exports **only** `com.example.mymodule.api` and its subpackages.

Everything else is private:
- `com.example.mymodule.impl.*` → NOT visible to other modules
- `com.example.mymodule.util.*` → NOT visible to other modules

### Friend Modules

Sometimes you want to export a package, but only to specific modules (like testing):

```
OpenIDE-Module-Friends:
    com.example.mymodule.test
OpenIDE-Module-Public-Packages:
    com.example.mymodule.api.*,
    com.example.mymodule.impl.*
```

Now:
- `api.*` is public to everyone
- `impl.*` is public **only** to `com.example.mymodule.test`

Perfect for test modules!

## 26.5 Module Lifecycle

Modules have a lifecycle managed by the platform.

### Lifecycle States

```
┌──────────┐
│ Disabled │ ← Module is present but not loaded
└──────────┘
     ↓ (enable)
┌──────────┐
│ Installed│ ← JAR loaded, manifest read, dependencies resolved
└──────────┘
     ↓ (activate)
┌──────────┐
│  Loaded  │ ← Classes loaded, ModuleInstall.restored() called
└──────────┘
     ↓ (deactivate)
┌──────────┐
│ Unloaded │ ← ModuleInstall.close() called, classes unloaded
└──────────┘
     ↓ (disable)
┌──────────┐
│ Disabled │
└──────────┘
```

### Module Install Hook

You can hook into the lifecycle via `ModuleInstall`:

```java
package com.example.mymodule;

import org.openide.modules.ModuleInstall;

public class Installer extends ModuleInstall {

    @Override
    public void restored() {
        // Called when module is loaded (app startup or module enabled)
        System.out.println("MyModule is starting up!");

        // Initialize resources, register listeners, etc.
        initializeDatabase();
        registerEventListeners();
    }

    @Override
    public void close() {
        // Called when module is unloaded (app shutdown or module disabled)
        System.out.println("MyModule is shutting down!");

        // Clean up resources, unregister listeners, etc.
        shutdownDatabase();
        unregisterEventListeners();
    }

    @Override
    public boolean closing() {
        // Called before close(), return false to veto shutdown
        if (hasUnsavedChanges()) {
            boolean save = askUserToSave();
            if (!save) {
                return false;  // Veto shutdown
            }
        }
        return true;  // OK to proceed
    }

    private void initializeDatabase() {
        // Your initialization code
    }

    private void shutdownDatabase() {
        // Your cleanup code
    }

    private void registerEventListeners() {
        // Register listeners
    }

    private void unregisterEventListeners() {
        // Unregister listeners
    }

    private boolean hasUnsavedChanges() {
        // Check for unsaved changes
        return false;
    }

    private boolean askUserToSave() {
        // Show dialog asking user
        return true;
    }
}
```

Register it in `MANIFEST.MF`:

```
OpenIDE-Module-Install: com/example/mymodule/Installer.class
```

### When to Use ModuleInstall

Use `ModuleInstall` for:
- One-time initialization (database connections, thread pools)
- Registering global listeners
- Loading configuration
- Cleanup on shutdown

**Don't use it** for:
- Creating UI components (use `@OnStart` or `@OnShowing` instead)
- Complex initialization (do it lazily when needed)

## 26.6 Creating Modules in Practice

Let's create a practical example: a module that provides a currency conversion service.

### Step 1: Create the Module

**File → New Project → NetBeans Modules → Module**

- **Project Name**: `CurrencyConverter`
- **Code Name Base**: `com.example.currency`
- **Module Display Name**: `Currency Converter`

### Step 2: Define the Public API

Create the API package and interface:

```java
// com/example/currency/api/CurrencyService.java
package com.example.currency.api;

import java.math.BigDecimal;

/**
 * Service for converting currencies.
 * This is the PUBLIC API - exported to other modules.
 */
public interface CurrencyService {

    /**
     * Convert amount from one currency to another.
     *
     * @param amount the amount to convert
     * @param from source currency code (e.g., "USD")
     * @param to target currency code (e.g., "EUR")
     * @return converted amount
     */
    BigDecimal convert(BigDecimal amount, String from, String to);

    /**
     * Get current exchange rate.
     *
     * @param from source currency
     * @param to target currency
     * @return exchange rate
     */
    BigDecimal getRate(String from, String to);

    /**
     * Get list of supported currencies.
     *
     * @return array of currency codes
     */
    String[] getSupportedCurrencies();
}
```

### Step 3: Implement the Service

Create the private implementation:

```java
// com/example/currency/impl/CurrencyServiceImpl.java
package com.example.currency.impl;

import com.example.currency.api.CurrencyService;
import org.openide.util.lookup.ServiceProvider;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.HashMap;
import java.util.Map;

/**
 * Implementation of CurrencyService.
 * This is PRIVATE - not exported to other modules.
 */
@ServiceProvider(service = CurrencyService.class)
public class CurrencyServiceImpl implements CurrencyService {

    // Mock exchange rates (in production, fetch from API)
    private static final Map<String, BigDecimal> RATES = new HashMap<>();

    static {
        // All rates relative to USD
        RATES.put("USD", BigDecimal.ONE);
        RATES.put("EUR", new BigDecimal("0.85"));
        RATES.put("GBP", new BigDecimal("0.73"));
        RATES.put("JPY", new BigDecimal("110.0"));
        RATES.put("CAD", new BigDecimal("1.25"));
    }

    @Override
    public BigDecimal convert(BigDecimal amount, String from, String to) {
        if (!RATES.containsKey(from) || !RATES.containsKey(to)) {
            throw new IllegalArgumentException("Unsupported currency");
        }

        // Convert from -> USD -> to
        BigDecimal inUsd = amount.divide(RATES.get(from), 4, RoundingMode.HALF_UP);
        BigDecimal result = inUsd.multiply(RATES.get(to));

        return result.setScale(2, RoundingMode.HALF_UP);
    }

    @Override
    public BigDecimal getRate(String from, String to) {
        if (!RATES.containsKey(from) || !RATES.containsKey(to)) {
            throw new IllegalArgumentException("Unsupported currency");
        }

        BigDecimal rate = RATES.get(to).divide(RATES.get(from), 4, RoundingMode.HALF_UP);
        return rate.setScale(4, RoundingMode.HALF_UP);
    }

    @Override
    public String[] getSupportedCurrencies() {
        return RATES.keySet().toArray(new String[0]);
    }
}
```

Note the `@ServiceProvider` annotation—this registers the implementation in the Lookup!

### Step 4: Export the API

Right-click the module → **Properties → API Versioning**

- **Public Packages**: Check `com.example.currency.api`
- Leave `com.example.currency.impl` unchecked (private)

This sets up the manifest to export only the API.

### Step 5: Create a Client Module

Now create another module that uses this service:

**File → New Project → Module**

- **Project Name**: `CurrencyUI`
- **Code Name Base**: `com.example.currency.ui`

Add dependency on `CurrencyConverter` module:
- Right-click module → **Properties → Libraries → Add Dependency**
- Search for "CurrencyConverter"

### Step 6: Use the Service

Create a TopComponent that uses the service:

```java
// com/example/currency/ui/ConverterTopComponent.java
package com.example.currency.ui;

import com.example.currency.api.CurrencyService;
import org.openide.util.Lookup;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;
import java.math.BigDecimal;

@TopComponent.Description(
    preferredID = "ConverterTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "editor", openAtStartup = true)
public class ConverterTopComponent extends TopComponent {

    private JTextField amountField;
    private JComboBox<String> fromCombo;
    private JComboBox<String> toCombo;
    private JLabel resultLabel;

    public ConverterTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Currency Converter");

        // Get the service from Lookup
        CurrencyService service = Lookup.getDefault().lookup(CurrencyService.class);

        if (service == null) {
            add(new JLabel("Currency service not available"), BorderLayout.CENTER);
            return;
        }

        // Build UI
        JPanel panel = new JPanel(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(5, 5, 5, 5);
        gbc.fill = GridBagConstraints.HORIZONTAL;

        // Amount field
        gbc.gridx = 0; gbc.gridy = 0;
        panel.add(new JLabel("Amount:"), gbc);

        gbc.gridx = 1; gbc.gridy = 0; gbc.gridwidth = 2;
        amountField = new JTextField("100.00", 10);
        panel.add(amountField, gbc);

        // From currency
        gbc.gridx = 0; gbc.gridy = 1; gbc.gridwidth = 1;
        panel.add(new JLabel("From:"), gbc);

        gbc.gridx = 1; gbc.gridy = 1;
        fromCombo = new JComboBox<>(service.getSupportedCurrencies());
        panel.add(fromCombo, gbc);

        // To currency
        gbc.gridx = 0; gbc.gridy = 2;
        panel.add(new JLabel("To:"), gbc);

        gbc.gridx = 1; gbc.gridy = 2;
        toCombo = new JComboBox<>(service.getSupportedCurrencies());
        toCombo.setSelectedIndex(1);
        panel.add(toCombo, gbc);

        // Convert button
        gbc.gridx = 2; gbc.gridy = 2;
        JButton convertButton = new JButton("Convert");
        convertButton.addActionListener(e -> {
            try {
                BigDecimal amount = new BigDecimal(amountField.getText());
                String from = (String) fromCombo.getSelectedItem();
                String to = (String) toCombo.getSelectedItem();

                BigDecimal result = service.convert(amount, from, to);
                resultLabel.setText(String.format("%s %s = %s %s",
                    amount, from, result, to));

            } catch (NumberFormatException ex) {
                resultLabel.setText("Invalid amount");
            } catch (Exception ex) {
                resultLabel.setText("Error: " + ex.getMessage());
            }
        });
        panel.add(convertButton, gbc);

        // Result label
        gbc.gridx = 0; gbc.gridy = 3; gbc.gridwidth = 3;
        resultLabel = new JLabel(" ", JLabel.CENTER);
        resultLabel.setFont(resultLabel.getFont().deriveFont(Font.BOLD, 14f));
        panel.add(resultLabel, gbc);

        add(panel, BorderLayout.NORTH);
    }
}
```

### Step 7: Run and Test

Run the application. You now have:
- A `CurrencyConverter` module that provides the service
- A `CurrencyUI` module that uses the service
- **No tight coupling**: UI knows only the API interface

If you want to swap the implementation (e.g., fetch real rates from an API), just modify the `impl` package. The UI module doesn't need to change at all!

## 26.7 Module Patterns

Let's look at common patterns for organizing modules.

### 1. API + Implementation Pattern

**Most common pattern**: Separate API from implementation.

```
myapp-api/          (exports interfaces)
├── com.myapp.api.UserService
└── com.myapp.api.OrderService

myapp-impl/         (private implementation)
├── com.myapp.impl.UserServiceImpl (implements UserService)
└── com.myapp.impl.OrderServiceImpl (implements OrderService)
```

**Benefits**:
- API is stable, implementation can change
- Multiple implementations possible
- Clear separation of concerns

### 2. Vertical Slice Pattern

**One module per feature** (UI + logic together).

```
myapp-users/
├── com.myapp.users.UserPanel
├── com.myapp.users.UserService
└── com.myapp.users.UserRepository

myapp-orders/
├── com.myapp.orders.OrderPanel
├── com.myapp.orders.OrderService
└── com.myapp.orders.OrderRepository
```

**Benefits**:
- Features are self-contained
- Easy to add/remove features
- Teams can own entire features

### 3. Layer Pattern

**Modules organized by technical layer**.

```
myapp-ui/          (presentation layer)
myapp-business/    (business logic layer)
myapp-data/        (data access layer)
```

**Benefits**:
- Clear architectural layers
- Enforces layer boundaries
- Familiar to most developers

### 4. Plugin Pattern

**Core + optional plugins**.

```
myapp-core/         (core functionality)
myapp-plugin-api/   (plugin interface)
myapp-plugin-csv/   (CSV import/export plugin)
myapp-plugin-xml/   (XML import/export plugin)
myapp-plugin-json/  (JSON import/export plugin)
```

**Benefits**:
- Core is minimal
- Features can be optional
- Third parties can create plugins

## 26.8 Module Best Practices

### 1. Keep Modules Focused

**Bad**: One giant module that does everything

```
myapp-everything/
├── users
├── orders
├── reports
├── settings
└── ... (everything!)
```

**Good**: Multiple focused modules

```
myapp-users/      (just user management)
myapp-orders/     (just order management)
myapp-reports/    (just reporting)
```

**Rule of thumb**: If you can't describe a module's purpose in one sentence, it's too big.

### 2. Minimize Dependencies

**Bad**: Module depends on 20 other modules

```xml
<module-dependencies>
    <dependency>...</dependency>
    <dependency>...</dependency>
    <dependency>...</dependency>
    ... (20 dependencies!)
</module-dependencies>
```

**Good**: Module has few, necessary dependencies

```xml
<module-dependencies>
    <dependency>
        <code-name-base>org.openide.windows</code-name-base>
        ...
    </dependency>
    <dependency>
        <code-name-base>com.myapp.api</code-name-base>
        ...
    </dependency>
</module-dependencies>
```

**Rule**: Each dependency is a coupling point. Minimize them.

### 3. Version Your APIs Carefully

**Semantic versioning matters**:

```
1.0.0 → 1.0.1   Patch: Bug fixes only (safe)
1.0.1 → 1.1.0   Minor: New features, backward compatible (safe)
1.1.0 → 2.0.0   Major: Breaking changes (DANGEROUS!)
```

When you change your API:
- Adding a method? → Minor version bump (1.1.0 → 1.2.0)
- Removing a method? → Major version bump (1.2.0 → 2.0.0)
- Fixing a bug? → Patch version bump (1.2.0 → 1.2.1)

### 4. Document Your Public API

**Bad**: No documentation

```java
public interface UserService {
    User getUser(String id);  // What does this return? Can it be null?
}
```

**Good**: Comprehensive JavaDoc

```java
/**
 * Service for managing users.
 *
 * @since 1.0
 */
public interface UserService {
    /**
     * Retrieves a user by ID.
     *
     * @param id the user ID, must not be null
     * @return the user, or null if not found
     * @throws IllegalArgumentException if id is null
     * @since 1.0
     */
    User getUser(String id);
}
```

### 5. Use ServiceProvider for Implementations

**Bad**: Manual registration

```java
// Requires code in ModuleInstall
public class Installer extends ModuleInstall {
    public void restored() {
        // Register service manually
        GlobalServiceRegistry.register(new UserServiceImpl());
    }
}
```

**Good**: Declarative registration

```java
// Automatic registration via annotation
@ServiceProvider(service = UserService.class)
public class UserServiceImpl implements UserService {
    // No registration code needed!
}
```

### 6. Test Your Modules

Create test modules with `friend` access:

```
myapp-core/          (main module)
myapp-core-test/     (test module, friend of myapp-core)
```

This lets tests access private implementation for testing while keeping it hidden from other modules.

## Common Pitfalls

### 1. Circular Dependencies

**Bad**: Module A depends on B, B depends on A

```
Module A → Module B
    ↑          ↓
    └──────────┘
```

The module system will **reject** this!

**Solution**: Extract common interface to a third module:

```
Module A → Module API ← Module B
```

### 2. Leaking Implementation Details

**Bad**: Returning implementation class from API

```java
// API
public interface UserService {
    UserImpl getUser(String id);  // Exposes impl class!
}
```

**Good**: Return interface or abstract class

```java
// API
public interface UserService {
    User getUser(String id);  // Returns interface
}
```

### 3. God Modules

**Bad**: One module does everything

```java
com.myapp.everything/
├── users
├── orders
├── database
├── ui
├── reports
└── ... (thousands of classes)
```

**Good**: Multiple focused modules

### 4. Not Using Lookup

**Bad**: Tight coupling via `new`

```java
UserService service = new UserServiceImpl();  // Tight coupling!
```

**Good**: Loose coupling via Lookup

```java
UserService service = Lookup.getDefault().lookup(UserService.class);
```

### 5. Ignoring Versioning

**Bad**: Breaking API without changing version

```java
// Version 1.0.0
public interface UserService {
    User getUser(String id);
}

// Still version 1.0.0, but incompatible!
public interface UserService {
    Optional<User> getUser(String id);  // Changed return type!
}
```

**Good**: Bump major version for breaking changes

```java
// Version 2.0.0 (major bump indicates breaking change)
public interface UserService {
    Optional<User> getUser(String id);
}
```

## Pro Tips

### 1. Use Package Naming Conventions

```
com.company.product.module.api     (public API)
com.company.product.module.spi     (service provider interface)
com.company.product.module.impl    (private implementation)
com.company.product.module.util    (private utilities)
```

### 2. Create Aggregate Modules

For convenience, create "suite" modules that depend on related modules:

```xml
<!-- myapp-standard-suite -->
<module-dependencies>
    <dependency>
        <code-name-base>myapp-users</code-name-base>
    </dependency>
    <dependency>
        <code-name-base>myapp-orders</code-name-base>
    </dependency>
    <dependency>
        <code-name-base>myapp-reports</code-name-base>
    </dependency>
</module-dependencies>
```

Users can just enable the suite module to get all features.

### 3. Use @OnStart for Lazy Initialization

Instead of `ModuleInstall`, use `@OnStart` for lazy initialization:

```java
@OnStart
public class MyStartupTask implements Runnable {
    @Override
    public void run() {
        // This runs at application startup
        // But doesn't block module loading
    }
}
```

### 4. Document Module Architecture

Create a `README.md` in each module:

```markdown
# My Module

## Purpose
This module provides user management functionality.

## Public API
- `com.example.myapp.api.UserService`
- `com.example.myapp.api.User`

## Dependencies
- `org.openide.windows` (for UI)
- `myapp-database` (for data access)

## Usage Example
```java
UserService service = Lookup.getDefault().lookup(UserService.class);
User user = service.getUser("123");
```
```

## Further Reading

- **NetBeans Module System**: https://netbeans.apache.org/wiki/DevFaqWhatIsAModule
  Official FAQ about modules

- **NetBeans API Javadoc**: https://bits.netbeans.org/dev/javadoc/
  Complete API documentation

- **OSGi vs NetBeans Modules**: https://platform.netbeans.org/articles/why-not-osgi.html
  Comparison of module systems

- **Module Development Best Practices**: https://netbeans.apache.org/tutorials/nbm-idioms.html
  Official best practices guide

## Summary

In this chapter, you learned:

- **What modules are**: JAR + metadata for true modularity
- **Module structure**: Manifest, bundles, layers
- **Dependencies**: How modules depend on each other with versioning
- **Public vs. Private**: Enforcing encapsulation at the module level
- **Module lifecycle**: How modules are loaded and unloaded
- **Creating modules**: Built a currency converter with API and implementation
- **Module patterns**: API/Impl, vertical slices, layers, plugins
- **Best practices**: Focused modules, minimal dependencies, semantic versioning

The module system is what makes the NetBeans Platform powerful. It enforces boundaries, manages dependencies, and enables true modularity. Master modules, and you've mastered the foundation of the platform.

Think of modules as LEGO bricks: each one is self-contained, they snap together via well-defined connections (dependencies), and you can build anything by combining them in different ways.

## Up Next

In **Chapter 27: Lookup and Services**, we'll dive into the Lookup API—the dependency injection and service discovery mechanism that lets modules communicate without tight coupling!

---

**Navigation:**
- [Previous: Chapter 25 - Introduction to NetBeans Platform](chapter-25-introduction-netbeans-platform.md)
- [Next: Chapter 27 - Lookup and Services](chapter-27-lookup-services.md)
- [Back to README](../../README.md)
