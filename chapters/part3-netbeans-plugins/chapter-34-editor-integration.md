# Chapter 34: Editor Integration - Making the Editor Yours

> "The editor is where developers spend most of their time. Make it smart, make it fast, make it helpful." - NetBeans Developer Guide

Welcome to Chapter 34! The heart of any IDE is its **editor**, and NetBeans provides powerful APIs for extending it. In this chapter, you'll learn how to add syntax highlighting, code completion, error hints, quick fixes, and more to the editor.

In this chapter, we'll explore:
- The Editor API architecture
- Syntax highlighting and lexer/parser
- Code completion and templates
- Error hints and quick fixes
- Code folding and navigation
- Editor actions and context menus
- Building a custom language plugin

## 34.1 Editor API Overview

The NetBeans Editor is highly extensible through several APIs:

```
Editor Stack
├── Editor UI Layer (what user sees)
├── Editor Actions (keyboard shortcuts, menus)
├── Code Completion
├── Hints & Quick Fixes
├── Syntax Highlighting
├── Lexer (tokenization)
└── Document (text model)
```

### Key Components

1. **Lexer**: Breaks text into tokens (keywords, identifiers, strings, etc.)
2. **Parser**: Analyzes structure (AST)
3. **Syntax Highlighting**: Colors tokens
4. **Code Completion**: Auto-complete suggestions
5. **Hints**: Error detection and quick fixes
6. **Actions**: Editor commands

## 34.2 Creating a Simple Language Plugin

Let's create a plugin for a simple language called "TodoLang" (`.todo` files).

### Example TodoLang Syntax

```todo
# This is a comment

TASK "Buy groceries" PRIORITY high DUE 2025-10-25
TASK "Write documentation" PRIORITY medium
TASK "Fix bug #123" PRIORITY low DUE 2025-10-30

DONE "Deploy to production"
```

### Step 1: Register the MIME Type

Create `TodoLanguageResolver.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE MIME-resolver PUBLIC "-//NetBeans//DTD MIME Resolver 1.0//EN"
    "http://www.netbeans.org/dtds/mime-resolver-1_0.dtd">

<MIME-resolver>
    <file>
        <ext name="todo"/>
        <resolver mime="text/x-todo"/>
    </file>
</MIME-resolver>
```

Register it:

```java
package com.example.todolang;

import org.netbeans.api.editor.mimelookup.MimeRegistration;
import org.netbeans.spi.editor.highlighting.HighlightingFactory;

@MimeRegistration(
    mimeType = "text/x-todo",
    service = HighlightingFactory.class
)
public class TodoLanguageRegistration {
    // Registration handled by annotation
}
```

### Step 2: Create the Lexer

The lexer tokenizes the text:

```java
package com.example.todolang.lexer;

import org.netbeans.api.lexer.Language;
import org.netbeans.api.lexer.TokenId;

public enum TodoTokenId implements TokenId {

    KEYWORD("keyword"),
    STRING("string"),
    COMMENT("comment"),
    PRIORITY("priority"),
    DATE("date"),
    WHITESPACE("whitespace"),
    ERROR("error");

    private final String category;

    TodoTokenId(String category) {
        this.category = category;
    }

    @Override
    public String primaryCategory() {
        return category;
    }

    private static final Language<TodoTokenId> LANGUAGE =
        new LanguageHierarchy<TodoTokenId>() {
            @Override
            protected Collection<TodoTokenId> createTokenIds() {
                return EnumSet.allOf(TodoTokenId.class);
            }

            @Override
            protected Lexer<TodoTokenId> createLexer(LexerRestartInfo<TodoTokenId> info) {
                return new TodoLexer(info);
            }

            @Override
            protected String mimeType() {
                return "text/x-todo";
            }
        }.language();

    public static Language<TodoTokenId> language() {
        return LANGUAGE;
    }
}
```

Implement the lexer:

```java
package com.example.todolang.lexer;

import org.netbeans.spi.lexer.Lexer;
import org.netbeans.spi.lexer.LexerRestartInfo;

public class TodoLexer implements Lexer<TodoTokenId> {

    private final LexerRestartInfo<TodoTokenId> info;

    public TodoLexer(LexerRestartInfo<TodoTokenId> info) {
        this.info = info;
    }

    @Override
    public Token<TodoTokenId> nextToken() {
        while (true) {
            int c = info.input().read();

            if (c == LexerInput.EOF) {
                return null;
            }

            // Comments
            if (c == '#') {
                while (true) {
                    c = info.input().read();
                    if (c == '\n' || c == LexerInput.EOF) {
                        break;
                    }
                }
                return info.tokenFactory().createToken(TodoTokenId.COMMENT);
            }

            // Strings
            if (c == '"') {
                while (true) {
                    c = info.input().read();
                    if (c == '"' || c == LexerInput.EOF) {
                        break;
                    }
                }
                return info.tokenFactory().createToken(TodoTokenId.STRING);
            }

            // Keywords
            if (Character.isLetter(c)) {
                while (Character.isLetterOrDigit(info.input().read())) {
                    // Consume word
                }
                info.input().backup(1);

                CharSequence text = info.input().readText();
                String word = text.toString();

                switch (word) {
                    case "TASK":
                    case "DONE":
                    case "PRIORITY":
                    case "DUE":
                        return info.tokenFactory().createToken(TodoTokenId.KEYWORD);
                    case "high":
                    case "medium":
                    case "low":
                        return info.tokenFactory().createToken(TodoTokenId.PRIORITY);
                    default:
                        return info.tokenFactory().createToken(TodoTokenId.ERROR);
                }
            }

            // Dates (simplified: YYYY-MM-DD)
            if (Character.isDigit(c)) {
                int digitCount = 1;
                while (Character.isDigit(info.input().read()) || info.input().read() == '-') {
                    digitCount++;
                }
                info.input().backup(1);

                return info.tokenFactory().createToken(TodoTokenId.DATE);
            }

            // Whitespace
            if (Character.isWhitespace(c)) {
                while (Character.isWhitespace(info.input().read())) {
                    // Consume whitespace
                }
                info.input().backup(1);
                return info.tokenFactory().createToken(TodoTokenId.WHITESPACE);
            }

            // Unknown character
            return info.tokenFactory().createToken(TodoTokenId.ERROR);
        }
    }

    @Override
    public Object state() {
        return null;  // No state needed for simple lexer
    }

    @Override
    public void release() {
        // Cleanup if needed
    }
}
```

### Step 3: Syntax Highlighting

Define colors for tokens:

```java
package com.example.todolang.highlighting;

import org.netbeans.api.editor.settings.AttributesUtilities;
import org.netbeans.api.editor.settings.FontColorSettings;
import org.netbeans.spi.editor.highlighting.HighlightAttributeValue;
import org.netbeans.spi.editor.highlighting.support.AbstractHighlightsContainer;

import javax.swing.text.AttributeSet;
import java.awt.Color;

@MimeRegistration(mimeType = "text/x-todo", service = FontColorSettings.class)
public class TodoSyntaxHighlighting extends AbstractHighlightsContainer {

    public static AttributeSet createAttributeSet(Color color, boolean bold) {
        return AttributesUtilities.createImmutable(
            StyleConstants.Foreground, color,
            StyleConstants.Bold, bold
        );
    }

    // Define colors
    private static final AttributeSet KEYWORD_ATTRS =
        createAttributeSet(new Color(0, 0, 255), true);  // Blue, bold

    private static final AttributeSet STRING_ATTRS =
        createAttributeSet(new Color(0, 128, 0), false);  // Green

    private static final AttributeSet COMMENT_ATTRS =
        createAttributeSet(new Color(128, 128, 128), false);  // Gray

    private static final AttributeSet PRIORITY_ATTRS =
        createAttributeSet(new Color(255, 0, 0), true);  // Red, bold

    private static final AttributeSet DATE_ATTRS =
        createAttributeSet(new Color(128, 0, 128), false);  // Purple

    // Map token types to colors
    public static AttributeSet getAttributesForToken(TodoTokenId tokenId) {
        switch (tokenId) {
            case KEYWORD:
                return KEYWORD_ATTRS;
            case STRING:
                return STRING_ATTRS;
            case COMMENT:
                return COMMENT_ATTRS;
            case PRIORITY:
                return PRIORITY_ATTRS;
            case DATE:
                return DATE_ATTRS;
            default:
                return AttributesUtilities.createImmutable();
        }
    }
}
```

Now `.todo` files have syntax highlighting!

## 34.3 Code Completion

Add auto-completion for keywords:

```java
package com.example.todolang.completion;

import javax.swing.text.Document;
import javax.swing.text.JTextComponent;
import org.netbeans.spi.editor.completion.CompletionProvider;
import org.netbeans.spi.editor.completion.CompletionResultSet;
import org.netbeans.spi.editor.completion.CompletionTask;
import org.netbeans.spi.editor.completion.support.AsyncCompletionQuery;
import org.netbeans.spi.editor.completion.support.AsyncCompletionTask;

@MimeRegistration(mimeType = "text/x-todo", service = CompletionProvider.class)
public class TodoCompletionProvider implements CompletionProvider {

    @Override
    public CompletionTask createTask(int queryType, JTextComponent component) {
        if (queryType != CompletionProvider.COMPLETION_QUERY_TYPE) {
            return null;
        }

        return new AsyncCompletionTask(new AsyncCompletionQuery() {
            @Override
            protected void query(CompletionResultSet resultSet, Document doc, int caretOffset) {
                try {
                    // Get text before caret
                    String text = doc.getText(0, caretOffset);
                    String[] lines = text.split("\n");
                    String currentLine = lines[lines.length - 1];

                    // Suggest keywords
                    if (currentLine.trim().isEmpty() || currentLine.matches("^[A-Z]*$")) {
                        resultSet.addItem(new TodoCompletionItem("TASK \"\" PRIORITY high", caretOffset));
                        resultSet.addItem(new TodoCompletionItem("DONE \"\"", caretOffset));
                    }

                    // Suggest priorities after PRIORITY
                    if (currentLine.contains("PRIORITY")) {
                        resultSet.addItem(new TodoCompletionItem("high", caretOffset));
                        resultSet.addItem(new TodoCompletionItem("medium", caretOffset));
                        resultSet.addItem(new TodoCompletionItem("low", caretOffset));
                    }

                } catch (Exception e) {
                    // Handle error
                } finally {
                    resultSet.finish();
                }
            }
        }, component);
    }

    @Override
    public int getAutoQueryTypes(JTextComponent component, String typedText) {
        return 0;  // Don't auto-trigger
    }
}
```

Completion item:

```java
package com.example.todolang.completion;

import org.netbeans.spi.editor.completion.CompletionItem;
import javax.swing.text.Document;
import javax.swing.text.JTextComponent;
import java.awt.*;

public class TodoCompletionItem implements CompletionItem {

    private final String text;
    private final int caretOffset;

    public TodoCompletionItem(String text, int caretOffset) {
        this.text = text;
        this.caretOffset = caretOffset;
    }

    @Override
    public void defaultAction(JTextComponent component) {
        try {
            Document doc = component.getDocument();
            doc.insertString(caretOffset, text, null);
        } catch (Exception e) {
            // Handle error
        }
    }

    @Override
    public void processKeyEvent(java.awt.event.KeyEvent evt) {
        // Handle special keys if needed
    }

    @Override
    public int getPreferredWidth(Graphics g, Font defaultFont) {
        return CompletionUtilities.getPreferredWidth(text, null, g, defaultFont);
    }

    @Override
    public void render(Graphics g, Font defaultFont, Color defaultColor,
                      Color backgroundColor, int width, int height, boolean selected) {
        CompletionUtilities.renderHtml(null, text, null, g, defaultFont,
            defaultColor, width, height, selected);
    }

    @Override
    public CompletionTask createDocumentationTask() {
        return null;  // No documentation
    }

    @Override
    public CompletionTask createToolTipTask() {
        return null;  // No tooltip
    }

    @Override
    public boolean instantSubstitution(JTextComponent component) {
        return false;
    }

    @Override
    public int getSortPriority() {
        return 0;
    }

    @Override
    public CharSequence getSortText() {
        return text;
    }

    @Override
    public CharSequence getInsertPrefix() {
        return text;
    }
}
```

Now users get code completion when typing!

## 34.4 Error Hints and Quick Fixes

Add error detection:

```java
package com.example.todolang.hints;

import org.netbeans.spi.editor.hints.ErrorDescription;
import org.netbeans.spi.editor.hints.ErrorDescriptionFactory;
import org.netbeans.spi.editor.hints.HintsController;
import org.netbeans.spi.editor.hints.Severity;

import javax.swing.text.Document;
import java.util.ArrayList;
import java.util.List;

@MimeRegistration(mimeType = "text/x-todo", service = HintsProvider.class)
public class TodoHintsProvider implements HintsProvider {

    @Override
    public void computeHints(HintsManager manager, Document doc) {
        try {
            String text = doc.getText(0, doc.getLength());
            String[] lines = text.split("\n");

            List<ErrorDescription> errors = new ArrayList<>();
            int offset = 0;

            for (int i = 0; i < lines.length; i++) {
                String line = lines[i].trim();

                // Check for TASK without description
                if (line.startsWith("TASK") && !line.contains("\"")) {
                    ErrorDescription error = ErrorDescriptionFactory.createErrorDescription(
                        Severity.ERROR,
                        "TASK must have a description in quotes",
                        doc,
                        doc.createPosition(offset),
                        doc.createPosition(offset + line.length())
                    );
                    errors.add(error);
                }

                // Check for invalid priority
                if (line.contains("PRIORITY")) {
                    if (!line.matches(".*PRIORITY\\s+(high|medium|low).*")) {
                        ErrorDescription error = ErrorDescriptionFactory.createErrorDescription(
                            Severity.WARNING,
                            "Priority must be: high, medium, or low",
                            doc,
                            doc.createPosition(offset),
                            doc.createPosition(offset + line.length())
                        );
                        errors.add(error);
                    }
                }

                // Check for invalid date format
                if (line.contains("DUE")) {
                    if (!line.matches(".*DUE\\s+\\d{4}-\\d{2}-\\d{2}.*")) {
                        ErrorDescription error = ErrorDescriptionFactory.createErrorDescription(
                            Severity.WARNING,
                            "Date must be in format: YYYY-MM-DD",
                            doc,
                            doc.createPosition(offset),
                            doc.createPosition(offset + line.length())
                        );
                        errors.add(error);
                    }
                }

                offset += line.length() + 1;  // +1 for newline
            }

            HintsController.setErrors(doc, "todo-hints", errors);

        } catch (Exception e) {
            // Handle error
        }
    }
}
```

Now the editor shows errors with squiggly underlines!

## 34.5 Code Templates

Add code templates (snippets):

Register in `layer.xml`:

```xml
<folder name="Editors">
    <folder name="text">
        <folder name="x-todo">
            <folder name="CodeTemplates">
                <file name="task.xml" url="templates/task.xml"/>
                <file name="done.xml" url="templates/done.xml"/>
            </folder>
        </folder>
    </folder>
</folder>
```

Template definition (`task.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE template PUBLIC "-//NetBeans//DTD Editor Code Template settings 1.0//EN"
    "http://www.netbeans.org/dtds/EditorCodeTemplates-1_0.dtd">

<template abbreviation="task" xml:space="preserve">
    <![CDATA[TASK "${description}" PRIORITY ${priority} DUE ${date}]]>
    <description>Create a new task</description>
</template>
```

Now users type `task` and press Tab to expand the template!

## 34.6 Editor Actions

Add custom editor actions:

```java
package com.example.todolang.actions;

import org.netbeans.editor.BaseAction;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.awt.ActionReferences;
import org.openide.awt.ActionRegistration;

import javax.swing.text.BadLocationException;
import javax.swing.text.Document;
import javax.swing.text.JTextComponent;
import java.awt.event.ActionEvent;

@ActionID(
    category = "Edit",
    id = "com.example.todolang.actions.ToggleDoneAction"
)
@ActionRegistration(
    displayName = "#CTL_ToggleDoneAction"
)
@ActionReferences({
    @ActionReference(
        path = "Editors/text/x-todo/Actions",
        position = 100
    ),
    @ActionReference(
        path = "Shortcuts",
        name = "D-T"  // Ctrl+T
    )
})
@Messages("CTL_ToggleDoneAction=Toggle Done")
public class ToggleDoneAction extends BaseAction {

    @Override
    public void actionPerformed(ActionEvent evt, JTextComponent target) {
        if (target != null) {
            Document doc = target.getDocument();
            int caretPos = target.getCaretPosition();

            try {
                // Find current line
                int lineStart = javax.swing.text.Utilities.getRowStart(target, caretPos);
                int lineEnd = javax.swing.text.Utilities.getRowEnd(target, caretPos);

                String line = doc.getText(lineStart, lineEnd - lineStart);

                // Toggle TASK <-> DONE
                String newLine;
                if (line.trim().startsWith("TASK")) {
                    newLine = line.replace("TASK", "DONE");
                } else if (line.trim().startsWith("DONE")) {
                    newLine = line.replace("DONE", "TASK");
                } else {
                    return;  // Not a task line
                }

                // Replace line
                doc.remove(lineStart, lineEnd - lineStart);
                doc.insertString(lineStart, newLine, null);

            } catch (BadLocationException e) {
                // Handle error
            }
        }
    }
}
```

Now Ctrl+T toggles a task between TASK and DONE!

## 34.7 Code Folding

Add code folding for sections:

```java
package com.example.todolang.folding;

import org.netbeans.api.editor.fold.Fold;
import org.netbeans.spi.editor.fold.FoldHierarchyTransaction;
import org.netbeans.spi.editor.fold.FoldManager;
import org.netbeans.spi.editor.fold.FoldOperation;

import javax.swing.event.DocumentEvent;
import javax.swing.text.Document;
import java.util.ArrayList;
import java.util.List;

@MimeRegistration(mimeType = "text/x-todo", service = FoldManagerFactory.class)
public class TodoFoldManager implements FoldManager {

    private FoldOperation operation;

    @Override
    public void init(FoldOperation operation) {
        this.operation = operation;
    }

    @Override
    public void initFolds(FoldHierarchyTransaction transaction) {
        Document doc = operation.getHierarchy().getComponent().getDocument();

        try {
            String text = doc.getText(0, doc.getLength());
            String[] lines = text.split("\n");

            List<Fold> folds = new ArrayList<>();
            int offset = 0;
            int sectionStart = -1;

            for (int i = 0; i < lines.length; i++) {
                String line = lines[i].trim();

                // Start of a section (e.g., "# High Priority")
                if (line.startsWith("#") && sectionStart == -1) {
                    sectionStart = offset;
                }

                // Next section or end of file
                if ((line.startsWith("#") || i == lines.length - 1) && sectionStart != -1 && sectionStart != offset) {
                    int end = (i == lines.length - 1) ? offset + line.length() : offset;

                    if (end - sectionStart > 0) {
                        operation.addToHierarchy(
                            FoldType.CODE_BLOCK,
                            "...",
                            false,  // Not collapsed by default
                            sectionStart,
                            end,
                            0, 0,
                            null,
                            transaction
                        );
                    }

                    sectionStart = offset;
                }

                offset += lines[i].length() + 1;
            }

        } catch (Exception e) {
            // Handle error
        }
    }

    @Override
    public void insertUpdate(DocumentEvent evt, FoldHierarchyTransaction transaction) {
        // Re-fold on text changes
        removeFromHierarchy(null, transaction);
        initFolds(transaction);
    }

    @Override
    public void removeUpdate(DocumentEvent evt, FoldHierarchyTransaction transaction) {
        // Re-fold on text changes
        removeFromHierarchy(null, transaction);
        initFolds(transaction);
    }

    @Override
    public void changedUpdate(DocumentEvent evt, FoldHierarchyTransaction transaction) {
        // Not needed for plain text
    }

    @Override
    public void removeEmptyNotify(Fold emptyFold) {
        // Handle empty folds
    }

    @Override
    public void removeDamagedNotify(Fold damagedFold) {
        // Handle damaged folds
    }

    @Override
    public void expandNotify(Fold expandedFold) {
        // Handle fold expansion
    }

    @Override
    public void release() {
        // Cleanup
    }
}
```

Now users can collapse/expand sections!

## Common Pitfalls

### 1. Blocking the EDT in Lexer

```java
// BAD: Expensive operation in lexer
public Token nextToken() {
    String data = fetchFromDatabase();  // NEVER!
    // ...
}

// GOOD: Keep lexer fast
public Token nextToken() {
    // Just tokenize, no I/O, no expensive ops
}
```

### 2. Not Handling Document Changes

```java
// BAD: Caching document offset without listening for changes
int offset = 100;
// Document changes, offset is now invalid!

// GOOD: Use Position objects
Position pos = doc.createPosition(100);
// Position updates automatically when document changes
```

### 3. Memory Leaks with Listeners

```java
// BAD: Adding listener without removing
doc.addDocumentListener(listener);

// GOOD: Remove when done
doc.removeDocumentListener(listener);

// BETTER: Use WeakListeners
doc.addDocumentListener(WeakListeners.document(listener, doc));
```

## Pro Tips

### 1. Reuse Existing Language APIs

For well-known languages, use existing infrastructure:

```java
// Don't re-implement Java lexer!
// Use: org.netbeans.modules.java.lexer
```

### 2. Test with Large Files

Test your lexer/parser with large files (10,000+ lines) to ensure performance.

### 3. Use Incremental Parsing

Don't re-parse entire document on every keystroke:

```java
// Parse only changed region
int changeStart = event.getOffset();
int changeLength = event.getLength();
reparseRegion(changeStart, changeStart + changeLength);
```

### 4. Provide Good Error Messages

```java
// BAD: "Syntax error"
// GOOD: "Expected semicolon after statement"
// BETTER: "Expected semicolon after statement (did you forget it?)"
```

## Further Reading

- **Editor API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-editor/
  Complete editor API documentation

- **Lexer Tutorial**: https://netbeans.apache.org/tutorials/nbm-javacc-lexer.html
  Creating lexers with JavaCC

- **Language Support Tutorial**: https://netbeans.apache.org/tutorials/nbm-filetype.html
  Complete language support example

## Summary

In this chapter, you learned:

- **Editor architecture**: Lexer, parser, syntax highlighting, completion
- **Lexer creation**: Tokenizing source code
- **Syntax highlighting**: Coloring tokens
- **Code completion**: Auto-complete and templates
- **Error hints**: Detection and quick fixes
- **Editor actions**: Custom commands and shortcuts
- **Code folding**: Collapsible regions

The Editor API is powerful and complex. Start simple (syntax highlighting) and gradually add features (completion, hints, navigation). Study existing language plugins for examples.

## Up Next

In **Chapter 35: Project System Integration**, we'll learn how to integrate with NetBeans project types, add custom project templates, and work with the build system!

---

**Navigation:**
- [Previous: Chapter 33 - Introduction to Plugin Development](chapter-33-introduction-plugin-development.md)
- [Next: Chapter 35 - Project System Integration](chapter-35-project-system-integration.md)
- [Back to README](../../README.md)
