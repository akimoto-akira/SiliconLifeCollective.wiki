# Custom AI Integration

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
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
This document provides a comprehensive guide to implementing custom AI backends and integrating them with the Silicon Life platform. It explains how to create new IAIClient implementations, satisfy interface requirements, implement streaming support, and manage error handling. It also documents the factory pattern used for client registration and lifecycle management, configuration and authentication integration, API endpoint customization, practical examples for popular AI services, rate limiting and fallback strategies, performance optimization, caching strategies, and monitoring integration.

## Project Structure
The AI integration spans three layers:
- Core abstractions and orchestration in SiliconLife.Core
- Concrete client implementations in SiliconLife.Common
- Web UI configuration and discovery in SiliconLife.App

```mermaid
graph TB
subgraph "Core"
IA["IAIClient.cs"]
IF["IAIClientFactory.cs"]
AR["AIRequest.cs"]
RESP["AIResponse.cs"]
MSG["Message.cs"]
CM["ContextManager.cs"]
SCM["StreamCancellationManager.cs"]
end
subgraph "Common"
DS["DashScopeClient.cs"]
DSCF["DashScopeClientFactory.cs"]
OL["OllamaClient.cs"]
OLF["OllamaClientFactory.cs"]
VA["VolcengineArkClient.cs"]
VACF["VolcengineArkClientFactory.cs"]
end
subgraph "App"
IC["InitController.cs"]
CC["ConfigController.cs"]
end
CM --> IA
CM --> AR
CM --> RESP
CM --> SCM
DS --> IA
OL --> IA
VA --> IA
DSCF --> IF
OLF --> IF
VACF --> IF
IC --> IF
CC --> IF
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [DashScopeClient.cs:97-843](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L843)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClient.cs:124-655](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L655)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [VolcengineArkClient.cs:93-827](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L827)
- [VolcengineArkClientFactory.cs:25-158](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L158)
- [InitController.cs:273-381](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L273-L381)
- [ConfigController.cs:486-520](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L486-L520)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [DashScopeClient.cs:97-843](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L843)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClient.cs:124-655](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L655)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [VolcengineArkClient.cs:93-827](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L827)
- [VolcengineArkClientFactory.cs:25-158](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L158)
- [InitController.cs:273-381](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L273-L381)
- [ConfigController.cs:486-520](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L486-L520)

## Core Components
- IAIClient defines the contract for AI clients, including chat, generation, and streaming APIs, plus capabilities like streaming mode and tool call support.
- IAIClientFactory defines how to instantiate clients from configuration dictionaries and how to expose configuration metadata to the UI.
- AIRequest and AIResponse encapsulate request/response payloads and token accounting.
- Message and MessageRole define the conversation roles and tool call semantics.
- ContextManager orchestrates context building, tool call loops, persistence, and streaming delivery.
- StreamCancellationManager manages cancellation tokens per channel for streaming.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

## Architecture Overview
The platform uses a factory-driven registration mechanism to discover and configure AI clients at runtime. The Web UI queries factories for configuration metadata and options, then persists configuration into the system. ContextManager builds AIRequest objects, invokes IAIClient, and coordinates tool call loops and streaming.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant IC as "InitController"
participant CF as "IAIClientFactory"
participant CC as "ConfigController"
participant CM as "ContextManager"
participant AC as "IAIClient"
UI->>IC : "GET /init/ai-clients"
IC->>CF : "Discover factories via reflection"
CF-->>IC : "Factory types and metadata"
IC-->>UI : "Client types and help topics"
UI->>CC : "POST AI config values"
CC->>CF : "CreateClient(config)"
CF-->>CC : "IAIClient instance"
CC-->>UI : "Config saved"
UI->>CM : "Send message"
CM->>AC : "Chat/ChatAsync/ChatStreamAsync"
AC-->>CM : "AIResponse or stream chunks"
CM-->>UI : "Response or streamed tokens"
```

**Diagram sources**
- [InitController.cs:273-381](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L273-L381)
- [ConfigController.cs:486-520](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L486-L520)
- [ContextManager.cs:697-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L697-L730)
- [IAIClient.cs:54-131](file://src/SiliconLife.Core/AI/IAIClient.cs#L54-L131)
- [IAIClientFactory.cs:26-57](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L26-L57)

## Detailed Component Analysis

### Creating a New IAIClient Implementation
Follow these steps to implement a new AI backend:
1. Define a class implementing IAIClient with Endpoint, DefaultModel, StreamingMode, SupportsToolCalls, and all required methods (Chat, ChatAsync, ChatStreamAsync, and convenience overloads).
2. Implement request serialization and response parsing tailored to your provider’s API format.
3. Integrate authentication (e.g., bearer tokens) via HTTP headers.
4. Implement streaming support if the provider offers Server-Sent Events or chunked responses.
5. Implement robust error handling and retries, including rate-limiting scenarios.
6. Optionally integrate rate control and token usage auditing.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+bool? SupportsToolCalls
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
class DashScopeClient
class OllamaClient
class VolcengineArkClient
IAIClient <|.. DashScopeClient
IAIClient <|.. OllamaClient
IAIClient <|.. VolcengineArkClient
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)

### Factory Pattern and Registration
Factories implement IAIClientFactory to:
- Create IAIClient instances from configuration dictionaries
- Provide configuration metadata for UI rendering
- Offer optional values for dropdowns (e.g., models, endpoints)

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(Dictionary~string,object~) IAIClient
+GetConfigKeysMetadata(Language) Dictionary~string,string~
+GetConfigKeyOptions(string,Dictionary~string,object~,Language) Dictionary~string,string~?
}
class DashScopeClientFactory
class OllamaClientFactory
class VolcengineArkClientFactory
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. VolcengineArkClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [VolcengineArkClientFactory.cs:25-158](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L158)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [VolcengineArkClientFactory.cs:25-158](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L158)

### Configuration Management and Authentication
- Configuration keys are surfaced to the UI via factories’ metadata and options.
- The Web UI renders appropriate controls (text inputs vs. dropdowns) based on options.
- Authentication is integrated via HTTP headers (e.g., Bearer tokens).
- AIClientConfigAttribute can mark properties that belong to a specific client type.

```mermaid
flowchart TD
Start(["User edits AI config"]) --> FetchMeta["InitController discovers factories<br/>and fetches metadata/options"]
FetchMeta --> Render["ConfigController renders fields<br/>based on options"]
Render --> Save["Persist AIConfig values"]
Save --> CreateClient["Factory.CreateClient(config)<br/>returns IAIClient"]
CreateClient --> UseClient["ContextManager uses IAIClient"]
```

**Diagram sources**
- [InitController.cs:273-381](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L273-L381)
- [ConfigController.cs:486-520](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L486-L520)
- [DashScopeClientFactory.cs:86-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L155)
- [OllamaClientFactory.cs:49-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L112)
- [VolcengineArkClientFactory.cs:54-103](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L54-L103)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)

**Section sources**
- [InitController.cs:273-381](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L273-L381)
- [ConfigController.cs:486-520](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L486-L520)
- [DashScopeClientFactory.cs:86-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L155)
- [OllamaClientFactory.cs:49-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L112)
- [VolcengineArkClientFactory.cs:54-103](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L54-L103)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)

### Streaming Support and Real-Time Delivery
- IAIClient.ChatStreamAsync yields incremental AIResponse chunks.
- ContextManager.GetResponseStreamAsync orchestrates streaming, delivers chunks to the IM layer, and aggregates final results.
- StreamCancellationManager enables per-channel cancellation.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant CM as "ContextManager"
participant AC as "IAIClient"
participant SCM as "StreamCancellationManager"
UI->>CM : "GetResponseStreamAsync()"
CM->>SCM : "CreateToken(channelId)"
CM->>AC : "ChatStreamAsync(request, token)"
loop "For each chunk"
AC-->>CM : "AIResponse chunk"
CM-->>UI : "StreamChunk(content/thinking)"
end
CM-->>UI : "Final AIResponse"
UI->>SCM : "CancelStream(channelId) (optional)"
```

**Diagram sources**
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)
- [IAIClient.cs:71-71](file://src/SiliconLife.Core/AI/IAIClient.cs#L71-L71)

**Section sources**
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)
- [IAIClient.cs:71-71](file://src/SiliconLife.Core/AI/IAIClient.cs#L71-L71)

### Error Handling and Fallback Strategies
- Clients implement layered rate control and retry logic for transient failures and 429 responses.
- ContextManager.GetResponseAsync includes a fallback path for connection errors by attempting to use global configuration.
- Clients log detailed errors and return AIResponse.Failed with descriptive messages.

```mermaid
flowchart TD
Req["Send request"] --> Resp{"HTTP success?"}
Resp --> |No| RL{"429 rate-limited?"}
RL --> |Yes| Backoff["Exponential backoff retry"]
RL --> |No| Fail["Return AIResponse.Failed"]
Resp --> |Yes| Parse["Parse response"]
Parse --> Done["Return AIResponse"]
Backoff --> Req
```

**Diagram sources**
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [ContextManager.cs:723-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L723-L730)

**Section sources**
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [ContextManager.cs:723-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L723-L730)

### Practical Examples: Integrating Popular AI Services
- DashScopeClient: Implements OpenAI-compatible API with Bearer token auth, supports tool calls and streaming, includes rate control and retry logic.
- OllamaClient: Uses native Ollama API, supports tool calls and streaming, handles model loading delays and tool call accumulation.
- VolcengineArkClient: Implements OpenAI-compatible API with Bearer token auth, supports tool calls and streaming, includes rate control and retry logic.

**Section sources**
- [DashScopeClient.cs:97-843](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L843)
- [OllamaClient.cs:124-655](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L655)
- [VolcengineArkClient.cs:93-827](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L827)

### Tool Calls and Context Injection
- ContextManager builds AIRequest with system prompts, knowledge context, memory context, and conversation history.
- Tool definitions are injected when IAIClient.SupportsToolCalls is not false.
- Tool calls are executed and results are fed back to the AI until a plain-text response is produced.

```mermaid
flowchart TD
Build["Build AIRequest"] --> InjectTools{"SupportsToolCalls?"}
InjectTools --> |true| AddTools["Add ToolDefinitions"]
InjectTools --> |false| SkipTools["Skip tool injection"]
AddTools --> Send["Send to IAIClient"]
SkipTools --> Send
Send --> Response{"HasToolCalls?"}
Response --> |Yes| Execute["ExecuteToolCalls"] --> Feed["Feed ToolResults"] --> Send
Response --> |No| Persist["Persist AssistantMessage"] --> Done["Complete"]
```

**Diagram sources**
- [ContextManager.cs:424-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L424-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

**Section sources**
- [ContextManager.cs:424-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L424-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

## Dependency Analysis
- ContextManager depends on IAIClient for all AI operations and on StreamCancellationManager for cancellation.
- Factories depend on localization and HTTP clients to fetch dynamic options and create IAIClient instances.
- Clients depend on HTTP clients, JSON serializers, and logging.

```mermaid
graph LR
CM["ContextManager.cs"] --> IA["IAIClient.cs"]
CM --> SCM["StreamCancellationManager.cs"]
DSCF["DashScopeClientFactory.cs"] --> IF["IAIClientFactory.cs"]
OLF["OllamaClientFactory.cs"] --> IF
VACF["VolcengineArkClientFactory.cs"] --> IF
DS["DashScopeClient.cs"] --> IA
OL["OllamaClient.cs"] --> IA
VA["VolcengineArkClient.cs"] --> IA
```

**Diagram sources**
- [ContextManager.cs:45-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L45-L98)
- [StreamCancellationManager.cs:26-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L26-L48)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [OllamaClientFactory.cs:31-42](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L42)
- [VolcengineArkClientFactory.cs:37-47](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L47)
- [DashScopeClient.cs:140-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L140-L156)
- [OllamaClient.cs:154-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L154-L167)
- [VolcengineArkClient.cs:135-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L135-L152)

**Section sources**
- [ContextManager.cs:45-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L45-L98)
- [StreamCancellationManager.cs:26-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L26-L48)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [OllamaClientFactory.cs:31-42](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L42)
- [VolcengineArkClientFactory.cs:37-47](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L47)
- [DashScopeClient.cs:140-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L140-L156)
- [OllamaClient.cs:154-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L154-L167)
- [VolcengineArkClient.cs:135-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L135-L152)

## Performance Considerations
- Streaming reduces perceived latency and improves UX; ensure providers support streaming and handle partial responses efficiently.
- Rate control: enforce minimum intervals between requests and implement exponential backoff on 429 responses.
- Token usage auditing: record prompt/completion/total tokens to monitor costs and optimize prompts.
- Caching: cache model lists and endpoint IDs fetched from providers to reduce startup overhead.
- Concurrency: use semaphore-based rate limiting to serialize requests when needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Connection errors: Inspect logs for HttpRequestException and TaskCanceledException; ContextManager.GetResponseAsync falls back to global configuration on connection errors.
- Rate limits: Both DashScopeClient and VolcengineArkClient implement layered rate control; verify Retry-After handling and exponential backoff.
- Streaming issues: Ensure provider supports streaming and that the client parses chunk formats correctly; use StreamCancellationManager to cancel stuck streams.
- Tool call failures: Verify IAIClient.SupportsToolCalls and that tool definitions are properly injected; confirm tool execution results are serialized correctly.

**Section sources**
- [ContextManager.cs:723-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L723-L730)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [StreamCancellationManager.cs:56-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L92)

## Conclusion
By adhering to the IAIClient contract, implementing robust error handling and rate control, and leveraging the factory pattern for configuration and discovery, you can seamlessly integrate custom AI backends into the Silicon Life platform. The provided examples demonstrate best practices for streaming, tool calls, authentication, and fallback strategies, ensuring reliable and scalable AI integrations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Step-by-Step: Implementing a New IAIClient
1. Create a class implementing IAIClient with Endpoint, DefaultModel, StreamingMode, SupportsToolCalls, and all required methods.
2. Implement request serialization and response parsing aligned with your provider’s API.
3. Integrate authentication via HTTP headers.
4. Implement streaming support and handle partial responses.
5. Add rate control and retry logic for resilience.
6. Implement a factory class implementing IAIClientFactory to create your client from configuration and provide UI metadata.
7. Register your factory so it is discoverable by the Web UI.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)