# Memory System

<cite>
**Referenced Files in This Document**
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [MemoryTool.cs](file://src/SiliconLife.Default/Tools/MemoryTool.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [MemoryView.cs](file://src/SiliconLife.Default/Web/Views/MemoryView.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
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
This document explains the silicon being memory system: how memories are stored, retrieved, and managed within the framework. It covers the Memory class implementation, time-indexed storage through ITimeStorage integration, memory persistence mechanisms, retrieval algorithms, categorization and access patterns, practical operations, querying techniques, and memory-based decision-making. It also addresses optimization strategies, storage efficiency, memory leak prevention, and integration with AI context management and learning capabilities.

## Project Structure
The memory system spans several layers:
- Core abstractions: Memory, ITimeStorage, IStorage, IncompleteDate
- Persistence backend: FileSystemTimeStorage (file-based time-indexed storage)
- AI integration: ContextManager orchestrates memory compression and memory recording during AI interactions
- Tooling and UI: MemoryTool, MemoryController, MemoryView for programmatic and web-based memory management

```mermaid
graph TB
subgraph "Core"
Memory["Memory<br/>Core memory API"]
ITimeStorage["ITimeStorage<br/>Time-indexed storage interface"]
IStorage["IStorage<br/>Generic storage interface"]
IncompleteDate["IncompleteDate<br/>Flexible time range"]
end
subgraph "Persistence"
FileSystemTimeStorage["FileSystemTimeStorage<br/>File-based time-indexed storage"]
end
subgraph "AI Integration"
ContextManager["ContextManager<br/>AI orchestration and memory compression"]
end
subgraph "Tooling/UI"
MemoryTool["MemoryTool<br/>Programmatic memory tool"]
MemoryController["MemoryController<br/>Web API for memory"]
MemoryView["MemoryView<br/>Web UI for memory"]
end
Memory --> ITimeStorage
ITimeStorage --> IStorage
ITimeStorage --> FileSystemTimeStorage
ContextManager --> Memory
MemoryTool --> Memory
MemoryController --> Memory
MemoryView --> MemoryController
Memory --> IncompleteDate
FileSystemTimeStorage --> IncompleteDate
```

**Diagram sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)

**Section sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)

## Core Components
- Memory: The primary memory API for a silicon being. It stores MemoryEntry objects with time indexing, supports recent retrieval, time-range queries, keyword search, type filtering, statistics, and compression.
- ITimeStorage: Extends IStorage with time-indexed operations. Provides Write/Read/Delete/Query/Search with IncompleteDate ranges and automatic JSON serialization.
- FileSystemTimeStorage: Concrete implementation of ITimeStorage backed by the file system. Organizes entries by time hierarchy and supports efficient range scans.
- IncompleteDate: Represents flexible time ranges (year required, month/day/hour/minute/second optional) enabling wildcard-like queries.
- ContextManager: Integrates memory with AI workflows, including memory compression and recording memory events during chat, tasks, timers, and tool calls.
- MemoryTool, MemoryController, MemoryView: Provide programmatic and web-based access to memory operations.

**Section sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)

## Architecture Overview
The memory system is built around a time-indexed storage abstraction. Memory writes and reads are delegated to ITimeStorage, which is implemented by FileSystemTimeStorage. MemoryEntry encapsulates content, timestamp, related beings, summary flag, type, and keywords. Retrieval is powered by IncompleteDate ranges and keyword/type filters. AI-driven compression and memory recording integrate with ContextManager.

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
+GetByType(type, count)
+GetStatistics()
+ShouldCompress()
+FindLevelToCompress()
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
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data)
+Write(key, timestamp, data)
+Read~T~(key, timestamp)
+Read~T~(key, timestamp)
+Exists(key, timestamp)
+Exists(key, timestamp)
+Delete(key, timestamp)
+Delete(key, timestamp)
+Query~T~(key, range)
+Query~T~(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search~T~(key, keyword, maxCount)
}
class FileSystemTimeStorage {
+Write(key, timestamp, data)
+Read~T~(key, timestamp)
+Exists(key, timestamp)
+Delete(key, timestamp)
+Query~T~(key, range)
+Query~T~(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search~T~(key, keyword, maxCount)
}
class IncompleteDate {
+int Year
+int? Month
+int? Day
+int? Hour
+int? Minute
+int? Second
+Matches(dateTime)
+GetRange(refMonth)
+CompareTo(other)
+ToString()
}
Memory --> ITimeStorage : "uses"
Memory --> MemoryEntry : "stores"
Memory --> MemoryStatistics : "returns"
ITimeStorage <|.. FileSystemTimeStorage : "implements"
MemoryEntry --> IncompleteDate : "uses"
FileSystemTimeStorage --> IncompleteDate : "resolves"
```

**Diagram sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)

## Detailed Component Analysis

### Memory Class
The Memory class is the central API for a silicon being’s memory. It:
- Stores entries via ITimeStorage with a fixed storage key
- Adds entries with current or specified timestamps
- Adds compression summary entries at time levels
- Retrieves recent entries progressively widening time windows
- Queries by time range, retrieves all entries, and performs keyword and type filtering
- Computes statistics and determines compression readiness
- Exposes helpers to find compression candidates and retrieve entries for compression

Key behaviors:
- Add(content, relatedBeings): Creates a MemoryEntry with current timestamp and saves it.
- Add(timestamp, content, relatedBeings): Creates a MemoryEntry with a specified IncompleteDate timestamp and saves it.
- AddSummary(level, content): Creates a summary entry at the resolved level and marks it as a summary.
- GetRecent(count): Attempts today, month, year, then all to gather recent entries.
- Query(range, count): Returns entries within a time range, ordered by timestamp descending.
- QueryAll(count): Returns all entries ordered by timestamp descending.
- Search(keyword, count): Performs case-insensitive search across content and keywords.
- GetByType(type, count): Filters entries by type.
- GetStatistics(): Returns total entries and oldest/newest timestamps.
- ShouldCompress()/FindLevelToCompress(): Determines if and where compression is needed.
- GetEntriesForCompression(count): Retrieves entries eligible for compression.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Memory as "Memory"
participant Storage as "ITimeStorage"
participant FS as "FileSystemTimeStorage"
Caller->>Memory : Add(content, relatedBeings?)
Memory->>Memory : Create MemoryEntry with timestamp
Memory->>Storage : Write(storageKey, timestamp, entry)
Storage->>FS : Write(...)
FS-->>Storage : OK
Storage-->>Memory : OK
Memory-->>Caller : MemoryEntry
```

**Diagram sources**
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

**Section sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)

### ITimeStorage and FileSystemTimeStorage
ITimeStorage defines time-indexed operations:
- Write/Read/Delete with exact timestamps and IncompleteDate
- Query by key/range and across all keys
- Count and DeleteRange
- Search across content and keywords

FileSystemTimeStorage implements ITimeStorage:
- Stores each record as a single-line JSON file named by second under a hierarchical path by year/month/day/hour/minute/second.
- Supports upsert by replacing lines with matching Id in the same file.
- Resolves IncompleteDate to a concrete DateTime for writing.
- Parses file paths to extract timestamps for range matching.
- Provides reader/writer locks for thread-safe operations.
- Implements Search by reflection against Content and Keywords properties.

```mermaid
flowchart TD
Start(["Write<T>(key, IncompleteDate, data)"]) --> Resolve["ResolveTimestamp(level)"]
Resolve --> GetPath["GetTimeFilePath(key, resolved)"]
GetPath --> Ensure["EnsureDirectory(filePath)"]
Ensure --> Upsert["WriteSingleLine(filePath, data)"]
Upsert --> End(["Done"])
```

**Diagram sources**
- [ITimeStorage.cs:14-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L14-L105)
- [FileSystemTimeStorage.cs:151-165](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L151-L165)
- [FileSystemTimeStorage.cs:388-429](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L388-L429)

**Section sources**
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

### IncompleteDate
IncompleteDate represents flexible time ranges:
- Year is required; month/day/hour/minute/second are optional
- Matches(DateTime) checks if a concrete DateTime fits the range
- GetRange(refMonth) computes inclusive start/end bounds
- CompareTo orders ranges from coarsest to finest granularity

This enables expressive queries like “any moment in April 2026” or “all seconds within a minute.”

**Section sources**
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)

### AI Integration and Memory Compression
ContextManager orchestrates memory compression and memory recording:
- ThinkOnMemoryCompress: Detects compression level, builds a prompt with concatenated entries, calls AI Generate to produce a summary, and adds a summary entry at the resolved level.
- Recording memory events: During chat, tasks, and timers, ContextManager records localized memory events to the silicon being’s memory.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant Mem as "Memory"
participant AI as "AI Client"
CM->>Mem : FindLevelToCompress()
Mem-->>CM : (level, entries)
CM->>AI : Generate(systemPrompt, userPrompt)
AI-->>CM : AIResponse(content)
CM->>Mem : AddSummary(level, "[level] Compression] content")
Mem-->>CM : OK
```

**Diagram sources**
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [Memory.cs:325-389](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L325-L389)
- [Memory.cs:221-234](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L221-L234)

**Section sources**
- [ContextManager.cs:947-1009](file://src/SiliconLife.Core/AI/ContextManager.cs#L947-L1009)
- [Memory.cs:325-389](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L325-L389)
- [Memory.cs:221-234](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L221-L234)

### Tooling and Web Access
- MemoryTool: Provides actions to add, get recent, query by time range, and get statistics.
- MemoryController: Exposes REST endpoints for listing, detail, stats, search, and tracing summaries.
- MemoryView: Renders a web UI for browsing and paginating memories, filtering by type or keyword, and viewing statistics.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant MC as "MemoryController"
participant Mem as "Memory"
UI->>MC : GET /api/memory/list?beingId&pageSize&page&type|keyword
MC->>Mem : QueryAll()/GetByType()/Search()
Mem-->>MC : List<MemoryEntry>
MC-->>UI : JSON with items and pagination
```

**Diagram sources**
- [MemoryController.cs:62-126](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L62-L126)
- [Memory.cs:281-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L281-L287)
- [Memory.cs:440-452](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L440-L452)
- [Memory.cs:417-432](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L417-L432)

**Section sources**
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)

## Dependency Analysis
- Memory depends on ITimeStorage for persistence and retrieval.
- ITimeStorage is implemented by FileSystemTimeStorage.
- IncompleteDate is used by both Memory and FileSystemTimeStorage for time resolution and matching.
- ContextManager depends on Memory for compression and recording.
- MemoryTool, MemoryController, and MemoryView depend on Memory for operations.

```mermaid
graph LR
Memory --> ITimeStorage
ITimeStorage --> FileSystemTimeStorage
Memory --> IncompleteDate
FileSystemTimeStorage --> IncompleteDate
ContextManager --> Memory
MemoryTool --> Memory
MemoryController --> Memory
MemoryView --> MemoryController
```

**Diagram sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)

**Section sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ContextManager.cs:953-997](file://src/SiliconLife.Core/AI/ContextManager.cs#L953-L997)
- [MemoryTool.cs:21-237](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L237)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [MemoryView.cs:18-203](file://src/SiliconLife.Default/Web/Views/MemoryView.cs#L18-L203)

## Performance Considerations
- Time-indexed storage: FileSystemTimeStorage organizes files by year/month/day/hour/minute/second, enabling efficient range scans and deletions. This reduces filesystem traversal overhead compared to flat-file storage.
- JSON serialization: Single-line JSON per record minimizes parsing overhead; upsert logic replaces matching entries by Id within a file.
- Reader-writer locks: Protect concurrent reads/writes to prevent corruption and improve throughput.
- Query ordering: Results are sorted ascending by timestamp internally; callers receive descending order to present newest-first.
- Compression: Periodic compression reduces storage footprint and improves query performance by summarizing older entries while retaining originals.
- Keyword search: Reflection-based search across Content and Keywords fields; consider indexing strategies for large datasets.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing Memory system: Ensure the silicon being has a Memory instance injected via SiliconBeingBase.TimeStorage and Memory initialization.
- Time mismatch errors: Verify IncompleteDate construction and range boundaries; use GetRange to compute inclusive bounds.
- Search returns empty: Ensure entries have populated Content or Keywords; search is case-insensitive.
- Compression not triggered: Confirm ShouldCompress indicates true and FindLevelToCompress returns a non-null level with entries.
- File system errors: Check directory permissions and ensure base directory exists; FileSystemTimeStorage creates missing directories automatically.

**Section sources**
- [SiliconBeingBase.cs:99-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L99-L121)
- [FileSystemTimeStorage.cs:41-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L41-L43)
- [Memory.cs:311-319](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L311-L319)
- [Memory.cs:325-389](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L325-L389)

## Conclusion
The silicon being memory system provides a robust, time-indexed persistence layer with flexible querying, keyword and type filtering, and AI-driven compression. It integrates tightly with AI workflows to capture meaningful memory events and optimize storage. The modular design separates concerns between storage, retrieval, and AI orchestration, enabling extensibility and maintainability.