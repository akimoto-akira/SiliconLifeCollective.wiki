# Tool Development Guide

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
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
This guide explains how to build custom tools for the silicon life ecosystem. It covers implementing the ITool interface, defining parameter schemas with JSON Schema, formatting results, registering tools, localization, and integrating with executors and AI clients. It also includes best practices for validation, security, error handling, logging, performance, versioning, backward compatibility, and deployment.

## Project Structure
The tool system lives primarily under the Tools namespace in the core library, with default tool implementations in the Default package. Executors provide a secure pipeline for disk, network, and command-line operations. AI clients integrate with external LLM providers. Logging and localization are centralized.

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool.cs"]
ToolManager["ToolManager.cs"]
ToolDefinition["ToolDefinition.cs"]
ToolResult["ToolResult.cs"]
ToolCall["ToolCall.cs"]
ManagerOnly["SiliconManagerOnlyAttribute.cs"]
end
subgraph "Default Tools"
CalendarTool["CalendarTool.cs"]
DiskTool["DiskTool.cs"]
SystemTool["SystemTool.cs"]
end
subgraph "Executors"
ExecBase["ExecutorBase.cs"]
ExecReq["ExecutorRequest.cs"]
ExecRes["ExecutorResult.cs"]
end
subgraph "AI & Logging"
IAIClient["IAIClient.cs"]
LogMgr["LogManager.cs"]
end
subgraph "Localization"
LocMgr["LocalizationManager.cs"]
end
ITool --> ToolManager
ToolManager --> ToolDefinition
ToolManager --> ToolResult
ToolManager --> ToolCall
ToolManager --> ManagerOnly
CalendarTool --> ITool
DiskTool --> ITool
SystemTool --> ITool
CalendarTool --> ExecBase
DiskTool --> ExecBase
SystemTool --> ExecBase
ExecBase --> ExecReq
ExecBase --> ExecRes
CalendarTool --> LocMgr
DiskTool --> LocMgr
SystemTool --> LocMgr
ToolManager --> LogMgr
ToolManager --> IAIClient
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)
- [CalendarTool.cs:26-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L371)
- [DiskTool.cs:25-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L593)
- [SystemTool.cs:25-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L401)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)

**Section sources**
- [ITool.cs:14-53](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L53)
- [ToolManager.cs:14-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L14-L362)
- [CalendarTool.cs:14-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L14-L371)
- [DiskTool.cs:14-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L14-L593)
- [SystemTool.cs:14-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L14-L401)

## Core Components
- ITool: Defines the contract for tools invoked by silicon beings via AI. It specifies name, description, localized display name, JSON Schema parameter schema, and execution method returning ToolResult.
- ToolManager: Discovers, registers, and executes tools. It scans assemblies for ITool implementations, supports curator-only filtering, converts JSON parameter values to native types, records execution in memory, and logs outcomes.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema sent to AI.
- ToolResult: Standardized result container with success flag, message, and optional structured data.
- ToolCall: Represents a tool call parsed from AI responses, including arguments.
- SiliconManagerOnlyAttribute: Restricts tool visibility to the Silicon Curator.
- Executors: Secure pipeline for disk, network, and command operations used by tools.
- IAIClient: Abstraction for AI providers (chat, generate, streaming).
- Logging: Centralized logging with providers and levels.
- Localization: Provides localized tool display names.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)

## Architecture Overview
The tool lifecycle:
- AI sends a ToolCall with arguments.
- ToolManager resolves the tool by name, converts parameters, executes it, records memory, and returns ToolResult.
- Tools may delegate to executors for IO operations.
- Logging and localization are integrated throughout.

```mermaid
sequenceDiagram
participant AI as "AI Client"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "ExecutorBase"
participant Log as "LogManager"
AI->>TM : "ExecuteTool(name, args)"
TM->>TM : "Resolve tool and convert parameters"
TM->>Tool : "Execute(callerId, convertedArgs)"
Tool->>Exec : "Execute(request) [optional]"
Exec-->>Tool : "ExecutorResult"
Tool-->>TM : "ToolResult"
TM->>Log : "Log execution info/warn/error"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

## Detailed Component Analysis

### Implementing ITool
Steps to implement a custom tool:
1. Create a class implementing ITool.
2. Define Name and Description.
3. Implement GetDisplayName(Language) using LocalizationManager to localize the display name.
4. Implement GetParameterSchema() using JSON Schema with top-level type "object" and required properties and enums.
5. Implement Execute(callerId, parameters) to parse validated parameters, perform work, and return ToolResult.Successful or ToolResult.Failed.

Validation and conversion:
- ToolManager automatically converts System.Text.Json JsonElement values to native .NET types and enforces required parameters.
- Use ToolResult.Successful(message, data?) for success and ToolResult.Failed(message) for failures.

Security and isolation:
- For IO operations, route through executors (DiskExecutor, NetworkExecutor, CommandLineExecutor) to enforce security boundaries.

Localization:
- Retrieve the current language from configuration and use LocalizationManager to fetch localized strings.

Example references:
- CalendarTool demonstrates multi-action tool with extensive parameter schema and robust error handling.
- DiskTool demonstrates executor-based file operations and search utilities.
- SystemTool demonstrates command-line operations and resource usage queries.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:255-307](file://src/SiliconLife.Core/Tools/ToolManager.cs#L255-L307)
- [CalendarTool.cs:26-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L371)
- [DiskTool.cs:25-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L593)
- [SystemTool.cs:25-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L401)
- [LocalizationManager.cs:68-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L103)

### Tool Registration and Discovery
- ToolManager.RegisterTool(ITool) registers a tool instance by Name.
- ToolManager.ScanAssembly(Assembly) discovers ITool implementations via reflection, instantiating non-abstract types with parameterless constructors.
- ToolManager.ScanAssemblyAll(Assembly) ignores curator-only restrictions and registers all tools.
- SiliconManagerOnlyAttribute restricts tools to curator-only scans; ToolManager respects this attribute during discovery.

Naming conventions:
- Use concise, lowercase names (e.g., "calendar", "disk", "system").
- Keep Name unique within the ecosystem.

**Section sources**
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolManager.cs:124-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L124-L152)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

### Parameter Schema with JSON Schema
- Top-level must be an object with properties and required arrays.
- Use enum for constrained string values.
- Describe each property with type, description, and constraints.
- ToolManager validates presence of required parameters and converts types.

Examples:
- CalendarTool defines actions and calendar parameters with enums.
- DiskTool defines numerous actions and file/content parameters.
- SystemTool defines actions and environment/process parameters.

**Section sources**
- [ITool.cs:40-43](file://src/SiliconLife.Core/Tools/ITool.cs#L40-L43)
- [CalendarTool.cs:47-92](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L47-L92)
- [DiskTool.cs:43-119](file://src/SiliconLife.Default/Tools/DiskTool.cs#L43-L119)
- [SystemTool.cs:45-76](file://src/SiliconLife.Default/Tools/SystemTool.cs#L45-L76)

### Result Formatting and Memory Recording
- Use ToolResult.Successful(message, data?) for positive outcomes; ToolResult.Failed(message) for errors.
- ToolManager records execution results to the silicon being’s memory and logs outcomes.

**Section sources**
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolManager.cs:312-360](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L360)

### Tool Types and Examples

#### Data Manipulation Tool (DiskTool)
- Purpose: File and directory operations, content search, line replacements.
- Execution pattern: Parse action, validate parameters, optionally read content via executor, transform, and write back.
- Robustness: Handles encoding, truncates long outputs, and gracefully reports missing or invalid parameters.

```mermaid
flowchart TD
Start(["Execute DiskTool"]) --> CheckAction["Read 'action' parameter"]
CheckAction --> Action{"Known action?"}
Action --> |list_drives| ListDrives["Enumerate drives and capacities"]
Action --> |search_files/search_content| Search["Traverse directories with filters"]
Action --> |read_file/count_lines/read_lines| ReadOp["Executor read_file"]
Action --> |replace_text/replace_text_all/replace_lines| Replace["Read -> Transform -> Write"]
Action --> |write_file/clear_file| WriteOp["Executor write_file"]
Action --> |Unknown| Fail["Return Failed result"]
ReadOp --> Success["Return Successful result"]
WriteOp --> Success
Replace --> Success
ListDrives --> Success
Search --> Success
Success --> End(["Exit"])
Fail --> End
```

**Diagram sources**
- [DiskTool.cs:121-345](file://src/SiliconLife.Default/Tools/DiskTool.cs#L121-L345)

**Section sources**
- [DiskTool.cs:25-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L593)

#### System Interaction Tool (SystemTool)
- Purpose: Host OS information, environment variables, process listing, resource usage.
- Execution pattern: Dispatch by action; use command-line executor for process queries; compute CPU/memory usage.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant ST as "SystemTool"
participant CL as "CommandLineExecutor"
Caller->>ST : "Execute(action, ...)"
alt list_processes/find_process
ST->>CL : "Execute(command, type)"
CL-->>ST : "ExecutorResult"
else get_env/get_env_all/system_info/resource_usage
ST->>ST : "Direct environment/system calls"
end
ST-->>Caller : "ToolResult"
```

**Diagram sources**
- [SystemTool.cs:78-200](file://src/SiliconLife.Default/Tools/SystemTool.cs#L78-L200)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

**Section sources**
- [SystemTool.cs:25-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L401)

#### Calendar Tool (AI-Integration Example)
- Purpose: Date/time operations across many calendar systems.
- Execution pattern: Build registry, resolve calendar by ID, dispatch action, localize output.
- Localization: Uses DefaultLocalizationBase via LocalizationManager.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class CalendarTool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
+static BuildCalendarRegistry()
}
ITool <|.. CalendarTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [CalendarTool.cs:26-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L371)

**Section sources**
- [CalendarTool.cs:26-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L371)

### Asynchronous Tool Execution
- Executors support synchronous Execute with timeouts and asynchronous processing via background queues.
- For long-running tools, consider enqueuing requests and returning intermediate results or progress indicators.
- Use cancellation tokens when streaming AI responses to terminate long operations.

**Section sources**
- [ExecutorBase.cs:64-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L103)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)
- [IAIClient.cs:61-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L61-L61)

### Error Handling Strategies
- Validate required parameters early; return ToolResult.Failed with clear messages.
- Wrap execution in try/catch; log exceptions via LogManager; return standardized ToolResult.Failed.
- For executors, propagate ExecutorResult.Error to ToolResult.Failed.

**Section sources**
- [ToolManager.cs:194-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L194-L213)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

### Logging Integration
- Use LogManager.GetLogger<T>() to obtain a logger.
- Log at appropriate levels: Debug for internal steps, Info for major events, Warn for recoverable issues, Error for failures.
- Include callerId and contextual information in log messages.

**Section sources**
- [ToolManager.cs:26-26](file://src/SiliconLife.Core/Tools/ToolManager.cs#L26-L26)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

### Performance Optimization Techniques
- Avoid excessive IO; batch operations when possible.
- Truncate large outputs to prevent UI overload.
- Use timeouts on executors to avoid hanging operations.
- Cache frequently accessed data (e.g., calendar registry) when safe.

**Section sources**
- [DiskTool.cs:335-342](file://src/SiliconLife.Default/Tools/DiskTool.cs#L335-L342)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

### Best Practices for Tool Parameter Validation
- Define strict enums for actions and identifiers.
- Mark required parameters in JSON Schema.
- Validate types and ranges; reject invalid inputs early.
- Provide helpful error messages indicating missing or incorrect parameters.

**Section sources**
- [CalendarTool.cs:56-91](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L56-L91)
- [DiskTool.cs:50-119](file://src/SiliconLife.Default/Tools/DiskTool.cs#L50-L119)
- [SystemTool.cs:52-76](file://src/SiliconLife.Default/Tools/SystemTool.cs#L52-L76)

### Security Considerations
- All IO must go through executors to enforce security boundaries.
- Validate and sanitize all inputs; avoid shell injection.
- Limit tool scope; use SiliconManagerOnlyAttribute for privileged tools.
- Avoid exposing sensitive environment variables or paths.

**Section sources**
- [ExecutorBase.cs:18-23](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L18-L23)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

### Testing Methodologies
- Unit test parameter parsing and validation using representative JSON Schema.
- Mock executors to simulate IO without touching the filesystem.
- Verify ToolResult.Successful vs ToolResult.Failed for expected inputs and edge cases.
- Test localization by injecting different Language values and asserting display names.

[No sources needed since this section provides general guidance]

### Tool Versioning, Backward Compatibility, and Deployment
- Versioning: Introduce new actions or parameters as optional additions to preserve backward compatibility.
- Backward compatibility: Avoid removing required properties or changing enums without deprecation periods.
- Deployment: Package tools in assemblies discoverable by ToolManager.ScanAssembly; ensure LocalizationManager is configured for target languages.

[No sources needed since this section provides general guidance]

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
+void RegisterTool(tool)
+int ScanAssembly(assembly)
+int ScanAssemblyAll(assembly)
+ToolDefinition[] GetToolDefinitions()
+ToolResult ExecuteTool(name, parameters, being)
+ITool? GetTool(name)
+bool HasTool(name)
+string[] GetToolNames()
}
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+ExecutorResult Execute(request, timeout)
+bool Enqueue(request)
+void Start()
+void Stop()
+void Dispose()
#ExecutorResult ExecuteCore(request)
}
class ExecutorRequest {
+Guid CallerId
+string ResourcePath
+string Type
+Dictionary~string,object~ Parameters
}
class ExecutorResult {
+bool Success
+string? Output
+string? Error
+int ExitCode
}
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+AIResponse Chat(request)
+Task~AIResponse~ ChatAsync(request)
+IAsyncEnumerable~AIResponse~ ChatStreamAsync(request, cancellationToken)
+AIResponse Chat(userMessage)
+Task~AIResponse~ ChatAsync(userMessage)
+AIResponse Chat(systemPrompt, userMessage)
+Task~AIResponse~ ChatAsync(systemPrompt, userMessage)
+AIResponse Generate(prompt)
+Task~AIResponse~ GenerateAsync(prompt)
+AIResponse Generate(systemPrompt, prompt)
+Task~AIResponse~ GenerateAsync(systemPrompt, prompt)
}
class ToolResult {
+bool Success
+string Message
+object? Data
}
ITool <|.. CalendarTool
ITool <|.. DiskTool
ITool <|.. SystemTool
ToolManager --> ITool : "manages"
ToolManager --> ToolResult : "returns"
ToolManager --> ExecutorBase : "logs"
CalendarTool --> ExecutorBase : "optional"
DiskTool --> ExecutorBase : "file ops"
SystemTool --> ExecutorBase : "command ops"
ExecutorBase --> ExecutorRequest
ExecutorBase --> ExecutorResult
ToolManager --> IAIClient : "integration"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [CalendarTool.cs:26-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L371)
- [DiskTool.cs:25-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L593)
- [SystemTool.cs:25-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L401)

**Section sources**
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

## Performance Considerations
- Prefer batching and caching for repeated operations.
- Limit output sizes and truncate as needed.
- Set executor timeouts to prevent hangs.
- Use streaming AI responses when available to reduce latency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure ToolManager.RegisterTool or ToolManager.ScanAssembly was called with the correct assembly and tool name.
- Parameter validation failures: Confirm JSON Schema matches the parameters provided by AI; mark required fields and constrain enums.
- Execution timeouts: Increase executor timeouts or optimize tool logic; avoid blocking operations.
- Logging: Use LogManager to inspect logs and correlate tool execution traces.

**Section sources**
- [ToolManager.cs:187-191](file://src/SiliconLife.Core/Tools/ToolManager.cs#L187-L191)
- [ToolManager.cs:194-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L194-L213)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

## Conclusion
By following the ITool contract, defining precise JSON Schema parameter schemas, leveraging executors for secure IO, and integrating logging and localization, you can build robust, maintainable tools for the silicon life ecosystem. Adhering to validation, security, and performance best practices ensures reliable tool behavior across diverse environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Tool Lifecycle Checklist
- Implement ITool with Name, Description, GetDisplayName, GetParameterSchema, Execute.
- Define JSON Schema with required properties and enums.
- Validate parameters and handle errors with ToolResult.Failed.
- Use executors for IO operations.
- Localize display names via LocalizationManager.
- Register tools via ToolManager.RegisterTool or assembly scanning.
- Integrate logging with LogManager.
- Test with unit tests and mocked executors.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [LocalizationManager.cs:68-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L103)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)