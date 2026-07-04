# API Reference

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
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
This document provides a comprehensive API reference for Silicon Life Collective, focusing on public interfaces and models that enable tools, plugins, AI clients, storage backends, and workflows. It is organized by functional area:
- Core APIs: Plugin lifecycle, tool execution, AI client interactions
- Storage interfaces: Key-value, time-indexed, and work note storage
- Workflow interfaces: Templates, transitions, instances, and engine integration
- Utility interfaces: Localization and shared data structures

Each interface includes method signatures, parameters, return values, usage examples, configuration options, event models, and error handling patterns.

## Project Structure
The core APIs are defined under src/SiliconLife.Core across several namespaces:
- Plugins: IPlugin (plugin lifecycle)
- Tools: ITool, ToolDefinition, ToolResult
- AI: IAIClient, AIRequest, AIResponse
- Storage: IStorage, ITimeStorage, IWorkNoteStorage
- Workflow: IWorkflowPlugin, WorkflowTemplate, Transition, WorkflowInstance, WorkflowEngine
- Localization: Language enum used across APIs

```mermaid
graph TB
subgraph "Core"
P["IPlugin"]
T["ITool"]
A["IAIClient"]
S["IStorage"]
TS["ITimeStorage"]
WN["IWorkNoteStorage"]
WP["IWorkflowPlugin"]
WT["WorkflowTemplate"]
TR["Transition"]
WI["WorkflowInstance"]
WE["WorkflowEngine"]
L["Language"]
end
P --> L
T --> L
T --> ToolDef["ToolDefinition"]
T --> ToolRes["ToolResult"]
A --> AIReq["AIRequest"]
A --> AIResp["AIResponse"]
TS --> S
WE --> WT
WE --> TR
WE --> WI
WP --> WT
```

**Diagram sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)
- [Language.cs:1-191](file://src/SiliconLife.Core/Localization/Language.cs#L1-L191)

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)
- [Language.cs:1-191](file://src/SiliconLife.Core/Localization/Language.cs#L1-L191)

## Core Components
This section summarizes the primary extension points and their responsibilities.

- Plugin lifecycle (IPlugin): Entry point for extensions; defines identity, metadata, and lifecycle hooks.
- Tool system (ITool, ToolDefinition, ToolResult): Declares callable functions with JSON Schema parameters and typed results.
- AI client (IAIClient, AIRequest, AIResponse): Abstraction over multiple AI providers with chat/generate/streaming modes and optional tool calling.
- Storage (IStorage, ITimeStorage, IWorkNoteStorage): Pluggable persistence for key-value, time-indexed entries, and page-based notes.
- Workflows (IWorkflowPlugin, WorkflowTemplate, Transition, WorkflowInstance, WorkflowEngine): Declarative state machines with role checks and async conditions/actions.

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)

## Architecture Overview
High-level interaction between plugin, tool, AI client, storage, and workflow components.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "IPlugin"
participant ToolMgr as "ToolManager"
participant Tool as "ITool"
participant AI as "IAIClient"
participant Store as "IStorage/ITimeStorage/IWorkNoteStorage"
participant WF as "WorkflowEngine"
Host->>Plugin : OnLoad()
Plugin->>ToolMgr : Register tools
Host->>Plugin : OnStart()
Note over Host,Plugin : Runtime active
Host->>AI : Chat(AIRequest with Tools)
AI-->>Host : AIResponse (may include ToolCalls)
Host->>ToolMgr : Resolve tool by name
ToolMgr->>Tool : Execute(callerId, params)
Tool->>Store : Read/Write as needed
Tool-->>ToolMgr : ToolResult
ToolMgr-->>AI : Return result to AI
AI-->>Host : Final response
Host->>WF : Create instance from template
WF->>WF : Evaluate transitions (conditions/actions)
WF-->>Host : Instance updates/logs
```

**Diagram sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)

## Detailed Component Analysis

### Plugin Interface (IPlugin)
Purpose: Define plugin identity, metadata, and lifecycle hooks.

Key members:
- Id: string
- GetName(Language): string
- Version: string
- GetDescription(Language): string
- GetAuthor(Language): string
- OnLoad(): void
- OnStart(): void
- OnStop(): void
- OnUnload(): void

Usage example:
- Implement IPlugin, set stable Id and semantic Version, localize Name/Description/Author via Language, register tools in OnLoad(), start background tasks in OnStart(), release resources in OnStop()/OnUnload().

Best practices:
- Keep Id stable across versions.
- Avoid heavy work in OnLoad(); defer to OnStart if host services are required.
- Ensure idempotent cleanup in OnStop/OnUnload.

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [Language.cs:1-191](file://src/SiliconLife.Core/Localization/Language.cs#L1-L191)

### Tool System (ITool, ToolDefinition, ToolResult)
Purpose: Declare and execute tools callable by AI agents.

ITool:
- Name: string
- Description: string
- GetDisplayName(Language): string
- GetParameterSchema(): Dictionary<string, object> (JSON Schema, top-level type object)
- Execute(Guid callerId, Dictionary<string, object> parameters): ToolResult

ToolDefinition:
- Name: string
- Description: string
- Parameters: Dictionary<string, object> (JSON Schema)

ToolResult:
- Success: bool
- Message: string
- Data: object?
- Successful(message, data?): ToolResult
- Failed(message): ToolResult

Usage example:
- Implement ITool, provide a strict JSON Schema for parameters, validate inputs in Execute, perform operations using provided services/storage, return ToolResult.Successful or ToolResult.Failed.

Error handling:
- Use ToolResult.Failed for validation errors or runtime failures.
- Include actionable messages in ToolResult.Message.

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)

### AI Client (IAIClient, AIRequest, AIResponse)
Purpose: Abstract AI provider interactions including chat, generation, streaming, and optional tool calling.

IAIClient properties:
- Endpoint: string
- DefaultModel: string
- StreamingMode: bool? (true=stream-only, false=non-stream-only, null=both prefer stream)
- SupportsToolCalls: bool? (true=supports, false=skip injection, null=assume supported)
- ContextWindowTokens: int? (null=fallback to message count)
- SupportsVision: bool? (true=image input supported, false=text-only, null=assume not supported)
- SupportsAudio: bool? (true=audio input supported, false=transcribe first, null=assume not supported)

IAIClient methods:
- Chat(AIRequest): AIResponse
- ChatAsync(AIRequest): Task<AIResponse>
- ChatStreamAsync(AIRequest, CancellationToken): IAsyncEnumerable<AIResponse>
- Chat(string userMessage): AIResponse
- ChatAsync(string userMessage): Task<AIResponse>
- Chat(string systemPrompt, string userMessage): AIResponse
- ChatAsync(string systemPrompt, string userMessage): Task<AIResponse>
- Generate(string prompt): AIResponse
- GenerateAsync(string prompt): Task<AIResponse>
- Generate(string systemPrompt, string prompt): AIResponse
- GenerateAsync(string systemPrompt, string prompt): Task<AIResponse>

AIRequest:
- Model: string
- Messages: List<ChatMessage>
- Tools: List<ToolDefinition>?

AIResponse:
- Model: string
- Content: string
- Thinking: string?
- ToolCalls: List<ToolCall>?
- PromptTokens: int?
- CompletionTokens: int?
- TotalTokens: int?
- Success: bool
- ErrorMessage: string?
- IsStreamFinal: bool
- HasToolCalls: bool
- Successful(content, model=""): AIResponse
- Failed(errorMessage): AIResponse

Configuration options:
- Set SupportsToolCalls=false to disable tool injection when provider lacks function-calling support.
- Use ContextWindowTokens to guide context trimming strategies.
- Toggle SupportsVision/SupportsAudio to control media handling.

Usage example:
- Build AIRequest with model and messages; optionally attach ToolDefinition list; call Chat/Generate or stream via ChatStreamAsync; handle ToolCalls by invoking corresponding ITool implementations.

Error handling:
- Check AIResponse.Success and ErrorMessage; propagate to callers.
- For streaming, process incremental chunks until IsStreamFinal=true.

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)

### Storage Interfaces (IStorage, ITimeStorage, IWorkNoteStorage)
Purpose: Provide pluggable persistence for general key-value, time-indexed entries, and page-based work notes.

IStorage:
- Read<T>(string key): T[]
- Write<T>(string key, T data): void
- Exists(string key): bool
- Delete(string key): void
- ListKeys(string prefix = ""): IEnumerable<string>

ITimeStorage (extends IStorage):
- Write<T>(string key, IncompleteDate timestamp, T data): void
- Read<T>(string key, IncompleteDate timestamp): T?
- Exists(string key, IncompleteDate timestamp): bool
- Delete(string key, IncompleteDate timestamp): void
- Query<T>(string key, IncompleteDate? range): List<TimeEntry<T>>
- Query<T>(IncompleteDate? range): List<TimeEntry<T>>
- QueryLatest<T>(string key, int limit): List<TimeEntry<T>>
- Count(string key, IncompleteDate range): int
- Count(IncompleteDate range): int
- DeleteRange(string key, IncompleteDate range): int
- Search<T>(string key, string keyword, int maxCount = 0): List<TimeEntry<T>>
- GetEarliestTimestamp(string key): IncompleteDate?
- GetLatestTimestamp(string key): IncompleteDate?
- GetEarliestTimestamp(): IncompleteDate?
- GetLatestTimestamp(): IncompleteDate?
- HasSummary<T>(string key, IncompleteDate timestamp, Func<T, bool> summaryPropertySelector): bool
- QueryWithLevel<T>(string key, IncompleteDate level): List<TimeEntry<T>>

IWorkNoteStorage:
- CreateNote(WorkNoteEntry note): WorkNoteEntry
- ReadNote(WorkNoteOwnerType ownerType, string ownerId, Guid noteId): WorkNoteEntry?
- ReadNoteByPage(WorkNoteOwnerType ownerType, string ownerId, int pageNumber): WorkNoteEntry?
- UpdateNote(WorkNoteEntry note): WorkNoteEntry
- DeleteNote(WorkNoteOwnerType ownerType, string ownerId, Guid noteId): bool
- ListNotes(WorkNoteOwnerType ownerType, string ownerId): List<WorkNoteEntry>
- GenerateDirectory(WorkNoteOwnerType ownerType, string ownerId): string
- SearchNotes(WorkNoteOwnerType ownerType, string ownerId, string keyword, int maxCount = 0): List<WorkNoteEntry>
- GetPageCount(WorkNoteOwnerType ownerType, string ownerId): int

Data model:
- TimeEntry<T>: Key, Timestamp, Data

Usage example:
- Use IStorage for simple key-value pairs.
- Use ITimeStorage for time-series data with range queries and search.
- Use IWorkNoteStorage for structured, page-based notes owned by beings or projects.

Error handling:
- Handle null returns where applicable (e.g., Read<T>, ReadNote).
- Validate keys and ranges before queries.

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)

### Workflow Interfaces (IWorkflowPlugin, WorkflowTemplate, Transition, WorkflowInstance, WorkflowEngine)
Purpose: Define and execute declarative workflows with roles, conditions, actions, and timeouts.

IWorkflowPlugin:
- PluginId: string
- RegisterTemplates(): List<WorkflowTemplate>
- InjectTransitions(WorkflowTemplate template): void

WorkflowTemplate:
- Name: string
- Description: string
- States: List<string>
- Transitions: List<Transition>
- InitialState: string (derived)
- TerminalStates: List<string>
- RoleDefinitions: Dictionary<string, RoleDefinition>
- Metadata: Dictionary<string, object>
- ValidateRoleAssignments(Dictionary<string, List<Guid>>, out List<string>): bool

Transition:
- TransitionName: string
- FromState: string
- ToState: string
- Condition: Func<WorkflowInstance, IServiceProvider, Task<bool>>
- Action: Func<WorkflowInstance, IServiceProvider, Task>
- TimeoutDays: int
- Priority: int
- RequiredRoles: List<string>
- Metadata: Dictionary<string, object>

WorkflowInstance:
- Id: Guid
- ProjectId: Guid
- TemplateName: string
- BusinessKey: string
- CurrentState: string
- CurrentTaskIds: List<Guid>
- StageOutputs: Dictionary<string, object>
- Status: string
- CreatedAt: DateTime
- UpdatedAt: DateTime
- LastProgressAt: DateTime
- CreatedBy: Guid
- Metadata: Dictionary<string, object>
- MarkProgress(): void

WorkflowEngine:
- Manages templates and instances, executes Tick-driven transitions, integrates with ITimeStorage and IServiceProvider.

Usage example:
- Implement IWorkflowPlugin to register WorkflowTemplate definitions and optionally inject additional transitions.
- Define states, terminal states, and transitions with async conditions/actions.
- Use RoleDefinitions and RequiredRoles to gate transitions based on project role assignments.
- Start instances via WorkflowEngine and monitor progress via WorkflowInstance fields.

Error handling:
- Fail fast in Transition.Condition; log reasons.
- Use TimeoutDays to detect stalled stages and trigger exception flows.

**Section sources**
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)

### Conceptual Overview
Conceptual flow for tool invocation through AI:

```mermaid
flowchart TD
Start(["AI Request"]) --> BuildReq["Build AIRequest<br/>with Tools"]
BuildReq --> CallAI["IAIClient.Chat/Generate"]
CallAI --> Resp{"Has ToolCalls?"}
Resp --> |No| ReturnResp["Return AIResponse"]
Resp --> |Yes| ResolveTool["Resolve ITool by Name"]
ResolveTool --> ExecTool["ITool.Execute(callerId, params)"]
ExecTool --> Result{"Success?"}
Result --> |Yes| Continue["Continue conversation with result"]
Result --> |No| Error["Return error to AI"]
Continue --> End(["Done"])
Error --> End
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
Relationships among core interfaces and models:

```mermaid
classDiagram
class IPlugin {
+string Id
+GetName(language) string
+string Version
+GetDescription(language) string
+GetAuthor(language) string
+OnLoad() void
+OnStart() void
+OnStop() void
+OnUnload() void
}
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary~string,object~
+Execute(callerId, parameters) ToolResult
}
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+bool? SupportsToolCalls
+int? ContextWindowTokens
+bool? SupportsVision
+bool? SupportsAudio
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, token) IAsyncEnumerable~AIResponse~
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task~AIResponse~
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class ITimeStorage {
+Write~T~(key, timestamp, data) void
+Read~T~(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query~T~(key, range) TimeEntry[]T~~
+Query~T~(range) TimeEntry[]T~~
+QueryLatest~T~(key, limit) TimeEntry[]T~~
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search~T~(key, keyword, maxCount) TimeEntry[]T~~
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
+HasSummary~T~(key, timestamp, selector) bool
+QueryWithLevel~T~(key, level) TimeEntry[]T~~
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(ownerType, ownerId, noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(ownerType, ownerId, noteId) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
class IWorkflowPlugin {
+string PluginId
+RegisterTemplates() WorkflowTemplate[]
+InjectTransitions(template) void
}
class WorkflowTemplate {
+string Name
+string Description
+string[] States
+Transition[] Transitions
+string InitialState
+string[] TerminalStates
+Dictionary~string,RoleDefinition~ RoleDefinitions
+Dictionary~string,object~ Metadata
+ValidateRoleAssignments(assignments, out unsatisfied) bool
}
class Transition {
+string TransitionName
+string FromState
+string ToState
+Condition
+Action
+int TimeoutDays
+int Priority
+string[] RequiredRoles
+Dictionary~string,object~ Metadata
}
class WorkflowInstance {
+Guid Id
+Guid ProjectId
+string TemplateName
+string BusinessKey
+string CurrentState
+Guid[] CurrentTaskIds
+Dictionary~string,object~ StageOutputs
+string Status
+DateTime CreatedAt
+DateTime UpdatedAt
+DateTime LastProgressAt
+Guid CreatedBy
+Dictionary~string,object~ Metadata
+MarkProgress() void
}
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
}
class AIResponse {
+string Model
+string Content
+string Thinking
+ToolCall[] ToolCalls
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+bool Success
+string ErrorMessage
+bool IsStreamFinal
+bool HasToolCalls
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
}
class Language {
}
ITimeStorage --|> IStorage
IWorkflowPlugin --> WorkflowTemplate
WorkflowTemplate --> Transition
WorkflowEngine --> WorkflowTemplate
WorkflowEngine --> Transition
WorkflowEngine --> WorkflowInstance
IAIClient --> AIRequest
IAIClient --> AIResponse
ITool --> ToolDefinition
ITool --> ToolResult
IPlugin --> Language
```

**Diagram sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-34](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L34)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [Language.cs:1-191](file://src/SiliconLife.Core/Localization/Language.cs#L1-L191)

## Performance Considerations
- Prefer streaming responses for long-running AI calls to reduce latency and memory pressure.
- Use SupportsToolCalls to avoid unnecessary tool injection when unsupported by the provider.
- Leverage ContextWindowTokens for dynamic context trimming instead of fixed message limits.
- Batch storage writes and use time-range queries efficiently; avoid excessive small writes.
- Cache frequently accessed metadata (e.g., tool schemas) at the plugin layer.

## Troubleshooting Guide
Common issues and resolutions:
- Tool parameter parsing errors: Validate JSON Schema and ensure parameter types match expectations; inspect ToolResult.Failed messages.
- AI tool call failures: Confirm SupportsToolCalls=true and that tool names match ToolDefinition.Name; verify ITool.Execute handles all parameter variants.
- Streaming termination: Ensure IsStreamFinal is checked to finalize usage stats and close resources.
- Storage not found: Check IStorage.Exists and ITimeStorage.Exists before reads; handle null returns gracefully.
- Workflow blocked by roles: Review RequiredRoles and RoleDefinitions; ensure project role assignments satisfy minimum counts.

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)

## Conclusion
Silicon Life Collective exposes a cohesive set of interfaces enabling extensible tools, multi-provider AI clients, flexible storage backends, and robust workflow orchestration. By adhering to the documented contracts and best practices, developers can build reliable, localized, and secure extensions that integrate seamlessly with the host environment.