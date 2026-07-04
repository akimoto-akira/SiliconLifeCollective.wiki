# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [Plugin.cs (Minimal Plugin Demo)](file://PluginDemo/01-MinimalPlugin/README.md)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
Silicon Life Collective is an AI agent framework that enables silicon beings to evolve by dynamically compiling and executing their own code at runtime. The system provides a single-process runtime with zero external dependencies, powered by Roslyn for dynamic compilation. You can create silicon beings, equip them with tools and plugins, and let them modify their behavior through self-generated code while remaining within a secure execution boundary.

Key concepts:
- Silicon being: An autonomous agent instance with identity, memory, tasks, timers, and tool access.
- Tools: Capabilities exposed to silicon beings (e.g., chat, disk, network, knowledge).
- Plugins: Extensibility units implementing a lifecycle interface and optionally declaring capabilities.

This guide helps you install the project, build it, configure an AI backend, run the application, and create your first silicon being. It also introduces basic interaction patterns and demonstrates how silicon beings can use dynamic compilation to adapt themselves.

## Project Structure
The repository contains two main runtime variants:
- Default version: Console app using file-based JSON storage; ideal for learning and debugging.
- Fast version: Desktop app with high-performance in-memory storage and asynchronous persistence; suited for production.

Both share core libraries and the web UI layer. The solution file builds all projects together.

```mermaid
graph TB
subgraph "Solution"
S["SiliconLifeCollective.sln"]
end
subgraph "Core"
C1["SiliconLife.Core"]
C2["SiliconLife.Common"]
C3["SiliconLife.App"]
end
subgraph "Runtimes"
R1["SiliconLife.Default (Console)"]
R2["SiliconLife.Fast (Desktop)"]
end
S --> R1
S --> R2
R1 --> C1
R1 --> C2
R1 --> C3
R2 --> C1
R2 --> C2
R2 --> C3
```

**Diagram sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

**Section sources**
- [README.md](file://README.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

## Core Components
- SiliconBeingBase: Abstract base for all silicon beings, providing identity, soul content, per-being tool manager, permission manager, memory, task/timer systems, and state persistence.
- SoulFileManager: Manages loading/saving the soul markdown for each being via IStorage.
- CuratorTool: Provides administrative actions such as creating new silicon beings and persisting their soul content.
- Dynamic compilation stack: CompilationCore performs in-memory Roslyn compilation; DynamicCompilationExecutor adds security scanning and controlled assembly references.
- Web UI: Router and controllers expose a dashboard, being management, and configuration endpoints.

These components work together to allow silicon beings to be created, configured, interacted with, and evolved through dynamic code.

**Section sources**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)

## Architecture Overview
High-level flow from user to silicon being:
- User runs the application (Default or Fast).
- Web server starts and serves the UI.
- User creates a silicon being via the UI or curator tool.
- Being’s soul is persisted and loaded into memory.
- Being interacts with tools and AI clients.
- Being may compile and execute its own code safely.

```mermaid
sequenceDiagram
participant U as "User"
participant W as "Web Server"
participant B as "BeingController"
participant M as "SiliconBeingManager"
participant F as "ISiliconBeingFactory"
participant SF as "SoulFileManager"
participant ST as "IStorage"
U->>W : Open http : //localhost : 8080
W->>B : GET /beings
B-->>U : List of beings
U->>B : Create being + soul.md
B->>M : Create being
M->>F : CreateBeing(id, name)
F-->>M : SiliconBeingBase
M->>SF : SaveSoul(storage, soulContent)
SF->>ST : Write("soul.md", content)
ST-->>SF : OK
SF-->>M : OK
M-->>B : Being created
B-->>U : Success
```

**Diagram sources**
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)

## Detailed Component Analysis

### Installation and Build
- Prerequisites: .NET 9 SDK, Git, optional local/cloud AI backends.
- Clone the repository and build using the solution file.
- Choose a runtime:
  - Default: console app with file-based storage.
  - Fast: desktop app with SpeedyPack storage and tray/status window.

Steps:
1. Install .NET 9 SDK.
2. Clone the repo.
3. Build the solution.
4. Configure AI client settings (global or per-being).
5. Run the chosen runtime.

**Section sources**
- [getting-started.md](file://docs/en/getting-started.md)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

### Initial Configuration
- Global configuration is loaded from config.json and supports data directory, language, tick timeouts, minimum log level, AI client type and config, web port, skin, plugin directories, and user nickname.
- Per-being AI client configuration can override global defaults.

Configuration highlights:
- DataDirectory: where all application data is stored.
- AIClientType/AIConfig: select and configure an AI backend (Ollama, DashScope, Volcengine Ark, Herdsman, LongCat, QiniuAI).
- WebPort: HTTP server port (default 8080).

Runtime overrides:
- Fast version supports --no-tray on Linux to skip auto-opening the browser.

**Section sources**
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [getting-started.md](file://docs/en/getting-started.md)

### Creating Your First Silicon Being
You can create a silicon being via the Web UI or programmatically using the curator tool. The being’s soul defines personality, capabilities, and behavior.

Typical steps:
1. Open the Web UI at http://localhost:8080.
2. Navigate to Being Management.
3. Create a new being and provide a soul.md describing its role and behavior.
4. Start the being and begin interacting.

Programmatic creation:
- Use the curator tool to create a being and persist its soul content.

**Section sources**
- [being-controller-path](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [curator-tool-path](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [soul-manager-path](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)

### Basic Interaction Patterns
- Chat: One-on-one and group chat sessions are supported.
- Tasks and Timers: Beings can schedule work and periodic actions.
- Memory and Knowledge: Beings maintain personal memory and can query knowledge graphs.
- Tools: Beings call tools like Disk, Network, Calendar, Config, etc., subject to permissions.

Interaction entry points:
- Web UI Dashboard and Chat pages.
- API endpoints under /api/* served by the router.

**Section sources**
- [router-path](file://src/SiliconLife.App/Web/Router.cs)
- [dashboard-controller-path](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [silicon-being-base-path](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)

### Self-Modifying Agents: Dynamic Code Compilation
Silicon beings can generate and compile C# code at runtime to extend or change their behavior. The process includes:
- Source generation by the being.
- Security scanning and reference control.
- In-memory compilation via Roslyn.
- Instantiation and execution of the compiled type.

```mermaid
flowchart TD
Start(["Start"]) --> Generate["Generate C# source code"]
Generate --> Scan["Security scan and allowed references"]
Scan --> Compile["Compile in-memory with Roslyn"]
Compile --> Result{"Success?"}
Result --> |No| Errors["Return compilation errors"]
Result --> |Yes| Instantiate["Instantiate target type"]
Instantiate --> Execute["Execute logic"]
Execute --> End(["Done"])
Errors --> End
```

**Diagram sources**
- [compilation-core-path](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [dynamic-executor-path](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)

**Section sources**
- [compilation-core-path](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [dynamic-executor-path](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)

### Plugins and Capability Declarations
Plugins implement a lifecycle interface and can declare capabilities to relax specific security rules during loading. Examples include FileIO, Network, Process, and AI capabilities. Stacking multiple capabilities is supported.

- Minimal plugin demo shows the IPlugin interface and lifecycle order.
- Capability examples demonstrate how declarations affect allowed namespaces and services.

**Section sources**
- [minimal-plugin-readme](file://PluginDemo/01-MinimalPlugin/README.md)

## Dependency Analysis
The Default and Fast runtimes depend on shared core and common libraries. The Fast runtime additionally integrates SpeedyPack and a manager UI.

```mermaid
graph LR
SL["SiliconLifeCollective.sln"] --> DEF["SiliconLife.Default"]
SL --> FAST["SiliconLife.Fast"]
DEF --> CORE["SiliconLife.Core"]
DEF --> COMMON["SiliconLife.Common"]
DEF --> APP["SiliconLife.App"]
FAST --> CORE
FAST --> COMMON
FAST --> APP
FAST --> SPEEDY["SiliconLife.Speedy"]
FAST --> SPEEDY_MGR["SiliconLife.Speedy.Manager"]
```

**Diagram sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

**Section sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

## Performance Considerations
- Prefer the Fast runtime for production due to in-memory storage and asynchronous persistence.
- Tune tick timeouts and watchdog settings in configuration for responsiveness.
- Use appropriate logging levels to balance observability and overhead.
- Limit heavy tool usage (network, disk) and prefer batch operations when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common setup issues and resolutions:
- Ollama connection refused: Ensure Ollama is running and accessible at the configured endpoint.
- Model not found: Pull the required model in Ollama before starting the being.
- Port already in use: Change the web port in configuration or terminate the process occupying the port.
- Config load/save errors: Verify config.json path and write permissions; check logs for detailed messages.

For more details, consult the getting started documentation and the built-in help system in the Web UI.

**Section sources**
- [getting-started.md](file://docs/en/getting-started.md)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)

## Conclusion
You now have the essentials to set up Silicon Life Collective, configure an AI backend, and create your first silicon being. Explore tools, plugins, and dynamic compilation to enable self-modifying agents. For deeper dives, review architecture, security, and development guides linked from the documentation index.

[No sources needed since this section summarizes without analyzing specific files]