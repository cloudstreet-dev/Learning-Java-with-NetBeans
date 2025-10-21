# Chapter 30: Nodes and Explorer - Building Hierarchical Views

> "Nodes are the model in the MVC pattern for Explorer views. They represent your data in a way that users can explore, select, and manipulate." - NetBeans Platform Documentation

Welcome to Chapter 30! You've mastered windows and actions, now it's time to give users a way to **navigate and explore** your application's data. The Nodes API and Explorer views let you build tree structures, property sheets, and navigable hierarchies—like the project tree in an IDE.

In this chapter, we'll explore:
- What Nodes are and why they're useful
- The Nodes API architecture
- Creating custom Nodes
- Children and hierarchies
- Node properties and property sheets
- Explorer views (trees, lists, outlines)
- Icons, actions, and context menus
- Building professional navigation UIs

## 30.1 What Are Nodes?

**Nodes** are objects that represent data in a visual, explorable way. They're used to display hierarchical data in Explorer views.

Think of Nodes as wrappers around your data that provide:
- **Display name**: What the user sees
- **Icon**: Visual representation
- **Children**: Hierarchical structure
- **Actions**: What you can do with it
- **Properties**: Attributes shown in property sheets
- **Lookup**: Context for actions

### Nodes vs. Domain Objects

```java
// Domain object (your data)
public class User {
    private String name;
    private String email;
    private int age;
    // Just data, no UI concerns
}

// Node (presentation layer)
public class UserNode extends AbstractNode {
    private final User user;

    public UserNode(User user) {
        super(Children.LEAF);  // No children
        this.user = user;
        setDisplayName(user.getName());
        setIconBaseWithExtension("com/example/user.png");
    }

    // Actions, properties, etc. defined here
}
```

**Separation of concerns:**
- Domain objects: Pure data, business logic
- Nodes: Presentation, UI interaction

## 30.2 The Nodes API Architecture

The Nodes API has several key components:

```
Node                    (what you see)
├── Display Name
├── Icon
├── Children            (hierarchical structure)
├── Actions             (context menu)
├── Properties          (property sheet)
└── Lookup              (context for actions)
```

### Node Hierarchy

```java
AbstractNode             (base class)
├── BeanNode             (wraps a JavaBean)
├── FilterNode           (wraps another Node)
└── DataNode             (wraps a DataObject)
```

Most of the time, you'll extend `AbstractNode`.

## 30.3 Creating Your First Node

Let's create a simple Node:

```java
package com.example.myapp;

import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;
import org.openide.util.lookup.Lookups;

public class SimpleNode extends AbstractNode {

    public SimpleNode() {
        // Children.LEAF means this node has no children
        super(Children.LEAF);

        // Set display properties
        setDisplayName("My Node");
        setShortDescription("This is a simple node");
        setIconBaseWithExtension("com/example/myapp/icon.png");
    }

    // Optionally, provide custom data via Lookup
    public SimpleNode(Object data) {
        super(Children.LEAF, Lookups.singleton(data));
        setDisplayName("Node with data");
    }
}
```

### Displaying Nodes in an Explorer View

```java
import org.openide.explorer.ExplorerManager;
import org.openide.explorer.view.BeanTreeView;
import org.openide.windows.TopComponent;
import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;

import javax.swing.*;
import java.awt.*;

@TopComponent.Description(preferredID = "ExplorerTopComponent")
@TopComponent.Registration(mode = "explorer", openAtStartup = true)
public class ExplorerTopComponent extends TopComponent implements ExplorerManager.Provider {

    private final ExplorerManager explorerManager = new ExplorerManager();

    public ExplorerTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Explorer");

        // Create root node
        AbstractNode rootNode = new AbstractNode(Children.LEAF);
        rootNode.setDisplayName("Root");

        explorerManager.setRootContext(rootNode);

        // Add tree view
        BeanTreeView treeView = new BeanTreeView();
        add(treeView, BorderLayout.CENTER);
    }

    @Override
    public ExplorerManager getExplorerManager() {
        return explorerManager;
    }
}
```

## 30.4 Node Children

To create hierarchical structures, Nodes have **Children**.

### Children.LEAF

Node has no children:

```java
public class LeafNode extends AbstractNode {
    public LeafNode() {
        super(Children.LEAF);
        setDisplayName("I have no children");
    }
}
```

### Children.create()

Dynamic children using a `ChildFactory`:

```java
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Node;
import org.openide.nodes.Children;

import java.util.List;

public class UsersChildFactory extends ChildFactory<User> {

    @Override
    protected boolean createKeys(List<User> toPopulate) {
        // Add users to the list
        toPopulate.add(new User("Alice", "alice@example.com"));
        toPopulate.add(new User("Bob", "bob@example.com"));
        toPopulate.add(new User("Charlie", "charlie@example.com"));
        return true;  // Return true if keys were successfully created
    }

    @Override
    protected Node createNodeForKey(User user) {
        // Create a Node for each User
        return new UserNode(user);
    }
}

// Parent node with children
public class UsersNode extends AbstractNode {
    public UsersNode() {
        super(Children.create(new UsersChildFactory(), true));  // true = asynchronous
        setDisplayName("Users");
    }
}
```

**Asynchronous loading:**
- `true`: Children loaded in background thread (non-blocking)
- `false`: Children loaded on EDT (blocking)

Use `true` for expensive operations like database queries or file I/O.

### Complete Example: File System Node

```java
package com.example.myapp;

import org.openide.nodes.AbstractNode;
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Children;
import org.openide.nodes.Node;
import org.openide.util.lookup.Lookups;

import java.io.File;
import java.util.List;

// ChildFactory for file children
public class FileChildFactory extends ChildFactory<File> {

    private final File directory;

    public FileChildFactory(File directory) {
        this.directory = directory;
    }

    @Override
    protected boolean createKeys(List<File> toPopulate) {
        if (directory.isDirectory()) {
            File[] files = directory.listFiles();
            if (files != null) {
                for (File file : files) {
                    toPopulate.add(file);
                }
            }
        }
        return true;
    }

    @Override
    protected Node createNodeForKey(File file) {
        return new FileNode(file);
    }
}

// Node for a file/directory
public class FileNode extends AbstractNode {

    private final File file;

    public FileNode(File file) {
        super(
            file.isDirectory() ?
                Children.create(new FileChildFactory(file), true) :  // Directory: has children
                Children.LEAF,                                       // File: no children
            Lookups.singleton(file)  // Add file to Lookup for actions
        );

        this.file = file;
        setDisplayName(file.getName());
        setShortDescription(file.getAbsolutePath());

        // Set icon
        if (file.isDirectory()) {
            setIconBaseWithExtension("com/example/myapp/folder.png");
        } else {
            setIconBaseWithExtension("com/example/myapp/file.png");
        }
    }

    public File getFile() {
        return file;
    }
}
```

Now you can display the file system in a tree:

```java
// In your TopComponent
File root = new File(System.getProperty("user.home"));
FileNode rootNode = new FileNode(root);
explorerManager.setRootContext(rootNode);
```

## 30.5 Node Actions

Nodes can have **actions** that appear in their context menu.

### Providing Actions

```java
import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;
import org.openide.util.actions.SystemAction;
import javax.swing.Action;

public class FileNode extends AbstractNode {

    private final File file;

    public FileNode(File file) {
        super(file.isDirectory() ?
            Children.create(new FileChildFactory(file), true) :
            Children.LEAF,
            Lookups.singleton(file)
        );
        this.file = file;
        setDisplayName(file.getName());
    }

    @Override
    public Action[] getActions(boolean context) {
        // Return actions for this node
        return new Action[]{
            new OpenFileAction(file),
            null,  // Separator
            new DeleteFileAction(file),
            new RenameFileAction(file),
            null,  // Separator
            new PropertiesAction(file)
        };
    }

    @Override
    public Action getPreferredAction() {
        // Double-click action
        return new OpenFileAction(file);
    }
}
```

The actions can be regular actions (from Chapter 29) that work on objects in the node's Lookup.

## 30.6 Node Properties

Nodes can have **properties** displayed in a property sheet.

### Creating Properties

```java
import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;
import org.openide.nodes.PropertySupport;
import org.openide.nodes.Sheet;

import java.io.File;

public class FileNode extends AbstractNode {

    private final File file;

    public FileNode(File file) {
        super(Children.LEAF, Lookups.singleton(file));
        this.file = file;
        setDisplayName(file.getName());
    }

    @Override
    protected Sheet createSheet() {
        Sheet sheet = Sheet.createDefault();
        Sheet.Set set = Sheet.createPropertiesSet();

        // Name property
        try {
            set.put(new PropertySupport.Reflection<>(file, String.class, "getName", null));
        } catch (NoSuchMethodException e) {
            // Fallback to read-only property
            set.put(new PropertySupport.ReadOnly<String>("name", String.class, "Name", "File name") {
                @Override
                public String getValue() {
                    return file.getName();
                }
            });
        }

        // Size property
        set.put(new PropertySupport.ReadOnly<Long>("size", Long.class, "Size", "File size in bytes") {
            @Override
            public Long getValue() {
                return file.length();
            }
        });

        // Path property
        set.put(new PropertySupport.ReadOnly<String>("path", String.class, "Path", "Absolute path") {
            @Override
            public String getValue() {
                return file.getAbsolutePath();
            }
        });

        // Is Directory property
        set.put(new PropertySupport.ReadOnly<Boolean>("isDirectory", Boolean.class, "Directory", "Is this a directory?") {
            @Override
            public Boolean getValue() {
                return file.isDirectory();
            }
        });

        sheet.put(set);
        return sheet;
    }
}
```

Now when the user selects this node, the property sheet shows:

```
Name: myfile.txt
Size: 1024
Path: /path/to/myfile.txt
Directory: false
```

### Editable Properties

```java
set.put(new PropertySupport.ReadWrite<String>(
    "displayName",
    String.class,
    "Display Name",
    "The name shown in the tree"
) {
    @Override
    public String getValue() {
        return getDisplayName();
    }

    @Override
    public void setValue(String val) {
        setDisplayName(val);
    }
});
```

## 30.7 Explorer Views

There are several built-in Explorer views for displaying Nodes.

### BeanTreeView

A tree view (most common):

```java
BeanTreeView treeView = new BeanTreeView();
treeView.setRootVisible(true);  // Show root node
add(treeView, BorderLayout.CENTER);
```

### ListView

A flat list view:

```java
import org.openide.explorer.view.ListView;

ListView listView = new ListView();
add(listView, BorderLayout.CENTER);
```

### OutlineView

A tree + table view (like Windows Explorer):

```java
import org.openide.explorer.view.OutlineView;

OutlineView outlineView = new OutlineView("Name");
outlineView.setPropertyColumns(
    "size", "Size",
    "modified", "Modified"
);
add(outlineView, BorderLayout.CENTER);
```

### ChoiceView

A combo box view:

```java
import org.openide.explorer.view.ChoiceView;

ChoiceView choiceView = new ChoiceView();
add(choiceView, BorderLayout.NORTH);
```

### IconView

An icon grid view (like Finder/Windows icons):

```java
import org.openide.explorer.view.IconView;

IconView iconView = new IconView();
add(iconView, BorderLayout.CENTER);
```

## 30.8 Master-Detail Pattern

A common pattern is showing a tree on the left and details on the right.

```java
import org.openide.explorer.ExplorerManager;
import org.openide.explorer.ExplorerUtils;
import org.openide.explorer.view.BeanTreeView;
import org.openide.explorer.view.PropertySheetView;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;

@TopComponent.Description(preferredID = "MasterDetailTopComponent")
@TopComponent.Registration(mode = "editor", openAtStartup = true)
public class MasterDetailTopComponent extends TopComponent implements ExplorerManager.Provider {

    private final ExplorerManager explorerManager = new ExplorerManager();

    public MasterDetailTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Master-Detail");

        // Create split pane
        JSplitPane splitPane = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);

        // Left: Tree view
        BeanTreeView treeView = new BeanTreeView();
        splitPane.setLeftComponent(treeView);

        // Right: Property sheet
        PropertySheetView propertySheet = new PropertySheetView();
        splitPane.setRightComponent(new JScrollPane(propertySheet));

        splitPane.setDividerLocation(200);

        add(splitPane, BorderLayout.CENTER);

        // Set root node
        File root = new File(System.getProperty("user.home"));
        FileNode rootNode = new FileNode(root);
        explorerManager.setRootContext(rootNode);

        // Sync selection with global Lookup (for actions)
        associateLookup(ExplorerUtils.createLookup(explorerManager, getActionMap()));
    }

    @Override
    public ExplorerManager getExplorerManager() {
        return explorerManager;
    }
}
```

This creates a window with:
- **Left**: Tree view of files
- **Right**: Property sheet showing selected file's properties

## 30.9 Node Icons

### Static Icons

```java
setIconBaseWithExtension("com/example/myapp/icon.png");
```

Place the icon at `src/main/resources/com/example/myapp/icon.png`.

### Dynamic Icons

```java
import java.awt.Image;
import org.openide.util.ImageUtilities;

@Override
public Image getIcon(int type) {
    if (file.isDirectory()) {
        return ImageUtilities.loadImage("com/example/myapp/folder.png");
    } else {
        // Different icons based on file extension
        String name = file.getName();
        if (name.endsWith(".java")) {
            return ImageUtilities.loadImage("com/example/myapp/java.png");
        } else if (name.endsWith(".xml")) {
            return ImageUtilities.loadImage("com/example/myapp/xml.png");
        } else {
            return ImageUtilities.loadImage("com/example/myapp/file.png");
        }
    }
}
```

### Icon Badges

Add badges (overlays) to icons:

```java
import org.openide.util.ImageUtilities;

@Override
public Image getIcon(int type) {
    Image base = ImageUtilities.loadImage("com/example/myapp/file.png");

    if (file.canWrite()) {
        // Add a badge for writable files
        Image badge = ImageUtilities.loadImage("com/example/myapp/writable-badge.png");
        base = ImageUtilities.mergeImages(base, badge, 0, 0);
    }

    return base;
}
```

## 30.10 Mini-Project: Bookmarks Manager

Let's build a bookmarks manager with folders and bookmarks.

### Step 1: Domain Model

```java
package com.example.bookmarks;

import java.util.ArrayList;
import java.util.List;

public class Bookmark {
    private String name;
    private String url;

    public Bookmark(String name, String url) {
        this.name = name;
        this.url = url;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getUrl() { return url; }
    public void setUrl(String url) { this.url = url; }
}

public class BookmarkFolder {
    private String name;
    private List<BookmarkFolder> folders = new ArrayList<>();
    private List<Bookmark> bookmarks = new ArrayList<>();

    public BookmarkFolder(String name) {
        this.name = name;
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public List<BookmarkFolder> getFolders() { return folders; }
    public List<Bookmark> getBookmarks() { return bookmarks; }

    public void addFolder(BookmarkFolder folder) {
        folders.add(folder);
    }

    public void addBookmark(Bookmark bookmark) {
        bookmarks.add(bookmark);
    }
}
```

### Step 2: Bookmark Node

```java
package com.example.bookmarks;

import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;
import org.openide.nodes.PropertySupport;
import org.openide.nodes.Sheet;
import org.openide.util.lookup.Lookups;

import javax.swing.Action;
import java.awt.Desktop;
import java.awt.event.ActionEvent;
import java.net.URI;

public class BookmarkNode extends AbstractNode {

    private final Bookmark bookmark;

    public BookmarkNode(Bookmark bookmark) {
        super(Children.LEAF, Lookups.singleton(bookmark));
        this.bookmark = bookmark;
        setDisplayName(bookmark.getName());
        setIconBaseWithExtension("com/example/bookmarks/bookmark.png");
        setShortDescription(bookmark.getUrl());
    }

    @Override
    public Action[] getActions(boolean context) {
        return new Action[]{
            new AbstractAction("Open in Browser") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    try {
                        Desktop.getDesktop().browse(new URI(bookmark.getUrl()));
                    } catch (Exception ex) {
                        ex.printStackTrace();
                    }
                }
            },
            null,
            new AbstractAction("Delete") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    // Delete bookmark
                    System.out.println("Deleting: " + bookmark.getName());
                }
            }
        };
    }

    @Override
    public Action getPreferredAction() {
        return getActions(false)[0];  // Open in browser
    }

    @Override
    protected Sheet createSheet() {
        Sheet sheet = Sheet.createDefault();
        Sheet.Set set = Sheet.createPropertiesSet();

        // Name property (editable)
        set.put(new PropertySupport.ReadWrite<String>(
            "name", String.class, "Name", "Bookmark name"
        ) {
            @Override
            public String getValue() {
                return bookmark.getName();
            }

            @Override
            public void setValue(String val) {
                bookmark.setName(val);
                setDisplayName(val);
            }
        });

        // URL property (editable)
        set.put(new PropertySupport.ReadWrite<String>(
            "url", String.class, "URL", "Bookmark URL"
        ) {
            @Override
            public String getValue() {
                return bookmark.getUrl();
            }

            @Override
            public void setValue(String val) {
                bookmark.setUrl(val);
            }
        });

        sheet.put(set);
        return sheet;
    }
}
```

### Step 3: Folder Node with Children

```java
package com.example.bookmarks;

import org.openide.nodes.AbstractNode;
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Children;
import org.openide.nodes.Node;
import org.openide.util.lookup.Lookups;

import java.util.ArrayList;
import java.util.List;

// ChildFactory for folder contents
public class FolderChildFactory extends ChildFactory<Object> {

    private final BookmarkFolder folder;

    public FolderChildFactory(BookmarkFolder folder) {
        this.folder = folder;
    }

    @Override
    protected boolean createKeys(List<Object> toPopulate) {
        // Add subfolders
        toPopulate.addAll(folder.getFolders());
        // Add bookmarks
        toPopulate.addAll(folder.getBookmarks());
        return true;
    }

    @Override
    protected Node createNodeForKey(Object key) {
        if (key instanceof BookmarkFolder) {
            return new FolderNode((BookmarkFolder) key);
        } else if (key instanceof Bookmark) {
            return new BookmarkNode((Bookmark) key);
        }
        return null;
    }
}

// Folder Node
public class FolderNode extends AbstractNode {

    private final BookmarkFolder folder;

    public FolderNode(BookmarkFolder folder) {
        super(Children.create(new FolderChildFactory(folder), true), Lookups.singleton(folder));
        this.folder = folder;
        setDisplayName(folder.getName());
        setIconBaseWithExtension("com/example/bookmarks/folder.png");
    }

    @Override
    public Action[] getActions(boolean context) {
        return new Action[]{
            new AbstractAction("New Folder") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    BookmarkFolder newFolder = new BookmarkFolder("New Folder");
                    folder.addFolder(newFolder);
                    // Refresh children
                }
            },
            new AbstractAction("New Bookmark") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    Bookmark newBookmark = new Bookmark("New Bookmark", "http://example.com");
                    folder.addBookmark(newBookmark);
                    // Refresh children
                }
            },
            null,
            new AbstractAction("Delete") {
                @Override
                public void actionPerformed(ActionEvent e) {
                    System.out.println("Deleting folder: " + folder.getName());
                }
            }
        };
    }
}
```

### Step 4: Bookmarks TopComponent

```java
package com.example.bookmarks;

import org.openide.explorer.ExplorerManager;
import org.openide.explorer.ExplorerUtils;
import org.openide.explorer.view.BeanTreeView;
import org.openide.explorer.view.PropertySheetView;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;

@TopComponent.Description(preferredID = "BookmarksTopComponent")
@TopComponent.Registration(mode = "explorer", openAtStartup = true)
public class BookmarksTopComponent extends TopComponent implements ExplorerManager.Provider {

    private final ExplorerManager explorerManager = new ExplorerManager();

    public BookmarksTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Bookmarks");

        // Create split pane
        JSplitPane splitPane = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);

        // Left: Tree view
        BeanTreeView treeView = new BeanTreeView();
        treeView.setRootVisible(true);
        splitPane.setLeftComponent(treeView);

        // Right: Property sheet
        PropertySheetView propertySheet = new PropertySheetView();
        splitPane.setRightComponent(new JScrollPane(propertySheet));

        splitPane.setDividerLocation(250);

        add(splitPane, BorderLayout.CENTER);

        // Create sample data
        BookmarkFolder root = new BookmarkFolder("My Bookmarks");

        BookmarkFolder workFolder = new BookmarkFolder("Work");
        workFolder.addBookmark(new Bookmark("Gmail", "https://mail.google.com"));
        workFolder.addBookmark(new Bookmark("Calendar", "https://calendar.google.com"));
        root.addFolder(workFolder);

        BookmarkFolder devFolder = new BookmarkFolder("Development");
        devFolder.addBookmark(new Bookmark("GitHub", "https://github.com"));
        devFolder.addBookmark(new Bookmark("Stack Overflow", "https://stackoverflow.com"));
        devFolder.addBookmark(new Bookmark("NetBeans", "https://netbeans.apache.org"));
        root.addFolder(devFolder);

        root.addBookmark(new Bookmark("Google", "https://google.com"));

        // Set root node
        FolderNode rootNode = new FolderNode(root);
        explorerManager.setRootContext(rootNode);

        // Sync with global Lookup
        associateLookup(ExplorerUtils.createLookup(explorerManager, getActionMap()));
    }

    @Override
    public ExplorerManager getExplorerManager() {
        return explorerManager;
    }
}
```

Now you have a fully functional bookmarks manager with:
- Hierarchical folders and bookmarks
- Context menus for each type
- Double-click to open bookmarks in browser
- Property sheet showing/editing bookmark properties

## Common Pitfalls

### 1. Forgetting to Implement ExplorerManager.Provider

```java
// BAD: Explorer views won't work
public class MyTopComponent extends TopComponent {
    private ExplorerManager explorerManager = new ExplorerManager();
}

// GOOD: Implement the interface
public class MyTopComponent extends TopComponent implements ExplorerManager.Provider {
    private ExplorerManager explorerManager = new ExplorerManager();

    @Override
    public ExplorerManager getExplorerManager() {
        return explorerManager;
    }
}
```

### 2. Not Using Asynchronous Children

```java
// BAD: Blocking EDT with expensive operation
super(Children.create(new MyChildFactory(), false));  // false = synchronous

// GOOD: Load in background
super(Children.create(new MyChildFactory(), true));  // true = asynchronous
```

### 3. Not Adding Objects to Node Lookup

```java
// BAD: Actions can't find context objects
public class MyNode extends AbstractNode {
    public MyNode(MyData data) {
        super(Children.LEAF);  // data not in Lookup!
    }
}

// GOOD: Add to Lookup
public class MyNode extends AbstractNode {
    public MyNode(MyData data) {
        super(Children.LEAF, Lookups.singleton(data));
    }
}
```

### 4. Not Refreshing Children After Changes

```java
// After adding/removing children:
public void addChild(MyData data) {
    myList.add(data);
    // Refresh!
    ((ChildFactory) getChildren()).refresh();
}
```

## Pro Tips

### 1. Use FilterNode for Wrapping

To add functionality to existing nodes without modifying them:

```java
public class MyFilterNode extends FilterNode {
    public MyFilterNode(Node original) {
        super(original);
    }

    @Override
    public Action[] getActions(boolean context) {
        // Add custom actions
        List<Action> actions = new ArrayList<>();
        actions.addAll(Arrays.asList(super.getActions(context)));
        actions.add(new MyCustomAction());
        return actions.toArray(new Action[0]);
    }
}
```

### 2. Cache Heavy Properties

```java
private String cachedValue;

set.put(new PropertySupport.ReadOnly<String>("heavy", String.class, "Heavy", null) {
    @Override
    public String getValue() {
        if (cachedValue == null) {
            cachedValue = expensiveCalculation();
        }
        return cachedValue;
    }
});
```

### 3. Use Weak Listeners

```java
// Avoid memory leaks with weak listeners
dataObject.addPropertyChangeListener(
    WeakListeners.propertyChange(listener, dataObject)
);
```

### 4. Implement Refreshable

```java
public class MyNode extends AbstractNode implements Refreshable {
    @Override
    public void refresh() {
        // Refresh this node's state
        setDisplayName(computeDisplayName());
        fireIconChange();
        fireDisplayNameChange();
    }
}
```

## Further Reading

- **Nodes API**: https://bits.netbeans.org/dev/javadoc/org-openide-nodes/overview-summary.html
  Complete API documentation

- **Explorer API**: https://bits.netbeans.org/dev/javadoc/org-openide-explorer/overview-summary.html
  Explorer views documentation

- **Nodes Tutorial**: https://netbeans.apache.org/tutorials/nbm-nodesapi2.html
  Building applications with Nodes

## Summary

In this chapter, you learned:

- **What Nodes are**: Presentation layer for data in Explorer views
- **Node architecture**: Display name, icon, children, actions, properties, Lookup
- **Creating Nodes**: Extending AbstractNode
- **Children**: Using ChildFactory for hierarchical structures
- **Actions**: Providing context menus and double-click actions
- **Properties**: Displaying/editing in property sheets
- **Explorer views**: Tree, list, outline, icon views
- **Master-detail pattern**: Tree + property sheet
- **Mini-project**: Built a bookmarks manager with folders and bookmarks

The Nodes API is what makes your application's data navigable and explorable. Combined with Explorer views, you can build professional navigation UIs that users are familiar with from IDEs and file managers.

Think of Nodes as actors on a stage (Explorer views): they know their lines (display name), their costume (icon), their scene partners (children), and their actions (context menu)!

## Up Next

In **Chapter 31: File System and Data Systems**, we'll explore how to work with files, virtual file systems, and the DataObject API for rich file type support!

---

**Navigation:**
- [Previous: Chapter 29 - Actions Framework](chapter-29-actions-framework.md)
- [Next: Chapter 31 - File System and Data Systems](chapter-31-filesystem-data-systems.md)
- [Back to README](../../README.md)
