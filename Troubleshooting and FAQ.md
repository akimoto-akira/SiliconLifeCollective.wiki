# Troubleshooting and FAQ

<cite>
**Referenced Files in This Document**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [README.md](file://README.md)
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
9. [Emergency Procedures](#emergency-procedures)
10. [Prevention and Best Practices](#prevention-and-best-practices)
11. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive troubleshooting guidance for Silicon Life Collective. It covers installation and configuration issues, runtime diagnostics, performance tuning, security and permission problems, and recovery procedures. It also explains how troubleshooting steps relate to system components and outlines escalation and support resources.

## Project Structure
Silicon Life Collective is a .NET 9 application composed of:
- Core runtime and systems (logging, permissions, storage, performance monitoring)
- Default implementations for web hosting, logging to files, storage, and localization
- A main entry point that initializes services, starts the runtime loop, and launches the web server

```mermaid
graph TB
A["Program.cs<br/>Entry point"] --> B["CoreHost.cs<br/>Service registration"]
B --> C["MainLoop.cs<br/>Runtime loop"]
C --> D["PerformanceMonitor.cs<br/>Metrics"]
A --> E["FileSystemLoggerProvider.cs<br/>File logging"]
A --> F["FileSystemStorage.cs<br/>Data storage"]
A --> G["PermissionManager.cs<br/>Per-being permissions"]
G --> H["GlobalACL.cs<br/>Global rules"]
A --> I["IStorage.cs<br/>Storage interface"]
```

**Diagram sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [FileSystemLoggerProvider.cs:36-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L136)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)

**Section sources**
- [README.md:1-35](file://README.md#L1-L35)
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)

## Core Components
- Application entry and initialization: [Program.cs](file://src/SiliconLife.Default/Program.cs)
- Host lifecycle and service registration: [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- Runtime loop with watchdog and timeouts: [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- Performance metrics: [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- Logging framework and providers: [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs), [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs), [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- Storage abstraction and filesystem implementation: [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs), [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- Permission model: [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs), [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

**Section sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [LogManager.cs:21-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L298)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [FileSystemLoggerProvider.cs:36-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L136)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

## Architecture Overview
The system boots via the program entry, initializes configuration and logging, constructs core services, registers them with the host, starts the runtime loop, and launches the web server. Logging is routed through a central manager to providers (console and file). Storage is abstracted behind an interface with a filesystem implementation. Permissions are enforced per-being with a layered policy.

```mermaid
sequenceDiagram
participant CLI as "Console"
participant Program as "Program.Main"
participant Host as "CoreHost"
participant Loop as "MainLoop"
participant Web as "WebHost"
participant Log as "LogManager/FileLogger"
participant Store as "IStorage/FileSystemStorage"
CLI->>Program : dotnet run
Program->>Program : Load config and init providers
Program->>Store : Initialize storage
Program->>Log : Add providers (console, file)
Program->>Host : Build and StartAsync()
Host->>Loop : Start()
Program->>Web : StartAsync(port)
Web-->>CLI : Open browser to localhost : port
Note over Loop,Host : Watchdog monitors heartbeat and restarts if hung
```

**Diagram sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [FileSystemLoggerProvider.cs:36-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L136)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

## Detailed Component Analysis

### Runtime Lifecycle and Diagnostics
- Startup and shutdown orchestration: [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- Main loop with watchdog and per-tick timeouts: [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- Performance metrics collection: [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

```mermaid
flowchart TD
Start(["StartAsync"]) --> RegServices["Register services in ServiceLocator"]
RegServices --> StartLoop["Start MainLoop"]
StartLoop --> Watchdog["Watchdog monitors heartbeat"]
Watchdog --> Tick["Execute tick: pre-callbacks, beings, tick objects"]
Tick --> Post["Post-callbacks"]
Post --> Tick
Stop(["StopAsync"]) --> StopLoop["Stop MainLoop and await tasks"]
StopLoop --> Clear["Clear ServiceLocator"]
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L308)
- [PerformanceMonitor.cs:60-104](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L104)

**Section sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L308)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### Logging and Log Analysis
- Centralized logging manager and provider interface: [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs), [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- File-based logging provider with time-series storage: [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- Storage abstraction and filesystem implementation: [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs), [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)

```mermaid
classDiagram
class ILogger {
+Log(beingId, level, message)
+Trace/Debug/Info/Warn/Error/Critical
+IsEnabled(level) bool
}
class LogManager {
+AddProvider(provider)
+GetLogger(category) ILogger
+ReadLogs(...) LogEntry[]
+Flush()
}
class FileSystemLoggerProvider {
+WriteLog(entry)
+ReadLogs(...)
+MinimumLevel
}
class IStorage {
+Read<T>(key) T?
+Write<T>(key,data)
+Exists(key) bool
+Delete(key)
}
class FileSystemStorage {
+Read<T>(key)
+Write<T>(key,data)
+Exists(key)
+Delete(key)
}
LogManager --> ILogger : "creates"
FileSystemLoggerProvider ..|> ILoggerProvider
FileSystemLoggerProvider ..|> ILogReader
FileSystemLoggerProvider --> IStorage : "uses"
FileSystemStorage ..|> IStorage
```

**Diagram sources**
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [LogManager.cs:21-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L298)
- [FileSystemLoggerProvider.cs:19-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L136)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

**Section sources**
- [LogManager.cs:21-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L298)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [FileSystemLoggerProvider.cs:36-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L136)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

### Permission Model and Access Control
- Per-being permission manager with layered evaluation: [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- Global ACL with prefix-based rules persisted to storage: [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- Storage used for ACL persistence: [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs), [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)

```mermaid
flowchart TD
Req["Permission Request<br/>callerId, type, resource"] --> Cache["UserFrequencyCache"]
Cache --> |Allowed/Denied| Decision["Decision"]
Cache --> |AskUser| Callback["IPermissionCallback"]
Callback --> |Allowed/Denied| Decision
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler (IM)"]
Ask --> Cache2["Record in cache (optional)"]
Cache2 --> Decision
Curator --> |No| ACL["GlobalACL.Query(type, resource)"]
ACL --> |Match| Decision
ACL --> |No match| Deny["Default deny"]
Decision --> Audit["AuditLogger.Log(...)"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

## Dependency Analysis
- Program orchestrates initialization of storage, logging, audit, knowledge, ACL, permission callback, IM manager, and web host.
- CoreHost registers services into the global service locator and starts the runtime loop.
- MainLoop executes registered tick objects and beings, with watchdog and circuit-breaker protections.
- Logging and storage are used pervasively across components.

```mermaid
graph LR
Program["Program.cs"] --> CoreHost["CoreHost.cs"]
CoreHost --> MainLoop["MainLoop.cs"]
Program --> Storage["FileSystemStorage.cs"]
Program --> Logger["FileSystemLoggerProvider.cs"]
Program --> Perm["PermissionManager.cs"]
Perm --> GlobalACL["GlobalACL.cs"]
Program --> Web["WebHost (created in Program)"]
```

**Diagram sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemLoggerProvider.cs:36-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L136)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

**Section sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

## Performance Considerations
- Monitor slow ticks and long-running operations using the runtime loop’s watchdog and per-tick timeout handling.
- Use performance records to track average/min/max execution times for named operations.
- Tune configuration parameters such as tick timeout and watchdog timeout to balance responsiveness and stability.

Practical tips:
- Reduce AI model complexity or enable caching to lower latency.
- Clean old data to reduce memory pressure.
- Limit concurrent beings and adjust timer intervals to reduce CPU load.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [PerformanceMonitor.cs:60-104](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L104)
- [troubleshooting.md:467-501](file://docs/en/troubleshooting.md#L467-L501)

## Troubleshooting Guide

### Installation and Build Issues
Common symptoms and resolutions:
- Missing dependencies during build
  - Symptom: Compilation errors referencing missing namespaces
  - Resolution: Restore and rebuild the solution
- .NET SDK not found
  - Symptom: “The .NET SDK could not be found”
  - Resolution: Install .NET 9 SDK and verify with dotnet --version

**Section sources**
- [troubleshooting.md:11-36](file://docs/en/troubleshooting.md#L11-L36)

### AI and Model Connectivity
Common symptoms and resolutions:
- Ollama connection refused
  - Symptom: Failure to connect to local Ollama endpoint
  - Resolution: Ensure Ollama is running and test with curl
- Model not found
  - Symptom: Model lookup failures
  - Resolution: Pull the required model and verify availability
- DashScope 404 error
  - Symptom: HTTP 404 indicating model not found
  - Resolution: Verify API key, model name, region, and account access

**Section sources**
- [troubleshooting.md:42-89](file://docs/en/troubleshooting.md#L42-L89)

### Runtime and System Stability
Common symptoms and resolutions:
- Port already in use
  - Symptom: HttpListenerException indicating address already in use
  - Resolution: Kill the conflicting process or change the configured port
- Being won’t start
  - Symptom: Being status shows error; initialization failures
  - Resolution: Verify soul file validity, AI client configuration, and inspect logs
- Out of memory
  - Symptom: OutOfMemoryException
  - Resolution: Increase GC heap size and clean old data (logs, memories)

Diagnostic approach:
- Inspect logs for stack traces and initialization errors
- Use verbose logging configuration to capture detailed traces

**Section sources**
- [troubleshooting.md:94-151](file://docs/en/troubleshooting.md#L94-L151)
- [troubleshooting.md:428-463](file://docs/en/troubleshooting.md#L428-L463)

### Permission and Access Control
Common symptoms and resolutions:
- Permission denied
  - Symptom: Permission exceptions for specific resources
  - Resolution: Check current permissions, grant required permissions, or use the Web UI
- Permissions not expiring
  - Symptom: Permissions remain active beyond intended duration
  - Resolution: Verify system clock synchronization and correct expiration timestamps; clear permission cache

**Section sources**
- [troubleshooting.md:155-192](file://docs/en/troubleshooting.md#L155-L192)

### Web UI and Streaming
Common symptoms and resolutions:
- Cannot access Web UI
  - Symptom: Browser shows connection refused
  - Resolution: Verify server is running, correct URL, firewall, and logs
- SSE not working
  - Symptom: Real-time updates not appearing
  - Resolution: Check browser support, disable proxy buffering, network stability, or try another browser
- UI looks broken
  - Symptom: Incorrect styles or layout
  - Resolution: Clear browser cache, switch skins, check console, and disable extensions

**Section sources**
- [troubleshooting.md:195-231](file://docs/en/troubleshooting.md#L195-L231)

### Storage and Data Integrity
Common symptoms and resolutions:
- Cannot read/write data
  - Symptom: IOException related to access
  - Resolution: Check file permissions, existence of storage path, available disk space, and run with proper privileges
- Data corruption
  - Symptom: JSON parse errors or data loss
  - Resolution: Restore from backup, use the Web UI storage check, and manually fix corrupted files

**Section sources**
- [troubleshooting.md:234-263](file://docs/en/troubleshooting.md#L234-L263)

### Tool Execution
Common symptoms and resolutions:
- Tool not found
  - Symptom: Tool lookup failures
  - Resolution: Verify tool name, existence, rebuild project, and ensure correct implementation
- Tool returns error
  - Symptom: Tool execution failures
  - Resolution: Check tool logs, validate inputs, test independently, and verify permissions

**Section sources**
- [troubleshooting.md:266-293](file://docs/en/troubleshooting.md#L266-L293)

### Work Notes
Common symptoms and resolutions:
- Cannot create work note
  - Symptom: Creation failures
  - Resolution: Ensure being exists and is running, verify write permissions, confirm non-empty content, and review logs
- Note search returns no results
  - Symptom: Keyword searches yield empty results
  - Resolution: Check spelling, broaden keywords, verify case sensitivity, and increase max results
- Note directory generation is slow
  - Symptom: Long response times for directory generation
  - Resolution: Acknowledge scale-dependent latency, archive old notes, use search instead of browsing, and anticipate future caching

**Section sources**
- [troubleshooting.md:296-333](file://docs/en/troubleshooting.md#L296-L333)

### Knowledge Network
Common symptoms and resolutions:
- Knowledge query returns empty results
  - Symptom: No triples found
  - Resolution: Verify spelling, ensure knowledge is added, use search for fuzzy matching
- Knowledge path finding fails
  - Symptom: No path between concepts
  - Resolution: Confirm concept existence, verify relationships, add more knowledge, or reduce path length limits
- Knowledge validation fails
  - Symptom: Validation errors
  - Resolution: Check triple format, confidence range, duplicates, and review validation details
- Knowledge network statistics inaccurate
  - Symptom: Mismatched or stale statistics
  - Resolution: Allow time for caching, verify successful deletions, restart to refresh, or re-query via API

**Section sources**
- [troubleshooting.md:337-394](file://docs/en/troubleshooting.md#L337-L394)

### Project Management
Common symptoms and resolutions:
- Cannot create project
  - Symptom: Project creation failures
  - Resolution: Ensure non-empty and unique name, verify write permissions, and inspect logs
- Project data lost
  - Symptom: Information cannot load or files corrupted
  - Resolution: Check storage directory existence, restore from backup, verify JSON format, and manually fix files

**Section sources**
- [troubleshooting.md:397-423](file://docs/en/troubleshooting.md#L397-L423)

### Debugging and Log Analysis
- Enable verbose logging by adjusting configuration
- Logs are stored in dedicated folders and can be viewed in real-time
- Use the debugger to attach to the running process for deeper inspection

**Section sources**
- [troubleshooting.md:428-463](file://docs/en/troubleshooting.md#L428-L463)

## Emergency Procedures
- System crash
  - Steps: Check logs for causes, restart the application, and restore from backup if needed
- Data loss
  - Steps: Stop the application immediately, check backups, restore data, and verify integrity
- Security breach
  - Steps: Stop all beings, revoke all permissions, check audit logs, review access controls, and restart with restricted permissions

**Section sources**
- [troubleshooting.md:524-550](file://docs/en/troubleshooting.md#L524-L550)

## Prevention and Best Practices
- Regular backups of data and configuration with tested recovery
- Monitor CPU, memory, disk space, and network connectivity
- Keep .NET SDK and dependencies updated and apply security patches
- Test changes in development, use version control, and document modifications

**Section sources**
- [troubleshooting.md:553-577](file://docs/en/troubleshooting.md#L553-L577)

## Conclusion
This guide ties troubleshooting actions directly to system components: runtime loop, logging, storage, permissions, and web hosting. By following the step-by-step procedures, leveraging logs, and understanding component interactions, you can diagnose and resolve most issues efficiently. Adopt the recommended prevention and best practices to maintain system health and stability.