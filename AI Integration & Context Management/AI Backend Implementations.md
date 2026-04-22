# AI Backend Implementations

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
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
This document explains the concrete AI backend implementations and their specific configurations in the project. It covers:
- Local model serving via OllamaClient
- Cloud-based AI services via DashScopeClient
- Factory implementations for both backends
- Practical configuration examples
- Streaming response handling, tool calling, error handling, performance tuning, and monitoring

## Project Structure
The AI subsystem is split into a core abstraction layer and default implementations:
- Core abstractions define the AI contract and request/response models
- Default implementations provide concrete clients for local and cloud providers
- Factories construct clients from configuration dictionaries and expose metadata for UI forms

```mermaid
graph TB
subgraph "Core Abstractions"
IA["IAIClient.cs"]
IF["IAIClientFactory.cs"]
AR["AIRequest.cs"]
RESP["AIResponse.cs"]
MSG["Message.cs"]
end
subgraph "Default Implementations"
OC["OllamaClient.cs"]
DC["DashScopeClient.cs"]
end
subgraph "Factories"
OCF["OllamaClientFactory.cs"]
DCF["DashScopeClientFactory.cs"]
end
subgraph "Integration"
CM["ContextManager.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TC["ToolCall.cs"]
CM --> OC
CM --> DC
CM --> TM
TM --> TD
TM --> TC
end
IF --> OCF
IF --> DCF
OC --> IA
DC --> IA
AR --> OC
RESP --> OC
MSG --> OC
AR --> DC
RESP --> DC
MSG --> DC
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)
- [ContextManager.cs:300-337](file://src/SiliconLife.Core/AI/ContextManager.cs#L300-L337)
- [ToolManager.cs:156-197](file://src/SiliconLife.Core/Tools/ToolManager.cs#L156-L197)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

## Core Components
- IAIClient: Defines the unified contract for chat, generation, and streaming across providers. It supports tool definitions in requests and tool_calls in responses, with token usage reporting and streaming semantics.
- AIRequest/AIResponse: Strongly typed request/response models with optional tool calls, thinking content, and token accounting.
- Message/MessageRole: Enumerates roles and carries content, thinking, and tool-call metadata for bidirectional compatibility with provider APIs.
- ToolDefinition/ToolCall: Standardized tool schema and invocation payload for function calling.

Key capabilities:
- Non-streaming and streaming chat
- Generation endpoints (provider-specific)
- Tool calling with argument parsing and accumulation
- Token usage reporting
- Robust error handling and logging

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Architecture Overview
The system separates concerns across layers:
- Abstraction: IAIClient and supporting models
- Implementation: Provider-specific clients
- Factory: Configuration-driven client creation and UI metadata
- Tooling: Tool discovery, execution, and context integration

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task<AIResponse>
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable<AIResponse>
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task<AIResponse>
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task<AIResponse>
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task<AIResponse>
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task<AIResponse>
}
class OllamaClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+ChatAsync(request) Task<AIResponse>
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable<AIResponse>
+GenerateAsync(systemPrompt?, prompt) Task<AIResponse>
}
class DashScopeClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+ChatAsync(request) Task<AIResponse>
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable<AIResponse>
+GenerateAsync(prompt) Task<AIResponse>
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary<string,string>
+GetConfigKeyOptions(key,currentConfig,language) Dictionary<string,string>?
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary<string,string>
+GetConfigKeyOptions(key,currentConfig,language) Dictionary<string,string>?
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary<string,string>
+GetConfigKeyOptions(key,currentConfig,language) Dictionary<string,string>?
}
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

## Detailed Component Analysis

### OllamaClient Implementation
OllamaClient implements IAIClient for local model serving:
- Endpoint: /api/chat and /api/generate
- Streaming: Line-delimited JSON chunks parsed per line
- Tool calling: Native Ollama tool definitions and tool_calls; models without tool support degrade gracefully
- Model loading: Detects “load” completion reason and retries automatically
- Authentication: No authentication header; relies on local service exposure

Key behaviors:
- Non-streaming ChatAsync builds OllamaRequest, serializes JSON, posts to /api/chat, and parses OllamaResponse
- Streaming ChatStreamAsync reads server-sent lines, yields incremental content, accumulates tool_calls, and finalizes with usage
- GenerateAsync uses /api/generate for non-chat prompts
- Robust error handling for HTTP exceptions, timeouts, and model-loading states

```mermaid
sequenceDiagram
participant App as "Caller"
participant OC as "OllamaClient"
participant HTTP as "HttpClient"
participant OLL as "Ollama Server"
App->>OC : ChatAsync(AIRequest)
OC->>OC : MapMessages()/Build request
OC->>HTTP : POST /api/chat (JSON)
HTTP-->>OC : 200 OK (JSON)
OC->>OC : Deserialize OllamaResponse
alt DoneReason == "load"
OC-->>App : Retry after delay
else Success
OC-->>App : AIResponse (Content/Thinking/ToolCalls/Tokens)
end
```

**Diagram sources**
- [OllamaClient.cs:176-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:473-521](file://src/SiliconLife.Default/AI/OllamaClient.cs#L473-L521)

Practical configuration:
- endpoint: Local Ollama host URL (default http://localhost:11434)
- model: Default model name (default llama3.2)
- temperature/maxTokens: Optional tuning parameters (supported by factory metadata)

Streaming response handling:
- ChatStreamAsync yields incremental AIResponse chunks with IsStreamFinal=false until final chunk with IsStreamFinal=true and token counts

Tool calling:
- Requests include tools; responses may include tool_calls; OllamaClient accumulates tool_calls across chunks and attaches them to the final stream chunk

Error handling:
- Logs connection errors, timeouts, and model-loading states; returns AIResponse.Failed with descriptive messages

**Section sources**
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)

### DashScopeClient Implementation
DashScopeClient integrates with Alibaba Cloud’s DashScope (OpenAI-compatible API):
- Endpoint: OpenAI-compatible /chat/completions with Authorization: Bearer <apiKey>
- Streaming: Server-Sent Events-like lines prefixed with data:, supports reasoning_content and tool_calls accumulation
- Tool calling: OpenAI-style tool definitions and tool_calls; arguments serialized as JSON strings and later parsed to dictionaries
- Authentication: Bearer token via Authorization header
- Rate limiting: Not explicitly handled in code; consider upstream quotas and retry/backoff at higher layers

Key behaviors:
- Non-streaming ChatAsync builds DashScopeRequest, posts JSON, parses choices/message/tool_calls/usage
- Streaming ChatStreamAsync reads lines, strips data: prefix, accumulates tool_calls across chunks, and finalizes with usage
- Generate delegates to Chat with user/system prompts
- Robust parsing for optional fields and defensive handling of malformed chunks

```mermaid
sequenceDiagram
participant App as "Caller"
participant DC as "DashScopeClient"
participant HTTP as "HttpClient"
participant API as "DashScope API"
App->>DC : ChatStreamAsync(AIRequest)
DC->>DC : BuildRequestBody(stream=true)
DC->>HTTP : POST Endpoint (Authorization : Bearer)
HTTP-->>DC : 200 OK (text/event-stream-like)
loop For each line
DC->>DC : Parse "data : ..." line
alt finish_reason present
DC->>DC : Finalize with usage and accumulated tool_calls
end
DC-->>App : AIResponse (Content/Thinking/ToolCalls?)
end
```

**Diagram sources**
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L207-L391)

Practical configuration:
- apiKey: Required for Authorization
- region: Selects endpoint from built-in mapping
- model: Defaults to a recommended model; factory can fetch available models or fall back to curated list

Streaming response handling:
- Supports reasoning_content and tool_calls accumulation across chunks; final chunk carries usage and assembled tool_calls

Error handling:
- Logs HTTP errors and parsing failures; returns AIResponse.Failed with status details

**Section sources**
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)

### Factory Implementations
Both factories implement IAIClientFactory to construct clients from configuration dictionaries and provide UI metadata.

OllamaClientFactory:
- Keys: endpoint, model, temperature, maxTokens
- Options: model can be auto-discovered from /api/tags; otherwise text input
- Localization: Uses localization base to resolve display names

DashScopeClientFactory:
- Keys: apiKey, region, model
- Options: region mapped to endpoint; model fetched from /models or fallback list
- Localization: Resolves localized model names and region labels

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadCfg["Read keys: endpoint/model/apiKey/region"]
ReadCfg --> BuildClient{"Client type?"}
BuildClient --> |Ollama| OC["new OllamaClient(endpoint, model)"]
BuildClient --> |DashScope| DC["new DashScopeClient(apiKey, endpoint, model)"]
OC --> Return["Return IAIClient"]
DC --> Return
```

**Diagram sources**
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)
- [DashScopeClientFactory.cs:62-78](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L78)

**Section sources**
- [OllamaClientFactory.cs:23-159](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L159)
- [DashScopeClientFactory.cs:22-217](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L217)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

### Tool Calling Integration
Tool calling is standardized across both clients:
- ToolDefinition defines function name, description, and JSON Schema parameters
- AIRequest.Tools carries definitions; AIResponse.ToolCalls carries invocations
- ContextManager orchestrates tool execution and appends Tool messages back into the conversation

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
participant T as "ITool"
CM->>AI : ChatAsync(AIRequest with Tools)
AI-->>CM : AIResponse (Content/Thinking/ToolCalls?)
alt HasToolCalls
loop For each ToolCall
CM->>TM : ExecuteTool(name, callerId, args)
TM->>T : Execute(parameters)
T-->>TM : ToolResult
TM-->>CM : ToolResult
CM->>CM : Serialize result and append Tool message
end
CM->>AI : ChatAsync(updated AIRequest)
AI-->>CM : AIResponse (final)
else No tool calls
CM-->>CM : Continue conversation
end
```

**Diagram sources**
- [ContextManager.cs:308-337](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L337)
- [ToolManager.cs:176-197](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L197)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [ContextManager.cs:308-337](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L337)
- [ToolManager.cs:176-197](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L197)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

## Dependency Analysis
- OllamaClient depends on:
  - HttpClient for HTTP communication
  - System.Text.Json for serialization/deserialization
  - Core AI models (AIRequest, AIResponse, Message)
- DashScopeClient depends on:
  - HttpClient with Authorization header
  - System.Text.Json for OpenAI-compatible JSON parsing
  - Core AI models and tooling
- Factories depend on:
  - LocalizationManager for UI metadata
  - HTTP clients to probe provider endpoints for model lists

```mermaid
graph LR
OC["OllamaClient"] --> |uses| HTTPC["HttpClient"]
OC --> |serializes| AR["AIRequest"]
OC --> |deserializes| RESP["AIResponse"]
DC["DashScopeClient"] --> |uses| HTTPC
DC --> |serializes| AR
DC --> |parses| RESP
OCF["OllamaClientFactory"] --> OC
DCF["DashScopeClientFactory"] --> DC
CM["ContextManager"] --> OC
CM --> DC
CM --> TM["ToolManager"]
TM --> TD["ToolDefinition"]
TM --> TC["ToolCall"]
```

**Diagram sources**
- [OllamaClient.cs:127-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L127-L162)
- [DashScopeClient.cs:101-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L101-L142)
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)
- [DashScopeClientFactory.cs:62-78](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L78)
- [ContextManager.cs:308-337](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L337)
- [ToolManager.cs:176-197](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L197)

**Section sources**
- [OllamaClient.cs:127-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L127-L162)
- [DashScopeClient.cs:101-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L101-L142)
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)
- [DashScopeClientFactory.cs:62-78](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L78)
- [ContextManager.cs:308-337](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L337)
- [ToolManager.cs:176-197](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L197)

## Performance Considerations
- Timeouts: Both clients set HttpClient.Timeout to 5 minutes; adjust according to model latency and network conditions.
- Streaming vs non-streaming: Streaming reduces perceived latency and enables progressive rendering; non-streaming simplifies parsing but delays first token.
- Model loading (Ollama): Automatic retry on “load” completion reason; avoid frequent polling to prevent overhead.
- Tool calls: Accumulation across chunks avoids re-parsing; ensure tool execution is efficient and results are compact.
- Logging: Excessive logging can impact throughput; tune log levels in production environments.
- Network: DashScope regional endpoints and API key caching reduce latency and improve reliability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Ollama model not ready:
  - Symptom: Immediate failure with load completion reason
  - Resolution: Allow model to load or retry; client retries automatically after a delay
- DashScope authentication errors:
  - Symptom: 401/403 responses
  - Resolution: Verify apiKey and region mapping; confirm endpoint availability
- Streaming parsing errors:
  - Symptom: Garbled or missing chunks
  - Resolution: Ensure data: line prefix handling; handle [DONE] markers and malformed JSON gracefully
- Tool call parsing failures:
  - Symptom: Missing or malformed arguments
  - Resolution: Validate ToolDefinition parameter schemas; handle stringified JSON arguments and parse safely
- Token usage discrepancies:
  - Symptom: Inconsistent token counts
  - Resolution: Use final stream chunk for totals; avoid manual estimation

**Section sources**
- [OllamaClient.cs:216-225](file://src/SiliconLife.Default/AI/OllamaClient.cs#L216-L225)
- [DashScopeClient.cs:223-240](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L223-L240)
- [DashScopeClient.cs:350-390](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L350-L390)
- [DashScopeClient.cs:646-674](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L646-L674)

## Conclusion
The AI backend implementations provide a robust, extensible foundation for both local and cloud AI services:
- OllamaClient offers straightforward local inference with streaming and tool calling
- DashScopeClient integrates with a managed cloud service using OpenAI-compatible APIs
- Factories enable dynamic configuration and UI-driven setup
- Tool calling and token accounting are standardized across providers
- The design supports performance tuning, resilient error handling, and monitoring through structured logging

[No sources needed since this section summarizes without analyzing specific files]