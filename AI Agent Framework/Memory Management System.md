# Memory Management System

<cite>
**Referenced Files in This Document**
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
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
This document explains the memory management system for silicon beings, focusing on how memories are created, stored, queried, compressed, and automatically faded over time. It covers:
- The Memory class architecture for storing and retrieving memory entries
- Time-indexed storage via ITimeStorage with hierarchical timestamps
- Automatic memory fading through MemoryFadeService
- Memory operations (add, query, delete), temporal queries, search, and compression
- Persistence strategies using file-based and SpeedyPack-backed storages
- Practical examples for creating, retrieving, and managing memories
- Optimization, retention policies, and performance tuning recommendations

## Project Structure
The memory subsystem spans core domain logic, persistence interfaces and implementations, a periodic fading service, tooling, and web APIs.

```mermaid
graph TB
subgraph "Core"
M["Memory"]
MSvc["MemoryFadeService"]
SB["SiliconBeingBase"]
end
subgraph "Persistence"
ITI["ITimeStorage"]
FTS["FileSystemTimeStorage"]
STS["SpeedyTimeStorage"]
end
subgraph "Integration"
Tool["MemoryTool"]
API["MemoryController"]
end
SB --> M
M --> ITI
ITI --> FTS
ITI --> STS
MSvc --> M
Tool --> M
API --> M
```

**Diagram sources**
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)
- [MemoryTool.cs:25-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L134)
- [MemoryController.cs:19-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L56)

**Section sources**
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)
- [MemoryTool.cs:25-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L134)
- [MemoryController.cs:19-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L56)

## Core Components
- MemoryEntry: A single memory record with content, timestamp, related beings, type, keywords, access metrics, importance, decay rate, and state.
- Memory: Orchestrates add/query/search/compression/fading operations against ITimeStorage.
- ITimeStorage: Time-indexed storage interface supporting hierarchical timestamps and level-aware queries.
- FileSystemTimeStorage: File-system implementation mapping timestamps to nested directories and JSON files.
- SpeedyTimeStorage: High-performance adapter backed by SpeedyPack archives.
- MemoryFadeService: Periodic tick-driven service applying decay and archiving across all beings.
- SiliconBeingBase: Exposes per-being Memory instance and TimeStorage.
- MemoryTool: Tool actions to add/recent/query/stats memories.
- MemoryController: Web endpoints for listing, searching, stats, timeline, and trace.

Key responsibilities:
- Memory: business logic for lifecycle, decay, compression, and context retrieval
- ITimeStorage: persistence abstraction with time-range and level semantics
- Storage implementations: concrete IO strategies
- Services and tools: automation and user-facing access points

**Section sources**
- [Memory.cs:45-152](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L45-L152)
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)
- [MemoryTool.cs:25-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L134)
- [MemoryController.cs:19-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L56)

## Architecture Overview
The system is layered:
- Domain layer: Memory and MemoryEntry define data and behavior
- Persistence layer: ITimeStorage abstracts storage; two implementations provided
- Automation layer: MemoryFadeService periodically applies decay/archival
- Integration layer: Tools and Web controllers expose operations

```mermaid
classDiagram
class MemoryEntry {
+Guid Id
+string Content
+IncompleteDate Timestamp
+Guid[] RelatedBeings
+bool IsSummary
+string? Type
+string[] Keywords
+DateTime? LastAccessTime
+int AccessCount
+double Importance
+double DecayRate
+MemoryState State
+RecordAccess() void
+AddRelatedBeing(beingId) void
}
class Memory {
-ITimeStorage _timeStorage
-string _storageKey
+Add(content, relatedBeings) MemoryEntry
+Add(timestamp, content, relatedBeings) MemoryEntry
+AddSummary(level, content) MemoryEntry
+GetRecent(count) MemoryEntry[]
+Query(range, count) MemoryEntry[]
+QueryAll(count) MemoryEntry[]
+Search(keyword, count) MemoryEntry[]
+GetStatistics() MemoryStatistics
+ApplyDecay() int
+ArchiveFadingMemories() int
+ShouldCompress(out compressData) bool
+FindLevelToCompress() ?(level, entries)
+GetMemoryContextForChat() MemoryEntry[]
}
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data) void
+Read(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query(key, range) TimeEntry[]T~~
+Query(range) TimeEntry[]T~~
+QueryLatest(key, limit) TimeEntry[]T~~
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search(key, keyword, maxCount) TimeEntry[]T~~
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+HasSummary(key, timestamp, selector) bool
+QueryWithLevel(key, level) TimeEntry[]T~~
}
class FileSystemTimeStorage
class SpeedyTimeStorage
class MemoryFadeService {
+OnTick(deltaTime) void
+TriggerDecayNow() void
+GetAllBeingsStateStatistics() Dict
}
class SiliconBeingBase {
+Memory? Memory
+ITimeStorage? TimeStorage
}
Memory --> ITimeStorage : "uses"
FileSystemTimeStorage ..|> ITimeStorage
SpeedyTimeStorage ..|> ITimeStorage
MemoryFadeService --> Memory : "invokes"
SiliconBeingBase --> Memory : "owns"
```

**Diagram sources**
- [Memory.cs:45-152](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L45-L152)
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)

## Detailed Component Analysis

### Memory Class
Responsibilities:
- Add original or summary entries at specific timestamps
- Query recent/all/time-ranged entries with access tracking
- Search by keyword across content and keywords
- Compute statistics and state distributions
- Apply exponential decay and classify states
- Archive fading memories
- Determine compression needs and locate levels to compress
- Build chat context from summaries

Important behaviors:
- Access tracking: every read increments LastAccessTime and AccessCount and persists updates
- Decay: importance decays exponentially based on days since last access and DecayRate; state transitions occur when thresholds cross
- Compression discovery: scans year/month/day/hour/minute hierarchies to find the most precise uncompressed level and returns its child summaries or raw entries

```mermaid
flowchart TD
Start([Function Entry]) --> CheckEmpty["Check earliest timestamp"]
CheckEmpty --> Empty{"Any entries?"}
Empty --> |No| ReturnNull["Return null (no compression needed)"]
Empty --> |Yes| IterateYears["Iterate years from earliest to now"]
IterateYears --> YearCheck["Year already summarized?"]
YearCheck --> |Yes| NextYear["Skip to next year"]
YearCheck --> |No| IterateMonths["Iterate months in year"]
IterateMonths --> MonthCheck["Month already summarized?"]
MonthCheck --> |Yes| NextMonth["Skip to next month"]
MonthCheck --> |No| IterateDays["Iterate days in month"]
IterateDays --> DayCheck["Day already summarized?"]
DayCheck --> |Yes| NextDay["Skip to next day"]
DayCheck --> |No| IterateHours["Iterate hours in day"]
IterateHours --> HourCheck["Hour already summarized?"]
HourCheck --> |Yes| NextHour["Skip to next hour"]
HourCheck --> |No| IterateMinutes["Iterate minutes in hour"]
IterateMinutes --> FoundUncompressed["Found minute without summary<br/>and has entries?"]
FoundUncompressed --> |Yes| ReturnMinute["Return (minuteLevel, entries)"]
FoundUncompressed --> |No| Backtrack["Backtrack to parent summaries if any"]
Backtrack --> ReturnParent["Return (parentLevel, summaries)"]
NextYear --> IterateYears
NextMonth --> IterateMonths
NextDay --> IterateDays
NextHour --> IterateHours
```

**Diagram sources**
- [Memory.cs:530-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L754)

Operational highlights:
- Recent retrieval strategy progressively widens time windows (today → month → year → all)
- Search updates access metrics for matched results
- Chat context builder drills down completed periods and loads summaries at each level

**Section sources**
- [Memory.cs:240-324](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L240-L324)
- [Memory.cs:332-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L332-L380)
- [Memory.cs:406-461](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L406-L461)
- [Memory.cs:469-523](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L469-L523)
- [Memory.cs:530-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L754)
- [Memory.cs:806-834](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L806-L834)
- [Memory.cs:842-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L842-L922)

### Time-Indexed Storage (ITimeStorage and Implementations)
Design:
- Hierarchical timestamps map to directory/file paths
- Supports exact reads, range queries, latest N, counts, deletes, searches, and level-aware queries
- HasSummary enables checking whether a location contains summaries

FilesystemTimeStorage:
- Path format: key/yyyy/MM/dd/HH/mm/ss.json
- Upsert by Id within a file; multiple records per file supported
- Thread-safe via ReaderWriterLockSlim
- Provides efficient QueryWithLevel by expanding to next finer level

SpeedyTimeStorage:
- Same logical path scheme but backed by SpeedyPack archives
- Array-per-file model with upsert by Id
- Optimized enumeration and extreme timestamp discovery

```mermaid
sequenceDiagram
participant Caller as "Client"
participant Mem as "Memory"
participant TS as "ITimeStorage"
participant Impl as "FileSystemTimeStorage / SpeedyTimeStorage"
Caller->>Mem : Add(content)
Mem->>Mem : Create MemoryEntry(now)
Mem->>TS : Write("memory", timestamp, entry)
TS->>Impl : Persist to path/key/yyyy/MM/dd/HH/mm/ss.json
Impl-->>TS : OK
TS-->>Mem : OK
Mem-->>Caller : MemoryEntry
Caller->>Mem : Query(range, count)
Mem->>TS : Query("memory", range)
TS->>Impl : Scan files matching range
Impl-->>TS : List<TimeEntry<MemoryEntry>>
TS-->>Mem : Ordered list
Mem->>Mem : RecordAccess() + Save(entry) for each
Mem-->>Caller : TopN entries
```

**Diagram sources**
- [Memory.cs:240-300](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L240-L300)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:169-273](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L273)
- [SpeedyTimeStorage.cs:210-249](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L210-L249)

**Section sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [FileSystemTimeStorage.cs:246-384](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246-L384)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [SpeedyTimeStorage.cs:237-310](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L237-L310)

### Memory Fade Service
Behavior:
- Runs on MainLoop tick interval (default 1 hour)
- Iterates all beings, applies decay and auto-archives fading memories
- Tracks cycle counts and total state changes
- Provides manual trigger and global statistics aggregation

```mermaid
sequenceDiagram
participant Loop as "MainLoop"
participant Svc as "MemoryFadeService"
participant BM as "BeingManager"
participant Being as "SiliconBeingBase"
participant Mem as "Memory"
Loop->>Svc : OnTick(deltaTime)
Svc->>BM : GetAllBeings()
loop For each being
Svc->>Being : Get Memory
alt Memory available
Svc->>Mem : ApplyDecay()
Mem-->>Svc : changedCount
Svc->>Mem : ArchiveFadingMemories()
Mem-->>Svc : archivedCount
else No memory
Svc-->>Svc : skip
end
end
Svc-->>Loop : Log totals
```

**Diagram sources**
- [MemoryFadeService.cs:49-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L49-L82)
- [Memory.cs:469-523](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L469-L523)
- [Memory.cs:442-461](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L442-L461)

**Section sources**
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)

### Integration Points: Tools and Web API
- MemoryTool exposes actions: add, recent, query, stats
- MemoryController provides endpoints for listing, filtering, search, stats, timeline HTML, and tracing summaries to originals

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "MemoryTool"
participant Being as "SiliconBeingBase"
participant Mem as "Memory"
User->>Tool : Execute(action="add", content=...)
Tool->>Being : Get Memory
Being-->>Tool : Memory
Tool->>Mem : Add(content)
Mem-->>Tool : MemoryEntry
Tool-->>User : Success result
User->>Tool : Execute(action="query", year=..., max_results=...)
Tool->>Mem : Query(range, maxResults)
Mem-->>Tool : List<MemoryEntry>
Tool-->>User : Formatted results
```

**Diagram sources**
- [MemoryTool.cs:106-208](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L106-L208)
- [Memory.cs:240-300](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L240-L300)
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)

**Section sources**
- [MemoryTool.cs:25-241](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L241)
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [MemoryController.cs:624-659](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L624-L659)
- [MemoryController.cs:564-622](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L564-L622)

## Dependency Analysis
Coupling and cohesion:
- Memory depends only on ITimeStorage, enabling pluggable persistence
- Storage implementations encapsulate IO details and concurrency control
- MemoryFadeService orchestrates cross-being maintenance without direct knowledge of storage internals
- Tools and controllers depend on Memory’s public API, not storage specifics

Potential circular dependencies:
- None observed; layers are cleanly separated

External integrations:
- SpeedyPack via SpeedyTimeStorage for compact archival storage
- MainLoop and BeingManager via MemoryFadeService

```mermaid
graph LR
Memory --> ITimeStorage
ITimeStorage --> FileSystemTimeStorage
ITimeStorage --> SpeedyTimeStorage
MemoryFadeService --> Memory
MemoryTool --> Memory
MemoryController --> Memory
SiliconBeingBase --> Memory
```

**Diagram sources**
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [MemoryTool.cs:25-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L134)
- [MemoryController.cs:19-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L56)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)

**Section sources**
- [Memory.cs:200-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L200-L320)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L182)
- [SpeedyTimeStorage.cs:29-211](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L211)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [MemoryTool.cs:25-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L25-L134)
- [MemoryController.cs:19-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L56)
- [SiliconBeingBase.cs:142-157](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L142-L157)

## Performance Considerations
- Prefer SpeedyTimeStorage for high-throughput scenarios due to archive-backed storage and optimized enumeration
- Use QueryWithLevel and ShouldCompress/FindLevelToCompress to maintain hierarchical summaries and reduce scan costs
- Limit result sets with count parameters to avoid loading entire histories into memory
- Leverage Search with maxCount to cap expensive full-text scans
- Batch writes where possible; both storages support multiple records per timestamp file
- Monitor decay cycles; consider adjusting tick intervals or DecayRate to balance freshness vs. churn
- Avoid unnecessary saves: Memory already persists after access updates; do not duplicate writes

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Missing beingId in API calls: Ensure beingId is provided for list/search/stats/timeline endpoints
- Memory system not available: Verify being.Memory is initialized and TimeStorage is set
- Empty results: Confirm time ranges and filters; use QueryAll to validate presence
- Slow queries: Reduce scope with narrower ranges or limits; enable compression to reduce dataset size
- Stale summaries: Run compression checks and create summaries for completed periods

Operational tips:
- Use TriggerDecayNow for testing decay/archival flows
- Inspect state statistics per being to understand distribution across Active/Cold/Fading/Archived
- Validate that summaries exist at expected levels before building chat context

**Section sources**
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [MemoryController.cs:624-659](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L624-L659)
- [MemoryFadeService.cs:84-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L84-L118)

## Conclusion
The memory system combines a clear domain model with flexible, time-indexed persistence and automated lifecycle management. Memory handles creation, querying, search, decay, and compression orchestration, while ITimeStorage abstracts storage backends. MemoryFadeService ensures long-term retention policies are enforced. With two storage implementations, the system balances readability and performance. Proper use of time ranges, limits, and compression yields scalable memory operations suitable for long-running silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Concrete Usage Examples

- Create a memory
  - Via tool: action=add, content="..."
  - Via API: POST to appropriate endpoint (tool-driven flow shown above)
  - Internally: Memory.Add creates an entry with current timestamp and persists it

- Retrieve recent memories
  - Via tool: action=recent, max_results=N
  - Internally: Memory.GetRecent progressively widens time windows until enough results are found

- Temporal query
  - Via tool: action=query, year=YYYY[, month, day, hour, minute, second], max_results=N
  - Internally: Memory.Query builds an IncompleteDate range and fetches matching entries

- Search
  - Via tool or API: provide keyword and optional maxResults
  - Internally: Memory.Search scans content and keywords, updating access metrics

- Manage state and retention
  - Decay and archive: MemoryFadeService runs periodically to apply decay and archive fading memories
  - Statistics: Memory.GetStatistics and GetStateStatistics provide overview and distribution

- Compression and context
  - Check need: Memory.ShouldCompress(out compressData)
  - Find level: Memory.FindLevelToCompress() returns the most precise uncompressed level and its children
  - Chat context: Memory.GetMemoryContextForChat() drills down completed periods and loads summaries

**Section sources**
- [MemoryTool.cs:106-208](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L106-L208)
- [Memory.cs:240-324](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L240-L324)
- [Memory.cs:332-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L332-L380)
- [Memory.cs:469-523](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L469-L523)
- [Memory.cs:530-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L754)
- [Memory.cs:842-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L842-L922)
- [MemoryFadeService.cs:49-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L49-L82)