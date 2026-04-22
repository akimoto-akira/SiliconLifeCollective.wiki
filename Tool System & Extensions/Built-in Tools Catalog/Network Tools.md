# Network Tools

<cite>
**Referenced Files in This Document**
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [ExecutorView.cs](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs)
- [security.md](file://docs/en/security.md)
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
This document describes the NetworkTool and the underlying network stack that enables HTTP requests within the system. It covers:
- HTTP request construction and execution
- Parameter schemas and validation
- Timeout configuration and error handling
- Permission gating and secure communication patterns
- Monitoring and observability
- Practical examples for external API integration and network monitoring

## Project Structure
The network tooling spans three layers:
- Tool layer: NetworkTool exposes a simple interface for AI agents to issue HTTP requests.
- Executor layer: NetworkExecutor performs the actual HTTP operations with timeouts and permission checks.
- Web layer: ExecutorController and ExecutorView expose runtime status for monitoring.

```mermaid
graph TB
subgraph "Tool Layer"
NT["NetworkTool"]
TM["ToolManager"]
TD["ToolDefinition"]
end
subgraph "Executor Layer"
NE["NetworkExecutor"]
ER["ExecutorRequest"]
ERes["ExecutorResult"]
EB["ExecutorBase"]
SL["ServiceLocator"]
end
subgraph "Web Layer"
EC["ExecutorController"]
EV["ExecutorView"]
RT["Router"]
end
NT --> TM
TM --> TD
NT --> NE
NE --> ER
NE --> ERes
NE --> EB
NE --> SL
EC --> EV
RT --> EC
```

**Diagram sources**
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [ExecutorBase.cs:33-104](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L33-L104)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ServiceLocator.cs:94-146](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L146)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ExecutorView.cs:83-92](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L83-L92)
- [Router.cs:22-83](file://src/SiliconLife.Default/Web/Router.cs#L22-L83)

**Section sources**
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ExecutorView.cs:83-92](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L83-L92)
- [Router.cs:22-83](file://src/SiliconLife.Default/Web/Router.cs#L22-L83)

## Core Components
- NetworkTool: Exposes the "network" tool with a JSON schema for parameters and executes requests via NetworkExecutor.
- NetworkExecutor: Performs HTTP requests with timeout enforcement, permission checks, and structured error reporting.
- ExecutorRequest/ExecutorResult: Unified request/result models for executors.
- ToolManager/ToolDefinition: Tool registration and discovery for AI function calling.
- ServiceLocator: Provides the PermissionManager used by NetworkExecutor for permission checks.
- Web monitoring: ExecutorController and ExecutorView expose runtime status for executors.

Key capabilities:
- HTTP GET/POST with JSON body and custom headers
- URL validation and truncation of large responses
- Timeout control and structured error propagation
- Permission gating per silicon being
- Observability via logs and web status endpoint

**Section sources**
- [NetworkTool.cs:40-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L40-L120)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ServiceLocator.cs:94-146](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L146)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

## Architecture Overview
The network request lifecycle:
1. Tool layer validates parameters and constructs an ExecutorRequest.
2. NetworkExecutor checks permissions and executes the HTTP request with a timeout.
3. Results are returned as ExecutorResult and translated to ToolResult by NetworkTool.
4. Web layer surfaces executor status for monitoring.

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant Tool as "NetworkTool"
participant Exec as "NetworkExecutor"
participant Perm as "PermissionManager"
participant Net as "HttpClient"
participant Web as "ExecutorController"
Agent->>Tool : "network" tool call with parameters
Tool->>Tool : "Validate parameters and build request"
Tool->>Exec : "Execute(ExecutorRequest)"
Exec->>Perm : "CheckPermission(callerId, NetworkAccess, url)"
Perm-->>Exec : "Allowed/Denied/AskUser"
alt "Denied"
Exec-->>Tool : "ExecutorResult.Failed"
Tool-->>Agent : "ToolResult.Failed"
else "Allowed"
Exec->>Exec : "ExecuteCore(request)"
Exec->>Net : "SendAsync(HttpRequestMessage)"
Net-->>Exec : "HttpResponseMessage"
Exec-->>Tool : "ExecutorResult.Successful/Failed"
Tool-->>Agent : "Truncated output or error"
end
Web->>Exec : "GET /api/executors/status"
Exec-->>Web : "{ name : 'NetworkExecutor', status, queueCount }"
```

**Diagram sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Detailed Component Analysis

### NetworkTool
Responsibilities:
- Define tool metadata and parameter schema
- Validate inputs (URL presence and scheme)
- Construct ExecutorRequest and delegate execution
- Truncate long responses and propagate errors

Parameter schema:
- url: string, required
- method: string enum ["GET","POST"], default "GET"
- body: string, optional (sent as application/json for supported methods)
- headers: object, optional key-value pairs

Behavior:
- Rejects missing or invalid URLs
- Converts method to uppercase
- Flattens headers to string dictionary
- Truncates output longer than a fixed threshold

```mermaid
flowchart TD
Start(["Tool Execute"]) --> CheckUrl["Check 'url' present and scheme"]
CheckUrl --> UrlValid{"Valid?"}
UrlValid --> |No| FailUrl["Return ToolResult.Failed"]
UrlValid --> |Yes| BuildReq["Build ExecutorRequest"]
BuildReq --> Exec["NetworkExecutor.Execute"]
Exec --> Success{"Success?"}
Success --> |Yes| Trunc["Truncate output (>5000 chars)"]
Trunc --> ReturnOk["Return ToolResult.Successful"]
Success --> |No| ReturnErr["Return ToolResult.Failed"]
```

**Diagram sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)

**Section sources**
- [NetworkTool.cs:40-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L40-L120)

### NetworkExecutor
Responsibilities:
- Enforce timeout via Task.Wait(timeout)
- Permission check via ServiceLocator and PermissionManager
- Build HttpRequestMessage and send via HttpClient
- Map HTTP responses to ExecutorResult

Timeout and error handling:
- Default timeout is configured; caller can override
- Catches HttpRequestException, TaskCanceledException, and generic exceptions
- Logs warnings and errors appropriately

Permission gating:
- Uses ServiceLocator to resolve PermissionManager per callerId
- Checks PermissionType.NetworkAccess against resource path

```mermaid
classDiagram
class NetworkExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-CheckPermission(request) bool
-EnumerateStringKeyValuePairs(obj) IEnumerable~KeyValuePair~string,string~~
-DefaultTimeout : TimeSpan
-HttpClient : HttpClient
}
class ExecutorRequest {
+Guid CallerId
+string ResourcePath
+string Type
+Dictionary~string,object~ Parameters
}
class ExecutorResult {
+bool Success
+string Output
+string Error
+int ExitCode
+Successful(output, exitCode) ExecutorResult
+Failed(error, exitCode) ExecutorResult
}
NetworkExecutor --> ExecutorRequest : "consumes"
NetworkExecutor --> ExecutorResult : "produces"
```

**Diagram sources**
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

**Section sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

### ToolManager and ToolDefinition
Responsibilities:
- Discover and register tools via reflection
- Expose tool definitions (name, description, JSON schema) for AI function calling
- Execute tools by name with callerId and parameters

```mermaid
classDiagram
class ToolManager {
+RegisterTool(tool) void
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
+GetTool(name) ITool?
+HasTool(name) bool
+GetToolNames() string[]
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
ToolManager --> ToolDefinition : "creates"
```

**Diagram sources**
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)

**Section sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)

### Web Monitoring: ExecutorController and ExecutorView
Responsibilities:
- Serve a simple status endpoint for executors
- Provide a client-side polling mechanism to refresh status

Endpoints:
- GET /api/executors/status returns an array of executor statuses

Client behavior:
- Periodic polling every 5 seconds
- Renders status to the UI

**Section sources**
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)
- [ExecutorView.cs:83-92](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L83-L92)
- [Router.cs:76-83](file://src/SiliconLife.Default/Web/Router.cs#L76-L83)

## Dependency Analysis
High-level dependencies:
- NetworkTool depends on NetworkExecutor and ToolResult
- NetworkExecutor depends on ExecutorRequest, ExecutorResult, ServiceLocator, and PermissionManager
- ToolManager depends on ITool implementations and ToolDefinition
- Web layer depends on controllers and views for monitoring

```mermaid
graph LR
NT["NetworkTool"] --> NE["NetworkExecutor"]
NT --> TR["ToolResult"]
NE --> ER["ExecutorRequest"]
NE --> ERes["ExecutorResult"]
NE --> SL["ServiceLocator"]
TM["ToolManager"] --> NT
TM --> TD["ToolDefinition"]
EC["ExecutorController"] --> EV["ExecutorView"]
```

**Diagram sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

**Section sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)

## Performance Considerations
- Default timeout: NetworkExecutor uses a default timeout suitable for AI-initiated operations. Callers can pass a custom timeout to override.
- Synchronous wait pattern: Execution uses Task.Wait(timeout) which blocks a thread until completion or timeout. For high-throughput scenarios, consider asynchronous patterns and connection pooling.
- Response size: NetworkTool truncates long outputs to limit memory footprint and response sizes.
- HttpClient reuse: NetworkExecutor reuses a shared HttpClient instance with a default timeout; ensure appropriate disposal and lifecycle management in hosting environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied: PermissionManager denies network access. Review user decisions and cache entries.
- Timeout: Increase timeout or optimize target service latency. Check executor status endpoint for queue depth.
- Invalid URL: Ensure the URL starts with http:// or https://.
- Network errors: Inspect logs for HttpRequestException or TaskCanceledException details.

Monitoring:
- Use GET /api/executors/status to check executor health and queue counts.
- Enable logging to capture detailed error messages and warnings.

**Section sources**
- [NetworkExecutor.cs:44-56](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L44-L56)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)
- [security.md:168-215](file://docs/en/security.md#L168-L215)

## Conclusion
The NetworkTool and NetworkExecutor provide a secure, observable, and configurable pathway for AI agents to perform HTTP operations. With built-in permission checks, timeout enforcement, and truncation of large responses, the system balances usability with safety. The web monitoring endpoints enable operators to keep track of executor health and queue status.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Parameter Schema Reference
- url: string, required
- method: string enum ["GET","POST"], default "GET"
- body: string, optional (sent as application/json for supported methods)
- headers: object, optional key-value pairs

Validation rules:
- url must be present and start with http:// or https://
- method defaults to GET if omitted
- body is only applied for methods that accept a payload

**Section sources**
- [NetworkTool.cs:40-71](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L40-L71)

### Timeout Configuration
- Default timeout: Defined in NetworkExecutor
- Override: Pass a custom timeout when calling NetworkExecutor.Execute
- Behavior: Task.Wait(timeout) returns early with a timeout failure if exceeded

**Section sources**
- [NetworkExecutor.cs:27-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L27-L57)

### Authentication Methods
- Headers: Supply authentication tokens or credentials via the headers parameter (e.g., Authorization).
- Permission gating: NetworkExecutor consults PermissionManager for NetworkAccess permission per callerId.

Note: The tool does not implement specific authentication schemes; use headers to integrate with external authentication mechanisms.

**Section sources**
- [NetworkTool.cs:100-103](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L100-L103)
- [NetworkExecutor.cs:81-87](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L81-L87)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

### Response Processing
- Success: Returns the response body as output
- Failure: Returns an error message; HTTP error responses include status and body
- Large responses: Output is truncated to a safe length

**Section sources**
- [NetworkExecutor.cs:94-101](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L94-L101)
- [NetworkTool.cs:110-116](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L110-L116)

### Examples

- External API integration:
  - Use the "network" tool to fetch data from a public API by specifying url and method.
  - For authenticated endpoints, supply headers with the Authorization token.
  - For POST requests, provide a JSON body string.

- Network monitoring:
  - Poll GET /api/executors/status to observe NetworkExecutor queue depth and status.
  - Use the web UI to visualize executor health and adjust monitoring intervals.

- Secure communication patterns:
  - Prefer HTTPS URLs.
  - Supply sensitive headers via the headers parameter; avoid embedding secrets in URLs.
  - Rely on permission gating to control access per silicon being.

**Section sources**
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)
- [ExecutorView.cs:83-92](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L83-L92)
- [security.md:168-215](file://docs/en/security.md#L168-L215)