# Development Guide

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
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
10. Appendices

## Introduction
This guide helps you contribute effectively to Silicon Life Collective. It covers environment setup, project navigation, debugging and testing strategies, code organization principles, contribution workflow, coding standards, pull request procedures, performance profiling, memory analysis, security scanning, and guidance for extending functionality or creating new modules following established patterns.

The repository targets .NET 9.0 across all projects and provides two runtime variants: a default console-based implementation and a high-performance desktop application with Avalonia UI. The core interfaces and shared implementations are centralized to enable consistent extension points and maintainability.

**Section sources**
- [README.md](file://README.md)
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)

## Project Structure
At a high level, the solution organizes code into layered projects:
- Core interfaces and abstractions
- Shared implementations used by both runtime variants
- Default console entry point
- Fast desktop entry point (Avalonia)
- High-performance storage engine and its manager tool

```mermaid
graph TB
subgraph "Solution"
A["SiliconLife.Core"]
B["SiliconLife.Common"]
C["SiliconLife.Default"]
D["SiliconLife.Fast"]
E["SiliconLife.Speedy"]
F["SiliconLife.Speedy.Manager"]
G["SiliconLife.App"]
end
C --> B
C --> A
D --> B
D --> A
D --> G
D --> E
D --> F
B --> A
```

**Diagram sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

Key observations:
- All projects target net9.0 and use implicit usings and nullable reference types.
- The Fast variant references additional packages for Avalonia UI and reactive extensions.
- The Common layer depends on Core and adds Playwright and other utilities.

**Section sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

## Core Components
- Service Locator: Central registry for services, factories, and per-being permission managers. Provides typed accessors for key subsystems.
- Core Host: Orchestrates startup, service registration, plugin loading, main loop activation, and graceful shutdown.
- Tool System: Tools implement a common interface and are discovered via reflection; parameters are described using JSON Schema.
- Permission Manager: Implements a three-tier decision chain with frequency caching, domain callbacks, curator ask handler, and global ACL fallback.
- Security Scanner: Static analysis for dynamically compiled code to detect dangerous patterns before execution.
- Performance Monitor: Thread-safe rolling window recorder for operation timings and statistics.

Practical implications:
- Use ServiceLocator to register and resolve services during host initialization.
- Implement ITool to add capabilities exposed to AI agents.
- Extend permissions through custom callbacks and ask handlers.
- Ensure dynamic code passes static security checks before compilation.
- Record performance samples around hot paths for observability.

**Section sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

## Architecture Overview
The system follows a body-brain architecture with clear separation between core interfaces and implementations. The CoreHost wires services into the ServiceLocator, starts the main loop, and manages lifecycle events. Plugins can be loaded from configured directories. The Fast variant integrates Avalonia UI and SpeedyPack storage for high throughput.

```mermaid
sequenceDiagram
participant App as "Application Entry"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant PL as "PluginLoader"
participant IM as "IMManager"
App->>Host : StartAsync()
Host->>SL : Register services (ChatSystem, IMManager, etc.)
Host->>ML : SetConfig + Start()
Host->>PL : LoadAll() if plugin dirs configured
Host->>IM : StartAsync() if present
Note over Host,IM : Lifecycle managed; StopAsync reverses steps
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Detailed Component Analysis

### Service Locator
Responsibilities:
- Singleton registry for services and factories
- Per-being permission manager mapping
- Additional tool assembly discovery for reflection-based scanning

Usage patterns:
- Register services during host initialization
- Resolve services via generic Get<T>()
- Register assemblies containing tools for discovery

```mermaid
classDiagram
class ServiceLocator {
+static Instance : ServiceLocator
+Register~T~(service)
+Get~T~() T?
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId)
+RegisterToolAssembly(assembly)
+ToolAssemblies IReadOnlyList~Assembly~
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

**Section sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

### Core Host
Responsibilities:
- Build-time configuration via builder
- Service registration into ServiceLocator
- Plugin loading and lifecycle notifications
- Main loop start and IM manager integration
- Graceful shutdown sequence

```mermaid
flowchart TD
Start([StartAsync]) --> RegisterServices["Register services into ServiceLocator"]
RegisterServices --> StartMainLoop["SetConfig + Start MainLoop"]
StartMainLoop --> MaybePlugins{"Plugin directories?"}
MaybePlugins --> |Yes| LoadPlugins["Load plugins and notify started"]
MaybePlugins --> |No| SkipPlugins["Skip plugin loading"]
LoadPlugins --> StartIM["Start IMManager if configured"]
SkipPlugins --> StartIM
StartIM --> Done([Started])
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)

### Tool System
Design:
- Tools implement a common interface with name, description, localized display name, parameter schema, and execution method.
- Reflection-based discovery allows automatic registration without manual wiring.

Extension pattern:
- Create a new class implementing the interface
- Provide a descriptive name and human-readable description
- Define a JSON Schema describing parameters
- Implement Execute with proper error handling and permission checks where applicable

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
```

**Diagram sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)

### Permission Manager
Decision chain:
1. Frequency cache for high-frequency user decisions
2. Domain-specific callback evaluation
3. Curator path: AskUser via IM handler (with optional caching)
4. Non-curator path: Global ACL query; default deny if no rule matches

```mermaid
flowchart TD
Enter([CheckPermission]) --> Cache["Query frequency cache"]
Cache --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| ReturnCached["Return cached result"]
CacheHit --> |No| Callback["Evaluate IPermissionCallback"]
Callback --> CallbackDecided{"Callback decided?"}
CallbackDecided --> |Yes| AuditCB["Audit log"] --> ReturnCB["Return callback result"]
CallbackDecided --> |No| Branch{"Is curator?"}
Branch --> |Yes| AskHandler["AskUser via IPermissionAskHandler"] --> CacheUpdate["Record to frequency cache"] --> ReturnAsk["Return user decision"]
Branch --> |No| ACL["Query GlobalACL"] --> ACLResult{"ACL matched?"}
ACLResult --> |Yes| AuditACL["Audit log"] --> ReturnACL["Return ACL result"]
ACLResult --> |No| Deny["Default deny"] --> AuditDeny["Audit log"] --> ReturnDeny["Return denied"]
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### Security Scanner
Purpose:
- Static analysis of dynamically compiled source to detect dangerous patterns such as direct IO, process invocation, network bypass, reflection abuse, unsafe operations, and P/Invoke usage.

Behavior:
- Scans against a curated list of banned patterns
- Produces a result with pass/fail, violations list, and worst severity
- Logs warnings for detected violations

```mermaid
flowchart TD
Scan([Scan(source)]) --> Init["Initialize violations and worstSeverity"]
Init --> Loop["Iterate banned patterns"]
Loop --> Match{"Pattern matches?"}
Match --> |Yes| AddViolation["Add violation and update worstSeverity"]
Match --> |No| Next["Next pattern"]
AddViolation --> Next
Next --> Done{"Patterns exhausted?"}
Done --> |No| Loop
Done --> |Yes| Result["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

**Section sources**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

### Performance Monitor
Capabilities:
- Records execution times per named operation
- Maintains a rolling window of recent samples
- Computes average, min, max, count, and last executed timestamp
- Thread-safe with internal locking

Usage:
- Wrap hot paths with timing calls
- Retrieve aggregated records for diagnostics and dashboards

```mermaid
classDiagram
class PerformanceMonitor {
-Dictionary~string,TimeSpan[]~ _executionTimes
-object _lock
-const int MaxSamples = 100
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string,PerformanceRecord~
+Clear()
}
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
```

**Diagram sources**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

**Section sources**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

## Dependency Analysis
Project-level dependencies reflect a layered design:
- Core defines interfaces and foundational infrastructure
- Common builds on Core and adds shared utilities
- Default and Fast build on Core and Common; Fast additionally depends on App, Speedy, and Speedy Manager
- Solution file enumerates all projects and configurations

```mermaid
graph LR
Core["SiliconLife.Core"] --> Common["SiliconLife.Common"]
Default["SiliconLife.Default"] --> Common
Default --> Core
Fast["SiliconLife.Fast"] --> Common
Fast --> Core
Fast --> App["SiliconLife.App"]
Fast --> Speedy["SiliconLife.Speedy"]
Fast --> SpeedyMgr["SiliconLife.Speedy.Manager"]
```

**Diagram sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

**Section sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)

## Performance Considerations
- Storage:
  - Default uses file-based JSON storage
  - Fast uses SpeedyPack storage engine with in-memory directory map, entry cache, and write queue
  - Time-indexed queries rely on ITimeStorage
- Scheduler:
  - Clock-based time-slice fair scheduling
  - Watchdog timers for stuck operations
  - Circuit breaker to prevent cascade failures
- Observability:
  - Use PerformanceMonitor to record hot-path timings
  - Leverage logging throughout core components for diagnostics

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Build failures due to missing SDK:
  - Ensure .NET 9.0 SDK is installed and dotnet commands succeed
- Runtime not starting:
  - Verify CoreHost.StartAsync completes without exceptions and that required services are registered
- Permission denials:
  - Inspect PermissionManager decision chain logs and ensure appropriate callback or ask handler is configured
- Dynamic code blocked:
  - Review SecurityScanner results and refactor code to avoid banned patterns
- Performance regressions:
  - Use PerformanceMonitor to identify slow operations and optimize accordingly

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

## Conclusion
By adhering to the layered architecture, following the contribution guidelines, and leveraging built-in tools for security and performance, contributors can extend Silicon Life Collective safely and efficiently. Focus on small, well-tested changes, document updates, and follow conventional commit messages and PR templates for smooth reviews.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Environment Setup
- Install .NET 9.0 SDK
- Clone the repository
- Restore dependencies and build the solution
- Run tests and format code as part of your local workflow

**Section sources**
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)

### IDE Recommendations
- Visual Studio 2022 (solution file indicates VS 17 compatibility)
- JetBrains Rider with .NET 9 support
- VS Code with C# Dev Kit and .NET 9 SDK

**Section sources**
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)

### Contribution Workflow
- Fork and clone the repository
- Create a feature branch
- Make changes aligned with existing patterns
- Write tests and update documentation
- Format code and run tests
- Commit using conventional commits
- Push and open a pull request with a clear description

**Section sources**
- [contributing.md](file://docs/en/contributing.md)

### Coding Standards
- Follow C# conventions and naming rules
- Use PascalCase for classes, camelCase for parameters, and underscore-prefixed private fields
- Provide XML documentation for public APIs
- Leverage .NET 9 features (implicit usings, nullable reference types)

**Section sources**
- [development-guide.md](file://docs/en/development-guide.md)
- [contributing.md](file://docs/en/contributing.md)

### Extending Functionality
- Add a new tool by implementing the tool interface and relying on reflection-based discovery
- Integrate a new AI client by implementing the client interface and factory
- Implement a new storage backend by providing IStorage and ITimeStorage adapters
- Create a new skin by implementing the skin interface under the web skins directory

**Section sources**
- [development-guide.md](file://docs/en/development-guide.md)

### Security Scanning During Development
- Use the built-in static scanner to validate dynamically compiled code
- Address critical and high-severity violations before merging
- Prefer executors and tools over direct system calls

**Section sources**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

### Performance Profiling and Memory Analysis
- Instrument hot paths with PerformanceMonitor
- Analyze storage throughput and latency when switching storage backends
- Profile memory usage in the Fast variant, especially around SpeedyPack operations

**Section sources**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)