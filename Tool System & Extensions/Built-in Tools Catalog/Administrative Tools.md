# Administrative Tools

<cite>
**Referenced Files in This Document**
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [SiliconCurator.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs)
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
This document describes the administrative tools that govern system access, oversee silicon beings, and monitor AI token usage for compliance. It focuses on:
- PermissionTool: dynamic access control and authorization management via ACL rules and tool-level gating
- CuratorTool: system maintenance and supervision of silicon beings (listing, creation, inspection, reset)
- TokenAuditTool: usage tracking and compliance reporting for AI token consumption

It explains parameter schemas, permission hierarchies, audit trails, administrative workflows, and provides examples of role-based access control, system monitoring, and compliance reporting.

## Project Structure
The administrative tools are implemented as ITool instances and integrated into the silicon being runtime via ToolManager. Access control is enforced by PermissionManager and GlobalACL. Token usage auditing is handled by TokenUsageAuditManager with immutable records and query/summary abstractions.

```mermaid
graph TB
subgraph "Tools"
PT["PermissionTool"]
CT["CuratorTool"]
TAT["TokenAuditTool"]
end
subgraph "Tooling Infrastructure"
TM["ToolManager"]
IT["ITool"]
TD["ToolDefinition"]
TR["ToolResult"]
SMO["SiliconManagerOnlyAttribute"]
end
subgraph "Access Control"
PM["PermissionManager"]
GA["GlobalACL"]
PT1["PermissionType"]
PR["PermissionResult"]
end
subgraph "Audit"
TA["TokenUsageAuditManager"]
TUR["TokenUsageRecord"]
TUQ["TokenUsageQuery"]
TUS["TokenUsageSummary"]
end
PT --> PM
PT --> GA
CT --> TM
TAT --> TA
TM --> IT
TM --> TD
PT -.-> SMO
CT -.-> SMO
TAT -.-> SMO
PM --> PT1
PM --> PR
TA --> TUR
TA --> TUQ
TA --> TUS
```

**Diagram sources**
- [PermissionTool.cs:24-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L458)
- [CuratorTool.cs:24-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L260)
- [TokenAuditTool.cs:23-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L23-L396)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

**Section sources**
- [PermissionTool.cs:24-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L458)
- [CuratorTool.cs:24-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L260)
- [TokenAuditTool.cs:23-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L23-L396)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)

## Core Components
- PermissionTool: exposes actions to query tool access, grant/revoke permission requests (with guidance), and manage Global ACL rules. It validates parameters per JSON Schema and delegates to PermissionManager and GlobalACL.
- CuratorTool: exposes actions to list beings, create new beings (with name and soul), inspect custom code, and reset a being to default. It writes soul files and interacts with silicon being lifecycle.
- TokenAuditTool: exposes actions to fetch token usage summaries and time-series trends across configurable time ranges and filters, returning aggregated statistics and optionally grouped by AI client or being.

**Section sources**
- [PermissionTool.cs:24-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L458)
- [CuratorTool.cs:24-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L260)
- [TokenAuditTool.cs:23-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L23-L396)

## Architecture Overview
Administrative tools operate within a role-gated framework:
- Tools marked with [SiliconManagerOnly] are restricted to the Silicon Curator.
- ToolManager scans assemblies and registers tools depending on whether the being is a curator (can access all tools) or not (only non-manager-only tools).
- PermissionManager evaluates permission checks using a priority chain: frequency cache, domain callback, curator IM ask, global ACL, default deny.
- GlobalACL stores persistent prefix-matching rules applied across beings.
- TokenAuditTool reads time-series token usage via TokenUsageAuditManager, supporting filtering and grouping.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant TM as "ToolManager"
participant Tool as "ITool (Curator/Permission/TokenAudit)"
participant PM as "PermissionManager"
participant GA as "GlobalACL"
participant TA as "TokenUsageAuditManager"
Caller->>TM : "ExecuteTool(name, callerId, params)"
TM->>Tool : "Execute(callerId, params)"
alt Tool requires permission
Tool->>PM : "CheckPermission(callerId, type, resource)"
PM->>PM : "Check UserFrequencyCache"
PM->>PM : "Evaluate IPermissionCallback"
PM->>PM : "Branch by IsCurator"
PM->>GA : "Query(permissionType, resource)"
GA-->>PM : "Result or null"
PM-->>Tool : "Allowed/Denied"
end
opt TokenAuditTool
Tool->>TA : "QuerySummary/QueryRecords"
TA-->>Tool : "Summary/Trend data"
end
Tool-->>TM : "ToolResult"
TM-->>Caller : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)

## Detailed Component Analysis

### PermissionTool
- Purpose: Manage permissions for silicon beings, including tool access queries and Global ACL management.
- Availability: Restricted to Silicon Curator via [SiliconManagerOnly].
- Parameter Schema (selected):
  - action: enum ["query_permission","grant","revoke","manage_acl"]
  - being_id: string (GUID; empty means current being)
  - tool_name: string
  - reason: string (audit)
  - For manage_acl:
    - acl_action: enum ["add_rule","remove_rule","list_rules"]
    - permission_type: enum ["network","command","filesystem"]
    - resource_prefix: string
    - acl_result: enum ["allow","deny"]
    - description: string
- Execution logic:
  - query_permission: determines if a tool is accessible to the target being, noting curator-only constraints and current being identity.
  - grant/revoke: records intent and guidance; actual tool access is governed by curator designation or tool attributes.
  - manage_acl: add/remove/list rules; persists to GlobalACL.
- Audit trail: reasons are captured for grant/revoke actions; permission decisions are audited by PermissionManager.

```mermaid
flowchart TD
Start(["Execute(action, params)"]) --> CheckAction["Validate 'action'"]
CheckAction --> Switch{"Action"}
Switch --> |query_permission| QP["Resolve being_id<br/>Lookup tool<br/>Check curator-only<br/>Return status"]
Switch --> |grant| GR["Validate being_id/tool_name<br/>Record reason<br/>Return guidance"]
Switch --> |revoke| RV["Validate being_id/tool_name<br/>Record reason<br/>Return guidance"]
Switch --> |manage_acl| MA["Validate acl_action"]
MA --> |list_rules| LR["GlobalACL.GetAllRules()<br/>Return formatted list"]
MA --> |add_rule| AR["Parse permission_type/acl_result<br/>Create AclRule<br/>GlobalACL.AddRule()"]
MA --> |remove_rule| RR["Parse permission_type<br/>GlobalACL.RemoveRule()"]
QP --> End(["ToolResult"])
GR --> End
RV --> End
AR --> End
RR --> End
LR --> End
```

**Diagram sources**
- [PermissionTool.cs:102-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L456)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

**Section sources**
- [PermissionTool.cs:24-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L458)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

### CuratorTool
- Purpose: System maintenance and supervision of silicon beings.
- Availability: Silicon Curator only.
- Parameter Schema (selected):
  - action: enum ["list_beings","create_being","get_code","reset"]
  - being_id: string (GUID; required for get_code/reset)
  - name: string (required for create_being)
  - soul: string (required for create_being)
- Execution logic:
  - list_beings: enumerates all beings with status markers and compilation info.
  - create_being: writes soul file, creates being via factory, registers with manager, records memory event.
  - get_code: reads and decrypts custom code for a being (if present).
  - reset: deletes custom code and replaces being with default implementation.
- Audit trail: memory events recorded for create and reset actions.

```mermaid
sequenceDiagram
participant Caller as "Curator"
participant CT as "CuratorTool"
participant SM as "SiliconBeingManager"
participant SF as "SoulFileManager"
participant DC as "DynamicBeingLoader"
participant ENC as "CodeEncryption"
Caller->>CT : "Execute('create_being', {name,soul})"
CT->>SF : "SaveSoul(dir, soul)"
SF-->>CT : "OK"
CT->>SM : "RegisterBeing(factory.CreateBeing(id, name))"
CT-->>Caller : "Success with newId"
Caller->>CT : "Execute('get_code', {being_id})"
CT->>ENC : "TryDecryptToString(code.enc)"
ENC-->>CT : "source or error"
CT-->>Caller : "Result"
Caller->>CT : "Execute('reset', {being_id})"
CT->>DC : "DeleteCustomCode(dir)"
CT->>SM : "ReplaceWithDefault(beingId)"
CT-->>Caller : "Success"
```

**Diagram sources**
- [CuratorTool.cs:129-231](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L129-L231)

**Section sources**
- [CuratorTool.cs:24-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L260)
- [SiliconCurator.cs:19-56](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs#L19-L56)

### TokenAuditTool
- Purpose: Query AI token usage statistics and trends for compliance monitoring.
- Availability: Silicon Curator only.
- Parameter Schema (selected):
  - action: enum ["summary","trend"]
  - time_range: enum ["today","week","month","year"] (default "month")
  - being_id: string (GUID; optional)
  - client_type: string (optional)
- Execution logic:
  - summary: builds totals and breakdowns by AI client and being.
  - trend: groups records by hour/day/month according to time_range and returns summarized data points.
- Audit trail: records are persisted via TokenUsageAuditManager and queried with TokenUsageQuery; results are aggregated into TokenUsageSummary.

```mermaid
sequenceDiagram
participant Caller as "Curator"
participant TAT as "TokenAuditTool"
participant TA as "TokenUsageAuditManager"
participant TS as "ITimeStorage"
Caller->>TAT : "Execute('summary'|'trend', {time_range, being_id?, client_type?})"
TAT->>TA : "QuerySummary(Query) or QueryRecords(Query)"
TA->>TS : "Read(TokenUsageRecordData) by Range"
TS-->>TA : "Entries"
TA-->>TAT : "Records/Summary"
TAT-->>Caller : "Formatted report"
```

**Diagram sources**
- [TokenAuditTool.cs:77-244](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L244)
- [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

**Section sources**
- [TokenAuditTool.cs:23-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L23-L396)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Dependency Analysis
- Role gating:
  - [SiliconManagerOnlyAttribute] restricts tool visibility and execution to the Silicon Curator.
  - ToolManager scans assemblies differently for curator vs non-curator beings.
- Permission evaluation:
  - PermissionManager’s priority chain integrates UserFrequencyCache, IPermissionCallback, curator IM ask, and GlobalACL.
  - GlobalACL provides prefix-matching rules persisted via IStorage.
- Tooling:
  - ITool defines the contract; ToolManager manages registration, discovery, and execution.
  - ToolResult standardizes success/failure messaging.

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
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
class SiliconManagerOnlyAttribute
ITool <|.. PermissionTool
ITool <|.. CuratorTool
ITool <|.. TokenAuditTool
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "returns"
SiliconManagerOnlyAttribute <.. PermissionTool
SiliconManagerOnlyAttribute <.. CuratorTool
SiliconManagerOnlyAttribute <.. TokenAuditTool
```

**Diagram sources**
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)
- [PermissionTool.cs:24-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L458)
- [CuratorTool.cs:24-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L260)
- [TokenAuditTool.cs:23-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L23-L396)

**Section sources**
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

## Performance Considerations
- Permission checks:
  - Frequency cache reduces repeated evaluations for high-frequency decisions.
  - Callback evaluation and GlobalACL lookup are linear; keep rule sets minimal and prefix-match appropriately.
- Token audit:
  - Trend aggregation uses in-memory grouping; limit display ranges for large datasets.
  - Persisted records enable efficient time-range queries via ITimeStorage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- PermissionTool failures:
  - Missing parameters: ensure required fields (e.g., action, being_id, tool_name) are provided.
  - Invalid GUIDs: verify being_id format.
  - Unknown actions: confirm action is one of the supported enums.
- CuratorTool failures:
  - Missing name/soul for create_being.
  - Invalid GUID for get_code/reset.
  - Factory/manager unavailability indicates runtime misconfiguration.
- TokenAuditTool failures:
  - Missing TokenUsageAudit service or storage backend.
  - Unexpected time_range values; use supported enums.

Operational tips:
- Use query_permission to validate tool access before attempting grants.
- For ACL changes, verify rule precedence and prefix specificity.
- For compliance reports, filter by time_range and client_type to focus insights.

**Section sources**
- [PermissionTool.cs:102-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L456)
- [CuratorTool.cs:76-231](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L76-L231)
- [TokenAuditTool.cs:77-244](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L244)

## Conclusion
The administrative tools provide a cohesive governance layer:
- PermissionTool centralizes access control via Global ACL and tool-level gating.
- CuratorTool enables end-to-end silicon being lifecycle management.
- TokenAuditTool delivers actionable compliance insights through aggregated usage analytics.

Together, they enforce role-based access, maintain system integrity, and support regulatory and operational oversight.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Parameter Schemas and Examples

- PermissionTool
  - Action: query_permission
    - Required: action, tool_name
    - Optional: being_id
    - Example: check access for a tool on the current being
  - Action: grant/revoke
    - Required: action, being_id, tool_name, reason
    - Example: record intent to adjust access with justification
  - Action: manage_acl
    - Sub-action: add_rule
      - Required: acl_action=add_rule, permission_type, resource_prefix, acl_result
      - Optional: description
    - Sub-action: remove_rule
      - Required: acl_action=remove_rule, permission_type, resource_prefix
    - Sub-action: list_rules
      - Required: acl_action=list_rules

- CuratorTool
  - Action: list_beings
    - Required: action=list_beings
  - Action: create_being
    - Required: action=create_being, name, soul
  - Action: get_code
    - Required: action=get_code, being_id
  - Action: reset
    - Required: action=reset, being_id

- TokenAuditTool
  - Action: summary
    - Required: action=summary
    - Optional: time_range, being_id, client_type
  - Action: trend
    - Required: action=trend
    - Optional: time_range, being_id, client_type

**Section sources**
- [PermissionTool.cs:42-100](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L42-L100)
- [CuratorTool.cs:43-74](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L43-L74)
- [TokenAuditTool.cs:42-75](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L42-L75)

### Permission Hierarchies and Decision Flow
- Priority chain in PermissionManager:
  1) UserFrequencyCache
  2) IPermissionCallback
  3) Curator asks user via IM; others check GlobalACL; default deny
- GlobalACL rules are evaluated in order; first matching prefix wins.

```mermaid
flowchart TD
A["CheckPermission(callerId, type, resource)"] --> B["UserFrequencyCache"]
B --> |hit| R1["Return cached result"]
B --> |miss| C["IPermissionCallback"]
C --> |not AskUser| R2["Return callback result"]
C --> |AskUser| D{"Is Curator?"}
D --> |Yes| E["Ask IM for user decision"]
E --> F["Record in cache if requested"]
F --> R3["Return user decision"]
D --> |No| G["GlobalACL.Query(type, resource)"]
G --> |match| R4["Return ACL result"]
G --> |no match| R5["Deny (default)"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### Administrative Workflows

- Role-based access control (RBAC) example:
  - Assign curator status to a being to elevate tool access.
  - Use manage_acl to permit/deny network/command/filesystem resources for non-curator beings.

- System monitoring example:
  - Periodically run summary queries to track total tokens and client-type distribution.
  - Drill down with trend data to detect spikes or anomalies.

- Compliance reporting example:
  - Filter by time_range and client_type to produce monthly compliance reports.
  - Export summaries for audit review.

[No sources needed since this section provides general guidance]