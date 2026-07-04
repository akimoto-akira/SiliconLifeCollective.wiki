# Context Management System

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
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
This document explains the Context Management System centered around ContextManager and Message model architecture. It covers conversation history management, message queuing, context trimming strategies, role-based messaging (system, user, assistant, tool), token budget management, sliding windows, and memory optimization techniques. Concrete examples illustrate how context is built, filtered, and optimized for long conversations while respecting provider capabilities.

## Project Structure
The system lives primarily under SiliconLife.Core:
- AI layer: ContextManager orchestrates building requests, managing conversation history, tool call loops, streaming, and token usage auditing.
- Chat layer: ChatMessage and SessionBase provide persistent, per-session message storage and read/unread semantics.
- Client interface: IAIClient abstracts provider-specific behavior including context window size, vision/audio support, and streaming mode.
- Request/response models: AIRequest and AIResponse encapsulate chat payloads and results.

```mermaid
graph TB
subgraph "AI Layer"
CM["ContextManager"]
MR["MessageRole enum"]
REQ["AIRequest"]
RES["AIResponse"]
IAC["IAIClient"]
end
subgraph "Chat Layer"
CMsg["ChatMessage"]
Sess["SessionBase"]
end
CM --> IAC
CM --> REQ
CM --> RES
CM --> CMsg
CM --> Sess
REQ --> CMsg
RES --> MR
CMsg --> MR
```

**Diagram sources**
- [ContextManager.cs:1-120](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L120)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ChatMessage.cs:31-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L167)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [IAIClient.cs:19-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L159)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)

**Section sources**
- [ContextManager.cs:1-120](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L120)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ChatMessage.cs:31-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L167)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [IAIClient.cs:19-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L159)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)

## Core Components
- ContextManager: Orchestrates context assembly, token budgeting, sliding windows, tool call loop, streaming, and persistence.
- Message and MessageRole: Role-based messaging types used across request/response and chat messages.
- ChatMessage: Persistent message with metadata (role, thinking, tool calls JSON, tokens, image/audio fields).
- SessionBase: Abstract session providing message CRUD and unread tracking.
- IAIClient: Provider abstraction exposing capabilities like ContextWindowTokens, SupportsVision, SupportsAudio, StreamingMode, SupportsToolCalls.
- AIRequest/AIResponse: Standardized chat payload and result structures.

Key responsibilities:
- Build layered prompts (system core, scenario, knowledge, memory, project info).
- Apply token-budget-based trimming when provider context window is known; otherwise use legacy fixed-window fallback.
- Maintain a sliding window of recent messages to preserve recency.
- Manage tool call loops by persisting intermediate rounds and continuing on next tick.
- Stream incremental responses and deliver them via IM.
- Record token usage for audit.

**Section sources**
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)
- [Message.cs:19-118](file://src/SiliconLife.Core/AI/Message.cs#L19-L118)
- [ChatMessage.cs:31-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L167)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [IAIClient.cs:19-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L159)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)

## Architecture Overview
ContextManager composes an AIRequest from multiple layers and trims it according to provider capabilities. It then invokes IAIClient and handles tool call loops, streaming, and persistence.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CM as "ContextManager"
participant Sess as "SessionBase"
participant ChatSys as "ChatSystem"
participant ToolMgr as "ToolManager"
participant AIC as "IAIClient"
Caller->>CM : GetResponse(scenarioContext, task, scenario, projectId)
CM->>Sess : GetMessages(MaxContextMessages)
Sess-->>CM : Recent messages
CM->>CM : BuildRequest(...)
CM->>AIC : Chat(AIRequest)
AIC-->>CM : AIResponse
alt HasToolCalls
CM->>ToolMgr : ExecuteToolCalls(toolCalls, projectId)
ToolMgr-->>CM : ToolResult[]
CM->>ChatSys : AddMessage(assistant + tool results)
CM-->>Caller : AIResponse (tool_calls)
else Text response
CM->>ChatSys : AddMessage(assistant)
CM-->>Caller : AIResponse (content)
end
```

**Diagram sources**
- [ContextManager.cs:1092-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1092-L1132)
- [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057)
- [ContextManager.cs:329-362](file://src/SiliconLife.Core/AI/ContextManager.cs#L329-L362)
- [ContextManager.cs:216-234](file://src/SiliconLife.Core/AI/ContextManager.cs#L216-L234)

## Detailed Component Analysis

### ContextManager: Conversation History and Sliding Windows
- Loads recent history using a fixed window (MaxContextMessages) when provider context window is unknown.
- When ContextWindowTokens is available, uses token-budget-based trimming to fit within the model’s capacity.
- Maintains _messages in chronological order and selects the most recent messages that fit into the remaining budget.
- Tracks _contextMessageIds to avoid reprocessing already-loaded messages and to coordinate unread detection.

```mermaid
flowchart TD
Start(["BuildRequest"]) --> DetectBudget["Detect ContextWindowTokens"]
DetectBudget --> |Available| TokenBudget["Compute input/output budgets"]
DetectBudget --> |Not Available| Legacy["Legacy path: add all messages"]
TokenBudget --> AddSystem["Add SystemCore (always preserved)"]
AddSystem --> AddScenario["Add ScenarioContext (always preserved)"]
AddScenario --> AddKnowledge["Add KnowledgeContext (drop if over budget)"]
AddKnowledge --> AddMemory["Add MemoryContext (truncate/drop if over budget)"]
AddMemory --> AddProjectInfo["Add ProjectInfoContext (drop if over budget)"]
AddProjectInfo --> AddMessages["AddMessagesWithinBudget (newest-first)"]
AddMessages --> AddTools["Attach ToolDefinitions if supported"]
AddTools --> End(["Return AIRequest"])
Legacy --> AddAllMessages["Add all messages (legacy)"]
AddAllMessages --> AddToolsLegacy["Attach ToolDefinitions if supported"]
AddToolsLegacy --> End
```

**Diagram sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)

**Section sources**
- [ContextManager.cs:216-234](file://src/SiliconLife.Core/AI/ContextManager.cs#L216-L234)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)

### Token Budget Management and Trimming Strategy
- Reserves a percentage of the context window for output (OutputReservationRatio).
- Estimates tokens for system messages, tool definitions, memory/knowledge/project contexts, and conversation messages.
- Applies priority-based inclusion:
  1) SystemCore (always)
  2) ScenarioContext (always)
  3) ToolDefinitions (when supported)
  4) RecentMessages (sliding window)
  5) MemoryContext (truncate or drop)
  6) KnowledgeContext (drop)
  7) ProjectInfoContext (drop)
- Uses character-to-token approximation (CharsPerToken) when no tokenizer is available.

```mermaid
flowchart TD
BStart(["InputBudget = Total - OutputReserve"]) --> SysTok["Estimate SystemCore tokens"]
SysTok --> ToolsTok["Estimate ToolDefinition tokens"]
ToolsTok --> Remaining["Remaining = InputBudget - SysTok - ToolsTok"]
Remaining --> ProjCheck{"ProjectInfo fits?"}
ProjCheck --> |Yes| AddProj["Add ProjectInfo"]
ProjCheck --> |No| SkipProj["Skip ProjectInfo"]
AddProj --> KCheck{"Knowledge fits?"}
SkipProj --> KCheck
KCheck --> |Yes| AddK["Add Knowledge"]
KCheck --> |No| SkipK["Skip Knowledge"]
AddK --> MCheck{"Memory fits?"}
SkipK --> MCheck
MCheck --> |Yes| AddM["Add Memory"]
MCheck --> |No| TruncM["Truncate Memory to budget"]
TruncM --> MsgBudget["AddMessagesWithinBudget"]
AddM --> MsgBudget
MsgBudget --> End(["Finalize AIRequest"])
```

**Diagram sources**
- [ContextManager.cs:466-595](file://src/SiliconLife.Core/AI/ContextManager.cs#L466-L595)
- [ContextManager.cs:768-801](file://src/SiliconLife.Core/AI/ContextManager.cs#L768-L801)

**Section sources**
- [ContextManager.cs:466-595](file://src/SiliconLife.Core/AI/ContextManager.cs#L466-L595)
- [ContextManager.cs:768-801](file://src/SiliconLife.Core/AI/ContextManager.cs#L768-L801)

### Message Model and Role-Based Messaging
- MessageRole defines roles: System, User, Assistant, Tool.
- ChatMessage carries content, role, thinking, tool call references, multimodal fields, and token counts.
- Message class provides helper constructors for system/tool-result/assistant-with-tool-calls patterns.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
}
class ChatMessage {
+Guid Id
+Guid SenderId
+Guid ChannelId
+string Content
+DateTime Timestamp
+MessageType Type
+Guid[] ReadBy
+Guid[] MentionedIds
+MessageRole Role
+string ToolCallId
+string ToolCallsJson
+string Thinking
+string ImageUrl
+string ImageData
+int PromptTokens
+int CompletionTokens
+int TotalTokens
}
class MessageRole {
<<enumeration>>
System
User
Assistant
Tool
}
ChatMessage --> MessageRole : "uses"
Message --> MessageRole : "uses"
```

**Diagram sources**
- [Message.cs:19-118](file://src/SiliconLife.Core/AI/Message.cs#L19-L118)
- [ChatMessage.cs:31-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L167)

**Section sources**
- [Message.cs:19-118](file://src/SiliconLife.Core/AI/Message.cs#L19-L118)
- [ChatMessage.cs:31-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L167)

### Message Queuing and Unread Handling
- FetchUnreadMessages retrieves pending messages for the current being, filters by channel/session, deduplicates against _contextMessageIds, and queues IDs for later marking as read.
- CommitMessagesAsRead persists read status after successful processing, ensuring failed messages remain unread for retry.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant CS as "ChatSystem"
participant Sess as "SessionBase"
CM->>CS : GetPendingMessages(beingId)
CS-->>CM : Pending messages
CM->>CM : Filter by session and deduplicate
CM->>CM : Track _pendingMarkAsReadIds
Note over CM : After successful AI response
CM->>Sess : MarkMessagesAsRead(ids, beingId)
```

**Diagram sources**
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)
- [SessionBase.cs:83-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L83-L98)

**Section sources**
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)
- [SessionBase.cs:83-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L83-L98)

### Tool Call Loop and Persistence
- If AI returns tool_calls, ContextManager persists the assistant message and tool results to ChatSystem (or timer/task cycle), then yields control so the next tick continues with full context.
- For non-chat scenarios (timer/task/project think), tool call rounds are appended to the current cycle and persisted accordingly.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant TM as "ToolManager"
participant CS as "ChatSystem"
CM->>TM : ExecuteToolCalls(toolCalls, projectId)
TM-->>CM : ToolResult[]
CM->>CS : AddMessage(assistant with tool_calls)
loop For each tool result
CM->>CS : AddMessage(tool result)
end
CM-->>CM : Persist and continue on next tick
```

**Diagram sources**
- [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057)
- [ContextManager.cs:2740-2781](file://src/SiliconLife.Core/AI/ContextManager.cs#L2740-L2781)

**Section sources**
- [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057)
- [ContextManager.cs:2740-2781](file://src/SiliconLife.Core/AI/ContextManager.cs#L2740-L2781)

### Streaming and Real-Time Delivery
- GetResponseStreamAsync streams incremental chunks, forwards them via IM, and assembles final response.
- Integrates cancellation through StreamCancellationManager for graceful stop handling.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AIC as "IAIClient"
participant IM as "IMManager"
CM->>AIC : ChatStreamAsync(request)
loop Each chunk
AIC-->>CM : AIResponse (partial)
CM->>IM : SendStreamChunkAsync(chunk)
end
CM-->>CM : Assemble final response
CM->>IM : Final stream end event
```

**Diagram sources**
- [ContextManager.cs:1199-1325](file://src/SiliconLife.Core/AI/ContextManager.cs#L1199-L1325)

**Section sources**
- [ContextManager.cs:1199-1325](file://src/SiliconLife.Core/AI/ContextManager.cs#L1199-L1325)

### Multimodal Filtering Based on Provider Capabilities
- When SupportsVision is false, image fields are stripped from messages sent to the provider, keeping only text content.
- Audio support follows similar capability gating.

```mermaid
flowchart TD
MStart["For each message"] --> CheckImg{"ImageUrl present?"}
CheckImg --> |No| AddFull["Add full message"]
CheckImg --> |Yes| VisionCheck{"SupportsVision?"}
VisionCheck --> |Yes| AddFull
VisionCheck --> |No| StripImg["Create copy without ImageUrl/ImageData"]
StripImg --> AddText["Add text-only message"]
AddFull --> MEnd["Next message"]
AddText --> MEnd
```

**Diagram sources**
- [ContextManager.cs:631-656](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L656)
- [ContextManager.cs:724-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L724-L753)

**Section sources**
- [ContextManager.cs:631-656](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L656)
- [ContextManager.cs:724-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L724-L753)

### Memory Integration and Compression
- Before building requests, unread user messages are recorded to memory for future recall.
- Memory context is included in the prompt and can be truncated to fit budget.
- ThinkOnMemoryCompress performs hierarchical compression (minute/hour/day/month/year) using Generate API.

```mermaid
flowchart TD
Pre["Before BuildRequest"] --> Record["RecordUnreadMessagesToMemory()"]
Record --> Build["BuildRequest includes MemoryContext"]
Build --> Compress["ThinkOnMemoryCompress(level, entries)"]
Compress --> Summaries["Add summary to Memory"]
```

**Diagram sources**
- [ContextManager.cs:414-418](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L418)
- [ContextManager.cs:937-962](file://src/SiliconLife.Core/AI/ContextManager.cs#L937-L962)
- [ContextManager.cs:2548-2593](file://src/SiliconLife.Core/AI/ContextManager.cs#L2548-L2593)

**Section sources**
- [ContextManager.cs:414-418](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L418)
- [ContextManager.cs:937-962](file://src/SiliconLife.Core/AI/ContextManager.cs#L937-L962)
- [ContextManager.cs:2548-2593](file://src/SiliconLife.Core/AI/ContextManager.cs#L2548-L2593)

### Examples: Context Building, Filtering, and Optimization
- Example 1: Long conversation with token budget
  - Load last N messages, estimate tokens for system/core/scenario/tool defs, truncate memory/knowledge/project info as needed, then select newest messages until budget exhausted.
  - Reference: [ContextManager.cs:466-595](file://src/SiliconLife.Core/AI/ContextManager.cs#L466-L595), [ContextManager.cs:689-762](file://src/SiliconLife.Core/AI/ContextManager.cs#L689-L762)
- Example 2: Non-vision model receiving images
  - Strip ImageUrl/ImageData from messages before sending to provider.
  - Reference: [ContextManager.cs:631-656](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L656), [ContextManager.cs:724-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L724-L753)
- Example 3: Tool call loop continuation
  - Persist assistant with tool_calls and tool results; next tick resumes with full context.
  - Reference: [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057), [ContextManager.cs:2740-2781](file://src/SiliconLife.Core/AI/ContextManager.cs#L2740-L2781)

[No additional sources needed beyond those cited above]

## Dependency Analysis
ContextManager depends on:
- IAIClient for provider capabilities and chat/stream APIs.
- SessionBase for retrieving recent messages and marking reads.
- ToolManager for executing tools and generating tool definitions.
- ServiceLocator for accessing ChatSystem, BeingManager, ProjectManager, KnowledgeNetwork, Memory, and IMManager.

```mermaid
graph TB
CM["ContextManager"]
IAC["IAIClient"]
Sess["SessionBase"]
TM["ToolManager"]
CL["ServiceLocator"]
CS["ChatSystem"]
BM["BeingManager"]
PM["ProjectManager"]
KN["KnowledgeNetwork"]
MEM["Memory"]
IM["IMManager"]
CM --> IAC
CM --> Sess
CM --> TM
CM --> CL
CL --> CS
CL --> BM
CL --> PM
CL --> KN
CL --> MEM
CL --> IM
```

**Diagram sources**
- [ContextManager.cs:106-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L106-L123)
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)
- [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057)

**Section sources**
- [ContextManager.cs:106-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L106-L123)
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)
- [ContextManager.cs:1022-1057](file://src/SiliconLife.Core/AI/ContextManager.cs#L1022-L1057)

## Performance Considerations
- Token estimation uses a simple character-to-token ratio; consider integrating a real tokenizer for accuracy.
- Prefer token-budget mode when ContextWindowTokens is available to avoid unnecessary truncation and improve relevance.
- Limit tool definition count or scope to reduce overhead when budgets are tight.
- Use streaming for large outputs to reduce latency and improve UX.
- Avoid excessive memory/knowledge/project context injection; rely on truncation thresholds.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Connection errors: On HttpRequestException indicating connection issues, ContextManager marks the being to use a fallback client and returns a failure response for recovery on next tick.
- Streaming failures: If streaming is required but not implemented or ends without a final chunk, falls back to non-streaming.
- Token usage recording: Failures to record token usage are logged but do not break flow.

**Section sources**
- [ContextManager.cs:1140-1189](file://src/SiliconLife.Core/AI/ContextManager.cs#L1140-L1189)
- [ContextManager.cs:1199-1325](file://src/SiliconLife.Core/AI/ContextManager.cs#L1199-L1325)
- [ContextManager.cs:364-397](file://src/SiliconLife.Core/AI/ContextManager.cs#L364-L397)

## Conclusion
The Context Management System provides robust, scalable conversation handling with flexible context trimming, role-based messaging, and seamless integration with tool execution and streaming. By leveraging provider capabilities and token budgets, it maintains high-quality context even in long-running sessions while optimizing memory and performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Surface Summary
- ContextManager methods:
  - GetResponse / GetResponseAsync / GetResponseStreamAsync
  - ThinkOnChat / ThinkOnGroupChat / ThinkOnTask / ThinkOnTimer / ThinkOnProject / ThinkOnProjectContinue
  - CommitMessagesAsRead, ClearMessages, MessageCount
- IAIClient capabilities:
  - ContextWindowTokens, SupportsVision, SupportsAudio, SupportsToolCalls, StreamingMode
- MessageRole:
  - System, User, Assistant, Tool

**Section sources**
- [ContextManager.cs:1092-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1092-L1132)
- [ContextManager.cs:1140-1189](file://src/SiliconLife.Core/AI/ContextManager.cs#L1140-L1189)
- [ContextManager.cs:1199-1325](file://src/SiliconLife.Core/AI/ContextManager.cs#L1199-L1325)
- [IAIClient.cs:19-159](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L159)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)