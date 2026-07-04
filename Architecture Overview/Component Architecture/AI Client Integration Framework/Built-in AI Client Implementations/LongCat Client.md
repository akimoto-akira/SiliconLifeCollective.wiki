# LongCat Client

<cite>
**Referenced Files in This Document**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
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
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive documentation for the LongCat client implementation within the project. It covers API configuration, authentication methods, service endpoints, supported AI capabilities (including tool/function calling and streaming), request/response formats, error handling patterns, setup instructions, configuration examples, and practical usage demonstrations for common integration scenarios.

The LongCat client implements an OpenAI-compatible chat API with Bearer token authentication. It supports:
- Chat completions via /v1/chat/completions
- Streaming responses using Server-Sent Events (SSE)
- Tool/function calling with JSON Schema parameters
- Reasoning content (chain-of-thought) fields
- Context window awareness to enable token-budget-based context trimming

## Project Structure
The LongCat client is implemented as a standalone AI client that adheres to the shared IAIClient interface and is created through a factory pattern. The relevant files are organized under the Common and Core modules:

```mermaid
graph TB
subgraph "Common"
LC["LongCatClient.cs"]
LCF["LongCatClientFactory.cs"]
end
subgraph "Core"
IAC["IAIClient.cs"]
IACF["IAIClientFactory.cs"]
AReq["AIRequest.cs"]
ARsp["AIResponse.cs"]
Msg["Message.cs"]
TDef["ToolDefinition.cs"]
TCall["ToolCall.cs"]
end
LC --> IAC
LCF --> IACF
LC --> AReq
LC --> ARsp
LC --> Msg
LC --> TDef
LC --> TCall
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)

## Core Components
- LongCatClient: Implements IAIClient to communicate with LongCat’s OpenAI-compatible endpoint. Handles request building, HTTP calls, response parsing, streaming, and tool call mapping.
- LongCatClientFactory: Creates LongCatClient instances from a configuration dictionary and optionally fetches available models from the configured endpoint.
- IAIClient and IAIClientFactory: Shared interfaces defining the contract for all AI clients and their factories.
- AIRequest, AIResponse, Message, ToolDefinition, ToolCall: Shared data structures used across AI integrations.

Key capabilities exposed by LongCatClient:
- Endpoint and default model properties
- StreamingMode null (both modes supported; streaming preferred)
- SupportsToolCalls true
- SupportsVision derived from model name heuristics
- SupportsAudio null (unknown)
- ContextWindowTokens based on model or user override

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)

## Architecture Overview
The LongCat client integrates into the broader system via the IAIClient interface. Clients are created through IAIClientFactory implementations, enabling dynamic configuration and UI-driven setup.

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
class LongCatClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+bool? SupportsToolCalls
+int? ContextWindowTokens
+bool? SupportsVision
+bool? SupportsAudio
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class LongCatClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
IAIClient <|.. LongCatClient
IAIClientFactory <|.. LongCatClientFactory
```

**Diagram sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)

## Detailed Component Analysis

### LongCatClient
Responsibilities:
- Build OpenAI-compatible requests with messages, tools, and options
- Send synchronous and asynchronous chat requests
- Stream incremental responses and aggregate tool_calls
- Parse responses including reasoning_content and usage stats
- Map internal roles and message structures to LongCat format

API configuration and authentication:
- Endpoint: Base URL for the LongCat OpenAI-compatible API
- Authentication: Bearer token via Authorization header
- Default model: Configurable; defaults to a flash variant
- Optional context window override: Enables token-budget-based trimming

Supported capabilities:
- Tool/function calling: Supported
- Streaming: Supported via SSE
- Vision input: Heuristic detection based on model name keywords
- Audio input: Unknown (null)

Error handling:
- HTTP errors return failed responses with status and body
- Connection errors and timeouts produce descriptive failure messages
- Parsing errors return structured failures

Streaming behavior:
- Reads SSE lines, parses delta chunks
- Accumulates partial tool_calls across chunks
- Emits final chunk with IsStreamFinal and usage statistics

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "LongCatClient"
participant HTTP as "HttpClient"
participant API as "LongCat API"
Caller->>Client : ChatAsync(AIRequest)
Client->>Client : BuildRequestBody()
Client->>HTTP : POST "/v1/chat/completions"
HTTP-->>Client : HttpResponse
alt Success
Client->>Client : ParseChatResponse(json)
Client-->>Caller : AIResponse
else Error
Client-->>Caller : AIResponse.Failed(...)
end
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

### LongCatClientFactory
Responsibilities:
- Create LongCatClient from configuration dictionary
- Provide localized metadata for configuration keys
- Optionally fetch available models from the configured endpoint
- Support help topic ID for documentation linkage

Configuration keys:
- endpoint: LongCat API base URL
- apiKey: Required Bearer token
- model: Default model name
- contextWindowTokens: Optional integer override clamped to maximum

Model discovery:
- Calls GET "{endpoint}/v1/models" with optional Authorization header
- Parses "data[].id" entries into selectable models

**Section sources**
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)

### Data Models and Mapping
- AIRequest: Holds model, messages, and tools
- AIResponse: Holds content, thinking, tool calls, token usage, success flag, and stream finality
- Message: Role-based conversation messages with optional thinking and tool call references
- ToolDefinition: Name, description, and JSON Schema parameters
- ToolCall: Id, name, and arguments map

Mapping details:
- System messages are merged into a single system message when multiple exist
- Assistant messages can include serialized tool_calls
- Tool role messages carry tool_call_id
- Roles mapped to LongCat values: system, user, assistant, tool

**Section sources**
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

### Streaming Flow
The streaming method reads SSE lines, extracts data payloads, and yields incremental AIResponse objects. It aggregates partial tool_calls until finish_reason indicates completion, then emits a final chunk with usage statistics.

```mermaid
flowchart TD
Start(["Start ChatStreamAsync"]) --> Build["Build request with stream=true"]
Build --> Send["Send POST with ResponseHeadersRead"]
Send --> CheckStatus{"HTTP OK?"}
CheckStatus --> |No| YieldErr["Yield AIResponse.Failed(...)"] --> End(["End"])
CheckStatus --> |Yes| ReadStream["ReadAsStreamAsync"]
ReadStream --> Loop{"Read line"}
Loop --> |data: ...| Parse["Parse JSON chunk"]
Parse --> Delta{"Has delta?"}
Delta --> |Yes| Accumulate["Accumulate content/thinking/tool_calls"]
Accumulate --> FinalCheck{"finish_reason set?"}
FinalCheck --> |Yes| Usage["Attach usage stats<br/>Set IsStreamFinal=true"]
FinalCheck --> |No| NextChunk["Yield incremental chunk"] --> Loop
Usage --> Loop
Delta --> |No| Loop
Loop --> |EndOfStream| End
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)

## Dependency Analysis
The LongCat client depends on shared core types and uses standard HTTP libraries. Its dependencies are cohesive and focused on AI communication.

```mermaid
graph LR
LC["LongCatClient.cs"] --> IAC["IAIClient.cs"]
LC --> AReq["AIRequest.cs"]
LC --> ARsp["AIResponse.cs"]
LC --> Msg["Message.cs"]
LC --> TDef["ToolDefinition.cs"]
LC --> TCall["ToolCall.cs"]
LCF["LongCatClientFactory.cs"] --> IACF["IAIClientFactory.cs"]
```

**Diagram sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)

## Performance Considerations
- Token budget mode: When ContextWindowTokens is known, the system trims context to fit within the model’s capacity, reserving output space and prioritizing important context layers.
- Streaming reduces latency by processing incremental tokens.
- HTTP timeout is set to five minutes for long-running operations.
- Avoid sending unnecessary large images when vision support is not enabled.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Authentication failures: Ensure apiKey is provided and correctly formatted as a Bearer token.
- Endpoint misconfiguration: Verify endpoint points to the correct OpenAI-compatible base path.
- Model selection: Use the factory’s model discovery feature to list available models at runtime.
- Streaming interruptions: Handle cancellation tokens and network errors gracefully; check for early termination and partial tool_calls.
- Parsing errors: Inspect logs for malformed JSON or unexpected response shapes.

Operational checks:
- Confirm SupportsToolCalls is true if you rely on function calling.
- Validate SupportsVision behavior for image-heavy prompts.
- Monitor token usage fields in AIResponse for cost and performance insights.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)

## Conclusion
The LongCat client provides a robust, OpenAI-compatible integration with strong support for tool/function calling, streaming, and reasoning content. Through its factory pattern and shared interfaces, it fits seamlessly into the application’s AI ecosystem while offering flexible configuration and helpful diagnostics.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Setup Instructions
- Obtain an API key from the LongCat provider.
- Configure the endpoint to your LongCat OpenAI-compatible base URL.
- Choose a default model or allow dynamic selection via model discovery.
- Optionally set contextWindowTokens to enable token-budget-based trimming.

### Configuration Keys
- endpoint: LongCat API base URL
- apiKey: Required Bearer token
- model: Default model name
- contextWindowTokens: Optional integer override (clamped to maximum)

### Service Endpoints
- Chat completions: POST "{endpoint}/v1/chat/completions"
- Model listing: GET "{endpoint}/v1/models"

### Request Format Highlights
- Messages array with roles: system, user, assistant, tool
- Optional tools array with function definitions and JSON Schema parameters
- Optional temperature, max_tokens, top_p
- Stream flag for SSE responses

### Response Format Highlights
- Content and optional reasoning_content
- Optional tool_calls with id, function.name, function.arguments
- Optional usage with prompt_tokens, completion_tokens, total_tokens
- Success flag and error messages for failures

### Practical Usage Scenarios
- Simple chat: Create a request with user message and send via ChatAsync.
- Tool/function calling: Include ToolDefinition list; handle ToolCall results by appending tool messages and continuing the conversation.
- Streaming: Iterate over ChatStreamAsync to render incremental text and finalize with usage stats.
- Vision-capable models: Use models with vl/vision in the name to leverage image inputs.

**Section sources**
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)