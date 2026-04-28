# Utility Tools

<cite>
**Referenced Files in This Document**
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [HelpTool.cs](file://src/SiliconLife.Default/Tools/HelpTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [HelpTopics.cs](file://src/SiliconLife.Default/Help/HelpTopics.cs)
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
This document describes three utility tools that support system administration and maintenance:
- ConfigTool: Reads configuration values across groups and fields, with schema-driven parameter validation.
- LogTool: Queries operation logs, tool call history, conversations, exports logs, and retrieves system information.
- HelpTool: Lists, searches, and retrieves contextual help documentation for system features.

It specifies parameter formats, access patterns, output structures, permission requirements, validation rules, and performance implications. It also outlines usage patterns for administrators and automation.

## Project Structure
The tools are implemented as ITool instances managed by ToolManager. They integrate with configuration, logging, and help systems.

```mermaid
graph TB
subgraph "Core"
IT["ITool"]
TM["ToolManager"]
TR["ToolResult"]
TD["ToolDefinition"]
CFG["Config"]
CDB["ConfigDataBase"]
CG["ConfigGroupAttribute"]
CI["ConfigIgnoreAttribute"]
LOG["ILogger"]
end
subgraph "Common"
CT["ConfigTool"]
LT["LogTool"]
end
subgraph "Default"
HT["HelpTool"]
HTT["HelpTopics"]
end
IT --> CT
IT --> LT
IT --> HT
TM --> CT
TM --> LT
TM --> HT
CT --> CFG
CT --> CDB
CT --> CG
CT --> CI
LT --> LOG
HT --> HTT
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-35](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L35)
- [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
- [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [ConfigTool.cs:26-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L98)
- [LogTool.cs:26-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L140)
- [HelpTool.cs:15-89](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L89)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [ConfigTool.cs:26-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L98)
- [LogTool.cs:26-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L140)
- [HelpTool.cs:15-89](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L89)

## Core Components
- ConfigTool: Curator-only tool to read configuration values by group, field, or all. It respects configuration grouping and ignores attributes and performs schema-driven validation.
- LogTool: Tool to query operation logs, tool call logs, conversations, export logs, and system info. It supports filters, time ranges, and multiple output formats.
- HelpTool: Tool to list, search, and fetch help topics by ID, driven by localized help content.

Access patterns:
- All tools implement ITool and are registered via ToolManager.
- ToolManager scans assemblies for ITool implementations and applies SiliconManagerOnly filtering for non-curator beings.
- Execution returns ToolResult with Success flag and Message/Data.

Output structures:
- ToolResult.Success indicates success/failure.
- ToolResult.Message carries human-readable output; Data can carry structured results when applicable.

**Section sources**
- [ConfigTool.cs:26-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L204)
- [LogTool.cs:26-600](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L600)
- [HelpTool.cs:15-173](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L173)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L214)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Architecture Overview
The tools follow a consistent execution model: ToolManager receives a tool name and parameters, validates and converts parameters, executes the tool, records execution to memory, and returns a ToolResult.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Sys as "System Services"
Caller->>TM : ExecuteTool(name, parameters, being?)
TM->>TM : ConvertParameters()
TM->>Tool : Execute(callerId, convertedParams)
Tool->>Sys : Access Config/Logs/Help
Sys-->>Tool : Data
Tool-->>TM : ToolResult
TM->>TM : RecordToolExecutionToMemory()
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ITool.cs:45-51](file://src/SiliconLife.Core/Tools/ITool.cs#L45-L51)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Detailed Component Analysis

### ConfigTool
Purpose:
- Read configuration values for administrators (curator-only).
- Actions: get_all, get_group, get_field, get_enum_values.

Parameters (JSON Schema):
- action: string, required, one of ["get_all","get_group","get_field"]
- group: string, optional (for get_group)
- field: string, optional (for get_field)
- enum_field: string, optional (for get_enum_values)

Validation rules:
- Requires action.
- get_group requires group.
- get_field requires field and skips properties marked with ConfigIgnore.
- get_enum_values requires enum_field and validates it is an enum type.

Access pattern:
- Curator-only via SiliconManagerOnly attribute.
- Reads Config.Instance.Data and reflects over properties grouped by ConfigGroupAttribute.

Output:
- Human-readable configuration dump with group headers and field comments.

Examples:
- Get all: action=get_all
- Get group: action=get_group, group="Basic"
- Get field: action=get_field, field="DataDirectory"
- Get enum values: action=get_enum_values, enum_field="LogLevel"

Performance:
- Reflection-based property enumeration; minimal overhead for typical config sizes.

**Section sources**
- [ConfigTool.cs:26-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L204)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-35](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L35)
- [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
- [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

### LogTool
Purpose:
- Query and export operational logs, tool call history, conversations, and system info.

Parameters (JSON Schema):
- action: string, required, one of ["query_operations","query_tool_calls","query_conversations","export","get_system_info"]
- since/until: string (ISO 8601) for time filtering (query_operations)
- action_filter: string (query_operations)
- max_count: integer (default 50)
- tool_name: string (query_tool_calls)
- success_only: boolean (query_tool_calls)
- other_id/my_id: string (GUID) for conversations
- keyword: string (query_conversations)
- format: string, enum ["json","text"] (export)
- time_range: object with "since"/"until" (export)
- include_details: boolean (get_system_info)

Validation rules:
- Requires action.
- export requires format and optionally time_range.
- get_system_info optionally includes details.

Access pattern:
- Uses ServiceLocator to access AuditLogger, LogManager, ChatSystem, and BeingManager.
- Filters logs by callerId and optional filters.

Output:
- Formatted text for operations, tool calls, and conversations.
- JSON or text export payload for export action.
- System info summary with IDs and settings.

Examples:
- Query operations: action=query_operations, since="2026-01-01T00:00:00Z", until="2026-01-02T00:00:00Z", max_count=100
- Query tool calls: action=query_tool_calls, tool_name="config", success_only=true, max_count=50
- Query conversations: action=query_conversations, other_id="...", keyword="..."
- Export: action=export, format="json", time_range={"since":"...","until":"..."}
- System info: action=get_system_info, include_details=true

Performance:
- Export pulls up to 100 items per log type; adjust max_count/time_range to limit cost.
- Time filtering is applied after fetching logs; consider narrowing time_range.

**Section sources**
- [LogTool.cs:26-600](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L600)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)

### HelpTool
Purpose:
- Search and retrieve help documentation for AI-assisted contextual help.

Parameters (JSON Schema):
- action: string, required, one of ["list","search","get"]
- query: string, optional (topic ID for get, keywords for search)

Validation rules:
- Requires action.
- search/get require query.

Access pattern:
- Resolves current language from Config.Instance.Data.
- Uses HelpTopics to list/search and HelpLocalizationFactory to fetch localized content.

Output:
- Plain-text lists of topics, search results, or full document content.

Examples:
- List topics: action=list
- Search: action=search, query="permission management"
- Get document: action=get, query="getting-started"

**Section sources**
- [HelpTool.cs:15-173](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L173)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)

### Tool Execution Flow
```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Mem as "SiliconBeing.Memory"
AI->>TM : GetToolDefinitions()
TM-->>AI : List of ToolDefinition
AI->>TM : ExecuteTool("config", params, being)
TM->>Tool : Execute(callerId, params)
Tool-->>TM : ToolResult
TM->>Mem : RecordToolExecutionToMemory()
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Dependency Analysis
- ToolManager depends on ITool implementations and uses reflection to scan assemblies, respecting SiliconManagerOnly filtering.
- ConfigTool depends on Config and ConfigDataBase for reading configuration values and on attributes for grouping and visibility.
- LogTool depends on ServiceLocator to access audit logs, tool logs, and chat messages.
- HelpTool depends on HelpTopics and localization factories.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
IT --> CT["ConfigTool"]
IT --> LT["LogTool"]
IT --> HT["HelpTool"]
CT --> CFG["Config"]
CT --> CDB["ConfigDataBase"]
CT --> CG["ConfigGroupAttribute"]
CT --> CI["ConfigIgnoreAttribute"]
LT --> LOG["ILogger"]
HT --> HTT["HelpTopics"]
```

**Diagram sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [ConfigTool.cs:26-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L98)
- [LogTool.cs:26-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L140)
- [HelpTool.cs:15-89](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L89)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-35](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L35)
- [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
- [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)

**Section sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [ConfigTool.cs:26-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L98)
- [LogTool.cs:26-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L140)
- [HelpTool.cs:15-89](file://src/SiliconLife.Default/Tools/HelpTool.cs#L15-L89)

## Performance Considerations
- ConfigTool: Reflection over properties; negligible for typical config sizes.
- LogTool: Export operations pull bounded samples (e.g., up to 100 per log type). Narrow time ranges and counts to reduce load.
- ToolManager parameter conversion: Handles JsonElement to native types recursively; keep parameter objects concise.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool name and that ToolManager scanned the correct assembly.
- Parameter validation failures: Ensure required fields are present according to each tool’s JSON Schema.
- Curator-only access denied: ConfigTool requires SiliconManagerOnly access.
- Missing system services: LogTool depends on AuditLogger, LogManager, ChatSystem, and BeingManager; absence yields explicit errors.
- Configuration not initialized: ConfigTool checks Config.Instance.Data availability.

**Section sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ConfigTool.cs:79-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L79-L98)
- [LogTool.cs:122-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L122-L140)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

## Conclusion
These tools provide a unified, schema-driven interface for configuration inspection, log auditing, and contextual help retrieval. Administrators can leverage ConfigTool and LogTool for maintenance tasks, while HelpTool improves discoverability. ToolManager ensures consistent execution, validation, and memory recording for traceability.

[No sources needed since this section summarizes without analyzing specific files]