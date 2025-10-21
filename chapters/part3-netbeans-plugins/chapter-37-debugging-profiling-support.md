# Chapter 37: Debugging and Profiling Support

> "Debugging is like being the detective in a crime movie where you're also the murderer." — Filipe Fortes

Welcome to the chapter where we learn to catch bugs before they catch us! Debugging is an essential part of development, and NetBeans has a powerful debugger built right in. But what if we could make it even better? What if we could add custom visualizers, special breakpoints, and performance profiling tailored to our specific needs?

In this chapter, we're going to explore how NetBeans plugins can enhance the debugging and profiling experience. Think of it as giving developers X-ray vision into their running applications—except instead of seeing bones, they see variable values, execution paths, and performance bottlenecks.

We'll cover:
- The NetBeans Debugger API architecture
- Creating custom debug actions
- Implementing variable visualizers
- Adding custom breakpoint types
- Profiling integration
- Performance monitoring tools
- A comprehensive mini-project: A TODO app debugger

Let's start hunting those bugs!

## Understanding the NetBeans Debugger Architecture

NetBeans uses JPDA (Java Platform Debugger Architecture) under the hood, which is the same architecture used by all Java debuggers. But NetBeans wraps it in a powerful API that lets plugins extend debugging capabilities.

### The JPDA Stack

JPDA consists of three layers:

```
┌─────────────────────────────────┐
│   NetBeans Debugger UI          │  <- What users see
├─────────────────────────────────┤
│   NetBeans Debugger API         │  <- What plugins extend
├─────────────────────────────────┤
│   JPDA (JDI/JDWP/JVMTI)       │  <- Low-level debugging
└─────────────────────────────────┘
```

As plugin developers, we work at the NetBeans Debugger API layer, which provides:
- **Session Management**: Starting/stopping debug sessions
- **Breakpoint Management**: Creating and managing breakpoints
- **Stepping Control**: Step over, into, out operations
- **Variable Inspection**: Examining variable values
- **Call Stack**: Viewing the execution stack

Think of it like this: JPDA is the engine, NetBeans Debugger API is the transmission, and our plugins are the custom dashboard instruments.

### Key Debugger Concepts

Before we dive into code, let's understand the key concepts:

1. **DebuggerEngine**: Represents a debugging session
2. **JPDADebugger**: The main debugger interface for Java programs
3. **Breakpoint**: A point where execution pauses
4. **CallStackFrame**: A single frame in the call stack
5. **Variable**: A variable or field in the debugged program
6. **Watch**: An expression to evaluate during debugging

These are the building blocks we'll use to create powerful debugging extensions.

## Accessing the Debugger

Let's start simple—accessing the current debug session:

```java
package com.example.debugger;

import org.netbeans.api.debugger.DebuggerManager;
import org.netbeans.api.debugger.jpda.JPDADebugger;
import org.netbeans.api.debugger.Session;

public class DebuggerAccess {

    public static JPDADebugger getCurrentDebugger() {
        DebuggerManager manager = DebuggerManager.getDebuggerManager();

        // Get current session
        Session currentSession = manager.getCurrentSession();
        if (currentSession == null) {
            return null;  // No active debug session
        }

        // Get the JPDA debugger from the session
        JPDADebugger debugger = currentSession.lookupFirst(null, JPDADebugger.class);
        return debugger;
    }

    public static boolean isDebugging() {
        return getCurrentDebugger() != null;
    }

    public static void printDebuggerInfo() {
        JPDADebugger debugger = getCurrentDebugger();
        if (debugger == null) {
            System.out.println("No active debugger session");
            return;
        }

        System.out.println("Debugger State: " + debugger.getState());
        System.out.println("Suspended: " + (debugger.getState() == JPDADebugger.STATE_STOPPED));

        if (debugger.getCurrentThread() != null) {
            System.out.println("Current Thread: " + debugger.getCurrentThread().getName());
        }
    }
}
```

Simple, right? Now we can check if debugging is active and access the debugger instance.

## Creating Custom Breakpoints

Breakpoints are where the magic happens. Let's create a custom breakpoint type—a "TODO breakpoint" that pauses execution when it encounters a TODO comment.

### Defining the Breakpoint

First, define the breakpoint class:

```java
package com.example.debugger.breakpoints;

import org.netbeans.api.debugger.jpda.LineBreakpoint;
import org.openide.filesystems.FileObject;
import org.openide.text.Line;

public class TodoBreakpoint extends LineBreakpoint {

    private String todoText;
    private boolean enabled = true;

    public TodoBreakpoint(Line line, String todoText) {
        super(line);
        this.todoText = todoText;
        setHidden(false);
    }

    public String getTodoText() {
        return todoText;
    }

    public void setTodoText(String todoText) {
        this.todoText = todoText;
    }

    @Override
    public String toString() {
        return "TODO Breakpoint: " + todoText + " at " + getLineNumber();
    }

    @Override
    public boolean isEnabled() {
        return enabled;
    }

    @Override
    public void enable() {
        enabled = true;
        firePropertyChange(PROP_ENABLED, Boolean.FALSE, Boolean.TRUE);
    }

    @Override
    public void disable() {
        enabled = false;
        firePropertyChange(PROP_ENABLED, Boolean.TRUE, Boolean.FALSE);
    }
}
```

### Creating Breakpoints from Code

Now let's create an action that scans for TODO comments and creates breakpoints:

```java
package com.example.debugger.actions;

import com.example.debugger.breakpoints.TodoBreakpoint;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.IOException;
import java.util.regex.*;
import javax.swing.text.Document;
import javax.swing.text.StyledDocument;
import org.netbeans.api.debugger.DebuggerManager;
import org.openide.awt.*;
import org.openide.cookies.EditorCookie;
import org.openide.loaders.DataObject;
import org.openide.text.Line;
import org.openide.text.NbDocument;
import org.openide.util.Exceptions;
import org.openide.util.NbBundle;

@ActionID(
    category = "Debug",
    id = "com.example.debugger.actions.AddTodoBreakpointsAction"
)
@ActionRegistration(
    displayName = "#CTL_AddTodoBreakpointsAction"
)
@ActionReference(path = "Editors/text/x-java/Popup", position = 1300)
@NbBundle.Messages("CTL_AddTodoBreakpointsAction=Add TODO Breakpoints")
public class AddTodoBreakpointsAction implements ActionListener {

    private final DataObject context;
    private static final Pattern TODO_PATTERN = Pattern.compile("//\\s*TODO:?\\s*(.+)");

    public AddTodoBreakpointsAction(DataObject context) {
        this.context = context;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        EditorCookie ec = context.getLookup().lookup(EditorCookie.class);
        if (ec == null) {
            return;
        }

        try {
            StyledDocument doc = ec.openDocument();
            int lineCount = NbDocument.findLineNumber(doc, doc.getLength()) + 1;

            int todoCount = 0;
            for (int lineNum = 0; lineNum < lineCount; lineNum++) {
                Line line = ec.getLineSet().getCurrent(lineNum);
                String lineText = line.getText();

                Matcher matcher = TODO_PATTERN.matcher(lineText);
                if (matcher.find()) {
                    String todoText = matcher.group(1).trim();

                    // Create and add the breakpoint
                    TodoBreakpoint bp = new TodoBreakpoint(line, todoText);
                    DebuggerManager.getDebuggerManager().addBreakpoint(bp);
                    todoCount++;
                }
            }

            System.out.println("Added " + todoCount + " TODO breakpoints");

        } catch (IOException ex) {
            Exceptions.printStackTrace(ex);
        }
    }
}
```

Now when developers right-click in a Java file and select "Add TODO Breakpoints", the plugin scans for all TODO comments and creates breakpoints at those lines. When debugging, execution will pause at each TODO, reminding developers of incomplete work!

## Custom Variable Visualizers

Ever wish you could see complex objects in a more meaningful way? Variable visualizers let you customize how objects appear in the debugger.

### Creating a Visualizer

Let's create a visualizer for our `TodoItem` class that shows a nice formatted view:

```java
package com.example.debugger.visualizers;

import org.netbeans.spi.debugger.jpda.VariablesFilter;
import org.netbeans.api.debugger.jpda.*;
import org.netbeans.spi.viewmodel.*;
import org.openide.util.NbBundle;

@NbBundle.Messages({
    "TodoItemVisualizer.displayName=TODO Item Details"
})
public class TodoItemVisualizer implements VariablesFilter {

    @Override
    public String[] getSupportedAncestors() {
        return new String[] { "com.example.model.TodoItem" };
    }

    @Override
    public String[] getSupportedTypes() {
        return new String[] { "com.example.model.TodoItem" };
    }

    @Override
    public Variable[] getChildren(Variable variable, int from, int to) {
        if (!isTodoItem(variable)) {
            return variable.getFields(from, to);
        }

        try {
            ObjectVariable objVar = (ObjectVariable) variable;

            // Get field values
            Field titleField = objVar.getField("title");
            Field priorityField = objVar.getField("priority");
            Field completedField = objVar.getField("completed");
            Field dueDateField = objVar.getField("dueDate");

            // Create custom child variables
            return new Variable[] {
                new CustomVariable("📋 Title", titleField.getValue()),
                new CustomVariable("⚡ Priority", priorityField.getValue()),
                new CustomVariable("✓ Completed", completedField.getValue()),
                new CustomVariable("📅 Due Date", formatDueDate(dueDateField))
            };

        } catch (Exception e) {
            return variable.getFields(from, to);
        }
    }

    @Override
    public int getChildrenCount(Variable variable) {
        return isTodoItem(variable) ? 4 : variable.getFieldsCount();
    }

    private boolean isTodoItem(Variable variable) {
        return variable.getType().contains("TodoItem");
    }

    private String formatDueDate(Field dueDateField) {
        // Format the LocalDateTime nicely
        String value = dueDateField.getValue();
        if (value == null || value.equals("null")) {
            return "No due date";
        }
        // Parse and format the date
        // (Simplified for example)
        return value;
    }

    private static class CustomVariable implements Variable {
        private final String name;
        private final String value;

        CustomVariable(String name, String value) {
            this.name = name;
            this.value = value;
        }

        @Override
        public String getName() {
            return name;
        }

        @Override
        public String getValue() {
            return value;
        }

        @Override
        public String getType() {
            return "String";
        }

        // Implement other Variable methods...
        // (Omitted for brevity - would delegate or return defaults)
    }
}
```

Register it in `layer.xml`:

```xml
<filesystem>
    <folder name="Debugger">
        <folder name="netbeans-JPDASession">
            <folder name="Variables">
                <file name="com-example-debugger-visualizers-TodoItemVisualizer.instance"/>
            </folder>
        </folder>
    </folder>
</filesystem>
```

Now when debugging and inspecting a `TodoItem` object, instead of seeing raw field values, developers see:
```
📋 Title: "Implement feature X"
⚡ Priority: HIGH
✓ Completed: false
📅 Due Date: 2024-12-31 23:59
```

Much nicer!

## Debug Actions

Let's create custom debug actions. How about an action that logs all TODO items currently in memory?

```java
package com.example.debugger.actions;

import java.awt.event.ActionEvent;
import javax.swing.AbstractAction;
import org.netbeans.api.debugger.jpda.*;
import org.netbeans.api.debugger.DebuggerManager;
import org.openide.awt.*;
import org.openide.util.NbBundle;
import org.openide.windows.*;

@ActionID(
    category = "Debug",
    id = "com.example.debugger.actions.LogAllTodosAction"
)
@ActionRegistration(
    displayName = "#CTL_LogAllTodosAction"
)
@ActionReference(path = "Menu/Debug", position = 2000)
@NbBundle.Messages("CTL_LogAllTodosAction=Log All TODO Items")
public class LogAllTodosAction extends AbstractAction {

    @Override
    public void actionPerformed(ActionEvent e) {
        JPDADebugger debugger = getCurrentDebugger();
        if (debugger == null) {
            showMessage("No active debug session");
            return;
        }

        if (debugger.getState() != JPDADebugger.STATE_STOPPED) {
            showMessage("Program must be suspended");
            return;
        }

        try {
            // Get all instances of TodoItem
            List<ObjectVariable> todoItems = findAllTodoItems(debugger);

            IOProvider ioProvider = IOProvider.getDefault();
            InputOutput io = ioProvider.getIO("TODO Items", false);
            io.getOut().reset();

            io.getOut().println("=== TODO Items in Memory ===");
            io.getOut().println("Found " + todoItems.size() + " items:\n");

            for (ObjectVariable item : todoItems) {
                String title = getFieldValue(item, "title");
                String priority = getFieldValue(item, "priority");
                boolean completed = Boolean.parseBoolean(getFieldValue(item, "completed"));

                String status = completed ? "[✓]" : "[ ]";
                io.getOut().println(String.format("%s %s (Priority: %s)",
                    status, title, priority));
            }

            io.getOut().println("\n=== End ===");
            io.select();

        } catch (Exception ex) {
            showMessage("Error: " + ex.getMessage());
        }
    }

    private List<ObjectVariable> findAllTodoItems(JPDADebugger debugger) {
        List<ObjectVariable> result = new ArrayList<>();

        try {
            // Get the TodoItem class
            JPDAClassType todoClass = findClass(debugger, "com.example.model.TodoItem");
            if (todoClass == null) {
                return result;
            }

            // Get all instances
            List<ObjectVariable> instances = todoClass.getInstances(0);
            result.addAll(instances);

        } catch (Exception e) {
            e.printStackTrace();
        }

        return result;
    }

    private JPDAClassType findClass(JPDADebugger debugger, String className) {
        List<JPDAClassType> allClasses = debugger.getAllClasses();
        for (JPDAClassType clazz : allClasses) {
            if (clazz.getName().equals(className)) {
                return clazz;
            }
        }
        return null;
    }

    private String getFieldValue(ObjectVariable obj, String fieldName) {
        try {
            Field field = obj.getField(fieldName);
            if (field != null) {
                return field.getValue();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return "";
    }

    private JPDADebugger getCurrentDebugger() {
        Session session = DebuggerManager.getDebuggerManager().getCurrentSession();
        return session != null ? session.lookupFirst(null, JPDADebugger.class) : null;
    }

    private void showMessage(String message) {
        IOProvider.getDefault().getIO("Debug", false).getOut().println(message);
    }
}
```

Now developers can select **Debug > Log All TODO Items** while debugging, and get a nice output window showing all TODO items currently in memory. Perfect for understanding application state!

## Conditional Breakpoints and Expressions

Sometimes you want to break only when specific conditions are true. Let's create a helper for conditional TODO breakpoints:

```java
package com.example.debugger.breakpoints;

import org.netbeans.api.debugger.jpda.LineBreakpoint;
import org.openide.text.Line;

public class ConditionalTodoBreakpoint extends LineBreakpoint {

    private String condition;
    private String todoText;

    public ConditionalTodoBreakpoint(Line line, String todoText, String condition) {
        super(line);
        this.todoText = todoText;
        this.condition = condition;

        // Set the condition expression
        setCondition(condition);
    }

    public static ConditionalTodoBreakpoint createPriorityBreakpoint(Line line,
                                                                     String todoText,
                                                                     String priority) {
        String condition = String.format("priority == Priority.%s", priority);
        return new ConditionalTodoBreakpoint(line, todoText, condition);
    }

    public static ConditionalTodoBreakpoint createNotCompletedBreakpoint(Line line,
                                                                         String todoText) {
        String condition = "!completed";
        return new ConditionalTodoBreakpoint(line, todoText, condition);
    }

    public static ConditionalTodoBreakpoint createOverdueBreakpoint(Line line,
                                                                    String todoText) {
        String condition = "dueDate != null && java.time.LocalDateTime.now().isAfter(dueDate)";
        return new ConditionalTodoBreakpoint(line, todoText, condition);
    }

    public String getTodoText() {
        return todoText;
    }

    @Override
    public String toString() {
        return "Conditional TODO: " + todoText + " [" + condition + "]";
    }
}
```

Usage:

```java
// Break only for HIGH priority TODOs
ConditionalTodoBreakpoint bp = ConditionalTodoBreakpoint.createPriorityBreakpoint(
    line,
    "Implement critical feature",
    "HIGH"
);
DebuggerManager.getDebuggerManager().addBreakpoint(bp);
```

## Profiling Integration

NetBeans has a powerful profiler. Let's create a plugin that adds custom profiling points for our TODO application.

### Custom Profiling Points

```java
package com.example.debugger.profiling;

import org.netbeans.modules.profiler.api.ProfilerDialogs;
import org.netbeans.modules.profiler.api.ProfilerStorage;
import org.netbeans.modules.profiler.spi.LoadGenPlugin;
import org.openide.filesystems.FileObject;

public class TodoProfilingPoint {

    private final String name;
    private final FileObject file;
    private final int lineNumber;
    private long hitCount = 0;
    private long totalTime = 0;

    public TodoProfilingPoint(String name, FileObject file, int lineNumber) {
        this.name = name;
        this.file = file;
        this.lineNumber = lineNumber;
    }

    public void hit(long elapsedTime) {
        hitCount++;
        totalTime += elapsedTime;
    }

    public long getHitCount() {
        return hitCount;
    }

    public long getAverageTime() {
        return hitCount > 0 ? totalTime / hitCount : 0;
    }

    public String getName() {
        return name;
    }

    public FileObject getFile() {
        return file;
    }

    public int getLineNumber() {
        return lineNumber;
    }

    public String getReport() {
        return String.format("%s: %d hits, avg time: %d ms",
            name, hitCount, getAverageTime());
    }
}
```

### Profiling Manager

```java
package com.example.debugger.profiling;

import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import org.openide.windows.*;

public class TodoProfilingManager {

    private static TodoProfilingManager instance;
    private final Map<String, TodoProfilingPoint> profilingPoints;

    private TodoProfilingManager() {
        this.profilingPoints = new ConcurrentHashMap<>();
    }

    public static synchronized TodoProfilingManager getInstance() {
        if (instance == null) {
            instance = new TodoProfilingManager();
        }
        return instance;
    }

    public void addProfilingPoint(TodoProfilingPoint point) {
        profilingPoints.put(point.getName(), point);
    }

    public void removeProfilingPoint(String name) {
        profilingPoints.remove(name);
    }

    public void recordHit(String pointName, long elapsedTime) {
        TodoProfilingPoint point = profilingPoints.get(pointName);
        if (point != null) {
            point.hit(elapsedTime);
        }
    }

    public void showReport() {
        IOProvider ioProvider = IOProvider.getDefault();
        InputOutput io = ioProvider.getIO("TODO Profiling", false);
        io.getOut().reset();

        io.getOut().println("=== TODO Profiling Report ===\n");

        List<TodoProfilingPoint> points = new ArrayList<>(profilingPoints.values());
        points.sort((a, b) -> Long.compare(b.getAverageTime(), a.getAverageTime()));

        for (TodoProfilingPoint point : points) {
            io.getOut().println(point.getReport());
        }

        io.getOut().println("\n=== End ===");
        io.select();
    }

    public void reset() {
        profilingPoints.clear();
    }
}
```

### Performance Monitoring Action

```java
package com.example.debugger.actions;

import com.example.debugger.profiling.TodoProfilingManager;
import java.awt.event.ActionEvent;
import javax.swing.AbstractAction;
import org.openide.awt.*;
import org.openide.util.NbBundle;

@ActionID(
    category = "Profile",
    id = "com.example.debugger.actions.ShowProfilingReportAction"
)
@ActionRegistration(
    displayName = "#CTL_ShowProfilingReportAction"
)
@ActionReference(path = "Menu/Profile", position = 100)
@NbBundle.Messages("CTL_ShowProfilingReportAction=Show TODO Profiling Report")
public class ShowProfilingReportAction extends AbstractAction {

    @Override
    public void actionPerformed(ActionEvent e) {
        TodoProfilingManager.getInstance().showReport();
    }
}
```

## Call Stack Enhancement

Let's enhance the call stack view to highlight TODO-related frames:

```java
package com.example.debugger.callstack;

import org.netbeans.spi.debugger.ui.DebuggingView;
import org.netbeans.api.debugger.jpda.*;
import org.netbeans.spi.viewmodel.*;
import org.openide.util.NbBundle;

@NbBundle.Messages({
    "CallStackDecorator.todoFrame=TODO-related"
})
public class TodoCallStackDecorator implements NodeModel {

    @Override
    public String getDisplayName(Object node) throws UnknownTypeException {
        if (node instanceof CallStackFrame) {
            CallStackFrame frame = (CallStackFrame) node;
            String className = frame.getClassName();

            if (isTodoRelated(className)) {
                return "📋 " + frame.getMethodName() + "() [TODO]";
            }
        }
        return null;  // Use default
    }

    @Override
    public String getShortDescription(Object node) throws UnknownTypeException {
        if (node instanceof CallStackFrame) {
            CallStackFrame frame = (CallStackFrame) node;

            if (isTodoRelated(frame.getClassName())) {
                return Bundle.CallStackDecorator_todoFrame() + ": " +
                       frame.getClassName() + "." + frame.getMethodName();
            }
        }
        return null;
    }

    @Override
    public String getIconBase(Object node) throws UnknownTypeException {
        if (node instanceof CallStackFrame) {
            CallStackFrame frame = (CallStackFrame) node;

            if (isTodoRelated(frame.getClassName())) {
                return "com/example/debugger/resources/todo-frame-icon.png";
            }
        }
        return null;
    }

    private boolean isTodoRelated(String className) {
        return className != null &&
               (className.contains("Todo") || className.contains("todo"));
    }
}
```

Register in `layer.xml`:

```xml
<folder name="Debugger">
    <folder name="netbeans-JPDASession">
        <folder name="CallStackView">
            <file name="com-example-debugger-callstack-TodoCallStackDecorator.instance"/>
        </folder>
    </folder>
</folder>
```

## Mini-Project: Advanced TODO Debugger

Let's pull it all together into a comprehensive TODO debugging plugin!

### The Main Debugger Panel

```java
package com.example.debugger.ui;

import com.example.debugger.profiling.TodoProfilingManager;
import java.awt.*;
import javax.swing.*;
import javax.swing.table.*;
import org.netbeans.api.debugger.jpda.*;
import org.netbeans.api.debugger.DebuggerManager;
import org.openide.windows.*;

@TopComponent.Description(
    preferredID = "TodoDebuggerTopComponent",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(
    mode = "output",
    openAtStartup = false
)
@ActionID(
    category = "Window",
    id = "com.example.debugger.ui.TodoDebuggerTopComponent"
)
@ActionReference(path = "Menu/Window/Debug", position = 100)
@TopComponent.OpenActionRegistration(
    displayName = "#CTL_TodoDebuggerAction"
)
@NbBundle.Messages({
    "CTL_TodoDebuggerAction=TODO Debugger",
    "CTL_TodoDebuggerTopComponent=TODO Debugger Window"
})
public class TodoDebuggerTopComponent extends TopComponent {

    private JTable todoTable;
    private TodoTableModel tableModel;
    private JButton refreshButton;
    private JButton profileButton;

    public TodoDebuggerTopComponent() {
        initComponents();
        setName(Bundle.CTL_TodoDebuggerTopComponent());
        setToolTipText("Advanced TODO item debugging");
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Create table
        tableModel = new TodoTableModel();
        todoTable = new JTable(tableModel);
        todoTable.setFillsViewportHeight(true);

        // Add to scroll pane
        JScrollPane scrollPane = new JScrollPane(todoTable);
        add(scrollPane, BorderLayout.CENTER);

        // Create toolbar
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        refreshButton = new JButton("Refresh");
        refreshButton.addActionListener(e -> refreshTodoItems());
        toolbar.add(refreshButton);

        toolbar.addSeparator();

        profileButton = new JButton("Show Profile");
        profileButton.addActionListener(e -> showProfilingReport());
        toolbar.add(profileButton);

        add(toolbar, BorderLayout.NORTH);
    }

    private void refreshTodoItems() {
        JPDADebugger debugger = getCurrentDebugger();
        if (debugger == null || debugger.getState() != JPDADebugger.STATE_STOPPED) {
            JOptionPane.showMessageDialog(this,
                "Program must be suspended to refresh TODO items",
                "Not Suspended",
                JOptionPane.WARNING_MESSAGE);
            return;
        }

        tableModel.refresh(debugger);
    }

    private void showProfilingReport() {
        TodoProfilingManager.getInstance().showReport();
    }

    private JPDADebugger getCurrentDebugger() {
        Session session = DebuggerManager.getDebuggerManager().getCurrentSession();
        return session != null ? session.lookupFirst(null, JPDADebugger.class) : null;
    }

    private static class TodoTableModel extends AbstractTableModel {

        private final String[] columnNames = {
            "Title", "Priority", "Completed", "Due Date", "Instance"
        };

        private final List<TodoItemData> items = new ArrayList<>();

        @Override
        public int getRowCount() {
            return items.size();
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
            TodoItemData item = items.get(row);
            switch (col) {
                case 0: return item.title;
                case 1: return item.priority;
                case 2: return item.completed ? "✓" : " ";
                case 3: return item.dueDate;
                case 4: return item.instanceId;
                default: return "";
            }
        }

        public void refresh(JPDADebugger debugger) {
            items.clear();

            try {
                List<JPDAClassType> allClasses = debugger.getAllClasses();
                JPDAClassType todoClass = null;

                for (JPDAClassType clazz : allClasses) {
                    if (clazz.getName().equals("com.example.model.TodoItem")) {
                        todoClass = clazz;
                        break;
                    }
                }

                if (todoClass != null) {
                    List<ObjectVariable> instances = todoClass.getInstances(0);

                    for (ObjectVariable instance : instances) {
                        TodoItemData data = new TodoItemData();
                        data.title = getFieldValue(instance, "title");
                        data.priority = getFieldValue(instance, "priority");
                        data.completed = Boolean.parseBoolean(getFieldValue(instance, "completed"));
                        data.dueDate = getFieldValue(instance, "dueDate");
                        data.instanceId = instance.getToStringValue();

                        items.add(data);
                    }
                }

            } catch (Exception e) {
                e.printStackTrace();
            }

            fireTableDataChanged();
        }

        private String getFieldValue(ObjectVariable obj, String fieldName) {
            try {
                Field field = obj.getField(fieldName);
                return field != null ? field.getValue() : "";
            } catch (Exception e) {
                return "";
            }
        }
    }

    private static class TodoItemData {
        String title;
        String priority;
        boolean completed;
        String dueDate;
        String instanceId;
    }
}
```

### Smart Breakpoint Manager

```java
package com.example.debugger.breakpoints;

import java.util.*;
import org.netbeans.api.debugger.DebuggerManager;
import org.netbeans.api.debugger.Breakpoint;
import org.openide.text.Line;

public class SmartTodoBreakpointManager {

    public static void createSmartBreakpoints(Line line, String todoText) {
        // Create multiple related breakpoints based on TODO content

        if (todoText.toLowerCase().contains("performance")) {
            // For performance TODOs, add profiling
            ConditionalTodoBreakpoint bp = new ConditionalTodoBreakpoint(
                line, todoText, "true"
            );
            bp.setPrintText("Performance TODO hit: " + todoText);
            addBreakpoint(bp);
        }

        if (todoText.toLowerCase().contains("bug") ||
            todoText.toLowerCase().contains("fix")) {
            // For bug TODOs, log all variables
            ConditionalTodoBreakpoint bp = new ConditionalTodoBreakpoint(
                line, todoText, "true"
            );
            bp.setSuspend(Breakpoint.SUSPEND_ALL);
            addBreakpoint(bp);
        }

        if (todoText.toLowerCase().contains("urgent") ||
            todoText.toLowerCase().contains("critical")) {
            // For urgent TODOs, always break
            TodoBreakpoint bp = new TodoBreakpoint(line, todoText);
            bp.setPrintText("⚠️ URGENT TODO: " + todoText);
            addBreakpoint(bp);
        }
    }

    private static void addBreakpoint(Breakpoint bp) {
        DebuggerManager.getDebuggerManager().addBreakpoint(bp);
    }

    public static void removeAllTodoBreakpoints() {
        DebuggerManager manager = DebuggerManager.getDebuggerManager();
        Breakpoint[] breakpoints = manager.getBreakpoints();

        for (Breakpoint bp : breakpoints) {
            if (bp instanceof TodoBreakpoint ||
                bp instanceof ConditionalTodoBreakpoint) {
                manager.removeBreakpoint(bp);
            }
        }
    }

    public static int getTodoBreakpointCount() {
        DebuggerManager manager = DebuggerManager.getDebuggerManager();
        Breakpoint[] breakpoints = manager.getBreakpoints();
        int count = 0;

        for (Breakpoint bp : breakpoints) {
            if (bp instanceof TodoBreakpoint ||
                bp instanceof ConditionalTodoBreakpoint) {
                count++;
            }
        }

        return count;
    }
}
```

## Common Pitfalls

### Pitfall 1: Not Checking Debugger State

**Problem**: Trying to access debug information when not suspended.

**Solution**: Always check the debugger state:

```java
JPDADebugger debugger = getCurrentDebugger();
if (debugger == null || debugger.getState() != JPDADebugger.STATE_STOPPED) {
    // Can't access variables - not suspended
    return;
}
```

### Pitfall 2: Forgetting to Handle Exceptions

**Problem**: Debug API throws lots of checked exceptions that crash your plugin.

**Solution**: Wrap in try-catch and provide fallbacks:

```java
try {
    Field field = objectVar.getField("someField");
    String value = field.getValue();
} catch (Exception e) {
    // Field might not exist, object might be collected, etc.
    return "N/A";
}
```

### Pitfall 3: Memory Leaks with Object References

**Problem**: Holding references to debugged objects keeps them in memory.

**Solution**: Don't store ObjectVariable references long-term. Store unique IDs instead:

```java
// Bad
private ObjectVariable currentTodo;  // Keeps object alive!

// Good
private long currentTodoId;  // Just the ID
```

### Pitfall 4: Blocking the EDT

**Problem**: Debugger API calls can be slow; calling from EDT freezes UI.

**Solution**: Use background threads:

```java
RequestProcessor.getDefault().post(() -> {
    List<ObjectVariable> items = findAllTodoItems(debugger);

    SwingUtilities.invokeLater(() -> {
        updateUI(items);
    });
});
```

### Pitfall 5: Not Unregistering Listeners

**Problem**: Debug listeners stay active even when plugin is disabled.

**Solution**: Clean up in TopComponent.close():

```java
@Override
protected void componentClosed() {
    if (debuggerListener != null) {
        debugger.removePropertyChangeListener(debuggerListener);
    }
}
```

## Pro Tips

### Tip 1: Use Property Change Listeners

Monitor debugger state changes:

```java
debugger.addPropertyChangeListener(JPDADebugger.PROP_STATE, evt -> {
    if (debugger.getState() == JPDADebugger.STATE_STOPPED) {
        // Just hit a breakpoint - refresh your views
        refreshData();
    }
});
```

### Tip 2: Evaluate Custom Expressions

You can evaluate arbitrary Java expressions in the debug context:

```java
Variable result = debugger.evaluate("todos.stream().filter(t -> !t.isCompleted()).count()");
long uncompletedCount = Long.parseLong(result.getValue());
```

### Tip 3: Create Method Breakpoints

Not just line breakpoints—break on method entry:

```java
MethodBreakpoint mb = MethodBreakpoint.create("com.example.model.TodoItem", "setCompleted");
mb.setMethodSignature("(Z)V");  // boolean parameter
DebuggerManager.getDebuggerManager().addBreakpoint(mb);
```

### Tip 4: Use Field Watchpoints

Break when a field changes:

```java
FieldBreakpoint fb = FieldBreakpoint.create(
    "com.example.model.TodoItem",
    "completed",
    FieldBreakpoint.TYPE_MODIFICATION
);
DebuggerManager.getDebuggerManager().addBreakpoint(fb);
```

### Tip 5: Implement Custom Stepping

You can create smart stepping that skips irrelevant code:

```java
debugger.addPropertyChangeListener(JPDADebugger.PROP_CURRENT_CALL_STACK_FRAME, evt -> {
    CallStackFrame frame = debugger.getCurrentCallStackFrame();
    if (shouldSkip(frame)) {
        debugger.stepOut();  // Automatically step out
    }
});
```

## Further Reading

- **NetBeans Debugger API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-api-debugger/overview-summary.html
- **JPDA Architecture**: https://docs.oracle.com/javase/8/docs/technotes/guides/jpda/architecture.html
- **NetBeans Debugger Tutorial**: https://platform.netbeans.org/tutorials/nbm-debugger.html
- **Profiler API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-profiler/overview-summary.html

## What We've Learned

In this chapter, we've explored the powerful world of debugging and profiling extensions:

1. **Debugger Architecture**: Understanding JPDA and NetBeans' debugger APIs
2. **Custom Breakpoints**: Creating specialized breakpoints for TODOs
3. **Variable Visualizers**: Customizing how objects appear in the debugger
4. **Debug Actions**: Adding commands that work with the debugger
5. **Profiling Integration**: Creating custom profiling points
6. **Call Stack Enhancement**: Decorating stack frames with custom information
7. **Complete Example**: A comprehensive TODO debugger plugin

Debugging tools are essential for developer productivity. By extending NetBeans' debugger, you can create domain-specific debugging features that make finding and fixing bugs much easier.

Remember: Good debugging tools don't just help developers find bugs—they help them understand their applications better. Every feature you add should make the developer's mental model of their program clearer.

## Up Next

In **Chapter 38: Version Control Integration**, we'll learn how to integrate with Git, SVN, and other version control systems, adding custom VCS features to NetBeans!
