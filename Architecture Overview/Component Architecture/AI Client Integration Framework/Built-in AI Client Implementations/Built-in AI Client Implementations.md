# Built-in AI Client Implementations

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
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
This document provides comprehensive documentation for all built-in AI client implementations in the repository. It covers configuration options, authentication methods, API endpoints, unique features, setup instructions, environment variables (where applicable), rate limiting considerations, and troubleshooting guidance for each provider: Ollama (local models), DashScope (Alibaba Cloud Bailian), Volcengine Ark (ByteDance), Herdsman, LongCat, and Qiniu AI.

The clients implement a common interface to unify chat, streaming, tool calling, and capability discovery across providers.

## Project Structure
AI clients are implemented under SiliconLife.Common.AI and conform to interfaces defined in SiliconLife.Core.AI. Factories provide configuration-driven instantiation and UI metadata.

```mermaid
graph TB
subgraph "Core Interfaces"
IAIC["IAIClient"]
IFACT["IAIClientFactory"]
end
subgraph "Clients"
OLL["OllamaClient"]
DS["DashScopeClient"]
VA["VolcengineArkClient"]
HER["HerdsmanClient"]
LC["LongCatClient"]
QN["QiniuAIClient"]
end
subgraph "Factories"
OF["OllamaClientFactory"]
DSF["DashScopeClientFactory"]
end
IAIC --> OLL
IAIC --> DS
IAIC --> VA
IAIC --> HER
IAIC --> LC
IAIC --> QN
IFACT --> OF
IFACT --> DSF
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)

## Core Components
- IAIClient defines the unified contract for chat, streaming, generation, and capability flags (streaming mode, tool calls, vision/audio support, context window).
- IAIClientFactory enables configuration-based creation and dynamic UI metadata (labels and dropdown options).

Key capabilities exposed by clients:
- Streaming and non-streaming chat
- Tool/function calling with argument parsing
- Reasoning/thinking content passthrough where supported
- Context window token capacity hints for budget-based trimming
- Vision/audio support flags per model family

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)

## Architecture Overview
All clients implement IAIClient and communicate via HTTP to provider-specific endpoints. Some clients add rate limiting and retry logic. Factories translate configuration dictionaries into concrete client instances and supply UI metadata.

```mermaid
sequenceDiagram
participant App as "Caller"
participant Factory as "IAIClientFactory"
participant Client as "IAIClient"
participant Provider as "Provider API"
App->>Factory : CreateClient(config)
Factory-->>App : IAIClient instance
App->>Client : ChatAsync(request)
Client->>Provider : HTTP POST /chat or native endpoint
Provider-->>Client : JSON response or SSE stream
Client-->>App : AIResponse or streamed chunks
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

## Detailed Component Analysis

### Ollama Client (Local Models)
- Authentication: None required (local service).
- Endpoint: Configurable; default http://localhost:11434.
- API Endpoints:
  - Chat: {Endpoint}/api/chat
  - Generate: {Endpoint}/api/generate
- Configuration Keys:
  - endpoint: string
  - model: string
  - contextWindowTokens: int? (optional override)
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (native Ollama format)
  - Model name mapping for context windows and vision support
  - Automatic retry when model is still loading
- Rate Limiting: Not enforced by client.
- Environment Variables: Not used directly by client.

Setup:
- Ensure Ollama is running locally and accessible at the configured endpoint.
- Provide a valid model name available on the local Ollama instance.

Troubleshooting:
- Connection errors indicate unreachable endpoint or wrong URL.
- Timeout indicates long-running requests exceeding client timeout.
- If responses indicate model loading, the client retries automatically once.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)

#### Class Diagram: OllamaClient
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

### DashScope Client (Alibaba Cloud Bailian)
- Authentication: Bearer token via Authorization header.
- Endpoint: Region-based base URL mapped to /compatible-mode/v1/chat/completions.
- API Endpoints:
  - Chat: {Endpoint} (full path includes /compatible-mode/v1/chat/completions)
- Configuration Keys:
  - apiKey: string
  - region: string (beijing|virginia|singapore|hongkong|frankfurt)
  - model: string
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (OpenAI-compatible)
  - Reasoning/thinking content passthrough
  - Two-layer rate control: self-imposed interval and server 429 backoff retry
- Rate Limiting:
  - Self rate limit enforced via minimum request interval (configurable).
  - Server 429 handled with exponential backoff and up to 3 retries.
- Environment Variables: Not used directly by client.

Setup:
- Obtain an API key from Alibaba Cloud Bailian.
- Select a region; endpoint is resolved automatically.
- Choose a model ID available in your workspace.

Troubleshooting:
- 401/403 indicates invalid or missing API key.
- 429 triggers automatic retries; if exceeded, returns failure after max retries.
- Network timeouts return explicit timeout messages.

**Section sources**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

#### Sequence Diagram: DashScope Chat Flow
```mermaid
sequenceDiagram
participant App as "Caller"
participant Client as "DashScopeClient"
participant API as "DashScope API"
App->>Client : ChatAsync(request)
Client->>Client : EnforceRateLimitAsync()
Client->>API : POST /compatible-mode/v1/chat/completions
alt 429 Rate Limited
API-->>Client : 429 Too Many Requests
Client->>Client : CalculateRetryDelay()
Client->>API : Retry (up to MaxRetryCount)
else Success
API-->>Client : JSON response
Client-->>App : AIResponse
end
```

**Diagram sources**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)

### Volcengine Ark Client (ByteDance)
- Authentication: Bearer token via Authorization header.
- Endpoint: Full chat completions endpoint provided by configuration.
- API Endpoints:
  - Chat: {Endpoint}
- Configuration Keys:
  - apiKey: string
  - endpoint: string
  - defaultModel: string (inference endpoint ID or model name)
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (OpenAI-compatible)
  - Reasoning/thinking content passthrough
  - Two-layer rate control similar to DashScope
- Rate Limiting:
  - Self rate limit enforced via minimum request interval.
  - Server 429 handled with exponential backoff and up to 3 retries.
- Environment Variables: Not used directly by client.

Setup:
- Provide a valid API key and endpoint for ByteDance Volcengine Ark.
- Use an inference endpoint ID or supported model name.

Troubleshooting:
- 429 triggers retries; repeated failures return final error.
- Connection errors and timeouts are logged and surfaced as failures.

**Section sources**
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)

### Herdsman Client
- Authentication: None required (no auth headers set).
- Endpoint: Base URL provided by configuration.
- API Endpoints:
  - Chat: {Endpoint}/v1/chat/completions
- Configuration Keys:
  - endpoint: string
  - defaultModel: string
  - contextWindowTokens: int? (optional override)
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (OpenAI-compatible)
  - Reasoning/thinking content passthrough
- Rate Limiting: Not enforced by client.
- Environment Variables: Not used directly by client.

Setup:
- Point to a Herdsman-compatible OpenAI-like endpoint.
- Optionally configure context window tokens for budget-based trimming.

Troubleshooting:
- HTTP errors include status code and body.
- Timeouts and connection errors are returned as failures.

**Section sources**
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

### LongCat Client
- Authentication: Bearer token via Authorization header.
- Endpoint: Base URL provided by configuration.
- API Endpoints:
  - Chat: {Endpoint}/v1/chat/completions
- Configuration Keys:
  - endpoint: string
  - apiKey: string
  - defaultModel: string
  - contextWindowTokens: int? (optional override)
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (OpenAI-compatible)
  - Reasoning/thinking content passthrough
  - Model name mapping for context windows and vision support
- Rate Limiting: Not enforced by client.
- Environment Variables: Not used directly by client.

Setup:
- Provide endpoint and API key for LongCat service.
- Choose a supported model (e.g., LongCat-Flash-Chat, LongCat-Pro-Chat, LongCat-Max-Chat).

Troubleshooting:
- HTTP errors include status code and body.
- Timeouts and connection errors are returned as failures.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

### Qiniu AI Client
- Authentication: Bearer token via Authorization header.
- Endpoint: Base URL provided by configuration.
- API Endpoints:
  - Chat: {Endpoint}/chat/completions
- Configuration Keys:
  - endpoint: string
  - apiKey: string
  - defaultModel: string
  - contextWindowTokens: int? (optional override)
- Features:
  - Streaming and non-streaming chat
  - Tool/function calling (OpenAI-compatible)
  - Reasoning/thinking content passthrough
  - Model name mapping for context windows and vision support
- Rate Limiting: Not enforced by client.
- Environment Variables: Not used directly by client.

Setup:
- Provide endpoint and API key for Qiniu AI service.
- Choose a supported model (e.g., deepseek-v3, qwen-max variants).

Troubleshooting:
- HTTP errors include status code and body.
- Timeouts and connection errors are returned as failures.

**Section sources**
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

## Dependency Analysis
- All clients depend on IAIClient for a uniform API surface.
- Factories depend on IAIClientFactory and localization services to provide UI metadata and dynamic options.
- Clients use HttpClient for network communication and System.Text.Json for serialization/deserialization.
- DashScope and Volcengine Ark clients implement additional internal helpers for rate limiting and retry.

```mermaid
graph LR
IAIF["IAIClientFactory"] --> OF["OllamaClientFactory"]
IAIF --> DSF["DashScopeClientFactory"]
IAIC["IAIClient"] --> OLL["OllamaClient"]
IAIC --> DS["DashScopeClient"]
IAIC --> VA["VolcengineArkClient"]
IAIC --> HER["HerdsmanClient"]
IAIC --> LC["LongCatClient"]
IAIC --> QN["QiniuAIClient"]
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

## Performance Considerations
- Prefer streaming for long responses to reduce latency and memory usage.
- For DashScope and Volcengine Ark, tune minRequestIntervalMs to respect provider quotas and avoid 429s.
- Use contextWindowTokens to enable token-budget-based context trimming where supported.
- Avoid unnecessary retries; rely on built-in retry logic for transient errors.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Connection errors: Verify endpoint URLs and network reachability.
- Timeouts: Increase client timeout or simplify prompts; check provider load.
- Authentication failures: Confirm API keys and regions (DashScope).
- Rate limits (429): Reduce request frequency; adjust minRequestIntervalMs; allow retries to complete.
- Model not found or not loaded (Ollama): Ensure the model exists locally; client will retry once if still loading.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

## Conclusion
The built-in AI clients provide a consistent interface across diverse providers, supporting chat, streaming, tool calling, and capability discovery. Providers differ in authentication, endpoints, and rate limiting strategies. Use factories for configuration-driven instantiation and leverage streaming and context window hints for optimal performance.

[No sources needed since this section summarizes without analyzing specific files]