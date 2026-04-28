# AI Integration

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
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
This document explains the AI integration system powering silicon beings’ conversational abilities. It covers the AI client abstraction layer, the pluggable factory pattern for AI providers, configuration management, context management for conversation history, message processing workflows, and streaming response handling. It also documents integrations with DashScope and Ollama clients, including authentication, request formatting, and response parsing. Practical examples demonstrate configuration, context management patterns, and error handling strategies, along with the AI request/response cycle, message formatting standards, and performance optimization techniques for real-time conversations.

## Project Structure
The AI integration spans three layers:
- Core abstractions and orchestration live in the Core project.
- Provider-specific clients live in the Common project.
- Pluggable factories and UI-friendly configuration live in the Default project.

```mermaid
graph TB
subgraph "Core"
IAIC["IAIClient.cs"]
IFactory["IAIClientFactory.cs"]
Req["AIRequest.cs"]
Resp["AIResponse.cs"]
Ctx["ContextManager.cs"]
Msg["Message.cs"]
TCall["ToolCall.cs"]
TDef["ToolDefinition.cs"]
TRes["ToolResult.cs"]
CfgAttr["AIClientConfigAttribute.cs"]
CfgMgr["Config.cs"]
end
subgraph "Common"
DS["DashScopeClient.cs"]
OL["OllamaClient.cs"]
end
subgraph "Default"
DSCF["DashScopeClientFactory.cs"]
OLDF["OllamaClientFactory.cs"]
end
IAIC --> DS
IAIC --> OL
IFactory --> DSCF
IFactory --> OLDF
Ctx --> IAIC
Ctx --> Req
Ctx --> Resp
Ctx --> TCall
Ctx --> TDef
DSCF --> DS
OLDF --> OL
CfgMgr --> CfgAttr
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

## Core Components
- AI client abstraction: Defines the contract for chat, streaming, and generation APIs, including model selection and streaming mode hints.
- Factory abstraction: Provides a uniform way to create AI clients from configuration dictionaries and to expose UI metadata for dynamic forms.
- Request/response models: Standardized structures for messages, tool definitions, tool calls/results, and AI responses.
- Context manager: Orchestrates conversation history, system prompts, memory context, tool call loops, and streaming delivery.

Key responsibilities:
- IAIClient: Unified interface for DashScope and Ollama clients.
- IAIClientFactory: Factory interface and provider-specific factories for DashScope and Ollama.
- AIRequest/AIResponse: Message list, tool definitions, and parsed response fields.
- ContextManager: Builds requests, manages history, executes tool calls, streams responses, and records token usage.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)

## Architecture Overview
The system uses a layered architecture:
- Application orchestrates conversations via ContextManager.
- ContextManager builds AIRequest and delegates to IAIClient.
- IAIClient implementations (DashScopeClient, OllamaClient) handle provider-specific serialization, authentication, and response parsing.
- IAIClientFactory creates clients from configuration and exposes UI metadata.
- Tool definitions and results enable function-calling workflows.

```mermaid
sequenceDiagram
participant App as "Application"
participant Ctx as "ContextManager"
participant Fac as "IAIClientFactory"
participant Cli as "IAIClient"
participant Prov as "Provider API"
App->>Ctx : "ThinkOnChat/Stream"
Ctx->>Ctx : "BuildRequest()"
Ctx->>Fac : "CreateClient(config)"
Fac-->>Ctx : "IAIClient"
Ctx->>Cli : "Chat/ChatAsync/ChatStreamAsync"
Cli->>Prov : "HTTP request (JSON)"
Prov-->>Cli : "HTTP response (JSON)"
Cli-->>Ctx : "AIResponse"
Ctx-->>App : "Deliver output/stream chunks"
```

**Diagram sources**
- [ContextManager.cs:564-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L753)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:147-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L147-L200)
- [OllamaClient.cs:167-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L167-L242)

## Detailed Component Analysis

### AI Client Abstraction Layer
- Purpose: Provide a unified interface for chat, streaming, and generation across providers.
- Key capabilities:
  - Chat and ChatAsync for non-streaming.
  - ChatStreamAsync for incremental token delivery.
  - Overloads for convenience (single message, system + user).
  - Generate and GenerateAsync for non-chat providers (e.g., Ollama generate).
  - StreamingMode hint: true/false/null indicating mandatory/non-streaming/both.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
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
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

### Factory Pattern Implementation
- IAIClientFactory defines:
  - CreateClient(config) to instantiate a provider client.
  - GetConfigKeysMetadata(language) for UI labels.
  - GetConfigKeyOptions(key, currentConfig, language) for dropdown options.
- DashScopeClientFactory:
  - Region-to-endpoint mapping and model discovery via API.
  - Dynamic model list with localized names; fallback to curated list.
- OllamaClientFactory:
  - Reads endpoint and model from config.
  - Attempts to fetch available models from /api/tags.

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)

### Configuration Management
- Config singleton manages loading/saving configuration with converters and naming policy.
- AIClientConfigAttribute marks properties that apply only to specific client types and controls ordering in UI.
- Factories supply localized labels and optional values for dynamic configuration forms.

Practical tips:
- Use AIClientConfigAttribute to scope provider-specific settings.
- Populate Config.Instance.Data and call SaveConfig/LoadConfig to persist changes.
- Use factories’ GetConfigKeysMetadata and GetConfigKeyOptions to drive UI.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [DashScopeClientFactory.cs:88-157](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L88-L157)
- [OllamaClientFactory.cs:51-114](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L51-L114)

### Context Management System
- Maintains a sliding window of recent messages and augments with system prompts, common guidelines, and memory context.
- Supports tool call loops: when AI responds with tool calls, ContextManager executes tools, appends results, and continues until a plain-text response.
- Streaming support: emits incremental chunks to IM layer; aggregates final stats and tool calls.
- Token usage auditing: records prompt/completion/total tokens per request.

```mermaid
flowchart TD
Start(["Start"]) --> Build["Build AIRequest<br/>+ system prompts<br/>+ memory context<br/>+ tools"]
Build --> Call["Call IAIClient.Chat/ChatAsync"]
Call --> Decision{"Has tool calls?"}
Decision --> |Yes| Exec["Execute tools<br/>Append Tool messages"]
Exec --> Call
Decision --> |No| Finalize["Add Assistant message<br/>Commit read<br/>Record token usage"]
Finalize --> End(["End"])
```

**Diagram sources**
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)

**Section sources**
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### DashScope Integration
- Authentication: Bearer token via Authorization header.
- Request format: OpenAI-compatible chat completions payload with optional tools.
- Streaming: SSE-like format with “data:” lines; accumulates tool_calls across chunks; final chunk carries usage.
- Parsing: Non-streaming response includes content, reasoning content, tool_calls, and usage; streaming yields incremental deltas.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant DS as "DashScopeClient"
participant API as "DashScope API"
Ctx->>DS : "ChatAsync(AIRequest)"
DS->>API : "POST /compatible-mode/v1/chat/completions"
API-->>DS : "200 OK (JSON)"
DS-->>Ctx : "AIResponse (content/thinking/tool_calls/usage)"
Ctx->>DS : "ChatStreamAsync(AIRequest)"
DS->>API : "POST (stream=true)"
API-->>DS : "data : {...} (multiple)"
DS-->>Ctx : "IAsyncEnumerable<AIResponse>"
```

**Diagram sources**
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L156-L200)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L207-L391)
- [DashScopeClient.cs:595-641](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L595-L641)

**Section sources**
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)

### Ollama Integration
- Authentication: No auth header; relies on local endpoint.
- Request format: Native Ollama chat payload with optional tools; supports streaming via /api/chat.
- Streaming: Line-delimited JSON chunks; final chunk indicates Done; tool_calls accumulation handled.
- Model loading: Special handling for “done_reason: load” to signal retry.
- Generation: Separate /api/generate for non-chat tasks.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant OL as "OllamaClient"
participant API as "Ollama API"
Ctx->>OL : "ChatAsync(AIRequest)"
OL->>API : "POST /api/chat"
API-->>OL : "200 OK (JSON)"
OL-->>Ctx : "AIResponse (content/thinking/tool_calls)"
Ctx->>OL : "ChatStreamAsync(AIRequest)"
OL->>API : "POST /api/chat (stream)"
API-->>OL : "line : {\"message\" : ..., \"done\" : false}"
OL-->>Ctx : "IAsyncEnumerable<AIResponse>"
API-->>OL : "final line {\"done\" : true, ...}"
OL-->>Ctx : "final chunk with usage"
```

**Diagram sources**
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)
- [OllamaClient.cs:479-527](file://src/SiliconLife.Common/AI/OllamaClient.cs#L479-L527)

**Section sources**
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)

### Message Processing and Tool Calls
- Message roles: System, User, Assistant, Tool.
- Tool definitions: Name, description, JSON schema parameters.
- Tool calls: Id, Name, Arguments; returned by AI; executed by ContextManager; results posted back as Tool messages.
- Tool results: Success flag, message, optional structured data.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string? Thinking
+string? ToolCallId
+ToolCall[]? ToolCalls
}
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolResult {
+bool Success
+string Message
+object? Data
}
Message --> ToolCall : "contains"
ToolCall --> ToolDefinition : "referenced by name"
ToolResult --> Message : "serialized to Tool message"
```

**Diagram sources**
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### Streaming Response Handling
- ContextManager.GetResponseStreamAsync:
  - Emits initial stream start event.
  - Iterates ChatStreamAsync chunks; forwards content/thinking deltas.
  - Aggregates tool_calls across chunks; final chunk carries usage.
  - Converts cancellation semantics to OperationCanceledException when needed.
  - Falls back to non-streaming if provider requires streaming or stream ends prematurely.

```mermaid
flowchart TD
S(["Start stream"]) --> EmitStart["Emit stream start"]
EmitStart --> Iterate["Iterate ChatStreamAsync"]
Iterate --> Chunk{"Chunk has content/thinking?"}
Chunk --> |Yes| EmitDelta["Emit Continue chunk"]
Chunk --> |No| FinalCheck{"IsStreamFinal?"}
FinalCheck --> |No| Iterate
FinalCheck --> |Yes| EmitFinal["Emit End chunk with usage"]
EmitFinal --> Assemble["Assemble final AIResponse"]
Assemble --> Loop{"Has tool calls?"}
Loop --> |Yes| Persist["Persist tool call round"]
Loop --> |No| Save["Save assistant message"]
Persist --> End(["Done"])
Save --> End
```

**Diagram sources**
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)

**Section sources**
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)

## Dependency Analysis
- ContextManager depends on IAIClient, AIRequest/AIResponse, ToolDefinition/ToolCall/ToolResult, and configuration/localization for system prompts.
- DashScopeClient and OllamaClient depend on HTTP transport and JSON serialization; they implement IAIClient.
- Factories depend on localization and provider APIs to populate UI options.

```mermaid
graph LR
Ctx["ContextManager"] --> IAIC["IAIClient"]
IAIC --> DS["DashScopeClient"]
IAIC --> OL["OllamaClient"]
Ctx --> Req["AIRequest"]
Ctx --> Resp["AIResponse"]
Ctx --> TDef["ToolDefinition"]
Ctx --> TCall["ToolCall"]
Fac["IAIClientFactory"] --> DSCF["DashScopeClientFactory"]
Fac --> OLDF["OllamaClientFactory"]
```

**Diagram sources**
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)

**Section sources**
- [ContextManager.cs:29-1824](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1824)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:25-225](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L25-L225)
- [OllamaClientFactory.cs:26-167](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L26-L167)

## Performance Considerations
- Streaming preference: Both clients advertise null for StreamingMode, preferring streaming for real-time UX.
- Context window: ContextManager uses a bounded sliding window to cap token usage during long sessions.
- Retry on model loading: OllamaClient retries when done_reason is load.
- Token usage auditing: ContextManager records prompt/completion/total tokens for cost monitoring.
- Concurrency: Use ChatStreamAsync for real-time delivery; ensure cancellation tokens are respected to avoid wasted resources.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- Authentication failures:
  - DashScope: Ensure Bearer token is set; verify endpoint region mapping.
  - Ollama: Confirm local endpoint accessibility.
- Network timeouts and connection errors:
  - Inspect HTTP status codes and error bodies; implement retries for transient failures.
- Streaming interruptions:
  - Respect cancellation tokens; handle OperationCanceledException; fall back to non-streaming when required.
- Tool call mismatches:
  - Validate tool definitions and argument schemas; ensure tool execution returns serialized results compatible with provider expectations.
- Model loading (Ollama):
  - Expect “done_reason: load” and retry; avoid immediate subsequent requests.

**Section sources**
- [DashScopeClient.cs:170-199](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L170-L199)
- [OllamaClient.cs:216-241](file://src/SiliconLife.Common/AI/OllamaClient.cs#L216-L241)
- [ContextManager.cs:614-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L614-L621)

## Conclusion
The AI integration system provides a robust, extensible framework for silicon beings to engage in real-time conversations. Its abstraction layer, pluggable factories, and comprehensive context management enable seamless provider switching, dynamic configuration, and sophisticated tool call workflows. With streaming support and token auditing, it balances responsiveness and observability for production-grade experiences.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### AI Request/Response Cycle and Message Formatting Standards
- Request composition:
  - System prompts: soul content, common guidelines, runtime context, memory context.
  - Messages: chronological order; sliding window applied.
  - Tools: optional function definitions included when available.
- Response parsing:
  - Non-streaming: content, thinking, tool_calls, usage.
  - Streaming: incremental deltas; final chunk aggregates usage and tool_calls.
- Message roles:
  - System: instructions and context.
  - User: inputs.
  - Assistant: AI responses; may include tool_calls.
  - Tool: results of tool executions.

**Section sources**
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [DashScopeClient.cs:595-641](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L595-L641)
- [OllamaClient.cs:479-527](file://src/SiliconLife.Common/AI/OllamaClient.cs#L479-L527)

### Practical Examples

- Configure DashScope client:
  - Keys: apiKey, region, model.
  - Region endpoints mapped; model list fetched dynamically with localized names; fallback to curated models if API fails.
  - UI metadata and options supplied by factory.

- Configure Ollama client:
  - Keys: endpoint, model, temperature, maxTokens.
  - Model list fetched from /api/tags; otherwise text input.
  - Factory supplies localized labels.

- Context management patterns:
  - Build scenario context (single/group chat, timer, task).
  - Detect continuation from history for tool-call loops.
  - Commit messages as read upon successful processing.

- Error handling strategies:
  - Connection errors trigger fallback to global config for AI client.
  - Streaming fallback to non-streaming when provider requires streaming or stream ends without final chunk.
  - Model loading retries for Ollama.

**Section sources**
- [DashScopeClientFactory.cs:65-82](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L65-L82)
- [DashScopeClientFactory.cs:121-157](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L121-L157)
- [OllamaClientFactory.cs:33-44](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L33-L44)
- [OllamaClientFactory.cs:87-114](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L87-L114)
- [ContextManager.cs:592-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L592-L621)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)