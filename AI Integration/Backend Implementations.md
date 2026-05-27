# Backend Implementations

<cite>
**Referenced Files in This Document**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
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
This document provides comprehensive technical documentation for the three AI backend implementations: DashScope (Alibaba Cloud Bailian), Ollama, and Volcengine Ark. It covers client implementations, configuration requirements, authentication methods, API endpoints, request/response formats, streaming capabilities, tool calling support, setup instructions, configuration examples, troubleshooting, and factory classes responsible for creating and managing client instances. It also includes performance characteristics and use-case recommendations to help you choose the right backend for your needs.

## Project Structure
The AI backends are implemented as separate client classes that adhere to a shared interface and are managed by dedicated factories. The core abstractions live in the SiliconLife.Core project, while the concrete implementations and factories reside in SiliconLife.Common. The application’s default configuration demonstrates how to wire a client type and initial parameters.

```mermaid
graph TB
subgraph "Core Abstractions"
IAIC["IAIClient"]
IAIF["IAIClientFactory"]
AIReq["AIRequest"]
AIResp["AIResponse"]
Msg["Message"]
end
subgraph "Concrete Clients"
DSC["DashScopeClient"]
OC["OllamaClient"]
VAC["VolcengineArkClient"]
end
subgraph "Factories"
DSF["DashScopeClientFactory"]
OF["OllamaClientFactory"]
VAF["VolcengineArkClientFactory"]
end
subgraph "App Config"
AC["AppConfigData"]
end
IAIC --> DSC
IAIC --> OC
IAIC --> VAC
IAIF --> DSF
IAIF --> OF
IAIF --> VAF
AC --> IAIF
AIReq --> IAIC
AIResp --> IAIC
Msg --> AIReq
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)
- [AppConfigData.cs:47-57](file://src/SiliconLife.App/Data/AppConfigData.cs#L47-L57)

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [AppConfigData.cs:47-57](file://src/SiliconLife.App/Data/AppConfigData.cs#L47-L57)

## Core Components
- IAIClient: Defines the contract for all AI clients, including chat, async chat, streaming chat, and generation APIs. It also exposes endpoint, default model, streaming mode, and tool-call support flags.
- IAIClientFactory: Provides creation of client instances and metadata for configuration forms, including localized labels and optional values for dropdowns.
- AIRequest/AIResponse: Shared request/response models used across clients, supporting roles, tool calls, thinking content, and token usage.
- Message: Enumerates roles and helpers for constructing messages with optional thinking and tool-call linkage.

These components enable a uniform way to interact with different AI providers while allowing each provider to adapt request/response formats and capabilities.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

## Architecture Overview
Each backend client implements IAIClient and encapsulates provider-specific request/response models, authentication, endpoints, and streaming logic. Factories construct clients from configuration dictionaries and supply UI metadata and options.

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
class DashScopeClient
class OllamaClient
class VolcengineArkClient
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, config, lang) Dictionary~string,string?~
}
class DashScopeClientFactory
class OllamaClientFactory
class VolcengineArkClientFactory
IAIClient <|.. DashScopeClient
IAIClient <|.. OllamaClient
IAIClient <|.. VolcengineArkClient
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. VolcengineArkClientFactory
```

**Diagram sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

## Detailed Component Analysis

### DashScope (Alibaba Cloud Bailian)
- Purpose: OpenAI-compatible API client for DashScope with tool calling, streaming, and reasoning content support.
- Authentication: Bearer token via Authorization header.
- Endpoints: Provider-specific regional endpoints mapped by region; default endpoint selection included.
- Request/Response:
  - Request: OpenAI-compatible chat completions payload with optional tools and stream flag.
  - Response: Includes content, optional reasoning content, tool calls, and usage metrics.
- Streaming: SSE-like streaming with incremental content and reasoning; accumulates tool_calls across chunks; final chunk includes usage.
- Tool Calling: Supported via tools and tool_calls; arguments serialized as JSON strings in provider format.
- Rate Control: Two-layer control—self-imposed minimum interval and server-side 429 handling with exponential backoff.
- Factory: Provides region mapping, model discovery via /models endpoint, and localized UI metadata.

Setup and Configuration
- Required fields: apiKey, region, model.
- Optional: minRequestIntervalMs (client constructor parameter).
- Example configuration keys: apiKey, region, model.

```mermaid
sequenceDiagram
participant App as "Application"
participant DSF as "DashScopeClientFactory"
participant DSC as "DashScopeClient"
participant HTTP as "DashScope API"
App->>DSF : CreateClient({apiKey, region, model})
DSF-->>App : IAIClient (DashScopeClient)
App->>DSC : ChatAsync(AIRequest)
DSC->>DSC : BuildRequestBody (OpenAI-compatible)
DSC->>HTTP : POST /compatible-mode/v1/chat/completions
HTTP-->>DSC : 200 OK (JSON)
DSC-->>App : AIResponse (content, usage, tool_calls)
```

**Diagram sources**
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)

**Section sources**
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [DashScopeClient.cs:280-464](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L280-L464)
- [DashScopeClient.cs:548-648](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L548-L648)
- [DashScopeClient.cs:668-750](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L668-L750)
- [DashScopeClient.cs:757-790](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L757-L790)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [DashScopeClientFactory.cs:176-217](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L176-L217)

### Ollama
- Purpose: Native Ollama client supporting tool calling and streaming; includes a generation endpoint for non-chat prompts.
- Authentication: No authentication by default; configurable endpoint.
- Endpoints: /api/chat for chat/streaming; /api/generate for non-chat generation; /api/tags for model discovery.
- Request/Response:
  - Request: Native Ollama format with optional tools; supports temperature, num_predict, and stream flags.
  - Response: Includes content, optional thinking, tool_calls, and evaluation counts; Done/DoneReason indicates completion.
- Streaming: Line-delimited JSON chunks; accumulates tool_calls across chunks; final chunk includes usage.
- Tool Calling: Supported via tools and tool_calls; arguments are JSON objects (not strings).
- Model Loading: Special handling for “load” DoneReason; client retries automatically.
- Factory: Provides endpoint/model configuration and model options via /api/tags.

Setup and Configuration
- Required fields: endpoint, model.
- Optional: temperature, maxTokens (via request parameters).
- Example configuration keys: endpoint, model, temperature, maxTokens.

```mermaid
sequenceDiagram
participant App as "Application"
participant OF as "OllamaClientFactory"
participant OC as "OllamaClient"
participant HTTP as "Ollama API"
App->>OF : CreateClient({endpoint, model})
OF-->>App : IAIClient (OllamaClient)
App->>OC : ChatAsync(AIRequest)
OC->>OC : BuildRequestBody (Native Ollama)
OC->>HTTP : POST /api/chat
HTTP-->>OC : 200 OK (JSON chunks)
OC-->>App : AIResponse (streaming tokens, tool_calls)
OC-->>App : Final AIResponse (usage, tool_calls)
```

**Diagram sources**
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)

**Section sources**
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)
- [OllamaClient.cs:484-532](file://src/SiliconLife.Common/AI/OllamaClient.cs#L484-L532)
- [OllamaClient.cs:591-653](file://src/SiliconLife.Common/AI/OllamaClient.cs#L591-L653)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [OllamaClientFactory.cs:117-158](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L117-L158)

### Volcengine Ark
- Purpose: OpenAI-compatible API client for Volcengine Ark with tool calling, streaming, and reasoning content support.
- Authentication: Bearer token via Authorization header.
- Endpoints: Default endpoint fixed; model parameter is an inference endpoint ID.
- Request/Response:
  - Request: OpenAI-compatible chat completions payload with optional tools and stream flag.
  - Response: Includes content, optional reasoning content, tool calls, and usage metrics.
- Streaming: SSE-like streaming with incremental content and reasoning; accumulates tool_calls across chunks; final chunk includes usage.
- Tool Calling: Supported via tools and tool_calls; arguments serialized as JSON strings in provider format.
- Rate Control: Two-layer control—self-imposed minimum interval and server-side 429 handling with exponential backoff.
- Factory: Provides endpoint discovery via /api/v3/endpoints and localized UI metadata.

Setup and Configuration
- Required fields: apiKey, endpointId.
- Example configuration keys: apiKey, endpointId.

```mermaid
sequenceDiagram
participant App as "Application"
participant VAF as "VolcengineArkClientFactory"
participant VAC as "VolcengineArkClient"
participant HTTP as "Volcengine Ark API"
App->>VAF : CreateClient({apiKey, endpointId})
VAF-->>App : IAIClient (VolcengineArkClient)
App->>VAC : ChatAsync(AIRequest)
VAC->>VAC : BuildRequestBody (OpenAI-compatible)
VAC->>HTTP : POST /api/v3/chat/completions
HTTP-->>VAC : 200 OK (JSON)
VAC-->>App : AIResponse (content, usage, tool_calls)
```

**Diagram sources**
- [VolcengineArkClientFactory.cs:37-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L48)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)

**Section sources**
- [VolcengineArkClient.cs:93-152](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L152)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [VolcengineArkClient.cs:271-454](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L271-L454)
- [VolcengineArkClient.cs:538-638](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L538-L638)
- [VolcengineArkClient.cs:658-740](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L658-L740)
- [VolcengineArkClient.cs:747-800](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L747-L800)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)
- [VolcengineArkClientFactory.cs:109-151](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L109-L151)

### Conceptual Overview
The following flow illustrates how a request moves through the system, highlighting provider-specific adaptations and shared abstractions.

```mermaid
flowchart TD
Start(["Build AIRequest"]) --> MapMsgs["Map Messages<br/>roles, tool_calls, thinking"]
MapMsgs --> BuildReq["Build Provider Request Body"]
BuildReq --> Auth["Add Auth Header (if required)"]
Auth --> Send["POST to Provider Endpoint"]
Send --> Resp{"HTTP Success?"}
Resp --> |No| HandleErr["Handle Errors<br/>Rate limits, timeouts"]
Resp --> |Yes| Parse["Parse Response<br/>content, tool_calls, usage"]
Parse --> StreamCheck{"Streaming?"}
StreamCheck --> |Yes| Yield["Yield Chunks<br/>accumulate tool_calls"]
StreamCheck --> |No| Return["Return Final Response"]
Yield --> Return
HandleErr --> Retry["Exponential Backoff / Retry"]
Retry --> Send
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
- Cohesion: Each client encapsulates provider-specific logic (request/response models, endpoints, parsing).
- Coupling: Clients depend on shared AIRequest/AIResponse and Message types; factories depend on configuration dictionaries and localization.
- External Dependencies: HTTP client usage, JSON serialization, logging, and optional localization services.

```mermaid
graph TB
AC["AppConfigData"] --> OF["OllamaClientFactory"]
AC --> DSF["DashScopeClientFactory"]
AC --> VAF["VolcengineArkClientFactory"]
OF --> OC["OllamaClient"]
DSF --> DSC["DashScopeClient"]
VAF --> VAC["VolcengineArkClient"]
OC --> HTTP1["Ollama API"]
DSC --> HTTP2["DashScope API"]
VAC --> HTTP3["Volcengine Ark API"]
```

**Diagram sources**
- [AppConfigData.cs:47-57](file://src/SiliconLife.App/Data/AppConfigData.cs#L47-L57)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [VolcengineArkClientFactory.cs:37-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L48)

**Section sources**
- [AppConfigData.cs:47-57](file://src/SiliconLife.App/Data/AppConfigData.cs#L47-L57)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [VolcengineArkClientFactory.cs:37-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L48)

## Performance Considerations
- Streaming vs Non-streaming:
  - All three clients support streaming and non-streaming modes; streaming is generally preferred for responsiveness.
- Rate Control:
  - DashScope and Volcengine Ark implement self-imposed minimum intervals and server-side 429 handling with exponential backoff.
  - Ollama includes model-loading detection and automatic retry.
- Token Usage:
  - Clients populate PromptTokens, CompletionTokens, and TotalTokens when available; streaming final chunks often carry usage.
- Throughput:
  - Streaming reduces perceived latency by yielding incremental tokens.
  - Provider-specific timeouts and endpoint availability impact throughput.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Authentication Failures:
  - Verify API key correctness and region/endpoint mapping for DashScope and Volcengine Ark.
- Rate Limits:
  - Expect 429 responses; clients implement exponential backoff. Consider increasing minRequestIntervalMs for DashScope/Volcengine Ark.
- Network/Timeout Errors:
  - Check connectivity to endpoint; adjust timeouts and retry logic where applicable.
- Model Not Loaded (Ollama):
  - “load” DoneReason triggers automatic retry; ensure the model is pulled and loaded.
- Tool Calls:
  - Ensure tools are provided in the request and parsed correctly in responses; verify argument serialization differences between providers.

**Section sources**
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [DashScopeClient.cs:796-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L796-L800)
- [OllamaClient.cs:181-247](file://src/SiliconLife.Common/AI/OllamaClient.cs#L181-L247)
- [OllamaClient.cs:498-500](file://src/SiliconLife.Common/AI/OllamaClient.cs#L498-L500)
- [VolcengineArkClient.cs:169-264](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L169-L264)
- [VolcengineArkClient.cs:785-800](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L785-L800)

## Conclusion
DashScope, Ollama, and Volcengine Ark each offer distinct advantages:
- DashScope: Strong tool calling, streaming, and regional endpoint flexibility; suitable for production-grade cloud deployments.
- Ollama: Fully local deployment with native tool calling and generation endpoints; ideal for privacy-sensitive or offline scenarios.
- Volcengine Ark: OpenAI-compatible API with inference endpoint IDs and robust streaming; suited for enterprise cloud workloads.

Choose based on deployment preferences, privacy requirements, and provider ecosystem compatibility. The shared IAIClient abstraction and factory pattern ensure consistent integration regardless of backend.