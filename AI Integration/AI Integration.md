# AI Integration

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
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
10. [Appendices](#appendices)

## Introduction
This document explains the multi-backend AI client system that powers the application’s AI capabilities. It covers the IAIClient interface, the factory pattern used to create AI clients, and the client selection mechanisms. It also documents support for DashScope, Ollama, and Volcengine Ark backends, including configuration examples. The guide details the context management system, message handling, and streaming response patterns. It further explains tool calling mechanisms, function definitions, and parameter schemas, and addresses performance optimization, rate limiting, and fallback strategies. Finally, it provides practical examples for integrating custom AI backends and configuring clients for different use cases.

## Project Structure
The AI integration spans two primary areas:
- Core abstractions and orchestration live under SiliconLife.Core/AI.
- Backend-specific implementations and factories live under SiliconLife.Common/AI.

```mermaid
graph TB
subgraph "Core AI"
IAIC["IAIClient.cs"]
IFac["IAIClientFactory.cs"]
Ctx["ContextManager.cs"]
Req["AIRequest.cs"]
Res["AIResponse.cs"]
Msg["Message.cs"]
end
subgraph "Backends"
DSC["DashScopeClient.cs"]
DSF["DashScopeClientFactory.cs"]
OC["OllamaClient.cs"]
OF["OllamaClientFactory.cs"]
VAC["VolcengineArkClient.cs"]
VAF["VolcengineArkClientFactory.cs"]
end
IFac --> DSC
IFac --> OC
IFac --> VAC
Ctx --> IAIC
Ctx --> Req
Ctx --> Res
DSC --> Req
DSC --> Res
OC --> Req
OC --> Res
VAC --> Req
VAC --> Res
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

## Core Components
- IAIClient: Defines the contract for all AI backends, including synchronous/asynchronous chat, streaming, and generation APIs. It also exposes capabilities such as streaming mode and tool-call support.
- IAIClientFactory: Defines how to construct a specific IAIClient implementation given a configuration dictionary. It also provides metadata and options for UI-driven configuration.
- ContextManager: Orchestrates AI interactions by managing context, assembling requests, handling tool-call loops, and persisting results. It integrates token usage auditing and supports streaming delivery.
- AIRequest/AIResponse: Standardized request/response models for AI interactions, including tool definitions, tool calls, and token usage metrics.
- Message: Enumerates roles and provides helpers for constructing messages, including tool-call and tool-result variants.

Key responsibilities:
- IAIClient: Backend abstraction and capability flags.
- IAIClientFactory: Configuration-driven instantiation and UI metadata.
- ContextManager: Conversation orchestration, tool-call loop, persistence, and streaming delivery.
- AIRequest/AIResponse: Cross-backend data interchange.
- Message: Role semantics and convenience constructors.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

## Architecture Overview
The system follows a factory-driven architecture:
- Clients implement IAIClient.
- Factories implement IAIClientFactory and produce IAIClient instances.
- ContextManager composes AIRequest, invokes IAIClient, and manages tool-call loops and persistence.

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
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, config, language) Dictionary~string,string~?
}
class ContextManager {
+HasWork bool
+Session SessionBase?
+GetResponse(...)
+GetResponseAsync(...)
+GetResponseStreamAsync(...)
-BuildRequest(...)
-ExecuteToolCalls(...)
-PersistAndDeliverToolCallRound(...)
}
class DashScopeClient
class OllamaClient
class VolcengineArkClient
class DashScopeClientFactory
class OllamaClientFactory
class VolcengineArkClientFactory
IAIClient <|.. DashScopeClient
IAIClient <|.. OllamaClient
IAIClient <|.. VolcengineArkClient
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. VolcengineArkClientFactory
ContextManager --> IAIClient : "uses"
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

## Detailed Component Analysis

### IAIClient Interface
Defines the unified contract for all AI backends:
- Endpoint and DefaultModel expose configuration.
- StreamingMode indicates support for streaming vs non-streaming vs mandatory streaming.
- SupportsToolCalls indicates whether tool/function calling is supported.
- Chat, ChatAsync, ChatStreamAsync cover chat interactions.
- Generate, GenerateAsync cover non-chat generation where applicable.

```mermaid
flowchart TD
Start(["Call Chat/ChatAsync"]) --> Build["Build AIRequest"]
Build --> Invoke["Invoke backend client"]
Invoke --> Resp{"Response has tool_calls?"}
Resp --> |Yes| Exec["Execute tools and persist intermediate round"]
Resp --> |No| Save["Save assistant message and tokens"]
Exec --> NextIter["Next tick loads history and continues"]
Save --> End(["Return AIResponse"])
NextIter --> End
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)

### Factory Pattern Implementation
Factories encapsulate creation logic and UI metadata:
- DashScopeClientFactory: Creates DashScope client with region-to-endpoint mapping and dynamic model discovery.
- OllamaClientFactory: Creates Ollama client with endpoint and model; attempts to fetch available models from /api/tags.
- VolcengineArkClientFactory: Creates Volcengine Ark client with endpoint and inference endpoint ID; attempts to fetch endpoints from /endpoints.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Fac as "IAIClientFactory"
participant Cli as "IAIClient"
UI->>Fac : "GetConfigKeysMetadata(language)"
Fac-->>UI : "Display labels"
UI->>Fac : "GetConfigKeyOptions(key, config, language)"
Fac-->>UI : "Dropdown options or null"
UI->>Fac : "CreateClient(config)"
Fac-->>Cli : "IAIClient instance"
UI-->>Cli : "Chat/ChatAsync/ChatStreamAsync"
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:82-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L82-L155)
- [OllamaClientFactory.cs:45-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L45-L112)
- [VolcengineArkClientFactory.cs:50-103](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L50-L103)

**Section sources**
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

### Client Selection Mechanisms
- UI queries factories for metadata and options to render configuration forms.
- Factories derive endpoint/model from config and instantiate the appropriate IAIClient.
- ContextManager relies on the IAIClient provided by the owning being to execute requests.

Practical guidance:
- Use DashScopeClientFactory for DashScope-backed deployments with regional endpoints and dynamic model lists.
- Use OllamaClientFactory for local LLM deployments; configure endpoint and model accordingly.
- Use VolcengineArkClientFactory for Ark-backed deployments; configure API key and inference endpoint ID.

**Section sources**
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

### DashScope Backend
Capabilities:
- Streaming and non-streaming modes supported (StreamingMode: null).
- Tool calling supported (SupportsToolCalls: true).
- Rate control with minimum interval enforcement and server-side 429 handling.
- OpenAI-compatible request/response mapping with reasoning content and tool calls.

Configuration:
- apiKey: Authentication token.
- region: Regional endpoint mapping.
- model: Model identifier.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant DS as "DashScopeClient"
participant API as "DashScope API"
Ctx->>DS : "ChatAsync(AIRequest)"
DS->>DS : "EnforceRateLimitAsync()"
DS->>API : "POST /compatible-mode/v1/chat/completions"
API-->>DS : "JSON response (content, tool_calls, usage)"
DS-->>Ctx : "AIResponse"
alt "tool_calls present"
Ctx->>Ctx : "Persist intermediate round"
end
```

**Diagram sources**
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)

**Section sources**
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)

### Ollama Backend
Capabilities:
- Streaming and non-streaming modes supported (StreamingMode: null).
- Tool calling supported (SupportsToolCalls: true).
- Special handling for model-loading state (retry logic when done_reason is "load").

Configuration:
- endpoint: Local or remote Ollama endpoint.
- model: Model name.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant OL as "OllamaClient"
participant API as "Ollama API"
Ctx->>OL : "ChatAsync(AIRequest)"
OL->>API : "POST /api/chat"
API-->>OL : "JSON response (content, tool_calls, done)"
alt "done_reason == 'load'"
OL-->>Ctx : "Retry after delay"
else "normal response"
OL-->>Ctx : "AIResponse"
end
```

**Diagram sources**
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)

**Section sources**
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)

### Volcengine Ark Backend
Capabilities:
- Streaming and non-streaming modes supported (StreamingMode: null).
- Tool calling supported (SupportsToolCalls: true).
- Rate control with minimum interval and exponential backoff on 429.

Configuration:
- apiKey: Authentication token.
- endpointId: Inference endpoint ID.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant VA as "VolcengineArkClient"
participant API as "Volcengine Ark API"
Ctx->>VA : "ChatAsync(AIRequest)"
VA->>VA : "EnforceRateLimitAsync()"
VA->>API : "POST /api/v3/chat/completions"
API-->>VA : "JSON response (content, tool_calls, usage)"
VA-->>Ctx : "AIResponse"
```

**Diagram sources**
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)

**Section sources**
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

### Context Management System
Responsibilities:
- Load recent history and detect continuation from prior tool-call rounds.
- Assemble AIRequest with system prompts, knowledge/memory context, and tool definitions.
- Execute tool calls, persist intermediate results, and continue conversation until plain text response.
- Record token usage and commit messages as read upon success.

```mermaid
flowchart TD
Enter(["GetResponse/GetResponseAsync"]) --> Build["BuildRequest()"]
Build --> Send["IAIClient.Chat/ChatAsync"]
Send --> Success{"Success?"}
Success --> |No| ReturnErr["Return AIResponse (failed)"]
Success --> |Yes| ToolCalls{"Has tool_calls?"}
ToolCalls --> |Yes| Persist["PersistAndDeliverToolCallRound()"]
ToolCalls --> |No| Save["AddAssistantMessage()"]
Persist --> Loop["Next tick loads history and continues"]
Save --> Audit["RecordTokenUsage()"]
Loop --> Audit
Audit --> Exit(["Return AIResponse"])
```

**Diagram sources**
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:665-722](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L722)

### Message Handling and Tool Calling
- Message roles: System, User, Assistant, Tool.
- Tool definitions and tool calls are carried in AIRequest.Tools and AIResponse.ToolCalls respectively.
- Tool results are serialized into Tool messages and fed back to the AI until a plain text response is produced.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
Ctx->>AI : "Chat(AIRequest with Tools)"
AI-->>Ctx : "AIResponse with ToolCalls"
Ctx->>TM : "ExecuteTool(toolCall)"
TM-->>Ctx : "ToolResult"
Ctx->>Ctx : "SerializeToolResult -> Tool message"
Ctx->>AI : "Chat(AIRequest with Tool message)"
AI-->>Ctx : "Plain text AIResponse"
```

**Diagram sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [AIRequest.cs:35-36](file://src/SiliconLife.Core/AI/AIRequest.cs#L35-L36)
- [AIResponse.cs:40-40](file://src/SiliconLife.Core/AI/AIResponse.cs#L40-L40)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [AIRequest.cs:35-36](file://src/SiliconLife.Core/AI/AIRequest.cs#L35-L36)
- [AIResponse.cs:40-40](file://src/SiliconLife.Core/AI/AIResponse.cs#L40-L40)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)

### Streaming Response Patterns
- All backends support streaming via ChatStreamAsync.
- ContextManager delivers incremental chunks to the IM layer and aggregates tool calls across chunks.
- Final chunk carries usage statistics and any accumulated tool calls.

```mermaid
sequenceDiagram
participant Ctx as "ContextManager"
participant AI as "IAIClient"
participant FE as "Frontend"
Ctx->>AI : "ChatStreamAsync(AIRequest)"
AI-->>Ctx : "IAsyncEnumerable<AIResponse>"
loop "stream"
AI-->>Ctx : "Chunk (content/thinking)"
Ctx->>FE : "StreamChunk(Continue)"
end
AI-->>Ctx : "Final chunk (IsStreamFinal=true, usage)"
Ctx->>FE : "StreamChunk(Final)"
```

**Diagram sources**
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)
- [DashScopeClient.cs:280-464](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L280-L464)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)
- [VolcengineArkClient.cs:271-454](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L271-L454)

**Section sources**
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)
- [DashScopeClient.cs:280-464](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L280-L464)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)
- [VolcengineArkClient.cs:271-454](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L271-L454)

### Configuration Examples
- DashScope:
  - apiKey: Provided by DashScope console.
  - region: beijing, virginia, singapore, hongkong, frankfurt.
  - model: Dynamically fetched or fallback list.
- Ollama:
  - endpoint: http://localhost:11434 (or remote).
  - model: Model name (fetched from /api/tags if available).
- Volcengine Ark:
  - apiKey: Provided by Volcengine console.
  - endpointId: Inference endpoint ID (fetched from /endpoints if available).

**Section sources**
- [DashScopeClientFactory.cs:28-56](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L28-L56)
- [OllamaClientFactory.cs:34-42](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L34-L42)
- [VolcengineArkClientFactory.cs:37-47](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L47)

### Integrating Custom Backends
Steps:
1. Implement IAIClient with desired capabilities (StreamingMode, SupportsToolCalls).
2. Implement IAIClientFactory to construct your client from a configuration dictionary.
3. Optionally implement UI metadata and options for dynamic configuration.
4. Register your factory and integrate with ContextManager via the owning being’s IAIClient.

Guidelines:
- Map core message roles to backend-specific formats.
- Support tool definitions and tool calls consistently.
- Implement ChatStreamAsync for streaming support.
- Apply rate control and retry strategies for reliability.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Dependency Analysis
- ContextManager depends on IAIClient for all AI interactions.
- Factories depend on backend-specific clients and localization for UI metadata.
- Backends depend on HTTP clients and JSON serialization for request/response mapping.

```mermaid
graph LR
Ctx["ContextManager.cs"] --> IAIC["IAIClient.cs"]
DSF["DashScopeClientFactory.cs"] --> DSC["DashScopeClient.cs"]
OF["OllamaClientFactory.cs"] --> OC["OllamaClient.cs"]
VAF["VolcengineArkClientFactory.cs"] --> VAC["VolcengineArkClient.cs"]
IAIC -.-> Req["AIRequest.cs"]
IAIC -.-> Res["AIResponse.cs"]
```

**Diagram sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

## Performance Considerations
- Rate limiting:
  - DashScope and Volcengine Ark enforce a minimum interval between requests and handle 429 with exponential backoff.
  - Ollama includes retry logic for model-loading states.
- Streaming:
  - Prefer streaming for responsive UI and incremental feedback.
  - ContextManager aggregates tool calls across stream chunks.
- Token usage:
  - ContextManager records prompt/completion/total tokens when available.
- Fallback strategies:
  - ContextManager falls back to global config on connection errors for asynchronous calls.

**Section sources**
- [DashScopeClient.cs:752-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L752-L800)
- [VolcengineArkClient.cs:742-800](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L742-L800)
- [OllamaClient.cs:484-532](file://src/SiliconLife.Common/AI/OllamaClient.cs#L484-L532)
- [ContextManager.cs:697-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L697-L730)

## Troubleshooting Guide
Common issues and resolutions:
- Connection errors:
  - DashScope and Volcengine Ark clients retry on network errors with exponential backoff; inspect logs for retry counts and delays.
  - Ollama client retries when model is still loading.
- 429 rate limits:
  - Both DashScope and Volcengine Ark clients implement exponential backoff; adjust minRequestIntervalMs if needed.
- Tool-call failures:
  - Ensure SupportsToolCalls is true for the selected backend and that tools are properly defined in AIRequest.
- Streaming interruptions:
  - ContextManager cancels streams gracefully; verify cancellation tokens and frontend stop buttons.

**Section sources**
- [DashScopeClient.cs:231-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L231-L273)
- [VolcengineArkClient.cs:224-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L224-L264)
- [OllamaClient.cs:232-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L232-L247)
- [ContextManager.cs:770-774](file://src/SiliconLife.Core/AI/ContextManager.cs#L770-L774)

## Conclusion
The multi-backend AI client system provides a robust, extensible foundation for integrating diverse AI providers. The IAIClient interface and factory pattern enable flexible configuration and UI-driven setup. ContextManager orchestrates conversation, tool calls, and persistence, while streaming and rate-limiting strategies ensure responsiveness and reliability. By following the provided patterns and examples, teams can integrate additional backends and tailor configurations for varied use cases.

## Appendices

### API Definitions
- IAIClient:
  - Methods: Chat, ChatAsync, ChatStreamAsync, Generate variants.
  - Properties: Endpoint, DefaultModel, StreamingMode, SupportsToolCalls.
- IAIClientFactory:
  - Methods: CreateClient, GetConfigKeysMetadata, GetConfigKeyOptions.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)