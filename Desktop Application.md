# Desktop Application

<cite>
**Referenced Files in This Document**
- [Program.cs](file://src/SiliconLife.Fast/Program.cs)
- [App.axaml](file://src/SiliconLife.Fast/App.axaml)
- [App.cs](file://src/SiliconLife.Fast/App.cs)
- [TrayStatusWindow.axaml](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)
- [TrayLocalizationBase.cs](file://src/SiliconLife.Fast/Tray/TrayLocalizationBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [SiliconLife.Fast.csproj.targets](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj.targets)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the desktop application layer built with Avalonia UI for cross-platform deployment (Windows, macOS, Linux). It covers the application lifecycle and startup sequence, window management, system tray integration, theme setup, localization, resource management, packaging and deployment options, performance considerations, accessibility, and internationalization. Concrete references to Program.cs and App.axaml are provided to illustrate key behaviors such as window management, theme integration, and platform-specific features.

## Project Structure
The desktop entry point is implemented in the SiliconLife.Fast project:
- Program.cs initializes Avalonia, configures logging, storage, plugins, web server, and system tray behavior.
- App.axaml defines the Avalonia application root and applies a Fluent theme with a dark theme variant.
- App.cs orchestrates framework initialization and exposes static helpers for tray icon and status window management.
- TrayStatusWindow.axaml/cs implements an Avalonia-based status popup used as the primary UI on Linux and as a status overlay on Windows/macOS.
- DefaultConfigData.cs persists configuration using SpeedyPack.
- The .csproj and .targets files configure dependencies, output, and plugin copying during build.

```mermaid
graph TB
Program["Program.cs<br/>Entry point, startup, shutdown"] --> AppCS["App.cs<br/>Avalonia bootstrap, tray helpers"]
AppAXAML["App.axaml<br/>Theme and styles"] --> AppCS
AppCS --> TrayWindow["TrayStatusWindow.axaml/cs<br/>Status window"]
Program --> Config["DefaultConfigData.cs<br/>Configuration persistence"]
Program --> WebHost["WebHost (from App.Web)<br/>Web UI server"]
Program --> PluginLoader["PluginLoader<br/>Dynamic plugin loading"]
Program --> Storage["SpeedyPack-based storage"]
Program --> Localization["LocalizationManager<br/>Language registration"]
```

**Diagram sources**
- [Program.cs:51-64](file://src/SiliconLife.Fast/Program.cs#L51-L64)
- [App.axaml:1-9](file://src/SiliconLife.Fast/App.axaml#L1-L9)
- [App.cs:30-45](file://src/SiliconLife.Fast/App.cs#L30-L45)
- [TrayStatusWindow.axaml:1-89](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml#L1-L89)
- [DefaultConfigData.cs:38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)

**Section sources**
- [Program.cs:51-64](file://src/SiliconLife.Fast/Program.cs#L51-L64)
- [App.axaml:1-9](file://src/SiliconLife.Fast/App.axaml#L1-L9)
- [App.cs:30-45](file://src/SiliconLife.Fast/App.cs#L30-L45)
- [TrayStatusWindow.axaml:1-89](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml#L1-L89)
- [DefaultConfigData.cs:38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)

## Core Components
- Avalonia Application Bootstrap
  - Program.BuildAvaloniaApp configures the app builder with platform detection, Inter font, and tracing.
  - Program.Main starts the classic desktop lifetime with explicit shutdown mode.
  - App.Initialize loads App.axaml; App.OnFrameworkInitializationCompleted triggers StartAsync.
- Startup Sequence
  - Registers localizations and config converters.
  - Initializes SpeedyPack registry, logging, service locator, plugin loader, storage factories, core host, workflow engine, chat system, audit logger, knowledge network, and IM manager.
  - Starts the embedded web server and opens the browser automatically.
  - Creates and shows TrayStatusWindow; initializes system tray icon on non-Linux platforms.
- Window Management
  - TrayStatusWindow is shown on Linux as the primary UI; on Windows/macOS it can be hidden/shown via tray interactions.
  - Right-click context menu and double-click actions open Web UI or dashboard pages.
- Theme Integration
  - App.axaml sets RequestedThemeVariant to Dark and includes FluentTheme.
- System Tray Management
  - App.InitializeTray creates a native tray icon with localized menu items (Show Status, Open Web Interface, Exit).
  - Clicking the tray icon toggles visibility of TrayStatusWindow.
- Resource Management
  - Shutdown disposes web host, stops core host, closes status window, unloads plugins, and disposes SpeedyPackRegistry.

**Section sources**
- [Program.cs:51-64](file://src/SiliconLife.Fast/Program.cs#L51-L64)
- [Program.cs:65-108](file://src/SiliconLife.Fast/Program.cs#L65-L108)
- [Program.cs:237-303](file://src/SiliconLife.Fast/Program.cs#L237-L303)
- [Program.cs:305-348](file://src/SiliconLife.Fast/Program.cs#L305-L348)
- [App.axaml:1-9](file://src/SiliconLife.Fast/App.axaml#L1-L9)
- [App.cs:30-45](file://src/SiliconLife.Fast/App.cs#L30-L45)
- [App.cs:54-101](file://src/SiliconLife.Fast/App.cs#L54-L101)
- [TrayStatusWindow.axaml:1-89](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml#L1-L89)
- [TrayStatusWindow.cs:123-161](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs#L123-L161)

## Architecture Overview
The desktop application integrates Avalonia UI with a background core host and embedded web server. Platform differences are handled at runtime:
- Windows/macOS: System tray icon provides quick access to status window and web interface.
- Linux: Tray icon support is inconsistent; the status window is shown directly and the browser is auto-opened.

```mermaid
sequenceDiagram
participant OS as "Operating System"
participant Main as "Program.Main"
participant Avalonia as "Avalonia App"
participant App as "App.OnFrameworkInitializationCompleted"
participant Core as "Program.StartAsync"
participant Web as "WebHost"
participant Tray as "App.InitializeTray / TrayStatusWindow"
OS->>Main : Launch executable
Main->>Avalonia : BuildAvaloniaApp().StartWithClassicDesktopLifetime(...)
Avalonia->>App : Initialize() + OnFrameworkInitializationCompleted()
App->>Core : StartAsync(args)
Core->>Core : RegisterLocalizations, Config, Logging, Plugins, Storage
Core->>Core : Initialize CoreHost, WorkflowEngine, ChatSystem, AuditLogger
Core->>Web : StartAsync(port)
Web-->>Core : Started
Core->>Tray : Create TrayStatusWindow
alt Windows/macOS
Core->>Tray : InitializeTray(iconPath, port, localization)
else Linux
Core->>Tray : Show status window and auto-open browser
end
Core-->>App : Ready
```

**Diagram sources**
- [Program.cs:51-64](file://src/SiliconLife.Fast/Program.cs#L51-L64)
- [App.cs:35-45](file://src/SiliconLife.Fast/App.cs#L35-L45)
- [Program.cs:65-108](file://src/SiliconLife.Fast/Program.cs#L65-L108)
- [Program.cs:237-303](file://src/SiliconLife.Fast/Program.cs#L237-L303)

## Detailed Component Analysis

### Avalonia UI Integration and Theme Setup
- App.axaml declares the Avalonia application class and applies FluentTheme with a dark theme variant.
- App.Initialize loads XAML resources; App.OnFrameworkInitializationCompleted ensures explicit shutdown mode and invokes Program.StartAsync.

```mermaid
classDiagram
class App {
+Initialize()
+OnFrameworkInitializationCompleted()
+SetStatusWindow(window)
+InitializeTray(trayWindow, iconPath, webPort, localization)
-ShowStatusWindow()
-OpenWebInterface()
-RequestExit()
}
class Program {
+BuildAvaloniaApp()
+StartAsync(args)
+RequestExit()
}
App <.. Program : "invoked by"
```

**Diagram sources**
- [App.axaml:1-9](file://src/SiliconLife.Fast/App.axaml#L1-L9)
- [App.cs:30-45](file://src/SiliconLife.Fast/App.cs#L30-L45)
- [Program.cs:59-64](file://src/SiliconLife.Fast/Program.cs#L59-L64)

**Section sources**
- [App.axaml:1-9](file://src/SiliconLife.Fast/App.axaml#L1-L9)
- [App.cs:30-45](file://src/SiliconLife.Fast/App.cs#L30-L45)

### Window Management and System Tray
- TrayStatusWindow.axaml defines a compact status window showing application status, uptime, active beings, AI model info, memory/CPU usage, and web URL.
- TrayStatusWindow.cs handles:
  - Context menu (right-click) with actions like Open Web Interface, Dashboard, Manage Beings, Configuration, Open Storage Viewer, Exit.
  - Double-click to open the Web UI.
  - Auto-hide behavior on non-Linux platforms after a delay.
  - Linux-specific behavior: keep window always visible and prompt before exit.
- App.InitializeTray constructs a NativeMenu with localized items and wires click handlers to show/hide the status window, open the web interface, and request exit.

```mermaid
flowchart TD
Start(["User Interaction"]) --> RightClick["Right-click on Window"]
RightClick --> Menu["Show Context Menu"]
Menu --> OpenWeb["Open Web Interface"]
Menu --> Dashboard["Open Dashboard"]
Menu --> ManageBeings["Manage Beings"]
Menu --> Config["Open Configuration"]
Menu --> StorageViewer["Open Storage Viewer"]
Menu --> Exit["Exit"]
Start --> DoubleClick["Double-click on Window"]
DoubleClick --> OpenWeb
Start --> TrayClick["Click Tray Icon"]
TrayClick --> ToggleWindow["Toggle Status Window Visibility"]
TrayClick --> OpenWebFromTray["Open Web Interface from Tray"]
TrayClick --> ExitFromTray["Exit from Tray"]
```

**Diagram sources**
- [TrayStatusWindow.axaml:1-89](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml#L1-L89)
- [TrayStatusWindow.cs:123-161](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs#L123-L161)
- [App.cs:54-101](file://src/SiliconLife.Fast/App.cs#L54-L101)

**Section sources**
- [TrayStatusWindow.axaml:1-89](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml#L1-L89)
- [TrayStatusWindow.cs:123-161](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs#L123-L161)
- [App.cs:54-101](file://src/SiliconLife.Fast/App.cs#L54-L101)

### Cross-Platform Considerations
- Platform detection:
  - Linux: Skip tray icon; show status window; auto-open browser; keep window topmost.
  - Windows/macOS: Initialize tray icon if available; hide/show status window via tray.
- Command-line flags:
  - --no-tray disables tray initialization and avoids auto-opening browser on Linux.
- Error handling:
  - TrayIcon initialization failures are caught and logged; fallback guidance directs users to the Web UI.

```mermaid
flowchart TD
Entry(["Startup"]) --> Detect["Detect OS and args"]
Detect --> IsLinux{"Is Linux?"}
IsLinux --> |Yes| NoTray["Skip tray icon"]
NoTray --> ShowWindow["Show status window"]
ShowWindow --> AutoBrowser["Auto-open browser unless --no-tray"]
IsLinux --> |No| InitTray["Initialize tray icon"]
InitTray --> TrayAvailable{"Tray available?"}
TrayAvailable --> |Yes| UseTray["Use tray icon and menu"]
TrayAvailable --> |No| Fallback["Log warning and use Web UI only"]
```

**Diagram sources**
- [Program.cs:244-303](file://src/SiliconLife.Fast/Program.cs#L244-L303)
- [App.cs:54-101](file://src/SiliconLife.Fast/App.cs#L54-L101)

**Section sources**
- [Program.cs:244-303](file://src/SiliconLife.Fast/Program.cs#L244-L303)
- [App.cs:54-101](file://src/SiliconLife.Fast/App.cs#L54-L101)

### Internationalization Support
- Global localization registration:
  - Program.RegisterLocalizations registers multiple language variants across Chinese, English, Japanese, Korean, Spanish, Czech, Polish, German, French, Italian, Portuguese, and Russian.
- Tray-specific localization:
  - TrayLocalizationBase defines abstract properties for all tray UI strings.
  - Program.GetTrayLocalization selects the appropriate TrayLocalization implementation based on configured language.
- Configuration-driven language:
  - DefaultConfigData persists Language and other settings; loaded early in startup.

```mermaid
classDiagram
class TrayLocalizationBase {
<<abstract>>
+SoftwareName
+Status
+Uptime
+ShuttingDown
+SiliconBeings
+Active
+Name
+AIModel
+Memory
+CPU
+Web
+ShowStatus
+OpenWebInterface
+Dashboard
+ManageSiliconBeings
+Configuration
+OpenStorageViewer
+Exit
+ExitConfirmation
+Yes
+No
}
class Program {
+RegisterLocalizations()
+GetTrayLocalization(language)
}
Program --> TrayLocalizationBase : "selects implementation"
```

**Diagram sources**
- [Program.cs:410-468](file://src/SiliconLife.Fast/Program.cs#L410-L468)
- [Program.cs:490-555](file://src/SiliconLife.Fast/Program.cs#L490-L555)
- [TrayLocalizationBase.cs:20-63](file://src/SiliconLife.Fast/Tray/TrayLocalizationBase.cs#L20-L63)

**Section sources**
- [Program.cs:410-468](file://src/SiliconLife.Fast/Program.cs#L410-L468)
- [Program.cs:490-555](file://src/SiliconLife.Fast/Program.cs#L490-L555)
- [TrayLocalizationBase.cs:20-63](file://src/SiliconLife.Fast/Tray/TrayLocalizationBase.cs#L20-L63)
- [DefaultConfigData.cs:38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)

### Accessibility Compliance
- Current implementation does not explicitly set accessibility metadata (e.g., AutomationProperties) on controls.
- Recommendations:
  - Add accessible names and descriptions to interactive elements (menu items, buttons).
  - Ensure keyboard navigation order matches visual layout.
  - Provide sufficient color contrast and scalable text.
  - Test with screen readers on each platform.

[No sources needed since this section provides general guidance]

### Packaging Strategies and Deployment Options
- Dependencies:
  - Avalonia packages (UI, Desktop, Fluent theme, Inter fonts) are referenced in the project file.
- Output and assets:
  - slc.ico is copied to the output directory for tray icon and window icon.
- Plugin packaging:
  - A custom .targets file builds and copies a specific plugin into the plugins folder post-build.
- Runtime behavior:
  - Plugin directories are resolved relative to AppContext.BaseDirectory; defaults to "plugins".
  - Web server auto-opens the browser on startup; Linux may skip tray and rely on status window.

```mermaid
graph TB
CSProj["SiliconLife.Fast.csproj<br/>Dependencies, asset copy"] --> Build["dotnet build/publish"]
Targets["SiliconLife.Fast.csproj.targets<br/>Post-build plugin copy"] --> Build
Build --> Output["Output Directory<br/>Executable + Assets + plugins"]
Output --> Run["Runtime<br/>Load plugins, start Web UI, init tray"]
```

**Diagram sources**
- [SiliconLife.Fast.csproj:23-37](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L23-L37)
- [SiliconLife.Fast.csproj.targets:6-18](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj.targets#L6-L18)
- [Program.cs:88-106](file://src/SiliconLife.Fast/Program.cs#L88-L106)

**Section sources**
- [SiliconLife.Fast.csproj:23-37](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L23-L37)
- [SiliconLife.Fast.csproj.targets:6-18](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj.targets#L6-L18)
- [Program.cs:88-106](file://src/SiliconLife.Fast/Program.cs#L88-L106)

## Dependency Analysis
Key runtime dependencies and relationships:
- Avalonia UI components drive the desktop experience.
- Embedded WebHost serves the Web UI and integrates with IM provider.
- CoreHost encapsulates AI, workflows, chat, audit, and being management.
- SpeedyPack-based storage provides high-performance persistence.
- LocalizationManager centralizes language selection and string resolution.
- TrayStatusWindow depends on localization and system services for metrics.

```mermaid
graph TB
Avalonia["Avalonia UI"] --> AppCS["App.cs"]
AppCS --> TrayWindow["TrayStatusWindow.cs"]
Program["Program.cs"] --> CoreHost["CoreHost"]
Program --> WebHost["WebHost"]
Program --> Storage["SpeedyPack Storage"]
Program --> Localization["LocalizationManager"]
Program --> PluginLoader["PluginLoader"]
TrayWindow --> Localization
TrayWindow --> BeingManager["BeingManager (via Core)"]
```

**Diagram sources**
- [Program.cs:65-108](file://src/SiliconLife.Fast/Program.cs#L65-L108)
- [Program.cs:237-303](file://src/SiliconLife.Fast/Program.cs#L237-L303)
- [TrayStatusWindow.cs:278-320](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs#L278-L320)

**Section sources**
- [Program.cs:65-108](file://src/SiliconLife.Fast/Program.cs#L65-L108)
- [Program.cs:237-303](file://src/SiliconLife.Fast/Program.cs#L237-L303)
- [TrayStatusWindow.cs:278-320](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs#L278-L320)

## Performance Considerations
- Startup optimization:
  - Defer heavy operations until after core host and web server are ready.
  - Avoid blocking the UI thread; use Dispatcher.UIThread.Post for UI updates.
- Storage efficiency:
  - SpeedyPack-backed storage reduces latency and improves throughput compared to traditional file-based storage.
- UI update frequency:
  - TrayStatusWindow updates every second; ensure updates are lightweight and avoid excessive allocations.
- Resource disposal:
  - Explicitly dispose web host, core host, and SpeedyPackRegistry during shutdown to release ports and file handles promptly.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Tray icon not displayed:
  - Check that the icon file exists at the expected path and that the platform supports tray icons.
  - Review logs for warnings about missing icon or failed initialization.
- Web server startup failure:
  - Verify the configured port is available.
  - Inspect error logs for binding exceptions.
- Linux behavior:
  - If the status window does not appear, ensure no --no-tray flag is preventing display and that the process has permission to open browsers.
- Exit flow:
  - Confirm that exit requests propagate through the UI and trigger graceful shutdown.

**Section sources**
- [Program.cs:255-295](file://src/SiliconLife.Fast/Program.cs#L255-L295)
- [App.cs:94-101](file://src/SiliconLife.Fast/App.cs#L94-L101)
- [Program.cs:305-348](file://src/SiliconLife.Fast/Program.cs#L305-L348)

## Conclusion
The desktop application leverages Avalonia UI to provide a consistent cross-platform experience with platform-adaptive behavior. The startup sequence carefully initializes localization, configuration, storage, plugins, core services, and the embedded web server before presenting the status window and system tray. Theme integration is declarative via App.axaml, while internationalization is centralized and extensible. Packaging and deployment are straightforward with clear asset handling and plugin copying. For production readiness, consider enhancing accessibility metadata and refining UI responsiveness under load.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Startup Sequence Reference
- Entry point and Avalonia bootstrap
- Framework initialization and async startup
- Service registration and host startup
- Web server launch and browser auto-open
- Tray/status window creation and platform-specific logic

**Section sources**
- [Program.cs:51-64](file://src/SiliconLife.Fast/Program.cs#L51-L64)
- [App.cs:35-45](file://src/SiliconLife.Fast/App.cs#L35-L45)
- [Program.cs:65-108](file://src/SiliconLife.Fast/Program.cs#L65-L108)
- [Program.cs:237-303](file://src/SiliconLife.Fast/Program.cs#L237-L303)