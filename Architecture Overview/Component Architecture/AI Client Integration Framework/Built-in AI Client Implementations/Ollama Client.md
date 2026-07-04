# Ollama Client

<cite>
**Referenced Files in This Document**
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [HelpLocalizationEnUS.cs](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs)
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
This document provides comprehensive documentation for the Ollama client implementation within the project. It covers local model deployment, endpoint configuration, authentication setup, and model management. It also explains streaming versus non-streaming modes, tool calling capabilities, context window management, vision support detection, performance tuning options, and troubleshooting common connection issues. Examples of different model configurations and their supported features are included to help you get started quickly.

## Project Structure
The Ollama client is implemented as a standalone AI client that integrates with the system’s generic AI interface. The key files include:
- OllamaClient: Implements chat, streaming, generation, tool calling, and capability detection.
- OllamaClientFactory: Creates clients from configuration dictionaries and provides UI metadata and dynamic model listing.
- IAIClient, AIRequest, AIResponse: Core interfaces and data models used by all AI clients.
- Help documentation: Provides installation, setup, and usage instructions for running Ollama locally and integrating it into the application.

```mermaid
graph TB
subgraph "Common AI Layer"
OC["OllamaClient"]
OCF["OllamaClientFactory"]
end
subgraph "Core Interfaces"
IAC["IAIClient"]
AReq["AIRequest"]
ARsp["AIResponse"]
end
subgraph "Help Docs"
HELP["HelpLocalizationEnUS.cs"]
end
OC --> IAC
OCF --> OC
OC --> AReq
OC --> ARsp
HELP --> OC
```

**Diagram sources**
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClientFactory.cs:24-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L52)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [HelpLocalizationEnUS.cs:1896-1914](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1896-L1914)

**Section sources**
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClientFactory.cs:24-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L24-L52)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)
- [HelpLocalizationEnUS.cs:1896-1914](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1896-L1914)

## Core Components
- OllamaClient: Implements IAIClient for Ollama’s native API. Supports both streaming and non-streaming chat, function/tool calling, and generation endpoints. Detects context window sizes and vision support based on model names.
- OllamaClientFactory: Builds OllamaClient instances from configuration dictionaries, provides localized configuration labels, and can fetch available models via Ollama’s /api/tags endpoint.
- IAIClient: Defines the contract for AI clients including streaming mode, tool call support, context window tokens, vision/audio support, and chat/generate methods.
- AIRequest/AIResponse: Standard request/response structures used across AI clients.

Key behaviors:
- Streaming vs Non-streaming: Both supported; streaming preferred.
- Tool Calling: Supported via Ollama tools API; responses include tool_calls when applicable.
- Context Window Management: Auto-detected per model family with user override clamped to a maximum.
- Vision Support Detection: Based on known multimodal model name patterns.

**Section sources**
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClient.cs:619-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L708)
- [OllamaClientFactory.cs:31-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L52)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

## Architecture Overview
The Ollama client integrates with the application through the IAIClient interface. The factory constructs clients using configuration values (endpoint, model, optional context window). Requests are serialized to Ollama’s native JSON format and sent over HTTP to the local Ollama service. Responses are parsed back into AIResponse objects, supporting both single-shot and streaming flows.

```mermaid
sequenceDiagram
participant App as "Application"
participant Factory as "OllamaClientFactory"
participant Client as "OllamaClient"
participant Ollama as "Ollama Service"
App->>Factory : CreateClient(config)
Factory-->>App : IAIClient (OllamaClient)
App->>Client : ChatAsync(AIRequest)
Client->>Ollama : POST /api/chat (JSON)
Ollama-->>Client : OllamaResponse (non-stream)
Client-->>App : AIResponse
App->>Client : ChatStreamAsync(AIRequest)
Client->>Ollama : POST /api/chat (stream=true)
loop Stream chunks
Ollama-->>Client : OllamaResponse chunk
Client-->>App : AIResponse chunk (IsStreamFinal=false)
end
Ollama-->>Client : Done chunk
Client-->>App : AIResponse final (IsStreamFinal=true)
```

**Diagram sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClientFactory.cs:31-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L52)

## Detailed Component Analysis

### OllamaClient
Responsibilities:
- Endpoint and default model management.
- Streaming and non-streaming chat requests.
- Tool calling mapping and parsing.
- Generation endpoint support (/api/generate).
- Capability detection: streaming mode, tool calls, context window, vision support.

Key implementation highlights:
- Streaming mode: null indicates both supported, with streaming preferred.
- Tool calls: Tools are mapped to OllamaTool definitions; responses include tool_calls when present.
- Context window: Auto-detected per model family; user-configured value overrides and is clamped to MaxContextWindowTokens.
- Vision support: Determined by model name patterns (e.g., llava, minicpm-v, llama3.2-vision, qwen2-vl/qwen2.5-vl, phi3-vision, etc.).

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
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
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
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
-GetContextWindowForModel(modelName) int?
-GetSupportsVisionForModel(modelName) bool?
-MapMessages(messages) OllamaMessage[]
-SendAndParseAsync(content) Task~AIResponse?~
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
+HasToolCalls bool
}
OllamaClient ..|> IAIClient
OllamaClient --> AIRequest : "uses"
OllamaClient --> AIResponse : "returns"
```

**Diagram sources**
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClient.cs:619-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L708)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

**Section sources**
- [OllamaClient.cs:124-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L205)
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)
- [OllamaClient.cs:619-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L708)
- [IAIClient.cs:19-158](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L158)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

### OllamaClientFactory
Responsibilities:
- Construct OllamaClient from configuration dictionary.
- Provide localized configuration keys metadata.
- Fetch available models from Ollama’s /api/tags endpoint for dropdown selection.

Configuration keys:
- endpoint: Ollama service URL (default http://localhost:11434).
- model: Default model name (default llama3.2).
- contextWindowTokens: Optional override clamped to MaxContextWindowTokens.

```mermaid
flowchart TD
Start(["CreateClient(config)"]) --> ReadEndpoint["Read 'endpoint'"]
ReadEndpoint --> ReadModel["Read 'model'"]
ReadModel --> ReadCtx["Read 'contextWindowTokens' if present"]
ReadCtx --> Clamp["Clamp to MaxContextWindowTokens"]
Clamp --> NewClient["new OllamaClient(endpoint, model, ctx)"]
NewClient --> Return(["Return IAIClient"])
```

**Diagram sources**
- [OllamaClientFactory.cs:31-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L52)
- [OllamaClient.cs:189-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L189-L205)

**Section sources**
- [OllamaClientFactory.cs:31-52](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L31-L52)
- [OllamaClientFactory.cs:96-123](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L96-L123)
- [OllamaClientFactory.cs:128-169](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L128-L169)

### Streaming vs Non-streaming Modes
- Non-streaming: ChatAsync sends a single request and returns a complete response.
- Streaming: ChatStreamAsync yields incremental chunks until a final chunk with IsStreamFinal = true.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Client as "OllamaClient"
participant Ollama as "Ollama Service"
Caller->>Client : ChatStreamAsync(request)
Client->>Ollama : POST /api/chat (stream=true)
loop For each line
Ollama-->>Client : OllamaResponse chunk
alt Has message content or thinking
Client-->>Caller : AIResponse chunk (IsStreamFinal=false)
end
alt Done flag set
Client-->>Caller : AIResponse final (IsStreamFinal=true)
break
end
end
```

**Diagram sources**
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

**Section sources**
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

### Tool Calling Capabilities
- Request: Tools are mapped to OllamaTool definitions with function name, description, and parameters.
- Response: If the model responds with tool_calls, they are parsed into ToolCall objects and attached to AIResponse.

```mermaid
flowchart TD
Start(["Build OllamaRequest"]) --> AddTools{"Tools provided?"}
AddTools --> |Yes| MapTools["Map to OllamaTool list"]
AddTools --> |No| SkipTools["Skip tools"]
MapTools --> Serialize["Serialize JSON"]
SkipTools --> Serialize
Serialize --> Send["POST /api/chat"]
Send --> ParseResp["Parse OllamaResponse"]
ParseResp --> HasToolCalls{"Message.ToolCalls present?"}
HasToolCalls --> |Yes| Attach["Attach ToolCalls to AIResponse"]
HasToolCalls --> |No| PlainText["Plain text response"]
Attach --> End(["Return AIResponse"])
PlainText --> End
```

**Diagram sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

**Section sources**
- [OllamaClient.cs:219-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L219-L285)
- [OllamaClient.cs:363-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L363-L515)

### Context Window Management
- Auto-detection: Known model families map to typical context windows (e.g., Llama 3.x up to 128K, Qwen 2.5 up to 128K, Mistral/Mixtral 32K, Gemma 8K, Phi 3 medium 128K, etc.).
- Override: User-provided contextWindowTokens overrides auto-detection and is clamped to MaxContextWindowTokens (256K).
- Unknown models: Returns null; higher-level components fall back to conservative defaults.

```mermaid
flowchart TD
Start(["ContextWindowTokens getter"]) --> HasOverride{"User override set?"}
HasOverride --> |Yes| UseOverride["Use clamped override"]
HasOverride --> |No| Detect["Detect by model name mapping"]
Detect --> Known{"Known model family?"}
Known --> |Yes| MapValue["Return mapped tokens"]
Known --> |No| NullFallback["Return null (fallback)"]
UseOverride --> End(["Return int?"])
MapValue --> End
NullFallback --> End
```

**Diagram sources**
- [OllamaClient.cs:169-170](file://src/SiliconLife.Common/AI/OllamaClient.cs#L169-L170)
- [OllamaClient.cs:619-672](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L672)

**Section sources**
- [OllamaClient.cs:169-170](file://src/SiliconLife.Common/AI/OllamaClient.cs#L169-L170)
- [OllamaClient.cs:619-672](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L672)

### Vision Support Detection
- Vision-capable models are identified by name patterns (e.g., llava, minicpm-v, llama3.2-vision, qwen2-vl/qwen2.5-vl, phi3-vision, gemma3, moondream, bakllava).
- Text-only models are explicitly marked false for known families.
- Unknown models return null (conservative assumption).

```mermaid
flowchart TD
Start(["SupportsVision getter"]) --> CheckName["Check model name patterns"]
CheckName --> VisionModels{"Matches vision pattern?"}
VisionModels --> |Yes| True["Return true"]
VisionModels --> |No| TextOnly{"Matches text-only pattern?"}
TextOnly --> |Yes| False["Return false"]
TextOnly --> |No| Null["Return null (unknown)"]
```

**Diagram sources**
- [OllamaClient.cs:175-176](file://src/SiliconLife.Common/AI/OllamaClient.cs#L175-L176)
- [OllamaClient.cs:677-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L677-L708)

**Section sources**
- [OllamaClient.cs:175-176](file://src/SiliconLife.Common/AI/OllamaClient.cs#L175-L176)
- [OllamaClient.cs:677-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L677-L708)

## Dependency Analysis
The Ollama client depends on:
- HttpClient for HTTP communication with Ollama’s /api/chat and /api/generate endpoints.
- System.Text.Json for serialization/deserialization.
- Logging infrastructure for diagnostics.
- Core AI interfaces and models (IAIClient, AIRequest, AIResponse).

```mermaid
graph TB
OC["OllamaClient"] --> HTTP["HttpClient"]
OC --> JSON["System.Text.Json"]
OC --> LOG["LogManager Instance"]
OC --> CORE_IF["IAIClient"]
OC --> CORE_REQ["AIRequest"]
OC --> CORE_RSP["AIResponse"]
```

**Diagram sources**
- [OllamaClient.cs:126-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L126-L205)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

**Section sources**
- [OllamaClient.cs:126-205](file://src/SiliconLife.Common/AI/OllamaClient.cs#L126-L205)
- [IAIClient.cs:19-73](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L73)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L77)

## Performance Considerations
- Streaming preferred: Use ChatStreamAsync for lower latency and better UX.
- Context window sizing: Choose appropriate models and optionally override contextWindowTokens to balance memory and throughput.
- Model size vs hardware: Smaller models run faster and consume less memory; larger models may cause lag and increased CPU/GPU usage.
- Timeout settings: The client sets a generous timeout for long-running generations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Connection errors: Ensure Ollama is running and accessible at the configured endpoint. Verify port availability and firewall settings.
- Model still loading: The client retries once when done_reason indicates load; ensure the model is preloaded or allow time for first-load.
- Slow downloads: Large model files require stable network connections; resume interrupted pulls by re-running the pull command.
- Port conflicts: If Ollama fails to start, check whether port 11434 is occupied.

Operational commands:
- Install Ollama on Windows/macOS/Linux.
- Start Ollama service.
- Pull models (e.g., ollama pull <model>).
- List downloaded models (ollama list).
- Remove models (ollama rm <model>).

Configuration steps in the application:
- Select AI Client Type as OllamaClient.
- Set endpoint (default http://localhost:11434) and model name.
- Save configuration and test via the chat page.

**Section sources**
- [HelpLocalizationEnUS.cs:1896-1914](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1896-L1914)
- [HelpLocalizationEnUS.cs:1916-1986](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1916-L1986)
- [OllamaClient.cs:259-285](file://src/SiliconLife.Common/AI/OllamaClient.cs#L259-L285)

## Conclusion
The Ollama client provides a robust integration with local Ollama services, supporting both streaming and non-streaming interactions, tool calling, and capability detection for context windows and vision. With straightforward configuration and helpful factory utilities, users can deploy and manage local models effectively while leveraging performance tuning and troubleshooting guidance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Setup Instructions for Running Ollama Locally
- Download and install Ollama for your platform.
- Start the Ollama service.
- Pull desired models using the CLI.
- Configure the application to use OllamaClient with endpoint and model settings.

**Section sources**
- [HelpLocalizationEnUS.cs:1896-1914](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1896-L1914)
- [HelpLocalizationEnUS.cs:1916-1986](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1916-L1986)

### Model Pulling Commands
- List models: ollama list
- Pull a model: ollama pull <model-name>
- Remove a model: ollama rm <model-name>

**Section sources**
- [HelpLocalizationEnUS.cs:1882-1894](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L1882-L1894)

### Example Model Configurations and Supported Features
- llama3.2: Non-vision, supports tool calls, context window ~128K.
- llama3.2-vision: Vision-enabled, supports tool calls, context window ~128K.
- qwen2.5: Non-vision, supports tool calls, context window ~128K.
- qwen2.5-vl: Vision-enabled, supports tool calls, context window ~128K.
- mistral/mixtral: Non-vision, supports tool calls, context window ~32K.
- phi3-vision: Vision-enabled, supports tool calls, context window ~128K.

Note: These mappings reflect the client’s internal heuristics for context window and vision support detection.

**Section sources**
- [OllamaClient.cs:619-708](file://src/SiliconLife.Common/AI/OllamaClient.cs#L619-L708)