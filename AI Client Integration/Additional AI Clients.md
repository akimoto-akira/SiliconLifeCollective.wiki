# Additional AI Clients

<cite>
**Referenced Files in This Document**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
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
This document provides detailed guidance for four additional AI client implementations: LongCat, Volcengine Ark, Qiniu AI, and Herdsman. It explains configuration requirements, API endpoints, authentication methods, model availability discovery, streaming behavior, tool calling support, vision/audio capabilities, context window handling, and practical setup and usage patterns. It also covers provider selection criteria, fallback strategies, and migration between different AI services using the shared IAIClient abstraction.

## Project Structure
The clients are implemented under SiliconLife.Common.AI and conform to a common interface defined in SiliconLife.Core.AI. Each provider has a Client class implementing IAIClient and a Factory class implementing IAIClientFactory (and optionally IAIClientFactoryHelp). Factories provide localized configuration metadata and optional dynamic model or endpoint discovery.

```mermaid
graph TB
subgraph "Core"
IClient["IAIClient"]
IFactory["IAIClientFactory"]
IFactoryHelp["IAIClientFactoryHelp"]
AReq["AIRequest"]
ARsp["AIResponse"]
end
subgraph "Providers"
LC["LongCatClient"]
LCF["LongCatClientFactory"]
VA["VolcengineArkClient"]
VAF["VolcengineArkClientFactory"]
QA["QiniuAIClient"]
QAF["QiniuAIClientFactory"]
HC["HerdsmanClient"]
HCF["HerdsmanClientFactory"]
end
IClient --> LC
IClient --> VA
IClient --> QA
IClient --> HC
IFactory --> LCF
IFactory --> VAF
IFactory --> QAF
IFactory --> HCF
IFactoryHelp --> LCF
IFactoryHelp --> VAF
IFactoryHelp --> QAF
IFactoryHelp --> HCF
LC --> AReq
LC --> ARsp
VA --> AReq
VA --> ARsp
QA --> AReq
QA --> ARsp
HC --> AReq
HC --> ARsp
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)

## Core Components
- IAIClient defines a uniform contract for chat, generation, streaming, capability flags (tool calls, vision, audio), and context window tokens.
- IAIClientFactory creates clients from a configuration dictionary and exposes localized configuration keys and optional dropdown options for UIs.
- IAIClientFactoryHelp provides help topic IDs for each provider’s documentation.
- AIRequest and AIResponse encapsulate request/response payloads including messages, tools, token usage, and streaming markers.

Key behaviors across all four providers:
- OpenAI-compatible chat endpoint format with JSON serialization.
- Streaming via Server-Sent Events style chunks with data lines and final usage statistics.
- Tool calling support with function definitions and incremental accumulation during streaming.
- Reasoning content mapping to a dedicated thinking field when present.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)

## Architecture Overview
All four clients implement IAIClient and are created by their respective factories. The factory reads configuration values (endpoint, apiKey, model, optional contextWindowTokens) and constructs the client. Some factories can dynamically fetch available models or endpoints to populate UI dropdowns.

```mermaid
sequenceDiagram
participant App as "Application"
participant Factory as "Provider Factory"
participant Client as "IAIClient"
participant HTTP as "HTTP Client"
participant Provider as "Provider API"
App->>Factory : CreateClient(config)
Factory-->>App : IAIClient instance
App->>Client : ChatAsync(AIRequest)
Client->>HTTP : POST /chat/completions (OpenAI-compatible)
HTTP-->>Client : JSON response or SSE stream
Client-->>App : AIResponse or IAsyncEnumerable<AIResponse>
```

**Diagram sources**
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

## Detailed Component Analysis

### LongCat Client
- Authentication: Bearer token via Authorization header.
- Endpoint pattern: Base endpoint + "/v1/chat/completions".
- Default model: LongCat-Flash-Chat.
- Context window: Supports explicit override; maps known models to 128K tokens.
- Vision: Detected by model name containing “vl” or “vision”.
- Audio: Unknown (null).
- Tool calls: Supported.
- Streaming: Supported; parses delta chunks, accumulates tool_calls, emits final chunk with usage.
- Model discovery: Factory attempts GET {base}/v1/models and returns list if successful.

Configuration keys:
- endpoint: LongCat base URL (default https://api.longcat.chat/openai)
- apiKey: Required
- model: Default model name
- contextWindowTokens: Optional integer clamped to 128K

Usage pattern:
- Construct via factory with config dictionary.
- Use ChatAsync or ChatStreamAsync with AIRequest that includes Messages and optional Tools.
- For vision-capable models, ensure model name contains vl/vision keywords.

Error handling:
- HTTP errors return failed responses with status and body.
- Connection errors and timeouts produce descriptive failures.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)

#### LongCat Class Diagram
```mermaid
classDiagram
class LongCatClient {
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
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class IAIClient
LongCatClient ..|> IAIClient
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

### Volcengine Ark Client
- Authentication: Bearer token via Authorization header.
- Endpoint: Uses a fixed default base ending with /api/v3/chat/completions; model is provided as an inference endpoint ID (e.g., ep-...).
- Default model: Provided via configuration as endpointId.
- Context window: Maps known Doubao/DeepSeek/Ark model names; endpoint IDs cannot be mapped and fall back to unknown.
- Vision: Unknown (null).
- Audio: Unknown (null).
- Tool calls: Supported.
- Streaming: Supported; similar SSE parsing and tool call accumulation.
- Rate limiting: Built-in two-layer control—self rate limit via minimum interval and server-side retry on 429 with exponential backoff.

Configuration keys:
- apiKey: Required
- endpointId: Inference endpoint ID (used as model parameter)
- Note: No separate endpoint key; factory uses a built-in default base URL.

Usage pattern:
- Provide apiKey and endpointId in config.
- Use ChatAsync or ChatStreamAsync; the client enforces minimum intervals and retries transient errors.

Error handling:
- 429 triggers retries up to a maximum count with calculated delays.
- Network errors and timeouts handled with retries and failure responses.

**Section sources**
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)

#### Volcengine Ark Sequence Diagram (with retry)
```mermaid
sequenceDiagram
participant App as "Application"
participant Client as "VolcengineArkClient"
participant HTTP as "HTTP Client"
participant Provider as "Volcengine Ark API"
App->>Client : ChatAsync(AIRequest)
Client->>Client : EnforceRateLimitAsync()
Client->>HTTP : POST /api/v3/chat/completions
alt 429 Too Many Requests
HTTP-->>Client : 429 + error body
Client->>Client : CalculateRetryDelay()
Client->>HTTP : Retry after delay
else Success
HTTP-->>Client : JSON response
end
Client-->>App : AIResponse
```

**Diagram sources**
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)

### Qiniu AI Client
- Authentication: Bearer token via Authorization header.
- Endpoint pattern: Base endpoint + "/chat/completions".
- Default model: deepseek-v3.
- Context window: Supports explicit override; maps known models (deepseek-r1/v3, qwen-max, qwen2.5/qwen2 72B instruct) to 128K tokens.
- Vision: Detected by model name containing “vl” or “vision”.
- Audio: Unknown (null).
- Tool calls: Supported.
- Streaming: Supported; SSE parsing and tool call accumulation.
- Model discovery: Factory attempts GET {base}/models and returns list if successful.

Configuration keys:
- endpoint: Qiniu AI base URL (default https://api.qnaigc.com/v1)
- apiKey: Required
- model: Default model name
- contextWindowTokens: Optional integer clamped to 128K

Usage pattern:
- Construct via factory with config dictionary.
- Use ChatAsync or ChatStreamAsync with AIRequest including Messages and optional Tools.
- For vision-capable models, ensure model name contains vl/vision keywords.

Error handling:
- HTTP errors return failed responses with status and body.
- Connection errors and timeouts produce descriptive failures.

**Section sources**
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)

#### Qiniu AI Flowchart (Streaming)
```mermaid
flowchart TD
Start(["Start Stream"]) --> Build["Build Request Body<br/>Set Stream=true"]
Build --> Send["POST /chat/completions"]
Send --> ReadLines{"Read Line"}
ReadLines --> |data: {...}| Parse["Parse JSON Chunk"]
Parse --> Delta{"Has delta?"}
Delta --> |Yes| Emit["Emit AIResponse chunk"]
Delta --> |No| ReadLines
Emit --> FinishReason{"finish_reason set?"}
FinishReason --> |No| ReadLines
FinishReason --> |Yes| Finalize["Accumulate tool_calls,<br/>parse usage, mark IsStreamFinal"]
Finalize --> End(["End Stream"])
ReadLines --> |EOF| End
```

**Diagram sources**
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

### Herdsman Client
- Authentication: None required (no Authorization header).
- Endpoint pattern: Base endpoint + "/v1/chat/completions".
- Default model: llama3-8b.
- Context window: Requires explicit configuration; no automatic mapping.
- Vision: Unknown (null).
- Audio: Unknown (null).
- Tool calls: Supported.
- Streaming: Supported; SSE parsing and tool call accumulation.
- Model discovery: Factory attempts GET {base}/v1/models and returns list if successful.

Configuration keys:
- endpoint: Required
- model: Default model name
- contextWindowTokens: Optional integer clamped to 128K

Usage pattern:
- Construct via factory with config dictionary.
- Use ChatAsync or ChatStreamAsync with AIRequest including Messages and optional Tools.

Error handling:
- HTTP errors return failed responses with status and body.
- Connection errors and timeouts produce descriptive failures.

**Section sources**
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)

#### Herdsman Class Diagram
```mermaid
classDiagram
class HerdsmanClient {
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
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class IAIClient
HerdsmanClient ..|> IAIClient
```

**Diagram sources**
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

## Dependency Analysis
- All clients depend on HttpClient for network requests and System.Text.Json for serialization/deserialization.
- They map internal ChatMessage and ToolDefinition structures into provider-specific JSON formats.
- Factories may perform lightweight HTTP calls to discover models/endpoints for UI dropdowns.

```mermaid
graph LR
LC["LongCatClient"] --> Net["HttpClient"]
VA["VolcengineArkClient"] --> Net
QA["QiniuAIClient"] --> Net
HC["HerdsmanClient"] --> Net
LCF["LongCatClientFactory"] --> ModelsLC["GET /v1/models"]
QAF["QiniuAIClientFactory"] --> ModelsQA["GET /models"]
HCF["HerdsmanClientFactory"] --> ModelsHC["GET /v1/models"]
VAF["VolcengineArkClientFactory"] --> EndpointsVA["GET /endpoints"]
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)

**Section sources**
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)

## Performance Considerations
- Volcengine Ark implements self rate limiting and server-side retry on 429 with exponential backoff. Adjust minRequestIntervalMs based on expected throughput.
- Streaming reduces perceived latency and allows early rendering; ensure consumers handle partial chunks and final usage stats correctly.
- Tool call accumulation during streaming requires careful parsing; avoid excessive allocations by reusing buffers where possible.
- Context window awareness helps prevent oversized prompts; use explicit contextWindowTokens when model mapping is unavailable (e.g., Herdsman).

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid API key: Ensure apiKey is configured for LongCat, Volcengine Ark, and Qiniu AI. Herdsman does not require authentication.
- Incorrect endpoint: Verify base URLs and path suffixes (/v1/chat/completions vs /chat/completions).
- Model not found: Use factory-provided model discovery endpoints to select valid models. If discovery fails, manually configure model names.
- Rate limits: For Volcengine Ark, rely on built-in retry logic; tune minRequestIntervalMs if necessary.
- Streaming interruptions: Handle cancellation tokens and check IsStreamFinal to finalize streams properly.
- Tool call parsing errors: Inspect logs for tool_calls chunk parse warnings; validate tool definitions and argument schemas.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

## Conclusion
These four clients unify diverse AI providers behind a consistent IAIClient interface, enabling interchangeable usage, streaming, tool calling, and capability detection. Factories simplify configuration and offer dynamic model/endpoint discovery for better UX. By leveraging context window awareness and robust error handling, applications can reliably integrate multiple providers and migrate between them with minimal changes.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Summary
- LongCat
  - Keys: endpoint, apiKey, model, contextWindowTokens
  - Auth: Bearer token
  - Discovery: GET {endpoint}/v1/models
- Volcengine Ark
  - Keys: apiKey, endpointId
  - Auth: Bearer token
  - Discovery: GET {baseUrl}/endpoints
- Qiniu AI
  - Keys: endpoint, apiKey, model, contextWindowTokens
  - Auth: Bearer token
  - Discovery: GET {endpoint}/models
- Herdsman
  - Keys: endpoint, model, contextWindowTokens
  - Auth: None
  - Discovery: GET {endpoint}/v1/models

**Section sources**
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)

### Practical Setup and Usage Patterns
- Create a client via its factory with a configuration dictionary containing the required keys.
- Build an AIRequest with a model (or rely on DefaultModel), add messages, and optionally attach tools.
- Call ChatAsync for non-streaming or ChatStreamAsync for streaming; iterate over results and handle IsStreamFinal.
- For vision-capable models, choose models whose names include vl/vision keywords.
- For Herdsman, explicitly set contextWindowTokens to enable token-budget-based trimming.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

### Provider Selection Criteria
- Prefer providers with higher context windows for long conversations (e.g., LongCat, Qiniu AI with certain models).
- Choose Volcengine Ark when you need built-in rate-limit resilience and endpoint management.
- Use Herdsman for local or private deployments without authentication overhead.
- Select vision-capable models by matching model names containing vl/vision.

[No sources needed since this section provides general guidance]

### Fallback Strategies
- Implement a multi-provider orchestrator that tries LongCat first, then Qiniu AI, then Volcengine Ark, and finally Herdsman.
- On failure (HTTP error, timeout, or parsing error), switch to the next provider while preserving conversation context.
- Use SupportsToolCalls and SupportsVision flags to adapt tool injection and media handling per provider.

[No sources needed since this section provides general guidance]

### Migration Between Providers
- Replace the factory and configuration dictionary; keep AIRequest and AIResponse usage unchanged.
- Update model names according to provider mappings and capabilities.
- Reconfigure contextWindowTokens where automatic mapping is unavailable.
- Validate streaming behavior and tool call handling across providers.

[No sources needed since this section provides general guidance]