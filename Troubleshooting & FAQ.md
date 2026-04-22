# Troubleshooting & FAQ

<cite>
**Referenced Files in This Document**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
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
This document provides comprehensive troubleshooting and FAQ guidance for Silicon Life Collective. It consolidates common issues, error messages, and their solutions across silicon being operations, AI integrations, permission systems, compilation and tool execution, and the web interface. It also includes diagnostic techniques, log analysis, debugging strategies, performance optimization tips, and best practices. The content is organized by problem categories and severity levels to help users resolve issues quickly and prevent future occurrences.

## Project Structure
The system is composed of:
- Core runtime and services (logging, performance monitoring, permission management, AI orchestration, tool management, executors, storage)
- Default implementations for AI clients (DashScope, Ollama), web hosting, and program lifecycle
- Web UI controllers and views for administration and interaction

```mermaid
graph TB
subgraph "Core"
LM["LogManager"]
PM["PerformanceMonitor"]
Perm["PermissionManager"]
Ctx["ContextManager"]
TM["ToolManager"]
Exec["ExecutorBase"]
Store["IStorage"]
end
subgraph "Default"
Prog["Program"]
WH["WebHost"]
DS["DashScopeClient"]
OL["OllamaClient"]
end
Prog --> WH
Prog --> LM
Prog --> Store
Prog --> Ctx
Prog --> Perm
Prog --> TM
Prog --> Exec
Ctx --> DS
Ctx --> OL
WH --> Prog
```

**Diagram sources**
- [Program.cs:36-138](file://src/SiliconLife.Default/Program.cs#L36-L138)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L676)
- [OllamaClient.cs:124-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L644)

**Section sources**
- [Program.cs:36-138](file://src/SiliconLife.Default/Program.cs#L36-L138)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)

## Core Components
- Logging and diagnostics: centralized logging with configurable providers and levels.
- Performance monitoring: rolling statistics for named operations.
- Permission management: layered policy evaluation with user frequency cache, callbacks, and global ACL.
- AI orchestration: context building, tool call loop, streaming and fallback handling.
- Tool management: reflection-based discovery and execution with safety checks.
- Executors: secure queues for disk/network/command operations with timeouts.
- Storage: key-value persistence with JSON serialization.
- Web hosting: HttpListener-based server with graceful start/stop and error handling.

**Section sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)

## Architecture Overview
The runtime initializes configuration, logging, storage, chat, audit, and permission systems. The CoreHost starts the main loop, and the WebHost serves controllers. AI requests flow through ContextManager to IAIClient implementations (DashScope or Ollama), with tool calls executed via ToolManager and Executors.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant WH as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant Ctx as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
participant Exec as "ExecutorBase"
UI->>WH : HTTP request
WH->>Router : route
Router->>Ctrl : dispatch
Ctrl->>Ctx : GetResponse/Stream
Ctx->>AI : Chat/ChatAsync/ChatStreamAsync
AI-->>Ctx : AIResponse (text/tool_calls)
alt tool_calls present
Ctx->>TM : ExecuteTool(name,args)
TM->>Exec : Execute(request)
Exec-->>TM : ExecutorResult
TM-->>Ctx : ToolResult
Ctx->>AI : continue with tool results
end
AI-->>Ctrl : final response
Ctrl-->>WH : render/view
WH-->>UI : HTTP response
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [ContextManager.cs:378-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L552)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Detailed Component Analysis

### Logging and Diagnostics
- LogManager centralizes providers and distributes log entries respecting global minimum level and per-logger minimum level.
- Providers include console and filesystem; logs are flushed and cleared on dispose.
- Use verbose logging to capture detailed traces and warnings.

```mermaid
classDiagram
class LogManager {
+GetLogger(category) ILogger
+AddProvider(provider) LogManager
+RemoveProvider(provider) bool
+Flush() void
+Clear() void
+GlobalMinimumLevel LogLevel
}
class ILoggerProvider {
<<interface>>
+WriteLog(entry) void
+Flush() void
+IsEnabled(level) bool
}
class ILogger {
<<interface>>
+Log(level,message) void
+Debug(format,args) void
+Warn(message,ex?) void
+Error(message,ex?) void
+Critical(message,ex?) void
}
LogManager --> ILoggerProvider : "manages"
LogManager --> ILogger : "creates"
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

### Performance Monitoring
- PerformanceMonitor records execution times for named operations with a fixed-size rolling window.
- Provides average/min/max and last-executed timestamp for diagnosis.

```mermaid
classDiagram
class PerformanceMonitor {
+Record(name, executionTime) void
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string,PerformanceRecord~
+Clear() void
}
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
PerformanceMonitor --> PerformanceRecord : "produces"
```

**Diagram sources**
- [PerformanceMonitor.cs:20-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L20-L140)

**Section sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)
- [PerformanceMonitor.cs:86-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L105)

### Permission Management
- PermissionManager evaluates permissions using a priority chain: user frequency cache, domain-specific callback, curator IM ask handler, or global ACL.
- Audits decisions and supports custom callback replacement/reset.

```mermaid
flowchart TD
Start(["CheckPermission(caller, type, resource)"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Allowed/Denied| Audit1["AuditLog + return"]
Cache --> |AskUser| CB["Check IPermissionCallback"]
CB --> |Allowed/Denied| Audit2["AuditLog + return"]
CB --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| Ask["Ask IM handler"]
Ask --> CacheStore["Store in cache (optional)"]
CacheStore --> Audit3["AuditLog + return"]
Curator --> |No| ACL["Check GlobalACL"]
ACL --> |Found Allowed/Denied| Audit4["AuditLog + return"]
ACL --> |Not Found| Deny["Default deny"]
Deny --> Audit5["AuditLog + return"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### AI Integration (ContextManager and Clients)
- ContextManager builds AI requests, handles tool call loops, streams responses, and records token usage.
- IAIClient defines chat/generate APIs and streaming semantics.
- DashScopeClient and OllamaClient implement IAIClient with OpenAI-compatible and native formats respectively.

```mermaid
classDiagram
class ContextManager {
+HasWork bool
+Session SessionBase
+GetResponse(scenarioContext) AIResponse
+GetResponseAsync(scenarioContext) Task~AIResponse~
+GetResponseStreamAsync(scenarioContext,cancellation) Task~AIResponse~
-BuildRequest(scenarioContext) AIRequest
-ExecuteToolCalls(toolCalls) ChatMessage[]
}
class IAIClient {
<<interface>>
+Endpoint string
+DefaultModel string
+StreamingMode bool?
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request,cancellation) IAsyncEnumerable~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
}
class DashScopeClient {
+Endpoint string
+DefaultModel string
+StreamingMode bool?
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request,cancellation) IAsyncEnumerable~AIResponse~
}
class OllamaClient {
+Endpoint string
+DefaultModel string
+StreamingMode bool?
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request,cancellation) IAsyncEnumerable~AIResponse~
}
ContextManager --> IAIClient : "uses"
DashScopeClient ..|> IAIClient
OllamaClient ..|> IAIClient
```

**Diagram sources**
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L676)
- [OllamaClient.cs:124-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L644)

**Section sources**
- [ContextManager.cs:378-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L552)
- [IAIClient.cs:20-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L20-L61)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L156-L200)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L242)

### Tool Management and Execution
- ToolManager discovers tools via reflection, registers instances, and executes them with caller identity and parameters.
- Tool execution failures are captured and logged.

```mermaid
flowchart TD
TMStart(["ExecuteTool(name, callerId, params)"]) --> Lookup["Lookup tool by name"]
Lookup --> Found{"Tool found?"}
Found --> |No| Fail["Return ToolResult.Failed('not found')"]
Found --> |Yes| Exec["tool.Execute(callerId, params)"]
Exec --> Result{"Success?"}
Result --> |Yes| Ok["Return ToolResult"]
Result --> |No| Err["Log error + return ToolResult.Failed"]
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

**Section sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

### Executors and Security Boundaries
- ExecutorBase provides a thread-safe queue, timeouts, and background processing for secure operations.
- Enqueue returns false if not running; Execute wraps ExecuteCore with timeout and aggregates exceptions.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Exec as "ExecutorBase"
Caller->>Exec : Enqueue(request)
alt running
Exec-->>Caller : true
Exec->>Exec : ProcessQueue()
Exec->>Exec : ExecuteCore(request)
Exec-->>Caller : ExecutorResult
else not running
Exec-->>Caller : false
end
```

**Diagram sources**
- [ExecutorBase.cs:93-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L103)
- [ExecutorBase.cs:139-153](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L139-L153)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

**Section sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)

### Web Hosting and Startup
- WebHost uses HttpListener, supports intranet binding, and logs listener exceptions with actionable hints.
- Program initializes configuration, logging, storage, chat, audit, permission systems, and starts CoreHost and WebHost.

```mermaid
sequenceDiagram
participant Prog as "Program.Main"
participant WH as "WebHost"
Prog->>Prog : Initialize config/logging/storage
Prog->>WH : StartAsync(port, router, allowIntranet)
alt success
WH-->>Prog : started
else HttpListenerException
WH-->>Prog : error + advice
end
```

**Diagram sources**
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)
- [WebHost.cs:41-68](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L68)

**Section sources**
- [WebHost.cs:55-60](file://src/SiliconLife.Default/Web/WebHost.cs#L55-L60)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

## Dependency Analysis
- Core components depend on LogManager for logging and are wired in Program.
- ContextManager depends on IAIClient implementations for AI services.
- ToolManager depends on ITool implementations and is invoked by ContextManager.
- Executors encapsulate disk/network/command operations initiated by tools.
- WebHost depends on Router and controllers to handle requests.

```mermaid
graph LR
Prog["Program"] --> WH["WebHost"]
Prog --> LM["LogManager"]
Prog --> Store["IStorage"]
Prog --> Ctx["ContextManager"]
Prog --> Perm["PermissionManager"]
Prog --> TM["ToolManager"]
Prog --> Exec["ExecutorBase"]
Ctx --> IAIC["IAIClient"]
IAIC --> DS["DashScopeClient"]
IAIC --> OL["OllamaClient"]
WH --> Router["Router"]
```

**Diagram sources**
- [Program.cs:36-138](file://src/SiliconLife.Default/Program.cs#L36-L138)
- [ContextManager.cs:32-66](file://src/SiliconLife.Core/AI/ContextManager.cs#L32-L66)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [WebHost.cs:19-97](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L97)

**Section sources**
- [Program.cs:36-138](file://src/SiliconLife.Default/Program.cs#L36-L138)

## Performance Considerations
- Optimize AI model complexity, enable caching, clean old data, and increase system resources for slow response times.
- Reduce concurrent beings, optimize tool code, and adjust timer intervals for high CPU usage.
- Monitor memory via dashboard and reduce context size or implement pagination for high memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Build and Compilation
- Missing dependencies (e.g., Roslyn-related) require restoring packages and rebuilding.
- .NET SDK not found requires installing the correct SDK version and verifying installation.

**Section sources**
- [troubleshooting.md:7-18](file://docs/en/troubleshooting.md#L7-L18)
- [troubleshooting.md:20-32](file://docs/en/troubleshooting.md#L20-L32)

### AI Connection Issues
- Ollama connection refused: verify service is running, start it if needed, and test connectivity.
- Model not found: pull the required model and confirm availability.
- DashScope 404 error: verify API key, model name, region endpoint, and account access.

**Section sources**
- [troubleshooting.md:38-71](file://docs/en/troubleshooting.md#L38-L71)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L242)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L156-L200)

### Runtime Issues
- Port already in use: identify and terminate the process, or change the configured port.
- Being won’t start: check soul file validity, AI client configuration, and inspect logs.
- Out of memory: increase heap size and archive/cleanup old logs and memories.

**Section sources**
- [troubleshooting.md:90-147](file://docs/en/troubleshooting.md#L90-L147)
- [WebHost.cs:55-60](file://src/SiliconLife.Default/Web/WebHost.cs#L55-L60)

### Permission Issues
- Permission denied: check current permissions, grant required permissions, or use the Web UI.
- Permission not expiring: verify system clock synchronization, correct expiration fields, and clear permission cache.

**Section sources**
- [troubleshooting.md:151-188](file://docs/en/troubleshooting.md#L151-L188)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Web UI Issues
- Cannot access Web UI: verify server is running, correct URL, firewall, and check startup logs.
- SSE not working: verify browser support, disable proxy buffering, check network stability, or try another browser.
- UI looks broken: clear browser cache, change skins, check browser console, and disable extensions.

**Section sources**
- [troubleshooting.md:191-227](file://docs/en/troubleshooting.md#L191-L227)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)

### Storage Issues
- Cannot read/write data: check file permissions, verify storage path existence, disk space, and run with appropriate privileges.
- Data corruption: restore from backup, run storage integrity checks via Web UI, and fix files manually.

**Section sources**
- [troubleshooting.md:230-259](file://docs/en/troubleshooting.md#L230-L259)
- [IStorage.cs:26-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L26-L48)

### Tool Execution Issues
- Tool not found: verify tool name spelling, ensure tool is in the Tools directory, rebuild, and confirm implementation.
- Tool returns error: check tool logs, verify input parameters, test tool independently, and review permissions.

**Section sources**
- [troubleshooting.md:262-289](file://docs/en/troubleshooting.md#L262-L289)
- [ToolManager.cs:184-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L202)

### Debugging
- Enable verbose logging by adjusting configuration minimum level.
- Check logs in the logs directory and tail them in real-time.
- Use debugger by running in Debug configuration and attaching from IDE.

**Section sources**
- [troubleshooting.md:292-329](file://docs/en/troubleshooting.md#L292-L329)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)

### Performance Issues
- Slow response times: reduce model complexity, enable caching, clean old data, and increase resources.
- High CPU usage: reduce concurrent beings, optimize tool code, and adjust timer intervals.
- High memory usage: monitor via dashboard and reduce context size or implement pagination.

**Section sources**
- [troubleshooting.md:333-366](file://docs/en/troubleshooting.md#L333-L366)
- [PerformanceMonitor.cs:86-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L105)

### Emergency Procedures
- System crash: check logs for causes, restart the application, and restore from backup if needed.
- Data loss: stop the application, check backups, restore data, and verify integrity.
- Security breach: stop all beings, revoke permissions, check audit logs, review access controls, and restart with restricted permissions.

**Section sources**
- [troubleshooting.md:390-416](file://docs/en/troubleshooting.md#L390-L416)

### Prevention
- Regular backups of data and configuration; test restore procedures.
- Monitor CPU/memory/disk/network; keep .NET SDK and dependencies updated; apply security patches.
- Test changes in development, use version control, and document changes.

**Section sources**
- [troubleshooting.md:419-442](file://docs/en/troubleshooting.md#L419-L442)

## FAQ

### Architecture Decisions
- Why is logging centralized with providers?
  - Centralized logging enables flexible output targets (console, file) and consistent filtering via global and per-logger minimum levels.

- Why is AI orchestration separated from tool execution?
  - Separation ensures AI can propose actions (tool calls) while tool execution remains under strict permission and security boundaries enforced by executors.

- Why is HttpListener used for the web server?
  - HttpListener provides straightforward HTTP handling suitable for embedded scenarios and allows precise control over prefixes and error reporting.

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [ContextManager.cs:378-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L552)
- [WebHost.cs:41-68](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L68)

### Security Considerations
- How are AI-initiated operations secured?
  - All disk, network, and command-line operations must pass through executors, which enforce timeouts and operate in a controlled queue.

- How are permissions evaluated?
  - Multi-layered evaluation via user frequency cache, domain-specific callbacks, curator IM handlers, and global ACL with default deny.

**Section sources**
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Best Practices
- Keep AI models lean for responsiveness; leverage caching and periodic cleanup.
- Use streaming where supported for better UX; implement fallbacks for non-streaming clients.
- Maintain minimal tool surface area; restrict tools to those necessary for the being’s role.

**Section sources**
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

## Conclusion
This guide consolidates practical troubleshooting steps, diagnostic techniques, and preventive measures for Silicon Life Collective. By leveraging structured logging, performance monitoring, permission auditing, and secure executors, most issues can be diagnosed and resolved efficiently. For persistent or complex problems, follow the emergency procedures and escalate accordingly.