# Herdsman Client

<cite>
**Referenced Files in This Document**
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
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
This document provides comprehensive documentation for the Herdsman client implementation within the project. It covers connection configuration, authentication setup (not required), service discovery via model listing, supported features (tool calling, streaming, reasoning content), message formats, error handling strategies, and integration examples. The goal is to enable both new and experienced users to configure, integrate, and operate the Herdsman client effectively.

## Project Structure
The Herdsman client is implemented as an OpenAI-compatible HTTP client with a factory-based configuration approach. Key files:
- HerdsmanClient: Core client implementing IAIClient
- HerdsmanClientFactory: Factory implementing IAIClientFactory and IAIClientFactoryHelp
- IAIClient and IAIClientFactory: Interfaces defining the contract
- AIRequest and AIResponse: Request/response data models

```mermaid
graph TB
subgraph "Interfaces"
IAC["IAIClient"]
IACF["IAIClientFactory"]
end
subgraph "Common AI"
HMC["HerdsmanClient"]
HMCF["HerdsmanClientFactory"]
end
subgraph "Core Models"
ARQ["AIRequest"]
ARS["AIResponse"]
end
HMC --> IAC
HMCF --> IACF
HMC --> ARQ
HMC --> ARS
```

**Diagram sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

**Section sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

## Core Components
- HerdsmanClient: Implements IAIClient and communicates with the Herdsman server over HTTP using an OpenAI-compatible chat completions endpoint. Supports tool calls, streaming, and reasoning content.
- HerdsmanClientFactory: Creates HerdsmanClient instances from a configuration dictionary and supports dynamic model discovery by querying the server’s /v1/models endpoint.
- IAIClient: Defines the unified interface for all AI clients (chat, generation, streaming, capabilities).
- IAIClientFactory: Defines how clients are created and configured dynamically.
- AIRequest/AIResponse: Standardized request/response structures used across clients.

Key capabilities exposed by HerdsmanClient:
- Endpoint and DefaultModel properties
- StreamingMode null (both modes supported; streaming preferred)
- SupportsToolCalls true
- ContextWindowTokens user-configurable upper bound clamped to MaxContextWindowTokens (128K)
- SupportsVision and SupportsAudio unknown (null)

**Section sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClient.cs:150-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L150-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [HerdsmanClient.cs:434-527](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L434-L527)
- [HerdsmanClient.cs:541-618](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L541-L618)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

## Architecture Overview
The Herdsman client follows a simple HTTP-based architecture compatible with OpenAI-style APIs. It constructs JSON requests, posts them to the chat completions endpoint, and parses responses. For streaming, it reads Server-Sent Events (SSE) chunks and yields incremental AIResponse objects.

```mermaid
sequenceDiagram
participant App as "Application"
participant Factory as "HerdsmanClientFactory"
participant Client as "HerdsmanClient"
participant Server as "Herdsman Server"
App->>Factory : CreateClient(config)
Factory-->>App : IAIClient (HerdsmanClient)
App->>Client : ChatAsync(AIRequest)
Client->>Server : POST /v1/chat/completions (JSON)
Server-->>Client : JSON response
Client-->>App : AIResponse
App->>Client : ChatStreamAsync(AIRequest)
Client->>Server : POST /v1/chat/completions (stream=true)
Server-->>Client : SSE stream (data : ...)
Client-->>App : IAsyncEnumerable<AIResponse> (chunks + final)
```

**Diagram sources**
- [HerdsmanClient.cs:155-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L155-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)

## Detailed Component Analysis

### HerdsmanClient
Responsibilities:
- Build OpenAI-compatible JSON payloads from AIRequest
- Send synchronous and asynchronous chat requests
- Stream incremental responses using SSE
- Map internal roles and tool call structures to/from server format
- Parse usage statistics and tool calls from responses
- Expose capability flags and context window token limit

Message mapping:
- System messages are aggregated into a single system message
- Roles map to server roles: system, user, assistant, tool
- Tool calls are serialized/deserialized with function name and arguments
- Reasoning content is supported via a dedicated field

Streaming behavior:
- Uses HttpCompletionOption.ResponseHeadersRead
- Reads lines prefixed with "data:" or "data: "
- Accumulates tool_calls fragments by index until finish_reason
- Final chunk sets IsStreamFinal and includes usage stats if present

Error handling:
- HTTP errors return failed AIResponse with status code and body
- Connection errors and timeouts return descriptive failures
- Unexpected exceptions are caught and returned as failures

Configuration:
- Endpoint must be provided; trailing slash is trimmed
- DefaultModel defaults to a common local model name
- ContextWindowTokens can be set to enable token-budget trimming; clamped to 128K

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
-BuildRequestBody(request, model, stream) string
-MapMessages(messages) HerdsmanMessage[]
-ParseChatResponse(json) AIResponse
-ParseToolCalls(element) ToolCall[]
}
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
+bool HasToolCalls
}
HerdsmanClient ..|> IAIClient
HerdsmanClient --> AIRequest : "consumes"
HerdsmanClient --> AIResponse : "produces"
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

**Section sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClient.cs:155-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L155-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [HerdsmanClient.cs:434-527](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L434-L527)
- [HerdsmanClient.cs:541-618](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L541-L618)

### HerdsmanClientFactory
Responsibilities:
- Construct HerdsmanClient from config keys: endpoint, model, contextWindowTokens
- Provide localized metadata for UI configuration fields
- Discover available models by querying /v1/models on the configured endpoint

Service discovery:
- Fetches models list from base endpoint + "/v1/models"
- Parses "data" array and extracts "id" values
- Returns a dictionary suitable for dropdown selection in UI

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadEndpoint["Read 'endpoint'"]
ReadEndpoint --> ReadModel["Read 'model' (default if missing)"]
ReadModel --> ReadCtx["Read 'contextWindowTokens' (optional)"]
ReadCtx --> Clamp["Clamp to MaxContextWindowTokens"]
Clamp --> NewClient["new HerdsmanClient(endpoint, model, ctx)"]
NewClient --> Return(["Return IAIClient"])
subgraph "GetConfigKeyOptions('model')"
A["If 'endpoint' present"] --> B["GET /v1/models"]
B --> C{"Success?"}
C --> |Yes| D["Parse 'data[].id'"]
D --> E["Return {id:id}"]
C --> |No| F["Return null"]
end
```

**Diagram sources**
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [HerdsmanClientFactory.cs:70-88](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L70-L88)
- [HerdsmanClientFactory.cs:90-127](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L90-L127)

**Section sources**
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [HerdsmanClientFactory.cs:48-68](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L48-L68)
- [HerdsmanClientFactory.cs:70-88](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L70-L88)
- [HerdsmanClientFactory.cs:90-127](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L90-L127)

### Message Formats and Data Structures
- Request payload uses camelCase fields consistent with OpenAI compatibility:
  - model, messages, tools, temperature, max_tokens, top_p, stream
- Messages include role, content, reasoning_content, tool_calls, tool_call_id
- Tools use function type with name, description, parameters
- Responses include choices[0].message.content/reasoning_content/tool_calls and usage stats

Mapping details:
- Multiple system messages are merged into one
- Assistant tool_calls are serialized as function calls with id, name, arguments
- Tool results are sent back with role "tool" and tool_call_id

**Section sources**
- [HerdsmanClient.cs:22-73](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L22-L73)
- [HerdsmanClient.cs:434-527](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L434-L527)
- [HerdsmanClient.cs:541-618](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L541-L618)

### Streaming Capabilities
- Streaming is enabled by setting stream=true in the request
- Response is read as SSE lines starting with "data:"
- Each chunk contains delta content, optional reasoning_content, and partial tool_calls
- Final chunk indicates finish_reason and may include usage totals
- Cancellation is supported via CancellationToken

```mermaid
sequenceDiagram
participant Client as "HerdsmanClient"
participant Server as "Herdsman Server"
participant Consumer as "Consumer"
Client->>Server : POST /v1/chat/completions (stream=true)
loop SSE stream
Server-->>Client : data : {"choices" : [{"delta" : {"content" : "..."}}]}
Client-->>Consumer : AIResponse (chunk)
end
Server-->>Client : data : {"finish_reason" : "...","usage" : {...}}
Client-->>Consumer : AIResponse (IsStreamFinal=true, usage)
```

**Diagram sources**
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)

**Section sources**
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)

### Error Handling Strategies
- HTTP errors: returns AIResponse.Failed with status code and body
- Network/connection errors: returns AIResponse.Failed with connection error message
- Timeouts: returns AIResponse.Failed with timeout message
- Parsing errors: returns AIResponse.Failed with parse error message
- Streaming cancellation: gracefully stops enumeration without throwing

**Section sources**
- [HerdsmanClient.cs:155-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L155-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [HerdsmanClient.cs:541-618](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L541-L618)

## Dependency Analysis
- HerdsmanClient depends on:
  - IAIClient (interface)
  - AIRequest/AIResponse (models)
  - HttpClient for network communication
  - Logging infrastructure for diagnostics
- HerdsmanClientFactory depends on:
  - IAIClientFactory (interface)
  - IAIClientFactoryHelp (metadata/options support)
  - LocalizationManager for display labels
  - HttpClient for model discovery

```mermaid
graph LR
HMC["HerdsmanClient"] --> IAC["IAIClient"]
HMC --> ARQ["AIRequest"]
HMC --> ARS["AIResponse"]
HMCF["HerdsmanClientFactory"] --> IACF["IAIClientFactory"]
HMCF --> IACFH["IAIClientFactoryHelp"]
HMCF --> LM["LocalizationManager"]
```

**Diagram sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [HerdsmanClient.cs:80-148](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L148)
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Performance Considerations
- Streaming reduces latency by yielding incremental tokens
- ContextWindowTokens enables token-budget-based trimming to avoid exceeding model limits
- HTTP client timeout is set to five minutes for long-running operations
- Avoid sending excessive system messages; they are concatenated into a single message

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Endpoint not configured: Ensure "endpoint" is provided in configuration
- Model not found: Use GetConfigKeyOptions("model") to discover available models via /v1/models
- HTTP errors: Check server logs and ensure correct endpoint path and availability
- Timeouts: Increase timeout or reduce request size; consider streaming for long outputs
- Parsing errors: Validate server response structure matches expected schema

Operational tips:
- Verify connectivity to the Herdsman server before making requests
- Use logging to inspect request/response details and token usage
- When using tools, ensure tool definitions match expected parameter schemas

**Section sources**
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [HerdsmanClientFactory.cs:70-88](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L70-L88)
- [HerdsmanClient.cs:155-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L155-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [HerdsmanClient.cs:541-618](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L541-L618)

## Conclusion
The Herdsman client provides a robust, OpenAI-compatible interface for interacting with the Herdsman inference engine. It supports synchronous and streaming chat, tool calling, and reasoning content, with clear configuration and service discovery mechanisms. Its design emphasizes simplicity, reliability, and extensibility through standardized interfaces and well-defined message formats.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Setup Instructions
- Configure the client via a dictionary with keys:
  - endpoint: Base URL of the Herdsman server
  - model: Default model name (optional; defaults to a common local model)
  - contextWindowTokens: Optional integer to cap context window (clamped to 128K)
- Create the client using the factory:
  - Call CreateClient(config) to obtain an IAIClient instance
- Optionally, retrieve available models by calling GetConfigKeyOptions("model", currentConfig, language)

Integration example patterns:
- Synchronous chat:
  - Build AIRequest with messages and optional tools
  - Call ChatAsync(request) and handle AIResponse.Success/ErrorMessage
- Streaming chat:
  - Iterate over ChatStreamAsync(request) to process incremental content
  - Check IsStreamFinal on the last chunk for usage stats
- Tool calling:
  - Provide ToolDefinition list in AIRequest.Tools
  - On response, check HasToolCalls and iterate ToolCalls to execute functions
  - Send tool results back as messages with role "tool" and tool_call_id

Environment configuration:
- No authentication headers are required by default
- Ensure the endpoint points to a server exposing /v1/chat/completions and /v1/models

Advanced scenarios:
- Token budget management: Set contextWindowTokens to control context trimming
- Multi-model routing: Use discovered models to select appropriate endpoints or configurations
- Resilience: Implement retry logic at the application layer around ChatAsync/ChatStreamAsync calls

**Section sources**
- [HerdsmanClientFactory.cs:24-46](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L24-L46)
- [HerdsmanClientFactory.cs:70-88](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs#L70-L88)
- [HerdsmanClient.cs:155-199](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L155-L199)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)