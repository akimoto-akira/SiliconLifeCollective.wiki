# Qiniu AI Client

<cite>
**Referenced Files in This Document**
- [QiniuAIClient.cs](file://src/SiliconLife.Common/AI/QiniuAIClient.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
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
This document explains the Qiniu AI client implementation within the project, focusing on API key configuration, service endpoint selection, authentication procedures, supported models and capabilities, streaming responses, and integration patterns with the broader AI framework. It also provides a setup guide for configuring Qiniu AI credentials and example usage patterns based on the existing codebase.

## Project Structure
The Qiniu AI client is implemented as part of the shared AI layer and integrates with the core interfaces used by all AI providers. The relevant files are:
- QiniuAIClient: Implements IAIClient for Qiniu AI using an OpenAI-compatible chat completions endpoint.
- QiniuAIClientFactory: Creates clients from configuration, exposes metadata for UI, and fetches available models via /models.
- Core interfaces (IAIClient, IAIClientFactory, IAIClientFactoryHelp): Define capability contracts and factory behavior.
- Request/response models (AIRequest, Message): Used to build requests and map roles/content.
- ContextManager: Uses IAIClient capabilities (streaming, tool calls, context window tokens) to orchestrate conversations.
- InitController: Web controller that dynamically renders AI configuration fields and help topics.

```mermaid
graph TB
subgraph "Core"
IClient["IAIClient"]
IFactory["IAIClientFactory"]
IFactoryHelp["IAIClientFactoryHelp"]
AReq["AIRequest"]
Msg["Message"]
Ctx["ContextManager"]
end
subgraph "Common AI"
QClient["QiniuAIClient"]
QFactory["QiniuAIClientFactory"]
end
subgraph "App"
InitCtrl["InitController"]
end
IClient --> QClient
IFactory --> QFactory
IFactoryHelp --> QFactory
AReq --> QClient
Msg --> QClient
Ctx --> IClient
InitCtrl --> QFactory
```

**Diagram sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClientFactory.cs:24-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L24-L50)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)
- [InitController.cs:277-354](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L277-L354)

**Section sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClientFactory.cs:24-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L24-L50)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [IAIClientFactoryHelp.cs:19-27](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs#L19-L27)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)
- [InitController.cs:277-354](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L277-L354)

## Core Components
- QiniuAIClient
  - Implements IAIClient and uses an OpenAI-compatible chat completions endpoint.
  - Supports function/tool calling, reasoning content, and streaming responses.
  - Exposes capability flags: StreamingMode null (both modes), SupportsToolCalls true, SupportsVision per model mapping, SupportsAudio null.
  - Provides token-aware context window capacity via ContextWindowTokens, with a maximum cap of 128K tokens.
- QiniuAIClientFactory
  - Reads configuration keys: endpoint, apiKey, model, contextWindowTokens.
  - Provides localized config metadata and dynamic model options by querying /models.
  - Returns a help topic ID for documentation linkage.
- IAIClient and IAIClientFactory
  - Define the contract for chat/generate APIs, streaming, capability discovery, and factory creation/metadata.
- AIRequest and Message
  - Provide request building and message role semantics used by the client to construct payloads.
- ContextManager
  - Consumes IAIClient capabilities to adapt behavior (tool call loop, streaming, context trimming).

**Section sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClient.cs:168-198](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L168-L198)
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [QiniuAIClientFactory.cs:26-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L26-L50)
- [QiniuAIClientFactory.cs:52-94](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L52-L94)
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Architecture Overview
The Qiniu AI client follows a consistent pattern across providers:
- Factory reads configuration and constructs the client.
- Client maps internal request types to provider-specific JSON payloads.
- Authentication is performed via Bearer token in Authorization header.
- Chat endpoints support both non-streaming and streaming modes.
- Tool calling is supported end-to-end, including streaming accumulation of partial arguments.

```mermaid
sequenceDiagram
participant App as "Application"
participant Factory as "QiniuAIClientFactory"
participant Client as "QiniuAIClient"
participant HTTP as "HttpClient"
participant Qiniu as "Qiniu AI Endpoint"
App->>Factory : CreateClient(config)
Factory-->>App : QiniuAIClient instance
App->>Client : ChatAsync(AIRequest)
Client->>Client : BuildRequestBody()
Client->>HTTP : POST /chat/completions (Bearer apiKey)
HTTP-->>Client : JSON response
Client-->>App : AIResponse
```

**Diagram sources**
- [QiniuAIClientFactory.cs:26-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L26-L50)
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:484-508](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L484-L508)

## Detailed Component Analysis

### QiniuAIClient Class
- Purpose: Implements IAIClient for Qiniu AI using OpenAI-compatible chat completions.
- Key behaviors:
  - Authentication: Adds Authorization: Bearer <apiKey> header at construction time.
  - Non-streaming Chat: Builds request, posts to /chat/completions, parses JSON into AIResponse.
  - Streaming Chat: Streams Server-Sent Events, accumulates content, reasoning_content, and tool_calls chunks; final chunk includes usage stats and IsStreamFinal flag.
  - Tool Calling: Maps ToolDefinition to function schema; parses assistant tool_calls and tool results; supports incremental argument assembly during streaming.
  - Capability Mapping:
    - SupportsToolCalls = true
    - StreamingMode = null (supports both)
    - SupportsVision depends on model name containing “vl” or “vision”
    - SupportsAudio = null
    - ContextWindowTokens derived from model mapping or user override, capped at 128K.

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
class QiniuAIClient {
-string _apiKey
-HttpClient _httpClient
-JsonSerializerOptions _jsonOptions
-int? _contextWindowTokens
+Endpoint string
+DefaultModel string
+StreamingMode bool?
+SupportsToolCalls bool?
+ContextWindowTokens int?
+SupportsVision bool?
+SupportsAudio bool?
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
+GenerateAsync(...)
-BuildRequestBody(...)
-MapMessages(...)
-ParseChatResponse(...)
}
IAIClient <|.. QiniuAIClient
```

**Diagram sources**
- [IAIClient.cs:19-74](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L74)
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [QiniuAIClient.cs:484-508](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L484-L508)
- [QiniuAIClient.cs:591-668](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L591-L668)

**Section sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClient.cs:168-198](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L168-L198)
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [QiniuAIClient.cs:484-508](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L484-L508)
- [QiniuAIClient.cs:591-668](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L591-L668)

### QiniuAIClientFactory
- Purpose: Creates QiniuAIClient instances from configuration and provides UI metadata.
- Configuration keys:
  - endpoint: Defaults to https://api.qnaigc.com/v1 if not provided.
  - apiKey: Required; throws if missing.
  - model: Defaults to deepseek-v3 if not provided.
  - contextWindowTokens: Optional integer; clamped to MaxContextWindowTokens (128K).
- Dynamic model options:
  - Fetches available models from /models when endpoint is set; returns dictionary for dropdown selection.
- Help topic:
  - Returns a help topic ID for documentation linking.

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadEP["Read 'endpoint' (default: https://api.qnaigc.com/v1)"]
ReadEP --> ReadAK["Read 'apiKey' (required)"]
ReadAK --> ReadModel["Read 'model' (default: deepseek-v3)"]
ReadModel --> ReadCWT["Read 'contextWindowTokens' (optional, clamp to 128K)"]
ReadCWT --> NewClient["new QiniuAIClient(endpoint, apiKey, model, cwt)"]
NewClient --> End(["Return IAIClient"])
```

**Diagram sources**
- [QiniuAIClientFactory.cs:26-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L26-L50)

**Section sources**
- [QiniuAIClientFactory.cs:26-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L26-L50)
- [QiniuAIClientFactory.cs:52-94](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L52-L94)
- [QiniuAIClientFactory.cs:96-140](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L96-L140)

### Streaming Response Flow
- The client streams SSE data lines prefixed with “data:”, parses JSON fragments, and yields incremental AIResponse objects.
- Final chunk sets IsStreamFinal and includes usage statistics.
- Tool calls are accumulated incrementally by index and deserialized at completion.

```mermaid
sequenceDiagram
participant App as "Application"
participant Client as "QiniuAIClient"
participant HTTP as "HttpClient"
participant Qiniu as "Qiniu AI Endpoint"
App->>Client : ChatStreamAsync(AIRequest)
Client->>HTTP : POST /chat/completions (stream=true)
HTTP-->>Client : SSE stream (data : ...)
loop For each line
Client->>Client : Parse delta (content/reasoning_content/tool_calls)
Client-->>App : yield AIResponse (partial)
end
Client-->>App : yield final AIResponse (IsStreamFinal=true, usage)
```

**Diagram sources**
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)

**Section sources**
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)

### Tool Calling Integration
- Requests include function definitions mapped from ToolDefinition.
- Assistant messages may contain tool_calls; tool results are sent back with matching tool_call_id.
- Streaming tool_calls accumulate function arguments incrementally and are parsed into dictionaries.

```mermaid
flowchart TD
A["BuildRequestBody(request)"] --> MapTools["Map Tools -> function schemas"]
MapTools --> Serialize["Serialize JSON payload"]
Serialize --> Post["POST /chat/completions"]
Post --> Resp{"Has tool_calls?"}
Resp --> |Yes| Accumulate["Accumulate tool_calls args (stream)"]
Resp --> |No| ReturnResp["Return AIResponse"]
Accumulate --> ReturnResp
```

**Diagram sources**
- [QiniuAIClient.cs:484-508](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L484-L508)
- [QiniuAIClient.cs:510-577](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L510-L577)
- [QiniuAIClient.cs:640-668](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L640-L668)

**Section sources**
- [QiniuAIClient.cs:484-508](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L484-L508)
- [QiniuAIClient.cs:510-577](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L510-L577)
- [QiniuAIClient.cs:640-668](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L640-L668)

### Capability Mapping and Context Window
- Model-based mappings:
  - Context window tokens: deepseek-r1/v3, qwen-max, qwen2.5-72b/qwen2-72b → 128K; others null.
  - Vision support: models containing “vl” or “vision” → true; others false.
- User override:
  - contextWindowTokens can be provided and will cap at 128K.

```mermaid
flowchart TD
M["Model Name"] --> CheckR1V3{"Contains 'deepseek-r1' or 'deepseek-v3'?"}
CheckR1V3 --> |Yes| Set128K["Set ContextWindowTokens=128K"]
CheckR1V3 --> |No| CheckQWENMAX{"Contains 'qwen-max'?"}
CheckQWENMAX --> |Yes| Set128K
CheckQWENMAX --> |No| CheckQWEN72B{"Contains 'qwen2.5-72b' or 'qwen2-72b'?"}
CheckQWEN72B --> |Yes| Set128K
CheckQWEN72B --> |No| NullCtx["ContextWindowTokens=null"]
Set128K --> Cap["Cap at MaxContextWindowTokens (128K)"]
NullCtx --> Cap
```

**Diagram sources**
- [QiniuAIClient.cs:168-198](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L168-L198)

**Section sources**
- [QiniuAIClient.cs:168-198](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L168-L198)

## Dependency Analysis
- QiniuAIClient depends on:
  - HttpClient for network calls.
  - System.Text.Json for serialization/deserialization.
  - Logging infrastructure for diagnostics.
- QiniuAIClientFactory depends on:
  - Localization manager for display labels.
  - HttpClient to fetch /models list.
- Integration points:
  - IAIClient and IAIClientFactory define contracts consumed by higher layers (e.g., ContextManager, Web UI).
  - InitController dynamically discovers factories and renders configuration forms.

```mermaid
graph LR
QClient["QiniuAIClient"] --> Net["HttpClient"]
QClient --> Json["System.Text.Json"]
QClient --> Log["ILogger"]
QFactory["QiniuAIClientFactory"] --> Loc["LocalizationManager"]
QFactory --> Net
InitCtrl["InitController"] --> QFactory
Ctx["ContextManager"] --> IClient["IAIClient"]
```

**Diagram sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClientFactory.cs:52-94](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L52-L94)
- [InitController.cs:277-354](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L277-L354)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

**Section sources**
- [QiniuAIClient.cs:80-160](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L80-L160)
- [QiniuAIClientFactory.cs:52-94](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L52-L94)
- [InitController.cs:277-354](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L277-L354)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Performance Considerations
- Streaming mode reduces perceived latency and enables real-time updates.
- Token-budget-based context trimming leverages ContextWindowTokens to avoid exceeding model limits.
- HTTP timeout is set to 5 minutes for long-running operations.
- Avoid sending excessive system prompts or large histories; rely on ContextManager’s trimming logic.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Authentication failures:
  - Ensure apiKey is present and valid; the client adds Authorization: Bearer <apiKey>.
- Endpoint issues:
  - Verify endpoint URL; default is https://api.qnaigc.com/v1.
  - Use the /models endpoint to validate connectivity and retrieve available models.
- Streaming problems:
  - Confirm server sends SSE lines starting with “data:”.
  - Check cancellation handling and network stability.
- Tool calling errors:
  - Validate function schema parameters match expected structure.
  - Inspect logs for parsing warnings during streaming tool_calls accumulation.

**Section sources**
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [QiniuAIClientFactory.cs:96-140](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L96-L140)

## Conclusion
The Qiniu AI client integrates seamlessly into the multi-provider AI architecture by implementing IAIClient and providing a robust factory for configuration and dynamic model discovery. It supports modern features such as tool calling, reasoning content, and streaming responses, while exposing capability metadata to higher-level components like ContextManager and the Web UI. Proper configuration of endpoint and apiKey ensures reliable operation, and leveraging streaming and token-aware context management improves responsiveness and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Setup Guide: Qiniu AI Credentials and Configuration
- Obtain API key from Qiniu platform console.
- Configure the following keys in the application’s AI client settings:
  - endpoint: Base URL for Qiniu AI (default: https://api.qnaigc.com/v1).
  - apiKey: Your Qiniu AI API key.
  - model: Default model name (default: deepseek-v3).
  - contextWindowTokens: Optional override for token budget (clamped to 128K).
- Save configuration and test by sending a simple chat message.

**Section sources**
- [QiniuAIClientFactory.cs:26-50](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs#L26-L50)
- [InitController.cs:382-416](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L382-L416)

### Example Usage Patterns
- Non-streaming chat:
  - Construct AIRequest with messages and optional tools; call ChatAsync and handle AIResponse.
- Streaming chat:
  - Call ChatStreamAsync and process incremental AIResponse items until IsStreamFinal is true.
- Tool calling:
  - Provide ToolDefinition list; parse assistant tool_calls and send tool results with matching IDs.

**Section sources**
- [QiniuAIClient.cs:200-249](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L200-L249)
- [QiniuAIClient.cs:251-427](file://src/SiliconLife.Common/AI/QiniuAIClient.cs#L251-L427)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)