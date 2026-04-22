# Permission System API

<cite>
**Referenced Files in This Document**
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [api-reference.md](file://docs/en/api-reference.md)
- [permission-system.md](file://docs/en/permission-system.md)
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
This document provides comprehensive API documentation for the Permission System endpoints. It covers:
- Listing current permission rules via GET /api/permissions
- Granting permissions via POST /api/permissions
- Revoking permissions via DELETE /api/permissions/{id}
- Checking permissions via POST /api/permissions/check
It also explains permission hierarchies, resource naming conventions, inheritance patterns, caching, expiration handling, and integration with the Global ACL system. Practical examples and best practices are included to help administrators and developers deploy secure permission policies.

## Project Structure
The Permission System spans three layers:
- Web Controllers: expose HTTP endpoints for permission management and user consent
- Core Security: enforce permission decisions using a multi-level policy chain
- Tooling: administrative utilities for managing ACL rules and permission queries

```mermaid
graph TB
subgraph "Web Layer"
PC["PermissionController.cs"]
PR["PermissionRequestController.cs"]
end
subgraph "Core Security"
PM["PermissionManager.cs"]
GACL["GlobalACL.cs"]
IFQ["UserFrequencyCache.cs"]
IPC["IPermissionCallback.cs"]
PT["PermissionType.cs"]
PRS["PermissionResult.cs"]
end
subgraph "Tooling"
PTOL["PermissionTool.cs"]
PVM["PermissionViewModel.cs"]
end
PC --> PM
PR --> PM
PM --> IFQ
PM --> IPC
PM --> GACL
PTOL --> GACL
PTOL --> PM
PVM --> IPC
```

**Diagram sources**
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [UserFrequencyCache.cs:58-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionTool.cs:24-100](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L100)
- [PermissionViewModel.cs:19-40](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19-L40)

**Section sources**
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [UserFrequencyCache.cs:58-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionTool.cs:24-100](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L100)
- [PermissionViewModel.cs:19-40](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19-L40)

## Core Components
- PermissionManager: orchestrates the five-level permission chain, including frequency cache, callback evaluation, and Global ACL fallback.
- GlobalACL: maintains a prefix-matching rule table shared across beings.
- UserFrequencyCache: stores recent user decisions with expiration.
- IPermissionCallback: pluggable domain-specific logic for permission evaluation.
- PermissionTool: administrative tool for querying tool permissions and managing ACL rules.
- PermissionController and PermissionRequestController: HTTP endpoints for listing, granting, revoking, and checking permissions, plus user consent UI.

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionTool.cs:24-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L119)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)

## Architecture Overview
The Permission System enforces a strict five-level chain:
1. IsCurator: bypass all checks for managers
2. UserFrequencyCache: rate-limiting and repeated decisions
3. GlobalACL: explicit rules with prefix matching
4. IPermissionCallback: custom logic per being
5. IPermissionAskHandler: user consent UI for undecided cases

```mermaid
sequenceDiagram
participant Client as "Client"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant GACL as "GlobalACL"
participant Handler as "IPermissionAskHandler"
Client->>PM : CheckPermission(userId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache hit
Cache-->>PM : Allowed/Denied
PM-->>Client : Decision
else Cache miss
PM->>CB : Evaluate(userId, type, resource)
alt CB returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Client : Decision
else AskUser
PM->>Handler : AskUser(userId, type, resource)
Handler-->>PM : Allowed/Denied (+ optional cache)
PM-->>Client : Decision
end
end
PM->>GACL : Query(type, resource) [fallback]
GACL-->>PM : Allowed/Denied or null
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### GET /api/permissions
Purpose: List current permission rules associated with a silicon being.

Behavior:
- Validates the beingId query parameter
- Retrieves the PermissionManager for the being
- Reads GlobalACL rules and returns them as a JSON array

Response format:
- Array of rules with fields: permissionType, resourcePrefix, result, description

Notes:
- The endpoint returns an empty array if no GlobalACL is configured
- The controller does not expose a direct GET /api/permissions endpoint; the documentation references this path. The actual implementation in the PermissionController routes to different actions. Administrators should use the documented API reference for correct endpoint usage.

Common use cases:
- Auditing active rules for a specific being
- Integrating with admin dashboards to visualize permissions

**Section sources**
- [PermissionController.cs:100-135](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L135)
- [GlobalACL.cs:150-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L150-L158)
- [api-reference.md:163-179](file://docs/en/api-reference.md#L163-L179)

### POST /api/permissions
Purpose: Grant or revoke permissions for a silicon being.

Behavior:
- Validates the beingId query parameter
- Compiles and validates custom permission callback code (when provided)
- Saves the callback to disk with security scanning
- Applies the compiled callback to the running being
- Returns success or error messages localized according to the current language

Important notes:
- The endpoint saves and compiles permission callback code for a specific being
- It does not directly create ACL rules; use the PermissionTool for ACL management
- Error handling includes compilation failures, security scan failures, and runtime exceptions

Common use cases:
- Dynamically configuring domain-specific permission logic per being
- Updating permission callbacks after policy changes

**Section sources**
- [PermissionController.cs:137-271](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L271)
- [PermissionViewModel.cs:24-40](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L24-L40)

### DELETE /api/permissions/{id}
Purpose: Revoke a specific permission rule by ID.

Behavior:
- Parses the rule ID from the path
- Removes matching ACL rules from GlobalACL
- Persists the updated rule set

Common use cases:
- Removing outdated or overly permissive rules
- Cleaning up temporary allowances

**Section sources**
- [GlobalACL.cs:135-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L135-L147)
- [PermissionTool.cs:414-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L414-L456)
- [api-reference.md:195-198](file://docs/en/api-reference.md#L195-L198)

### POST /api/permissions/check
Purpose: Validate a permission request synchronously.

Behavior:
- Accepts userId and resource in the request body
- Routes to the PermissionRequestController to present a consent UI
- The controller renders a page prompting the user to allow/deny and optionally cache the decision

Response:
- Returns a JSON object indicating whether a pending consent exists
- On user response, records the decision and closes the UI

Common use cases:
- Interactive permission prompts for operations requiring user approval
- Collecting user consent with optional caching

**Section sources**
- [PermissionRequestController.cs:29-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L29-L50)
- [PermissionRequestController.cs:119-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L119-L165)

### Permission Hierarchies and Inheritance Patterns
- Five-level enforcement chain: IsCurator → UserFrequencyCache → GlobalACL → IPermissionCallback → IPermissionAskHandler
- GlobalACL uses prefix matching; first match wins
- IPermissionCallback enables per-being customization
- UserFrequencyCache supports caching with configurable expiration

```mermaid
flowchart TD
Start(["Permission Check"]) --> Curator{"Is Curator?"}
Curator --> |Yes| Allow1["Allow immediately"]
Curator --> |No| Cache["Check UserFrequencyCache"]
Cache --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| ReturnCache["Return cached decision"]
CacheHit --> |No| Callback["Evaluate IPermissionCallback"]
Callback --> CallbackResult{"Allowed/Denied/AskUser"}
CallbackResult --> |Allowed| End1["Allow"]
CallbackResult --> |Denied| End2["Deny"]
CallbackResult --> |AskUser| Handler["Prompt user via IPermissionAskHandler"]
Handler --> HandlerResult{"User allowed?"}
HandlerResult --> |Yes| End3["Allow"]
HandlerResult --> |No| End4["Deny"]
End1 --> End
End2 --> End
End3 --> End
End4 --> End
ReturnCache --> End
Allow1 --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

### Resource Naming Conventions and Examples
- Resource format: {type}:{action}
- Examples:
  - disk:read
  - disk:write
  - network:http
  - system:execute
  - function:invoke
  - data:access

These conventions align with PermissionType enumeration values and guide ACL rule creation.

**Section sources**
- [permission-system.md:69-81](file://docs/en/permission-system.md#L69-L81)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)

### Administrative Tooling: PermissionTool
- Action: query_permission
  - Validates being_id and tool_name
  - Determines if a tool is curator-only and whether the caller is the curator
  - Returns status and source of decision
- Action: grant
  - Records a grant request (tool access is controlled by attributes; ACL rules can support tool capabilities)
- Action: revoke
  - Records a revoke request
- Action: manage_acl
  - list_rules: enumerates all GlobalACL rules
  - add_rule: creates a new ACL rule with permission_type, resource_prefix, acl_result, and description
  - remove_rule: deletes matching rules

**Section sources**
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)
- [PermissionTool.cs:121-196](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L121-L196)
- [PermissionTool.cs:198-294](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L198-L294)
- [PermissionTool.cs:296-312](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L296-L312)
- [PermissionTool.cs:314-348](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L314-L348)
- [PermissionTool.cs:350-412](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L350-L412)
- [PermissionTool.cs:414-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L414-L456)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache for rate-limiting and repeated decisions
  - IPermissionCallback for domain-specific logic
  - GlobalACL for shared rules
  - IPermissionAskHandler for user consent
- PermissionController depends on ServiceLocator to resolve PermissionManager and render views
- PermissionRequestController coordinates user consent UI and responses
- PermissionTool manages GlobalACL rules and permission queries

```mermaid
classDiagram
class PermissionManager {
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+bool CheckPermission(callerId, type, resource)
}
class UserFrequencyCache {
+int Count
+void Record(type, resource, result, addToCache, customExpiration)
+PermissionResult? Query(type, resource)
}
class GlobalACL {
+int RuleCount
+PermissionResult? Query(type, resource)
+void AddRule(rule)
+int RemoveRule(type, prefix)
+AclRule[] GetAllRules()
}
class IPermissionCallback {
+PermissionResult Evaluate(callerId, type, resource)
}
class PermissionRequestController {
+void Handle()
+void Index()
+void CheckPending()
+void Respond()
}
class PermissionController {
+void Handle()
+void GetList()
+void Save()
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionCallback : "evaluates"
PermissionController --> PermissionManager : "resolves"
PermissionRequestController --> PermissionManager : "coordinates"
```

**Diagram sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)

## Performance Considerations
- UserFrequencyCache reduces repeated user prompts and speeds up frequent operations
- GlobalACL uses prefix matching; keep rule ordering efficient and avoid overly broad prefixes
- IPermissionCallback should minimize expensive operations and leverage caching where appropriate
- Avoid long-running synchronous operations in the consent UI to maintain responsiveness

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission Denied Unexpectedly
  - Verify IsCurator status
  - Check UserFrequencyCache entries and expiration
  - Review GlobalACL rules and their precedence
  - Inspect IPermissionCallback logic
  - Confirm IPermissionAskHandler availability and user response timeouts
- Permission Not Expiring
  - Ensure cache expiration is set appropriately
  - Validate clock synchronization and timezone settings
- Audit Logs Not Recording
  - Confirm AuditLogger registration
  - Verify storage backend accessibility and sufficient disk space
- Compilation or Security Scan Failures
  - Review compilation errors returned by the PermissionController
  - Ensure the custom callback code passes security scanning before saving

**Section sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [PermissionController.cs:224-249](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L224-L249)
- [permission-system.md:263-287](file://docs/en/permission-system.md#L263-L287)

## Conclusion
The Permission System provides a robust, layered approach to enforcing permissions across AI-initiated operations. Administrators can manage permissions via the PermissionTool and HTTP endpoints, while developers can customize behavior using IPermissionCallback. Proper use of caching, ACL rules, and user consent ensures both security and usability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions

- GET /api/permissions
  - Purpose: List permission rules for a silicon being
  - Query: beingId (GUID)
  - Response: Array of rules with permissionType, resourcePrefix, result, description

- POST /api/permissions
  - Purpose: Save or update a custom permission callback for a silicon being
  - Query: beingId (GUID)
  - Body: code (string, required)
  - Response: success flag and message or error details

- DELETE /api/permissions/{id}
  - Purpose: Remove ACL rules by ID
  - Path: id (rule identifier)
  - Response: success status

- POST /api/permissions/check
  - Purpose: Present user consent UI for a permission request
  - Query: userId (GUID), type (string), resource (string)
  - Response: pending status; user response recorded via /permission/respond

**Section sources**
- [api-reference.md:163-217](file://docs/en/api-reference.md#L163-L217)
- [PermissionController.cs:100-135](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L135)
- [PermissionController.cs:137-271](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L271)
- [PermissionRequestController.cs:29-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L29-L50)
- [PermissionRequestController.cs:119-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L119-L165)

### Permission Types and Results
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess
- PermissionResult: Allowed, Denied, AskUser

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Best Practices
- Principle of Least Privilege: grant minimal permissions and set expirations
- Use time-limited permissions
- Monitor audit logs for anomalies
- Implement custom callbacks for complex scenarios

**Section sources**
- [permission-system.md:176-222](file://docs/en/permission-system.md#L176-L222)