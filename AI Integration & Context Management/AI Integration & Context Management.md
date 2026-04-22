# AI Integration & Context Management

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIRresponse.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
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
This document explains the AI integration and context management systems, focusing on the IAIClient interface architecture, factory pattern for pluggable AI backends, and the ContextManager that maintains conversational context and orchestrates tool calls. It covers data structures for messages and AI requests/responses, streaming and non-streaming flows, tool calling mechanisms, and strategies for context preservation across conversations. Practical examples demonstrate configuring clients, managing conversation context, implementing custom integrations, and optimizing context efficiency. Performance, rate limiting, and error handling are addressed to ensure robust AI interactions.

## Project Structure
The AI subsystem is split into a core abstraction layer and default implementations:
- Core abstractions define the AI client interface, factories, context management, and tooling contracts.
- Default providers implement Ollama and DashScope backends with factory support for configuration and UI metadata.
- Tools are defined via ITool and managed centrally, enabling function calling across AI responses.

```mermaid
graph TB
subgraph "Core Abstractions"
IA["IAIClient"]
IF["IAIClientFactory"]
CM["ContextManager"]
MR["Message/MessageRole"]
AR["AIRequest/AIResponse"]
TM["ToolManager"]
TD["ToolDefinition"]
TC["ToolCall"]
TR["ToolResult"]
IT["ITool"]
end
subgraph "Default Providers"
OC["OllamaClient"]
DC["DashScopeClient"]
OCF["OllamaClientFactory"]
DCF["DashScopeClientFactory"]
end
subgraph "Tools"
CT["CalendarTool"]
CHAT["ChatTool"]
end
IA --> OC
IA --> DC
IF --> OCF
IF --> DCF
CM --> IA
CM --> TM
TM --> IT
TM --> TD
TD --> AR
TC --> AR
TR --> CM
CT --> TM
CHAT --> TM
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [ToolManager.cs:23-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L51)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [CalendarTool.cs:23-42](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L42)
- [ChatTool.cs:23-37](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L37)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [ToolManager.cs:23-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L51)

## Core Components
- IAIClient: Defines the contract for chat, generation, and streaming interactions, plus model and endpoint metadata.
- IAIClientFactory: Provides creation and configuration metadata for AI clients, enabling dynamic UI forms and option lists.
- ContextManager: Central orchestration for building AI requests, handling tool loops, persisting context, and delivering outputs.
- Message and MessageRole: Role taxonomy for system, user, assistant, and tool messages.
- AIRequest/AIResponse: Typed request/response containers supporting tool calls, streaming finalization, and token accounting.
- Tooling: ToolManager, ToolDefinition, ToolCall, ToolResult, and ITool define the function calling ecosystem.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [ToolManager.cs:23-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L51)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

## Architecture Overview
The system follows a pluggable backend architecture:
- Clients implement IAIClient and encapsulate API specifics (Ollama vs DashScope).
- Factories implement IAIClientFactory to construct clients from configuration dictionaries and expose UI metadata.
- ContextManager composes AIRequest from persistent and transient context, invokes IAIClient, and coordinates tool execution loops.
- ToolManager enumerates tools and executes them upon AI requests, returning structured ToolResult consumed by ContextManager.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task<AIResponse>
+ChatStreamAsync(request, token) IAsyncEnumerable<AIResponse>
+Chat(userMessage) AIResponse
+Chat(systemPrompt,userMessage) AIResponse
+Generate(prompt) AIResponse
+Generate(systemPrompt,prompt) AIResponse
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary<string,string>
+GetConfigKeyOptions(key,config,lang) Dictionary<string,string>?
}
class ContextManager {
-IAIClient _aiClient
+HasWork bool
+ThinkOnChat() AIResponse
+ThinkOnChatStreamAsync(token) Task<AIResponse>
+ThinkOnGroupChat() AIResponse
+ThinkOnGroupChatStreamAsync(token) Task<AIResponse>
+ThinkOnTask(task) AIResponse
+ThinkOnTimer(timer) AIResponse
}
class OllamaClient
class DashScopeClient
class OllamaClientFactory
class DashScopeClientFactory
IAIClient <|.. OllamaClient
IAIClient <|.. DashScopeClient
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
ContextManager --> IAIClient : "uses"
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)

## Detailed Component Analysis

### IAIClient Interface and Factory Pattern
- IAIClient defines synchronous, asynchronous, and streaming chat APIs, plus generation variants. It exposes endpoint, default model, and streaming capability hints.
- IAIClientFactory enables dynamic construction of clients from configuration dictionaries and provides metadata for UI rendering (labels and selectable options).

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Factory as "IAIClientFactory"
participant Client as "IAIClient"
participant Backend as "AI Backend"
UI->>Factory : "CreateClient(config)"
Factory-->>UI : "IAIClient instance"
UI->>Client : "ChatAsync(AIRequest)"
Client->>Backend : "POST /chat (JSON)"
Backend-->>Client : "AIResponse"
Client-->>UI : "AIResponse"
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

### Pluggable Backends: Ollama and DashScope
- OllamaClient: Implements chat, generation, and streaming using Ollama’s native API. Handles tool calls, token usage, and model loading retries.
- DashScopeClient: Implements OpenAI-compatible chat and streaming with Bearer token auth, tool calls, reasoning content, and usage parsing.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant OC as "OllamaClient"
participant DS as "DashScopeClient"
participant TM as "ToolManager"
CM->>OC : "ChatAsync(AIRequest)"
OC-->>CM : "AIResponse (text/tool_calls)"
alt HasToolCalls
CM->>TM : "ExecuteTool(name, args)"
TM-->>CM : "ToolResult"
CM->>OC : "ChatAsync(AIRequest with Tool results)"
OC-->>CM : "AIResponse (final text)"
else PlainText
CM-->>CM : "Persist assistant message"
end
```

**Diagram sources**
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L242)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L156-L200)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

**Section sources**
- [OllamaClient.cs:124-162](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L162)
- [OllamaClient.cs:176-242](file://src/SiliconLife.Default/AI/OllamaClient.cs#L176-L242)
- [OllamaClient.cs:320-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L320-L466)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L142)
- [DashScopeClient.cs:156-200](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L156-L200)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L207-L391)

### ContextManager: Conversation and Tool Loop Orchestration
- Loads session history and pending messages, builds AIRequest with system context, tools, and prior messages.
- Executes tool calls, persists intermediate tool results, and continues until a plain-text response is produced.
- Records token usage and commits read messages on success.

```mermaid
flowchart TD
Start(["BuildRequest"]) --> AddSystem["Add soul/system/scenario context"]
AddSystem --> AddHistory["Add session history"]
AddHistory --> AddTools["Attach tool definitions"]
AddTools --> SendAI["IAIClient.Chat/ChatAsync"]
SendAI --> Success{"Success?"}
Success --> |No| Fail["Return failure"]
Success --> |Yes| HasToolCalls{"HasToolCalls?"}
HasToolCalls --> |Yes| ExecTools["ExecuteToolCalls<br/>Persist Tool results"]
ExecTools --> SendAI
HasToolCalls --> |No| PersistText["AddAssistantMessage<br/>CommitMessagesAsRead"]
PersistText --> End(["Done"])
Fail --> End
```

**Diagram sources**
- [ContextManager.cs:262-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L262-L302)
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ContextManager.cs:202-222](file://src/SiliconLife.Core/AI/ContextManager.cs#L202-L222)
- [ContextManager.cs:184-192](file://src/SiliconLife.Core/AI/ContextManager.cs#L184-L192)

**Section sources**
- [ContextManager.cs:262-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L262-L302)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ContextManager.cs:378-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L398)
- [ContextManager.cs:184-192](file://src/SiliconLife.Core/AI/ContextManager.cs#L184-L192)

### Message Data Structures and AI Request/Response
- MessageRole distinguishes system, user, assistant, and tool roles.
- AIRequest carries model, messages, and optional tool definitions.
- AIResponse carries content, optional tool calls, token usage, and streaming finalization flag.

```mermaid
classDiagram
class MessageRole {
<<enumeration>>
+System
+User
+Assistant
+Tool
}
class Message {
+Role : MessageRole
+Content : string
+Thinking : string?
+ToolCallId : string?
+ToolCalls : List<ToolCall>?
}
class AIRequest {
+Model : string
+Messages : List<Message>
+Tools : List<ToolDefinition>?
}
class AIResponse {
+Model : string
+Content : string
+Thinking : string?
+ToolCalls : List<ToolCall>?
+PromptTokens : int?
+CompletionTokens : int?
+TotalTokens : int?
+Success : bool
+ErrorMessage : string?
+IsStreamFinal : bool
+HasToolCalls : bool
}
```

**Diagram sources**
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

**Section sources**
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Tool Calling Mechanism and Execution Patterns
- ToolManager discovers and registers tools, exposes definitions for AI requests, and executes tools by name with validated parameters.
- ToolCall and ToolResult represent AI-requested tool invocations and execution outcomes, respectively.
- Tools implement ITool with parameter schemas for precise AI prompting.

```mermaid
sequenceDiagram
participant AI as "AI Client"
participant CM as "ContextManager"
participant TM as "ToolManager"
participant T as "ITool"
AI-->>CM : "AIResponse with ToolCalls"
CM->>TM : "ExecuteTool(name, args)"
TM->>T : "Execute(callerId, params)"
T-->>TM : "ToolResult"
TM-->>CM : "ToolResult"
CM-->>AI : "AIRequest with Tool results"
AI-->>CM : "Final AIResponse"
```

**Diagram sources**
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

**Section sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### Streaming and Real-Time Delivery
- ContextManager supports streaming via ChatStreamAsync, delegating to the client’s ChatStreamAsync and forwarding incremental chunks to the IM layer.
- Clients handle streaming differently: Ollama streams line-delimited JSON; DashScope streams SSE-like data blocks.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant Client as "IAIClient"
participant IM as "IM Layer"
CM->>Client : "ChatStreamAsync(AIRequest)"
loop For each chunk
Client-->>CM : "AIResponse (Content/Thinking)"
CM->>IM : "StreamChunk(Continue)"
end
Client-->>CM : "AIResponse (IsStreamFinal=true, usage)"
CM->>IM : "StreamChunk(End, usage)"
```

**Diagram sources**
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [OllamaClient.cs:320-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L320-L466)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L207-L391)

**Section sources**
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [OllamaClient.cs:320-466](file://src/SiliconLife.Default/AI/OllamaClient.cs#L320-L466)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L207-L391)

### Practical Examples

- Configure an Ollama client:
  - Use OllamaClientFactory with keys: endpoint, model, temperature, maxTokens.
  - Factory returns an OllamaClient instance and supplies localized UI metadata and model options.

- Configure a DashScope client:
  - Use DashScopeClientFactory with keys: apiKey, region, model.
  - Factory resolves regional endpoints, fetches available models dynamically, and provides localized labels.

- Manage conversation context:
  - Construct a ContextManager with a silicon being and optional session.
  - Invoke ThinkOnChat or ThinkOnChatStreamAsync to process pending messages, execute tool loops, and deliver outputs.

- Implement a custom AI integration:
  - Implement IAIClient and IAIClientFactory.
  - Map core Message/ToolCall structures to your backend’s wire format.
  - Expose configuration metadata for UI rendering.

- Optimize context efficiency:
  - Limit retained history by pruning older messages or summarizing context.
  - Use streaming to reduce perceived latency and enable early tool-call detection.
  - Persist only successful assistant messages and commit read markers to avoid reprocessing.

**Section sources**
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [OllamaClientFactory.cs:84-111](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L84-L111)
- [DashScopeClientFactory.cs:62-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L79)
- [DashScopeClientFactory.cs:118-154](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L118-L154)
- [ContextManager.cs:559-600](file://src/SiliconLife.Core/AI/ContextManager.cs#L559-L600)
- [ContextManager.cs:647-688](file://src/SiliconLife.Core/AI/ContextManager.cs#L647-L688)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Dependency Analysis
- ContextManager depends on IAIClient and ToolManager to build requests, execute tools, and persist context.
- IAIClientFactory produces IAIClient implementations tailored to backend differences.
- ToolManager depends on ITool implementations and ToolDefinition schemas.

```mermaid
graph LR
CM["ContextManager"] --> IA["IAIClient"]
CM --> TM["ToolManager"]
OCF["OllamaClientFactory"] --> OC["OllamaClient"]
DCF["DashScopeClientFactory"] --> DC["DashScopeClient"]
TM --> IT["ITool"]
TD["ToolDefinition"] --> IA
TC["ToolCall"] --> IA
```

**Diagram sources**
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [ToolManager.cs:23-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L51)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [ToolManager.cs:23-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L51)

## Performance Considerations
- Streaming reduces latency and improves responsiveness; clients signal final chunks with usage metrics.
- Retry logic for model-loading backends (e.g., Ollama) prevents premature failures.
- Token usage recording helps monitor costs and tune context length.
- Asynchronous flows minimize blocking and improve throughput.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Connection errors: Clients wrap HttpRequestException and TaskCanceledException into AIResponse failures; ContextManager attempts fallback to global config for temporary connectivity issues.
- Streaming not implemented: Clients may throw NotImplementedException; ContextManager falls back to non-streaming mode.
- Tool execution failures: ToolManager logs warnings and returns failed ToolResult; ensure tools are registered and parameters match schemas.
- Model loading: Some backends may report “model still loading”; clients retry or return null to signal caller to retry.

**Section sources**
- [OllamaClient.cs:227-241](file://src/SiliconLife.Default/AI/OllamaClient.cs#L227-L241)
- [DashScopeClient.cs:185-199](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L185-L199)
- [ContextManager.cs:428-434](file://src/SiliconLife.Core/AI/ContextManager.cs#L428-L434)
- [ContextManager.cs:503-511](file://src/SiliconLife.Core/AI/ContextManager.cs#L503-L511)
- [ToolManager.cs:184-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L201)

## Conclusion
The AI integration and context management system provides a robust, extensible framework for conversational AI with tool calling. The IAIClient abstraction and factory pattern enable seamless backend switching, while ContextManager ensures coherent conversation state and efficient tool loops. With streaming support, token auditing, and resilient error handling, the system balances performance and reliability for diverse AI backends and use cases.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Tool Implementations
- CalendarTool: Demonstrates calendar operations with rich parameter schemas and localized outputs.
- ChatTool: Enables inter-being messaging via ChatSystem and IMManager.

**Section sources**
- [CalendarTool.cs:23-42](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L42)
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [ChatTool.cs:23-37](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L37)
- [ChatTool.cs:61-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L61-L114)