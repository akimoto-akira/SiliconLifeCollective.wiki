# Performance Optimization

<cite>
**Referenced Files in This Document**
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document provides comprehensive performance optimization strategies for the storage subsystem built around SpeedyPack (.spk). It covers implementation details of SpeedyStorage, automatic compaction via SpeedyPackAutoCompactor, entry caching mechanisms, and registry management. It also explains memory usage patterns, disk I/O optimization, concurrent access handling, monitoring techniques, benchmarking methodologies, tuning parameters, troubleshooting slow operations, scalability considerations, and capacity planning for large datasets.

## Project Structure
The storage stack is layered:
- Fast adapters (IStorage, ITimeStorage, IWorkNoteStorage) over a single shared pack instance
- SpeedyPack core with in-memory directory map, entry cache, write queue, WAL, and file writer/reader
- Free list allocator and dual-header commit protocol for crash consistency

```mermaid
graph TB
subgraph "Fast Adapters"
A["SpeedyStorage"]
B["SpeedyTimeStorage"]
C["SpeedyWorkNoteStorage"]
end
subgraph "Core"
D["SpeedyPack"]
E["EntryCache"]
F["DirectoryMap"]
G["WriteQueue"]
H["WriteAheadLog"]
I["PackFileWriter"]
J["PackFileReader"]
K["FreeList"]
end
subgraph "Registry"
R["SpeedyPackRegistry"]
AC["SpeedyPackAutoCompactor"]
end
A --> D
B --> D
C --> D
D --> E
D --> F
D --> G
G --> H
G --> I
D --> J
I --> K
R --> D
R --> AC
```

**Diagram sources**
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [SpeedyWorkNoteStorage.cs:1-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L1-L178)
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

**Section sources**
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)

## Core Components
- SpeedyPackRegistry: Process-wide singleton that owns one SpeedyPack instance; initializes it once and exposes Pack to all adapters; manages auto-compactor lifecycle.
- SpeedyPack: High-performance .spk engine integrating DirectoryMap, EntryCache, WriteQueue, WAL, and dual-header PackFileWriter/PackFileReader; supports transactions, flush, compact, and metadata queries.
- SpeedyStorage: Key-value adapter mapping keys to paths with optional base path isolation; handles JSON and raw text (.md) content types.
- SpeedyTimeStorage: Time-indexed storage using hierarchical directories keyed by timestamp levels; supports range queries, search, and latest retrieval.
- SpeedyWorkNoteStorage: Work note persistence with per-owner index files for efficient listing and updates.
- Auto-compaction: Background timer triggers periodic compaction to reclaim space and defragment data blocks.

Key performance characteristics:
- Low-latency reads via EntryCache and DirectoryMap
- Asynchronous writes via WriteQueue with WAL durability
- Crash consistency via dual Header slots and WAL replay
- Space reclamation via compaction and FreeList reuse

**Section sources**
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [SpeedyWorkNoteStorage.cs:1-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L1-L178)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

## Architecture Overview
The system uses a single shared pack process-wide to eliminate duplicate file handles and write races. Writes are buffered, persisted through WAL, then applied atomically to the main file with dual header switching. Reads bypass disk when cached. Compaction periodically rewrites the file to remove holes and optimize layout.

```mermaid
sequenceDiagram
participant App as "Application"
participant Reg as "SpeedyPackRegistry"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
participant RD as "PackFileReader"
App->>Reg : Initialize(options)
Reg-->>App : Pack (singleton)
App->>SP : Write(key, value)
SP->>WQ : Enqueue(WriteEntry)
Note over SP,WQ : Cache updated synchronously
WQ->>WAL : AppendBatch + fsync
WQ->>WR : AppendEntry + Release old
WQ->>WR : WriteDirectoryAndCommit()
WQ->>WAL : Truncate()
App->>SP : Read(key)
SP->>SP : TryGet from EntryCache
alt miss
SP->>RD : ReadAt(offset,length)
SP->>SP : Set into EntryCache
end
App->>SP : CompactAsync()
SP->>SP : FlushAsync()
SP->>SP : Rewrite temp file + new Directory
SP->>SP : Replace main file + reopen reader/writer
```

**Diagram sources**
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)

## Detailed Component Analysis

### SpeedyPack Registry and Lifecycle
- Initializes a single SpeedyPack at startup; subsequent calls are no-ops.
- Exposes Pack property with guard against uninitialized access.
- Disposes pack and auto-compactor during shutdown.
- Auto-compactor runs on a tick loop and invokes CompactAsync asynchronously.

```mermaid
classDiagram
class SpeedyPackRegistry {
+string PackFileName
+string PackFilePath
+Initialize(options)
+Pack : SpeedyPack
+Dispose()
}
class SpeedyPackAutoCompactor {
-SpeedyPack _pack
+OnTick(deltaTime)
}
SpeedyPackRegistry --> SpeedyPack : "owns"
SpeedyPackRegistry --> SpeedyPackAutoCompactor : "creates"
```

**Diagram sources**
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

**Section sources**
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

### SpeedyPack Core Engine
- Open/Create: Loads or creates .spk; migrates legacy v1 to v2 if needed; opens WAL and replays committed batches.
- Read/Write: EntryCache first; DirectoryMap next; PackFileReader for disk reads; WriteQueue for async persistence.
- Transactions: BeginTransaction returns IPackTransaction; ApplyTransactionBatch updates cache and enqueues batch.
- Metadata and listing: GetFileInfo, ListEntries, ListDirectories.
- Compaction: Rewrites file to a temporary location, replaces atomically, rebuilds DirectoryMap and writers.

```mermaid
flowchart TD
Start([Open/Create]) --> CheckExists{"File exists?"}
CheckExists --> |No| NewFile["Create new .spk<br/>Init headers + WAL"]
CheckExists --> |Yes| Migrate["UpgradeLegacyFileIfNeeded()"]
Migrate --> LoadHeader["TryReadActiveHeader()"]
LoadHeader --> LoadDir["LoadDirectory(active)"]
LoadDir --> InitRW["Open Writer + Reader<br/>Rebuild FreeList"]
InitRW --> Ready([Ready])
```

**Diagram sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)

**Section sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)

### Entry Cache Mechanisms
- TTL-based expiration with LRU eviction.
- Pinned entries remain until explicitly unpinned after successful persistence.
- Thread-safe with fine-grained locking; lazy eviction on access.

```mermaid
classDiagram
class EntryCache {
-int _maxEntries
-TimeSpan _ttl
-Dictionary~string,CacheEntry~ _cache
+Set(path, data, pinned)
+TryGet(path, out data) bool
+Invalidate(path)
+Unpin(path)
}
class CacheEntry {
+byte[] Data
+DateTime ExpiresAt
+DateTime LastAccessed
+bool Pinned
}
EntryCache --> CacheEntry : "contains"
```

**Diagram sources**
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)

**Section sources**
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)

### Directory Map
- In-memory index mapping normalized paths to metadata.
- Supports child enumeration and directory discovery.
- Snapshot method used during compaction and commits.

```mermaid
classDiagram
class DirectoryMap {
-Dictionary~string,DirectoryEntry~ _entries
+Count int
+TryGet(path, out entry) bool
+Set(path, entry)
+Remove(path)
+ListChildren(dirPath) IReadOnlyList~string~
+ListDirectories(dirPath) IReadOnlyList~string~
+Snapshot() IReadOnlyDictionary~string,DirectoryEntry~
+LoadFrom(entries)
}
```

**Diagram sources**
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)

**Section sources**
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)

### Write Queue and WAL
- Single-threaded consumer merges duplicates per path, persists via WAL, writes data blocks, switches dual headers, truncates WAL, and unpins cache entries.
- WAL records include CRC protection and support recovery of committed batches.

```mermaid
sequenceDiagram
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
participant EC as "EntryCache"
SP->>WQ : Enqueue(op)
WQ->>WQ : Merge duplicates by path
WQ->>WAL : AppendBatch(ops) + fsync
WQ->>WR : AppendEntry / ReleaseEntry
WQ->>WR : WriteDirectoryAndCommit()
WQ->>WAL : Truncate()
WQ->>EC : Unpin(paths)
```

**Diagram sources**
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)

**Section sources**
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)

### File Layout and Commit Protocol
- Dual Header slots ensure atomicity; sequence strictly increases.
- FreeList tracks free blocks and merges adjacent releases to reduce fragmentation.
- Compaction rewrites data and directory to a new file and swaps atomically.

```mermaid
classDiagram
class PackFileWriter {
+AppendEntry(path, data, contentType, createdAt)
+AppendEntryUpdate(path, data, contentType, oldEntry)
+ReleaseEntry(entry)
+WriteDirectoryAndCommit(entries)
+Flush()
}
class FreeList {
+BlockCount int
+TotalFreeBytes long
+Release(offset, length)
+TryAllocate(requiredLength, out offset) bool
+Clear()
}
PackFileWriter --> FreeList : "uses"
```

**Diagram sources**
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)

**Section sources**
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)

### Adapters: SpeedyStorage, SpeedyTimeStorage, SpeedyWorkNoteStorage
- SpeedyStorage: Maps keys to paths, supports JSON and raw UTF-8 text (.md), isolates namespaces via basePath.
- SpeedyTimeStorage: Hierarchical time-based directories; array-backed entries per timestamp; supports query, search, and latest retrieval.
- SpeedyWorkNoteStorage: Per-owner index for fast listing and updates.

```mermaid
classDiagram
class SpeedyStorage {
-SpeedyPack _pack
-string _basePath
+Read<T>(key) T[]
+Write<T>(key, data)
+Exists(key) bool
+Delete(key)
+ListKeys(prefix) IEnumerable~string~
}
class SpeedyTimeStorage {
-SpeedyPack _pack
-string _keyPrefix
+Write<T>(key, timestamp, data)
+Read<T>(key, timestamp) T?
+Query<T>(key, range) TimeEntry[]
+Search<T>(key, keyword, maxCount) TimeEntry[]
}
class SpeedyWorkNoteStorage {
-SpeedyStorage _storage
+CreateNote(note)
+ReadNote(ownerType, ownerId, noteId)
+UpdateNote(note)
+DeleteNote(ownerType, ownerId, noteId)
+ListNotes(ownerType, ownerId)
}
SpeedyStorage --> SpeedyPack : "uses"
SpeedyTimeStorage --> SpeedyPack : "uses"
SpeedyWorkNoteStorage --> SpeedyStorage : "uses"
```

**Diagram sources**
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [SpeedyWorkNoteStorage.cs:1-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L1-L178)

**Section sources**
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [SpeedyWorkNoteStorage.cs:1-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L1-L178)

## Dependency Analysis
- Tight coupling between SpeedyPack and internal components (EntryCache, DirectoryMap, WriteQueue, WAL, PackFileWriter/Reader, FreeList).
- Adapters depend only on SpeedyPack public API, promoting cohesion and testability.
- Registry centralizes lifecycle and prevents multiple pack instances.

```mermaid
graph LR
Reg["SpeedyPackRegistry"] --> SP["SpeedyPack"]
SP --> EC["EntryCache"]
SP --> DM["DirectoryMap"]
SP --> WQ["WriteQueue"]
WQ --> WAL["WriteAheadLog"]
WQ --> PFW["PackFileWriter"]
SP --> PFR["PackFileReader"]
PFW --> FL["FreeList"]
A1["SpeedyStorage"] --> SP
A2["SpeedyTimeStorage"] --> SP
A3["SpeedyWorkNoteStorage"] --> A1
```

**Diagram sources**
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [SpeedyWorkNoteStorage.cs:1-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L1-L178)

**Section sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [SpeedyPackRegistry.cs:1-102](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L1-L102)

## Performance Considerations
- Memory usage patterns
  - EntryCache TTL and LRU control hot data retention; pinned entries prevent premature eviction until persistence completes.
  - DirectoryMap holds full index in memory; size scales with number of unique paths.
  - FreeList maintains free block metadata; total free bytes can be monitored to assess fragmentation.
- Disk I/O optimization
  - Asynchronous batching reduces syscalls; duplicate write merging minimizes redundant writes.
  - Dual-header commit ensures atomicity without blocking reads.
  - Compaction reclaims space and improves locality; schedule off-peak.
- Concurrent access handling
  - Public members are thread-safe; single consumer serializes writes to maintain ordering and consistency.
  - Read paths are lock-guarded and cache-first for low latency.
- Monitoring techniques
  - Use GetFileInfo to inspect file size, version, flags, directory offsets, and entry counts by type.
  - Track FreeList.TotalFreeBytes and BlockCount to monitor fragmentation.
  - Observe WAL size growth before truncation to detect write backpressure.
- Benchmarking methodologies
  - Measure read latency distribution under varying cache hit rates.
  - Measure write throughput with different batch sizes and merge ratios.
  - Evaluate compaction duration and impact on foreground operations.
  - Simulate crash scenarios by terminating during WAL phase and verifying recovery.
- Tuning parameters
  - SpeedyPackOptions.EntryCacheTtl: adjust based on working set volatility.
  - SpeedyPackOptions.MaxCacheEntries: tune to fit hot dataset in memory.
  - SpeedyPackOptions.ReadOnly: enable for read-only workloads to avoid WAL overhead.
  - Compaction interval: balance space reclamation vs. background cost.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Slow reads
  - Verify cache hit rate; increase MaxCacheEntries or EntryCacheTtl if cold reads dominate.
  - Ensure basePath/key normalization is consistent to avoid cache misses.
- Slow writes
  - Check WAL size; frequent small writes may cause high overhead—batch operations where possible.
  - Monitor FreeList fragmentation; run compaction if TotalFreeBytes grows significantly.
- Crashes and recovery
  - On restart, committed but unapplied batches are replayed automatically; verify WAL truncation after successful commit.
  - If both headers invalid, file is corrupted; restore from backup or use migration tools.
- Compaction issues
  - Compaction temporarily closes readers/writers; schedule during low traffic.
  - Ensure sufficient disk space for temporary file during rewrite.

**Section sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [WriteQueue.cs:1-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L223)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)

## Conclusion
The SpeedyPack-based storage stack delivers high-throughput, low-latency operations with strong crash consistency guarantees. By leveraging in-memory caches, asynchronous batching, WAL durability, dual-header commits, and periodic compaction, it scales effectively across diverse workloads. Proper tuning of cache parameters, compaction scheduling, and monitoring of fragmentation will maximize performance and reliability for large datasets.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Capacity Planning for Large Datasets
- Estimate memory footprint: DirectoryMap entries + EntryCache size (MaxCacheEntries × average payload).
- Plan disk capacity: sum of logical data plus overhead from alignment (4K blocks), FreeList gaps, and WAL growth.
- Schedule compaction regularly to keep fragmentation low and improve sequential read performance.

[No sources needed since this section provides general guidance]