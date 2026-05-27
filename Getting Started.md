# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/getting-started.md](file://docs/en/getting-started.md)
- [docs/en/troubleshooting.md](file://docs/en/troubleshooting.md)
- [docs/en/web-ui-guide.md](file://docs/en/web-ui-guide.md)
- [src/SiliconLife.Default/Program.cs](file://src/SiliconLife.Default/Program.cs)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [src/SiliconLife.Default/SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [src/SiliconLife.Fast/Program.cs](file://src/SiliconLife.Fast/Program.cs)
- [src/SiliconLife.Fast/Config/DefaultConfigData.cs](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [PluginDemo/01-MinimalPlugin/README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [PluginDemo/01-MinimalPlugin/Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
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
Welcome to Silicon Life Collective. This guide helps you install, configure, and run the system for the first time. You will choose between two runtime versions:
- Default (Console application): prioritizes security and simplicity, suitable for development and architecture verification.
- Fast (Desktop application): optimized for performance and production, with a system tray and high-throughput storage.

After installation, you will create your first Silicon Being, configure AI backends, and explore the Web UI.

## Project Structure
The repository is a .NET solution with multiple projects:
- Core and shared libraries
- Two application implementations: Default (console) and Fast (desktop)
- Supporting projects for storage, UI, and tools

```mermaid
graph TB
Root["Repository Root"]
Src["src/"]
Docs["docs/"]
SL_Core["SiliconLife.Core/"]
SL_Common["SiliconLife.Common/"]
SL_App["SiliconLife.App/"]
SL_Default["SiliconLife.Default/"]
SL_Fast["SiliconLife.Fast/"]
SL_Speedy["SiliconLife.Speedy/"]
SL_SM["SiliconLife.Speedy.Manager/"]
Root --> Src
Root --> Docs
Src --> SL_Core
Src --> SL_Common
Src --> SL_App
Src --> SL_Default
Src --> SL_Fast
Src --> SL_Speedy
Src --> SL_SM
```

**Diagram sources**
- [README.md:220-242](file://README.md#L220-L242)
- [docs/en/getting-started.md:220-242](file://docs/en/getting-started.md#L220-L242)

**Section sources**
- [README.md:220-242](file://README.md#L220-L242)
- [docs/en/getting-started.md:220-242](file://docs/en/getting-started.md#L220-L242)

## Core Components
- Default version (Console):
  - Entry point initializes logging, configuration, storage, plugins, and the Web UI.
  - Uses file-based storage and JSON logs.
  - Suitable for development and security-focused scenarios.

- Fast version (Desktop):
  - Entry point initializes Avalonia UI, tray/status window, high-performance storage, and the Web UI.
  - Uses SpeedyPack in-memory storage with asynchronous persistence.
  - Provides tray icon on Windows/macOS and a status window on Linux.

- Configuration:
  - Both versions share a common configuration base class and persist settings differently:
    - Default: reads/writes config.json in the working directory.
    - Fast: persists configuration inside the SpeedyPack registry.

- AI backends:
  - Ollama (local), DashScope (Aliyun), Volcengine Ark (cloud) are supported. Configuration keys differ by backend.

**Section sources**
- [src/SiliconLife.Default/Program.cs:46-207](file://src/SiliconLife.Default/Program.cs#L46-L207)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:60-124](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L60-L124)
- [src/SiliconLife.Fast/Program.cs:65-290](file://src/SiliconLife.Fast/Program.cs#L65-L290)
- [src/SiliconLife.Fast/Config/DefaultConfigData.cs:38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)
- [docs/en/getting-started.md:52-100](file://docs/en/getting-started.md#L52-L100)

## Architecture Overview
The runtime starts with an application entry point that builds the core host, registers services, loads plugins, and launches the Web server. The Default and Fast versions differ in UI, storage, and platform integration.

```mermaid
sequenceDiagram
participant User as "User"
participant App as "Program.cs (Selected)"
participant Host as "CoreHost"
participant Web as "WebHost"
participant UI as "Web UI"
User->>App : dotnet run (selected project)
App->>App : Initialize logging, config, storage
App->>Host : Build and StartAsync()
Host-->>App : CoreHost ready
App->>Web : StartAsync(port)
Web-->>App : Web server started
App->>UI : Open browser to http : //localhost : 8080
UI-->>User : Dashboard, Beings, Chat, etc.
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)
- [src/SiliconLife.Fast/Program.cs:334-392](file://src/SiliconLife.Fast/Program.cs#L334-L392)

## Detailed Component Analysis

### Default Version (Console Application)
- Runtime mode: Console
- Storage: File system (JSON)
- Typical use: Development, debugging, security-first scenarios
- Startup flow:
  - Initializes logging providers
  - Loads configuration from config.json
  - Registers storage factories and services
  - Starts CoreHost and WebHost
  - Opens the Web UI in the default browser

```mermaid
flowchart TD
Start(["Start Default"]) --> InitLogging["Initialize Console Logger"]
InitLogging --> LoadConfig["Load config.json"]
LoadConfig --> RegServices["Register Storage/Services"]
RegServices --> StartHost["Start CoreHost"]
StartHost --> StartWeb["Start WebHost on localhost:8080"]
StartWeb --> OpenBrowser["Open Web UI in browser"]
OpenBrowser --> End(["Ready"])
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:46-194](file://src/SiliconLife.Default/Program.cs#L46-L194)

**Section sources**
- [src/SiliconLife.Default/Program.cs:46-194](file://src/SiliconLife.Default/Program.cs#L46-L194)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:60-124](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L60-L124)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:16-27](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L16-L27)

### Fast Version (Desktop Application)
- Runtime mode: Desktop (system tray on Windows/macOS; status window on Linux)
- Storage: SpeedyPack registry with in-memory cache and async persistence
- Startup flow:
  - Initializes Avalonia and logging
  - Loads configuration from SpeedyPack
  - Registers high-performance storage and services
  - Starts CoreHost and WebHost
  - Creates tray/status window and optionally opens the browser

```mermaid
flowchart TD
Start(["Start Fast"]) --> InitAva["Initialize Avalonia"]
InitAva --> InitLogging["Initialize Speedy Logger"]
InitLogging --> LoadConfig["Load config from SpeedyPack"]
LoadConfig --> RegServices["Register Speedy Storage/Services"]
RegServices --> StartHost["Start CoreHost"]
StartHost --> StartWeb["Start WebHost on localhost:8080"]
StartWeb --> TrayCheck{"Linux?"}
TrayCheck --> |No| TrayIcon["Initialize Tray Icon"]
TrayCheck --> |Yes| StatusWin["Show Status Window<br/>Optionally open browser"]
TrayIcon --> End(["Ready"])
StatusWin --> End
```

**Diagram sources**
- [src/SiliconLife.Fast/Program.cs:65-290](file://src/SiliconLife.Fast/Program.cs#L65-L290)

**Section sources**
- [src/SiliconLife.Fast/Program.cs:65-290](file://src/SiliconLife.Fast/Program.cs#L65-L290)
- [src/SiliconLife.Fast/Config/DefaultConfigData.cs:38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:11-37](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L11-L37)

### Configuration and First-Time Setup
- Prerequisites:
  - .NET 9 SDK
  - Git
  - Optional: Ollama (local AI), DashScope API key (cloud AI), Volcengine Ark API key (cloud AI)

- Steps:
  1. Clone the repository and build the solution.
  2. Configure AI backend in the configuration file or via the Web UI.
  3. Run the selected project:
     - Default: dotnet run in the Default project
     - Fast: dotnet run in the Fast project (with optional --no-tray on Linux)
  4. Access the Web UI at http://localhost:8080.

- Configuration locations:
  - Default: config.json in the project’s output directory
  - Fast: stored inside the SpeedyPack registry

- First Silicon Being:
  - Navigate to the Beings section in the Web UI
  - Create a new being and define its soul content
  - Start the being

**Section sources**
- [docs/en/getting-started.md:29-140](file://docs/en/getting-started.md#L29-L140)
- [docs/en/getting-started.md:141-168](file://docs/en/getting-started.md#L141-L168)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:37-58](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L37-L58)
- [src/SiliconLife.Fast/Config/DefaultConfigData.cs:32-36](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L32-L36)

### Plugin System Basics
- Every plugin implements the IPlugin interface with lifecycle methods: OnLoad, OnStart, OnStop, OnUnload.
- Plugins are loaded in an isolated context and must avoid forbidden namespaces.
- The Minimal Plugin demo illustrates the interface and lifecycle.

```mermaid
classDiagram
class IPlugin {
+string Id
+string Version
+GetName(language) string
+GetDescription(language) string
+GetAuthor(language) string
+OnLoad() void
+OnStart() void
+OnStop() void
+OnUnload() void
}
class MinimalPlugin {
+string Id
+string Version
+GetName(language) string
+GetDescription(language) string
+GetAuthor(language) string
+OnLoad() void
+OnStart() void
+OnStop() void
+OnUnload() void
}
IPlugin <|.. MinimalPlugin
```

**Diagram sources**
- [PluginDemo/01-MinimalPlugin/README.md:9-22](file://PluginDemo/01-MinimalPlugin/README.md#L9-L22)
- [PluginDemo/01-MinimalPlugin/Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)

**Section sources**
- [PluginDemo/01-MinimalPlugin/README.md:34-48](file://PluginDemo/01-MinimalPlugin/README.md#L34-L48)
- [PluginDemo/01-MinimalPlugin/Plugin.cs:35-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L35-L68)

## Dependency Analysis
- Default vs Fast differences:
  - Default depends on file-based storage and console logging.
  - Fast depends on Avalonia, SpeedyPack, and platform-specific tray/status windows.
- Shared dependencies:
  - Core and Common projects are referenced by both Default and Fast.
  - App project provides web controllers, views, and UI infrastructure.

```mermaid
graph LR
Default["SiliconLife.Default.csproj"] --> Core["SiliconLife.Core"]
Default --> Common["SiliconLife.Common"]
Default --> App["SiliconLife.App"]
Fast["SiliconLife.Fast.csproj"] --> Core
Fast --> Common
Fast --> App
Fast --> Speedy["SiliconLife.Speedy"]
Fast --> SM["SiliconLife.Speedy.Manager"]
```

**Diagram sources**
- [src/SiliconLife.Default/SiliconLife.Default.csproj:3-7](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L7)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

**Section sources**
- [src/SiliconLife.Default/SiliconLife.Default.csproj:3-7](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L7)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

## Performance Considerations
- Default:
  - Lower memory footprint; suitable for constrained environments.
  - Slower I/O due to file system storage.
- Fast:
  - Higher memory usage but optimized throughput.
  - Uses SpeedyPack for fast reads/writes and asynchronous persistence.
- Recommendations:
  - Prefer Default for development and security testing.
  - Migrate to Fast for production and heavy workloads.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Build fails due to missing dependencies:
  - Run dotnet restore and dotnet build.
- .NET SDK not found:
  - Install .NET 9 SDK and verify with dotnet --version.
- Ollama connection refused:
  - Ensure Ollama is running and the model is pulled.
- Port already in use:
  - Kill the process using port 8080 or change the configured port.
- Out of memory:
  - Reduce concurrent beings or clean old data; adjust GC settings for Default.
- Web UI not accessible:
  - Verify the server is running and the URL is correct; check firewall and logs.
- Storage issues (Default):
  - Check file permissions and disk space.
- SpeedyPack corruption (Fast):
  - Use the Speedy Manager tool to check and repair .spk files.

**Section sources**
- [docs/en/troubleshooting.md:9-37](file://docs/en/troubleshooting.md#L9-L37)
- [docs/en/troubleshooting.md:40-76](file://docs/en/troubleshooting.md#L40-L76)
- [docs/en/troubleshooting.md:109-130](file://docs/en/troubleshooting.md#L109-L130)
- [docs/en/troubleshooting.md:145-172](file://docs/en/troubleshooting.md#L145-L172)
- [docs/en/troubleshooting.md:217-253](file://docs/en/troubleshooting.md#L217-L253)
- [docs/en/troubleshooting.md:256-309](file://docs/en/troubleshooting.md#L256-L309)

## Conclusion
You now have the essentials to install, run, and configure Silicon Life Collective. Start with the Default version to validate the architecture, then move to the Fast version for production. Use the Web UI to manage beings, permissions, and workflows, and consult the troubleshooting guide when issues arise.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Start Checklist
- Install .NET 9 SDK and Git
- Clone and build the solution
- Configure an AI backend (Ollama, DashScope, or Volcengine Ark)
- Run the chosen project (Default or Fast)
- Open http://localhost:8080 and create your first Silicon Being

**Section sources**
- [docs/en/getting-started.md:29-140](file://docs/en/getting-started.md#L29-L140)

### Basic Usage Examples
- Access the Web UI at http://localhost:8080
- Navigate to Beings and create a new Silicon Being
- Configure permissions and tool access as needed
- Use the Chat interface to interact with your being

**Section sources**
- [docs/en/web-ui-guide.md:11-37](file://docs/en/web-ui-guide.md#L11-L37)
- [docs/en/web-ui-guide.md:81-90](file://docs/en/web-ui-guide.md#L81-L90)