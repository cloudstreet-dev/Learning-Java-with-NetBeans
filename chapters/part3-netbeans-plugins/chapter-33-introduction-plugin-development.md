# Chapter 33: Introduction to NetBeans Plugin Development

> "Plugins are the lifeblood of IDEs. They're how developers customize their tools to match their workflow, languages, and frameworks." - NetBeans Developer Community

Welcome to **Part III: NetBeans Plugins**! In Part I, you learned Java. In Part II, you learned the NetBeans Platform for building desktop applications. Now, in Part III, you'll learn to extend the **NetBeans IDE itself** by creating plugins!

NetBeans IDE is built on the NetBeans Platform, which means everything you learned in Part II applies here. But the IDE provides additional APIs specifically for code editing, project management, debugging, and more.

In this chapter, we'll explore:
- What plugin development is and why it matters
- Platform applications vs. IDE plugins
- The NetBeans IDE architecture
- IDE-specific APIs
- Creating your first plugin
- Plugin distribution and updates
- Real-world plugin examples

## 33.1 What Is a Plugin?

A **plugin** (or **module**) extends the functionality of an existing application without modifying its source code.

### Platform Application vs. IDE Plugin

```
Platform Application (Part II)
├── YOU control the application
├── YOU decide which modules to include
├── Users run YOUR application
└── Example: Custom RCP app, file manager, trading platform

IDE Plugin (Part III)
├── NetBeans IDE controls the application
├── NetBeans IDE decides core functionality
├── Users run NetBeans IDE + YOUR plugin
└── Example: Code generator, linter, framework support
```

### Why Create Plugins?

Plugins let you:

1. **Add language support**: New programming languages (Kotlin, Rust, Go)
2. **Integrate frameworks**: Spring, Jakarta EE, React, Vue
3. **Provide tools**: Code generators, formatters, linters
4. **Enhance editors**: Syntax highlighting, code completion, refactoring
5. **Connect to services**: Git, Docker, AWS, Azure
6. **Customize workflow**: Shortcuts, templates, wizards
7. **Extend project types**: Maven, Gradle, custom build systems

Popular NetBeans plugins:
- **Apache NetBeans Java EE**: Jakarta EE/Spring support
- **Gradle**: Gradle build tool integration
- **Git**: Version control
- **FindBugs**: Static analysis
- **CheckStyle**: Code style checking

## 33.2 IDE Architecture Overview

The NetBeans IDE is built on layers:

```
┌──────────────────────────────────────────┐
│      Your Plugin                         │
│  (uses IDE APIs + Platform APIs)         │
├──────────────────────────────────────────┤
│      NetBeans IDE APIs                   │
│  ├── Editor API                          │
│  ├── Java API                            │
│  ├── Project API                         │
│  ├── Debugger API                        │
│  └── etc.                                │
├──────────────────────────────────────────┤
│      NetBeans Platform APIs              │
│  (Everything from Part II)               │
│  ├── Modules                             │
│  ├── Lookup                              │
│  ├── Windows                             │
│  ├── Actions                             │
│  └── etc.                                │
├──────────────────────────────────────────┤
│      Java/Swing                          │
└──────────────────────────────────────────┘
```

### Key IDE APIs

1. **Editor API**: Text editing, syntax highlighting, code completion
2. **Java API**: Java-specific features (parsing, refactoring, etc.)
3. **Project API**: Project management and build integration
4. **Debugger API**: Debugging support
5. **Refactoring API**: Code refactoring operations
6. **Hints API**: Code hints and quick fixes
7. **Navigator API**: Code structure navigation
8. **Palette API**: Component palette for visual designers

## 33.3 Plugin Development vs. Platform Development

### Similarities

Both use:
- Module system
- Lookup
- Window System
- Actions Framework
- Nodes and Explorer
- File System API
- Options API

### Differences

| Platform App | IDE Plugin |
|--------------|------------|
| You control everything | IDE controls the application |
| Build from scratch | Extend existing IDE |
| Define your own workflow | Fit into IDE workflow |
| Target end users | Target developers |
| Standalone distribution | Installed into IDE |

## 33.4 Setting Up for Plugin Development

### Prerequisites

1. **NetBeans IDE**: Download from https://netbeans.apache.org/
2. **JDK 17+**: Latest LTS version
3. **NetBeans Platform SDK** (included in IDE)

### Creating Your First Plugin

**File → New Project → NetBeans Modules → Module**

1. **Project Name**: `HelloPlugin`
2. **Code Name Base**: `com.example.helloplugin`
3. **Module Display Name**: `Hello Plugin`
4. **Click Finish**

This creates a module that can be installed into NetBeans IDE.

### Running the Plugin

Right-click project → **Run**

This launches a new instance of NetBeans IDE with your plugin installed!

## 33.5 Your First Plugin: "Hello IDE"

Let's create a simple plugin that adds a menu item to the IDE.

### Step 1: Create an Action

**Right-click package → New → Action**

1. **Category**: `Tools`
2. **Menu**: `Tools`
3. **Global Menu Item**: ✓
4. **Click Next**
5. **Class Name**: `HelloIdeAction`
6. **Display Name**: `Say Hello`
7. **Click Finish**

### Step 2: Implement the Action

```java
package com.example.helloplugin;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.awt.StatusDisplayer;
import org.openide.util.NbBundle.Messages;
import org.openide.windows.WindowManager;

import javax.swing.JOptionPane;

@ActionID(
    category = "Tools",
    id = "com.example.helloplugin.HelloIdeAction"
)
@ActionRegistration(
    displayName = "#CTL_HelloIdeAction"
)
@ActionReference(
    path = "Menu/Tools",
    position = 100
)
@Messages("CTL_HelloIdeAction=Say Hello")
public final class HelloIdeAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Show a dialog
        JOptionPane.showMessageDialog(
            WindowManager.getDefault().getMainWindow(),
            "Hello from your first NetBeans plugin!",
            "Hello IDE",
            JOptionPane.INFORMATION_MESSAGE
        );

        // Show in status bar
        StatusDisplayer.getDefault().setStatusText("Hello plugin was executed!");
    }
}
```

### Step 3: Test the Plugin

1. **Run** the plugin project
2. A new NetBeans IDE window opens
3. **Tools → Say Hello**
4. See your message!

**Congratulations!** You've created your first NetBeans IDE plugin!

## 33.6 Understanding the IDE Structure

### Where Your Plugin Lives

When you run your plugin, it's loaded into:

```
NetBeans IDE
├── Core modules (always loaded)
├── Standard modules (Java, Maven, Git, etc.)
└── Your plugin (loaded dynamically)
```

### The IDE's Main Window

The IDE's main window has several areas:

```
┌────────────────────────────────────────────────┐
│  Menu Bar (File, Edit, View, etc.)            │
├────────────┬──────────────────┬────────────────┤
│            │                  │                │
│  Projects  │     Editor       │  Navigator     │
│  (left)    │    (center)      │   (right)      │
│  Files     │                  │                │
│  Services  │                  │                │
│            │                  │                │
├────────────┴──────────────────┴────────────────┤
│         Output Window (bottom)                 │
├────────────────────────────────────────────────┤
│         Status Bar                             │
└────────────────────────────────────────────────┘
```

Your plugin can add to any of these areas!

### Common Plugin Entry Points

1. **Menu Bar**: Add menu items (`Menu/*`)
2. **Toolbar**: Add toolbar buttons (`Toolbars/*`)
3. **Editor**: Add syntax highlighting, code completion
4. **Projects Window**: Add new project types or actions
5. **Output Window**: Write to output tabs
6. **Status Bar**: Update status messages
7. **Options**: Add settings panels

## 33.7 Accessing IDE Services

The IDE provides services through Lookup:

```java
// Get the status bar
StatusDisplayer statusBar = StatusDisplayer.getDefault();
statusBar.setStatusText("Plugin is running...");

// Get the main window
Frame mainWindow = WindowManager.getDefault().getMainWindow();

// Get the currently selected nodes
Node[] selected = TopComponent.getRegistry().getActivatedNodes();

// Get the active editor
EditorCookie editor = getLookup().lookup(EditorCookie.class);
```

## 33.8 Plugin Project Structure

Your plugin project has this structure:

```
HelloPlugin/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/helloplugin/
│       │       └── HelloIdeAction.java
│       └── resources/
│           └── com/example/helloplugin/
│               └── Bundle.properties
├── manifest.mf                (Module manifest)
├── pom.xml                    (Maven config)
└── nbproject/
    └── project.xml            (NetBeans project config)
```

### Key Files

**manifest.mf**:
```
Manifest-Version: 1.0
OpenIDE-Module: com.example.helloplugin
OpenIDE-Module-Specification-Version: 1.0
OpenIDE-Module-Localizing-Bundle: com/example/helloplugin/Bundle.properties
```

**Bundle.properties**:
```properties
OpenIDE-Module-Name=Hello Plugin
OpenIDE-Module-Display-Category=Tools
OpenIDE-Module-Short-Description=A simple hello plugin
OpenIDE-Module-Long-Description=This plugin demonstrates basic NetBeans IDE plugin development.
```

## 33.9 Distributing Your Plugin

Once your plugin is ready, you can distribute it.

### Creating an NBM File

**Right-click project → Create NBM**

This creates a `.nbm` file (NetBeans Module) that users can install.

### Installing an NBM

Users install your plugin:

1. **Tools → Plugins**
2. **Downloaded** tab
3. **Add Plugins...**
4. Select your `.nbm` file
5. **Install**
6. **Restart IDE**

### Publishing to Plugin Portal

You can publish to the official NetBeans Plugin Portal:

1. Go to http://plugins.netbeans.org/
2. Create an account
3. Upload your plugin
4. Users can discover and install it from **Tools → Plugins → Available Plugins**

### Update Centers

For organizational distribution, create an **Update Center**:

1. Host a website with your plugins
2. Provide an XML catalog
3. Users add your update center URL to their IDE
4. Plugins auto-update

## 33.10 Real-World Plugin Examples

### Example 1: Custom File Type Support

Add support for `.todo` files:

```java
@MIMEResolver.ExtensionRegistration(
    displayName = "TODO Files",
    mimeType = "text/x-todo",
    extension = {"todo"}
)
@DataObject.Registration(
    mimeType = "text/x-todo",
    iconBase = "com/example/todoplugin/todo.png",
    displayName = "#LBL_Todo_LOADER",
    position = 300
)
public class TodoDataObject extends MultiDataObject {
    // ... implementation
}
```

### Example 2: Custom Action on Java Files

```java
@ActionID(
    category = "Build",
    id = "com.example.javaplugin.CompileAction"
)
@ActionRegistration(
    displayName = "#CTL_CompileAction"
)
@ActionReference(
    path = "Loaders/text/x-java/Actions",
    position = 100
)
@Messages("CTL_CompileAction=Compile This File")
public class CompileJavaFileAction implements ActionListener {

    private final DataObject context;

    public CompileJavaFileAction(DataObject context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // Compile the Java file
        FileObject javaFile = context.getPrimaryFile();
        System.out.println("Compiling: " + javaFile.getName());

        // Show result in status bar
        StatusDisplayer.getDefault().setStatusText(
            "Compiled " + javaFile.getName()
        );
    }
}
```

Now when users right-click a Java file, they see "Compile This File"!

### Example 3: Output Window Tab

```java
import org.openide.windows.IOProvider;
import org.openide.windows.InputOutput;

public class MyPluginOutput {

    public static void log(String message) {
        try {
            InputOutput io = IOProvider.getDefault().getIO("My Plugin", false);
            io.getOut().println(message);
        } catch (IOException e) {
            // Handle error
        }
    }

    public static void logError(String message) {
        try {
            InputOutput io = IOProvider.getDefault().getIO("My Plugin", false);
            io.getErr().println(message);
        } catch (IOException e) {
            // Handle error
        }
    }
}

// Usage:
MyPluginOutput.log("Plugin initialized");
MyPluginOutput.logError("Something went wrong!");
```

### Example 4: Status Bar Message

```java
import org.openide.awt.StatusDisplayer;

public class StatusHelper {

    public static void showMessage(String message) {
        StatusDisplayer.getDefault().setStatusText(message);
    }

    public static void showMessage(String message, int importance) {
        StatusDisplayer.getDefault().setStatusText(message, importance);
    }
}

// Usage:
StatusHelper.showMessage("File saved successfully");
StatusHelper.showMessage("Error saving file", StatusDisplayer.IMPORTANCE_ERROR_HIGHLIGHT);
```

## 33.11 Plugin Development Best Practices

### 1. Use Existing APIs

Don't reinvent the wheel. The IDE provides APIs for almost everything:

```java
// Don't do this:
// Custom file parsing, custom editor, custom project management

// Do this:
// Use Editor API, Language API, Project API
```

### 2. Follow UI Guidelines

Your plugin should feel like part of the IDE:

- Use standard icons from `org.openide.util.ImageUtilities`
- Follow naming conventions ("New Java Class", not "Make Java Class")
- Use standard dialogs (`NotifyDescriptor`, `DialogDisplayer`)
- Add keyboard shortcuts

### 3. Handle Errors Gracefully

```java
// Don't crash the IDE!
try {
    // Plugin operation
} catch (Exception e) {
    // Log error
    Logger.getLogger(MyPlugin.class.getName()).log(Level.SEVERE, "Error", e);

    // Show user-friendly message
    NotifyDescriptor nd = new NotifyDescriptor.Message(
        "Operation failed: " + e.getMessage(),
        NotifyDescriptor.ERROR_MESSAGE
    );
    DialogDisplayer.getDefault().notify(nd);
}
```

### 4. Don't Block the EDT

```java
// Don't do expensive work on EDT!
@Override
public void actionPerformed(ActionEvent e) {
    RequestProcessor.getDefault().post(() -> {
        // Expensive operation
        doHeavyWork();

        // Update UI on EDT
        SwingUtilities.invokeLater(() -> {
            updateUI();
        });
    });
}
```

### 5. Test Thoroughly

Test your plugin:
- With different Java versions
- With different projects (Maven, Gradle, Ant)
- With other popular plugins
- On different operating systems

## 33.12 Plugin Development Workflow

1. **Develop**: Write your plugin in NetBeans IDE
2. **Test**: Run in development IDE instance
3. **Debug**: Use debugger like any Java app
4. **Package**: Create `.nbm` file
5. **Distribute**: Share or publish

### Development Tips

- **Live Reload**: Changes to actions/annotations require restart
- **Logging**: Use `java.util.logging.Logger` for debugging
- **Stack Traces**: IDE catches exceptions gracefully
- **Performance**: Monitor EDT with built-in profiler

## Common Pitfalls

### 1. Wrong Dependency Scope

```java
// BAD: Missing dependency on Editor API
// Your code uses editor features but doesn't declare dependency

// GOOD: Add dependency in project properties
// Libraries → Add Dependency → Editor
```

### 2. Not Checking for Null

```java
// BAD: Assuming service exists
EditorCookie editor = Lookup.getDefault().lookup(EditorCookie.class);
editor.open();  // NullPointerException if no editor!

// GOOD: Check for null
EditorCookie editor = Lookup.getDefault().lookup(EditorCookie.class);
if (editor != null) {
    editor.open();
}
```

### 3. Hardcoding File Paths

```java
// BAD: Hardcoded paths won't work on all systems
File file = new File("C:\\Users\\alice\\project\\file.txt");

// GOOD: Use FileObject and relative paths
FileObject project = context.getPrimaryFile();
FileObject file = project.getFileObject("src/main/java/MyClass.java");
```

### 4. Not Internationalizing

```java
// BAD: Hardcoded strings
setDisplayName("My Action");

// GOOD: Use Bundle
@Messages("CTL_MyAction=My Action")
setDisplayName(Bundle.CTL_MyAction());
```

## Pro Tips

### 1. Study Existing Plugins

Learn by reading other plugins' source code:

```bash
# NetBeans IDE is open source!
git clone https://github.com/apache/netbeans.git
cd netbeans
# Explore modules in java/, ide/, platform/
```

### 2. Use Code Templates

NetBeans IDE has templates for common plugin tasks:

- **New → Action**: Create an action
- **New → Window**: Create a TopComponent
- **New → File Type**: Register a MIME type

### 3. Enable Development Logging

```java
// In your plugin
private static final Logger LOG = Logger.getLogger(MyPlugin.class.getName());

LOG.log(Level.FINE, "Debug info");
LOG.log(Level.INFO, "User info");
LOG.log(Level.WARNING, "Warning");
LOG.log(Level.SEVERE, "Error", exception);

// In IDE: View → IDE Log to see messages
```

### 4. Use Annotations

NetBeans Platform uses annotations heavily:

```java
// Register a service provider
@ServiceProvider(service = MyService.class)

// Register an action
@ActionRegistration(displayName = "#CTL_MyAction")

// Register a MIME resolver
@MIMEResolver.Registration(displayName = "My Files", resource = "resolver.xml")
```

## Further Reading

- **NetBeans Plugin Development**: https://netbeans.apache.org/tutorial/main/kb/docs/platform/
  Official tutorials

- **NetBeans API List**: https://bits.netbeans.org/dev/javadoc/
  Complete API documentation

- **Plugin Portal**: http://plugins.netbeans.org/
  Browse existing plugins for inspiration

- **NetBeans Platform Book**: https://leanpub.com/nbp4beginners
  Comprehensive guide to platform development

## Summary

In this chapter, you learned:

- **What plugins are**: Extending the IDE without modifying source code
- **Platform vs. plugins**: Standalone apps vs. IDE extensions
- **IDE architecture**: Layers of APIs (Platform → IDE → Your Plugin)
- **First plugin**: Created "Hello IDE" action
- **IDE structure**: Main window areas and entry points
- **Distribution**: Creating NBM files and publishing
- **Real examples**: File types, actions, output window, status bar
- **Best practices**: Using existing APIs, error handling, testing

Plugin development opens up endless possibilities. You can add support for new languages, integrate with external tools, automate workflows, and customize the IDE to match your team's needs.

Think of the IDE as a city: the platform is the infrastructure (roads, electricity), the IDE APIs are the buildings (houses, shops), and your plugin is the business you open in town!

## Up Next

In **Chapter 34: Editor Integration**, we'll dive into the Editor API—syntax highlighting, code completion, error hints, and all the features that make code editing powerful!

---

**Navigation:**
- [Previous: Chapter 32 - Options and Settings](../part2-netbeans-platform/chapter-32-options-settings.md)
- [Next: Chapter 34 - Editor Integration](chapter-34-editor-integration.md)
- [Back to README](../../README.md)
