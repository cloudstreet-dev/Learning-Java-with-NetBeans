# Chapter 32: Options and Settings - Making Your Application Configurable

> "Every application needs settings. The Options API gives you a professional settings dialog for free, with categories, panels, search, and persistence." - NetBeans Platform Documentation

Welcome to Chapter 32, the final chapter of Part II! You've built windows, actions, nodes, and file systems. Now it's time to let users **customize** your application. The Options API provides a professional settings dialog (like Tools → Options in NetBeans IDE) with minimal effort.

In this chapter, we'll explore:
- The Options API and why it's useful
- Creating options categories
- Creating options panels
- Storing and retrieving preferences
- Validation and apply/cancel semantics
- Advanced options features
- Building professional settings UIs

## 32.1 Why the Options API?

You could build your own settings dialog with Swing, but why?

### Without Options API

```java
// Roll your own settings dialog
JDialog settingsDialog = new JDialog();
// Add panels, tabs, OK/Cancel buttons
// Implement apply/cancel logic
// Store preferences somewhere
// Handle validation
// Implement search
// ... hundreds of lines later ...
```

### With Options API

```java
@OptionsPanelController.SubRegistration(
    location = "General",
    displayName = "#AdvancedOption_DisplayName_MySettings",
    keywords = "#AdvancedOption_Keywords_MySettings",
    keywordsCategory = "General/MySettings"
)
@Messages({
    "AdvancedOption_DisplayName_MySettings=My Settings",
    "AdvancedOption_Keywords_MySettings=custom,settings,preferences"
})
public class MySettingsOptionsPanelController extends OptionsPanelController {
    // That's it! The platform handles the rest.
}
```

You get:
- Professional multi-category dialog
- Apply/Cancel/OK buttons
- Validation support
- Search functionality
- Keyboard navigation
- Persistence

## 32.2 Options Architecture

The Options API has three main components:

1. **Options Category**: Top-level tab (General, Editor, Keymap, etc.)
2. **Options Panel**: UI for a specific group of settings
3. **Options Panel Controller**: Logic for loading/saving/validating

```
Options Dialog
├── General (Category)
│   ├── Appearance (Panel)
│   ├── Proxy (Panel)
│   └── My Settings (Panel)  ← Your custom panel
├── Editor (Category)
│   └── ...
└── Keymap (Category)
    └── ...
```

## 32.3 Creating an Options Panel

Use the wizard: **File → New → Module Development → Options Panel**

Or manually:

### Step 1: Create the Panel UI

```java
package com.example.myapp.options;

import javax.swing.*;

public class MySettingsPanel extends JPanel {

    private JTextField nameField;
    private JTextField emailField;
    private JCheckBox enableLoggingCheckbox;
    private JComboBox<String> themeCombo;

    public MySettingsPanel() {
        initComponents();
    }

    private void initComponents() {
        setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(5, 5, 5, 5);
        gbc.anchor = GridBagConstraints.WEST;
        gbc.fill = GridBagConstraints.HORIZONTAL;

        // Name field
        gbc.gridx = 0; gbc.gridy = 0;
        add(new JLabel("Name:"), gbc);

        gbc.gridx = 1; gbc.gridy = 0; gbc.weightx = 1.0;
        nameField = new JTextField(20);
        add(nameField, gbc);

        // Email field
        gbc.gridx = 0; gbc.gridy = 1; gbc.weightx = 0.0;
        add(new JLabel("Email:"), gbc);

        gbc.gridx = 1; gbc.gridy = 1; gbc.weightx = 1.0;
        emailField = new JTextField(20);
        add(emailField, gbc);

        // Enable logging checkbox
        gbc.gridx = 0; gbc.gridy = 2; gbc.gridwidth = 2;
        enableLoggingCheckbox = new JCheckBox("Enable detailed logging");
        add(enableLoggingCheckbox, gbc);

        // Theme combo
        gbc.gridx = 0; gbc.gridy = 3; gbc.gridwidth = 1; gbc.weightx = 0.0;
        add(new JLabel("Theme:"), gbc);

        gbc.gridx = 1; gbc.gridy = 3; gbc.weightx = 1.0;
        themeCombo = new JComboBox<>(new String[]{"Light", "Dark", "System"});
        add(themeCombo, gbc);

        // Filler
        gbc.gridx = 0; gbc.gridy = 4; gbc.gridwidth = 2;
        gbc.weighty = 1.0; gbc.fill = GridBagConstraints.BOTH;
        add(new JPanel(), gbc);
    }

    // Getters for controller
    public String getUserName() {
        return nameField.getText();
    }

    public void setUserName(String name) {
        nameField.setText(name);
    }

    public String getEmail() {
        return emailField.getText();
    }

    public void setEmail(String email) {
        emailField.setText(email);
    }

    public boolean isLoggingEnabled() {
        return enableLoggingCheckbox.isSelected();
    }

    public void setLoggingEnabled(boolean enabled) {
        enableLoggingCheckbox.setSelected(enabled);
    }

    public String getTheme() {
        return (String) themeCombo.getSelectedItem();
    }

    public void setTheme(String theme) {
        themeCombo.setSelectedItem(theme);
    }
}
```

### Step 2: Create the Controller

```java
package com.example.myapp.options;

import org.netbeans.spi.options.OptionsPanelController;
import org.openide.util.HelpCtx;
import org.openide.util.Lookup;
import org.openide.util.NbBundle.Messages;
import org.openide.util.NbPreferences;

import javax.swing.*;
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;
import java.util.prefs.Preferences;

@OptionsPanelController.SubRegistration(
    location = "General",
    displayName = "#AdvancedOption_DisplayName_MySettings",
    keywords = "#AdvancedOption_Keywords_MySettings",
    keywordsCategory = "General/MySettings"
)
@Messages({
    "AdvancedOption_DisplayName_MySettings=My Settings",
    "AdvancedOption_Keywords_MySettings=name,email,logging,theme,preferences"
})
public final class MySettingsOptionsPanelController extends OptionsPanelController {

    private MySettingsPanel panel;
    private final PropertyChangeSupport pcs = new PropertyChangeSupport(this);
    private boolean changed;

    @Override
    public void update() {
        // Load settings from preferences
        Preferences prefs = NbPreferences.forModule(MySettingsOptionsPanelController.class);

        getPanel().setUserName(prefs.get("userName", ""));
        getPanel().setEmail(prefs.get("email", ""));
        getPanel().setLoggingEnabled(prefs.getBoolean("loggingEnabled", false));
        getPanel().setTheme(prefs.get("theme", "Light"));

        changed = false;
    }

    @Override
    public void applyChanges() {
        // Save settings to preferences
        if (changed) {
            Preferences prefs = NbPreferences.forModule(MySettingsOptionsPanelController.class);

            prefs.put("userName", getPanel().getUserName());
            prefs.put("email", getPanel().getEmail());
            prefs.putBoolean("loggingEnabled", getPanel().isLoggingEnabled());
            prefs.put("theme", getPanel().getTheme());

            changed = false;
        }
    }

    @Override
    public void cancel() {
        // Revert changes (reload from preferences)
        // This is called when user clicks Cancel
    }

    @Override
    public boolean isValid() {
        // Validate settings
        String email = getPanel().getEmail();
        if (!email.isEmpty() && !email.contains("@")) {
            return false;  // Invalid email
        }
        return true;
    }

    @Override
    public boolean isChanged() {
        return changed;
    }

    @Override
    public JComponent getComponent(Lookup masterLookup) {
        return getPanel();
    }

    @Override
    public HelpCtx getHelpCtx() {
        return null; // No help for this panel
    }

    @Override
    public void addPropertyChangeListener(PropertyChangeListener l) {
        pcs.addPropertyChangeListener(l);
    }

    @Override
    public void removePropertyChangeListener(PropertyChangeListener l) {
        pcs.removePropertyChangeListener(l);
    }

    private MySettingsPanel getPanel() {
        if (panel == null) {
            panel = new MySettingsPanel();

            // Listen for changes
            panel.getUserNameField().getDocument().addDocumentListener(new DocumentListener() {
                public void insertUpdate(DocumentEvent e) { changed(); }
                public void removeUpdate(DocumentEvent e) { changed(); }
                public void changedUpdate(DocumentEvent e) { changed(); }
            });

            // Add similar listeners for other fields...
        }
        return panel;
    }

    void changed() {
        if (!changed) {
            changed = true;
            pcs.firePropertyChange(OptionsPanelController.PROP_CHANGED, false, true);
        }
        pcs.firePropertyChange(OptionsPanelController.PROP_VALID, null, null);
    }
}
```

Now when the user opens Tools → Options → General, they'll see your "My Settings" panel!

## 32.4 Storing Preferences

The NetBeans Platform uses the Java Preferences API for storing settings.

### Using Preferences

```java
import org.openide.util.NbPreferences;
import java.util.prefs.Preferences;

public class Settings {

    // Get preferences node for this class
    private static Preferences getPreferences() {
        return NbPreferences.forModule(Settings.class);
    }

    // Save a string
    public static void setUserName(String name) {
        getPreferences().put("userName", name);
    }

    // Load a string
    public static String getUserName() {
        return getPreferences().get("userName", "");  // Default: empty string
    }

    // Save a boolean
    public static void setLoggingEnabled(boolean enabled) {
        getPreferences().putBoolean("loggingEnabled", enabled);
    }

    // Load a boolean
    public static boolean isLoggingEnabled() {
        return getPreferences().getBoolean("loggingEnabled", false);  // Default: false
    }

    // Save an int
    public static void setMaxConnections(int max) {
        getPreferences().putInt("maxConnections", max);
    }

    // Load an int
    public static int getMaxConnections() {
        return getPreferences().getInt("maxConnections", 10);  // Default: 10
    }

    // Save a double
    public static void setScale(double scale) {
        getPreferences().putDouble("scale", scale);
    }

    // Load a double
    public static double getScale() {
        return getPreferences().getDouble("scale", 1.0);  // Default: 1.0
    }

    // Save a list (as comma-separated string)
    public static void setRecentFiles(List<String> files) {
        String joined = String.join(",", files);
        getPreferences().put("recentFiles", joined);
    }

    // Load a list
    public static List<String> getRecentFiles() {
        String joined = getPreferences().get("recentFiles", "");
        if (joined.isEmpty()) {
            return new ArrayList<>();
        }
        return Arrays.asList(joined.split(","));
    }

    // Remove a preference
    public static void removeUserName() {
        getPreferences().remove("userName");
    }

    // Clear all preferences
    public static void clearAll() {
        try {
            getPreferences().clear();
        } catch (BackingStoreException e) {
            // Handle error
        }
    }
}
```

### Where Are Preferences Stored?

On Windows:
```
C:\Users\<username>\.netbeans\<version>\config\Preferences\
```

On Mac/Linux:
```
~/.netbeans/<version>/config/Preferences/
```

The preferences are automatically persisted across application restarts.

## 32.5 Creating a Custom Options Category

Instead of adding to an existing category (like "General"), you can create your own top-level category.

### Step 1: Create Category

```java
package com.example.myapp.options;

import org.netbeans.spi.options.OptionsCategory;
import org.netbeans.spi.options.OptionsPanelController;
import org.openide.util.ImageUtilities;
import org.openide.util.NbBundle.Messages;

@OptionsCategory.Registration(
    id = "MyApp",
    categoryName = "#OptionsCategory_Name_MyApp",
    iconBase = "com/example/myapp/options/myapp-32.png",
    keywords = "#OptionsCategory_Keywords_MyApp",
    keywordsCategory = "MyApp",
    position = 100
)
@Messages({
    "OptionsCategory_Name_MyApp=My Application",
    "OptionsCategory_Keywords_MyApp=myapp,settings,configuration"
})
public final class MyAppOptionsCategory {
    // Just annotations, no code needed!
}
```

### Step 2: Create Panel for Category

```java
@OptionsPanelController.TopLevelRegistration(
    categoryName = "#OptionsCategory_Name_MyApp",
    iconBase = "com/example/myapp/options/myapp-32.png",
    keywords = "#OptionsCategory_Keywords_MyApp",
    keywordsCategory = "MyApp",
    id = "MyApp",
    position = 100
)
@Messages({
    "OptionsCategory_Name_MyApp=My Application",
    "OptionsCategory_Keywords_MyApp=myapp,settings"
})
public final class MyAppOptionsPanelController extends OptionsPanelController {
    // Controller implementation...
}
```

Now you have a top-level "My Application" category in the Options dialog!

## 32.6 Validation and Error Messages

You can validate user input and show error messages.

### Validating Input

```java
@Override
public boolean isValid() {
    String email = getPanel().getEmail();

    // Validate email
    if (!email.isEmpty() && !isValidEmail(email)) {
        getPanel().setError("Invalid email address");
        return false;
    }

    // Validate port number
    int port = getPanel().getPort();
    if (port < 1 || port > 65535) {
        getPanel().setError("Port must be between 1 and 65535");
        return false;
    }

    // All valid
    getPanel().clearError();
    return true;
}

private boolean isValidEmail(String email) {
    return email.matches("^[A-Za-z0-9+_.-]+@(.+)$");
}
```

### Showing Error Messages in Panel

```java
public class MySettingsPanel extends JPanel {

    private JLabel errorLabel;

    private void initComponents() {
        // ... other components ...

        // Error label (red text)
        errorLabel = new JLabel(" ");
        errorLabel.setForeground(Color.RED);
        add(errorLabel, gbc);
    }

    public void setError(String message) {
        errorLabel.setText(message);
    }

    public void clearError() {
        errorLabel.setText(" ");
    }
}
```

Now when validation fails, the user sees an error message and can't click OK until it's fixed.

## 32.7 Advanced Features

### Property Change Listeners

Listen for changes in real-time:

```java
private void initPanel() {
    panel = new MySettingsPanel();

    // Listen to text field changes
    panel.getNameField().getDocument().addDocumentListener(new DocumentListener() {
        public void insertUpdate(DocumentEvent e) { changed(); }
        public void removeUpdate(DocumentEvent e) { changed(); }
        public void changedUpdate(DocumentEvent e) { changed(); }
    });

    // Listen to checkbox changes
    panel.getLoggingCheckbox().addItemListener(e -> changed());

    // Listen to combo box changes
    panel.getThemeCombo().addItemListener(e -> changed());
}

private void changed() {
    if (!changed) {
        changed = true;
        pcs.firePropertyChange(OptionsPanelController.PROP_CHANGED, false, true);
    }
    pcs.firePropertyChange(OptionsPanelController.PROP_VALID, null, null);
}
```

### Keywords for Search

The Options dialog has a search feature. Add keywords to make your panel discoverable:

```java
@Messages({
    "AdvancedOption_DisplayName_MySettings=Database Connection",
    "AdvancedOption_Keywords_MySettings=database,db,connection,host,port,mysql,postgresql,sql,jdbc"
})
```

When users search for "mysql" or "database", your panel appears in results.

### Help Context

Provide help documentation:

```java
@Override
public HelpCtx getHelpCtx() {
    return new HelpCtx("com.example.myapp.options.database");
}
```

## 32.8 Mini-Project: Application Settings Manager

Let's build a complete settings system for an application.

### Step 1: Settings Model

```java
package com.example.myapp.settings;

import org.openide.util.NbPreferences;
import java.util.prefs.Preferences;

public class AppSettings {

    private static final String PREF_USER_NAME = "userName";
    private static final String PREF_USER_EMAIL = "userEmail";
    private static final String PREF_AUTO_SAVE = "autoSave";
    private static final String PREF_AUTO_SAVE_INTERVAL = "autoSaveInterval";
    private static final String PREF_THEME = "theme";
    private static final String PREF_FONT_SIZE = "fontSize";
    private static final String PREF_SHOW_LINE_NUMBERS = "showLineNumbers";

    private static Preferences getPreferences() {
        return NbPreferences.forModule(AppSettings.class);
    }

    // User preferences
    public static String getUserName() {
        return getPreferences().get(PREF_USER_NAME, System.getProperty("user.name"));
    }

    public static void setUserName(String name) {
        getPreferences().put(PREF_USER_NAME, name);
    }

    public static String getUserEmail() {
        return getPreferences().get(PREF_USER_EMAIL, "");
    }

    public static void setUserEmail(String email) {
        getPreferences().put(PREF_USER_EMAIL, email);
    }

    // Editor preferences
    public static boolean isAutoSaveEnabled() {
        return getPreferences().getBoolean(PREF_AUTO_SAVE, true);
    }

    public static void setAutoSaveEnabled(boolean enabled) {
        getPreferences().putBoolean(PREF_AUTO_SAVE, enabled);
    }

    public static int getAutoSaveInterval() {
        return getPreferences().getInt(PREF_AUTO_SAVE_INTERVAL, 60);  // Default: 60 seconds
    }

    public static void setAutoSaveInterval(int seconds) {
        getPreferences().putInt(PREF_AUTO_SAVE_INTERVAL, seconds);
    }

    // Appearance preferences
    public static String getTheme() {
        return getPreferences().get(PREF_THEME, "Light");
    }

    public static void setTheme(String theme) {
        getPreferences().put(PREF_THEME, theme);
    }

    public static int getFontSize() {
        return getPreferences().getInt(PREF_FONT_SIZE, 12);
    }

    public static void setFontSize(int size) {
        getPreferences().putInt(PREF_FONT_SIZE, size);
    }

    public static boolean isShowLineNumbers() {
        return getPreferences().getBoolean(PREF_SHOW_LINE_NUMBERS, true);
    }

    public static void setShowLineNumbers(boolean show) {
        getPreferences().putBoolean(PREF_SHOW_LINE_NUMBERS, show);
    }
}
```

### Step 2: General Settings Panel

```java
package com.example.myapp.options;

import com.example.myapp.settings.AppSettings;
import org.netbeans.spi.options.OptionsPanelController;
import org.openide.util.HelpCtx;
import org.openide.util.Lookup;
import org.openide.util.NbBundle.Messages;

import javax.swing.*;
import javax.swing.event.DocumentEvent;
import javax.swing.event.DocumentListener;
import java.awt.*;
import java.beans.PropertyChangeListener;
import java.beans.PropertyChangeSupport;

@OptionsPanelController.SubRegistration(
    location = "General",
    displayName = "#AdvancedOption_DisplayName_General",
    keywords = "#AdvancedOption_Keywords_General",
    keywordsCategory = "General"
)
@Messages({
    "AdvancedOption_DisplayName_General=User Information",
    "AdvancedOption_Keywords_General=user,name,email"
})
public final class GeneralOptionsPanelController extends OptionsPanelController {

    private GeneralPanel panel;
    private final PropertyChangeSupport pcs = new PropertyChangeSupport(this);
    private boolean changed;

    @Override
    public void update() {
        getPanel().load();
        changed = false;
    }

    @Override
    public void applyChanges() {
        if (changed) {
            getPanel().store();
            changed = false;
        }
    }

    @Override
    public void cancel() {
        // Nothing to do
    }

    @Override
    public boolean isValid() {
        return getPanel().valid();
    }

    @Override
    public boolean isChanged() {
        return changed;
    }

    @Override
    public JComponent getComponent(Lookup masterLookup) {
        return getPanel();
    }

    @Override
    public HelpCtx getHelpCtx() {
        return null;
    }

    @Override
    public void addPropertyChangeListener(PropertyChangeListener l) {
        pcs.addPropertyChangeListener(l);
    }

    @Override
    public void removePropertyChangeListener(PropertyChangeListener l) {
        pcs.removePropertyChangeListener(l);
    }

    private GeneralPanel getPanel() {
        if (panel == null) {
            panel = new GeneralPanel(this);
        }
        return panel;
    }

    void changed() {
        if (!changed) {
            changed = true;
            pcs.firePropertyChange(OptionsPanelController.PROP_CHANGED, false, true);
        }
        pcs.firePropertyChange(OptionsPanelController.PROP_VALID, null, null);
    }
}

class GeneralPanel extends JPanel {

    private final GeneralOptionsPanelController controller;
    private JTextField nameField;
    private JTextField emailField;
    private JLabel errorLabel;

    public GeneralPanel(GeneralOptionsPanelController controller) {
        this.controller = controller;
        initComponents();
    }

    private void initComponents() {
        setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(5, 5, 5, 5);
        gbc.anchor = GridBagConstraints.WEST;
        gbc.fill = GridBagConstraints.HORIZONTAL;

        // Name
        gbc.gridx = 0; gbc.gridy = 0;
        add(new JLabel("Name:"), gbc);

        gbc.gridx = 1; gbc.gridy = 0; gbc.weightx = 1.0;
        nameField = new JTextField(20);
        nameField.getDocument().addDocumentListener(new DocumentListener() {
            public void insertUpdate(DocumentEvent e) { controller.changed(); }
            public void removeUpdate(DocumentEvent e) { controller.changed(); }
            public void changedUpdate(DocumentEvent e) { controller.changed(); }
        });
        add(nameField, gbc);

        // Email
        gbc.gridx = 0; gbc.gridy = 1; gbc.weightx = 0.0;
        add(new JLabel("Email:"), gbc);

        gbc.gridx = 1; gbc.gridy = 1; gbc.weightx = 1.0;
        emailField = new JTextField(20);
        emailField.getDocument().addDocumentListener(new DocumentListener() {
            public void insertUpdate(DocumentEvent e) { controller.changed(); }
            public void removeUpdate(DocumentEvent e) { controller.changed(); }
            public void changedUpdate(DocumentEvent e) { controller.changed(); }
        });
        add(emailField, gbc);

        // Error label
        gbc.gridx = 0; gbc.gridy = 2; gbc.gridwidth = 2;
        errorLabel = new JLabel(" ");
        errorLabel.setForeground(Color.RED);
        add(errorLabel, gbc);

        // Filler
        gbc.gridx = 0; gbc.gridy = 3; gbc.weighty = 1.0;
        gbc.fill = GridBagConstraints.BOTH;
        add(new JPanel(), gbc);
    }

    void load() {
        nameField.setText(AppSettings.getUserName());
        emailField.setText(AppSettings.getUserEmail());
    }

    void store() {
        AppSettings.setUserName(nameField.getText());
        AppSettings.setUserEmail(emailField.getText());
    }

    boolean valid() {
        String email = emailField.getText();
        if (!email.isEmpty() && !email.matches("^[A-Za-z0-9+_.-]+@(.+)$")) {
            errorLabel.setText("Invalid email address");
            return false;
        }
        errorLabel.setText(" ");
        return true;
    }
}
```

### Step 3: Editor Settings Panel

```java
@OptionsPanelController.SubRegistration(
    location = "Editor",
    displayName = "#AdvancedOption_DisplayName_Editor",
    keywords = "#AdvancedOption_Keywords_Editor",
    keywordsCategory = "Editor"
)
@Messages({
    "AdvancedOption_DisplayName_Editor=Auto Save",
    "AdvancedOption_Keywords_Editor=autosave,save,interval"
})
public final class EditorOptionsPanelController extends OptionsPanelController {
    // Similar to GeneralOptionsPanelController
}

class EditorPanel extends JPanel {

    private JCheckBox autoSaveCheckbox;
    private JSpinner intervalSpinner;

    private void initComponents() {
        setLayout(new GridBagLayout());
        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(5, 5, 5, 5);
        gbc.anchor = GridBagConstraints.WEST;

        // Auto-save checkbox
        gbc.gridx = 0; gbc.gridy = 0; gbc.gridwidth = 2;
        autoSaveCheckbox = new JCheckBox("Enable auto-save");
        autoSaveCheckbox.addItemListener(e -> controller.changed());
        add(autoSaveCheckbox, gbc);

        // Interval
        gbc.gridx = 0; gbc.gridy = 1; gbc.gridwidth = 1;
        add(new JLabel("Save interval (seconds):"), gbc);

        gbc.gridx = 1; gbc.gridy = 1;
        intervalSpinner = new JSpinner(new SpinnerNumberModel(60, 10, 600, 10));
        intervalSpinner.addChangeListener(e -> controller.changed());
        add(intervalSpinner, gbc);

        // Filler
        gbc.gridx = 0; gbc.gridy = 2; gbc.gridwidth = 2;
        gbc.weighty = 1.0; gbc.fill = GridBagConstraints.BOTH;
        add(new JPanel(), gbc);
    }

    void load() {
        autoSaveCheckbox.setSelected(AppSettings.isAutoSaveEnabled());
        intervalSpinner.setValue(AppSettings.getAutoSaveInterval());
    }

    void store() {
        AppSettings.setAutoSaveEnabled(autoSaveCheckbox.isSelected());
        AppSettings.setAutoSaveInterval((Integer) intervalSpinner.getValue());
    }

    boolean valid() {
        return true;  // Always valid
    }
}
```

Now users can configure:
- **General**: Name and email
- **Editor**: Auto-save settings
- All stored in preferences and persisted across sessions

## Common Pitfalls

### 1. Forgetting to Fire Property Changes

```java
// BAD: Changed flag set but not notified
changed = true;

// GOOD: Fire property change
changed = true;
pcs.firePropertyChange(OptionsPanelController.PROP_CHANGED, false, true);
```

### 2. Not Validating Input

```java
// BAD: No validation
@Override
public boolean isValid() {
    return true;  // Always valid, even with bad input!
}

// GOOD: Validate input
@Override
public boolean isValid() {
    if (!isValidEmail(getPanel().getEmail())) {
        return false;
    }
    return true;
}
```

### 3. Storing Sensitive Data in Preferences

```java
// BAD: Storing passwords in plain text
prefs.put("password", password);  // NEVER DO THIS!

// GOOD: Use Keyring or encrypt
// Or don't store passwords at all
```

### 4. Not Providing Defaults

```java
// BAD: No default value
String theme = prefs.get("theme", null);  // Returns null if not set!

// GOOD: Provide sensible default
String theme = prefs.get("theme", "Light");  // Returns "Light" if not set
```

## Pro Tips

### 1. Use Enums for Preferences

```java
public enum Theme {
    LIGHT, DARK, SYSTEM;

    public static Theme fromString(String s) {
        try {
            return valueOf(s.toUpperCase());
        } catch (IllegalArgumentException e) {
            return LIGHT;  // Default
        }
    }
}

// Usage
prefs.put("theme", Theme.DARK.name());
Theme theme = Theme.fromString(prefs.get("theme", "LIGHT"));
```

### 2. Group Related Settings

```java
public class EditorSettings {
    private static final String PREFIX = "editor.";

    public static int getFontSize() {
        return prefs().getInt(PREFIX + "fontSize", 12);
    }

    public static void setFontSize(int size) {
        prefs().putInt(PREFIX + "fontSize", size);
    }

    private static Preferences prefs() {
        return NbPreferences.forModule(EditorSettings.class);
    }
}
```

### 3. Provide Export/Import

```java
public static void exportSettings(File file) throws Exception {
    Preferences prefs = getPreferences();
    try (OutputStream out = new FileOutputStream(file)) {
        prefs.exportSubtree(out);
    }
}

public static void importSettings(File file) throws Exception {
    try (InputStream in = new FileInputStream(file)) {
        Preferences.importPreferences(in);
    }
}
```

### 4. Listen for Preference Changes

```java
Preferences prefs = getPreferences();
prefs.addPreferenceChangeListener(evt -> {
    System.out.println("Preference changed: " + evt.getKey() + " = " + evt.getNewValue());

    // React to changes
    if ("theme".equals(evt.getKey())) {
        applyTheme(evt.getNewValue());
    }
});
```

## Further Reading

- **Options API**: https://bits.netbeans.org/dev/javadoc/org-netbeans-modules-options-api/overview-summary.html
  Complete API documentation

- **Preferences API**: https://docs.oracle.com/javase/8/docs/technotes/guides/preferences/
  Java Preferences API guide

- **Options Tutorial**: https://netbeans.apache.org/tutorials/nbm-options.html
  Building options panels tutorial

## Summary

In this chapter, you learned:

- **Options API**: Professional settings dialogs with minimal code
- **Options categories**: Top-level tabs (General, Editor, etc.)
- **Options panels**: UI for specific settings
- **Options controllers**: Logic for loading/saving/validating
- **Preferences**: Storing and retrieving settings with Java Preferences API
- **Validation**: Validating user input and showing errors
- **Keywords**: Making panels searchable
- **Mini-project**: Built a complete application settings system

The Options API gives your application a professional settings experience that users expect. With just a few annotations and a simple panel, you get a fully-functional, searchable, validating settings dialog.

Think of the Options API as a pre-built mansion: you just decorate the rooms (panels) with your furniture (settings), and the platform handles the structure, wiring, and plumbing!

---

**Congratulations!** You've completed **Part II: NetBeans Platform**! You now know:
- Module system
- Lookup and services
- Window system
- Actions framework
- Nodes and Explorer
- File systems
- Options and settings

You're ready to build professional desktop applications on the NetBeans Platform!

## Up Next

In **Part III: NetBeans Plugins**, we'll learn how to extend the NetBeans IDE itself by creating plugins! Get ready to build editor enhancements, code generators, and custom tools!

---

**Navigation:**
- [Previous: Chapter 31 - File System and Data Systems](chapter-31-filesystem-data-systems.md)
- [Next: Part III - NetBeans Plugins](../../README.md#part-iii-netbeans-plugins)
- [Back to README](../../README.md)
