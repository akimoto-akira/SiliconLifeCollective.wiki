# SpeedyPack Engine

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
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
SpeedyPack is a high-performance binary serialization engine designed for low-latency reads, asynchronous writes, and crash-consistent persistence. It stores data in a compact .spk file format with MessagePack + LZ4 compression, an in-memory directory index, a TTL/LRU entry cache, a Write-Ahead Log (WAL), and a dual-header commit protocol. Transactions are supported via IPackTransaction to ensure atomic batch updates. Automatic compaction reclaims space by rewriting the file without holes.

## Project Structure
The core implementation resides under SiliconLife.Speedy, with integration adapters and auto-compaction under SiliconLife.Fast.Storage.

```mermaid
graph TB
subgraph "SiliconLife.Speedy"
SP["SpeedyPack"]
OPT["SpeedyPackOptions"]
TXI["IPackTransaction"]
INFO["SpkFileInfo"]
DM["DirectoryMap"]
EC["EntryCache"]
WAL["WriteAheadLog"]
WR["PackFileWriter"]
WQ["WriteQueue"]
end
subgraph "SiliconLife.Fast.Storage"
SS["SpeedyStorage"]
AC["SpeedyPackAutoCompactor"]
end
SP --> DM
SP --> EC
SP --> WQ
SP --> WR
SP --> WAL
SS --> SP
AC --> SP
```

**Diagram sources**
- [SpeedyPack.cs:1-120](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L120)
- [SpeedyPackOptions.cs:1-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L1-L41)
- [IPackTransaction.cs:1-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L1-L49)
- [SpkFileInfo.cs:1-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L1-L32)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [WriteAheadLog.cs:1-120](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L120)
- [PackFileWriter.cs:1-120](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L120)
- [WriteQueue.cs:1-31](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L1-L31)
- [SpeedyStorage.cs:1-60](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L60)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

**Section sources**
- [SpeedyPack.cs:1-120](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L120)
- [SpeedyPackOptions.cs:1-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L1-L41)
- [SpeedyStorage.cs:1-60](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L60)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

## Core Components
- SpeedyPack: Entry point orchestrating DirectoryMap, EntryCache, WriteQueue, PackFileWriter, and WriteAheadLog. Provides Open/Create, Read/Write/Delete, transactions, flush, and compaction.
- SpeedyPackOptions: Configuration for cache size/TTL and read-only mode.
- IPackTransaction: Interface for atomic transactional operations.
- SpkFileInfo: File header and statistics record.
- DirectoryMap: In-memory directory index mapping normalized paths to metadata.
- EntryCache: TTL/LRU cache with pinned entries for pending writes.
- WriteAheadLog: Append-only log with CRC protection; supports recovery of committed batches.
- PackFileWriter: Dual-header writer with FreeList allocator and safe commit protocol.
- WriteQueue: Asynchronous single-threaded consumer that enforces WAL-first, then main file write, then header switch, then WAL truncation.
- SpeedyStorage: IStorage adapter over SpeedyPack with key mapping and .md text handling.
- SpeedyPackAutoCompactor: Periodic compaction timer integrated into the application loop.

**Section sources**
- [SpeedyPack.cs:99-202](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L202)
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [IPackTransaction.cs:16-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L49)
- [SpkFileInfo.cs:16-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L16-L32)
- [DirectoryMap.cs:16-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L16-L149)
- [EntryCache.cs:16-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L16-L152)
- [WriteAheadLog.cs:18-120](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L18-L120)
- [PackFileWriter.cs:18-120](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L18-L120)
- [WriteQueue.cs:18-31](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L18-L31)
- [SpeedyStorage.cs:20-66](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L20-L66)
- [SpeedyPackAutoCompactor.cs:19-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L19-L55)

## Architecture Overview
SpeedyPack composes several subsystems to achieve performance and durability:
- Reads bypass disk when cached; otherwise use PackFileReader against the active directory.
- Writes enqueue operations; a background worker persists them using WAL first, then writes data and new directory, then atomically switches headers.
- Compaction rewrites the entire file to eliminate fragmentation.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
App->>SP : Write(path, data)
SP->>SP : Update EntryCache (pinned)
SP->>WQ : Enqueue(WriteEntry)
Note over WQ : Background processing
WQ->>WAL : AppendBatch(ops) + Commit
WQ->>WR : AppendEntry / Release old
WQ->>WR : WriteDirectoryAndCommit()
WQ->>WAL : Truncate()
WQ-->>SP : Unpin entries
```

**Diagram sources**
- [SpeedyPack.cs:204-241](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L241)
- [WriteQueue.cs:18-31](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L18-L31)
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [PackFileWriter.cs:144-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L144-L233)

## Detailed Component Analysis

### Binary Format Design (.spk v2)
- Header area: Two 4K slots at the beginning of the file. Each slot contains a header describing directory offset/length, version, flags, and sequence number. The active slot is chosen by validity and highest sequence.
- Data area: After the 8K header region, data blocks and directory are allocated via a 4K-aligned FreeList.
- Directory: A MessagePack-serialized dictionary mapping normalized paths to DirectoryEntry (offset, length, content type, timestamps).
- Compression: Global MessagePack options enable LZ4 block compression for serialized structures.

Key properties exposed for inspection include magic, version, flags, directory offset/length, and counts by content type.

**Section sources**
- [PackFileWriter.cs:23-33](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L23-L33)
- [PackFileWriter.cs:60-81](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L60-L81)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [SpeedyPack.cs:39-57](file://src/SiliconLife.Speedy/SpeedyPack.cs#L39-L57)
- [SpkFileInfo.cs:16-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L16-L32)

### Write-Ahead Log (WAL) Implementation
- Record layout includes magic, version, type (Write/Delete/Commit), BatchId, payload, and trailing CRC32.
- AppendBatch writes all ops for a batch followed by a Commit record and fsyncs to disk.
- Recovery scans the WAL, groups records by BatchId, and returns only complete committed batches in order.
- On open, any committed-but-not-applied batches are replayed through the normal write path to ensure consistency.

```mermaid
flowchart TD
Start(["Open SpeedyPack"]) --> CheckWal["Scan .wal for records"]
CheckWal --> ParseRec{"Valid record?"}
ParseRec --> |No| Stop["Stop scan (truncate or ignore tail)"]
ParseRec --> |Yes| Group["Group by BatchId"]
Group --> CommitSeen{"Commit record seen?"}
CommitSeen --> |Yes| AddBatch["Mark batch committed"]
CommitSeen --> |No| Pending["Keep pending"]
AddBatch --> Next["Next record"]
Pending --> Next
Next --> ParseRec
Stop --> Replay["Replay committed batches via WriteQueue"]
Replay --> Done(["Ready"])
```

**Diagram sources**
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:145-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L145-L173)

**Section sources**
- [WriteAheadLog.cs:18-120](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L18-L120)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:145-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L145-L173)

### Automatic Compaction Algorithm
- Compaction builds a temporary .spk file, copies all current live entries (from cache or reader), writes a new directory, and commits via dual-header protocol.
- After success, it replaces the original file, clears WAL, reloads readers/writers, and updates the in-memory directory map.
- A dedicated auto-compactor can periodically invoke compaction.

```mermaid
sequenceDiagram
participant SP as "SpeedyPack"
participant WR as "PackFileWriter"
participant FS as "Filesystem"
SP->>SP : FlushAsync()
SP->>SP : Snapshot(DirectoryMap)
SP->>FS : Create temp ".compact.tmp"
loop For each entry
SP->>SP : Get bytes (cache or reader)
SP->>WR : AppendEntryUpdate(path, bytes, ct, old)
end
SP->>WR : WriteDirectoryAndCommit(newEntries)
SP->>WR : Flush()
SP->>FS : Move(temp -> original, overwrite)
SP->>FS : Delete old .wal if exists
SP->>SP : Reload Reader/Writer/WAL
```

**Diagram sources**
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)

**Section sources**
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)
- [SpeedyPackAutoCompactor.cs:19-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L19-L55)

### Cache Management Strategies
- EntryCache uses TTL and LRU eviction. Pinned entries (for not-yet-persisted writes) are excluded from eviction until unpin occurs after successful flush.
- DirectoryMap provides thread-safe access to the in-memory directory index and snapshotting for compaction.

```mermaid
classDiagram
class EntryCache {
-int _maxEntries
-TimeSpan _ttl
-Dictionary~string,CacheEntry~ _cache
+Set(path, data, pinned)
+TryGet(path, out data) bool
+Invalidate(path) void
+Unpin(path) void
}
class CacheEntry {
+byte[] Data
+DateTime ExpiresAt
+DateTime LastAccessed
+bool Pinned
}
class DirectoryMap {
-Dictionary~string,DirectoryEntry~ _entries
+TryGet(path, out entry) bool
+Set(path, entry) void
+Remove(path) void
+Snapshot() IReadOnlyDictionary
}
EntryCache --> CacheEntry : "contains"
```

**Diagram sources**
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)

**Section sources**
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)

### PackFileWriter Internals
- Dual-header commit protocol ensures atomicity: write new directory, fsync; write opposite header slot, fsync; switch active slot; release old directory to FreeList.
- FreeList allocator manages 4K-aligned blocks, reusing free space and extending file size when needed.

```mermaid
flowchart TD
A["Start WriteDirectoryAndCommit"] --> B["Serialize new Directory"]
B --> C["Allocate new dir block (FreeList)"]
C --> D["Write dir bytes + fsync"]
D --> E["Write new Header to opposite slot + fsync"]
E --> F["Switch active slot"]
F --> G["Release old directory to FreeList"]
G --> H["End"]
```

**Diagram sources**
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)

**Section sources**
- [PackFileWriter.cs:18-120](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L18-L120)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)

### PackFileReader Internals
- Opens existing files, reads active header, loads directory, and exposes random-access reads at offsets.
- Used during startup, compaction, and normal reads when cache misses occur.

**Section sources**
- [SpeedyPack.cs:127-134](file://src/SiliconLife.Speedy/SpeedyPack.cs#L127-L134)
- [SpeedyPack.cs:244-257](file://src/SiliconLife.Speedy/SpeedyPack.cs#L244-L257)

### Transaction Support (SpeedyTransaction)
- BeginTransaction returns an IPackTransaction. Operations are buffered locally and applied atomically on Commit.
- Rollback discards buffered operations. Disposing without committing rolls back.
- Internally, ApplyTransactionBatch updates the in-memory cache/directory and enqueues the batch for persistence.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant TX as "SpeedyTransaction"
App->>SP : BeginTransaction()
SP-->>App : IPackTransaction
App->>TX : Write/Delete multiple times
App->>TX : Commit()
TX->>SP : ApplyTransactionBatch(ops)
SP->>SP : Update cache/directory
SP->>WQ : EnqueueBatch(ops)
App->>TX : Dispose/Rollback (if error)
```

**Diagram sources**
- [SpeedyPack.cs:349-354](file://src/SiliconLife.Speedy/SpeedyPack.cs#L349-L354)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)
- [IPackTransaction.cs:16-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L49)

**Section sources**
- [SpeedyPack.cs:349-354](file://src/SiliconLife.Speedy/SpeedyPack.cs#L349-L354)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)
- [IPackTransaction.cs:16-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L49)

### Integration Adapters and Auto-Compaction
- SpeedyStorage maps keys to paths, handles .json/.md conventions, and delegates to SpeedyPack.
- SpeedyPackAutoCompactor runs on a timer to periodically compact the pack.

**Section sources**
- [SpeedyStorage.cs:20-66](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L20-L66)
- [SpeedyStorage.cs:70-145](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L70-L145)
- [SpeedyPackAutoCompactor.cs:19-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L19-L55)

## Dependency Analysis
```mermaid
graph LR
SP["SpeedyPack"] --> DM["DirectoryMap"]
SP --> EC["EntryCache"]
SP --> WQ["WriteQueue"]
SP --> WR["PackFileWriter"]
SP --> WAL["WriteAheadLog"]
SS["SpeedyStorage"] --> SP
AC["SpeedyPackAutoCompactor"] --> SP
```

**Diagram sources**
- [SpeedyPack.cs:1-120](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L120)
- [SpeedyStorage.cs:1-60](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L60)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

**Section sources**
- [SpeedyPack.cs:1-120](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L120)
- [SpeedyStorage.cs:1-60](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L60)
- [SpeedyPackAutoCompactor.cs:1-55](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L1-L55)

## Performance Considerations
- Use Write<T> for structured objects; JSON serialization is optimized with reference preservation and depth limits.
- Prefer batching via transactions to reduce overhead and improve throughput.
- Tune EntryCacheTtl and MaxCacheEntries based on working set size and memory budget.
- Schedule periodic compaction to reclaim space and maintain read latency.
- Avoid excessive small writes; group related changes into transactions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Both header slots corrupted: Opening will fail if neither header slot is valid; WAL-only recovery is not supported in this case.
- WAL residue: On open, incomplete fragments are truncated; committed batches are replayed automatically.
- Compaction failures: Temporary files are cleaned up on errors; the original file remains intact.
- Read-only mode: Any write/delete/transaction attempts throw an exception indicating read-only state.
- Migration: Legacy v1 files are detected and migrated to v2 atomically before opening.

**Section sources**
- [SpeedyPack.cs:127-134](file://src/SiliconLife.Speedy/SpeedyPack.cs#L127-L134)
- [SpeedyPack.cs:145-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L145-L173)
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)
- [SpeedyPack.cs:477-481](file://src/SiliconLife.Speedy/SpeedyPack.cs#L477-L481)
- [SpeedyPack.cs:516-582](file://src/SiliconLife.Speedy/SpeedyPack.cs#L516-L582)

## Conclusion
SpeedyPack delivers fast, crash-consistent storage through a carefully designed binary format, WAL-backed atomicity, dual-header commits, and efficient caching. Its transaction API and automatic compaction make it suitable for high-throughput applications requiring durability and predictable performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options (examples)
- EntryCacheTtl: Controls TTL for cached entries.
- MaxCacheEntries: Maximum number of entries retained in memory.
- ReadOnly: Open pack in read-only mode.

Usage examples:
- Open with defaults: SpeedyPack.Open("data.spk")
- Open with custom options: SpeedyPack.Open("data.spk", new SpeedyPackOptions { EntryCacheTtl = TimeSpan.FromMinutes(10), MaxCacheEntries = 200_000 })
- Read-only: SpeedyPack.Open("data.spk", new SpeedyPackOptions { ReadOnly = true })

**Section sources**
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [SpeedyPack.cs:99-122](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L122)

### Memory Management Considerations
- Pinned entries prevent eviction while writes are pending; they are unpinned after successful flush.
- Large datasets may require increasing MaxCacheEntries and tuning TTL to balance memory usage and hit rate.
- Compaction reduces fragmentation but temporarily increases memory and IO usage.

**Section sources**
- [EntryCache.cs:55-120](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L55-L120)
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)