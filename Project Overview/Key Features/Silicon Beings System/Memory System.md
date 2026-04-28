# Memory System

<cite>
**Referenced Files in This Document**
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs)
- [MemoryView.cs](file://src/SiliconLife.Default/Web/Views/MemoryView.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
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
This document describes the Memory System for silicon beings, focusing on how conversational history, learned patterns, and contextual information are stored, retrieved, and managed. It explains the Memory class architecture, time-based storage integration via the ITimeStorage interface, temporal query capabilities, persistence mechanisms, retrieval algorithms, and storage optimization strategies. Practical examples illustrate memory operations, context building for AI responses, and memory cleanup procedures. Finally, it documents the relationships between memory and other systems such as chat, tasks, and work notes.

## Project Structure
The Memory System spans core abstractions, a default storage implementation, and web integration:
- Core abstractions and models: Memory, MemoryEntry, MemoryStatistics, and ITimeStorage
- Default storage implementation: FileSystemTimeStorage
- Web API and UI: MemoryController, MemoryViewModel, MemoryView
- AI integration: ContextManager consumes memory summaries for chat context
- Related systems: TaskSystem and WorkNoteSystem for complementary knowledge and planning

```mermaid
graph TB
subgraph "Core"
M["Memory<br/>src/SiliconLife.Core/SiliconBeing/Memory.cs"]
ME["MemoryEntry<br/>src/SiliconLife.Core/SiliconBeing/Memory.cs"]
MS["MemoryStatistics<br/>src/SiliconLife.Core/SiliconBeing/Memory.cs"]
ITS["ITimeStorage<br/>src/SiliconLife.Core/Storage/ITimeStorage.cs"]
end
subgraph "Default Storage"
FTS["FileSystemTimeStorage<br/>src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs"]
end
subgraph "Web Integration"
MC["MemoryController<br/>src/SiliconLife.Default/Web/Controllers/MemoryController.cs"]
MV["MemoryViewModel<br/>src/SiliconLife.Default/Web/Models/MemoryViewModel.cs"]
V["MemoryView<br/>src/SiliconLife.Default/Web/Views/MemoryView.cs"]
end
subgraph "AI Integration"
CM["ContextManager<br/>src/SiliconLife.Core/AI/ContextManager.cs"]
end
subgraph "Related Systems"
TS["TaskSystem<br/>src/SiliconLife.Core/SiliconBeing/TaskSystem.cs"]
WNS["WorkNoteSystem<br/>src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs"]
IWN["IWorkNoteStorage<br/>src/SiliconLife.Core/Storage/IWorkNoteStorage.cs"]
FWNS["FileSystemWorkNoteStorage<br/>src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs"]
end
M --> ITS
ITS --> FTS
MC --> M
V --> MV
CM --> M
TS -.-> M
WNS --> IWN
IWN --> FWNS
```

**Diagram sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [MemoryController.cs:17-636](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L636)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)
- [ContextManager.cs:452-1039](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L1039)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

**Section sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [MemoryController.cs:17-636](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L636)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)
- [ContextManager.cs:452-1039](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L1039)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

## Core Components
- MemoryEntry: Encapsulates a single memory record with content, timestamp, related beings, summary flag, type, and keywords.
- Memory: High-level memory manager that persists entries via ITimeStorage, supports queries, searches, statistics, compression, and chat context building.
- MemoryStatistics: Aggregated metrics for memory entries.
- ITimeStorage: Time-indexed storage abstraction with write/read/delete/query/search/count operations and temporal resolution helpers.
- FileSystemTimeStorage: Default file-system-backed implementation organizing entries by time hierarchy and supporting single-line JSON per file.
- MemoryController: Web API controller exposing memory listing, timeline HTML generation, statistics, search, and tracing of original entries.
- MemoryViewModel and MemoryView: UI model and view for memory browsing, filtering, and timeline rendering.
- ContextManager: Integrates memory summaries into AI chat context to improve continuity and recall.
- TaskSystem and WorkNoteSystem: Related systems for planning and personal knowledge, complementing memory for broader context.

**Section sources**
- [Memory.cs:19-87](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L87)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [MemoryController.cs:17-636](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L636)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)
- [ContextManager.cs:452-1039](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L1039)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Architecture Overview
The Memory System is built around a time-indexed storage abstraction enabling hierarchical temporal queries and efficient retrieval. Memory delegates persistence to ITimeStorage, which is implemented by FileSystemTimeStorage. The web layer exposes APIs for listing, searching, and visualizing memory timelines, while the AI layer composes memory summaries into chat context.

```mermaid
classDiagram
class Memory {
+int Count
+Add(content, relatedBeings)
+Add(timestamp, content, relatedBeings)
+AddSummary(level, content)
+GetRecent(count)
+Query(range, count)
+QueryAll(count)
+Search(keyword, count)
+GetStatistics()
+ShouldCompress(out compressData)
+FindLevelToCompress()
+GetMemoryContextForChat()
}
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data)
+Read(key, timestamp)
+Exists(key, timestamp)
+Delete(key, timestamp)
+Query(key, range)
+Query(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search(key, keyword, maxCount)
+GetEarliestTimestamp(key)
+GetLatestTimestamp(key)
+HasSummary(key, timestamp, summaryPropertySelector)
+QueryWithLevel(key, level)
}
class FileSystemTimeStorage {
+Write(key, timestamp, data)
+Read(key, timestamp)
+Exists(key, timestamp)
+Delete(key, timestamp)
+Query(key, range)
+Query(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search(key, keyword, maxCount)
+HasSummary(key, timestamp, summaryPropertySelector)
+QueryWithLevel(key, level)
+GetEarliestTimestamp(key)
+GetLatestTimestamp(key)
}
class MemoryEntry {
+Guid Id
+string Content
+IncompleteDate Timestamp
+Guid[] RelatedBeings
+bool IsSummary
+string Type
+string[] Keywords
+AddRelatedBeing(beingId)
}
class MemoryStatistics {
+int TotalEntries
+IncompleteDate OldestEntry
+IncompleteDate NewestEntry
}
Memory --> ITimeStorage : "persists via"
FileSystemTimeStorage ..|> ITimeStorage
Memory --> MemoryEntry : "stores"
Memory --> MemoryStatistics : "produces"
```

**Diagram sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [Memory.cs:19-87](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L87)
- [Memory.cs:92-108](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L92-L108)

**Section sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)

## Detailed Component Analysis

### Memory Class
The Memory class encapsulates the high-level memory lifecycle:
- Persistence: Save via ITimeStorage.Write with a logical key and IncompleteDate timestamp.
- Addition: Overloads for current timestamp and explicit timestamp; optional related beings list.
- Compression: Hierarchical compression detection across year, month, day, hour, minute levels; summary entries mark compressed periods.
- Retrieval: Query by time range, query all, recent entries, and keyword search.
- Statistics: Total entries and oldest/newest timestamps.
- Chat context: Builds a concise memory context for AI by loading appropriate summary levels.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Mem as "Memory"
participant Store as "ITimeStorage"
participant FS as "FileSystemTimeStorage"
Client->>Mem : Add(content, relatedBeings?)
Mem->>Store : Write(key="memory", timestamp, entry)
Store-->>FS : Persist file by time hierarchy
FS-->>Store : OK
Store-->>Mem : OK
Mem-->>Client : MemoryEntry
Client->>Mem : Query(range, count)
Mem->>Store : Query<MemoryEntry>(key, range)
Store-->>FS : Traverse directory tree
FS-->>Store : Matching entries
Store-->>Mem : Ordered entries
Mem-->>Client : List<MemoryEntry>
```

**Diagram sources**
- [Memory.cs:149-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L210)
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)
- [ITimeStorage.cs:46-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L46-L57)
- [FileSystemTimeStorage.cs:214-241](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L214-L241)

**Section sources**
- [Memory.cs:149-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L210)
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)
- [Memory.cs:328-536](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L328-L536)
- [Memory.cs:593-608](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L593-L608)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)

### ITimeStorage and FileSystemTimeStorage
ITimeStorage defines the contract for time-indexed storage:
- Write/Read/Exists/Delete with exact timestamp semantics.
- Query over a time range, global Query across all keys, and Count variants.
- Search across content and keywords.
- HasSummary to detect presence of summary entries at a location.
- QueryWithLevel to enumerate child time levels efficiently.

FileSystemTimeStorage implements this contract:
- Organizes files by time hierarchy: {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
- Single-line JSON per file; upsert by Id when applicable.
- Directory traversal for wildcard queries and recursive reads for non-second-level timestamps.
- Locking for thread safety during reads/writes.
- Efficient HasSummary and QueryWithLevel using directory expansion.

```mermaid
flowchart TD
Start(["QueryWithLevel(key, level)"]) --> Expand["Expand level to next finer granularity"]
Expand --> Iterate["Iterate expanded timestamps"]
Iterate --> Exists{"File exists?"}
Exists --> |No| Next["Next timestamp"]
Exists --> |Yes| Parse["Parse file path to timestamp"]
Parse --> Read["Read all lines and deserialize"]
Read --> Append["Append TimeEntry to result"]
Append --> Next
Next --> Done(["Sort and return"])
```

**Diagram sources**
- [ITimeStorage.cs:124-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L124-L135)
- [FileSystemTimeStorage.cs:287-321](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L287-L321)

**Section sources**
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)

### Web API and UI Integration
MemoryController exposes endpoints for:
- Listing memories with filters (type, date range, keyword, summary mode).
- Timeline HTML generation grouped by year/month/day/hour.
- Statistics including totals, oldest/newest, type distribution, and keyword frequency.
- Search by keyword.
- Detail retrieval and tracing of original entries from a summary.

MemoryViewModel and MemoryView provide:
- Filtering controls for keyword, type, date range, and summary mode.
- Statistics cards and timeline rendering.
- Modal detail view for memory entries.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant API as "MemoryController"
participant Mem as "Memory"
participant Store as "ITimeStorage"
Browser->>API : GET /api/memory/timeline-html?beingId&filters...
API->>Mem : QueryAll(0)
Mem->>Store : Query<MemoryEntry>("memory", null)
Store-->>Mem : Entries
API->>Mem : Search(keyword, 0) [optional]
API->>Mem : Apply filters (type/date/summary)
API-->>Browser : { success, html }
```

**Diagram sources**
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)
- [MemoryController.cs:244-317](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L244-L317)
- [Memory.cs:281-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L281-L287)
- [Memory.cs:593-608](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L593-L608)

**Section sources**
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)
- [MemoryController.cs:403-461](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L403-L461)
- [MemoryController.cs:463-498](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L463-L498)
- [MemoryController.cs:500-521](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L500-L521)
- [MemoryController.cs:523-574](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L523-L574)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)

### AI Context Building
ContextManager integrates memory summaries into chat context:
- Retrieves compressed summaries across recent periods to provide concise recall.
- Builds a formatted memory context block injected into AI prompts.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant Mem as "Memory"
participant AI as "AI Client"
CM->>Mem : GetMemoryContextForChat()
Mem-->>CM : List<MemoryEntry> (summaries)
CM->>CM : Format memory context block
CM->>AI : Send prompt with memory context
AI-->>CM : Response
```

**Diagram sources**
- [ContextManager.cs:452-488](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L488)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)

**Section sources**
- [ContextManager.cs:452-488](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L488)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)

### Related Systems: Tasks and Work Notes
- TaskSystem: Manages tasks with statuses, priorities, dependencies, and persistence via IStorage. Useful for planning and execution context alongside memory.
- WorkNoteSystem: Manages page-based personal/project knowledge with search and directory generation. Complements memory for reflective and procedural knowledge.

```mermaid
graph LR
Mem["Memory"] -- "context for AI" --> CM["ContextManager"]
TS["TaskSystem"] -- "planning context" --> CM
WNS["WorkNoteSystem"] -- "reflective context" --> CM
CM --> AI["AI Response"]
```

**Diagram sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [ContextManager.cs:452-488](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L488)

**Section sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Dependency Analysis
- Memory depends on ITimeStorage for persistence and temporal queries.
- ITimeStorage is implemented by FileSystemTimeStorage, which organizes files by time hierarchy and serializes entries as JSON.
- MemoryController depends on Memory to serve web requests and on UI models/views for rendering.
- ContextManager depends on Memory to build chat context.
- TaskSystem and WorkNoteSystem are separate but complementary knowledge sources.

```mermaid
graph TB
Mem["Memory.cs"] --> ITS["ITimeStorage.cs"]
ITS --> FTS["FileSystemTimeStorage.cs"]
MC["MemoryController.cs"] --> Mem
MC --> MV["MemoryViewModel.cs"]
V["MemoryView.cs"] --> MV
CM["ContextManager.cs"] --> Mem
TS["TaskSystem.cs"] -.-> Mem
WNS["WorkNoteSystem.cs"] -.-> Mem
```

**Diagram sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [MemoryController.cs:17-636](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L636)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)
- [ContextManager.cs:452-1039](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L1039)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

**Section sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [MemoryController.cs:17-636](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L636)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)
- [MemoryView.cs:20-380](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L20-L380)
- [ContextManager.cs:452-1039](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L1039)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Performance Considerations
- Time hierarchy: FileSystemTimeStorage’s directory structure enables efficient wildcard queries and reduces directory traversal overhead compared to scanning entire storage.
- Single-line JSON: Upsert logic minimizes file churn by replacing existing records with matching Ids rather than rewriting entire files.
- Locking: ReaderWriterLockSlim protects concurrent reads/writes; consider batching operations to reduce contention.
- Compression: Hierarchical compression reduces storage footprint and speeds retrieval by summarizing older periods.
- Query limits: Prefer bounded counts and filters to avoid loading excessive data.
- UI pagination: MemoryController paginates results to keep browser rendering responsive.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing beingId parameter: Ensure the beingId query parameter is provided when calling memory APIs.
- Memory system not available: Verify the silicon being has a Memory instance attached.
- File parsing errors: FileSystemTimeStorage skips malformed lines; check JSON serialization and converters.
- Empty results: Confirm timestamp resolution and filters; adjust date range or keyword filters.
- Compression not applied: Ensure hierarchical compression checks are enabled and summaries exist at appropriate levels.

**Section sources**
- [MemoryController.cs:82-94](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L82-L94)
- [MemoryController.cs:161-164](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L161-L164)
- [FileSystemTimeStorage.cs:368-449](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L368-L449)

## Conclusion
The Memory System provides a robust, time-indexed foundation for storing and retrieving conversational and contextual knowledge. Through ITimeStorage and FileSystemTimeStorage, it offers scalable persistence and efficient temporal queries. The web integration enables rich browsing and filtering, while AI integration leverages memory summaries to enhance chat continuity. Complementary systems like TaskSystem and WorkNoteSystem further enrich the silicon being’s cognitive context.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Adding a memory entry with current timestamp:
  - Call Memory.Add(content, relatedBeings?) to persist a new MemoryEntry.
  - The entry is written to ITimeStorage with a time-based file path.

- Querying recent memories:
  - Use Memory.GetRecent(count) to progressively widen the time window and retrieve the most relevant entries.

- Searching memories by keyword:
  - Use Memory.Search(keyword, maxResults) to scan content and keywords across all entries.

- Building chat context:
  - Use Memory.GetMemoryContextForChat() to assemble summary entries across recent periods for AI prompts.

- Web API usage:
  - GET /api/memory/timeline-html with filters to render a hierarchical timeline.
  - GET /api/memory/stats to compute statistics and distributions.
  - GET /api/memory/search for keyword-based results.

**Section sources**
- [Memory.cs:160-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L160-L181)
- [Memory.cs:242-260](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L242-L260)
- [Memory.cs:593-608](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L593-L608)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)
- [MemoryController.cs:403-461](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L403-L461)
- [MemoryController.cs:463-498](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L463-L498)

### Memory Cleanup Procedures
- Delete by time range: Use ITimeStorage.DeleteRange(key, range) to remove entries within a specified time window.
- Delete exact entry: Use ITimeStorage.Delete(key, timestamp) to remove a specific entry.
- Tracing original entries: Use MemoryController’s trace endpoint to retrieve original entries summarized by a given summary entry.

**Section sources**
- [ITimeStorage.cs:70-74](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L70-L74)
- [ITimeStorage.cs:38-42](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L38-L42)
- [MemoryController.cs:523-574](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L523-L574)