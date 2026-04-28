# Development Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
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
9. [Contribution and Release Procedures](#contribution-and-release-procedures)
10. [Extension and Customization Guide](#extension-and-customization-guide)
11. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive development guidance for Silicon Life Collective. It covers environment setup, build and run procedures, development workflow, project structure, coding standards, testing requirements, contribution processes, and advanced extension development. The goal is to help both new and experienced contributors understand how to build, debug, and extend the system effectively.

## Project Structure
The repository is organized as a multi-project solution with a clear separation between core abstractions and default implementations:
- src/SiliconLife.Core: Interfaces, abstractions, runtime, and foundational services.
- src/SiliconLife.Default: Default implementations, entry point, web UI, and concrete integrations.
- src/SiliconLife.Common: Shared utilities and cross-cutting concerns.
- docs/: Multi-language documentation.

```mermaid
graph TB
sln["SiliconLifeCollective.sln"]
core["SiliconLife.Core<br/>.csproj"]
common["SiliconLife.Common<br/>.csproj"]
default["SiliconLife.Default<br/>.csproj"]
sln --> core
sln --> common
sln --> default
default --> core
default --> common
common --> core
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-70](file://SiliconLifeCollective.sln#L1-L70)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Common.csproj:1-14](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)

**Section sources**
- [SiliconLifeCollective.sln:1-70](file://SiliconLifeCollective.sln#L1-L70)
- [README.md:1-35](file://README.md#L1-L35)

## Core Components
Key runtime and service components enable the body-brain architecture and dynamic self-evolution of Silicon Beings:
- CoreHost: Lifecycle host that registers services into ServiceLocator, starts MainLoop, and manages shutdown.
- ServiceLocator: Central registry for services and per-being permission managers.
- MainLoop: Time-sliced scheduler with watchdog, timeouts, and circuit breakers.
- ToolManager: Reflection-based tool discovery and execution with parameter conversion and memory logging.
- PermissionManager: Five-level permission chain with frequency caching, callbacks, and user ask handlers.
- DynamicCompilationExecutor: Roslyn-based dynamic compilation with security scanning and stealth channels.

**Section sources**
- [CoreHost.cs:1-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L152)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)

## Architecture Overview
Silicon Life Collective follows a body-brain architecture:
- Body: DefaultSiliconBeing maintains alive state and detects trigger scenarios.
- Brain: ContextManager loads history, calls AI, executes tools, and persists responses.
- Services are registered via ServiceLocator and orchestrated by CoreHost and MainLoop.
- Tools are auto-discovered via reflection and executed with permission checks.
- Dynamic compilation enables self-evolution through Roslyn.

```mermaid
graph TB
Program["Program.cs<br/>Entry point"]
CoreHost["CoreHost<br/>Lifecycle & Service Registration"]
ServiceLocator["ServiceLocator<br/>Central Registry"]
MainLoop["MainLoop<br/>Scheduler & Watchdog"]
ToolManager["ToolManager<br/>Auto Discovery & Execution"]
PermissionManager["PermissionManager<br/>Five-Level Chain"]
DCE["DynamicCompilationExecutor<br/>Roslyn + Security Scan"]
Program --> CoreHost
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> ToolManager
ToolManager --> PermissionManager
Program --> DCE
```

**Diagram sources**
- [Program.cs:1-332](file://src/SiliconLife.Default/Program.cs#L1-L332)
- [CoreHost.cs:1-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L152)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)

## Detailed Component Analysis

### Development Environment Setup
- Prerequisites: .NET 9 SDK, Git, optional Ollama for local AI, optional DashScope API key for cloud AI.
- Clone, restore, build, and run the default project.
- Configure AI backend via configuration data or runtime UI.

Practical steps:
- Clone repository and navigate to the project root.
- Restore dependencies and build the solution.
- Configure AI clients (Ollama or DashScope) in configuration data.
- Run the default project to start the web server.

**Section sources**
- [getting-started.md:1-187](file://docs/en/getting-started.md#L1-L187)

### Build and Run
- Build the solution using the .NET CLI.
- Run the default project to start the web server on localhost.
- Access the web UI and manage Silicon Beings.

**Section sources**
- [getting-started.md:1-187](file://docs/en/getting-started.md#L1-L187)
- [SiliconLifeCollective.sln:1-70](file://SiliconLifeCollective.sln#L1-L70)

### Development Workflow
- Setup: dotnet restore, dotnet build.
- Test: dotnet test (all or specific projects).
- Debug: dotnet run --project src/SiliconLife.Default --configuration Debug.
- Format: dotnet format.

**Section sources**
- [development-guide.md:236-275](file://docs/en/development-guide.md#L236-L275)

### Coding Standards and Organization
- Naming conventions: PascalCase for classes, I-prefix for interfaces, implementation suffixes, Tool/ViewModel endings.
- Code organization by feature folders in SiliconLife.Default (AI, Calendar, Config, Executors, IM, Localization, Logging, Runtime, Security, SiliconBeing, Storage, Tools, Web).
- Documentation: XML comments for public APIs, Apache 2.0 license headers, .NET 9 features enabled.

**Section sources**
- [development-guide.md:197-235](file://docs/en/development-guide.md#L197-L235)

### Testing Requirements
- Unit tests: Use MSTest attributes and patterns; assert success/failure and outcomes.
- Integration tests: Validate end-to-end flows: AI returns tool calls → Tool executes → Results fed back → AI returns final response.
- Manual testing: For UI changes, test across browsers, responsiveness, and accessibility.

**Section sources**
- [development-guide.md:323-362](file://docs/en/development-guide.md#L323-L362)
- [contributing.md:227-260](file://docs/en/contributing.md#L227-L260)

### Permission System and Security
The permission chain enforces five levels:
1. UserFrequencyCache (high-frequency user decisions)
2. IPermissionCallback (domain-specific callback rules)
3. Curator with IPermissionAskHandler (IM inquiry)
4. Non-curator with GlobalACL (default deny)

```mermaid
flowchart TD
Start(["Permission Check"]) --> Cache["UserFrequencyCache"]
Cache --> CacheHit{"Allowed/Denied?"}
CacheHit --> |Allowed| Allow1["Allow"]
CacheHit --> |Denied| Deny1["Deny"]
CacheHit --> |AskUser| Callback["IPermissionCallback"]
Callback --> CallbackResult{"Allowed/Denied/AskUser"}
CallbackResult --> |Allowed| Allow2["Allow"]
CallbackResult --> |Denied| Deny2["Deny"]
CallbackResult --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| AskHandler["IPermissionAskHandler"]
AskHandler --> AskResult{"User Decision"}
AskResult --> |Allowed| Allow3["Allow"]
AskResult --> |Denied| Deny3["Deny"]
Curator --> |No| GlobalACL["GlobalACL"]
GlobalACL --> ACLResult{"Allowed/Denied"}
ACLResult --> |Allowed| Allow4["Allow"]
ACLResult --> |Denied| Deny4["Deny"]
Allow1 --> End(["Result"])
Deny1 --> End
Allow2 --> End
Deny2 --> End
Allow3 --> End
Deny3 --> End
Allow4 --> End
Deny4 --> End
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

**Section sources**
- [development-guide.md:45-51](file://docs/en/development-guide.md#L45-L51)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

### Tool System and Auto-Discovery
- Tools implement ITool and are auto-discovered via reflection.
- ToolManager supports:
  - Reflection scanning for ITool implementations.
  - Parameter conversion from JSON values to native types.
  - Execution with caller identity and memory logging.
  - Manager-only tools via attribute filtering.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class ITool {
<<interface>>
+string Name
+string Description
+Execute(callerId, parameters) ToolResult
+GetParameterSchema() object
}
ToolManager --> ITool : "manages"
```

**Diagram sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)

**Section sources**
- [development-guide.md:31-43](file://docs/en/development-guide.md#L31-L43)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)

### Dynamic Compilation and Self-Evolution
DynamicCompilationExecutor compiles C# source code in-memory with security scanning and supports:
- Stealth channel for IPermissionCallback implementations.
- Validation of assembly references.
- Creation of instances from compiled types.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DCE as "DynamicCompilationExecutor"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
participant Host as "CoreHost"
Dev->>DCE : "Compile<TBase>(sourceCode)"
DCE->>Scanner : "Scan(sourceCode)"
Scanner-->>DCE : "SecurityScanResult"
DCE->>DCE : "ValidateReferences()"
DCE->>Core : "Compile(sourceCode, predicate)"
Core-->>DCE : "CompilationResult"
DCE-->>Dev : "CompilationResult"
Dev->>DCE : "CreateInstance(result)"
DCE-->>Dev : "object instance"
Dev->>Host : "ReplacePermissionCallback / ReplaceBeing"
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [CoreHost.cs:1-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L152)

**Section sources**
- [development-guide.md:101-147](file://docs/en/development-guide.md#L101-L147)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)

### Main Loop and Runtime Scheduling
MainLoop provides:
- Time-sliced ticks with configurable timeout and max timeout count.
- Pre/post tick callbacks.
- Watchdog monitoring for stuck threads.
- Circuit breakers to protect against failing tick objects.

```mermaid
flowchart TD
Start(["MainLoop.Start()"]) --> Thread["Spawn Main Thread"]
Thread --> Watchdog["Spawn Watchdog Thread"]
Watchdog --> Loop{"Running?"}
Loop --> |Yes| Tick["ExecuteTick(deltaTime)"]
Tick --> Pre["Run Pre-Tick Callbacks"]
Pre --> Being["SiliconBeingManager.Tick"]
Being --> Objects["Iterate TickObjects"]
Objects --> Timeout{"Timeout?"}
Timeout --> |No| Continue["Continue"]
Timeout --> |Yes| Count["Increment Timeout Count"]
Count --> Max{"Reached MaxTimeoutCount?"}
Max --> |Yes| Breaker["Trip Circuit Breaker"]
Max --> |No| Continue
Continue --> Post["Run Post-Tick Callbacks"]
Post --> Loop
Loop --> |No| Stop(["Stop()"])
Stop --> Join["Join Threads"]
```

**Diagram sources**
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)

**Section sources**
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)

## Dependency Analysis
Project dependencies and target frameworks:
- SiliconLife.Core: Targets net9.0, references Microsoft.CodeAnalysis.CSharp.
- SiliconLife.Common: Targets net9.0, depends on SiliconLife.Core.
- SiliconLife.Default: Targets net9.0, OutputType Exe, references SiliconLife.Core and SiliconLife.Common, adds Microsoft.CodeAnalysis.CSharp and Microsoft.Playwright.

```mermaid
graph TB
core["SiliconLife.Core.csproj<br/>net9.0"]
common["SiliconLife.Common.csproj<br/>net9.0"]
default["SiliconLife.Default.csproj<br/>net9.0<br/>Exe"]
default --> core
default --> common
common --> core
```

**Diagram sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Common.csproj:1-14](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)

**Section sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Common.csproj:1-14](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)

## Performance Considerations
- Storage system prioritizes functionality over performance; default uses file-based JSON storage with time-indexed queries via directory structure.
- Main Loop scheduler uses clock-based time slices, watchdog timers, and circuit breakers to prevent cascading failures and detect stuck operations.

**Section sources**
- [development-guide.md:363-376](file://docs/en/development-guide.md#L363-L376)
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)

## Troubleshooting Guide
Common issues and resolutions:
- Ollama connection refused: Ensure Ollama is running and models are pulled.
- Model not found: Pull the required model locally.
- Port already in use: Change the web port or kill the process using the port.

**Section sources**
- [getting-started.md:111-151](file://docs/en/getting-started.md#L111-L151)

## Contribution and Release Procedures
- Fork, branch, commit using conventional commits, push, and open a Pull Request.
- PR description should include What, Why, How, and Testing.
- Review process evaluates code quality, testing, documentation, and compatibility.
- Merge timeline: initial review within 1–3 days, feedback incorporation as needed.

**Section sources**
- [contributing.md:1-392](file://docs/en/contributing.md#L1-L392)
- [development-guide.md:423-448](file://docs/en/development-guide.md#L423-L448)

## Extension and Customization Guide
- Adding a new Tool: Implement ITool, auto-discovered via reflection; optionally mark as manager-only.
- Adding a new AI Client: Implement IAIClient and IAIClientFactory; factory auto-registered.
- Adding a new Storage Backend: Implement IStorage and ITimeStorage.
- Adding a new Skin: Implement ISkin; auto-discovered by SkinManager.
- Custom Calendar: Extend CalendarBase with conversion logic.
- Custom Executor: Extend ExecutorBase and integrate permission checks.

Best practices:
- Always validate permissions before executing operations.
- Use ServiceLocator for global service registration/retrieval.
- Follow body-brain separation: body handles state/triggers, brain handles AI and tool execution.
- Implement proper error handling and logging.

**Section sources**
- [development-guide.md:63-197](file://docs/en/development-guide.md#L63-L197)

## Conclusion
Silicon Life Collective provides a robust foundation for building multi-agent AI systems with strong separation of concerns, dynamic self-evolution via Roslyn, and a comprehensive permission model. By following the development workflow, coding standards, and contribution guidelines outlined here, contributors can confidently extend the platform while maintaining system stability and security.