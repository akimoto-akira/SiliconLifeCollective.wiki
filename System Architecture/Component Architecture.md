# Component Architecture

<cite>
**Referenced Files in This Document**
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.App.csproj](file://src/SiliconLife.App/SiliconLife.App.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [SiliconLife.Speedy.csproj](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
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

## Introduction
This document explains the layered component architecture of Silicon Life Collective. The system is organized into distinct layers—Core, Common, App, Default, Fast, and Speedy—each with well-defined responsibilities and clear separation of concerns. The architecture emphasizes modularity, extensibility, and testability through interfaces (ITool, IPlugin, SiliconBeingBase), dependency injection via ServiceLocator, and a builder pattern for hosting (CoreHost/CoreHostBuilder). Components interact through well-defined contracts, enabling independent development and deployment of features such as AI clients, storage backends, UI, and plugins.

## Project Structure
The solution is composed of multiple projects that form a layered architecture:
- Core: foundational abstractions, interfaces, runtime, and shared services
- Common: default implementations of silicon beings, tools, and utilities
- App: web UI, controllers, views, and skins
- Default: console-based host with filesystem-backed storage
- Fast: desktop host with SpeedyPack storage and tray UI
- Speedy: high-performance storage implementation

```mermaid
graph TB
subgraph "Core Layer"
CORE["SiliconLife.Core<br/>Interfaces, Contracts, Runtime"]
end
subgraph "Common Layer"
COMMON["SiliconLife.Common<br/>Default Implementations"]
end
subgraph "App Layer"
APP["SiliconLife.App<br/>Web UI & Controllers"]
end
subgraph "Default Host"
DEFAULT["SiliconLife.Default<br/>Console Host"]
end
subgraph "Fast Host"
FAST["SiliconLife.Fast<br/>Desktop Host"]
end
subgraph "Speedy Layer"
SPEEDY["SiliconLife.Speedy<br/>High-Performance Storage"]
end
DEFAULT --> CORE
DEFAULT --> COMMON
DEFAULT --> APP
FAST --> CORE
FAST --> COMMON
FAST --> APP
FAST --> SPEEDY
```

**Diagram sources**
- [SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)
- [SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.Speedy.csproj:1-29](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L1-L29)

**Section sources**
- [SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)
- [SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.Speedy.csproj:1-29](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L1-L29)

## Core Components
This section documents the primary interfaces and base classes that define the component contracts and capabilities.

- ITool: Defines the contract for tools that silicon beings can invoke via AI. It specifies the tool’s identity, description, localization, JSON schema for parameters, and execution semantics.
- IPlugin: Defines the lifecycle hooks for plugins—loading, starting, stopping, and unloading—enabling extensibility without modifying core code.
- SiliconBeingBase: Abstract base for silicon beings, exposing capabilities such as AI client integration, tool manager, permission manager, memory, tasks, timers, work notes, and a ticking lifecycle.

These contracts enable:
- Interface segregation: consumers depend on small, focused interfaces
- Dependency inversion: implementations are injected via ServiceLocator and CoreHostBuilder
- Extensibility: plugins and tools integrate through standardized contracts

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [SiliconBeingBase.cs:1-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L315)

## Architecture Overview
The system uses a layered architecture with explicit dependency directions:
- Core defines contracts and runtime primitives
- Common provides default implementations
- App adds UI and web infrastructure
- Default and Fast hosts bootstrap the system with different storage backends and UI paradigms
- Speedy provides a high-performance storage implementation

```mermaid
graph TB
SL_CORE["SiliconLife.Core"]
SL_COMMON["SiliconLife.Common"]
SL_APP["SiliconLife.App"]
SL_DEFAULT["SiliconLife.Default"]
SL_FAST["SiliconLife.Fast"]
SL_SPEEDY["SiliconLife.Speedy"]
SL_COMMON --> SL_CORE
SL_APP --> SL_CORE
SL_APP --> SL_COMMON
SL_DEFAULT --> SL_CORE
SL_DEFAULT --> SL_COMMON
SL_DEFAULT --> SL_APP
SL_FAST --> SL_CORE
SL_FAST --> SL_COMMON
SL_FAST --> SL_APP
SL_FAST --> SL_SPEEDY
```

**Diagram sources**
- [SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [SiliconLife.Common.csproj:14-16](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L14-L16)
- [SiliconLife.App.csproj:3-6](file://src/SiliconLife.App/SiliconLife.App.csproj#L3-L6)
- [SiliconLife.Default.csproj:3-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L6)
- [SiliconLife.Fast.csproj:3-8](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L8)
- [SiliconLife.Speedy.csproj:14-16](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L14-L16)

## Detailed Component Analysis

### Dependency Injection and Hosting
The hosting model uses a fluent builder (CoreHostBuilder) to assemble services and a singleton ServiceLocator to resolve them at runtime. CoreHost registers services, starts subsystems, and coordinates lifecycle events.

```mermaid
classDiagram
class CoreHostBuilder {
+SetConfig(config)
+SetStorage(storage)
+SetTimeStorage(timeStorage)
+SetChatSystem(chatSystem)
+SetAuditLogger(auditLogger)
+SetGlobalACL(globalAcl)
+SetIMProvider(provider)
+SetIMManager(imManager)
+SetBeingFactory(factory)
+SetDynamicBeingLoader(loader)
+SetTokenUsageAuditManager(manager)
+SetStreamCancellationManager(manager)
+SetPluginDirectory(path)
+Build() CoreHost
}
class CoreHost {
+StartAsync()
+StopAsync()
+ChatSystem
+IMManager
+BeingManager
+Config
+Storage
}
class ServiceLocator {
+Register(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+Clear()
+RegisterToolAssembly(assembly)
+ToolAssemblies
}
CoreHostBuilder --> CoreHost : "Build()"
CoreHost --> ServiceLocator : "Registers services"
CoreHost --> CoreHostBuilder : "Uses configured components"
```

**Diagram sources**
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

### Silicon Being Lifecycle and Agent Functionality
SiliconBeingBase defines the agent contract and lifecycle. DefaultSiliconBeing extends it to implement the tick loop, AI client management, and interaction with brain contexts. DefaultSiliconBeingFactory creates and configures beings, wiring storage, permissions, calendars, timers, and tools.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+bool IsUsingFallbackClient
+string SoulContent
+ToolManager ToolManager
+ToolActionPermissionConfig ToolActionPermissions
+PermissionManager PermissionManager
+ITimeStorage TimeStorage
+IStorage Storage
+Memory Memory
+TaskSystem TaskSystem
+TaskEnumerator TaskEnumerator
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+string BeingDirectory
+IWebViewCore GetWebView()
+void CloseWebView()
+bool IsCurator
+BeingActivity CurrentActivity
+bool IsCustomCompiled
+string CustomTypeName
+void Tick(TimeSpan deltaTime)
+void SaveState()
+bool LoadState()
}
class DefaultSiliconBeing {
+override BeingActivity CurrentActivity
+override void Tick(TimeSpan deltaTime)
+override void SaveState()
+override bool LoadState()
}
class DefaultSiliconBeingFactory {
+SiliconBeingBase CreateBeing(id, name)
+SiliconBeingBase LoadBeing(beingDirectory)
+IEnumerable~Guid~ DiscoverPersistedBeingIds()
}
SiliconBeingBase <|-- DefaultSiliconBeing
DefaultSiliconBeingFactory --> SiliconBeingBase : "Creates/Configures"
DefaultSiliconBeingFactory --> ToolManager : "Wires"
DefaultSiliconBeingFactory --> PermissionManager : "Wires"
DefaultSiliconBeingFactory --> Memory : "Wires"
DefaultSiliconBeingFactory --> TaskSystem : "Wires"
DefaultSiliconBeingFactory --> TimerSystem : "Wires"
DefaultSiliconBeingFactory --> WorkNoteSystem : "Wires"
```

**Diagram sources**
- [SiliconBeingBase.cs:1-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L315)
- [DefaultSiliconBeing.cs:1-930](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L1-L930)
- [DefaultSiliconBeingFactory.cs:1-259](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L1-L259)

**Section sources**
- [SiliconBeingBase.cs:1-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L315)
- [DefaultSiliconBeing.cs:1-930](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L1-L930)
- [DefaultSiliconBeingFactory.cs:1-259](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L1-L259)

### Tool System and Cross-Component Communication
ITool defines the tool contract. Tools are discovered and registered through ToolManager, which scans assemblies and plugin-provided types. ChatTool demonstrates cross-component communication by interacting with ChatSystem, IMManager, and ServiceLocator.

```mermaid
sequenceDiagram
participant Brain as "ContextManager"
participant Being as "SiliconBeingBase"
participant Tool as "ITool (e.g., ChatTool)"
participant Chat as "ChatSystem"
participant IM as "IMManager"
participant Loc as "Localization"
Brain->>Being : "Invoke tool call"
Being->>Tool : "Execute(callerId, parameters)"
Tool->>ServiceLocator : "Resolve ChatSystem"
Tool->>Chat : "AddMessage / GetOrCreateSession"
Tool->>IM : "SendMessageAsync"
IM-->>Tool : "Delivery acknowledged"
Tool-->>Being : "ToolResult"
Being-->>Brain : "Continue processing"
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ChatTool.cs:1-235](file://src/SiliconLife.Common/Tools/ChatTool.cs#L1-L235)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ChatTool.cs:1-235](file://src/SiliconLife.Common/Tools/ChatTool.cs#L1-L235)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

### Plugin Extensibility
IPlugin defines the plugin lifecycle. Plugins are loaded by PluginLoader and registered with ServiceLocator. They can register tools, services, and types during OnLoad/OnStart.

```mermaid
flowchart TD
Start(["Plugin Loaded"]) --> OnLoad["OnLoad()"]
OnLoad --> RegisterServices["Register services/types"]
RegisterServices --> OnStart["OnStart()"]
OnStart --> Running["Active"]
Running --> OnStop["OnStop()"]
OnStop --> OnUnload["OnUnload()"]
OnUnload --> End(["Unloaded"])
```

**Diagram sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [CoreHost.cs:134-140](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L134-L140)

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [CoreHost.cs:134-140](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L134-L140)

### Host Bootstrapping Patterns
Both Default and Fast hosts demonstrate consistent bootstrapping:
- Initialize logging and configuration
- Register TypeRegistry and ObjectFactory
- Load plugins and register tool assemblies
- Configure storage factories and path resolvers
- Initialize subsystems (ChatSystem, AuditLogger, TokenUsageAuditManager, WorkflowEngine, ProjectManager)
- Build CoreHost via CoreHostBuilder and start
- Optionally create and register the curator being
- Start web server and platform-specific UI (console or tray)

```mermaid
sequenceDiagram
participant Host as "Program.Main"
participant SL as "ServiceLocator"
participant Builder as "CoreHostBuilder"
participant HostInst as "CoreHost"
participant Plugins as "PluginLoader"
Host->>SL : "Register TypeRegistry, ObjectFactory"
Host->>Plugins : "LoadAll()"
Host->>SL : "RegisterToolAssembly(...)"
Host->>SL : "Register storage factories, path resolver, WebViewFactory"
Host->>Builder : "SetConfig/SetStorage/SetTimeStorage/..."
Builder-->>Host : "Build()"
Host->>HostInst : "StartAsync()"
HostInst->>SL : "Register services"
HostInst-->>Host : "Started"
```

**Diagram sources**
- [Program.cs (Default):62-176](file://src/SiliconLife.Default/Program.cs#L62-L176)
- [Program.cs (Fast):82-205](file://src/SiliconLife.Fast/Program.cs#L82-L205)
- [CoreHostBuilder.cs:64-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L64-L166)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)

**Section sources**
- [Program.cs (Default):62-176](file://src/SiliconLife.Default/Program.cs#L62-L176)
- [Program.cs (Fast):82-205](file://src/SiliconLife.Fast/Program.cs#L82-L205)
- [CoreHostBuilder.cs:64-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L64-L166)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)

## Dependency Analysis
The projects declare explicit dependencies to enforce layering:
- SiliconLife.Common depends on SiliconLife.Core
- SiliconLife.App depends on SiliconLife.Core and SiliconLife.Common
- SiliconLife.Default depends on SiliconLife.Core, SiliconLife.Common, and SiliconLife.App
- SiliconLife.Fast depends on SiliconLife.Core, SiliconLife.Common, SiliconLife.App, SiliconLife.Speedy, and its manager project
- SiliconLife.Speedy depends on SiliconLife.Core

```mermaid
graph LR
CORE["SiliconLife.Core"]
COMMON["SiliconLife.Common"]
APP["SiliconLife.App"]
DEFAULT["SiliconLife.Default"]
FAST["SiliconLife.Fast"]
SPEEDY["SiliconLife.Speedy"]
COMMON --> CORE
APP --> CORE
APP --> COMMON
DEFAULT --> CORE
DEFAULT --> COMMON
DEFAULT --> APP
FAST --> CORE
FAST --> COMMON
FAST --> APP
FAST --> SPEEDY
SPEEDY --> CORE
```

**Diagram sources**
- [SiliconLife.Common.csproj:14-16](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L14-L16)
- [SiliconLife.App.csproj:3-6](file://src/SiliconLife.App/SiliconLife.App.csproj#L3-L6)
- [SiliconLife.Default.csproj:3-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L6)
- [SiliconLife.Fast.csproj:3-8](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L8)
- [SiliconLife.Speedy.csproj:14-16](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L14-L16)

**Section sources**
- [SiliconLife.Common.csproj:14-16](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L14-L16)
- [SiliconLife.App.csproj:3-6](file://src/SiliconLife.App/SiliconLife.App.csproj#L3-L6)
- [SiliconLife.Default.csproj:3-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L6)
- [SiliconLife.Fast.csproj:3-8](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L8)
- [SiliconLife.Speedy.csproj:14-16](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L14-L16)

## Performance Considerations
- Storage backends: Default host uses filesystem storage; Fast host uses SpeedyPack for improved throughput. Choose the appropriate backend based on performance needs.
- Web view: WebView is created on-demand to minimize resource usage.
- Token usage and audit: Dedicated time-series storages reduce contention and improve scalability.
- Streaming: StreamCancellationManager supports cancellation of long-running AI streams to conserve resources.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Service not registered: Verify that the required service is registered in ServiceLocator during host startup. Check CoreHost registration steps and builder configuration.
- Plugin lifecycle issues: Ensure plugins implement IPlugin and are loaded by PluginLoader. Confirm OnLoad/OnStart/OnStop/OnUnload are invoked in order.
- Tool execution failures: Validate tool parameter schemas and required fields. Inspect ToolResult for failure reasons and logs.
- AI client configuration: Confirm AIClientType and configuration dictionaries are set correctly; the being rebuilds clients when changes are detected.

**Section sources**
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [CoreHost.cs:62-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L112)
- [IPlugin.cs:53-73](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L53-L73)
- [DefaultSiliconBeing.cs:440-570](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L440-L570)

## Conclusion
Silicon Life Collective employs a layered, modular architecture centered on clean interfaces and dependency injection. Core defines contracts; Common provides defaults; App adds UI; Default and Fast hosts bootstrap the system with different storage and UI stacks; Speedy optimizes persistence. The design enables independent development, clear contracts, and scalable hosting models.