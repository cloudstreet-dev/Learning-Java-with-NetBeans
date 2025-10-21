# Chapter 38: Version Control Integration

> "In theory, there is no difference between theory and practice. In practice, there is. That's why we use version control." — Anonymous Developer

Welcome to the chapter where we learn to make Git and friends even friendlier! Version control is the backbone of modern software development—it's the safety net that lets us experiment without fear, the time machine that lets us undo mistakes, and the collaboration tool that lets teams work together without stepping on each other's toes.

NetBeans has excellent built-in support for Git, Subversion, and Mercurial. But what if we could make it better? What if we could add custom VCS features tailored to our workflow? That's exactly what we're going to do!

In this chapter, we'll explore:
- The NetBeans VCS API architecture
- Integrating with Git programmatically
- Creating custom VCS actions
- Building commit annotations and decorators
- File status badges and annotations
- VCS-aware project features
- A comprehensive mini-project: A TODO-aware Git plugin

Let's dive into the wonderful world of version control!

## Understanding the NetBeans VCS Architecture

NetBeans uses a provider-based VCS system. Different version control systems (Git, SVN, Mercurial) all implement the same core interfaces, which means your plugins can work with any VCS!

### The VCS Layers

```
┌──────────────────────────────────┐
│   NetBeans UI (VCS Menu/Views)   │  <- What users see
├──────────────────────────────────┤
│   VCS SPI (Versioning API)       │  <- What plugins extend
├──────────────────────────────────┤
│   VCS Implementations             │  <- Git, SVN, etc.
│   (Git Module, SVN Module, etc.) │
└──────────────────────────────────┘
```

The key concepts:
- **VCSContext**: Represents a set of files/folders in a VCS
- **VersioningSystem**: The VCS implementation (Git, SVN, etc.)
- **FileInformation**: Status of a file (modified, added, conflicted, etc.)
- **VCSAnnotator**: Provides visual decorations for files
- **VCSInterceptor**: Intercepts file operations

Think of it like a plugin architecture within a plugin architecture. Very meta!

## Accessing VCS Information

Let's start by reading VCS status of files:

```java
package com.example.vcs;

import java.io.File;
import java.util.*;
import org.netbeans.modules.versioning.core.api.VCSFileProxy;
import org.netbeans.modules.versioning.core.api.VersioningSupport;
import org.netbeans.modules.versioning.util.Utils;
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;

public class VCSStatusReader {

    public static String getFileStatus(FileObject file) {
        if (file == null) {
            return "Unknown";
        }

        File javaFile = FileUtil.toFile(file);
        if (javaFile == null) {
            return "Not on disk";
        }

        VCSFileProxy proxy = VCSFileProxy.createFileProxy(javaFile);

        // Check if file is versioned
        if (!VersioningSupport.isVersioned(proxy)) {
            return "Not versioned";
        }

        // Get versioning system
        VersioningSystem system = VersioningSupport.getOwner(proxy);
        if (system == null) {
            return "No VCS";
        }

        // Get file status
        FileInformation info = system.getFileInformation(proxy);
        if (info == null) {
            return "Unknown";
        }

        return getStatusName(info.getStatus());
    }

    private static String getStatusName(int status) {
        if ((status & FileInformation.STATUS_VERSIONED_UPTODATE) != 0) {
            return "Up to date";
        }
        if ((status & FileInformation.STATUS_VERSIONED_ADDEDLOCALLY) != 0) {
            return "Added";
        }
        if ((status & FileInformation.STATUS_VERSIONED_MODIFIEDLOCALLY) != 0) {
            return "Modified";
        }
        if ((status & FileInformation.STATUS_VERSIONED_DELETEDLOCALLY) != 0) {
            return "Deleted";
        }
        if ((status & FileInformation.STATUS_VERSIONED_CONFLICT) != 0) {
            return "Conflict";
        }
        if ((status & FileInformation.STATUS_NOTVERSIONED_NEWLOCALLY) != 0) {
            return "Unversioned";
        }
        if ((status & FileInformation.STATUS_VERSIONED_REMOVEDLOCALLY) != 0) {
            return "Removed";
        }
        return "Unknown";
    }

    public static boolean isModified(FileObject file) {
        String status = getFileStatus(file);
        return status.equals("Modified") || status.equals("Added") || status.equals("Deleted");
    }

    public static List<FileObject> getModifiedFiles(FileObject root) {
        List<FileObject> modified = new ArrayList<>();

        Enumeration<? extends FileObject> children = root.getChildren(true);
        while (children.hasMoreElements()) {
            FileObject child = children.nextElement();
            if (child.isData() && isModified(child)) {
                modified.add(child);
            }
        }

        return modified;
    }
}
```

Now we can easily check if files are modified, added, or have other VCS statuses!

## Working with Git Directly

Let's interact with Git programmatically. NetBeans provides a Git API:

```java
package com.example.vcs.git;

import java.io.File;
import java.util.*;
import org.netbeans.libs.git.*;
import org.netbeans.libs.git.progress.*;
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;

public class GitOperations {

    public static GitClient getGitClient(FileObject file) throws GitException {
        File javaFile = FileUtil.toFile(file);
        if (javaFile == null) {
            return null;
        }

        File gitRoot = findGitRoot(javaFile);
        if (gitRoot == null) {
            return null;
        }

        return GitRepository.getInstance(gitRoot).createClient();
    }

    private static File findGitRoot(File file) {
        File current = file.isDirectory() ? file : file.getParentFile();

        while (current != null) {
            File gitDir = new File(current, ".git");
            if (gitDir.exists() && gitDir.isDirectory()) {
                return current;
            }
            current = current.getParentFile();
        }

        return null;
    }

    public static String getCurrentBranch(FileObject file) throws GitException {
        GitClient client = getGitClient(file);
        if (client == null) {
            return null;
        }

        try {
            GitBranch branch = client.getBranches(false, new NullProgressMonitor()).get(Constants.HEAD);
            return branch != null ? branch.getName() : "unknown";
        } finally {
            client.release();
        }
    }

    public static List<String> getAllBranches(FileObject file) throws GitException {
        GitClient client = getGitClient(file);
        if (client == null) {
            return Collections.emptyList();
        }

        try {
            Map<String, GitBranch> branches = client.getBranches(false, new NullProgressMonitor());
            List<String> branchNames = new ArrayList<>();

            for (GitBranch branch : branches.values()) {
                if (!branch.getName().equals(Constants.HEAD)) {
                    branchNames.add(branch.getName());
                }
            }

            return branchNames;
        } finally {
            client.release();
        }
    }

    public static GitStatus getStatus(FileObject file) throws GitException {
        GitClient client = getGitClient(file);
        if (client == null) {
            return null;
        }

        try {
            File javaFile = FileUtil.toFile(file);
            File[] files = { javaFile };

            Map<File, GitStatus> statuses = client.getStatus(files, new NullProgressMonitor());
            return statuses.get(javaFile);
        } finally {
            client.release();
        }
    }

    public static void stageFile(FileObject file) throws GitException {
        GitClient client = getGitClient(file);
        if (client == null) {
            throw new GitException("Not a Git repository");
        }

        try {
            File javaFile = FileUtil.toFile(file);
            File[] files = { javaFile };

            client.add(files, new NullProgressMonitor());
        } finally {
            client.release();
        }
    }

    public static void commit(FileObject root, String message, File[] files) throws GitException {
        GitClient client = getGitClient(root);
        if (client == null) {
            throw new GitException("Not a Git repository");
        }

        try {
            client.commit(files, message, null, null, new NullProgressMonitor());
        } finally {
            client.release();
        }
    }

    public static List<GitRevisionInfo> getLog(FileObject file, int limit) throws GitException {
        GitClient client = getGitClient(file);
        if (client == null) {
            return Collections.emptyList();
        }

        try {
            SearchCriteria criteria = new SearchCriteria();
            criteria.setLimit(limit);

            GitRevisionInfo[] revisions = client.log(criteria, new NullProgressMonitor());
            return Arrays.asList(revisions);
        } finally {
            client.release();
        }
    }

    private static class NullProgressMonitor extends DefaultProgressMonitor {
        // Simple monitor that doesn't report progress
    }
}
```

Now we can do Git operations directly from our plugin!

## Creating Custom VCS Actions

Let's create a custom Git action—one that commits only files containing TODO comments:

```java
package com.example.vcs.actions;

import com.example.vcs.git.GitOperations;
import java.awt.event.ActionEvent;
import java.io.*;
import java.util.*;
import javax.swing.*;
import org.netbeans.libs.git.GitException;
import org.openide.awt.*;
import org.openide.filesystems.*;
import org.openide.loaders.DataObject;
import org.openide.nodes.Node;
import org.openide.util.*;

@ActionID(
    category = "Versioning",
    id = "com.example.vcs.actions.CommitTodoFilesAction"
)
@ActionRegistration(
    displayName = "#CTL_CommitTodoFilesAction"
)
@ActionReference(path = "Menu/Versioning", position = 100)
@NbBundle.Messages("CTL_CommitTodoFilesAction=Commit TODO Files")
public class CommitTodoFilesAction implements ActionListener {

    private final List<DataObject> context;

    public CommitTodoFilesAction(List<DataObject> context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (context.isEmpty()) {
            return;
        }

        // Find files with TODO comments
        List<File> todoFiles = findFilesWithTodos();

        if (todoFiles.isEmpty()) {
            JOptionPane.showMessageDialog(null,
                "No files with TODO comments found",
                "No TODOs",
                JOptionPane.INFORMATION_MESSAGE);
            return;
        }

        // Ask for commit message
        String message = JOptionPane.showInputDialog(null,
            "Found " + todoFiles.size() + " files with TODOs.\nCommit message:",
            "Commit TODO Files",
            JOptionPane.QUESTION_MESSAGE);

        if (message == null || message.trim().isEmpty()) {
            return;  // User cancelled
        }

        // Commit the files
        try {
            FileObject root = context.get(0).getPrimaryFile();
            while (root.getParent() != null && !root.getPath().endsWith(".git")) {
                root = root.getParent();
            }

            GitOperations.commit(root, message, todoFiles.toArray(new File[0]));

            JOptionPane.showMessageDialog(null,
                "Successfully committed " + todoFiles.size() + " files with TODOs",
                "Success",
                JOptionPane.INFORMATION_MESSAGE);

        } catch (GitException ex) {
            Exceptions.printStackTrace(ex);
            JOptionPane.showMessageDialog(null,
                "Error committing: " + ex.getMessage(),
                "Error",
                JOptionPane.ERROR_MESSAGE);
        }
    }

    private List<File> findFilesWithTodos() {
        List<File> result = new ArrayList<>();

        for (DataObject dob : context) {
            FileObject fo = dob.getPrimaryFile();
            if (fo.isFolder()) {
                // Recursively scan folder
                scanFolder(fo, result);
            } else {
                if (containsTodo(fo)) {
                    File file = FileUtil.toFile(fo);
                    if (file != null) {
                        result.add(file);
                    }
                }
            }
        }

        return result;
    }

    private void scanFolder(FileObject folder, List<File> result) {
        for (FileObject child : folder.getChildren()) {
            if (child.isFolder()) {
                scanFolder(child, result);
            } else if (containsTodo(child)) {
                File file = FileUtil.toFile(child);
                if (file != null) {
                    result.add(file);
                }
            }
        }
    }

    private boolean containsTodo(FileObject file) {
        if (!file.getMIMEType().startsWith("text/")) {
            return false;  // Not a text file
        }

        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(file.getInputStream()))) {

            String line;
            while ((line = reader.readLine()) != null) {
                if (line.contains("TODO")) {
                    return true;
                }
            }

        } catch (IOException e) {
            // Ignore files we can't read
        }

        return false;
    }
}
```

Now developers can right-click and select **Versioning > Commit TODO Files** to commit all files that have TODO comments in one go!

## File Status Annotations

Let's create custom file annotations that show VCS status with emoji:

```java
package com.example.vcs.annotations;

import java.awt.Color;
import java.awt.Image;
import javax.swing.Action;
import org.netbeans.modules.versioning.spi.*;
import org.netbeans.modules.versioning.core.api.VCSFileProxy;
import org.openide.util.ImageUtilities;

public class TodoVCSAnnotator extends VCSAnnotator {

    private static final Color MODIFIED_COLOR = new Color(0, 0, 255);  // Blue
    private static final Color ADDED_COLOR = new Color(0, 128, 0);     // Green
    private static final Color CONFLICT_COLOR = new Color(255, 0, 0);  // Red

    @Override
    public String annotateName(String name, VCSContext context) {
        // Add emoji to file names based on status
        FileInformation info = getFileInformation(context);
        if (info == null) {
            return name;
        }

        int status = info.getStatus();

        if ((status & FileInformation.STATUS_VERSIONED_MODIFIEDLOCALLY) != 0) {
            return name + " ✏️";  // Modified
        }
        if ((status & FileInformation.STATUS_VERSIONED_ADDEDLOCALLY) != 0) {
            return name + " ✨";  // Added
        }
        if ((status & FileInformation.STATUS_VERSIONED_CONFLICT) != 0) {
            return name + " ⚠️";   // Conflict
        }
        if ((status & FileInformation.STATUS_NOTVERSIONED_NEWLOCALLY) != 0) {
            return name + " ❓";  // Unversioned
        }

        return name;
    }

    @Override
    public Color annotateNameHtml(String name, VCSContext context) {
        FileInformation info = getFileInformation(context);
        if (info == null) {
            return null;
        }

        int status = info.getStatus();

        if ((status & FileInformation.STATUS_VERSIONED_MODIFIEDLOCALLY) != 0) {
            return MODIFIED_COLOR;
        }
        if ((status & FileInformation.STATUS_VERSIONED_ADDEDLOCALLY) != 0) {
            return ADDED_COLOR;
        }
        if ((status & FileInformation.STATUS_VERSIONED_CONFLICT) != 0) {
            return CONFLICT_COLOR;
        }

        return null;
    }

    @Override
    public Image annotateIcon(Image icon, VCSContext context) {
        FileInformation info = getFileInformation(context);
        if (info == null) {
            return icon;
        }

        int status = info.getStatus();
        Image badge = null;

        if ((status & FileInformation.STATUS_VERSIONED_MODIFIEDLOCALLY) != 0) {
            badge = ImageUtilities.loadImage("com/example/vcs/resources/modified-badge.png");
        } else if ((status & FileInformation.STATUS_VERSIONED_ADDEDLOCALLY) != 0) {
            badge = ImageUtilities.loadImage("com/example/vcs/resources/added-badge.png");
        } else if ((status & FileInformation.STATUS_VERSIONED_CONFLICT) != 0) {
            badge = ImageUtilities.loadImage("com/example/vcs/resources/conflict-badge.png");
        }

        if (badge != null) {
            return ImageUtilities.mergeImages(icon, badge, 8, 8);
        }

        return icon;
    }

    @Override
    public Action[] getActions(VCSContext context, VCSAnnotator.ActionDestination destination) {
        // Return custom actions for files
        return new Action[] {
            // Add custom actions here
        };
    }

    private FileInformation getFileInformation(VCSContext context) {
        // Get file information from versioning system
        // Implementation depends on specific VCS
        return null;  // Simplified for example
    }
}
```

## Commit Message Templates

Let's create a plugin that provides smart commit message templates based on file changes:

```java
package com.example.vcs.commit;

import java.io.*;
import java.util.*;
import java.util.regex.*;
import org.openide.filesystems.FileObject;
import org.openide.filesystems.FileUtil;

public class CommitMessageGenerator {

    private static final Pattern TODO_PATTERN = Pattern.compile("TODO:?\\s*(.+)");
    private static final Pattern BUG_PATTERN = Pattern.compile("BUG:?\\s*(.+)");
    private static final Pattern FIXME_PATTERN = Pattern.compile("FIXME:?\\s*(.+)");

    public static String generateCommitMessage(List<FileObject> modifiedFiles) {
        StringBuilder message = new StringBuilder();

        // Analyze changes
        Set<String> addedFiles = new HashSet<>();
        Set<String> modifiedFileNames = new HashSet<>();
        Set<String> deletedFiles = new HashSet<>();
        List<String> todos = new ArrayList<>();

        for (FileObject file : modifiedFiles) {
            String status = VCSStatusReader.getFileStatus(file);
            String fileName = file.getNameExt();

            switch (status) {
                case "Added":
                    addedFiles.add(fileName);
                    break;
                case "Modified":
                    modifiedFileNames.add(fileName);
                    extractTodos(file, todos);
                    break;
                case "Deleted":
                    deletedFiles.add(fileName);
                    break;
            }
        }

        // Generate summary
        if (!addedFiles.isEmpty()) {
            message.append("Add ");
            message.append(String.join(", ", addedFiles));
            message.append("\n\n");
        }

        if (!modifiedFileNames.isEmpty()) {
            message.append("Update ");
            message.append(String.join(", ", modifiedFileNames));
            message.append("\n\n");
        }

        if (!deletedFiles.isEmpty()) {
            message.append("Remove ");
            message.append(String.join(", ", deletedFiles));
            message.append("\n\n");
        }

        // Add TODOs found
        if (!todos.isEmpty()) {
            message.append("TODOs addressed:\n");
            for (String todo : todos) {
                message.append("- ").append(todo).append("\n");
            }
        }

        return message.toString().trim();
    }

    private static void extractTodos(FileObject file, List<String> todos) {
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(file.getInputStream()))) {

            String line;
            while ((line = reader.readLine()) != null) {
                Matcher todoMatcher = TODO_PATTERN.matcher(line);
                if (todoMatcher.find()) {
                    todos.add(todoMatcher.group(1).trim());
                }

                Matcher fixmeMatcher = FIXME_PATTERN.matcher(line);
                if (fixmeMatcher.find()) {
                    todos.add("FIXME: " + fixmeMatcher.group(1).trim());
                }
            }

        } catch (IOException e) {
            // Ignore files we can't read
        }
    }

    public static String generateConventionalCommit(List<FileObject> modifiedFiles, String type) {
        // Generate a conventional commit message
        // Format: <type>(<scope>): <description>

        String scope = determineScope(modifiedFiles);
        String description = generateDescription(modifiedFiles);

        StringBuilder message = new StringBuilder();
        message.append(type).append("(").append(scope).append("): ");
        message.append(description);

        return message.toString();
    }

    private static String determineScope(List<FileObject> files) {
        // Determine scope from file paths
        if (files.isEmpty()) {
            return "general";
        }

        // Find common parent folder
        FileObject firstFile = files.get(0);
        FileObject parent = firstFile.getParent();

        if (parent != null) {
            return parent.getName();
        }

        return "general";
    }

    private static String generateDescription(List<FileObject> files) {
        if (files.isEmpty()) {
            return "update files";
        }

        if (files.size() == 1) {
            return "update " + files.get(0).getNameExt();
        }

        return "update " + files.size() + " files";
    }
}
```

## Branch-Aware Features

Let's create a feature that warns when committing to the main branch:

```java
package com.example.vcs.commit;

import com.example.vcs.git.GitOperations;
import javax.swing.JOptionPane;
import org.netbeans.libs.git.GitException;
import org.netbeans.modules.versioning.spi.*;
import org.openide.filesystems.FileObject;
import org.openide.util.Exceptions;

public class BranchProtectionHook implements VCSCommitHook {

    private static final String[] PROTECTED_BRANCHES = { "main", "master", "production" };

    @Override
    public VCSCommitFilter beforeCommit(VCSCommitFilter filter) {
        // Check current branch
        FileObject root = filter.getRootFile();

        try {
            String currentBranch = GitOperations.getCurrentBranch(root);

            if (isProtectedBranch(currentBranch)) {
                int result = JOptionPane.showConfirmDialog(null,
                    "You are about to commit to the '" + currentBranch + "' branch.\n" +
                    "This is a protected branch. Are you sure?",
                    "Protected Branch Warning",
                    JOptionPane.YES_NO_OPTION,
                    JOptionPane.WARNING_MESSAGE);

                if (result != JOptionPane.YES_OPTION) {
                    // Cancel commit
                    return null;
                }
            }

        } catch (GitException ex) {
            Exceptions.printStackTrace(ex);
        }

        return filter;
    }

    @Override
    public void afterCommit(VCSCommitFilter filter) {
        // Nothing to do after commit
    }

    private boolean isProtectedBranch(String branch) {
        for (String protected Branch : PROTECTED_BRANCHES) {
            if (protectedBranch.equalsIgnoreCase(branch)) {
                return true;
            }
        }
        return false;
    }
}
```

## Mini-Project: TODO-Aware Git Integration

Let's build a comprehensive plugin that integrates TODO tracking with Git!

### TODO Commit Panel

```java
package com.example.vcs.ui;

import com.example.vcs.commit.CommitMessageGenerator;
import com.example.vcs.git.GitOperations;
import java.awt.*;
import java.io.File;
import java.util.*;
import java.util.List;
import javax.swing.*;
import javax.swing.table.*;
import org.netbeans.libs.git.GitException;
import org.openide.filesystems.*;
import org.openide.util.Exceptions;
import org.openide.windows.TopComponent;

@TopComponent.Description(
    preferredID = "TodoCommitTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(
    mode = "output",
    openAtStartup = false
)
public class TodoCommitTopComponent extends TopComponent {

    private JTable fileTable;
    private TodoFileTableModel tableModel;
    private JTextArea commitMessageArea;
    private JButton generateMessageButton;
    private JButton commitButton;
    private FileObject projectRoot;

    public TodoCommitTopComponent() {
        initComponents();
        setName("TODO Commit Panel");
        setToolTipText("Commit files with TODO tracking");
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Create split pane
        JSplitPane splitPane = new JSplitPane(JSplitPane.VERTICAL_SPLIT);

        // Top: File table
        tableModel = new TodoFileTableModel();
        fileTable = new JTable(tableModel);
        fileTable.setSelectionMode(ListSelectionModel.MULTIPLE_INTERVAL_SELECTION);

        JScrollPane tableScroll = new JScrollPane(fileTable);
        splitPane.setTopComponent(tableScroll);

        // Bottom: Commit message panel
        JPanel bottomPanel = new JPanel(new BorderLayout());

        commitMessageArea = new JTextArea(5, 40);
        commitMessageArea.setLineWrap(true);
        commitMessageArea.setWrapStyleWord(true);

        JScrollPane textScroll = new JScrollPane(commitMessageArea);
        bottomPanel.add(textScroll, BorderLayout.CENTER);

        // Buttons
        JPanel buttonPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT));

        generateMessageButton = new JButton("Generate Message");
        generateMessageButton.addActionListener(e -> generateCommitMessage());
        buttonPanel.add(generateMessageButton);

        commitButton = new JButton("Commit");
        commitButton.addActionListener(e -> performCommit());
        buttonPanel.add(commitButton);

        bottomPanel.add(buttonPanel, BorderLayout.SOUTH);

        splitPane.setBottomComponent(bottomPanel);
        splitPane.setDividerLocation(300);

        add(splitPane, BorderLayout.CENTER);

        // Toolbar
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        JButton refreshButton = new JButton("Refresh");
        refreshButton.addActionListener(e -> refreshFiles());
        toolbar.add(refreshButton);

        add(toolbar, BorderLayout.NORTH);
    }

    public void setProjectRoot(FileObject root) {
        this.projectRoot = root;
        refreshFiles();
    }

    private void refreshFiles() {
        if (projectRoot == null) {
            return;
        }

        List<FileObject> modifiedFiles = findModifiedFiles(projectRoot);
        tableModel.setFiles(modifiedFiles);
    }

    private List<FileObject> findModifiedFiles(FileObject root) {
        List<FileObject> result = new ArrayList<>();
        scanForModified(root, result);
        return result;
    }

    private void scanForModified(FileObject folder, List<FileObject> result) {
        for (FileObject child : folder.getChildren()) {
            if (child.isFolder()) {
                if (!child.getName().equals(".git")) {
                    scanForModified(child, result);
                }
            } else {
                String status = VCSStatusReader.getFileStatus(child);
                if (status.equals("Modified") || status.equals("Added")) {
                    result.add(child);
                }
            }
        }
    }

    private void generateCommitMessage() {
        int[] selectedRows = fileTable.getSelectedRows();
        if (selectedRows.length == 0) {
            JOptionPane.showMessageDialog(this,
                "Please select files to include in commit",
                "No Files Selected",
                JOptionPane.WARNING_MESSAGE);
            return;
        }

        List<FileObject> selectedFiles = new ArrayList<>();
        for (int row : selectedRows) {
            selectedFiles.add(tableModel.getFileAt(row));
        }

        String message = CommitMessageGenerator.generateCommitMessage(selectedFiles);
        commitMessageArea.setText(message);
    }

    private void performCommit() {
        int[] selectedRows = fileTable.getSelectedRows();
        if (selectedRows.length == 0) {
            JOptionPane.showMessageDialog(this,
                "Please select files to commit",
                "No Files Selected",
                JOptionPane.WARNING_MESSAGE);
            return;
        }

        String message = commitMessageArea.getText().trim();
        if (message.isEmpty()) {
            JOptionPane.showMessageDialog(this,
                "Please enter a commit message",
                "No Message",
                JOptionPane.WARNING_MESSAGE);
            return;
        }

        try {
            List<File> filesToCommit = new ArrayList<>();
            for (int row : selectedRows) {
                FileObject fo = tableModel.getFileAt(row);
                File file = FileUtil.toFile(fo);
                if (file != null) {
                    filesToCommit.add(file);
                }
            }

            GitOperations.commit(projectRoot, message,
                filesToCommit.toArray(new File[0]));

            JOptionPane.showMessageDialog(this,
                "Successfully committed " + filesToCommit.size() + " files",
                "Success",
                JOptionPane.INFORMATION_MESSAGE);

            refreshFiles();
            commitMessageArea.setText("");

        } catch (GitException ex) {
            Exceptions.printStackTrace(ex);
            JOptionPane.showMessageDialog(this,
                "Error committing: " + ex.getMessage(),
                "Error",
                JOptionPane.ERROR_MESSAGE);
        }
    }

    private static class TodoFileTableModel extends AbstractTableModel {

        private final String[] columnNames = {
            "File", "Status", "TODO Count", "Path"
        };

        private final List<FileData> files = new ArrayList<>();

        @Override
        public int getRowCount() {
            return files.size();
        }

        @Override
        public int getColumnCount() {
            return columnNames.length;
        }

        @Override
        public String getColumnName(int column) {
            return columnNames[column];
        }

        @Override
        public Object getValueAt(int row, int col) {
            FileData data = files.get(row);
            switch (col) {
                case 0: return data.name;
                case 1: return data.status;
                case 2: return data.todoCount;
                case 3: return data.path;
                default: return "";
            }
        }

        public void setFiles(List<FileObject> fileObjects) {
            files.clear();

            for (FileObject fo : fileObjects) {
                FileData data = new FileData();
                data.file = fo;
                data.name = fo.getNameExt();
                data.status = VCSStatusReader.getFileStatus(fo);
                data.todoCount = countTodos(fo);
                data.path = fo.getPath();

                files.add(data);
            }

            fireTableDataChanged();
        }

        public FileObject getFileAt(int row) {
            return files.get(row).file;
        }

        private int countTodos(FileObject file) {
            int count = 0;

            try (BufferedReader reader = new BufferedReader(
                    new InputStreamReader(file.getInputStream()))) {

                String line;
                while ((line = reader.readLine()) != null) {
                    if (line.contains("TODO")) {
                        count++;
                    }
                }

            } catch (Exception e) {
                // Ignore
            }

            return count;
        }
    }

    private static class FileData {
        FileObject file;
        String name;
        String status;
        int todoCount;
        String path;
    }
}
```

### Git History View with TODO Tracking

```java
package com.example.vcs.ui;

import com.example.vcs.git.GitOperations;
import java.awt.*;
import java.util.List;
import javax.swing.*;
import javax.swing.table.*;
import org.netbeans.libs.git.*;
import org.openide.filesystems.FileObject;
import org.openide.util.Exceptions;
import org.openide.windows.TopComponent;

@TopComponent.Description(
    preferredID = "GitHistoryTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(
    mode = "output",
    openAtStartup = false
)
public class GitHistoryTopComponent extends TopComponent {

    private JTable historyTable;
    private HistoryTableModel tableModel;
    private JTextArea detailsArea;
    private FileObject projectRoot;

    public GitHistoryTopComponent() {
        initComponents();
        setName("Git History");
        setToolTipText("View Git commit history");
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        JSplitPane splitPane = new JSplitPane(JSplitPane.VERTICAL_SPLIT);

        // Top: History table
        tableModel = new HistoryTableModel();
        historyTable = new JTable(tableModel);
        historyTable.getSelectionModel().addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting()) {
                showCommitDetails();
            }
        });

        JScrollPane tableScroll = new JScrollPane(historyTable);
        splitPane.setTopComponent(tableScroll);

        // Bottom: Details
        detailsArea = new JTextArea();
        detailsArea.setEditable(false);
        detailsArea.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 12));

        JScrollPane detailsScroll = new JScrollPane(detailsArea);
        splitPane.setBottomComponent(detailsScroll);

        splitPane.setDividerLocation(200);
        add(splitPane, BorderLayout.CENTER);
    }

    public void setProjectRoot(FileObject root) {
        this.projectRoot = root;
        loadHistory();
    }

    private void loadHistory() {
        if (projectRoot == null) {
            return;
        }

        try {
            List<GitRevisionInfo> log = GitOperations.getLog(projectRoot, 100);
            tableModel.setCommits(log);
        } catch (GitException ex) {
            Exceptions.printStackTrace(ex);
        }
    }

    private void showCommitDetails() {
        int selectedRow = historyTable.getSelectedRow();
        if (selectedRow < 0) {
            return;
        }

        GitRevisionInfo commit = tableModel.getCommitAt(selectedRow);
        if (commit == null) {
            return;
        }

        StringBuilder details = new StringBuilder();
        details.append("Commit: ").append(commit.getRevision()).append("\n");
        details.append("Author: ").append(commit.getAuthor().toString()).append("\n");
        details.append("Date: ").append(commit.getCommitTime()).append("\n");
        details.append("\n");
        details.append(commit.getFullMessage());

        detailsArea.setText(details.toString());
    }

    private static class HistoryTableModel extends AbstractTableModel {

        private final String[] columnNames = { "Date", "Author", "Message" };
        private final List<GitRevisionInfo> commits = new ArrayList<>();

        @Override
        public int getRowCount() {
            return commits.size();
        }

        @Override
        public int getColumnCount() {
            return columnNames.length;
        }

        @Override
        public String getColumnName(int column) {
            return columnNames[column];
        }

        @Override
        public Object getValueAt(int row, int col) {
            GitRevisionInfo commit = commits.get(row);
            switch (col) {
                case 0: return new Date(commit.getCommitTime());
                case 1: return commit.getAuthor().toString();
                case 2: return getShortMessage(commit.getFullMessage());
                default: return "";
            }
        }

        public void setCommits(List<GitRevisionInfo> commits) {
            this.commits.clear();
            this.commits.addAll(commits);
            fireTableDataChanged();
        }

        public GitRevisionInfo getCommitAt(int row) {
            return commits.get(row);
        }

        private String getShortMessage(String fullMessage) {
            String[] lines = fullMessage.split("\n");
            return lines.length > 0 ? lines[0] : "";
        }
    }
}
```

## Common Pitfalls

### Pitfall 1: Blocking the EDT

**Problem**: Git operations are slow and freeze the UI.

**Solution**: Always use background threads:

```java
RequestProcessor.getDefault().post(() -> {
    try {
        GitOperations.commit(root, message, files);
        SwingUtilities.invokeLater(() -> {
            JOptionPane.showMessageDialog(null, "Success!");
        });
    } catch (GitException ex) {
        // Handle error
    }
});
```

### Pitfall 2: Not Releasing Git Client

**Problem**: GitClient instances leak resources.

**Solution**: Always use try-finally:

```java
GitClient client = getGitClient(file);
try {
    // Do git operations
} finally {
    if (client != null) {
        client.release();
    }
}
```

### Pitfall 3: Assuming Git is Available

**Problem**: Code crashes when Git isn't installed or file isn't in a repo.

**Solution**: Always check:

```java
File gitRoot = findGitRoot(file);
if (gitRoot == null) {
    JOptionPane.showMessageDialog(null, "Not a Git repository");
    return;
}
```

### Pitfall 4: Ignoring VCS Conflicts

**Problem**: Committing files with unresolved conflicts.

**Solution**: Check file status first:

```java
GitStatus status = GitOperations.getStatus(file);
if (status.getStatusIndexWC() == GitStatus.Status.STATUS_CONFLICT) {
    JOptionPane.showMessageDialog(null, "File has conflicts!");
    return;
}
```

## Pro Tips

### Tip 1: Listen to VCS Events

Monitor when files change status:

```java
VersioningSupport.addVersioningListener(new VersioningListener() {
    @Override
    public void versioningEvent(VersioningEvent event) {
        // File status changed - update UI
        refresh();
    }
});
```

### Tip 2: Use Relative Paths

Always use relative paths in commit messages:

```java
String relativePath = FileUtil.getRelativePath(gitRoot, file);
```

### Tip 3: Batch Git Operations

Don't commit files one at a time:

```java
// Bad
for (File file : files) {
    client.add(new File[] { file }, monitor);
}

// Good
client.add(files.toArray(new File[0]), monitor);
```

### Tip 4: Cache Git Status

Git status calls are expensive:

```java
private final Map<FileObject, String> statusCache = new HashMap<>();

public String getStatus(FileObject file) {
    return statusCache.computeIfAbsent(file, VCSStatusReader::getFileStatus);
}
```

### Tip 5: Provide Progress Feedback

Show progress for long operations:

```java
ProgressHandle handle = ProgressHandleFactory.createHandle("Committing files...");
handle.start();
try {
    GitOperations.commit(root, message, files);
} finally {
    handle.finish();
}
```

## Further Reading

- **NetBeans VCS API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-versioning/overview-summary.html
- **Git Java Library (JGit)**: https://www.eclipse.org/jgit/
- **NetBeans Git Module**: https://github.com/apache/netbeans/tree/master/ide/git
- **VCS Integration Tutorial**: https://platform.netbeans.org/tutorials/nbm-vcs.html

## What We've Learned

In this chapter, we've explored version control integration:

1. **VCS Architecture**: Understanding NetBeans' VCS system
2. **Git Operations**: Programmatic Git access
3. **Custom Actions**: Creating VCS-specific commands
4. **File Annotations**: Visual status indicators
5. **Commit Tools**: Smart commit message generation
6. **Branch Protection**: Preventing accidental commits
7. **Complete Example**: A TODO-aware Git plugin

Version control integration makes your plugins aware of the development workflow. Whether it's preventing commits to protected branches, generating smart commit messages, or tracking TODOs through history, these features help developers work more efficiently.

Remember: Good VCS integration doesn't just track changes—it helps developers understand and manage those changes better.

## Up Next

In **Chapter 39: Testing Plugins**, we'll learn how to write tests for our NetBeans plugins, ensuring they work correctly and don't break!
