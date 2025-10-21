# Chapter 29: Actions Framework - Making Things Happen

> "Actions are the verbs of your application. They're what users do: Open, Save, Delete, Run, Deploy. The Actions Framework lets you define them once and use them everywhere." - NetBeans Platform Documentation

Welcome to Chapter 29! You've built windows, now it's time to make them **do** something. The Actions Framework is how users interact with your application—through menu items, toolbar buttons, keyboard shortcuts, and context menus.

In this chapter, we'll explore:
- What actions are and why they're powerful
- Creating always-enabled actions
- Creating context-sensitive actions
- Keyboard shortcuts and mnemonics
- Toolbar buttons and icons
- Action groups and separators
- Enabling/disabling actions dynamically
- Building professional action-based UIs

## 29.1 What Is an Action?

An **Action** in the NetBeans Platform is a reusable command that can be triggered from multiple places:

- **Menu items**: File → Save
- **Toolbar buttons**: Click the save icon
- **Keyboard shortcuts**: Ctrl+S
- **Context menus**: Right-click → Delete
- **Programmatically**: Call the action from code

The beauty? You define the action **once**, and it appears in all these places automatically.

### The Problem Actions Solve

Without the Actions Framework:

```java
// Menu item
JMenuItem saveMenuItem = new JMenuItem("Save");
saveMenuItem.addActionListener(e -> save());

// Toolbar button
JButton saveButton = new JButton(new ImageIcon("save.png"));
saveButton.addActionListener(e -> save());

// Keyboard shortcut
getRootPane().registerKeyboardAction(
    e -> save(),
    KeyStroke.getKeyStroke(KeyEvent.VK_S, InputEvent.CTRL_DOWN_MASK),
    JComponent.WHEN_IN_FOCUSED_WINDOW
);

// Now you have THREE places that can get out of sync!
```

With the Actions Framework:

```java
@ActionID(category = "File", id = "com.example.SaveAction")
@ActionRegistration(displayName = "#CTL_SaveAction")
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 100),
    @ActionReference(path = "Toolbars/File", position = 100),
    @ActionReference(path = "Shortcuts", name = "D-S")  // Ctrl+S
})
@Messages("CTL_SaveAction=Save")
public class SaveAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        save();
    }
}
```

One definition, everywhere!

## 29.2 Creating Actions

The easiest way to create an action is using the wizard: **File → New → Action**.

### Wizard Steps

1. **Action Type**:
   - Always Enabled
   - Conditionally Enabled (context-sensitive)
   - Callback

2. **GUI Registration**:
   - Category (File, Edit, View, etc.)
   - Menu placement
   - Toolbar placement
   - Keyboard shortcut

3. **Name and Location**:
   - Class name
   - Package
   - Display name

### Manual Creation: Always-Enabled Action

```java
package com.example.myapp;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionReferences;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

@ActionID(
    category = "File",
    id = "com.example.myapp.MyAction"
)
@ActionRegistration(
    displayName = "#CTL_MyAction",
    iconBase = "com/example/myapp/icon.png"
)
@ActionReferences({
    @ActionReference(path = "Menu/File", position = 100),
    @ActionReference(path = "Toolbars/File", position = 100),
    @ActionReference(path = "Shortcuts", name = "D-M")  // Ctrl+M
})
@Messages("CTL_MyAction=My Action")
public final class MyAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Action logic here
        System.out.println("My Action executed!");
    }
}
```

Let's break down the annotations:

### @ActionID

```java
@ActionID(
    category = "File",              // Category for organization
    id = "com.example.myapp.MyAction"  // Unique ID
)
```

The `category` groups related actions together. Common categories:
- `File`: File operations
- `Edit`: Editing operations (cut, copy, paste, etc.)
- `View`: View options
- `Tools`: Tool operations
- `Help`: Help actions

### @ActionRegistration

```java
@ActionRegistration(
    displayName = "#CTL_MyAction",           // Display name (from Bundle)
    iconBase = "com/example/myapp/icon.png", // Icon (optional)
    lazy = true                               // Lazy instantiation (default)
)
```

- `displayName`: The text shown in menus (use `#KEY` for i18n)
- `iconBase`: Path to icon file (16x16 PNG recommended)
- `lazy`: If `true`, action is created only when needed (more efficient)

### @ActionReference

```java
@ActionReference(
    path = "Menu/File",      // Where to place the action
    position = 100,          // Position within that location
    separatorBefore = 50,    // Add separator before this position
    separatorAfter = 150     // Add separator after this position
)
```

**Common paths:**

Menus:
- `"Menu/File"`: File menu
- `"Menu/Edit"`: Edit menu
- `"Menu/View"`: View menu
- `"Menu/Tools"`: Tools menu
- `"Menu/Window"`: Window menu
- `"Menu/Help"`: Help menu

Toolbars:
- `"Toolbars/File"`: File toolbar
- `"Toolbars/Edit"`: Edit toolbar
- `"Toolbars/View"`: View toolbar

Shortcuts:
- `"Shortcuts"`: Keyboard shortcuts

Context menus:
- `"Editors/text/x-java/Popup"`: Java editor context menu
- `"Loaders/text/x-java/Actions"`: Java file actions

## 29.3 Keyboard Shortcuts

Keyboard shortcuts are defined in the `name` attribute:

```java
@ActionReference(path = "Shortcuts", name = "D-S")  // Ctrl+S
```

### Shortcut Format

```
[Modifiers-]Key

Modifiers:
  D  = Ctrl (Command on Mac)
  O  = Alt (Option on Mac)
  S  = Shift
  M  = Meta

Examples:
  D-S         Ctrl+S
  DS-S        Ctrl+Shift+S
  O-ENTER     Alt+Enter
  D-O-L       Ctrl+Alt+L
  F5          F5 (no modifiers)
```

### Common Shortcuts

```java
// File operations
"D-N"         // Ctrl+N (New)
"D-O"         // Ctrl+O (Open)
"D-S"         // Ctrl+S (Save)
"DS-S"        // Ctrl+Shift+S (Save All)
"D-W"         // Ctrl+W (Close)

// Edit operations
"D-Z"         // Ctrl+Z (Undo)
"D-Y"         // Ctrl+Y (Redo)
"D-X"         // Ctrl+X (Cut)
"D-C"         // Ctrl+C (Copy)
"D-V"         // Ctrl+V (Paste)

// Navigation
"D-F"         // Ctrl+F (Find)
"D-G"         // Ctrl+G (Go to line)
"D-TAB"       // Ctrl+Tab (Switch window)

// Function keys
"F1"          // Help
"F5"          // Run
"F9"          // Breakpoint
```

## 29.4 Context-Sensitive Actions

Context-sensitive actions are **enabled only when specific objects are available** in the current context (usually the active window's Lookup).

### Creating a Context-Sensitive Action

Use the wizard and select **"Conditionally Enabled"**, or manually:

```java
package com.example.myapp;

import com.example.myapp.User;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

@ActionID(
    category = "Edit",
    id = "com.example.myapp.DeleteUserAction"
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
        // Action operates on the user from context
        System.out.println("Deleting user: " + user.getName());

        // Actually delete the user
        deleteUser(user);
    }

    private void deleteUser(User user) {
        // Deletion logic
    }
}
```

**How it works:**

1. The action has a constructor that takes `User`
2. The platform looks for `User` in the active window's Lookup
3. If found → action is **enabled** and instance is created with that User
4. If not found → action is **disabled**

### Multiple Object Context

Actions can require multiple objects:

```java
public class MergeUsersAction implements ActionListener {

    private final List<User> users;

    // Requires a list of Users
    public MergeUsersAction(List<User> users) {
        this.users = users;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (users.size() < 2) {
            // Should not happen if setup correctly
            return;
        }

        System.out.println("Merging " + users.size() + " users");
        mergeUsers(users);
    }

    private void mergeUsers(List<User> users) {
        // Merge logic
    }
}
```

### Exact Number of Objects

Require exactly N objects:

```java
// Requires exactly 2 Users
public class CompareUsersAction implements ActionListener {

    private final List<User> users;

    public CompareUsersAction(List<User> users) {
        if (users.size() != 2) {
            throw new IllegalArgumentException("Requires exactly 2 users");
        }
        this.users = users;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        User user1 = users.get(0);
        User user2 = users.get(1);

        System.out.println("Comparing: " + user1.getName() + " vs " + user2.getName());
        compareUsers(user1, user2);
    }

    private void compareUsers(User u1, User u2) {
        // Comparison logic
    }
}
```

## 29.5 Action Callbacks

For complex enabling logic, use the **Callback** pattern.

### Creating a Callback Action

```java
@ActionID(category = "Edit", id = "com.example.myapp.UndoAction")
@ActionRegistration(displayName = "#CTL_UndoAction")
@ActionReferences({
    @ActionReference(path = "Menu/Edit", position = 10),
    @ActionReference(path = "Shortcuts", name = "D-Z")
})
@Messages("CTL_UndoAction=Undo")
public class UndoAction implements ActionListener, ContextAwareAction {

    private final UndoableComponent context;

    public UndoAction(UndoableComponent context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        context.undo();
    }

    @Override
    public Action createContextAwareInstance(Lookup actionContext) {
        // Return a delegate action that updates its enabled state
        return new AbstractAction(Bundle.CTL_UndoAction()) {
            {
                // Listen to context changes and update enabled state
                UndoableComponent comp = actionContext.lookup(UndoableComponent.class);
                if (comp != null && comp instanceof TopComponent) {
                    ((TopComponent) comp).addPropertyChangeListener(evt -> {
                        setEnabled(comp.canUndo());
                    });
                }
                setEnabled(comp != null && comp.canUndo());
            }

            @Override
            public void actionPerformed(ActionEvent e) {
                UndoableComponent comp = actionContext.lookup(UndoableComponent.class);
                if (comp != null && comp.canUndo()) {
                    comp.undo();
                }
            }
        };
    }
}

// Component provides the callback
public interface UndoableComponent {
    void undo();
    boolean canUndo();
}

// TopComponent implements the callback
public class EditorTopComponent extends TopComponent implements UndoableComponent {

    private final UndoManager undoManager = new UndoManager();

    public EditorTopComponent() {
        // Add to Lookup
        InstanceContent content = new InstanceContent();
        associateLookup(new AbstractLookup(content));
        content.add(this);  // Add self as UndoableComponent
    }

    @Override
    public void undo() {
        if (undoManager.canUndo()) {
            undoManager.undo();
        }
    }

    @Override
    public boolean canUndo() {
        return undoManager.canUndo();
    }
}
```

Now the Undo action is:
- **Enabled** only when an `UndoableComponent` is in the context and `canUndo()` returns true
- **Disabled** otherwise

## 29.6 Icons and Visual Appearance

### Setting an Icon

```java
@ActionRegistration(
    displayName = "#CTL_SaveAction",
    iconBase = "com/example/myapp/save.png"
)
```

The icon should be:
- **16x16 pixels** for menu items
- **24x24 pixels** for toolbar buttons (optional separate icon)
- **PNG format** with transparency

### Different Icons for Different States

```java
@ActionRegistration(
    displayName = "#CTL_SaveAction",
    iconBase = "com/example/myapp/save.png"
)
```

For disabled state, the platform automatically creates a grayed-out version.

For custom states, use `putValue`:

```java
public class MyAction extends AbstractAction {

    public MyAction() {
        putValue(NAME, "My Action");
        putValue(SMALL_ICON, new ImageIcon("icon-small.png"));
        putValue(LARGE_ICON_KEY, new ImageIcon("icon-large.png"));
        putValue(SHORT_DESCRIPTION, "Tooltip text");
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // Action logic
    }
}
```

## 29.7 Action Separators and Groups

### Adding Separators

```java
@ActionReference(
    path = "Menu/File",
    position = 100,
    separatorBefore = 50,   // Separator before this action
    separatorAfter = 150    // Separator after this action
)
```

This creates:

```
File
  New         (position 10)
  Open        (position 20)
  -----------  ← separatorBefore = 50
  Save        (position 100)
  Save As     (position 110)
  -----------  ← separatorAfter = 150
  Exit        (position 200)
```

### Position Conventions

Use multiples of 100 for major sections:

```java
// Section 1: New/Open
@ActionReference(path = "Menu/File", position = 100)

// Section 2: Save
@ActionReference(path = "Menu/File", position = 200, separatorBefore = 199)

// Section 3: Print
@ActionReference(path = "Menu/File", position = 300, separatorBefore = 299)

// Section 4: Exit
@ActionReference(path = "Menu/File", position = 1000, separatorBefore = 999)
```

## 29.8 Programmatic Action Execution

### Finding and Executing Actions

```java
// Find action by ID
Action action = FileUtil.getConfigObject(
    "Actions/File/com-example-myapp-SaveAction.instance",
    Action.class
);

if (action != null) {
    action.actionPerformed(new ActionEvent(this, ActionEvent.ACTION_PERFORMED, ""));
}
```

### Creating Action Buttons Manually

```java
// Get action
Action saveAction = ...;  // From above

// Create button
JButton button = new JButton(saveAction);

// Or toolbar button
JButton toolbarButton = new JButton(saveAction);
toolbarButton.setHideActionText(true);  // Show only icon
```

## 29.9 Dynamic Actions

Sometimes you need actions that change dynamically.

### Presenter.Toolbar

For custom toolbar presentation:

```java
@ActionID(category = "View", id = "com.example.myapp.ZoomAction")
@ActionRegistration(displayName = "#CTL_ZoomAction", lazy = false)
@ActionReference(path = "Toolbars/View", position = 100)
@Messages("CTL_ZoomAction=Zoom")
public class ZoomAction extends AbstractAction implements Presenter.Toolbar {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Not used when Presenter.Toolbar is implemented
    }

    @Override
    public Component getToolbarPresenter() {
        // Return custom component
        JPanel panel = new JPanel(new FlowLayout(FlowLayout.LEFT, 2, 0));

        JButton zoomIn = new JButton("+");
        zoomIn.addActionListener(e -> zoomIn());

        JButton zoomOut = new JButton("-");
        zoomOut.addActionListener(e -> zoomOut());

        JComboBox<String> zoomCombo = new JComboBox<>(
            new String[]{"50%", "75%", "100%", "125%", "150%", "200%"}
        );
        zoomCombo.setSelectedItem("100%");
        zoomCombo.addActionListener(e -> {
            String zoom = (String) zoomCombo.getSelectedItem();
            setZoom(zoom);
        });

        panel.add(zoomOut);
        panel.add(zoomCombo);
        panel.add(zoomIn);

        return panel;
    }

    private void zoomIn() {
        System.out.println("Zoom in");
    }

    private void zoomOut() {
        System.out.println("Zoom out");
    }

    private void setZoom(String zoom) {
        System.out.println("Set zoom: " + zoom);
    }
}
```

### Presenter.Menu

For custom menu presentation:

```java
public class RecentFilesAction extends AbstractAction implements Presenter.Menu {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Not used
    }

    @Override
    public JMenuItem getMenuPresenter() {
        JMenu menu = new JMenu("Recent Files");

        List<File> recentFiles = getRecentFiles();

        if (recentFiles.isEmpty()) {
            JMenuItem noFiles = new JMenuItem("(no recent files)");
            noFiles.setEnabled(false);
            menu.add(noFiles);
        } else {
            for (File file : recentFiles) {
                JMenuItem item = new JMenuItem(file.getName());
                item.setToolTipText(file.getAbsolutePath());
                item.addActionListener(e -> openFile(file));
                menu.add(item);
            }
        }

        return menu;
    }

    private List<File> getRecentFiles() {
        // Return recent files
        return Arrays.asList(
            new File("/path/to/file1.txt"),
            new File("/path/to/file2.txt")
        );
    }

    private void openFile(File file) {
        System.out.println("Opening: " + file);
    }
}
```

## 29.10 Mini-Project: Context-Sensitive File Operations

Let's build a mini file manager with context-sensitive actions.

### Step 1: File Object

```java
package com.example.filemanager;

import java.io.File;

public class FileObject {

    private final File file;

    public FileObject(File file) {
        this.file = file;
    }

    public File getFile() {
        return file;
    }

    public String getName() {
        return file.getName();
    }

    public boolean isDirectory() {
        return file.isDirectory();
    }

    public long getSize() {
        return file.length();
    }

    @Override
    public String toString() {
        return getName();
    }
}
```

### Step 2: File List TopComponent

```java
package com.example.filemanager;

import org.openide.util.Lookup;
import org.openide.util.lookup.AbstractLookup;
import org.openide.util.lookup.InstanceContent;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;
import java.io.File;

@TopComponent.Description(preferredID = "FileListTopComponent")
@TopComponent.Registration(mode = "explorer", openAtStartup = true)
public class FileListTopComponent extends TopComponent {

    private final JList<FileObject> fileList;
    private final DefaultListModel<FileObject> listModel;
    private final InstanceContent content = new InstanceContent();

    public FileListTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Files");

        // Associate Lookup
        associateLookup(new AbstractLookup(content));

        // Create list
        listModel = new DefaultListModel<>();
        fileList = new JList<>(listModel);

        fileList.setSelectionMode(ListSelectionModel.MULTIPLE_INTERVAL_SELECTION);

        // Listen for selection changes
        fileList.addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting()) {
                updateLookup();
            }
        });

        add(new JScrollPane(fileList), BorderLayout.CENTER);

        // Load some files
        loadFiles(new File(System.getProperty("user.home")));
    }

    private void loadFiles(File directory) {
        listModel.clear();

        if (directory.isDirectory()) {
            File[] files = directory.listFiles();
            if (files != null) {
                for (File file : files) {
                    listModel.addElement(new FileObject(file));
                }
            }
        }
    }

    private void updateLookup() {
        // Remove all previous objects
        for (FileObject fo : content.lookupAll(FileObject.class)) {
            content.remove(fo);
        }

        // Add selected objects
        for (FileObject fo : fileList.getSelectedValuesList()) {
            content.add(fo);
        }
    }

    public void refreshList() {
        // Get current directory (simplified)
        if (!listModel.isEmpty()) {
            FileObject first = listModel.get(0);
            File parent = first.getFile().getParentFile();
            if (parent != null) {
                loadFiles(parent);
            }
        }
    }
}
```

### Step 3: Open File Action

```java
package com.example.filemanager;

import java.awt.Desktop;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

@ActionID(category = "File", id = "com.example.filemanager.OpenFileAction")
@ActionRegistration(displayName = "#CTL_OpenFileAction")
@ActionReference(path = "Menu/File", position = 50)
@Messages("CTL_OpenFileAction=Open File")
public class OpenFileAction implements ActionListener {

    private final FileObject context;

    public OpenFileAction(FileObject context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        try {
            Desktop.getDesktop().open(context.getFile());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }
}
```

### Step 4: Delete File Action

```java
@ActionID(category = "Edit", id = "com.example.filemanager.DeleteFileAction")
@ActionRegistration(displayName = "#CTL_DeleteFileAction")
@ActionReferences({
    @ActionReference(path = "Menu/Edit", position = 200),
    @ActionReference(path = "Shortcuts", name = "DELETE")
})
@Messages("CTL_DeleteFileAction=Delete File")
public class DeleteFileAction implements ActionListener {

    private final List<FileObject> context;

    public DeleteFileAction(List<FileObject> context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        int result = JOptionPane.showConfirmDialog(
            null,
            "Delete " + context.size() + " file(s)?",
            "Confirm Delete",
            JOptionPane.YES_NO_OPTION
        );

        if (result == JOptionPane.YES_OPTION) {
            // IMPORTANT: Perform file operations on background thread
            final List<FileObject> filesToDelete = new ArrayList<>(context);

            RequestProcessor.getDefault().post(() -> {
                for (FileObject fo : filesToDelete) {
                    try {
                        // Use FileObject.delete() instead of File.delete()
                        fo.delete();
                        System.out.println("Deleted " + fo.getName());
                    } catch (IOException ex) {
                        System.err.println("Failed to delete " + fo.getName() + ": " + ex.getMessage());
                    }
                }

                // Refresh UI on EDT
                SwingUtilities.invokeLater(() -> {
                    // Notify UI to refresh (event, listener, etc.)
                    // firePropertyChange("filesDeleted", null, filesToDelete);
                });
            });
        }
    }
}
```

### Step 5: File Properties Action

```java
@ActionID(category = "View", id = "com.example.filemanager.FilePropertiesAction")
@ActionRegistration(displayName = "#CTL_FilePropertiesAction")
@ActionReference(path = "Menu/View", position = 100)
@Messages("CTL_FilePropertiesAction=File Properties")
public class FilePropertiesAction implements ActionListener {

    private final FileObject context;

    public FilePropertiesAction(FileObject context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        File file = context.getFile();

        String message = String.format(
            "Name: %s\n" +
            "Path: %s\n" +
            "Size: %,d bytes\n" +
            "Directory: %s\n" +
            "Readable: %s\n" +
            "Writable: %s",
            file.getName(),
            file.getAbsolutePath(),
            file.length(),
            file.isDirectory(),
            file.canRead(),
            file.canWrite()
        );

        JOptionPane.showMessageDialog(
            null,
            message,
            "File Properties",
            JOptionPane.INFORMATION_MESSAGE
        );
    }
}
```

Now when you:
- Select nothing → All actions are disabled
- Select one file → Open, Delete, Properties are enabled
- Select multiple files → Only Delete is enabled (requires List)

## Common Pitfalls

### 1. Forgetting to Add @Messages

```java
// BAD: No @Messages annotation
@ActionRegistration(displayName = "#CTL_MyAction")

// GOOD: Include @Messages
@ActionRegistration(displayName = "#CTL_MyAction")
@Messages("CTL_MyAction=My Action")
```

### 2. Wrong Path for Shortcuts

```java
// BAD: Trying to use Menu path for shortcuts
@ActionReference(path = "Menu/File", name = "D-S")

// GOOD: Use Shortcuts path
@ActionReference(path = "Shortcuts", name = "D-S")
```

### 3. Not Providing Context in Lookup

```java
// BAD: TopComponent doesn't provide FileObject
public class MyTopComponent extends TopComponent {
    private FileObject fileObject;
    // fileObject not added to Lookup!
}

// GOOD: Add to Lookup
public class MyTopComponent extends TopComponent {
    private final InstanceContent content = new InstanceContent();

    public MyTopComponent() {
        associateLookup(new AbstractLookup(content));
        content.add(fileObject);  // Add to Lookup
    }
}
```

### 4. Blocking the EDT

```java
// BAD: Long operation on EDT
@Override
public void actionPerformed(ActionEvent e) {
    processLargeFile();  // Blocks UI!
}

// GOOD: Use background thread
@Override
public void actionPerformed(ActionEvent e) {
    RequestProcessor.getDefault().post(() -> {
        processLargeFile();
        SwingUtilities.invokeLater(() -> updateUI());
    });
}
```

## Pro Tips

### 1. Use Icons Consistently

Keep icons in a single package and reference them consistently:

```
src/main/resources/com/example/myapp/icons/
├── save.png
├── open.png
├── delete.png
└── ...
```

### 2. Group Related Actions

Use consistent positioning:

```java
// File operations: 0-999
@ActionReference(path = "Menu/File", position = 100)  // New
@ActionReference(path = "Menu/File", position = 200)  // Open
@ActionReference(path = "Menu/File", position = 300)  // Save

// Edit operations: 1000-1999
@ActionReference(path = "Menu/Edit", position = 1100)  // Cut
@ActionReference(path = "Menu/Edit", position = 1200)  // Copy
```

### 3. Provide Tooltips

```java
@ActionRegistration(
    displayName = "#CTL_SaveAction",
    iconBase = "com/example/myapp/save.png"
)
@Messages({
    "CTL_SaveAction=Save",
    "HINT_SaveAction=Save the current document"  // Tooltip
})
```

Then use in your action:

```java
putValue(SHORT_DESCRIPTION, Bundle.HINT_SaveAction());
```

### 4. Use Weak Listeners

When listening to external events in actions:

```java
public class MyAction extends AbstractAction {
    private final PropertyChangeListener listener;

    public MyAction() {
        listener = evt -> updateEnabledState();

        // Use WeakListener to avoid memory leaks
        someObject.addPropertyChangeListener(
            WeakListeners.propertyChange(listener, someObject)
        );
    }
}
```

## Further Reading

- **Actions API**: https://bits.netbeans.org/dev/javadoc/org-openide-awt/overview-summary.html
  Complete API documentation

- **Actions Tutorial**: https://netbeans.apache.org/tutorials/nbm-google.html
  Building applications with actions

- **Keyboard Shortcuts**: https://netbeans.apache.org/wiki/DevFaqKeybindings
  Complete guide to keyboard bindings

## Summary

In this chapter, you learned:

- **What actions are**: Reusable commands that appear in menus, toolbars, shortcuts
- **Always-enabled actions**: Actions that are always available
- **Context-sensitive actions**: Actions that depend on Lookup contents
- **Keyboard shortcuts**: How to define and format shortcuts
- **Icons and appearance**: Adding icons and visual styling
- **Separators and groups**: Organizing actions in menus
- **Dynamic actions**: Creating custom presenters
- **Mini-project**: Built a file manager with context-sensitive file operations

The Actions Framework is what makes your application responsive to user input. Well-designed actions make your application intuitive and professional.

Think of actions as the verbs of your application: Open, Save, Delete, Run, Deploy. The Actions Framework ensures these verbs are available wherever users expect them—in menus, toolbars, shortcuts, and context menus—all defined in one place!

## Up Next

In **Chapter 30: Nodes and Explorer**, we'll learn about the Nodes API—how to create hierarchical tree structures and explorer views for navigating your application's data!

---

**Navigation:**
- [Previous: Chapter 28 - Window System](chapter-28-window-system.md)
- [Next: Chapter 30 - Nodes and Explorer](chapter-30-nodes-explorer.md)
- [Back to README](../../README.md)
