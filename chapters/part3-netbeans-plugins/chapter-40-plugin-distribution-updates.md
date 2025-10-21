# Chapter 40: Plugin Distribution and Updates

> "Release early, release often, and listen to your users." — Eric S. Raymond

Welcome to the final chapter of Part III! You've built amazing NetBeans plugins—you've mastered the Platform, created editor integrations, debugger extensions, VCS tools, and tested everything thoroughly. But what good is a plugin if it stays on your machine?

In this chapter, we're going to learn how to share your plugins with the world! We'll explore how to package plugins, distribute them through update centers, set up automatic updates, and make your users' lives easier. Think of it as the graduation ceremony for your plugin—time to send it out into the world!

We'll cover:
- Building and packaging plugins
- Creating NBM (NetBeans Module) files
- Setting up update centers
- Plugin signing and security
- Versioning and dependencies
- Automatic updates
- Publishing to NetBeans Plugin Portal
- A complete distribution workflow

Let's ship it!

## Understanding NetBeans Module Distribution

NetBeans plugins are distributed as **NBM files** (NetBeans Module files). These are special ZIP archives that contain your compiled code, resources, metadata, and installation instructions.

### The NBM Structure

```
my-plugin.nbm
├── META-INF/
│   └── MANIFEST.MF                 # Module manifest
├── netbeans/
│   └── modules/
│       ├── com-example-plugin.jar  # Your module JAR
│       └── locale/                 # Localization bundles
├── Info/
│   └── info.xml                    # Module metadata
└── signatures/                     # Digital signatures (optional)
```

The NBM file contains everything needed to install your plugin into any NetBeans installation.

## Building Your Plugin

First, let's make sure your `pom.xml` is configured correctly for distribution:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>todo-plugin</artifactId>
    <version>1.0.0</version>
    <packaging>nbm</packaging>

    <name>TODO Plugin</name>
    <description>Advanced TODO tracking for NetBeans</description>
    <url>https://github.com/yourname/todo-plugin</url>

    <licenses>
        <license>
            <name>Apache License 2.0</name>
            <url>https://www.apache.org/licenses/LICENSE-2.0</url>
        </license>
    </licenses>

    <developers>
        <developer>
            <id>yourname</id>
            <name>Your Name</name>
            <email>you@example.com</email>
        </developer>
    </developers>

    <properties>
        <netbeans.version>22</netbeans.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- Your dependencies here -->
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.netbeans.utilities</groupId>
                <artifactId>nbm-maven-plugin</artifactId>
                <version>4.8</version>
                <extensions>true</extensions>
                <configuration>
                    <moduleType>normal</moduleType>
                    <licenseName>Apache License 2.0</licenseName>
                    <licenseFile>LICENSE</licenseFile>
                    <requiresRestart>false</requiresRestart>
                    <keystore>keystore/my-keystore.jks</keystore>
                    <keystorealias>my-plugin</keystorealias>
                    <keystorepassword>${keystore.password}</keystorepassword>
                    <author>Your Name</author>
                    <homePageUrl>https://github.com/yourname/todo-plugin</homePageUrl>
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
        </plugins>
    </build>
</project>
```

### Building the NBM

To build your plugin:

```bash
# Clean and build
mvn clean package

# The NBM file will be in target/
ls target/*.nbm

# Example output: target/todo-plugin-1.0.0.nbm
```

That's it! You now have a distributable NBM file.

## Module Metadata

The `src/main/nbm/manifest.mf` file contains important metadata:

```properties
Manifest-Version: 1.0
OpenIDE-Module: com.example.todo
OpenIDE-Module-Name: TODO Plugin
OpenIDE-Module-Display-Category: Tools
OpenIDE-Module-Specification-Version: 1.0.0
OpenIDE-Module-Implementation-Version: 1.0.0-20250121
OpenIDE-Module-Long-Description: A comprehensive TODO tracking plugin for NetBeans.
    Features include: syntax highlighting for TODO comments, TODO window with filtering,
    Git integration, and much more.
OpenIDE-Module-Short-Description: Advanced TODO tracking
OpenIDE-Module-Module-Dependencies:
    org.netbeans.modules.editor > 1.0,
    org.netbeans.modules.projectapi > 1.0,
    org.openide.filesystems > 9.0,
    org.openide.util.lookup > 8.0
OpenIDE-Module-Requires: org.openide.modules.ModuleFormat1
OpenIDE-Module-Recommends: org.netbeans.modules.git
```

Key fields:
- **OpenIDE-Module**: Unique module identifier (code name base)
- **OpenIDE-Module-Specification-Version**: Public version number (major.minor.patch)
- **OpenIDE-Module-Implementation-Version**: Build-specific version
- **OpenIDE-Module-Module-Dependencies**: Required modules
- **OpenIDE-Module-Recommends**: Optional modules that enhance functionality

## Versioning Strategy

Use semantic versioning (SemVer) for your plugins:

```
MAJOR.MINOR.PATCH

MAJOR: Incompatible API changes
MINOR: New features, backwards-compatible
PATCH: Bug fixes, backwards-compatible
```

Examples:
- `1.0.0` - Initial release
- `1.1.0` - Added new features
- `1.1.1` - Fixed bugs
- `2.0.0` - Breaking changes

Update the version in `pom.xml`:

```xml
<version>1.1.0</version>
```

And in your manifest:

```properties
OpenIDE-Module-Specification-Version: 1.1.0
OpenIDE-Module-Implementation-Version: 1.1.0-${build.timestamp}
```

## Setting Up an Update Center

An update center is a server that hosts your plugin and provides automatic updates. Let's create one!

### Creating the Update Center Descriptor

Create `updates.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE module_updates PUBLIC "-//NetBeans//DTD Autoupdate Catalog 2.8//EN"
    "https://netbeans.org/dtds/autoupdate-catalog-2_8.dtd">

<module_updates timestamp="20250121120000">

    <module codenamebase="com.example.todo"
            distribution="https://yoursite.com/plugins/todo-plugin-1.0.0.nbm"
            downloadsize="524288"
            homepage="https://github.com/yourname/todo-plugin"
            license="Apache-2.0"
            moduleauthor="Your Name"
            needsrestart="false"
            releasedate="2025-01-21">

        <manifest
            OpenIDE-Module="com.example.todo"
            OpenIDE-Module-Name="TODO Plugin"
            OpenIDE-Module-Specification-Version="1.0.0"
            OpenIDE-Module-Implementation-Version="1.0.0-20250121"
            OpenIDE-Module-Module-Dependencies="org.netbeans.modules.editor &gt; 1.0, org.openide.filesystems &gt; 9.0"
            OpenIDE-Module-Display-Category="Tools"
            OpenIDE-Module-Long-Description="Advanced TODO tracking plugin for NetBeans..."
            OpenIDE-Module-Short-Description="Advanced TODO tracking"/>

        <l10n langcode="en"
              module_spec_version="1.0.0"
              OpenIDE-Module-Long-Description="Advanced TODO tracking plugin for NetBeans..."
              OpenIDE-Module-Name="TODO Plugin"/>

    </module>

    <!-- More modules can be listed here -->

</module_updates>
```

### Generating updates.xml Automatically

You can generate this file automatically:

```java
package com.example.distribution;

import java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;
import org.w3c.dom.*;
import javax.xml.parsers.*;
import javax.xml.transform.*;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;

public class UpdateCenterGenerator {

    public static void main(String[] args) throws Exception {
        Path pluginDir = Paths.get("target");
        Path outputFile = Paths.get("updates.xml");

        generateUpdateDescriptor(pluginDir, outputFile, "https://yoursite.com/plugins/");
    }

    public static void generateUpdateDescriptor(Path pluginDir, Path output, String baseUrl)
            throws Exception {

        DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
        DocumentBuilder builder = factory.newDocumentBuilder();
        Document doc = builder.newDocument();

        // Root element
        Element root = doc.createElement("module_updates");
        root.setAttribute("timestamp", getCurrentTimestamp());
        doc.appendChild(root);

        // Find all NBM files
        try (var stream = Files.walk(pluginDir, 1)) {
            stream.filter(p -> p.toString().endsWith(".nbm"))
                  .forEach(nbmFile -> {
                      try {
                          addModule(doc, root, nbmFile, baseUrl);
                      } catch (Exception e) {
                          throw new RuntimeException(e);
                      }
                  });
        }

        // Write to file
        TransformerFactory transformerFactory = TransformerFactory.newInstance();
        Transformer transformer = transformerFactory.newTransformer();
        transformer.setOutputProperty(OutputKeys.INDENT, "yes");
        transformer.setOutputProperty("{http://xml.apache.org/xslt}indent-amount", "4");

        DOMSource source = new DOMSource(doc);
        StreamResult result = new StreamResult(output.toFile());
        transformer.transform(source, result);

        System.out.println("Generated: " + output);
    }

    private static void addModule(Document doc, Element root, Path nbmFile, String baseUrl)
            throws Exception {

        String fileName = nbmFile.getFileName().toString();
        long fileSize = Files.size(nbmFile);
        String url = baseUrl + fileName;

        // Parse NBM to extract metadata
        Map<String, String> metadata = extractMetadata(nbmFile);

        Element module = doc.createElement("module");
        module.setAttribute("codenamebase", metadata.get("codenamebase"));
        module.setAttribute("distribution", url);
        module.setAttribute("downloadsize", String.valueOf(fileSize));
        module.setAttribute("homepage", metadata.getOrDefault("homepage", ""));
        module.setAttribute("license", metadata.getOrDefault("license", ""));
        module.setAttribute("moduleauthor", metadata.getOrDefault("author", ""));
        module.setAttribute("needsrestart", "false");
        module.setAttribute("releasedate", getCurrentDate());

        // Add manifest element
        Element manifest = doc.createElement("manifest");
        manifest.setAttribute("OpenIDE-Module", metadata.get("codenamebase"));
        manifest.setAttribute("OpenIDE-Module-Name", metadata.get("name"));
        manifest.setAttribute("OpenIDE-Module-Specification-Version", metadata.get("version"));
        manifest.setAttribute("OpenIDE-Module-Display-Category", "Tools");

        module.appendChild(manifest);
        root.appendChild(module);
    }

    private static Map<String, String> extractMetadata(Path nbmFile) throws Exception {
        Map<String, String> metadata = new HashMap<>();

        // Read NBM file (it's a ZIP)
        try (var zipFs = FileSystems.newFileSystem(nbmFile, (ClassLoader) null)) {
            Path infoXml = zipFs.getPath("Info/info.xml");

            if (Files.exists(infoXml)) {
                // Parse info.xml
                DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
                DocumentBuilder builder = factory.newDocumentBuilder();
                Document doc = builder.parse(Files.newInputStream(infoXml));

                // Extract metadata from XML
                metadata.put("codenamebase", getTextContent(doc, "codenamebase"));
                metadata.put("name", getTextContent(doc, "name"));
                metadata.put("version", getTextContent(doc, "version"));
                metadata.put("author", getTextContent(doc, "author"));
                metadata.put("homepage", getTextContent(doc, "homepage"));
                metadata.put("license", getTextContent(doc, "license"));
            }
        }

        return metadata;
    }

    private static String getTextContent(Document doc, String tagName) {
        NodeList nodes = doc.getElementsByTagName(tagName);
        if (nodes.getLength() > 0) {
            return nodes.item(0).getTextContent();
        }
        return "";
    }

    private static String getCurrentTimestamp() {
        return LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHHmmss"));
    }

    private static String getCurrentDate() {
        return LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd"));
    }
}
```

Run this to generate `updates.xml` automatically from your NBM files!

## Hosting Your Update Center

You can host your update center anywhere—GitHub Pages, your own server, cloud storage:

### Option 1: GitHub Pages

```bash
# Create gh-pages branch
git checkout --orphan gh-pages

# Add files
cp target/*.nbm .
cp updates.xml .
git add *.nbm updates.xml
git commit -m "Update plugin"

# Push
git push origin gh-pages
```

Your update center URL: `https://yourusername.github.io/yourrepo/updates.xml`

### Option 2: Simple HTTP Server

```python
# serve.py
from http.server import HTTPServer, SimpleHTTPRequestHandler
import sys

class CORSRequestHandler(SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header('Access-Control-Allow-Origin', '*')
        SimpleHTTPRequestHandler.end_headers(self)

if __name__ == '__main__':
    port = int(sys.argv[1]) if len(sys.argv) > 1 else 8000
    HTTPServer(('', port), CORSRequestHandler).serve_forever()
```

```bash
# Run server
python serve.py 8000

# Your update center: http://localhost:8000/updates.xml
```

### Option 3: Nginx Configuration

```nginx
server {
    listen 80;
    server_name plugins.yoursite.com;

    root /var/www/plugins;

    location / {
        autoindex on;
        add_header Access-Control-Allow-Origin *;
    }

    location ~ \.nbm$ {
        add_header Content-Type application/x-nbm;
        add_header Content-Disposition attachment;
    }

    location /updates.xml {
        add_header Content-Type application/xml;
    }
}
```

## Adding Your Update Center to NetBeans

Users add your update center in NetBeans:

1. **Tools > Plugins**
2. **Settings tab**
3. **Add button**
4. Enter details:
   - **Name**: Your Plugin Repository
   - **URL**: https://yoursite.com/updates.xml
5. **OK**

Now your plugins appear in the **Available Plugins** tab!

##Plugin Signing

Signed plugins are trusted and don't show security warnings. Let's create a signing keystore:

```bash
# Generate keystore
keytool -genkeypair \
    -alias my-plugin \
    -keyalg RSA \
    -keysize 2048 \
    -validity 3650 \
    -keystore keystore/my-keystore.jks \
    -storepass mypassword \
    -keypass mypassword \
    -dname "CN=Your Name, OU=Development, O=Your Company, L=City, ST=State, C=US"

# Verify
keytool -list -keystore keystore/my-keystore.jks -storepass mypassword
```

Configure Maven to sign your plugin:

```xml
<plugin>
    <groupId>org.apache.netbeans.utilities</groupId>
    <artifactId>nbm-maven-plugin</artifactId>
    <configuration>
        <keystore>keystore/my-keystore.jks</keystore>
        <keystorealias>my-plugin</keystorealias>
        <keystorepassword>${keystore.password}</keystorepassword>
    </configuration>
</plugin>
```

Use environment variable or Maven settings for the password:

```bash
# Build with signing
mvn clean package -Dkeystore.password=mypassword
```

Or in `~/.m2/settings.xml`:

```xml
<settings>
    <profiles>
        <profile>
            <id>signing</id>
            <properties>
                <keystore.password>mypassword</keystore.password>
            </properties>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>signing</activeProfile>
    </activeProfiles>
</settings>
```

## Publishing to NetBeans Plugin Portal

The official NetBeans Plugin Portal is at https://plugins.netbeans.apache.org/

### Preparing for Submission

1. **Create README.md** with:
   - Plugin description
   - Features list
   - Screenshots
   - Installation instructions
   - Usage guide
   - License

2. **Take Screenshots**: Show your plugin in action

3. **Write CHANGELOG.md**:
   ```markdown
   # Changelog

   ## [1.0.0] - 2025-01-21
   ### Added
   - Initial release
   - TODO window with filtering
   - Git integration
   - Syntax highlighting

   ## [1.1.0] - 2025-02-15
   ### Added
   - TODO priorities
   - Due date tracking

   ### Fixed
   - Bug with file parsing
   ```

4. **Test Thoroughly**: Install on fresh NetBeans

### Submission Process

1. Visit https://plugins.netbeans.apache.org/
2. Create an account
3. Click "Add Plugin"
4. Fill in:
   - Name
   - Description
   - Category
   - License
   - Compatible NetBeans versions
   - Homepage URL
5. Upload NBM file
6. Upload screenshots
7. Submit for review

After approval, your plugin appears in the portal and users can install it directly from NetBeans!

## Automatic Updates

When you release a new version:

1. **Increment version** in `pom.xml`:
   ```xml
   <version>1.1.0</version>
   ```

2. **Build new NBM**:
   ```bash
   mvn clean package
   ```

3. **Update `updates.xml`**:
   ```bash
   java -jar update-center-generator.jar
   ```

4. **Upload to server**:
   ```bash
   scp target/*.nbm yourserver:/var/www/plugins/
   scp updates.xml yourserver:/var/www/plugins/
   ```

NetBeans checks for updates periodically and notifies users!

## Complete Release Workflow

Here's a complete script to automate releases:

```bash
#!/bin/bash
# release.sh - Automate plugin release

set -e

VERSION=$1

if [ -z "$VERSION" ]; then
    echo "Usage: ./release.sh <version>"
    exit 1
fi

echo "Releasing version $VERSION..."

# Update version in pom.xml
mvn versions:set -DnewVersion=$VERSION

# Clean and build
mvn clean package

# Generate updates.xml
java -jar tools/update-center-generator.jar

# Create git tag
git add pom.xml
git commit -m "Release version $VERSION"
git tag -a "v$VERSION" -m "Version $VERSION"

# Upload to server
scp target/*.nbm deploy@plugins.yoursite.com:/var/www/plugins/
scp updates.xml deploy@plugins.yoursite.com:/var/www/plugins/

# Push to GitHub
git push origin master
git push origin "v$VERSION"

# Create GitHub release
gh release create "v$VERSION" \
    target/*.nbm \
    --title "Version $VERSION" \
    --notes "See CHANGELOG.md for details"

echo "Release $VERSION complete!"
echo "Users will receive update notification within 24 hours"
```

Usage:

```bash
chmod +x release.sh
./release.sh 1.1.0
```

## Beta Testing and Staged Rollouts

Create separate update centers for different audiences:

```xml
<!-- updates-beta.xml -->
<module_updates timestamp="...">
    <module codenamebase="com.example.todo"
            distribution=".../todo-plugin-1.1.0-beta.1.nbm"
            ...>
        <!-- Beta version -->
    </module>
</module_updates>

<!-- updates-stable.xml -->
<module_updates timestamp="...">
    <module codenamebase="com.example.todo"
            distribution=".../todo-plugin-1.0.0.nbm"
            ...>
        <!-- Stable version -->
    </module>
</module_updates>
```

Beta testers use `updates-beta.xml`, regular users use `updates-stable.xml`.

## Analytics and Usage Tracking

Track plugin usage (with user consent):

```java
package com.example.analytics;

import java.net.HttpURLConnection;
import java.net.URL;
import org.openide.modules.ModuleInstall;

public class UsageTracker extends ModuleInstall {

    @Override
    public void restored() {
        // Track plugin installation/startup
        sendAnalytics("plugin_started");
    }

    private void sendAnalytics(String event) {
        // Only with user consent!
        if (!hasUserConsent()) {
            return;
        }

        try {
            String pluginVersion = getPluginVersion();
            String nbVersion = System.getProperty("netbeans.productversion");

            String url = String.format(
                "https://analytics.yoursite.com/track?event=%s&plugin=%s&nb=%s",
                event, pluginVersion, nbVersion
            );

            HttpURLConnection conn = (HttpURLConnection) new URL(url).openConnection();
            conn.setRequestMethod("GET");
            conn.getResponseCode();  // Trigger request
            conn.disconnect();

        } catch (Exception e) {
            // Silently fail - don't impact user experience
        }
    }

    private boolean hasUserConsent() {
        // Check user preferences
        return NbPreferences.forModule(UsageTracker.class)
            .getBoolean("analytics.enabled", false);
    }

    private String getPluginVersion() {
        return "1.0.0";  // Get from manifest
    }
}
```

## Documentation and Support

Create comprehensive documentation:

### README.md
```markdown
# TODO Plugin for NetBeans

Advanced TODO tracking and management for NetBeans IDE.

## Features

- 🔍 Scan projects for TODO/FIXME comments
- 📋 Dedicated TODO window with filtering
- 🎨 Syntax highlighting
- 🔄 Git integration
- ⚡ Performance optimized

## Installation

### From Plugin Portal
1. Open NetBeans
2. Go to **Tools > Plugins**
3. Search for "TODO Plugin"
4. Click Install

### From Update Center
1. Go to **Tools > Plugins > Settings**
2. Add update center: `https://plugins.yoursite.com/updates.xml`
3. Install from **Available Plugins** tab

## Usage

### Opening TODO Window
**Window > TODO** or press `Ctrl+Alt+T`

### Scanning for TODOs
Right-click project → **Scan for TODOs**

### Customization
**Tools > Options > TODO Settings**

## Support

- 📚 [Documentation](https://yoursite.com/docs)
- 🐛 [Issue Tracker](https://github.com/yourname/todo-plugin/issues)
- 💬 [Discussions](https://github.com/yourname/todo-plugin/discussions)

## License

Apache License 2.0 - see LICENSE file
```

### User Guide

Create `docs/USER_GUIDE.md` with detailed instructions, screenshots, and examples.

## Common Pitfalls

### Pitfall 1: Missing Dependencies

**Problem**: Plugin works on your machine but not users'.

**Solution**: Declare all dependencies explicitly:

```xml
<dependency>
    <groupId>org.netbeans.api</groupId>
    <artifactId>org-openide-util</artifactId>
    <version>${netbeans.version}</version>
</dependency>
```

### Pitfall 2: Hardcoded Paths

**Problem**: Plugin breaks on different operating systems.

**Solution**: Use platform-independent APIs:

```java
// Bad
File config = new File("C:\\Users\\...\\config.txt");

// Good
FileObject config = FileUtil.getConfigFile("todo-plugin/config.xml");
```

### Pitfall 3: Breaking Changes

**Problem**: New version breaks user configurations.

**Solution**: Maintain backwards compatibility or provide migration:

```java
public void readSettings() {
    Preferences prefs = NbPreferences.forModule(TodoPlugin.class);

    // Try new key first
    String value = prefs.get("todo.filter", null);

    // Fall back to old key if migrating
    if (value == null) {
        value = prefs.get("filter", "");  // Old key
        if (!value.isEmpty()) {
            prefs.put("todo.filter", value);  // Migrate
            prefs.remove("filter");  // Remove old
        }
    }
}
```

### Pitfall 4: Unsigned NBM

**Problem**: Users see security warnings.

**Solution**: Always sign your plugins with a valid certificate.

## Pro Tips

### Tip 1: Semantic Versioning

Use SemVer strictly:
- Patch (1.0.1): Bug fixes only
- Minor (1.1.0): New features, backwards-compatible
- Major (2.0.0): Breaking changes

### Tip 2: Changelog in Plugin

Show changelog after updates:

```java
@OnStart
public class ChangelogDisplayer implements Runnable {

    @Override
    public void run() {
        String currentVersion = getCurrentVersion();
        String lastVersion = getLastSeenVersion();

        if (!currentVersion.equals(lastVersion)) {
            showChangelog(currentVersion);
            setLastSeenVersion(currentVersion);
        }
    }

    private void showChangelog(String version) {
        // Show changelog dialog or notification
    }
}
```

### Tip 3: Telemetry with Consent

Always ask permission first:

```java
if (isFirstRun()) {
    int result = JOptionPane.showConfirmDialog(null,
        "Help improve TODO Plugin by sending anonymous usage statistics?",
        "Usage Statistics",
        JOptionPane.YES_NO_OPTION);

    NbPreferences.forModule(TodoPlugin.class)
        .putBoolean("analytics.enabled", result == JOptionPane.YES_OPTION);
}
```

### Tip 4: Deprecation Warnings

When removing features, warn users first:

```java
@Deprecated(since = "1.5.0", forRemoval = true)
public void oldMethod() {
    Logger.getLogger(getClass().getName()).warning(
        "oldMethod() is deprecated and will be removed in 2.0.0. " +
        "Use newMethod() instead.");

    // Still works, but logged
}
```

### Tip 5: Build Badges

Add build status to README:

```markdown
![Build](https://github.com/yourname/todo-plugin/workflows/Build/badge.svg)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-Apache%202.0-green)
```

## Further Reading

- **NetBeans Plugin Portal**: https://plugins.netbeans.apache.org/
- **NBM Maven Plugin**: https://bits.netbeans.org/mavenutilities/nbm-maven-plugin/
- **Module System API**: https://bits.netbeans.org/dev/javadoc/org-openide-modules/overview-summary.html
- **Update Center Guide**: https://netbeans.apache.org/wiki/DevFaqPluginManagerUpdate

## What We've Learned

In this chapter, we've mastered plugin distribution:

1. **Building NBMs**: Creating distributable plugin packages
2. **Module Metadata**: Proper versioning and dependencies
3. **Update Centers**: Setting up automatic updates
4. **Plugin Signing**: Security and trust
5. **Publishing**: Sharing via Plugin Portal
6. **Release Workflow**: Automating the release process
7. **Documentation**: Creating user guides
8. **Best Practices**: Versioning, testing, analytics

Your plugin journey doesn't end with writing code—it ends with happy users! Good distribution practices ensure your plugins reach developers, install smoothly, and update automatically.

Remember: A great plugin that nobody can install is just a great waste of time. Ship it!

## Wrapping Up Part III

Congratulations! You've completed **Part III: NetBeans Plugins**! You've learned:

- **Plugin Development fundamentals** (Chapter 33)
- **Editor Integration** for custom languages (Chapter 34)
- **Project System Integration** (Chapter 35)
- **Code Generation and Templates** (Chapter 36)
- **Debugging and Profiling Support** (Chapter 37)
- **Version Control Integration** (Chapter 38)
- **Testing Plugins** (Chapter 39)
- **Distribution and Updates** (Chapter 40)

You now have all the skills to build, test, and distribute professional NetBeans plugins!

## Up Next

In **Part IV: NetBeans RCP + ChatGPT**, we'll bring everything together to build a complete Rich Client Platform application that integrates with ChatGPT APIs. Get ready to build something amazing!
