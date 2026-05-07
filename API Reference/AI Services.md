# AI Services

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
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
This document describes the AI Services and Client Interfaces in Silicon Life Collective. It covers the IAIClient interface and its implementations for DashScope, Ollama, and Volcengine Ark. It documents request/response schemas, context management APIs, and factory patterns for client creation. Authentication methods, rate limiting, error handling, streaming responses, token usage tracking, and context window management are explained with practical examples and diagrams.

## Project Structure
The AI subsystem is split into:
- Core abstractions and orchestration in SiliconLife.Core
- Provider-specific clients and factories in SiliconLife.Common

```mermaid
graph TB
subgraph "Core AI"
IAIC["IAIClient.cs"]
IFactory["IAIClientFactory.cs"]
Req["AIRequest.cs"]
Res["AIResponse.cs"]
Msg["Message.cs"]
Ctx["ContextManager.cs"]
end
subgraph "Common AI Clients"
DS["DashScopeClient.cs"]
DSF["DashScopeClientFactory.cs"]
OL["OllamaClient.cs"]
OLF["OllamaClientFactory.cs"]
VA["VolcengineArkClient.cs"]
VAF["VolcengineArkClientFactory.cs"]
end
Ctx --> IAIC
IAIC --> DS
IAIC --> OL
IAIC --> VA
IFactory --> DSF
IFactory --> OL
IFactory --> VAF
Req --> Ctx
Res --> Ctx
Msg --> Ctx
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)
- [DashScopeClient.cs:97-151](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L151)
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClient.cs:93-147](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L147)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Core Components
- IAIClient: Defines the contract for AI clients, including chat, streaming, and generation APIs.
- AIRequest/AIResponse: Standardized request/response models with token usage and tool call support.
- Message/MessageRole: Conversation message model and roles.
- ContextManager: Orchestrates context windows, tool call loops, streaming delivery, and token usage auditing.

Key capabilities:
- Unified request/response schema across providers
- Streaming and non-streaming chat
- Tool call support with round-trip execution
- Token usage tracking and audit
- Scenario-aware context building (chat, group chat, timers, tasks)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Architecture Overview
The system uses a factory pattern to instantiate provider-specific clients implementing IAIClient. ContextManager builds requests, invokes clients, manages tool call loops, and streams responses.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant FAC as "IAIClientFactory"
participant CLI as "IAIClient"
participant DS as "DashScopeClient"
participant OL as "OllamaClient"
participant VA as "VolcengineArkClient"
CM->>FAC : CreateClient(config)
FAC-->>CM : IAIClient
CM->>CLI : BuildRequest(scenarioContext)
alt Streaming supported
CLI->>DS : ChatStreamAsync(request)
DS-->>CLI : IAsyncEnumerable<AIResponse>
CLI-->>CM : Stream chunks
else Non-streaming
CLI->>DS : ChatAsync(request)
DS-->>CLI : AIResponse
end
CLI-->>CM : Final AIResponse
CM->>CM : Persist/Record/Continue tool calls
```

**Diagram sources**
- [ContextManager.cs:569-770](file://src/SiliconLife.Core/AI/ContextManager.cs#L569-L770)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:168-268](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L168-L268)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)
- [VolcengineArkClient.cs:164-259](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L164-L259)

## Detailed Component Analysis

### IAIClient Interface
Defines the client contract:
- Endpoint, DefaultModel, StreamingMode
- Chat/ChatAsync and ChatStreamAsync
- Convenience overloads for single/system prompts
- Generation variants

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable~AIResponse~
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task~AIResponse~
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

### AIRequest and AIResponse
- AIRequest: model, messages, optional tools
- AIResponse: content/thinking/tool calls/tokens/success/error/stream final

```mermaid
classDiagram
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
+Successful(content, model) AIResponse
+Failed(errorMessage) AIResponse
}
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message and MessageRole
- MessageRole: System, User, Assistant, Tool
- Message: role, content, thinking, tool call id, tool calls

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)

### ContextManager
Responsibilities:
- Load recent history into a bounded context window
- Compose system prompts and scenario context
- Execute tool call loops and persist intermediate results
- Stream responses to IM layer with cancellation support
- Record token usage and memory events

```mermaid
flowchart TD
Start(["BuildRequest"]) --> Sys["Compose system prompts<br/>+ soul + common + scenario + memory"]
Sys --> Load["Load recent messages<br/>(sliding window)"]
Load --> Tools["Attach tool definitions"]
Tools --> Send["Send to IAIClient"]
Send --> Resp{"Has tool calls?"}
Resp -- Yes --> Exec["Execute tools<br/>Persist Tool messages"]
Exec --> LoopBack["Loop: build next request"]
LoopBack --> Send
Resp -- No --> Finalize["Persist Assistant message<br/>Record token usage"]
Finalize --> End(["Done"])
```

**Diagram sources**
- [ContextManager.cs:322-389](file://src/SiliconLife.Core/AI/ContextManager.cs#L322-L389)
- [ContextManager.cs:499-534](file://src/SiliconLife.Core/AI/ContextManager.cs#L499-L534)
- [ContextManager.cs:569-593](file://src/SiliconLife.Core/AI/ContextManager.cs#L569-L593)

**Section sources**
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)
- [ContextManager.cs:322-389](file://src/SiliconLife.Core/AI/ContextManager.cs#L322-L389)
- [ContextManager.cs:499-534](file://src/SiliconLife.Core/AI/ContextManager.cs#L499-L534)
- [ContextManager.cs:569-593](file://src/SiliconLife.Core/AI/ContextManager.cs#L569-L593)
- [ContextManager.cs:644-770](file://src/SiliconLife.Core/AI/ContextManager.cs#L644-L770)

### DashScopeClient
- Authentication: Bearer token via Authorization header
- Streaming: SSE-like lines prefixed with "data:" and "[DONE]"
- Tool calls: function calling with arguments as JSON strings
- Rate control: self-imposed minimum interval + server-side 429 backoff
- Usage: prompt/completion/total tokens parsed from response

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant DS as "DashScopeClient"
CM->>DS : ChatAsync(AIRequest)
DS->>DS : BuildRequestBody (OpenAI-compatible)
DS->>DS : Post /chat/completions
alt Success
DS-->>CM : AIResponse (tokens, tool_calls?)
else HTTP 429
DS->>DS : Exponential backoff + jitter
DS-->>CM : AIResponse (failed after retries)
end
```

**Diagram sources**
- [DashScopeClient.cs:168-268](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L168-L268)
- [DashScopeClient.cs:543-568](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L543-L568)
- [DashScopeClient.cs:663-709](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L663-L709)

**Section sources**
- [DashScopeClient.cs:97-151](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L151)
- [DashScopeClient.cs:168-268](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L168-L268)
- [DashScopeClient.cs:275-459](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L275-L459)
- [DashScopeClient.cs:543-709](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L543-L709)

### OllamaClient
- Authentication: none (local/private endpoint typical)
- Streaming: newline-delimited JSON chunks with Done flag
- Tool calls: native Ollama tool calls with arguments as JSON objects
- Model loading: special handling for "done_reason":"load" with retry
- Generation: separate /api/generate endpoint variant

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant OL as "OllamaClient"
CM->>OL : ChatAsync(AIRequest)
OL->>OL : BuildRequestBody (native Ollama)
OL->>OL : POST /api/chat
alt Model loading
OL-->>CM : null (retry)
OL->>OL : POST /api/chat (retry)
else Success
OL-->>CM : AIResponse (tokens, tool_calls?)
end
```

**Diagram sources**
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:479-527](file://src/SiliconLife.Common/AI/OllamaClient.cs#L479-L527)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)

**Section sources**
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)
- [OllamaClient.cs:479-648](file://src/SiliconLife.Common/AI/OllamaClient.cs#L479-L648)

### VolcengineArkClient
- Authentication: Bearer token via Authorization header
- Streaming: SSE-like lines with "data:" prefix and "[DONE]"
- Tool calls: function calling with arguments as JSON strings
- Rate control: self-imposed minimum interval + server-side backoff
- Usage: prompt/completion/total tokens parsed from final chunk

**Section sources**
- [VolcengineArkClient.cs:93-147](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L147)
- [VolcengineArkClient.cs:164-259](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L164-L259)
- [VolcengineArkClient.cs:266-449](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L266-L449)
- [VolcengineArkClient.cs:533-699](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L533-L699)

### Client Factories
- IAIClientFactory: Create client from config, provide localized metadata and options
- DashScopeClientFactory: Region-to-endpoint mapping, dynamic model listing, fallback models
- OllamaClientFactory: Local endpoint defaults, dynamic model listing via /api/tags
- VolcengineArkClientFactory: Default endpoint, dynamic endpoint listing

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary?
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
- [DashScopeClientFactory.cs:23-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L80)
- [OllamaClientFactory.cs:24-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L43)
- [VolcengineArkClientFactory.cs:25-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L48)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)
- [OllamaClientFactory.cs:24-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L166)
- [VolcengineArkClientFactory.cs:25-158](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L25-L158)

## Dependency Analysis
- ContextManager depends on IAIClient for all AI operations
- Providers implement IAIClient and differ in request format, auth, and streaming
- Factories encapsulate provider-specific configuration and discovery

```mermaid
graph LR
Ctx["ContextManager"] --> IFac["IAIClientFactory"]
IFac --> FacDS["DashScopeClientFactory"]
IFac --> FacOL["OllamaClientFactory"]
IFac --> FacVA["VolcengineArkClientFactory"]
Ctx --> IAI["IAIClient"]
IAI --> CliDS["DashScopeClient"]
IAI --> CliOL["OllamaClient"]
IAI --> CliVA["VolcengineArkClient"]
```

**Diagram sources**
- [ContextManager.cs:84-85](file://src/SiliconLife.Core/AI/ContextManager.cs#L84-L85)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:63-80](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L63-L80)
- [OllamaClientFactory.cs:31-43](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L43)
- [VolcengineArkClientFactory.cs:37-48](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs#L37-L48)

**Section sources**
- [ContextManager.cs:84-85](file://src/SiliconLife.Core/AI/ContextManager.cs#L84-L85)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Performance Considerations
- Streaming vs non-streaming: Prefer streaming when supported for responsive UI; ContextManager falls back automatically
- Context window: Sliding window of recent messages to bound token usage
- Rate limiting: Provider clients implement self-imposed intervals and server-side backoff
- Model selection: Use dynamic model lists where available to choose optimal models
- Token usage: Automatic recording for audit and budget control

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- Authentication failures: Verify API keys and endpoint URLs; ensure Authorization headers are set
- Rate limits: Implement exponential backoff; reduce request frequency; adjust minRequestIntervalMs
- Streaming interruptions: Handle OperationCanceledException; use StreamCancellationManager for channel-level cancellation
- Tool call loops: Ensure tool execution returns structured results; persist Tool messages; loop until plain text response
- Model loading (Ollama): Expect "done_reason":"load" and retry; confirm model availability

**Section sources**
- [DashScopeClient.cs:192-213](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L192-L213)
- [DashScopeClient.cs:788-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L788-L800)
- [OllamaClient.cs:493-494](file://src/SiliconLife.Common/AI/OllamaClient.cs#L493-L494)
- [VolcengineArkClient.cs:192-207](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L192-L207)
- [ContextManager.cs:915-957](file://src/SiliconLife.Core/AI/ContextManager.cs#L915-L957)

## Conclusion
The AI Services layer provides a unified, extensible framework for interacting with multiple AI providers. With standardized request/response schemas, robust context management, streaming support, and comprehensive error handling, applications can reliably integrate diverse AI backends while maintaining consistent behavior and observability.