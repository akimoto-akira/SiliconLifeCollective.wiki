# Development Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Testing Strategies](#testing-strategies)
9. [Development Workflow](#development-workflow)
10. [Contribution Guidelines](#contribution-guidelines)
11. [Debugging and Profiling](#debugging-and-profiling)
12. [Best Practices and Code Quality](#best-practices-and-code-quality)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)

## Introduction
This Development Guide provides a comprehensive overview of the development environment, build processes, testing strategies, and contribution workflow for the SiliconLifeCollective project. It explains the dual-version architecture (Default and Fast), extension points for tools, AI clients, storage backends, skins, and plugins, and outlines best practices for code organization, naming conventions, and security. It also covers debugging techniques, performance profiling, and optimization strategies tailored to the project’s body-brain architecture and permission system.

## Project Structure
The repository is organized as a multi-project solution with a layered architecture:
- src/SiliconLife.Core: Core interfaces, abstractions, and foundational services
- src/SiliconLife.Common: Shared implementations used by both Default and Fast versions
- src/SiliconLife.Default: Console-based default implementation and entry point
- src/SiliconLife.Fast: High-performance desktop implementation with Avalonia UI and system tray
- src/SiliconLife.App: Web application layer shared by Default and Fast
- src/SiliconLife.Speedy: High-performance storage engine
- src/SiliconLife.Speedy.Manager: Management tool for SpeedyPack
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
sm["SiliconLife.Speedy.Manager"]
sln --> core
sln --> common
sln --> app
sln --> def
sln --> fast
sln --> speedy
sln --> sm
def --> core
def --> common
def --> app
fast --> core
fast --> common
fast --> app
fast --> speedy
fast --> sm
common --> core
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-144](file://SiliconLifeCollective.sln#L1-L144)
- [SiliconLife.Core.csproj:1-19](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L19)
- [SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)

**Section sources**
- [SiliconLifeCollective.sln:1-144](file://SiliconLifeCollective.sln#L1-L144)
- [README.md:1-49](file://README.md#L1-L49)

## Core Components
Key runtime and extension components:
- ServiceLocator: Centralized service registry and retrieval for core services and per-being PermissionManager instances
- ITool: Contract for tools invoked by silicon beings via AI
- PermissionManager: Three-tier permission evaluation chain (UserFrequencyCache → IPermissionCallback → (Curator: IPermissionAskHandler | Non-curator: GlobalACL → default deny))
- CoreHost: Lifecycle host that registers services, starts MainLoop, and manages graceful shutdown
- Config: Singleton configuration manager with thread-safe read/write operations

```mermaid
classDiagram
class ServiceLocator {
+Register~T~(service)
+Get~T~() T
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId) PermissionManager
+Clear()
}
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class PermissionManager {
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+SetCustomCallback(callback)
+ResetCallback()
+CheckPermission(callerId, permissionType, resource) bool
+EvaluatePermission(callerId, permissionType, resource) PermissionResult
}
class CoreHost {
+StartAsync()
+StopAsync()
}
class Config {
+Initialize(data)
+LoadConfig()
+SaveConfig()
+Reload()
}
ServiceLocator --> ITool : "registers tool assemblies"
CoreHost --> ServiceLocator : "registers services"
CoreHost --> PermissionManager : "creates per-being managers"
PermissionManager --> ITool : "evaluates permissions for tool execution"
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Architecture Overview
The project follows a body-brain architecture:
- Body: Maintains alive state and detects trigger scenarios (e.g., DefaultSiliconBeing)
- Brain: Loads history, calls AI, executes tools, persists responses

Extension points:
- Tools: Auto-discovered via reflection implementing ITool
- AI Clients: Implement IAIClient and factories in SiliconLife.Common/AI
- Storage Backends: Implement IStorage and ITimeStorage in Default or Fast storage layers
- Plugins: Implement IPlugin and optionally ITool; loaded via PluginLoader
- Skins: Implement ISkin in SiliconLife.App/Web/Skins; auto-discovered by SkinManager

```mermaid
graph TB
subgraph "Core"
core_interfaces["SiliconLife.Core<br/>Interfaces & Abstractions"]
end
subgraph "Shared"
common["SiliconLife.Common<br/>Shared Implementations"]
app["SiliconLife.App<br/>Web Layer"]
end
subgraph "Versions"
def["SiliconLife.Default<br/>Console App"]
fast["SiliconLife.Fast<br/>Desktop App (Avalonia)"]
end
subgraph "Storage"
speedy["SiliconLife.Speedy<br/>High-performance Engine"]
sm["SiliconLife.Speedy.Manager<br/>Management Tool"]
end
def --> common
def --> app
fast --> common
fast --> app
fast --> speedy
fast --> sm
common --> core_interfaces
app --> core_interfaces
def --> core_interfaces
fast --> core_interfaces
```

**Diagram sources**
- [development-guide.md:7-33](file://docs/en/development-guide.md#L7-L33)
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)

**Section sources**
- [development-guide.md:7-33](file://docs/en/development-guide.md#L7-L33)

## Detailed Component Analysis

### Service Locator Pattern
ServiceLocator centralizes service registration and retrieval, enabling loose coupling and global access to core services. It supports per-being PermissionManager instances and tool assembly registration for discovery.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant PM as "PermissionManager"
participant BL as "MainLoop"
Host->>SL : Register<ChatSystem>()
Host->>SL : Register<IMManager>()
Host->>SL : Register<SiliconBeingManager>()
Host->>SL : Register<GlobalACL>()
Host->>SL : Register<ISiliconBeingFactory>()
Host->>SL : Register<DynamicBeingLoader>()
Host->>SL : Register<TokenUsageAuditManager>()
Host->>SL : Register<StreamCancellationManager>()
Host->>BL : Start()
BL->>SL : Get<SiliconBeingManager>()
SL-->>BL : SiliconBeingManager
BL-->>Host : Running
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)

### Permission Evaluation Chain
PermissionManager implements a three-tier evaluation chain:
1. UserFrequencyCache (memory-only, high-frequency decisions)
2. IPermissionCallback (domain-specific rules)
3. Curator vs Non-curator branching:
   - Curator: IPermissionAskHandler (IM inquiry)
   - Non-curator: GlobalACL → default deny

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> FC["Query UserFrequencyCache"]
FC --> Cached{"Cached Result?"}
Cached --> |Yes| Audit1["Audit Log: Frequency cache"] --> ReturnAllowed1{"Allowed?"} --> Return1["Return Decision"]
Cached --> |No| CB["Invoke IPermissionCallback.Evaluate"]
CB --> CBResult{"Result != AskUser?"}
CBResult --> |Yes| Audit2["Audit Log: Callback"] --> ReturnAllowed2{"Allowed?"} --> Return2["Return Decision"]
CBResult --> |No| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record in FrequencyCache (if requested)"]
Record --> Audit3["Audit Log: User decision (curator)"] --> Return3["Return Decision"]
Curator --> |No| ACL["Query GlobalACL"]
ACL --> ACLResult{"ACL Allowed?"}
ACLResult --> |Yes| Audit4["Audit Log: Global ACL"] --> Return4["Return Allowed"]
ACLResult --> |No| Audit5["Audit Log: No matching rule, default deny"] --> Return5["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

### Tool Execution Flow
Tools are auto-discovered via reflection and executed with permission checks. The tool contract defines name, description, localized display name, parameter schema, and synchronous execution.

```mermaid
sequenceDiagram
participant AI as "AI System"
participant TM as "ToolManager"
participant SL as "ServiceLocator"
participant PM as "PermissionManager"
participant Tool as "ITool"
AI->>TM : Discover Tools (reflection)
TM->>SL : Get ToolAssemblies
SL-->>TM : IReadOnlyList<Assembly>
TM-->>AI : Tool Definitions (Name, Description, Schema)
AI->>PM : EvaluatePermission(callerId, Tool, resource)
PM-->>AI : Allowed | AskUser | Denied
AI->>Tool : Execute(callerId, parameters)
Tool-->>AI : ToolResult
AI-->>User : Response with ToolResult
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ServiceLocator.cs:159-189](file://src/SiliconLife.Core/ServiceLocator.cs#L159-L189)
- [PermissionManager.cs:180-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L180-L225)

### Configuration Management
Config is a thread-safe singleton managing configuration data with reader-writer locks for concurrent reads and exclusive writes. It integrates with logging to adjust minimum levels upon initialization.

```mermaid
flowchart TD
Init["Initialize(data)"] --> RWL["Enter Write Lock"]
RWL --> SetData["Set _data = data"]
SetData --> ExitWL["Exit Write Lock"]
ExitWL --> LogInfo["Log Info: Initialized with data type"]
LogInfo --> UpdateLevel["LogManager.UpdateGlobalMinimumLevel()"]
Load["LoadConfig()"] --> EnterWL["Enter Write Lock"]
EnterWL --> LoadData["data.LoadConfig()"]
LoadData --> ExitWL2["Exit Write Lock"]
ExitWL2 --> LogLoad["Log Info/ Error"]
Save["SaveConfig()"] --> EnterRL["Enter Read Lock"]
EnterRL --> SaveData["data.SaveConfig()"]
SaveData --> ExitRL["Exit Read Lock"]
ExitRL --> LogSave["Log Info/ Error"]
```

**Diagram sources**
- [Config.cs:59-183](file://src/SiliconLife.Core/Config/Config.cs#L59-L183)

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Dependency Analysis
Project dependencies:
- SiliconLife.Default depends on SiliconLife.Core, SiliconLife.Common, and SiliconLife.App
- SiliconLife.Fast depends on SiliconLife.Core, SiliconLife.Common, SiliconLife.App, SiliconLife.Speedy, and SiliconLife.Speedy.Manager
- SiliconLife.Common depends on SiliconLife.Core
- SiliconLife.App is shared by Default and Fast

```mermaid
graph LR
core["SiliconLife.Core"]
common["SiliconLife.Common"]
app["SiliconLife.App"]
def["SiliconLife.Default"]
fast["SiliconLife.Fast"]
speedy["SiliconLife.Speedy"]
sm["SiliconLife.Speedy.Manager"]
def --> core
def --> common
def --> app
fast --> core
fast --> common
fast --> app
fast --> speedy
fast --> sm
common --> core
```

**Diagram sources**
- [SiliconLife.Default.csproj:3-7](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L7)
- [SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)
- [SiliconLife.Common.csproj:14-16](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L14-L16)

**Section sources**
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.Common.csproj:1-41](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L41)

## Performance Considerations
- Storage System
  - Default version: file-based JSON storage
  - Fast version: SpeedyPack in-memory storage + asynchronous persistence (.spk format)
  - SpeedyPack internals: in-memory Directory Map + Entry Cache + Write Queue; time-indexed queries via ITimeStorage
- Main Loop Scheduler
  - Clock-based time-slice fair scheduling
  - Watchdog timers for detecting stuck operations
  - Circuit Breaker for preventing cascade failures

**Section sources**
- [development-guide.md:482-496](file://docs/en/development-guide.md#L482-L496)

## Testing Strategies
- Unit Tests
  - Arrange tool instances and ToolCall parameters
  - Execute tool and assert success and output
- Integration Tests
  - End-to-end flows: AI returns tool calls → Tool executes → Results fed back to AI → AI returns final response
  - Include permission validation and storage operations

```mermaid
flowchart TD
UStart["Arrange Test"] --> CreateTool["Create Tool Instance"]
CreateTool --> PrepareCall["Prepare ToolCall with Parameters"]
PrepareCall --> Execute["Execute Tool"]
Execute --> Assert["Assert Success and Output"]
Assert --> UEnd["Unit Test Complete"]
IStart["Integration Test"] --> AI["AI Returns Tool Calls"]
AI --> ToolExec["Tool Executes"]
ToolExec --> FeedBack["Feed Results Back to AI"]
FeedBack --> FinalResp["AI Returns Final Response"]
FinalResp --> IEnd["Integration Test Complete"]
```

**Section sources**
- [development-guide.md:442-481](file://docs/en/development-guide.md#L442-L481)

## Development Workflow
- Environment Setup
  - Install .NET 9 SDK
  - Restore dependencies and build the solution
- Running and Debugging
  - Run Default version: dotnet run --project src/SiliconLife.Default
  - Run Fast version: dotnet run --project src/SiliconLife.Fast
- Formatting
  - dotnet format
- Testing
  - dotnet test (all tests) or specify test project

```mermaid
flowchart TD
Setup["Setup Environment"] --> DotnetRestore["dotnet restore"]
DotnetRestore --> DotnetBuild["dotnet build"]
DotnetBuild --> RunDefault["Run Default Version"]
RunDefault --> RunFast["Run Fast Version"]
RunFast --> Debug["Debug with IDE"]
Debug --> Format["dotnet format"]
Format --> Test["dotnet test"]
Test --> Done["Ready for PR"]
```

**Section sources**
- [getting-started.md:29-50](file://docs/en/getting-started.md#L29-L50)
- [development-guide.md:327-366](file://docs/en/development-guide.md#L327-L366)

## Contribution Guidelines
- Fork and create feature branches using conventional commits
- Follow code style: PascalCase for classes, camelCase for parameters, XML documentation for public APIs
- Make changes, run tests, format code, commit, push, and open a Pull Request
- PR description should include What, Why, How, and Testing details

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Repo as "Repository"
participant PR as "Pull Request"
Dev->>Repo : Fork Repository
Dev->>Dev : Create Feature Branch
Dev->>Dev : Implement Changes
Dev->>Dev : Run Tests
Dev->>Dev : Format Code
Dev->>Repo : Commit and Push
Dev->>PR : Open Pull Request
PR-->>Dev : Review Feedback
Dev->>PR : Update PR
PR-->>Repo : Merge
```

**Section sources**
- [contributing.md:81-153](file://docs/en/contributing.md#L81-L153)
- [contributing.md:156-194](file://docs/en/contributing.md#L156-L194)

## Debugging and Profiling
- Debugging
  - Use IDE attach to console or desktop processes
  - Enable verbose logging via configuration updates
- Performance Profiling
  - Use .NET profiler tools to analyze CPU and memory usage
  - Focus on tool execution hot paths and permission evaluation
  - Monitor storage I/O and MainLoop scheduling latencies

[No sources needed since this section provides general guidance]

## Best Practices and Code Quality
- Always validate permissions before executing AI-initiated operations
- Use ServiceLocator for global service registration and retrieval
- Follow body-brain separation: Body handles state and triggers; Brain handles AI interaction and tool execution
- Implement proper error handling with structured logging
- Maintain backward compatibility and update documentation

**Section sources**
- [development-guide.md:497-542](file://docs/en/development-guide.md#L497-L542)

## Troubleshooting Guide
Common issues and resolutions:
- Ollama connection refused
  - Ensure Ollama is running and models are pulled
- Model not found
  - Pull the required model via Ollama CLI
- Port already in use
  - Change port in configuration or kill the process using the port

**Section sources**
- [getting-started.md:169-210](file://docs/en/getting-started.md#L169-L210)

## Conclusion
This guide consolidates the development workflow, testing strategies, contribution procedures, and architectural patterns for SiliconLifeCollective. By following the outlined practices—service location, permission evaluation, tool discovery, and performance-conscious design—you can extend the system reliably across both Default and Fast versions while maintaining high code quality and security.