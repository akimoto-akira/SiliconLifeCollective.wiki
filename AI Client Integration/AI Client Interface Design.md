# AI Client Interface Design

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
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
This document explains the IAIClient interface design and its surrounding models, focusing on how chat and generation methods are defined, how capability detection properties guide behavior, and how streaming versus non-streaming modes are handled. It also documents the AIRequest and AIResponse models, their structure, and usage patterns, and provides guidance for implementing custom AI clients that extend this interface.

## Project Structure
The IAIClient contract and related types live in the core project, while concrete client implementations (e.g., Ollama, DashScope) reside in a shared common module. Context management logic that consumes IAIClient is implemented in the core as well.

```mermaid
graph TB
subgraph "Core"
A["IAIClient.cs"]
B["AIRequest.cs"]
C["AIResponse.cs"]
D["Message.cs"]
E["ChatMessage.cs"]
F["ToolCall.cs"]
G["ToolDefinition.cs"]
H["ContextManager.cs"]
end
subgraph "Common Implementations"
I["OllamaClient.cs"]
J["DashScopeClient.cs"]
end
A --> B
A --> C
A --> D
B --> E
B --> G
C --> F
H --> A
I --> A
J --> A
```

**Diagram sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [OllamaClient.cs:124-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L789)
- [DashScopeClient.cs:97-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L200)

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [OllamaClient.cs:124-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L789)
- [DashScopeClient.cs:97-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L200)

## Core Components
This section defines the core interface contract and data models used by all AI clients.

### IAIClient Contract
- Endpoint: The base URL of the AI service.
- DefaultModel: The default model name to use when none is specified.
- StreamingMode: Capability flag indicating streaming support semantics:
  - true: streaming-only
  - false: non-streaming-only
  - null: both supported; prefer streaming
- SupportsToolCalls: Whether tool calling is supported:
  - true: tools can be injected
  - false: skip tool injection
  - null: unknown; assume supported by default
- ContextWindowTokens: Model context window size in tokens (input + output). Used for token-budget-based trimming.
- SupportsVision: Whether image input is supported.
- SupportsAudio: Whether audio input is supported.

Methods:
- Chat(AIRequest): Non-streaming chat request returning a single response.
- ChatAsync(AIRequest): Asynchronous non-streaming chat.
- ChatStreamAsync(AIRequest, CancellationToken): Streaming chat yielding incremental responses.
- Chat(userMessage), ChatAsync(userMessage): Convenience overloads with a single user message.
- Chat(systemPrompt, userMessage), ChatAsync(systemPrompt, userMessage): Convenience overloads with system prompt.
- Generate(prompt), GenerateAsync(prompt): Non-chat generation endpoint.
- Generate(systemPrompt, prompt), GenerateAsync(systemPrompt, prompt): Generation with system prompt.

Usage notes:
- Streaming vs non-streaming: If StreamingMode is null, callers should prefer streaming via ChatStreamAsync. If true or false, callers must adhere to the indicated mode.
- Tool calls: When SupportsToolCalls is false, tool definitions should not be included in requests.
- Context window: When ContextWindowTokens is provided, consumers may implement token-aware context trimming.

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)

### AIRequest Model
- Model: Target model name.
- Messages: Ordered list of ChatMessage entries forming the conversation.
- Tools: Optional list of ToolDefinition objects describing available functions.

Convenience:
- AddMessage(role, content): Adds a new message to the conversation.

Notes:
- IAIClient implementations convert ChatMessage into provider-specific formats.
- Tool definitions are serialized alongside messages when supported.

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)

### AIResponse Model
- Model: Model used for generation.
- Content: Generated text content.
- Thinking: Optional reasoning/thinking content.
- ToolCalls: Optional list of ToolCall objects if the model requested function execution.
- PromptTokens, CompletionTokens, TotalTokens: Token usage statistics.
- Success: Indicates whether the request succeeded.
- ErrorMessage: Error details when unsuccessful.
- IsStreamFinal: Marks the final chunk in a stream.

Helpers:
- Successful(content, model): Factory for successful responses.
- Failed(errorMessage): Factory for failed responses.
- HasToolCalls: Convenience property to check for tool call presence.

**Section sources**
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message Types and Roles
- MessageRole enum: System, User, Assistant, Tool.
- Message class: Represents a message with role, content, optional thinking, tool call references, and assistant tool calls.

These types underpin the conversation structure and tool call loop.

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

### ChatMessage (Conversation Entry)
- Identifiers and metadata: Id, SenderId, ChannelId, Timestamp, Type, ReadBy, MentionedIds.
- Role: MessageRole for AI context.
- ToolCallId, ToolCallsJson: For tool result and assistant tool call serialization.
- Thinking: Chain-of-thought content from AI.
- ImageUrl, ImageData: Multimodal inputs for vision/audio-capable models.
- Token counts: PromptTokens, CompletionTokens, TotalTokens for assistant messages.

Used by ContextManager to build AIRequest and manage context windows.

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)

### Tool Call and Definition
- ToolDefinition: Name, Description, Parameters (JSON schema).
- ToolCall: Id, Name, Arguments (dictionary).

These types enable function/tool calling across providers.

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Architecture Overview
The IAIClient abstraction decouples application logic from specific AI providers. ContextManager composes requests using ChatMessage history and capability flags exposed by IAIClient. Concrete clients (e.g., OllamaClient, DashScopeClient) translate the generic request into provider-specific payloads and handle streaming/non-streaming responses.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+bool? SupportsToolCalls
+int? ContextWindowTokens
+bool? SupportsVision
+bool? SupportsAudio
+AIResponse Chat(AIRequest)
+Task~AIResponse~ ChatAsync(AIRequest)
+IAsyncEnumerable~AIResponse~ ChatStreamAsync(AIRequest, CancellationToken)
+AIResponse Chat(string)
+Task~AIResponse~ ChatAsync(string)
+AIResponse Chat(string, string)
+Task~AIResponse~ ChatAsync(string, string)
+AIResponse Generate(string)
+Task~AIResponse~ GenerateAsync(string)
+AIResponse Generate(string, string)
+Task~AIResponse~ GenerateAsync(string, string)
}
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
+AddMessage(MessageRole, string)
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
class ChatMessage {
+Guid Id
+Guid SenderId
+Guid ChannelId
+string Content
+DateTime Timestamp
+MessageType Type
+Guid[] ReadBy
+Guid[] MentionedIds
+MessageRole Role
+string ToolCallId
+string ToolCallsJson
+string Thinking
+string ImageUrl
+string ImageData
+int PromptTokens
+int CompletionTokens
+int TotalTokens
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
class ContextManager {
-IAIClient _aiClient
+BuildRequest(...)
}
class OllamaClient
class DashScopeClient
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
AIRequest --> ChatMessage : "contains"
AIRequest --> ToolDefinition : "optional"
AIResponse --> ToolCall : "optional"
ContextManager --> IAIClient : "uses"
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [OllamaClient.cs:124-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L789)
- [DashScopeClient.cs:97-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L200)

## Detailed Component Analysis

### IAIClient Methods and Semantics
- Chat/ChatAsync: Build an AIRequest and return a complete AIResponse. Implementations may internally choose streaming or non-streaming transport based on provider capabilities.
- ChatStreamAsync: Yields incremental AIResponse chunks. Each chunk contains only the delta content. The final chunk sets IsStreamFinal = true and may include usage stats.
- Generate/GenerateAsync: Non-chat endpoints (e.g., /api/generate). Useful for providers without chat API.

Streaming vs non-streaming decision:
- If StreamingMode == null, prefer streaming.
- If StreamingMode == true, require streaming.
- If StreamingMode == false, require non-streaming.

Tool call support:
- If SupportsToolCalls == false, do not inject ToolDefinition into requests.
- If SupportsToolCalls == true or null, include ToolDefinition when available.

Context window management:
- If ContextWindowTokens > 0, consumers may apply token-budget trimming to fit within the model’s capacity.
- If null, fallback to legacy limits (e.g., fixed message count).

**Section sources**
- [IAIClient.cs:32-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L32-L73)
- [IAIClient.cs:76-157](file://src/SiliconLife.Core/AI/IAIClient.cs#L76-L157)

### AIRequest and AIResponse Usage Patterns
- Construct AIRequest with a model and populate Messages in order (system, user, assistant, tool).
- Optionally attach Tools to enable function calling.
- On response, inspect Content, Thinking, ToolCalls, and token metrics. Use HasToolCalls to decide next steps in a tool-call loop.
- In streaming, accumulate content and finalize when IsStreamFinal is true.

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Context Management and Token Budgeting
ContextManager builds AIRequest from session history and various context layers. It uses IAIClient.ContextWindowTokens to determine whether to apply token-budget trimming. It also respects SupportsToolCalls and SupportsVision when assembling messages.

Key behaviors:
- Layers priority: SystemCore, ScenarioContext, ToolDefinitions, RecentMessages, MemoryContext, KnowledgeContext, ProjectInfoContext.
- Token budget: Reserve a portion for output; estimate tokens per message; trim oldest messages first.
- Vision handling: If SupportsVision != true, strip image fields from messages before sending.

```mermaid
flowchart TD
Start(["Build Request"]) --> CheckBudget["Check IAIClient.ContextWindowTokens"]
CheckBudget --> |Has value| TokenBudget["Compute input/output budgets"]
CheckBudget --> |Null| Legacy["Legacy message window"]
TokenBudget --> AddSystem["Add SystemCore + ScenarioContext"]
AddSystem --> EstimateTools["Estimate ToolDefinition tokens"]
EstimateTools --> AddOptional["Add Project/Knowledge/Memory within budget"]
AddOptional --> AddMessages["Add recent messages within budget"]
AddMessages --> AttachTools["Attach ToolDefinitions if supported"]
AttachTools --> End(["Return AIRequest"])
Legacy --> AddAll["Add memory/knowledge/project info"]
AddAll --> HandleVision["Strip images if no vision support"]
HandleVision --> AttachToolsLegacy["Attach ToolDefinitions if supported"]
AttachToolsLegacy --> End
```

**Diagram sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)
- [ContextManager.cs:768-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L768-L800)

**Section sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)
- [ContextManager.cs:768-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L768-L800)

### Example Implementations

#### OllamaClient
- StreamingMode: null (both supported; prefer streaming).
- SupportsToolCalls: true.
- ContextWindowTokens: Derived from model mapping or override.
- SupportsVision: Determined by model name mapping.
- Implements Chat, ChatAsync, ChatStreamAsync, and Generate variants.
- Maps internal ChatMessage to provider-specific format and handles tool_calls.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "OllamaClient"
participant Provider as "Ollama API"
Caller->>Client : ChatStreamAsync(request)
Client->>Provider : POST /api/chat (stream=true)
Provider-->>Client : JSON lines (content, tool_calls, done)
Client-->>Caller : AIResponse chunks (IsStreamFinal=false)
Provider-->>Client : Final line (done=true, usage)
Client-->>Caller : Final AIResponse (IsStreamFinal=true, usage, tool_calls)
```

**Diagram sources**
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

**Section sources**
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClient.cs:725-787](file://src/SiliconLife.Common/AI/OllamaClient.cs#L725-L787)

#### DashScopeClient
- StreamingMode: null (both supported; prefer streaming).
- SupportsToolCalls: true.
- ContextWindowTokens: Mapped from known Qwen models.
- SupportsVision: Based on model name mapping.
- Implements Chat, ChatAsync, and streaming support similar to OllamaClient.

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClient.cs:178-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L178-L200)

### Implementing a Custom AI Client
To implement a custom IAIClient:
- Provide Endpoint and DefaultModel.
- Set StreamingMode according to provider constraints.
- Set SupportsToolCalls based on provider function-calling support.
- Set ContextWindowTokens if known; otherwise leave null to allow fallback behavior.
- Set SupportsVision and SupportsAudio based on model capabilities.
- Implement Chat/ChatAsync to send a non-streaming request and return AIResponse.
- Implement ChatStreamAsync to yield incremental AIResponse chunks and mark the final chunk with IsStreamFinal = true.
- Implement Generate/GenerateAsync for non-chat endpoints if applicable.
- Convert AIRequest.Messages (ChatMessage) to provider-specific message format.
- Map ToolDefinition to provider tool schema and parse ToolCall from responses.

Best practices:
- Respect SupportsToolCalls by omitting tools when false.
- Honor SupportsVision by stripping image fields when false.
- Use ContextWindowTokens to inform upper-layer trimming strategies.
- Ensure consistent token accounting in AIResponse for auditing.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The following diagram shows key dependencies between the interface, models, context manager, and concrete clients.

```mermaid
graph LR
IAIC["IAIClient.cs"] --> ARQ["AIRequest.cs"]
IAIC --> ARS["AIResponse.cs"]
ARQ --> CM["ChatMessage.cs"]
ARQ --> TD["ToolDefinition.cs"]
ARS --> TC["ToolCall.cs"]
CM --> MSG["Message.cs"]
CTX["ContextManager.cs"] --> IAIC
OLL["OllamaClient.cs"] --> IAIC
DS["DashScopeClient.cs"] --> IAIC
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [OllamaClient.cs:124-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L789)
- [DashScopeClient.cs:97-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L200)

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [OllamaClient.cs:124-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L789)
- [DashScopeClient.cs:97-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L200)

## Performance Considerations
- Prefer streaming when possible to reduce latency and improve responsiveness.
- Use ContextWindowTokens to avoid exceeding provider limits and minimize unnecessary retries.
- Avoid injecting tool definitions when SupportsToolCalls is false to reduce payload size.
- Strip multimodal fields when unsupported to keep requests compact.
- Record token usage for monitoring and cost control.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Model still loading: Some providers signal pending load; retry after delay.
- Rate limiting: Implement exponential backoff and self-imposed rate controls.
- Timeouts: Configure appropriate timeouts and consider streaming for long generations.
- Tool call parsing: Validate provider-specific argument formats (object vs string) and map accordingly.
- Vision/audio mismatch: Ensure SupportsVision/SupportsAudio flags align with actual model capabilities.

**Section sources**
- [OllamaClient.cs:259-284](file://src/SiliconLife.Common/AI/OllamaClient.cs#L259-L284)
- [DashScopeClient.cs:178-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L178-L200)

## Conclusion
The IAIClient interface provides a clean, extensible contract for integrating diverse AI providers. Its capability detection properties guide higher-level systems like ContextManager to assemble optimal requests, respect provider constraints, and manage context efficiently. By adhering to the interface and modeling conventions, custom clients can seamlessly plug into the ecosystem and leverage streaming, tool calling, and multimodal features where supported.