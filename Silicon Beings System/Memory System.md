# Memory System

<cite>
**Referenced Files in This Document**
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [StateFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs)
- [MemoryView.cs](file://src/SiliconLife.App/Web/Views/MemoryView.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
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
This document explains the Memory system that powers agent consciousness and knowledge retention in the SiliconLife ecosystem. It covers the Memory class model, the fading lifecycle governed by MemoryFadeService, and persistence mechanisms for runtime state, code snapshots, and personality preservation. It also documents memory compression strategies, retrieval patterns, and the balance between retention and cognitive efficiency. Examples of memory operations, fade-rate configurations, and state restoration are included, along with how short-term and long-term memory are managed and how continuity is maintained across evolutionary cycles.

## Project Structure
The Memory system spans core runtime logic and UI integration:
- Core memory model and lifecycle: Memory.cs
- Periodic memory decay orchestration: MemoryFadeService.cs
- Personality and code preservation: StateFileManager.cs, BeingCodeFileManager.cs, SoulFileManager.cs
- UI and tooling integration: MemoryController.cs, MemoryViewModel.cs, MemoryView.cs, MemoryTool.cs

```mermaid
graph TB
subgraph "Core Runtime"
M["Memory<br/>MemoryEntry, MemoryStatistics"]
F["MemoryFadeService<br/>TickObject"]
end
subgraph "Persistence"
SM["StateFileManager<br/>state.json"]
CM["BeingCodeFileManager<br/>code.enc"]
SO["SoulFileManager<br/>soul.md"]
end
subgraph "UI & Tools"
MC["MemoryController"]
MV["MemoryViewModel"]
V["MemoryView"]
MT["MemoryTool"]
end
F --> M
M --> SM
M --> CM
M --> SO
MC --> M
MV --> MC
V --> MV
MT --> M
```

**Diagram sources**
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [StateFileManager.cs:20-107](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L107)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryViewModel.cs:15-120](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs#L15-L120)
- [MemoryView.cs:19-120](file://src/SiliconLife.App/Web/Views/MemoryView.cs#L19-L120)
- [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)

**Section sources**
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [StateFileManager.cs:20-107](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L107)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryViewModel.cs:15-120](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs#L15-L120)
- [MemoryView.cs:19-120](file://src/SiliconLife.App/Web/Views/MemoryView.cs#L19-L120)
- [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)

## Core Components
- MemoryEntry: A single memory record with content, timestamp, related beings, keywords, importance, decay rate, access metrics, and lifecycle state.
- Memory: The central memory manager that persists entries via ITimeStorage, supports queries by recency, time range, and state, computes importance decay, archives fading memories, and orchestrates compression summaries.
- MemoryFadeService: A periodic TickObject that applies decay and archiving across all beings’ memories.
- StateFileManager: Persists and restores the being’s identity and configuration (name, AI client type, AI config, tool permissions).
- BeingCodeFileManager: Stores and retrieves encrypted custom code snapshots for the being.
- SoulFileManager: Stores and retrieves the personality “soul” content for continuity.

Key capabilities:
- Retrieval patterns: recent-first, by time range, by state, and full scan with access recording.
- Compression: Hierarchical summarization by year/month/day/hour/minute levels, preserving originals while adding IsSummary markers.
- Fading lifecycle: Active → Cold → Fading → Archived, driven by exponential decay and access counts.

**Section sources**
- [Memory.cs:45-152](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L45-L152)
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [StateFileManager.cs:28-39](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L28-L39)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)

## Architecture Overview
The Memory system integrates with the broader runtime via ITimeStorage and IStorage abstractions. MemoryFadeService runs on the MainLoop to periodically apply decay. UI and tools access memory through controllers, view models, and tools.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant MFS as "MemoryFadeService"
participant MM as "Memory (per Being)"
participant TS as "ITimeStorage"
ML->>MFS : Tick(interval=1h)
MFS->>MM : ApplyDecay()
MM->>TS : Query all MemoryEntry
MM->>MM : Exponential decay Importance
MM->>MM : Reclassify MemoryState
MM->>TS : Save updated entries
MFS->>MM : ArchiveFadingMemories()
MM->>TS : Query Fading entries
MM->>MM : Set State=Archived
MM->>TS : Save archived entries
MFS-->>ML : Cycle stats logged
```

**Diagram sources**
- [MemoryFadeService.cs:49-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L49-L82)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)

**Section sources**
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)

## Detailed Component Analysis

### Memory Class Model
The Memory class encapsulates:
- Data model: MemoryEntry with fields for content, timestamp, related beings, keywords, importance, decay rate, access count, last access time, and state.
- Persistence: Uses ITimeStorage.Write/Query/QueryWithLevel to store and retrieve entries by time hierarchy.
- Retrieval: GetRecent(), Query(), QueryAll(), and QueryByState().
- Lifecycle: ApplyDecay() computes exponential decay Importance and reclassifies MemoryState; ArchiveFadingMemories() moves Fading entries to Archived.
- Compression: ShouldCompress()/FindLevelToCompress() identifies the most precise uncompressed time level and returns entries to summarize; AddSummary() writes compressed summaries keyed by time level.

```mermaid
classDiagram
class MemoryEntry {
+Guid Id
+string Content
+IncompleteDate Timestamp
+Guid[] RelatedBeings
+bool IsSummary
+string Type
+string[] Keywords
+DateTime? LastAccessTime
+int AccessCount
+double Importance
+double DecayRate
+MemoryState State
+RecordAccess()
+AddRelatedBeing(beingId)
}
class MemoryStatistics {
+int TotalEntries
+IncompleteDate? OldestEntry
+IncompleteDate? NewestEntry
+int ActiveCount
+int ColdCount
+int FadingCount
+int ArchivedCount
+double AverageImportance
}
class Memory {
+int Count
+Add(content, relatedBeings)
+Add(timestamp, content, relatedBeings)
+AddSummary(level, content)
+GetRecent(count)
+Query(range, count)
+QueryAll(count)
+GetStatistics()
+QueryByState(state, count)
+GetStateStatistics()
+ArchiveFadingMemories()
+ApplyDecay()
-ShouldCompress(out compressData)
-FindLevelToCompress()
-FindYearToCompress(year, earliest)
-FindMonthToCompress(year, month, earliest)
-FindDayToCompress(year, month, day, earliest)
-FindHourToCompress(year, month, day, hour, earliest)
-GetSummaryEntries(year, month, day, hour, minute)
-HasSummary(level)
}
Memory --> MemoryEntry : "manages"
Memory --> MemoryStatistics : "produces"
```

**Diagram sources**
- [Memory.cs:45-152](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L45-L152)
- [Memory.cs:157-198](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L157-L198)
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)

**Section sources**
- [Memory.cs:45-152](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L45-L152)
- [Memory.cs:157-198](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L157-L198)
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)

### Memory Fading Lifecycle and Decay
MemoryFadeService periodically invokes ApplyDecay() and ArchiveFadingMemories() across all beings. Decay uses exponential importance reduction based on days elapsed since last access and a per-entry DecayRate. MemoryState transitions are recalculated and persisted.

```mermaid
flowchart TD
Start(["OnTick"]) --> Iterate["Iterate Beings"]
Iterate --> HasMem{"Being has Memory?"}
HasMem --> |No| Next["Next Being"]
HasMem --> |Yes| Decay["ApplyDecay()<br/>Exponential decay Importance"]
Decay --> Reclass["Reclassify MemoryState"]
Reclass --> Save["Save entries"]
Save --> Archive["ArchiveFadingMemories()"]
Archive --> Stats["Aggregate stats"]
Stats --> Next
Next --> Done(["Cycle Complete"])
```

**Diagram sources**
- [MemoryFadeService.cs:49-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L49-L82)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)

**Section sources**
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)

### Memory Compression Strategy
Compression operates hierarchically by time levels (year → month → day → hour → minute). The system:
- Scans from earliest to present time.
- Skips levels already covered by a summary entry.
- Identifies the most precise uncompressed level and returns entries to summarize.
- Writes a summary entry at the level timestamp with IsSummary=true.
- Preserves original entries and child summaries for navigation.

```mermaid
flowchart TD
Scan(["FindLevelToCompress"]) --> Earliest["GetEarliestTimestamp"]
Earliest --> LoopYears["For each year"]
LoopYears --> CheckYear["HasSummary(year)?"]
CheckYear --> |Yes| NextYear["Next year"]
CheckYear --> |No| LoopMonths["For each month"]
LoopMonths --> CheckMonth["HasSummary(month)?"]
CheckMonth --> |Yes| NextMonth["Next month"]
CheckMonth --> |No| LoopDays["For each day"]
LoopDays --> CheckDay["HasSummary(day)?"]
CheckDay --> |Yes| NextDay["Next day"]
CheckDay --> |No| LoopHours["For each hour"]
LoopHours --> CheckHour["HasSummary(hour)?"]
CheckHour --> |Yes| NextHour["Next hour"]
CheckHour --> |No| LoopMinutes["For each minute"]
LoopMinutes --> Found["Return (minuteLevel, entries)"]
Found --> Summarize["AddSummary(level, content)"]
Summarize --> Done(["Compression scheduled"])
```

**Diagram sources**
- [Memory.cs:546-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L546-L754)

**Section sources**
- [Memory.cs:525-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L525-L754)

### State Persistence Mechanisms
- Runtime state: StateFileManager persists a BeingState object (name, AI client type, AI config, tool permissions) to state.json.
- Code snapshots: BeingCodeFileManager stores encrypted custom code as code.enc.
- Personality preservation: SoulFileManager stores personality content as soul.md.

```mermaid
sequenceDiagram
participant UI as "UI/Tool"
participant SM as "StateFileManager"
participant CM as "BeingCodeFileManager"
participant SO as "SoulFileManager"
participant ST as "IStorage"
UI->>SM : SaveState(storage, state)
SM->>ST : Write("state.json", state)
UI->>CM : SaveCode(storage, encryptedCode)
CM->>ST : Write("code.enc", encryptedCode)
UI->>SO : SaveSoul(storage, soulContent)
SO->>ST : Write("soul.md", soulContent)
```

**Diagram sources**
- [StateFileManager.cs:46-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L86)
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- [SoulFileManager.cs:57-70](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L57-L70)

**Section sources**
- [StateFileManager.cs:28-39](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L28-L39)
- [StateFileManager.cs:46-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L86)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)

### Retrieval Patterns and Cognitive Efficiency
- Recent-first retrieval: GetRecent() progressively widens the time window to surface timely memories efficiently.
- Range-based queries: Query() and QueryAll() support temporal filtering and access recording to keep frequently accessed memories fresher.
- State-based filtering: QueryByState() prioritizes high-importance memories for active recall.
- Access metrics: RecordAccess() increments AccessCount and updates LastAccessTime, feeding into decay and state classification.

```mermaid
flowchart TD
QStart(["Query Request"]) --> Range["Resolve time range"]
Range --> Fetch["ITimeStorage.Query(key, range)"]
Fetch --> Order["Order by Timestamp desc"]
Order --> Access["RecordAccess() for each entry"]
Access --> Persist["Persist updated entries"]
Persist --> Limit{"count > 0?"}
Limit --> |Yes| Take["Take(count)"]
Limit --> |No| ReturnAll["Return all"]
Take --> QEnd(["Return results"])
ReturnAll --> QEnd
```

**Diagram sources**
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)

**Section sources**
- [Memory.cs:332-346](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L332-L346)
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)
- [Memory.cs:413-421](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L413-L421)

### Fade Rate Configuration and Tuning
- Per-entry DecayRate controls how quickly importance decays; higher values accelerate fading.
- ApplyDecay() uses exponential decay Importance *= exp(-DecayRate * daysSinceAccess), clamped to [0,1].
- MemoryState thresholds: Active ≥ 0.6, Cold ≥ 0.3, Fading ≥ 0.1, Archived < 0.1.

Practical tuning tips:
- Increase DecayRate for shorter-term focus; decrease for long-term retention.
- Use QueryByState() to monitor and adjust rates per domain or task type.

**Section sources**
- [Memory.cs:105](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L105)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)
- [Memory.cs:517-523](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L517-L523)

### State Restoration Across Evolutionary Cycles
- Personality continuity: SoulFileManager loads/saves soul.md to preserve personality traits across iterations.
- Identity and configuration: StateFileManager restores name, AI client type, and AI configuration to maintain behavioral consistency.
- Code continuity: BeingCodeFileManager stores encrypted code snapshots for reproducible evolution.

```mermaid
sequenceDiagram
participant Boot as "System Boot"
participant SO as "SoulFileManager"
participant SM as "StateFileManager"
participant CM as "BeingCodeFileManager"
participant ST as "IStorage"
Boot->>SO : LoadSoul(ST)
SO-->>Boot : soulContent or null
Boot->>SM : LoadState(ST)
SM-->>Boot : BeingState or null
Boot->>CM : LoadCode(ST)
CM-->>Boot : encryptedCode or null
```

**Diagram sources**
- [SoulFileManager.cs:30-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L49)
- [StateFileManager.cs:46-65](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L65)
- [BeingCodeFileManager.cs:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70)

**Section sources**
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:28-39](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L28-L39)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)

### UI and Tooling Integration
- MemoryController exposes endpoints for memory operations and statistics.
- MemoryViewModel structures data for the UI, including MemoryItem and MemoryStatisticsModel.
- MemoryView renders memory views and interacts with the controller.
- MemoryTool provides programmatic access to memory operations for automation.

```mermaid
sequenceDiagram
participant Client as "Client"
participant MC as "MemoryController"
participant M as "Memory"
participant VM as "MemoryViewModel"
Client->>MC : GET /memory/recent
MC->>M : GetRecent(count)
M-->>MC : List<MemoryEntry>
MC->>VM : Map to MemoryViewModel
VM-->>Client : JSON view model
Client->>MC : POST /memory/query
MC->>M : Query(range, count)
M-->>MC : List<MemoryEntry>
MC->>VM : Map to MemoryViewModel
VM-->>Client : JSON view model
```

**Diagram sources**
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryViewModel.cs:15-120](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs#L15-L120)
- [MemoryView.cs:19-120](file://src/SiliconLife.App/Web/Views/MemoryView.cs#L19-L120)
- [Memory.cs:332-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L332-L380)

**Section sources**
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryViewModel.cs:15-120](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs#L15-L120)
- [MemoryView.cs:19-120](file://src/SiliconLife.App/Web/Views/MemoryView.cs#L19-L120)
- [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)

## Dependency Analysis
- Memory depends on ITimeStorage for persistence and time-based queries.
- MemoryFadeService depends on MainLoop and BeingManager to iterate all beings.
- StateFileManager, BeingCodeFileManager, and SoulFileManager depend on IStorage for file-like persistence.
- UI and tools depend on Memory for data access.

```mermaid
graph LR
MFS["MemoryFadeService"] --> M["Memory"]
M --> TS["ITimeStorage"]
SM["StateFileManager"] --> ST["IStorage"]
CM["BeingCodeFileManager"] --> ST
SO["SoulFileManager"] --> ST
MC["MemoryController"] --> M
MV["MemoryViewModel"] --> MC
MT["MemoryTool"] --> M
```

**Diagram sources**
- [MemoryFadeService.cs:53-74](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L53-L74)
- [Memory.cs:206-242](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L206-L242)
- [StateFileManager.cs:46-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L86)
- [BeingCodeFileManager.cs:31-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L70)
- [SoulFileManager.cs:57-70](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L57-L70)
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)

**Section sources**
- [MemoryFadeService.cs:20-118](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L118)
- [Memory.cs:203-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L538)
- [StateFileManager.cs:20-107](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L107)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)

## Performance Considerations
- Time-based queries: Prefer Query() with narrowed ranges to reduce scans and improve latency.
- Access recording: Query() and QueryAll() update LastAccessTime and persist entries; batch operations can minimize write overhead.
- Compression scheduling: ShouldCompress() avoids unnecessary work by scanning only the most precise uncompressed level.
- Decay frequency: MemoryFadeService runs at a fixed interval; adjust MainLoop tick to balance freshness and CPU usage.
- Storage backend: Choose an ITimeStorage implementation optimized for hierarchical time queries and compaction.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Memory not loading: Verify ITimeStorage availability and keys; check exceptions in Memory queries.
- Decay not applied: Confirm MemoryFadeService registration and ticks; inspect logs for per-being errors.
- State restore failures: Validate state.json, code.enc, and soul.md existence; handle null returns gracefully.
- Compression not triggering: Ensure time hierarchy has original entries without summary coverage; confirm FindLevelToCompress logic.

**Section sources**
- [MemoryFadeService.cs:70-74](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L70-L74)
- [StateFileManager.cs:59-65](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L59-L65)
- [BeingCodeFileManager.cs:65-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L65-L70)
- [SoulFileManager.cs:45-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L45-L49)

## Conclusion
The Memory system balances cognitive efficiency with retention by combining time-aware persistence, exponential decay, state-based categorization, and hierarchical compression. MemoryFadeService ensures continuous relevance, while StateFileManager, BeingCodeFileManager, and SoulFileManager preserve identity, code, and personality across evolutionary cycles. Together, these components enable agents to maintain continuity and adaptability over time.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Operations and Paths
- Add a memory entry: [Memory.cs:Add:250-300](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L250-L300)
- Add a summary entry: [Memory.cs:AddSummary:311-324](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L311-L324)
- Retrieve recent entries: [Memory.cs:GetRecent:332-346](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L332-L346)
- Query by time range: [Memory.cs:Query:348-363](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L363)
- Query by state: [Memory.cs:QueryByState:413-421](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L413-L421)
- Apply decay and archive: [Memory.cs:ApplyDecay:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509), [Memory.cs:ArchiveFadingMemories:442-461](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L442-L461)
- Check compression need: [Memory.cs:ShouldCompress:530-538](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L538)
- Find compression level: [Memory.cs:FindLevelToCompress:546-564](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L546-L564)
- Load/save state: [StateFileManager.cs:LoadState:46-65](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L65), [StateFileManager.cs:SaveState:73-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L73-L86)
- Load/save code: [BeingCodeFileManager.cs:LoadCode:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70), [BeingCodeFileManager.cs:SaveCode:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- Load/save soul: [SoulFileManager.cs:LoadSoul:30-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L49), [SoulFileManager.cs:SaveSoul:57-70](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L57-L70)
- UI controller integration: [MemoryController.cs:19-200](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L200)
- Tool access: [MemoryTool.cs:24-200](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L24-L200)