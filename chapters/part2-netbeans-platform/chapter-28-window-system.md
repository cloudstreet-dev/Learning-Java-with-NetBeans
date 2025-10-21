# Chapter 28: Window System - Building Professional Multi-Window UIs

> "The Window System is what makes your NetBeans Platform application look and feel like a professional IDE. It's not just windows—it's a complete windowing framework." - Geertjan Wielenga

Welcome to Chapter 28! Now that you understand modules and Lookup, it's time to build the user interface. The NetBeans Platform's Window System is what gives your application that professional, IDE-like feel with dockable windows, tabs, and sophisticated layout management.

In this chapter, we'll explore:
- What the Window System is and why it's powerful
- TopComponents: The building blocks of windows
- Modes: Where windows live
- Window lifecycle and persistence
- Creating and managing windows
- Window groups and layouts
- Multi-document interfaces
- Building professional UIs

## 28.1 What Is the Window System?

The **Window System** is the NetBeans Platform's framework for managing application windows. It provides:

- **Dockable windows**: Drag windows anywhere, dock them, undock them
- **Tabbed interface**: Multiple windows in tabs
- **Maximization**: Maximize windows within the application
- **Persistence**: Window positions saved across sessions
- **Keyboard navigation**: Alt+Tab between windows
- **Window management menus**: Built-in "Window" menu
- **Layout management**: Save and restore window layouts

Think of it as the difference between:
- **Basic Swing**: You manually create JFrames, position them, manage them
- **Window System**: You create TopComponents, and the system handles everything else

### What You Get for Free

```java
// Without Window System: Manual window management
JFrame frame = new JFrame("My Window");
frame.setSize(800, 600);
frame.setLocation(100, 100);
frame.setDefaultCloseOperation(JFrame.DISPOSE_ON_CLOSE);
// Save position on close? You write that code.
// Dock to other windows? Not happening.
// Tabs? Implement it yourself.

// With Window System: Automatic everything
@TopComponent.Registration(mode = "editor", openAtStartup = true)
public class MyTopComponent extends TopComponent {
    // That's it! Docking, tabs, persistence—all handled.
}
```

## 28.2 TopComponents: The Building Blocks

A **TopComponent** is a window in your application. It's a `JPanel` with superpowers.

### Creating a TopComponent

**File → New → Window** (in NetBeans IDE)

Or manually:

```java
package com.example.myapp;

import org.openide.windows.TopComponent;
import org.netbeans.api.settings.ConvertAsProperties;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.util.NbBundle.Messages;

import javax.swing.*;
import java.awt.*;

@ConvertAsProperties(
    dtd = "-//com.example.myapp//MyWindow//EN",
    autostore = false
)
@TopComponent.Description(
    preferredID = "MyWindowTopComponent",
    iconBase = "com/example/myapp/icon.png",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(
    mode = "editor",
    openAtStartup = true
)
@ActionID(
    category = "Window",
    id = "com.example.myapp.MyWindowTopComponent"
)
@ActionReference(
    path = "Menu/Window",
    position = 100
)
@TopComponent.OpenActionRegistration(
    displayName = "#CTL_MyWindowAction",
    preferredID = "MyWindowTopComponent"
)
@Messages({
    "CTL_MyWindowAction=My Window",
    "CTL_MyWindowTopComponent=My Window",
    "HINT_MyWindowTopComponent=This is a My Window window"
})
public final class MyWindowTopComponent extends TopComponent {

    public MyWindowTopComponent() {
        initComponents();
        setName(Bundle.CTL_MyWindowTopComponent());
        setToolTipText(Bundle.HINT_MyWindowTopComponent());
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Add your UI components
        JLabel label = new JLabel("Hello, Window System!", JLabel.CENTER);
        label.setFont(label.getFont().deriveFont(24f));
        add(label, BorderLayout.CENTER);
    }

    // Lifecycle methods
    @Override
    public void componentOpened() {
        // Called when window is opened
        System.out.println("MyWindow opened");
    }

    @Override
    public void componentClosed() {
        // Called when window is closed
        System.out.println("MyWindow closed");
    }

    // Persistence
    @Override
    public void writeProperties(java.util.Properties p) {
        super.writeProperties(p);
        // Save custom properties
        p.setProperty("version", "1.0");
    }

    @Override
    public void readProperties(java.util.Properties p) {
        super.readProperties(p);
        // Restore custom properties
        String version = p.getProperty("version");
    }
}
```

Let's break down the annotations:

### @TopComponent.Description

```java
@TopComponent.Description(
    preferredID = "MyWindowTopComponent",    // Unique ID
    iconBase = "com/example/myapp/icon.png", // Icon path
    persistenceType = TopComponent.PERSISTENCE_ALWAYS  // Persistence behavior
)
```

**Persistence types:**
- `PERSISTENCE_ALWAYS`: Always save/restore (default)
- `PERSISTENCE_ONLY_OPENED`: Save/restore only if opened
- `PERSISTENCE_NEVER`: Never save/restore

### @TopComponent.Registration

```java
@TopComponent.Registration(
    mode = "editor",        // Which mode (area) to open in
    openAtStartup = true   // Open when application starts
)
```

**Common modes:**
- `"editor"`: Center area (main workspace)
- `"output"`: Bottom area (like output/console)
- `"explorer"`: Left area (like project tree)
- `"properties"`: Right area (like property sheets)

### @ActionReference

```java
@ActionReference(
    path = "Menu/Window",  // Add to Window menu
    position = 100         // Position in menu
)
```

This automatically creates a menu item to open the window.

## 28.3 Understanding Modes

**Modes** are areas where TopComponents can be placed. Think of them as containers.

### Built-in Modes

```
┌─────────────────────────────────────────────────┐
│              Menu Bar (File, Edit, etc.)        │
├───────────┬─────────────────────┬───────────────┤
│           │                     │               │
│           │                     │               │
│ explorer  │      editor         │  properties   │  ← Modes
│  (left)   │     (center)        │   (right)     │
│           │                     │               │
│           │                     │               │
├───────────┴─────────────────────┴───────────────┤
│                output                            │  ← Mode
│               (bottom)                           │
├──────────────────────────────────────────────────┤
│            Status Bar                            │
└──────────────────────────────────────────────────┘
```

### Custom Modes

You can create custom modes:

```xml
<!-- In layer.xml -->
<filesystem>
    <folder name="Modes">
        <folder name="mymode">
            <file name="properties.xml" url="myModeProperties.xml"/>
        </folder>
    </folder>
</filesystem>
```

```xml
<!-- myModeProperties.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mode PUBLIC "-//NetBeans//DTD Mode Properties 2.4//EN"
    "http://www.netbeans.org/dtds/mode-properties2_4.dtd">
<mode version="2.4">
    <name unique="mymode" />
    <kind type="view" />
    <state type="joined" />
    <constraints>
        <path orientation="horizontal" number="20" weight="0.3"/>
        <path orientation="vertical" number="0" weight="0.7"/>
    </constraints>
    <relative-bounds x="0" y="0" width="200" height="400" />
</mode>
```

But usually, the built-in modes are sufficient.

## 28.4 Window Lifecycle

TopComponents have a well-defined lifecycle:

```
┌──────────┐
│ Created  │ ← Constructor called
└──────────┘
     ↓
┌──────────┐
│  Opened  │ ← componentOpened() called
└──────────┘
     ↓
┌──────────┐
│Activated │ ← componentActivated() called (window gets focus)
└──────────┘
     ↓
┌────────────┐
│Deactivated │ ← componentDeactivated() called (window loses focus)
└────────────┘
     ↓
┌──────────┐
│  Closed  │ ← componentClosed() called
└──────────┘
```

### Lifecycle Hooks

```java
public class MyTopComponent extends TopComponent {

    @Override
    protected void componentOpened() {
        // Window is opening
        System.out.println("Opening window");

        // Good time to:
        // - Load data (but do it on background thread!)
        // - Start timers
        // - Register listeners

        // IMPORTANT: componentOpened() is called on EDT
        // Load data on background thread to avoid blocking UI
        RequestProcessor.getDefault().post(() -> {
            // Load data here (database, file, network, etc.)
            List<String> data = loadDataFromSource();

            // Update UI on EDT
            SwingUtilities.invokeLater(() -> {
                // Safe to update UI components here
                dataListModel.clear();
                dataListModel.addAll(data);
            });
        });
    }

    @Override
    protected void componentClosed() {
        // Window is closing
        System.out.println("Closing window");

        // Good time to:
        // - Save data
        // - Stop timers
        // - Unregister listeners
    }

    @Override
    protected void componentActivated() {
        // Window gained focus
        System.out.println("Window activated");

        // Good time to:
        // - Update UI with latest data
        // - Set focus to input field
    }

    @Override
    protected void componentDeactivated() {
        // Window lost focus
        System.out.println("Window deactivated");
    }

    @Override
    protected void componentShowing() {
        // Window is being shown (made visible)
        System.out.println("Window showing");
    }

    @Override
    protected void componentHidden() {
        // Window is being hidden
        System.out.println("Window hidden");
    }

    @Override
    public boolean canClose() {
        // Return false to prevent window from closing
        if (hasUnsavedChanges()) {
            int result = JOptionPane.showConfirmDialog(
                this,
                "You have unsaved changes. Close anyway?",
                "Confirm Close",
                JOptionPane.YES_NO_OPTION
            );
            return result == JOptionPane.YES_OPTION;
        }
        return true;
    }

    private boolean hasUnsavedChanges() {
        // Check if there are unsaved changes
        return false;
    }
}
```

## 28.5 Opening and Closing Windows Programmatically

### Opening a Window

```java
// Method 1: Find by ID
TopComponent tc = WindowManager.getDefault().findTopComponent("MyWindowTopComponent");
if (tc != null) {
    tc.open();
    tc.requestActive();  // Also give it focus
}

// Method 2: Create new instance (if allowed)
MyTopComponent tc = new MyTopComponent();
tc.open();
tc.requestActive();
```

### Closing a Window

```java
TopComponent tc = WindowManager.getDefault().findTopComponent("MyWindowTopComponent");
if (tc != null) {
    tc.close();
}
```

### Checking if Window is Open

```java
TopComponent tc = WindowManager.getDefault().findTopComponent("MyWindowTopComponent");
if (tc != null && tc.isOpened()) {
    System.out.println("Window is open");
}
```

## 28.6 Window Persistence

The Window System automatically saves:
- Which windows are open
- Window positions and sizes
- Which window is active
- Tab order

### Custom Persistence

Save/restore custom state:

```java
@Override
public void writeProperties(java.util.Properties p) {
    super.writeProperties(p);

    // Save custom properties
    p.setProperty("currentFile", currentFile.getAbsolutePath());
    p.setProperty("scrollPosition", String.valueOf(scrollPane.getVerticalScrollBar().getValue()));
}

@Override
public void readProperties(java.util.Properties p) {
    super.readProperties(p);

    // Restore custom properties
    String filePath = p.getProperty("currentFile");
    if (filePath != null) {
        currentFile = new File(filePath);
        loadFile(currentFile);
    }

    String scrollPos = p.getProperty("scrollPosition");
    if (scrollPos != null) {
        try {
            int pos = Integer.parseInt(scrollPos);
            SwingUtilities.invokeLater(() ->
                scrollPane.getVerticalScrollBar().setValue(pos)
            );
        } catch (NumberFormatException e) {
            // Ignore
        }
    }
}
```

### ExternalizeAsProperties

For more complex persistence, use `@ConvertAsProperties`:

```java
@ConvertAsProperties(
    dtd = "-//com.example.myapp//MyWindow//EN",
    autostore = false
)
public class MyTopComponent extends TopComponent {

    private String data;

    void writeProperties(java.util.Properties p) {
        p.setProperty("data", data);
    }

    void readProperties(java.util.Properties p) {
        data = p.getProperty("data");
    }
}
```

## 28.7 Multi-Document Interface (MDI)

One common pattern is a multi-document interface where you can open multiple documents in tabs.

### Document TopComponent

```java
package com.example.myapp;

import org.openide.windows.TopComponent;
import javax.swing.*;
import java.awt.*;
import java.io.File;

public class DocumentTopComponent extends TopComponent {

    private final File file;
    private final JTextArea textArea;
    private boolean modified = false;

    public DocumentTopComponent(File file) {
        this.file = file;

        setLayout(new BorderLayout());

        textArea = new JTextArea();
        textArea.setFont(new Font("Monospaced", Font.PLAIN, 14));

        textArea.getDocument().addDocumentListener(new javax.swing.event.DocumentListener() {
            public void insertUpdate(javax.swing.event.DocumentEvent e) { setModified(true); }
            public void removeUpdate(javax.swing.event.DocumentEvent e) { setModified(true); }
            public void changedUpdate(javax.swing.event.DocumentEvent e) { setModified(true); }
        });

        add(new JScrollPane(textArea), BorderLayout.CENTER);

        // Set display name
        updateDisplayName();

        // Load file content
        loadFile();
    }

    private void loadFile() {
        // CRITICAL: Perform file I/O on background thread to avoid blocking EDT
        RequestProcessor.getDefault().post(() -> {
            try {
                String content = new String(java.nio.file.Files.readAllBytes(file.toPath()),
                                           java.nio.charset.StandardCharsets.UTF_8);

                // Update UI on EDT
                SwingUtilities.invokeLater(() -> {
                    textArea.setText(content);
                    setModified(false);
                });
            } catch (Exception e) {
                // Show error dialog on EDT
                SwingUtilities.invokeLater(() -> {
                    JOptionPane.showMessageDialog(this, "Error loading file: " + e.getMessage());
                });
            }
        });
    }

    public void saveFile() {
        // CRITICAL: Perform file I/O on background thread to avoid blocking EDT
        final String content = textArea.getText();

        RequestProcessor.getDefault().post(() -> {
            try {
                java.nio.file.Files.write(file.toPath(),
                                         content.getBytes(java.nio.charset.StandardCharsets.UTF_8));

                // Update UI on EDT
                SwingUtilities.invokeLater(() -> {
                    setModified(false);
                });
            } catch (Exception e) {
                // Show error dialog on EDT
                SwingUtilities.invokeLater(() -> {
                    JOptionPane.showMessageDialog(this, "Error saving file: " + e.getMessage());
                });
            }
        });
    }

    private void setModified(boolean modified) {
        this.modified = modified;
        updateDisplayName();
    }

    private void updateDisplayName() {
        String name = file.getName();
        if (modified) {
            name = "*" + name;
        }
        setDisplayName(name);
        setToolTipText(file.getAbsolutePath());
    }

    @Override
    public boolean canClose() {
        if (modified) {
            int result = JOptionPane.showConfirmDialog(
                this,
                "File has unsaved changes. Save before closing?",
                "Unsaved Changes",
                JOptionPane.YES_NO_CANCEL_OPTION
            );

            if (result == JOptionPane.YES_OPTION) {
                saveFile();
                return true;
            } else if (result == JOptionPane.NO_OPTION) {
                return true;
            } else {
                return false;  // Cancel
            }
        }
        return true;
    }

    @Override
    protected void componentClosed() {
        // Clean up resources
    }

    public File getFile() {
        return file;
    }

    public boolean isModified() {
        return modified;
    }
}
```

### Opening Documents

```java
public class DocumentManager {

    public static void openDocument(File file) {
        // Check if already open
        for (TopComponent tc : TopComponent.getRegistry().getOpened()) {
            if (tc instanceof DocumentTopComponent) {
                DocumentTopComponent doc = (DocumentTopComponent) tc;
                if (doc.getFile().equals(file)) {
                    // Already open, just activate
                    doc.requestActive();
                    return;
                }
            }
        }

        // Not open, create new
        DocumentTopComponent doc = new DocumentTopComponent(file);
        doc.open();
        doc.requestActive();
    }

    public static void saveAll() {
        for (TopComponent tc : TopComponent.getRegistry().getOpened()) {
            if (tc instanceof DocumentTopComponent) {
                DocumentTopComponent doc = (DocumentTopComponent) tc;
                if (doc.isModified()) {
                    doc.saveFile();
                }
            }
        }
    }

    public static void closeAll() {
        for (TopComponent tc : TopComponent.getRegistry().getOpened()) {
            if (tc instanceof DocumentTopComponent) {
                tc.close();
            }
        }
    }
}
```

### Save All Action

```java
@ActionID(category = "File", id = "com.example.myapp.SaveAllAction")
@ActionRegistration(displayName = "#CTL_SaveAllAction")
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 150),
    @ActionReference(path = "Shortcuts", name = "DS-S")  // Ctrl+Shift+S
})
@Messages("CTL_SaveAllAction=Save All")
public class SaveAllAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        DocumentManager.saveAll();
    }
}
```

## 28.8 TopComponent Registry

The `TopComponent.getRegistry()` provides access to all TopComponents:

```java
// Get all opened TopComponents
Set<TopComponent> opened = TopComponent.getRegistry().getOpened();

// Get currently activated TopComponent
TopComponent active = TopComponent.getRegistry().getActivated();

// IMPORTANT: Store listener as field and remove it to prevent memory leaks!
PropertyChangeListener registryListener = evt -> {
    if (TopComponent.Registry.PROP_ACTIVATED.equals(evt.getPropertyName())) {
        TopComponent tc = (TopComponent) evt.getNewValue();
        System.out.println("Activated: " + tc.getDisplayName());
    }
};
TopComponent.getRegistry().addPropertyChangeListener(registryListener);

// Remember to remove in componentClosed():
// TopComponent.getRegistry().removePropertyChangeListener(registryListener);
```

### Common Registry Properties with Proper Cleanup

```java
// PROP_ACTIVATED: Active TopComponent changed
// PROP_OPENED: Set of opened TopComponents changed
// PROP_TC_CLOSED: A TopComponent was closed
// PROP_TC_OPENED: A TopComponent was opened

public class MonitoringTopComponent extends TopComponent {

    private PropertyChangeListener registryListener;

    @Override
    protected void componentOpened() {
        // Create and store listener reference
        registryListener = evt -> {
            switch (evt.getPropertyName()) {
                case TopComponent.Registry.PROP_ACTIVATED:
                    handleActivation((TopComponent) evt.getNewValue());
                    break;

                case TopComponent.Registry.PROP_TC_OPENED:
                    handleOpened((TopComponent) evt.getNewValue());
                    break;

                case TopComponent.Registry.PROP_TC_CLOSED:
                    handleClosed((TopComponent) evt.getNewValue());
                    break;
            }
        };

        // Add listener to registry
        TopComponent.getRegistry().addPropertyChangeListener(registryListener);
    }

    @Override
    protected void componentClosed() {
        // CRITICAL: Remove listener to prevent memory leak!
        if (registryListener != null) {
            TopComponent.getRegistry().removePropertyChangeListener(registryListener);
            registryListener = null;
        }
    }
}
```

## 28.9 Window Groups

Window Groups allow you to save and restore entire window layouts.

### Creating a Window Group

```xml
<!-- In layer.xml -->
<filesystem>
    <folder name="Windows2">
        <folder name="Groups">
            <folder name="MyLayout">
                <attr name="position" intvalue="100"/>
            </folder>
        </folder>
    </folder>
</filesystem>
```

### Switching Window Groups

```java
WindowManager wm = WindowManager.getDefault();

// Save current layout
wm.getCurrentGroup();

// Switch to a different layout
// (Not commonly used in custom applications)
```

## 28.10 Mini-Project: Text Editor with Multiple Documents

Let's build a simple text editor that demonstrates the Window System.

### Step 1: Document TopComponent (Enhanced)

```java
package com.example.editor;

import org.openide.util.Lookup;
import org.openide.windows.TopComponent;

import javax.swing.*;
import javax.swing.undo.UndoManager;
import java.awt.*;
import java.io.File;
import java.nio.file.Files;

public class EditorTopComponent extends TopComponent {

    private final File file;
    private final JTextArea textArea;
    private final UndoManager undoManager;
    private boolean modified = false;

    public EditorTopComponent(File file) {
        this.file = file;

        setLayout(new BorderLayout());

        // Create text area
        textArea = new JTextArea();
        textArea.setFont(new Font("Monospaced", Font.PLAIN, 14));
        textArea.setTabSize(4);

        // Set up undo manager
        undoManager = new UndoManager();
        textArea.getDocument().addUndoableEditListener(undoManager);

        // Listen for modifications
        textArea.getDocument().addDocumentListener(new javax.swing.event.DocumentListener() {
            public void insertUpdate(javax.swing.event.DocumentEvent e) { markModified(); }
            public void removeUpdate(javax.swing.event.DocumentEvent e) { markModified(); }
            public void changedUpdate(javax.swing.event.DocumentEvent e) { }
        });

        // Add scroll pane
        JScrollPane scrollPane = new JScrollPane(textArea);
        add(scrollPane, BorderLayout.CENTER);

        // Status bar
        JPanel statusBar = new JPanel(new FlowLayout(FlowLayout.LEFT));
        JLabel statusLabel = new JLabel("Ready");
        statusBar.add(statusLabel);
        add(statusBar, BorderLayout.SOUTH);

        // Update text area events to update status
        textArea.addCaretListener(e -> {
            try {
                int line = textArea.getLineOfOffset(e.getDot()) + 1;
                int col = e.getDot() - textArea.getLineStartOffset(line - 1) + 1;
                statusLabel.setText("Line " + line + ", Column " + col);
            } catch (Exception ex) {
                // Ignore
            }
        });

        // Set display name
        updateDisplayName();

        // Load file
        loadFile();
    }

    private void loadFile() {
        try {
            String content = new String(Files.readAllBytes(file.toPath()));
            textArea.setText(content);
            textArea.setCaretPosition(0);
            setModified(false);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(
                this,
                "Error loading file: " + e.getMessage(),
                "Load Error",
                JOptionPane.ERROR_MESSAGE
            );
        }
    }

    public void saveFile() {
        try {
            Files.write(file.toPath(), textArea.getText().getBytes());
            setModified(false);
            JOptionPane.showMessageDialog(
                this,
                "File saved successfully",
                "Save",
                JOptionPane.INFORMATION_MESSAGE
            );
        } catch (Exception e) {
            JOptionPane.showMessageDialog(
                this,
                "Error saving file: " + e.getMessage(),
                "Save Error",
                JOptionPane.ERROR_MESSAGE
            );
        }
    }

    private void markModified() {
        if (!modified) {
            setModified(true);
        }
    }

    private void setModified(boolean modified) {
        this.modified = modified;
        updateDisplayName();
    }

    private void updateDisplayName() {
        String name = file.getName();
        if (modified) {
            name = "*" + name;
        }
        setDisplayName(name);
        setToolTipText(file.getAbsolutePath());
    }

    @Override
    public boolean canClose() {
        if (modified) {
            int result = JOptionPane.showConfirmDialog(
                this,
                "Save changes to " + file.getName() + "?",
                "Unsaved Changes",
                JOptionPane.YES_NO_CANCEL_OPTION
            );

            if (result == JOptionPane.YES_OPTION) {
                saveFile();
                return !modified;  // Only close if save succeeded
            } else if (result == JOptionPane.NO_OPTION) {
                return true;
            } else {
                return false;  // Cancel
            }
        }
        return true;
    }

    @Override
    protected void componentOpened() {
        // Window opened
    }

    @Override
    protected void componentClosed() {
        // Clean up
    }

    public File getFile() {
        return file;
    }

    public boolean isModified() {
        return modified;
    }

    public void undo() {
        if (undoManager.canUndo()) {
            undoManager.undo();
        }
    }

    public void redo() {
        if (undoManager.canRedo()) {
            undoManager.redo();
        }
    }

    public boolean canUndo() {
        return undoManager.canUndo();
    }

    public boolean canRedo() {
        return undoManager.canRedo();
    }

    public JTextArea getTextArea() {
        return textArea;
    }
}
```

### Step 2: Open File Action

```java
package com.example.editor;

import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

import javax.swing.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.File;

@ActionID(category = "File", id = "com.example.editor.OpenFileAction")
@ActionRegistration(displayName = "#CTL_OpenFileAction")
@ActionReference(path = "Menu/File", position = 10)
@Messages("CTL_OpenFileAction=Open File...")
public class OpenFileAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        JFileChooser chooser = new JFileChooser();
        chooser.setDialogTitle("Open File");

        int result = chooser.showOpenDialog(null);

        if (result == JFileChooser.APPROVE_OPTION) {
            File file = chooser.getSelectedFile();
            openFile(file);
        }
    }

    public static void openFile(File file) {
        // Check if already open
        for (TopComponent tc : TopComponent.getRegistry().getOpened()) {
            if (tc instanceof EditorTopComponent) {
                EditorTopComponent editor = (EditorTopComponent) tc;
                if (editor.getFile().equals(file)) {
                    editor.requestActive();
                    return;
                }
            }
        }

        // Open new editor
        EditorTopComponent editor = new EditorTopComponent(file);
        editor.open();
        editor.requestActive();
    }
}
```

### Step 3: Save File Action

```java
@ActionID(category = "File", id = "com.example.editor.SaveFileAction")
@ActionRegistration(displayName = "#CTL_SaveFileAction")
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 20),
    @ActionReference(path = "Shortcuts", name = "D-S")
})
@Messages("CTL_SaveFileAction=Save")
public class SaveFileAction implements ActionListener {

    private final EditorTopComponent context;

    public SaveFileAction(EditorTopComponent context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        context.saveFile();
    }
}
```

### Step 4: Close All Action

```java
@ActionID(category = "File", id = "com.example.editor.CloseAllAction")
@ActionRegistration(displayName = "#CTL_CloseAllAction")
@ActionReference(path = "Menu/File", position = 100)
@Messages("CTL_CloseAllAction=Close All")
public class CloseAllAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        Set<TopComponent> toClose = new HashSet<>();

        for (TopComponent tc : TopComponent.getRegistry().getOpened()) {
            if (tc instanceof EditorTopComponent) {
                toClose.add(tc);
            }
        }

        for (TopComponent tc : toClose) {
            if (tc.canClose()) {
                tc.close();
            }
        }
    }
}
```

Now you have a functional text editor with multiple document support!

## Common Pitfalls

### 1. Forgetting Persistence Type

```java
// BAD: No persistence type specified
@TopComponent.Description(preferredID = "MyTopComponent")

// GOOD: Explicit persistence
@TopComponent.Description(
    preferredID = "MyTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
```

### 2. Not Checking canClose()

```java
// BAD: Closing without checking
tc.close();

// GOOD: Check first
if (tc.canClose()) {
    tc.close();
}
```

### 3. Blocking the EDT

```java
// BAD: Loading file on EDT
@Override
protected void componentOpened() {
    loadLargeFile();  // Blocks UI!
}

// GOOD: Load in background
@Override
protected void componentOpened() {
    RequestProcessor.getDefault().post(() -> {
        loadLargeFile();
        SwingUtilities.invokeLater(() -> updateUI());
    });
}
```

### 4. Not Cleaning Up Listeners

```java
@Override
protected void componentClosed() {
    // Clean up listeners, timers, etc.
    eventBus.unregister(this);
    timer.stop();
}
```

## Pro Tips

### 1. Use Multiview for Complex Windows

For windows with multiple tabs/views, use the Multiview API (covered in a later chapter).

### 2. Save Window State in Background

```java
@Override
public void writeProperties(java.util.Properties p) {
    super.writeProperties(p);

    // Don't do expensive operations here
    // Just save simple properties
    p.setProperty("simpleValue", value);
}
```

### 3. Use requestActive() to Give Focus

```java
// Open and activate
tc.open();
tc.requestActive();  // Don't forget this!
```

### 4. Implement Lookup.Provider

Make your TopComponent provide objects via Lookup (for context-sensitive actions):

```java
public class MyTopComponent extends TopComponent implements Lookup.Provider {
    private final InstanceContent content = new InstanceContent();
    private final Lookup lookup = new AbstractLookup(content);

    public MyTopComponent() {
        associateLookup(lookup);
        content.add(new MyObject());
    }

    @Override
    public Lookup getLookup() {
        return lookup;
    }
}
```

## Further Reading

- **Window System API**: https://bits.netbeans.org/dev/javadoc/org-openide-windows/overview-summary.html
  Complete API documentation

- **Window System Tutorial**: https://netbeans.apache.org/tutorials/nbm-google.html
  Building an application with the Window System

- **TopComponent Lifecycle**: https://netbeans.apache.org/wiki/DevFaqWindowsTopComponent
  FAQ about TopComponent lifecycle

## Summary

In this chapter, you learned:

- **What the Window System is**: Framework for managing dockable, tabbed windows
- **TopComponents**: The building blocks of windows
- **Modes**: Areas where windows live (editor, output, explorer, properties)
- **Window lifecycle**: componentOpened(), componentClosed(), componentActivated(), etc.
- **Persistence**: Automatic saving/restoring of window state
- **Multi-document interface**: Opening multiple documents in tabs
- **TopComponent Registry**: Tracking all opened windows
- **Mini-project**: Built a text editor with multiple document support

The Window System is what makes your application look and feel professional. Users expect dockable windows, tabs, and persistent layouts—the Window System gives you all of that for free.

Think of the Window System as your stage: TopComponents are the actors, modes are the stage areas, and the WindowManager is the director orchestrating everything!

## Up Next

In **Chapter 29: Actions Framework**, we'll explore the Actions API—how to create menu items, toolbar buttons, keyboard shortcuts, and context-sensitive actions that tie into the Window System!

---

**Navigation:**
- [Previous: Chapter 27 - Lookup and Services](chapter-27-lookup-services.md)
- [Next: Chapter 29 - Actions Framework](chapter-29-actions-framework.md)
- [Back to README](../../README.md)
