# Built-in Tools Catalog

<cite>
**Referenced Files in This Document**
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [LogTool.cs](file://src/SiliconLife.Default/Tools/LogTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Default/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Default/Tools/MemoryTool.cs)
- [SearchTool.cs](file://src/SiliconLife.Default/Tools/SearchTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
</cite>

## Update Summary
**Changes Made**
- Completely redesigned ExecuteCodeTool section to reflect new focused C# compilation and security scanning purpose
- Added new DynamicCompileTool section to document the separate dynamic compilation tool
- Updated compilation architecture section to reflect new security scanning implementation
- Revised security considerations to emphasize the new security-focused approach
- Updated tool categories to reflect the separation between ExecuteCodeTool and DynamicCompileTool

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
This document catalogs all built-in tools in the SiliconLife.Default.Tools namespace. It explains each tool's purpose, parameters, return values, error conditions, and practical usage scenarios. It also covers security considerations and permission requirements for each tool category, helping both developers and administrators deploy tools safely and effectively.

## Project Structure
The tools are implemented as classes implementing the ITool interface. Each tool defines:
- A Name and Description
- A GetDisplayName method for localization
- A GetParameterSchema method that returns a JSON Schema describing parameters
- An Execute method that performs the tool's action and returns a ToolResult

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class SystemTool
class LogTool
class ChatTool
class ConfigTool
class DiskTool
class DatabaseTool
class NetworkTool
class CalendarTool
class ExecuteCodeTool
class DynamicCompileTool
class PermissionTool
class CuratorTool
class MemoryTool
class SearchTool
class TaskTool
class TimerTool
class TokenAuditTool
ITool <|.. SystemTool
ITool <|.. LogTool
ITool <|.. ChatTool
ITool <|.. ConfigTool
ITool <|.. DiskTool
ITool <|.. DatabaseTool
ITool <|.. NetworkTool
ITool <|.. CalendarTool
ITool <|.. ExecuteCodeTool
ITool <|.. DynamicCompileTool
ITool <|.. PermissionTool
ITool <|.. CuratorTool
ITool <|.. MemoryTool
ITool <|.. SearchTool
ITool <|.. TaskTool
ITool <|.. TimerTool
ITool <|.. TokenAuditTool
```

**Diagram sources**
- [SystemTool.cs:23-399](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L399)
- [LogTool.cs:23-299](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L299)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ConfigTool.cs:25-261](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L261)
- [DiskTool.cs:23-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L335)
- [DatabaseTool.cs:26-383](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L383)
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)
- [ExecuteCodeTool.cs:26-218](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L218)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)
- [CuratorTool.cs:25-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L25-L260)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [SearchTool.cs:52-881](file://src/SiliconLife.Default/Tools/SearchTool.cs#L52-L881)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)
- [TokenAuditTool.cs:24-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L396)

**Section sources**
- [SystemTool.cs:23-399](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L399)
- [LogTool.cs:23-299](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L299)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ConfigTool.cs:25-261](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L261)
- [DiskTool.cs:23-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L335)
- [DatabaseTool.cs:26-383](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L383)
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)
- [ExecuteCodeTool.cs:26-218](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L218)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)
- [CuratorTool.cs:25-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L25-L260)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [SearchTool.cs:52-881](file://src/SiliconLife.Default/Tools/SearchTool.cs#L52-L881)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)
- [TokenAuditTool.cs:24-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L396)

## Core Components
- Utility tools: SystemTool, LogTool
- Communication tools: ChatTool
- Configuration tools: ConfigTool
- File system tools: DiskTool
- Database tools: DatabaseTool
- Network tools: NetworkTool
- Calendar and AI integration tools: CalendarTool
- Code execution and compilation tools: ExecuteCodeTool, DynamicCompileTool
- Administrative tools: PermissionTool, CuratorTool, TokenAuditTool
- Additional productivity tools: MemoryTool, SearchTool, TaskTool, TimerTool

Each tool exposes:
- A Name and Description
- A localized display name via GetDisplayName
- A JSON Schema describing parameters via GetParameterSchema
- Execution logic via Execute

**Section sources**
- [SystemTool.cs:23-399](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L399)
- [LogTool.cs:23-299](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L299)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ConfigTool.cs:25-261](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L261)
- [DiskTool.cs:23-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L335)
- [DatabaseTool.cs:26-383](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L383)
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)
- [ExecuteCodeTool.cs:26-218](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L218)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)
- [CuratorTool.cs:25-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L25-L260)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [SearchTool.cs:52-881](file://src/SiliconLife.Default/Tools/SearchTool.cs#L52-L881)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)
- [TokenAuditTool.cs:24-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L396)

## Architecture Overview
The tools integrate with the broader SiliconLife runtime through shared abstractions:
- ServiceLocator for runtime services (e.g., ChatSystem, IMManager, PermissionManager, TokenUsageAudit)
- Executors for external operations (CommandLineExecutor, DiskExecutor, NetworkExecutor)
- Calendar infrastructure for multi-calendar support
- Storage and memory systems for persistent data
- **New**: DynamicCompilationExecutor and SecurityScanner for secure C# code compilation

```mermaid
graph TB
Caller["Caller (Silicon Being)"] --> Tool["ITool.Execute(...)"]
Tool --> ServiceLocator["ServiceLocator"]
Tool --> Executors["Executors<br/>CommandLineExecutor / DiskExecutor / NetworkExecutor"]
Tool --> Calendar["CalendarTool registry"]
Tool --> Storage["Storage / Memory"]
Tool --> Compilation["DynamicCompilationExecutor<br/>SecurityScanner"]
ServiceLocator --> Chat["ChatSystem"]
ServiceLocator --> IM["IMManager"]
ServiceLocator --> Perm["PermissionManager / GlobalACL"]
ServiceLocator --> Audit["TokenUsageAudit"]
```

**Diagram sources**
- [ChatTool.cs:63-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L63-L114)
- [PermissionTool.cs:148-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L148-L456)
- [TokenAuditTool.cs:96-243](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L243)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)

**Section sources**
- [ChatTool.cs:63-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L63-L114)
- [PermissionTool.cs:148-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L148-L456)
- [TokenAuditTool.cs:96-243](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L243)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)

## Detailed Component Analysis

### Utility Tools

#### SystemTool
- Purpose: Query host OS information, environment variables, running processes, and resource usage.
- Actions: list_processes, find_process, get_env, get_env_all, system_info, resource_usage
- Parameters:
  - action (enum: list_processes, find_process, get_env, get_env_all, system_info, resource_usage)
  - variable (string, for get_env)
  - pattern (string, for find_process)
  - limit (integer, for list_processes)
- Returns: ToolResult with formatted output or error
- Security: Uses command-line executors; ensure safe defaults and timeouts
- Usage example: list_processes with limit=30

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |list_processes| LP["Build command based on OS<br/>Execute via CommandLineExecutor<br/>Parse CSV/PS output<br/>Apply limit"]
Switch --> |find_process| FP["List processes<br/>Filter by wildcard pattern"]
Switch --> |get_env| GE["Read environment variable"]
Switch --> |get_env_all| GA["Enumerate all env vars<br/>Sort and cap output"]
Switch --> |system_info| SI["Gather OS, machine, runtime, processor info"]
Switch --> |resource_usage| RU["Sample CPU and memory<br/>OS-specific sampling"]
LP --> End(["Return ToolResult"])
FP --> End
GE --> End
GA --> End
SI --> End
RU --> End
```

**Diagram sources**
- [SystemTool.cs:76-399](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L399)

**Section sources**
- [SystemTool.cs:23-399](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L399)

#### LogTool
- Purpose: Query historical operation records, tool call history, conversations, and export logs.
- Actions: query_operations, query_tool_calls, query_conversations, export
- Parameters:
  - action (enum: query_operations, query_tool_calls, query_conversations, export)
  - since/until (ISO 8601 timestamps)
  - action_filter (string)
  - max_count (integer)
  - tool_name (string)
  - success_only (boolean)
  - session_id (string)
  - keyword (string)
  - format (enum: json, text)
  - time_range (object with since/until)
- Returns: Placeholder responses indicating not fully implemented yet
- Security: Access controlled via callerId; placeholder responses avoid exposing real logs
- Usage example: export with format=text and time_range

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "LogTool"
participant Manager as "SiliconBeingManager"
Caller->>Tool : Execute(parameters)
Tool->>Tool : Validate action
Tool->>Manager : GetBeing(callerId)
alt Not found
Tool-->>Caller : Failed("Could not find the calling being")
else Found
Tool-->>Caller : Placeholder response (not implemented)
end
```

**Diagram sources**
- [LogTool.cs:109-297](file://src/SiliconLife.Default/Tools/LogTool.cs#L109-L297)

**Section sources**
- [LogTool.cs:23-299](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L299)

### Communication Tools

#### ChatTool
- Purpose: Send messages to other silicon beings or users via ChatSystem.
- Parameters:
  - target_id (string, GUID)
  - message (string)
- Returns: Success message or error
- Security: Requires ChatSystem; validates GUID and persists message; pushes via IMManager for real-time delivery
- Usage example: Send a message to another being with target_id and message

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ChatTool"
participant Chat as "ChatSystem"
participant IM as "IMManager"
Caller->>Tool : Execute(parameters)
Tool->>Tool : Validate target_id and message
Tool->>Chat : GetOrCreateSession(callerId, targetId)
Chat-->>Tool : SessionBase
Tool->>Chat : AddMessage(ChatMessage)
Tool->>IM : SendMessageAsync(...)
Tool-->>Caller : Success
```

**Diagram sources**
- [ChatTool.cs:61-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L61-L114)

**Section sources**
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)

### Configuration Tools

#### ConfigTool
- Purpose: Read system configuration (curator-only).
- Parameters:
  - action (enum: get_all, get_group, get_field, get_enum_values)
  - group (string)
  - field (string)
  - enum_field (string)
- Returns: Formatted config output or error
- Security: [SiliconManagerOnly] attribute restricts access to curator
- Usage example: get_group with group="Runtime"

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |get_all| GA["Enumerate groups and fields<br/>Respect [ConfigIgnore]"]
Switch --> |get_group| GG["Find group by name<br/>List fields"]
Switch --> |get_field| GF["Resolve property by name<br/>Check [ConfigIgnore]"]
Switch --> |get_enum_values| GEV["Resolve enum type<br/>List values"]
GA --> End(["Return ToolResult"])
GG --> End
GF --> End
GEV --> End
```

**Diagram sources**
- [ConfigTool.cs:77-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L77-L260)

**Section sources**
- [ConfigTool.cs:25-261](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L261)

### File System Tools

#### DiskTool
- Purpose: Perform file and directory operations via DiskExecutor.
- Actions: read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info, count_lines, read_lines, clear_file, replace_lines, replace_text, replace_text_all, list_drives
- Parameters:
  - action (required)
  - path (required)
  - content (string, for write_file)
  - start_line (integer, for read_lines)
  - line_count (integer, for read_lines)
  - old_text/new_text (strings, for replace_text and replace_text_all)
- Returns: ToolResult with output or error
- Security: Truncates long outputs; replace_text_all warns against code editing
- Usage example: read_lines with start_line=1 and line_count=100

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Check{"action"}
Check --> |list_drives| LD["DriveInfo enumeration<br/>Format capacity and status"]
Check --> |read_lines| RL["Read file<br/>Slice lines by start_line and line_count"]
Check --> |replace_text_all| RTA["Read file<br/>Count occurrences<br/>Replace all"]
Check --> |replace_text| RT["Read file<br/>Ensure unique match<br/>Replace once"]
Check --> |replace_lines| RLN["Read file<br/>Overlay new lines at index"]
Check --> |clear_file| CF["Write empty content"]
Check --> |other| DE["Build ExecutorRequest<br/>DiskExecutor.Execute"]
LD --> End(["Return ToolResult"])
RL --> End
RTA --> End
RT --> End
RLN --> End
CF --> End
DE --> End
```

**Diagram sources**
- [DiskTool.cs:88-334](file://src/SiliconLife.Default/Tools/DiskTool.cs#L88-L334)

**Section sources**
- [DiskTool.cs:23-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L335)

### Database Tools

#### DatabaseTool
- Purpose: Query and manage structured databases (curator-only).
- Actions: query, manage, list_connections
- Parameters:
  - action (required)
  - connection_string (string)
  - sql (string, for query)
  - parameters (object, for query)
  - max_rows (integer, default 100)
  - operation (enum: create_table, insert, update, delete)
  - schema (object, for create_table)
  - data (object, for insert/update)
  - table_name (string)
  - where_clause (string, for update/delete)
- Returns: Placeholder responses indicating not implemented yet
- Security: Prevents dangerous SQL (DROP, TRUNCATE); masks connection strings; requires WHERE for delete
- Usage example: query with connection_string and sql

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |query| Q["Validate connection_string and sql<br/>Check dangerous patterns<br/>Mask connection string"]
Switch --> |manage| M["Dispatch operation:<br/>create_table | insert | update | delete"]
Switch --> |list_connections| LC["Placeholder response"]
Q --> End(["Return ToolResult"])
M --> End
LC --> End
```

**Diagram sources**
- [DatabaseTool.cs:107-382](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L107-L382)

**Section sources**
- [DatabaseTool.cs:26-383](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L383)

### Network Tools

#### NetworkTool
- Purpose: Make HTTP requests via NetworkExecutor.
- Parameters:
  - url (required)
  - method (enum: GET, POST)
  - body (string, for POST)
  - headers (object)
- Returns: Response body or error
- Security: Validates URL scheme; truncates long responses
- Usage example: GET request to https://api.example.com/data

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "NetworkTool"
participant Net as "NetworkExecutor"
Caller->>Tool : Execute(parameters)
Tool->>Tool : Validate URL scheme
Tool->>Net : Execute(ExecutorRequest)
Net-->>Tool : ExecutorResult
Tool-->>Caller : Success or Failed
```

**Diagram sources**
- [NetworkTool.cs:73-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L139)

**Section sources**
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)

### Calendar and AI Integration Tools

#### CalendarTool
- Purpose: Get current date/time and perform date calculations using multiple calendar systems.
- Actions: now, format, add_days, diff, list_calendars, get_components, get_now_components, convert
- Parameters:
  - action (required)
  - calendar/calendar2 (string, calendar IDs)
  - date/date2 (ISO date strings)
  - days (integer)
- Returns: Formatted date/time or error
- Security: No special restrictions; uses localized calendar registry
- Usage example: convert between gregorian and chinese_lunar calendars

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Reg["BuildCalendarRegistry()"]
Reg --> Switch{"action"}
Switch --> |list_calendars| LC["List calendar IDs and components"]
Switch --> |convert| C["Parse date<br/>Convert between calendars"]
Switch --> |now/format/add_days/diff| D["Resolve calendar<br/>Compute result"]
LC --> End(["Return ToolResult"])
C --> End
D --> End
```

**Diagram sources**
- [CalendarTool.cs:91-367](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L367)

**Section sources**
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)

### Code Execution and Compilation Tools

#### ExecuteCodeTool
- Purpose: Execute C# code scripts with security scanning and compilation (curator-only).
- **Updated**: Now focuses exclusively on C# code execution with comprehensive security scanning.
- Actions: run_script (compile and execute C# code)
- Parameters:
  - action (required, enum: run_script)
  - code (required, string): C# code to compile and execute
  - timeout (optional, integer, default 30): Execution timeout in seconds
- Returns: ToolResult with execution output or detailed error information
- Security: [SiliconManagerOnly] attribute; comprehensive security scanning; strict assembly reference validation; timeout enforcement
- Usage example: run_script with code parameter containing C# code

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Check{"action"}
Check --> |run_script| RS["Validate code parameter<br/>Parse timeout (default 30s)"]
RS --> Wrap["Wrap code in ScriptExecutor class<br/>with Execute() method"]
Wrap --> Compile["DynamicCompilationExecutor.Compile<br/>SecurityScanner.Scan<br/>Assembly reference validation"]
Compile --> CheckResult{"Compilation success?"}
CheckResult --> |No| Error["Return detailed errors:<br/>- Security violations<br/>- Compilation errors"]
CheckResult --> |Yes| Create["Create instance via CompilationCore<br/>Find Execute() method"]
Create --> Execute["Execute with timeout<br/>Wait for completion"]
Execute --> Timeout{"Timeout exceeded?"}
Timeout --> |Yes| TimeoutError["Return timeout error"]
Timeout --> |No| Success["Return execution result"]
Error --> End(["Return ToolResult"])
Success --> End
TimeoutError --> End
```

**Diagram sources**
- [ExecuteCodeTool.cs:95-217](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L95-L217)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [ExecuteCodeTool.cs:26-218](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L26-L218)

#### DynamicCompileTool
- Purpose: Dynamic code compilation tool for silicon beings (curator-only).
- **New**: Separate tool for dynamic compilation and management of silicon being code.
- Actions: compile, save, self_replace, activate, preview_saved, clear_saved
- Parameters:
  - action (required, enum: compile, save, self_replace, activate, preview_saved, clear_saved)
  - code (string, for compile and save actions)
- Returns: Compilation results, activation status, or management operations
- Security: [SiliconManagerOnly] attribute; comprehensive security scanning; encrypted code storage
- Usage example: save with code parameter to compile and save encrypted code

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |compile| C["Compile code<br/>SecurityScanner.Scan<br/>CompilationCore.Compile"]
C --> CheckCompile{"Compilation success?"}
CheckCompile --> |No| CompileError["Return compilation errors"]
CheckCompile --> |Yes| CompileSuccess["Return success with security result"]
Switch --> |save| S["Compile code<br/>Save encrypted code<br/>File system operations"]
Switch --> |self_replace| SR["Compile code<br/>Save encrypted code<br/>Replace being instance"]
Switch --> |activate| A["Load saved code<br/>Decrypt and compile<br/>Replace being instance"]
Switch --> |preview_saved| P["Read encrypted code<br/>Decrypt and show preview"]
Switch --> |clear_saved| CS["Delete saved code file"]
CompileError --> End(["Return ToolResult"])
CompileSuccess --> End
S --> End
SR --> End
A --> End
P --> End
CS --> End
```

**Diagram sources**
- [DynamicCompileTool.cs:85-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L265)

**Section sources**
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

### Administrative Tools

#### PermissionTool
- Purpose: Manage permissions for silicon beings and global ACL rules (curator-only).
- Actions: query_permission, grant, revoke, manage_acl
- Parameters:
  - action (required)
  - being_id (string, GUID)
  - tool_name (string)
  - reason (string)
  - acl_action (enum: add_rule, remove_rule, list_rules)
  - permission_type (enum: network, command, filesystem)
  - resource_prefix (string)
  - acl_result (enum: allow, deny)
  - description (string)
- Returns: Permission status or ACL rule operations
- Security: [SiliconManagerOnly]; records decisions in audit logs
- Usage example: manage_acl with add_rule and permission_type=network

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "PermissionTool"
participant PermMgr as "PermissionManager"
participant ACL as "GlobalACL"
Caller->>Tool : Execute(parameters)
Tool->>Tool : Parse action and parameters
alt manage_acl
Tool->>ACL : Add/Remove/List rules
ACL-->>Tool : Result
else query/grant/revoke
Tool->>PermMgr : Resolve permissions
PermMgr-->>Tool : Status
end
Tool-->>Caller : Success or Failed
```

**Diagram sources**
- [PermissionTool.cs:102-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L456)

**Section sources**
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)

#### CuratorTool
- Purpose: Manage silicon beings (curator-only).
- Actions: list_beings, create_being, get_code, reset
- Parameters:
  - action (required)
  - being_id (string, GUID)
  - name (string)
  - soul (string)
- Returns: Management results
- Security: [SiliconManagerOnly]; manages souls and implementations
- Usage example: create_being with name and soul

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |list_beings| LB["Enumerate beings<br/>Show status and type"]
Switch --> |create_being| CB["Save soul file<br/>Create being instance"]
Switch --> |get_code| GC["Decrypt and return custom code"]
Switch --> |reset| R["Delete custom code<br/>Replace with default"]
LB --> End(["Return ToolResult"])
CB --> End
GC --> End
R --> End
```

**Diagram sources**
- [CuratorTool.cs:76-259](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L76-L259)

**Section sources**
- [CuratorTool.cs:25-260](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L25-L260)

#### TokenAuditTool
- Purpose: Query AI token usage statistics and trends (curator-only).
- Actions: summary, trend
- Parameters:
  - action (required)
  - time_range (enum: today, week, month, year)
  - being_id (string, GUID)
  - client_type (string)
- Returns: Aggregated statistics or time-series data
- Security: [SiliconManagerOnly]; uses TokenUsageAudit service
- Usage example: summary with time_range=month

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "TokenAuditTool"
participant Audit as "TokenUsageAudit"
Caller->>Tool : Execute(parameters)
Tool->>Tool : Build TokenUsageQuery
Tool->>Audit : QuerySummary/QueryRecords
Audit-->>Tool : Summary/Trend data
Tool-->>Caller : Formatted result
```

**Diagram sources**
- [TokenAuditTool.cs:77-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L395)

**Section sources**
- [TokenAuditTool.cs:24-396](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L396)

### Additional Productivity Tools

#### MemoryTool
- Purpose: Manage silicon being memory/notes.
- Actions: add, recent, query, stats
- Parameters:
  - action (required)
  - content (string)
  - max_results (integer)
  - year/month/day/hour/minute/second (integers)
- Returns: Memory entries or statistics
- Security: Access via callerId; localized messages
- Usage example: add with content

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |add| A["Add memory entry"]
Switch --> |recent| R["Fetch recent entries"]
Switch --> |query| Q["Query by time range"]
Switch --> |stats| S["Compute statistics"]
A --> End(["Return ToolResult"])
R --> End
Q --> End
S --> End
```

**Diagram sources**
- [MemoryTool.cs:102-236](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L102-L236)

**Section sources**
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)

#### SearchTool
- Purpose: Search web, extract content, query knowledge, and search local files.
- Actions: search, extract, ask_knowledge, search_local
- Parameters:
  - action (required)
  - engine (enum: auto, duckduckgo, searxng, brave, qwant, mojeek, startpage, yandex, baidu)
  - query (string)
  - count/language (int/string)
  - url/max_length (string/int)
  - topic/source (string)
  - keyword/directory/pattern/search_content/max_results/case_sensitive (various)
- Returns: Search results, extracted content, or local file matches
- Security: Validates URLs; respects timeouts; extracts text from HTML
- Usage example: search with query and engine=auto

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |search| S["Select engine or fallback<br/>Parse results"]
Switch --> |extract| E["Fetch URL<br/>Extract text and title"]
Switch --> |ask_knowledge| K["Query knowledge source"]
Switch --> |search_local| L["Enumerate files<br/>Filter by pattern/content"]
S --> End(["Return ToolResult"])
E --> End
K --> End
L --> End
```

**Diagram sources**
- [SearchTool.cs:176-881](file://src/SiliconLife.Default/Tools/SearchTool.cs#L176-L881)

**Section sources**
- [SearchTool.cs:52-881](file://src/SiliconLife.Default/Tools/SearchTool.cs#L52-L881)

#### TaskTool
- Purpose: Manage tasks for silicon beings.
- Actions: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats
- Parameters:
  - action (required)
  - title/description/priority (various)
  - task_id (string, GUID)
  - status (enum: pending, running, completed, failed, cancelled, all)
  - dependency_id (string, GUID)
  - error (string)
- Returns: Task operations results
- Security: Access via callerId; records memory events
- Usage example: create with title and priority

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |create| C["Create task"]
Switch --> |list| L["Filter by status"]
Switch --> |get| G["Retrieve task details"]
Switch --> |complete/fail/cancel/delete| OP["Update status"]
Switch --> |update_priority| UP["Change priority"]
Switch --> |add_dependency| AD["Add dependency"]
Switch --> |stats| ST["Compute statistics"]
C --> End(["Return ToolResult"])
L --> End
G --> End
OP --> End
UP --> End
AD --> End
ST --> End
```

**Diagram sources**
- [TaskTool.cs:98-368](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L368)

**Section sources**
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)

#### TimerTool
- Purpose: Manage timers and alarms with calendar-based scheduling.
- Actions: create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick
- Parameters:
  - action (required)
  - name/description (string)
  - calendar_id (string, calendar ID)
  - calendar_conditions (object with component conditions)
  - timer_id (string, GUID)
  - status (enum: active, paused, triggered, cancelled, all)
- Returns: Timer operations results
- Security: Access via callerId; human-readable descriptions
- Usage example: create_once with calendar_id=gregorian and conditions

```mermaid
flowchart TD
Start(["Execute(action)"]) --> Switch{"action"}
Switch --> |create_once| CO["Create one-shot timer"]
Switch --> |create_recurring| CR["Create recurring timer"]
Switch --> |list/get/pause/resume/cancel/delete| OP["Operate timer"]
Switch --> |stats/tick| ST["Statistics and triggers"]
CO --> End(["Return ToolResult"])
CR --> End
OP --> End
ST --> End
```

**Diagram sources**
- [TimerTool.cs:103-438](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L438)

**Section sources**
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)

## Dependency Analysis
- Tool-to-service dependencies:
  - ChatTool: ChatSystem, IMManager
  - PermissionTool: PermissionManager, GlobalACL
  - TokenAuditTool: TokenUsageAudit
  - CuratorTool: ISiliconBeingFactory, SiliconBeingManager
  - MemoryTool/TaskTool/TimerTool: SiliconBeingManager, TaskSystem, TimerSystem
- Tool-to-executor dependencies:
  - SystemTool: CommandLineExecutor
  - DiskTool: DiskExecutor
  - NetworkTool: NetworkExecutor
- Tool-to-calendar dependencies:
  - CalendarTool: CalendarBase registry
  - TimerTool: CalendarTool registry for calendar IDs
- **New**: Tool-to-compilation dependencies:
  - ExecuteCodeTool: DynamicCompilationExecutor, SecurityScanner, CompilationCore
  - DynamicCompileTool: DynamicCompilationExecutor, SecurityScanner, CompilationCore

```mermaid
graph TB
SystemTool --> CommandLineExecutor
DiskTool --> DiskExecutor
NetworkTool --> NetworkExecutor
ChatTool --> ChatSystem
ChatTool --> IMManager
PermissionTool --> PermissionManager
PermissionTool --> GlobalACL
TokenAuditTool --> TokenUsageAudit
CuratorTool --> ISiliconBeingFactory
CuratorTool --> SiliconBeingManager
MemoryTool --> SiliconBeingManager
TaskTool --> TaskSystem
TimerTool --> TimerSystem
CalendarTool --> CalendarRegistry
TimerTool --> CalendarTool
ExecuteCodeTool --> DynamicCompilationExecutor
ExecuteCodeTool --> SecurityScanner
ExecuteCodeTool --> CompilationCore
DynamicCompileTool --> DynamicCompilationExecutor
DynamicCompileTool --> SecurityScanner
DynamicCompileTool --> CompilationCore
```

**Diagram sources**
- [SystemTool.cs:111-112](file://src/SiliconLife.Default/Tools/SystemTool.cs#L111-L112)
- [DiskTool.cs:278-279](file://src/SiliconLife.Default/Tools/DiskTool.cs#L278-L279)
- [NetworkTool.cs:105-106](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L106)
- [ChatTool.cs:87-106](file://src/SiliconLife.Default/Tools/ChatTool.cs#L87-L106)
- [PermissionTool.cs:393-400](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L393-L400)
- [TokenAuditTool.cs:96-114](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L114)
- [CuratorTool.cs:131-158](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L131-L158)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [TimerTool.cs:141-190](file://src/SiliconLife.Default/Tools/TimerTool.cs#L141-L190)
- [ExecuteCodeTool.cs:28-33](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L33)
- [DynamicCompileTool.cs:20](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L20)

**Section sources**
- [SystemTool.cs:111-112](file://src/SiliconLife.Default/Tools/SystemTool.cs#L111-L112)
- [DiskTool.cs:278-279](file://src/SiliconLife.Default/Tools/DiskTool.cs#L278-L279)
- [NetworkTool.cs:105-106](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L106)
- [ChatTool.cs:87-106](file://src/SiliconLife.Default/Tools/ChatTool.cs#L87-L106)
- [PermissionTool.cs:393-400](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L393-L400)
- [TokenAuditTool.cs:96-114](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L114)
- [CuratorTool.cs:131-158](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L131-L158)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)
- [TimerTool.cs:141-190](file://src/SiliconLife.Default/Tools/TimerTool.cs#L141-L190)
- [ExecuteCodeTool.cs:28-33](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L33)
- [DynamicCompileTool.cs:20](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L20)

## Performance Considerations
- Output truncation: Tools truncate long outputs to avoid excessive memory usage (e.g., DiskTool, NetworkTool, LogTool).
- Timeouts: ExecuteCodeTool enforces process timeouts; TokenAuditTool limits data points for trend displays.
- Efficient parsing: CalendarTool and TimerTool compute human-readable descriptions without heavy allocations.
- Executor batching: Tools reuse executors to minimize overhead.
- **New**: Compilation caching: DynamicCompilationExecutor caches compilation results to improve performance for repeated compilations.

## Troubleshooting Guide
- Missing parameters: Many tools return Failed when required parameters are missing (e.g., ChatTool requires target_id and message; DiskTool requires action and path).
- Invalid GUIDs: Tools validate GUIDs and return errors for malformed identifiers.
- Unsupported actions: Tools return Failed for unknown actions.
- Service availability: Tools check for required services (e.g., ChatSystem, PermissionManager) and return errors if unavailable.
- Dangerous operations: DatabaseTool blocks destructive SQL; ExecuteCodeTool kills long-running processes.
- **New**: Security violations: ExecuteCodeTool returns detailed security violation information when code fails security scanning.
- **New**: Compilation errors: ExecuteCodeTool provides comprehensive error reporting including both security violations and compilation errors.

**Section sources**
- [ChatTool.cs:69-82](file://src/SiliconLife.Default/Tools/ChatTool.cs#L69-L82)
- [DiskTool.cs:101-104](file://src/SiliconLife.Default/Tools/DiskTool.cs#L101-L104)
- [DatabaseTool.cs:149-153](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L149-L153)
- [ExecuteCodeTool.cs:81-92](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L81-L92)

## Conclusion
The SiliconLife.Default.Tools namespace provides a comprehensive toolkit for silicon beings and administrators. Tools span utility, communication, configuration, file system, database, network, calendar, code execution, and administrative domains. Each tool documents its parameters, returns, and error conditions, with built-in safeguards and security measures. 

**Key Changes**: ExecuteCodeTool has been completely redesigned from a multi-language code execution tool to a focused C# compilation and security scanning tool, emphasizing safety and security through comprehensive static analysis and controlled execution environments. The new architecture separates concerns between simple C# execution (ExecuteCodeTool) and full silicon being code management (DynamicCompileTool).

Administrators should carefully review permission requirements and security considerations before deploying tools in production environments, particularly for the new security-focused code execution capabilities.