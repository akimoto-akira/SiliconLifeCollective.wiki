# Development & Extension Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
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
This guide provides comprehensive development and extension documentation for Silicon Life Collective. It covers environment setup, build processes, contribution guidelines, and deep dives into the ServiceLocator pattern, dependency injection, and extension points across the framework. You will learn how to create custom silicon beings, develop new tools, integrate AI clients, and extend the web interface. It also includes coding standards, testing strategies, debugging techniques, performance optimization guidelines, and step-by-step tutorials for common extension scenarios.

## Project Structure
The repository is organized into a core abstraction library and a default implementation with concrete services and UI:

- src/SiliconLife.Core: Interfaces, abstractions, runtime, security, AI, storage, tools, and the ServiceLocator.
- src/SiliconLife.Default: Concrete implementations (AI clients, storage, executors, localization, logging, web UI), and the application entry point Program.cs.

```mermaid
graph TB
subgraph "Core"
CORE["SiliconLife.Core"]
SL["ServiceLocator"]
SB["SiliconBeingBase"]
TM["ToolManager"]
IA["IAIClient"]
ST["IStorage"]
PM["PermissionManager"]
CH["CoreHost"]
end
subgraph "Default"
DEF["SiliconLife.Default"]
PRG["Program.cs"]
CAL["CalendarTool"]
OLA["OllamaClient"]
FSS["FileSystemStorage"]
BEC["BeingController"]
end
DEF --> CORE
PRG --> CH
CH --> SL
SB --> TM
SB --> PM
IA --> OLA
ST --> FSS
BEC --> SL
CAL --> TM
```

**Diagram sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)
- [Program.cs:1-295](file://src/SiliconLife.Default/Program.cs#L1-L295)
- [CoreHost.cs:1-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L147)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [SiliconBeingBase.cs:1-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L169)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [CalendarTool.cs:1-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L1-L368)
- [OllamaClient.cs:1-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L1-L644)
- [FileSystemStorage.cs:1-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L120)
- [BeingController.cs:1-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L1-L398)

**Section sources**
- [README.md:1-30](file://README.md#L1-L30)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Core Components
- ServiceLocator: Global registry and retrieval of services and per-being permission managers. Provides thread-safe registration and lookup, plus lifecycle hooks for clearing.
- SiliconBeingBase: Base class for silicon beings with identity, soul content, tool/permission/memory/task/timer systems, and ticking lifecycle.
- ToolManager: Reflection-based tool discovery and execution, with separate scans for normal vs. curator-only tools.
- ITool: Contract for tools invoked by AI; includes name, description, localization, JSON Schema parameter definition, and synchronous execution.
- IAIClient: Contract for AI clients supporting chat, generation, and streaming; includes endpoint, model, and streaming mode metadata.
- IStorage: Key-value storage abstraction with JSON serialization and existence checks.
- CoreHost: Application host that registers services into ServiceLocator, starts MainLoop, and orchestrates graceful shutdown.
- Program: Application entry point that initializes configuration, logging, storage, chat system, audit logger, token usage audit, ACL, IM provider, IM manager, factory, and dynamic loader; then starts CoreHost and the web server.

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [SiliconBeingBase.cs:1-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L169)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [CoreHost.cs:1-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L147)
- [Program.cs:1-295](file://src/SiliconLife.Default/Program.cs#L1-L295)

## Architecture Overview
Silicon Life Collective follows a Body-Brain architecture:
- Body: SiliconBeingBase and its subsystems (Memory, TaskSystem, TimerSystem) manage state and triggers.
- Brain: ContextManager (referenced in documentation) orchestrates AI interactions, tool execution, and persistence.

The system enforces a strict dependency direction: SiliconLife.Default depends on SiliconLife.Core. Services are registered globally via ServiceLocator and retrieved by components at runtime.

```mermaid
classDiagram
class ServiceLocator {
+Instance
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
class SiliconBeingBase {
+Id
+Name
+AIClient
+AIClientType
+AIClientConfig
+IsUsingFallbackClient
+SoulContent
+ToolManager
+PermissionManager
+TimeStorage
+Memory
+TaskSystem
+TimerSystem
+BeingDirectory
+IsCurator
+IsIdle
+IsCustomCompiled
+CustomTypeName
+Tick(deltaTime)
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly)
+ScanAssemblyAll(assembly)
+GetToolDefinitions()
+ExecuteTool(name, callerId, parameters)
+GetTool(name)
+HasTool(name)
+GetToolNames()
}
class ITool {
<<interface>>
+Name
+Description
+GetDisplayName(language)
+GetParameterSchema()
+Execute(callerId, parameters)
}
class IAIClient {
<<interface>>
+Endpoint
+DefaultModel
+StreamingMode
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
}
class IStorage {
<<interface>>
+Read<T>(key)
+Write<T>(key, data)
+Exists(key)
+Delete(key)
}
class PermissionManager {
+CheckPermission(callerId, permissionType, resource)
+SetCustomCallback(callback)
+ResetCallback()
}
CoreHost --> ServiceLocator : "registers services"
SiliconBeingBase --> ToolManager : "owns"
SiliconBeingBase --> PermissionManager : "owns"
ToolManager --> ITool : "manages"
SiliconBeingBase --> IAIClient : "uses"
CoreHost --> IStorage : "sets"
```

**Diagram sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [CoreHost.cs:1-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L147)
- [SiliconBeingBase.cs:1-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L169)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)

## Detailed Component Analysis

### ServiceLocator Pattern and Dependency Injection
- Centralized registry: Register services and retrieve them by type.
- Per-being permission managers: Separate registries keyed by silicon being GUID.
- Thread safety: Internal locking ensures safe concurrent access.
- Lifecycle: Clear() is called during shutdown to release resources.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant Chat as "ChatSystem"
participant IM as "IMManager"
participant SM as "SiliconBeingManager"
Host->>SL : Register<ChatSystem>(chat)
Host->>SL : Register<IMManager>(im)
Host->>SL : Register<SiliconBeingManager>(manager)
SL-->>Host : services registered
Host->>SL : Get<ChatSystem>()
SL-->>Host : ChatSystem instance
Host->>SL : Get<IMManager>()
SL-->>Host : IMManager instance
Host->>SL : Get<SiliconBeingManager>()
SL-->>Host : SiliconBeingManager instance
```

**Diagram sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [ServiceLocator.cs:68-119](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L119)

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [CoreHost.cs:1-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L147)

### Silicon Being Lifecycle and Systems
- Identity and soul: Each being has a unique ID, name, and soul content persisted to disk.
- Systems: ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem are owned by each being.
- Ticking: Bodies react to triggers and schedule tasks; brains orchestrate AI and tool execution.

```mermaid
flowchart TD
Start(["Being Tick"]) --> CheckIdle["Check IsIdle"]
CheckIdle --> |Idle| Sleep["Sleep until trigger"]
CheckIdle --> |Active| Decide["Brain decides next action"]
Decide --> ToolCall{"Tool call?"}
ToolCall --> |Yes| ExecTool["ToolManager.ExecuteTool(...)"]
ExecTool --> FeedBack["Feed result back to AI"]
FeedBack --> Decide
ToolCall --> |No| AIStep["AIResponse -> ToolCalls?"]
AIStep --> |Yes| ExecTool
AIStep --> |No| Persist["Persist state/memories"]
Persist --> End(["Tick End"])
```

**Diagram sources**
- [SiliconBeingBase.cs:167-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L167-L168)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

**Section sources**
- [SiliconBeingBase.cs:1-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L1-L169)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)

### Tool System: Discovery, Definition, Execution
- Discovery: ToolManager scans assemblies for ITool implementations; respects [SiliconManagerOnly] for curator-only vs. shared tools.
- Definition: Tools expose JSON Schema parameter definitions for AI function calling.
- Execution: ToolManager routes by name and invokes ITool.Execute with caller ID and parameters.

```mermaid
sequenceDiagram
participant Brain as "ContextManager"
participant TM as "ToolManager"
participant AI as "IAIClient"
participant Tool as "ITool"
Brain->>AI : Chat(... with tool definitions ...)
AI-->>Brain : AIResponse{ToolCalls}
Brain->>TM : ExecuteTool(name, callerId, params)
TM->>Tool : Execute(callerId, parameters)
Tool-->>TM : ToolResult
TM-->>Brain : ToolResult
Brain->>AI : Feed tool result as tool role message
AI-->>Brain : Final AIResponse
```

**Diagram sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ITool.cs:44-51](file://src/SiliconLife.Core/Tools/ITool.cs#L44-L51)
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)

**Section sources**
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [CalendarTool.cs:1-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L1-L368)

### AI Client Integration: OllamaClient Example
- Implements IAIClient with chat, generation, and streaming modes.
- Maps core message roles and tool calls to Ollama’s native format.
- Handles model loading retries and streaming token accumulation.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant AI as "IAIClient (OllamaClient)"
participant Net as "HTTP Client"
Caller->>AI : ChatAsync(AIRequest{messages, tools})
AI->>Net : POST /api/chat (JSON)
Net-->>AI : Streamed chunks
AI-->>Caller : IAsyncEnumerable<AIResponse>
AI-->>Caller : Final AIResponse(IsStreamFinal=true)
```

**Diagram sources**
- [OllamaClient.cs:176-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L466)
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)

**Section sources**
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [OllamaClient.cs:1-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L1-L644)

### Storage Abstraction and Implementation
- IStorage defines typed Read/Write/Exists/Delete with JSON serialization.
- FileSystemStorage stores each key as a single-line JSON file under a base directory, with path sanitization.

```mermaid
flowchart TD
Req["Write<T>(key, data)"] --> Serialize["Serialize to JSON"]
Serialize --> EnsureDir["Ensure directory exists"]
EnsureDir --> WriteAll["WriteAllText(key.json, line + newline)"]
WriteAll --> Done["Done"]
ReadReq["Read<T>(key)"] --> FilePath["Resolve file path"]
FilePath --> Exists{"File exists?"}
Exists --> |No| ReturnDefault["Return default(T)"]
Exists --> |Yes| ReadLine["Read first non-empty line"]
ReadLine --> Deserialize["Deserialize to T"]
Deserialize --> ReturnT["Return T"]
```

**Diagram sources**
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)
- [FileSystemStorage.cs:53-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L84)

**Section sources**
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [FileSystemStorage.cs:1-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L120)

### Web Interface Extension Points
- Controllers use ServiceLocator to access SiliconBeingManager and SkinManager.
- BeingController demonstrates dynamic discovery of IAIClientFactory types and renders AI configuration UI.
- Routing and skins are registered globally and discoverable.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Ctrl as "BeingController"
participant SL as "ServiceLocator"
participant BM as "SiliconBeingManager"
participant SKM as "SkinManager"
Client->>Router : GET /beings
Router->>Ctrl : Dispatch
Ctrl->>SL : Get<SiliconBeingManager>()
SL-->>Ctrl : BM
Ctrl->>SL : GetService<SkinManager>()
SL-->>Ctrl : SKM
Ctrl->>SKM : GetSkin()
SKM-->>Ctrl : ISkin
Ctrl-->>Client : Rendered HTML
```

**Diagram sources**
- [BeingController.cs:25-30](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L25-L30)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

**Section sources**
- [BeingController.cs:1-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L1-L398)
- [Program.cs:1-295](file://src/SiliconLife.Default/Program.cs#L1-L295)

### Permission System and Audit
- PermissionManager enforces a five-level chain: UserFrequencyCache, IPermissionCallback, Curator AskUser via IM, GlobalACL, default deny.
- Audit logs are forwarded to AuditLogger via ServiceLocator.

```mermaid
flowchart TD
Start(["CheckPermission(callerId, type, resource)"]) --> Cache["UserFrequencyCache.Query"]
Cache --> |Hit| Audit1["AuditLog + Return"]
Cache --> |Miss| Callback["IPermissionCallback.Evaluate"]
Callback --> |Allowed/Denied| Audit2["AuditLog + Return"]
Callback --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record to UserFrequencyCache"]
Record --> Audit3["AuditLog + Return"]
Curator --> |No| ACL["GlobalACL.Query"]
ACL --> |Hit| Audit4["AuditLog + Return"]
ACL --> |Miss| Deny["AuditLog + Deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)

## Dependency Analysis
- Project references: SiliconLife.Default references SiliconLife.Core; both projects target .NET 9 with implicit usings and nullable enabled.
- Runtime dependencies include Microsoft.CodeAnalysis.CSharp for compilation features.
- Default implementation depends on concrete services (OllamaClient, FileSystemStorage, Web UI) and registers them into ServiceLocator.

```mermaid
graph LR
SL_CORE[".csproj (Core)"] --> NET["TargetFramework=net9.0"]
SL_DEF[".csproj (Default)"] --> CORE_REF["ProjectReference Core"]
SL_DEF --> NET
SL_DEF --> PKG["PackageReference Microsoft.CodeAnalysis.CSharp"]
SL_CORE --> PKG2["PackageReference Microsoft.CodeAnalysis.CSharp"]
```

**Diagram sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

**Section sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Performance Considerations
- Storage prioritizes functionality over performance; file-based JSON storage is used by default with directory-based time indexing.
- MainLoop scheduler uses tick-based time-slicing, watchdog timers, and circuit breakers to prevent cascading failures.
- Tool execution and AI streaming should leverage asynchronous patterns to avoid blocking the main loop.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Environment setup: Ensure .NET 9 SDK is installed; restore and build the solution; run tests; use debug configuration for local runs.
- Logging: Console and file providers are registered early; inspect logs for startup, permission decisions, and AI client errors.
- AI client connectivity: For OllamaClient, verify endpoint and model availability; handle model loading retries and timeouts.
- Tool discovery: Confirm tools implement ITool and are discoverable via reflection; check for missing parameter schemas or invalid tool names.
- Web UI: Ensure Router and SkinManager are registered; verify controller routing and view rendering.

**Section sources**
- [development-guide.md:234-271](file://docs/en/development-guide.md#L234-L271)
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)
- [OllamaClient.cs:227-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L227-L242)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [BeingController.cs:32-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L32-L57)

## Conclusion
Silicon Life Collective offers a robust, extensible framework for building silicon beings with AI-driven tooling, secure permissions, and a customizable web interface. By leveraging ServiceLocator for global service registration, reflection-based tool discovery, and modular AI client integrations, developers can rapidly extend functionality while maintaining compatibility with core updates. Follow the coding standards, testing strategies, and contribution guidelines to ensure high-quality extensions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Development Environment Setup
- Install .NET 9 SDK.
- Restore dependencies and build the solution.
- Run tests to validate the environment.
- Use Debug configuration for local runs.

**Section sources**
- [development-guide.md:234-271](file://docs/en/development-guide.md#L234-L271)

### Coding Standards and Best Practices
- Naming conventions: Classes use PascalCase with functional prefixes; interfaces start with I; implementations end with the interface name; tools end with Tool; ViewModels end with ViewModel.
- Code organization: Feature-based grouping under SiliconLife.Default (AI, Calendar, Config, Executors, IM, Localization, Logging, Runtime, Security, SiliconBeing, Storage, Tools, Web).
- Documentation: All public APIs require XML documentation; follow Apache 2.0 license headers; leverage .NET 9 features.

**Section sources**
- [development-guide.md:195-231](file://docs/en/development-guide.md#L195-L231)

### Testing Strategies
- Unit tests: Validate individual tool logic and service behavior.
- Integration tests: End-to-end flows including AI tool calls, tool execution, permission validation, and storage operations.
- Manual testing: For UI changes, test across browsers, responsiveness, and accessibility.

**Section sources**
- [development-guide.md:319-350](file://docs/en/development-guide.md#L319-L350)
- [contributing.md:225-258](file://docs/en/contributing.md#L225-L258)

### Debugging Techniques
- Use Debug configuration and console/file logging to trace service registration, permission decisions, and AI interactions.
- For streaming AI responses, observe incremental yields and final token counts.
- Inspect tool parameter schemas and execution results for mismatches.

**Section sources**
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)
- [OllamaClient.cs:320-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L320-L466)
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)

### Step-by-Step Tutorials

#### Tutorial 1: Add a New Tool
- Create a class implementing ITool in SiliconLife.Default/Tools/.
- Define Name, Description, GetDisplayName, GetParameterSchema, and Execute.
- Tools are auto-discovered; no manual registration required.
- Optionally mark as manager-only using the SiliconManagerOnly attribute.

**Section sources**
- [development-guide.md:61-96](file://docs/en/development-guide.md#L61-L96)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)

#### Tutorial 2: Add a New AI Client
- Implement IAIClient in SiliconLife.Default/AI/.
- Provide Chat/ChatAsync/ChatStreamAsync and Generate/GenerateAsync.
- Create a factory implementing IAIClientFactory.
- Clients are auto-discovered; register via ServiceLocator during host startup.

**Section sources**
- [development-guide.md:97-143](file://docs/en/development-guide.md#L97-L143)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [OllamaClient.cs:1-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L1-L644)

#### Tutorial 3: Add a New Storage Backend
- Implement IStorage and ITimeStorage in SiliconLife.Default/Storage/.
- Provide Read/Write/Exists/Delete and time-indexed queries.
- Register the storage instance into ServiceLocator during host initialization.

**Section sources**
- [development-guide.md:144-167](file://docs/en/development-guide.md#L144-L167)
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [CoreHost.cs:57-106](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L106)

#### Tutorial 4: Extend the Web Interface
- Add a new controller under SiliconLife.Default/Web/Controllers/.
- Use ServiceLocator to access managers and render views.
- Register controllers and skins during web startup.

**Section sources**
- [development-guide.md:168-192](file://docs/en/development-guide.md#L168-L192)
- [BeingController.cs:1-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L1-L398)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

### Contribution Guidelines
- Fork and branch; follow conventional commits; run tests and format code; submit PR with clear description and testing steps.

**Section sources**
- [contributing.md:1-390](file://docs/en/contributing.md#L1-L390)