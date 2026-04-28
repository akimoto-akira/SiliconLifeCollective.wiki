# AI Client Architecture

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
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
This document describes the AI client architecture that underpins the AI integration system. It focuses on the IAIClient interface design, method signatures for synchronous and asynchronous operations, streaming capabilities, and specialized generation methods. It also documents the factory pattern used to register and instantiate pluggable AI providers, client lifecycle management, endpoint configuration, model selection mechanisms, and the relationship between clients and the broader system architecture, including dependency injection patterns and service registration.

## Project Structure
The AI client architecture spans two primary areas:
- Core abstractions and shared models reside in the Core project.
- Concrete implementations and factories reside in the Common project.

```mermaid
graph TB
subgraph "Core"
IAIC["IAIClient.cs"]
IFactory["IAIClientFactory.cs"]
Req["AIRequest.cs"]
Resp["AIResponse.cs"]
Msg["Message.cs"]
ChatMsg["ChatMessage.cs"]
ToolDef["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
end
subgraph "Common"
DSF["DashScopeClientFactory.cs"]
OF["OllamaClientFactory.cs"]
DSHelp["IAIClientFactoryHelp.cs"]
DSC["DashScopeClient.cs"]
OL["OllamaClient.cs"]
end
IAIC --> DSC
IAIC --> OL
IFactory --> DSF
IFactory --> OF
DSF --> DSHelp
OF --> DSHelp
Req --> DSC
Req --> OL
Resp --> DSC
Resp --> OL
Msg --> DSC
Msg --> OL
ChatMsg --> DSC
ChatMsg --> OL
ToolDef --> DSC
ToolDef --> OL
ToolCall --> DSC
ToolCall --> OL
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)

## Core Components
This section outlines the foundational abstractions and shared data models used across AI clients.

- IAIClient: Defines the contract for AI clients, including:
  - Properties: Endpoint, DefaultModel, StreamingMode
  - Methods: Chat overloads (single user message, system + user message), ChatAsync variants, ChatStreamAsync, Generate overloads, and GenerateAsync variants
- AIRequest: Encapsulates the model, conversation messages, and optional tools for AI requests.
- AIResponse: Encapsulates the model, content, thinking, tool calls, token usage, success/error state, and streaming finalization flag.
- Message and MessageRole: Define roles and message structures for conversations.
- ToolDefinition and ToolCall: Define tool schemas and tool invocation requests/responses.

These components enable a unified interface for chat and generation tasks, tool calling, and streaming responses.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Architecture Overview
The AI client architecture follows a factory-driven, pluggable design:
- IAIClientFactory creates IAIClient instances from configuration dictionaries.
- Concrete factories (DashScopeClientFactory, OllamaClientFactory) encapsulate provider-specific configuration, endpoint resolution, and model discovery.
- Concrete clients (DashScopeClient, OllamaClient) implement IAIClient and handle HTTP communication, request/response mapping, and streaming.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(AIRequest) AIResponse
+ChatAsync(AIRequest) Task~AIResponse~
+ChatStreamAsync(AIRequest, CancellationToken) IAsyncEnumerable~AIResponse~
+Chat(string) AIResponse
+ChatAsync(string) Task~AIResponse~
+Chat(string,string) AIResponse
+ChatAsync(string,string) Task~AIResponse~
+Generate(string) AIResponse
+GenerateAsync(string) Task~AIResponse~
+Generate(string,string) AIResponse
+GenerateAsync(string,string) Task~AIResponse~
}
class IAIClientFactory {
+CreateClient(Dictionary~string,object~) IAIClient
+GetConfigKeysMetadata(Language) Dictionary~string,string~
+GetConfigKeyOptions(string,Dictionary~string,object~,Language) Dictionary~string,string~?
}
class IAIClientFactoryHelp {
+GetHelpTopicId() string?
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(lang) Dictionary~string,string~
+GetConfigKeyOptions(key,config,lang) Dictionary~string,string~?
+GetHelpTopicId() string?
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(lang) Dictionary~string,string~
+GetConfigKeyOptions(key,config,lang) Dictionary~string,string~?
+GetHelpTopicId() string?
}
class DashScopeClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
+GenerateAsync(...)
}
class OllamaClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
+GenerateAsync(...)
}
IAIClient <|.. DashScopeClient
IAIClient <|.. OllamaClient
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactoryHelp <|.. DashScopeClientFactory
IAIClientFactoryHelp <|.. OllamaClientFactory
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)

## Detailed Component Analysis

### IAIClient Interface
The IAIClient interface defines a comprehensive contract for AI providers:
- Endpoint: Provider endpoint URL.
- DefaultModel: Default model identifier.
- StreamingMode: null indicates both modes supported (prefer streaming), true indicates streaming-only, false indicates non-streaming-only.
- Chat methods: Overloads for convenience (single message, system + user), plus async and streaming variants.
- Generate methods: Overloads for non-chat generation, plus async variants.

```mermaid
flowchart TD
Start(["IAIClient Contract"]) --> Props["Properties<br/>Endpoint, DefaultModel, StreamingMode"]
Props --> ChatSync["Chat(AIRequest)"]
Props --> ChatAsync["ChatAsync(AIRequest)"]
Props --> ChatStream["ChatStreamAsync(AIRequest, CancellationToken)"]
Props --> ChatConvenience["Chat overloads:<br/>userMessage<br/>systemPrompt + userMessage"]
Props --> GenSync["Generate(string)"]
Props --> GenAsync["GenerateAsync(string)"]
Props --> GenConvenience["Generate overloads:<br/>systemPrompt + prompt"]
ChatStream --> StreamFinal["IsStreamFinal on final chunk"]
ChatConvenience --> ChatSync
GenConvenience --> GenSync
Start --> Docs["Unified contract for chat, generation, tool calls, streaming"]
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

### DashScopeClient Implementation
DashScopeClient implements IAIClient and integrates with Alibaba Cloud DashScope (Bailian) API:
- Authentication: Bearer token via Authorization header.
- Endpoint: Resolved per region mapping; supports OpenAI-compatible chat completions endpoint.
- Streaming: Supports server-sent events-style streaming with incremental token content and reasoning content.
- Tool calls: Supports tool definitions and tool_calls parsing with argument reconstruction.
- Error handling: Comprehensive logging and error wrapping via AIResponse.Failed.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Factory as "DashScopeClientFactory"
participant Client as "DashScopeClient"
participant HTTP as "HttpClient"
participant API as "DashScope API"
Caller->>Factory : CreateClient(config)
Factory-->>Caller : IAIClient (DashScopeClient)
Caller->>Client : ChatAsync(AIRequest)
Client->>HTTP : POST Endpoint (JSON body)
HTTP->>API : Request
API-->>HTTP : Response (or stream)
HTTP-->>Client : Response
Client->>Client : Parse JSON -> AIResponse
Client-->>Caller : AIResponse
```

**Diagram sources**
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L156-L200)

**Section sources**
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L156-L200)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L207-L391)
- [DashScopeClient.cs:438-470](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L438-L470)
- [DashScopeClient.cs:475-500](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L475-L500)
- [DashScopeClient.cs:505-575](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L505-L575)
- [DashScopeClient.cs:595-641](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L595-L641)
- [DashScopeClient.cs:646-674](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L646-L674)

### OllamaClient Implementation
OllamaClient implements IAIClient and integrates with the native Ollama API:
- Endpoint: Local or remote Ollama endpoint (default http://localhost:11434).
- Streaming: Native streaming via newline-delimited JSON chunks; accumulates tool calls across chunks.
- Tool calls: Supports tool definitions and tool_calls parsing; handles both chat and generate modes.
- Model loading: Detects “load” completion reason and retries appropriately.
- Error handling: Robust parsing and error propagation via AIResponse.Failed.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Factory as "OllamaClientFactory"
participant Client as "OllamaClient"
participant HTTP as "HttpClient"
participant API as "Ollama API"
Caller->>Factory : CreateClient(config)
Factory-->>Caller : IAIClient (OllamaClient)
Caller->>Client : ChatStreamAsync(AIRequest)
Client->>HTTP : POST /api/chat (stream=true)
HTTP->>API : Request
loop Stream chunks
API-->>HTTP : JSON chunk
HTTP-->>Client : Chunk
Client->>Client : Parse chunk -> AIResponse (incremental)
Client-->>Caller : AIResponse (Content/Thinking/ToolCalls)
end
API-->>HTTP : Final chunk (Done=true)
HTTP-->>Client : Final chunk
Client->>Client : Aggregate usage -> AIResponse (IsStreamFinal=true)
Client-->>Caller : Final AIResponse
```

**Diagram sources**
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)

**Section sources**
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)
- [OllamaClient.cs:479-527](file://src/SiliconLife.Common/AI/OllamaClient.cs#L479-L527)
- [OllamaClient.cs:586-648](file://src/SiliconLife.Common/AI/OllamaClient.cs#L586-L648)

### Factory Pattern and Registration
Factories encapsulate provider-specific configuration and instantiation:
- DashScopeClientFactory:
  - Resolves endpoint by region.
  - Provides localized configuration metadata and model options (dynamic fetch with fallback).
  - Implements IAIClientFactoryHelp for help topic identification.
- OllamaClientFactory:
  - Resolves endpoint and model from config.
  - Provides localized configuration metadata and model options via /api/tags.
  - Implements IAIClientFactoryHelp for help topic identification.

```mermaid
flowchart TD
Config["Provider Config Dict"] --> Factory["IAIClientFactory.CreateClient"]
Factory --> Client["IAIClient Instance"]
Factory --> Meta["GetConfigKeysMetadata"]
Factory --> Options["GetConfigKeyOptions"]
Factory --> Help["GetHelpTopicId"]
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClientFactory.cs:86-107](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L107)
- [DashScopeClientFactory.cs:119-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L119-L155)
- [DashScopeClientFactory.cs:222-223](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L222-L223)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [OllamaClientFactory.cs:49-74](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L74)
- [OllamaClientFactory.cs:85-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L85-L112)
- [OllamaClientFactory.cs:163-163](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L163-L163)

**Section sources**
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [DashScopeClientFactory.cs:86-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L155)
- [DashScopeClientFactory.cs:180-217](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L180-L217)
- [DashScopeClientFactory.cs:222-223](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L222-L223)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [OllamaClientFactory.cs:49-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L112)
- [OllamaClientFactory.cs:117-158](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L117-L158)
- [OllamaClientFactory.cs:163-163](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L163-L163)

### Client Lifecycle Management, Endpoint Configuration, and Model Selection
- Lifecycle:
  - Creation via factories with configuration dictionaries.
  - Clients maintain endpoint and default model; requests may override model per call.
  - Streaming clients expose IAsyncEnumerable for incremental consumption.
- Endpoint configuration:
  - DashScopeClientFactory resolves endpoint by region; supports dynamic model listing.
  - OllamaClientFactory reads endpoint and model from config; attempts to fetch available models from /api/tags.
- Model selection:
  - AIRequest optionally overrides model; otherwise DefaultModel is used.
  - Factories provide localized model options; fallback lists are used when dynamic fetch fails.

**Section sources**
- [DashScopeClientFactory.cs:28-79](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L28-L79)
- [DashScopeClientFactory.cs:136-151](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L136-L151)
- [OllamaClientFactory.cs:34-42](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L34-L42)
- [OllamaClientFactory.cs:90-111](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L90-L111)
- [AIRequest.cs:24-44](file://src/SiliconLife.Core/AI/AIRequest.cs#L24-L44)

### Practical Examples: Implementing Custom AI Clients and Factories
Below are the steps to implement a custom AI client and factory:

- Implement IAIClient:
  - Define Endpoint, DefaultModel, StreamingMode.
  - Implement Chat, ChatAsync, ChatStreamAsync, Generate, and GenerateAsync.
  - Map AIRequest to provider-specific request format and parse provider-specific response into AIResponse.
  - Handle tool calls and streaming semantics (IsStreamFinal).
- Implement IAIClientFactory:
  - CreateClient: Instantiate your IAIClient with endpoint/model from config.
  - GetConfigKeysMetadata: Return localized labels for configuration keys.
  - GetConfigKeyOptions: Return selectable options for keys (e.g., model list) or null for free-text inputs.
  - Optionally implement IAIClientFactoryHelp for help topic identification.
- Register and use:
  - Provide the factory instance to the system (via DI or configuration).
  - Instantiate clients via factory.CreateClient(config).
  - Use Chat/ChatAsync/ChatStreamAsync/Generate/GenerateAsync depending on needs.

```mermaid
flowchart TD
NewFactory["Implement IAIClientFactory"] --> NewClient["Implement IAIClient"]
NewFactory --> Meta["GetConfigKeysMetadata"]
NewFactory --> Options["GetConfigKeyOptions"]
NewFactory --> Help["GetHelpTopicId (optional)"]
NewClient --> Chat["Chat/ChatAsync"]
NewClient --> Stream["ChatStreamAsync"]
NewClient --> Gen["Generate/GenerateAsync"]
NewFactory --> Use["CreateClient(config) -> IAIClient"]
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)

### Relationship to Broader System Architecture
- Conversational context:
  - ChatMessage carries role, thinking, tool call IDs, and token usage for AI-generated messages.
  - Message and MessageRole define roles for building conversation context.
- Tool integration:
  - ToolDefinition and ToolCall define tool schemas and invocations.
  - Clients parse and emit tool calls; downstream systems can execute tools and feed results back as Tool role messages.
- Dependency injection and service registration:
  - Factories are the primary extension points for registering providers.
  - Clients depend on HTTP transport and JSON serialization; logging is used for diagnostics.
  - The system can resolve providers via configuration and inject factories into higher-level services.

```mermaid
graph TB
ChatMsg["ChatMessage.cs"] --> Msg["Message.cs"]
Msg --> IAIC["IAIClient.cs"]
ToolDef["ToolDefinition.cs"] --> IAIC
ToolCall["ToolCall.cs"] --> IAIC
IAIC --> DSC["DashScopeClient.cs"]
IAIC --> OL["OllamaClient.cs"]
IFactory["IAIClientFactory.cs"] --> DSF["DashScopeClientFactory.cs"]
IFactory --> OF["OllamaClientFactory.cs"]
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

## Dependency Analysis
The following diagram shows dependencies among key components:

```mermaid
graph TB
IAIC["IAIClient.cs"] --> DSC["DashScopeClient.cs"]
IAIC --> OL["OllamaClient.cs"]
IFactory["IAIClientFactory.cs"] --> DSF["DashScopeClientFactory.cs"]
IFactory --> OF["OllamaClientFactory.cs"]
DSF --> DSHelp["IAIClientFactoryHelp.cs"]
OF --> DSHelp
Req["AIRequest.cs"] --> DSC
Req --> OL
Resp["AIResponse.cs"] --> DSC
Resp --> OL
Msg["Message.cs"] --> DSC
Msg --> OL
ChatMsg["ChatMessage.cs"] --> DSC
ChatMsg --> OL
ToolDef["ToolDefinition.cs"] --> DSC
ToolDef --> OL
ToolCall["ToolCall.cs"] --> DSC
ToolCall --> OL
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)

## Performance Considerations
- Streaming vs. non-streaming:
  - Streaming reduces perceived latency by yielding incremental tokens; finalize with IsStreamFinal and usage metrics.
- Retry logic:
  - OllamaClient retries on model loading; consider similar patterns for transient network conditions.
- Token usage:
  - Clients populate PromptTokens, CompletionTokens, TotalTokens; use these for auditing and cost estimation.
- JSON parsing:
  - Clients use efficient JSON serialization/deserialization; avoid unnecessary allocations in hot paths.
- HTTP timeouts:
  - Configure appropriate timeouts for provider endpoints to prevent resource leaks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Connection errors:
  - Both clients log connection errors and wrap them in AIResponse.Failed with descriptive messages.
- Timeouts:
  - Clients handle TaskCanceledException and return AIResponse.Failed with timeout messages.
- Model loading (Ollama):
  - Clients detect “load” completion reason and retry; if still loading, return failure indicating model readiness.
- Streaming interruptions:
  - Clients handle OperationCanceledException and cancellation tokens gracefully; ensure callers dispose streams properly.
- Tool call parsing:
  - Clients defensively parse tool calls and accumulate across chunks; malformed chunks are skipped with warnings.

**Section sources**
- [DashScopeClient.cs:185-199](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L185-L199)
- [DashScopeClient.cs:236-240](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L236-L240)
- [OllamaClient.cs:227-241](file://src/SiliconLife.Common/AI/OllamaClient.cs#L227-L241)
- [OllamaClient.cs:362-366](file://src/SiliconLife.Common/AI/OllamaClient.cs#L362-L366)
- [OllamaClient.cs:493-494](file://src/SiliconLife.Common/AI/OllamaClient.cs#L493-L494)

## Conclusion
The AI client architecture provides a clean, extensible abstraction for integrating diverse AI providers. The IAIClient interface unifies chat, generation, tool calls, and streaming across providers. The factory pattern enables easy registration and configuration of providers, with dynamic model discovery and localized UI metadata. Concrete implementations (DashScopeClient, OllamaClient) demonstrate robust error handling, streaming semantics, and tool-call support. Together, these components form a scalable foundation for AI integration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Method Reference (IAIClient)
- Properties
  - Endpoint: string
  - DefaultModel: string
  - StreamingMode: bool? (null = both supported, true = streaming-only, false = non-streaming-only)
- Chat
  - Chat(AIRequest) -> AIResponse
  - ChatAsync(AIRequest) -> Task<AIResponse>
  - ChatStreamAsync(AIRequest, CancellationToken) -> IAsyncEnumerable<AIResponse>
  - Chat(string userMessage) -> AIResponse
  - ChatAsync(string userMessage) -> Task<AIResponse>
  - Chat(string systemPrompt, string userMessage) -> AIResponse
  - ChatAsync(string systemPrompt, string userMessage) -> Task<AIResponse>
- Generate
  - Generate(string prompt) -> AIResponse
  - GenerateAsync(string prompt) -> Task<AIResponse>
  - Generate(string systemPrompt, string prompt) -> AIResponse
  - GenerateAsync(string systemPrompt, string prompt) -> Task<AIResponse>

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

### Data Models Reference
- AIRequest
  - Model: string
  - Messages: List<ChatMessage>
  - Tools: List<ToolDefinition>? (optional)
- AIResponse
  - Model: string
  - Content: string
  - Thinking: string?
  - ToolCalls: List<ToolCall>?
  - PromptTokens/CompletionTokens/TotalTokens: int?
  - Success: bool
  - ErrorMessage: string?
  - IsStreamFinal: bool
- MessageRole
  - System, User, Assistant, Tool
- ToolDefinition
  - Name: string
  - Description: string
  - Parameters: Dictionary<string, object>
- ToolCall
  - Id: string
  - Name: string
  - Arguments: Dictionary<string, object>

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)