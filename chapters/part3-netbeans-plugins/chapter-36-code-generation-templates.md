# Chapter 36: Code Generation and Templates

> "Give a developer a piece of code, and they'll solve one problem. Teach a developer to generate code, and they'll automate away their job... wait, that's not how it goes." — Ancient Developer Proverb

Welcome to the wonderful world of code generation! If you've ever thought "I write the same boilerplate over and over again," then this chapter is your salvation. We're going to learn how NetBeans plugins can generate code, create file templates, build wizards, and generally make developers' lives easier by automating the boring parts.

Think of code generation as the copy-paste of the future—except instead of maintaining fifteen variations of similar code across your projects, you generate fresh, customized code on demand. It's like having a personal assistant who never gets tired of writing getters and setters.

In this chapter, we'll explore:
- The NetBeans Template API and how it works
- Creating file templates with parameter substitution
- Building wizards for complex scaffolding
- Programmatic code generation
- Live templates and snippets
- A comprehensive mini-project: A REST API generator

Let's dive in!

## Understanding NetBeans Templates

NetBeans has a powerful templating system that powers everything from "New Java Class" to complex project wizards. When you right-click in the Projects view and select **New > Java Class**, you're using the template system.

### The Template Architecture

Templates in NetBeans are actually just regular files stored in a special location in your module. The magic happens through:

1. **Template Files**: The actual template content (with placeholders)
2. **Template Metadata**: Attributes that define how the template behaves
3. **Template Wizard**: Optional UI for collecting user input
4. **Template Handler**: The code that processes the template and generates output

Here's the flow:

```
User selects template → Wizard collects parameters → Handler substitutes values → File created
```

It's like a Mad Libs for code generation, except instead of creating silly stories about penguins, you're creating serious business logic. (Though personally, I prefer the penguin version.)

### Where Templates Live

Templates are stored in the module's layer file under a specific path. Remember our old friend `layer.xml` from way back? It's making a comeback!

```xml
<filesystem>
    <folder name="Templates">
        <folder name="Classes">
            <file name="MyTemplate.java" url="templates/MyTemplate.java">
                <attr name="displayName" bundlevalue="com.example.Bundle#template_MyTemplate"/>
                <attr name="template" boolvalue="true"/>
                <attr name="instantiatingIterator"
                      methodvalue="com.example.MyTemplateWizardIterator.create"/>
            </file>
        </folder>
    </folder>
</filesystem>
```

The `Templates` folder is special—NetBeans scans it for available templates. The subfolders organize templates by category (Classes, Other, etc.).

## Creating Your First Template

Let's create a simple template for a TODO item class. Because let's face it, we all need more TODOs in our lives.

### Step 1: Create the Template File

Create a file named `TodoItem.java` in your module's `src/main/resources/com/example/templates/` directory:

```java
<#assign licenseFirst = "/*">
<#assign licensePrefix = " * ">
<#assign licenseLast = " */">
<#include "../Licenses/license-${project.license}.txt">

<#if package?? && package != "">
package ${package};
</#if>

import java.time.LocalDateTime;

/**
 * Represents a TODO item.
 *
 * @author ${user}
 */
public class ${name} {

    private String title;
    private String description;
    private Priority priority;
    private LocalDateTime createdAt;
    private LocalDateTime dueDate;
    private boolean completed;

    public enum Priority {
        LOW, MEDIUM, HIGH, URGENT
    }

    public ${name}(String title) {
        this.title = title;
        this.priority = Priority.MEDIUM;
        this.createdAt = LocalDateTime.now();
        this.completed = false;
    }

    // Getters and setters

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public Priority getPriority() {
        return priority;
    }

    public void setPriority(Priority priority) {
        this.priority = priority;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public LocalDateTime getDueDate() {
        return dueDate;
    }

    public void setDueDate(LocalDateTime dueDate) {
        this.dueDate = dueDate;
    }

    public boolean isCompleted() {
        return completed;
    }

    public void setCompleted(boolean completed) {
        this.completed = completed;
    }

    @Override
    public String toString() {
        return String.format("[%s] %s (Priority: %s)",
            completed ? "X" : " ", title, priority);
    }
}
```

Notice the FreeMarker syntax (`${variable}`)? That's the templating engine NetBeans uses. Variables like `${name}`, `${package}`, and `${user}` get replaced with actual values when the template is instantiated.

### Step 2: Register the Template

Add this to your `layer.xml`:

```xml
<filesystem>
    <folder name="Templates">
        <folder name="Classes">
            <file name="TodoItem.java" url="templates/TodoItem.java">
                <attr name="displayName"
                      bundlevalue="com.example.templates.Bundle#Templates/Classes/TodoItem.java"/>
                <attr name="template" boolvalue="true"/>
                <attr name="iconBase" stringvalue="com/example/templates/todo-icon.png"/>
                <attr name="description"
                      bundlevalue="com.example.templates.Bundle#Templates/Classes/TodoItem_description"/>
            </file>
        </folder>
    </folder>
</filesystem>
```

### Step 3: Add Bundle Strings

In your `Bundle.properties`:

```properties
Templates/Classes/TodoItem.java=TODO Item
Templates/Classes/TodoItem_description=Creates a new TODO item class with standard fields and methods
```

That's it! Now when developers right-click a package and select **New > Java Class**, they'll see "TODO Item" in the list. Selecting it creates a pre-configured TODO class with all the boilerplate in place.

## Template Parameters and Scripting

FreeMarker is the engine that makes templates dynamic. Let's explore what we can do with it.

### Built-in Variables

NetBeans provides several variables automatically:

```java
${name}          // Class name
${package}       // Package name
${user}          // Current user's name
${date}          // Current date
${time}          // Current time
${nameAndExt}    // Filename with extension
${project.license} // Project's license type
```

### Custom Parameters

You can define custom parameters that get collected via a wizard. Here's a more advanced template:

```java
package ${package};

<#if useJavaDoc>
/**
 * ${description}
 *
 * @author ${user}
 * @version ${version!"1.0"}
 */
</#if>
public class ${name}<#if superClass??> extends ${superClass}</#if><#if interfaces??> implements ${interfaces}</#if> {

    <#if generateConstructor>
    public ${name}() {
        // TODO: Initialize
    }
    </#if>

    <#if generateToString>
    @Override
    public String toString() {
        return "${name}{}";
    }
    </#if>

    <#if generateEquals>
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        ${name} other = (${name}) obj;
        // TODO: Compare fields
        return true;
    }

    @Override
    public int hashCode() {
        // TODO: Implement hashCode
        return Objects.hash();
    }
    </#if>
}
```

This template uses:
- **Conditional blocks**: `<#if condition>...</#if>`
- **Optional values**: `${version!"1.0"}` (defaults to "1.0" if not set)
- **Null checks**: `<#if superClass??>` (only renders if superClass exists)

### FreeMarker Directives You'll Use

Here are the most useful FreeMarker directives for templates:

```freemarker
<#-- Comments (won't appear in output) -->

<#if condition>
    // Conditional content
<#elseif otherCondition>
    // Alternative
<#else>
    // Default
</#if>

<#list items as item>
    // Iterate over collections
    ${item.property}
</#list>

<#assign variable = "value">  // Define variables

${variable}                    // Output variable
${variable!"default"}          // With default value
${variable?upper_case}         // Apply function
${variable?cap_first}          // Capitalize first

<#include "other-template.ftl"> // Include another template
```

Think of FreeMarker as a simpler, template-focused version of a programming language. It's not trying to be Java; it's trying to help you generate Java.

## Building a Template Wizard

Simple templates are great, but sometimes you need to collect complex input from users. Enter the **Template Wizard**.

### Creating a Wizard Iterator

A wizard iterator controls the wizard flow and creates the final files. Here's a complete example:

```java
package com.example.templates;

import java.awt.Component;
import java.io.IOException;
import java.util.*;
import javax.swing.JComponent;
import javax.swing.event.ChangeListener;
import org.netbeans.api.project.Project;
import org.netbeans.api.project.ProjectUtils;
import org.netbeans.api.project.SourceGroup;
import org.netbeans.api.project.Sources;
import org.netbeans.api.templates.TemplateRegistration;
import org.netbeans.spi.project.ui.templates.support.Templates;
import org.openide.WizardDescriptor;
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataFolder;
import org.openide.loaders.DataObject;
import org.openide.util.NbBundle;

@TemplateRegistration(
    folder = "Classes",
    displayName = "#TodoItemTemplate_displayName",
    description = "TodoItemDescription.html",
    content = "TodoItem.java.template",
    scriptEngine = "freemarker"
)
@NbBundle.Messages({
    "TodoItemTemplate_displayName=TODO Item with Options"
})
public class TodoItemWizardIterator implements WizardDescriptor.InstantiatingIterator<WizardDescriptor> {

    private WizardDescriptor wizard;
    private WizardDescriptor.Panel<WizardDescriptor>[] panels;
    private int index;

    public static TodoItemWizardIterator create() {
        return new TodoItemWizardIterator();
    }

    @Override
    public void initialize(WizardDescriptor wizard) {
        this.wizard = wizard;
        index = 0;

        panels = createPanels();

        // Set up step names
        String[] steps = createSteps();
        for (int i = 0; i < panels.length; i++) {
            Component c = panels[i].getComponent();
            if (c instanceof JComponent) {
                JComponent jc = (JComponent) c;
                jc.putClientProperty(WizardDescriptor.PROP_CONTENT_SELECTED_INDEX, i);
                jc.putClientProperty(WizardDescriptor.PROP_CONTENT_DATA, steps);
            }
        }
    }

    @Override
    public Set<FileObject> instantiate() throws IOException {
        // Get the target folder
        FileObject targetFolder = Templates.getTargetFolder(wizard);

        // Get template parameters
        String name = Templates.getTargetName(wizard);
        boolean generateGettersSetters = (Boolean) wizard.getProperty("generateGettersSetters");
        boolean generateBuilder = (Boolean) wizard.getProperty("generateBuilder");
        String priority = (String) wizard.getProperty("defaultPriority");

        // Load the template
        FileObject template = Templates.getTemplate(wizard);
        DataObject templateDO = DataObject.find(template);

        // Prepare template parameters
        Map<String, Object> params = new HashMap<>();
        params.put("name", name);
        params.put("generateGettersSetters", generateGettersSetters);
        params.put("generateBuilder", generateBuilder);
        params.put("defaultPriority", priority);

        // Create from template
        DataFolder targetFolderDF = DataFolder.findFolder(targetFolder);
        DataObject created = templateDO.createFromTemplate(targetFolderDF, name, params);

        return Collections.singleton(created.getPrimaryFile());
    }

    @Override
    public void uninitialize(WizardDescriptor wizard) {
        this.wizard = null;
        panels = null;
    }

    @Override
    public WizardDescriptor.Panel<WizardDescriptor> current() {
        return panels[index];
    }

    @Override
    public String name() {
        return NbBundle.getMessage(TodoItemWizardIterator.class,
            "LBL_WizardStep", index + 1, panels.length);
    }

    @Override
    public boolean hasNext() {
        return index < panels.length - 1;
    }

    @Override
    public boolean hasPrevious() {
        return index > 0;
    }

    @Override
    public void nextPanel() {
        if (!hasNext()) {
            throw new NoSuchElementException();
        }
        index++;
    }

    @Override
    public void previousPanel() {
        if (!hasPrevious()) {
            throw new NoSuchElementException();
        }
        index--;
    }

    @Override
    public void addChangeListener(ChangeListener l) {
        // Not needed for simple wizards
    }

    @Override
    public void removeChangeListener(ChangeListener l) {
        // Not needed for simple wizards
    }

    @SuppressWarnings("unchecked")
    private WizardDescriptor.Panel<WizardDescriptor>[] createPanels() {
        return new WizardDescriptor.Panel[] {
            new TodoItemWizardPanel1(),
            new TodoItemWizardPanel2()
        };
    }

    private String[] createSteps() {
        return new String[] {
            NbBundle.getMessage(TodoItemWizardIterator.class, "LBL_Step1"),
            NbBundle.getMessage(TodoItemWizardIterator.class, "LBL_Step2")
        };
    }
}
```

Whew! That's a lot of boilerplate. But notice the `@TemplateRegistration` annotation at the top? That's the modern way to register templates—no `layer.xml` required!

### Creating Wizard Panels

Each wizard step is a panel. Here's the first one (location and name):

```java
package com.example.templates;

import javax.swing.event.ChangeListener;
import org.netbeans.spi.project.ui.templates.support.Templates;
import org.openide.WizardDescriptor;
import org.openide.util.HelpCtx;

public class TodoItemWizardPanel1 implements WizardDescriptor.Panel<WizardDescriptor> {

    private TodoItemVisualPanel1 component;

    @Override
    public TodoItemVisualPanel1 getComponent() {
        if (component == null) {
            component = new TodoItemVisualPanel1();
        }
        return component;
    }

    @Override
    public HelpCtx getHelp() {
        return HelpCtx.DEFAULT_HELP;
    }

    @Override
    public boolean isValid() {
        // Validate the panel's input
        return true;
    }

    @Override
    public void addChangeListener(ChangeListener l) {
        // Add listener support if needed
    }

    @Override
    public void removeChangeListener(ChangeListener l) {
        // Remove listener support if needed
    }

    @Override
    public void readSettings(WizardDescriptor wiz) {
        // Read settings from wizard
        component.setTargetFolder(Templates.getTargetFolder(wiz));
        component.setTargetName(Templates.getTargetName(wiz));
    }

    @Override
    public void storeSettings(WizardDescriptor wiz) {
        // Store settings to wizard
        wiz.putProperty("targetFolder", component.getTargetFolder());
        wiz.putProperty("targetName", component.getTargetName());
    }
}
```

And here's the second panel (TODO item options):

```java
package com.example.templates;

import javax.swing.event.ChangeListener;
import org.openide.WizardDescriptor;
import org.openide.util.HelpCtx;

public class TodoItemWizardPanel2 implements WizardDescriptor.Panel<WizardDescriptor> {

    private TodoItemVisualPanel2 component;

    @Override
    public TodoItemVisualPanel2 getComponent() {
        if (component == null) {
            component = new TodoItemVisualPanel2();
        }
        return component;
    }

    @Override
    public HelpCtx getHelp() {
        return HelpCtx.DEFAULT_HELP;
    }

    @Override
    public boolean isValid() {
        return true;
    }

    @Override
    public void addChangeListener(ChangeListener l) {
    }

    @Override
    public void removeChangeListener(ChangeListener l) {
    }

    @Override
    public void readSettings(WizardDescriptor wiz) {
        // Read previous settings if needed
    }

    @Override
    public void storeSettings(WizardDescriptor wiz) {
        wiz.putProperty("generateGettersSetters", component.isGenerateGettersSetters());
        wiz.putProperty("generateBuilder", component.isGenerateBuilder());
        wiz.putProperty("defaultPriority", component.getDefaultPriority());
    }
}
```

### The Visual Components

You'd typically create the UI using NetBeans' Matisse GUI builder, but here's what the second panel might look like in code:

```java
package com.example.templates;

import javax.swing.*;
import java.awt.*;

public class TodoItemVisualPanel2 extends JPanel {

    private JCheckBox generateGettersSettersCheckBox;
    private JCheckBox generateBuilderCheckBox;
    private JComboBox<String> defaultPriorityCombo;

    public TodoItemVisualPanel2() {
        initComponents();
    }

    private void initComponents() {
        setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.anchor = GridBagConstraints.WEST;
        gbc.insets = new Insets(5, 5, 5, 5);

        // Title
        JLabel titleLabel = new JLabel("<html><h2>TODO Item Options</h2></html>");
        gbc.gridx = 0;
        gbc.gridy = 0;
        gbc.gridwidth = 2;
        add(titleLabel, gbc);

        // Generate getters/setters
        generateGettersSettersCheckBox = new JCheckBox("Generate getters and setters");
        generateGettersSettersCheckBox.setSelected(true);
        gbc.gridy = 1;
        add(generateGettersSettersCheckBox, gbc);

        // Generate builder
        generateBuilderCheckBox = new JCheckBox("Generate builder pattern");
        generateBuilderCheckBox.setSelected(false);
        gbc.gridy = 2;
        add(generateBuilderCheckBox, gbc);

        // Default priority
        gbc.gridy = 3;
        gbc.gridwidth = 1;
        add(new JLabel("Default Priority:"), gbc);

        defaultPriorityCombo = new JComboBox<>(new String[] {
            "LOW", "MEDIUM", "HIGH", "URGENT"
        });
        defaultPriorityCombo.setSelectedItem("MEDIUM");
        gbc.gridx = 1;
        add(defaultPriorityCombo, gbc);
    }

    public boolean isGenerateGettersSetters() {
        return generateGettersSettersCheckBox.isSelected();
    }

    public boolean isGenerateBuilder() {
        return generateBuilderCheckBox.isSelected();
    }

    public String getDefaultPriority() {
        return (String) defaultPriorityCombo.getSelectedItem();
    }

    @Override
    public String getName() {
        return "TODO Item Options";
    }
}
```

Now when developers create a new TODO item, they get a wizard that asks for options, then generates customized code based on their choices. It's like a "build your own adventure" for code generation!

## Programmatic Code Generation

Sometimes you need to generate code without templates—maybe you're generating code based on annotations, or parsing an external schema. Welcome to programmatic code generation.

### Using JavaSource API

The JavaSource API lets you manipulate Java files programmatically:

```java
package com.example.codegen;

import com.sun.source.tree.*;
import java.io.IOException;
import java.util.*;
import javax.lang.model.element.Modifier;
import org.netbeans.api.java.source.*;
import org.openide.filesystems.FileObject;

public class GetterSetterGenerator {

    public static void generateGettersSetters(FileObject javaFile,
                                              String fieldName,
                                              String fieldType) throws IOException {

        JavaSource js = JavaSource.forFileObject(javaFile);

        js.runModificationTask(new Task<WorkingCopy>() {
            @Override
            public void run(WorkingCopy workingCopy) throws Exception {
                workingCopy.toPhase(JavaSource.Phase.RESOLVED);

                TreeMaker make = workingCopy.getTreeMaker();

                // Find the class
                CompilationUnitTree cut = workingCopy.getCompilationUnit();
                for (Tree typeDecl : cut.getTypeDecls()) {
                    if (typeDecl.getKind() == Tree.Kind.CLASS) {
                        ClassTree classTree = (ClassTree) typeDecl;

                        // Generate getter
                        MethodTree getter = createGetter(make, fieldName, fieldType);

                        // Generate setter
                        MethodTree setter = createSetter(make, fieldName, fieldType);

                        // Add methods to class
                        ClassTree modifiedClass = make.addClassMember(classTree, getter);
                        modifiedClass = make.addClassMember(modifiedClass, setter);

                        // Replace the old class with the modified one
                        workingCopy.rewrite(classTree, modifiedClass);
                    }
                }
            }
        }).commit();
    }

    private static MethodTree createGetter(TreeMaker make, String fieldName, String fieldType) {
        // Create method name (e.g., "getTitle")
        String methodName = "get" + capitalize(fieldName);

        // Create return statement
        ReturnTree returnTree = make.Return(make.Identifier(fieldName));

        // Create method body
        BlockTree body = make.Block(Collections.singletonList(returnTree), false);

        // Create the method
        return make.Method(
            make.Modifiers(EnumSet.of(Modifier.PUBLIC)),
            methodName,
            make.Identifier(fieldType),  // return type
            Collections.emptyList(),     // type parameters
            Collections.emptyList(),     // parameters
            Collections.emptyList(),     // throws
            body,
            null                         // default value
        );
    }

    private static MethodTree createSetter(TreeMaker make, String fieldName, String fieldType) {
        String methodName = "set" + capitalize(fieldName);

        // Create parameter
        VariableTree param = make.Variable(
            make.Modifiers(EnumSet.noneOf(Modifier.class)),
            fieldName,
            make.Identifier(fieldType),
            null
        );

        // Create assignment statement (this.fieldName = fieldName)
        ExpressionTree fieldAccess = make.MemberSelect(
            make.Identifier("this"),
            fieldName
        );

        AssignmentTree assignment = make.Assignment(
            fieldAccess,
            make.Identifier(fieldName)
        );

        ExpressionStatementTree assignmentStatement = make.ExpressionStatement(assignment);

        // Create method body
        BlockTree body = make.Block(
            Collections.singletonList(assignmentStatement),
            false
        );

        // Create the method
        return make.Method(
            make.Modifiers(EnumSet.of(Modifier.PUBLIC)),
            methodName,
            make.PrimitiveType(TypeKind.VOID),
            Collections.emptyList(),
            Collections.singletonList(param),
            Collections.emptyList(),
            body,
            null
        );
    }

    private static String capitalize(String str) {
        if (str == null || str.isEmpty()) {
            return str;
        }
        return str.substring(0, 1).toUpperCase() + str.substring(1);
    }
}
```

This uses the Java compiler API's tree manipulation features. It's powerful but verbose. Think of it as surgery on your source code—precise but requiring steady hands.

### Triggering Code Generation

You might trigger this from an action:

```java
package com.example.codegen;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import javax.swing.text.JTextComponent;
import org.netbeans.api.editor.EditorRegistry;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionRegistration;
import org.openide.cookies.EditorCookie;
import org.openide.filesystems.FileObject;
import org.openide.loaders.DataObject;
import org.openide.util.NbBundle;

@ActionID(
    category = "Source",
    id = "com.example.codegen.GenerateGetterSetterAction"
)
@ActionRegistration(
    displayName = "#CTL_GenerateGetterSetterAction"
)
@ActionReference(path = "Editors/text/x-java/Popup", position = 1200)
@NbBundle.Messages("CTL_GenerateGetterSetterAction=Generate Getter/Setter")
public class GenerateGetterSetterAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        JTextComponent editor = EditorRegistry.lastFocusedComponent();
        if (editor == null) {
            return;
        }

        DataObject dob = (DataObject) editor.getDocument()
            .getProperty(Document.StreamDescriptionProperty);

        if (dob == null) {
            return;
        }

        FileObject fo = dob.getPrimaryFile();

        // For this example, let's generate for a hardcoded field
        // In reality, you'd parse the cursor position and determine the field
        try {
            GetterSetterGenerator.generateGettersSetters(fo, "title", "String");
        } catch (IOException ex) {
            Exceptions.printStackTrace(ex);
        }
    }
}
```

Right-click in a Java file, select "Generate Getter/Setter", and boom—instant boilerplate!

## Live Templates and Code Snippets

Live templates are those handy abbreviations you can type and expand. Like typing `psvm` and getting `public static void main`.

### Creating Code Templates

Code templates are registered in the `Editors/text/x-java/CodeTemplates` folder:

```xml
<filesystem>
    <folder name="Editors">
        <folder name="text">
            <folder name="x-java">
                <folder name="CodeTemplates">
                    <file name="todo.xml">
                        <![CDATA[
                        <?xml version="1.0" encoding="UTF-8"?>
                        <!DOCTYPE codetemplates PUBLIC "-//NetBeans//DTD Editor Code Templates settings 1.0//EN" "http://www.netbeans.org/dtds/EditorCodeTemplates-1_0.dtd">
                        <codetemplates>
                            <codetemplate abbreviation="todo">
                                <code><![CDATA[// TODO: ${cursor}]]]]><![CDATA[></code>
                                <description>Insert TODO comment</description>
                            </codetemplate>
                        </codetemplates>
                        ]]>
                    </file>
                </folder>
            </folder>
        </folder>
    </folder>
</filesystem>
```

Now typing `todo` + Tab inserts a TODO comment with the cursor positioned for immediate typing.

### Template Parameters

You can use these parameters in code templates:

```xml
<codetemplate abbreviation="testm">
    <code><![CDATA[@Test
public void test${testName}() {
    // Arrange
    ${cursor}

    // Act

    // Assert
}]]></code>
    <description>JUnit test method</description>
</codetemplate>
```

Available parameters:
- `${cursor}` - Where the cursor goes after expansion
- `${selection}` - Currently selected text
- `${date}` - Current date
- `${time}` - Current time
- `${user}` - Username
- Custom parameters that get filled in

### Programmatic Template Registration

You can also register templates programmatically:

```java
package com.example.templates;

import org.netbeans.api.editor.mimelookup.MimePath;
import org.netbeans.spi.editor.codegen.CodeGenerator;
import org.netbeans.spi.editor.codegen.CodeGeneratorContextProvider;

@MimeRegistration(mimeType = "text/x-java", service = CodeGenerator.Factory.class)
public class TodoCodeGeneratorFactory implements CodeGenerator.Factory {

    @Override
    public List<? extends CodeGenerator> create(Lookup context) {
        return Collections.singletonList(new TodoCodeGenerator(context));
    }

    private static class TodoCodeGenerator implements CodeGenerator {

        private final Lookup context;

        TodoCodeGenerator(Lookup context) {
            this.context = context;
        }

        @Override
        public String getDisplayName() {
            return "Insert TODO Item";
        }

        @Override
        public void invoke() {
            JTextComponent editor = EditorRegistry.lastFocusedComponent();
            if (editor != null) {
                try {
                    Document doc = editor.getDocument();
                    int caretPos = editor.getCaretPosition();

                    String code = "// TODO: Complete this\n";
                    doc.insertString(caretPos, code, null);
                    editor.setCaretPosition(caretPos + code.length());

                } catch (BadLocationException ex) {
                    Exceptions.printStackTrace(ex);
                }
            }
        }
    }
}
```

This shows up in the Alt+Insert menu as "Insert TODO Item".

## Mini-Project: REST API Code Generator

Let's build something practical—a code generator that creates a complete REST API from a simple specification!

### The Specification Format

We'll use a simple YAML format to specify our API:

```yaml
# todo-api.yaml
entity: TodoItem
fields:
  - name: id
    type: Long
    primary: true
  - name: title
    type: String
    required: true
  - name: description
    type: String
  - name: priority
    type: Priority
    enumValues: [LOW, MEDIUM, HIGH, URGENT]
  - name: completed
    type: boolean
    defaultValue: false

endpoints:
  - method: GET
    path: /todos
    description: Get all TODO items
  - method: GET
    path: /todos/{id}
    description: Get TODO by ID
  - method: POST
    path: /todos
    description: Create new TODO
  - method: PUT
    path: /todos/{id}
    description: Update TODO
  - method: DELETE
    path: /todos/{id}
    description: Delete TODO
```

### The Model Parser

First, let's parse this specification:

```java
package com.example.restgen;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.dataformat.yaml.YAMLFactory;
import java.io.IOException;
import java.io.InputStream;
import java.util.*;

public class ApiSpecification {

    private String entity;
    private List<Field> fields;
    private List<Endpoint> endpoints;

    public static class Field {
        private String name;
        private String type;
        private boolean primary;
        private boolean required;
        private String defaultValue;
        private List<String> enumValues;

        // Getters and setters...

        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public String getType() { return type; }
        public void setType(String type) { this.type = type; }
        public boolean isPrimary() { return primary; }
        public void setPrimary(boolean primary) { this.primary = primary; }
        public boolean isRequired() { return required; }
        public void setRequired(boolean required) { this.required = required; }
        public String getDefaultValue() { return defaultValue; }
        public void setDefaultValue(String defaultValue) { this.defaultValue = defaultValue; }
        public List<String> getEnumValues() { return enumValues; }
        public void setEnumValues(List<String> enumValues) { this.enumValues = enumValues; }

        public boolean isEnum() {
            return enumValues != null && !enumValues.isEmpty();
        }
    }

    public static class Endpoint {
        private String method;
        private String path;
        private String description;

        public String getMethod() { return method; }
        public void setMethod(String method) { this.method = method; }
        public String getPath() { return path; }
        public void setPath(String path) { this.path = path; }
        public String getDescription() { return description; }
        public void setDescription(String description) { this.description = description; }
    }

    // Getters and setters

    public String getEntity() { return entity; }
    public void setEntity(String entity) { this.entity = entity; }
    public List<Field> getFields() { return fields; }
    public void setFields(List<Field> fields) { this.fields = fields; }
    public List<Endpoint> getEndpoints() { return endpoints; }
    public void setEndpoints(List<Endpoint> endpoints) { this.endpoints = endpoints; }

    public static ApiSpecification load(InputStream input) throws IOException {
        ObjectMapper mapper = new ObjectMapper(new YAMLFactory());
        return mapper.readValue(input, ApiSpecification.class);
    }
}
```

### The Entity Generator

Now let's generate the entity class:

```java
package com.example.restgen;

import java.io.IOException;
import java.io.Writer;
import java.util.List;

public class EntityGenerator {

    private final ApiSpecification spec;

    public EntityGenerator(ApiSpecification spec) {
        this.spec = spec;
    }

    public void generate(Writer writer) throws IOException {
        String entity = spec.getEntity();
        List<ApiSpecification.Field> fields = spec.getFields();

        // Package and imports
        writer.write("package com.example.api.model;\n\n");
        writer.write("import jakarta.persistence.*;\n");
        writer.write("import jakarta.validation.constraints.*;\n");
        writer.write("import java.util.Objects;\n\n");

        // Class declaration
        writer.write("@Entity\n");
        writer.write("@Table(name = \"" + toSnakeCase(entity) + "\")\n");
        writer.write("public class " + entity + " {\n\n");

        // Generate enum if needed
        for (ApiSpecification.Field field : fields) {
            if (field.isEnum()) {
                generateEnum(writer, field);
            }
        }

        // Fields
        for (ApiSpecification.Field field : fields) {
            generateField(writer, field);
        }

        writer.write("\n");

        // Constructor
        writer.write("    public " + entity + "() {\n");
        writer.write("    }\n\n");

        // Getters and setters
        for (ApiSpecification.Field field : fields) {
            generateGetter(writer, field);
            generateSetter(writer, field);
        }

        // equals and hashCode
        generateEquals(writer, entity, fields);
        generateHashCode(writer, fields);

        // toString
        generateToString(writer, entity, fields);

        writer.write("}\n");
    }

    private void generateEnum(Writer writer, ApiSpecification.Field field) throws IOException {
        writer.write("    public enum " + field.getType() + " {\n");
        writer.write("        " + String.join(", ", field.getEnumValues()) + "\n");
        writer.write("    }\n\n");
    }

    private void generateField(Writer writer, ApiSpecification.Field field) throws IOException {
        // Annotations
        if (field.isPrimary()) {
            writer.write("    @Id\n");
            writer.write("    @GeneratedValue(strategy = GenerationType.IDENTITY)\n");
        }

        if (field.isRequired()) {
            writer.write("    @NotNull\n");
        }

        writer.write("    @Column");
        if (field.isRequired()) {
            writer.write("(nullable = false)");
        }
        writer.write("\n");

        // Field declaration
        String defaultValue = field.getDefaultValue() != null
            ? " = " + formatDefault(field)
            : "";
        writer.write("    private " + field.getType() + " " + field.getName() + defaultValue + ";\n\n");
    }

    private void generateGetter(Writer writer, ApiSpecification.Field field) throws IOException {
        String methodName = "get" + capitalize(field.getName());
        if ("boolean".equals(field.getType())) {
            methodName = "is" + capitalize(field.getName());
        }

        writer.write("    public " + field.getType() + " " + methodName + "() {\n");
        writer.write("        return " + field.getName() + ";\n");
        writer.write("    }\n\n");
    }

    private void generateSetter(Writer writer, ApiSpecification.Field field) throws IOException {
        String methodName = "set" + capitalize(field.getName());

        writer.write("    public void " + methodName + "(" + field.getType() + " " + field.getName() + ") {\n");
        writer.write("        this." + field.getName() + " = " + field.getName() + ";\n");
        writer.write("    }\n\n");
    }

    private void generateEquals(Writer writer, String entity, List<ApiSpecification.Field> fields) throws IOException {
        writer.write("    @Override\n");
        writer.write("    public boolean equals(Object o) {\n");
        writer.write("        if (this == o) return true;\n");
        writer.write("        if (o == null || getClass() != o.getClass()) return false;\n");
        writer.write("        " + entity + " that = (" + entity + ") o;\n");

        // Find primary key field
        ApiSpecification.Field primaryKey = fields.stream()
            .filter(ApiSpecification.Field::isPrimary)
            .findFirst()
            .orElse(null);

        if (primaryKey != null) {
            writer.write("        return Objects.equals(" + primaryKey.getName() + ", that." + primaryKey.getName() + ");\n");
        }

        writer.write("    }\n\n");
    }

    private void generateHashCode(Writer writer, List<ApiSpecification.Field> fields) throws IOException {
        writer.write("    @Override\n");
        writer.write("    public int hashCode() {\n");

        ApiSpecification.Field primaryKey = fields.stream()
            .filter(ApiSpecification.Field::isPrimary)
            .findFirst()
            .orElse(null);

        if (primaryKey != null) {
            writer.write("        return Objects.hash(" + primaryKey.getName() + ");\n");
        }

        writer.write("    }\n\n");
    }

    private void generateToString(Writer writer, String entity, List<ApiSpecification.Field> fields) throws IOException {
        writer.write("    @Override\n");
        writer.write("    public String toString() {\n");
        writer.write("        return \"" + entity + "{\" +\n");

        for (int i = 0; i < fields.size(); i++) {
            ApiSpecification.Field field = fields.get(i);
            writer.write("                \"" + field.getName() + "=\" + " + field.getName());
            if (i < fields.size() - 1) {
                writer.write(" + \", \" +\n");
            } else {
                writer.write(" +\n");
            }
        }

        writer.write("                '}';\n");
        writer.write("    }\n");
    }

    private String formatDefault(ApiSpecification.Field field) {
        if ("String".equals(field.getType())) {
            return "\"" + field.getDefaultValue() + "\"";
        } else if ("boolean".equals(field.getType())) {
            return field.getDefaultValue();
        } else if (field.isEnum()) {
            return field.getType() + "." + field.getDefaultValue();
        }
        return field.getDefaultValue();
    }

    private String capitalize(String str) {
        return str.substring(0, 1).toUpperCase() + str.substring(1);
    }

    private String toSnakeCase(String str) {
        return str.replaceAll("([a-z])([A-Z])", "$1_$2").toLowerCase();
    }
}
```

### The Repository Generator

Generate a Spring Data JPA repository:

```java
package com.example.restgen;

import java.io.IOException;
import java.io.Writer;

public class RepositoryGenerator {

    private final ApiSpecification spec;

    public RepositoryGenerator(ApiSpecification spec) {
        this.spec = spec;
    }

    public void generate(Writer writer) throws IOException {
        String entity = spec.getEntity();

        // Find the ID type
        String idType = spec.getFields().stream()
            .filter(ApiSpecification.Field::isPrimary)
            .map(ApiSpecification.Field::getType)
            .findFirst()
            .orElse("Long");

        // Package and imports
        writer.write("package com.example.api.repository;\n\n");
        writer.write("import com.example.api.model." + entity + ";\n");
        writer.write("import org.springframework.data.jpa.repository.JpaRepository;\n");
        writer.write("import org.springframework.stereotype.Repository;\n\n");

        // Interface
        writer.write("@Repository\n");
        writer.write("public interface " + entity + "Repository extends JpaRepository<" + entity + ", " + idType + "> {\n");
        writer.write("}\n");
    }
}
```

### The Controller Generator

And finally, the REST controller:

```java
package com.example.restgen;

import java.io.IOException;
import java.io.Writer;
import java.util.List;

public class ControllerGenerator {

    private final ApiSpecification spec;

    public ControllerGenerator(ApiSpecification spec) {
        this.spec = spec;
    }

    public void generate(Writer writer) throws IOException {
        String entity = spec.getEntity();
        String entityVar = toLowerFirst(entity);

        // Package and imports
        writer.write("package com.example.api.controller;\n\n");
        writer.write("import com.example.api.model." + entity + ";\n");
        writer.write("import com.example.api.repository." + entity + "Repository;\n");
        writer.write("import org.springframework.beans.factory.annotation.Autowired;\n");
        writer.write("import org.springframework.http.*;\n");
        writer.write("import org.springframework.web.bind.annotation.*;\n");
        writer.write("import jakarta.validation.Valid;\n");
        writer.write("import java.util.List;\n\n");

        // Class declaration
        writer.write("@RestController\n");
        writer.write("@RequestMapping(\"/api/" + toKebabCase(entity) + "s\")\n");
        writer.write("public class " + entity + "Controller {\n\n");

        // Repository field
        writer.write("    @Autowired\n");
        writer.write("    private " + entity + "Repository repository;\n\n");

        // Generate endpoint methods
        for (ApiSpecification.Endpoint endpoint : spec.getEndpoints()) {
            generateEndpoint(writer, entity, entityVar, endpoint);
        }

        writer.write("}\n");
    }

    private void generateEndpoint(Writer writer, String entity, String entityVar, ApiSpecification.Endpoint endpoint) throws IOException {
        String method = endpoint.getMethod();
        String path = endpoint.getPath();

        writer.write("    /**\n");
        writer.write("     * " + endpoint.getDescription() + "\n");
        writer.write("     */\n");

        switch (method) {
            case "GET":
                if (path.contains("{id}")) {
                    generateGetById(writer, entity, entityVar);
                } else {
                    generateGetAll(writer, entity, entityVar);
                }
                break;
            case "POST":
                generateCreate(writer, entity, entityVar);
                break;
            case "PUT":
                generateUpdate(writer, entity, entityVar);
                break;
            case "DELETE":
                generateDelete(writer, entity, entityVar);
                break;
        }

        writer.write("\n");
    }

    private void generateGetAll(Writer writer, String entity, String entityVar) throws IOException {
        writer.write("    @GetMapping\n");
        writer.write("    public List<" + entity + "> getAll() {\n");
        writer.write("        return repository.findAll();\n");
        writer.write("    }\n\n");
    }

    private void generateGetById(Writer writer, String entity, String entityVar) throws IOException {
        writer.write("    @GetMapping(\"/{id}\")\n");
        writer.write("    public ResponseEntity<" + entity + "> getById(@PathVariable Long id) {\n");
        writer.write("        return repository.findById(id)\n");
        writer.write("            .map(ResponseEntity::ok)\n");
        writer.write("            .orElse(ResponseEntity.notFound().build());\n");
        writer.write("    }\n\n");
    }

    private void generateCreate(Writer writer, String entity, String entityVar) throws IOException {
        writer.write("    @PostMapping\n");
        writer.write("    public ResponseEntity<" + entity + "> create(@Valid @RequestBody " + entity + " " + entityVar + ") {\n");
        writer.write("        " + entity + " saved = repository.save(" + entityVar + ");\n");
        writer.write("        return ResponseEntity.status(HttpStatus.CREATED).body(saved);\n");
        writer.write("    }\n\n");
    }

    private void generateUpdate(Writer writer, String entity, String entityVar) throws IOException {
        writer.write("    @PutMapping(\"/{id}\")\n");
        writer.write("    public ResponseEntity<" + entity + "> update(@PathVariable Long id, @Valid @RequestBody " + entity + " " + entityVar + ") {\n");
        writer.write("        if (!repository.existsById(id)) {\n");
        writer.write("            return ResponseEntity.notFound().build();\n");
        writer.write("        }\n");
        writer.write("        " + entityVar + ".setId(id);\n");
        writer.write("        " + entity + " updated = repository.save(" + entityVar + ");\n");
        writer.write("        return ResponseEntity.ok(updated);\n");
        writer.write("    }\n\n");
    }

    private void generateDelete(Writer writer, String entity, String entityVar) throws IOException {
        writer.write("    @DeleteMapping(\"/{id}\")\n");
        writer.write("    public ResponseEntity<Void> delete(@PathVariable Long id) {\n");
        writer.write("        if (!repository.existsById(id)) {\n");
        writer.write("            return ResponseEntity.notFound().build();\n");
        writer.write("        }\n");
        writer.write("        repository.deleteById(id);\n");
        writer.write("        return ResponseEntity.noContent().build();\n");
        writer.write("    }\n\n");
    }

    private String toLowerFirst(String str) {
        return str.substring(0, 1).toLowerCase() + str.substring(1);
    }

    private String toKebabCase(String str) {
        return str.replaceAll("([a-z])([A-Z])", "$1-$2").toLowerCase();
    }
}
```

### Wiring It All Together

Create an action to trigger the generation:

```java
package com.example.restgen;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.io.*;
import javax.swing.*;
import org.openide.awt.*;
import org.openide.filesystems.*;
import org.openide.util.NbBundle;

@ActionID(
    category = "Tools",
    id = "com.example.restgen.GenerateRestApiAction"
)
@ActionRegistration(
    displayName = "#CTL_GenerateRestApiAction"
)
@ActionReference(path = "Menu/Tools", position = 300)
@NbBundle.Messages("CTL_GenerateRestApiAction=Generate REST API from Specification")
public class GenerateRestApiAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Let user select the YAML file
        JFileChooser chooser = new JFileChooser();
        chooser.setDialogTitle("Select API Specification (YAML)");
        chooser.setFileFilter(new javax.swing.filechooser.FileNameExtensionFilter("YAML files", "yaml", "yml"));

        if (chooser.showOpenDialog(null) != JFileChooser.APPROVE_OPTION) {
            return;
        }

        File specFile = chooser.getSelectedFile();

        try {
            // Load specification
            ApiSpecification spec = ApiSpecification.load(new FileInputStream(specFile));

            // Select output directory
            FileObject outputDir = selectOutputDirectory();
            if (outputDir == null) {
                return;
            }

            // Generate files
            generateApi(spec, outputDir);

            JOptionPane.showMessageDialog(null,
                "REST API generated successfully!",
                "Success",
                JOptionPane.INFORMATION_MESSAGE);

        } catch (IOException ex) {
            JOptionPane.showMessageDialog(null,
                "Error generating API: " + ex.getMessage(),
                "Error",
                JOptionPane.ERROR_MESSAGE);
        }
    }

    private void generateApi(ApiSpecification spec, FileObject outputDir) throws IOException {
        String entity = spec.getEntity();

        // Create package structure
        FileObject modelDir = FileUtil.createFolder(outputDir, "model");
        FileObject repoDir = FileUtil.createFolder(outputDir, "repository");
        FileObject controllerDir = FileUtil.createFolder(outputDir, "controller");

        // Generate entity
        FileObject entityFile = modelDir.createData(entity, "java");
        try (Writer writer = new OutputStreamWriter(entityFile.getOutputStream())) {
            new EntityGenerator(spec).generate(writer);
        }

        // Generate repository
        FileObject repoFile = repoDir.createData(entity + "Repository", "java");
        try (Writer writer = new OutputStreamWriter(repoFile.getOutputStream())) {
            new RepositoryGenerator(spec).generate(writer);
        }

        // Generate controller
        FileObject controllerFile = controllerDir.createData(entity + "Controller", "java");
        try (Writer writer = new OutputStreamWriter(controllerFile.getOutputStream())) {
            new ControllerGenerator(spec).generate(writer);
        }
    }

    private FileObject selectOutputDirectory() {
        // Implementation to select output directory
        // For brevity, returning a placeholder
        return null;
    }
}
```

### Using the Generator

Now developers can:

1. Create a YAML specification file
2. Select **Tools > Generate REST API from Specification**
3. Choose their spec file
4. Get a complete, working REST API with entity, repository, and controller!

That's the power of code generation—turning a simple specification into hundreds of lines of boilerplate-free code.

## Common Pitfalls

### Pitfall 1: Forgetting to Escape FreeMarker Syntax

**Problem**: Your template contains `${something}` that you want in the output, but FreeMarker tries to substitute it.

**Solution**: Escape it with `<#noparse>...</#noparse>`:

```freemarker
<#noparse>
String message = "Hello ${user}";  // This will appear literally in output
</#noparse>
```

### Pitfall 2: Not Validating Template Parameters

**Problem**: Your template assumes a parameter exists, but it's null, causing errors.

**Solution**: Always check with `??`:

```freemarker
<#if superClass??>
extends ${superClass}
</#if>
```

### Pitfall 3: Generated Code Doesn't Compile

**Problem**: Your generator creates syntactically invalid code.

**Solution**: Test your generators extensively! Better yet, use the JavaSource API which validates syntax:

```java
// JavaSource API catches syntax errors at generation time
workingCopy.toPhase(JavaSource.Phase.PARSED);  // Will fail if syntax is invalid
```

### Pitfall 4: Not Formatting Generated Code

**Problem**: Generated code is unreadable, not indented properly.

**Solution**: Use NetBeans' formatting API:

```java
import org.netbeans.modules.editor.indent.api.Reformat;

Reformat reformat = Reformat.get(document);
reformat.lock();
try {
    reformat.reformat(0, document.getLength());
} finally {
    reformat.unlock();
}
```

### Pitfall 5: Hardcoding Paths and Packages

**Problem**: Your generator assumes specific package structures.

**Solution**: Let users choose or infer from context:

```java
// Get package from target folder
FileObject targetFolder = Templates.getTargetFolder(wizard);
String packageName = FileUtil.getRelativePath(sourceRoot, targetFolder)
    .replace('/', '.');
```

## Pro Tips

### Tip 1: Use @TemplateRegistration

The annotation-based registration is cleaner than `layer.xml`:

```java
@TemplateRegistration(
    folder = "Classes",
    displayName = "#TodoItemTemplate",
    description = "TodoItemDescription.html",
    content = "TodoItem.java.template",
    scriptEngine = "freemarker",
    category = "java-classes"
)
```

### Tip 2: Create Template Descriptions

Users appreciate knowing what a template does. Create an HTML description file:

```html
<!-- TodoItemDescription.html -->
<html>
<body>
    <h2>TODO Item Class</h2>
    <p>Creates a TODO item class with:</p>
    <ul>
        <li>Title, description, and priority fields</li>
        <li>Created and due date tracking</li>
        <li>Completion status</li>
        <li>All getters and setters</li>
    </ul>
</body>
</html>
```

### Tip 3: Leverage FreeMarker Macros

For complex, reusable template logic:

```freemarker
<#macro generateField fieldName fieldType>
private ${fieldType} ${fieldName};

public ${fieldType} get${fieldName?cap_first}() {
    return ${fieldName};
}

public void set${fieldName?cap_first}(${fieldType} ${fieldName}) {
    this.${fieldName} = ${fieldName};
}
</#macro>

<#-- Usage -->
<@generateField "title" "String" />
<@generateField "priority" "Priority" />
```

### Tip 4: Validate in the Wizard

Prevent errors by validating early:

```java
@Override
public boolean isValid() {
    String name = component.getTargetName();
    if (name == null || name.trim().isEmpty()) {
        wizard.putProperty(WizardDescriptor.PROP_ERROR_MESSAGE, "Name is required");
        return false;
    }
    if (!name.matches("[A-Z][a-zA-Z0-9]*")) {
        wizard.putProperty(WizardDescriptor.PROP_ERROR_MESSAGE, "Invalid class name");
        return false;
    }
    return true;
}
```

### Tip 5: Generate Complete File Structures

Don't just generate single files—generate entire features:

```java
public Set<FileObject> instantiate() throws IOException {
    Set<FileObject> created = new HashSet<>();

    // Generate entity
    created.add(generateEntity());

    // Generate repository
    created.add(generateRepository());

    // Generate controller
    created.add(generateController());

    // Generate tests
    created.add(generateEntityTest());
    created.add(generateControllerTest());

    return created;
}
```

## Further Reading

- **NetBeans Template Documentation**: https://bits.netbeans.org/dev/javadoc/org-openide-loaders/org/openide/loaders/doc-files/api.html
- **FreeMarker Manual**: https://freemarker.apache.org/docs/
- **JavaSource API Guide**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-java-source/overview-summary.html
- **Code Template Tutorial**: https://platform.netbeans.org/tutorials/nbm-code-template.html
- **File Template Module Tutorial**: https://platform.netbeans.org/tutorials/nbm-filetemplates.html

## What We've Learned

In this chapter, we've explored the art and science of code generation:

1. **Template System**: How NetBeans uses FreeMarker templates for file generation
2. **File Templates**: Creating templates with parameter substitution
3. **Template Wizards**: Building multi-step wizards for complex input
4. **Programmatic Generation**: Using JavaSource API for code manipulation
5. **Code Snippets**: Live templates for quick code insertion
6. **Complete Example**: A REST API generator from YAML specifications

Code generation is all about making developers more productive by automating the repetitive parts of coding. Whether it's simple templates for common classes or sophisticated generators for entire application layers, the goal is the same: less boilerplate, more business logic.

Remember: Good code generation doesn't just save time—it ensures consistency, reduces errors, and codifies best practices. When you generate code, you're not being lazy; you're being smart.

## Up Next

In **Chapter 37: Debugging and Profiling Support**, we'll learn how to add debugging features to our plugins, integrate with NetBeans' profiler, and help developers track down those pesky bugs!