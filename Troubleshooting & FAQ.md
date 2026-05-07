# Troubleshooting & FAQ

<cite>
**Referenced Files in This Document**
- [docs/en/troubleshooting.md](file://docs/en/troubleshooting.md)
- [src/SiliconLife.App/Web/Controllers/LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [src/SiliconLife.Core/Logging/LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [src/SiliconLife.Core/Logging/ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [src/SiliconLife.Core/Config/Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [src/SiliconLife.Default/Program.cs](file://src/SiliconLife.Default/Program.cs)
- [src/SiliconLife.Fast/Program.cs](file://src/SiliconLife.Fast/Program.cs)
- [src/SiliconLife.Core/Runtime/CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [src/SiliconLife.Core/Security/PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [src/SiliconLife.App/Web/WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [src/SiliconLife.Core/Compilation/CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [src/SiliconLife.Common/Tools/ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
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
9. [FAQ](#faq)
10. [Conclusion](#conclusion)

## Introduction
This document provides comprehensive troubleshooting guidance for the SiliconLifeCollective platform. It covers diagnostics, log analysis, debugging strategies, and solutions for common issues across compilation, permissions, performance, integration, deployment, configuration, and runtime exceptions. It also includes step-by-step procedures for development, tool integration, and web interface problems, along with an FAQ section and support resources.

## Project Structure
The troubleshooting guide focuses on the following subsystems:
- Logging and diagnostics via LogManager and providers
- Web hosting and routing via WebHost and Router
- Core lifecycle via CoreHost
- Permission management via PermissionManager
- Configuration via Config
- AI client integrations and dynamic compilation for tools and beings

```mermaid
graph TB
subgraph "Logging"
LM["LogManager"]
IL["ILogger"]
CLP["ConsoleLoggerProvider"]
FLSP["FileSystemLoggerProvider"]
end
subgraph "Web"
WH["WebHost"]
RC["Router"]
LC["LogController"]
end
subgraph "Core"
CH["CoreHost"]
CFG["Config"]
PM["PermissionManager"]
end
subgraph "AI/Tools"
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
ECT["ExecuteCodeTool"]
DBL["DynamicBeingLoader"]
end
LM --> CLP
LM --> FLSP
WH --> RC
RC --> LC
CH --> CFG
CH --> PM
DCE --> CC
ECT --> CC
DBL --> CC
```

**Diagram sources**
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Core/Logging/ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)
- [src/SiliconLife.App/Web/WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:20-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L168)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [src/SiliconLife.Core/Config/Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:85-100](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L85-L100)
- [src/SiliconLife.Core/Compilation/CompilationCore.cs:151-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L151-L196)
- [src/SiliconLife.Common/Tools/ExecuteCodeTool.cs:158-192](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L158-L192)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:111-145](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L111-L145)

**Section sources**
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.App/Web/WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Config/Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [src/SiliconLife.Default/Program.cs:31-373](file://src/SiliconLife.Default/Program.cs#L31-L373)
- [src/SiliconLife.Fast/Program.cs:32-499](file://src/SiliconLife.Fast/Program.cs#L32-L499)

## Core Components
- Logging: LogManager centralizes providers and distributes log entries. Providers include ConsoleLoggerProvider and FileSystemLoggerProvider. FileSystemLoggerProvider implements ILogReader for UI log queries.
- Web: WebHost hosts HTTP endpoints using HttpListener and routes requests via Router. LogController exposes log listing and filtering.
- Core: CoreHost initializes services, starts MainLoop, and manages lifecycle. Config loads and saves configuration data.
- Permissions: PermissionManager evaluates permission requests across frequency cache, callback, curator prompt, and Global ACL.
- AI/Tools: DynamicCompilationExecutor and CompilationCore compile and instantiate user-provided code safely. ExecuteCodeTool executes compiled code with timeouts. DynamicBeingLoader compiles custom being code.

**Section sources**
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)
- [src/SiliconLife.App/Web/WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:20-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L168)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [src/SiliconLife.Core/Config/Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:85-100](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L85-L100)
- [src/SiliconLife.Core/Compilation/CompilationCore.cs:151-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L151-L196)
- [src/SiliconLife.Common/Tools/ExecuteCodeTool.cs:158-192](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L158-L192)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:111-145](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L111-L145)

## Architecture Overview
The system integrates logging, web hosting, core lifecycle, permissions, and dynamic compilation. The web UI reads logs via LogController, which delegates to LogManager and FileSystemLoggerProvider for persistence and retrieval.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant LogCtl as "LogController"
participant LM as "LogManager"
participant FS as "FileSystemLoggerProvider"
Client->>Router : GET /api/logs/list
Router->>LogCtl : Route request
LogCtl->>LM : ReadLogs(filters, paging)
LM->>FS : ReadLogs(filters)
FS-->>LM : List<LogEntry>
LM-->>LogCtl : List<LogEntry>
LogCtl-->>Client : JSON {logs, page, pageSize, total, totalPages}
```

**Diagram sources**
- [src/SiliconLife.App/Web/Controllers/LogController.cs:59-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L136)
- [src/SiliconLife.Core/Logging/LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:81-139](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L81-L139)

**Section sources**
- [src/SiliconLife.App/Web/Controllers/LogController.cs:20-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L168)
- [src/SiliconLife.Core/Logging/LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:81-139](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L81-L139)

## Detailed Component Analysis

### Logging and Diagnostics
- LogManager manages providers and distributes log entries. It supports global minimum level and per-provider filtering.
- ConsoleLoggerProvider writes colored console logs and respects minimum level.
- FileSystemLoggerProvider persists logs to time-stamped files and implements ILogReader for UI queries.

```mermaid
classDiagram
class ILogger {
+string Category
+LogLevel MinimumLevel
+Log(beingId, level, message)
+Debug/Info/Warn/Error/Critical(...)
+IsEnabled(level) bool
}
class LogManager {
+Instance
+GlobalMinimumLevel
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category) ILogger
+ReadLogs(...) LogEntry[]
}
class ConsoleLoggerProvider {
+Name
+MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
class FileSystemLoggerProvider {
+Name
+MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+ReadLogs(...) LogEntry[]
+Flush()
+Dispose()
}
LogManager --> ILogger : "creates"
LogManager --> ConsoleLoggerProvider : "manages"
LogManager --> FileSystemLoggerProvider : "manages"
FileSystemLoggerProvider ..|> ILogReader
```

**Diagram sources**
- [src/SiliconLife.Core/Logging/ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)

**Section sources**
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)

### Web Hosting and UI Logs
- WebHost starts HttpListener on localhost and routes requests to Router.
- LogController handles log listing, filtering by level, date range, and being/system scope, and paginates results.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant WH as "WebHost"
participant Router as "Router"
participant LogCtl as "LogController"
participant LM as "LogManager"
Client->>WH : HTTP request
WH->>Router : GetContext()
Router->>LogCtl : Handle()
LogCtl->>LM : ReadLogs(filters)
LM-->>LogCtl : List<LogEntry>
LogCtl-->>Client : JSON logs
```

**Diagram sources**
- [src/SiliconLife.App/Web/WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:31-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L136)
- [src/SiliconLife.Core/Logging/LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)

**Section sources**
- [src/SiliconLife.App/Web/WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:31-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L136)

### Core Lifecycle and Startup
- CoreHost registers services into ServiceLocator, starts MainLoop, and manages graceful shutdown.
- Default and Fast programs initialize logging, plugins, storage, workflow, chat, audit, token usage, knowledge network, ACL, and web server.

```mermaid
sequenceDiagram
participant App as "Program.Main"
participant CH as "CoreHost"
participant WH as "WebHost"
App->>CH : Build and StartAsync()
CH->>CH : Register services
CH->>CH : Start MainLoop
App->>WH : StartAsync()
WH-->>App : Started on port
```

**Diagram sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [src/SiliconLife.Default/Program.cs:149-180](file://src/SiliconLife.Default/Program.cs#L149-L180)
- [src/SiliconLife.Fast/Program.cs:162-192](file://src/SiliconLife.Fast/Program.cs#L162-L192)

**Section sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [src/SiliconLife.Default/Program.cs:149-180](file://src/SiliconLife.Default/Program.cs#L149-L180)
- [src/SiliconLife.Fast/Program.cs:162-192](file://src/SiliconLife.Fast/Program.cs#L162-L192)

### Permissions and Auditing
- PermissionManager evaluates permission requests across frequency cache, callback, curator prompt, and Global ACL, and audits decisions.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Found| Audit1["AuditLog + Return"]
Cache --> |Not Found| Callback["Check IPermissionCallback"]
Callback --> |Allowed/Denied| Audit2["AuditLog + Return"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record in FrequencyCache"]
Record --> Audit3["AuditLog + Return"]
Curator --> |No| ACL["Check GlobalACL"]
ACL --> |Found| Audit4["AuditLog + Return"]
ACL --> |Not Found| Audit5["AuditLog Deny + Return"]
```

**Diagram sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### Dynamic Compilation and Tool Execution
- DynamicCompilationExecutor performs security scanning before compiling via CompilationCore.
- ExecuteCodeTool executes compiled code with timeout and returns ToolResult.
- DynamicBeingLoader validates references and compiles custom being code.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant CC as "CompilationCore"
participant ECT as "ExecuteCodeTool"
Caller->>DCE : Compile(sourceCode)
DCE->>DCE : Security scan
DCE->>CC : Compile(sourceCode)
CC-->>DCE : CompilationResult
Caller->>ECT : ExecuteCodeTool.Execute(compiledResult)
ECT->>CC : CreateInstance(result)
ECT-->>Caller : ToolResult
```

**Diagram sources**
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:85-100](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L85-L100)
- [src/SiliconLife.Core/Compilation/CompilationCore.cs:151-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L151-L196)
- [src/SiliconLife.Common/Tools/ExecuteCodeTool.cs:158-192](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L158-L192)

**Section sources**
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:85-100](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L85-L100)
- [src/SiliconLife.Core/Compilation/CompilationCore.cs:151-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L151-L196)
- [src/SiliconLife.Common/Tools/ExecuteCodeTool.cs:158-192](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L158-L192)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:111-145](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L111-L145)

## Dependency Analysis
- Logging depends on LogManager and providers; ConsoleLoggerProvider is added early in Program.Main; FileSystemLoggerProvider is added after config initialization.
- WebHost depends on Router; LogController depends on LogManager for log retrieval.
- CoreHost depends on Config and registers services; Default/Fast programs orchestrate initialization order.
- PermissionManager depends on GlobalACL and optional callback; audits via AuditLogger.

```mermaid
graph LR
Program_Default["Program (Default)"] --> ConsoleLoggerProvider
Program_Default --> FileSystemLoggerProvider
Program_Fast["Program (Fast)"] --> SpeedyLoggerProvider
WebHost --> Router
Router --> LogController
LogController --> LogManager
LogManager --> FileSystemLoggerProvider
CoreHost --> Config
CoreHost --> PermissionManager
PermissionManager --> GlobalACL
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:39-60](file://src/SiliconLife.Default/Program.cs#L39-L60)
- [src/SiliconLife.Fast/Program.cs:41-62](file://src/SiliconLife.Fast/Program.cs#L41-L62)
- [src/SiliconLife.App/Web/WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:20-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L168)
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

**Section sources**
- [src/SiliconLife.Default/Program.cs:39-60](file://src/SiliconLife.Default/Program.cs#L39-L60)
- [src/SiliconLife.Fast/Program.cs:41-62](file://src/SiliconLife.Fast/Program.cs#L41-L62)
- [src/SiliconLife.App/Web/WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [src/SiliconLife.App/Web/Controllers/LogController.cs:20-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L168)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Performance Considerations
- Reduce AI model complexity, enable caching, clean old data, increase resources.
- Monitor CPU usage for excessive beings, infinite loops, or frequent timers.
- Monitor memory via UI dashboard and reduce context size or implement pagination.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Build and Compilation
- Missing dependencies: run restore and build.
- .NET SDK not found: install .NET 9 SDK and verify version.

**Section sources**
- [docs/en/troubleshooting.md:11-36](file://docs/en/troubleshooting.md#L11-L36)

### AI Connection Issues
- Ollama connection refused: check service status, start service, test endpoint.
- Model not found: pull required model and list available models.
- DashScope 404: verify API key, model name, region, and account access.

**Section sources**
- [docs/en/troubleshooting.md:42-88](file://docs/en/troubleshooting.md#L42-L88)

### Runtime Issues
- Port already in use: kill process or change port in configuration.
- Being won’t start: check soul file validity, AI client configuration, and tail logs.
- Out of memory: adjust heap size for Default, reduce concurrent beings for Fast, archive logs and clean memories.

**Section sources**
- [docs/en/troubleshooting.md:94-157](file://docs/en/troubleshooting.md#L94-L157)

### Permission Issues
- Permission denied: check current permissions, grant permission via API/UI, or use Web UI Permission Management.
- Permissions not expiring: check system clock sync, verify expiresAt, clear permission cache.

**Section sources**
- [docs/en/troubleshooting.md:163-198](file://docs/en/troubleshooting.md#L163-L198)

### Web UI Issues
- Cannot access Web UI: verify server running, correct URL, firewall, and logs.
- SSE not working: check browser support, disable proxy buffering, network stability, or try another browser.
- UI looks broken: clear cache, change skin, inspect console, disable extensions.

**Section sources**
- [docs/en/troubleshooting.md:203-237](file://docs/en/troubleshooting.md#L203-L237)

### Storage Issues
- Cannot read/write data: check file permissions, storage path existence, disk space, and run with proper permissions.
- Data corruption: restore from backup, use Web UI System > Storage Check, manually fix corrupted files.
- SpeedyPack corruption (Fast): use SiliconLife.Speedy.Manager, verify index file, delete corrupted index, restore from backup.
- SpeedyPack auto-compaction failure (Fast): check compactor status, manually trigger compaction, verify thresholds, use manager tool.

**Section sources**
- [docs/en/troubleshooting.md:242-293](file://docs/en/troubleshooting.md#L242-L293)

### Tool Execution Issues
- Tool not found: verify tool name, existence in Tools directory, rebuild project, check tool implementation.
- Tool returns error: check tool logs, validate inputs, test independently, check permissions.

**Section sources**
- [docs/en/troubleshooting.md:298-323](file://docs/en/troubleshooting.md#L298-L323)

### Plugin Issues
- Plugin load failure: check forbidden namespaces, trusted assembly whitelist, correct IPlugin implementation, review security check logs.
- Plugin tool not registered: confirm tool implements ITool, is public, ToolManager.ScanAllPluginAssemblies invoked, rebuild and restart.

**Section sources**
- [docs/en/troubleshooting.md:328-351](file://docs/en/troubleshooting.md#L328-L351)

### Work Notes Issues
- Cannot create work note: check being exists and running, storage write permissions, non-empty content, view logs for details.
- Note search returns no results: verify keyword spelling, try general keywords, case-sensitive checks, increase max_results.
- Note directory generation slow: expected for large volumes; archive old notes, use search instead of browsing.

**Section sources**
- [docs/en/troubleshooting.md:356-392](file://docs/en/troubleshooting.md#L356-L392)

### Knowledge Network Issues
- Knowledge query returns empty: verify spelling, ensure knowledge added, use search for fuzzy matching.
- Knowledge path finding fails: verify concepts exist, check associations, add more knowledge, reduce path length limit.
- Knowledge validation fails: check triple format, confidence range, duplicates, review validation errors.
- Knowledge statistics inaccurate: wait for cache updates, verify delete succeeded, restart app, re-query via API.

**Section sources**
- [docs/en/troubleshooting.md:397-452](file://docs/en/troubleshooting.md#L397-L452)

### Project Management Issues
- Cannot create project: check non-empty name, uniqueness, storage write permissions, view logs for details.
- Project data lost: check storage directory exists, restore from backup, verify JSON format, manually fix corrupted files.

**Section sources**
- [docs/en/troubleshooting.md:457-481](file://docs/en/troubleshooting.md#L457-L481)

### Debugging
- Enable verbose logging: edit configuration to set logging level to debug.
- Check logs: logs stored under logs/, view in real-time with tail.
- Using debugger: run Default or Fast projects in Debug configuration and attach IDE debugger.

**Section sources**
- [docs/en/troubleshooting.md:486-533](file://docs/en/troubleshooting.md#L486-L533)

### Performance Problems
- Slow response time: reduce model complexity, enable caching, clean old data, increase resources.
- High CPU usage: reduce concurrent beings, optimize tool code, adjust timer intervals.
- High memory usage: monitor via UI dashboard, clean old memories, reduce context size, implement pagination.

**Section sources**
- [docs/en/troubleshooting.md:539-571](file://docs/en/troubleshooting.md#L539-L571)

### Emergency Procedures
- System crash: check logs, restart Default or Fast, restore from backup if needed.
- Data loss: stop application, check backups, restore data, verify integrity.
- Security breach: stop all beings, revoke all permissions, check audit logs, review access controls, restart with restricted permissions.

**Section sources**
- [docs/en/troubleshooting.md:596-627](file://docs/en/troubleshooting.md#L596-L627)

### Prevention
- Regular backups: backup data directory, configuration, test recovery.
- Monitor resources: watch CPU/memory usage, monitor disk space, check network connectivity.
- Stay updated: update .NET SDK, dependencies, apply security patches.
- Test changes: test in development, use version control, document changes.

**Section sources**
- [docs/en/troubleshooting.md:632-653](file://docs/en/troubleshooting.md#L632-L653)

## FAQ

### Architecture
- How does logging work across components?
  - LogManager aggregates providers and distributes entries globally; ConsoleLoggerProvider prints to console; FileSystemLoggerProvider persists to time-stamped files and supports UI log queries.

**Section sources**
- [src/SiliconLife.Core/Logging/LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)

### Security
- How are permissions evaluated?
  - Frequency cache, custom callback, curator prompt, Global ACL, default deny. Audit logs decisions.

**Section sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Usage Patterns
- How do I enable detailed logging for debugging?
  - Edit configuration to set logging level to debug and tail logs for real-time insight.

**Section sources**
- [docs/en/troubleshooting.md:486-511](file://docs/en/troubleshooting.md#L486-L511)

### Support Resources
- Where to find documentation and help?
  - Quick Start, Development Guide, API Reference, Architecture Guide, Security Documentation.

**Section sources**
- [docs/en/troubleshooting.md:575-591](file://docs/en/troubleshooting.md#L575-L591)

## Conclusion
This guide consolidates practical troubleshooting steps, diagnostic techniques, and debugging strategies for the SiliconLifeCollective platform. By leveraging the logging infrastructure, understanding the web hosting and core lifecycle, and following the permission and compilation patterns, most issues can be resolved efficiently. Use the emergency procedures for severe incidents and adopt preventive practices for long-term stability.