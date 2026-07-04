# AI Client Integration Framework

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
10. Appendices

## Introduction
This document describes the AI client integration framework that provides a unified interface to multiple AI providers. It covers the IAIClient interface design, supported providers (Ollama, DashScope, Volcengine Ark, Herdsman, LongCat, Qiniu), and factory patterns for instantiation and configuration. It also explains streaming capabilities, tool call support, context window management, capability detection, configuration examples, error handling strategies, and guidelines for implementing custom AI clients.

## Project Structure
The AI integration is implemented across two main areas:
- Core interfaces and data contracts under SiliconLife.Core/AI
- Provider-specific implementations and factories under SiliconLife.Common/AI

```mermaid
graph TB
subgraph "Core"
ICI["IAIClient"]
ICF["IAIClientFactory"]
end
subgraph "Providers"
OllC["OllamaClient"]
DS["DashScopeClient"]
VA["VolcengineArkClient"]
HM["HerdsmanClient"]
LC["LongCatClient"]
QN["QiniuAIClient"]
end
subgraph "Factories"
OF["OllamaClientFactory"]
DF["DashScopeClientFactory"]
end
ICI --> OllC
ICI --> DS
ICI --> VA
ICI --> HM
ICI --> LC
ICI --> QN
ICF --> OF
ICF --> DF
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
- IAIClient defines the unified contract for chat, generation, streaming, and capability metadata (streaming mode, tool calls, vision/audio support, context window tokens).
- IAIClientFactory defines how to create provider clients from a configuration dictionary and exposes UI-friendly metadata for dynamic forms.

Key responsibilities:
- Abstraction over provider differences (endpoints, auth, request/response formats)
- Capability discovery via properties on IAIClient
- Factory-based creation with localized configuration keys and options

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)

## Architecture Overview
The architecture follows a simple abstraction + implementation pattern:
- Consumers depend only on IAIClient
- Providers implement IAIClient with their own HTTP logic and JSON mappings
- Factories implement IAIClientFactory to construct clients from configuration dictionaries and provide UI metadata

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
class VolcengineArkClient
class HerdsmanClient
class LongCatClient
class QiniuAIClient
class OllamaClientFactory
class DashScopeClientFactory
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
IAIClient <|.. VolcengineArkClient
IAIClient <|.. HerdsmanClient
IAIClient <|.. LongCatClient
IAIClient <|.. QiniuAIClient
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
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

## Detailed Component Analysis

### IAIClient Interface Design
- Endpoints and defaults: Endpoint and DefaultModel identify the service and model.
- StreamingMode: null indicates both modes supported; true/false restricts to one mode.
- SupportsToolCalls: controls whether tools are injected by higher layers.
- ContextWindowTokens: enables token-budget-based context trimming when known.
- SupportsVision/SupportsAudio: guides multimodal input handling.
- Chat/Generate APIs: synchronous and asynchronous variants, plus streaming.

Implementation notes:
- All providers return AIResponse objects with content, usage stats, optional reasoning/thinking fields, and tool_calls when applicable.
- Streaming yields incremental chunks and a final chunk with IsStreamFinal set.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

### Factory Pattern and Configuration Metadata
- CreateClient(config): constructs a concrete IAIClient from a dictionary of configuration values.
- GetConfigKeysMetadata(language): returns localized labels for each config key.
- GetConfigKeyOptions(key, currentConfig, language): returns dropdown options for specific keys or null for free text inputs.

Provider-specific behaviors:
- OllamaClientFactory: supports endpoint/model/contextWindowTokens and can fetch available models from local Ollama API.
- DashScopeClientFactory: supports apiKey/region/model with region-to-endpoint mapping and dynamic model listing via OpenAI-compatible /models endpoint.

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

### Provider Implementations

#### OllamaClient
- Authentication: none required (local service).
- Endpoint: configurable; default points to localhost.
- Streaming: supports both modes; prefers streaming.
- Tool calls: supported via native Ollama tools API.
- Vision: detected by model name mapping.
- Context window: auto-detected by model name mapping or user override.
- Generation: uses /api/generate endpoint.

Error handling:
- Connection errors, timeouts, and model loading retries are handled and returned as failed AIResponse.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

#### DashScopeClient (Alibaba Cloud Bailian)
- Authentication: Bearer token via Authorization header.
- Endpoint: region-mapped endpoints provided by factory.
- Streaming: supports both modes; implements SSE parsing and tool_calls accumulation.
- Tool calls: supported via OpenAI-compatible tools API.
- Reasoning content: mapped to thinking field.
- Rate limiting: built-in self rate control and server 429 retry with exponential backoff.
- Context window: mapped by known Qwen model names.

**Section sources**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

#### VolcengineArkClient
- Authentication: Bearer token via Authorization header.
- Endpoint: configurable.
- Streaming: supports both modes; SSE parsing and tool_calls accumulation.
- Tool calls: supported via OpenAI-compatible tools API.
- Reasoning content: mapped to thinking field.
- Rate limiting: built-in self rate control and server 429 retry with exponential backoff.
- Context window: mapped by known Doubao model names; endpoint IDs may not be mappable.

**Section sources**
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)

#### HerdsmanClient
- Authentication: none required (OpenAI-compatible endpoint).
- Endpoint: configurable.
- Streaming: supports both modes; SSE parsing and tool_calls accumulation.
- Tool calls: supported via OpenAI-compatible tools API.
- Reasoning content: mapped to thinking field.
- Context window: requires explicit configuration since models are user-provided.

**Section sources**
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

#### LongCatClient
- Authentication: Bearer token via Authorization header.
- Endpoint: configurable.
- Streaming: supports both modes; SSE parsing and tool_calls accumulation.
- Tool calls: supported via OpenAI-compatible tools API.
- Reasoning content: mapped to thinking field.
- Context window: mapped by model name or user override.
- Vision: detected by model name keywords.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

#### QiniuAIClient
- Authentication: Bearer token via Authorization header.
- Endpoint: configurable.
- Streaming: supports both modes; SSE parsing and tool_calls accumulation.
- Tool calls: supported via OpenAI-compatible tools API.
- Reasoning content: mapped to thinking field.
- Context window: mapped by model name or user override.
- Vision: detected by model name keywords.

**Section sources**
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

### Streaming Capabilities
All providers implement ChatStreamAsync returning an async enumerable of AIResponse chunks:
- Each chunk contains incremental content and/or reasoning content.
- Final chunk sets IsStreamFinal and includes usage statistics.
- Tool calls are accumulated across chunks and attached to the final chunk.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "IAIClient"
participant Provider as "Provider HTTP"
Caller->>Client : ChatStreamAsync(request, token)
Client->>Provider : POST with Stream=true
loop For each line
Provider-->>Client : data : {...}
Client-->>Caller : AIResponse(chunk)
end
Provider-->>Client : data : {...} finish_reason
Client-->>Caller : AIResponse(IsStreamFinal=true, usage, tool_calls)
```

**Diagram sources**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

### Tool Call Support
- Requests include tool definitions when present.
- Responses include tool_calls arrays with function name and arguments.
- Streaming accumulates partial arguments across chunks and parses them into structured arguments at completion.

```mermaid
flowchart TD
Start(["Start"]) --> BuildReq["Build request with tools"]
BuildReq --> Send["Send to provider"]
Send --> Resp{"Has tool_calls?"}
Resp --> |No| ReturnText["Return text response"]
Resp --> |Yes| Accumulate["Accumulate args across chunks"]
Accumulate --> ParseArgs["Parse JSON arguments"]
ParseArgs --> Attach["Attach tool_calls to final chunk"]
Attach --> End(["End"])
```

**Diagram sources**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)

### Context Window Management
- ContextWindowTokens informs upper layers about maximum tokens per request.
- Some providers auto-detect based on model name; others require explicit configuration.
- When unknown, systems fall back to message-count-based limits.

Provider specifics:
- Ollama: auto-detection by model name mapping; user override clamped to max.
- DashScope: mapping for Qwen series; unknown models return null.
- Volcengine Ark: mapping for Doubao series; endpoint IDs may not map.
- Herdsman: requires explicit configuration.
- LongCat: mapping for Flash/Pro/Max families; user override supported.
- Qiniu: mapping for DeepSeek/Qwen families; user override supported.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

### Capability Detection
- StreamingMode: null indicates both modes supported; true/false restricts to one.
- SupportsToolCalls: true indicates tool calling enabled; false disables injection.
- SupportsVision/SupportsAudio: boolean flags guide multimodal input handling.

Examples:
- Ollama: supports both streaming modes, tool calls, and vision detection by model name.
- DashScope/Volcengine Ark/Herdsman/LongCat/Qiniu: all report tool call support and streaming flexibility; vision detection varies by provider/model mapping.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

## Dependency Analysis
- All provider classes depend on core IAIClient contract and shared logging utilities.
- Factories depend on localization services to provide UI metadata.
- DashScope and Volcengine Ark clients implement additional rate-limiting helpers.

```mermaid
graph LR
Core["Core IAIClient"] --> Impl1["OllamaClient"]
Core --> Impl2["DashScopeClient"]
Core --> Impl3["VolcengineArkClient"]
Core --> Impl4["HerdsmanClient"]
Core --> Impl5["LongCatClient"]
Core --> Impl6["QiniuAIClient"]
Fac["Factories"] --> F1["OllamaClientFactory"]
Fac --> F2["DashScopeClientFactory"]
F1 --> Impl1
F2 --> Impl2
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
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

## Performance Considerations
- Prefer streaming for long responses to reduce latency and memory pressure.
- Use ContextWindowTokens to enable token-budget-based trimming where available.
- Leverage built-in rate limiting and retry mechanisms in DashScope and Volcengine Ark clients.
- Avoid unnecessary serialization overhead by reusing JsonSerializerOptions where possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- Connection errors: clients wrap network exceptions and return failed AIResponse with descriptive messages.
- Timeouts: TaskCanceledException is caught and surfaced as timeout failures.
- Rate limiting: DashScope and Volcengine Ark handle 429 with exponential backoff retries.
- Model loading (Ollama): non-streaming path retries after detecting load state.
- Parsing errors: malformed JSON or unexpected structures are logged and converted to failed responses.

Operational tips:
- Verify endpoint URLs and authentication headers.
- Ensure correct model names for context window mapping.
- Enable logging to capture detailed request/response diagnostics.

**Section sources**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

## Conclusion
The AI client integration framework abstracts provider differences behind a clean IAIClient contract, enabling consistent chat, generation, streaming, and tool call usage across multiple services. Factories simplify configuration and UI rendering through localized metadata and dynamic options. With robust error handling, rate limiting, and capability detection, the framework supports scalable and resilient integrations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples by Provider
- Ollama
  - Keys: endpoint, model, contextWindowTokens
  - Notes: endpoint defaults to local service; contextWindowTokens optional and clamped to provider max.
  - Source: [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)

- DashScope
  - Keys: apiKey, region, model
  - Notes: region maps to endpoint; model list can be fetched dynamically or falls back to recommended list.
  - Source: [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

- Volcengine Ark
  - Keys: apiKey, endpoint, defaultModel
  - Notes: uses Bearer token; context window mapping depends on model naming conventions.
  - Source: [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)

- Herdsman
  - Keys: endpoint, defaultModel, contextWindowTokens
  - Notes: no authentication; context window must be explicitly configured.
  - Source: [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)

- LongCat
  - Keys: endpoint, apiKey, defaultModel, contextWindowTokens
  - Notes: Bearer token required; context window mapping by model family.
  - Source: [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

- Qiniu
  - Keys: endpoint, apiKey, defaultModel, contextWindowTokens
  - Notes: Bearer token required; context window mapping by model family.
  - Source: [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)

### Guidelines for Implementing Custom AI Clients
- Implement IAIClient:
  - Provide Endpoint, DefaultModel, and capability flags (StreamingMode, SupportsToolCalls, ContextWindowTokens, SupportsVision, SupportsAudio).
  - Implement Chat/ChatAsync and ChatStreamAsync with proper SSE parsing if applicable.
  - Map tool definitions and tool_calls consistently with the core types.
  - Handle errors gracefully and return AIResponse.Failed with meaningful messages.
- Implement IAIClientFactory:
  - CreateClient should parse configuration dictionary and construct the client.
  - GetConfigKeysMetadata should return localized labels for each key.
  - GetConfigKeyOptions should provide dropdown options for keys like region or model when appropriate.
- Consider performance and resilience:
  - Add rate limiting and retry logic for providers that enforce quotas.
  - Use streaming to improve responsiveness for long outputs.
  - Expose ContextWindowTokens to enable token-budget-based context trimming.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)