# AI Client Integration

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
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
This document explains the AI client integration architecture, focusing on:
- IAIClient interface design and capabilities (streaming, tool calls, vision/audio support, context window awareness)
- Provider implementations for Ollama, DashScope, and LongCat
- Context management via ContextManager and message models (Message and ChatMessage)
- Factory patterns for provider selection and configuration
- Streaming responses, error handling, rate limiting, and fallback strategies

The goal is to provide a clear, code-backed guide for integrating and operating multiple AI providers consistently.

## Project Structure
The AI integration spans two main areas:
- Core abstractions and orchestration in SiliconLife.Core/AI
- Provider-specific implementations in SiliconLife.Common/AI

```mermaid
graph TB
subgraph "Core"
IAC["IAIClient"]
FAC["IAIClientFactory"]
REQ["AIRequest"]
RES["AIResponse"]
MSG["Message"]
CM["ContextManager"]
CHATMSG["ChatMessage"]
end
subgraph "Providers"
OLL["OllamaClient"]
DS["DashScopeClient"]
LC["LongCatClient"]
OLLF["OllamaClientFactory"]
DSF["DashScopeClientFactory"]
LCF["LongCatClientFactory"]
end
IAC --> OLL
IAC --> DS
IAC --> LC
FAC --> OLLF
FAC --> DSF
FAC --> LCF
CM --> IAC
REQ --> IAC
RES --> IAC
MSG --> CM
CHATMSG --> CM
```

**Diagram sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [OllamaClient.cs:1-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L1-L789)
- [OllamaClientFactory.cs:1-177](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L177)
- [DashScopeClient.cs:1-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L1-L800)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [LongCatClient.cs:1-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L1-L665)
- [LongCatClientFactory.cs:1-144](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs#L1-L144)

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [OllamaClient.cs:1-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L1-L789)
- [OllamaClientFactory.cs:1-177](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L177)
- [DashScopeClient.cs:1-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L1-L800)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [LongCatClient.cs:1-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L1-L665)
- [LongCatClientFactory.cs:1-144](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs#L1-L144)

## Core Components
- IAIClient: Defines the unified contract for all AI providers, including chat/generate APIs, streaming, capability flags (StreamingMode, SupportsToolCalls, SupportsVision, SupportsAudio), and model metadata (Endpoint, DefaultModel, ContextWindowTokens).
- IAIClientFactory: Creates provider clients from configuration dictionaries and exposes UI-friendly metadata and options for dynamic forms.
- AIRequest/AIResponse: Standardized request/response envelopes carrying messages, tools, token usage, and stream finality.
- Message: Lightweight conversation primitives with roles, thinking content, and tool call structures.
- ChatMessage: Persistent chat record used by ContextManager to manage history, multimodal fields, and tool-related metadata.
- ContextManager: Orchestrates context assembly, token-budget trimming, tool-call loops, memory/knowledge injection, and persistence.

Key responsibilities:
- Abstraction over heterogeneous provider APIs
- Capability-driven behavior (tool calling, vision/audio)
- Token-aware context management
- Streaming-first design with consistent semantics

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)

## Architecture Overview
The system uses a layered approach:
- Orchestration layer (ContextManager) builds requests and manages conversation state
- Abstraction layer (IAIClient) normalizes provider interactions
- Provider layer implements specific HTTP/JSON mappings, streaming, and error handling
- Factory layer constructs clients from configuration and provides UI metadata

```mermaid
sequenceDiagram
participant App as "Caller"
participant CM as "ContextManager"
participant Fac as "IAIClientFactory"
participant C as "IAIClient"
participant Prov as "Provider API"
App->>Fac : CreateClient(config)
Fac-->>App : IAIClient instance
App->>CM : BuildRequest(scenario, task, projectId)
CM->>C : ChatAsync(AIRequest) or ChatStreamAsync(...)
C->>Prov : HTTP POST (chat/completions or /api/chat)
Prov-->>C : JSON response or SSE chunks
C-->>CM : AIResponse or IAsyncEnumerable<AIResponse>
CM-->>App : Final result or streamed chunks
```

**Diagram sources**
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [ContextManager.cs:400-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L400-L681)
- [IAIClient.cs:76-97](file://src/SiliconLife.Core/AI/IAIClient.cs#L76-L97)
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [LongCatClient.cs:200-244](file://src/SiliconLife.Common/AI/LongCatClient.cs#L200-L244)

## Detailed Component Analysis

### IAIClient Interface Design
Capabilities and methods:
- Endpoint and DefaultModel identify the service and default model
- StreamingMode indicates whether streaming is required/supported
- SupportsToolCalls controls tool injection in ContextManager
- ContextWindowTokens enables token-budget-based trimming
- SupportsVision/SupportsAudio control multimodal handling
- Chat/Generate APIs (sync and async) plus ChatStreamAsync for incremental delivery

Design implications:
- Providers declare capabilities once; higher layers adapt behavior accordingly
- Streaming is first-class, enabling real-time UX
- Tool calls are optional and gated by capability flags

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)

### Message and ChatMessage Models
- Message: lightweight role/content/thinking/tool-calls structure for building prompts
- ChatMessage: persistent record with IDs, timestamps, read status, mentions, tool metadata, multimodal fields, and token usage

Usage:
- ContextManager composes AIRequest.Messages from ChatMessage instances
- Providers map ChatMessage to their native formats

**Section sources**
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)

### ContextManager: Conversation History and Token Budget
Responsibilities:
- Loads recent history and unread messages
- Detects continuation after tool-call loops
- Builds AIRequest with layered context (system core, scenario, knowledge, memory, project info, recent messages)
- Applies token-budget trimming when ContextWindowTokens is available
- Handles vision degradation when model lacks image support
- Records token usage and persists assistant messages

Token budget strategy:
- Reserves output tokens (e.g., 20%)
- Estimates tokens per component and trims lower-priority sections first
- Preserves most recent messages within budget

```mermaid
flowchart TD
Start(["BuildRequest"]) --> RecordUnread["Record unread messages to memory"]
RecordUnread --> AddSystemCore["Add SystemCore messages"]
AddSystemCore --> CheckBudget{"ContextWindowTokens available?"}
CheckBudget --> |Yes| EstimateTools["Estimate tool definition tokens"]
EstimateTools --> AddProjectInfo["Add ProjectInfo if fits budget"]
AddProjectInfo --> AddKnowledge["Add Knowledge if fits budget"]
AddKnowledge --> AddMemory["Add Memory (truncate if needed)"]
AddMemory --> AddMessages["Add recent messages within budget"]
AddMessages --> AttachTools["Attach tool definitions"]
AttachTools --> Done(["Return AIRequest"])
CheckBudget --> |No| LegacyPath["Legacy path: add all context and messages"]
LegacyPath --> AttachTools
```

**Diagram sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)

**Section sources**
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)

### Provider Implementations

#### OllamaClient
- Native Ollama API mapping with tool calling support
- Streaming via server-sent events
- Model name mapping for context windows and vision support
- Generate endpoint support for non-chat flows

Key behaviors:
- Maps multiple system messages into one
- Reconstructs tool_calls from serialized JSON
- Streams incremental tokens and aggregates tool_calls across chunks
- Retries once if model is still loading

**Section sources**
- [OllamaClient.cs:124-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClient.cs:619-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L708)
- [OllamaClient.cs:725-787](file://src/SiliconLife.Common/AI/OllamaClient.cs#L725-L787)

#### DashScopeClient
- OpenAI-compatible API with Bearer token authentication
- Two-layer rate limiting: self-imposed interval + server 429 retry with exponential backoff
- Streaming with data-line parsing and tool_calls accumulation
- Reasoning content mapped to thinking field

Rate limiting details:
- Enforces minimum interval between requests
- On 429, retries up to a configured maximum with increasing delays

**Section sources**
- [DashScopeClient.cs:97-173](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L173)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [DashScopeClient.cs:773-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L773-L800)

#### LongCatClient
- OpenAI-compatible API with API key authentication
- Streaming and tool_calls accumulation similar to DashScope
- Model name mapping for context windows and vision support

**Section sources**
- [LongCatClient.cs:80-160](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L160)
- [LongCatClient.cs:200-244](file://src/SiliconLife.Common/AI/LongCatClient.cs#L200-L244)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)
- [LongCatClient.cs:167-193](file://src/SiliconLife.Common/AI/LongCatClient.cs#L167-L193)

### Factory Patterns and Configuration

#### IAIClientFactory
- CreateClient(config): instantiate a provider client from a dictionary
- GetConfigKeysMetadata(language): returns localized labels for form rendering
- GetConfigKeyOptions(key, currentConfig, language): returns dropdown options or null for free text

#### OllamaClientFactory
- Reads endpoint, model, and optional contextWindowTokens
- Optionally fetches available models from local Ollama instance for dropdown

**Section sources**
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [OllamaClientFactory.cs:24-177](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L177)

#### DashScopeClientFactory
- Region-to-endpoint mapping and dynamic model listing via OpenAI-compatible /models endpoint
- Fallback model list with localized display names when API fetch fails

**Section sources**
- [DashScopeClientFactory.cs:23-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L23-L224)

#### LongCatClientFactory
- Reads endpoint, apiKey, model, and optional contextWindowTokens
- Attempts to fetch available models from provider’s /v1/models

**Section sources**
- [LongCatClientFactory.cs:24-144](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs#L24-L144)

### Streaming Responses
All providers implement ChatStreamAsync returning IAsyncEnumerable<AIResponse>:
- Each chunk contains incremental content or reasoning
- Final chunk sets IsStreamFinal = true and may include usage stats
- Tool calls are accumulated across chunks and attached to the final chunk

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant C as "IAIClient"
participant S as "SSE Stream"
CM->>C : ChatStreamAsync(request)
C->>S : Open stream
loop For each line
S-->>C : data : {delta...}
C-->>CM : AIResponse (chunk)
end
S-->>C : data : {finish_reason, usage}
C-->>CM : AIResponse (IsStreamFinal=true)
```

**Diagram sources**
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)

### Error Handling and Retry Strategies
- OllamaClient: retries once if model is still loading; maps network timeouts and errors to failed responses
- DashScopeClient: two-layer rate limiting; retries on 429 and transient exceptions with exponential backoff
- LongCatClient: standard HTTP error mapping and timeout handling

Common patterns:
- Return AIResponse.Failed with descriptive ErrorMessage
- Log at appropriate levels (info/warn/error)
- Respect cancellation tokens in streaming paths

**Section sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [LongCatClient.cs:200-244](file://src/SiliconLife.Common/AI/LongCatClient.cs#L200-L244)

### Provider Selection Criteria and Fallback Mechanisms
Selection criteria:
- Capability flags (StreamingMode, SupportsToolCalls, SupportsVision, SupportsAudio)
- ContextWindowTokens availability for token-budget trimming
- Authentication method (local endpoint vs. Bearer token)
- Rate limiting needs (DashScope includes built-in safeguards)

Fallback mechanisms:
- If ContextWindowTokens is null, ContextManager falls back to MaxContextMessages trimming
- If SupportsVision is false or unknown, images are degraded to text-only content
- If SupportsToolCalls is false, tool injection is skipped
- DashScopeClientFactory falls back to recommended models when dynamic listing fails

**Section sources**
- [ContextManager.cs:467-595](file://src/SiliconLife.Core/AI/ContextManager.cs#L467-L595)
- [DashScopeClientFactory.cs:136-174](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L136-L174)

## Dependency Analysis
High-level dependencies:
- ContextManager depends on IAIClient and ChatMessage
- Providers depend on IAIClient and implement Chat/Generate/Stream
- Factories depend on IAIClientFactory and localization utilities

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
+ChatStreamAsync(request, ct) IAsyncEnumerable~AIResponse~
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task~AIResponse~
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class OllamaClient
class DashScopeClient
class LongCatClient
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, config, language) Dictionary~string,string~?
}
class OllamaClientFactory
class DashScopeClientFactory
class LongCatClientFactory
class ContextManager
class AIRequest
class AIResponse
class Message
class ChatMessage
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
IAIClient <|.. LongCatClient
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. LongCatClientFactory
ContextManager --> IAIClient : "uses"
ContextManager --> AIRequest : "builds"
ContextManager --> ChatMessage : "reads/writes"
OllamaClient --> AIRequest : "consumes"
OllamaClient --> AIResponse : "produces"
DashScopeClient --> AIRequest : "consumes"
DashScopeClient --> AIResponse : "produces"
LongCatClient --> AIRequest : "consumes"
LongCatClient --> AIResponse : "produces"
```

**Diagram sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [OllamaClient.cs:1-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L1-L789)
- [DashScopeClient.cs:1-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L1-L800)
- [LongCatClient.cs:1-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L1-L665)
- [OllamaClientFactory.cs:1-177](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L177)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [LongCatClientFactory.cs:1-144](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs#L1-L144)

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [OllamaClient.cs:1-789](file://src/SiliconLife.Common/AI/OllamaClient.cs#L1-L789)
- [DashScopeClient.cs:1-800](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L1-L800)
- [LongCatClient.cs:1-665](file://src/SiliconLife.Common/AI/LongCatClient.cs#L1-L665)
- [OllamaClientFactory.cs:1-177](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L177)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [LongCatClientFactory.cs:1-144](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs#L1-L144)

## Performance Considerations
- Prefer streaming for long responses to reduce latency and improve UX
- Use ContextWindowTokens to enable token-budget trimming and avoid oversized payloads
- Leverage provider-specific optimizations:
  - DashScopeClient’s self rate limiting and 429 retry
  - OllamaClient’s model-load retry
- Minimize unnecessary tool definitions when not supported by the model
- Avoid sending large images to non-vision-capable models (degrade to text)

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Model still loading (Ollama): client retries once; ensure model is preloaded or allow delay
- Rate limit exceeded (DashScope): client retries with exponential backoff; adjust minRequestIntervalMs
- Network timeouts: check HttpClient timeouts and provider endpoints
- Missing API keys or invalid regions (DashScope/LongCat): validate factory configuration
- Vision input ignored: confirm SupportsVision is true for the selected model

Operational tips:
- Inspect logs for AI request/response summaries and token usage
- Verify ContextWindowTokens mapping for your model family
- Use factories’ GetConfigKeyOptions to validate available models dynamically

**Section sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [DashScopeClient.cs:190-290](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L190-L290)
- [DashScopeClientFactory.cs:136-174](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L136-L174)
- [LongCatClient.cs:200-244](file://src/SiliconLife.Common/AI/LongCatClient.cs#L200-L244)

## Conclusion
The AI client integration architecture provides a robust, extensible foundation for multi-provider AI access:
- A clean abstraction (IAIClient) with explicit capability flags
- Strong context management (ContextManager) with token-budget trimming
- Consistent streaming and tool-call semantics across providers
- Flexible factory pattern with dynamic configuration and UI support
- Built-in resilience through retries and rate limiting

Adopting these patterns ensures reliable, scalable, and user-friendly AI experiences across diverse providers.