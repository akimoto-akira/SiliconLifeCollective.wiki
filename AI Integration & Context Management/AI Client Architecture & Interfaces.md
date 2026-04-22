# AI Client Architecture & Interfaces

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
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
This document explains the AI client architecture and interfaces used by the SiliconLifeCollective platform. It focuses on the IAIClient interface contract, synchronous and asynchronous chat methods, streaming capabilities, and generation functions. It also documents the factory pattern for pluggable AI backends, including OllamaClientFactory and DashScopeClientFactory, and covers endpoint configuration, model selection, streaming mode preferences, error handling strategies, and practical examples for implementing custom AI clients and integrating new AI providers. Performance considerations, connection pooling, and resource management are addressed to guide robust deployments.

## Project Structure
The AI subsystem is split into two primary areas:
- Core abstractions and shared data models reside in SiliconLife.Core/AI
- Default implementations and factories reside in SiliconLife.Default/AI

```mermaid
graph TB
subgraph "Core AI Abstractions"
IA["IAIClient.cs"]
IF["IAIClientFactory.cs"]
AR["AIRequest.cs"]
RESP["AIResponse.cs"]
MSG["Message.cs"]
CM["ChatMessage.cs"]
TC["ToolCall.cs"]
TD["ToolDefinition.cs"]
end
subgraph "Default AI Implementations"
OC["OllamaClient.cs"]
DC["DashScopeClient.cs"]
OCF["OllamaClientFactory.cs"]
DCF["DashScopeClientFactory.cs"]
end
subgraph "Runtime Integration"
BE["DefaultSiliconBeing.cs"]
BEF["DefaultSiliconBeingFactory.cs"]
CC["ConfigController.cs"]
PR["Program.cs"]
end
IA --> OC
IA --> DC
IF --> OCF
IF --> DCF
OC --> AR
DC --> AR
OC --> RESP
DC --> RESP
OC --> MSG
DC --> MSG
OC --> CM
DC --> CM
OC --> TC
DC --> TC
OC --> TD
DC --> TD
BE --> IF
BEF --> IF
CC --> IF
PR --> BE
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)
- [DefaultSiliconBeing.cs:421-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L505)
- [DefaultSiliconBeingFactory.cs:228-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L228-L263)
- [ConfigController.cs:507-578](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L507-L578)
- [Program.cs:88-94](file://src/SiliconLife.Default/Program.cs#L88-L94)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

## Core Components
- IAIClient: Defines the contract for AI clients, including chat, streaming chat, and generation APIs, plus endpoint, default model, and streaming mode properties.
- IAIClientFactory: Defines factory creation and configuration metadata retrieval for pluggable AI backends.
- AIRequest/AIResponse: Shared request/response models with tool-call support and token usage.
- Message/ChatMessage: Role-based messaging and persistence fields for AI conversations.
- ToolCall/ToolDefinition: Tool-call representation and function schema for tool-use scenarios.

Key responsibilities:
- IAIClient: Unified interface for chat and generation across backends.
- IAIClientFactory: Centralized configuration parsing and UI metadata generation.
- AIRequest/AIResponse: Consistent serialization/deserialization and tool-call handling.
- Message/ChatMessage: Role mapping and persistence of tool-call IDs and reasoning content.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

## Architecture Overview
The system uses a factory-driven architecture to support pluggable AI backends. Clients implement IAIClient and are instantiated via IAIClientFactory implementations. The runtime integrates these clients into beings and exposes configuration via the web UI.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable~AIResponse~
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task~AIResponse~
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class OllamaClient
class DashScopeClient
class OllamaClientFactory
class DashScopeClientFactory
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

## Detailed Component Analysis

### IAIClient Contract
- Properties:
  - Endpoint: Base URL for the AI service.
  - DefaultModel: Model name used when request.Model is empty.
  - StreamingMode: null indicates both modes supported with preference for streaming; true/false restricts to streaming/non-streaming respectively.
- Methods:
  - Chat/ChatAsync: Non-streaming chat with full request or convenience overloads.
  - ChatStreamAsync: Streaming chat returning incremental chunks; final chunk carries usage and tool calls.
  - Generate/GenerateAsync: Non-chat generation with optional system prompt.
- Streaming semantics:
  - Each streamed chunk sets Content to incremental tokens and Thinking to reasoning deltas.
  - Final chunk (IsStreamFinal = true) may include PromptTokens/CompletionTokens/TotalTokens and ToolCalls.

**Section sources**
- [IAIClient.cs:24-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L24-L122)
- [AIResponse.cs:68-72](file://src/SiliconLife.Core/AI/AIResponse.cs#L68-L72)

### OllamaClient Implementation
- Endpoint: /api/chat for chat, /api/generate for generation.
- Streaming: Implemented via Server-Sent Events-like JSON lines; accumulates tool_calls across chunks and yields final usage.
- Non-streaming: Sends request once; retries if model is still loading.
- Tool calls: Converts between internal ToolCall and Ollama native structures; preserves reasoning content.
- Error handling: Catches HTTP exceptions, timeouts, and deserialization errors; returns AIResponse.Failed with ErrorMessage.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "OllamaClient"
participant HTTP as "HttpClient"
Caller->>Client : ChatStreamAsync(request)
Client->>Client : MapMessages(request.Messages)
Client->>HTTP : POST /api/chat (stream=true)
HTTP-->>Client : 200 OK (chunked JSON lines)
loop For each line
Client->>Client : Deserialize OllamaResponse
alt Done=false
Client-->>Caller : AIResponse(Content, Thinking, IsStreamFinal=false)
else Done=true
Client-->>Caller : AIResponse(IsStreamFinal=true, usage, ToolCalls)
end
end
```

**Diagram sources**
- [OllamaClient.cs:320-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L320-L466)

**Section sources**
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)

### DashScopeClient Implementation
- Endpoint: OpenAI-compatible chat completions endpoint with Authorization header.
- Streaming: Parses SSE-like lines supporting both "data: ..." formats; accumulates tool_calls across chunks; extracts usage on final chunk.
- Tool calls: Handles function arguments as JSON strings; reconstructs ToolCalls from streamed tool_calls.
- Error handling: Logs HTTP errors and parsing failures; returns AIResponse.Failed with ErrorMessage.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "DashScopeClient"
participant HTTP as "HttpClient"
Caller->>Client : ChatStreamAsync(request)
Client->>Client : BuildRequestBody(stream=true)
Client->>HTTP : POST Endpoint (stream=true)
HTTP-->>Client : 200 OK (chunked SSE lines)
loop For each line
Client->>Client : Parse "data : ..." line
alt finish_reason not set
Client-->>Caller : AIResponse(Content, Thinking)
else finish_reason set
Client-->>Caller : AIResponse(IsStreamFinal=true, usage, ToolCalls)
end
end
```

**Diagram sources**
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L207-L391)

**Section sources**
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)

### Factory Pattern: OllamaClientFactory
- CreateClient: Reads endpoint and model from config; constructs OllamaClient.
- GetConfigKeysMetadata: Provides localized labels for UI (endpoint, model, temperature, maxTokens).
- GetConfigKeyOptions:
  - "model": Attempts to fetch available models from Ollama /api/tags; falls back to text input if unavailable.
  - Other keys: null (text input).

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadEP["Read 'endpoint' (default http://localhost:11434)"]
ReadEP --> ReadModel["Read 'model' (default llama3.2)"]
ReadModel --> NewClient["new OllamaClient(endpoint, model)"]
NewClient --> Return(["Return IAIClient"])
```

**Diagram sources**
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)

**Section sources**
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)

### Factory Pattern: DashScopeClientFactory
- CreateClient: Reads apiKey, region, model; resolves endpoint from region mapping; constructs DashScopeClient.
- GetConfigKeysMetadata: Localized labels for apiKey, region, model.
- GetConfigKeyOptions:
  - "region": Dropdown with localized region names.
  - "model": Attempts to fetch models from OpenAI-compatible /models; falls back to curated list with localized names.

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadKey["Read 'apiKey'"]
ReadKey --> ReadRegion["Read 'region' (default beijing)"]
ReadRegion --> ReadModel["Read 'model' (default qwen3.6-plus)"]
ReadModel --> ResolveEP["Resolve endpoint by region"]
ResolveEP --> NewClient["new DashScopeClient(apiKey, endpoint, model)"]
NewClient --> Return(["Return IAIClient"])
```

**Diagram sources**
- [DashScopeClientFactory.cs:62-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L79)

**Section sources**
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

### Runtime Integration and Configuration
- DefaultSiliconBeing/DefaultSiliconBeingFactory:
  - Resolve effective AI client type (entity-specific, global, or default).
  - Normalize type names (strip "Factory" suffix).
  - Instantiate factory and create client from either entity-specific or global AI config.
  - Dispose previous client before replacing.
- ConfigController:
  - Discovers available AI client types and generates UI metadata.
  - Supports dynamic options for model lists per backend.
- Program:
  - Initializes configuration and registers services; AI client is created during being initialization.

```mermaid
sequenceDiagram
participant Runtime as "DefaultSiliconBeing"
participant Factory as "IAIClientFactory"
participant Client as "IAIClient"
Runtime->>Runtime : ResolveEffectiveAIClientType()
Runtime->>Factory : CreateFactoryByType(type)
Factory-->>Runtime : Factory instance
Runtime->>Factory : CreateClient(config)
Factory-->>Runtime : Client instance
Runtime->>Runtime : Replace AIClient and dispose old
```

**Diagram sources**
- [DefaultSiliconBeing.cs:421-463](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L463)
- [DefaultSiliconBeingFactory.cs:228-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L228-L263)
- [ConfigController.cs:507-578](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L507-L578)

**Section sources**
- [DefaultSiliconBeing.cs:421-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L505)
- [DefaultSiliconBeingFactory.cs:228-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L228-L263)
- [ConfigController.cs:390-505](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L390-L505)
- [Program.cs:88-94](file://src/SiliconLife.Default/Program.cs#L88-L94)

### Data Models and Tool Calls
- AIRequest: Holds Model, Messages, and optional Tools; provides AddMessage convenience.
- AIResponse: Holds Content, Thinking, ToolCalls, token counts, success/error state, and streaming finality.
- Message/ChatMessage: Role-based messages with optional ToolCallsJson, ToolCallId, and token usage fields.
- ToolCall/ToolDefinition: Tool-call identity, name, and argument schema for function calling.

```mermaid
classDiagram
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
+AddMessage(role, content) void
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
+HasToolCalls bool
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
+MessageType Type
+MessageRole Role
+string ToolCallId
+string ToolCallsJson
+string Thinking
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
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
AIRequest --> ChatMessage : "contains"
AIResponse --> ToolCall : "contains"
Message --> ToolCall : "contains"
ChatMessage --> ToolCall : "serialized as JSON"
AIRequest --> ToolDefinition : "contains"
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

## Dependency Analysis
- IAIClientFactory implementations depend on:
  - Configuration dictionaries parsed from UI or global config.
  - Backend-specific HTTP clients and endpoints.
- IAIClient implementations depend on:
  - HTTP transport (HttpClient) with timeouts.
  - JSON serialization/deserialization for request/response bodies.
  - Logging infrastructure for diagnostics.
- Runtime integration depends on:
  - Factory discovery and normalization.
  - UI metadata generation for dynamic forms.

```mermaid
graph LR
IF["IAIClientFactory"] --> |CreateClient| IC["IAIClient"]
OCF["OllamaClientFactory"] --> OC["OllamaClient"]
DCF["DashScopeClientFactory"] --> DC["DashScopeClient"]
OC --> HTTP1["HttpClient"]
DC --> HTTP2["HttpClient"]
OC --> LOG["ILogger"]
DC --> LOG
BE["DefaultSiliconBeing"] --> IF
CC["ConfigController"] --> IF
```

**Diagram sources**
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)
- [DashScopeClientFactory.cs:62-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L79)
- [OllamaClient.cs:126-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L126-L162)
- [DashScopeClient.cs:99-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L99-L142)
- [DefaultSiliconBeing.cs:421-463](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L463)
- [ConfigController.cs:507-527](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L507-L527)

**Section sources**
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [DefaultSiliconBeing.cs:421-463](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L463)
- [ConfigController.cs:507-578](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L507-L578)

## Performance Considerations
- Streaming vs. non-streaming:
  - Streaming reduces perceived latency and enables real-time UI updates; clients signal final chunk with IsStreamFinal and usage metrics.
  - Non-streaming is simpler but may block until completion.
- Connection management:
  - Both OllamaClient and DashScopeClient create HttpClient instances with explicit timeouts. For production, consider reusing HttpClient instances and enabling connection pooling to reduce overhead.
- Retry logic:
  - OllamaClient retries non-streaming requests when the model is still loading; avoid excessive retries in tight loops.
- JSON parsing:
  - Streaming parsers read line-by-line; ensure buffers are appropriately sized and cancellation tokens are respected to prevent leaks.
- Tool calls:
  - Accumulating tool_calls across chunks requires careful handling; ensure arguments are reconstructed correctly and validated before execution.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- Connection errors:
  - Ollama/DashScope clients catch HttpRequestException and TaskCanceledException; inspect ErrorMessage and logs for details.
- Model loading:
  - OllamaClient returns null from internal parser when done_reason is "load"; callers should retry. Verify endpoint and model availability.
- Streaming interruptions:
  - OperationCanceledException is handled gracefully; ensure cancellation tokens are passed through to underlying streams.
- Parsing failures:
  - Clients log and return AIResponse.Failed with ErrorMessage; check response format compatibility and network stability.
- Configuration problems:
  - DashScopeClientFactory requires apiKey and region; OllamaClientFactory requires endpoint and model. Use GetConfigKeyOptions to populate dropdowns and validate selections.

**Section sources**
- [OllamaClient.cs:227-241](file://src/SiliconLife.Default/AI/OllamaClient.cs#L227-L241)
- [DashScopeClient.cs:185-199](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L185-L199)
- [OllamaClient.cs:473-488](file://src/SiliconLife.Default/AI/OllamaClient.cs#L473-L488)
- [DashScopeClient.cs:231-240](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L231-L240)

## Conclusion
The AI client architecture centers on a clean IAIClient interface and a flexible factory pattern that enables pluggable backends. OllamaClient and DashScopeClient demonstrate streaming and non-streaming chat, generation, and tool-call support. The runtime integrates these clients via factories, while the web UI dynamically renders configuration forms using factory-provided metadata. Following the performance and troubleshooting recommendations ensures reliable deployments across diverse environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples: Implementing Custom AI Clients
Steps to integrate a new AI provider:
1. Define a class implementing IAIClient with properties Endpoint, DefaultModel, StreamingMode, and methods for Chat, ChatAsync, ChatStreamAsync, and Generate variants.
2. Implement request mapping from AIRequest/ChatMessage to your backend’s wire format.
3. Implement response parsing into AIResponse, including ToolCalls and token usage.
4. Add a factory class implementing IAIClientFactory:
   - CreateClient: parse config and return your IAIClient instance.
   - GetConfigKeysMetadata: return localized labels for UI fields.
   - GetConfigKeyOptions: provide dropdown options for keys like model or region.
5. Integrate into runtime:
   - Ensure the factory type is discoverable by the runtime (DefaultSiliconBeingFactory/CreateAIClientFactory).
   - Expose configuration via the web UI (ConfigController discovers AI client types and options).
6. Testing:
   - Validate streaming and non-streaming flows.
   - Verify tool-call reconstruction and error handling.
   - Confirm connection pooling and timeout behavior.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DefaultSiliconBeingFactory.cs:228-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L228-L263)
- [ConfigController.cs:507-578](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L507-L578)

### Endpoint Configuration, Model Selection, and Streaming Preferences
- Ollama:
  - endpoint: Base URL (default http://localhost:11434).
  - model: Default model name; factory can fetch available models from /api/tags.
  - temperature/maxTokens: Optional parameters exposed via factory metadata.
- DashScope:
  - apiKey: Required for Authorization header.
  - region: Selects endpoint via region mapping.
  - model: Prefer dynamic fetch from /models; fallback to curated list with localized names.

**Section sources**
- [OllamaClientFactory.cs:84-111](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L84-L111)
- [DashScopeClientFactory.cs:118-154](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L118-L154)

### Error Handling Strategies
- Use AIResponse.Failed to propagate errors consistently.
- Log detailed messages with structured logging for diagnostics.
- Distinguish transient errors (retry) from permanent failures (report and abort).
- Respect cancellation tokens in streaming implementations.

**Section sources**
- [AIResponse.cs:95-102](file://src/SiliconLife.Core/AI/AIResponse.cs#L95-L102)
- [OllamaClient.cs:227-241](file://src/SiliconLife.Default/AI/OllamaClient.cs#L227-L241)
- [DashScopeClient.cs:185-199](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L185-L199)