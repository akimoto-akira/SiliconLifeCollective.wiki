# Core Tools

<cite>
**Referenced Files in This Document**
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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
This document provides comprehensive documentation for the foundational system tools used by Silicon Life agents: SystemTool, LogTool, MemoryTool, and ConfigTool. It explains their responsibilities, parameter schemas, return formats, permission requirements, and practical usage patterns. These tools expose essential system capabilities such as OS information retrieval, logging and auditing, agent memory management, and configuration inspection, enabling agents to operate safely and effectively within a controlled environment.

## Project Structure
The core tools are implemented under the Common layer and rely on interfaces and attributes defined in the Core layer. The following diagram shows how these tools relate to shared tooling primitives and runtime services.

```mermaid
graph TB
subgraph "Common Tools"
ST["SystemTool"]
LT["LogTool"]
MT["MemoryTool"]
CT["ConfigTool"]
end
subgraph "Core Primitives"
ITool["ITool"]
TR["ToolResult"]
TAA["ToolActionAttribute"]
TSA["ToolScenarioAttribute"]
SMOA["SiliconManagerOnlyAttribute"]
end
subgraph "Runtime Services"
CLE["CommandLineExecutor"]
SBB["SiliconBeingBase"]
end
ST --> ITool
LT --> ITool
MT --> ITool
CT --> ITool
ST --> TAA
ST --> TSA
LT --> TAA
LT --> TSA
MT --> TAA
MT --> TSA
CT --> TAA
CT --> TSA
CT --> SMOA
ST --> CLE
MT --> SBB
```

**Diagram sources**
- [SystemTool.cs:20-38](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L38)
- [LogTool.cs:22-36](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L36)
- [MemoryTool.cs:20-37](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L37)
- [ConfigTool.cs:22-38](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L38)
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolResult.cs:14-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L14-L58)
- [ToolActionAttribute.cs:14-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L14-L48)
- [ToolScenarioAttribute.cs:14-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L14-L37)
- [SiliconManagerOnlyAttribute.cs:14-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L14-L23)
- [CommandLineExecutor.cs:14-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L14-L161)
- [SiliconBeingBase.cs:54-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L157)

**Section sources**
- [SystemTool.cs:20-38](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L38)
- [LogTool.cs:22-36](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L36)
- [MemoryTool.cs:20-37](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L37)
- [ConfigTool.cs:22-38](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L38)
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolResult.cs:14-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L14-L58)
- [ToolActionAttribute.cs:14-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L14-L48)
- [ToolScenarioAttribute.cs:14-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L14-L37)
- [SiliconManagerOnlyAttribute.cs:14-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L14-L23)
- [CommandLineExecutor.cs:14-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L14-L161)
- [SiliconBeingBase.cs:54-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L157)

## Core Components
- SystemTool: Provides OS-level information and operations (process listing, process search, environment variables, system info, resource usage). Uses a command-line executor for cross-platform commands and implements wildcard-based process name matching.
- LogTool: Enables querying operation logs, tool call history, conversation history, exporting logs, and retrieving basic system information. Integrates with audit logger, log manager, and chat system via service locators.
- MemoryTool: Manages per-being memory entries (add, recent, query by time range, stats). Relies on the being’s Memory subsystem and localized messages.
- ConfigTool: Reads current runtime configuration fields and groups. Restricted to the Silicon Curator via an attribute-based guard. Supports enumerating enum values for configuration fields.

All tools implement a common interface and return standardized results.

**Section sources**
- [SystemTool.cs:20-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L99)
- [LogTool.cs:22-142](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L142)
- [MemoryTool.cs:20-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L134)
- [ConfigTool.cs:22-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L100)
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolResult.cs:14-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L14-L58)

## Architecture Overview
The tools follow a consistent pattern:
- Tool declaration via attributes defines allowed actions and scenarios.
- Parameter schema is provided as JSON Schema-like dictionaries for AI function calling.
- Execution routes to action-specific handlers that interact with runtime services.
- Results are returned using a unified result type.

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant Tool as "ITool.Execute"
participant Service as "Runtime Services"
participant Result as "ToolResult"
Agent->>Tool : Execute(callerId, parameters)
Tool->>Tool : Validate 'action' and required params
alt Action requires external access
Tool->>Service : Query logs / config / system info / memory
Service-->>Tool : Data or error
else Action uses local APIs
Tool->>Tool : Process locally
end
Tool-->>Agent : ToolResult{Success, Message, Data}
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### SystemTool
Purpose:
- Provide OS-level insights and safe command execution for process and environment queries.
- Support cross-platform differences through conditional logic and platform-specific APIs.

Key Actions:
- list_processes: List running processes with optional limit.
- find_process: Search processes by name pattern supporting '?' and '*' wildcards.
- get_env: Retrieve a specific environment variable.
- get_env_all: Retrieve all environment variables (limited output).
- system_info: Return OS, machine, .NET runtime, processor count, working directory, and bitness.
- resource_usage: Report CPU and memory usage (platform-specific implementations).

Parameter Schema:
- Required: action
- Optional:
  - variable (string): For get_env
  - pattern (string): For find_process; supports '?' and '*'
  - limit (integer): For list_processes; -1 or omitted returns all

Return Value Format:
- Successful: Human-readable text summary (e.g., process listings, env outputs, system info, resource metrics).
- Failed: Error message string indicating missing parameters or failures.

Permission Requirements:
- Declares multiple actions and is available in Chat, Task, and Timer scenarios.
- Command execution goes through a command-line executor which enforces timeouts and detects dangerous separators. Permission checks are integrated at the executor level.

Practical Usage Examples:
- List up to 20 processes: action=list_processes, limit=20
- Find processes matching a pattern: action=find_process, pattern=*chrome*
- Get a single environment variable: action=get_env, variable=HOME
- Get all environment variables: action=get_env_all
- Get system info: action=system_info
- Get resource usage: action=resource_usage

```mermaid
flowchart TD
Start(["Execute(action,...)"]) --> CheckAction{"Has 'action'?"}
CheckAction --> |No| Fail["Return Failed('Missing action')"]
CheckAction --> |Yes| Dispatch{"Dispatch by action"}
Dispatch --> LP["list_processes<br/>Parse limit, run command, parse CSV/lines"]
Dispatch --> FP["find_process<br/>Validate pattern, run command, match with wildcards"]
Dispatch --> GE["get_env<br/>Validate variable, read env var"]
Dispatch --> GEA["get_env_all<br/>Read all env vars, sort, limit output"]
Dispatch --> SI["system_info<br/>Collect OS/runtime/machine info"]
Dispatch --> RU["resource_usage<br/>Windows: GlobalMemoryStatusEx + CPU sampling<br/>Unix: /proc/meminfo + /proc/stat"]
LP --> Done(["Return ToolResult.Successful/Fail"])
FP --> Done
GE --> Done
GEA --> Done
SI --> Done
RU --> Done
```

**Diagram sources**
- [SystemTool.cs:80-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L80-L99)
- [SystemTool.cs:101-134](file://src/SiliconLife.Common/Tools/SystemTool.cs#L101-L134)
- [SystemTool.cs:136-170](file://src/SiliconLife.Common/Tools/SystemTool.cs#L136-L170)
- [SystemTool.cs:204-238](file://src/SiliconLife.Common/Tools/SystemTool.cs#L204-L238)
- [SystemTool.cs:240-251](file://src/SiliconLife.Common/Tools/SystemTool.cs#L240-L251)
- [SystemTool.cs:253-347](file://src/SiliconLife.Common/Tools/SystemTool.cs#L253-L347)

**Section sources**
- [SystemTool.cs:20-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L99)
- [SystemTool.cs:101-170](file://src/SiliconLife.Common/Tools/SystemTool.cs#L101-L170)
- [SystemTool.cs:204-238](file://src/SiliconLife.Common/Tools/SystemTool.cs#L204-L238)
- [SystemTool.cs:240-347](file://src/SiliconLife.Common/Tools/SystemTool.cs#L240-L347)
- [CommandLineExecutor.cs:36-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L133)

### LogTool
Purpose:
- Enable self-auditing and review of historical operations, tool calls, and conversations.
- Provide export functionality for logs in JSON or text format.
- Offer basic system information about IDs and settings.

Key Actions:
- query_operations: Filter audit logs by time range, caller ID, and action/resource keywords.
- query_tool_calls: Filter tool-related logs by tool name and success/failure status.
- query_conversations: Retrieve conversation history between participants with optional keyword filtering.
- export: Export aggregated logs (operations, tool calls, conversations) in JSON or text.
- get_system_info: Display system IDs and settings; optionally include all beings.

Parameter Schema:
- Required: action
- Optional:
  - since/until (ISO 8601 strings): Time range filters
  - action_filter (string): Filter by action type or resource substring
  - max_count (integer): Limit number of records
  - tool_name (string): Filter tool calls by tool name
  - success_only (boolean): Filter tool calls by success/failure
  - other_id/my_id (strings): Conversation participant identifiers
  - keyword (string): Text filter for conversation content/thinking
  - format (enum: json|text): Export format
  - time_range (object with since/until): For export
  - include_details (boolean): Include detailed system info like all beings

Return Value Format:
- Successful: Formatted text summaries or JSON payload for export.
- Failed: Error message indicating missing parameters or unavailable services.

Permission Requirements:
- Declares multiple actions and is available in Chat, Task, and Timer scenarios.
- Accesses services via service locators; availability depends on runtime initialization.

Practical Usage Examples:
- Query last 20 operations today: action=query_operations, since="YYYY-MM-DDT00:00:00Z", until="YYYY-MM-DDT23:59:59Z", max_count=20
- List successful tool calls for a specific tool: action=query_tool_calls, tool_name="system", success_only=true
- Search conversations containing a keyword: action=query_conversations, keyword="deploy", max_count=10
- Export logs in JSON: action=export, format=json, time_range={"since":"...","until":"..."}
- Get system info without details: action=get_system_info

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant LogTool as "LogTool"
participant Audit as "AuditLogger"
participant Logs as "LogManager"
participant Chat as "ChatSystem"
Agent->>LogTool : Execute("query_operations", {since, until, action_filter, max_count})
LogTool->>Audit : Query()
Audit-->>LogTool : List<AuditEntry>
LogTool->>LogTool : Filter by callerId, time range, action/resource
LogTool-->>Agent : ToolResult.Successful(text summary)
Agent->>LogTool : Execute("query_tool_calls", {tool_name, success_only, max_count})
LogTool->>Logs : ReadLogs(beingId, systemOnly=false, maxCount)
Logs-->>LogTool : List<LogEntry>
LogTool->>LogTool : Filter by tool-related messages
LogTool-->>Agent : ToolResult.Successful(text summary)
Agent->>LogTool : Execute("query_conversations", {other_id, my_id, keyword, max_count})
LogTool->>Chat : GetMessages(participant1, participant2, maxCount)
Chat-->>LogTool : List<ChatMessage>
LogTool->>LogTool : Filter by keyword if provided
LogTool-->>Agent : ToolResult.Successful(text summary)
```

**Diagram sources**
- [LogTool.cs:144-236](file://src/SiliconLife.Common/Tools/LogTool.cs#L144-L236)
- [LogTool.cs:238-300](file://src/SiliconLife.Common/Tools/LogTool.cs#L238-L300)
- [LogTool.cs:302-429](file://src/SiliconLife.Common/Tools/LogTool.cs#L302-L429)

**Section sources**
- [LogTool.cs:22-142](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L142)
- [LogTool.cs:144-236](file://src/SiliconLife.Common/Tools/LogTool.cs#L144-L236)
- [LogTool.cs:238-300](file://src/SiliconLife.Common/Tools/LogTool.cs#L238-L300)
- [LogTool.cs:302-429](file://src/SiliconLife.Common/Tools/LogTool.cs#L302-L429)
- [LogTool.cs:431-540](file://src/SiliconLife.Common/Tools/LogTool.cs#L431-L540)
- [LogTool.cs:542-601](file://src/SiliconLife.Common/Tools/LogTool.cs#L542-L601)

### MemoryTool
Purpose:
- Manage per-being memory entries: add new memories, retrieve recent ones, query by time ranges, and obtain statistics.

Key Actions:
- add: Add a new memory entry with content.
- recent: Get recent memories with optional max_results.
- query: Query memories by year/month/day/hour/minute/second and optional max_results.
- stats: Get total entries, oldest/newest timestamps.

Parameter Schema:
- Required: action
- Optional:
  - content (string): For add
  - max_results (integer): For recent/query
  - year (integer): For query
  - month (integer, 1–12): For query
  - day (integer, 1–31): For query
  - hour (integer, 0–23): For query
  - minute (integer, 0–59): For query
  - second (integer, 0–59): For query

Return Value Format:
- Successful: Localized text summaries including counts and entries.
- Failed: Localized error messages for missing parameters or invalid inputs.

Permission Requirements:
- Declares actions and is available across all scenarios.
- Requires the being’s Memory subsystem to be initialized.

Practical Usage Examples:
- Add a memory: action=add, content="Deployed v1.2 successfully"
- Recent memories: action=recent, max_results=5
- Query by date: action=query, year=2025, month=6, day=15, max_results=10
- Stats: action=stats

```mermaid
classDiagram
class MemoryTool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary<string, object>
+Execute(callerId, parameters) ToolResult
-ExecuteAdd(being, parameters, loc) ToolResult
-ExecuteRecent(being, parameters, loc) ToolResult
-ExecuteQuery(being, parameters, loc) ToolResult
-ExecuteStats(being, loc) ToolResult
-GetSiliconBeing(callerId) SiliconBeingBase?
-GetLocalization() DefaultLocalizationBase
-TryGetInt(parameters, key) int?
}
class SiliconBeingBase {
+Guid Id
+string Name
+Memory Memory
}
MemoryTool --> SiliconBeingBase : "uses Memory"
```

**Diagram sources**
- [MemoryTool.cs:20-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L134)
- [SiliconBeingBase.cs:154-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L154-L157)

**Section sources**
- [MemoryTool.cs:20-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L134)
- [MemoryTool.cs:136-223](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L136-L223)
- [SiliconBeingBase.cs:154-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L154-L157)

### ConfigTool
Purpose:
- Read current runtime configuration fields and groups.
- Restricted to the Silicon Curator (administrator).
- Support enumeration of possible values for enum fields.

Key Actions:
- get_all: Output all configuration fields grouped by attributes.
- get_group: Output fields belonging to a specific group.
- get_field: Output a single field by name (respects ignore attributes).
- get_enum_values: Enumerate available values for an enum field and show current value.

Parameter Schema:
- Required: action
- Optional:
  - group (string): For get_group
  - field (string): For get_field
  - enum_field (string): For get_enum_values

Return Value Format:
- Successful: Human-readable text showing fields, values, descriptions, and enum options.
- Failed: Error messages for missing parameters, unknown groups/fields, or non-enum types.

Permission Requirements:
- Marked as curator-only via an attribute guard.
- Available in Chat, Task, and Timer scenarios.

Practical Usage Examples:
- Get all config: action=get_all
- Get a group: action=get_group, group="Basic"
- Get a field: action=get_field, field="Language"
- Enum values: action=get_enum_values, enum_field="MinimumLogLevel"

```mermaid
flowchart TD
Start(["Execute(action,...)"]) --> CheckAction{"Has 'action'?"}
CheckAction --> |No| Fail["Return Failed('Missing action')"]
CheckAction --> |Yes| Dispatch{"Dispatch by action"}
Dispatch --> GA["get_all<br/>Reflect properties, group by attributes"]
Dispatch --> GG["get_group<br/>Find group, reflect fields"]
Dispatch --> GF["get_field<br/>Resolve property, respect ignore"]
Dispatch --> GEV["get_enum_values<br/>Check type is enum, list values"]
GA --> Done(["Return ToolResult.Successful/Fail"])
GG --> Done
GF --> Done
GEV --> Done
```

**Diagram sources**
- [ConfigTool.cs:81-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L100)
- [ConfigTool.cs:102-117](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L102-L117)
- [ConfigTool.cs:119-139](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L119-L139)
- [ConfigTool.cs:141-163](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L141-L163)
- [ConfigTool.cs:165-206](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L165-L206)

**Section sources**
- [ConfigTool.cs:22-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L100)
- [ConfigTool.cs:102-206](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L102-L206)
- [SiliconManagerOnlyAttribute.cs:14-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L14-L23)

## Dependency Analysis
- All tools implement ITool and return ToolResult, ensuring uniform behavior and integration with the tool framework.
- SystemTool depends on CommandLineExecutor for safe command execution and uses platform-specific APIs for resource usage.
- LogTool integrates with AuditLogger, LogManager, and ChatSystem via service locators to aggregate and present logs.
- MemoryTool relies on SiliconBeingBase.Memory for persistence and querying.
- ConfigTool reflects over configuration data and respects attribute-based grouping and ignore rules.

```mermaid
graph LR
ITool["ITool"] --> ST["SystemTool"]
ITool --> LT["LogTool"]
ITool --> MT["MemoryTool"]
ITool --> CT["ConfigTool"]
ST --> CLE["CommandLineExecutor"]
MT --> SBB["SiliconBeingBase"]
LT --> AL["AuditLogger"]
LT --> LM["LogManager"]
LT --> CS["ChatSystem"]
CT --> CFG["ConfigDataBase (reflection)"]
```

**Diagram sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [SystemTool.cs:20-38](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L38)
- [LogTool.cs:22-36](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L36)
- [MemoryTool.cs:20-37](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L37)
- [ConfigTool.cs:22-38](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L38)
- [CommandLineExecutor.cs:14-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L14-L161)
- [SiliconBeingBase.cs:154-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L154-L157)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolResult.cs:14-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L14-L58)
- [SystemTool.cs:20-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L20-L99)
- [LogTool.cs:22-142](file://src/SiliconLife.Common/Tools/LogTool.cs#L22-L142)
- [MemoryTool.cs:20-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L20-L134)
- [ConfigTool.cs:22-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L22-L100)

## Performance Considerations
- SystemTool:
  - Process listing and resource usage involve OS calls and may be expensive; use limits and avoid frequent polling.
  - Wildcard matching is linear-time relative to input length; keep patterns concise.
- LogTool:
  - Export and query operations can scan large datasets; always constrain max_count and time ranges.
  - Conversation exports iterate sessions; prefer targeted queries with other_id/my_id.
- MemoryTool:
  - Querying by coarse-grained time ranges reduces overhead; avoid overly broad queries.
- ConfigTool:
  - Reflection-based reading is lightweight but should be limited to administrative contexts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing or invalid parameters:
  - Ensure required 'action' is provided and matches declared enums.
  - Validate optional parameters (e.g., ISO 8601 times, integer bounds).
- Service availability:
  - LogTool requires AuditLogger, LogManager, and ChatSystem to be initialized; otherwise, it returns failure messages indicating unavailability.
- Permission restrictions:
  - ConfigTool is restricted to the Silicon Curator; non-curator callers will be denied.
- Command execution safety:
  - SystemTool uses a command-line executor that blocks dangerous separators and enforces timeouts; ensure commands are simple and safe.

**Section sources**
- [LogTool.cs:144-177](file://src/SiliconLife.Common/Tools/LogTool.cs#L144-L177)
- [LogTool.cs:258-268](file://src/SiliconLife.Common/Tools/LogTool.cs#L258-L268)
- [LogTool.cs:324-334](file://src/SiliconLife.Common/Tools/LogTool.cs#L324-L334)
- [ConfigTool.cs:81-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L100)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)

## Conclusion
These four foundational tools provide agents with essential capabilities:
- SystemTool exposes safe OS-level insights and resource monitoring.
- LogTool enables robust auditing and introspection of operations, tool calls, and conversations.
- MemoryTool offers structured, time-indexed memory management for each agent.
- ConfigTool grants administrators visibility into runtime configuration while enforcing strict access controls.

Together, they form a cohesive toolkit that balances capability with safety, locality, and performance, empowering agents to operate effectively within the Silicon Life ecosystem.