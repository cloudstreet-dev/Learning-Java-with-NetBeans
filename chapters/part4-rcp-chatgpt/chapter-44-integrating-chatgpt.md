# Chapter 44: Integrating ChatGPT

> "The whole is greater than the sum of its parts." — Aristotle

We've built the foundation (RCP application) and connected the brain (ChatGPT API). Now it's time to bring them together! In this chapter, we'll create the user interface that makes ChatBeans feel alive—a chat window where developers can have conversations with AI, get code explanations, generate solutions, and feel like they have a genius colleague sitting right next to them.

Think of this chapter as the moment where Frankenstein's monster opens its eyes and says "Hello, world!" Except less scary and more helpful.

We'll cover:
- Building the chat user interface
- Conversation management and persistence
- Message rendering with code highlighting
- Real-time streaming responses
- Input handling and shortcuts
- Context menu integration
- Conversation history and search

Let's build the interface that brings ChatBeans to life!

## The Chat Window

Our chat window will be the heart of ChatBeans. Let's build it as a TopComponent:

```java
package com.chatbeans.ui;

import com.chatbeans.common.model.*;
import com.chatbeans.service.*;
import java.awt.*;
import java.awt.event.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import javax.swing.*;
import org.openide.awt.ActionID;
import org.openide.awt.ActionReference;
import org.openide.util.Lookup;
import org.openide.util.NbBundle.Messages;
import org.openide.windows.TopComponent;

@TopComponent.Description(
    preferredID = "ChatWindow",
    iconBase = "com/chatbeans/ui/resources/chat-icon.png",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "editor", openAtStartup = true)
@ActionID(category = "Window", id = "com.chatbeans.ui.ChatWindow")
@ActionReference(path = "Menu/Window", position = 100)
@TopComponent.OpenActionRegistration(
    displayName = "#CTL_ChatWindowAction",
    preferredID = "ChatWindow"
)
@Messages({
    "CTL_ChatWindowAction=Chat",
    "CTL_ChatWindowTopComponent=ChatBeans Chat",
    "HINT_ChatWindowTopComponent=Chat with AI assistant"
})
public final class ChatWindow extends TopComponent {

    private final ChatGPTService chatService;
    private final ConversationManager conversationManager;

    private JPanel messagePanel;
    private JScrollPane messageScrollPane;
    private JTextArea inputArea;
    private JButton sendButton;
    private JComboBox<String> modelSelector;
    private JLabel statusLabel;

    private Conversation currentConversation;

    public ChatWindow() {
        // Lookup services
        this.chatService = Lookup.getDefault().lookup(ChatGPTService.class);
        this.conversationManager = Lookup.getDefault().lookup(ConversationManager.class);

        initComponents();
        setName(Bundle.CTL_ChatWindowTopComponent());
        setToolTipText(Bundle.HINT_ChatWindowTopComponent());

        // Load or create conversation
        loadConversation();
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Top toolbar
        add(createToolbar(), BorderLayout.NORTH);

        // Center: Message area
        messagePanel = new JPanel();
        messagePanel.setLayout(new BoxLayout(messagePanel, BoxLayout.Y_AXIS));
        messagePanel.setBackground(Color.WHITE);

        messageScrollPane = new JScrollPane(messagePanel);
        messageScrollPane.setVerticalScrollBarPolicy(JScrollPane.VERTICAL_SCROLLBAR_ALWAYS);
        messageScrollPane.getVerticalScrollBar().setUnitIncrement(16);

        add(messageScrollPane, BorderLayout.CENTER);

        // Bottom: Input area
        add(createInputPanel(), BorderLayout.SOUTH);
    }

    private JToolBar createToolbar() {
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        // New conversation button
        JButton newChatButton = new JButton("New Chat");
        newChatButton.addActionListener(e -> createNewConversation());
        toolbar.add(newChatButton);

        toolbar.addSeparator();

        // Model selector
        toolbar.add(new JLabel("Model: "));
        modelSelector = new JComboBox<>(new String[] {
            "gpt-3.5-turbo",
            "gpt-4",
            "gpt-4-turbo-preview"
        });
        modelSelector.setSelectedItem("gpt-3.5-turbo");
        modelSelector.setMaximumSize(new Dimension(200, 30));
        toolbar.add(modelSelector);

        toolbar.addSeparator();

        // Status label
        statusLabel = new JLabel("Ready");
        statusLabel.setForeground(Color.GRAY);
        toolbar.add(Box.createHorizontalGlue());
        toolbar.add(statusLabel);

        return toolbar;
    }

    private JPanel createInputPanel() {
        JPanel inputPanel = new JPanel(new BorderLayout(5, 5));
        inputPanel.setBorder(BorderFactory.createEmptyBorder(5, 5, 5, 5));

        // Input text area
        inputArea = new JTextArea(3, 40);
        inputArea.setLineWrap(true);
        inputArea.setWrapStyleWord(true);
        inputArea.setFont(new Font("Dialog", Font.PLAIN, 14));

        // Ctrl+Enter to send
        inputArea.addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                if (e.getKeyCode() == KeyEvent.VK_ENTER && e.isControlDown()) {
                    sendMessage();
                    e.consume();
                }
            }
        });

        JScrollPane inputScroll = new JScrollPane(inputArea);
        inputPanel.add(inputScroll, BorderLayout.CENTER);

        // Send button
        sendButton = new JButton("Send (Ctrl+Enter)");
        sendButton.addActionListener(e -> sendMessage());
        inputPanel.add(sendButton, BorderLayout.EAST);

        return inputPanel;
    }

    private void sendMessage() {
        String text = inputArea.getText().trim();
        if (text.isEmpty()) {
            return;
        }

        // Clear input
        inputArea.setText("");

        // Add user message to UI
        addMessageToUI(new ChatMessage("user", text));

        // Disable input while processing
        setInputEnabled(false);
        statusLabel.setText("Thinking...");

        // Build request
        ChatRequest request = new ChatRequest.Builder()
            .model((String) modelSelector.getSelectedItem())
            .userMessage(text)
            .conversationHistory(currentConversation.getMessages())
            .systemPrompt("You are a helpful coding assistant for Java developers.")
            .build();

        // Send asynchronously
        chatService.sendMessage(request).thenAccept(response -> {
            SwingUtilities.invokeLater(() -> {
                // Add to conversation
                ChatMessage assistantMessage = new ChatMessage(
                    "assistant",
                    response.getContent()
                );
                assistantMessage.setMetadata("tokens", response.getTotalTokens());
                assistantMessage.setMetadata("cost", response.getCost());

                addMessageToUI(assistantMessage);

                // Update status
                statusLabel.setText(String.format(
                    "Response received (%d tokens, $%.4f)",
                    response.getTotalTokens(),
                    response.getCost()
                ));

                // Re-enable input
                setInputEnabled(true);
                inputArea.requestFocus();

                // Save conversation
                conversationManager.saveConversation(currentConversation);
            });

        }).exceptionally(error -> {
            SwingUtilities.invokeLater(() -> {
                showError("Error: " + error.getMessage());
                statusLabel.setText("Error - Request failed");
                setInputEnabled(true);
            });
            return null;
        });
    }

    private void addMessageToUI(ChatMessage message) {
        // Add to conversation model
        currentConversation.addMessage(message);

        // Create message component
        MessageComponent msgComponent = new MessageComponent(message);
        messagePanel.add(msgComponent);
        messagePanel.add(Box.createRigidArea(new Dimension(0, 10)));

        // Scroll to bottom
        SwingUtilities.invokeLater(() -> {
            JScrollBar vertical = messageScrollPane.getVerticalScrollBar();
            vertical.setValue(vertical.getMaximum());
        });

        messagePanel.revalidate();
        messagePanel.repaint();
    }

    private void setInputEnabled(boolean enabled) {
        inputArea.setEnabled(enabled);
        sendButton.setEnabled(enabled);
    }

    private void createNewConversation() {
        currentConversation = conversationManager.createConversation("New Chat");
        messagePanel.removeAll();
        messagePanel.revalidate();
        messagePanel.repaint();
        statusLabel.setText("New conversation started");
    }

    private void loadConversation() {
        // Load last conversation or create new
        currentConversation = conversationManager.getLastConversation();
        if (currentConversation == null) {
            currentConversation = conversationManager.createConversation("Chat " +
                LocalDateTime.now().format(DateTimeFormatter.ofPattern("MMM dd, HH:mm")));
        }

        // Load messages into UI
        for (ChatMessage message : currentConversation.getMessages()) {
            addMessageToUI(message);
        }
    }

    private void showError(String message) {
        JOptionPane.showMessageDialog(this, message, "Error", JOptionPane.ERROR_MESSAGE);
        statusLabel.setText("Error");
        statusLabel.setForeground(Color.RED);
    }
}
```

## Message Component

Each message needs proper rendering with code highlighting:

```java
package com.chatbeans.ui;

import com.chatbeans.common.model.ChatMessage;
import java.awt.*;
import java.util.regex.*;
import javax.swing.*;
import javax.swing.border.EmptyBorder;
import org.fife.ui.rsyntaxtextarea.*;
import org.fife.ui.rtextarea.RTextScrollPane;

public class MessageComponent extends JPanel {

    private final ChatMessage message;

    public MessageComponent(ChatMessage message) {
        this.message = message;
        initComponents();
    }

    private void initComponents() {
        setLayout(new BorderLayout());
        setMaximumSize(new Dimension(Integer.MAX_VALUE, Integer.MAX_VALUE));

        // Different styling for user vs assistant
        boolean isUser = "user".equals(message.getRole());

        setBackground(isUser ? new Color(230, 240, 255) : Color.WHITE);
        setBorder(BorderFactory.createCompoundBorder(
            BorderFactory.createLineBorder(isUser ? new Color(100, 150, 255) : Color.LIGHT_GRAY, 1),
            new EmptyBorder(10, 10, 10, 10)
        ));

        // Header with role and timestamp
        JPanel header = new JPanel(new BorderLayout());
        header.setOpaque(false);

        JLabel roleLabel = new JLabel(isUser ? "You" : "ChatBeans");
        roleLabel.setFont(roleLabel.getFont().deriveFont(Font.BOLD));
        header.add(roleLabel, BorderLayout.WEST);

        if (message.getTimestamp() != null) {
            JLabel timeLabel = new JLabel(
                message.getTimestamp().format(DateTimeFormatter.ofPattern("HH:mm"))
            );
            timeLabel.setForeground(Color.GRAY);
            timeLabel.setFont(timeLabel.getFont().deriveFont(Font.PLAIN, 11f));
            header.add(timeLabel, BorderLayout.EAST);
        }

        add(header, BorderLayout.NORTH);

        // Content with code highlighting
        JPanel contentPanel = createContentPanel();
        add(contentPanel, BorderLayout.CENTER);

        // Footer with metadata (tokens, cost)
        if (!isUser && message.getMetadata("tokens") != null) {
            JPanel footer = new JPanel(new FlowLayout(FlowLayout.RIGHT));
            footer.setOpaque(false);

            int tokens = (Integer) message.getMetadata("tokens");
            double cost = (Double) message.getMetadata("cost");

            JLabel metaLabel = new JLabel(String.format("%d tokens • $%.4f", tokens, cost));
            metaLabel.setForeground(Color.GRAY);
            metaLabel.setFont(metaLabel.getFont().deriveFont(Font.PLAIN, 10f));
            footer.add(metaLabel);

            add(footer, BorderLayout.SOUTH);
        }
    }

    private JPanel createContentPanel() {
        JPanel panel = new JPanel();
        panel.setLayout(new BoxLayout(panel, BoxLayout.Y_AXIS));
        panel.setOpaque(false);

        // Parse content for code blocks
        String content = message.getContent();
        // Support both Unix (\n) and Windows (\r\n) line endings
        Pattern codePattern = Pattern.compile("```(\\w+)?\\r?\\n(.*?)```", Pattern.DOTALL);
        Matcher matcher = codePattern.matcher(content);

        int lastEnd = 0;

        while (matcher.find()) {
            // Add text before code block
            if (matcher.start() > lastEnd) {
                String textBefore = content.substring(lastEnd, matcher.start());
                panel.add(createTextComponent(textBefore));
            }

            // Add code block
            String language = matcher.group(1);
            String code = matcher.group(2);
            panel.add(createCodeComponent(code, language));

            lastEnd = matcher.end();
        }

        // Add remaining text
        if (lastEnd < content.length()) {
            String remaining = content.substring(lastEnd);
            panel.add(createTextComponent(remaining));
        }

        return panel;
    }

    private JComponent createTextComponent(String text) {
        JTextArea textArea = new JTextArea(text);
        textArea.setWrapStyleWord(true);
        textArea.setLineWrap(true);
        textArea.setEditable(false);
        textArea.setOpaque(false);
        textArea.setFont(new Font("Dialog", Font.PLAIN, 13));
        textArea.setBorder(BorderFactory.createEmptyBorder(5, 0, 5, 0));

        return textArea;
    }

    private JComponent createCodeComponent(String code, String language) {
        // Use RSyntaxTextArea for syntax highlighting
        RSyntaxTextArea codeArea = new RSyntaxTextArea(code);
        codeArea.setEditable(false);
        codeArea.setCodeFoldingEnabled(true);

        // Set syntax style
        if (language != null) {
            codeArea.setSyntaxEditingStyle(getSyntaxStyle(language));
        } else {
            codeArea.setSyntaxEditingStyle(SyntaxConstants.SYNTAX_STYLE_JAVA);
        }

        // Apply theme
        try {
            Theme theme = Theme.load(getClass().getResourceAsStream(
                "/org/fife/ui/rsyntaxtextarea/themes/eclipse.xml"));
            theme.apply(codeArea);
        } catch (Exception e) {
            // Use default theme
        }

        RTextScrollPane scrollPane = new RTextScrollPane(codeArea);
        scrollPane.setPreferredSize(new Dimension(600, 200));
        scrollPane.setBorder(BorderFactory.createLineBorder(Color.GRAY));

        JPanel codePanel = new JPanel(new BorderLayout());
        codePanel.setOpaque(false);

        // Language label
        if (language != null) {
            JLabel langLabel = new JLabel(language.toUpperCase());
            langLabel.setFont(langLabel.getFont().deriveFont(Font.BOLD, 10f));
            langLabel.setBorder(BorderFactory.createEmptyBorder(2, 5, 2, 5));
            langLabel.setOpaque(true);
            langLabel.setBackground(new Color(50, 50, 50));
            langLabel.setForeground(Color.WHITE);

            JPanel langPanel = new JPanel(new FlowLayout(FlowLayout.LEFT, 0, 0));
            langPanel.setOpaque(false);
            langPanel.add(langLabel);

            codePanel.add(langPanel, BorderLayout.NORTH);
        }

        codePanel.add(scrollPane, BorderLayout.CENTER);

        return codePanel;
    }

    private String getSyntaxStyle(String language) {
        return switch (language.toLowerCase()) {
            case "java" -> SyntaxConstants.SYNTAX_STYLE_JAVA;
            case "python", "py" -> SyntaxConstants.SYNTAX_STYLE_PYTHON;
            case "javascript", "js" -> SyntaxConstants.SYNTAX_STYLE_JAVASCRIPT;
            case "typescript", "ts" -> SyntaxConstants.SYNTAX_STYLE_TYPESCRIPT;
            case "html" -> SyntaxConstants.SYNTAX_STYLE_HTML;
            case "css" -> SyntaxConstants.SYNTAX_STYLE_CSS;
            case "json" -> SyntaxConstants.SYNTAX_STYLE_JSON;
            case "xml" -> SyntaxConstants.SYNTAX_STYLE_XML;
            case "sql" -> SyntaxConstants.SYNTAX_STYLE_SQL;
            case "bash", "sh" -> SyntaxConstants.SYNTAX_STYLE_UNIX_SHELL;
            default -> SyntaxConstants.SYNTAX_STYLE_NONE;
        };
    }
}
```

## Conversation Manager

Manage multiple conversations and persistence:

```java
package com.chatbeans.service;

import com.chatbeans.common.model.*;
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;
import org.openide.util.lookup.ServiceProvider;

@ServiceProvider(service = ConversationManager.class)
public class ConversationManager {

    private final Map<String, Conversation> conversations = new ConcurrentHashMap<>();
    private String currentConversationId;

    public Conversation createConversation(String title) {
        Conversation conversation = new Conversation();
        conversation.setId(UUID.randomUUID().toString());
        conversation.setTitle(title);
        conversation.setCreated(LocalDateTime.now());
        conversation.setMessages(new ArrayList<>());

        conversations.put(conversation.getId(), conversation);
        currentConversationId = conversation.getId();

        return conversation;
    }

    public Conversation getConversation(String id) {
        return conversations.get(id);
    }

    public Conversation getCurrentConversation() {
        return conversations.get(currentConversationId);
    }

    public Conversation getLastConversation() {
        if (conversations.isEmpty()) {
            return null;
        }

        return conversations.values().stream()
            .max(Comparator.comparing(Conversation::getCreated))
            .orElse(null);
    }

    public List<Conversation> getAllConversations() {
        return new ArrayList<>(conversations.values());
    }

    public List<Conversation> searchConversations(String query) {
        return conversations.values().stream()
            .filter(conv -> matchesQuery(conv, query))
            .sorted(Comparator.comparing(Conversation::getCreated).reversed())
            .collect(Collectors.toList());
    }

    public void saveConversation(Conversation conversation) {
        if (conversation == null) {
            throw new IllegalArgumentException("Conversation cannot be null");
        }
        if (conversation.getId() == null || conversation.getId().isEmpty()) {
            throw new IllegalArgumentException("Conversation ID cannot be null or empty");
        }

        conversations.put(conversation.getId(), conversation);
        // Persist to database
        persistToDatabase(conversation);
    }

    public void deleteConversation(String id) {
        if (id == null || id.isEmpty()) {
            throw new IllegalArgumentException("Conversation ID cannot be null or empty");
        }

        conversations.remove(id);
        // Delete from database
        deleteFromDatabase(id);
    }

    public void loadConversations() {
        // Load from database
        List<Conversation> loaded = loadFromDatabase();
        for (Conversation conv : loaded) {
            conversations.put(conv.getId(), conv);
        }
    }

    private boolean matchesQuery(Conversation conversation, String query) {
        String lowerQuery = query.toLowerCase();

        // Check title
        if (conversation.getTitle().toLowerCase().contains(lowerQuery)) {
            return true;
        }

        // Check messages
        return conversation.getMessages().stream()
            .anyMatch(msg -> msg.getContent().toLowerCase().contains(lowerQuery));
    }

    private void persistToDatabase(Conversation conversation) {
        // TODO: Implement database persistence
        // For now, just keep in memory
    }

    private void deleteFromDatabase(String id) {
        // TODO: Implement database deletion
    }

    private List<Conversation> loadFromDatabase() {
        // TODO: Implement database loading
        return new ArrayList<>();
    }
}
```

## Streaming Responses

For real-time streaming (like ChatGPT web interface):

```java
private void sendMessageWithStreaming() {
    String text = inputArea.getText().trim();
    if (text.isEmpty()) {
        return;
    }

    inputArea.setText("");

    // Add user message
    ChatMessage userMessage = new ChatMessage("user", text);
    addMessageToUI(userMessage);

    // Create placeholder for assistant message
    ChatMessage assistantMessage = new ChatMessage("assistant", "");
    MessageComponent msgComponent = new MessageComponent(assistantMessage);
    messagePanel.add(msgComponent);

    setInputEnabled(false);
    statusLabel.setText("ChatBeans is typing...");

    ChatRequest request = new ChatRequest.Builder()
        .model((String) modelSelector.getSelectedItem())
        .userMessage(text)
        .conversationHistory(currentConversation.getMessages())
        .systemPrompt("You are a helpful coding assistant.")
        .build();

    chatService.streamMessage(request, new StreamHandler() {
        private final StringBuilder content = new StringBuilder();

        @Override
        public void onStart() {
            // Stream started
        }

        @Override
        public void onToken(String token) {
            SwingUtilities.invokeLater(() -> {
                content.append(token);
                assistantMessage.setContent(content.toString());

                // Update UI
                msgComponent.updateContent(content.toString());
                scrollToBottom();
            });
        }

        @Override
        public void onComplete() {
            SwingUtilities.invokeLater(() -> {
                currentConversation.addMessage(assistantMessage);
                conversationManager.saveConversation(currentConversation);

                setInputEnabled(true);
                statusLabel.setText("Response complete");
                inputArea.requestFocus();
            });
        }

        @Override
        public void onError(Throwable error) {
            SwingUtilities.invokeLater(() -> {
                showError("Streaming error: " + error.getMessage());
                setInputEnabled(true);
            });
        }
    });
}
```

## Code Context Integration

Let developers send code from the editor:

```java
package com.chatbeans.code;

import com.chatbeans.ui.ChatWindow;
import java.awt.event.ActionEvent;
import javax.swing.text.JTextComponent;
import org.netbeans.api.editor.EditorRegistry;
import org.openide.awt.*;
import org.openide.util.*;

@ActionID(category = "Code", id = "com.chatbeans.code.ExplainCodeAction")
@ActionRegistration(displayName = "#CTL_ExplainCodeAction")
@ActionReference(path = "Editors/text/x-java/Popup", position = 1000)
@NbBundle.Messages("CTL_ExplainCodeAction=Explain Code with ChatBeans")
public final class ExplainCodeAction implements ActionListener {

    @Override
    public void actionPerformed(ActionEvent e) {
        // Get selected code
        JTextComponent editor = EditorRegistry.lastFocusedComponent();
        if (editor == null) {
            return;
        }

        String selectedText = editor.getSelectedText();
        if (selectedText == null || selectedText.isEmpty()) {
            return;
        }

        // Open chat window
        ChatWindow chatWindow = (ChatWindow) WindowManager.getDefault()
            .findTopComponent("ChatWindow");

        if (chatWindow != null) {
            chatWindow.open();
            chatWindow.requestActive();

            // Send explain request
            String prompt = "Explain this code:\n\n```java\n" + selectedText + "\n```";
            chatWindow.sendMessage(prompt);
        }
    }
}
```

## Conversation List

Show conversation history in a sidebar:

```java
package com.chatbeans.ui;

import com.chatbeans.common.model.Conversation;
import com.chatbeans.service.ConversationManager;
import java.awt.*;
import javax.swing.*;
import javax.swing.event.ListSelectionEvent;
import org.openide.util.Lookup;
import org.openide.windows.TopComponent;

@TopComponent.Description(
    preferredID = "ConversationsWindow",
    persistenceType = TopComponent.PERSISTENCE_ALWAYS
)
@TopComponent.Registration(mode = "explorer", openAtStartup = true)
public final class ConversationsWindow extends TopComponent {

    private final ConversationManager conversationManager;
    private JList<Conversation> conversationList;
    private DefaultListModel<Conversation> listModel;

    public ConversationsWindow() {
        this.conversationManager = Lookup.getDefault().lookup(ConversationManager.class);
        initComponents();
        setName("Conversations");
        setToolTipText("Conversation history");

        loadConversations();
    }

    private void initComponents() {
        setLayout(new BorderLayout());

        // Search box
        JTextField searchField = new JTextField();
        searchField.putClientProperty("JTextField.placeholderText", "Search conversations...");
        searchField.addActionListener(e -> searchConversations(searchField.getText()));
        add(searchField, BorderLayout.NORTH);

        // Conversation list
        listModel = new DefaultListModel<>();
        conversationList = new JList<>(listModel);
        conversationList.setCellRenderer(new ConversationCellRenderer());
        conversationList.addListSelectionListener(this::onConversationSelected);

        JScrollPane scrollPane = new JScrollPane(conversationList);
        add(scrollPane, BorderLayout.CENTER);

        // Toolbar
        JToolBar toolbar = new JToolBar();
        toolbar.setFloatable(false);

        JButton newButton = new JButton("New");
        newButton.addActionListener(e -> createNewConversation());
        toolbar.add(newButton);

        JButton deleteButton = new JButton("Delete");
        deleteButton.addActionListener(e -> deleteSelectedConversation());
        toolbar.add(deleteButton);

        add(toolbar, BorderLayout.SOUTH);
    }

    private void loadConversations() {
        listModel.clear();
        conversationManager.getAllConversations().forEach(listModel::addElement);
    }

    private void searchConversations(String query) {
        listModel.clear();
        conversationManager.searchConversations(query).forEach(listModel::addElement);
    }

    private void onConversationSelected(ListSelectionEvent e) {
        if (e.getValueIsAdjusting()) {
            return;
        }

        Conversation selected = conversationList.getSelectedValue();
        if (selected != null) {
            // Open conversation in chat window
            ChatWindow chatWindow = (ChatWindow) WindowManager.getDefault()
                .findTopComponent("ChatWindow");

            if (chatWindow != null) {
                chatWindow.loadConversation(selected);
            }
        }
    }

    private void createNewConversation() {
        conversationManager.createConversation("New Chat");
        loadConversations();
    }

    private void deleteSelectedConversation() {
        Conversation selected = conversationList.getSelectedValue();
        if (selected != null) {
            int result = JOptionPane.showConfirmDialog(
                this,
                "Delete this conversation?",
                "Confirm Delete",
                JOptionPane.YES_NO_OPTION
            );

            if (result == JOptionPane.YES_OPTION) {
                conversationManager.deleteConversation(selected.getId());
                loadConversations();
            }
        }
    }

    private static class ConversationCellRenderer extends DefaultListCellRenderer {
        @Override
        public Component getListCellRendererComponent(JList<?> list, Object value,
                int index, boolean isSelected, boolean cellHasFocus) {

            super.getListCellRendererComponent(list, value, index, isSelected, cellHasFocus);

            if (value instanceof Conversation) {
                Conversation conv = (Conversation) value;

                String html = String.format(
                    "<html><b>%s</b><br><small>%s • %d messages</small></html>",
                    conv.getTitle(),
                    conv.getCreated().format(DateTimeFormatter.ofPattern("MMM dd, HH:mm")),
                    conv.getMessages().size()
                );

                setText(html);
            }

            return this;
        }
    }
}
```

## Summary

We've integrated ChatGPT into ChatBeans!

✅ **Chat Window**: Beautiful, functional chat interface
✅ **Message Rendering**: Code highlighting and formatting
✅ **Streaming**: Real-time token-by-token responses
✅ **Conversation Management**: Save and load conversations
✅ **Context Integration**: Send code from editor
✅ **Conversation List**: Browse history

ChatBeans is now alive and conversational! In the next chapter, we'll add the advanced features that make it truly powerful.

## Up Next

In **Chapter 45: Building the Chat Interface**, we'll add advanced features like code generation with insertion, refactoring suggestions, and smart code analysis!

Wait, I realize we covered the chat interface in this chapter. Let me correct the transition:

## Up Next

In **Chapter 45: Advanced Features**, we'll add powerful capabilities like code generation with auto-insertion, smart refactoring suggestions, and intelligent code analysis!
