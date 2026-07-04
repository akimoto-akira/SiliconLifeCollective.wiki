# File I/O Operations

<cite>
**Referenced Files in This Document**
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
- [SpkHeader.cs](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [Crc32.cs](file://src/SiliconLife.Speedy/Internal/Crc32.cs)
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
This document explains the file I/O subsystem for .spk packages, focusing on PackFileWriter and PackFileReader. It covers:
- Dual-buffer header commit protocol for atomic updates
- FreeList-based space reclamation with 4K alignment
- Entry append and directory update procedures
- Read operations including random access and buffer management
- Low-level file operations, error handling, and integrity monitoring
- Concurrent access patterns and thread safety considerations

The design ensures crash consistency via copy-on-write data blocks, dual-header slots, and a write-ahead log (WAL).

## Project Structure
At the core are two readers/writers that operate on a fixed layout:
- Two 4KB header slots at the beginning of the file
- Data blocks and directory area allocated from a free list starting after the headers

```mermaid
graph TB
A["PackFileWriter<br/>Append + Commit"] --> B["FreeList<br/>Allocate/Release"]
A --> C["SpkHeader<br/>Dual-slot Write/Read"]
D["PackFileReader<br/>Random Access"] --> C
E["WriteQueue<br/>Async Batch Pipeline"] --> A
E --> F["WriteAheadLog<br/>Batch WAL"]
G["DirectoryMap<br/>In-memory Index"] --> A
H["EntryCache<br/>TTL/LRU Cache"] --> E
I["SpeedyPack<br/>Orchestrator"] --> E
I --> D
```

**Diagram sources**
- [PackFileWriter.cs:34-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L81)
- [PackFileReader.cs:22-43](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L43)
- [FreeList.cs:28-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L57)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [WriteAheadLog.cs:42-77](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L77)
- [DirectoryMap.cs:20-35](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L35)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)

**Section sources**
- [PackFileWriter.cs:18-33](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L18-L33)
- [SpkHeader.cs:16-44](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L16-L44)

## Core Components
- PackFileWriter: Implements 4K-aligned allocation, entry appending, directory serialization, and dual-header commit.
- PackFileReader: Selects active header by CRC and sequence, loads directory, and performs random reads.
- FreeList: In-memory free block table with first-fit allocation and adjacent block merging.
- SpkHeader: Dual-buffer header with CRC validation and versioning.
- WriteAheadLog: Append-only batched records with per-record CRC and commit markers.
- WriteQueue: Asynchronous single-consumer pipeline coordinating WAL, main file writes, and header commit.
- DirectoryMap: Thread-safe in-memory index used to build directory snapshots.
- EntryCache: TTL/LRU cache supporting pinned entries for pending writes.
- SpeedyPack: High-level orchestrator integrating all components and handling recovery.

**Section sources**
- [PackFileWriter.cs:34-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L81)
- [PackFileReader.cs:22-43](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L43)
- [FreeList.cs:28-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L57)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [WriteAheadLog.cs:42-77](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L77)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [DirectoryMap.cs:20-35](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L35)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)

## Architecture Overview
The system uses three lines of defense for crash consistency:
- Copy-on-write data blocks and directory updates
- Dual-header slot switching with fsync
- WAL replay for committed but not yet applied batches

```mermaid
sequenceDiagram
participant App as "Caller"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
participant RD as "PackFileReader"
participant FS as "File System"
App->>SP : Write(path, data)
SP->>WQ : Enqueue(WriteEntry)
Note over WQ : Single consumer loop
WQ->>WAL : AppendBatch(ops) + fsync
WQ->>WR : AppendEntry(data), Release old
WQ->>WR : WriteDirectoryAndCommit(snapshot)
WR->>FS : Write data blocks + new directory
WR->>FS : Write opposite header slot + fsync
WQ->>WAL : Truncate()
App-->>SP : FlushAsync() waits for completion
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)

## Detailed Component Analysis

### PackFileWriter: Dual-buffer writing, FreeList allocator, and commit protocol
- File layout: Two 4KB header slots followed by data and directory areas.
- Creation: Initializes both header slots to zero, writes valid slot A, sets initial directory offset and length, and flushes to disk.
- Open: Ensures minimum file size, rebuilds FreeList from current directory and file length.
- Allocation: First-fit from FreeList; if none, extends file and allocates at end. All allocations are 4K aligned.
- AppendEntry: Allocates aligned space, writes data, returns DirectoryEntry with timestamps.
- AppendEntryUpdate: Reuses creation timestamp from old entry.
- ReleaseEntry: Returns aligned old block to FreeList.
- WriteDirectoryAndCommit: Serializes directory, allocates new location, writes and fsyncs directory, writes new header to opposite slot and fsyncs, switches active slot, then releases old directory area.

```mermaid
flowchart TD
Start(["WriteDirectoryAndCommit"]) --> SerializeDir["Serialize directory to bytes"]
SerializeDir --> AllocateDir["Allocate aligned dir block"]
AllocateDir --> WriteDir["Write dir bytes + fsync"]
WriteDir --> BuildNewHdr["Build new header with updated dir offset/length and incremented sequence"]
BuildNewHdr --> WriteOppositeSlot["Write header to opposite slot + fsync"]
WriteOppositeSlot --> SwitchActive["Switch active slot in memory"]
SwitchActive --> ReleaseOldDir["Release old dir area to FreeList"]
ReleaseOldDir --> End(["Done"])
```

**Diagram sources**
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)

**Section sources**
- [PackFileWriter.cs:60-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L60-L81)
- [PackFileWriter.cs:87-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L87-L101)
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)
- [PackFileWriter.cs:144-183](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L144-L183)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [PackFileWriter.cs:263-280](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L263-L280)

### PackFileReader: Active header selection and random access
- Active header selection: Reads both slots, validates CRC and magic/version, prefers larger sequence when both valid.
- LoadDirectory: Reads directory bytes from header and deserializes into an ordinal-comparer dictionary.
- ReadAt: Random read at arbitrary offset and length.

```mermaid
classDiagram
class PackFileReader {
-string _filePath
-FileStream _stream
-BinaryReader _reader
-object _lock
+Open(filePath) PackFileReader
+TryReadActiveHeader() (SpkHeader, int)?
+LoadDirectory(header) Dictionary<string, DirectoryEntry>
+ReadHeader() SpkHeader
+ReadAt(offset, length) byte[]
+Dispose() void
}
class SpkHeader {
+TryReadSlot(stream, slotIndex) SpkHeader?
+CreateNew() SpkHeader
+WriteToSlot(stream, slotIndex) void
}
PackFileReader --> SpkHeader : "reads/validates"
```

**Diagram sources**
- [PackFileReader.cs:22-118](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L118)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)

**Section sources**
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)
- [PackFileReader.cs:67-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L67-L89)
- [PackFileReader.cs:104-111](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L104-L111)

### FreeList: Space reclamation and allocation
- Maintains sorted free blocks keyed by offset.
- Release merges with adjacent preceding/successor blocks to reduce fragmentation.
- TryAllocate uses first-fit strategy; remaining tail is re-added to free list.
- Thread-safe via internal lock.

```mermaid
flowchart TD
RStart(["Release(offset,length)"]) --> FindPrev["Scan for adjacent preceding block"]
FindPrev --> MergePrev{"Found?"}
MergePrev --> |Yes| ExtendPrev["Extend previous block"]
MergePrev --> |No| KeepOffset["Keep provided offset"]
ExtendPrev --> FindNext["Check successor block at mergedOffset+mergedLength"]
KeepOffset --> FindNext
FindNext --> MergeNext{"Found?"}
MergeNext --> |Yes| ExtendNext["Extend merged length"]
MergeNext --> |No| InsertBlock["Insert merged block"]
ExtendNext --> InsertBlock
InsertBlock --> REnd(["Done"])
```

**Diagram sources**
- [FreeList.cs:63-104](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L63-L104)

**Section sources**
- [FreeList.cs:28-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L57)
- [FreeList.cs:111-142](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L111-L142)

### SpkHeader: Dual-buffer header format and integrity
- SlotSize = 4096, TotalHeaderSize = 8192.
- Header body includes magic, version, flags, directory offset/length, sequence; CRC32 covers body.
- WriteToSlot clears entire slot, writes payload and CRC.
- TryReadSlot validates magic, version, CRC, and bounds.

```mermaid
classDiagram
class SpkHeader {
+byte[] Magic
+ushort Version
+ushort Flags
+long DirectoryOffset
+int DirectoryLength
+long Sequence
+CreateNew() SpkHeader
+WriteToSlot(stream, slotIndex) void
+TryReadSlot(stream, slotIndex) SpkHeader?
+TryReadLegacyV1(stream) SpkHeader?
}
class Crc32 {
+Compute(data) uint
}
SpkHeader --> Crc32 : "CRC computation"
```

**Diagram sources**
- [SpkHeader.cs:45-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L99)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)

**Section sources**
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [SpkHeader.cs:84-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L84-L99)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)

### WriteAheadLog: Batched durability and recovery
- Record format includes magic, version, type, batchId, payload, and per-record CRC32.
- AppendBatch writes multiple records plus a Commit record and fsyncs.
- RecoverCommittedBatches scans and returns only complete batches ending with Commit.
- Truncate clears WAL after successful header switch.

```mermaid
sequenceDiagram
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant FS as "File System"
WQ->>WAL : AppendBatch(ops)
WAL->>FS : Write records + CRC + Commit + fsync
Note over WAL : Only batches followed by Commit are considered committed
WQ->>WAL : Truncate() after header commit succeeds
```

**Diagram sources**
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [WriteAheadLog.cs:116-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L116-L125)

**Section sources**
- [WriteAheadLog.cs:42-77](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L77)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)

### WriteQueue: Asynchronous batching and pipeline orchestration
- Single consumer loop processes enqueued operations in batches.
- Merges duplicate writes to same path before processing.
- Steps: WAL pre-write, main file data writes, directory snapshot and commit, WAL truncate, unpin cache entries.

```mermaid
flowchart TD
QStart(["ConsumeLoop"]) --> WaitItems["Wait for items"]
WaitItems --> Dequeue["Dequeue ops"]
Dequeue --> MergeDup["Merge duplicates by path"]
MergeDup --> WALPre["AppendBatch to WAL + fsync"]
WALPre --> MainWrites["Write data blocks + update DirectoryMap"]
MainWrites --> DirCommit["Snapshot + WriteDirectoryAndCommit"]
DirCommit --> WALTrunc["Truncate WAL"]
WALTrunc --> Unpin["Unpin cached entries"]
Unpin --> QEnd(["Done"])
```

**Diagram sources**
- [WriteQueue.cs:90-145](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L90-L145)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)

**Section sources**
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)

### DirectoryMap and EntryCache: Indexing and caching
- DirectoryMap: Thread-safe dictionary with snapshot support and directory listing helpers.
- EntryCache: TTL/LRU cache with pinning for pending writes; unpinned entries subject to eviction.

```mermaid
classDiagram
class DirectoryMap {
-Dictionary<string, DirectoryEntry> _entries
+TryGet(path, out entry) bool
+Set(path, entry) void
+Remove(path) void
+ListChildren(dirPath) IReadOnlyList<string>
+ListDirectories(dirPath) IReadOnlyList<string>
+Snapshot() IReadOnlyDictionary<string, DirectoryEntry>
+LoadFrom(entries) void
}
class EntryCache {
-Dictionary<string, CacheEntry> _cache
+Set(path, data, pinned) void
+TryGet(path, out data) bool
+Invalidate(path) void
+Unpin(path) void
}
EntryCache <.. DirectoryMap : "used by WriteQueue"
```

**Diagram sources**
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

**Section sources**
- [DirectoryMap.cs:20-35](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L35)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)

### SpeedyPack: Orchestration and recovery
- Open: Detects legacy v1 files and migrates, selects active header, loads directory, opens writer and WAL, recovers committed batches, and starts WriteQueue.
- Create: Creates fresh .spk and cleans any residual WAL.
- Provides high-level APIs for write, flush, compact, and transactional operations.

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [SpeedyPack.cs:178-202](file://src/SiliconLife.Speedy/SpeedyPack.cs#L178-L202)

## Dependency Analysis
Key dependencies and relationships:
- PackFileWriter depends on FreeList and SpkHeader for allocation and header management.
- PackFileReader depends on SpkHeader for header validation and directory loading.
- WriteQueue coordinates WAL, PackFileWriter, DirectoryMap, and EntryCache.
- SpeedyPack orchestrates all components and handles recovery.

```mermaid
graph TB
SP["SpeedyPack"] --> WQ["WriteQueue"]
WQ --> WAL["WriteAheadLog"]
WQ --> WR["PackFileWriter"]
WQ --> DM["DirectoryMap"]
WQ --> EC["EntryCache"]
WR --> FL["FreeList"]
WR --> SH["SpkHeader"]
PR["PackFileReader"] --> SH
```

**Diagram sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [PackFileWriter.cs:34-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L81)
- [PackFileReader.cs:22-43](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L43)
- [FreeList.cs:28-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L57)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)

**Section sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [PackFileWriter.cs:34-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L81)
- [PackFileReader.cs:22-43](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L43)
- [FreeList.cs:28-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L57)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)

## Performance Considerations
- 4K alignment reduces filesystem overhead and improves sequential write performance.
- First-fit allocation in FreeList is O(n); acceptable given project principles and typical workloads.
- Merging adjacent free blocks minimizes fragmentation.
- Asynchronous batching reduces latency for callers while ensuring durability via WAL.
- EntryCache with TTL/LRU and pinning avoids repeated disk reads for hot data and prevents loss of pending writes.
- Directory snapshotting and serializing only once per batch reduces MessagePack overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Invalid header slots: Both invalid indicates corruption; ensure WAL exists and can be replayed.
- CRC mismatches: Check Crc32 implementation and storage integrity.
- Stuck flush: Inspect WriteQueue consumer loop and exceptions; verify WAL truncation occurs after header commit.
- Fragmentation growth: Monitor FreeList BlockCount and TotalFreeBytes; consider compaction.
- Recovery failures: Validate WAL records and commit markers; ensure only complete batches are replayed.

**Section sources**
- [PackFileReader.cs:94-99](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L94-L99)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [WriteQueue.cs:120-133](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L120-L133)
- [FreeList.cs:37-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L37-L57)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)

## Conclusion
PackFileWriter and PackFileReader implement a robust, crash-consistent .spk storage engine using dual-buffer headers, FreeList-based allocation, and WAL-backed batching. The design balances low-latency reads with durable, atomic writes, while providing clear paths for recovery and maintenance through compaction and integrity checks.

[No sources needed since this section summarizes without analyzing specific files]