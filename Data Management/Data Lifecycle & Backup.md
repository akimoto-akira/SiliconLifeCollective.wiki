# Data Lifecycle & Backup

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [SpkHeader.cs](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs)
- [Crc32.cs](file://src/SiliconLife.Speedy/Internal/Crc32.cs)
- [SpeedyTransaction.cs](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [architecture.md](file://docs/en/architecture.md)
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
This document describes the data lifecycle and backup mechanisms for the project’s storage subsystems. It focuses on:
- Crash-consistent write-ahead logging and atomic commit protocols
- Transaction management and atomic operations
- Data archival, retention, and cleanup strategies
- Backup and restore procedures for both file system and SpeedyPack storage formats
- Integrity verification, checksum validation, and corruption detection
- Disaster recovery, point-in-time recovery, and cross-platform migration
- Compression, deduplication, and storage optimization during backups
- Automated backup scheduling, incremental strategies, and verification

## Project Structure
The storage stack is composed of:
- A high-performance embedded pack format (.spk) with write-ahead logging and dual-header atomic commits
- A registry and auto-compactor for the single pack instance
- Storage adapters for general key-value, time-series, and work-note data
- File system storage for comparison and migration scenarios
- Knowledge network backup utilities

```mermaid
graph TB
subgraph "Fast Application"
REG["SpeedyPackRegistry<br/>Singleton pack owner"]
ADAPTERS["Storage Adapters<br/>SpeedyStorage / Time / WorkNote"]
COMPACT["SpeedyPackAutoCompactor<br/>Periodic compaction"]
end
subgraph "SpeedyPack Engine"
SPK["SpeedyPack<br/>Open/Create"]
WAL["WriteAheadLog<br/>WAL append + truncate"]
WQ["WriteQueue<br/>Async batch + commit"]
PF_WR["PackFileWriter<br/>Dual-header commit"]
PF_RD["PackFileReader<br/>Active header selection"]
HDR["SpkHeader<br/>CRC + Sequence"]
CRC["Crc32<br/>Checksum"]
end
FS["FileSystemStorage<br/>Flat files"]
FST["FileSystemTimeStorage<br/>Time-indexed files"]
ADAPTERS --> REG
REG --> SPK
SPK --> WAL
SPK --> WQ
WQ --> PF_WR
PF_WR --> HDR
PF_RD --> HDR
PF_RD --> CRC
SPK -. optional .-> FS
SPK -. optional .-> FST
```

**Diagram sources**
- [SpeedyPackRegistry.cs:32-66](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L32-L66)
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteAheadLog.cs:42-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L125)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [PackFileWriter.cs:34-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L101)
- [PackFileReader.cs:22-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L62)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [FileSystemTimeStorage.cs:26-34](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L34)

**Section sources**
- [architecture.md:587-649](file://docs/en/architecture.md#L587-L649)

## Core Components
- SpeedyPack: Composes DirectoryMap, EntryCache, and WriteQueue to provide low-latency read/write with crash consistency.
- WriteAheadLog: Ensures durability by pre-writing WAL records with CRC and fsync before applying changes.
- WriteQueue: Asynchronous batch processor that merges duplicates, persists WAL, writes data and directory, atomically switches headers, and truncates WAL.
- PackFileWriter: Allocates 4K-aligned blocks, serializes directory, and performs dual-header atomic commit with fsync guarantees.
- PackFileReader: Selects the active header by CRC validity and higher sequence, then loads directory.
- SpkHeader: Defines dual-slot header with CRC and monotonic sequence for crash recovery.
- Crc32: IEEE 802.3 CRC used for header and WAL integrity checks.
- Transactions: IPackTransaction and SpeedyTransaction provide atomic groups of operations with commit/rollback semantics.
- Registry and AutoCompactor: Singleton pack ownership and periodic compaction to reclaim space.
- Storage Adapters: SpeedyStorage, SpeedyTimeStorage, SpeedyWorkNoteStorage; plus FileSystemStorage and FileSystemTimeStorage for migration and backup.

**Section sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteAheadLog.cs:42-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L125)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [PackFileWriter.cs:34-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L101)
- [PackFileReader.cs:22-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L62)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpeedyTransaction.cs:21-74](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L74)
- [SpeedyPackRegistry.cs:32-66](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L32-L66)
- [SpeedyPackAutoCompactor.cs:22-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L53)
- [SpeedyStorage.cs:30-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L48)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [FileSystemTimeStorage.cs:26-34](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L34)

## Architecture Overview
The system achieves crash consistency and atomicity through a layered design:
- WAL pre-write with CRC ensures partial failures are recoverable
- Writer appends data blocks to new locations (copy-on-write)
- Directory is serialized and written to a new location
- Dual-header commit writes to the alternate slot, fsyncs, then switches active slot
- WAL is truncated after successful commit
- Readers select the active header by CRC validity and higher sequence

```mermaid
sequenceDiagram
participant App as "Application"
participant Tx as "IPackTransaction"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PF as "PackFileWriter"
participant HDR as "SpkHeader"
App->>Tx : "Begin transaction"
Tx->>WQ : "Buffer Write/Delete"
App->>Tx : "Commit()"
Tx->>WQ : "ApplyTransactionBatch()"
WQ->>WAL : "AppendBatch(ops) + fsync"
WQ->>PF : "AppendEntry(...) for writes"
WQ->>PF : "WriteDirectoryAndCommit(entries)"
PF->>HDR : "Write opposite slot + fsync"
PF->>HDR : "Switch active slot"
WQ->>WAL : "Truncate()"
WQ-->>App : "FlushAsync complete"
```

**Diagram sources**
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpeedyTransaction.cs:64-74](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L64-L74)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [SpkHeader.cs:84-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L84-L99)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)

## Detailed Component Analysis

### Write-Ahead Logging and Crash Recovery
- WAL records include type, batch ID, payload, and CRC. Only batches followed by a Commit record are considered complete.
- On open, pending committed batches are replayed and applied; otherwise, WAL is truncated.
- After successful commit, WAL is truncated to remove applied batches.

```mermaid
flowchart TD
Start(["Open SpeedyPack"]) --> Detect["Detect legacy v1?"]
Detect --> |Yes| Migrate["Migrate to v2"]
Detect --> |No| ReadHdr["Read dual Header slots"]
ReadHdr --> Pick["Pick active header by CRC + Sequence"]
Pick --> ScanWAL["Scan WAL for committed batches"]
ScanWAL --> Replay{"Pending batches?"}
Replay --> |Yes| Apply["Enqueue batches to WriteQueue<br/>FlushAsync()"]
Apply --> Trunc["Truncate WAL"]
Replay --> |No| Trunc
Trunc --> Ready(["Ready"])
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [WriteAheadLog.cs:131-169](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L169)
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)

**Section sources**
- [WriteAheadLog.cs:42-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L125)
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)

### Atomic Commit Protocol and Header Management
- Data blocks are appended to new locations (copy-on-write).
- Directory is serialized and written to a new location, fsynced.
- New header is written to the opposite slot, fsynced, then active slot is switched.
- Old directory area is released to free list only after the switch.

```mermaid
sequenceDiagram
participant WQ as "WriteQueue"
participant PF as "PackFileWriter"
participant HDR as "SpkHeader"
WQ->>PF : "AppendEntry(...) for each write"
WQ->>PF : "WriteDirectoryAndCommit(snapshot)"
PF->>PF : "Serialize Directory + allocate new area"
PF->>PF : "Write Directory + fsync"
PF->>HDR : "Write opposite slot + fsync"
PF->>HDR : "Switch active slot"
PF->>PF : "Release old Directory to FreeList"
```

**Diagram sources**
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [SpkHeader.cs:84-99](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L84-L99)

**Section sources**
- [PackFileWriter.cs:185-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L185-L233)
- [SpkHeader.cs:16-44](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L16-L44)

### Transaction Management and Atomic Operations
- IPackTransaction buffers operations locally until Commit.
- SpeedyTransaction supports Write(raw/json), Delete, Commit, and Rollback.
- Commit applies the batch atomically to the pack via WriteQueue.

```mermaid
classDiagram
class IPackTransaction {
+Write(path, data)
+Write~T~(path, value)
+Delete(path)
+Commit()
+Rollback()
+IsCommitted
}
class SpeedyTransaction {
-SpeedyPack _pack
-WriteOperation[] _operations
+Commit()
+Rollback()
+Dispose()
}
IPackTransaction <|.. SpeedyTransaction
```

**Diagram sources**
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpeedyTransaction.cs:21-74](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L74)

**Section sources**
- [IPackTransaction.cs:16-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L48)
- [SpeedyTransaction.cs:64-74](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L64-L74)

### Data Integrity, Checksum Validation, and Corruption Detection
- Header integrity: CRC32 over header body; only valid headers are considered.
- WAL records: CRC32 over record body; incomplete or mismatched records are ignored.
- During recovery, the active header is selected by CRC validity and higher sequence.

```mermaid
flowchart TD
A["Read Header Slot A"] --> B{"Valid CRC + Magic + Version?"}
C["Read Header Slot B"] --> D{"Valid CRC + Magic + Version?"}
B --> |Yes| E["Compare Sequence"]
D --> |Yes| E
E --> |A>=B| F["Use Slot A as Active"]
E --> |B>A| G["Use Slot B as Active"]
B --> |No| H["Fallback to Slot B"]
D --> |No| I["Fallback to Slot A"]
H --> J["Fallback to legacy parse"]
I --> J
```

**Diagram sources**
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)
- [SpkHeader.cs:105-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L105-L138)
- [Crc32.cs:42-48](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L42-L48)

**Section sources**
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)
- [SpkHeader.cs:101-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L101-L138)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)

### Backup and Restore Procedures

#### File System Storage Backup and Restore
- FileSystemStorage stores each key as a single-line JSON record in flat files.
- Backup copies the base directory; restore replaces target directory with backup.
- Time-indexed storage organizes entries by date/time hierarchy.

```mermaid
flowchart TD
BS["Backup Source (FS)"] --> CP["Copy Directory Tree"]
CP --> DST["Destination Path"]
RS["Restore Source (Backup)"] --> RM["Remove Target"]
RM --> RP["Replicate Backup Tree"]
```

**Diagram sources**
- [FileSystemStorage.cs:54-123](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L123)
- [FileSystemTimeStorage.cs:26-34](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L34)

**Section sources**
- [FileSystemStorage.cs:54-123](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L123)
- [FileSystemTimeStorage.cs:26-34](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L34)

#### SpeedyPack Storage Backup and Restore
- Backup: Copy the .spk file and its companion .wal file while the system is quiescent or closed.
- Restore: Replace .spk and .wal with backup copies, then reopen; recovery replays WAL and selects active header.
- For point-in-time recovery: keep multiple .spk snapshots and restore the desired one; WAL can be replayed if present.

```mermaid
sequenceDiagram
participant Admin as "Admin"
participant SPK as "SpeedyPack"
participant FS as "File System"
Admin->>SPK : "Close pack (shutdown)"
Admin->>FS : "Copy *.spk + *.wal"
Admin->>SPK : "Restore *.spk + *.wal"
Admin->>SPK : "Open()"
SPK->>SPK : "Recover pending batches"
SPK->>SPK : "Select active header by CRC + Sequence"
SPK-->>Admin : "Ready"
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [WriteAheadLog.cs:131-169](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L169)
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)

### Data Archival, Retention, and Cleanup
- Auto-compaction: Periodic compaction reclaims free space by rewriting live data and updating directory, minimizing fragmentation.
- Manual compaction: Triggered via SpeedyPack API to reclaim space proactively.
- Entry cache: TTL-based cache with LRU eviction; pinned entries remain until persistence completes.

```mermaid
flowchart TD
Tick["AutoCompactor Tick"] --> Compact["Pack.CompactAsync()"]
Compact --> Rebuild["Rewrite live entries to new blocks"]
Rebuild --> UpdateDir["Write new Directory + dual-header commit"]
UpdateDir --> FreeOld["Free old Directory area"]
```

**Diagram sources**
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)

**Section sources**
- [SpeedyPackAutoCompactor.cs:22-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L53)
- [PackFileWriter.cs:185-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L185-L233)

### Cross-Platform Data Migration
- Use FileSystemStorage adapters to export/import data to portable formats.
- Knowledge network provides explicit Backup/Restore helpers for knowledge graph and entries.
- For migrating from file system to SpeedyPack, iterate keys and write via SpeedyStorage.

```mermaid
flowchart TD
FS["File System Keys"] --> Export["Export to portable JSON"]
Export --> Import["Import via SpeedyStorage"]
Import --> SPK["SpeedyPack (.spk/.wal)"]
```

**Diagram sources**
- [FileSystemStorage.cs:54-123](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L123)
- [SpeedyStorage.cs:30-66](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L66)
- [KnowledgeNetwork.cs:643-665](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L643-L665)

**Section sources**
- [KnowledgeNetwork.cs:643-665](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L643-L665)

### Data Compression, Deduplication, and Optimization
- Compression: MessagePack serialization with LZ4 compression is enabled by default for SpeedyPack.
- Deduplication: WriteQueue merges duplicate writes to the same path, keeping only the latest, reducing I/O and directory size.
- Alignment and allocation: 4K-aligned free-list allocator minimizes fragmentation and improves sequential IO.

**Section sources**
- [SpeedyPack.cs:46-57](file://src/SiliconLife.Speedy/SpeedyPack.cs#L46-L57)
- [WriteQueue.cs:156-160](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L156-L160)
- [PackFileWriter.cs:263-280](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L263-L280)

### Automated Backup Scheduling and Verification
- Scheduling: Implement external scheduler to periodically close the pack, copy .spk/.wal, and reopen.
- Incremental: Not implemented in code; recommended approach is to snapshot .spk at intervals and retain recent WAL for replay.
- Verification: Compare directory counts and checksums post-restore; optionally verify a random subset of entries by path.

[No sources needed since this section provides general guidance]

## Dependency Analysis
```mermaid
graph LR
REG["SpeedyPackRegistry"] --> SPK["SpeedyPack"]
SPK --> WAL["WriteAheadLog"]
SPK --> WQ["WriteQueue"]
WQ --> PF_WR["PackFileWriter"]
PF_WR --> HDR["SpkHeader"]
PF_RD["PackFileReader"] --> HDR
PF_RD --> CRC["Crc32"]
ADAPTERS["Storage Adapters"] --> REG
COMPACT["SpeedyPackAutoCompactor"] --> SPK
```

**Diagram sources**
- [SpeedyPackRegistry.cs:32-66](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L32-L66)
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteAheadLog.cs:42-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L125)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [PackFileWriter.cs:34-101](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L101)
- [PackFileReader.cs:22-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L62)
- [SpkHeader.cs:45-78](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L78)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [SpeedyPackAutoCompactor.cs:22-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L53)

**Section sources**
- [SpeedyPackRegistry.cs:32-66](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L32-L66)
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)

## Performance Considerations
- Asynchronous batching reduces per-operation overhead; merged duplicate writes minimize I/O.
- Dual-header commit avoids blocking readers and ensures at least one consistent slot.
- Compression reduces I/O; alignment and free-list reduce fragmentation.
- Auto-compaction prevents fragmentation growth and maintains performance over time.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Symptom: Pack fails to open with invalid headers
  - Cause: Corrupted header slots or legacy format
  - Action: Ensure both slots are valid; allow migration to v2; verify CRC and sequence
- Symptom: WAL appears after crash but no data change
  - Cause: Commit marker missing or truncated
  - Action: Replay WAL on open; confirm batch completeness; truncate after successful commit
- Symptom: Frequent cache misses
  - Cause: TTL too short or max entries too low
  - Action: Adjust SpeedyPackOptions; monitor cache hit rate
- Symptom: Fragmentation growth
  - Cause: High churn without compaction
  - Action: Enable or increase compaction frequency

**Section sources**
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)
- [SpkHeader.cs:101-138](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L101-L138)
- [WriteAheadLog.cs:131-169](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L169)
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)

## Conclusion
The system provides robust crash consistency, atomicity, and durability through write-ahead logging, dual-header commits, and strict fsync ordering. Transactions enable atomic groups of operations. Built-in compaction and caching optimize performance. Backup and restore leverage file-level copying of .spk and .wal, with recovery replaying WAL and selecting the active header. Cross-platform migration is supported via file system adapters and knowledge network backup utilities.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options
- EntryCacheTtl: Time-to-live for cache entries
- MaxCacheEntries: Maximum number of entries in cache
- ReadOnly: Open pack in read-only mode

**Section sources**
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)

### Storage Adapters Overview
- SpeedyStorage: General key-value storage backed by a single SpeedyPack instance
- SpeedyTimeStorage: Time-indexed storage
- SpeedyWorkNoteStorage: Work note storage
- FileSystemStorage: Flat-file key-value storage
- FileSystemTimeStorage: Time-indexed flat-file storage

**Section sources**
- [SpeedyStorage.cs:30-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L48)
- [SpeedyPackRegistry.cs:32-66](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs#L32-L66)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [FileSystemTimeStorage.cs:26-34](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L34)