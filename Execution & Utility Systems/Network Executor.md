# Network Executor

<cite>
**Referenced Files in This Document**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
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
This document provides comprehensive documentation for the NetworkExecutor implementation, focusing on HTTP/HTTPS request handling, permission gating, timeouts, and operational characteristics. It explains how the executor integrates with the broader permission and security framework, outlines supported request parameters, and describes error handling and recovery mechanisms. Practical guidance is included for making REST API calls, handling various content types, and implementing robust retry logic.

## Project Structure
The NetworkExecutor resides in the core executors module and collaborates with the permission system and service locator for security enforcement and logging. The web layer exposes a simple status endpoint for monitoring.

```mermaid
graph TB
subgraph "Core"
NE["NetworkExecutor.cs"]
ER["ExecutorRequest.cs"]
ERes["ExecutorResult.cs"]
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
SL["ServiceLocator.cs"]
EB["ExecutorBase.cs"]
end
subgraph "Web Layer"
EC["ExecutorController.cs"]
SSE["SSEHandler.cs"]
end
NE --> PM
NE --> SL
NE --> ER
NE --> ERes
PM --> PT
EC --> NE
SSE --> PM
```

**Diagram sources**
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [ExecutorBase.cs:33-104](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L33-L104)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [SSEHandler.cs:32-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L32-L77)

**Section sources**
- [NetworkExecutor.cs:18-28](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L18-L28)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

## Core Components
- NetworkExecutor: Static executor that performs HTTP/HTTPS requests with timeout control and permission checks. It constructs HttpRequestMessage, sends the request via HttpClient, reads the response, and returns an ExecutorResult.
- ExecutorRequest: Unified request model carrying caller identity, resource path, operation type, and parameters.
- ExecutorResult: Standardized result container indicating success/failure, output payload, and exit code.
- PermissionManager and PermissionType: Permission enforcement pipeline for NetworkAccess checks.
- ServiceLocator: Central registry for services and per-being PermissionManager instances.
- ExecutorBase: Base class for executors with shared timeout and queue behavior.

Key behaviors:
- Permission gating via PermissionManager for NetworkAccess.
- Default timeout of 30 seconds; caller may override.
- Method and body handling for POST/PUT/PATCH; defaults to GET.
- Header injection via a generic headers parameter.
- Response content returned as string; success determined by HTTP success status.

**Section sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ExecutorRequest.cs:20-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L48)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Architecture Overview
The NetworkExecutor sits behind the permission system and uses a shared HttpClient with a default timeout. Requests are synchronous but bounded by a timeout enforced via Task.Wait. Responses are captured as strings and returned as successful or failed results depending on HTTP status.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant NE as "NetworkExecutor"
participant PM as "PermissionManager"
participant SL as "ServiceLocator"
participant HC as "HttpClient"
participant Target as "Remote Server"
Caller->>NE : Execute(request, timeout?)
NE->>SL : GetPermissionManager(callerId)
SL-->>NE : PermissionManager?
NE->>PM : CheckPermission(callerId, NetworkAccess, resource)
PM-->>NE : Allowed/Not Allowed
alt Allowed
NE->>NE : Build HttpRequestMessage(method, headers, body)
NE->>HC : SendAsync(request)
HC-->>NE : HttpResponseMessage
NE->>NE : Read response content
NE-->>Caller : ExecutorResult (Success/Failure)
else Denied
NE-->>Caller : ExecutorResult (Failed - Permission denied)
end
```

**Diagram sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Detailed Component Analysis

### NetworkExecutor
Responsibilities:
- Enforce permission for NetworkAccess.
- Construct HTTP requests with method, headers, and optional JSON body.
- Send requests via HttpClient and capture response content.
- Return standardized results with success/failure and HTTP status.

Supported parameters:
- method: HTTP verb (defaults to GET).
- body: Request body string (used for POST/PUT/PATCH).
- headers: Object/dictionary of header key-value pairs.

Timeout behavior:
- Default timeout is 30 seconds.
- Caller may override via Execute(request, timeout?).
- Execution is wrapped in Task.Wait(timeout) to enforce deadline.

Error handling:
- HttpRequestException: mapped to a failed result with error message.
- TaskCanceledException: treated as timeout.
- AggregateException: unwrapped to extract inner exception message.
- General exceptions: logged and returned as failed results.

Security validation:
- Permission check performed before sending any request.
- PermissionType.NetworkAccess is used for evaluation.

Connection handling:
- Uses a single HttpClient instance with a default timeout.
- No explicit connection pooling configuration is present in the executor.

Proxy configuration:
- Not configured in the executor; relies on default HttpClient behavior.

SSL/TLS:
- Not explicitly configured; inherits default HttpClient TLS behavior.

URL handling:
- ResourcePath is used as the request URI.
- No explicit URL sanitization logic is present.

Rate limiting and bandwidth throttling:
- Not implemented in the executor.

**Section sources**
- [NetworkExecutor.cs:24-28](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L28)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [NetworkExecutor.cs:130-142](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L130-L142)

### Permission System Integration
PermissionManager evaluates NetworkAccess requests using a three-tier policy:
1. UserFrequencyCache: fast-path cached decisions.
2. IPermissionCallback: domain-specific logic.
3. AskUser (via IM) for curators or GlobalACL for non-curators; default deny if no rule.

ServiceLocator associates a PermissionManager per silicon being and resolves it during permission checks.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Hit| ReturnCache["Return cached decision"]
Cache --> |Miss| Callback["Evaluate IPermissionCallback"]
Callback --> |Not AskUser| ReturnCallback["Return callback decision"]
Callback --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| AskUser["Ask user via IM"]
AskUser --> Record["Record decision in cache"]
Record --> ReturnUser["Return user decision"]
Curator --> |No| GlobalACL["Check GlobalACL"]
GlobalACL --> |Rule found| ReturnACL["Return ACL decision"]
GlobalACL --> |No rule| Deny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

### ExecutorRequest and ExecutorResult
- ExecutorRequest encapsulates CallerId, ResourcePath, Type, and Parameters for unified executor operations.
- ExecutorResult standardizes outputs with Success, Output, Error, and ExitCode.

These types enable consistent request modeling and result interpretation across executors.

**Section sources**
- [ExecutorRequest.cs:20-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L48)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)

### Timeout and Concurrency Model
- NetworkExecutor.Execute wraps execution in Task.Run and waits up to the specified timeout.
- ExecutorBase demonstrates a similar pattern with a shared DefaultTimeout and queue behavior.

Implications:
- Synchronous wait with timeout; potential blocking on the calling thread.
- No built-in retry or exponential backoff logic.

**Section sources**
- [NetworkExecutor.cs:44-56](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L44-L56)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Architecture Overview
The executor participates in a layered security model: callers must be permitted to access the target resource, and the operation is executed with a bounded timeout. The web layer provides a simple status endpoint for monitoring executor health.

```mermaid
graph TB
Caller["Caller (Silicon Being)"] --> Perm["PermissionManager"]
Perm --> Net["NetworkExecutor"]
Net --> HTTP["HttpClient"]
HTTP --> Remote["Remote Server"]
Net --> Result["ExecutorResult"]
Web["ExecutorController"] --> Net
```

**Diagram sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

## Detailed Component Analysis

### HTTP/HTTPS Request Handling
- Methods: GET by default; supports POST/PUT/PATCH when body is provided.
- Headers: Provided via a headers parameter; added to HttpRequestMessage.
- Body: Sent as UTF-8 encoded JSON for applicable methods.
- Response: Entire response content is read as a string; success determined by HTTP success status.

```mermaid
flowchart TD
Start(["Execute(request)"]) --> CheckPerm["Check Permission"]
CheckPerm --> |Denied| FailPerm["Return Failed result"]
CheckPerm --> |Allowed| BuildReq["Build HttpRequestMessage"]
BuildReq --> AddHeaders["Add headers"]
AddHeaders --> MaybeBody{"Has body and method supports body?"}
MaybeBody --> |Yes| SetBody["Set StringContent(JSON)"]
MaybeBody --> |No| Send
SetBody --> Send["SendAsync"]
Send --> ReadResp["ReadAsStringAsync"]
ReadResp --> Status{"IsSuccessStatusCode?"}
Status --> |Yes| Success["Return Successful(result, status)"]
Status --> |No| FailHTTP["Return Failed(result, status)"]
```

**Diagram sources**
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)

**Section sources**
- [NetworkExecutor.cs:61-87](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L61-L87)
- [NetworkExecutor.cs:89-97](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L89-L97)

### Authentication Methods
- No explicit authentication mechanism is implemented in the executor.
- Authentication can be supplied via headers (e.g., Authorization) passed through the headers parameter.

**Section sources**
- [NetworkExecutor.cs:81-87](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L81-L87)

### Request/Response Transformation
- Request body: Provided as a string; when used with JSON methods, it is sent as application/json.
- Response: Returned as a raw string; consumers are responsible for parsing (e.g., JSON or XML) as needed.

**Section sources**
- [NetworkExecutor.cs:76-80](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L76-L80)
- [NetworkExecutor.cs:90](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L90)

### Proxy Configuration and SSL/TLS
- Proxy: Not configured in the executor; depends on default HttpClient behavior.
- SSL/TLS: Not explicitly configured; inherits default HttpClient TLS behavior.

**Section sources**
- [NetworkExecutor.cs:28](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L28)

### Connection Pooling
- A single HttpClient instance is used with a default timeout.
- No explicit connection pool tuning is present.

**Section sources**
- [NetworkExecutor.cs:28](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L28)

### Timeout Management
- Default timeout: 30 seconds.
- Caller may override via Execute(request, timeout?).
- Execution is bounded by Task.Wait(timeout).

**Section sources**
- [NetworkExecutor.cs:27](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L27)
- [NetworkExecutor.cs:41](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L41)
- [NetworkExecutor.cs:46](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L46)

### Security Validation and URL Handling
- Permission gating via PermissionManager for NetworkAccess.
- No explicit URL sanitization logic in the executor.

**Section sources**
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

### Rate Limiting and Bandwidth Throttling
- Not implemented in the executor.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Practical Examples

#### Making a REST API Call
- Construct an ExecutorRequest with Type identifying the operation and Parameters containing method, headers, and optional body.
- Call NetworkExecutor.Execute(request, timeout?) to send the request.
- Inspect ExecutorResult.Success and ExecutorResult.Output for the response.

References:
- [ExecutorRequest.cs:42-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L42-L48)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)

#### Handling Different Content Types
- For JSON APIs, pass body as a JSON string and rely on the executor sending application/json.
- For XML or other formats, set appropriate headers and body content accordingly.

References:
- [NetworkExecutor.cs:76-80](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L76-L80)
- [NetworkExecutor.cs:81-87](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L81-L87)

#### Processing JSON Responses
- The executor returns response content as a string. Parse JSON in the caller using appropriate JSON libraries.

References:
- [NetworkExecutor.cs:90](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L90)

#### Implementing Retry Logic
- The executor does not include built-in retry. Implement retries around NetworkExecutor.Execute with backoff strategies and permission re-checks as needed.

References:
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)

### Network Error Handling and Recovery
- HttpRequestException is caught and returned as a failed result.
- TaskCanceledException is treated as a timeout.
- General exceptions are logged and returned as failed results.
- Connection failure detection and fallback handling are demonstrated in the AI subsystem for higher-level recovery.

References:
- [NetworkExecutor.cs:103-117](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L103-L117)
- [ContextManager.cs:1261-1268](file://src/SiliconLife.Core/AI/ContextManager.cs#L1261-L1268)

## Dependency Analysis
```mermaid
classDiagram
class NetworkExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-CheckPermission(request) bool
-EnumerateStringKeyValuePairs(obj) IEnumerable
}
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
}
class ServiceLocator {
+GetPermissionManager(beingId) PermissionManager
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
NetworkExecutor --> PermissionManager : "checks"
NetworkExecutor --> ServiceLocator : "resolves"
NetworkExecutor --> ExecutorRequest : "consumes"
NetworkExecutor --> ExecutorResult : "produces"
```

**Diagram sources**
- [NetworkExecutor.cs:34-142](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L142)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [ExecutorRequest.cs:20-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L48)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)

**Section sources**
- [NetworkExecutor.cs:34-142](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L142)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [ExecutorRequest.cs:20-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L48)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)

## Performance Considerations
- Default timeout is 30 seconds; adjust per operation requirements.
- Using a single HttpClient instance avoids socket exhaustion but may limit concurrent throughput.
- Consider moving to async/await patterns to avoid blocking threads.
- Implement retry/backoff and jitter for transient failures.
- Apply rate limiting at the caller level if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied: Verify the silicon being’s PermissionManager and GlobalACL rules for NetworkAccess.
- Timeout errors: Increase timeout or optimize remote server performance.
- Network errors: Inspect logs for HttpRequestException details; validate connectivity and DNS resolution.
- Unexpected failures: Check for TaskCanceledException indicating timeout; review general exception handling.

Operational monitoring:
- Use the web controller status endpoint to confirm executor availability.

References:
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [NetworkExecutor.cs:103-117](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L103-L117)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [NetworkExecutor.cs:103-117](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L103-L117)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

## Conclusion
The NetworkExecutor provides a straightforward, permission-gated HTTP client wrapper with timeout enforcement. It is designed for simplicity and safety, relying on the broader permission system for access control and default HttpClient behavior for transport. For production-grade scenarios, consider adding retry logic, async patterns, explicit proxy/SSL configuration, and connection pooling tuning.