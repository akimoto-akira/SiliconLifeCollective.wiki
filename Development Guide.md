# Development Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [HotReloadTool.cs](file://src/SiliconLife.Common/Tools/HotReloadTool.cs)
- [Program.cs (HotReload)](file://tools/HotReload/Program.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LosLogManager.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [SiliconLife.App.csproj](file://src/SiliconLife.App/SiliconLife.App.csproj)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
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
This guide provides a comprehensive development workflow for Silicon Life Collective. It covers environment setup, coding standards, project structure, plugin development, hot reload functionality, testing strategies, extension guidelines, contribution workflow, code review, release procedures, debugging, performance profiling, and best practices. The goal is to enable contributors to build, iterate, and extend the platform confidently and efficiently.

## Project Structure
The repository is organized as a multi-project solution with layered architecture:
- src/SiliconLife.Core: Interfaces, abstractions, runtime, and core services
- src/SiliconLife.Common: Shared implementations and cross-cutting concerns
- src/SiliconLife.Default: Console-based default implementation and entry point
- src/SiliconLife.Fast: Production-grade Windows Forms implementation
- src/SiliconLife.Speedy: High-performance storage engine
- src/SiliconLife.Speedy.Manager: Windows Forms tool for managing SpeedyPack archives
- src/SiliconLife.App: Web UI layer shared by Default and Fast
- tools/HotReload: Standalone updater for hot-reloading Fast builds
- docs/: Multi-language documentation

```mermaid
graph TB
sln["SiliconLifeCollective.sln"]
core["SiliconLife.Core"]
common["SiliconLife.Common"]
app["SiliconLife.App"]
def["SiliconLife.Default"]
fast["SiliconLife.Fast"]
speedy["SiliconLife.Speedy"]
smgr["SiliconLife.Speedy.Manager"]
hot["tools/HotReload"]
sln --> core
sln --> common
sln --> app
sln --> def
sln --> fast
sln --> speedy
sln --> smgr
sln --> hot
common --> core
app --> core
app --> common
def --> core
def --> common
def --> app
fast --> core
fast --> common
fast --> app
speedy --> core
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)
- [SiliconLife.App.csproj:1-15](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L15)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Common.csproj:1-36](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L36)
- [SiliconLife.Default.csproj:1-29](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L29)

**Section sources**
- [development-guide.md:11-33](file://docs/en/development-guide.md#L11-L33)
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)

## Core Components
Key runtime and infrastructure components:
- ServiceLocator: Global registry for services and per-being permission managers
- CoreHost: Lifecycle orchestration, service registration, and startup/shutdown
- MainLoop: Central scheduler with watchdog, timeouts, and circuit breakers
- PermissionManager: Five-level permission chain (curator, frequency cache, ACL, callback, ask handler)
- ITool: Contract for tools invoked by silicon beings
- LogManager: Centralized logging with providers and read support
- HotReloadTool and HotReload.exe: Self-hosted hot reload pipeline for Fast

**Section sources**
- [ServiceLocator.cs:20-161](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L161)
- [CoreHost.cs:22-168](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L168)
- [MainLoop.cs:18-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L374)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [LogManager.cs:21-398](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L398)
- [HotReloadTool.cs:30-283](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L283)
- [Program.cs (HotReload):32-409](file://tools/HotReload/Program.cs#L32-L409)

## Architecture Overview
The platform follows a body-brain architecture:
- Body: DefaultSiliconBeing maintains alive state and detects trigger scenarios
- Brain: ContextManager loads history, calls AI, executes tools, and persists responses

```mermaid
graph TB
subgraph "Runtime"
corehost["CoreHost"]
mainloop["MainLoop"]
servicelocator["ServiceLocator"]
end
subgraph "Agents"
being["SiliconBeingBase"]
brain["ContextManager"]
end
subgraph "Infrastructure"
tools["ITool"]
perm["PermissionManager"]
log["LogManager"]
end
corehost --> servicelocator
corehost --> mainloop
mainloop --> being
being --> brain
brain --> tools
brain --> perm
tools --> log
```

**Diagram sources**
- [CoreHost.cs:22-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L136)
- [MainLoop.cs:18-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L170)
- [ServiceLocator.cs:20-107](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L107)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [LogManager.cs:21-158](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L158)

## Detailed Component Analysis

### Hot Reload Pipeline
Hot reload enables self-updating of the Fast build:
- HotReloadTool compiles SiliconLife.Fast and optionally launches HotReload.exe
- HotReload.exe performs graceful shutdown, copies files, and restarts Fast

```mermaid
sequenceDiagram
participant Curator as "Silicon Curator"
participant Tool as "HotReloadTool"
participant Dotnet as "dotnet CLI"
participant Updater as "HotReload.exe"
participant Fast as "SiliconLife.Fast"
Curator->>Tool : Invoke hot_reload(action, ...)
Tool->>Dotnet : Build project (Debug/Release)
Dotnet-->>Tool : Build result
alt action == "execute"
Tool->>Updater : Launch with --source and --port
Updater->>Fast : POST /api/system/shutdown
Fast-->>Updater : Acknowledged
Updater->>Updater : Wait for process exit
Updater->>Updater : Copy files (skip self)
Updater->>Fast : Start new process
else action == "build_only"
Tool->>Updater : Launch with --build-only
Updater->>Updater : Copy files only
end
```

**Diagram sources**
- [HotReloadTool.cs:102-195](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L102-L195)
- [Program.cs (HotReload):91-112](file://tools/HotReload/Program.cs#L91-L112)
- [Program.cs (HotReload):118-176](file://tools/HotReload/Program.cs#L118-L176)
- [Program.cs (HotReload):240-275](file://tools/HotReload/Program.cs#L240-L275)
- [Program.cs (HotReload):293-318](file://tools/HotReload/Program.cs#L293-L318)

**Section sources**
- [HotReloadTool.cs:30-283](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L283)
- [Program.cs (HotReload):32-409](file://tools/HotReload/Program.cs#L32-L409)

### Permission Chain
Permission evaluation follows a five-level chain with caching and user prompts:
- Curator bypass
- UserFrequencyCache (memory-only)
- IPermissionCallback (domain-specific)
- IPermissionAskHandler (IM inquiry for curators)
- GlobalACL (default deny for non-curators)

```mermaid
flowchart TD
Start(["Permission Check"]) --> Curator{"Is Curator?"}
Curator --> |Yes| AskHandler{"Has Ask Handler?"}
AskHandler --> |Yes| UserPrompt["Ask User via IM"]
UserPrompt --> Cache["Record in Frequency Cache"]
Cache --> Decision1{"Allowed?"}
Decision1 --> |Yes| Allow1["Allow"]
Decision1 --> |No| Deny1["Deny"]
AskHandler --> |No| Deny2["Default Deny"]
Curator --> |No| Callback{"Has Callback?"}
Callback --> |Yes| EvalCallback["Evaluate Callback"]
EvalCallback --> AskUser{"Result == AskUser?"}
AskUser --> |Yes| GlobalACL["Check Global ACL"]
AskUser --> |No| Decision2{"Allowed?"}
Decision2 --> |Yes| Allow2["Allow"]
Decision2 --> |No| Deny3["Deny"]
Callback --> |No| GlobalACL
GlobalACL --> Decision3{"Allowed?"}
Decision3 --> |Yes| Allow3["Allow"]
Decision3 --> |No| Deny4["Deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)

### Main Loop Scheduler
The main loop provides clock-based time-slice scheduling with watchdog, timeouts, and circuit breakers.

```mermaid
flowchart TD
Init(["Start MainLoop"]) --> Running{"Running?"}
Running --> |No| Exit(["Stop"])
Running --> |Yes| Heartbeat["Update Heartbeat"]
Heartbeat --> ExecuteTick["ExecuteTick(deltaTime)"]
ExecuteTick --> PreCallbacks["Run Pre-Tick Callbacks"]
PreCallbacks --> BeingTick["SiliconBeingManager.Tick"]
BeingTick --> TickObjects["Iterate TickObjects (sorted by priority)"]
TickObjects --> TimeoutCheck{"Timeout?"}
TimeoutCheck --> |No| RecordOK["Clear Timeout Count"]
TimeoutCheck --> |Yes| IncTimeout["Increment Timeout Count"]
IncTimeout --> MaxTimeout{"Timeout Count >= Max?"}
MaxTimeout --> |Yes| TripCB["Trip Circuit Breaker (cooldown)"]
MaxTimeout --> |No| Continue["Continue"]
RecordOK --> Continue
TripCB --> Continue
Continue --> PostCallbacks["Run Post-Tick Callbacks"]
PostCallbacks --> Sleep["Sleep until next tick"]
Sleep --> Running
```

**Diagram sources**
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [MainLoop.cs:314-373](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L314-L373)

**Section sources**
- [MainLoop.cs:18-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L374)

### Service Locator Pattern
Centralized service registration and retrieval across the system.

```mermaid
classDiagram
class ServiceLocator {
+Instance : ServiceLocator
+Register(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
+Clear()
}
class CoreHost {
+StartAsync()
+StopAsync()
}
class ChatSystem
class IMManager
class SiliconBeingManager
class AuditLogger
class GlobalACL
class ISiliconBeingFactory
class DynamicBeingLoader
class TokenUsageAuditManager
class StreamCancellationManager
CoreHost --> ServiceLocator : "registers services"
ServiceLocator --> ChatSystem : "Get<T>()"
ServiceLocator --> IMManager : "Get<T>()"
ServiceLocator --> SiliconBeingManager : "Get<T>()"
ServiceLocator --> AuditLogger : "Get<T>()"
ServiceLocator --> GlobalACL : "Get<T>()"
ServiceLocator --> ISiliconBeingFactory : "Get<T>()"
ServiceLocator --> DynamicBeingLoader : "Get<T>()"
ServiceLocator --> TokenUsageAuditManager : "Get<T>()"
ServiceLocator --> StreamCancellationManager : "Get<T>()"
```

**Diagram sources**
- [ServiceLocator.cs:20-161](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L161)
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)

**Section sources**
- [ServiceLocator.cs:20-161](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L161)
- [CoreHost.cs:22-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L136)

### Tool System
Tools are auto-discovered via reflection and implement ITool. They receive caller identity and parameters, returning structured results.

```mermaid
classDiagram
class ITool {
+Name : string
+Description : string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolResult {
+Success : bool
+Output : object
}
class HotReloadTool {
+Name
+Description
+GetDisplayName(language)
+GetParameterSchema()
+Execute(callerId, parameters) ToolResult
}
ITool <|.. HotReloadTool
ToolResult <.. HotReloadTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [HotReloadTool.cs:30-101](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L101)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [HotReloadTool.cs:30-283](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L283)

### Logging Infrastructure
LogManager aggregates providers and distributes log entries, supports reading logs, and applies global minimum levels.

```mermaid
classDiagram
class LogManager {
+Instance : LogManager
+GlobalMinimumLevel : LogLevel
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category) ILogger
+GetLogger<T>()
+GetLogger(type)
+DistributeLog(entry)
+Flush()
+Clear()
+ReadLogs(start, end, beingId, systemOnly, levelFilter, maxCount) List<LogEntry>
}
class ILoggerProvider
class ILogger
class LogEntry {
+Timestamp : DateTime
+Level : LogLevel
+Category : string
+Message : string
+Exception : Exception
+BeingId : Guid?
}
LogManager --> ILoggerProvider : "manages"
LogManager --> ILogger : "creates"
ILogger <|.. LoggerImpl
LogManager --> LogEntry : "distributes"
```

**Diagram sources**
- [LogManager.cs:21-398](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L398)

**Section sources**
- [LogManager.cs:21-398](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L398)

### Default Implementation Bootstrap
The Default entry point initializes configuration, logging, storage, routers, IM, and hosts the system.

```mermaid
sequenceDiagram
participant App as "Default.Program"
participant Config as "Config"
participant Log as "LogManager"
participant Plugin as "PluginLoader"
participant Store as "Storage Factories"
participant Router as "Router"
participant Host as "CoreHost"
participant Web as "WebHost"
App->>Log : Add ConsoleLoggerProvider
App->>Config : Initialize + LoadConfig
App->>Log : Add FileSystemLoggerProvider
App->>Plugin : LoadAll()
App->>Store : Register IStorage/IWorkNoteStorage factories
App->>Router : SetInitialized + RegisterControllers
App->>Host : Build + StartAsync
App->>Web : StartAsync(port)
Web-->>App : Started on port
```

**Diagram sources**
- [Program.cs (Default):45-193](file://src/SiliconLife.Default/Program.cs#L45-L193)
- [Program.cs (Default):195-272](file://src/SiliconLife.Default/Program.cs#L195-L272)

**Section sources**
- [Program.cs (Default):31-373](file://src/SiliconLife.Default/Program.cs#L31-L373)

## Dependency Analysis
Project dependencies and roles:
- SiliconLife.Default depends on Core, Common, and App
- SiliconLife.Fast depends on Core, Common, and App
- SiliconLife.Common depends on Core
- SiliconLife.App depends on Core and Common
- SiliconLife.Speedy depends on Core
- HotReload tool is a separate project and standalone executable

```mermaid
graph LR
core["SiliconLife.Core"]
common["SiliconLife.Common"]
app["SiliconLife.App"]
def["SiliconLife.Default"]
fast["SiliconLife.Fast"]
speedy["SiliconLife.Speedy"]
hot["tools/HotReload"]
def --> core
def --> common
def --> app
fast --> core
fast --> common
fast --> app
common --> core
app --> core
app --> common
speedy --> core
hot -.-> fast
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)
- [SiliconLife.Default.csproj:1-29](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L29)
- [SiliconLife.App.csproj:1-15](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L15)
- [SiliconLife.Common.csproj:1-36](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L36)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)

**Section sources**
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)
- [SiliconLife.Default.csproj:1-29](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L29)
- [SiliconLife.App.csproj:1-15](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L15)
- [SiliconLife.Common.csproj:1-36](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L36)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)

## Performance Considerations
- Storage system
  - Default version: file-based JSON storage
  - Fast version: SpeedyPack in-memory storage engine with asynchronous writes
  - Time-indexed queries via ITimeStorage
- Main loop scheduler
  - Clock-based time-slice fairness
  - Watchdog timers for stuck operations
  - Circuit breakers to prevent cascading failures
- Logging throughput
  - Provider-based distribution with global minimum level filtering
  - Read support across providers for diagnostics

**Section sources**
- [development-guide.md:429-443](file://docs/en/development-guide.md#L429-L443)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

## Troubleshooting Guide
Common issues and resolutions:
- Hot reload fails
  - Ensure HotReload.exe exists and is built
  - Verify source/target paths and port
  - Confirm graceful shutdown endpoint responds
- Permission denied unexpectedly
  - Check frequency cache, callback, and Global ACL rules
  - Validate curator vs non-curator path
- Main loop hangs
  - Watchdog restarts the main thread if heartbeat stops
  - Inspect long-running TickObject implementations
- Logging not appearing
  - Adjust GlobalMinimumLevel
  - Verify provider registration order

**Section sources**
- [Program.cs (HotReload):118-176](file://tools/HotReload/Program.cs#L118-L176)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)

## Conclusion
This guide outlined the development environment, architecture, coding standards, and operational patterns for Silicon Life Collective. By following the contribution workflow, leveraging the hot reload pipeline, and adhering to the permission and logging models, contributors can safely extend the platform, develop new silicon beings, and build custom tools.

## Appendices

### Development Environment Setup
- Install .NET 9 SDK
- Restore and build the solution
- Run tests
- Start Default or Fast depending on your contribution focus

**Section sources**
- [development-guide.md:304-326](file://docs/en/development-guide.md#L304-L326)
- [contributing.md:42-56](file://docs/en/contributing.md#L42-L56)

### Coding Standards
- Naming conventions: PascalCase for classes, interfaces prefixed with I, implementations ending with interface name, tools ending with Tool, ViewModels ending with ViewModel
- Code organization by feature domains (AI, Calendar, Localization, Security, SiliconBeing, Tools, Web, WebView)
- Documentation: XML comments for public APIs, Apache 2.0 license headers, .NET 9 implicit usings and nullable reference types

**Section sources**
- [development-guide.md:254-301](file://docs/en/development-guide.md#L254-L301)

### Extension Guidelines
- Tools: Implement ITool, auto-discovered via reflection
- AI Clients: Implement IAIClient and factory, auto-registered
- Storage Backends: Implement IStorage and ITimeStorage
- Plugins: Implement IPlugin and/or ITool in a separate assembly; placed in plugins directory
- Skins: Implement ISkin, auto-discovered by SkinManager

**Section sources**
- [development-guide.md:74-251](file://docs/en/development-guide.md#L74-L251)

### Testing Strategies
- Unit tests: Validate tool execution and edge cases
- Integration tests: Simulate AI-tool-permission-storage workflows
- Manual testing: UI changes across browsers and responsiveness

**Section sources**
- [development-guide.md:389-428](file://docs/en/development-guide.md#L389-L428)
- [contributing.md:256-290](file://docs/en/contributing.md#L256-L290)

### Contribution Workflow
- Fork, branch, commit with conventional commits, push, open PR
- Follow code style, add tests, update docs
- PR title/description aligned with commit format

**Section sources**
- [contributing.md:79-151](file://docs/en/contributing.md#L79-L151)
- [contributing.md:154-192](file://docs/en/contributing.md#L154-L192)

### Code Review and Release Procedures
- Review focuses on code quality, testing, documentation, and compatibility
- Maintain backward compatibility and semantic versioning
- Recognitions in README, release notes, and docs

**Section sources**
- [contributing.md:315-344](file://docs/en/contributing.md#L315-L344)
- [contributing.md:398-420](file://docs/en/contributing.md#L398-L420)

### Debugging and Profiling
- Use ServiceLocator to register and retrieve services
- Utilize LogManager for structured logging
- Monitor MainLoop performance and circuit breaker behavior
- Enable console and file logging providers during development

**Section sources**
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [LogManager.cs:109-158](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L158)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [Program.cs (Default):39-43](file://src/SiliconLife.Default/Program.cs#L39-L43)

### Best Practices
- Always validate permissions before executing operations
- Use Service Locator for global services
- Separate body (state/trigger) from brain (AI/tool execution)
- Implement robust error handling and logging

**Section sources**
- [development-guide.md:444-488](file://docs/en/development-guide.md#L444-L488)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)