# Chapter 47: Packaging and Distribution

> "If a tree falls in a forest and no one is around to hear it, does it make a sound? If you build an amazing app and no one can install it, does it matter?" — Software Developer Proverb

We've built ChatBeans—a fully-functional, polished, AI-powered coding assistant. But right now, it only runs on your development machine. In this chapter, we'll package ChatBeans for distribution so developers around the world can download, install, and use it.

Think of this chapter as wrapping a beautiful gift. The gift (ChatBeans) is amazing, but presentation matters! We'll create installers for Windows, macOS, and Linux, set up automatic updates, and prepare for launch.

We'll cover:
- Building distributable packages
- Creating platform-specific installers
- Code signing for trust
- Auto-update configuration
- Release preparation
- Distribution channels
- Marketing materials

Let's ship ChatBeans to the world!

## Building the Distribution

### Configure the Build

Update `application/pom.xml` for release builds:

```xml
<project>
    <!-- ... existing config ... -->

    <properties>
        <app.name>ChatBeans</app.name>
        <app.version>1.0.0</app.version>
        <app.title>${app.name} ${app.version}</app.title>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.netbeans.utilities</groupId>
                <artifactId>nbm-maven-plugin</artifactId>
                <version>4.8</version>
                <configuration>
                    <brandingToken>chatbeans</brandingToken>
                    <cluster>chatbeans</cluster>

                    <!-- Application metadata -->
                    <additionalArguments>
                        <additionalArgument>--branding</additionalArgument>
                        <additionalArgument>${project.basedir}/src/main/nbm-branding</additionalArgument>
                    </additionalArguments>

                    <!-- JVM arguments for better performance -->
                    <etcConfFile>${project.basedir}/src/main/resources/chatbeans.conf</etcConfFile>
                </configuration>
            </plugin>

            <!-- Package as executable -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>nbm-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <id>build-installers</id>
                        <phase>package</phase>
                        <goals>
                            <goal>build-installers</goal>
                        </goals>
                        <configuration>
                            <installerLicenseFile>${project.basedir}/LICENSE</installerLicenseFile>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### JVM Configuration

Create `chatbeans.conf` to optimize JVM settings:

```conf
# ChatBeans Configuration

# JVM memory settings
default_options="--branding chatbeans -J-Xms128m -J-Xmx1024m -J-XX:+UseG1GC"

# Enable better font rendering on Linux
default_options="${default_options} -J-Dawt.useSystemAAFontSettings=lcd -J-Dswing.aatext=true"

# macOS-specific settings
default_mac_options="-J-Xdock:name=ChatBeans -J-Xdock:icon=chatbeans.icns"

# Better splash screen
default_options="${default_options} -J-Dsplash.image=splash.gif"

# Disable usage statistics (user privacy)
default_options="${default_options} -J-Dnetbeans.logger.console=false"

# Application name and version
default_options="${default_options} -J-Dnetbeans.productversion=1.0.0"
```

## Building Installers

### Universal ZIP Distribution

Build a universal ZIP that works on all platforms:

```bash
# Build the application
cd application
mvn clean package

# The result is in target/chatbeans/
# Create a ZIP
cd target
zip -r chatbeans-1.0.0.zip chatbeans/
```

### Windows Installer (EXE)

Use Launch4j or jpackage for Windows:

```xml
<!-- Add to application/pom.xml -->
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>exec-maven-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <execution>
            <id>create-windows-installer</id>
            <phase>package</phase>
            <goals>
                <goal>exec</goal>
            </goals>
            <configuration>
                <executable>jpackage</executable>
                <arguments>
                    <argument>--type</argument>
                    <argument>exe</argument>
                    <argument>--name</argument>
                    <argument>ChatBeans</argument>
                    <argument>--app-version</argument>
                    <argument>1.0.0</argument>
                    <argument>--description</argument>
                    <argument>AI-powered coding assistant</argument>
                    <argument>--vendor</argument>
                    <argument>Your Name</argument>
                    <argument>--icon</argument>
                    <argument>src/main/resources/chatbeans.ico</argument>
                    <argument>--input</argument>
                    <argument>target/chatbeans</argument>
                    <argument>--dest</argument>
                    <argument>target/installer</argument>
                    <argument>--win-menu</argument>
                    <argument>--win-shortcut</argument>
                </arguments>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Build the Windows installer:

```bash
mvn clean package
# Result: target/installer/ChatBeans-1.0.0.exe
```

### macOS DMG

Create a macOS disk image:

```bash
# Use jpackage for macOS
jpackage \
    --type dmg \
    --name ChatBeans \
    --app-version 1.0.0 \
    --description "AI-powered coding assistant" \
    --vendor "Your Name" \
    --icon src/main/resources/chatbeans.icns \
    --input target/chatbeans \
    --dest target/installer \
    --mac-package-identifier com.chatbeans.app \
    --mac-package-name ChatBeans
```

Result: `ChatBeans-1.0.0.dmg`

### Linux Packages

Create DEB and RPM packages:

```bash
# DEB for Debian/Ubuntu
jpackage \
    --type deb \
    --name chatbeans \
    --app-version 1.0.0 \
    --description "AI-powered coding assistant" \
    --vendor "Your Name" \
    --icon src/main/resources/chatbeans.png \
    --input target/chatbeans \
    --dest target/installer \
    --linux-package-name chatbeans \
    --linux-deb-maintainer "you@example.com" \
    --linux-menu-group "Development" \
    --linux-shortcut

# RPM for Red Hat/Fedora
jpackage \
    --type rpm \
    --name chatbeans \
    --app-version 1.0.0 \
    --description "AI-powered coding assistant" \
    --vendor "Your Name" \
    --icon src/main/resources/chatbeans.png \
    --input target/chatbeans \
    --dest target/installer \
    --linux-package-name chatbeans \
    --linux-rpm-license-type "Apache-2.0" \
    --linux-menu-group "Development" \
    --linux-shortcut
```

## Code Signing

### Windows Code Signing

Sign the Windows installer:

```bash
# Using signtool (requires code signing certificate)
signtool sign /f your-certificate.pfx /p password /t http://timestamp.digicert.com ChatBeans-1.0.0.exe
```

### macOS Code Signing

Sign the macOS application:

```bash
# Sign the app
codesign --deep --force --verify --verbose --sign "Developer ID Application: Your Name" ChatBeans.app

# Verify
codesign --verify --verbose ChatBeans.app

# Notarize (submit to Apple)
xcrun notarytool submit ChatBeans-1.0.0.dmg \
    --apple-id your@email.com \
    --password your-app-specific-password \
    --team-id TEAM_ID \
    --wait

# Staple notarization ticket
xcrun stapler staple ChatBeans-1.0.0.dmg
```

## Auto-Update Configuration

### Update Center Setup

Create an update center for automatic updates:

```xml
<!-- updates.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE module_updates PUBLIC "-//NetBeans//DTD Autoupdate Catalog 2.8//EN"
    "https://netbeans.org/dtds/autoupdate-catalog-2_8.dtd">

<module_updates timestamp="20250121120000">

    <module codenamebase="com.chatbeans.app"
            distribution="https://releases.chatbeans.com/chatbeans-1.0.0.zip"
            downloadsize="52428800"
            homepage="https://chatbeans.com"
            license="Apache-2.0"
            moduleauthor="Your Name"
            needsrestart="true"
            releasedate="2025-01-21">

        <manifest
            OpenIDE-Module="com.chatbeans.app"
            OpenIDE-Module-Name="ChatBeans"
            OpenIDE-Module-Specification-Version="1.0.0"
            OpenIDE-Module-Implementation-Version="1.0.0-20250121"
            OpenIDE-Module-Long-Description="AI-powered coding assistant built on NetBeans Platform"
            OpenIDE-Module-Short-Description="AI coding assistant"/>

        <l10n langcode="en"
              module_spec_version="1.0.0"
              OpenIDE-Module-Long-Description="AI-powered coding assistant that integrates ChatGPT for code generation, explanation, and refactoring."
              OpenIDE-Module-Name="ChatBeans"/>

    </module>

</module_updates>
```

### Configure Auto-Update in Application

Add update center URL to your application:

```java
package com.chatbeans.update;

import org.openide.modules.ModuleInstall;

public class UpdateCenterInstaller extends ModuleInstall {

    @Override
    public void restored() {
        // Register update center
        UpdateCenterManager.registerUpdateCenter(
            "ChatBeans Updates",
            "https://releases.chatbeans.com/updates.xml"
        );
    }
}
```

Or via `layer.xml`:

```xml
<folder name="Services">
    <folder name="AutoupdateType">
        <file name="chatbeans_update_center.instance">
            <attr name="displayName" stringvalue="ChatBeans Updates"/>
            <attr name="enabled" boolvalue="true"/>
            <attr name="url" stringvalue="https://releases.chatbeans.com/updates.xml"/>
        </file>
    </folder>
</folder>
```

## Release Preparation

### Version Checklist

Before releasing:

- [ ] Update version in all `pom.xml` files
- [ ] Update version in branding
- [ ] Update CHANGELOG.md
- [ ] Review and update README.md
- [ ] Check all dependencies are up to date
- [ ] Run full test suite
- [ ] Test on all target platforms
- [ ] Update screenshots
- [ ] Review license compliance
- [ ] Prepare release notes

### CHANGELOG.md

```markdown
# Changelog

All notable changes to ChatBeans will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-01-21

### Added
- Initial release
- Chat interface with ChatGPT integration
- Code generation with auto-insertion
- Code explanation
- Refactoring suggestions
- Code quality analysis
- Conversation history and search
- Usage and cost tracking
- Support for GPT-3.5-Turbo, GPT-4, and GPT-4-Turbo
- Streaming responses
- Response caching
- Keyboard shortcuts
- Dark/light theme support

### Security
- Encrypted API key storage
- HTTPS-only API communication

## [Unreleased]

### Planned
- Team collaboration features
- Local model support
- More programming languages
- Plugin marketplace
```

### Release Notes

Create release notes for users:

```markdown
# ChatBeans 1.0.0 - Release Notes

We're excited to announce the first public release of ChatBeans!

## What is ChatBeans?

ChatBeans is an AI-powered coding assistant that integrates ChatGPT directly into your development environment. Get instant help with:

- **Code Generation**: Describe what you need, get working code
- **Code Explanation**: Understand complex code instantly
- **Refactoring**: Get smart suggestions to improve your code
- **Code Review**: Automated quality analysis
- **Learning**: Ask questions and learn as you code

## Highlights

### 🚀 Fast and Responsive
- Streaming responses for real-time feedback
- Intelligent caching to save costs
- Optimized for performance

### 💰 Cost Tracking
- Monitor API usage and costs
- Set spending limits
- Detailed analytics dashboard

### 🎨 Beautiful UI
- Clean, modern interface
- Syntax highlighting for all major languages
- Dark and light themes

### ⚡ Keyboard-Driven
- Comprehensive keyboard shortcuts
- Fast workflow without touching the mouse

## Installation

### Windows
Download `ChatBeans-1.0.0.exe` and run the installer.

### macOS
Download `ChatBeans-1.0.0.dmg`, open it, and drag ChatBeans to Applications.

### Linux
**Debian/Ubuntu**: `sudo dpkg -i chatbeans_1.0.0_amd64.deb`
**Fedora/RHEL**: `sudo rpm -i chatbeans-1.0.0.x86_64.rpm`

## Getting Started

1. Get an OpenAI API key from https://platform.openai.com/api-keys
2. Open ChatBeans
3. Go to **Tools > Options > ChatBeans**
4. Enter your API key
5. Start chatting!

## System Requirements

- **OS**: Windows 10+, macOS 11+, or Linux (Ubuntu 20.04+, Fedora 35+)
- **Java**: JDK 17 or later (bundled with installers)
- **Memory**: 512 MB RAM minimum, 1 GB recommended
- **Internet**: Required for ChatGPT API

## Support

- **Documentation**: https://docs.chatbeans.com
- **GitHub**: https://github.com/yourname/chatbeans
- **Issues**: https://github.com/yourname/chatbeans/issues
- **Discord**: https://discord.gg/chatbeans

## License

ChatBeans is released under the Apache License 2.0.

Enjoy building with AI!
```

## Distribution Channels

### GitHub Releases

Create a GitHub release:

```bash
# Tag the release
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# Create release using gh CLI
gh release create v1.0.0 \
    ChatBeans-1.0.0.exe \
    ChatBeans-1.0.0.dmg \
    chatbeans_1.0.0_amd64.deb \
    chatbeans-1.0.0.x86_64.rpm \
    chatbeans-1.0.0.zip \
    --title "ChatBeans 1.0.0" \
    --notes-file RELEASE_NOTES.md
```

### Website

Create a landing page:

```html
<!DOCTYPE html>
<html>
<head>
    <title>ChatBeans - AI Coding Assistant</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            margin: 0;
            padding: 0;
        }
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 100px 20px;
        }
        .hero h1 {
            font-size: 48px;
            margin: 0 0 20px 0;
        }
        .download-buttons {
            margin-top: 40px;
        }
        .btn {
            display: inline-block;
            padding: 15px 30px;
            margin: 10px;
            background: white;
            color: #667eea;
            text-decoration: none;
            border-radius: 5px;
            font-weight: bold;
        }
        .features {
            max-width: 1200px;
            margin: 60px auto;
            padding: 0 20px;
        }
        .feature {
            margin: 40px 0;
        }
    </style>
</head>
<body>
    <div class="hero">
        <h1>ChatBeans</h1>
        <p>AI-Powered Coding Assistant</p>

        <div class="download-buttons">
            <a href="/downloads/ChatBeans-1.0.0.exe" class="btn">
                Download for Windows
            </a>
            <a href="/downloads/ChatBeans-1.0.0.dmg" class="btn">
                Download for macOS
            </a>
            <a href="/downloads/chatbeans_1.0.0_amd64.deb" class="btn">
                Download for Linux
            </a>
        </div>
    </div>

    <div class="features">
        <div class="feature">
            <h2>Generate Code Instantly</h2>
            <p>Describe what you need, get working code in seconds.</p>
        </div>

        <div class="feature">
            <h2>Understand Complex Code</h2>
            <p>Select any code and get clear explanations.</p>
        </div>

        <div class="feature">
            <h2>Improve Code Quality</h2>
            <p>Get refactoring suggestions and code reviews.</p>
        </div>
    </div>
</body>
</html>
```

### Social Media Announcement

Prepare announcement posts:

**Twitter/X:**
```
🚀 Excited to announce ChatBeans 1.0!

An AI-powered coding assistant that brings ChatGPT directly into your development workflow.

✨ Code generation
📚 Code explanation
🔧 Refactoring suggestions
📊 Cost tracking

Download: https://chatbeans.com

#AI #Coding #OpenAI #ChatGPT
```

**LinkedIn:**
```
I'm thrilled to announce the release of ChatBeans 1.0!

ChatBeans is an AI-powered coding assistant built on the NetBeans Platform that integrates ChatGPT to help developers code faster and smarter.

Key features:
• Generate code from natural language descriptions
• Get instant explanations of complex code
• Receive smart refactoring suggestions
• Track API usage and costs
• Support for GPT-3.5 and GPT-4

After months of development, I'm excited to share this tool with the developer community. Give it a try and let me know what you think!

Download: https://chatbeans.com
GitHub: https://github.com/yourname/chatbeans

#SoftwareDevelopment #AI #OpenAI #ChatGPT #NetBeans
```

## Summary

We've prepared ChatBeans for release!

✅ **Build Configuration**: Optimized for distribution
✅ **Platform Installers**: Windows EXE, macOS DMG, Linux DEB/RPM
✅ **Code Signing**: Trusted by operating systems
✅ **Auto-Updates**: Users get updates automatically
✅ **Release Materials**: Changelog, release notes, documentation
✅ **Distribution**: GitHub releases, website, social media

ChatBeans is ready to ship! One final chapter remains!

## Up Next

In **Chapter 48: Conclusion and Next Steps**, we'll wrap up our journey, reflect on what we've learned, and explore where to go from here!
