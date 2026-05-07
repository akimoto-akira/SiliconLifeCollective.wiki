# Tools System

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [tools-reference.md](file://docs/en/tools-reference.md)
- [silicon-being-guide.md](file://docs/en/silicon-being-guide.md)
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
The Tools System enables silicon beings to interact with external resources and perform actions by invoking tools through AI prompts. Tools implement a common contract, are discovered and registered automatically, and are executed with strict permission checks and execution contexts. This document explains the ToolManager architecture, the ITool interface, tool definition patterns, registration and discovery mechanisms, invocation flows, built-in tools, security models, and best practices for building custom tools.

## Project Structure
The Tools System spans three layers:
- Core abstractions and manager: located under src/SiliconLife.Core/Tools
- Built-in tools: located under src/SiliconLife.Common/Tools
- Documentation: located under docs/en/*.md

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TC["ToolCall.cs"]
TR["ToolResult.cs"]
SMO["SiliconManagerOnlyAttribute.cs"]
end
subgraph "Built-in Tools"
CT["ChatTool.cs"]
KT["KnowledgeTool.cs"]
PT["ProjectTool.cs"]
TT["TaskTool.cs"]
WNT["WorkNoteTool.cs"]
ST["SystemTool.cs"]
end
subgraph "Docs"
TRD["tools-reference.md"]
SBG["silicon-being-guide.md"]
end
TM --> ITool
TM --> SMO
TM --> TD
TM --> TR
TM --> TC
CT --> ITool
KT --> ITool
PT --> ITool
TT --> ITool
WNT --> ITool
ST --> ITool
TRD -. references .-> CT
TRD -. references .-> KT
TRD -. references .-> PT
TRD -. references .-> TT
TRD -. references .-> WNT
TRD -. references .-> ST
```

**Diagram sources**
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)
- [ChatTool.cs:1-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L1-L227)
- [KnowledgeTool.cs:1-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L1-L461)
- [ProjectTool.cs:1-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L1-L398)
- [TaskTool.cs:1-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L1-L423)
- [WorkNoteTool.cs:1-375](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L1-L375)
- [SystemTool.cs:1-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L401)
- [tools-reference.md:1-872](file://docs/en/tools-reference.md#L1-L872)
- [silicon-being-guide.md:1-597](file://docs/en/silicon-being-guide.md#L1-L597)

**Section sources**
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [tools-reference.md:1-872](file://docs/en/tools-reference.md#L1-L872)

## Core Components
- ITool: Contract defining tool identity, localization, parameter schema, and execution.
- ToolManager: Discovers, registers, and executes tools; converts JSON parameters to native types; records execution in memory.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema.
- ToolCall: Represents a single tool call from an AI response.
- ToolResult: Standardized result container for success/failure and structured data.
- SiliconManagerOnlyAttribute: Marker to restrict tools to Silicon Curator.

Key behaviors:
- Reflection-based discovery filters by attribute and constructor requirements.
- Parameter conversion handles System.Text.Json’s JsonElement values.
- Execution logging and memory recording for observability.
- Curator-only tool visibility controlled by attribute and manager mode.

**Section sources**
- [ITool.cs:16-52](file://src/SiliconLife.Core/Tools/ITool.cs#L16-L52)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

## Architecture Overview
The ToolManager orchestrates tool lifecycle: discovery, registration, definition export, invocation, and result handling. Tools declare capabilities via JSON Schema and are executed with caller context and permission checks.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Perm as "PermissionManager"
participant Exec as "Executors"
participant Tool as "ITool"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "List<ToolDefinition>"
AI->>TM : "ExecuteTool(name, args, being)"
TM->>TM : "Lookup tool, convert params"
TM->>Perm : "Validate permission chain"
Perm-->>TM : "Allow/Deny"
alt Allow
TM->>Tool : "Execute(callerId, convertedArgs)"
Tool->>Exec : "Resource access (optional)"
Exec-->>Tool : "Result"
Tool-->>TM : "ToolResult"
TM->>TM : "Record to memory"
TM-->>AI : "ToolResult"
else Deny
TM-->>AI : "ToolResult.Failed(...)"
end
```

**Diagram sources**
- [ToolManager.cs:226-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L282)
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ITool.cs:45-51](file://src/SiliconLife.Core/Tools/ITool.cs#L45-L51)

## Detailed Component Analysis

### ITool Interface
Defines:
- Name: unique tool identifier used as function name.
- Description: human-readable tool purpose.
- GetDisplayName(language): localized display name.
- GetParameterSchema(): JSON Schema describing parameters.
- Execute(callerId, parameters): performs the action and returns ToolResult.

Implementation pattern:
- Tools encapsulate domain logic and optional resource access via executors.
- Parameter schema must be a top-level object with properties and required fields.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### ToolManager
Responsibilities:
- Registration: RegisterTool(ITool).
- Discovery: ScanAssembly, ScanAssemblyAll, ScanAllPluginAssemblies, ScanAllPluginAssembliesAll.
- Definitions: GetToolDefinitions() for AI.
- Invocation: ExecuteTool(name, args, being) with parameter conversion and memory recording.
- Utilities: GetTool, HasTool, GetToolNames.

Discovery rules:
- Filters by ITool implementers, non-abstract, parameterless constructor.
- With curatorOnly=true, only tools with [SiliconManagerOnly] are included.
- Plugin scanning uses ServiceLocator to resolve PluginLoader.

Execution pipeline:
- Validates tool existence.
- Converts JsonElement values to native types.
- Executes tool and records success/failure to memory.

**Section sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)

### ToolDefinition, ToolCall, ToolResult
- ToolDefinition: Name, Description, Parameters (JSON Schema).
- ToolCall: Id, Name, Arguments (Dictionary).
- ToolResult: Success, Message, Data; factory methods Successful and Failed.

These types standardize tool metadata, invocation, and outcomes.

**Section sources**
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

### Built-in Tools Reference

#### ChatTool
- Purpose: Inter-being/group messaging and acknowledging unread messages.
- Actions: send, mark_read.
- Parameters: action, chat_type ("single"|"group"), target_id (GUID), message (optional for mark_read).
- Execution: Uses ChatSystem and IMManager for persistence and real-time delivery.

**Section sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [tools-reference.md:69-93](file://docs/en/tools-reference.md#L69-L93)

#### KnowledgeTool
- Purpose: Knowledge graph operations (triples: subject-predicate-object).
- Actions: add, query, update, delete, search, get_path, validate, stats.
- Parameters: action plus subject/predicate/object, entry_id, search_term, start_entity/end_entity, max_depth/confidence/source/category/tags/max_results.
- Execution: Delegates to IKnowledgeNetwork; returns structured results.

**Section sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [tools-reference.md:268-294](file://docs/en/tools-reference.md#L268-L294)

#### ProjectTool
- Purpose: Project workspace management (curator-only).
- Actions: create, archive, restore, destroy, list, get, assign, remove, update, list-workflow-templates.
- Parameters: action plus name/description/project_id/being_id/include_archived/workflow_template.
- Execution: Requires Silicon Curator; uses IProjectManager and WorkflowEngine.

**Section sources**
- [ProjectTool.cs:26-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L398)
- [tools-reference.md:403-424](file://docs/en/tools-reference.md#L403-L424)

#### TaskTool
- Purpose: Personal task management for silicon beings.
- Actions: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats.
- Parameters: action plus title/description/priority/task_id/status/dependency_id/error.
- Execution: Uses SiliconBeingBase.TaskSystem; enforces state transitions and priority updates.

**Section sources**
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [tools-reference.md:501-523](file://docs/en/tools-reference.md#L501-L523)

#### WorkNoteTool
- Purpose: Personal work notes (pages, summaries, keywords).
- Actions: create, read, update, delete, list, directory, search.
- Parameters: action plus page_number/note_id/summary/content/keywords/keyword/max_results.
- Execution: Uses WorkNoteSystem; supports GUID or page-number access.

**Section sources**
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L375)
- [tools-reference.md:612-636](file://docs/en/tools-reference.md#L612-L636)

#### SystemTool
- Purpose: Host OS/system information and resource usage.
- Actions: list_processes, find_process, get_env, get_env_all, system_info, resource_usage.
- Execution: Uses CommandLineExecutor and OS-specific probes; includes wildcard process matching.

**Section sources**
- [SystemTool.cs:25-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L401)
- [tools-reference.md:480-498](file://docs/en/tools-reference.md#L480-L498)

### Tool Security Model and Permission Requirements
- Curator-only tools: marked with [SiliconManagerOnly]; accessible only to Silicon Curator beings.
- Permission chain: IsCurator → UserFrequencyCache → GlobalACL → IPermissionCallback → IPermissionAskHandler.
- Execution context: callerId passed to Execute; tools may require additional permissions (e.g., disk, network).
- Memory recording: ToolManager records execution outcomes to the being’s memory for auditability.

**Section sources**
- [ProjectTool.cs:25-26](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L25-L26)
- [tools-reference.md:709-718](file://docs/en/tools-reference.md#L709-L718)
- [ToolManager.cs:377-428](file://src/SiliconLife.Core/Tools/ToolManager.cs#L377-L428)

### Tool Lifecycle Management
- Registration: RegisterTool; reflection-based discovery via ScanAssembly/ScanAllPluginAssemblies.
- Definition export: GetToolDefinitions for AI function specs.
- Invocation: ExecuteTool with parameter conversion and memory recording.
- Discovery modes: Curator vs. non-curator; “scan all” variants for full access.

**Section sources**
- [ToolManager.cs:58-187](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L187)
- [ToolManager.cs:226-236](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L236)

### Creating Custom Tools
Steps:
1. Implement ITool with Name, Description, GetDisplayName, GetParameterSchema, Execute.
2. Place tool in shared or version-specific tools directory; ToolManager auto-discovers via reflection.
3. Optionally mark with [SiliconManagerOnly] for curator-only access.
4. Integrate with executors or services via ServiceLocator.

Best practices:
- Validate parameters early; return ToolResult.Failed with clear messages.
- Handle exceptions and return ToolResult.Failed gracefully.
- Keep parameter schemas precise and localized.

**Section sources**
- [tools-reference.md:719-787](file://docs/en/tools-reference.md#L719-L787)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### Integrating External APIs
Patterns:
- Use executors for network/file/system operations.
- Wrap external SDKs behind Tool implementations.
- Apply permission checks before outbound calls.
- Return structured ToolResult.Data for downstream consumption.

**Section sources**
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L201)

## Dependency Analysis
```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class ToolManager {
-Dictionary~string,ITool~ _tools
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+ScanAllPluginAssemblies() int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
class SiliconManagerOnlyAttribute
ITool <|.. ChatTool
ITool <|.. KnowledgeTool
ITool <|.. ProjectTool
ITool <|.. TaskTool
ITool <|.. WorkNoteTool
ITool <|.. SystemTool
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "consumes"
ToolManager --> ToolCall : "invokes"
ProjectTool ..> SiliconManagerOnlyAttribute : "marked"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [ChatTool.cs:25](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25)
- [KnowledgeTool.cs:26](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26)
- [ProjectTool.cs:26](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26)
- [TaskTool.cs:24](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24)
- [WorkNoteTool.cs:24](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24)
- [SystemTool.cs:25](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25)

**Section sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

## Performance Considerations
- Parameter conversion: ToolManager converts JsonElement values to native types; avoid excessive nested arrays/objects in parameters.
- Reflection scanning: Discovery scans assemblies and plugins; cache results and avoid repeated scans.
- Memory recording: Execution logs are written to being’s memory; batch or throttle frequent writes.
- Executions: Tools using executors (e.g., SystemTool) should enforce timeouts and OS-specific limits.
- Concurrency: ToolManager uses locks around registry access; keep Execute fast and non-blocking.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool name and registration; check curator-only filtering.
- Parameter errors: Ensure required fields per tool schema; validate GUIDs and enums.
- Permission denied: Confirm Silicon Curator status or required permissions (e.g., disk, network).
- Execution failures: Inspect ToolResult.Message and ToolManager logs; check executor outputs.
- Memory recording failures: Logs warn on write failures; verify memory subsystem health.

**Section sources**
- [ToolManager.cs:255-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L255-L282)
- [ToolManager.cs:377-428](file://src/SiliconLife.Core/Tools/ToolManager.cs#L377-L428)
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)

## Conclusion
The Tools System provides a robust, extensible framework for silicon beings to interact with external resources safely and efficiently. Through a standardized ITool contract, reflection-based discovery, curated permission chains, and structured results, it balances flexibility with security. Built-in tools demonstrate practical integrations, while documentation and best practices enable safe extension and customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Built-in Tools Quick Reference
- ChatTool: send, mark_read
- KnowledgeTool: add, query, update, delete, search, get_path, validate, stats
- ProjectTool: create, archive, restore, destroy, list, get, assign, remove, update, list-workflow-templates
- TaskTool: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats
- WorkNoteTool: create, read, update, delete, list, directory, search
- SystemTool: list_processes, find_process, get_env, get_env_all, system_info, resource_usage

**Section sources**
- [tools-reference.md:268-636](file://docs/en/tools-reference.md#L268-L636)