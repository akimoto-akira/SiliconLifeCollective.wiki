# Communication Tools

<cite>
**Referenced Files in This Document**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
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
This document provides comprehensive documentation for communication-focused tools: ChatTool and KnowledgeTool. It explains how to send, receive, and manage messages via ChatTool, and how to store, retrieve, and query knowledge entries via KnowledgeTool. It includes parameter specifications, response formats, error handling patterns, and integration examples with the chat system.

## Project Structure
The relevant components are organized across core and common layers:
- ChatTool (Common layer tool) orchestrates messaging through ChatSystem and IMManager.
- KnowledgeTool (Common layer tool) exposes knowledge network operations via IKnowledgeNetwork.
- ChatSystem manages sessions, message persistence, pending tracking, and broadcast channels.
- IMManager bridges inbound/outbound messaging and real-time delivery.
- IKnowledgeNetwork defines the knowledge graph API; KnowledgeNetwork is the default implementation.

```mermaid
graph TB
subgraph "Common Layer"
CT["ChatTool"]
KT["KnowledgeTool"]
end
subgraph "Core Layer"
CS["ChatSystem"]
IM["IMManager"]
IK["IKnowledgeNetwork"]
end
subgraph "Default Implementation"
KN["KnowledgeNetwork"]
end
CT --> CS
CT --> IM
KT --> IK
IK --> KN
```

**Diagram sources**
- [ChatTool.cs:1-235](file://src/SiliconLife.Common/Tools/ChatTool.cs#L1-L235)
- [KnowledgeTool.cs:1-617](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L1-L617)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [IMManager.cs:1-188](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L188)
- [IKnowledgeNetwork.cs:1-318](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L1-L318)
- [KnowledgeNetwork.cs:1-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L1-L789)

**Section sources**
- [ChatTool.cs:1-235](file://src/SiliconLife.Common/Tools/ChatTool.cs#L1-L235)
- [KnowledgeTool.cs:1-617](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L1-L617)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [IMManager.cs:1-188](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L188)
- [IKnowledgeNetwork.cs:1-318](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L1-L318)
- [KnowledgeNetwork.cs:1-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L1-L789)

## Core Components
- ChatTool: Provides actions to send messages and mark messages as read across single or group chats. It validates parameters, resolves sessions, persists messages, and pushes real-time updates via IMManager.
- KnowledgeTool: Exposes a rich set of operations over a knowledge graph: add, query, update, delete, search, path finding, neighbors, degree analysis, traversal, cycle detection, validation, and statistics.

Key responsibilities:
- ChatTool: Parameter validation, session resolution, message creation, persistence, mention parsing, and real-time delivery.
- KnowledgeTool: Action dispatching, parameter parsing, result shaping, and safe numeric conversions.

**Section sources**
- [ChatTool.cs:25-78](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L78)
- [KnowledgeTool.cs:25-188](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L25-L188)

## Architecture Overview
The communication flow integrates tools with the chat system and IM transport.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ChatTool"
participant ChatSys as "ChatSystem"
participant IM as "IMManager"
participant Provider as "IIMProvider"
Caller->>Tool : Execute(action="send", chat_type, target_id, message)
Tool->>ChatSys : GetOrCreateSession / GetSession
Tool->>ChatSys : AddMessage(ChatMessage)
Tool->>IM : SendMessageAsync(senderId, channelId, content, senderName)
IM->>Provider : SendMessageAsync(...)
Provider-->>Caller : Real-time SSE event
```

**Diagram sources**
- [ChatTool.cs:139-188](file://src/SiliconLife.Common/Tools/ChatTool.cs#L139-L188)
- [ChatSystem.cs:54-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L54-L59)
- [IMManager.cs:128-132](file://src/SiliconLife.Core/IM/IMManager.cs#L128-L132)

## Detailed Component Analysis

### ChatTool
Purpose: Enable silicon beings to send messages and acknowledge unread messages without replying. Supports single and group chats.

Actions:
- send: Send a message to a target being or group session.
- mark_read: Mark all pending messages from a target as read.

Parameters:
- action: string enum ["send", "mark_read"]
- chat_type: string enum ["single", "group"]
- target_id: string GUID (being ID for single, group session ID for group)
- message: string (required for "send")

Response format:
- Successful: A success message indicating target type and ID.
- Failed: Error message describing validation or runtime issues.

Error handling:
- Missing or invalid required parameters return immediate failures.
- Unknown action returns failure.
- Exceptions during execution are caught and returned as failed results.

Integration points:
- Uses ChatSystem to resolve/create sessions and persist messages.
- Uses IMManager to push real-time updates to the frontend.
- For group chats, parses mentions using MentionParser based on session members.

```mermaid
flowchart TD
Start(["Execute"]) --> ValidateType["Validate 'chat_type'"]
ValidateType --> ValidType{"Valid?"}
ValidType --> |No| FailType["Return Failed: Invalid chat_type"]
ValidType --> |Yes| ValidateTarget["Validate 'target_id' (GUID)"]
ValidateTarget --> ValidTarget{"Valid?"}
ValidTarget --> |No| FailTarget["Return Failed: Invalid target_id"]
ValidTarget --> |Yes| ResolveAction["Resolve 'action' (default 'send')"]
ResolveAction --> ActionSend{"Action == 'send'?"}
ActionSend --> |Yes| SendFlow["Get/Create Session<br/>Create ChatMessage<br/>AddMessage<br/>SendMessageAsync"]
ActionSend --> |No| ActionMarkRead{"Action == 'mark_read'?"}
ActionMarkRead --> |Yes| MarkReadFlow["Get Session<br/>Get Pending Messages<br/>Filter by Target<br/>MarkMessagesAsRead"]
ActionMarkRead --> |No| FailAction["Return Failed: Unknown action"]
SendFlow --> SuccessSend["Return Successful"]
MarkReadFlow --> SuccessMark["Return Successful"]
FailType --> End(["Exit"])
FailTarget --> End
FailAction --> End
SuccessSend --> End
SuccessMark --> End
```

**Diagram sources**
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [ChatTool.cs:139-188](file://src/SiliconLife.Common/Tools/ChatTool.cs#L139-L188)
- [ChatTool.cs:194-233](file://src/SiliconLife.Common/Tools/ChatTool.cs#L194-L233)

Parameter schema reference:
- See parameter definitions and descriptions in the tool’s schema method.

**Section sources**
- [ChatTool.cs:25-78](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L78)
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [ChatTool.cs:139-188](file://src/SiliconLife.Common/Tools/ChatTool.cs#L139-L188)
- [ChatTool.cs:194-233](file://src/SiliconLife.Common/Tools/ChatTool.cs#L194-L233)

### KnowledgeTool
Purpose: Provide unified access to knowledge network operations for adding, querying, updating, deleting, searching, traversing, analyzing, and validating knowledge triples.

Supported actions:
- add: Insert a new triple with optional metadata (confidence, source, category, tags).
- query: Exact match query by subject/predicate/object.
- update: Update an existing entry by entry_id with a new triple and change description.
- delete: Delete an entry by entry_id.
- search: Fuzzy search by term with max_results limit.
- get_path: Find relationship paths between start_entity and end_entity up to max_depth.
- get_neighbors: Retrieve N-hop neighbors with direction control.
- get_degree: Get node degree (in/out/total).
- degree_distribution: Compute distribution metrics and top hub nodes.
- traverse: BFS or DFS traversal from entity up to max_depth.
- has_cycle: Detect cycles in the graph.
- validate: Validate an entry by validator identifier.
- stats: Retrieve overall graph statistics.

Parameters:
- action: string enum ["add","query","update","delete","search","get_path","get_neighbors","get_degree","degree_distribution","traverse","has_cycle","validate","stats"]
- subject, predicate, object: strings for add/query/update
- entry_id: string for update/delete/validate
- search_term: string for search
- start_entity, end_entity: strings for get_path
- max_depth: integer (defaults vary per action)
- confidence: number 0.0–1.0 (for add)
- source, category: strings (for add)
- tags: array of strings (for add)
- max_results: integer (for search)
- entity: string for get_neighbors/get_degree/traverse
- max_hops: integer (for get_neighbors)
- direction: string enum ["outgoing","incoming","both"] (for get_neighbors)
- traverse_method: string enum ["bfs","dfs"] (for traverse)

Response format:
- Successful: A human-readable message plus a structured payload containing operation-specific fields (e.g., entry_id, counts, lists of entities or neighbors).
- Failed: Error message describing missing parameters, unknown action, or exceptions.

Error handling:
- Validates presence and types of required parameters.
- Catches exceptions and returns a failed result with the exception message.
- Uses safe conversion helpers for numeric parameters.

```mermaid
classDiagram
class KnowledgeTool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-ExecuteAddKnowledge(callerId, parameters) ToolResult
-ExecuteQueryKnowledge(parameters) ToolResult
-ExecuteUpdateKnowledge(callerId, parameters) ToolResult
-ExecuteDeleteKnowledge(callerId, parameters) ToolResult
-ExecuteSearchKnowledge(parameters) ToolResult
-ExecuteGetRelationshipPath(parameters) ToolResult
-ExecuteGetNeighbors(parameters) ToolResult
-ExecuteGetNodeDegree(parameters) ToolResult
-ExecuteGetDegreeDistribution() ToolResult
-ExecuteTraversal(parameters) ToolResult
-ExecuteHasCycle() ToolResult
-ExecuteValidateKnowledge(callerId, parameters) ToolResult
-ExecuteGetKnowledgeStats() ToolResult
-SafeConvertToDouble(value, defaultValue) double
-SafeConvertToInt32(value, defaultValue) int
}
class IKnowledgeNetwork {
<<interface>>
+Initialize(storagePath) void
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDescription) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry?
+QueryKnowledge(subject, predicate, obj) KnowledgeEntry[]
+SearchKnowledge(searchTerm, maxResults) KnowledgeEntry[]
+GetRelationshipPath(startEntity, endEntity, maxDepth) RelationshipPath[]
+ValidateKnowledge(entryId, validator) bool
+RejectKnowledge(entryId, rejector) bool
+GetStatistics() GraphStatistics
+BfsTraversal(startEntity, maxDepth) string[]
+DfsTraversal(startEntity, maxDepth) string[]
+GetNeighbors(startEntity, maxHops, direction) NeighborInfo[]
+GetNodeDegree(entity) NodeDegree
+GetDegreeDistribution() DegreeDistribution
+HasCycle() bool
+Save() void
+Load() void
+Backup(backupPath) void
+Restore(backupPath) void
}
class KnowledgeNetwork {
+Initialize(storagePath) void
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDescription) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry?
+QueryKnowledge(subject, predicate, obj) KnowledgeEntry[]
+SearchKnowledge(searchTerm, maxResults) KnowledgeEntry[]
+GetRelationshipPath(startEntity, endEntity, maxDepth) RelationshipPath[]
+ValidateKnowledge(entryId, validator) bool
+RejectKnowledge(entryId, rejector) bool
+GetStatistics() GraphStatistics
+BfsTraversal(startEntity, maxDepth) string[]
+DfsTraversal(startEntity, maxDepth) string[]
+GetNeighbors(startEntity, maxHops, direction) NeighborInfo[]
+GetNodeDegree(entity) NodeDegree
+GetDegreeDistribution() DegreeDistribution
+HasCycle() bool
+Save() void
+Load() void
+Backup(backupPath) void
+Restore(backupPath) void
}
KnowledgeTool --> IKnowledgeNetwork : "uses"
KnowledgeNetwork ..|> IKnowledgeNetwork : "implements"
```

**Diagram sources**
- [KnowledgeTool.cs:25-188](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L25-L188)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs:23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)

**Section sources**
- [KnowledgeTool.cs:75-188](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L75-L188)
- [KnowledgeTool.cs:193-232](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L193-L232)
- [KnowledgeTool.cs:237-272](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L237-L272)
- [KnowledgeTool.cs:277-302](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L277-L302)
- [KnowledgeTool.cs:307-332](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L307-L332)
- [KnowledgeTool.cs:337-348](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L337-L348)
- [KnowledgeTool.cs:353-382](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L353-L382)
- [KnowledgeTool.cs:387-412](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L387-L412)
- [KnowledgeTool.cs:417-428](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L417-L428)
- [KnowledgeTool.cs:433-446](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L433-L446)
- [KnowledgeTool.cs:451-480](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L451-L480)
- [KnowledgeTool.cs:485-502](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L485-L502)
- [KnowledgeTool.cs:507-530](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L507-L530)
- [KnowledgeTool.cs:535-558](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L535-L558)
- [KnowledgeTool.cs:563-571](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L563-L571)
- [KnowledgeTool.cs:576-615](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L576-L615)

## Dependency Analysis
- ChatTool depends on:
  - ServiceLocator to obtain ChatSystem and IMManager.
  - ChatSystem for session management and message persistence.
  - IMManager for real-time delivery.
  - MentionParser for group chat mentions.
- KnowledgeTool depends on:
  - ServiceLocator to obtain IKnowledgeNetwork.
  - IKnowledgeNetwork interface and KnowledgeNetwork implementation for data operations.

```mermaid
graph LR
CT["ChatTool"] --> SL["ServiceLocator"]
CT --> CS["ChatSystem"]
CT --> IM["IMManager"]
KT["KnowledgeTool"] --> SL
KT --> IK["IKnowledgeNetwork"]
IK --> KN["KnowledgeNetwork"]
```

**Diagram sources**
- [ChatTool.cs:80-86](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L86)
- [KnowledgeTool.cs:46-54](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L46-L54)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs:23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)

**Section sources**
- [ChatTool.cs:80-86](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L86)
- [KnowledgeTool.cs:46-54](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L46-L54)

## Performance Considerations
- ChatTool:
  - Session lookup and creation are O(1) average due to dictionary-based storage in ChatSystem.
  - Group chat mention parsing adds linear cost relative to message length and member count.
  - IMManager sends asynchronously to avoid blocking tool execution.
- KnowledgeTool:
  - Query/search operations iterate over entries; consider limiting max_results for large graphs.
  - Traversal and neighbor queries scale with graph size and depth/hops; use bounded parameters.
  - Degree distribution computes across all nodes; use sparingly on large datasets.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- ChatTool:
  - Missing required parameters: Ensure action, chat_type, target_id are provided; message is required for "send".
  - Invalid chat_type or target_id: Use "single"/"group" and valid GUIDs respectively.
  - Group session not found: Verify group session exists before sending or marking read.
  - ChatSystem not configured: Tool returns failure if ChatSystem is unavailable.
- KnowledgeTool:
  - Missing action or required parameters per action: Validate input according to action-specific requirements.
  - Numeric conversion errors: Use SafeConvertToDouble/SafeConvertToInt32 helpers; ensure JSON numbers are properly formatted.
  - Knowledge network not initialized: Ensure IKnowledgeNetwork is registered and initialized before invoking operations.

**Section sources**
- [ChatTool.cs:88-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L88-L134)
- [KnowledgeTool.cs:193-232](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L193-L232)
- [KnowledgeTool.cs:576-615](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L576-L615)

## Conclusion
ChatTool and KnowledgeTool provide robust interfaces for messaging and knowledge operations within the Silicon Life ecosystem. ChatTool integrates seamlessly with ChatSystem and IMManager for reliable message delivery and acknowledgment. KnowledgeTool offers comprehensive graph operations backed by a persistent, index-backed implementation. Proper parameter validation and error handling ensure predictable behavior across both tools.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Integration Examples

- Sending a message via ChatTool:
  - Parameters: action="send", chat_type="single", target_id="<being_guid>", message="<content>"
  - Flow: ChatTool resolves session, persists message, and triggers IMManager to deliver via SSE.

- Marking messages as read via ChatTool:
  - Parameters: action="mark_read", chat_type="single"|"group", target_id="<being_guid>"|"<group_session_guid>"
  - Flow: ChatTool retrieves pending messages from target, filters by sender, marks them as read.

- Adding knowledge via KnowledgeTool:
  - Parameters: action="add", subject, predicate, object, optional confidence, source, category, tags
  - Response: Includes entry_id and created_at among other fields.

- Searching knowledge via KnowledgeTool:
  - Parameters: action="search", search_term, optional max_results
  - Response: Includes search_term, count, and list of matching entries.

[No sources needed since this section provides usage examples without analyzing specific files]