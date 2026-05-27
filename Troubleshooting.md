# Troubleshooting

<cite>
**Referenced Files in This Document**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [Debug.cs](file://src/SiliconLife.Common/Debug.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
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
This document provides a comprehensive troubleshooting guide for the Silicon Life Collective platform. It focuses on diagnosing and resolving common startup problems, configuration errors, runtime exceptions, plugin-related issues, permission and security violations, network connectivity issues, storage problems, calendar calculation errors, and recovery procedures for corrupted data, failed agent evolutions, and system crashes. It also explains debugging techniques using the Debug utility, log analysis via the logging system, and performance issue identification.

## Project Structure
The troubleshooting content integrates repository-provided documentation and code-level components:
- Troubleshooting guidance is authored in the documentation set and covers practical steps for building, runtime, permissions, storage, tools, plugins, and emergency procedures.
- The logging subsystem centralizes log management and supports multiple providers (console and file system).
- The runtime hosts the application lifecycle and includes a watchdog to detect and recover from hangs.
- Security and permission systems govern access to tools and resources.
- Executors and tool managers mediate AI-initiated operations and tool execution with permission-aware filtering.

```mermaid
graph TB
Docs["Docs: troubleshooting.md"]
DebugUtil["Common: Debug.cs"]
LogMgr["Core: LogManager.cs"]
LoggerIF["Core: ILogger.cs"]
LogEntry["Core: LogEntry.cs"]
LogLevel["Core: LogLevel.cs"]
Config["Core: Config.cs"]
ConsoleProv["Default: ConsoleLoggerProvider.cs"]
FSProv["Default: FileSystemLoggerProvider.cs"]
CoreHost["Core: CoreHost.cs"]
MainLoop["Core: MainLoop.cs"]
PermMgr["Core: PermissionManager.cs"]
ExecBase["Core: ExecutorBase.cs"]
ToolMgr["Core: ToolManager.cs"]
IStorage["Core: IStorage.cs"]
Docs --> LogMgr
Docs --> CoreHost
Docs --> MainLoop
Docs --> PermMgr
Docs --> ToolMgr
Docs --> IStorage
LogMgr --> LoggerIF
LogMgr --> LogEntry
LogMgr --> LogLevel
LogMgr --> ConsoleProv
LogMgr --> FSProv
Config --> LogMgr
CoreHost --> MainLoop
MainLoop --> PermMgr
MainLoop --> ToolMgr
ToolMgr --> ExecBase
ToolMgr --> IStorage
```

**Diagram sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [Debug.cs](file://src/SiliconLife.Common/Debug.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

## Core Components
- Logging subsystem: LogManager aggregates providers, distributes log entries, and supports reading logs. Providers include console and file system implementations.
- Configuration: Config initializes and reloads configuration, updating global logging minimum level.
- Runtime host and loop: CoreHost registers services and starts MainLoop, which runs continuously with a watchdog to detect and recover from hangs.
- Permissions and security: PermissionManager evaluates permissions using frequency cache, callbacks, and global ACLs.
- Tool execution: ToolManager discovers and executes tools, applying action-level permission filtering and recording outcomes to memory.
- Executors: ExecutorBase provides a secure execution boundary for disk, network, and command-line operations with timeouts and queueing.
- Storage: IStorage defines a key-value persistence interface with automatic JSON serialization.

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

## Architecture Overview
The logging architecture centers around LogManager, which coordinates providers and routes log entries. Config updates the global minimum level, ensuring logs align with user-configured verbosity. CoreHost initializes services and MainLoop, which continuously ticks registered objects with a watchdog to detect hangs and restart the main thread if needed.

```mermaid
classDiagram
class LogManager {
+int ProviderCount
+LogLevel GlobalMinimumLevel
+void AddProvider(provider)
+bool RemoveProvider(provider)
+ILogger GetLogger(category)
+void Flush()
+void Clear()
+LogEntry[] ReadLogs(...)
-void DistributeLog(entry)
}
class ILogger {
+string Category
+LogLevel MinimumLevel
+void Log(...)
+void Trace(...)
+void Debug(...)
+void Info(...)
+void Warn(...)
+void Error(...)
+void Critical(...)
+bool IsEnabled(level)
}
class LogEntry {
+Guid? BeingId
+DateTime Timestamp
+LogLevel Level
+string Category
+string Message
+Exception? Exception
+string ToString()
}
class LogLevel {
<<enum>>
Trace
Debug
Information
Warning
Error
Critical
None
}
class ConsoleLoggerProvider {
+string Name
+LogLevel MinimumLevel
+bool UseColors
+void WriteLog(entry)
+bool IsEnabled(level)
+void Flush()
+void Dispose()
}
class FileSystemLoggerProvider {
+string Name
+LogLevel MinimumLevel
+void WriteLog(entry)
+bool IsEnabled(level)
+void Flush()
+void Dispose()
+LogEntry[] ReadLogs(...)
}
class Config {
+ConfigDataBase Data
+void Initialize(data)
+void LoadConfig()
+void SaveConfig()
+void Reload()
+void Dispose()
}
LogManager --> ILogger : "creates"
LogManager --> ConsoleLoggerProvider : "manages"
LogManager --> FileSystemLoggerProvider : "manages"
Config --> LogManager : "updates global level"
```

**Diagram sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)

## Detailed Component Analysis

### Logging Subsystem Diagnostics
- Enable verbose logging by adjusting configuration to increase the global minimum level. LogManager caches this level and applies it across providers.
- ConsoleLoggerProvider writes colored output to the terminal; FileSystemLoggerProvider persists structured entries to time-based storage and supports reading logs.
- Use ReadLogs to filter by time range, being ID, system-only, or level.

```mermaid
sequenceDiagram
participant App as "Application"
participant Config as "Config"
participant LM as "LogManager"
participant CP as "ConsoleLoggerProvider"
participant FP as "FileSystemLoggerProvider"
App->>Config : Initialize/Load/Reload
Config-->>LM : UpdateGlobalMinimumLevel()
App->>LM : GetLogger(category)
LM-->>App : ILogger
App->>LM : Log(level, message)
LM->>CP : WriteLog(entry)
LM->>FP : WriteLog(entry)
App->>LM : ReadLogs(filters)
LM->>FP : ReadLogs(...)
FP-->>LM : List<LogEntry>
LM-->>App : List<LogEntry>
```

**Diagram sources**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)

### Runtime Host and Watchdog Recovery
- CoreHost registers services and starts MainLoop. It also manages IM manager lifecycle and plugin loader notifications.
- MainLoop maintains a continuous tick loop with pre/post callbacks and a watchdog that monitors heartbeat and restarts the main thread if hung.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Loop as "MainLoop"
participant Watchdog as "Watchdog Thread"
participant Services as "Registered Services"
Host->>Services : Register services
Host->>Loop : Start()
Loop->>Loop : Start threads (MainLoop, Watchdog)
Watchdog->>Loop : Periodically check heartbeat
alt Main thread dead or hung
Watchdog->>Loop : Restart main thread
end
Host->>Loop : Stop()
Loop->>Services : Cleanup
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

### Permission and Security Evaluation
- PermissionManager evaluates permissions using a priority chain: frequency cache, domain-specific callback, curator IM handler, global ACL, and default deny.
- Audit logs are recorded via the injected audit logger.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Found| Audit1["AuditLog + Return"]
Cache --> |Not Found| Callback["Evaluate IPermissionCallback"]
Callback --> |Not AskUser| Audit2["AuditLog + Return"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Handler["Ask IPermissionAskHandler"]
Handler --> CacheWrite["Record in FrequencyCache"]
CacheWrite --> Audit3["AuditLog + Return"]
Curator --> |No| GlobalACL["Query GlobalACL"]
GlobalACL --> |Found| Audit4["AuditLog + Return"]
GlobalACL --> |Not Found| Deny["Default Deny + AuditLog"]
Audit1 --> End(["Done"])
Audit2 --> End
Audit3 --> End
Audit4 --> End
Deny --> End
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### Tool Execution and Action-Level Permission Filtering
- ToolManager scans assemblies for tools, registers them, and filters tool action enums based on per-being permissions.
- ExecuteTool validates tool existence, applies action-level permission checks, and records successes or failures to memory.

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant TM as "ToolManager"
participant Tool as "ITool"
participant PM as "PermissionManager"
participant Mem as "SiliconBeing.Memory"
AI->>TM : ExecuteTool(name, params, being, projectId)
TM->>TM : Resolve tool and convert parameters
TM->>PM : Effective permissions (merged global + project)
PM-->>TM : Allowed actions
TM->>Tool : Execute(callerId, params)
Tool-->>TM : ToolResult
TM->>Mem : Record success or error
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### Executor Boundary and Timeout Handling
- ExecutorBase provides a secure execution boundary with queueing, timeouts, and background processing. It logs timeouts and failures and ensures graceful shutdown.

```mermaid
flowchart TD
Enqueue["Enqueue Request"] --> Worker["Background Worker Thread"]
Worker --> Execute["ExecuteCore(request)"]
Execute --> Timeout{"Completed within timeout?"}
Timeout --> |Yes| Success["Return ExecutorResult"]
Timeout --> |No| TimeoutLog["Log Timeout + Return Failed"]
Worker --> Error["Catch Exceptions"]
Error --> FailLog["Log Error + Return Failed"]
```

**Diagram sources**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)

**Section sources**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)

### Storage Interface and Persistence
- IStorage defines a key-value interface with automatic JSON serialization, enabling simple persistence for configuration and data.

```mermaid
classDiagram
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data)
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
```

**Diagram sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

## Dependency Analysis
The logging system depends on Config for global minimum level updates. CoreHost initializes services and delegates lifecycle to MainLoop, which relies on PermissionManager and ToolManager. ToolManager interacts with Executors and Storage for secure operations and persistence.

```mermaid
graph TB
Config --> LogManager
LogManager --> ConsoleLoggerProvider
LogManager --> FileSystemLoggerProvider
CoreHost --> MainLoop
MainLoop --> PermissionManager
MainLoop --> ToolManager
ToolManager --> ExecutorBase
ToolManager --> IStorage
```

**Diagram sources**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

**Section sources**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

## Performance Considerations
- Slow response time: reduce AI model complexity, enable caching, clean old data, and increase resources.
- High CPU usage: reduce concurrent beings, optimize tool code, and adjust timer intervals.
- High memory usage: clean old memories, reduce context size, and implement pagination.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Startup Problems
- Build fails with missing dependencies:
  - Run restore and build to resolve missing packages.
- .NET SDK not found:
  - Install the required SDK and verify installation.
- Port already in use:
  - Identify and terminate the process occupying the port, or change the configured port.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Configuration Errors
- Increase logging verbosity by adjusting configuration minimum level; LogManager caches and applies this setting.
- Reload configuration to propagate changes to logging minimum level.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

### Runtime Exceptions and Crashes
- System crash:
  - Check logs for the cause, restart the application, and restore from backup if needed.
- Main loop hang:
  - The watchdog detects lack of heartbeat and restarts the main thread.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

### Debugging Techniques
- Enable verbose logging via configuration.
- View logs in real time from the logs directory.
- Use the Debug utility to register a callback and capture diagnostic messages.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [Debug.cs](file://src/SiliconLife.Common/Debug.cs)

### Plugin-Related Problems
- Plugin load failure:
  - Verify forbidden namespaces and trusted assembly whitelist; ensure the plugin implements the required interface.
- Plugin tools not registered:
  - Confirm tool classes implement the interface, are public, and that the tool scanner is invoked.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Permission Errors and Security Violations
- Permission denied:
  - Check current permissions and grant appropriate access via API or UI.
- Permissions not expiring:
  - Verify system clock synchronization, correct expiration timestamps, and clear permission cache.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### Network Connectivity Issues
- Ollama connection refused:
  - Ensure the service is running, start it if needed, and test connectivity.
- Model not found:
  - Pull the required model and verify availability.
- Bailian/Volcengine errors:
  - Verify API keys, endpoints, model identifiers, and account access.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Storage Problems
- Cannot read/write data:
  - Check file permissions, storage path existence, disk space, and run with appropriate permissions.
- Data corruption:
  - Restore from backup, run storage checks, and manually repair corrupted files.
- SpeedyPack storage file corruption:
  - Use the Speedy Manager tool to check and repair files; delete mismatched index files to rebuild automatically.
- SpeedyPack auto-compaction failure:
  - Ensure the auto-compactor is running, manually trigger compaction, and verify thresholds.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)

### Tool Execution Issues
- Tool not found:
  - Verify tool name correctness, presence in the tools directory, and proper implementation.
- Tool returns error:
  - Inspect tool logs, validate input parameters, test independently, and check permissions.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Work Notes and Knowledge Network
- Cannot create work note:
  - Ensure the being exists and is running, verify write permissions, and check content validity.
- Note search returns no results:
  - Check keyword spelling, use more general terms, verify case sensitivity, and increase result limits.
- Knowledge query/path lookup failures:
  - Verify spelling, ensure knowledge is added, use search for fuzzy matching, and check for connecting paths.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Project Management and Workflow
- Cannot create project:
  - Validate project name uniqueness and write permissions; check logs for details.
- Project data loss:
  - Restore from backup, verify JSON format, and repair corrupted files.
- Workflow cannot start:
  - Ensure a template is defined, initial state is set, and project has a bound template; check workflow logs.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Tool Permission Issues
- Tool operation denied:
  - Check being’s tool permissions via API or UI and update as needed.
- Project tool permissions not taking effect:
  - Confirm configuration correctness, check for conflicts, and review audit logs.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Recovery Procedures
- Corrupted data:
  - Stop the application, restore backups, and verify integrity.
- Failed agent evolution:
  - Review logs, restore from a known-good snapshot, and re-run evolution with corrected parameters.
- System crashes:
  - Follow crash procedures, restart the application, and restore from backup if necessary.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

### Diagnostic Tools and Log Locations
- Logs directory:
  - Check system, AI, permission, and error logs for detailed error information.
- Real-time monitoring:
  - Tail log files to observe live events.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)

### Escalation Procedures
- Read documentation, check logs, and use community support channels for complex issues.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)

## Conclusion
This guide consolidates repository-backed troubleshooting practices for building, configuring, operating, and recovering the Silicon Life Collective platform. By leveraging the logging system, runtime watchdog, permission evaluation, tool execution pipeline, and storage interfaces, most issues can be diagnosed and resolved efficiently. For persistent or complex problems, escalate using documented procedures and community resources.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Best practices:
  - Perform regular backups, monitor resources, stay updated, and test changes in development before production deployment.

**Section sources**
- [troubleshooting.md](file://docs/en/troubleshooting.md)