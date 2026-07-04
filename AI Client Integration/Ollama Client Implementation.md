# Ollama Client Implementation

<cite>
**Referenced Files in This Document**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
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
This document explains the Ollama client implementation that integrates local AI models via Ollama’s REST API. It focuses on how OllamaClient implements IAIClient, including connection configuration, model management, streaming and non-streaming chat, tool calling, error handling, and integration with ContextManager for context window budgeting and vision/audio capability detection. It also covers model discovery through the factory, parameter tuning guidance, and performance optimization techniques.

## Project Structure
The Ollama integration is implemented as a dedicated client and factory within the Common layer, while the core interfaces and data models live in the Core layer. The client communicates with Ollama over HTTP using JSON payloads and supports both /api/chat and /api/generate endpoints.

```mermaid
graph TB
subgraph "Core"
IAIC["IAIClient"]
IAIF["IAIClientFactory"]
AReq["AIRequest"]
ARsp["AIResponse"]
Msg["Message"]
CMsg["ChatMessage"]
TCall["ToolCall"]
CMgr["ContextManager"]
end
subgraph "Common"
OC["OllamaClient"]
OCF["OllamaClientFactory"]
end
IAIC --> OC
IAIF --> OCF
AReq --> OC
ARsp --> OC
Msg --> OC
CMsg --> OC
TCall --> OC
CMgr --> OC
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Core Components
- OllamaClient: Implements IAIClient to call Ollama’s /api/chat and /api/generate endpoints. Supports streaming and non-streaming modes, tool calling, and capability detection (vision).
- OllamaClientFactory: Creates OllamaClient instances from configuration and provides dynamic model discovery by querying Ollama’s /api/tags endpoint.
- IAIClient and IAIClientFactory: Define the contract for all AI clients and their factories.
- AIRequest/AIResponse/Message/ChatMessage/ToolCall: Shared data structures used across AI integrations.
- ContextManager: Builds requests, manages token budgets, and coordinates tool calls; uses IAIClient properties like ContextWindowTokens, SupportsVision, and SupportsToolCalls.

Key responsibilities:
- Connection configuration: Endpoint URL, default model, optional context window override.
- Model management: Default model selection, model discovery via factory, context window mapping per model family.
- API endpoint handling: Chat (streaming/non-streaming), generate, and tags-based model listing.
- Tool calling: Request tool definitions and parse tool_calls from responses.
- Capability detection: Vision support based on model name heuristics.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Architecture Overview
The Ollama client follows a layered architecture:
- Core defines contracts and shared data types.
- Common implements provider-specific clients and factories.
- ContextManager orchestrates request building, token budgeting, and tool loops, delegating network calls to IAIClient implementations.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CM as "ContextManager"
participant OC as "OllamaClient"
participant OAPI as "Ollama /api/chat"
Caller->>CM : BuildRequest(...)
CM-->>OC : ChatAsync(AIRequest)
OC->>OAPI : POST /api/chat (JSON)
OAPI-->>OC : OllamaResponse (non-stream or stream chunks)
OC-->>CM : AIResponse (with tokens/tool_calls)
CM-->>Caller : AIResponse
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

## Detailed Component Analysis

### OllamaClient class
Implements IAIClient and encapsulates all Ollama-specific logic:
- Properties:
  - Endpoint: Base URL of the Ollama service.
  - DefaultModel: Default model name used when not specified in requests.
  - StreamingMode: null indicates both streaming and non-streaming are supported.
  - SupportsToolCalls: true, enabling function/tool calling.
  - ContextWindowTokens: User-configured override or auto-detected value based on model family.
  - SupportsVision: Heuristic detection based on model name patterns.
  - SupportsAudio: null (unknown/not mapped).
- Construction:
  - Accepts endpoint, default model, and optional context window override clamped to a maximum constant.
  - Initializes HttpClient with a timeout and JsonSerializerOptions with camelCase naming.
- Non-streaming chat:
  - Maps internal messages to Ollama message format, serializes tools if present, posts to /api/chat.
  - Handles “model still loading” by retrying once after a delay.
  - Parses response into AIResponse, including token usage and tool_calls.
- Streaming chat:
  - Posts with Stream=true and reads line-delimited JSON chunks.
  - Yields incremental AIResponse chunks with IsStreamFinal=false, then yields final chunk with usage stats and accumulated tool_calls.
- Generate endpoint:
  - Uses /api/generate for simple text generation without conversation history.
- Helpers:
  - MapMessages: Converts ChatMessage list to Ollama messages, preserving tool_calls and tool role.
  - GetContextWindowForModel: Returns known context windows per model family; falls back to conservative default.
  - GetSupportsVisionForModel: Heuristic to detect multimodal models.
  - MapRole: Maps MessageRole to Ollama role strings.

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
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, token) IAsyncEnumerable~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
}
class OllamaClient {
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
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
}
IAIClient <|.. OllamaClient
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

### OllamaClientFactory
Provides configuration-driven creation and UI-friendly metadata:
- CreateClient(config):
  - Reads endpoint, model, and optional contextWindowTokens from config dictionary.
  - Clamps context window to the client’s maximum constant.
- GetConfigKeysMetadata(language):
  - Returns localized labels for configuration keys.
- GetConfigKeyOptions(configKey, currentConfig, language):
  - For model key, queries Ollama’s /api/tags to populate dropdown options.
  - Falls back to free-text input if discovery fails.

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadEP["Read 'endpoint'"]
ReadEP --> ReadModel["Read 'model'"]
ReadModel --> ReadCtx["Read 'contextWindowTokens' (optional)"]
ReadCtx --> Clamp["Clamp to MaxContextWindowTokens"]
Clamp --> NewClient["new OllamaClient(endpoint, model, ctx)"]
NewClient --> Return(["Return IAIClient"])
```

**Diagram sources**
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

**Section sources**
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)

### Data Models and Mapping
- AIRequest/AIResponse: Standardized request/response envelope used by all AI clients.
- Message/ChatMessage: Conversation message structure with roles, thinking content, tool call references, and optional multimodal fields.
- ToolCall: Represents a function call requested by the AI.
- Ollama-specific DTOs:
  - OllamaRequest/OllamaMessage/OllamaTool/OllamaToolFunction/OllamaToolCall/OllamaResponse map to Ollama’s native JSON schema.

Mapping highlights:
- System messages are aggregated into a single system message.
- Assistant tool_calls and tool results are preserved via serialized JSON and tool_call_id fields.
- Role mapping ensures correct semantics for user/assistant/system/tool.

**Section sources**
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

### Streaming Response Flow
Streaming enables real-time token delivery:
- Client sets Stream=true and posts to /api/chat.
- Server sends newline-delimited JSON objects.
- Client yields incremental AIResponse chunks until Done=true, then yields a final chunk with usage statistics and any accumulated tool_calls.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant OC as "OllamaClient"
participant OAPI as "Ollama /api/chat"
CM->>OC : ChatStreamAsync(AIRequest)
OC->>OAPI : POST /api/chat (Stream=true)
loop For each SSE-like line
OAPI-->>OC : OllamaResponse chunk
alt Has message content/thinking
OC-->>CM : AIResponse(IsStreamFinal=false)
end
alt Done=true
OC-->>CM : AIResponse(IsStreamFinal=true, tokens, tool_calls)
end
end
```

**Diagram sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

### Tool Calling Integration
- Request side: If AIRequest.Tools is provided, OllamaClient maps them to Ollama tool definitions.
- Response side: Ollama may return tool_calls; OllamaClient parses them into ToolCall objects and attaches them to AIResponse.
- ContextManager executes tool calls and feeds results back to the AI in subsequent rounds.

```mermaid
flowchart TD
Start(["Build AIRequest with Tools"]) --> MapTools["Map ToolDefinition -> OllamaTool"]
MapTools --> Send["POST /api/chat with tools"]
Send --> ParseResp{"Has tool_calls?"}
ParseResp --> |Yes| Attach["Attach ToolCalls to AIResponse"]
ParseResp --> |No| Plain["Plain text response"]
Attach --> NextRound["ContextManager executes tools and continues"]
Plain --> End(["Done"])
NextRound --> End
```

**Diagram sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

### Context Window and Parameter Tuning
- ContextWindowTokens:
  - OllamaClient exposes an explicit override or auto-detects based on model family heuristics.
  - ContextManager uses this value to apply token-budget trimming, reserving output space and prioritizing system/core content.
- Vision support:
  - OllamaClient detects vision-capable models by name patterns; ContextManager adapts message construction accordingly.
- Parameter tuning guidance:
  - Use smaller models for faster iteration; larger context windows for long conversations.
  - Prefer streaming for interactive UX; use non-streaming for batch processing.
  - Keep tool definitions concise to reduce token overhead.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Dependency Analysis
High-level dependencies:
- OllamaClient depends on:
  - IAIClient interface
  - AIRequest/AIResponse/Message/ChatMessage/ToolCall
  - Logging infrastructure
  - System.Net.Http for networking
- OllamaClientFactory depends on:
  - IAIClientFactory interface
  - Localization utilities for display labels
  - Ollama’s /api/tags for model discovery

```mermaid
graph LR
IAIC["IAIClient"] --> OC["OllamaClient"]
IAIF["IAIClientFactory"] --> OCF["OllamaClientFactory"]
OC --> AReq["AIRequest"]
OC --> ARsp["AIResponse"]
OC --> Msg["Message"]
OC --> CMsg["ChatMessage"]
OC --> TCall["ToolCall"]
OCF --> OC
CMgr["ContextManager"] --> OC
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Performance Considerations
- Streaming vs non-streaming:
  - Streaming reduces perceived latency and improves interactivity; non-streaming simplifies error handling and batching.
- Token budgeting:
  - Use ContextWindowTokens to enable token-aware trimming; reserve output space to avoid truncation mid-response.
- Model selection:
  - Smaller models improve throughput; larger context windows increase memory usage and latency.
- Network timeouts:
  - Ensure appropriate HttpClient timeouts for long-running generations.
- Tool definition size:
  - Keep schemas minimal to reduce payload size and token consumption.
- Connection reuse:
  - Reuse HttpClient instances where possible to benefit from connection pooling.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Model still loading:
  - Symptom: Initial request returns a “load” reason.
  - Resolution: Retry after a short delay; the client includes a built-in retry path for this case.
- Connection errors:
  - Symptom: HttpRequestException during POST.
  - Resolution: Verify endpoint accessibility and firewall rules; ensure Ollama is running and reachable.
- Timeouts:
  - Symptom: TaskCanceledException.
  - Resolution: Increase HttpClient timeout or optimize prompt length and tool definitions.
- Tool call parsing failures:
  - Symptom: Missing or malformed tool_calls.
  - Resolution: Validate tool schemas; ensure arguments are valid JSON objects as expected by Ollama.
- Vision inputs ignored:
  - Symptom: Image fields omitted from request.
  - Resolution: Confirm SupportsVision is true for the selected model; otherwise images are stripped by design.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

## Conclusion
OllamaClient provides a robust, feature-complete integration with Ollama’s REST API, implementing IAIClient with support for streaming, tool calling, and capability detection. OllamaClientFactory enhances usability with configuration-driven setup and dynamic model discovery. Together with ContextManager’s token budgeting and orchestration, the solution delivers efficient, scalable local AI interactions suitable for interactive applications and automated workflows.

[No sources needed since this section summarizes without analyzing specific files]