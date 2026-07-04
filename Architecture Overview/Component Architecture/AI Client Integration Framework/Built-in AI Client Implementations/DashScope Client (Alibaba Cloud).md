# DashScope Client (Alibaba Cloud)

<cite>
**Referenced Files in This Document**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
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
This document explains the DashScope client implementation for Alibaba Cloud AI services within the project. It covers API key configuration, service endpoints, authentication methods, rate limiting, supported models, streaming capabilities, tool calling features, and error handling patterns. It also provides setup instructions for configuring an Alibaba Cloud account and environment variables, along with integration examples using different DashScope models.

## Project Structure
The DashScope integration is implemented as a dedicated client and factory:
- DashScopeClient implements the generic IAIClient interface to communicate with DashScope via its OpenAI-compatible API.
- DashScopeClientFactory creates clients based on region and model selection, and dynamically fetches available models when possible.
- Core request/response types are defined in the core AI module and used by the client.

```mermaid
graph TB
subgraph "Core"
IA["IAIClient"]
ARQ["AIRequest"]
ARS["AIResponse"]
MSG["Message"]
end
subgraph "Common.AI"
DSC["DashScopeClient"]
DSF["DashScopeClientFactory"]
end
IA --> DSC
ARQ --> DSC
ARS --> DSC
MSG --> DSC
DSF --> DSC
```

**Diagram sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

## Core Components
- DashScopeClient
  - Implements IAIClient and communicates with DashScope’s OpenAI-compatible chat endpoint.
  - Supports both streaming and non-streaming requests.
  - Supports tool/function calling and reasoning content.
  - Enforces two-layer rate limiting: self-imposed minimum interval and server-side 429 retry with exponential backoff.
  - Provides context window token capacity and vision support detection per model family.
- DashScopeClientFactory
  - Builds DashScopeClient instances from a configuration dictionary (apiKey, region, model).
  - Maps regions to endpoints and offers localized UI options.
  - Dynamically fetches available models via /models; falls back to a curated list if unavailable.
- Core Types
  - IAIClient defines the unified contract for all AI providers.
  - AIRequest and AIResponse define the request/response structures including tool calls and usage stats.
  - Message and MessageRole define conversation roles and message structure.

Key behaviors:
- Authentication: Bearer token set in HTTP Authorization header.
- Endpoints: Region-specific base URLs under compatible-mode/v1/chat/completions.
- Streaming: Server-sent events with data lines; final chunk includes usage statistics.
- Tool calling: Request tools definitions; responses include tool_calls; streaming accumulates partial arguments.

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClient.cs:175-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L175-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:565-665](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L565-L665)
- [DashScopeClient.cs:685-767](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L685-L767)
- [DashScopeClient.cs:773-841](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L773-L841)
- [DashScopeClient.cs:848-930](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L848-L930)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [DashScopeClientFactory.cs:119-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L119-L155)
- [DashScopeClientFactory.cs:180-217](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L180-L217)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

## Architecture Overview
The client follows a layered design:
- Application code constructs AIRequest and invokes IAIClient methods.
- DashScopeClient translates requests into DashScope’s OpenAI-compatible JSON format.
- HTTP layer sends requests with Bearer token authentication.
- Responses are parsed into AIResponse, including optional tool_calls and usage tokens.
- Factory resolves region and model, optionally fetching live model lists.

```mermaid
sequenceDiagram
participant App as "Application"
participant Factory as "DashScopeClientFactory"
participant Client as "DashScopeClient"
participant HTTP as "HttpClient"
participant API as "DashScope API"
App->>Factory : CreateClient({apiKey, region, model})
Factory-->>App : IAIClient (DashScopeClient)
App->>Client : ChatAsync(AIRequest)
Client->>Client : BuildRequestBody()
Client->>HTTP : POST /compatible-mode/v1/chat/completions<br/>Authorization : Bearer {apiKey}
HTTP-->>Client : Response (JSON or SSE stream)
Client->>Client : ParseChatResponse() or ChatStreamAsync()
Client-->>App : AIResponse (or IAsyncEnumerable<AIResponse>)
```

**Diagram sources**
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:565-590](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L565-L590)
- [DashScopeClient.cs:685-767](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L685-L767)

## Detailed Component Analysis

### DashScopeClient
Responsibilities:
- Convert IAIClient requests to DashScope JSON payloads.
- Manage authentication headers and timeouts.
- Implement streaming and non-streaming chat flows.
- Handle tool definitions and tool_calls parsing.
- Provide model capability hints (context window, vision).
- Apply rate limiting and retries.

Key implementation highlights:
- Constructor sets Authorization header with Bearer token and configures JSON serialization.
- ChatAsync enforces self rate limit, posts JSON, handles 429 with exponential backoff, and parses response.
- ChatStreamAsync reads SSE lines, accumulates incremental content and tool_calls, and emits final chunk with usage.
- MapMessages merges system messages and reconstructs tool_calls and tool_call_id fields.
- ContextWindowTokens and SupportsVision map known model families to capacities/features.
- Rate control uses a semaphore to serialize timing and calculates retry delays with jitter.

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
class DashScopeClient {
-string _apiKey
-HttpClient _httpClient
-JsonSerializerOptions _jsonOptions
-SemaphoreSlim _rateSemaphore
-DateTime _lastRequestEndTime
-TimeSpan _minRequestInterval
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
IAIClient <|.. DashScopeClient
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClient.cs:175-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L175-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClient.cs:175-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L175-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:565-665](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L565-L665)
- [DashScopeClient.cs:685-767](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L685-L767)
- [DashScopeClient.cs:773-841](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L773-L841)
- [DashScopeClient.cs:848-930](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L848-L930)

### DashScopeClientFactory
Responsibilities:
- Resolve region to endpoint URL.
- Provide localized configuration metadata and dropdown options.
- Fetch available models via /models endpoint; fallback to curated list.
- Construct DashScopeClient instances.

Key behaviors:
- RegionEndpoints maps region keys to full chat completions endpoints.
- GetConfigKeyOptions returns region choices and dynamic model choices.
- FetchAvailableModelsAsync calls /models with Bearer token and short timeout.

```mermaid
flowchart TD
Start([CreateClient]) --> ReadCfg["Read apiKey, region, model"]
ReadCfg --> ResolveEndpoint["Resolve endpoint by region"]
ResolveEndpoint --> NewClient["new DashScopeClient(apiKey, endpoint, model)"]
NewClient --> Return([Return IAIClient])
```

**Diagram sources**
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClientFactory.cs:28-35](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L28-L35)

**Section sources**
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [DashScopeClientFactory.cs:119-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L119-L155)
- [DashScopeClientFactory.cs:180-217](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L180-L217)

### Data Models and Mapping
- AIRequest carries model, messages, and optional tools.
- AIResponse carries content, thinking, tool_calls, usage tokens, success flag, and stream finality.
- Message and MessageRole define conversation roles and tool call IDs.
- DashScopeClient maps internal messages to DashScope format, merging system prompts and preserving tool_calls/tool_call_id.

```mermaid
erDiagram
AI_REQUEST {
string Model
List~ChatMessage~ Messages
List~ToolDefinition~ Tools
}
AI_RESPONSE {
string Model
string Content
string Thinking
List~ToolCall~ ToolCalls
int PromptTokens
int CompletionTokens
int TotalTokens
bool Success
bool IsStreamFinal
}
MESSAGE {
enum Role
string Content
string Thinking
string ToolCallId
List~ToolCall~ ToolCalls
}
AI_REQUEST ||--o{ MESSAGE : "contains"
AI_RESPONSE ||--o{ TOOL_CALL : "has"
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [DashScopeClient.cs:595-665](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L595-L665)

## Dependency Analysis
- DashScopeClient depends on:
  - IAIClient contract for method signatures.
  - AIRequest/AIResponse for data exchange.
  - Message/MessageRole for conversation semantics.
  - HttpClient for network communication.
  - Logging infrastructure for diagnostics.
- DashScopeClientFactory depends on:
  - Localization manager for display labels.
  - HttpClient for dynamic model listing.
  - Region-to-endpoint mapping.

```mermaid
graph LR
DSC["DashScopeClient"] --> IA["IAIClient"]
DSC --> ARQ["AIRequest"]
DSC --> ARS["AIResponse"]
DSC --> MSG["Message"]
DSF["DashScopeClientFactory"] --> DSC
DSF --> LOC["LocalizationManager"]
DSF --> NET["HttpClient"]
```

**Diagram sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

## Performance Considerations
- Self-imposed rate limiting: Minimum interval between requests prevents bursty traffic.
- Exponential backoff with jitter: Handles server-side 429 errors gracefully and avoids thundering herd.
- Streaming reduces latency by yielding incremental tokens and enabling early UI updates.
- JSON serialization options minimize payload size and ignore nulls.
- Short timeout for model listing avoids blocking UI operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Authentication failures: Ensure apiKey is valid and correctly passed to the client constructor or factory. The client adds Authorization: Bearer {apiKey}.
- Rate limiting (HTTP 429): The client retries with exponential backoff and jitter. If persistent, reduce concurrency or increase minRequestIntervalMs.
- Network errors/timeouts: Connection errors trigger retries; long-running streams may be cancelled by the caller.
- Parsing errors: Malformed responses are logged and wrapped in failed responses; inspect logs for details.
- Missing tool_calls: Verify that tools are provided in AIRequest.Tools and that SupportsToolCalls is true.

Operational tips:
- Use ChatStreamAsync for interactive experiences; handle IsStreamFinal to finalize usage stats.
- For tool calling, accumulate tool_calls during streaming and send tool results with matching tool_call_id.

**Section sources**
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:685-767](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L685-L767)
- [DashScopeClient.cs:848-930](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L848-L930)

## Conclusion
The DashScope client integrates seamlessly with the project’s AI abstraction layer, providing robust streaming, tool calling, and resilient error handling. The factory simplifies configuration across regions and models, with dynamic model discovery and localization support. By following the setup and best practices outlined here, you can reliably integrate Alibaba Cloud DashScope models into your applications.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Setup Instructions
- Create an Alibaba Cloud account and enable DashScope (Bailian) services.
- Generate an API key in the DashScope console.
- Configure the client:
  - Via factory: provide apiKey, region, and model in a configuration dictionary.
  - Directly: construct DashScopeClient with apiKey, endpoint, defaultModel, and optional minRequestIntervalMs.
- Environment variables (recommended):
  - Set your API key in your environment and read it at runtime before constructing the client.
  - Example variable names: DASHSCOPE_API_KEY (use your preferred naming convention).
- Regions and endpoints:
  - Beijing, Virginia, Singapore, Hong Kong, Frankfurt are supported; the factory maps them to appropriate endpoints.

**Section sources**
- [DashScopeClientFactory.cs:28-35](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L28-L35)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [DashScopeClient.cs:156-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L156-L173)

### Supported Models and Capabilities
- Model families and context windows:
  - Qwen Long/Turbo: up to 1M tokens.
  - Qwen Plus/Qwen3/Qwen2.5: up to 128K tokens.
  - Qwen Max/Qwen2/Qwen1.5/VL/Omni/QWQ/DeepSeek variants: various capacities (e.g., 32K–64K).
- Vision support:
  - qwen-vl, qwen2-vl, qwen2.5-vl, qwen3-vl, qwen3.5-vl, qwen-omni support image understanding.
- Audio support:
  - Not mapped; treated as unknown by the client.

**Section sources**
- [DashScopeClient.cs:773-841](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L773-L841)

### Streaming and Tool Calling Examples
- Non-streaming chat:
  - Build AIRequest with model and messages; call ChatAsync; check AIResponse.Success and parse ToolCalls if present.
- Streaming chat:
  - Iterate over ChatStreamAsync; each chunk contains incremental Content; final chunk has IsStreamFinal and usage tokens.
- Tool calling:
  - Include ToolDefinition entries in AIRequest.Tools.
  - On assistant responses with ToolCalls, execute tools and send back tool results using Message.ToolResultMessage with matching ToolCallId.

**Section sources**
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:565-665](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L565-L665)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [Message.cs:95-116](file://src/SiliconLife.Core/AI/Message.cs#L95-L116)