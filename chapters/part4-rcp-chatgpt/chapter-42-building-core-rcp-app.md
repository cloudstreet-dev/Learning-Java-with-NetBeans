# Chapter 42: Building the Core RCP App

> "The secret to getting ahead is getting started." — Mark Twain

Welcome to the building phase! In the last chapter, we planned ChatBeans meticulously—now it's time to roll up our sleeves and start coding. There's something magical about that first `mvn clean install` that actually works!

In this chapter, we'll create the foundation of our RCP application. Think of it like building a house: before we add the fancy smart home features (ChatGPT integration), we need solid walls, a roof, and working plumbing (the RCP infrastructure).

We'll cover:
- Creating the multi-module Maven project
- Application branding and customization
- Building the main window layout
- Creating the menu structure
- Configuring application lifecycle
- Splash screen and about dialog
- Application icons and resources

Let's build!

## Creating the Project Structure

First, let's set up our multi-module Maven project. Open NetBeans and create a new NetBeans Platform Application:

**File > New Project > NetBeans Modules > NetBeans Platform Application**

Name it `ChatBeans` and set the location. This creates a parent POM and an application module.

But we want more control, so let's create it manually for better understanding.

### Parent POM

Create `chatbeans/pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.chatbeans</groupId>
    <artifactId>chatbeans-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>ChatBeans Parent</name>
    <description>AI-powered coding assistant built on NetBeans Platform</description>

    <properties>
        <netbeans.version>RELEASE220</netbeans.version>
        <brandingToken>chatbeans</brandingToken>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <modules>
        <module>application</module>
        <module>common</module>
        <module>chatgpt-service</module>
        <module>chat-ui</module>
        <module>code-integration</module>
        <module>settings</module>
    </modules>

    <repositories>
        <repository>
            <id>netbeans</id>
            <name>NetBeans Maven Repository</name>
            <url>https://netbeans.osuosl.org/content/repositories/netbeans/</url>
        </repository>
    </repositories>

    <dependencyManagement>
        <dependencies>
            <!-- NetBeans Platform BOM -->
            <dependency>
                <groupId>org.apache.netbeans.cluster</groupId>
                <artifactId>platform</artifactId>
                <version>${netbeans.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- Testing -->
            <dependency>
                <groupId>org.junit.jupiter</groupId>
                <artifactId>junit-jupiter</artifactId>
                <version>5.10.0</version>
                <scope>test</scope>
            </dependency>

            <dependency>
                <groupId>org.mockito</groupId>
                <artifactId>mockito-core</artifactId>
                <version>5.5.0</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.netbeans.utilities</groupId>
                    <artifactId>nbm-maven-plugin</artifactId>
                    <version>4.8</version>
                    <extensions>true</extensions>
                    <configuration>
                        <brandingToken>${brandingToken}</brandingToken>
                        <cluster>chatbeans</cluster>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.11.0</version>
                    <configuration>
                        <source>17</source>
                        <target>17</target>
                    </configuration>
                </plugin>

                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-jar-plugin</artifactId>
                    <version>3.3.0</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>

</project>
```

### Application Module

Create `chatbeans/application/pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.chatbeans</groupId>
        <artifactId>chatbeans-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>chatbeans-app</artifactId>
    <packaging>nbm-application</packaging>

    <name>ChatBeans Application</name>

    <properties>
        <all.clusters>${project.build.directory}/${brandingToken}</all.clusters>
    </properties>

    <dependencies>
        <!-- Platform modules we want to include -->
        <dependency>
            <groupId>org.netbeans.cluster</groupId>
            <artifactId>platform</artifactId>
            <version>${netbeans.version}</version>
            <type>pom</type>
        </dependency>

        <!-- Our custom modules -->
        <dependency>
            <groupId>com.chatbeans</groupId>
            <artifactId>chatbeans-common</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>com.chatbeans</groupId>
            <artifactId>chatbeans-service</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>com.chatbeans</groupId>
            <artifactId>chatbeans-ui</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>com.chatbeans</groupId>
            <artifactId>chatbeans-code</artifactId>
            <version>${project.version}</version>
        </dependency>

        <dependency>
            <groupId>com.chatbeans</groupId>
            <artifactId>chatbeans-settings</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.netbeans.utilities</groupId>
                <artifactId>nbm-maven-plugin</artifactId>
                <configuration>
                    <additionalArguments>
                        <additionalArgument>-J-Xms128m</additionalArgument>
                        <additionalArgument>-J-Xmx1024m</additionalArgument>
                    </additionalArguments>
                </configuration>
            </plugin>

            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <executions>
                    <execution>
                        <id>unpack</id>
                        <phase>package</phase>
                        <goals>
                            <goal>unpack-dependencies</goal>
                        </goals>
                        <configuration>
                            <includeGroupIds>org.netbeans.cluster</includeGroupIds>
                            <outputDirectory>${all.clusters}</outputDirectory>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>

</project>
```

### Common Module

Create `chatbeans/common/pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.chatbeans</groupId>
        <artifactId>chatbeans-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>chatbeans-common</artifactId>
    <packaging>nbm</packaging>

    <name>ChatBeans Common</name>
    <description>Shared models and utilities</description>

    <dependencies>
        <dependency>
            <groupId>org.netbeans.api</groupId>
            <artifactId>org-openide-util</artifactId>
        </dependency>

        <dependency>
            <groupId>org.netbeans.api</groupId>
            <artifactId>org-openide-util-lookup</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.netbeans.utilities</groupId>
                <artifactId>nbm-maven-plugin</artifactId>
                <configuration>
                    <publicPackages>
                        <publicPackage>com.chatbeans.common.model</publicPackage>
                        <publicPackage>com.chatbeans.common.util</publicPackage>
                    </publicPackages>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

Now create the other modules (`chatgpt-service`, `chat-ui`, `code-integration`, `settings`) with similar POM structures. I'll spare you the repetition, but they follow the same pattern.

## Application Branding

Branding makes your RCP application look professional and distinct from NetBeans IDE. Let's customize!

### Directory Structure

Create `application/src/main/nbm-branding/`:

```
nbm-branding/
├── core/
│   └── core.jar/
│       └── org/netbeans/core/
│           ├── ui/
│           │   ├── Bundle.properties
│           │   └── splash.gif
│           └── windows/
│               └── Bundle.properties
├── modules/
│   └── org-netbeans-core-windows.jar/
│       └── org/netbeans/core/windows/view/ui/
│           └── Bundle.properties
└── README.md
```

### Splash Screen

Create a custom splash screen at `core/core.jar/org/netbeans/core/ui/splash.gif`:

```
Size: 400x250 pixels
Format: GIF or PNG
Content: ChatBeans logo, version number
```

For now, you can use a simple design. Tools like GIMP or Figma work great for this.

### Application Title

Edit `core/core.jar/org/netbeans/core/ui/Bundle.properties`:

```properties
# Application Title
LBL_ProductInformation=ChatBeans

# Splash Screen Text
SplashProgressBarBounds=0,230,400,6
SplashProgressBarColor=0x3399FF
SplashRunningTextBounds=12,215,376,12
SplashRunningTextColor=0xFFFFFF
SplashRunningTextFontSize=11
```

### Window Title

Edit `modules/org-netbeans-core-windows.jar/org/netbeans/core/windows/view/ui/Bundle.properties`:

```properties
# Main Window Title
CTL_MainWindow_Title=ChatBeans - AI Coding Assistant
CTL_MainWindow_Title_No_Project=ChatBeans
```

### About Dialog

Create `application/src/main/resources/com/chatbeans/about/`:

```java
package com.chatbeans.about;

import java.awt.Image;
import org.netbeans.api.annotations.common.StaticResource;
import org.openide.util.ImageUtilities;
import org.openide.util.NbBundle;

@NbBundle.Messages({
    "LBL_About_Title=About ChatBeans",
    "LBL_About_Version=Version 1.0.0",
    "LBL_About_Copyright=Copyright © 2025 Your Name",
    "LBL_About_Description=AI-powered coding assistant built on NetBeans Platform"
})
public class AboutInfo {

    @StaticResource
    private static final String ICON_PATH = "com/chatbeans/about/chatbeans-icon.png";

    public static String getTitle() {
        return Bundle.LBL_About_Title();
    }

    public static String getVersion() {
        return Bundle.LBL_About_Version();
    }

    public static String getCopyright() {
        return Bundle.LBL_About_Copyright();
    }

    public static String getDescription() {
        return Bundle.LBL_About_Description();
    }

    public static Image getIcon() {
        return ImageUtilities.loadImage(ICON_PATH);
    }
}
```

## Main Window Layout

Let's create the main application window structure. NetBeans uses "modes" (docking positions) for windows.

### Custom Window System Configuration

Create `application/src/main/nbm-branding/modules/org-netbeans-core-windows.jar/org/netbeans/core/windows/`:

```xml
<!-- Windows2Local/Components/ChatWindow.settings -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE settings PUBLIC "-//NetBeans//DTD Session settings 1.0//EN"
    "http://www.netbeans.org/dtds/sessionsettings-1_0.dtd">

<settings version="1.0">
    <module name="com.chatbeans.ui" spec="1.0"/>
    <instanceof class="org.openide.windows.TopComponent"/>
    <instanceof class="com.chatbeans.ui.ChatWindow"/>
    <instance class="com.chatbeans.ui.ChatWindow" method="getDefault"/>
</settings>
```

```xml
<!-- Windows2Local/Modes/output.wsmode -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mode PUBLIC "-//NetBeans//DTD Mode Properties 2.4//EN"
    "http://www.netbeans.org/dtds/mode-properties2_4.dtd">

<mode version="2.4">
    <name unique="output"/>
    <kind type="view"/>
    <state type="split"/>
    <constraints>
        <path orientation="vertical" number="80" weight="0.7"/>
        <path orientation="horizontal" number="1" weight="0.8"/>
    </constraints>
    <relative-bounds x="0" y="0" width="0" height="0"/>
    <frame state="0"/>
    <active-tc id="ChatWindow"/>
    <empty-behavior permanent="true"/>
</mode>
```

### Application Lifecycle

Create a module installer to control application startup:

```java
package com.chatbeans.lifecycle;

import org.openide.modules.ModuleInstall;
import org.openide.windows.WindowManager;

public class ChatBeansLifecycleManager extends ModuleInstall {

    @Override
    public void restored() {
        // Called when application is starting up
        // NOTE: restored() is already called after UI is ready, so no need for invokeWhenUIReady()
        initializeApplication();
    }

    @Override
    public boolean closing() {
        // Called when application is shutting down
        // Return false to cancel shutdown
        return cleanupApplication();
    }

    private void initializeApplication() {
        // Initialize services
        System.out.println("ChatBeans starting up...");

        // Open default windows
        openDefaultWindows();

        // Check for API key configuration
        checkConfiguration();
    }

    private void openDefaultWindows() {
        // Open the chat window by default
        // TopComponents will auto-open based on their settings in @TopComponent.Registration
        // No additional code needed here
    }

    private void checkConfiguration() {
        // Check if API key is configured
        // If not, show configuration wizard
    }

    private boolean cleanupApplication() {
        // Save state
        // Close connections
        // Cleanup resources

        System.out.println("ChatBeans shutting down...");
        return true;  // Allow shutdown
    }
}
```

Register it in `src/main/resources/META-INF/services/org.openide.modules.ModuleInstall`:

```
com.chatbeans.lifecycle.ChatBeansLifecycleManager
```

## Menu Structure

Let's create a clean, purpose-built menu structure:

```java
package com.chatbeans.menu;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import org.openide.awt.*;
import org.openide.util.NbBundle;

// File Menu - Keep minimal
@ActionID(category = "File", id = "com.chatbeans.menu.NewConversationAction")
@ActionRegistration(displayName = "#CTL_NewConversationAction")
@ActionReference(path = "Menu/File", position = 100)
@NbBundle.Messages("CTL_NewConversationAction=New Conversation")
public final class NewConversationAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        // Create new conversation
    }
}

// Chat Menu - Our custom menu
@ActionID(category = "Chat", id = "com.chatbeans.menu.SendMessageAction")
@ActionRegistration(displayName = "#CTL_SendMessageAction")
@ActionReference(path = "Menu/Chat", position = 100)
@NbBundle.Messages("CTL_SendMessageAction=Send Message")
public final class SendMessageAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        // Focus chat input
    }
}

// Code Menu - Code-related actions
@ActionID(category = "Code", id = "com.chatbeans.menu.ExplainCodeAction")
@ActionRegistration(displayName = "#CTL_ExplainCodeAction")
@ActionReference(path = "Menu/Code", position = 100)
@NbBundle.Messages("CTL_ExplainCodeAction=Explain Selected Code")
public final class ExplainCodeAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        // Explain selected code
    }
}

// Tools Menu - Settings, etc.
@ActionID(category = "Tools", id = "com.chatbeans.menu.SettingsAction")
@ActionRegistration(displayName = "#CTL_SettingsAction")
@ActionReference(path = "Menu/Tools", position = 100)
@NbBundle.Messages("CTL_SettingsAction=ChatBeans Settings")
public final class SettingsAction implements ActionListener {
    @Override
    public void actionPerformed(ActionEvent e) {
        // Open settings
    }
}
```

Define menu structure in `layer.xml`:

```xml
<folder name="Menu">
    <folder name="File">
        <file name="com-chatbeans-menu-NewConversationAction.shadow">
            <attr name="originalFile" stringvalue="Actions/File/com-chatbeans-menu-NewConversationAction.instance"/>
            <attr name="position" intvalue="100"/>
        </file>
    </folder>

    <folder name="Chat">
        <attr name="displayName" bundlevalue="com.chatbeans.menu.Bundle#Menu/Chat"/>
        <attr name="position" intvalue="200"/>
        <file name="com-chatbeans-menu-SendMessageAction.shadow">
            <attr name="originalFile" stringvalue="Actions/Chat/com-chatbeans-menu-SendMessageAction.instance"/>
        </file>
    </folder>

    <folder name="Code">
        <attr name="displayName" bundlevalue="com.chatbeans.menu.Bundle#Menu/Code"/>
        <attr name="position" intvalue="300"/>
        <file name="com-chatbeans-menu-ExplainCodeAction.shadow">
            <attr name="originalFile" stringvalue="Actions/Code/com-chatbeans-menu-ExplainCodeAction.instance"/>
        </file>
    </folder>

    <!-- Hide menus we don't need -->
    <folder name="Window">
        <attr name="hidden" boolvalue="true"/>
    </folder>

    <folder name="Team">
        <attr name="hidden" boolvalue="true"/>
    </folder>

    <folder name="Profile">
        <attr name="hidden" boolvalue="true"/>
    </folder>
</folder>
```

## Toolbar

Create a custom toolbar with ChatBeans actions:

```java
package com.chatbeans.toolbar;

import java.awt.event.ActionEvent;
import javax.swing.AbstractAction;
import org.openide.awt.*;
import org.openide.util.*;

@ActionID(category = "Chat", id = "com.chatbeans.toolbar.NewChatAction")
@ActionRegistration(
    displayName = "#CTL_NewChatAction",
    iconBase = "com/chatbeans/resources/new-chat.png"
)
@ActionReference(path = "Toolbars/Chat", position = 100)
@NbBundle.Messages("CTL_NewChatAction=New Chat")
public final class NewChatAction extends AbstractAction {

    public NewChatAction() {
        putValue(NAME, Bundle.CTL_NewChatAction());
        putValue(SMALL_ICON, ImageUtilities.loadImageIcon(
            "com/chatbeans/resources/new-chat.png", false));
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // Create new chat
    }
}
```

## Icons and Resources

Create icons for your application:

```
src/main/resources/com/chatbeans/resources/
├── chatbeans-icon-16.png       # 16x16 icon
├── chatbeans-icon-32.png       # 32x32 icon
├── chatbeans-icon-48.png       # 48x48 icon
├── new-chat.png                # Toolbar icon
├── send-message.png            # Send button icon
├── clear-chat.png              # Clear chat icon
└── settings.png                # Settings icon
```

Load icons in code:

```java
public class ChatBeansIcons {

    private static final String BASE_PATH = "com/chatbeans/resources/";

    public static ImageIcon getApplicationIcon() {
        return ImageUtilities.loadImageIcon(BASE_PATH + "chatbeans-icon-48.png", false);
    }

    public static ImageIcon getNewChatIcon() {
        return ImageUtilities.loadImageIcon(BASE_PATH + "new-chat.png", false);
    }

    public static ImageIcon getSendMessageIcon() {
        return ImageUtilities.loadImageIcon(BASE_PATH + "send-message.png", false);
    }
}
```

## Building and Running

Now let's build and run our application!

```bash
# Build everything
mvn clean install

# Run the application
cd application
mvn nbm:run-platform
```

If everything is set up correctly, you should see:
1. Custom splash screen
2. "ChatBeans" in the title bar
3. Your custom menus
4. Your toolbar

## Configuration Files

Create default configuration:

```properties
# application/src/main/resources/com/chatbeans/config/default.properties
app.name=ChatBeans
app.version=1.0.0-SNAPSHOT
app.author=Your Name

# Default settings
chatgpt.model=gpt-3.5-turbo
chatgpt.temperature=0.7
chatgpt.max_tokens=2000

# UI settings
ui.theme=light
ui.font.size=12
```

Load configuration:

```java
package com.chatbeans.config;

import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;
import java.util.logging.Level;
import java.util.logging.Logger;

public class AppConfig {

    private static final Logger LOG = Logger.getLogger(AppConfig.class.getName());
    private static final Properties props = new Properties();

    static {
        try (InputStream in = AppConfig.class.getResourceAsStream(
                "/com/chatbeans/config/default.properties")) {
            if (in != null) {
                props.load(in);
            } else {
                LOG.log(Level.WARNING, "Configuration file not found, using defaults");
            }
        } catch (IOException e) {
            // Log warning and continue with empty properties
            // Application will use default values from get() methods
            LOG.log(Level.WARNING, "Failed to load configuration, using defaults", e);
        }
    }

    public static String get(String key) {
        return props.getProperty(key);
    }

    public static String get(String key, String defaultValue) {
        return props.getProperty(key, defaultValue);
    }

    public static int getInt(String key, int defaultValue) {
        String value = props.getProperty(key);
        return value != null ? Integer.parseInt(value) : defaultValue;
    }
}
```

## Summary

We've built the foundation of ChatBeans!

✅ **Project Structure**: Multi-module Maven project
✅ **Application Branding**: Custom splash, title, about dialog
✅ **Main Window**: Layout configured
✅ **Menus**: Custom menu structure
✅ **Toolbar**: Action buttons
✅ **Icons**: Application resources
✅ **Lifecycle**: Startup/shutdown handling
✅ **Configuration**: Default settings

The skeleton is complete. In the next chapter, we'll add the brain—ChatGPT integration!

## Up Next

In **Chapter 43: Understanding ChatGPT APIs**, we'll dive deep into the OpenAI API, learn how to send requests, handle responses, and manage conversations effectively.
