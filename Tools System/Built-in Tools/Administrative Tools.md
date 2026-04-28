# Administrative Tools

<cite>
**Referenced Files in This Document**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [SiliconCurator.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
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
This document describes the administrative tools that govern system access, oversee silicon beings, and track AI resource usage. It focuses on:
- PermissionTool for access control operations, including permission requests, approvals, and policy enforcement
- CuratorTool for system maintenance and oversight functions, including resource management and system health monitoring
- TokenAuditTool for usage tracking, billing, and resource consumption analysis

It specifies authorization requirements, audit trails, governance workflows, and provides examples of permission escalation, system maintenance procedures, and usage reporting. Security implications, compliance requirements, and administrative best practices are addressed, along with tool coordination for comprehensive system oversight.

## Project Structure
The administrative tools are implemented as ITool instances and integrated into the silicon being runtime via ToolManager. Access control is enforced by PermissionManager backed by GlobalACL and UserFrequencyCache, with audit logging via AuditLogger. Token usage auditing is handled by TokenUsageAuditManager.

```mermaid
graph TB
subgraph "Tools"
PT["PermissionTool"]
CT["CuratorTool"]
TAT["TokenAuditTool"]
end
subgraph "Runtime"
TM["ToolManager"]
SB["SiliconBeingBase"]
end
subgraph "Security & Governance"
PM["PermissionManager"]
ACL["GlobalACL"]
UFC["UserFrequencyCache"]
IPAH["IPermissionAskHandler"]
PERM_TYPES["PermissionType"]
PERM_RES["PermissionResult"]
AUDL["AuditLogger"]
end
subgraph "Audit & Metrics"
TUAM["TokenUsageAuditManager"]
end
PT --> TM
CT --> TM
TAT --> TM
TM --> SB
SB --> PM
PM --> ACL
PM --> UFC
PM --> IPAH
PM --> AUDL
TAT --> TUAM
```

**Diagram sources**
- [PermissionTool.cs:27-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L113)
- [CuratorTool.cs:27-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L129)
- [TokenAuditTool.cs:26-94](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L94)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L152)

## Core Components
- PermissionTool: Curator-only tool to query permissions and manage Global ACL rules. It evaluates permissions via PermissionManager and provides actionable guidance for AI agents.
- CuratorTool: Curator-only tool to list, create, inspect, and reset silicon beings. It manages custom compiled code and maintains system health visibility.
- TokenAuditTool: Curator-only tool to query token usage summaries and trends, supporting time-based aggregations and filtering.

Authorization and enforcement:
- PermissionManager orchestrates permission checks using UserFrequencyCache, IPermissionCallback, and GlobalACL, with audit logging.
- GlobalACL stores prefix-matching rules applied across all beings.
- UserFrequencyCache stores high-frequency user decisions with expiration.
- AuditLogger persists permission decisions for governance and compliance.

**Section sources**
- [PermissionTool.cs:27-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L113)
- [CuratorTool.cs:27-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L129)
- [TokenAuditTool.cs:26-94](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L94)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

## Architecture Overview
The administrative tools operate under strict authorization controls. Only silicon beings marked as curators can execute curator-only tools. PermissionTool integrates with PermissionManager to evaluate and enforce policies. CuratorTool interacts with silicon being lifecycle and storage. TokenAuditTool queries time-indexed token usage metrics.

```mermaid
sequenceDiagram
participant Admin as "Curator Being"
participant TM as "ToolManager"
participant PT as "PermissionTool"
participant PM as "PermissionManager"
participant ACL as "GlobalACL"
participant UFC as "UserFrequencyCache"
participant AUD as "AuditLogger"
Admin->>TM : ExecuteTool("permission", params)
TM->>PT : Execute(...)
PT->>PM : EvaluatePermission(...)
PM->>UFC : Query(type, resource)
alt cache miss
PM->>ACL : Query(type, resource)
alt no match
PM->>AUD : Log(..., "No matching rule, default deny")
PT-->>Admin : DENIED
else match
PM->>AUD : Log(..., "Global ACL")
PT-->>Admin : ALLOWED or DENIED
end
else cache hit
PM->>AUD : Log(..., "Frequency cache")
PT-->>Admin : ALLOWED or DENIED
end
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### PermissionTool
Purpose:
- Allow curators to query permission status for a specific resource and manage Global ACL rules.
- Provide clear guidance to AI agents about whether an operation is allowed, denied, or requires user confirmation.

Key capabilities:
- Query permission for a being and resource, returning a three-state result and contextual information (e.g., resolved path, cache status).
- Manage ACL rules: list, add, and remove rules with prefix matching.

Authorization and access control:
- Curator-only tool ([SiliconManagerOnly] attribute).
- Requires explicit permission evaluation via PermissionManager and respects GlobalACL and UserFrequencyCache.

Governance and audit:
- Permission decisions are audited via AuditLogger.
- Results include reasons for decisions to support compliance reviews.

Examples:
- Permission escalation: If PermissionManager returns AskUser, the system prompts the user through IPermissionAskHandler, and the decision can be cached for high-frequency reuse.
- Policy enforcement: Adding an ACL rule with a specific resource prefix overrides lower-priority rules and is persisted for future evaluations.

```mermaid
flowchart TD
Start(["Execute PermissionTool"]) --> Action{"Action?"}
Action --> |query_permission| Eval["EvaluatePermission via PermissionManager"]
Action --> |manage_acl| ACLAction{"ACL Action?"}
ACLAction --> |list_rules| List["List Global ACL Rules"]
ACLAction --> |add_rule| Add["Add ACL Rule"]
ACLAction --> |remove_rule| Remove["Remove ACL Rule"]
Eval --> Decision{"Allowed/Denied/AskUser"}
Decision --> |Allowed| ReturnAllow["Return ALLOWED"]
Decision --> |Denied| ReturnDeny["Return DENIED"]
Decision --> |AskUser| ReturnAsk["Return ASK_USER"]
List --> Done(["Done"])
Add --> Done
Remove --> Done
ReturnAllow --> Done
ReturnDeny --> Done
ReturnAsk --> Done
```

**Diagram sources**
- [PermissionTool.cs:98-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L113)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-229](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L229)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

**Section sources**
- [PermissionTool.cs:27-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L113)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-373](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L373)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

### CuratorTool
Purpose:
- Provide administrative control over silicon beings: list, create, inspect, and reset.
- Support system maintenance and oversight by managing custom compiled code and system state.

Key capabilities:
- List all beings with status (curator vs. regular, compiled vs. default, idle vs. busy).
- Create new beings with a name and soul content.
- Inspect a being’s custom compiled code (if present).
- Reset a being to the default implementation and update memory with localized events.

Authorization and access control:
- Curator-only tool ([SiliconManagerOnly] attribute).
- Interacts with silicon being lifecycle via ServiceLocator and MainLoop.

Governance and audit:
- Records memory events for tool actions to maintain an audit trail within the being’s memory.

```mermaid
sequenceDiagram
participant Curator as "Curator Being"
participant TM as "ToolManager"
participant CT as "CuratorTool"
participant SM as "SiliconBeingManager"
participant SF as "SoulFileManager"
participant DBC as "DynamicBeingLoader"
Curator->>TM : ExecuteTool("silicon_manager", params)
TM->>CT : Execute(...)
alt action=list_beings
CT->>SM : GetAllBeings()
CT-->>Curator : List of beings
else action=create_being
CT->>SF : SaveSoul(dir, soul)
CT->>SM : RegisterBeing(newBeing)
CT-->>Curator : Success with new ID
else action=get_code
CT-->>Curator : Encrypted code or default notice
else action=reset
CT->>DBC : DeleteCustomCode(dir)
CT->>SM : ReplaceWithDefault(beingId)
CT-->>Curator : Reset confirmation
end
```

**Diagram sources**
- [CuratorTool.cs:78-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L129)
- [CuratorTool.cs:131-165](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L165)
- [CuratorTool.cs:167-192](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L167-L192)
- [CuratorTool.cs:194-217](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L194-L217)
- [CuratorTool.cs:219-233](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L219-L233)

**Section sources**
- [CuratorTool.cs:27-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L129)
- [CuratorTool.cs:131-165](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L165)
- [CuratorTool.cs:167-192](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L167-L192)
- [CuratorTool.cs:194-217](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L194-L217)
- [CuratorTool.cs:219-233](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L219-L233)
- [SiliconCurator.cs:19-55](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs#L19-L55)

### TokenAuditTool
Purpose:
- Provide administrators with token usage statistics and trends for AI requests.
- Enable billing and resource consumption analysis across time ranges and filters.

Key capabilities:
- Summary: total requests, successes, failures, and token totals grouped by AI client and being.
- Trend: time-series data grouped by hour (today), hour across a week (week), day (month), or month (year).

Authorization and access control:
- Curator-only tool ([SiliconManagerOnly] attribute).
- Uses TokenUsageAuditManager to query time-indexed token usage records.

Governance and audit:
- Aggregated views support compliance reporting and cost allocation.

```mermaid
flowchart TD
Start(["Execute TokenAuditTool"]) --> Action{"Action?"}
Action --> |summary| Sum["Build TokenUsageQuery<br/>GroupByAIClientType=true<br/>GroupByBeingId=true"]
Action --> |trend| Trnd["Build TokenUsageQuery<br/>GroupByAIClientType=false<br/>GroupByBeingId=false"]
Sum --> QSum["QuerySummary via TokenUsageAuditManager"]
Trnd --> QRec["QueryRecords via TokenUsageAuditManager"]
QSum --> FormatSum["Format Summary Report"]
QRec --> Group["Group by time range"]
Group --> FormatTrend["Format Trend Report"]
FormatSum --> Done(["Done"])
FormatTrend --> Done
```

**Diagram sources**
- [TokenAuditTool.cs:79-94](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L94)
- [TokenAuditTool.cs:96-159](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L159)
- [TokenAuditTool.cs:161-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L161-L246)
- [TokenUsageAuditManager.cs:120-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L186)

**Section sources**
- [TokenAuditTool.cs:26-94](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L94)
- [TokenAuditTool.cs:96-159](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L159)
- [TokenAuditTool.cs:161-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L161-L246)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

## Dependency Analysis
The tools depend on the runtime infrastructure for service location, silicon being management, and storage. The permission system composes multiple layers with clear separation of concerns.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
}
class PermissionTool {
+Execute(callerId, parameters) ToolResult
}
class CuratorTool {
+Execute(callerId, parameters) ToolResult
}
class TokenAuditTool {
+Execute(callerId, parameters) ToolResult
}
class PermissionManager {
+EvaluatePermission(callerId, type, resource) PermissionResult
+CheckPermission(callerId, type, resource) bool
}
class GlobalACL {
+Query(type, resource) PermissionResult?
+AddRule(rule)
+RemoveRule(type, prefix) int
+GetAllRules() AclRule[]
}
class UserFrequencyCache {
+Query(type, resource) PermissionResult?
+Record(type, resource, result, addToCache, customExpiration)
+GetAll() CachedPermission[]
}
class AuditLogger {
+Log(callerId, type, resource, result, reason)
+Query(range) AuditEntry[]
}
class TokenUsageAuditManager {
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
}
ITool <|.. PermissionTool
ITool <|.. CuratorTool
ITool <|.. TokenAuditTool
ToolManager --> ITool : "executes"
PermissionTool --> PermissionManager : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> UserFrequencyCache : "queries/caches"
PermissionManager --> AuditLogger : "audits"
TokenAuditTool --> TokenUsageAuditManager : "queries"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L152)
- [PermissionTool.cs:27-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L113)
- [CuratorTool.cs:27-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L129)
- [TokenAuditTool.cs:26-94](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L94)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

**Section sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

## Performance Considerations
- Permission evaluation prioritizes fast-path caches (UserFrequencyCache) and short-circuits to GlobalACL or user prompts, minimizing latency for repeated decisions.
- Token usage aggregation leverages time-indexed storage and in-memory grouping to efficiently compute summaries and trends.
- Tool execution results are recorded to memory for observability without blocking the main flow.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- PermissionTool reports “Missing ‘action’ parameter” or unknown action: Ensure the action parameter is provided and one of the supported values.
- PermissionTool fails with invalid being_id format: Verify the GUID format for target beings.
- PermissionTool reports “Permission manager not found”: Confirm the being exists and the PermissionManager is available via ServiceLocator.
- CuratorTool fails to list beings: Ensure SiliconBeingManager is available and initialized.
- CuratorTool fails to create being: Verify name and soul parameters; confirm soul file can be saved and factory can create the being.
- TokenAuditTool reports “Token usage audit service is not available”: Confirm TokenUsageAuditManager is registered and ITimeStorage is configured.

Operational tips:
- Use PermissionTool to pre-validate risky operations and avoid repeated user prompts by leveraging cached decisions.
- Use CuratorTool to reset problematic beings to defaults and inspect custom code when debugging.
- Use TokenAuditTool to monitor usage spikes and allocate costs per AI client or being.

**Section sources**
- [PermissionTool.cs:100-112](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L100-L112)
- [PermissionTool.cs:137-145](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L137-L145)
- [PermissionTool.cs:160-163](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L160-L163)
- [CuratorTool.cs:133-143](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L133-L143)
- [CuratorTool.cs:168-172](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L168-L172)
- [CuratorTool.cs:194-202](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L194-L202)
- [TokenAuditTool.cs:98-102](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L98-L102)

## Conclusion
The administrative tools provide a cohesive governance framework:
- PermissionTool ensures robust, auditable access control with layered enforcement and user prompts.
- CuratorTool enables safe system maintenance and oversight with clear operational boundaries.
- TokenAuditTool delivers actionable insights for usage tracking and cost analysis.

Together, they support secure, transparent, and efficient administration of the silicon being ecosystem.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authorization Requirements
- All three tools are marked as curator-only and are registered accordingly in ToolManager scans.
- CuratorTool additionally relies on silicon being lifecycle management and storage operations.

**Section sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- [CuratorTool.cs:27-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L129)

### Governance Workflows
- Permission escalation: PermissionManager routes AskUser results to IPermissionAskHandler for user confirmation; decisions can be cached for high-frequency reuse.
- System maintenance: CuratorTool supports listing, creating, inspecting, and resetting beings; resets replace custom implementations with defaults.
- Usage reporting: TokenAuditTool aggregates token usage by client and being, with time-based trend analysis.

**Section sources**
- [PermissionManager.cs:149-165](file://src/SiliconLife.Core/Security/PermissionManager.cs#L149-L165)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)
- [CuratorTool.cs:131-165](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L165)
- [CuratorTool.cs:219-233](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L219-L233)
- [TokenAuditTool.cs:96-159](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L159)
- [TokenAuditTool.cs:161-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L161-L246)

### Security and Compliance Notes
- Audit trails: Permission decisions are logged with timestamps, caller IDs, resource paths, results, and reasons for compliance and forensic analysis.
- Data retention: Token usage and audit logs are stored in time-indexed storage for querying and reporting.
- Least privilege: Curator-only tools restrict sensitive operations to authorized administrators.

**Section sources**
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)