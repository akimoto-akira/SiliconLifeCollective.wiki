# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/README.md](file://docs/en/README.md)
- [docs/en/architecture.md](file://docs/en/architecture.md)
- [docs/en/security.md](file://docs/en/security.md)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [src/SiliconLife.Core/Runtime/CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [src/SiliconLife.Core/AI/ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [src/SiliconLife.Core/Tools/ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [src/SiliconLife.App/Web/Controllers/InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [src/SiliconLife.Core/Plugins/IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [src/SiliconLife.Core/SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [src/SiliconLife.Common/SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [src/SiliconLife.App/SiliconLife.App.csproj](file://src/SiliconLife.App/SiliconLife.App.csproj)
- [src/SiliconLife.Default/SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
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
Silicon Life Collective is a multi-agent collaboration platform built on .NET 9, centered around AI agents called Silicon Beings. These agents can rewrite their own source code at runtime using Roslyn dynamic compilation, enabling self-evolution and adaptive behavior. The platform emphasizes a single-process runtime with zero external dependencies, delivering a secure, extensible, and web-accessible environment.

Key highlights:
- AI agents (Silicon Beings) with body-brain architecture, personality-driven by soul files, and multi-agent orchestration.
- Self-evolution via Roslyn dynamic compilation with layered security controls.
- Dual-version architecture: a security-focused default implementation and a performance-optimized fast desktop runtime.
- Plugin-based extensibility and a web-based management interface with 7 skin themes and 24 controllers.
- Strong permission and security model enforcing executors for all I/O, with audit logging and token usage tracking.

**Section sources**
- [README.md:1-49](file://README.md#L1-L49)
- [docs/en/README.md:5-450](file://docs/en/README.md#L5-L450)

## Project Structure
The solution is organized into layered projects:
- SiliconLife.Core: Core interfaces, runtime, AI orchestration, compilation, security, storage, and tools.
- SiliconLife.Common: Shared implementations used by both versions (AI clients, localization, WebView, tools).
- SiliconLife.App: Web UI, controllers, views, skins, and help system.
- SiliconLife.Default: Console-based runtime with file-system storage.
- SiliconLife.Fast: Desktop runtime with SpeedyPack storage, system tray, and UI enhancements.
- PluginDemo: Example plugins demonstrating the plugin system.

Technology stack highlights:
- .NET 9, Microsoft.CodeAnalysis.CSharp for Roslyn-based dynamic compilation.
- Playwright for WebView automation.
- HttpListener for the built-in web server.
- SpeedyPack for high-performance in-memory storage with asynchronous persistence.

```mermaid
graph TB
SLCore["SiliconLife.Core<br/>Interfaces, Runtime, AI, Compilation, Security"]
SLCommon["SiliconLife.Common<br/>Shared Implementations"]
SLApp["SiliconLife.App<br/>Web UI, Controllers, Skins"]
SLDefault["SiliconLife.Default<br/>Console Runtime"]
SLFast["SiliconLife.Fast<br/>Desktop Runtime + Tray"]
Plugins["PluginDemo<br/>Example Plugins"]
SLDefault --> SLCore
SLDefault --> SLCommon
SLDefault --> SLApp
SLFast --> SLCore
SLFast --> SLCommon
SLFast --> SLApp
SLApp --> SLCore
SLCommon --> SLCore
Plugins --> SLCore
```

**Diagram sources**
- [docs/en/README.md:131-231](file://docs/en/README.md#L131-L231)
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [src/SiliconLife.Common/SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)
- [src/SiliconLife.App/SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)

**Section sources**
- [docs/en/README.md:131-231](file://docs/en/README.md#L131-L231)
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [src/SiliconLife.Common/SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)
- [src/SiliconLife.App/SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)

## Core Components
- CoreHost: Assembles services, starts the MainLoop, registers plugins, and manages lifecycle.
- SiliconBeing and ContextManager: Body-brain architecture with soul-driven personality, tool call loop, and memory integration.
- DynamicCompilationExecutor and DynamicBeingLoader: Roslyn-based compilation with security scanning and encrypted persistence.
- ToolManager: Discovers and executes tools with permission filtering and schema-aware definitions.
- Web UI: Built-in HTTP server with 24 controllers, 7 skin themes, and real-time updates via SSE.
- Security and Permissions: 3-tier permission chain, executors as security boundary, Global ACL, and audit logging.
- Dual Versions: Default (file-system storage, console) and Fast (SpeedyPack storage, desktop with tray).

**Section sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [src/SiliconLife.Core/AI/ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [src/SiliconLife.Core/Tools/ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [docs/en/README.md:9-49](file://docs/en/README.md#L9-L49)
- [docs/en/security.md:7-377](file://docs/en/security.md#L7-L377)

## Architecture Overview
The system operates a clock-driven Main Loop with time-slice fairness, orchestrated by the Silicon Curator. Each Silicon Being has a Body (SiliconBeingBase) and a Brain (ContextManager). The Brain loads history, calls the AI client, executes tools, and persists results. Dynamic compilation enables self-evolution with layered security.

```mermaid
graph TB
subgraph "Runtime"
CoreHost["CoreHost"]
MainLoop["MainLoop"]
Clock["Clock Objects"]
BeingMgr["SiliconBeingManager"]
BeingRunner["SiliconBeingRunner"]
end
subgraph "Agent"
Body["SiliconBeingBase"]
Brain["ContextManager"]
AI["AI Client"]
Tools["ToolManager"]
Storage["Storage"]
end
subgraph "Security"
Exec["Executors"]
Perm["PermissionManager"]
ACL["Global ACL"]
Audit["AuditLogger"]
end
CoreHost --> MainLoop
MainLoop --> Clock
MainLoop --> BeingMgr
BeingMgr --> BeingRunner
BeingRunner --> Body
Body --> Brain
Brain --> AI
Brain --> Tools
Tools --> Exec
Exec --> Perm
Perm --> ACL
Body --> Storage
AI --> Storage
Brain --> Audit
```

**Diagram sources**
- [docs/en/architecture.md:233-246](file://docs/en/architecture.md#L233-L246)
- [docs/en/architecture.md:97-147](file://docs/en/architecture.md#L97-L147)
- [docs/en/security.md:49-94](file://docs/en/security.md#L49-L94)

**Section sources**
- [docs/en/architecture.md:60-94](file://docs/en/architecture.md#L60-L94)
- [docs/en/architecture.md:97-147](file://docs/en/architecture.md#L97-L147)
- [docs/en/security.md:49-94](file://docs/en/security.md#L49-L94)

## Detailed Component Analysis

### Self-Evolution via Roslyn Dynamic Compilation
Silicon Beings can rewrite their own code and permission callbacks at runtime:
- Security scanning precedes compilation.
- Compile-time reference control restricts dangerous assemblies.
- Runtime static analysis validates compiled code.
- Encrypted persistence with atomic replacement and fallback to defaults.

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
participant Loader as "DynamicBeingLoader"
participant Storage as "IStorage"
Being->>Scanner : "Scan(sourceCode)"
Scanner-->>Being : "SecurityScanResult"
Being->>Core : "Compile(sourceCode, typeFilter)"
Core-->>Being : "CompilationResult(Type, Assembly)"
Being->>Loader : "Replace instance atomically"
Loader->>Storage : "Persist encrypted code"
Storage-->>Loader : "Success/Failure"
```

**Diagram sources**
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:85-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L85-L173)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:175-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L175-L232)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:250-301](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L250-L301)

**Section sources**
- [docs/en/architecture.md:380-394](file://docs/en/architecture.md#L380-L394)
- [docs/en/security.md:224-266](file://docs/en/security.md#L224-L266)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)

### Multi-Agent Orchestration and Body-Brain Architecture
- Silicon Curator manages task distribution and priority scheduling.
- Body maintains state and triggers Brain via Tick.
- Brain orchestrates AI requests, tool calls, and memory persistence.

```mermaid
flowchart TD
Start(["Agent Tick"]) --> Load["Load Soul + History"]
Load --> Think["AI Chat + Tool Definitions"]
Think --> Decision{"Has Tool Calls?"}
Decision --> |Yes| Execute["Execute Tools via ToolManager"]
Execute --> FeedBack["Feed Results Back to AI"]
FeedBack --> Think
Decision --> |No| Speak["Add Assistant Message"]
Speak --> Persist["Persist to Chat/Storage"]
Persist --> End(["Round Complete"])
```

**Diagram sources**
- [docs/en/architecture.md:233-246](file://docs/en/architecture.md#L233-L246)
- [src/SiliconLife.Core/AI/ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [src/SiliconLife.Core/Tools/ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [docs/en/architecture.md:40-94](file://docs/en/architecture.md#L40-L94)
- [src/SiliconLife.Core/AI/ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [src/SiliconLife.Core/Tools/ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)

### Plugin-Based Extensibility
- IPlugin interface defines lifecycle hooks and metadata.
- PluginLoader scans directories, enforces security sandbox, and isolates plugin loading.
- Tools registered by plugins integrate into the ToolManager’s tool call loop.

```mermaid
classDiagram
class IPlugin {
+string Id
+string GetName(language)
+string Version
+string GetDescription(language)
+string GetAuthor(language)
+void OnLoad()
+void OnStart()
+void OnStop()
+void OnUnload()
}
class PluginLoader {
+LoadAll()
+NotifyAllStarted()
+UnloadAll()
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly)
+ScanAllPluginAssemblies()
+ExecuteTool(name, params, being, projectId)
}
PluginLoader --> IPlugin : "loads"
ToolManager --> IPlugin : "scans assemblies"
```

**Diagram sources**
- [src/SiliconLife.Core/Plugins/IPlugin.cs:21-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L75)
- [src/SiliconLife.Core/Tools/ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)

**Section sources**
- [docs/en/architecture.md:661-716](file://docs/en/architecture.md#L661-L716)
- [src/SiliconLife.Core/Plugins/IPlugin.cs:21-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L75)
- [src/SiliconLife.Core/Tools/ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)

### Web-Based Management Interface
- Built-in HTTP server with 24 controllers covering system, chat, configuration, permissions, knowledge, and more.
- Skin system with 7 themes and auto-discovery.
- Real-time updates via Server-Sent Events (SSE).
- First-run initialization wizard with AI client configuration metadata discovery.

```mermaid
sequenceDiagram
participant User as "User"
participant Browser as "Browser"
participant InitCtrl as "InitController"
participant Factory as "IAIClientFactory"
participant UI as "Skin/Components"
User->>Browser : "GET /init"
Browser->>InitCtrl : "Handle()"
InitCtrl->>UI : "Render Init Form"
User->>Browser : "Select AI Client Type"
Browser->>InitCtrl : "GET /init/ai-config-metadata?clientType=..."
InitCtrl->>Factory : "GetConfigKeysMetadata(language)"
Factory-->>InitCtrl : "Field Metadata + Options"
InitCtrl-->>Browser : "JSON Fields"
Browser->>UI : "Render Dynamic Config Fields"
```

**Diagram sources**
- [src/SiliconLife.App/Web/Controllers/InitController.cs:24-551](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L551)

**Section sources**
- [docs/en/README.md:44-49](file://docs/en/README.md#L44-L49)
- [src/SiliconLife.App/Web/Controllers/InitController.cs:24-551](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L551)

### Dual-Version Architecture
- SiliconLife.Default (Default): Console app, file-system JSON storage, immediate persistence, minimal dependencies.
- SiliconLife.Fast (Fast): Desktop app with SpeedyPack in-memory storage, tray support, hot reload, and enhanced UI.

```mermaid
graph TB
Default["SiliconLife.Default<br/>Console App<br/>File System JSON"]
Fast["SiliconLife.Fast<br/>Desktop App<br/>SpeedyPack .spk<br/>System Tray"]
Default --> FS["File System I/O"]
Fast --> SP["SpeedyPack Engine<br/>Memory Mapping + Async Write"]
```

**Diagram sources**
- [docs/en/README.md:68-114](file://docs/en/README.md#L68-L114)

**Section sources**
- [docs/en/README.md:68-114](file://docs/en/README.md#L68-L114)

## Dependency Analysis
External and internal dependencies:
- Microsoft.CodeAnalysis.CSharp powers Roslyn dynamic compilation.
- Playwright enables WebView automation.
- HttpListener provides the built-in web server.
- Projects are layered: Default and Fast depend on Core, Common, and App.

```mermaid
graph TB
Roslyn["Microsoft.CodeAnalysis.CSharp"]
Playwright["Playwright"]
HttpListener["HttpListener"]
SLCore["SiliconLife.Core"]
SLCommon["SiliconLife.Common"]
SLApp["SiliconLife.App"]
SLDefault["SiliconLife.Default"]
SLFast["SiliconLife.Fast"]
SLCore --> Roslyn
SLCommon --> Roslyn
SLCommon --> Playwright
SLApp --> HttpListener
SLDefault --> SLCore
SLDefault --> SLCommon
SLDefault --> SLApp
SLFast --> SLCore
SLFast --> SLCommon
SLFast --> SLApp
```

**Diagram sources**
- [src/SiliconLife.Core/SiliconLife.Core.csproj:14-16](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L14-L16)
- [src/SiliconLife.Common/SiliconLife.Common.csproj:18-23](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L18-L23)
- [src/SiliconLife.App/SiliconLife.App.csproj:3-6](file://src/SiliconLife.App/SiliconLife.App.csproj#L3-L6)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:3-7](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L7)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

**Section sources**
- [src/SiliconLife.Core/SiliconLife.Core.csproj:14-16](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L14-L16)
- [src/SiliconLife.Common/SiliconLife.Common.csproj:18-23](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L18-L23)
- [src/SiliconLife.App/SiliconLife.App.csproj:3-6](file://src/SiliconLife.App/SiliconLife.App.csproj#L3-L6)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:3-7](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L7)
- [src/SiliconLife.Fast/SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

## Performance Considerations
- Default version prioritizes data safety with immediate persistence and lower memory footprint.
- Fast version achieves extreme performance with SpeedyPack (in-memory directory mapping, entry cache, async write queue), reducing read latency by ~1000x and write latency by ~15000x compared to disk I/O.
- Concurrency improved by ~50x with optimized storage and UI architecture.
- Hot reload tool supports online updates without manual restarts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denials and AskUser prompts: Review frequency cache, Global ACL rules, and user confirmations via Web UI or IM.
- Dynamic compilation failures: Inspect security scan violations, unauthorized assembly references, and encrypted code decryption errors.
- Tool execution errors: Check ToolManager’s action-level permission filtering and effective permissions merging (global + project).
- Token usage anomalies: Use UsageController dashboard and TokenUsageAuditManager for insights.

**Section sources**
- [docs/en/security.md:167-221](file://docs/en/security.md#L167-L221)
- [docs/en/security.md:224-266](file://docs/en/security.md#L224-L266)
- [src/SiliconLife.Core/Tools/ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [docs/en/security.md:304-313](file://docs/en/security.md#L304-L313)

## Conclusion
Silicon Life Collective pioneers AI agent self-evolution through Roslyn dynamic compilation within a single-process, zero-dependency runtime. Its dual-version architecture balances security and performance, while the plugin system and web UI enable extensibility and easy management. The robust permission and security model, combined with high-performance storage and multi-agent orchestration, positions the platform for both experimentation and production use.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Target audience: Developers, researchers, and operators seeking a secure, extensible, and web-accessible AI agent platform.
- Innovation highlights: Self-evolving agents, layered security for dynamic compilation, dual-version design, and a comprehensive plugin ecosystem.

[No sources needed since this section provides general guidance]