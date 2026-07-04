# Security and Calendar Tools

<cite>
**Referenced Files in This Document**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document provides comprehensive documentation for four key tools:
- PermissionTool: security operations to query permissions and manage global ACL rules
- CalendarTool: date/time calculations across multiple calendar systems with conversion support
- TokenAuditTool: token usage tracking and reporting for AI requests
- CuratorTool: administrative functions for silicon being management

It covers permission hierarchies, supported calendar systems, audit logging mechanisms, and curator-specific workflows. It also includes security best practices, calendar conversion examples, and administrative workflows.

## Project Structure
The tools are implemented as part of a modular system:
- Common tools reside under SiliconLife.Common/Tools
- Core security and audit infrastructure resides under SiliconLife.Core/Security and SiliconLife.Core/Audit
- Calendar base and implementations reside under SiliconLife.Common/Calendar

```mermaid
graph TB
subgraph "Common Tools"
PT["PermissionTool"]
CT["CalendarTool"]
TA["TokenAuditTool"]
CU["CuratorTool"]
end
subgraph "Core Security"
PM["PermissionManager"]
GA["GlobalACL"]
PType["PermissionType"]
PRes["PermissionResult"]
end
subgraph "Core Audit"
TAM["TokenUsageAuditManager"]
TRec["TokenUsageRecord"]
TQ["TokenUsageQuery"]
end
subgraph "Calendar System"
CB["CalendarBase"]
GC["GregorianCalendar"]
CLC["ChineseLunarCalendar"]
end
PT --> PM
PT --> GA
PT --> PType
PT --> PRes
CT --> CB
CT --> GC
CT --> CLC
TA --> TAM
TA --> TQ
TAM --> TRec
CU --> PM
```

**Diagram sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Core Components
- PermissionTool: Provides actions to query permission status for a resource and manage global ACL rules (add/remove/list). It uses the permission manager’s evaluation pipeline and frequency cache to inform callers about whether an operation is allowed, denied, or requires user confirmation.
- CalendarTool: Offers actions to get current time, format dates, add/subtract days, compute differences, list calendars, inspect components, and convert between calendar systems. It builds a registry of calendar implementations and delegates formatting/parsing to each calendar.
- TokenAuditTool: Exposes summary and trend queries over token usage records. It groups data by client type or silicon being and supports time ranges (today, week, month, year).
- CuratorTool: Enables listing beings, creating new beings with soul content, viewing custom code, and resetting a being to default implementation. It integrates with storage and file managers to persist and retrieve sensitive artifacts securely.

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Architecture Overview
The tools interact with core services and shared infrastructure:
- PermissionTool calls into PermissionManager and GlobalACL to evaluate permissions and manage rules.
- CalendarTool constructs a registry of CalendarBase-derived calendars and performs conversions via their FromDateTime/Parse/Format methods.
- TokenAuditTool queries TokenUsageAuditManager for aggregated summaries and time-series trends.
- CuratorTool orchestrates creation, inspection, and reset operations using storage and file managers.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PermTool as "PermissionTool"
participant PermMgr as "PermissionManager"
participant ACL as "GlobalACL"
participant Cache as "UserFrequencyCache"
Caller->>PermTool : Execute(action=query_permission, params)
PermTool->>PermMgr : EvaluatePermission(callerId, permType, resource)
PermMgr->>Cache : Query(permType, resource)
alt Cached decision exists
Cache-->>PermMgr : PermissionResult
PermMgr-->>PermTool : PermissionResult
else No cache
PermMgr->>PermMgr : Check callback (if any)
alt Callback returns Allowed/Denied
PermMgr-->>PermTool : PermissionResult
else AskUser or no callback
alt IsCurator
PermMgr-->>PermTool : AskUser
else Non-curator
PermMgr->>ACL : Query(permType, resource)
ACL-->>PermMgr : PermissionResult?
PermMgr-->>PermTool : PermissionResult
end
end
end
PermTool-->>Caller : ToolResult with status message
```

**Diagram sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

## Detailed Component Analysis

### PermissionTool Analysis
PermissionTool exposes two primary actions:
- query_permission: Evaluates permission for a specific resource and permission type, returning Allowed, Denied, or AskUser along with context such as frequency cache state and curator status.
- manage_acl: Adds, removes, or lists global ACL rules that apply to non-curators when no explicit decision is found.

Key behaviors:
- Resolves filesystem paths to absolute form before evaluation.
- Maps string-based permission types to PermissionType enum values.
- Uses ServiceLocator to access PermissionManager and GlobalACL.
- Returns clear guidance messages for AI consumers.

```mermaid
flowchart TD
Start(["Execute(query_permission)"]) --> Validate["Validate parameters<br/>action, permission_type, resource"]
Validate --> ParseTypes["Map string to PermissionType"]
ParseTypes --> ResolvePath{"Filesystem?"}
ResolvePath --> |Yes| AbsPath["Resolve absolute path"]
ResolvePath --> |No| KeepPath["Keep original resource"]
AbsPath --> Eval["PermissionManager.EvaluatePermission(...)"]
KeepPath --> Eval
Eval --> Result{"Result"}
Result --> |Allowed| ReturnAllow["Return ALLOWED + guidance"]
Result --> |Denied| ReturnDeny["Return DENIED + guidance"]
Result --> |AskUser| ReturnAsk["Return ASK_USER + guidance"]
```

**Diagram sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)

#### Security Best Practices for Permissions
- Prefer deny-by-default policies; explicitly allow only necessary resources.
- Use prefix-based ACL rules to scope access (e.g., per-domain or per-directory).
- Leverage frequency cache judiciously to reduce repeated prompts while maintaining safety.
- For curators, ensure an ask handler is configured to avoid silent denials.
- Regularly review ACL rules and remove obsolete entries.

### CalendarTool Analysis
CalendarTool supports multiple calendar systems through a registry built from CalendarBase-derived implementations. Supported calendars include Gregorian, Buddhist, Juche, Republic of China, Chula Sakarat, Julian, Khmer, Zoroastrian, French Republican, Coptic, Ethiopian, Islamic, Hebrew, Persian, Indian, Saka, Vikram Samvat, Javanese, Mongolian, Tibetan, Mayan, Cherokee, Inuit, Roman, Chinese Lunar, Vietnamese, Japanese, Sexagenary, Yi, Dai, and Dehong Dai.

Actions:
- now: Current date/time in selected calendar
- format: Localize/format a given date
- add_days: Add or subtract days
- diff: Difference between two dates
- list_calendars: List all available calendars and their components
- get_components: Show component definitions for a calendar
- get_now_components: Break down current date/time into components
- convert: Convert a date from one calendar to another

Conversion example workflow:
- Provide source calendar, target calendar, and a date string
- The tool resolves the date using the source calendar’s parser or ISO formats
- Converts via FromDateTime on both calendars and returns localized and formatted outputs

```mermaid
sequenceDiagram
participant User as "User"
participant CalTool as "CalendarTool"
participant Reg as "CalendarRegistry"
participant Src as "Source Calendar"
participant Dst as "Target Calendar"
User->>CalTool : action=convert, calendar=src, calendar2=dst, date=...
CalTool->>Reg : BuildCalendarRegistry()
CalTool->>Src : Parse(date) or FromDateTime(parsed)
CalTool->>Dst : FromDateTime(same DateTime)
CalTool-->>User : Source localized+ISO, Target localized+ISO
```

**Diagram sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)

### TokenAuditTool Analysis
TokenAuditTool provides:
- summary: Aggregated statistics grouped by AI client type and silicon being
- trend: Time-series data points grouped by hour/day/month depending on time range

Time ranges:
- today: 24 hourly data points
- week: 168 hourly data points (aggregated from monthly records)
- month: daily data points
- year: monthly data points

Data model:
- TokenUsageRecord stores per-request token counts and metadata
- TokenUsageAuditManager persists and queries records using ITimeStorage
- TokenUsageQuery defines filters and grouping options

```mermaid
classDiagram
class TokenAuditTool {
+Execute(parameters) ToolResult
-ExecuteSummary(params) ToolResult
-ExecuteTrend(params) ToolResult
}
class TokenUsageAuditManager {
+Record(record) void
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
}
class TokenUsageRecord {
+Id Guid
+Timestamp IncompleteDate
+BeingId Guid
+AIClientType string
+PromptTokens int
+CompletionTokens int
+TotalTokens int
+SessionId Guid
+Success bool
}
class TokenUsageQuery {
+Range IncompleteDate
+BeingId Guid?
+AIClientType string?
+GroupByAIClientType bool
+GroupByBeingId bool
}
TokenAuditTool --> TokenUsageAuditManager : "queries"
TokenUsageAuditManager --> TokenUsageRecord : "persists/returns"
TokenAuditTool --> TokenUsageQuery : "builds"
```

**Diagram sources**
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)

**Section sources**
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)

### CuratorTool Analysis
CuratorTool enables administrative operations:
- list_beings: Lists all registered beings with status indicators
- create_being: Creates a new being with name and soul content, persists soul, registers the being
- get_code: Retrieves encrypted custom code for a being and decrypts it for display (with truncation for large files)
- reset: Deletes custom code and replaces the being with its default implementation

Operational notes:
- Creation writes soul content to the being’s storage and updates SoulContent property
- Reset deletes custom code and triggers replacement with default implementation
- Memory events can be recorded for the caller after certain actions

```mermaid
sequenceDiagram
participant Admin as "Curator"
participant CuratorTool as "CuratorTool"
participant BeingMgr as "SiliconBeingManager"
participant Storage as "IStorage"
participant CodeMgr as "BeingCodeFileManager"
participant SoulMgr as "SoulFileManager"
Admin->>CuratorTool : action=create_being, name, soul
CuratorTool->>BeingMgr : CreateBeing(id, name)
CuratorTool->>Storage : Get being storage
CuratorTool->>SoulMgr : SaveSoul(storage, soul)
CuratorTool->>BeingMgr : RegisterBeing(newBeing)
CuratorTool-->>Admin : Success with ID and name
Admin->>CuratorTool : action=get_code, being_id
CuratorTool->>BeingMgr : GetBeing(being_id)
CuratorTool->>CodeMgr : LoadCode(storage)
CuratorTool->>CodeMgr : DecryptToString(code, being_id)
CuratorTool-->>Admin : Custom code (truncated if large)
Admin->>CuratorTool : action=reset, being_id
CuratorTool->>CodeMgr : DeleteCode(storage)
CuratorTool->>BeingMgr : ReplaceWithDefault(being_id)
CuratorTool-->>Admin : Reset success
```

**Diagram sources**
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

**Section sources**
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Dependency Analysis
The following diagram shows how tools depend on core services and models:

```mermaid
graph LR
PT["PermissionTool"] --> PM["PermissionManager"]
PT --> GA["GlobalACL"]
PT --> PType["PermissionType"]
PT --> PRes["PermissionResult"]
CT["CalendarTool"] --> CB["CalendarBase"]
CT --> GC["GregorianCalendar"]
CT --> CLC["ChineseLunarCalendar"]
TA["TokenAuditTool"] --> TAM["TokenUsageAuditManager"]
TA --> TQ["TokenUsageQuery"]
TAM --> TRec["TokenUsageRecord"]
CU["CuratorTool"] --> PM
```

**Diagram sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Performance Considerations
- Permission evaluation: Frequency cache reduces repeated prompts and network/file checks. Ensure appropriate expiration settings to balance responsiveness and accuracy.
- ACL rule matching: Prefix matching is O(n) over rules; keep rule sets concise and ordered by specificity.
- Calendar conversions: Registry construction is lightweight; prefer reusing instances. Avoid excessive parsing by normalizing inputs to ISO where possible.
- Token audit queries: Grouping and aggregation occur in memory; for large datasets, consider filtering by time range and identifiers to limit result sizes.

## Troubleshooting Guide
- PermissionTool errors:
  - Missing parameters: Ensure action, permission_type, and resource are provided for query_permission; acl_action and related fields for manage_acl.
  - Unknown permission type or ACL result: Verify enum values map correctly to PermissionType and PermissionResult.
  - Global ACL not available: Confirm ServiceLocator provides GlobalACL instance.
- CalendarTool errors:
  - Unknown calendar: Use list_calendars to verify IDs.
  - Invalid date format: Provide ISO strings or calendar-native formats; check parse fallback behavior.
  - Missing calendar2 for convert: Supply both source and target calendars.
- TokenAuditTool errors:
  - Audit service unavailable: Ensure TokenUsageAuditManager is registered and ITimeStorage is configured.
  - Unexpected empty results: Verify time range and filters; confirm records exist for the specified period.
- CuratorTool errors:
  - Missing being_id/name/soul: Validate required parameters per action.
  - Storage not available: Ensure being storage is initialized before saving/loading artifacts.
  - Code decryption failure: Verify being identity used for decryption matches stored encryption key material.

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Conclusion
These tools provide robust capabilities for security control, internationalized calendar operations, token usage auditing, and administrative management. By adhering to the documented workflows and best practices, operators can maintain secure, auditable, and culturally aware systems.