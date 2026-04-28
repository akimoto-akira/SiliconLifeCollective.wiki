# System Management Views

<cite>
**Referenced Files in This Document**
- [PermissionView.cs](file://src/SiliconLife.Default/Web/Views/PermissionView.cs)
- [ConfigView.cs](file://src/SiliconLife.Default/Web/Views/ConfigView.cs)
- [LogView.cs](file://src/SiliconLife.Default/Web/Views/LogView.cs)
- [AuditView.cs](file://src/SiliconLife.Default/Web/Views/AuditView.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [LogViewModel.cs](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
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
This document provides comprehensive documentation for the system management views that enable administrative controls and monitoring. It covers four primary administrative interfaces:
- PermissionView for access control management via customizable permission callbacks per silicon being
- ConfigView for system configuration with dynamic rendering of typed configuration items and AI client-specific settings
- LogView for system logging with filtering, pagination, and exception inspection
- AuditView for usage tracking and token consumption analytics with trend visualization and export capabilities

Additionally, it documents the administrative interfaces, permission workflows, configuration management, audit logging integration, security considerations, role-based access patterns, and system maintenance workflows. Practical examples illustrate permission management, configuration changes, and system diagnostics.

## Project Structure
The system management views are implemented as server-rendered HTML pages with embedded JavaScript/CSS for interactivity. Each view is paired with a strongly-typed ViewModel and backed by a controller that handles HTTP requests and interacts with core services such as configuration, logging, auditing, and permission management.

```mermaid
graph TB
subgraph "Web Layer"
PV["PermissionView<br/>Render permission callback editor"]
CV["ConfigView<br/>Render configuration groups"]
LV["LogView<br/>Render logs with filters"]
AV["AuditView<br/>Render audit charts and stats"]
end
subgraph "Models"
PM["PermissionViewModel"]
CM["ConfigViewModel"]
LM["LogViewModel"]
AM["AuditViewModel"]
end
subgraph "Controllers"
PC["PermissionController<br/>Index, GetList, Save"]
CC["ConfigController<br/>Index, Save, GetAIConfigOptions"]
LC["LogController<br/>Index, GetList, GetBeings, GetLevels"]
AC["AuditController<br/>Index, GetSummary, GetTrend, Export"]
end
subgraph "Core Services"
CFG["Config Instance"]
LOG["LogManager"]
AUD["TokenUsageAudit"]
SEC["PermissionManager / GlobalACL"]
DYN["DynamicBeingLoader"]
end
PV --> PM
CV --> CM
LV --> LM
AV --> AM
PM --> PC
CM --> CC
LM --> LC
AM --> AC
PC --> SEC
PC --> DYN
CC --> CFG
LC --> LOG
AC --> AUD
```

**Diagram sources**
- [PermissionView.cs:18-26](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L18-L26)
- [ConfigView.cs:18-26](file://src/SiliconLife.Default/Web/Views/ConfigView.cs#L18-L26)
- [LogView.cs:18-26](file://src/SiliconLife.Default/Web/Views/LogView.cs#L18-L26)
- [AuditView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L26)
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)
- [LogController.cs:18-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L48)
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)

**Section sources**
- [PermissionView.cs:18-26](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L18-L26)
- [ConfigView.cs:18-26](file://src/SiliconLife.Default/Web/Views/ConfigView.cs#L18-L26)
- [LogView.cs:18-26](file://src/SiliconLife.Default/Web/Views/LogView.cs#L18-L26)
- [AuditView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L26)

## Core Components
- PermissionView: Renders a code editor widget for managing a silicon being's permission callback, including loading, editing, compiling, and applying custom policies.
- ConfigView: Renders configuration groups and items, supports inline editing for various types (string, number, boolean, directory, datetime, timespan, enum, dictionary), and integrates AI client configuration.
- LogView: Renders paginated log entries with filtering by level, time range, and silicon being, plus expandable exception details.
- AuditView: Renders usage statistics, time-range selection, and interactive SVG charts for token usage trends, with export capability.

**Section sources**
- [PermissionView.cs:18-176](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L18-L176)
- [ConfigView.cs:18-931](file://src/SiliconLife.Default/Web/Views/ConfigView.cs#L18-L931)
- [LogView.cs:18-384](file://src/SiliconLife.Default/Web/Views/LogView.cs#L18-L384)
- [AuditView.cs:18-487](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L487)

## Architecture Overview
The administrative interfaces follow a layered architecture:
- Views: Server-side rendering with embedded client-side scripts for interactivity.
- Models: Strongly-typed view models carrying UI data and localization.
- Controllers: HTTP endpoint handlers that orchestrate service interactions and render HTML or JSON responses.
- Core Services: Configuration, logging, auditing, permission management, and dynamic compilation loaders.

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant PC as "PermissionController"
participant DYN as "DynamicBeingLoader"
participant SEC as "PermissionManager"
participant BEING as "SiliconBeingManager"
Admin->>PC : GET /permissions?beingId={guid}
PC->>SEC : GetPermissionManager(beingId)
PC->>DYN : GetPermissionCallbackSourceCode(beingId)
PC-->>Admin : HTML with PermissionView
Admin->>PC : POST /api/permissions/save?beingId={guid}
PC->>DYN : CompilePermissionCallback(code)
PC->>DYN : SavePermissionCallback(beingId, code)
PC->>BEING : ReplacePermissionCallback(beingId, type)
PC-->>Admin : JSON {success,message}
```

**Diagram sources**
- [PermissionController.cs:28-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L28-L98)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionView.cs:20-26](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L20-L26)

**Section sources**
- [PermissionController.cs:28-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L28-L98)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

## Detailed Component Analysis

### PermissionView and Permission Management Workflow
PermissionView renders a code editor for a silicon being’s permission callback. The workflow includes:
- Validation of the silicon being identifier and existence
- Loading current callback code or generating a default template
- Saving and validating custom code via compilation and security scanning
- Applying the compiled callback to the running silicon being

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant PC as "PermissionController"
participant DYN as "DynamicBeingLoader"
participant SEC as "PermissionManager"
participant BEING as "SiliconBeingManager"
Admin->>PC : GET /permissions?beingId={guid}
PC->>PC : Validate beingId and existence
PC->>DYN : GetPermissionCallbackSourceCode(beingId)
PC-->>Admin : Render PermissionView with code
Admin->>PC : POST /api/permissions/save?beingId={guid}
PC->>DYN : CompilePermissionCallback(code)
alt Compilation fails
PC-->>Admin : JSON {success : false,error,details}
else Compilation succeeds
PC->>DYN : SavePermissionCallback(beingId, code)
PC->>BEING : ReplacePermissionCallback(beingId, type)
PC-->>Admin : JSON {success : true,message}
end
```

Practical examples:
- Creating a new permission callback for a silicon being by navigating to the permission page with the being identifier and saving custom logic.
- Removing a custom callback by sending an empty code payload; the system deletes the custom file and resets the callback.

Administrative security considerations:
- Code compilation is performed before persistence to prevent unsafe code execution.
- Security scanning occurs during save to ensure safe content.
- PermissionManager applies the compiled type to the running silicon being.

**Diagram sources**
- [PermissionController.cs:45-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L98)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionView.cs:20-26](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L20-L26)

**Section sources**
- [PermissionView.cs:18-176](file://src/SiliconLife.Default/Web/Views/PermissionView.cs#L18-L176)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L20-L847)
- [PermissionController.cs:28-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L28-L98)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

### ConfigView and Configuration Management
ConfigView dynamically renders configuration groups and items based on attributes applied to configuration properties. It supports:
- Inline editing for multiple types (string, int, long, double, bool, guid, timespan, datetime, directory, enum, dictionary)
- AI client-specific configuration items with dynamic dropdowns
- Real-time validation and conversion of values
- Filtering dependent items based on selected AI client type

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant CC as "ConfigController"
participant CFG as "Config Instance"
participant LOC as "LocalizationManager"
Admin->>CC : GET /config
CC->>CC : GetConfigGroups()
CC->>LOC : Get localized names/descriptions
CC-->>Admin : Render ConfigView with groups/items
Admin->>CC : POST /config/save {key,value}
CC->>CFG : SetValue(property,value)
alt AIConfig item
CC->>CFG : Update AIConfig dictionary
end
CC->>CFG : SaveConfig()
CC-->>Admin : JSON {success}
```

Practical examples:
- Changing the active AI client type updates dependent configuration items and filters dictionary keys accordingly.
- Editing a dictionary configuration (e.g., AIConfig) validates JSON and filters unsupported keys for the selected AI client.

Integration with configuration management:
- Uses reflection to discover properties decorated with configuration attributes.
- Supports enums with localized display names and dependent configuration items.

**Diagram sources**
- [ConfigController.cs:50-63](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L50-L63)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigView.cs:28-160](file://src/SiliconLife.Default/Web/Views/ConfigView.cs#L28-L160)

**Section sources**
- [ConfigView.cs:18-931](file://src/SiliconLife.Default/Web/Views/ConfigView.cs#L18-L931)
- [ConfigViewModel.cs:16-65](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L65)
- [ConfigController.cs:33-63](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L33-L63)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

### LogView and System Monitoring
LogView enables administrators to monitor system logs with:
- Filtering by time range, level, and silicon being (including system-only mode)
- Pagination with next/previous navigation
- Expandable exception details for detailed diagnostics

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant LC as "LogController"
participant LOG as "LogManager"
Admin->>LC : GET /logs
LC-->>Admin : Render LogView
Admin->>LC : GET /api/logs/list?page=&level=&beingId=&startDate=&endDate=
LC->>LOG : ReadLogs(startTime,endTime,beingId,systemOnly,levelFilter,maxCount=0)
LC-->>Admin : JSON {logs,page,total,totalPages}
Admin->>LC : GET /api/logs/beings
LC-->>Admin : JSON [{id,displayName},...]
Admin->>LC : GET /api/logs/levels
LC-->>Admin : JSON [{value,displayName},...]
```

Practical examples:
- Narrowing logs to a specific silicon being or system scope for targeted troubleshooting.
- Using time range filters to isolate incidents during specific periods.

**Diagram sources**
- [LogController.cs:50-57](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L50-L57)
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
- [LogView.cs:28-70](file://src/SiliconLife.Default/Web/Views/LogView.cs#L28-L70)

**Section sources**
- [LogView.cs:18-384](file://src/SiliconLife.Default/Web/Views/LogView.cs#L18-L384)
- [LogViewModel.cs:16-36](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L36)
- [LogController.cs:31-57](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L31-L57)
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)

### AuditView and Usage Tracking
AuditView provides administrative insights into token usage and request patterns:
- Summary statistics aggregated by client type and silicon being
- Interactive time-range selection (today, week, month, year)
- Trend visualization with tooltips and crosshair interaction
- CSV export of audit records for external analysis

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant AC as "AuditController"
participant AUD as "TokenUsageAudit"
participant BEING as "SiliconBeingManager"
Admin->>AC : GET /audit
AC-->>Admin : Render AuditView
Admin->>AC : GET /api/audit/summary?timeRange=&clientType=&beingId=
AC->>AUD : QuerySummary(TokenUsageQuery)
AC->>BEING : Build being name map
AC-->>Admin : JSON {requestCount,totalPromptTokens,...,byClient,byBeing}
Admin->>AC : GET /api/audit/trend?timeRange=&clientType=&beingId=
AC->>AUD : QueryRecords(TokenUsageQuery)
AC->>AC : GroupBy(timeRange)
AC-->>Admin : JSON {points,beings}
Admin->>AC : GET /api/audit/export?timeRange=&clientType=&beingId=
AC->>AUD : QueryRecords(TokenUsageQuery)
AC-->>Admin : CSV download
```

Practical examples:
- Comparing token usage across AI clients or silicon beings over time.
- Exporting audit data for compliance reporting or capacity planning.

**Diagram sources**
- [AuditController.cs:51-58](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L51-L58)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [AuditView.cs:28-89](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L28-L89)

**Section sources**
- [AuditView.cs:18-487](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L487)
- [AuditViewModel.cs:14-27](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L27)
- [AuditController.cs:32-58](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L32-L58)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)

### SystemToolView (Administrative Operations)
While the SystemToolView file was not found in the repository, administrative operations are exposed through the SystemTool abstraction in the common library. These tools integrate with the web controllers to provide system-level maintenance capabilities such as diagnostics, cleanup, and health checks.

```mermaid
flowchart TD
Start(["Admin Action"]) --> ChooseTool["Select System Tool"]
ChooseTool --> ExecTool["Execute Tool via SystemTool"]
ExecTool --> LogResult["Log Tool Execution"]
LogResult --> End(["Feedback to Admin"])
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

## Dependency Analysis
The administrative views depend on:
- Controllers for request routing and service orchestration
- Core services for configuration, logging, auditing, and permission management
- Dynamic compilation and security scanning for permission callback updates
- Localization for UI text and enumerations

```mermaid
graph TB
PV["PermissionView"] --> PC["PermissionController"]
CV["ConfigView"] --> CC["ConfigController"]
LV["LogView"] --> LC["LogController"]
AV["AuditView"] --> AC["AuditController"]
PC --> SEC["PermissionManager / GlobalACL"]
PC --> DYN["DynamicBeingLoader"]
CC --> CFG["Config Instance"]
LC --> LOG["LogManager"]
AC --> AUD["TokenUsageAudit"]
```

**Diagram sources**
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)
- [LogController.cs:18-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L48)
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)

**Section sources**
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)
- [LogController.cs:18-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L48)
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)

## Performance Considerations
- Pagination in LogView prevents loading excessive log entries at once; tune page size for large datasets.
- Audit trend grouping aggregates records efficiently by time windows; choose appropriate time ranges to balance granularity and performance.
- Permission callback compilation and security scanning occur server-side; avoid frequent saves during peak operations.
- ConfigView renders configuration groups dynamically; minimize unnecessary re-renders by batching edits.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission callback save failures: Review compilation errors returned in the JSON response; fix syntax or policy logic and retry.
- Invalid silicon being identifier: Ensure the beingId parameter is present and valid when accessing the permission page.
- Configuration save errors: Verify data types match the expected property types; check localization messages for conversion errors.
- Log filters returning empty results: Adjust time range or filter criteria; confirm the selected silicon being or system scope.
- Audit export empty: Confirm the selected time range and filters; ensure audit records exist for the period.

**Section sources**
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)

## Conclusion
The system management views provide a robust administrative toolkit for controlling access, configuring the system, monitoring logs, and tracking usage. They integrate tightly with core services to ensure secure, validated, and observable operations. Administrators can manage permission callbacks per silicon being, adjust system configurations with dynamic UI support, diagnose issues through filtered logging, and analyze usage trends with interactive charts and exports.

[No sources needed since this section summarizes without analyzing specific files]