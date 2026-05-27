# AI Client Architecture

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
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
This document describes the AI client architecture and core interfaces that power the silicon beings' conversational capabilities. It covers the IAIClient contract, request/response models, streaming and generation APIs, the factory pattern for client creation, and the orchestration layer that manages context, tool calls, and streaming delivery. Practical guidance is included for implementing custom AI clients and integrating them into the system.

## Project Structure
The AI subsystem is organized into three layers:
- Core abstractions and orchestration in SiliconLife.Core
- Concrete AI client implementations in SiliconLife.Common
- Factory classes for client instantiation and configuration in SiliconLife.Common

```mermaid
graph TB
subgraph "Core Abstractions"
IA["IAIClient"]
AR["AIRequest"]
RESP["AIResponse"]
MSG["Message/MessageRole"]
CM["ContextManager"]
end
subgraph "Concrete Clients"
DS["DashScopeClient"]
OL["OllamaClient"]
VA["VolcengineArkClient"]
end
subgraph "Factories"
DSCF["DashScopeClientFactory"]
OLDF["OllamaClientFactory"]
VACF["VolcengineArkClientFactory"]
end
CM --> IA
IA --> DS
IA --> OL
IA --> VA
DSCF --> DS
OLDF --> OL
VACF --> VA
CM --> AR
CM --> RESP
CM --> MSG
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)

## Core Components
This section documents the primary interfaces and models that define the AI client architecture.

- IAIClient: Defines the contract for chat, streaming, and generation operations, plus capability flags for streaming mode and tool call support.
- AIRequest: Encapsulates the target model, conversation messages, and optional tool definitions.
- AIResponse: Carries content, optional chain-of-thought reasoning, tool calls, token usage, and streaming finalization markers.
- Message/MessageRole: Enumerates roles and provides helpers for constructing messages with optional tool calls and reasoning.

Key capabilities:
- Chat operations: synchronous, asynchronous, and streaming variants
- Generation operations: non-chat generation for providers like Ollama
- Tool call support: optional, with automatic injection by ContextManager when enabled
- Streaming support: optional per client, with graceful fallback to non-streaming

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

## Architecture Overview
The system orchestrates AI interactions through ContextManager, which builds AIRequest objects enriched with system context, memory, and tools. It delegates to the configured IAIClient for chat, streaming, or generation operations. Tool calls are automatically executed and fed back into the conversation until a plain-text response is produced.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
CM->>CM : Build AIRequest (system + memory + tools)
CM->>AI : Chat/ChatAsync/ChatStreamAsync
AI-->>CM : AIResponse (content/thinking/tool_calls)
alt Has tool_calls
CM->>TM : ExecuteToolCalls(tool_calls)
TM-->>CM : Tool results
CM->>AI : Chat (append tool results)
AI-->>CM : Final AIResponse
else Plain text
CM-->>CM : Store assistant message
end
```

**Diagram sources**
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ContextManager.cs:697-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L697-L730)
- [ContextManager.cs:740-866](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L866)
- [IAIClient.cs:54-131](file://src/SiliconLife.Core/AI/IAIClient.cs#L54-L131)

## Detailed Component Analysis

### IAIClient Interface
The IAIClient defines a unified contract for interacting with diverse AI providers:
- Properties: Endpoint, DefaultModel, StreamingMode, SupportsToolCalls
- Methods:
  - Chat/ChatAsync: standard chat
  - ChatStreamAsync: streaming incremental responses with IsStreamFinal semantics
  - Overloads: single-user-message and system+user-message variants
  - Generate/GenerateAsync: non-chat generation (provider-specific behavior)

StreamingMode semantics:
- true: streaming only
- false: non-streaming only
- null: both supported, prefer streaming

SupportsToolCalls semantics:
- true: supports tool calls
- false: do not inject tools
- null: assume supported

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)

### AIRequest and AIResponse Models
AIRequest:
- Model: target model identifier
- Messages: conversation history/messages
- Tools: optional tool definitions for function calling

AIResponse:
- Model, Content, Thinking
- ToolCalls: list of tool invocations
- PromptTokens, CompletionTokens, TotalTokens
- Success, ErrorMessage
- IsStreamFinal: marks the final streaming chunk

Static helpers:
- AIResponse.Successful(content, model)
- AIResponse.Failed(errorMessage)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message Roles and Construction
MessageRole enumerates system, user, assistant, and tool contexts. Helper constructors:
- Message.System(content)
- Message.ToolResultMessage(toolCallId, content)
- Message.AssistantWithToolCalls(content, toolCalls, thinking)

These enable structured tool-call loops and reasoning content propagation.

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

### Concrete AI Clients

#### DashScopeClient
Capabilities:
- OpenAI-compatible API with Bearer token auth
- Tool calling, streaming, and reasoning content
- Two-layer rate control (self-imposed and server-side 429 backoff)
- Robust streaming parser supporting incremental tool_calls accumulation

Key behaviors:
- Chat/ChatAsync: non-streaming request/response
- ChatStreamAsync: SSE-like streaming with IsStreamFinal and usage stats
- Generate/GenerateAsync: delegates to ChatAsync with user message
- Rate limiting and retry on 429/connection errors

**Section sources**
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [DashScopeClient.cs:280-464](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L280-L464)
- [DashScopeClient.cs:511-543](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L511-L543)

#### OllamaClient
Capabilities:
- Native Ollama API for chat and generate
- Tool calling via Ollama tools API
- Streaming and non-streaming chat
- Automatic model-loading detection and retry

Key behaviors:
- Chat/ChatAsync: non-streaming with tool call parsing
- ChatStreamAsync: streaming with incremental content/thinking/tool_calls
- Generate/GenerateAsync: separate /api/generate endpoint
- Special handling for "model still loading" scenarios

**Section sources**
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)
- [OllamaClient.cs:591-653](file://src/SiliconLife.Common/AI/OllamaClient.cs#L591-L653)

#### VolcengineArkClient
Capabilities:
- OpenAI-compatible API with Bearer token auth
- Tool calling, streaming, and reasoning content
- Two-layer rate control and retry handling

Key behaviors:
- Similar to DashScopeClient but tailored to Volcengine Ark endpoints
- Streaming and non-streaming chat with tool call accumulation
- Usage stats extraction on final streaming chunk

**Section sources**
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [VolcengineArkClient.cs:271-454](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L271-L454)

### Factory Pattern and Client Selection
The factory pattern enables dynamic client creation and configuration:
- IAIClientFactory: CreateClient(config), GetConfigKeysMetadata(language), GetConfigKeyOptions(key, currentConfig, language)
- IAIClientFactoryHelp: GetHelpTopicId()

Factory implementations:
- DashScopeClientFactory: region-to-endpoint mapping, dynamic model discovery, localized metadata
- OllamaClientFactory: endpoint/model discovery via /api/tags, localized metadata
- VolcengineArkClientFactory: endpointId discovery via /api/v3/endpoints, localized metadata

Configuration keys and options:
- DashScope: apiKey, region, model (dynamic model list)
- Ollama: endpoint, model (dynamic model list), temperature, maxTokens
- Volcengine Ark: apiKey, endpointId (dynamic endpoint list)

**Section sources**
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [DashScopeClientFactory.cs:86-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L155)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [OllamaClientFactory.cs:49-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L112)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)
- [VolcengineArkClientFactory.cs:54-103](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L54-L103)

### Orchestration with ContextManager
ContextManager coordinates the AI workflow:
- Loads session history (bounded context window)
- Injects system context, memory, and tools
- Calls IAIClient and handles tool-call loops
- Persists assistant messages and records token usage
- Supports streaming with real-time delivery and cancellation

Streaming behavior:
- Respects client StreamingMode preference
- Falls back to non-streaming if unsupported
- Emits StreamChunk events for UI updates
- Handles cancellation via StreamCancellationManager

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ContextManager.cs:697-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L697-L730)
- [ContextManager.cs:740-866](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L866)
- [ContextManager.cs:1022-1116](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1116)

## Dependency Analysis
The following diagram shows the relationships among core abstractions, concrete clients, factories, and the orchestration layer.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+bool? SupportsToolCalls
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
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[]? Tools
+AddMessage(role, content) void
}
class AIResponse {
+string Model
+string Content
+string? Thinking
+ToolCall[]? ToolCalls
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
+bool Success
+string? ErrorMessage
+bool IsStreamFinal
+HasToolCalls bool
+Successful(content, model) AIResponse
+Failed(error) AIResponse
}
class DashScopeClient
class OllamaClient
class VolcengineArkClient
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class DashScopeClientFactory
class OllamaClientFactory
class VolcengineArkClientFactory
class ContextManager {
+HasWork bool
+GetResponse(...)
+GetResponseAsync(...)
+GetResponseStreamAsync(...)
}
IAIClient <|.. DashScopeClient
IAIClient <|.. OllamaClient
IAIClient <|.. VolcengineArkClient
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. VolcengineArkClientFactory
ContextManager --> IAIClient : "uses"
ContextManager --> AIRequest : "builds"
ContextManager --> AIResponse : "receives"
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)

## Performance Considerations
- Streaming vs. non-streaming: Prefer streaming when supported to reduce perceived latency and enable real-time UI updates. The system gracefully falls back when clients lack streaming support.
- Rate control: Clients implement self-imposed intervals and server-side backoff to respect provider limits.
- Context window: ContextManager maintains a bounded history window to control token usage growth.
- Tool call loops: Minimize round-trips by batching tool results and leveraging streaming when available.
- Token accounting: ContextManager records token usage for auditing and budgeting.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Streaming not implemented: If a client claims streaming but ChatStreamAsync is not implemented, the system falls back to non-streaming. Ensure the client properly implements streaming or set StreamingMode to false.
- Connection errors: Network failures trigger retries with exponential backoff. Verify endpoint reachability and credentials.
- Rate limits: 429 responses are handled with backoff; consider increasing minRequestIntervalMs for clients that support it.
- Model loading: Some providers may report model loading; the system retries after a delay.
- Tool call failures: Tool execution results are serialized and returned to the AI. Inspect tool definitions and permissions if tools are not invoked.

**Section sources**
- [ContextManager.cs:809-831](file://src/SiliconLife.Core/AI/ContextManager.cs#L809-L831)
- [DashScopeClient.cs:202-218](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L202-L218)
- [OllamaClient.cs:221-230](file://src/SiliconLife.Common/AI/OllamaClient.cs#L221-L230)

## Conclusion
The AI client architecture provides a flexible, extensible foundation for integrating multiple AI providers while maintaining a consistent interface and robust orchestration. The IAIClient contract, AIRequest/AIResponse models, and ContextManager orchestration enable powerful chat experiences with tool calls, streaming, and memory-aware reasoning. Factories simplify configuration and dynamic model discovery, while built-in rate control and error handling improve reliability.