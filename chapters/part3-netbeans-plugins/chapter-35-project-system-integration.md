# Chapter 35: Project System Integration - Working with Projects

> "Projects are how developers organize their work. The Project API lets you integrate seamlessly with Maven, Gradle, Ant, or create entirely custom project types." - NetBeans Architecture Guide

Welcome to Chapter 35! Most development happens in the context of a **project**. In this chapter, you'll learn how to work with the NetBeans Project API—accessing project information, adding custom project types, integrating with build systems, and extending existing projects.

In this chapter, we'll explore:
- The Project API architecture
- Accessing project information
- Project-aware actions
- Custom project types
- Build system integration
- Project templates and wizards
- Extending existing project types

## 35.1 Project API Overview

A **Project** in NetBeans represents a logical grouping of files with metadata (dependencies, build configuration, etc.).

### Project Types

NetBeans supports several project types out of the box:

- **Maven Projects**: Standard Maven projects
- **Gradle Projects**: Gradle build system
- **Ant Projects**: Legacy Ant-based projects
- **Java SE Projects**: Simple Java applications
- **Java EE Projects**: Web applications, EJBs, etc.

### Key Interfaces

```java
// Project: The main project interface
Project project = ...;

// ProjectInformation: Display name, icon
ProjectInformation info = project.getLookup().lookup(ProjectInformation.class);
String name = info.getDisplayName();
Icon icon = info.getIcon();

// SourceGroup: Source folders (src/main/java, src/test/java, etc.)
Sources sources = project.getLookup().lookup(Sources.class);
SourceGroup[] sourceGroups = sources.getSourceGroups(JavaProjectConstants.SOURCES_TYPE_JAVA);

// ClassPath: Project classpath
ClassPath classPath = ClassPath.getClassPath(sourceFile, ClassPath.COMPILE);

// FileBuiltQuery: Check if file needs rebuilding
boolean needsRebuild = FileBuiltQuery.getStatus(sourceFile).isModified();
```

## 35.2 Finding Projects

### Get Project from FileObject

```java
import org.netbeans.api.project.Project;
import org.netbeans.api.project.ProjectUtils;
import org.netbeans.api.project.FileOwnerQuery;
import org.openide.filesystems.FileObject;

FileObject file = ...;  // A source file

// Find which project owns this file
Project project = FileOwnerQuery.getOwner(file);

if (project != null) {
    // Get project information
    ProjectInformation info = ProjectUtils.getInformation(project);

    System.out.println("Project: " + info.getDisplayName());
    System.out.println("Type: " + project.getClass().getSimpleName());
}
```

### Get Currently Selected Project

```java
import org.openide.loaders.DataObject;
import org.openide.nodes.Node;
import org.openide.windows.TopComponent;

// Get selected nodes
Node[] nodes = TopComponent.getRegistry().getActivatedNodes();

if (nodes.length > 0) {
    // Get DataObject from node
    DataObject dataObject = nodes[0].getLookup().lookup(DataObject.class);

    if (dataObject != null) {
        FileObject file = dataObject.getPrimaryFile();
        Project project = FileOwnerQuery.getOwner(file);

        if (project != null) {
            System.out.println("Selected project: " +
                ProjectUtils.getInformation(project).getDisplayName());
        }
    }
}
```

### Get All Open Projects

```java
import org.netbeans.api.project.ui.OpenProjects;

// Get all currently open projects
Project[] openProjects = OpenProjects.getDefault().getOpenProjects();

for (Project project : openProjects) {
    ProjectInformation info = ProjectUtils.getInformation(project);
    System.out.println("Open project: " + info.getDisplayName());
}

// Listen for project open/close events
OpenProjects.getDefault().addPropertyChangeListener(evt -> {
    if (OpenProjects.PROPERTY_OPEN_PROJECTS.equals(evt.getPropertyName())) {
        System.out.println("Open projects changed");
    }
});
```

## 35.3 Accessing Project Information

### Basic Information

```java
Project project = ...;

// Project information
ProjectInformation info = ProjectUtils.getInformation(project);

String displayName = info.getDisplayName();
String name = info.getName();
Icon icon = info.getIcon();
Project parentProject = info.getProject();

// Project directory
FileObject projectDir = project.getProjectDirectory();
System.out.println("Project location: " + projectDir.getPath());
```

### Source Folders

```java
// Get source groups (src/main/java, src/test/java, etc.)
Sources sources = ProjectUtils.getSources(project);

SourceGroup[] javaGroups = sources.getSourceGroups(JavaProjectConstants.SOURCES_TYPE_JAVA);
SourceGroup[] resourceGroups = sources.getSourceGroups(JavaProjectConstants.SOURCES_TYPE_RESOURCES);

for (SourceGroup group : javaGroups) {
    System.out.println("Source folder: " + group.getDisplayName());
    System.out.println("  Root: " + group.getRootFolder().getPath());
}
```

### Classpath

```java
import org.netbeans.api.java.classpath.ClassPath;
import org.netbeans.api.java.classpath.GlobalPathRegistry;

FileObject sourceFile = ...;

// Get compile classpath
ClassPath compileCP = ClassPath.getClassPath(sourceFile, ClassPath.COMPILE);
if (compileCP != null) {
    for (FileObject root : compileCP.getRoots()) {
        System.out.println("Compile CP: " + root.getPath());
    }
}

// Get execute classpath
ClassPath executeCP = ClassPath.getClassPath(sourceFile, ClassPath.EXECUTE);

// Get source classpath
ClassPath sourceCP = ClassPath.getClassPath(sourceFile, ClassPath.SOURCE);
```

### Dependencies

For Maven projects:

```java
import org.netbeans.modules.maven.api.NbMavenProject;

NbMavenProject mavenProject = project.getLookup().lookup(NbMavenProject.class);

if (mavenProject != null) {
    MavenProject mvnProject = mavenProject.getMavenProject();

    System.out.println("Group: " + mvnProject.getGroupId());
    System.out.println("Artifact: " + mvnProject.getArtifactId());
    System.out.println("Version: " + mvnProject.getVersion());

    // Dependencies
    for (Dependency dep : mvnProject.getDependencies()) {
        System.out.println("Dependency: " +
            dep.getGroupId() + ":" +
            dep.getArtifactId() + ":" +
            dep.getVersion());
    }
}
```

## 35.4 Project-Aware Actions

Create actions that operate on projects:

```java
package com.example.projectplugin;

import org.netbeans.api.project.Project;
import org.netbeans.api.project.ProjectUtils;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.util.NbBundle.Messages;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

@ActionID(
    category = "Project",
    id = "com.example.projectplugin.ProjectInfoAction"
)
@ActionRegistration(
    displayName = "#CTL_ProjectInfoAction"
)
@ActionReference(
    path = "Projects/Actions",  // Appears in project context menu
    position = 100
)
@Messages("CTL_ProjectInfoAction=Show Project Info")
public class ProjectInfoAction implements ActionListener {

    private final Project project;

    public ProjectInfoAction(Project project) {
        this.project = project;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        ProjectInformation info = ProjectUtils.getInformation(project);

        String message = String.format(
            "Project: %s\n" +
            "Location: %s\n" +
            "Type: %s",
            info.getDisplayName(),
            project.getProjectDirectory().getPath(),
            project.getClass().getSimpleName()
        );

        JOptionPane.showMessageDialog(
            WindowManager.getDefault().getMainWindow(),
            message,
            "Project Information",
            JOptionPane.INFORMATION_MESSAGE
        );
    }
}
```

Now when users right-click a project, they see "Show Project Info"!

## 35.5 Custom Project Type

Let's create a simple custom project type for "TodoProjects" (`.todoproj` files).

### Step 1: Project Structure

A TodoProject has this structure:

```
MyTodoProject/
├── project.todoproj         (project metadata)
├── tasks/
│   ├── high.todo
│   ├── medium.todo
│   └── low.todo
└── archive/
    └── completed.todo
```

### Step 2: Project Implementation

```java
package com.example.todoproj;

import org.netbeans.api.project.Project;
import org.netbeans.api.project.ProjectInformation;
import org.netbeans.spi.project.ProjectState;
import org.openide.filesystems.FileObject;
import org.openide.util.ImageUtilities;
import org.openide.util.Lookup;
import org.openide.util.lookup.Lookups;

import javax.swing.*;
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;

public class TodoProject implements Project {

    private final FileObject projectDir;
    private final ProjectState state;
    private final Lookup lookup;

    public TodoProject(FileObject projectDir, ProjectState state) {
        this.projectDir = projectDir;
        this.state = state;

        // Create lookup with project capabilities
        this.lookup = Lookups.fixed(
            this,  // Project itself
            new Info(),  // ProjectInformation
            new TodoProjectLogicalView(this),  // Logical view (project node)
            new TodoSources(this)  // Sources
        );
    }

    @Override
    public FileObject getProjectDirectory() {
        return projectDir;
    }

    @Override
    public Lookup getLookup() {
        return lookup;
    }

    // Project information
    private final class Info implements ProjectInformation {

        private final PropertyChangeSupport pcs = new PropertyChangeSupport(this);

        @Override
        public String getName() {
            return getProjectDirectory().getName();
        }

        @Override
        public String getDisplayName() {
            return getName();
        }

        @Override
        public Icon getIcon() {
            return ImageUtilities.loadImageIcon("com/example/todoproj/project.png", false);
        }

        @Override
        public Project getProject() {
            return TodoProject.this;
        }

        @Override
        public void addPropertyChangeListener(PropertyChangeListener listener) {
            pcs.addPropertyChangeListener(listener);
        }

        @Override
        public void removePropertyChangeListener(PropertyChangeListener listener) {
            pcs.removePropertyChangeListener(listener);
        }
    }
}
```

### Step 3: Project Factory

```java
package com.example.todoproj;

import org.netbeans.api.project.Project;
import org.netbeans.spi.project.ProjectFactory;
import org.netbeans.spi.project.ProjectState;
import org.openide.filesystems.FileObject;
import org.openide.util.lookup.ServiceProvider;

import java.io.IOException;

@ServiceProvider(service = ProjectFactory.class)
public class TodoProjectFactory implements ProjectFactory {

    // Project marker file
    private static final String PROJECT_FILE = "project.todoproj";

    @Override
    public boolean isProject(FileObject projectDirectory) {
        // Check if directory contains project.todoproj
        return projectDirectory.getFileObject(PROJECT_FILE) != null;
    }

    @Override
    public Project loadProject(FileObject projectDirectory, ProjectState state) throws IOException {
        if (isProject(projectDirectory)) {
            return new TodoProject(projectDirectory, state);
        }
        return null;
    }

    @Override
    public void saveProject(Project project) throws IOException {
        // Save project metadata if needed
        // (For our simple project, nothing to save)
    }
}
```

### Step 4: Project Node

```java
package com.example.todoproj;

import org.netbeans.spi.project.ui.LogicalViewProvider;
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataFolder;
import org.openide.nodes.AbstractNode;
import org.openide.nodes.ChildFactory;
import org.openide.nodes.Children;
import org.openide.nodes.Node;
import org.openide.util.lookup.Lookups;

import javax.swing.*;
import java.util.List;

public class TodoProjectLogicalView implements LogicalViewProvider {

    private final TodoProject project;

    public TodoProjectLogicalView(TodoProject project) {
        this.project = project;
    }

    @Override
    public Node createLogicalView() {
        return new TodoProjectNode(project);
    }

    @Override
    public Node findPath(Node root, Object target) {
        // For navigating to specific files
        return null;
    }

    private static class TodoProjectNode extends AbstractNode {

        private final TodoProject project;

        public TodoProjectNode(TodoProject project) {
            super(
                Children.create(new TodoProjectChildren(project), true),
                Lookups.singleton(project)
            );
            this.project = project;
            setDisplayName(ProjectUtils.getInformation(project).getDisplayName());
            setIconBaseWithExtension("com/example/todoproj/project.png");
        }

        @Override
        public Action[] getActions(boolean context) {
            return new Action[]{
                new AbstractAction("Refresh") {
                    @Override
                    public void actionPerformed(ActionEvent e) {
                        // Refresh project
                    }
                },
                null,  // Separator
                CommonProjectActions.closeProjectAction(),
                CommonProjectActions.deleteProjectAction()
            };
        }
    }

    private static class TodoProjectChildren extends ChildFactory<FileObject> {

        private final TodoProject project;

        public TodoProjectChildren(TodoProject project) {
            this.project = project;
        }

        @Override
        protected boolean createKeys(List<FileObject> toPopulate) {
            FileObject projectDir = project.getProjectDirectory();

            // Add subfolders
            FileObject tasks = projectDir.getFileObject("tasks");
            if (tasks != null) {
                toPopulate.add(tasks);
            }

            FileObject archive = projectDir.getFileObject("archive");
            if (archive != null) {
                toPopulate.add(archive);
            }

            return true;
        }

        @Override
        protected Node createNodeForKey(FileObject key) {
            return DataFolder.findFolder(key).getNodeDelegate();
        }
    }
}
```

### Step 5: Project Template

Create a wizard for creating new TodoProjects:

```java
@TemplateRegistration(
    folder = "Project/Samples",
    displayName = "#TodoProject_displayName",
    description = "resources/TodoProjectDescription.html",
    iconBase = "com/example/todoproj/project.png",
    content = "TodoProjectTemplate.zip"
)
@Messages("TodoProject_displayName=Todo Project")
public class TodoProjectWizard {
    // Wizard implementation
}
```

Now users can create TodoProjects via **File → New Project → Samples → Todo Project**!

## 35.6 Build Integration

Integrate with build systems:

### Running a Build

```java
import org.netbeans.spi.project.ActionProvider;

ActionProvider actionProvider = project.getLookup().lookup(ActionProvider.class);

if (actionProvider != null) {
    // Check if action is supported
    if (actionProvider.isActionEnabled(ActionProvider.COMMAND_BUILD, context)) {
        // Run build
        actionProvider.invokeAction(ActionProvider.COMMAND_BUILD, context);
    }
}
```

### Common Actions

```java
// Build
ActionProvider.COMMAND_BUILD

// Clean
ActionProvider.COMMAND_CLEAN

// Rebuild
ActionProvider.COMMAND_REBUILD

// Run
ActionProvider.COMMAND_RUN

// Debug
ActionProvider.COMMAND_DEBUG

// Test
ActionProvider.COMMAND_TEST
```

### Custom Build Action

```java
@ActionID(category = "Build", id = "com.example.CustomBuildAction")
@ActionRegistration(displayName = "#CTL_CustomBuildAction")
@ActionReference(path = "Projects/Actions", position = 200)
@Messages("CTL_CustomBuildAction=Custom Build")
public class CustomBuildAction implements ActionListener {

    private final Project project;

    public CustomBuildAction(Project project) {
        this.project = project;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        RequestProcessor.getDefault().post(() -> {
            try {
                // Run custom build
                InputOutput io = IOProvider.getDefault().getIO("Build", false);
                io.getOut().println("Building " +
                    ProjectUtils.getInformation(project).getDisplayName());

                // Execute build commands
                executeBuild(project);

                io.getOut().println("Build successful!");

            } catch (Exception ex) {
                // Show error
            }
        });
    }

    private void executeBuild(Project project) throws Exception {
        // Custom build logic
        FileObject projectDir = project.getProjectDirectory();

        // Example: Run external tool
        ProcessBuilder pb = new ProcessBuilder("make", "build");
        pb.directory(FileUtil.toFile(projectDir));
        pb.redirectErrorStream(true);

        Process process = pb.start();
        int exitCode = process.waitFor();

        if (exitCode != 0) {
            throw new Exception("Build failed with exit code: " + exitCode);
        }
    }
}
```

## 35.7 Extending Existing Projects

Add custom functionality to existing project types:

### Adding Project Properties

```java
@ProjectServiceProvider(
    service = AuxiliaryConfiguration.class,
    projectType = "org-netbeans-modules-maven"  // Maven projects only
)
public class MyProjectExtension implements AuxiliaryConfiguration {

    private final Project project;

    public MyProjectExtension(Project project) {
        this.project = project;
    }

    // Store/retrieve custom project properties
    @Override
    public Element getConfigurationFragment(String elementName, String namespace, boolean shared) {
        // Return custom configuration
        return null;
    }

    @Override
    public void putConfigurationFragment(Element fragment, boolean shared) {
        // Store custom configuration
    }

    @Override
    public boolean removeConfigurationFragment(String elementName, String namespace, boolean shared) {
        // Remove configuration
        return false;
    }
}
```

### Adding Context Menu Items

```java
@ActionID(category = "Project", id = "com.example.MyProjectAction")
@ActionRegistration(displayName = "#CTL_MyProjectAction")
@ActionReference(
    path = "Projects/org-netbeans-modules-maven/Actions",  // Maven projects
    position = 100
)
@Messages("CTL_MyProjectAction=My Custom Action")
public class MyProjectAction implements ActionListener {

    private final Project project;

    public MyProjectAction(Project project) {
        this.project = project;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // Action for Maven projects
    }
}
```

## Common Pitfalls

### 1. Not Checking for Null

```java
// BAD: Assuming project exists
Project project = FileOwnerQuery.getOwner(file);
String name = ProjectUtils.getInformation(project).getDisplayName();  // NPE!

// GOOD: Check for null
Project project = FileOwnerQuery.getOwner(file);
if (project != null) {
    String name = ProjectUtils.getInformation(project).getDisplayName();
}
```

### 2. Accessing Project on EDT

```java
// BAD: Expensive project operation on EDT
ActionProvider.invokeAction(...);  // Might be slow!

// GOOD: Run in background
RequestProcessor.getDefault().post(() -> {
    ActionProvider.invokeAction(...);
});
```

### 3. Not Handling Missing Dependencies

```java
// BAD: Assuming dependency is available
NbMavenProject mvn = project.getLookup().lookup(NbMavenProject.class);
mvn.getMavenProject();  // NPE if not a Maven project!

// GOOD: Check type first
if (project.getLookup().lookup(NbMavenProject.class) != null) {
    // It's a Maven project
}
```

## Pro Tips

### 1. Use Project-Specific Utilities

```java
// Get project sources
Sources sources = ProjectUtils.getSources(project);

// Get project information
ProjectInformation info = ProjectUtils.getInformation(project);

// Get project preferences
Preferences prefs = ProjectUtils.getPreferences(project, MyClass.class, true);
```

### 2. Listen for Project Events

```java
OpenProjects.getDefault().addPropertyChangeListener(evt -> {
    if (OpenProjects.PROPERTY_OPEN_PROJECTS.equals(evt.getPropertyName())) {
        Project[] projects = OpenProjects.getDefault().getOpenProjects();
        System.out.println("Now have " + projects.length + " open projects");
    }
});
```

### 3. Cache Project Information

```java
// Cache expensive lookups
private Map<Project, MyProjectInfo> cache = new WeakHashMap<>();

public MyProjectInfo getInfo(Project project) {
    return cache.computeIfAbsent(project, p -> {
        // Expensive computation
        return computeInfo(p);
    });
}
```

### 4. Support Multiple Project Types

```java
// Check project type
if (project.getLookup().lookup(NbMavenProject.class) != null) {
    // Maven project
} else if (project.getLookup().lookup(NbGradleProject.class) != null) {
    // Gradle project
} else {
    // Other project type
}
```

## Further Reading

- **Project API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-projectapi/
  Complete Project API documentation

- **Project UI API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-projectuiapi/
  Project UI components

- **Custom Project Tutorial**: https://netbeans.apache.org/tutorials/nbm-projecttype.html
  Creating custom project types

## Summary

In this chapter, you learned:

- **Project API**: Working with projects programmatically
- **Finding projects**: From files, nodes, or all open projects
- **Project information**: Name, icon, sources, classpath, dependencies
- **Project actions**: Context-sensitive project operations
- **Custom projects**: Creating your own project types
- **Build integration**: Running builds and external tools
- **Extending projects**: Adding features to existing project types

The Project API is essential for building IDE plugins that work with code. Whether you're creating build tools, code generators, or analysis plugins, you'll interact with projects constantly.

## Up Next

In **Chapter 36: Code Generation and Templates**, we'll learn how to generate code, create file templates, and build wizards for scaffolding projects!

---

**Navigation:**
- [Previous: Chapter 34 - Editor Integration](chapter-34-editor-integration.md)
- [Next: Chapter 36 - Code Generation and Templates](chapter-36-code-generation-templates.md)
- [Back to README](../../README.md)
