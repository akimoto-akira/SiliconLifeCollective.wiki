# AI Tools

<cite>
**Referenced Files in This Document**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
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
This document describes AI-focused tools that enhance silicon beings’ conversational and calendrical capabilities. It covers:
- ChatTool: enabling inter-being messaging, acknowledgment without replies, and integration with the chat system and real-time delivery.
- CalendarTool: date/time retrieval, formatting, arithmetic, differences, component introspection, conversions across calendars, and calendar listing.

It also documents AI client integration patterns, streaming responses, context management, token usage auditing, error handling, and tool chaining possibilities.

## Project Structure
The AI tooling spans three layers:
- Tools: domain-specific capabilities exposed to the AI (ChatTool, CalendarTool).
- Tooling infrastructure: tool registration, invocation, and result handling (ITool, ToolManager, ToolResult, ToolCall).
- AI integration: request/response models, context orchestration, and clients (IAIClient, DashScopeClient, OllamaClient, ContextManager).

```mermaid
graph TB
subgraph "AI Orchestration"
CM["ContextManager"]
AR["AIRequest"]
AIResp["AIResponse"]
IAIC["IAIClient"]
end
subgraph "Clients"
DSC["DashScopeClient"]
OL["OllamaClient"]
end
subgraph "Tools"
TM["ToolManager"]
IT["ITool"]
CT["ChatTool"]
CalT["CalendarTool"]
TR["ToolResult"]
TC["ToolCall"]
end
CM --> IAIC
IAIC <-- DSC
IAIC <-- OL
CM --> AR
CM --> AIResp
TM --> IT
IT --> CT
IT --> CalT
TM --> TR
TM --> TC
CM --> TM
```

**Diagram sources**
- [ContextManager.cs:29-93](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L93)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ChatTool.cs:25-41](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L41)
- [CalendarTool.cs:26-45](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L45)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [ContextManager.cs:29-93](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L93)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)

## Core Components
- ChatTool: exposes “chat” tool with actions to send messages or mark pending messages as read for a target (beings or users). It integrates with ChatSystem and IMManager for persistence and real-time delivery.
- CalendarTool: exposes “calendar” tool with actions to query current time, format dates, add/subtract days, compute differences, list calendars, inspect components, and convert dates across calendar systems.
- ToolManager: discovers, registers, and invokes tools; converts JSON parameter values to native types; records tool executions in memory.
- ContextManager: orchestrates AI conversations, builds AIRequest, handles tool-call loops, streams responses, records token usage, and commits read messages.

**Section sources**
- [ChatTool.cs:25-179](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L179)
- [CalendarTool.cs:26-356](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L356)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [ContextManager.cs:29-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L584)

## Architecture Overview
The AI tooling follows a tool-call loop:
- AI responds with tool_calls.
- ContextManager executes tools via ToolManager.
- Tool results are serialized and fed back to AI until a plain text response is produced.
- Streaming mode is supported and gracefully falls back when unavailable.

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant CM as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
participant Tool as "ITool"
Being->>CM : "ThinkOnChat()"
CM->>CM : "BuildRequest()"
CM->>AI : "Chat(request)"
AI-->>CM : "AIResponse (text or tool_calls)"
alt "Has tool_calls"
CM->>CM : "ExecuteToolCalls()"
CM->>TM : "ExecuteTool(name, args)"
TM->>Tool : "Execute(callerId, params)"
Tool-->>TM : "ToolResult"
TM-->>CM : "ToolResult"
CM->>AI : "Chat(request with Tool results)"
AI-->>CM : "AIResponse (final text)"
else "Plain text"
CM-->>Being : "DeliverOutput(text, thinking)"
end
CM->>CM : "CommitMessagesAsRead()"
```

**Diagram sources**
- [ContextManager.cs:564-794](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L794)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)

## Detailed Component Analysis

### ChatTool
- Purpose: Inter-beings messaging and acknowledgment.
- Actions:
  - send: send a message to a target being or user; persists to ChatSystem and pushes via IMManager for real-time delivery.
  - mark_read: mark all pending messages from a target as read without replying.
- Parameters (JSON Schema):
  - action: "send" | "mark_read"
  - target_id: GUID of the target
  - message: required for "send", optional for "mark_read"
- Execution flow:
  - Validates parameters and target GUID.
  - For "send": creates a ChatMessage with role Assistant, adds to ChatSystem, and notifies IMManager.
  - For "mark_read": resolves session, fetches pending messages from target, marks them as read, logs and returns summary.
- Error handling: Returns ToolResult.Failed for missing parameters, invalid GUID, unknown action, or exceptions.

```mermaid
flowchart TD
Start(["Execute(callerId, parameters)"]) --> CheckAction["Read 'action' (default 'send')"]
CheckAction --> Action{"action"}
Action --> |"send"| SendPath["Validate 'message'<br/>Resolve/Create session<br/>Create ChatMessage(role=Assistant)<br/>Add to ChatSystem<br/>Notify IMManager"]
Action --> |"mark_read"| MarkPath["Resolve session<br/>Get pending messages from target<br/>Filter by senderId<br/>Mark as read<br/>Log and return summary"]
SendPath --> ReturnOK["Return ToolResult.Successful(...)"]
MarkPath --> ReturnOK
Action --> |other| ReturnErr["Return ToolResult.Failed(...)"]
```

**Diagram sources**
- [ChatTool.cs:71-178](file://src/SiliconLife.Common/Tools/ChatTool.cs#L71-L178)

**Section sources**
- [ChatTool.cs:25-179](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L179)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### CalendarTool
- Purpose: Date/time operations across many calendar systems.
- Actions:
  - now: current date/time in the selected calendar.
  - format: localize and ISO-format a given date.
  - add_days: add/subtract days to a date.
  - diff: difference between two dates.
  - list_calendars: list all supported calendars and their components.
  - get_components: list component definitions of a calendar.
  - get_now_components: list current date/time components with localized values.
  - convert: convert a date from one calendar to another.
- Parameters (JSON Schema):
  - action: required
  - calendar/calendar2: calendar identifiers (defaults to "gregorian")
  - date/date2: ISO-like strings
  - days: integer
- Execution flow:
  - Validates action and calendar registry.
  - Dispatches to action handlers; uses CalendarBase parsing and formatting.
  - Returns ToolResult.Successful with formatted output or ToolResult.Failed on errors.

```mermaid
flowchart TD
Start(["Execute(callerId, parameters)"]) --> ReadAction["Read 'action'"]
ReadAction --> Known{"Known action?"}
Known --> |list_calendars| List["Build registry<br/>List calendars and components"]
Known --> |convert| Conv["Validate calendar, calendar2, date<br/>Parse date via CalendarBase<br/>Compute components<br/>Return localized pair"]
Known --> |now/format/add_days/diff/get_components/get_now_components| Exec["Resolve calendar<br/>Parse date(s) if needed<br/>Compute result<br/>Format output"]
List --> Return["Return ToolResult.Successful(...)"]
Conv --> Return
Exec --> Return
Known --> |unknown| Fail["Return ToolResult.Failed(...)"]
```

**Diagram sources**
- [CalendarTool.cs:94-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L133)
- [CalendarTool.cs:188-312](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L188-L312)

**Section sources**
- [CalendarTool.cs:26-356](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L356)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### Tool Infrastructure
- ITool: contract for tools with name, description, localized display name, parameter schema, and Execute method.
- ToolManager: registers tools, scans assemblies, converts JSON parameters to native types, executes tools, records execution to memory, and returns ToolResult.
- ToolResult: encapsulates success, message, and optional structured data.
- ToolCall: carries tool call identity, name, and arguments.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data)
+Failed(message)
}
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
}
ITool <|.. ChatTool
ITool <|.. CalendarTool
ToolManager --> ITool : "manages"
ToolManager --> ToolResult : "returns"
ToolManager --> ToolCall : "consumes"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ChatTool.cs:25-41](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L41)
- [CalendarTool.cs:26-45](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L45)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

### AI Client Integration and Streaming
- IAIClient defines Chat, ChatAsync, ChatStreamAsync, and generation APIs.
- DashScopeClient and OllamaClient implement IAIClient:
  - Map core message roles and tool calls to provider-specific formats.
  - Parse non-streaming and streaming responses, including usage stats and tool_calls accumulation.
  - Provide fallback behavior when streaming is unsupported or interrupted.
- ContextManager integrates clients:
  - Builds AIRequest with system prompts, memory context, and tool definitions.
  - Calls Chat, ChatAsync, or ChatStreamAsync depending on mode.
  - Streams incremental tokens to IM layer and records token usage.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AI as "IAIClient"
participant DSC as "DashScopeClient"
participant OL as "OllamaClient"
CM->>AI : "Chat(request)"
AI-->>CM : "AIResponse"
CM->>AI : "ChatAsync(request)"
AI-->>CM : "AIResponse"
CM->>AI : "ChatStreamAsync(request, token)"
AI-->>CM : "IAsyncEnumerable<AIResponse>"
CM->>CM : "Accumulate content/thinking/tool_calls"
CM-->>CM : "DeliverStreamChunk(...)"
CM-->>CM : "Final chunk with usage"
```

**Diagram sources**
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)
- [DashScopeClient.cs:207-391](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L207-L391)
- [OllamaClient.cs:320-472](file://src/SiliconLife.Common/AI/OllamaClient.cs#L320-L472)
- [ContextManager.cs:592-752](file://src/SiliconLife.Core/AI/ContextManager.cs#L592-L752)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-649](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L649)
- [ContextManager.cs:557-752](file://src/SiliconLife.Core/AI/ContextManager.cs#L557-L752)

### Conversation Management and Streaming Responses
- ContextManager manages conversation context:
  - Loads recent messages, detects continuation from prior tool-call rounds, and records unread messages to memory.
  - Builds AIRequest with system prompts, common behavior guidelines, soul content, scenario context, and memory context.
  - Executes tool calls, serializes results, and persists intermediate Tool messages.
  - Supports streaming responses, delivering incremental chunks to IM layer and aggregating tool_calls across chunks.
  - Records token usage via TokenUsageAudit and commits read messages upon success.

```mermaid
flowchart TD
Enter(["GetResponseStreamAsync(scenarioContext)"]) --> Build["BuildRequest()"]
Build --> Stream["ChatStreamAsync(request)"]
Stream --> Chunk{"Chunk received?"}
Chunk --> |content| Emit["Append to contentBuilder<br/>DeliverStreamChunk(Continue)"]
Chunk --> |thinking| Emit
Chunk --> |tool_calls| Acc["Accumulate tool_calls"]
Chunk --> |final| Final["DeliverStreamChunk(End)<br/>Assemble AIResponse"]
Emit --> Wait["Next chunk or final"]
Acc --> Wait
Wait --> Done{"Stream succeeded?"}
Done --> |Yes| Persist["PersistAndDeliverToolCallRound()<br/>or AddAssistantMessage()"]
Done --> |No| Fallback["Fallback to non-streaming or error"]
Persist --> Audit["RecordTokenUsage()"]
Fallback --> Audit
Audit --> Exit(["Return AIResponse"])
```

**Diagram sources**
- [ContextManager.cs:631-752](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L752)
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)

**Section sources**
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [ContextManager.cs:494-555](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L555)
- [ContextManager.cs:557-752](file://src/SiliconLife.Core/AI/ContextManager.cs#L557-L752)

## Dependency Analysis
- ToolManager depends on ITool implementations and reflection to discover tools.
- ContextManager depends on IAIClient, ChatSystem, IMManager, and TokenUsageAudit.
- AI clients depend on HTTP transport and JSON serialization to map between core models and provider-specific formats.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
IT --> CT["ChatTool"]
IT --> CalT["CalendarTool"]
CM["ContextManager"] --> IAIC["IAIClient"]
IAIC --> DSC["DashScopeClient"]
IAIC --> OL["OllamaClient"]
CM --> CS["ChatSystem"]
CM --> IM["IMManager"]
CM --> TA["TokenUsageAudit"]
```

**Diagram sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [ContextManager.cs:39-93](file://src/SiliconLife.Core/AI/ContextManager.cs#L39-L93)
- [DashScopeClient.cs:97-142](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L142)
- [OllamaClient.cs:124-162](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L162)

**Section sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [ContextManager.cs:39-93](file://src/SiliconLife.Core/AI/ContextManager.cs#L39-L93)

## Performance Considerations
- Context window: ContextManager limits recent messages to a fixed window to bound token usage during long sessions.
- Streaming: Prefer streaming when supported to reduce latency and enable real-time UI updates; fallback to non-streaming gracefully.
- Parameter conversion: ToolManager converts JSON values to native types to avoid runtime coercion overhead.
- Token usage: ContextManager records prompt/completion/total tokens to enable auditing and budgeting.
- Retry and fallback: AI clients handle transient errors and model-loading states; ContextManager retries and falls back to global config on connection failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid parameters:
  - ChatTool: Ensure target_id is a valid GUID and message is present for "send".
  - CalendarTool: Ensure action is provided and required parameters (e.g., days, date) are valid integers or parsable dates.
- Unknown tool or action:
  - ToolManager returns a failed result when a tool name is not found; verify tool registration and names.
- Streaming interruptions:
  - ContextManager checks cancellation and stream finalization; ensure cancellation tokens are passed and handled.
- AI client connectivity:
  - DashScopeClient and OllamaClient log HTTP errors, timeouts, and model-loading states; verify endpoints and credentials.

**Section sources**
- [ChatTool.cs:71-112](file://src/SiliconLife.Common/Tools/ChatTool.cs#L71-L112)
- [CalendarTool.cs:94-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L133)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [DashScopeClient.cs:185-200](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L185-L200)
- [OllamaClient.cs:227-242](file://src/SiliconLife.Common/AI/OllamaClient.cs#L227-L242)
- [ContextManager.cs:614-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L614-L621)

## Conclusion
The AI tooling provides a robust framework for silicon beings to engage in conversations enriched by tool-call capabilities and precise temporal operations. ChatTool and CalendarTool integrate seamlessly with ContextManager and AI clients, supporting streaming, error resilience, and token auditing. ToolManager’s reflection-based discovery and parameter conversion simplify tool integration, while ContextManager’s orchestration ensures reliable, stateful interactions across tool-call loops.