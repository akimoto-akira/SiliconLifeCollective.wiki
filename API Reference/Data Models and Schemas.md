# Data Models and Schemas

<cite>
**Referenced Files in This Document**
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs)
- [ProjectViewModel.cs](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs)
- [TaskViewModel.cs](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs)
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
This document provides comprehensive data model documentation for API request/response objects and view models used by the system. It covers:
- ToolDefinition schemas and parameter validation rules
- ToolCall request formats and execution parameters
- ToolResult response structures with success/error handling
- AIRequest/AIResponse models with message formats, context management, and streaming responses
- View models for web components: ChatViewModel, ProjectViewModel, PermissionViewModel, and TaskViewModel with property definitions and validation rules
- JSON schema definitions, serialization requirements, and data transformation patterns
- Examples of complete request/response cycles and validation scenarios

## Project Structure
The relevant models are organized into two primary layers:
- Core AI and Tools models: define the canonical request/response and tooling data structures
- Web App Models: define view models for rendering and UI interactions

```mermaid
graph TB
subgraph "Core AI"
AIReq["AIRequest.cs"]
AIResp["AIResponse.cs"]
Msg["Message.cs"]
ChatMsg["ChatMessage.cs"]
end
subgraph "Core Tools"
TDef["ToolDefinition.cs"]
TCall["ToolCall.cs"]
TResult["ToolResult.cs"]
end
subgraph "Web Models"
ChatVM["ChatViewModel.cs"]
ProjVM["ProjectViewModel.cs"]
PermVM["PermissionViewModel.cs"]
TaskVM["TaskViewModel.cs"]
end
AIReq --> Msg
AIReq --> ChatMsg
AIReq --> TDef
AIResp --> TCall
TCall --> TResult
ChatVM --> ChatMsg
ProjVM --> AIReq
PermVM --> AIReq
TaskVM --> AIResp
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatViewModel.cs:16-55](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L55)
- [ProjectViewModel.cs:16-73](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs#L16-L73)
- [PermissionViewModel.cs:20-846](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L846)
- [TaskViewModel.cs:16-50](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs#L16-L50)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)
- [ChatViewModel.cs:16-55](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L55)
- [ProjectViewModel.cs:16-73](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs#L16-L73)
- [PermissionViewModel.cs:20-846](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L846)
- [TaskViewModel.cs:16-50](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs#L16-L50)

## Core Components
This section documents the core data models used for AI requests/responses and tooling.

- AIRequest
  - Purpose: Encapsulates a single AI invocation request
  - Key properties:
    - Model: string
    - Messages: List of ChatMessage
    - Tools: Optional List of ToolDefinition
  - Methods:
    - AddMessage(role, content): convenience to append a message
  - Validation rules:
    - Model must be non-empty when sending
    - Messages must not be null; at least one message recommended
    - Tools may be null/empty to disable tool use
  - Serialization: Properties map directly to JSON fields
  - Transformation: ChatMessage list is converted to provider-specific format by IAIClient implementations

- AIResponse
  - Purpose: Encapsulates a single AI response
  - Key properties:
    - Model: string
    - Content: string
    - Thinking: optional chain-of-thought
    - ToolCalls: optional list of ToolCall
    - PromptTokens/CompletionTokens/TotalTokens: optional usage metrics
    - Success: bool
    - ErrorMessage: optional error message
    - IsStreamFinal: indicates final streaming chunk
    - HasToolCalls: computed property
  - Static helpers:
    - Successful(content, model?): returns a success response
    - Failed(errorMessage): returns a failure response
  - Streaming semantics:
    - Non-final chunks may omit usage metrics
    - Final chunk may include usage metrics
  - Validation rules:
    - Success=false implies ErrorMessage present
    - ToolCalls presence indicates tool-call intent/request
  - Serialization: JSON-compatible fields

- Message
  - Purpose: Lightweight message representation for AI conversations
  - Enum MessageRole: System, User, Assistant, Tool
  - Properties:
    - Role: MessageRole
    - Content: string
    - Thinking: optional
    - ToolCallId: optional
    - ToolCalls: optional
  - Helpers:
    - System(content)
    - ToolResultMessage(toolCallId, content)
    - AssistantWithToolCalls(content, toolCalls, thinking?)

- ToolDefinition
  - Purpose: Declares a tool’s name, description, and parameter schema
  - Properties:
    - Name: string
    - Description: string
    - Parameters: Dictionary<string, object> (JSON Schema)
  - Validation rules:
    - Name must be unique per request
    - Parameters must be a valid JSON Schema object
  - Serialization: Parameters serialized as-is; consumers interpret schema

- ToolCall
  - Purpose: Represents a tool call requested by the AI
  - Properties:
    - Id: string (unique per call)
    - Name: string (must match ToolDefinition.Name)
    - Arguments: Dictionary<string, object> (validated against ToolDefinition.Parameters)
  - Validation rules:
    - Id must be non-empty
    - Name must correspond to a declared tool
    - Arguments must conform to the tool’s schema

- ToolResult
  - Purpose: Encapsulates the result of executing a ToolCall
  - Properties:
    - Success: bool
    - Message: string (displayable to user)
    - Data: optional structured data
  - Static helpers:
    - Successful(message, data?)
    - Failed(message)
  - Validation rules:
    - Success=false implies Data is typically null
    - Message should be concise and actionable

- ChatMessage
  - Purpose: Persistent chat message with rich metadata
  - Properties:
    - Id, SenderId, ChannelId: Guid
    - Content: string
    - Timestamp: DateTime
    - Type: MessageType enum
    - ReadBy: List<Guid>
    - MentionedIds: List<Guid>
    - Role: MessageRole (for AI context)
    - ToolCallId: optional
    - ToolCallsJson: optional serialized ToolCalls
    - Thinking: optional
    - PromptTokens/CompletionTokens/TotalTokens: optional usage metrics
    - FileMetadata: optional
  - Validation rules:
    - Id defaults to new Guid; Timestamp defaults to now
    - Type determines UI rendering and persistence behavior
    - ToolCallId and ToolCallsJson maintain traceability between AI tool calls and results

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)

## Architecture Overview
The request/response flow integrates AI requests, tool orchestration, and streaming responses.

```mermaid
sequenceDiagram
participant Client as "Client"
participant API as "IAIClient"
participant Tools as "ToolManager"
participant Exec as "Executor"
Client->>API : "AIRequest"
API->>API : "Convert Messages to provider format"
API->>Client : "AIResponse (Content/Thinking)"
API->>Tools : "ToolCall(s)"
Tools->>Exec : "Execute tool with Arguments"
Exec-->>Tools : "ToolResult"
Tools-->>API : "ToolResult"
API-->>Client : "AIResponse (HasToolCalls=true)"
Client->>API : "ToolResult payload"
API-->>Client : "AIResponse (IsStreamFinal=true)"
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Detailed Component Analysis

### ToolDefinition and Parameter Validation
- Schema shape
  - Name: string (non-empty)
  - Description: string
  - Parameters: object (JSON Schema)
- Validation
  - Name uniqueness enforced per request
  - Parameters must be a valid JSON object schema
- Serialization
  - Parameters serialized as-is; consumers parse schema to validate arguments

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

### ToolCall and Execution Parameters
- Structure
  - Id: string
  - Name: string (must match ToolDefinition.Name)
  - Arguments: Dictionary<string, object>
- Validation
  - Id must be non-empty
  - Arguments validated against ToolDefinition.Parameters
- Execution
  - ToolManager resolves ToolDefinition by Name
  - Executor receives Arguments and returns ToolResult

```mermaid
classDiagram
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
}
ToolCall --> ToolDefinition : "resolved by Name"
ToolCall --> ToolResult : "produces"
```

**Diagram sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### ToolResult and Success/Error Handling
- Structure
  - Success: bool
  - Message: string (user-visible)
  - Data: optional structured data
- Helpers
  - Successful(message, data?)
  - Failed(message)
- Handling
  - On Success=false, treat Data as null or empty
  - Message should be localized and concise

**Section sources**
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### AIRequest and AIResponse
- AIRequest
  - Model: string
  - Messages: List<ChatMessage>
  - Tools: Optional List<ToolDefinition>
  - AddMessage(role, content): convenience method
- AIResponse
  - Model: string
  - Content: string
  - Thinking: optional
  - ToolCalls: optional List<ToolCall>
  - PromptTokens/CompletionTokens/TotalTokens: optional usage metrics
  - Success: bool
  - ErrorMessage: optional
  - IsStreamFinal: bool
  - HasToolCalls: computed
  - Helpers: Successful(content, model?), Failed(errorMessage)

```mermaid
classDiagram
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
+AddMessage(role, content)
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
+Successful(content, model)
+Failed(errorMessage)
}
AIRequest --> AIResponse : "produces"
AIRequest --> ToolDefinition : "declares"
AIResponse --> ToolCall : "contains"
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message and Context Management
- Message
  - Role: System, User, Assistant, Tool
  - Content: string
  - Thinking: optional
  - ToolCallId: optional
  - ToolCalls: optional
  - Helpers: System(content), ToolResultMessage(id, content), AssistantWithToolCalls(content, toolCalls, thinking?)
- ChatMessage
  - Extended metadata for persistence and UI
  - Role and Tool* fields help preserve context across tool executions

**Section sources**
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)

### View Models for Web Components

#### ChatViewModel
- Properties
  - Sessions: List<ChatSessionItem>
  - Messages: List<ChatMessage>
  - UserId: Guid
  - CurrentSessionId/CurrentBeingId: optional Guid
  - CurrentBeingName: string
  - ToolDisplayNames: Dictionary<string, string>
  - ActivityStatusNames: Dictionary<string, string>
- Notes
  - ToolDisplayNames and ActivityStatusNames are populated server-side for client-side rendering

**Section sources**
- [ChatViewModel.cs:16-55](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L55)

#### ProjectViewModel
- Properties
  - Projects: List<ProjectItem>
  - TotalCount, ActiveCount, ArchivedCount: computed
- ProjectItem
  - Id, Name, Description
  - CreatedAt, UpdatedAt
  - Status: "active"|"archived"
  - BeingCount
  - WorkflowTemplateName
  - GroupChatSessionId/ BroadcastChannelId: optional Guid
- Additional nested models
  - WorkflowDetailViewModel
  - WorkflowRoleItem, WorkflowBeingItem
  - WorkflowTransitionItem, WorkflowStateItem

**Section sources**
- [ProjectViewModel.cs:16-73](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs#L16-L73)

#### PermissionViewModel
- Purpose
  - Generates a default permission callback template code for a given BeingId
- Key behaviors
  - Builds a class implementing IPermissionCallback
  - Evaluates PermissionType across NetworkAccess, CommandLine, FileAccess
  - Uses localization for comments and summaries
- Generated logic
  - Network: host parsing, allow/deny lists, special cases
  - Command-line: OS-aware allow/deny prefixes and exact matches
  - File access: extension restrictions, path checks, user/system directories

**Section sources**
- [PermissionViewModel.cs:20-846](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L846)

#### TaskViewModel
- Properties
  - Tasks: List<TaskItem>
  - Filter: "all"|"pending"|"completed"
  - CurrentBeingId: optional Guid
- TaskItem
  - Id, Name
  - Status: "pending"|"in_progress"|"completed"
  - Progress: string percentage
  - CreatedAt, StartedAt?, CompletedAt?
  - AssignedTo: string
- Supporting models
  - TaskExecutionHistoryViewModel
  - TaskExecutionDetailViewModel (includes ToolDisplayNames)

**Section sources**
- [TaskViewModel.cs:16-50](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs#L16-L50)

### Conceptual Overview
The following diagram shows a typical request/response cycle with tool execution.

```mermaid
flowchart TD
Start(["Client sends AIRequest"]) --> Validate["Validate AIRequest<br/>Model, Messages, Tools"]
Validate --> Send["Send to IAIClient"]
Send --> Respond["Receive AIResponse<br/>Content/Thinking"]
Respond --> HasTools{"HasToolCalls?"}
HasTools --> |No| Done(["Complete"])
HasTools --> |Yes| Execute["Execute ToolCall<br/>Arguments validated"]
Execute --> Result["Produce ToolResult"]
Result --> Submit["Submit ToolResult back as AIRequest"]
Submit --> Final["Receive final AIResponse<br/>IsStreamFinal=true"]
Final --> Done
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
- AIRequest depends on:
  - ChatMessage for conversation history
  - ToolDefinition for tool declarations
- AIResponse depends on:
  - ToolCall for tool-call intents
  - ToolResult for tool execution outcomes
- Web Models depend on:
  - Core AI/Chat/Tools models for data binding and rendering

```mermaid
graph LR
AIReq["AIRequest"] --> ChatMsg["ChatMessage"]
AIReq --> TDef["ToolDefinition"]
AIResp["AIResponse"] --> TCall["ToolCall"]
TCall --> TResult["ToolResult"]
ChatVM["ChatViewModel"] --> ChatMsg
ProjVM["ProjectViewModel"] --> AIReq
PermVM["PermissionViewModel"] --> AIReq
TaskVM["TaskViewModel"] --> AIResp
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)
- [ChatViewModel.cs:16-55](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L55)
- [ProjectViewModel.cs:16-73](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs#L16-L73)
- [PermissionViewModel.cs:20-846](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L846)
- [TaskViewModel.cs:16-50](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs#L16-L50)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatMessage.cs:31-153](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L153)
- [ChatViewModel.cs:16-55](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L55)
- [ProjectViewModel.cs:16-73](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs#L16-L73)
- [PermissionViewModel.cs:20-846](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L846)
- [TaskViewModel.cs:16-50](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs#L16-L50)

## Performance Considerations
- Prefer minimal Messages in AIRequest to reduce token usage
- Use ToolDefinition Parameters to constrain argument shapes and avoid expensive retries
- Limit ToolCall.Arguments to only required fields
- For streaming, handle IsStreamFinal to batch usage metrics
- Cache ToolDisplayNames and ActivityStatusNames in view models to minimize server round-trips

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- AIRequest validation
  - Ensure Model is set and supported by the selected IAIClient
  - Verify Messages contains at least one entry
- ToolDefinition validation
  - Confirm Name uniqueness and Parameters validity
- ToolCall validation
  - Match Name to a declared ToolDefinition
  - Validate Arguments against Parameters schema
- ToolResult handling
  - On Success=false, rely on ErrorMessage and avoid interpreting Data
- AIResponse streaming
  - Accumulate partial Content until IsStreamFinal=true
  - Merge usage metrics from final chunk

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Conclusion
This document outlined the canonical data models for AI requests and responses, tool orchestration, and web view models. By adhering to the documented schemas, validation rules, and serialization patterns, clients can reliably integrate with the AI pipeline, manage tool calls, and render UI components efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### JSON Schema Definitions
- ToolDefinition.Parameters
  - Type: object (JSON Schema)
  - Example keys: title, type, properties, required, etc.
  - Consumers must validate ToolCall.Arguments against this schema
- ToolCall.Arguments
  - Type: object
  - Keys must match the schema properties defined by ToolDefinition.Parameters
- AIRequest.Messages
  - Array of objects with fields: role, content, thinking, tool_call_id, tool_calls
  - role must be one of: system, user, assistant, tool
- AIResponse
  - Fields: model, content, thinking, tool_calls, prompt_tokens, completion_tokens, total_tokens, success, error_message, is_stream_final

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Example Request/Response Cycles
- Basic chat
  - Client builds AIRequest with Model and Messages
  - IAIClient returns AIResponse.Content
- Tool-enabled chat
  - AIResponse.ToolCalls present
  - Client executes ToolCall.Arguments via ToolManager
  - Client submits ToolResult back as a new AIRequest
  - Final AIResponse.IsStreamFinal=true with usage metrics

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)