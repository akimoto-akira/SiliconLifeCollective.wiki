# AI Provider Integrations

<cite>
**Referenced Files in This Document**
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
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
This document explains the AI provider integrations for DashScope (Alibaba Cloud Bailian) and Ollama within the SiliconLifeCollective codebase. It focuses on the concrete implementations of the clients, authentication mechanisms, API endpoint configurations, request/response formatting, streaming versus non-streaming modes, configuration parameters, rate-limiting considerations, error handling strategies, and practical setup examples. It also documents the factory implementations and how they integrate with the overall client architecture.

## Project Structure
The AI integration spans three layers:
- Core abstractions define the unified interface and request/response models.
- Provider-specific clients implement the interface for DashScope and Ollama.
- Factories create clients from configuration dictionaries and expose metadata for UI forms and help topics.

```mermaid
graph TB
subgraph "Core Abstractions"
IAIC["IAIClient.cs"]
IFactory["IAIClientFactory.cs"]
IFHelp["IAIClientFactoryHelp.cs"]
Req["AIRequest.cs"]
Res["AIResponse.cs"]
Msg["Message.cs"]
ChatMsg["ChatMessage.cs"]
ToolDef["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
end
subgraph "Providers"
DSC["DashScopeClient.cs"]
OSC["OllamaClient.cs"]
end
subgraph "Factories"
DSF["DashScopeClientFactory.cs"]
OLF["OllamaClientFactory.cs"]
end
IFactory --> DSF
IFactory --> OLF
DSF --> DSC
OLF --> OSC
IAIC --> DSC
IAIC --> OSC
Req --> DSC
Req --> OSC
Res --> DSC
Res --> OSC
Msg --> DSC
Msg --> OSC
ChatMsg --> DSC
ChatMsg --> OSC
ToolDef --> DSC
ToolDef --> OSC
ToolCall --> DSC
ToolCall --> OSC
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ChatMessage.cs:31-103](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L103)
- [ToolDefinition.cs:20-45](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L45)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L676)
- [OllamaClient.cs:124-650](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L650)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L676)
- [OllamaClient.cs:124-650](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L650)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)

## Core Components
- Unified client interface: Defines endpoints, default models, streaming mode support, synchronous/asynchronous chat, streaming enumeration, and generation APIs.
- Request/response models: AIRequest carries model, messages, and optional tools; AIResponse carries content, thinking, tool calls, token counts, success/error state, and stream finalization flag.
- Message roles and tooling: MessageRole enum and ChatMessage carry role, thinking, tool call IDs, and serialized tool calls for round-trip tool invocation.
- Tool definitions and calls: ToolDefinition describes function schema; ToolCall carries id, name, and parameters parsed from provider responses.

Key responsibilities:
- IAIClient: Contract for all providers.
- DashScopeClient: OpenAI-compatible format with Bearer token auth, supports tool calls, reasoning content, and streaming.
- OllamaClient: Native Ollama API with streaming and non-streaming chat; includes special handling for model-loading states; also supports a separate generation endpoint.
- Factories: Build clients from configuration dictionaries, supply localized UI metadata, and provide help topic IDs.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ChatMessage.cs:31-103](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L103)
- [ToolDefinition.cs:20-45](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L45)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Architecture Overview
The system uses a factory-driven creation pattern:
- UI or configuration supplies a dictionary of keys (e.g., endpoint/model/apiKey/region).
- Factory reads keys, resolves localized labels/options, and constructs a provider-specific client.
- The client implements IAIClient and handles HTTP transport, request serialization, response parsing, and streaming.

```mermaid
sequenceDiagram
participant UI as "Web UI / Config"
participant Fac as "IAIClientFactory"
participant Cl as "IAIClient (provider)"
participant Net as "HTTP Client"
UI->>Fac : CreateClient(config)
Fac-->>UI : IAIClient instance
UI->>Cl : Chat/ChatAsync(request)
Cl->>Net : POST /api/chat or compatible
Net-->>Cl : HTTP response
Cl-->>UI : AIResponse (or stream)
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L156-L200)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)

## Detailed Component Analysis

### DashScope Integration

#### Authentication and Endpoints
- Authentication: Bearer token via Authorization header.
- Endpoint selection: Region-based endpoint mapping with a base path for OpenAI-compatible chat completions.
- Default model: Provided by configuration; falls back to a curated list if dynamic model fetch fails.

#### Request/Response Formatting
- Request body: OpenAI-compatible structure with model, messages, optional tools, and stream flag.
- Messages: Role mapping to system/user/assistant/tool; supports reasoning content and tool_calls reconstruction.
- Responses: Non-streaming returns top-level content, reasoning content, usage, and tool_calls; streaming yields incremental content and reasoning, accumulates tool_calls across chunks, and final chunk includes usage.

#### Streaming vs Non-Streaming
- Both modes supported; factory indicates both supported with preference for streaming.
- Non-streaming: Single POST; response parsed into AIResponse.
- Streaming: SSE-like lines; parser tolerates partial lines and skips malformed entries; tool_calls are accumulated across chunks; final chunk marks IsStreamFinal and includes usage.

#### Configuration Parameters
- Keys: apiKey, region, model.
- Region mapping: Multiple regions with provider-specific base URLs.
- Dynamic model discovery: Attempts to fetch models from provider /models endpoint; falls back to curated list.

#### Rate Limiting and Timeouts
- HTTP client timeout configured per client.
- No explicit provider-side rate limit handling in code; network exceptions surfaced as failures.

#### Error Handling
- HTTP errors: Captured and returned as failed AIResponse with details.
- Parsing errors: Robust try/catch around JSON parsing; warnings logged for malformed chunks.
- Exceptions: HttpRequestException, TaskCanceledException, and generic Exception mapped to appropriate failure responses.

```mermaid
classDiagram
class DashScopeClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, token) IAsyncEnumerable~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
}
class DashScopeRequest {
+string Model
+DashScopeMessage[] Messages
+DashScopeTool[] Tools
+bool Stream
}
class DashScopeMessage {
+string Role
+string Content
+string ReasoningContent
+DashScopeToolCall[] ToolCalls
+string ToolCallId
}
class DashScopeTool {
+string Type
+DashScopeToolFunction Function
}
class DashScopeToolCall {
+string Id
+string Type
+DashScopeToolCallFunction Function
}
class DashScopeToolFunction {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
DashScopeClient --> DashScopeRequest : "builds"
DashScopeClient --> DashScopeMessage : "maps"
DashScopeClient --> DashScopeTool : "maps"
DashScopeClient --> AIResponse : "parses"
```

**Diagram sources**
- [DashScopeClient.cs:25-90](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L25-L90)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L676)

**Section sources**
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L676)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)

#### DashScope Streaming Flow
```mermaid
flowchart TD
Start(["Start ChatStreamAsync"]) --> BuildReq["Build OpenAI-compatible request<br/>with stream=true"]
BuildReq --> Post["POST to provider endpoint"]
Post --> RespOK{"HTTP 200 OK?"}
RespOK --> |No| Fail["Return failed AIResponse"]
RespOK --> |Yes| Read["Read response stream"]
Read --> Loop{"More lines?"}
Loop --> |No| End(["Done"])
Loop --> Line["Parse line to JSON"]
Line --> Choice{"Has 'choices' and 'delta'?"}
Choice --> |No| Loop
Choice --> Delta["Extract content/thinking/tool_calls"]
Delta --> Acc["Accumulate tool_calls across chunks"]
Acc --> Yield["Yield incremental AIResponse"]
Yield --> Final{"finish_reason present?"}
Final --> |Yes| Stats["Extract usage from final chunk"]
Stats --> YieldFinal["Yield final AIResponse with usage"]
YieldFinal --> End
Final --> |No| Loop
```

**Diagram sources**
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L207-L391)

### Ollama Integration

#### Authentication and Endpoints
- Authentication: No auth header; relies on local service or controlled network access.
- Endpoints: /api/chat for streaming/non-streaming chat; /api/generate for simple generation; /api/tags for model discovery.

#### Request/Response Formatting
- Request body: Native Ollama format with model, messages, optional tools, temperature, num_predict, and stream flag.
- Messages: Role mapping to system/user/assistant/tool; supports thinking and tool_calls.
- Responses: Non-streaming returns top-level message, usage counts, and tool_calls; streaming yields per-token content/thinking and aggregates tool_calls; final chunk includes usage.

#### Special Handling: Model Loading
- If the provider responds with a load signal, the client retries after a delay; otherwise returns a failure indicating the model is still loading.

#### Streaming vs Non-Streaming
- Both modes supported; factory indicates both supported with preference for streaming.
- Non-streaming: Single POST to /api/chat; handles load retry internally.
- Streaming: POST to /api/chat with stream=true; parses per-line JSON until Done; accumulates tool_calls and usage.

#### Configuration Parameters
- Keys: endpoint, model, temperature, maxTokens.
- Dynamic model discovery: Queries /api/tags to populate selectable models.

#### Rate Limiting and Timeouts
- HTTP client timeout configured per client.
- No explicit provider-side rate limit handling in code; network exceptions surfaced as failures.

#### Error Handling
- HTTP errors: Captured and returned as failed AIResponse with details.
- Parsing errors: Robust try/catch around JSON parsing; stream loop continues on malformed lines.
- Exceptions: HttpRequestException, TaskCanceledException, and generic Exception mapped to appropriate failure responses.

```mermaid
classDiagram
class OllamaClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, token) IAsyncEnumerable~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(systemPrompt?, prompt) Task~AIResponse~
}
class OllamaRequest {
+string Model
+OllamaMessage[] Messages
+OllamaTool[] Tools
+double Temperature
+int NumPredict
+bool Stream
}
class OllamaMessage {
+string Role
+string Content
+string Thinking
+OllamaToolCall[] ToolCalls
+string ToolCallId
}
class OllamaTool {
+string Type
+OllamaToolFunction Function
}
class OllamaToolCall {
+string Id
+OllamaToolCallFunction Function
}
class OllamaToolCallFunction {
+string Name
+Dictionary~string,object~ Arguments
}
class OllamaResponse {
+string Model
+string CreatedAt
+OllamaMessage Message
+bool Done
+string DoneReason
+long TotalDuration
+long LoadDuration
+int PromptEvalCount
+long PromptEvalDuration
+int EvalCount
+long EvalDuration
+string Error
}
OllamaClient --> OllamaRequest : "builds"
OllamaClient --> OllamaMessage : "maps"
OllamaClient --> OllamaTool : "maps"
OllamaClient --> OllamaResponse : "parses"
```

**Diagram sources**
- [OllamaClient.cs:24-117](file://src/SiliconLife.Common/AI/OllamaClient.cs#L24-L117)
- [OllamaClient.cs:124-650](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L650)

**Section sources**
- [OllamaClient.cs:124-650](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L650)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)

#### Ollama Streaming Flow
```mermaid
flowchart TD
Start(["Start ChatStreamAsync"]) --> BuildReq["Build Ollama request<br/>with stream=true"]
BuildReq --> Post["POST to /api/chat"]
Post --> RespOK{"HTTP 200 OK?"}
RespOK --> |No| Fail["Return failed AIResponse"]
RespOK --> |Yes| Read["Read stream line-by-line"]
Read --> Line["Deserialize line to OllamaResponse"]
Line --> Error{"Error present?"}
Error --> |Yes| Fail2["Return failed AIResponse"]
Error --> |No| Done{"Done?"}
Done --> |No| Yield["Yield incremental AIResponse"]
Yield --> Read
Done --> |Yes| Final["Yield final AIResponse with usage"]
Final --> End(["Done"])
```

**Diagram sources**
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)

### Factory Implementations and Integration

#### DashScopeClientFactory
- Creates DashScopeClient with apiKey, region, and model.
- Provides localized UI labels for apiKey, region, model.
- Offers region options and dynamic model options via provider /models endpoint with fallback to curated list.

#### OllamaClientFactory
- Creates OllamaClient with endpoint, model, temperature, maxTokens.
- Provides localized UI labels for endpoint, model, temperature, maxTokens.
- Offers model options via /api/tags; otherwise text input.

#### Help Integration
- Both factories implement IAIClientFactoryHelp and return help topic IDs for documentation.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant DSF as "DashScopeClientFactory"
participant OLF as "OllamaClientFactory"
participant DSC as "DashScopeClient"
participant OSC as "OllamaClient"
UI->>DSF : GetConfigKeysMetadata(lang)
DSF-->>UI : {apiKey, region, model}
UI->>DSF : GetConfigKeyOptions("model", cfg, lang)
DSF-->>UI : Models from provider or fallback
UI->>DSF : CreateClient(cfg)
DSF-->>UI : DSC
UI->>OLF : GetConfigKeysMetadata(lang)
OLF-->>UI : {endpoint, model, temperature, maxTokens}
UI->>OLF : GetConfigKeyOptions("model", cfg, lang)
OLF-->>UI : Models from /api/tags or null
UI->>OLF : CreateClient(cfg)
OLF-->>UI : OSC
```

**Diagram sources**
- [DashScopeClientFactory.cs:86-155](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L86-L155)
- [OllamaClientFactory.cs:49-112](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L49-L112)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)

**Section sources**
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)

## Dependency Analysis
- Coupling:
  - Clients depend on IAIClient for contract enforcement and on shared models (AIRequest, AIResponse, Message, ChatMessage, ToolDefinition, ToolCall).
  - Factories depend on localization and HTTP clients to discover models and construct clients.
- Cohesion:
  - DashScopeClient and OllamaClient encapsulate provider-specific request/response mapping and streaming logic.
  - Factories encapsulate configuration, localization, and model discovery.
- External dependencies:
  - HTTP client for outbound requests.
  - JSON serialization for request/response mapping.

```mermaid
graph LR
IAIF["IAIClientFactory.cs"] --> DSF["DashScopeClientFactory.cs"]
IAIF --> OLF["OllamaClientFactory.cs"]
DSF --> DSC["DashScopeClient.cs"]
OLF --> OSC["OllamaClient.cs"]
DSC --> IAICore["IAIClient.cs"]
OSC --> IAICore
DSC --> Models["Shared Models"]
OSC --> Models
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L676)
- [OllamaClient.cs:124-650](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L650)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)

## Performance Considerations
- Streaming preference: Both clients advertise support for both modes with streaming preferred. Streaming reduces perceived latency and enables progressive rendering.
- Timeouts: HTTP client timeouts are set per client; adjust according to network conditions and model response times.
- Model loading (Ollama): Non-streaming path includes a retry when the model is still loading; plan for potential delays.
- Token accounting: Both clients populate token counts in responses; use them to monitor usage and budget consumption.
- JSON parsing robustness: Streaming parsers handle malformed lines gracefully; ensure logs are monitored for malformed chunks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Authentication failures:
  - DashScope: Verify Bearer token validity and region endpoint correctness.
  - Ollama: Ensure local service is reachable at the configured endpoint.
- Model not found or still loading:
  - DashScope: Confirm model ID exists in the selected region; use dynamic model discovery or curated fallback.
  - Ollama: Confirm model is pulled and loaded; the client retries on load signals.
- Network errors:
  - Both clients map HttpRequestException and TaskCanceledException to user-friendly failures; check connectivity and timeouts.
- Streaming anomalies:
  - DashScope: Parser tolerates missing fields and malformed lines; ensure cancellation tokens are passed to stop streams.
  - Ollama: Stream loop checks cancellation and continues on malformed lines; confirm server supports streaming.
- Tool calls:
  - Verify ToolCallsJson serialization/deserialization in ChatMessage and ToolCall mapping in clients.

**Section sources**
- [DashScopeClient.cs:170-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L170-L200)
- [OllamaClient.cs:227-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L227-L242)
- [OllamaClient.cs:350-372](file://src/SiliconLife.Common/AI/OllamaClient.cs#L350-L372)
- [ChatMessage.cs:73-83](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L73-L83)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Conclusion
The DashScope and Ollama integrations share a unified client interface and consistent request/response models while accommodating provider-specific formats, authentication, and streaming semantics. Factories provide flexible configuration, localization-aware UI metadata, and dynamic model discovery. The clients implement robust error handling and streaming logic, enabling efficient and resilient AI interactions across diverse environments.