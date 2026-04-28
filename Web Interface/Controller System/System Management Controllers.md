# System Management Controllers

<cite>
**Referenced Files in This Document**
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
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
This document explains the system administration controllers that govern core platform functionality: configuration management, access control, permission workflows, system logging, and compliance auditing. It focuses on how ConfigController, PermissionController, PermissionRequestController, LogController, and AuditController collaborate with the security system, configuration persistence, and audit data structures to enforce governance and transparency across the platform.

## Project Structure
The controllers reside in the web layer and orchestrate interactions with core services:
- Controllers: Web handlers for configuration, permissions, logs, and audits
- Security: PermissionManager, GlobalACL, AuditLogger
- Logging: LogManager with pluggable providers
- Configuration: Config singleton and DefaultConfigData
- Audit: TokenUsageAuditManager for token usage metrics

```mermaid
graph TB
subgraph "Web Layer"
CFG["ConfigController"]
PERM["PermissionController"]
PR["PermissionRequestController"]
LOG["LogController"]
AUD["AuditController"]
end
subgraph "Core Services"
PM["PermissionManager"]
GA["GlobalACL"]
AL["AuditLogger"]
LM["LogManager"]
CFGM["Config"]
DCFG["DefaultConfigData"]
TA["TokenUsageAuditManager"]
end
CFG --> CFGM
CFGM --> DCFG
PERM --> PM
PM --> GA
PM --> AL
LOG --> LM
AUD --> TA
```

**Diagram sources**
- [ConfigController.cs:22-629](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L629)
- [PermissionController.cs:19-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L275)
- [PermissionRequestController.cs:22-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L413)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [ConfigController.cs:22-629](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L629)
- [PermissionController.cs:19-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L275)
- [PermissionRequestController.cs:22-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L413)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

## Core Components
- ConfigController: Presents configuration UI, discovers AI clients, validates and persists configuration updates, and supports AI-config dictionaries with client-specific keys.
- PermissionController: Manages per-being permission callbacks, validates silicon being identity, compiles and saves custom permission code, and exposes ACL rules for management.
- PermissionRequestController: Provides interactive permission prompts, captures user decisions, and integrates caching preferences for permission decisions.
- LogController: Renders log viewer UI and exposes APIs to list logs, enumerate beings, and fetch localized log level names.
- AuditController: Aggregates and trends token usage, exports audit data, and summarizes by AI client and being.

**Section sources**
- [ConfigController.cs:33-629](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L33-L629)
- [PermissionController.cs:28-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L28-L275)
- [PermissionRequestController.cs:31-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L31-L413)
- [LogController.cs:31-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L31-L173)
- [AuditController.cs:32-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L32-L472)

## Architecture Overview
The controllers integrate with core services to enforce governance:
- Configuration: ConfigController reads and writes DefaultConfigData via Config, with type-aware deserialization and persistence.
- Access control: PermissionController coordinates with PermissionManager and GlobalACL; decisions are audited by AuditLogger.
- Logging: LogController delegates to LogManager, which distributes to providers and supports reading logs.
- Auditing: AuditController queries TokenUsageAuditManager for summaries, trends, and CSV exports.

```mermaid
sequenceDiagram
participant U as "User"
participant PC as "PermissionRequestController"
participant PM as "PermissionManager"
participant GA as "GlobalACL"
participant AL as "AuditLogger"
U->>PC : Open permission prompt
PC-->>U : Render prompt UI
U->>PC : Submit decision (allow/deny + cache)
PC->>PM : Resolve permission (Evaluate/Cached)
alt Callback allows
PM->>AL : AuditLog(Allowed)
PM-->>PC : Allowed
else Callback denies
PM->>AL : AuditLog(Denied)
PM-->>PC : Denied
else Callback asks user
alt Curator
PM->>GA : Skip (use IM ask)
PM->>AL : AuditLog(User decision)
PM-->>PC : Allowed/Denied
else Non-curator
PM->>GA : Query ACL
GA-->>PM : Allowed/Denied
PM->>AL : AuditLog(Global ACL)
PM-->>PC : Allowed/Denied
end
end
PC-->>U : Close prompt
```

**Diagram sources**
- [PermissionRequestController.cs:54-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L167)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### ConfigController
Responsibilities:
- Serve configuration UI and expose configuration groups derived from DefaultConfigData properties decorated with ConfigGroupAttribute and ConfigIgnoreAttribute.
- Persist configuration changes to DefaultConfigData and save via Config.
- Support AI client configuration editing with dynamic discovery of client factories and key options.

Key behaviors:
- Type-aware parsing and conversion for primitive types, enums, dates, directories, and dictionaries.
- AIConfig dictionary filtering to supported keys per client.
- Localization-driven display names and descriptions for configuration items.

```mermaid
flowchart TD
Start(["POST /config/save"]) --> ReadBody["Read JSON body {key,value}"]
ReadBody --> Validate["Validate key and non-empty body"]
Validate --> |Invalid| ReturnErr["Render JSON {success:false,message}"]
Validate --> |Valid| LoadCfg["Load DefaultConfigData"]
LoadCfg --> IsAI{"key starts with 'AIConfig_'"}
IsAI --> |Yes| SaveAI["Update AIConfig[key'] = value"]
IsAI --> |No| FindProp["Find property by reflection"]
FindProp --> CanWrite{"Can write?"}
CanWrite --> |No| ReturnErr
CanWrite --> |Yes| Convert["Parse value by property type"]
Convert --> DictType{"Dictionary<>?"}
DictType --> |Yes| FilterAI["Filter keys by client factory metadata"]
DictType --> |No| SetValue["Set property value"]
FilterAI --> SetValue
SetValue --> Persist["Config.Instance.SaveConfig()"]
Persist --> Done(["Render {success:true}"])
```

**Diagram sources**
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [Config.cs:92-104](file://src/SiliconLife.Core/Config/Config.cs#L92-L104)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

Configuration validation examples:
- Property existence and writability checks prevent invalid keys.
- Type-specific parsing ensures safe assignment; unsupported types return errors.
- AIConfig dictionary updates are filtered to keys supported by the selected AI client factory.

Configuration persistence:
- SaveConfig serializes DefaultConfigData to JSON with converters for enums, GUIDs, directories, and polymorphic base types.

Integration with configuration UI:
- ConfigViewModel groups items by ConfigGroupAttribute, populating display names and descriptions from localization.

**Section sources**
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [Config.cs:92-104](file://src/SiliconLife.Core/Config/Config.cs#L92-L104)
- [ConfigViewModel.cs:16-65](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L65)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

### PermissionController
Responsibilities:
- Present permission management UI for a specific silicon being.
- List and save permission callback code for that being.
- Compile and validate custom permission code, persist via DynamicBeingLoader, and apply to runtime.

Permission hierarchy enforcement:
- PermissionManager evaluates decisions in order: UserFrequencyCache, IPermissionCallback, Curator IM ask, GlobalACL, default deny.
- Decisions are audited by AuditLogger.

```mermaid
sequenceDiagram
participant U as "User"
participant PC as "PermissionController"
participant PM as "PermissionManager"
participant GA as "GlobalACL"
participant DL as "DynamicBeingLoader"
participant MM as "MainLoop.BeingManager"
U->>PC : GET /permissions?beingId=...
PC->>MM : Validate being exists
PC-->>U : Render editor with current callback code
U->>PC : POST /api/permissions/save {code}
PC->>DL : CompilePermissionCallback(code)
alt Compilation fails
PC-->>U : {success : false,details}
else Compilation ok
PC->>DL : SavePermissionCallback(beingId, code)
alt Save fails
PC-->>U : {success : false,security scan failed}
else Save ok
PC->>MM : ReplacePermissionCallback(beingId, type)
PC-->>U : {success : true}
end
end
```

**Diagram sources**
- [PermissionController.cs:45-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L275)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

Permission escalation process:
- When callback returns AskUser, curators are prompted via IM; non-curators fall back to GlobalACL rules.

**Section sources**
- [PermissionController.cs:45-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L275)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### PermissionRequestController
Responsibilities:
- Render a permission prompt page with resource and type details.
- Poll for pending permission requests and submit user decisions.
- Capture cache preferences and auto-close behavior.

```mermaid
sequenceDiagram
participant U as "User"
participant PR as "PermissionRequestController"
participant TCS as "TaskCompletionSource"
U->>PR : GET /permission/request?userId=...&type=...&resource=...
PR-->>U : Render prompt UI
loop Until response
U->>PR : GET /permission/check?userId=...
PR-->>U : {pending=true/false}
end
U->>PR : GET /permission/respond?userId=...&allowed=...&addToCache=...&cacheDuration=...
PR->>TCS : SetResult({Allowed,...})
PR-->>U : {success : true}
```

**Diagram sources**
- [PermissionRequestController.cs:54-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L167)

**Section sources**
- [PermissionRequestController.cs:54-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L167)

### LogController
Responsibilities:
- Serve log viewer UI and provide APIs to list logs, enumerate beings, and fetch localized log level names.
- Delegate log retrieval to LogManager, which aggregates from providers implementing ILogReader.

```mermaid
flowchart TD
Start(["GET /api/logs/list"]) --> Parse["Parse filters: level, beingId, dates, page, pageSize"]
Parse --> Read["LogManager.ReadLogs(startTime,endTime,beingId,systemOnly,level,maxCount=0)"]
Read --> Paginate["Compute total, totalPages, slice"]
Paginate --> Return["Render JSON {logs,page,pageSize,total,totalPages}"]
```

**Diagram sources**
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)

Log analysis workflow:
- Apply time window, resource filters, and pagination.
- Localize level names via localization manager for UI consumption.

**Section sources**
- [LogController.cs:59-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L173)
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)

### AuditController
Responsibilities:
- Provide audit dashboard UI and APIs for summaries, trends, and exports.
- Summarize token usage by AI client and being, with flexible time ranges.
- Export CSV of raw records.

```mermaid
flowchart TD
Start(["GET /api/audit/summary"]) --> Build["Build TokenUsageQuery(range, filters)"]
Build --> Query["TokenUsageAuditManager.QuerySummary(Query)"]
Query --> Week{"timeRange==week?"}
Week --> |Yes| Filter["Filter records to current week"]
Week --> |No| Group["Use grouped results"]
Filter --> BuildSum["Build summary"]
Group --> BuildSum
BuildSum --> Return["Render JSON {requestCount,total*,byClient,byBeing}"]
```

**Diagram sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:120-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L187)

Audit data structures:
- TokenUsageRecord and TokenUsageSummary carry counts and token totals, grouped by AI client and being.

**Section sources**
- [AuditController.cs:60-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L472)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Dependency Analysis
- Controllers depend on ServiceLocator for runtime services (SkinManager, Config, PermissionManager, DynamicBeingLoader, MainLoop, etc.).
- PermissionController and PermissionManager collaborate with GlobalACL and AuditLogger for enforcement and auditing.
- LogController relies on LogManager and localization for UI and filtering.
- AuditController depends on TokenUsageAuditManager and beings enumeration for display.

```mermaid
graph LR
CFG["ConfigController"] --> CFGM["Config"]
CFGM --> DCFG["DefaultConfigData"]
PERM["PermissionController"] --> PM["PermissionManager"]
PM --> GA["GlobalACL"]
PM --> AL["AuditLogger"]
LOG["LogController"] --> LM["LogManager"]
AUD["AuditController"] --> TA["TokenUsageAuditManager"]
```

**Diagram sources**
- [ConfigController.cs:27-31](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L27-L31)
- [PermissionController.cs:23-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L23-L26)
- [LogController.cs:25-29](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L25-L29)
- [AuditController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L24-L30)

**Section sources**
- [ConfigController.cs:27-31](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L27-L31)
- [PermissionController.cs:23-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L23-L26)
- [LogController.cs:25-29](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L25-L29)
- [AuditController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L24-L30)

## Performance Considerations
- Configuration updates: Reflection-based property setting and dictionary serialization occur on save; ensure minimal churn by batching changes.
- Permission evaluation: UserFrequencyCache reduces repeated user prompts; tune cache expiration for your workload.
- Logging: LogManager aggregates from multiple providers; provider failures are isolated to avoid affecting others.
- Audit queries: TokenUsageAuditManager leverages time-indexed storage; use appropriate time ranges to limit scan windows.

## Troubleshooting Guide
Common issues and resolutions:
- Config save failures: Validate property names against DefaultConfigData and ensure correct types; review localized error messages returned by ConfigController.
- Permission save failures: Compilation errors are surfaced with details; security scan failures indicate policy violations; remove custom callback to revert to default.
- Permission prompts not appearing: Verify pending request state and that the user ID is present; confirm IM ask handler availability for curators.
- Log listing returns empty: Confirm provider implements ILogReader and filters are not overly restrictive; adjust time range and level filters.
- Audit export unavailable: Ensure TokenUsageAuditManager has ITimeStorage configured; verify time range and filters.

**Section sources**
- [ConfigController.cs:73-249](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L73-L249)
- [PermissionController.cs:140-272](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L140-L272)
- [PermissionRequestController.cs:121-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L167)
- [LogController.cs:59-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L173)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)

## Conclusion
These controllers form the backbone of system governance: ConfigController centralizes configuration with robust validation and persistence; PermissionController and PermissionRequestController enforce a layered access control model with auditing; LogController and AuditController provide transparency and compliance insights. Together, they ensure secure, observable, and manageable platform operations.