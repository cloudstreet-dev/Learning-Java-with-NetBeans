# Chapter 31: File System and Data Systems - Working with Files the NetBeans Way

> "The File System API provides a uniform way to access files, whether they're on disk, in a JAR, in memory, or somewhere on the network. It's abstraction at its finest." - NetBeans Platform Documentation

Welcome to Chapter 31! You've learned how to build UIs and navigate data with Nodes. Now it's time to work with **files**—but not the Java way (`java.io.File`). The NetBeans Platform provides powerful abstractions for working with files through the **File System API** and **DataObject API**.

In this chapter, we'll explore:
- The File System API and why it exists
- FileObjects vs. java.io.File
- Virtual file systems
- The DataObject API
- File templates and file types
- Recognizing and handling custom file formats
- File change listeners
- Building file-centric applications

## 31.1 Why Not Just Use java.io.File?

You might be wondering: "Java already has `File` and `Path`. Why do we need another API?"

### The Problem with java.io.File

```java
// Traditional approach
File file = new File("/path/to/file.txt");

// What if the file is:
// - Inside a JAR?
// - On a remote server?
// - In memory?
// - In a database?
// - A generated virtual file?

// java.io.File can't handle these!
```

### The NetBeans Solution: FileObject

```java
// NetBeans approach - works with ANY file system
FileObject fileObject = ...;

// Same API whether the file is:
// - On disk
// - In a JAR
// - On FTP
// - In memory
// - Virtual

// Plus:
// - Change listeners
// - Attributes/metadata
// - Hierarchical organization
// - Efficient caching
```

The **FileObject** abstraction lets you work with files uniformly, regardless of where they physically reside.

## 31.2 The File System API

The File System API has three main components:

1. **FileSystem**: A root container for files (like a drive or JAR)
2. **FileObject**: A file or folder
3. **FileUtil**: Utility methods for common operations

### Getting FileObjects

```java
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;

import java.io.File;

// From a java.io.File
File javaFile = new File("/path/to/file.txt");
FileObject fileObject = FileUtil.toFileObject(javaFile);

// From a path string
FileObject fo = FileUtil.getConfigFile("Services/MyService/config.xml");

// From the system filesystem (configuration)
FileObject config = FileUtil.getConfigRoot();

// From a class resource
FileObject resource = FileUtil.getConfigFile("com/example/myapp/resource.txt");
```

### FileObject Operations

```java
FileObject fileObject = ...;

// Basic properties
String name = fileObject.getName();               // "myfile"
String ext = fileObject.getExt();                 // "txt"
String nameExt = fileObject.getNameExt();         // "myfile.txt"
String path = fileObject.getPath();               // "folder/myfile.txt"
boolean isFolder = fileObject.isFolder();
boolean isData = fileObject.isData();
boolean isValid = fileObject.isValid();
long size = fileObject.getSize();
Date lastModified = fileObject.lastModified();

// Reading content
InputStream in = fileObject.getInputStream();
String content = fileObject.asText();  // Read as text

// Writing content
OutputStream out = fileObject.getOutputStream(FileLock lock);
// Write to stream...
```

### Reading and Writing Files

```java
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileLock;

import java.io.*;
import java.nio.charset.StandardCharsets;

public class FileOperations {

    // Read text file
    public static String readFile(FileObject fo) throws IOException {
        return fo.asText(StandardCharsets.UTF_8.name());
    }

    // Write text file
    public static void writeFile(FileObject fo, String content) throws IOException {
        FileLock lock = null;
        try {
            lock = fo.lock();
            try (OutputStream out = fo.getOutputStream(lock);
                 Writer writer = new OutputStreamWriter(out, StandardCharsets.UTF_8)) {
                writer.write(content);
            }
        } finally {
            if (lock != null) {
                lock.releaseLock();
            }
        }
    }

    // Read binary file
    public static byte[] readBytes(FileObject fo) throws IOException {
        try (InputStream in = fo.getInputStream()) {
            return in.readAllBytes();
        }
    }

    // Write binary file
    public static void writeBytes(FileObject fo, byte[] data) throws IOException {
        FileLock lock = null;
        try {
            lock = fo.lock();
            try (OutputStream out = fo.getOutputStream(lock)) {
                out.write(data);
            }
        } finally {
            if (lock != null) {
                lock.releaseLock();
            }
        }
    }
}
```

**Important**: Always use `FileLock` when writing to prevent concurrent modification!

### Creating Files and Folders

```java
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;

public class FileCreation {

    public static FileObject createFile(FileObject parent, String name) throws IOException {
        // Check if already exists
        FileObject existing = parent.getFileObject(name);
        if (existing != null) {
            return existing;
        }

        // Create new file
        String baseName = name.substring(0, name.lastIndexOf('.'));
        String extension = name.substring(name.lastIndexOf('.') + 1);

        return parent.createData(baseName, extension);
    }

    public static FileObject createFolder(FileObject parent, String name) throws IOException {
        // Check if already exists
        FileObject existing = parent.getFileObject(name);
        if (existing != null && existing.isFolder()) {
            return existing;
        }

        // Create new folder
        return parent.createFolder(name);
    }

    public static FileObject createPath(FileObject root, String path) throws IOException {
        // Create entire path (like mkdir -p)
        return FileUtil.createFolder(root, path);
    }

    public static void example() throws IOException {
        // Get user's home directory as FileObject
        File home = new File(System.getProperty("user.home"));
        FileObject homeDir = FileUtil.toFileObject(home);

        // Create folder hierarchy
        FileObject myAppFolder = FileUtil.createFolder(homeDir, "MyApp/data");

        // Create a file
        FileObject configFile = myAppFolder.createData("config", "properties");

        // Write to it
        FileLock lock = configFile.lock();
        try (OutputStream out = configFile.getOutputStream(lock);
             Writer writer = new OutputStreamWriter(out)) {
            writer.write("# Configuration\n");
            writer.write("app.version=1.0\n");
        } finally {
            lock.releaseLock();
        }
    }
}
```

### Navigating the File System

```java
FileObject fileObject = ...;

// Parent folder
FileObject parent = fileObject.getParent();

// Children (if folder)
FileObject[] children = fileObject.getChildren();

// Get specific child
FileObject child = fileObject.getFileObject("subfolder/file.txt");

// Find all .java files recursively
Collection<FileObject> javaFiles = new ArrayList<>();
findFilesRecursively(fileObject, "java", javaFiles);

private static void findFilesRecursively(FileObject folder, String ext, Collection<FileObject> results) {
    if (!folder.isFolder()) {
        return;
    }

    for (FileObject child : folder.getChildren()) {
        if (child.isFolder()) {
            findFilesRecursively(child, ext, results);
        } else if (ext.equals(child.getExt())) {
            results.add(child);
        }
    }
}
```

## 31.3 File Attributes

FileObjects can have **attributes** (metadata) associated with them.

### Reading and Writing Attributes

```java
FileObject fo = ...;

// Set attribute
fo.setAttribute("author", "Alice");
fo.setAttribute("version", 1);
fo.setAttribute("tags", Arrays.asList("important", "reviewed"));

// Get attribute
String author = (String) fo.getAttribute("author");
Integer version = (Integer) fo.getAttribute("version");
List<String> tags = (List<String>) fo.getAttribute("tags");

// Check if attribute exists
if (fo.getAttribute("author") != null) {
    // Has author attribute
}

// List all attributes
Enumeration<String> attrNames = fo.getAttributes();
while (attrNames.hasMoreElements()) {
    String attrName = attrNames.nextElement();
    Object value = fo.getAttribute(attrName);
    System.out.println(attrName + " = " + value);
}
```

Attributes are persisted across sessions (for disk-based file systems).

## 31.4 File Change Listeners

Listen for changes to files:

```java
import org.openide.filesystems.FileChangeListener;
import org.openide.filesystems.FileEvent;
import org.openide.filesystems.FileRenameEvent;
import org.openide.filesystems.FileObject;

public class MyFileChangeListener implements FileChangeListener {

    public MyFileChangeListener(FileObject fo) {
        fo.addFileChangeListener(this);
    }

    @Override
    public void fileChanged(FileEvent fe) {
        System.out.println("File modified: " + fe.getFile().getPath());
    }

    @Override
    public void fileDeleted(FileEvent fe) {
        System.out.println("File deleted: " + fe.getFile().getPath());
    }

    @Override
    public void fileDataCreated(FileEvent fe) {
        System.out.println("File created: " + fe.getFile().getPath());
    }

    @Override
    public void fileFolderCreated(FileEvent fe) {
        System.out.println("Folder created: " + fe.getFile().getPath());
    }

    @Override
    public void fileRenamed(FileRenameEvent fe) {
        System.out.println("File renamed: " + fe.getName() + " -> " + fe.getFile().getName());
    }

    @Override
    public void fileAttributeChanged(org.openide.filesystems.FileAttributeEvent fe) {
        System.out.println("Attribute changed: " + fe.getName() + " = " + fe.getNewValue());
    }
}
```

### Recursive Listening

```java
import org.openide.filesystems.FileChangeAdapter;
import org.openide.filesystems.FileEvent;

public class RecursiveFileMonitor extends FileChangeAdapter {

    public RecursiveFileMonitor(FileObject folder) {
        addRecursive(folder);
    }

    private void addRecursive(FileObject folder) {
        if (!folder.isFolder()) {
            return;
        }

        folder.addFileChangeListener(this);

        for (FileObject child : folder.getChildren()) {
            if (child.isFolder()) {
                addRecursive(child);
            }
        }
    }

    @Override
    public void fileChanged(FileEvent fe) {
        System.out.println("Change detected: " + fe.getFile().getPath());
    }

    @Override
    public void fileFolderCreated(FileEvent fe) {
        // New folder created, monitor it too
        addRecursive(fe.getFile());
    }
}
```

## 31.5 The DataObject API

While **FileObject** represents files at a low level, **DataObject** represents files at a semantic level.

### FileObject vs. DataObject

```java
// FileObject: Low-level file representation
FileObject fo = ...;
String content = fo.asText();  // Raw file content

// DataObject: High-level semantic representation
DataObject dob = DataObject.find(fo);

// DataObject knows about file types:
// - A .java file is a JavaDataObject
// - A .xml file is an XMLDataObject
// - A .properties file is a PropertiesDataObject
```

### Getting DataObjects

```java
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataObject;
import org.openide.loaders.DataObjectNotFoundException;

FileObject fo = ...;

try {
    DataObject dob = DataObject.find(fo);

    // Display name (may differ from file name)
    String displayName = dob.getNodeDelegate().getDisplayName();

    // File type information
    System.out.println("MIME type: " + dob.getPrimaryFile().getMIMEType());

    // Associated Node (for Explorer views)
    Node node = dob.getNodeDelegate();

} catch (DataObjectNotFoundException e) {
    // No DataObject for this file
}
```

### DataObject Features

DataObjects provide:

1. **Node representation**: For displaying in Explorer views
2. **Editor support**: Opening files in editors
3. **Template support**: Creating files from templates
4. **Lookup**: Context for actions
5. **Modification tracking**: Dirty/clean state
6. **Save/Revert**: Undo changes

### Opening Files in Editors

```java
import org.openide.cookies.OpenCookie;
import org.openide.cookies.EditCookie;
import org.openide.loaders.DataObject;

DataObject dob = ...;

// Open in default editor
OpenCookie openCookie = dob.getLookup().lookup(OpenCookie.class);
if (openCookie != null) {
    openCookie.open();
}

// Open in editable mode
EditCookie editCookie = dob.getLookup().lookup(EditCookie.class);
if (editCookie != null) {
    editCookie.edit();
}
```

**Cookies** are capabilities that DataObjects can provide (like interfaces, but more dynamic).

## 31.6 File Templates

The NetBeans Platform has a built-in template system for creating files from templates.

### Using Templates

```java
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataFolder;
import org.openide.loaders.DataObject;

import java.util.HashMap;
import java.util.Map;

public class TemplateUtils {

    public static FileObject createFromTemplate(
        FileObject templateFile,
        FileObject targetFolder,
        String fileName
    ) throws IOException {

        // Get template as DataObject
        DataObject template = DataObject.find(templateFile);

        // Get target folder as DataFolder
        DataFolder folder = DataFolder.findFolder(targetFolder);

        // Create from template
        DataObject created = template.createFromTemplate(folder, fileName);

        return created.getPrimaryFile();
    }

    public static FileObject createFromTemplateWithSubstitutions(
        FileObject templateFile,
        FileObject targetFolder,
        String fileName,
        Map<String, String> substitutions
    ) throws IOException {

        DataObject template = DataObject.find(templateFile);
        DataFolder folder = DataFolder.findFolder(targetFolder);

        // Create with parameter substitutions
        DataObject created = template.createFromTemplate(folder, fileName, substitutions);

        return created.getPrimaryFile();
    }

    public static void example() throws IOException {
        // Get template from system filesystem
        FileObject templateFile = FileUtil.getConfigFile("Templates/Classes/Class.java");

        // Target folder
        FileObject projectFolder = ...;

        // Parameters for template
        Map<String, String> params = new HashMap<>();
        params.put("package", "com.example.myapp");
        params.put("className", "MyClass");

        // Create file
        FileObject newFile = createFromTemplateWithSubstitutions(
            templateFile,
            projectFolder,
            "MyClass",
            params
        );

        System.out.println("Created: " + newFile.getPath());
    }
}
```

### Template File Example

Templates can use `${parameter}` syntax for substitutions:

```java
// Template: JavaClass.java
package ${package};

/**
 * ${className} - Generated class
 */
public class ${className} {

    public ${className}() {
        // Constructor
    }

    public void doSomething() {
        // TODO: Implement
    }
}
```

When creating from this template with `className=MyClass`, you get:

```java
package com.example.myapp;

/**
 * MyClass - Generated class
 */
public class MyClass {

    public MyClass() {
        // Constructor
    }

    public void doSomething() {
        // TODO: Implement
    }
}
```

## 31.7 Registering Custom File Types

You can register custom file types and associate them with icons, actions, and editors.

### Creating a MIME Type Resolver

```java
import org.netbeans.api.annotations.common.StaticResource;
import org.netbeans.spi.queries.FileEncodingQueryImplementation;
import org.openide.filesystems.FileObject;
import org.openide.filesystems.MIMEResolver;
import org.openide.util.lookup.ServiceProvider;

import java.nio.charset.Charset;
import java.nio.charset.StandardCharsets;

@ServiceProvider(service = MIMEResolver.class)
@MIMEResolver.Registration(
    displayName = "My File Type",
    resource = "MyFileTypeResolver.xml",
    position = 100
)
public class MyFileTypeMIMEResolver extends MIMEResolver {
    // Implementation provided by annotation
}
```

### MIME Resolver Definition

Create `MyFileTypeResolver.xml` in the same package:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE MIME-resolver PUBLIC "-//NetBeans//DTD MIME Resolver 1.0//EN"
    "http://www.netbeans.org/dtds/mime-resolver-1_0.dtd">

<MIME-resolver>
    <file>
        <ext name="myext"/>
        <resolver mime="text/x-myext"/>
    </file>
</MIME-resolver>
```

This registers `.myext` files with MIME type `text/x-myext`.

### Creating a DataObject for the File Type

```java
import org.openide.filesystems.FileObject;
import org.openide.filesystems.MIMEResolver;
import org.openide.loaders.DataObject;
import org.openide.loaders.DataObjectExistsException;
import org.openide.loaders.MultiDataObject;
import org.openide.loaders.MultiFileLoader;
import org.openide.util.NbBundle.Messages;

@Messages({
    "LBL_MyExt_LOADER=Files of MyExt"
})
@MIMEResolver.ExtensionRegistration(
    displayName = "#LBL_MyExt_LOADER",
    mimeType = "text/x-myext",
    extension = {"myext"}
)
@DataObject.Registration(
    mimeType = "text/x-myext",
    iconBase = "com/example/myapp/myext.png",
    displayName = "#LBL_MyExt_LOADER",
    position = 300
)
public class MyExtDataObject extends MultiDataObject {

    public MyExtDataObject(FileObject pf, MultiFileLoader loader)
        throws DataObjectExistsException, IOException {
        super(pf, loader);
        registerEditor("text/x-myext", true);
    }

    @Override
    protected int associateLookup() {
        return 1;
    }
}
```

Now `.myext` files will:
- Have a custom icon
- Be recognized as a specific type
- Have associated actions and editors

## 31.8 Mini-Project: Configuration File Manager

Let's build a configuration file manager that works with `.properties` files.

### Step 1: Properties File Node

```java
package com.example.config;

import org.openide.filesystems.FileObject;
import org.openide.loaders.DataObject;
import org.openide.nodes.AbstractNode;
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Children;
import org.openide.nodes.Node;
import org.openide.util.lookup.Lookups;

import java.io.IOException;
import java.io.InputStream;
import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

// Node representing a .properties file
public class PropertiesFileNode extends AbstractNode {

    private final FileObject fileObject;

    public PropertiesFileNode(FileObject fo) {
        super(Children.create(new PropertiesChildFactory(fo), true), Lookups.singleton(fo));
        this.fileObject = fo;
        setDisplayName(fo.getName());
        setIconBaseWithExtension("com/example/config/properties.png");
        setShortDescription(fo.getPath());
    }

    public FileObject getFileObject() {
        return fileObject;
    }
}

// Child factory for properties
class PropertiesChildFactory extends ChildFactory<Property> {

    private final FileObject fileObject;

    public PropertiesChildFactory(FileObject fo) {
        this.fileObject = fo;
    }

    @Override
    protected boolean createKeys(List<Property> toPopulate) {
        try {
            Properties props = new Properties();
            try (InputStream in = fileObject.getInputStream()) {
                props.load(in);
            }

            for (String key : props.stringPropertyNames()) {
                toPopulate.add(new Property(key, props.getProperty(key)));
            }

            return true;

        } catch (IOException e) {
            return false;
        }
    }

    @Override
    protected Node createNodeForKey(Property property) {
        return new PropertyNode(fileObject, property);
    }
}

// Simple property model
class Property {
    private final String key;
    private final String value;

    public Property(String key, String value) {
        this.key = key;
        this.value = value;
    }

    public String getKey() { return key; }
    public String getValue() { return value; }
}
```

### Step 2: Property Node

```java
package com.example.config;

import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileLock;
import org.openide.nodes.AbstractNode;
import org.openide.nodes.Children;
import org.openide.nodes.PropertySupport;
import org.openide.nodes.Sheet;

import java.io.*;
import java.util.Properties;

public class PropertyNode extends AbstractNode {

    private final FileObject fileObject;
    private final Property property;

    public PropertyNode(FileObject fo, Property prop) {
        super(Children.LEAF);
        this.fileObject = fo;
        this.property = prop;
        setDisplayName(prop.getKey());
        setShortDescription(prop.getValue());
        setIconBaseWithExtension("com/example/config/property.png");
    }

    @Override
    protected Sheet createSheet() {
        Sheet sheet = Sheet.createDefault();
        Sheet.Set set = Sheet.createPropertiesSet();

        // Key property (read-only)
        set.put(new PropertySupport.ReadOnly<String>(
            "key", String.class, "Key", "Property key"
        ) {
            @Override
            public String getValue() {
                return property.getKey();
            }
        });

        // Value property (editable)
        set.put(new PropertySupport.ReadWrite<String>(
            "value", String.class, "Value", "Property value"
        ) {
            @Override
            public String getValue() {
                return property.getValue();
            }

            @Override
            public void setValue(String newValue) throws IOException {
                // Update the property in the file
                updateProperty(property.getKey(), newValue);

                // Update display
                setShortDescription(newValue);
            }
        });

        sheet.put(set);
        return sheet;
    }

    private void updateProperty(String key, String newValue) throws IOException {
        // Load properties
        Properties props = new Properties();
        try (InputStream in = fileObject.getInputStream()) {
            props.load(in);
        }

        // Update property
        props.setProperty(key, newValue);

        // Save back to file
        FileLock lock = null;
        try {
            lock = fileObject.lock();
            try (OutputStream out = fileObject.getOutputStream(lock)) {
                props.store(out, "Updated by Configuration Manager");
            }
        } finally {
            if (lock != null) {
                lock.releaseLock();
            }
        }
    }
}
```

### Step 3: Configuration Manager TopComponent

```java
package com.example.config;

import org.openide.explorer.ExplorerManager;
import org.openide.explorer.ExplorerUtils;
import org.openide.explorer.view.BeanTreeView;
import org.openide.explorer.view.PropertySheetView;
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;
import org.openide.nodes.AbstractNode;
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Children;
import org.openide.nodes.Node;
import org.openide.windows.TopComponent;

import javax.swing.*;
import java.awt.*;
import java.io.File;
import java.util.List;

@TopComponent.Description(preferredID = "ConfigManagerTopComponent")
@TopComponent.Registration(mode = "explorer", openAtStartup = true)
public class ConfigManagerTopComponent extends TopComponent implements ExplorerManager.Provider {

    private final ExplorerManager explorerManager = new ExplorerManager();

    public ConfigManagerTopComponent() {
        setLayout(new BorderLayout());
        setDisplayName("Configuration Manager");

        // Split pane
        JSplitPane splitPane = new JSplitPane(JSplitPane.HORIZONTAL_SPLIT);

        // Left: Tree view
        BeanTreeView treeView = new BeanTreeView();
        treeView.setRootVisible(true);
        splitPane.setLeftComponent(treeView);

        // Right: Property sheet
        PropertySheetView propertySheet = new PropertySheetView();
        splitPane.setRightComponent(new JScrollPane(propertySheet));

        splitPane.setDividerLocation(300);

        add(splitPane, BorderLayout.CENTER);

        // Create root node
        File configDir = new File(System.getProperty("user.home"), ".myapp");
        if (!configDir.exists()) {
            configDir.mkdirs();
        }

        FileObject configFolder = FileUtil.toFileObject(configDir);
        Node rootNode = new ConfigFolderNode(configFolder);
        explorerManager.setRootContext(rootNode);

        // Sync with global Lookup
        associateLookup(ExplorerUtils.createLookup(explorerManager, getActionMap()));
    }

    @Override
    public ExplorerManager getExplorerManager() {
        return explorerManager;
    }
}

// Root node for config folder
class ConfigFolderNode extends AbstractNode {

    public ConfigFolderNode(FileObject folder) {
        super(Children.create(new ConfigFilesChildFactory(folder), true));
        setDisplayName("Configuration Files");
        setIconBaseWithExtension("com/example/config/folder.png");
    }
}

// Child factory for .properties files
class ConfigFilesChildFactory extends ChildFactory<FileObject> {

    private final FileObject folder;

    public ConfigFilesChildFactory(FileObject folder) {
        this.folder = folder;
    }

    @Override
    protected boolean createKeys(List<FileObject> toPopulate) {
        if (folder.isFolder()) {
            for (FileObject child : folder.getChildren()) {
                if ("properties".equals(child.getExt())) {
                    toPopulate.add(child);
                }
            }
        }
        return true;
    }

    @Override
    protected Node createNodeForKey(FileObject fileObject) {
        return new PropertiesFileNode(fileObject);
    }
}
```

Now you have a complete configuration manager that:
- Shows all `.properties` files in a folder
- Displays properties as a tree
- Lets you edit property values in the property sheet
- Automatically saves changes back to files

## Common Pitfalls

### 1. Forgetting FileLock

```java
// BAD: No lock when writing
OutputStream out = fo.getOutputStream();  // Can throw IOException!

// GOOD: Use lock
FileLock lock = fo.lock();
try {
    OutputStream out = fo.getOutputStream(lock);
    // Write...
} finally {
    lock.releaseLock();
}
```

### 2. Using java.io.File Directly

```java
// BAD: Hard to test, won't work with virtual filesystems
File file = new File("/path/to/file.txt");
String content = new String(Files.readAllBytes(file.toPath()));

// GOOD: Use FileObject
FileObject fo = FileUtil.toFileObject(file);
String content = fo.asText();
```

### 3. Not Handling Invalid FileObjects

```java
// BAD: Assuming FileObject is valid
FileObject fo = ...;
String name = fo.getName();  // Can throw if deleted!

// GOOD: Check validity
if (fo != null && fo.isValid()) {
    String name = fo.getName();
}
```

### 4. Blocking EDT with File I/O

```java
// BAD: Reading file on EDT
String content = fo.asText();  // Blocks UI!

// GOOD: Read in background
RequestProcessor.getDefault().post(() -> {
    try {
        String content = fo.asText();
        SwingUtilities.invokeLater(() -> displayContent(content));
    } catch (IOException e) {
        // Handle error
    }
});
```

## Pro Tips

### 1. Use FileUtil for Common Operations

```java
// Copy file
FileUtil.copyFile(source, targetFolder, newName);

// Move file
FileUtil.moveFile(source, targetFolder, newName);

// Find file in path
FileObject found = FileUtil.findBrother(fo, "java");

// Get MIME type
String mimeType = fo.getMIMEType();
```

### 2. Use WeakListeners for FileChangeListener

```java
FileChangeListener listener = new MyFileChangeListener();
fo.addFileChangeListener(WeakListeners.create(FileChangeListener.class, listener, fo));
```

### 3. Cache FileObjects Carefully

```java
// FileObjects become invalid when deleted
private FileObject cachedFile;

public FileObject getFile() {
    if (cachedFile == null || !cachedFile.isValid()) {
        cachedFile = findFile();
    }
    return cachedFile;
}
```

### 4. Use FileUtil.toFile() Sparingly

```java
// Only convert to java.io.File when absolutely necessary
File javaFile = FileUtil.toFile(fo);
if (javaFile != null) {
    // FileObject is backed by a real file on disk
    // Safe to use java.io operations
} else {
    // FileObject is virtual (in JAR, in memory, etc.)
    // Must use FileObject API
}
```

## Further Reading

- **File System API**: https://bits.netbeans.org/dev/javadoc/org-openide-filesystems/overview-summary.html
  Complete API documentation

- **DataObject API**: https://bits.netbeans.org/dev/javadoc/org-openide-loaders/overview-summary.html
  DataObject and DataLoader documentation

- **File Templates**: https://netbeans.apache.org/tutorials/nbm-filetemplates.html
  Creating file templates tutorial

## Summary

In this chapter, you learned:

- **FileSystem API**: Uniform way to access files regardless of location
- **FileObject**: Low-level file representation with change listeners and attributes
- **DataObject**: High-level semantic representation with editors and templates
- **File operations**: Reading, writing, creating, copying files
- **File attributes**: Storing metadata with files
- **File listeners**: Monitoring file changes
- **Templates**: Creating files from templates with parameter substitution
- **Custom file types**: Registering MIME types and DataObjects
- **Mini-project**: Built a configuration file manager

The File System API is what makes NetBeans Platform applications flexible and testable. By abstracting away the physical location of files, you can work with files on disk, in JARs, in memory, or anywhere else uniformly.

Think of FileObject as a universal remote control: same buttons (API) work with any device (file system), whether it's your TV (local disk), cable box (JAR), or streaming stick (network)!

## Up Next

In **Chapter 32: Options and Settings**, we'll learn how to create professional settings dialogs and persist user preferences across sessions!

---

**Navigation:**
- [Previous: Chapter 30 - Nodes and Explorer](chapter-30-nodes-explorer.md)
- [Next: Chapter 32 - Options and Settings](chapter-32-options-settings.md)
- [Back to README](../../README.md)
