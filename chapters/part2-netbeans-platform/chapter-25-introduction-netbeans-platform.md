# Chapter 25: Introduction to the NetBeans Platform - Building Desktop Applications Like a Pro

> "The NetBeans Platform is a generic framework for Swing applications. It provides the 'plumbing' that, before, every developer had to write themselves—saving state, connecting actions to menu items, toolbar items and keyboard shortcuts; window management, and so on." - Geertjan Wielenga, NetBeans Dream Team

Welcome to Part II! You've mastered Java fundamentals, and now it's time to build something amazing: **rich desktop applications** using the NetBeans Platform.

Wait—desktop applications? Isn't everything moving to the web? Well, yes and no. While web applications dominate, there's still a massive need for powerful desktop applications:
- **IDEs**: IntelliJ IDEA, Eclipse, and NetBeans IDE itself
- **Development tools**: Database tools, API clients, profilers
- **Enterprise applications**: Trading platforms, CAD software, scientific tools
- **Management consoles**: Server administration, monitoring dashboards

The NetBeans Platform is your secret weapon for building professional desktop applications without reinventing the wheel every time.

In this chapter, we'll explore:
- What the NetBeans Platform is (and what it isn't)
- Why you'd choose it over building from scratch
- The architecture and core concepts
- Creating your first NetBeans Platform application
- Understanding modules, windows, and actions
- Real-world use cases

## 25.1 What Is the NetBeans Platform?

The NetBeans Platform is a **framework for building modular desktop applications in Java**. Think of it as:

- **Lego blocks for desktop apps**: Pre-built components you can snap together
- **Not an IDE**: The platform is separate from the NetBeans IDE (though the IDE is built on it)
- **Free and open source**: Apache licensed, no vendor lock-in
- **Production-ready**: Used by NASA, Boeing, and many Fortune 500 companies

### What You Get Out of the Box

When you build on the NetBeans Platform, you get (for free!):

1. **Window System**: Docking windows, tabs, maximizing, detaching—like a modern IDE
2. **Module System**: True modularity with lifecycle management
3. **File System Abstraction**: Work with files uniformly (local, remote, ZIP, virtual)
4. **Undo/Redo Framework**: Multi-level undo/redo for any operation
5. **Actions Framework**: Menu items, toolbar buttons, keyboard shortcuts—all in one
6. **Options/Settings**: Built-in preferences UI
7. **Wizards**: Multi-step dialogs with validation
8. **Help System**: Integrated JavaHelp support
9. **Output Window**: Console output with clickable stack traces
10. **Progress Indicators**: Built-in progress bars and cancellation
11. **Notifications**: Toast-style notifications (like a browser)
12. **Update System**: Auto-update mechanism for your modules

And much more! It's like building on top of years of battle-tested code.

### What the NetBeans Platform Is NOT

Let's be clear about what it's not:

- **Not a web framework**: It's for desktop applications (Swing/JavaFX)
- **Not the NetBeans IDE**: The IDE is one application built on the platform
- **Not a plugin framework**: Though it can be used as one (Part III of this book!)
- **Not lightweight**: It's a rich platform with lots of features

## 25.2 Why Use the NetBeans Platform?

You might be thinking: "Why not just write a Swing application from scratch?" Great question! Let's compare.

### Building from Scratch

```java
// Your typical "from scratch" Swing application
public class MyApp extends JFrame {
    public MyApp() {
        setTitle("My App");
        setSize(800, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        // Now what?
        // - How do I save window positions?
        // - How do I add plugins?
        // - How do I handle menus/toolbars?
        // - How do I do undo/redo?
        // - How do I show progress?
        // - How do I... (the list goes on)
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new MyApp().setVisible(true);
        });
    }
}
```

You'll spend months building infrastructure before you can focus on your actual application logic.

### Building with NetBeans Platform

```java
// With NetBeans Platform, you get all the infrastructure for free
@TopComponent.Description(
    preferredID = "MyTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "editor", openAtStartup = true)
@ActionID(category = "Window", id = "com.myapp.MyTopComponent")
@ActionReference(path = "Menu/Window", position = 100)
@TopComponent.OpenActionRegistration(
    displayName = "#CTL_MyAction",
    preferredID = "MyTopComponent"
)
public class MyTopComponent extends TopComponent {
    public MyTopComponent() {
        setDisplayName("My Component");
        setLayout(new BorderLayout());

        // Just add your components!
        // Window management, persistence, menu integration—all handled
        add(new JLabel("Hello, NetBeans Platform!"), BorderLayout.CENTER);
    }
}
```

With just annotations, you get:
- Window management
- Persistence (window state saved/restored)
- Menu integration
- Keyboard shortcuts
- And more!

### The Benefits

1. **Faster Development**: Don't rebuild infrastructure; focus on your domain
2. **Modularity**: Build loosely-coupled modules that can be developed independently
3. **Professional UI**: Window docking, tabs, toolbars—users expect this
4. **Extensibility**: Add features via modules without touching core code
5. **Updates**: Built-in update mechanism for deploying new versions
6. **Testing**: Each module can be tested independently
7. **Community**: Large community, lots of documentation and examples

## 25.3 Architecture Overview

The NetBeans Platform is built on several key concepts:

### 1. Modules

A **module** is a JAR file with extra metadata. Each module:
- Has a unique ID (like `com.mycompany.mymodule`)
- Declares its dependencies on other modules
- Can export packages for other modules to use
- Can register services via the Lookup API

Think of modules as **plugins that can depend on each other**.

```
myapp-core.jar (core module)
  ├── myapp-editor.jar (depends on core)
  ├── myapp-database.jar (depends on core)
  └── myapp-reports.jar (depends on core and database)
```

### 2. Lookup

The **Lookup** is the NetBeans Platform's service registry and dependency injection mechanism. It's how modules communicate without tight coupling.

```java
// Module A provides a service
@ServiceProvider(service = UserService.class)
public class UserServiceImpl implements UserService {
    // Implementation
}

// Module B uses the service (doesn't know about Module A!)
UserService service = Lookup.getDefault().lookup(UserService.class);
if (service != null) {
    service.getUsers();
}
```

This is like dependency injection, but more flexible.

### 3. Layer (System Filesystem)

The **Layer** is a virtual filesystem where modules can register:
- Menu items
- Toolbar buttons
- Actions
- Options
- Templates
- And more

Modules contribute to the layer via XML files:

```xml
<filesystem>
    <folder name="Menu">
        <folder name="File">
            <file name="com-myapp-OpenAction.instance">
                <attr name="displayName" stringvalue="Open File"/>
                <attr name="iconBase" stringvalue="com/myapp/icon.png"/>
            </file>
        </folder>
    </folder>
</filesystem>
```

This allows modules to extend the application declaratively without code dependencies.

### 4. TopComponents (Windows)

A **TopComponent** is a window in your application. It's a Swing component that can:
- Be docked, undocked, maximized
- Persist its state across sessions
- Respond to activation/deactivation
- Communicate with other windows

```java
public class EditorTopComponent extends TopComponent {
    private JTextArea textArea;

    public EditorTopComponent() {
        setLayout(new BorderLayout());
        textArea = new JTextArea();
        add(new JScrollPane(textArea), BorderLayout.CENTER);
    }

    @Override
    protected void componentOpened() {
        // Called when window is opened
    }

    @Override
    protected void componentClosed() {
        // Called when window is closed
    }
}
```

### 5. Actions

Actions are reusable commands that can be:
- Added to menus
- Added to toolbars
- Bound to keyboard shortcuts
- Enabled/disabled based on context

```java
@ActionID(category = "File", id = "com.myapp.SaveAction")
@ActionRegistration(displayName = "#CTL_SaveAction")
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 100),
    @ActionReference(path = "Toolbars/File", position = 100),
    @ActionReference(path = "Shortcuts", name = "D-S")  // Ctrl+S
})
public class SaveAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        // Save logic
    }
}
```

### Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│         Your Application Modules                    │
│  ┌─────────┐  ┌─────────┐  ┌──────────┐           │
│  │ Editor  │  │Database │  │ Reports  │  ...      │
│  └─────────┘  └─────────┘  └──────────┘           │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│        NetBeans Platform APIs                        │
│  ┌──────────┐ ┌────────┐ ┌──────┐ ┌────────┐      │
│  │ Lookup   │ │Windows │ │Actions│ │Settings│ ...  │
│  └──────────┘ └────────┘ └──────┘ └────────┘      │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│          Module System (OSGi-like)                   │
│            Lifecycle Management                      │
└─────────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────────┐
│                  Java/Swing                          │
└─────────────────────────────────────────────────────┘
```

## 25.4 Your First NetBeans Platform Application

Let's create a simple "Hello World" NetBeans Platform application to see it in action.

### Prerequisites

- NetBeans IDE (download from https://netbeans.apache.org/)
- JDK 17 or later

### Step 1: Create a Platform Application

1. **File → New Project**
2. Choose **NetBeans Modules → NetBeans Platform Application**
3. **Project Name**: `HelloPlatformApp`
4. Click **Finish**

This creates a platform application skeleton with no modules yet.

### Step 2: Create a Module

1. Right-click the application → **Add New Module**
2. **Project Name**: `HelloModule`
3. **Code Name Base**: `com.example.hello`
4. Click **Finish**

You now have a module inside your application!

### Step 3: Create a Window

1. Right-click `HelloModule` → **New → Window**
2. **Window Position**: `editor` (center area)
3. **Open on Application Start**: ✓ (checked)
4. Click **Next**
5. **Class Name Prefix**: `Hello`
6. **Package**: `com.example.hello`
7. Click **Finish**

This creates `HelloTopComponent.java` with annotations for window management.

### Step 4: Add Some UI

Open `HelloTopComponent.java` and modify the constructor:

```java
package com.example.hello;

import java.awt.BorderLayout;
import javax.swing.JButton;
import javax.swing.JLabel;
import javax.swing.JPanel;
import org.netbeans.api.settings.ConvertAsProperties;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.windows.TopComponent;
import org.openide.util.NbBundle.Messages;

@ConvertAsProperties(
    dtd = "-//com.example.hello//Hello//EN",
    autostore = false
)
@TopComponent.Description(
    preferredID = "HelloTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "editor", openAtStartup = true)
@ActionID(category = "Window", id = "com.example.hello.HelloTopComponent")
@ActionReference(path = "Menu/Window", position = 100)
@TopComponent.OpenActionRegistration(
    displayName = "#CTL_HelloAction",
    preferredID = "HelloTopComponent"
)
@Messages({
    "CTL_HelloAction=Hello Window",
    "CTL_HelloTopComponent=Hello Window",
    "HINT_HelloTopComponent=This is a Hello window"
})
public final class HelloTopComponent extends TopComponent {

    public HelloTopComponent() {
        initComponents();
        setName(Bundle.CTL_HelloTopComponent());
        setToolTipText(Bundle.HINT_HelloTopComponent());

        // Add our custom UI
        setLayout(new BorderLayout());

        JPanel panel = new JPanel();
        JLabel label = new JLabel("Hello, NetBeans Platform!");
        JButton button = new JButton("Click Me!");

        button.addActionListener(e -> {
            label.setText("Button clicked at " + System.currentTimeMillis());
        });

        panel.add(label);
        panel.add(button);

        add(panel, BorderLayout.CENTER);
    }

    // ... rest of generated code ...
}
```

### Step 5: Run the Application

1. Right-click `HelloPlatformApp` (the parent project)
2. Click **Run**

Your application launches! You'll see:
- A professional-looking window with menus and toolbars
- Your "Hello Window" in the center
- The button that updates the label when clicked

**That's it!** You've built your first NetBeans Platform application.

## 25.5 Understanding What Just Happened

Let's break down what the NetBeans Platform gave you for free:

### 1. Window Management

Your `HelloTopComponent` can be:
- Dragged to different positions
- Closed and reopened via **Window → Hello Window**
- Its position is saved when you close the application

All without writing a single line of window management code!

### 2. Menu Integration

The `@ActionReference` annotation automatically added your window to the **Window** menu:

```java
@ActionReference(path = "Menu/Window", position = 100)
```

Want it in a different menu? Just change the path:

```java
@ActionReference(path = "Menu/View", position = 100)
```

### 3. Persistence

The `persistenceType = TopComponent.PERSISTENCE_ALWAYS` means:
- Window state is saved when you close the app
- Window reopens in the same position next time

### 4. Internationalization

The `@Messages` annotation generates a `Bundle` class for i18n:

```java
@Messages({
    "CTL_HelloAction=Hello Window",
    "CTL_HelloTopComponent=Hello Window"
})
```

To support French, create `Bundle_fr.properties`:

```properties
CTL_HelloAction=Fenêtre Hello
CTL_HelloTopComponent=Fenêtre Hello
```

Done! Your app now supports multiple languages.

### 5. Professional UI

Your application has:
- Main menu bar
- Toolbar
- Status bar
- Docking system
- ...all standard in a professional desktop application

## 25.6 Adding an Action

Let's add a custom action that shows a dialog.

### Step 1: Create an Action Class

Right-click `com.example.hello` package → **New → Action**

1. **Always Enabled**: ✓
2. Click **Next**
3. **Category**: `File`
4. **Menu**: `File`
5. **Position**: `100`
6. Click **Next**
7. **Class Name**: `ShowMessageAction`
8. **Display Name**: `Show Message`
9. Click **Finish**

### Step 2: Implement the Action

```java
package com.example.hello;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.DialogDisplayer;
import org.openide.NotifyDescriptor;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

@ActionID(
    category = "File",
    id = "com.example.hello.ShowMessageAction"
)
@ActionRegistration(
    displayName = "#CTL_ShowMessageAction"
)
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 100),
    @ActionReference(path = "Shortcuts", name = "D-M")  // Ctrl+M
})
@Messages("CTL_ShowMessageAction=Show Message")
public final class ShowMessageAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        NotifyDescriptor nd = new NotifyDescriptor.Message(
            "Hello from NetBeans Platform Action!",
            NotifyDescriptor.INFORMATION_MESSAGE
        );
        DialogDisplayer.getDefault().notify(nd);
    }
}
```

### Step 3: Run and Test

Run the application again. Now you have:
- A **File → Show Message** menu item
- A **Ctrl+M** keyboard shortcut
- A dialog that appears when you trigger the action

Again, all with minimal code!

## 25.7 Module Dependencies

Let's say you want to use the Output Window API to print messages.

### Step 1: Add Dependency

1. Right-click `HelloModule` → **Properties**
2. Go to **Libraries**
3. Click **Add Dependency**
4. Search for **"I/O APIs"**
5. Click **OK**

This adds a dependency on the Output Window API.

### Step 2: Use the API

Modify your action:

```java
package com.example.hello;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.IOException;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;
import org.openide.windows.IOProvider;
import org.openide.windows.InputOutput;

@ActionID(category = "File", id = "com.example.hello.ShowMessageAction")
@ActionRegistration(displayName = "#CTL_ShowMessageAction")
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 100),
    @ActionReference(path = "Shortcuts", name = "D-M")
})
@Messages("CTL_ShowMessageAction=Show Message")
public final class ShowMessageAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        try {
            // Get the Output Window
            InputOutput io = IOProvider.getDefault().getIO("My Output", true);
            io.select();  // Bring to front

            // Write to it
            io.getOut().println("Hello from action at " + System.currentTimeMillis());
            io.getOut().close();

        } catch (IOException ex) {
            // Handle error
        }
    }
}
```

Run the application, trigger the action, and see the message in the Output window!

## 25.8 Real-World Use Cases

The NetBeans Platform is used in many production applications:

### 1. NASA WorldWind

NASA uses the NetBeans Platform for [WorldWind](https://worldwind.arc.nasa.gov/java/), a 3D virtual globe for visualizing geographic data.

**Why NetBeans Platform?**
- Modular architecture for plugins
- Professional UI for scientists
- Cross-platform (Windows, Mac, Linux)

### 2. Boeing Airplane Health Management

Boeing built their Airplane Health Management system on the NetBeans Platform for real-time aircraft monitoring.

**Why NetBeans Platform?**
- Robust window management for multiple data views
- Module system for different aircraft types
- Professional tools their engineers expect

### 3. Gephi

[Gephi](https://gephi.org/) is a network visualization tool built on the NetBeans Platform.

**Why NetBeans Platform?**
- Complex UI with many panels
- Plugin architecture for graph algorithms
- Professional desktop application

### 4. Your Own Applications

The NetBeans Platform is perfect for:
- **Development tools**: Database clients, API testers, code generators
- **Business applications**: CRM, inventory management, reporting tools
- **Scientific tools**: Data analysis, visualization, simulation
- **System administration**: Server monitoring, configuration management

## 25.9 Platform vs. RCP

You might hear about **Rich Client Platform (RCP)** in the NetBeans world. Let's clarify:

- **NetBeans Platform**: The full platform with all modules
- **NetBeans RCP**: A minimal subset (just the core infrastructure)

For most applications, you'll use the full platform. RCP is for when you want maximum control and minimal dependencies.

In **Part IV** of this book, we'll build a full RCP application from scratch!

## 25.10 Development Workflow

Here's the typical workflow for NetBeans Platform development:

1. **Create Platform Application**: The container for your modules
2. **Add Modules**: Each feature is a separate module
3. **Declare Dependencies**: Modules depend on other modules/APIs
4. **Implement Features**: Use Platform APIs (Windows, Actions, Nodes, etc.)
5. **Test**: Run the application, test individual modules
6. **Package**: Create an installer or ZIP distribution
7. **Deploy**: Use the update center for distributing updates

## Common Pitfalls

### 1. Confusing the IDE with the Platform

**NetBeans IDE** ≠ **NetBeans Platform**

The IDE is built ON the platform, but you're not building an IDE—you're building your own application!

### 2. Not Understanding Module Dependencies

```java
// BAD: Trying to use an API without adding the dependency
InputOutput io = IOProvider.getDefault().getIO("Output", true);
// ClassNotFoundException!

// GOOD: Add dependency first (via project properties)
```

### 3. Fighting the Framework

The platform has opinions (window management, lifecycle, etc.). Work with it, not against it.

### 4. Over-Engineering

Start simple. Add complexity only when needed. The platform gives you a lot—don't add more unless necessary.

## Pro Tips

### 1. Use Annotations

The platform uses annotations heavily. Learn them—they save tons of boilerplate:

```java
@ActionID(category = "Edit", id = "com.example.CopyAction")
@ActionRegistration(displayName = "#CTL_CopyAction")
@ActionReference(path = "Menu/Edit", position = 200)
```

### 2. Explore the Palette

In the NetBeans IDE, use the **Window → Palette** to drag and drop Swing components. The platform works great with visual designers.

### 3. Use the JavaDoc

The NetBeans Platform APIs have excellent JavaDoc. Press **Ctrl+Space** for autocomplete with documentation.

### 4. Study Existing Modules

The NetBeans IDE itself is open source. Study how it uses the platform APIs for inspiration.

### 5. Start with Templates

Use the **New → Window**, **New → Action**, etc., wizards. They generate properly annotated code.

## Further Reading

- **NetBeans Platform Documentation**: https://netbeans.apache.org/kb/docs/platform.html
  Official tutorials and guides

- **NetBeans Platform for Beginners**: https://leanpub.com/nbp4beginners
  Excellent book by Geertjan Wielenga

- **NetBeans Zone**: https://dzone.com/refcardz/netbeans-platform
  DZone refcard with quick reference

- **NetBeans Platform Developer FAQ**: https://netbeans.apache.org/wiki/
  Common questions and answers

## Summary

In this chapter, you learned:

- **What the NetBeans Platform is**: A framework for building modular desktop applications
- **Why use it**: Faster development, professional UI, modularity, extensibility
- **Architecture**: Modules, Lookup, Layer, TopComponents, Actions
- **First application**: Created a "Hello World" app in minutes
- **Actions**: Added custom menu items and keyboard shortcuts
- **Module dependencies**: How to use Platform APIs
- **Real-world use cases**: NASA, Boeing, Gephi, and more

The NetBeans Platform gives you a massive head start on building professional desktop applications. Instead of spending months on infrastructure, you can focus on your domain logic from day one.

Think of it this way: Would you build a car from raw metal, or start with a chassis and add custom features? The NetBeans Platform is your chassis.

## Up Next

In **Chapter 26: Module System Basics**, we'll dive deeper into modules—how to create them, how they interact, and how to design a modular architecture!

---

**Navigation:**
- [Previous: Chapter 24 - Design Patterns](../part1-java-fundamentals/chapter-24-design-patterns.md)
- [Next: Chapter 26 - Module System Basics](chapter-26-module-system-basics.md)
- [Back to README](../../README.md)
