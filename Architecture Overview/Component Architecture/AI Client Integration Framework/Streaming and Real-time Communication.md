# Streaming and Real-time Communication

<cite>
**Referenced Files in This Document**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [LongCatClient.cs](file://src/SiliconLife.Common/AI/LongCatClient.cs)
- [VolcengineArkClient.cs](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs)
- [HerdsmanClient.cs](file://src/SiliconLife.Common/AI/HerdsmanClient.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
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
This document explains the streaming capabilities across all AI clients in the project. It covers:
- The IAsyncEnumerable-based streaming API and how incremental responses are modeled
- Token-by-token processing patterns used by each provider
- Stream cancellation mechanisms and their integration with chat sessions
- Provider-specific streaming implementations (OpenAI-compatible SSE and Ollama’s native stream)
- Error handling strategies within streaming contexts
- Performance optimization techniques
- Practical examples for consuming streams and building real-time UI components via Server-Sent Events (SSE)

## Project Structure
Streaming spans three layers:
- Core interfaces and models that define streaming contracts
- Provider implementations that consume remote APIs and yield incremental chunks
- Application layer that bridges streaming to the web UI using SSE

```mermaid
graph TB
subgraph "Core"
IA["IAIClient<br/>ChatStreamAsync"]
AR["AIResponse<br/>IsStreamFinal, Usage"]
AC["AIRequest"]
SCM["StreamCancellationManager"]
CM["ContextManager<br/>ThinkOnChatStreamAsync"]
end
subgraph "Providers"
OLL["OllamaClient"]
DS["DashScopeClient"]
LC["LongCatClient"]
VA["VolcengineArkClient"]
HM["HerdsmanClient"]
end
subgraph "App"
WUI["WebUIProvider<br/>SendStreamChunkAsync"]
SSE["SSEHandler<br/>text/event-stream"]
CV["ChatView<br/>JS event handlers"]
end
IA --> OLL
IA --> DS
IA --> LC
IA --> VA
IA --> HM
CM --> SCM
CM --> IA
WUI --> SSE
SSE --> CV
```

**Diagram sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [OllamaClient.cs:359-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L359-L515)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)
- [VolcengineArkClient.cs:288-471](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L288-L471)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [StreamCancellationManager.cs:1-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L1-L118)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [AIResponse.cs:1-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L1-L104)
- [AIRequest.cs:1-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L1-L58)
- [StreamCancellationManager.cs:1-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L1-L118)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

## Core Components
- IAIClient.ChatStreamAsync defines a uniform streaming contract returning IAsyncEnumerable<AIResponse>. Each yielded response contains only the incremental content; the final chunk sets IsStreamFinal = true and may include usage statistics.
- AIResponse includes fields for Content, Thinking, ToolCalls, token usage counters, Success/ErrorMessage, and IsStreamFinal to signal completion.
- StreamCancellationManager provides per-channel CancellationTokenSource management so external callers can cancel active AI thinking.
- ContextManager integrates cancellation into streaming flows by creating tokens when needed and propagating them through GetResponseStreamAsync.

Key responsibilities:
- Providers implement ChatStreamAsync to parse provider-specific server-sent formats and yield AIResponse chunks.
- WebUIProvider accumulates streamed chunks and pushes accumulated content to the browser via SSE events.
- SSEHandler manages long-lived text/event-stream connections and broadcasts events to clients.

**Section sources**
- [IAIClient.cs:89-97](file://src/SiliconLife.Core/AI/IAIClient.cs#L89-L97)
- [AIResponse.cs:67-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L67-L77)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)

## Architecture Overview
The streaming pipeline connects providers to the UI:

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CM as "ContextManager"
participant SCM as "StreamCancellationManager"
participant Client as "IAIClient (Provider)"
participant Net as "HTTP Stream"
participant WUI as "WebUIProvider"
participant SSE as "SSEHandler"
participant UI as "Browser (ChatView)"
Caller->>CM : Start streaming request
alt No explicit token provided
CM->>SCM : CreateToken(channelId)
SCM-->>CM : CancellationToken
end
CM->>Client : ChatStreamAsync(request, token)
Client->>Net : Open HTTP stream (SSE or line-delimited)
loop For each chunk
Net-->>Client : JSON delta
Client-->>CM : AIResponse (Content/Thinking/ToolCalls)
CM-->>WUI : Emit stream chunk
WUI->>SSE : SendToChannel("streaming", accumulated)
SSE-->>UI : event : streaming {content, isFinal}
end
Note over Client,UI : Final chunk has IsStreamFinal=true
UI->>UI : Update UI incrementally
```

**Diagram sources**
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)
- [IAIClient.cs:89-97](file://src/SiliconLife.Core/AI/IAIClient.cs#L89-L97)
- [OllamaClient.cs:359-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L359-L515)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)
- [VolcengineArkClient.cs:288-471](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L288-L471)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

## Detailed Component Analysis

### Streaming Contract and Data Model
- IAIClient.ChatStreamAsync returns an async enumerable of AIResponse where each item represents a new token or small delta. The last item sets IsStreamFinal = true and may carry usage stats.
- AIResponse exposes Content, Thinking, ToolCalls, token counts, and error state. HasToolCalls simplifies tool-call detection.

Practical implications:
- Consumers should treat non-final chunks as append-only updates.
- On IsStreamFinal, consumers should finalize rendering and persist usage metrics.

**Section sources**
- [IAIClient.cs:89-97](file://src/SiliconLife.Core/AI/IAIClient.cs#L89-L97)
- [AIResponse.cs:67-77](file://src/SiliconLife.Core/AI/AIResponse.cs#L67-L77)

### OllamaClient Streaming
- Uses Ollama’s /api/chat endpoint with Stream = true.
- Reads line-delimited JSON objects until Done = true.
- Emits AIResponse for each message delta; final chunk aggregates usage and any accumulated tool_calls.

Error handling:
- Connection errors return a failed AIResponse chunk.
- Cancellation yields break without emitting final chunk.

```mermaid
flowchart TD
Start(["Start ChatStreamAsync"]) --> BuildReq["Build OllamaRequest(Stream=true)"]
BuildReq --> Post["POST /api/chat"]
Post --> ReadLoop{"ReadLineAsync"}
ReadLoop --> |Empty| ReadLoop
ReadLoop --> |Parse OK| Delta["Create AIResponse(delta)"]
Delta --> Yield["yield AIResponse"]
Yield --> ReadLoop
ReadLoop --> |Done=true| Final["Create final AIResponse(usage, tool_calls)"]
Final --> End(["End"])
ReadLoop --> |Error| ErrResp["yield Failed AIResponse"]
ErrResp --> End
ReadLoop --> |Cancelled| Cancel["yield break"]
Cancel --> End
```

**Diagram sources**
- [OllamaClient.cs:359-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L359-L515)

**Section sources**
- [OllamaClient.cs:359-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L359-L515)

### DashScopeClient Streaming
- Uses OpenAI-compatible SSE format with data lines and optional [DONE].
- Accumulates tool_calls across chunks by index; parses reasoning_content as Thinking.
- Extracts usage from the final chunk if present.

Rate limiting:
- Non-streaming path implements two-layer rate control; streaming path focuses on robust parsing and cancellation.

**Section sources**
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)

### LongCatClient Streaming
- Follows OpenAI-compatible SSE pattern similar to DashScope.
- Supports reasoning_content and incremental tool_calls accumulation.
- Sets IsStreamFinal on finish_reason presence and attaches usage.

**Section sources**
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)

### VolcengineArkClient Streaming
- Implements OpenAI-compatible SSE streaming with identical chunk semantics.
- Handles both "data: ..." and "data:..." prefixes.
- Aggregates tool_calls and emits final chunk with usage.

**Section sources**
- [VolcengineArkClient.cs:288-471](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L288-L471)

### HerdsmanClient Streaming
- Also follows OpenAI-compatible SSE streaming.
- Robustly handles missing fields and malformed chunks.
- Produces final chunk with usage and assembled tool_calls.

**Section sources**
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)

### Stream Cancellation Integration
- StreamCancellationManager maintains per-channel CancellationTokenSource instances.
- ContextManager creates a token when no explicit token is provided and passes it into the streaming flow.
- Providers check cancellation and stop yielding when requested.

```mermaid
classDiagram
class StreamCancellationManager {
+CreateToken(channelId) CancellationToken
+CancelStream(channelId) bool
+CompleteStream(channelId) void
+HasActiveStream(channelId) bool
+CancelAll() void
}
class ContextManager {
+ThinkOnChatStreamAsync(...)
}
class IAIClient {
<<interface>>
+ChatStreamAsync(request, token) IAsyncEnumerable~AIResponse~
}
ContextManager --> StreamCancellationManager : "creates token"
ContextManager --> IAIClient : "passes token"
```

**Diagram sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)
- [IAIClient.cs:89-97](file://src/SiliconLife.Core/AI/IAIClient.cs#L89-L97)

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)

### Web UI Streaming via SSE
- WebUIProvider.SendStreamChunkAsync accumulates content/thinking per channel and sends accumulated snapshots over SSE.
- SSEHandler manages persistent text/event-stream connections, heartbeat, and broadcasting to users/channels/all.
- Browser-side ChatView registers event listeners for history and message/streaming events and updates the DOM incrementally.

```mermaid
sequenceDiagram
participant Provider as "IAIClient"
participant WUI as "WebUIProvider"
participant SSE as "SSEHandler"
participant UI as "ChatView (JS)"
Provider-->>WUI : StreamChunk(content, thinking, isFinal)
WUI->>WUI : Accumulate per channel
WUI->>SSE : SendToChannel("streaming", {content, thinking, isFinal})
SSE-->>UI : event : streaming {payload}
UI->>UI : Append text, update thinking, handle final
```

**Diagram sources**
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

**Section sources**
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

## Dependency Analysis
- All provider classes implement IAIClient and thus expose ChatStreamAsync.
- Providers depend on HttpClient and System.Text.Json for streaming reads.
- WebUIProvider depends on SSEHandler and IIMProvider.StreamChunkReceived to bridge streaming to the UI.
- ContextManager depends on StreamCancellationManager to inject cancellation into provider calls.

```mermaid
graph LR
IA["IAIClient"] --> OLL["OllamaClient"]
IA --> DS["DashScopeClient"]
IA --> LC["LongCatClient"]
IA --> VA["VolcengineArkClient"]
IA --> HM["HerdsmanClient"]
CM["ContextManager"] --> SCM["StreamCancellationManager"]
WUI["WebUIProvider"] --> SSE["SSEHandler"]
SSE --> UI["ChatView"]
```

**Diagram sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [OllamaClient.cs:124-180](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L180)
- [DashScopeClient.cs:97-147](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L147)
- [LongCatClient.cs:80-131](file://src/SiliconLife.Common/AI/LongCatClient.cs#L80-L131)
- [VolcengineArkClient.cs:93-143](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L93-L143)
- [HerdsmanClient.cs:80-122](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L80-L122)
- [ContextManager.cs:1488-1515](file://src/SiliconLife.Core/AI/ContextManager.cs#L1488-L1515)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [WebUIProvider.cs:45-80](file://src/SiliconLife.App/IM/WebUIProvider.cs#L45-L80)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)

**Section sources**
- [IAIClient.cs:1-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L159)
- [WebUIProvider.cs:45-80](file://src/SiliconLife.App/IM/WebUIProvider.cs#L45-L80)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)

## Performance Considerations
- Use HttpCompletionOption.ResponseHeadersRead for SSE requests to avoid buffering entire responses.
- Parse JSON lazily using JsonElement and clone only what is needed to reduce allocations.
- Avoid excessive string concatenation; accumulate arguments for tool_calls using StringBuilder.
- Debounce UI updates if necessary to prevent layout thrashing on high-frequency token delivery.
- Reuse JsonSerializerOptions across requests to minimize overhead.
- Implement backoff and retry for transient network errors in non-streaming paths; ensure streaming paths respect cancellation promptly.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Stream never completes:
  - Verify provider returns a final chunk with IsStreamFinal = true or a termination marker ([DONE]/Done).
  - Check for early breaks due to cancellation or malformed lines being skipped.
- Missing usage stats:
  - Some providers only include usage in the final chunk; ensure your consumer reads the final AIResponse.
- Tool calls not assembled:
  - Ensure you accumulate tool_calls by index across chunks and deserialize arguments at the end.
- SSE not reaching UI:
  - Confirm SSEHandler is sending events to the correct channelId and that the client registered event listeners for "streaming".
- Cancellation not effective:
  - Ensure StreamCancellationManager created a token for the channel and that the token is passed down to ChatStreamAsync.

**Section sources**
- [OllamaClient.cs:359-515](file://src/SiliconLife.Common/AI/OllamaClient.cs#L359-L515)
- [DashScopeClient.cs:297-481](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L297-L481)
- [LongCatClient.cs:246-422](file://src/SiliconLife.Common/AI/LongCatClient.cs#L246-L422)
- [VolcengineArkClient.cs:288-471](file://src/SiliconLife.Common/AI/VolcengineArkClient.cs#L288-L471)
- [HerdsmanClient.cs:201-377](file://src/SiliconLife.Common/AI/HerdsmanClient.cs#L201-L377)
- [WebUIProvider.cs:231-289](file://src/SiliconLife.App/IM/WebUIProvider.cs#L231-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

## Conclusion
The project provides a consistent streaming interface across multiple AI providers using IAsyncEnumerable<AIResponse>. Providers implement provider-specific SSE or line-delimited protocols while exposing a unified model with incremental content, thinking, tool calls, and usage. Stream cancellation is integrated at the session level, and the application layer delivers real-time updates to the browser via SSE. Following the patterns outlined here ensures reliable, responsive, and maintainable real-time AI experiences.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Consuming Streaming Responses (Conceptual Example)
- Iterate over ChatStreamAsync(request, cancellationToken).
- For each AIResponse:
  - If !IsStreamFinal: append Content and Thinking to the current view.
  - If IsStreamFinal: finalize view, persist usage, and dispose resources.
- Handle errors by checking Success and ErrorMessage on returned chunks.

[No sources needed since this section doesn't analyze specific files]

### Building Real-time UI Components (Conceptual Example)
- Connect to SSE endpoint and register listeners for "history" and "streaming".
- On "history": render initial messages.
- On "streaming": update the latest assistant message with accumulated content and thinking; mark completion when isFinal is true.

**Section sources**
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1275-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1275-L1284)