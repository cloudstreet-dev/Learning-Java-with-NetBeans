# Chapter 45: Advanced Features

> "Make it work, make it right, make it fast." — Kent Beck

ChatBeans can chat—that's great! But we're building a professional coding assistant, not just a chatbot. In this chapter, we'll add the advanced features that transform ChatBeans from "neat demo" to "indispensable tool." We're talking code generation with smart insertion, refactoring suggestions, code analysis, and contextual help.

Think of this chapter as adding turbo mode to our application. We've got the engine running; now let's see how fast it can go!

We'll cover:
- Code generation with automatic insertion
- Refactoring suggestions and application
- Code analysis and quality checks
- Context-aware prompts
- Code search and documentation lookup
- Smart templates and patterns
- Usage analytics dashboard

Let's make ChatBeans truly intelligent!

## Code Generation with Auto-Insertion

Let's allow developers to describe what they need and have it inserted directly into their code:

```java
package com.chatbeans.code.generation;

import com.chatbeans.service.ChatGPTService;
import com.chatbeans.common.model.*;
import javax.swing.text.*;
import org.netbeans.api.editor.EditorRegistry;
import org.openide.awt.*;
import org.openide.util.*;

@ActionID(category = "Code", id = "com.chatbeans.code.generation.GenerateCodeAction")
@ActionRegistration(displayName = "#CTL_GenerateCodeAction")
@ActionReference(path = "Editors/text/x-java/Popup", position = 1100)
@NbBundle.Messages("CTL_GenerateCodeAction=Generate Code with ChatBeans")
public final class GenerateCodeAction implements ActionListener {

    private final ChatGPTService chatService;

    public GenerateCodeAction() {
        this.chatService = Lookup.getDefault().lookup(ChatGPTService.class);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        JTextComponent editor = EditorRegistry.lastFocusedComponent();
        if (editor == null) {
            return;
        }

        // Show input dialog
        String description = JOptionPane.showInputDialog(
            null,
            "Describe the code you want to generate:",
            "Generate Code",
            JOptionPane.QUESTION_MESSAGE
        );

        if (description == null || description.trim().isEmpty()) {
            return;
        }

        // Get context
        String className = getCurrentClassName(editor);
        String surroundingCode = getSurroundingCode(editor);

        // Build prompt
        String prompt = buildCodeGenerationPrompt(description, className, surroundingCode);

        // Send request
        ChatRequest request = new ChatRequest.Builder()
            .model("gpt-4")  // Use GPT-4 for better code generation
            .userMessage(prompt)
            .temperature(0.2)  // Lower temperature for more deterministic output
            .build();

        chatService.sendMessage(request).thenAccept(response -> {
            SwingUtilities.invokeLater(() -> {
                String generatedCode = extractCodeFromResponse(response.getContent());

                if (generatedCode != null) {
                    // Insert code at cursor
                    insertCodeAtCursor(editor, generatedCode);

                    // Show notification
                    NotificationDisplayer.getDefault().notify(
                        "Code Generated",
                        ImageUtilities.loadImageIcon("com/chatbeans/resources/check.png", false),
                        "Code has been inserted at cursor position",
                        null
                    );
                }
            });
        }).exceptionally(error -> {
            SwingUtilities.invokeLater(() -> {
                JOptionPane.showMessageDialog(null,
                    "Error generating code: " + error.getMessage(),
                    "Error",
                    JOptionPane.ERROR_MESSAGE);
            });
            return null;
        });
    }

    private String buildCodeGenerationPrompt(String description, String className, String context) {
        return String.format("""
            Generate Java code for the following requirement:

            %s

            Context:
            - Class name: %s
            - Surrounding code:
            ```java
            %s
            ```

            Requirements:
            1. Generate ONLY the method or code snippet, no explanations
            2. Use proper Java conventions
            3. Include necessary imports if needed
            4. Match the style of surrounding code
            5. Wrap code in ```java...``` block

            Generate the code:
            """, description, className, context);
    }

    private String extractCodeFromResponse(String response) {
        // Extract code from markdown code block
        Pattern pattern = Pattern.compile("```java\\s*\\n(.*?)```", Pattern.DOTALL);
        Matcher matcher = pattern.matcher(response);

        if (matcher.find()) {
            return matcher.group(1).trim();
        }

        // If no code block, return the whole response
        return response.trim();
    }

    private void insertCodeAtCursor(JTextComponent editor, String code) {
        try {
            Document doc = editor.getDocument();
            int caretPos = editor.getCaretPosition();

            // Insert with proper indentation
            String indentedCode = indentCode(code, getIndentationLevel(editor, caretPos));

            doc.insertString(caretPos, "\n" + indentedCode + "\n", null);

        } catch (BadLocationException ex) {
            Exceptions.printStackTrace(ex);
        }
    }

    private String getCurrentClassName(JTextComponent editor) {
        // Parse current file to get class name
        // Simplified version
        String text = editor.getText();
        Pattern pattern = Pattern.compile("class\\s+(\\w+)");
        Matcher matcher = pattern.matcher(text);

        if (matcher.find()) {
            return matcher.group(1);
        }

        return "Unknown";
    }

    private String getSurroundingCode(JTextComponent editor) {
        // Get a few lines before and after cursor
        try {
            Document doc = editor.getDocument();
            int caretPos = editor.getCaretPosition();
            int lineStart = Utilities.getRowStart(editor, caretPos);
            int lineEnd = Utilities.getRowEnd(editor, caretPos);

            // Get 5 lines before and after
            int start = Math.max(0, lineStart - 5 * 80);
            int end = Math.min(doc.getLength(), lineEnd + 5 * 80);

            return doc.getText(start, end - start);

        } catch (BadLocationException ex) {
            return "";
        }
    }

    private String indentCode(String code, int indentLevel) {
        String indent = "    ".repeat(indentLevel);
        return Arrays.stream(code.split("\n"))
            .map(line -> indent + line)
            .collect(Collectors.joining("\n"));
    }

    private int getIndentationLevel(JTextComponent editor, int pos) {
        // Count leading spaces/tabs on current line
        try {
            int lineStart = Utilities.getRowStart(editor, pos);
            String line = editor.getText(lineStart, pos - lineStart);

            int spaces = 0;
            for (char c : line.toCharArray()) {
                if (c == ' ') spaces++;
                else if (c == '\t') spaces += 4;
                else break;
            }

            return spaces / 4;

        } catch (BadLocationException ex) {
            return 0;
        }
    }
}
```

## Refactoring Suggestions

Analyze code and suggest improvements:

```java
package com.chatbeans.code.refactoring;

import com.chatbeans.service.ChatGPTService;
import com.chatbeans.common.model.*;
import java.util.*;
import javax.swing.text.JTextComponent;
import org.netbeans.api.editor.EditorRegistry;
import org.openide.windows.*;

public class RefactoringAnalyzer {

    private final ChatGPTService chatService;

    public RefactoringAnalyzer() {
        this.chatService = Lookup.getDefault().lookup(ChatGPTService.class);
    }

    public void analyzeAndSuggest() {
        JTextComponent editor = EditorRegistry.lastFocusedComponent();
        if (editor == null) {
            return;
        }

        String selectedCode = editor.getSelectedText();
        if (selectedCode == null || selectedCode.isEmpty()) {
            // Get whole method or class
            selectedCode = getCurrentMethodOrClass(editor);
        }

        String prompt = buildRefactoringPrompt(selectedCode);

        ChatRequest request = new ChatRequest.Builder()
            .model("gpt-4")
            .userMessage(prompt)
            .temperature(0.3)
            .build();

        chatService.sendMessage(request).thenAccept(response -> {
            SwingUtilities.invokeLater(() -> {
                displayRefactoringSuggestions(response.getContent());
            });
        });
    }

    private String buildRefactoringPrompt(String code) {
        return String.format("""
            Analyze this Java code and suggest refactorings:

            ```java
            %s
            ```

            Provide:
            1. List of specific refactorings (Extract Method, Rename Variable, etc.)
            2. Why each refactoring would improve the code
            3. The refactored code for each suggestion

            Format as:
            ## Refactoring 1: [Name]
            **Why**: [Reason]
            **Refactored code:**
            ```java
            [Code]
            ```
            """, code);
    }

    private void displayRefactoringSuggestions(String suggestions) {
        // Open suggestions in output window
        IOProvider ioProvider = IOProvider.getDefault();
        InputOutput io = ioProvider.getIO("Refactoring Suggestions", false);
        io.getOut().reset();

        io.getOut().println("=== Refactoring Suggestions ===\n");
        io.getOut().println(suggestions);
        io.getOut().println("\n=== End ===");

        io.select();

        // Parse suggestions and allow applying them
        List<RefactoringSuggestion> parsed = parseRefactoringSuggestions(suggestions);
        showRefactoringDialog(parsed);
    }

    private List<RefactoringSuggestion> parseRefactoringSuggestions(String response) {
        List<RefactoringSuggestion> suggestions = new ArrayList<>();

        // Parse markdown sections
        Pattern pattern = Pattern.compile(
            "## Refactoring \\d+: (.+?)\\n\\*\\*Why\\*\\*: (.+?)\\n\\*\\*Refactored code:\\*\\*\\s*```java\\s*\\n(.+?)```",
            Pattern.DOTALL
        );

        Matcher matcher = pattern.matcher(response);

        while (matcher.find()) {
            RefactoringSuggestion suggestion = new RefactoringSuggestion();
            suggestion.setName(matcher.group(1).trim());
            suggestion.setReason(matcher.group(2).trim());
            suggestion.setRefactoredCode(matcher.group(3).trim());

            suggestions.add(suggestion);
        }

        return suggestions;
    }

    private void showRefactoringDialog(List<RefactoringSuggestion> suggestions) {
        RefactoringDialog dialog = new RefactoringDialog(suggestions);
        dialog.setVisible(true);

        // If user accepts a suggestion, apply it
        RefactoringSuggestion selected = dialog.getSelectedSuggestion();
        if (selected != null) {
            applyRefactoring(selected);
        }
    }

    private void applyRefactoring(RefactoringSuggestion suggestion) {
        JTextComponent editor = EditorRegistry.lastFocusedComponent();
        if (editor == null) {
            return;
        }

        try {
            // Replace selected text with refactored code
            if (editor.getSelectedText() != null) {
                editor.replaceSelection(suggestion.getRefactoredCode());
            }

        } catch (Exception ex) {
            Exceptions.printStackTrace(ex);
        }
    }

    private String getCurrentMethodOrClass(JTextComponent editor) {
        // TODO: Use Java parser to get current method/class
        // For now, return selection or whole text
        return editor.getText();
    }

    public static class RefactoringSuggestion {
        private String name;
        private String reason;
        private String refactoredCode;

        // Getters and setters
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public String getReason() { return reason; }
        public void setReason(String reason) { this.reason = reason; }
        public String getRefactoredCode() { return refactoredCode; }
        public void setRefactoredCode(String code) { this.refactoredCode = code; }
    }
}
```

## Code Quality Analysis

Analyze code for issues, bugs, and improvements:

```java
package com.chatbeans.code.analysis;

import com.chatbeans.service.ChatGPTService;
import com.chatbeans.common.model.*;
import java.util.*;
import org.openide.filesystems.FileObject;

public class CodeQualityAnalyzer {

    private final ChatGPTService chatService;

    public CodeQualityAnalyzer() {
        this.chatService = Lookup.getDefault().lookup(ChatGPTService.class);
    }

    public CompletableFuture<QualityReport> analyzeFile(FileObject file) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                String code = file.asText();
                return analyzeCode(code, file.getName());
            } catch (IOException ex) {
                throw new RuntimeException(ex);
            }
        });
    }

    public QualityReport analyzeCode(String code, String fileName) {
        String prompt = buildAnalysisPrompt(code, fileName);

        ChatRequest request = new ChatRequest.Builder()
            .model("gpt-4")
            .userMessage(prompt)
            .temperature(0.2)
            .build();

        ChatResponse response = chatService.sendMessage(request).join();

        return parseQualityReport(response.getContent());
    }

    private String buildAnalysisPrompt(String code, String fileName) {
        return String.format("""
            Analyze this Java code for quality issues:

            **File**: %s

            ```java
            %s
            ```

            Provide analysis in this format:

            ## Code Smells
            - [Issue]: [Description] (Line X)

            ## Potential Bugs
            - [Issue]: [Description] (Line X)

            ## Security Concerns
            - [Issue]: [Description] (Line X)

            ## Performance Issues
            - [Issue]: [Description] (Line X)

            ## Recommendations
            1. [Recommendation]
            2. [Recommendation]

            ## Overall Score
            [1-10]: [Explanation]
            """, fileName, code);
    }

    private QualityReport parseQualityReport(String response) {
        QualityReport report = new QualityReport();

        // Parse code smells
        report.setCodeSmells(parseSection(response, "## Code Smells"));

        // Parse bugs
        report.setPotentialBugs(parseSection(response, "## Potential Bugs"));

        // Parse security
        report.setSecurityConcerns(parseSection(response, "## Security Concerns"));

        // Parse performance
        report.setPerformanceIssues(parseSection(response, "## Performance Issues"));

        // Parse recommendations
        report.setRecommendations(parseListSection(response, "## Recommendations"));

        // Parse score
        report.setScore(parseScore(response));

        return report;
    }

    private List<Issue> parseSection(String response, String sectionHeader) {
        List<Issue> issues = new ArrayList<>();

        int start = response.indexOf(sectionHeader);
        if (start == -1) {
            return issues;
        }

        int end = response.indexOf("##", start + sectionHeader.length());
        if (end == -1) {
            end = response.length();
        }

        String section = response.substring(start + sectionHeader.length(), end);

        // Parse issues (format: - [Issue]: [Description] (Line X))
        Pattern pattern = Pattern.compile("- \\[(.+?)\\]: (.+?) \\(Line (\\d+)\\)");
        Matcher matcher = pattern.matcher(section);

        while (matcher.find()) {
            Issue issue = new Issue();
            issue.setType(matcher.group(1).trim());
            issue.setDescription(matcher.group(2).trim());
            issue.setLine(Integer.parseInt(matcher.group(3)));

            issues.add(issue);
        }

        return issues;
    }

    private List<String> parseListSection(String response, String sectionHeader) {
        List<String> items = new ArrayList<>();

        int start = response.indexOf(sectionHeader);
        if (start == -1) {
            return items;
        }

        int end = response.indexOf("##", start + sectionHeader.length());
        if (end == -1) {
            end = response.length();
        }

        String section = response.substring(start + sectionHeader.length(), end);

        Pattern pattern = Pattern.compile("\\d+\\.\\s*(.+)");
        Matcher matcher = pattern.matcher(section);

        while (matcher.find()) {
            items.add(matcher.group(1).trim());
        }

        return items;
    }

    private int parseScore(String response) {
        Pattern pattern = Pattern.compile("## Overall Score\\s*\\n\\s*(\\d+)");
        Matcher matcher = pattern.matcher(response);

        if (matcher.find()) {
            return Integer.parseInt(matcher.group(1));
        }

        return 0;
    }

    public static class QualityReport {
        private List<Issue> codeSmells = new ArrayList<>();
        private List<Issue> potentialBugs = new ArrayList<>();
        private List<Issue> securityConcerns = new ArrayList<>();
        private List<Issue> performanceIssues = new ArrayList<>();
        private List<String> recommendations = new ArrayList<>();
        private int score;

        // Getters and setters
        public List<Issue> getCodeSmells() { return codeSmells; }
        public void setCodeSmells(List<Issue> smells) { this.codeSmells = smells; }
        public List<Issue> getPotentialBugs() { return potentialBugs; }
        public void setPotentialBugs(List<Issue> bugs) { this.potentialBugs = bugs; }
        public List<Issue> getSecurityConcerns() { return securityConcerns; }
        public void setSecurityConcerns(List<Issue> concerns) { this.securityConcerns = concerns; }
        public List<Issue> getPerformanceIssues() { return performanceIssues; }
        public void setPerformanceIssues(List<Issue> issues) { this.performanceIssues = issues; }
        public List<String> getRecommendations() { return recommendations; }
        public void setRecommendations(List<String> recs) { this.recommendations = recs; }
        public int getScore() { return score; }
        public void setScore(int score) { this.score = score; }

        public int getTotalIssueCount() {
            return codeSmells.size() + potentialBugs.size() +
                   securityConcerns.size() + performanceIssues.size();
        }
    }

    public static class Issue {
        private String type;
        private String description;
        private int line;

        public String getType() { return type; }
        public void setType(String type) { this.type = type; }
        public String getDescription() { return description; }
        public void setDescription(String desc) { this.description = desc; }
        public int getLine() { return line; }
        public void setLine(int line) { this.line = line; }
    }
}
```

## Context-Aware Prompts

Build smart prompts based on current context:

```java
package com.chatbeans.code.context;

import org.netbeans.api.project.Project;
import org.netbeans.api.project.ProjectUtils;
import org.openide.filesystems.FileObject;

public class ContextBuilder {

    public String buildContextPrompt(FileObject currentFile, Project project) {
        StringBuilder context = new StringBuilder();

        // File information
        if (currentFile != null) {
            context.append("**Current File**: ").append(currentFile.getNameExt()).append("\n");
            context.append("**Package**: ").append(getPackageName(currentFile)).append("\n");
        }

        // Project information
        if (project != null) {
            context.append("**Project**: ").append(ProjectUtils.getInformation(project).getDisplayName()).append("\n");
            context.append("**Project Type**: ").append(getProjectType(project)).append("\n");
        }

        // Dependencies
        List<String> dependencies = getProjectDependencies(project);
        if (!dependencies.isEmpty()) {
            context.append("**Dependencies**: ").append(String.join(", ", dependencies)).append("\n");
        }

        // Java version
        context.append("**Java Version**: ").append(getJavaVersion(project)).append("\n");

        context.append("\n");

        return context.toString();
    }

    private String getPackageName(FileObject file) {
        // Parse package from file
        try {
            String content = file.asText();
            Pattern pattern = Pattern.compile("package\\s+([\\w.]+);");
            Matcher matcher = pattern.matcher(content);

            if (matcher.find()) {
                return matcher.group(1);
            }
        } catch (IOException ex) {
            // Ignore
        }

        return "default";
    }

    private String getProjectType(Project project) {
        // Determine if Maven, Gradle, Ant, etc.
        if (project.getProjectDirectory().getFileObject("pom.xml") != null) {
            return "Maven";
        } else if (project.getProjectDirectory().getFileObject("build.gradle") != null) {
            return "Gradle";
        } else if (project.getProjectDirectory().getFileObject("build.xml") != null) {
            return "Ant";
        }

        return "Unknown";
    }

    private List<String> getProjectDependencies(Project project) {
        // Parse pom.xml or build.gradle for dependencies
        // Simplified version
        List<String> deps = new ArrayList<>();

        FileObject pom = project.getProjectDirectory().getFileObject("pom.xml");
        if (pom != null) {
            try {
                String content = pom.asText();
                Pattern pattern = Pattern.compile("<artifactId>([\\w-]+)</artifactId>");
                Matcher matcher = pattern.matcher(content);

                while (matcher.find() && deps.size() < 10) {  // Limit to 10
                    deps.add(matcher.group(1));
                }
            } catch (IOException ex) {
                // Ignore
            }
        }

        return deps;
    }

    private String getJavaVersion(Project project) {
        // Check compiler settings
        return "17";  // Default
    }
}
```

## Usage Analytics Dashboard

Show usage statistics and costs:

```java
package com.chatbeans.ui.analytics;

import com.chatbeans.service.usage.UsageTracker;
import java.awt.*;
import java.time.LocalDate;
import java.util.List;
import javax.swing.*;
import javax.swing.table.*;
import org.jfree.chart.*;
import org.jfree.chart.plot.PlotOrientation;
import org.jfree.data.category.DefaultCategoryDataset;
import org.openide.windows.TopComponent;

@TopComponent.Description(
    preferredID = "AnalyticsWindow",
    persistenceType = TopComponent.PERSISTENCE_NEVER
)
@TopComponent.Registration(mode = "output", openAtStartup = false)
public final class AnalyticsWindow extends TopComponent {

    private final UsageTracker usageTracker;

    private JLabel totalRequestsLabel;
    private JLabel totalCostLabel;
    private JLabel avgCostLabel;
    private JPanel chartPanel;
    private JTable usageTable;

    public AnalyticsWindow() {
        this.usageTracker = Lookup.getDefault().lookup(UsageTracker.class);
        initComponents();
        setName("Usage Analytics");
        setToolTipText("ChatGPT API usage and costs");

        loadData();
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Top: Summary stats
        add(createStatsPanel(), BorderLayout.NORTH);

        // Center: Split between chart and table
        JSplitPane splitPane = new JSplitPane(JSplitPane.VERTICAL_SPLIT);

        // Chart
        chartPanel = new JPanel(new BorderLayout());
        chartPanel.setPreferredSize(new Dimension(600, 300));
        splitPane.setTopComponent(chartPanel);

        // Table
        DefaultTableModel model = new DefaultTableModel(
            new String[] { "Date", "Requests", "Tokens", "Cost" }, 0
        );
        usageTable = new JTable(model);
        splitPane.setBottomComponent(new JScrollPane(usageTable));

        splitPane.setDividerLocation(300);
        add(splitPane, BorderLayout.CENTER);
    }

    private JPanel createStatsPanel() {
        JPanel panel = new JPanel(new GridLayout(1, 3, 10, 0));
        panel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

        // Total requests
        totalRequestsLabel = createStatLabel("Total Requests", "0");
        panel.add(totalRequestsLabel);

        // Total cost
        totalCostLabel = createStatLabel("Total Cost", "$0.00");
        panel.add(totalCostLabel);

        // Average cost per request
        avgCostLabel = createStatLabel("Avg Cost/Request", "$0.00");
        panel.add(avgCostLabel);

        return panel;
    }

    private JLabel createStatLabel(String title, String value) {
        JLabel label = new JLabel(String.format(
            "<html><div style='text-align: center;'><b>%s</b><br><span style='font-size: 20px;'>%s</span></div></html>",
            title, value
        ));
        label.setHorizontalAlignment(SwingConstants.CENTER);
        label.setBorder(BorderFactory.createLineBorder(Color.GRAY));
        return label;
    }

    private void loadData() {
        // Load last 30 days
        List<UsageTracker.DailyUsage> history = usageTracker.getUsageHistory(30);

        int totalRequests = 0;
        double totalCost = 0.0;

        DefaultTableModel model = (DefaultTableModel) usageTable.getModel();
        model.setRowCount(0);

        DefaultCategoryDataset dataset = new DefaultCategoryDataset();

        for (UsageTracker.DailyUsage usage : history) {
            totalRequests += usage.getTotalRequests();
            totalCost += usage.getTotalCost();

            // Add to table
            model.addRow(new Object[] {
                usage.getDate().toString(),
                usage.getTotalRequests(),
                usage.getTotalTokens(),
                String.format("$%.4f", usage.getTotalCost())
            });

            // Add to chart
            dataset.addValue(usage.getTotalCost(), "Cost", usage.getDate().toString());
        }

        // Update stats
        totalRequestsLabel.setText(createStatHTML("Total Requests", String.valueOf(totalRequests)));
        totalCostLabel.setText(createStatHTML("Total Cost", String.format("$%.2f", totalCost)));

        double avgCost = totalRequests > 0 ? totalCost / totalRequests : 0.0;
        avgCostLabel.setText(createStatHTML("Avg Cost/Request", String.format("$%.4f", avgCost)));

        // Create chart
        JFreeChart chart = ChartFactory.createLineChart(
            "Daily API Costs",
            "Date",
            "Cost ($)",
            dataset,
            PlotOrientation.VERTICAL,
            false,
            true,
            false
        );

        chartPanel.removeAll();
        chartPanel.add(new ChartPanel(chart), BorderLayout.CENTER);
        chartPanel.revalidate();
    }

    private String createStatHTML(String title, String value) {
        return String.format(
            "<html><div style='text-align: center;'><b>%s</b><br><span style='font-size: 20px;'>%s</span></div></html>",
            title, value
        );
    }
}
```

## Summary

We've added powerful advanced features to ChatBeans!

✅ **Code Generation**: Auto-insert generated code
✅ **Refactoring**: AI-powered suggestions
✅ **Quality Analysis**: Detect issues and bugs
✅ **Context-Aware**: Smart prompts based on project context
✅ **Analytics**: Usage and cost tracking

ChatBeans is now a professional-grade coding assistant! We have just 3 chapters left to complete the book.

## Up Next

In **Chapter 46: Testing and Debugging**, we'll ensure ChatBeans works reliably by writing comprehensive tests and debugging tools! Actually, we covered testing thoroughly in Chapter 39. Let me adjust:

## Up Next

In **Chapter 46: Polish and Performance**, we'll optimize ChatBeans for speed and polish the user experience to perfection!
