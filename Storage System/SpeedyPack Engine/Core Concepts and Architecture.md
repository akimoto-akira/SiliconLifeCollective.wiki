# Core Concepts and Architecture

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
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

## Introduction
This document explains the core concepts and architecture of SpeedyPack, a high-performance, crash-consistent data pack format (.spk). It covers:
- Crash consistency guarantees via Copy-on-Write semantics
- Dual Header slots for atomic commit
- Write-Ahead Log (WAL) integration for batch replay
- Three lines of defense for crash recovery
- Thread safety considerations
- Memory management strategies
- Performance optimization techniques
- Concrete examples of initialization, basic operations (Read/Write/Delete), and configuration options through SpeedyPackOptions

## Project Structure
SpeedyPack is implemented as a small set of focused components:
- Public API surface: SpeedyPack, SpeedyPackOptions, IPackTransaction, SpkFileInfo
- Internal subsystems: DirectoryMap (in-memory index), EntryCache (TTL/LRU cache with pinning), WriteQueue (async writer), WriteAheadLog (WAL), PackFileWriter (dual-header file writer)

```mermaid
graph TB
subgraph "Public API"
SP["SpeedyPack"]
OPT["SpeedyPackOptions"]
TX["IPackTransaction"]
INFO["SpkFileInfo"]
end
subgraph "Internal Subsystems"
DM["DirectoryMap"]
EC["EntryCache"]
WQ["WriteQueue"]
WAL["WriteAheadLog"]
PFW["PackFileWriter"]
end
SP --> DM
SP --> EC
SP --> WQ
SP --> WAL
SP --> PFW
WQ --> WAL
WQ --> PFW
SP --> OPT
SP --> TX
SP --> INFO
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

## Core Components
- SpeedyPack: Main entry point providing Open/Create, Read/Write/Delete, transactions, compaction, and metadata APIs. Integrates DirectoryMap, EntryCache, WriteQueue, WriteAheadLog, and PackFileWriter to deliver low-latency reads, asynchronous writes, and crash consistency.
- SpeedyPackOptions: Configuration for cache TTL, max entries, and read-only mode.
- IPackTransaction: Atomic transaction interface that buffers operations until Commit; rollback on dispose without commit.
- SpkFileInfo: File header and statistics returned by GetFileInfo.
- DirectoryMap: In-memory directory index mapping normalized paths to metadata.
- EntryCache: TTL/LRU cache with pinned entries for pending writes.
- WriteQueue: Asynchronous single-consumer queue that batches operations, persists via WAL, writes main file, switches dual Headers, then truncates WAL.
- WriteAheadLog: Append-only log with CRC-checked records and explicit Commit markers; supports recovery of committed batches.
- PackFileWriter: 4K-aligned allocator with FreeList and dual Header slot commit protocol ensuring atomicity.

Key design principles:
- Crash consistency: Data and Directory are written to new locations (Copy-on-Write); only after both are fsynced does the active Header slot switch.
- Atomicity: Dual Header slots alternate; at any time, at least one slot is consistent.
- Recovery: WAL records each batch; on restart, committed but not applied batches are replayed.

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

## Architecture Overview
The runtime architecture layers public APIs over internal subsystems that coordinate memory, disk I/O, and crash recovery.

```mermaid
classDiagram
class SpeedyPack {
+Open(filePath, options)
+Create(filePath, options)
+Write(path, data)
+Read(path)
+Delete(path)
+BeginTransaction()
+FlushAsync()
+CompactAsync()
+GetFileInfo()
}
class SpeedyPackOptions {
+EntryCacheTtl
+MaxCacheEntries
+ReadOnly
}
class IPackTransaction {
+Write(...)
+Delete(...)
+Commit()
+Rollback()
+IsCommitted
}
class DirectoryMap {
+TryGet(path, out entry)
+Set(path, entry)
+Remove(path)
+Snapshot()
+LoadFrom(entries)
}
class EntryCache {
+Set(path, data, pinned)
+TryGet(path, out data)
+Invalidate(path)
+Unpin(path)
}
class WriteQueue {
+Enqueue(op)
+EnqueueBatch(ops)
+FlushAsync()
}
class WriteAheadLog {
+AppendBatch(ops)
+Truncate()
+RecoverCommittedBatches()
}
class PackFileWriter {
+AppendEntry(path, data, contentType, createdAt)
+AppendEntryUpdate(path, data, contentType, oldEntry)
+ReleaseEntry(entry)
+WriteDirectoryAndCommit(entries)
+Flush()
}
SpeedyPack --> DirectoryMap : "uses"
SpeedyPack --> EntryCache : "uses"
SpeedyPack --> WriteQueue : "uses"
SpeedyPack --> WriteAheadLog : "uses"
SpeedyPack --> PackFileWriter : "uses"
SpeedyPack --> SpeedyPackOptions : "configured by"
SpeedyPack --> IPackTransaction : "creates"
WriteQueue --> WriteAheadLog : "writes"
WriteQueue --> PackFileWriter : "writes"
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

## Detailed Component Analysis

### Crash Consistency and Recovery (Three Lines of Defense)
- Line 1: Copy-on-Write data writes
  - New data blocks are always allocated to new locations; old versions remain readable until Header switch.
- Line 2: Dual Header slot alternation with fsync
  - The opposite idle slot receives the new Header and is fsynced before switching active slot.
- Line 3: WAL batch replay
  - Each batch is appended to WAL with a Commit marker; on restart, committed but not applied batches are replayed.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PFW as "PackFileWriter"
App->>SP : Write(path, data)
SP->>SP : Update EntryCache (pinned)
SP->>WQ : Enqueue(WriteEntry)
Note over SP,WQ : Return immediately (async persistence)
par Background processing
WQ->>WAL : AppendBatch(ops) + fsync
WQ->>PFW : Allocate new data blocks (COW)
WQ->>PFW : WriteDirectoryAndCommit(newDir)
PFW-->>WQ : Success
WQ->>WAL : Truncate()
end
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)

### Initialization and Startup Flow
- Open:
  - If file does not exist: create fresh .spk, initialize dual Headers, open WAL, start WriteQueue.
  - If file exists: detect legacy v1 and migrate to v2 if needed; read active Header from dual slots; load Directory into DirectoryMap; open Writer and WAL; recover committed-but-not-applied batches and flush them.
- Create:
  - Overwrite existing file, clean up residual WAL, initialize fresh state.

```mermaid
flowchart TD
Start([Open/Create]) --> Exists{"File exists?"}
Exists -- No --> InitNew["Create new .spk<br/>Initialize dual Headers<br/>Open WAL & WriteQueue"]
Exists -- Yes --> Migrate["Detect legacy v1? Migrate to v2 if needed"]
Migrate --> LoadHeader["Read active Header from dual slots"]
LoadHeader --> LoadDir["Load Directory into DirectoryMap"]
LoadDir --> ReadOnly{"ReadOnly?"}
ReadOnly -- Yes --> ReturnRO["Return read-only instance"]
ReadOnly -- No --> OpenWriter["Open PackFileWriter (rebuild FreeList)"]
OpenWriter --> RecoverWAL["Open WAL and recover committed batches"]
RecoverWAL --> Replay{"Pending batches?"}
Replay -- Yes --> FlushReplay["Enqueue and flush recovery batches"]
Replay -- No --> CleanWAL["Truncate WAL fragments"]
FlushReplay --> Done([Ready])
CleanWAL --> Done
InitNew --> Done
ReturnRO --> Done
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

### Basic Operations: Read, Write, Delete
- Write(path, data):
  - Normalize path, update EntryCache (pinned), enqueue WriteEntry to WriteQueue.
- Read(path):
  - Check EntryCache first; if miss, check DirectoryMap; if present, read data block via PackFileReader; populate cache (non-pinned).
- Delete(path):
  - Invalidate cache, remove from DirectoryMap, enqueue DeleteEntry with old entry reference for release.

```mermaid
flowchart TD
RStart([Read(path)]) --> CacheHit{"EntryCache hit?"}
CacheHit -- Yes --> ReturnCached["Return cached bytes"]
CacheHit -- No --> DirCheck{"DirectoryMap has entry?"}
DirCheck -- No --> ReturnNull["Return null"]
DirCheck -- Yes --> ReadBlock["ReadAt(offset, length)"]
ReadBlock --> CacheSet["Set non-pinned in EntryCache"]
CacheSet --> ReturnData["Return bytes"]
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)

### Transactions
- BeginTransaction returns an IPackTransaction implementation that buffers operations locally.
- Commit atomically applies buffered ops to both the main cache and the write queue.
- Dispose without committing rolls back automatically.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant TX as "IPackTransaction"
App->>SP : BeginTransaction()
SP-->>App : TX
App->>TX : Write/Delete multiple times
App->>TX : Commit()
TX->>SP : ApplyTransactionBatch(ops)
SP->>SP : Update EntryCache / DirectoryMap
SP->>SP : EnqueueBatch to WriteQueue
App->>TX : Dispose() (optional)
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)

### Compaction
- CompactAsync rewrites the file to eliminate FreeList holes:
  - Flush pending writes, snapshot DirectoryMap, write all entries to a temporary file, atomically replace the original, clear WAL, reload readers/writers.

```mermaid
flowchart TD
CStart([CompactAsync]) --> Lock["Acquire compact lock"]
Lock --> Flush["FlushAsync()"]
Flush --> Snapshot["Snapshot DirectoryMap"]
Snapshot --> TempWrite["Write all entries to temp file"]
TempWrite --> Replace["Move temp -> original (atomic)"]
Replace --> Cleanup["Delete WAL, reopen Reader/Writer/WAL"]
Cleanup --> Reload["Reload DirectoryMap"]
Reload --> Unlock["Release compact lock"]
Unlock --> CEnd([Done])
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

### Metadata and Statistics
- GetEntryMetadata returns content type, length, and timestamps for a path.
- GetFileInfo returns header fields and aggregate statistics (total entries, counts by content type, file size).

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)

## Dependency Analysis
High-level dependencies among core components:

```mermaid
graph LR
SP["SpeedyPack"] --> DM["DirectoryMap"]
SP --> EC["EntryCache"]
SP --> WQ["WriteQueue"]
SP --> WAL["WriteAheadLog"]
SP --> PFW["PackFileWriter"]
WQ --> WAL
WQ --> PFW
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)

## Performance Considerations
- Low-latency reads:
  - EntryCache provides fast access with TTL and LRU eviction; pinned entries keep pending writes resident until persisted.
- Asynchronous writes:
  - WriteQueue batches operations, merges duplicates per path, and processes on a dedicated consumer task.
- Disk efficiency:
  - Copy-on-Write avoids in-place updates; FreeList reuses aligned blocks; Directory serialization is compact.
- Atomic commits:
  - Dual Header slots ensure minimal fsync overhead while preserving consistency.
- WAL integrity:
  - CRC checks and explicit Commit markers prevent partial application.
- Compaction:
  - Periodic compaction reduces fragmentation and improves read locality.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Both headers corrupted:
  - Opening an existing file requires at least one valid Header slot; otherwise, an exception is thrown indicating recovery from WAL alone is not supported when both headers are unreadable.
- Read-only mode:
  - Any mutating operation on a read-only instance throws an error; verify SpeedyPackOptions.ReadOnly.
- WAL residue:
  - On startup, incomplete WAL fragments are truncated; committed batches are replayed and WAL cleared.
- Compaction failures:
  - Temporary files are cleaned up on errors; ensure sufficient disk space and permissions for atomic replacement.

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

## Conclusion
SpeedyPack combines Copy-on-Write semantics, dual Header atomic commits, and WAL-based batch replay to provide strong crash consistency with high performance. Its layered architecture separates concerns between in-memory indexing/caching, asynchronous batching, and safe file layout management. With configurable caching and transactional APIs, it offers a robust foundation for reliable, efficient data storage.

[No sources needed since this section summarizes without analyzing specific files]