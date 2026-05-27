# Tool Permission System

<cite>
**Referenced Files in This Document**
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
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
This document explains the Tool Permission System, focusing on:
- How tool-level permissions are configured using ToolActionPermissionConfig
- How runtime permission checks are performed using ToolActionPermissionHelper and ToolManager
- How the system integrates with the global PermissionManager and its callback chain
- How user frequency caching accelerates repeated decisions
- How access control is enforced for tools, including ToolActionAttribute and SiliconManagerOnlyAttribute usage
- Practical examples for configuration and runtime checks
- Security audit trails and troubleshooting guidance

## Project Structure
The Tool Permission System spans two primary namespaces:
- Tools: Tool discovery, action-level filtering, and runtime enforcement
- Security: Global permission evaluation, user frequency caching, and audit logging

```mermaid
graph TB
subgraph "Tools"
TM["ToolManager"]
TAP["ToolActionPermissionConfig"]
TPH["ToolActionPermissionHelper"]
TAA["ToolActionAttribute"]
SMA["SiliconManagerOnlyAttribute"]
TSA["ToolScenarioAttribute"]
end
subgraph "Security"
PM["PermissionManager"]
UFC["UserFrequencyCache"]
GACL["GlobalACL"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
PT["PermissionType"]
PR["PermissionResult"]
end
TM --> TAP
TM --> TPH
TM --> TAA
TM --> SMA
TM --> TSA
PM --> UFC
PM --> GACL
PM --> IPCB
PM --> IPAH
PM --> PT
PM --> PR
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [ToolScenarioAttribute.cs:27-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L27-L38)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Core Components
- ToolActionPermissionConfig: Per-being configuration of disabled actions per tool (blacklist approach).
- ToolActionPermissionHelper: Merges global and project-level tool action permissions.
- ToolManager: Discovers tools, filters action enums by permission, and enforces action-level checks at runtime.
- ToolActionAttribute: Declares a tool’s supported actions for permission filtering.
- SiliconManagerOnlyAttribute: Restricts tools to curators only.
- PermissionManager: Central permission evaluator with callback chain, user frequency cache, and audit logging.
- UserFrequencyCache: High-frequency cache for user decisions with prefix matching.
- GlobalACL: Shared, persisted ACL with prefix-matching rules.
- IPermissionCallback and IPermissionAskHandler: Extension points for domain-specific rules and user prompts.
- PermissionType and PermissionResult: Enumerations for permission categories and outcomes.

**Section sources**
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

## Architecture Overview
The system enforces permissions across three layers:
- Tool-level action filtering and enforcement via ToolManager and ToolActionPermissionHelper
- Global permission evaluation via PermissionManager, with callback chain and user frequency cache
- Shared ACL for broad resource rules

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant TM as "ToolManager"
participant TPH as "ToolActionPermissionHelper"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant IPCB as "IPermissionCallback"
participant IPAH as "IPermissionAskHandler"
participant GACL as "GlobalACL"
AI->>TM : Request tool definitions (with scenario)
TM->>TPH : GetEffectivePermissions(being, projectId)
TPH-->>TM : Effective ToolActionPermissionConfig
TM-->>AI : Filtered tool definitions (action enum)
AI->>TM : ExecuteTool(name, params, being, projectId)
TM->>TPH : GetEffectivePermissions(being, projectId)
TM->>TM : Validate action against effective permissions
TM-->>AI : ToolResult (allowed/denied)
Note over TM,PM : If global permission check is needed
TM->>PM : CheckPermission(callerId, PermissionType.ToolAction, resource)
PM->>UFC : Query(PermissionType, resource)
UFC-->>PM : Cached result or null
PM->>IPCB : Evaluate(callerId, PermissionType, resource)
IPCB-->>PM : Allowed/Denied/AskUser
alt AskUser
PM->>IPAH : AskUser(callerId, PermissionType, resource)
IPAH-->>PM : AskPermissionResult
PM->>UFC : Record(PermissionType, resource, result, cachePreference)
else Allowed/Denied
PM-->>TM : Allowed/Denied
end
PM-->>TM : Allowed/Denied
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs:321-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L593)
- [ToolActionPermissionHelper.cs:76-90](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L76-L90)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### ToolActionPermissionConfig
- Purpose: Store per-being, per-tool disabled actions using a blacklist approach.
- Key behaviors:
  - IsActionDisabled(toolName, actionName): True if disabled.
  - IsActionAllowed(toolName, actionName): True if allowed.
  - GetDisabledActions(toolName): Set of disabled actions for a tool.
  - DisableAction/EnableAction: Mutate configuration.
  - GetRestrictedToolNames(): Tools with at least one disabled action.

```mermaid
classDiagram
class ToolActionPermissionConfig {
+Dictionary~string, HashSet~string~~ DisabledActions
+bool IsActionDisabled(toolName, actionName)
+bool IsActionAllowed(toolName, actionName)
+HashSet~string~ GetDisabledActions(toolName)
+void DisableAction(toolName, actionName)
+void EnableAction(toolName, actionName)
+string[] GetRestrictedToolNames()
}
```

**Diagram sources**
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)

**Section sources**
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)

### ToolActionPermissionHelper
- Purpose: Merge global and project-level permissions into an effective configuration.
- Merge rule: EffectiveDisabled = GlobalDisabled ∪ ProjectDisabled (union of restrictions).
- Provides GetEffectivePermissions(being, projectId) to compute merged permissions.

```mermaid
classDiagram
class ToolActionPermissionHelper {
+MergePermissions(globalPermissions, projectPermissions) ToolActionPermissionConfig
+GetEffectivePermissions(being, projectId) ToolActionPermissionConfig
}
ToolActionPermissionHelper --> ToolActionPermissionConfig : "produces"
```

**Diagram sources**
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)

**Section sources**
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)

### ToolManager
- Responsibilities:
  - Tool discovery and registration (including SiliconManagerOnly filtering).
  - Action-level permission filtering in tool schemas.
  - Runtime enforcement of action-level permissions via effective permissions.
  - Execution of tools with parameter conversion and memory recording.
- Key methods:
  - GetToolDefinitions(..., ToolActionPermissionConfig): Filters action enums.
  - ExecuteTool(..., being, projectId): Validates action-level permissions and executes tool.
  - IsActionAllowed(toolName, actionName, permissions): Lightweight runtime check.

```mermaid
flowchart TD
Start(["ExecuteTool"]) --> ResolveTool["Resolve tool by name"]
ResolveTool --> Found{"Tool found?"}
Found --> |No| FailNotFound["Return failed result"]
Found --> |Yes| ConvertParams["Convert JSON parameters to native types"]
ConvertParams --> CheckActions{"Tool has declared actions<br/>and being provided?"}
CheckActions --> |No| RunTool["tool.Execute(...)"]
CheckActions --> |Yes| MergePerms["GetEffectivePermissions(being, projectId)"]
MergePerms --> AllDisabled{"All declared actions disabled?"}
AllDisabled --> |Yes| DenyAll["Return denied result"]
AllDisabled --> |No| ExtractAction["Read 'action' param"]
ExtractAction --> ActionAllowed{"Action allowed?"}
ActionAllowed --> |No| DenyAction["Return denied result"]
ActionAllowed --> |Yes| RunTool
RunTool --> Record["Record execution to memory"]
Record --> Done(["Return ToolResult"])
FailNotFound --> Done
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)

### ToolActionAttribute and SiliconManagerOnlyAttribute
- ToolActionAttribute: Declares supported actions for a tool; enables filtering and runtime checks.
- SiliconManagerOnlyAttribute: Restricts tools to curators only during discovery.

```mermaid
classDiagram
class ToolActionAttribute {
+string[] Actions
}
class SiliconManagerOnlyAttribute
class ToolManager {
+ScanAssembly(Assembly)
+ScanAssemblyAll(Assembly)
}
ToolManager --> ToolActionAttribute : "reads"
ToolManager --> SiliconManagerOnlyAttribute : "filters"
```

**Diagram sources**
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)

**Section sources**
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)

### PermissionManager and Callback Chain
- Priority chain:
  1) UserFrequencyCache (high-frequency user decisions)
  2) IPermissionCallback (domain-specific rules)
  3) If AskUser or no callback:
     - Curator → IPermissionAskHandler (IM inquiry)
     - Non-curator → GlobalACL → default deny
- EvaluatePermission returns Allowed/Denied/AskUser without prompting.
- AuditLog records decisions with reasons.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> CacheQ["UserFrequencyCache.Query(type, resource)"]
CacheQ --> Cached{"Cached?"}
Cached --> |Yes| LogCache["AuditLog + return Allowed/Denied"]
Cached --> |No| Callback{"IPermissionCallback != null?"}
Callback --> |Yes| EvalCB["IPermissionCallback.Evaluate(...)"]
EvalCB --> CBResult{"Allowed/Denied/AskUser"}
CBResult --> |Allowed/Denied| LogCB["AuditLog + return"]
CBResult --> |AskUser| Curator{"IsCurator?"}
Callback --> |No| Curator
Curator --> |Yes| AskUser["IPermissionAskHandler.AskUser(...)"]
AskUser --> RecordUFC["UserFrequencyCache.Record(...)"]
RecordUFC --> LogCU["AuditLog + return Allowed"]
Curator --> |No| ACL["GlobalACL.Query(type, resource)"]
ACL --> ACLHit{"Match?"}
ACLHit --> |Yes| LogACL["AuditLog + return Allowed/Denied"]
ACLHit --> |No| Deny["AuditLog + return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

### UserFrequencyCache
- Stores CachedPermission entries with PermissionType, ResourcePrefix, Result, CreatedAt, ExpiresAt.
- Prefix-based matching for resource paths.
- Memory-only cache with configurable expiration.

```mermaid
classDiagram
class UserFrequencyCache {
-CachedPermission[] _cache
-TimeSpan _expiration
+Record(type, resource, result, addToCache, customExpiration)
+PermissionResult? Query(type, resource)
+bool Remove(type, prefix)
+void Clear()
+CachedPermission[] GetAll()
}
class CachedPermission {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+DateTime CreatedAt
+DateTime ExpiresAt
+bool IsExpired
}
UserFrequencyCache --> CachedPermission : "manages"
```

**Diagram sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### GlobalACL
- Maintains ordered ACL rules with prefix matching.
- Persists rules to storage and loads on initialization.
- Query returns first match or null.

```mermaid
classDiagram
class GlobalACL {
-AclRule[] _rules
+AddRule(rule)
+RemoveRule(type, prefix) int
+Query(type, resource) PermissionResult?
+GetAllRules() AclRule[]
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string? Description
}
GlobalACL --> AclRule : "contains"
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### PermissionType and PermissionResult
- PermissionType enumerates categories like NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.
- PermissionResult enumerates Allowed, Denied, AskUser.

**Section sources**
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

## Dependency Analysis
- ToolManager depends on:
  - ToolActionPermissionConfig and ToolActionPermissionHelper for effective permissions
  - ToolActionAttribute and SiliconManagerOnlyAttribute for discovery and filtering
  - ToolScenarioAttribute for scenario-based filtering
- PermissionManager depends on:
  - UserFrequencyCache for fast decisions
  - IPermissionCallback for domain rules
  - IPermissionAskHandler for user prompts (curators)
  - GlobalACL for fallback rules (non-curators)
- ToolManager and PermissionManager collaborate when enforcing ToolAction permissions.

```mermaid
graph LR
TAP["ToolActionPermissionConfig"] --> TPH["ToolActionPermissionHelper"]
TPH --> TM["ToolManager"]
TAA["ToolActionAttribute"] --> TM
SMA["SiliconManagerOnlyAttribute"] --> TM
TSA["ToolScenarioAttribute"] --> TM
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> IPCB["IPermissionCallback"]
PM --> IPAH["IPermissionAskHandler"]
PM --> GACL["GlobalACL"]
TM --> PM
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Performance Considerations
- UserFrequencyCache reduces repeated user prompts for frequent resources via prefix matching and expiration.
- Tool schema filtering avoids exposing disabled actions to the AI, reducing downstream errors.
- Effective permission computation is O(N) over restricted tools; keep DisabledActions sparse.
- GlobalACL uses ordered prefix matching; place more specific prefixes earlier for optimal performance.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- All actions disabled for a tool:
  - Symptom: Tool not returned or execution fails with “all actions disabled.”
  - Cause: Effective permissions disable all declared actions.
  - Resolution: Adjust ToolActionPermissionConfig to enable specific actions or remove blanket disables.
  - Reference: [ToolManager.cs:548-570](file://src/SiliconLife.Core/Tools/ToolManager.cs#L548-L570)
- Action not allowed:
  - Symptom: Execution fails with “Action X on tool Y is not allowed.”
  - Cause: ToolActionPermissionConfig disables the action.
  - Resolution: Enable the action or adjust project/global permissions.
  - Reference: [ToolManager.cs:561-569](file://src/SiliconLife.Core/Tools/ToolManager.cs#L561-L569)
- Tool not visible in definitions:
  - Symptom: Tool missing from AI-visible definitions.
  - Cause: All actions filtered out by permissions or curator-only restriction.
  - Resolution: Verify ToolActionAttribute and permissions; ensure SiliconManagerOnly alignment.
  - Reference: [ToolManager.cs:334-344](file://src/SiliconLife.Core/Tools/ToolManager.cs#L334-L344)
- Permission evaluation returns AskUser:
  - Symptom: AI needs to confirm before execution.
  - Cause: Callback returned AskUser or no callback; non-curator path.
  - Resolution: Configure IPermissionCallback or adjust GlobalACL; curators can be prompted via IM.
  - Reference: [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- Frequent prompts despite user preferences:
  - Symptom: User still prompted often.
  - Cause: addToCache false or cache cleared/expired.
  - Resolution: Ensure user opted-in to cache and verify cache expiration.
  - Reference: [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

**Section sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

## Conclusion
The Tool Permission System combines:
- Fine-grained tool action permissions via ToolActionPermissionConfig and ToolActionPermissionHelper
- Runtime enforcement through ToolManager
- A robust global permission evaluation chain via PermissionManager, with user frequency caching and audit logging
- Clear extension points via IPermissionCallback and IPermissionAskHandler
Together, these components provide strong, auditable, and extensible access control for tools and global operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Scenarios and Attributes
- ToolOnlyAttribute and SiliconManagerOnlyAttribute:
  - ToolOnlyAttribute restricts tools to chat scenarios; used by ToolManager for scenario filtering.
  - SiliconManagerOnlyAttribute restricts tools to curators during discovery.
  - Reference: [ToolScenarioAttribute.cs:27-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L27-L38), [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24), [ToolManager.cs:291-310](file://src/SiliconLife.Core/Tools/ToolManager.cs#L291-L310)

### Example Workflows

- Permission configuration (conceptual):
  - Configure ToolActionPermissionConfig with DisabledActions per tool and action.
  - Merge with project-level permissions using ToolActionPermissionHelper.
  - Reference: [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111), [ToolActionPermissionHelper.cs:25-92](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L92)

- Runtime permission checks (conceptual):
  - ToolManager computes effective permissions and validates action-level access before execution.
  - Reference: [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

- Security audit trails (conceptual):
  - PermissionManager logs decisions with reasons; integrate AuditLogger via ServiceLocator.
  - Reference: [PermissionManager.cs:231-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L231-L235)

- Permission inheritance and delegation:
  - Effective permissions inherit from global and project scopes; project restrictions cannot override global denials.
  - Reference: [ToolActionPermissionHelper.cs:34-67](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L34-L67)