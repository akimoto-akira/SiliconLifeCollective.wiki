# SpeedyPack Engine

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [Crc32.cs](file://src/SiliconLife.Speedy/Internal/Crc32.cs)
- [DirectoryEntry.cs](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PathNormalizer.cs](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs)
- [SpeedyTransaction.cs](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs)
- [SpkHeader.cs](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [WriteOperation.cs](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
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
SpeedyPack is a high-performance embedded storage engine for .spk files that emphasizes low-latency reads, asynchronous writes, and crash-consistent durability. It integrates:
- An in-memory directory index (DirectoryMap)
- An entry cache with TTL/LRU and pinning semantics
- A write-ahead log (WAL) for batch atomicity
- A dual-buffer header commit protocol with Copy-on-Write semantics
- A compact write queue with deduplication and background processing

Crash consistency is achieved through three layers:
1) Copy-on-Write: new data and directory are written to new locations, leaving old versions readable until header switch
2) Dual header slots: alternated writes with fsync guarantee at least one slot remains consistent
3) WAL: records pending batches including data bodies; on restart, any committed but not yet applied batches are replayed

Public APIs support concurrent access across threads. The engine provides transactions, compaction, and robust recovery procedures.

## Project Structure
High-level organization:
- Public API surface: SpeedyPack, SpeedyPackOptions, SpkFileInfo, IPackTransaction
- Internal engine: PackFileReader, PackFileWriter, DirectoryMap, EntryCache, FreeList, WriteQueue, WriteAheadLog, SpkHeader, PathNormalizer, Crc32, SpeedyTransaction, WriteOperation

```mermaid
graph TB
subgraph "Public API"
SP["SpeedyPack"]
OPT["SpeedyPackOptions"]
IFI["SpkFileInfo"]
ITX["IPackTransaction"]
end
subgraph "Engine Internals"
PFReader["PackFileReader"]
PFWriter["PackFileWriter"]
DirMap["DirectoryMap"]
ECache["EntryCache"]
FList["FreeList"]
WQueue["WriteQueue"]
WAL["WriteAheadLog"]
HDR["SpkHeader"]
PN["PathNormalizer"]
CRC["Crc32"]
STX["SpeedyTransaction"]
WOp["WriteOperation"]
end
SP --> PFReader
SP --> PFWriter
SP --> DirMap
SP --> ECache
SP --> WQueue
SP --> WAL
PFWriter --> FList
PFWriter --> HDR
PFReader --> HDR
PFReader --> DirMap
WQueue --> PFWriter
WQueue --> DirMap
WQueue --> ECache
WQueue --> WAL
STX --> SP
STX --> WOp
PFReader --> CRC
HDR --> CRC
WAL --> CRC
SP --> PN
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [PackFileReader.cs:22-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L119)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [WriteAheadLog.cs:42-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L378)
- [SpkHeader.cs:45-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L193)
- [PathNormalizer.cs:22-103](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L103)
- [Crc32.cs:21-50](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L50)
- [SpeedyTransaction.cs:21-103](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L103)
- [WriteOperation.cs:19-64](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L64)

**Section sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)
- [IPackTransaction.cs:21-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L49)

## Core Components
- SpeedyPack: orchestrates open/create, read/write/delete, transactions, flush, and compaction; manages lifecycle of reader/writer/WAL/queue/cache
- PackFileReader: dual-header selection, directory loading, raw reads
- PackFileWriter: 4K-aligned allocation, Copy-on-Write commit protocol, directory write-and-commit, FreeList rebuild
- DirectoryMap: in-memory path-to-entry mapping with thread-safe operations
- EntryCache: TTL/LRU cache with pinning for pending writes
- FreeList: in-memory free-block table with merge-on-release
- WriteQueue: asynchronous consumer of operations, WAL pre-write, main file write, atomic commit, WAL truncation, cache unpin
- WriteAheadLog: record format, CRC protection, append-batch, recovery scanning, truncation
- SpkHeader: dual-slot layout, CRC verification, legacy detection, serialization
- PathNormalizer: platform-agnostic path normalization
- Crc32: IEEE 802.3 CRC computation
- SpeedyTransaction: local buffering, commit/rollback semantics
- WriteOperation hierarchy: WriteEntry and DeleteEntry

**Section sources**
- [SpeedyPack.cs:99-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L584)
- [PackFileReader.cs:22-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L119)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [WriteAheadLog.cs:42-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L378)
- [SpkHeader.cs:45-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L193)
- [PathNormalizer.cs:22-103](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L103)
- [Crc32.cs:21-50](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L50)
- [SpeedyTransaction.cs:21-103](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L103)
- [WriteOperation.cs:19-64](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L64)

## Architecture Overview
The engine follows a producer-consumer model with asynchronous persistence:
- Producer calls SpeedyPack.Write/Delete/BeginTransaction
- Operations are enqueued into WriteQueue
- Consumer processes batches: WAL append + fsync, data write, directory write, atomic header switch, WAL truncate
- EntryCache pins pending writes; unpin after successful persistence

```mermaid
sequenceDiagram
participant Client as "Caller"
participant SP as "SpeedyPack"
participant Q as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PF as "PackFileWriter"
participant DM as "DirectoryMap"
participant EC as "EntryCache"
Client->>SP : Write(path,data)
SP->>EC : Set(normalizedPath, data, pinned=true)
SP->>Q : Enqueue(WriteEntry)
Q->>WAL : AppendBatch(finalOps)+fsync
Q->>PF : AppendEntry()/ReleaseEntry()
PF->>DM : Set(path, entry)
Q->>PF : WriteDirectoryAndCommit(snapshot)
PF-->>Q : commit complete
Q->>WAL : Truncate()
Q->>EC : Unpin(normalizedPath)
```

**Diagram sources**
- [SpeedyPack.cs:204-241](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L241)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [EntryCache.cs:107-120](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L107-L120)

## Detailed Component Analysis

### Pack File Format and Header Organization
- Dual-header slots (4K each) with CRC and monotonic Sequence
- Header body fields: Magic, Version, Flags, DirectoryOffset, DirectoryLength, Sequence
- Commit protocol:
  - Allocate new data blocks and directory area
  - fsync data area
  - Write new header to opposite slot, fsync
  - Switch active slot
  - Release old directory area to FreeList
- Legacy v1 detection and migration to v2

```mermaid
flowchart TD
Start(["Open/Create"]) --> Detect["Detect v1 vs v2"]
Detect --> |v1| Migrate["Rewrite to v2 temp file<br/>then atomic move"]
Detect --> |v2| ReadHdr["Read dual slots<br/>select valid with higher Sequence"]
Migrate --> ReadHdr
ReadHdr --> LoadDir["Load Directory"]
LoadDir --> Ready(["Engine Ready"])
```

**Diagram sources**
- [SpkHeader.cs:45-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L193)
- [PackFileReader.cs:49-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L89)
- [SpeedyPack.cs:124-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L124-L173)

**Section sources**
- [SpkHeader.cs:45-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L193)
- [PackFileReader.cs:49-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L89)
- [SpeedyPack.cs:124-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L124-L173)

### Directory Map Organization
- In-memory mapping from normalized paths to DirectoryEntry
- Thread-safe operations guarded by a lock
- Provides listing of children/directories and snapshots for compaction

```mermaid
classDiagram
class DirectoryMap {
-Dictionary~string,DirectoryEntry~ _entries
-object _lock
+int Count
+bool TryGet(normalizedPath,out entry)
+void Set(normalizedPath,entry)
+void Remove(normalizedPath)
+IReadOnlyList~string~ ListChildren(directoryPath)
+IReadOnlyList~string~ ListDirectories(directoryPath)
+IReadOnlyDictionary~string,DirectoryEntry~ Snapshot()
+void LoadFrom(entries)
}
class DirectoryEntry {
+long Offset
+int Length
+string ContentType
+DateTime CreatedAt
+DateTime UpdatedAt
}
DirectoryMap --> DirectoryEntry : "stores"
```

**Diagram sources**
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [DirectoryEntry.cs:21-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L21-L54)

**Section sources**
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [DirectoryEntry.cs:21-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L21-L54)

### Entry Cache and Pinning
- TTL-based eviction with lazy cleanup on access
- LRU eviction policy excluding pinned entries
- Pins kept until WriteQueue successfully persists and unpins

```mermaid
flowchart TD
Put["Set(path,data,pinned)"] --> Evict["EvictIfNecessary()"]
Get["TryGet(path)"] --> Expired{"Expired and not pinned?"}
Expired --> |Yes| Remove["Remove from cache"] --> ReturnFalse["Return false"]
Expired --> |No| Touch["Touch(LRU, TTL)"] --> ReturnTrue["Return data"]
Unpin["Unpin(path)"] --> Touch
```

**Diagram sources**
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

**Section sources**
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

### Free List Management
- Tracks free blocks as (offset,length) pairs
- Release merges adjacent blocks to reduce fragmentation
- TryAllocate uses first-fit strategy
- Rebuilt on open from Directory + Header Directory area + file length

```mermaid
flowchart TD
Release["Release(offset,len)"] --> MergePrev["Merge preceding if adjacent"]
MergePrev --> MergeNext["Merge successor if adjacent"]
MergeNext --> Store["Store merged interval"]
TryAlloc["TryAllocate(req)"] --> FirstFit["First-fit scan"]
FirstFit --> Split{"Remainder?"}
Split --> |Yes| AddRemainder["Add remainder to free list"]
Split --> |No| Done["Return offset"]
```

**Diagram sources**
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)

**Section sources**
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)

### Write-Ahead Logging and Recovery
- Records: Write/Delete/Commit with CRC over body
- AppendBatch writes all ops + Commit, then fsync
- Recovery scans WAL for committed batches (Commit-followed sequences)
- Truncate clears committed batches after successful header switch

```mermaid
sequenceDiagram
participant Q as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PF as "PackFileWriter"
participant R as "Recovery on Open"
Q->>WAL : AppendBatch(ops)+fsync
Q->>PF : Write data blocks
Q->>PF : WriteDirectoryAndCommit(snapshot)
PF-->>Q : commit ok
Q->>WAL : Truncate()
R->>WAL : RecoverCommittedBatches()
WAL-->>R : List<List<WriteOperation>>
R->>Q : EnqueueBatch(pending)
```

**Diagram sources**
- [WriteAheadLog.cs:83-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L183)
- [WriteQueue.cs:162-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L162-L206)
- [SpeedyPack.cs:145-172](file://src/SiliconLife.Speedy/SpeedyPack.cs#L145-L172)

**Section sources**
- [WriteAheadLog.cs:42-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L378)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [SpeedyPack.cs:145-172](file://src/SiliconLife.Speedy/SpeedyPack.cs#L145-L172)

### Transaction Management
- Local buffering within SpeedyTransaction
- Commit atomically applies to main cache and queue
- Rollback discards buffered operations
- Dispose auto-rolls back if not committed

```mermaid
classDiagram
class IPackTransaction {
<<interface>>
+Write(path, ReadOnlySpan~byte~)
+Write(path, byte[])
+Write~T~(path, value)
+Delete(path)
+Commit()
+Rollback()
+bool IsCommitted
}
class SpeedyTransaction {
-SpeedyPack _pack
-WriteOperation[] _operations
-bool _disposed
+Commit()
+Rollback()
+Dispose()
}
class WriteOperation {
<<abstract>>
+string NormalizedPath
}
class WriteEntry {
+byte[] Data
+string ContentType
}
class DeleteEntry {
+DirectoryEntry? OldEntry
}
IPackTransaction <|.. SpeedyTransaction
WriteOperation <|-- WriteEntry
WriteOperation <|-- DeleteEntry
SpeedyTransaction --> IPackTransaction : "implements"
```

**Diagram sources**
- [IPackTransaction.cs:21-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L49)
- [SpeedyTransaction.cs:21-103](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L103)
- [WriteOperation.cs:19-64](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L64)

**Section sources**
- [SpeedyTransaction.cs:21-103](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L103)
- [IPackTransaction.cs:21-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L49)
- [WriteOperation.cs:19-64](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L64)

### Write Queue and Concurrency
- ConcurrentQueue for producers
- Single-threaded consumer loop with ManualResetEventSlim wake-up
- Deduplicates multiple writes to the same path per batch
- FlushAsync returns a Task that completes after all queued work is persisted

```mermaid
flowchart TD
Enqueue["Enqueue(op)"] --> Signal["Set hasItems"]
Signal --> Loop["Consumer waits"]
Loop --> Dequeue["Dequeue all ops"]
Dequeue --> Dedup["latestByPath merge"]
Dedup --> WAL["AppendBatch + fsync"]
WAL --> Data["AppendEntry(s)"]
Data --> Dir["WriteDirectoryAndCommit"]
Dir --> Trunc["Truncate WAL"]
Trunc --> Unpin["Unpin dirty paths"]
Unpin --> MaybeFlush{"Queue empty?"}
MaybeFlush --> |Yes| Complete["Complete FlushAsync task"]
MaybeFlush --> |No| Loop
```

**Diagram sources**
- [WriteQueue.cs:57-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L57-L206)

**Section sources**
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)

### Path Normalization
- Lowercase, forward-slash separators, trim leading/trailing slashes
- Collapse multiple slashes
- Utility methods for parent/name extraction and combination

**Section sources**
- [PathNormalizer.cs:22-103](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L103)
- [SpeedyPack.cs:208-209](file://src/SiliconLife.Speedy/SpeedyPack.cs#L208-L209)

### CRC32 Integrity Verification
- IEEE 802.3 polynomial
- Used in SpkHeader dual slots and WAL records
- Enables identification and discard of incomplete/truncated writes

**Section sources**
- [Crc32.cs:21-50](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L50)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)
- [WriteAheadLog.cs:258-352](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L258-L352)

### Compaction and Atomic Replacement
- Flush pending writes, snapshot DirectoryMap
- Iterate entries; read from cache or file; append to temp writer
- WriteDirectoryAndCommit to temp file, then atomic File.Move
- Reopen reader/writer/WAL and rebuild queue

**Section sources**
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)

## Dependency Analysis
- SpeedyPack depends on Reader/Writer/WAL/Queue/Cache/DirectoryMap
- Writer depends on FreeList and Header
- Reader depends on Header and deserializes Directory
- Queue depends on Writer, DirectoryMap, EntryCache, WAL
- WAL depends on CRC32
- Header depends on CRC32

```mermaid
graph LR
SP["SpeedyPack"] --> PFReader["PackFileReader"]
SP --> PFWriter["PackFileWriter"]
SP --> WQueue["WriteQueue"]
SP --> WAL["WriteAheadLog"]
SP --> DirMap["DirectoryMap"]
SP --> ECache["EntryCache"]
PFWriter --> FList["FreeList"]
PFWriter --> HDR["SpkHeader"]
PFReader --> HDR
PFReader --> DirMap
WQueue --> PFWriter
WQueue --> DirMap
WQueue --> ECache
WQueue --> WAL
WAL --> CRC["Crc32"]
HDR --> CRC
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [PackFileWriter.cs:34-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L101)
- [PackFileReader.cs:22-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L89)
- [WriteQueue.cs:44-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L44-L55)
- [WriteAheadLog.cs:42-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L110)
- [SpkHeader.cs:45-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L99)
- [Crc32.cs:21-50](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L50)

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [PackFileWriter.cs:34-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L101)
- [PackFileReader.cs:22-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L89)
- [WriteQueue.cs:44-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L44-L55)
- [WriteAheadLog.cs:42-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L110)
- [SpkHeader.cs:45-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L99)
- [Crc32.cs:21-50](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L50)

## Performance Considerations
- Asynchronous writes: producers enqueue and return immediately; background consumer persists
- Deduplication: multiple writes to the same path are merged to reduce I/O and compress Directory
- 4K alignment: minimizes filesystem overhead and improves sequential writes
- Copy-on-Write: avoids blocking readers during updates
- TTL/LRU cache: reduces disk reads for hot entries; pinned entries prevent loss of pending writes
- FreeList merge: reduces fragmentation and improves allocation locality
- WAL batching: amortizes fsync cost across multiple operations
- Compaction: reclaims space by rewriting without holes; recommended after prolonged delete-heavy workloads

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common scenarios and remedies:
- Both header slots unreadable: indicates unrecoverable state; manual intervention required
- WAL present but no valid header: engine attempts recovery by replaying committed batches; if none, file may require migration or manual inspection
- Partial WAL records: engine skips incomplete batches; ensure clean shutdown to minimize partial records
- Read-only instance: attempting write operations throws; open with writable options
- Compaction failures: ensure sufficient disk space; temp file is cleaned up on failure

Operational checks:
- Verify file sizes and header validity via GetFileInfo
- Monitor cache hit rate and TTL behavior
- Use FlushAsync to ensure persistence before shutdown

**Section sources**
- [SpeedyPack.cs:128-134](file://src/SiliconLife.Speedy/SpeedyPack.cs#L128-L134)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:446-468](file://src/SiliconLife.Speedy/SpeedyPack.cs#L446-L468)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)

## Conclusion
SpeedyPack delivers a robust, high-throughput storage engine optimized for low-latency reads and asynchronous writes. Its layered design—dual headers, WAL, Copy-on-Write commit protocol, and in-memory caches—ensures crash consistency and strong isolation guarantees. The compact, maintainable codebase supports straightforward maintenance, predictable performance, and reliable recovery procedures.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Surface and Options
- SpeedyPack.Open/Create: initialize engine and recover state
- Read/Write/Delete/Exists/GetEntryMetadata/ListEntries/ListDirectories: primary storage operations
- BeginTransaction: atomic batch operations
- FlushAsync: wait for persistence
- CompactAsync: defragment and rewrite file
- SpeedyPackOptions: cache TTL, max entries, read-only flag
- SpkFileInfo: header and statistics

**Section sources**
- [SpeedyPack.cs:99-348](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L348)
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)

### Data Model Diagram
```mermaid
erDiagram
DIRECTORYENTRY {
long Offset
int Length
string ContentType
datetime CreatedAt
datetime UpdatedAt
}
```

**Diagram sources**
- [DirectoryEntry.cs:21-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L21-L54)