# Network I/O Executor

<cite>
**Referenced Files in This Document**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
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
This document explains the Network I/O execution pipeline used by AI tools to perform HTTP/HTTPS requests safely and securely. It covers how network operations are initiated, validated, authorized, executed, and reported back to callers. The focus is on:
- HTTP client configuration and request handling
- URL validation and allowlist/denylist enforcement
- Permission integration with domain-based rules and user prompts
- Timeout management and error handling
- Security features such as DNS resolution control, redirect behavior, and response size limits
- Practical examples for configuring permissions and handling errors

## Project Structure
The network execution path spans a few core components:
- Tool layer that exposes a simple API to AI tools
- Executor layer that performs permission checks and executes HTTP requests
- Permission system that enforces allowlists/denylists and can prompt users when needed
- Shared models for requests and results

```mermaid
graph TB
subgraph "AI Tools"
NT["NetworkTool<br/>Validates input and builds request"]
end
subgraph "Execution Layer"
NE["NetworkExecutor<br/>Performs permission check and HTTP call"]
end
subgraph "Permission System"
PM["PermissionManager<br/>Priority chain: cache -> callback -> ACL/user"]
IFPC["IPermissionCallback<br/>Domain-specific rules"]
DPC["DefaultPermissionCallback<br/>Whitelist/blacklist/IP ranges"]
GACL["GlobalACL<br/>Prefix-matching rules"]
UFC["UserFrequencyCache<br/>High-frequency decisions"]
end
NT --> NE
NE --> PM
PM --> UFC
PM --> IFPC
PM --> GACL
```

**Diagram sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)

## Core Components
- NetworkTool: Validates inputs (URL scheme, method), constructs an executor request, and truncates large responses for tool output.
- NetworkExecutor: Performs permission checks via PermissionManager, executes HTTP requests with timeout, and returns standardized results.
- PermissionManager: Orchestrates permission evaluation using frequency cache, custom/default callbacks, and GlobalACL; supports user prompts for curators.
- DefaultPermissionCallback: Implements default network access rules including loopback/private IP allowances, domain whitelists/blacklists, and special cases.
- GlobalACL: Prefix-matching rule table shared across beings, persisted optionally.
- UserFrequencyCache: In-memory cache of recent user decisions with expiration and prefix matching.
- Models: ExecutorRequest and ExecutorResult define the unified request/response contracts.

Key responsibilities and interactions:
- Input validation at the tool layer prevents malformed or disallowed schemes early.
- Permission checks gate all network access through a consistent policy engine.
- Execution uses a single HttpClient instance with a default timeout; exceptions are normalized into results.
- Responses are truncated at the tool layer to avoid oversized outputs.

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

## Architecture Overview
The following sequence shows a typical request flow from an AI tool to the network stack and back.

```mermaid
sequenceDiagram
participant Tool as "NetworkTool"
participant Exec as "NetworkExecutor"
participant Perm as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant ACL as "GlobalACL"
participant HTTP as "HttpClient"
Tool->>Exec : Execute(ExecutorRequest)
Exec->>Perm : CheckPermission(callerId, NetworkAccess, url)
Perm->>Cache : Query(NetworkAccess, url)
alt Cache hit
Cache-->>Perm : Allowed/Denied
else No cache hit
Perm->>Callback : Evaluate(callerId, NetworkAccess, url)
alt Callback decides
Callback-->>Perm : Allowed/Denied
else AskUser or no callback
Perm->>ACL : Query(NetworkAccess, url)
alt ACL matches
ACL-->>Perm : Allowed/Denied
else No match
Perm-->>Exec : Deny (default deny)
end
end
end
Exec->>HTTP : SendAsync(request)
HTTP-->>Exec : HttpResponseMessage
Exec-->>Tool : ExecutorResult
Tool-->>Caller : ToolResult (truncated if long)
```

**Diagram sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

## Detailed Component Analysis

### NetworkTool
Responsibilities:
- Validate required parameters and enforce allowed HTTP methods.
- Enforce URL scheme restrictions (http/https only).
- Build ExecutorRequest and delegate to NetworkExecutor.
- Truncate very long responses to protect tool output size.

Important behaviors:
- Rejects URLs without http/https scheme.
- Normalizes method to uppercase and defaults to GET.
- Flattens headers to string key-value pairs before passing down.

```mermaid
flowchart TD
Start(["Tool.Execute"]) --> ValidateUrl["Validate 'url' present and non-empty"]
ValidateUrl --> SchemeCheck{"Scheme is http/https?"}
SchemeCheck --> |No| FailScheme["Return Failed: invalid scheme"]
SchemeCheck --> |Yes| BuildParams["Build parameters (method, body, headers)"]
BuildParams --> CallExec["Call NetworkExecutor.Execute"]
CallExec --> Success{"ExecutorResult.Success?"}
Success --> |Yes| Truncate["Truncate output if > 5000 chars"]
Truncate --> ReturnOk["Return Successful(output)"]
Success --> |No| ReturnFail["Return Failed(error)"]
```

**Diagram sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

### NetworkExecutor
Responsibilities:
- Perform permission checks via PermissionManager.
- Execute HTTP requests with configurable timeout.
- Normalize errors and return ExecutorResult.

Key implementation details:
- Uses a static HttpClient with a default timeout.
- Supports optional per-call timeout override.
- Parses method/body/headers from request parameters.
- Logs request/response metadata and errors.
- Returns success/failure with status code and message.

```mermaid
classDiagram
class NetworkExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-CheckPermission(request) bool
}
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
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
}
NetworkExecutor --> PermissionManager : "uses"
NetworkExecutor --> ExecutorRequest : "consumes"
NetworkExecutor --> ExecutorResult : "produces"
```

**Diagram sources**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

**Section sources**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

### PermissionManager and Policy Engine
Responsibilities:
- Evaluate permission requests using a priority chain:
  1) Frequency cache
  2) Custom/default callback
  3) Curator branch (user prompt) or GlobalACL
- Persist audit logs via ServiceLocator.

Behavior highlights:
- If frequency cache has a decision, it short-circuits.
- If callback returns Allow/Deny, it is honored.
- If callback returns AskUser or is absent:
  - Curator: ask user via IPermissionAskHandler (not shown here).
  - Non-curator: consult GlobalACL; default deny if no match.

```mermaid
flowchart TD
Enter(["CheckPermission"]) --> CacheQ["Query frequency cache"]
CacheQ --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| ReturnCache["Return cached result"]
CacheHit --> |No| CallbackEval["Evaluate callback"]
CallbackEval --> CallbackDecide{"Callback decided?"}
CallbackDecide --> |Allowed/Denied| ReturnCallback["Return callback result"]
CallbackDecide --> |AskUser or none| Branch{"IsCurator?"}
Branch --> |Yes| AskUser["Ask user via handler"]
AskUser --> RecordCache["Record decision to cache (optional)"]
RecordCache --> ReturnAsk["Return user decision"]
Branch --> |No| AclQ["Query GlobalACL"]
AclQ --> AclMatch{"ACL matched?"}
AclMatch --> |Yes| ReturnAcl["Return ACL result"]
AclMatch --> |No| DefaultDeny["Default deny"]
DefaultDeny --> ReturnDeny["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

### DefaultPermissionCallback (Network Rules)
Responsibilities:
- Implement default network access rules for PermissionType.NetworkAccess.
- Apply allow/deny logic based on host parsing, IP ranges, and domain lists.

Highlights:
- Allows loopback addresses and private IP ranges with specific policies.
- Applies deny lists (e.g., known impersonation/malicious domains).
- Applies allow lists (exact, ends-with, contains, special cases like weather/government).
- Falls back to AskUser for unmatched hosts.

```mermaid
flowchart TD
Start(["EvaluateNetwork(resource)"]) --> Parse["Parse host from resource"]
Parse --> Loopback{"Loopback?"}
Loopback --> |Yes| AllowLB["Allow"]
Loopback --> |No| PrivateIP{"Private IP?"}
PrivateIP --> |Class C/A| AllowPriv["Allow"]
PrivateIP --> |Class B| AskB["AskUser"]
PrivateIP --> |No| DenyContains{"Denied contains?"}
DenyContains --> |Yes| DenyC["Denied"]
DenyContains --> |No| AllowEndsWith{"Allowed ends-with?"}
AllowEndsWith --> |Yes| AllowEW["Allowed"]
AllowEndsWith --> |No| AllowExact{"Allowed exact?"}
AllowExact --> |Yes| AllowEX["Allowed"]
AllowExact --> |No| Special["Special rules (weather/gov/etc.)"]
Special --> SpecialRes{"Matches?"}
SpecialRes --> |Yes| AllowSpec["Allowed"]
SpecialRes --> |No| AskUser["AskUser"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)

**Section sources**
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)

### GlobalACL and UserFrequencyCache
- GlobalACL provides prefix-matching rules for permission types and resources, with optional persistence.
- UserFrequencyCache stores recent user decisions keyed by permission type and resource prefix, with expiration.

```mermaid
classDiagram
class GlobalACL {
+RuleCount int
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
+GetAllRules() AclRule[]
}
class UserFrequencyCache {
+Count int
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
+Remove(type, resourcePrefix) bool
+Clear() void
+GetAll() CachedPermission[]
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
GlobalACL --> AclRule : "contains"
```

**Diagram sources**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

**Section sources**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

## Dependency Analysis
- NetworkTool depends on NetworkExecutor and standard .NET types for JSON and dictionaries.
- NetworkExecutor depends on PermissionManager and logging infrastructure.
- PermissionManager composes UserFrequencyCache, IPermissionCallback (DefaultPermissionCallback), and GlobalACL.
- All executors use ExecutorRequest and ExecutorResult as canonical contracts.

```mermaid
graph LR
NT["NetworkTool"] --> NE["NetworkExecutor"]
NE --> PM["PermissionManager"]
PM --> UFC["UserFrequencyCache"]
PM --> IFPC["IPermissionCallback"]
PM --> GACL["GlobalACL"]
NE --> ER["ExecutorResult"]
NT --> ER
NE --> EQ["ExecutorRequest"]
```

**Diagram sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

## Performance Considerations
- Single HttpClient instance: Reduces socket churn but shares connection pool globally. Ensure timeouts are set appropriately to prevent thread starvation.
- Synchronous wait on async calls: The executor runs the request on a background task and waits synchronously. This can block threads under high load; consider asynchronous APIs where possible.
- Response truncation: The tool truncates large responses to limit memory usage and payload size.
- Logging overhead: Excessive debug logging may impact performance; tune log levels in production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied:
  - Cause: Domain not in allowlist or explicitly denied by blacklist.
  - Resolution: Add appropriate GlobalACL rule or adjust DefaultPermissionCallback logic; confirm via PermissionManager.EvaluatePermission pre-check.
- Request timed out:
  - Cause: Server slow or network latency exceeding configured timeout.
  - Resolution: Increase timeout parameter in NetworkExecutor.Execute or optimize server-side performance.
- Invalid URL scheme:
  - Cause: Missing http/https scheme.
  - Resolution: Ensure URL starts with http:// or https://.
- Large response bodies:
  - Cause: Tool truncates responses over a threshold.
  - Resolution: Paginate or filter server responses; handle truncation in caller logic.
- SSL/TLS or DNS errors:
  - Cause: Certificate issues or DNS misconfiguration.
  - Resolution: Verify server certificates and DNS settings; ensure proxy configuration if applicable.

Operational tips:
- Use PermissionManager.EvaluatePermission to anticipate whether a request will require user confirmation.
- Monitor logs around NetworkExecutor for detailed error context.

**Section sources**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

## Conclusion
The Network I/O execution pipeline centralizes HTTP/HTTPS access behind strict permission controls, robust validation, and clear error reporting. By combining a default domain-based policy with flexible overrides (GlobalACL and custom callbacks), it balances usability and security. For production deployments, consider enhancing concurrency, adding circuit-breaking, and tightening response size limits further.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### HTTP Client Configuration Notes
- A single HttpClient instance is used with a default timeout.
- Headers can be supplied via request parameters and are added without validation.
- Redirect behavior follows HttpClient defaults; customize via a custom HttpMessageHandler if needed.
- Proxy support can be configured on the underlying HttpClient if required.

**Section sources**
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)

### URL Validation and Protocol Restrictions
- Only http and https schemes are accepted by the tool layer.
- Host parsing is performed for policy evaluation; raw sockets and other protocols are not supported by this executor.

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

### Allowlist/Denylist Examples
- DefaultPermissionCallback includes extensive domain lists and IP range rules.
- GlobalACL allows fine-grained prefix-based rules for any permission type.

**Section sources**
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

### Rate Limiting and Circuit Breaking
- Not implemented in the current executor.
- Consider implementing rate limiting and circuit breaker patterns at the executor or service level to protect against abuse and cascading failures.

[No sources needed since this section provides general guidance]