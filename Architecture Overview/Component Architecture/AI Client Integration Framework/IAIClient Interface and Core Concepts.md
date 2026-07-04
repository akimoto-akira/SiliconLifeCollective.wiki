# IAIClient Interface and Core Concepts

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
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
This document explains the IAIClient interface and core AI concepts used across the project to interact with multiple AI providers. It covers streaming mode capabilities, tool call support detection, context window management, vision/audio input support, and the chat/generate methods. It also documents the AIRequest and AIResponse data models, message handling, capability detection patterns, and provides guidance for implementing custom AI clients and best practices for handling provider differences.

## Project Structure
The AI subsystem is organized around a clean interface (IAIClient) and shared request/response types, with provider-specific implementations under a common namespace. Context management and tooling are provided by core utilities that orchestrate conversation history, token budgets, and tool execution loops.

```mermaid
graph TB
subgraph "Core"
IAIC["IAIClient"]
AReq["AIRequest"]
ARsp["AIResponse"]
Msg["Message + MessageRole"]
CMsg["ChatMessage"]
TDef["ToolDefinition"]
TCall["ToolCall"]
Ctx["ContextManager"]
end
subgraph "Providers"
Oll["OllamaClient"]
Dash["DashScopeClient"]
Long["LongCatClient"]
Qiniu["QiniuAIClient"]
end
IAIC --> AReq
IAIC --> ARsp
IAIC --> Msg
IAIC --> CMsg
IAIC --> TDef
IAIC --> TCall
Ctx --> IAIC
Ctx --> AReq
Ctx --> ARsp
Ctx --> CMsg
Ctx --> TDef
Ctx --> TCall
Oll ..|> IAIC
Dash ..|> IAIC
Long ..|> IAIC
Qiniu ..|> IAIC
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

## Core Components
- IAIClient: The central abstraction for all AI providers. It exposes endpoint/model metadata, capability flags, and both synchronous/asynchronous chat and generation APIs, including streaming.
- AIRequest: Encapsulates model selection, messages, and optional tools.
- AIResponse: Represents content, reasoning/thinking, tool calls, usage stats, success state, and stream finality.
- Message and MessageRole: Lightweight message primitives for assistant/tool interactions and thinking content.
- ChatMessage: Persistent chat message with role, tool call fields, multimodal fields (image/audio), and token accounting.
- ToolDefinition and ToolCall: Standardized tool schema and invocation representation.
- ContextManager: Orchestrates building requests from conversation history, applying token-budget trimming when available, injecting system/context layers, and managing tool-call loops.

Key responsibilities:
- Capability detection via IAIClient properties (StreamingMode, SupportsToolCalls, ContextWindowTokens, SupportsVision, SupportsAudio).
- Request assembly with layered context and token-aware trimming.
- Streaming consumption and final chunk handling.
- Tool call round-trips: assistant returns ToolCalls → execute tools → feed results back until plain text response.

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)

## Architecture Overview
The architecture separates concerns between:
- Provider-agnostic contracts (IAIClient, AIRequest, AIResponse, Message, ToolDefinition, ToolCall).
- Provider-specific adapters (OllamaClient, DashScopeClient, LongCatClient, QiniuAIClient).
- Orchestration layer (ContextManager) that builds requests, manages context windows, and drives tool-call loops.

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
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
+bool Success
+string ErrorMessage
+bool IsStreamFinal
+bool HasToolCalls
}
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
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
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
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
+HasWork : bool
+Session : SessionBase?
-BuildRequest(...)
-AddMessagesWithinBudget(...)
}
IAIClient <|-- OllamaClient
IAIClient <|-- DashScopeClient
IAIClient <|-- LongCatClient
IAIClient <|-- QiniuAIClient
ContextManager --> IAIClient : "uses"
ContextManager --> AIRequest : "builds"
ContextManager --> AIResponse : "consumes"
ContextManager --> ChatMessage : "reads/writes"
ContextManager --> ToolDefinition : "injects"
ContextManager --> ToolCall : "parses/executes"
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

## Detailed Component Analysis

### IAIClient Interface
Responsibilities:
- Expose provider metadata: Endpoint, DefaultModel.
- Declare capabilities:
  - StreamingMode: true/false/null indicates required or preferred streaming behavior.
  - SupportsToolCalls: whether function calling is supported; false prevents tool injection.
  - ContextWindowTokens: maximum tokens per request; null falls back to legacy limits.
  - SupportsVision/SupportsAudio: multimodal input support flags.
- Provide chat APIs:
  - Synchronous and asynchronous Chat over AIRequest.
  - Convenience Chat over strings (single user or system+user).
  - Streaming ChatStreamAsync returning incremental AIResponse chunks.
- Provide generation APIs:
  - Generate/GenerateAsync for non-chat endpoints or simple prompts.

Implementation notes:
- Streaming responses must yield incremental chunks and a final chunk with IsStreamFinal set to true and usage statistics.
- When SupportsToolCalls is false, callers should not inject ToolDefinitions.

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)

### AIRequest and AIResponse Models
AIRequest:
- Model selection and list of ChatMessage.
- Optional Tools list for function calling.
- Helper AddMessage to append messages easily.

AIResponse:
- Content and optional Thinking (reasoning).
- ToolCalls for function calling.
- Token usage counters and success/error state.
- IsStreamFinal to mark the last streaming chunk.
- HasToolCalls convenience property.

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message Handling and Multimodal Fields
Message and MessageRole:
- Lightweight primitives for assistant/tool interactions and thinking content.
- Static helpers to create tool result and assistant-with-tool-calls messages.

ChatMessage:
- Full-fledged persistent message with role, tool call fields, multimodal fields (ImageUrl, ImageData), and token accounting.
- Used by ContextManager to build provider requests and by persistence layers.

Multimodal handling:
- If SupportsVision is true, image_url content blocks can be included; otherwise images degrade to text-only content.
- Audio support follows similar logic via SupportsAudio.

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)

### Context Management and Token Budget Trimming
ContextManager orchestrates:
- Loading recent history into context.
- Detecting continuation from previous tool-call loops.
- Building AIRequest with layered context:
  - SystemCore (always preserved).
  - ScenarioContext (always preserved).
  - ToolDefinitions (when supported).
  - RecentMessages (sliding window).
  - Memory/Knowledge/ProjectInfo contexts (budget-dependent).
- Token-budget-based trimming when ContextWindowTokens is known:
  - Reserves output budget (e.g., 20%).
  - Estimates tokens for messages and tool definitions.
  - Adds messages newest-first within budget.
- Legacy fallback using MaxContextMessages when ContextWindowTokens is unknown.
- Vision degradation when SupportsVision is not true.

```mermaid
flowchart TD
Start(["BuildRequest"]) --> LoadHistory["Load History Messages"]
LoadHistory --> FetchUnread["Fetch Unread Messages"]
FetchUnread --> DetectCont["Detect Continuation From History"]
DetectCont --> AssembleSystem["Assemble SystemCore + ScenarioContext"]
AssembleSystem --> CheckBudget{"ContextWindowTokens > 0?"}
CheckBudget --> |Yes| EstimateCore["Estimate Tokens for System + Tools"]
EstimateCore --> AddOptional["Add ProjectInfo/Knowledge/Memory if budget allows"]
AddOptional --> AddRecent["Add Recent Messages Within Budget"]
AddRecent --> AttachTools["Attach Tool Definitions"]
AttachTools --> Done(["Return AIRequest"])
CheckBudget --> |No| LegacyPath["Legacy: add all context layers and messages"]
LegacyPath --> AttachTools
```

**Diagram sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)

**Section sources**
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)

### Tool Call Support Detection and Execution Loop
Detection:
- IAIClient.SupportsToolCalls controls whether ToolDefinitions are injected.
- AIResponse.HasToolCalls indicates whether the assistant requested tool execution.

Execution loop:
- Assistant returns ToolCalls → execute tools → send Tool result messages back → continue until plain text response.

Best practices:
- Always check SupportsToolCalls before injecting tools.
- Handle partial streaming tool_calls by accumulating across chunks.
- Map arguments appropriately per provider (some return objects, some JSON strings).

**Section sources**
- [IAIClient.cs:39-47](file://src/SiliconLife.Core/AI/IAIClient.cs#L39-L47)
- [AIResponse.cs:75-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L75-L77)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

### Provider Implementations and Patterns

#### OllamaClient
Capabilities:
- StreamingMode: null (both supported, streaming preferred).
- SupportsToolCalls: true.
- ContextWindowTokens: auto-detected by model name mapping or user override.
- SupportsVision: determined by model name mapping.
- SupportsAudio: null.

Behavior highlights:
- Maps internal ChatMessage to native Ollama format.
- Handles tool_calls in both directions.
- Streaming yields incremental chunks and final chunk with usage stats.
- Generation uses /api/generate endpoint.

**Section sources**
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)

#### DashScopeClient
Capabilities:
- StreamingMode: null.
- SupportsToolCalls: true.
- ContextWindowTokens: mapped by model name.
- SupportsVision: mapped by model name.
- SupportsAudio: null.

Behavior highlights:
- OpenAI-compatible API with Bearer token auth.
- Two-layer rate control: self-imposed interval and server 429 retry with exponential backoff.
- Streaming supports reasoning_content and accumulated tool_calls.

**Section sources**
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)

#### LongCatClient
Capabilities:
- StreamingMode: null.
- SupportsToolCalls: true.
- ContextWindowTokens: mapped by model name or user override.
- SupportsVision: based on model name keywords.
- SupportsAudio: null.

Behavior highlights:
- OpenAI-compatible API with Bearer token auth.
- Streaming and tool_calls accumulation similar to other providers.

**Section sources**
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)

#### QiniuAIClient
Capabilities:
- StreamingMode: null.
- SupportsToolCalls: true.
- ContextWindowTokens: mapped by model name or user override.
- SupportsVision: based on model name keywords.
- SupportsAudio: null.

Behavior highlights:
- OpenAI-compatible API with Bearer token auth.
- Streaming and tool_calls accumulation consistent with peers.

**Section sources**
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

### Streaming Sequence Example
```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "IAIClient"
participant Stream as "Provider Stream"
Caller->>Client : ChatStreamAsync(request)
Client->>Stream : POST with Stream=true
Stream-->>Client : delta chunks (content/reasoning/tool_calls)
Client-->>Caller : AIResponse{Content, Thinking, ToolCalls?, IsStreamFinal=false}
Stream-->>Client : final chunk with usage
Client-->>Caller : AIResponse{IsStreamFinal=true, Usage}
```

**Diagram sources**
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

## Dependency Analysis
- IAIClient depends on AIRequest, AIResponse, Message, ChatMessage, ToolDefinition, ToolCall.
- ContextManager depends on IAIClient and orchestrates request building and tool loops.
- Provider implementations depend on IAIClient and map internal types to provider-specific formats.

```mermaid
graph LR
IAIC["IAIClient"] --> AReq["AIRequest"]
IAIC --> ARsp["AIResponse"]
IAIC --> Msg["Message"]
IAIC --> CMsg["ChatMessage"]
IAIC --> TDef["ToolDefinition"]
IAIC --> TCall["ToolCall"]
Ctx["ContextManager"] --> IAIC
Ctx --> AReq
Ctx --> ARsp
Ctx --> CMsg
Ctx --> TDef
Ctx --> TCall
Oll["OllamaClient"] --> IAIC
Dash["DashScopeClient"] --> IAIC
Long["LongCatClient"] --> IAIC
Qiniu["QiniuAIClient"] --> IAIC
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)

## Performance Considerations
- Prefer streaming for long responses to reduce latency and memory pressure.
- Use ContextWindowTokens to enable token-budget trimming; this avoids sending oversized prompts and reduces cost.
- Respect provider rate limits; DashScopeClient demonstrates two-layer rate control.
- Avoid unnecessary tool definitions when SupportsToolCalls is false to save tokens.
- For multimodal inputs, only include images/audio when SupportsVision/SupportsAudio is true.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Provider still loading: Some clients handle transient “model loading” states and retry automatically.
- Rate limiting: Implement retries with backoff; DashScopeClient shows 429 handling.
- Streaming cancellation: Ensure cancellation tokens are propagated and streams are disposed properly.
- Tool call argument parsing: Some providers return arguments as objects, others as JSON strings; normalize accordingly.
- Vision degradation: If SupportsVision is false, ensure images are converted to text descriptions before sending.

**Section sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [LongCatClient.cs:200-244](file://src/SiliconLife.Common/AI/LongCatClient.cs#L200-L244)
- [QiniuAIClient.cs:205-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L205-L249)

## Conclusion
The IAIClient interface abstracts diverse AI providers behind a unified contract, enabling consistent streaming, tool calling, and multimodal support. ContextManager leverages capability flags and token budgets to assemble efficient requests and manage conversation continuity. Provider implementations follow consistent patterns for mapping messages, handling streaming, and parsing tool calls, making it straightforward to add new clients while maintaining robust behavior across different providers.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing a Custom AI Client
Steps:
- Implement IAIClient with accurate capability flags:
  - StreamingMode: null if both modes supported; true/false if restricted.
  - SupportsToolCalls: true if function calling is supported.
  - ContextWindowTokens: provide an estimate or null to fall back to legacy trimming.
  - SupportsVision/SupportsAudio: reflect actual model capabilities.
- Implement Chat/ChatAsync and ChatStreamAsync:
  - Build provider-specific request bodies from AIRequest.
  - For streaming, yield incremental AIResponse chunks and a final chunk with IsStreamFinal and usage.
- Implement Generate/GenerateAsync if applicable.
- Map MessageRole and tool calls correctly; handle argument serialization differences.
- Add error handling, timeouts, and retries where appropriate.

Best practices:
- Normalize tool call arguments to Dictionary<string, object>.
- Preserve Thinking/reasoning content when present.
- Honor cancellation tokens in streaming paths.
- Log meaningful diagnostics for debugging provider interactions.

**Section sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [DashScopeClient.cs:97-934](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L934)
- [LongCatClient.cs:80-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L665)
- [QiniuAIClient.cs:80-670](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L670)
- [OllamaClient.cs:124-788](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L788)