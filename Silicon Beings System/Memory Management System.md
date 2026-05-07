# Memory Management System

<cite>
**Referenced Files in This Document**
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [MemoryEntry.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [MemoryStatistics.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [StateFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [architecture.md](file://docs/en/architecture.md)
- [README.md](file://docs/en/README.md)
- [troubleshooting.md](file://docs/en/troubleshooting.md)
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
This document describes the Memory Management System responsible for storing, querying, and maintaining silicon beings’ memories, souls, runtime state, and custom code. It explains the Memory class architecture, state persistence mechanisms, and soul storage systems. It also documents file management utilities for code files, state snapshots, and soul data, along with memory allocation strategies, garbage collection patterns, and data serialization approaches. Practical examples illustrate memory operations, state restoration, and data integrity checks. Guidance is included for performance optimization with large datasets, preventing memory leaks, handling concurrent access, and implementing backup and recovery for critical silicon being data.

## Project Structure
The memory subsystem spans several layers:
- Core abstractions define storage contracts (IStorage, ITimeStorage).
- Implementations provide concrete persistence strategies (filesystem and SpeedyPack-based).
- Domain-specific managers handle soul, state, and code persistence.
- The Memory class encapsulates time-indexed memory entries, compression, and retrieval.

```mermaid
graph TB
subgraph "Core Abstractions"
ISt["IStorage"]
ITSt["ITimeStorage"]
end
subgraph "Implementations"
FSS["FileSystemStorage"]
SPD["SpeedyStorage"]
SPK["SpeedyPack"]
end
subgraph "Domain Managers"
SMF["SoulFileManager"]
SFM["StateFileManager"]
BCFM["BeingCodeFileManager"]
end
subgraph "Domain Model"
MEM["Memory"]
ME["MemoryEntry"]
MS["MemoryStatistics"]
end
ISt --> FSS
ISt --> SPD
SPD --> SPK
ITSt --> MEM
MEM --> ITSt
MEM --> ME
MEM --> MS
SMF --> ISt
SFM --> ISt
BCFM --> ISt
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L144)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L144)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)

## Core Components
- Memory: Time-indexed memory entries with hierarchical compression, statistics, and search capabilities.
- MemoryEntry: Immutable-like record with content, timestamp, related beings, summary flag, type, and keywords.
- MemoryStatistics: Aggregates total entries and oldest/newest timestamps.
- SoulFileManager: Manages soul persistence under a fixed key.
- StateFileManager: Manages runtime state snapshot persistence.
- BeingCodeFileManager: Manages encrypted custom code persistence.
- IStorage/ITimeStorage: Contracts for key-value and time-indexed persistence.
- FileSystemStorage/SpeedyStorage: Implementations for filesystem and SpeedyPack-backed storage.
- SpeedyPack: High-performance storage engine with crash-consistency guarantees.

**Section sources**
- [Memory.cs:19-87](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L87)
- [Memory.cs:92-108](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L92-L108)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L144)

## Architecture Overview
The Memory system is layered:
- Domain model: Memory, MemoryEntry, MemoryStatistics.
- Persistence contract: ITimeStorage (time-indexed) and IStorage (key-value).
- Implementations: FileSystemStorage (default) and SpeedyStorage backed by SpeedyPack (fast).
- Managers: SoulFileManager, StateFileManager, BeingCodeFileManager for specialized persistence.
- Integration: SiliconBeingBase holds Storage, TimeStorage, and Memory instances.

```mermaid
classDiagram
class Memory {
+int Count
+Add(content, relatedBeings) MemoryEntry
+Add(timestamp, content, relatedBeings) MemoryEntry
+AddSummary(level, content) MemoryEntry
+GetRecent(count) MemoryEntry[]
+Query(range, count) MemoryEntry[]
+QueryAll(count) MemoryEntry[]
+Search(keyword, count) MemoryEntry[]
+GetStatistics() MemoryStatistics
+ShouldCompress(out compressData) bool
+FindLevelToCompress() (Level, Entries)?
}
class MemoryEntry {
+Guid Id
+string Content
+IncompleteDate Timestamp
+Guid[] RelatedBeings
+bool IsSummary
+string Type
+string[] Keywords
+AddRelatedBeing(beingId) void
}
class MemoryStatistics {
+int TotalEntries
+IncompleteDate OldestEntry
+IncompleteDate NewestEntry
}
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class ITimeStorage {
+Write~T~(key, timestamp, data) void
+Read~T~(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query~T~(key, range) List
+Query~T~(range) List
+QueryLatest~T~(key, limit) List
+Count(key, range) int
+Count(range) int
+Search~T~(key, keyword, maxCount) List
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
+HasSummary~T~(key, timestamp, selector) bool
+QueryWithLevel~T~(key, level) List
}
class FileSystemStorage
class SpeedyStorage
class SpeedyPack
class SoulFileManager
class StateFileManager
class BeingCodeFileManager
Memory --> ITimeStorage : "uses"
FileSystemStorage ..|> IStorage
SpeedyStorage ..|> IStorage
SpeedyStorage --> SpeedyPack : "wraps"
SoulFileManager --> IStorage : "uses"
StateFileManager --> IStorage : "uses"
BeingCodeFileManager --> IStorage : "uses"
```

**Diagram sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L144)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)

## Detailed Component Analysis

### Memory Class Architecture
The Memory class encapsulates time-indexed memory entries with:
- Hierarchical compression: Detects uncompressed levels and produces summary entries.
- Querying: Range-based queries, recent-first ordering, and keyword search.
- Statistics: Total entries and oldest/newest timestamps.
- Context injection: Loads appropriate summary entries for chat scenarios.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Mem as "Memory"
participant TS as "ITimeStorage"
Caller->>Mem : Add(content, relatedBeings?)
Mem->>TS : Write(key="memory", timestamp, entry)
TS-->>Mem : Ack
Mem-->>Caller : MemoryEntry
Caller->>Mem : Query(range, count)
Mem->>TS : Query<MemoryEntry>(key, range)
TS-->>Mem : List<TimeEntry<MemoryEntry>>
Mem-->>Caller : Ordered entries
Caller->>Mem : ShouldCompress(out compressData)
Mem->>TS : GetEarliestTimestamp(key)
Mem->>Mem : FindLevelToCompress()
Mem-->>Caller : bool + compressData
```

**Diagram sources**
- [Memory.cs:149-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L210)
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)
- [Memory.cs:312-346](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L346)

**Section sources**
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [Memory.cs:149-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L210)
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)
- [Memory.cs:293-305](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L293-L305)
- [Memory.cs:312-346](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L346)
- [Memory.cs:328-536](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L328-L536)
- [Memory.cs:542-585](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L542-L585)
- [Memory.cs:589-608](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L589-L608)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)

### MemoryEntry and MemoryStatistics
- MemoryEntry: Immutable-like record with a generated Id, timestamp, optional related beings, summary flag, type, and keywords. Includes helpers to add related beings.
- MemoryStatistics: Aggregates total entries and oldest/newest timestamps derived from time-indexed storage.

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
+AddRelatedBeing(beingId) void
}
class MemoryStatistics {
+int TotalEntries
+IncompleteDate OldestEntry
+IncompleteDate NewestEntry
}
Memory --> MemoryEntry : "stores"
Memory --> MemoryStatistics : "computes"
```

**Diagram sources**
- [Memory.cs:19-87](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L87)
- [Memory.cs:92-108](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L92-L108)

**Section sources**
- [Memory.cs:19-87](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L87)
- [Memory.cs:92-108](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L92-L108)

### Soul Storage System
Soul content is persisted as a string under a fixed key and managed by a dedicated file manager. Modifications to the soul content are automatically synchronized to storage.

```mermaid
sequenceDiagram
participant SB as "SiliconBeingBase"
participant SFM as "SoulFileManager"
participant ST as "IStorage"
SB->>SB : set SoulContent(value)
SB->>SFM : SaveSoul(storage, value)
SFM->>ST : Write("soul.md", content)
ST-->>SFM : Ack
SFM-->>SB : bool
SB->>SFM : LoadSoul(storage)
SFM->>ST : Read<string>("soul.md")
ST-->>SFM : content[]
SFM-->>SB : string?
SB->>SFM : SoulExists(storage)
SFM->>ST : Exists("soul.md")
ST-->>SFM : bool
SFM-->>SB : bool
```

**Diagram sources**
- [SiliconBeingBase.cs:104-116](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L104-L116)
- [SoulFileManager.cs:30-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L49)
- [SoulFileManager.cs:57-70](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L57-L70)
- [SoulFileManager.cs:77-90](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L77-L90)

**Section sources**
- [SiliconBeingBase.cs:104-116](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L104-L116)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)

### State Snapshot Management
Runtime state (name, AI client type, and AI configuration) is persisted as a structured JSON snapshot keyed by a fixed key. Managers provide load/save/existence checks.

```mermaid
flowchart TD
Start(["State Operation"]) --> Op{"Operation"}
Op --> |Load| Read["IStorage.Read<BeingState>('state.json')"]
Op --> |Save| Write["IStorage.Write('state.json', state)"]
Op --> |Exists| Check["IStorage.Exists('state.json')"]
Read --> Done(["Result"])
Write --> Done
Check --> Done
```

**Diagram sources**
- [StateFileManager.cs:40-59](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L40-L59)
- [StateFileManager.cs:67-80](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L67-L80)
- [StateFileManager.cs:87-100](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L87-L100)

**Section sources**
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)

### Code File Management
Custom code is stored as encrypted bytes under a fixed key. Managers support save, load, existence check, and deletion.

```mermaid
flowchart TD
Start(["Code Operation"]) --> Op{"Operation"}
Op --> |Save| Save["IStorage.Write('code.enc', encryptedCode)"]
Op --> |Load| Load["IStorage.Read<byte[]>('code.enc')"]
Op --> |Exists| Check["IStorage.Exists('code.enc')"]
Op --> |Delete| Del["IStorage.Delete('code.enc')"]
Save --> Done(["Result"])
Load --> Done
Check --> Done
Del --> Done
```

**Diagram sources**
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- [BeingCodeFileManager.cs:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70)
- [BeingCodeFileManager.cs:77-90](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L77-L90)
- [BeingCodeFileManager.cs:97-113](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L97-L113)

**Section sources**
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)

### Storage Implementations and Serialization
- IStorage: Key-value abstraction with automatic JSON serialization/deserialization for generic types, special-casing raw text for specific keys.
- FileSystemStorage: File-per-key storage with single-line JSON for records; raw text for .md keys.
- SpeedyStorage: Adapter over SpeedyPack with path mapping and raw text handling for .md keys.
- SpeedyPack: High-throughput engine with crash-consistency via dual-header slots, WAL, and Copy-on-Write semantics.

```mermaid
classDiagram
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class FileSystemStorage {
-string _baseDirectory
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class SpeedyStorage {
-SpeedyPack _pack
-string _basePath
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class SpeedyPack {
+Open(filePath, options) SpeedyPack
+Create(filePath, options) SpeedyPack
+Read~T~(path) T?
+Write~T~(path, data) void
+Exists(path) bool
+Delete(path) void
+ListEntries(prefix) IEnumerable~string~
+ListDirectories(prefix) IEnumerable~string~
}
IStorage <|.. FileSystemStorage
IStorage <|.. SpeedyStorage
SpeedyStorage --> SpeedyPack
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)

### Data Serialization Approaches
- JSON serialization for structured data with camelCase and null-ignoring defaults.
- MessagePack for compact binary serialization in SpeedyPack, with LZ4 compression.
- Special handling for .md keys: raw text content without JSON wrapping.

**Section sources**
- [FileSystemStorage.cs:27-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L27-L33)
- [SpeedyStorage.cs:75-98](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L75-L98)
- [SpeedyPack.cs:44-55](file://src/SiliconLife.Speedy/SpeedyPack.cs#L44-L55)

### Memory Allocation Strategies and Garbage Collection Patterns
- MemoryEntry instances are short-lived objects created per event and serialized to storage.
- Compression reduces memory footprint by summarizing older periods; summaries are marked and stored at coarser time levels.
- Hierarchical compression avoids scanning all entries by progressing from coarsest to finest levels.
- FreeList and EntryCache in SpeedyPack help manage free space and reduce fragmentation.

**Section sources**
- [Memory.cs:328-536](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L328-L536)
- [Memory.cs:542-585](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L542-L585)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [WriteQueue.cs:27-31](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L31)

### Data Integrity Checks
- SpeedyPack employs CRC32 for integrity verification of headers and WAL records.
- Dual-header slots ensure at least one consistent state is always available.
- WAL replay recovers committed but unapplied batches after crashes.
- Existence checks and read/write wrappers provide robust failure handling.

**Section sources**
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [WriteQueue.cs:27-31](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L31)
- [SoulFileManager.cs:30-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L49)
- [StateFileManager.cs:40-59](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L40-L59)
- [BeingCodeFileManager.cs:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70)

### Examples of Memory Operations
- Adding a memory entry with current timestamp and optional related beings.
- Querying recent entries by progressively widening time ranges.
- Searching entries by keyword across content and keywords.
- Computing statistics and determining compression needs.

**Section sources**
- [Memory.cs:160-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L160-L210)
- [Memory.cs:242-260](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L242-L260)
- [Memory.cs:593-608](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L593-L608)
- [Memory.cs:293-305](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L293-L305)
- [Memory.cs:312-346](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L346)

### State Restoration
- Load soul, state, and code from storage using dedicated managers.
- Initialize Memory with ITimeStorage to restore time-indexed entries.
- Use GetMemoryContextForChat to inject recent summaries into chat contexts.

**Section sources**
- [SoulFileManager.cs:30-49](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L49)
- [StateFileManager.cs:40-59](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L40-L59)
- [BeingCodeFileManager.cs:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70)
- [Memory.cs:616-695](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L695)

## Dependency Analysis
The Memory system depends on ITimeStorage for time-indexed persistence and on managers for specialized data. Implementations vary by deployment mode.

```mermaid
graph TB
MEM["Memory"] --> ITSt["ITimeStorage"]
ITSt --> FSS["FileSystemStorage"]
ITSt --> SPD["SpeedyStorage"]
SPD --> SPK["SpeedyPack"]
SMF["SoulFileManager"] --> ISt["IStorage"]
SFM["StateFileManager"] --> ISt
BCFM["BeingCodeFileManager"] --> ISt
SB["SiliconBeingBase"] --> MEM
SB --> ST["IStorage"]
SB --> TSt["ITimeStorage"]
```

**Diagram sources**
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L144)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-154](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L154)
- [SpeedyPack.cs:37-171](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L171)
- [SoulFileManager.cs:20-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L91)
- [StateFileManager.cs:20-101](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L101)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [SiliconBeingBase.cs:141-147](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L141-L147)

**Section sources**
- [SiliconBeingBase.cs:141-147](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L141-L147)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)

## Performance Considerations
- Choose SpeedyPack-backed storage for high-concurrency and large datasets.
- Use hierarchical compression to reduce scan costs and memory usage.
- Leverage QueryWithLevel to efficiently fetch child summaries or entries at finer time levels.
- Keep MemoryEntry lightweight; avoid large payloads in Content and Keywords lists.
- Monitor write latency and throughput differences between default and fast modes.

**Section sources**
- [README.md:67-107](file://docs/en/README.md#L67-L107)
- [Memory.cs:542-585](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L542-L585)
- [SpeedyPack.cs:28-36](file://src/SiliconLife.Speedy/SpeedyPack.cs#L28-L36)

## Troubleshooting Guide
- Emergency procedures include stopping the application, checking logs, restarting, and restoring from backups.
- Data loss recovery involves backing up the data directory and verifying integrity post-restoration.
- Security breaches require stopping beings, revoking permissions, auditing logs, and restarting with restricted permissions.

**Section sources**
- [troubleshooting.md:594-662](file://docs/en/troubleshooting.md#L594-L662)

## Conclusion
The Memory Management System provides robust, time-indexed persistence with automatic compression, efficient querying, and strong integrity guarantees. Through IStorage and ITimeStorage abstractions, it supports both default filesystem and high-performance SpeedyPack engines. Dedicated managers streamline soul, state, and code persistence, while the Memory class offers rich APIs for ingestion, retrieval, and context-aware chat integration. Deployment-specific choices enable balancing data security and performance.

## Appendices

### Data Directory Structure
The data directory organizes per-being artifacts:
- soul.md: The being’s soul content.
- state.json: Runtime state snapshot.
- code.enc: Encrypted custom code bytes.
- permission.enc: Encrypted custom permission callback.

**Section sources**
- [architecture.md:561-577](file://docs/en/architecture.md#L561-L577)