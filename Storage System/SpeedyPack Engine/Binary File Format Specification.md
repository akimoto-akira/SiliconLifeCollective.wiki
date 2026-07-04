# Binary File Format Specification

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpkHeader.cs](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs)
- [DirectoryEntry.cs](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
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
This document specifies the SpeedyPack binary file format used by .spk packages. It defines the on-disk layout, header structures, directory indexing, data regions, and crash-consistency mechanisms. It also covers path normalization, content type handling, timestamp management, in-memory directory representation, lookup strategies, and migration from legacy v1 to current v2 format.

## Project Structure
The SpeedyPack implementation is organized into a small set of focused components:
- Public API surface: entry points, options, transaction interface, and metadata record
- Internal storage engine: header, reader/writer, directory map, cache, WAL, free list

```mermaid
graph TB
subgraph "Public API"
SP["SpeedyPack"]
OPT["SpeedyPackOptions"]
TX["IPackTransaction"]
INFO["SpkFileInfo"]
end
subgraph "Internal Storage Engine"
HDR["SpkHeader"]
RDR["PackFileReader"]
WRT["PackFileWriter"]
DMAP["DirectoryMap"]
CACHE["EntryCache"]
WAL["WriteAheadLog"]
FRL["FreeList"]
DEN["DirectoryEntry"]
end
SP --> DMAP
SP --> CACHE
SP --> RDR
SP --> WRT
SP --> WAL
WRT --> HDR
WRT --> FRL
RDR --> HDR
DMAP --> DEN
SP --> INFO
SP --> OPT
SP --> TX
```

**Diagram sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [SpkHeader.cs:1-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L1-L193)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)
- [DirectoryEntry.cs:1-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L1-L54)
- [SpkFileInfo.cs:1-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L1-L32)
- [SpeedyPackOptions.cs:1-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L1-L41)
- [IPackTransaction.cs:1-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L1-L49)

**Section sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [SpkHeader.cs:1-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L1-L193)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)
- [DirectoryEntry.cs:1-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L1-L54)
- [SpkFileInfo.cs:1-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L1-L32)
- [SpeedyPackOptions.cs:1-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L1-L41)
- [IPackTransaction.cs:1-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L1-L49)

## Core Components
- SpkHeader: Defines the dual-slot header with magic, version, flags, directory pointer, sequence, and CRC.
- DirectoryEntry: Metadata for each data block including offset, length, content type, and timestamps.
- PackFileReader / PackFileWriter: Provide safe read/write access, dual-header selection, and atomic commit protocol.
- DirectoryMap: In-memory index mapping normalized paths to DirectoryEntry.
- EntryCache: TTL/LRU cache supporting pinned entries for pending writes.
- WriteAheadLog: Ensures batch atomicity via write-ahead records and recovery.
- FreeList: 4K-aligned allocator that merges adjacent free blocks.

Key behaviors:
- Path normalization ensures consistent keys across operations.
- Content types are tracked per entry ("raw", "json", "text").
- Timestamps are UTC-based; creation time is preserved on updates.
- Crash consistency uses Copy-on-Write, dual headers, and WAL replay.

**Section sources**
- [SpkHeader.cs:1-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L1-L193)
- [DirectoryEntry.cs:1-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L1-L54)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)

## Architecture Overview
The .spk file layout (v2):
- HeaderSlotA at 0..4K
- HeaderSlotB at 4K..8K
- Data blocks and Directory area starting at 8K, allocated via FreeList with 4K alignment

Commit protocol:
1. Allocate new data blocks (Copy-on-Write).
2. Serialize and allocate new Directory area.
3. Write new Directory and fsync.
4. Write new Header to opposite slot and fsync.
5. Switch active slot and release old Directory to FreeList.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
participant RD as "PackFileReader"
App->>SP : Write(path, data)
SP->>WQ : Enqueue(WriteEntry)
WQ->>WAL : AppendBatch([WriteEntry], Commit)
WQ->>WR : AppendEntry() + WriteDirectoryAndCommit()
WR-->>WQ : New DirectoryOffset/Length, Sequence++
WQ->>WAL : Truncate() after Header fsync
App->>SP : Read(path)
SP->>RD : TryReadActiveHeader()
RD-->>SP : Active Header
SP->>RD : LoadDirectory(header)
SP->>RD : ReadAt(offset, length)
RD-->>SP : bytes
```

**Diagram sources**
- [SpeedyPack.cs:92-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L92-L173)
- [PackFileWriter.cs:186-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L233)
- [PackFileReader.cs:45-89](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L45-L89)
- [WriteAheadLog.cs:79-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L79-L125)

## Detailed Component Analysis

### SpkHeader structure (dual slot)
- Slot size: 4096 bytes; two slots total 8192 bytes.
- Payload fields (28 bytes) followed by 4-byte CRC32 covering the payload.
- Fields:
  - Magic: 4 bytes
  - Version: 2 bytes
  - Flags: 2 bytes
  - DirectoryOffset: 8 bytes
  - DirectoryLength: 4 bytes
  - Sequence: 8 bytes (monotonically increasing)
- Selection rule: prefer slot with valid CRC and larger Sequence.
- Legacy v1 detection triggers migration to v2.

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
```

**Diagram sources**
- [SpkHeader.cs:16-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L16-L193)

**Section sources**
- [SpkHeader.cs:16-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L16-L193)

### DirectoryEntry format
- Serialized via MessagePack within the Directory area.
- Fields:
  - Offset: long (4K aligned)
  - Length: int (unpadded logical length)
  - ContentType: string ("raw", "json", "text")
  - CreatedAt: DateTime (UTC)
  - UpdatedAt: DateTime (UTC)

```mermaid
classDiagram
class DirectoryEntry {
+long Offset
+int Length
+string ContentType
+DateTime CreatedAt
+DateTime UpdatedAt
}
```

**Diagram sources**
- [DirectoryEntry.cs:18-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L18-L54)

**Section sources**
- [DirectoryEntry.cs:18-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L18-L54)

### DirectoryMap in-memory representation
- Backed by an ordinal dictionary for O(1) average lookups.
- Provides:
  - TryGet/Set/Remove
  - ListChildren/ListDirectories using prefix scanning
  - Snapshot for iteration
  - LoadFrom for initialization

Lookup strategy:
- Direct key lookup by normalized path.
- Prefix-based enumeration for children and directories.

**Section sources**
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)

### Path normalization and content type handling
- All public APIs normalize paths before use to ensure canonical keys.
- Content types:
  - "raw": default when unspecified
  - "json": when serializing objects
  - "text": supported as a distinct type
- Normalization is applied consistently across reads, writes, deletes, and existence checks.

**Section sources**
- [SpeedyPack.cs:204-241](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L241)
- [SpeedyPack.cs:244-278](file://src/SiliconLife.Speedy/SpeedyPack.cs#L244-L278)

### Offset/length tracking and 4K alignment
- Data blocks are allocated with 4K alignment.
- Logical length stored in DirectoryEntry; physical footprint is aligned.
- FreeList manages reusable space and merges adjacent blocks.

**Section sources**
- [PackFileWriter.cs:141-183](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L141-L183)
- [FreeList.cs:60-142](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L60-L142)

### Timestamp management
- Creation time is preserved on updates.
- Update time is refreshed on each write.
- All timestamps are UTC.

**Section sources**
- [PackFileWriter.cs:144-171](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L144-L171)
- [DirectoryEntry.cs:42-53](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L42-L53)

### File layout diagrams
```mermaid
flowchart TD
A["HeaderSlotA<br/>[0..4K)"] --> B["HeaderSlotB<br/>[4K..8K)"]
B --> C["Data Blocks<br/>+ Directory Area<br/>[8K..)"]
C --> D["FreeList-managed allocation<br/>4K-aligned"]
```

**Diagram sources**
- [PackFileWriter.cs:22-33](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L22-L33)
- [SpkHeader.cs:16-44](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L16-L44)

### Transactional writes and WAL
- Writes are buffered and persisted atomically in batches.
- WAL records include Write/Delete/Commit with CRC protection.
- On restart, committed but not applied batches are replayed.

```mermaid
flowchart TD
Start(["Begin Batch"]) --> AppendOps["Append Write/Delete Records"]
AppendOps --> CommitRec["Append Commit Record"]
CommitRec --> FlushWAL["Flush WAL to Disk"]
FlushWAL --> PersistMain["Persist Data + New Directory"]
PersistMain --> SwitchHeader["Write Opposite Header Slot + fsync"]
SwitchHeader --> TruncateWAL["Truncate WAL"]
TruncateWAL --> End(["Done"])
```

**Diagram sources**
- [WriteAheadLog.cs:79-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L79-L125)
- [PackFileWriter.cs:186-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L233)

**Section sources**
- [WriteAheadLog.cs:18-41](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L18-L41)
- [PackFileWriter.cs:186-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L233)

### Migration from legacy v1 to v2
- Detection: if both v2 slots invalid, attempt v1 header parse.
- Migration steps:
  1. Read v1 header and directory.
  2. Rewrite all entries into a temporary v2 file using AppendEntryUpdate.
  3. Write directory and commit with dual headers.
  4. Atomically replace original file.
  5. Clean up any residual WAL.

```mermaid
flowchart TD
Detect["Open existing file"] --> CheckV2{"Any valid v2 slot?"}
CheckV2 --> |Yes| UseV2["Use v2 flow"]
CheckV2 --> |No| TryV1["TryReadLegacyV1"]
TryV1 --> FoundV1{"Valid v1?"}
FoundV1 --> |No| Error["Not a valid .spk"]
FoundV1 --> |Yes| Migrate["Rewrite to temp v2 file"]
Migrate --> AtomicReplace["File.Move(temp -> original)"]
AtomicReplace --> Cleanup["Delete residual .wal"]
Cleanup --> Done(["Ready"])
```

**Diagram sources**
- [SpeedyPack.cs:510-582](file://src/SiliconLife.Speedy/SpeedyPack.cs#L510-L582)
- [SpkHeader.cs:140-167](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L140-L167)

**Section sources**
- [SpeedyPack.cs:510-582](file://src/SiliconLife.Speedy/SpeedyPack.cs#L510-L582)
- [SpkHeader.cs:140-167](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L140-L167)

## Dependency Analysis
```mermaid
graph LR
SP["SpeedyPack"] --> DMAP["DirectoryMap"]
SP --> CACHE["EntryCache"]
SP --> RDR["PackFileReader"]
SP --> WRT["PackFileWriter"]
SP --> WAL["WriteAheadLog"]
WRT --> HDR["SpkHeader"]
WRT --> FRL["FreeList"]
RDR --> HDR
DMAP --> DEN["DirectoryEntry"]
SP --> INFO["SpkFileInfo"]
SP --> OPT["SpeedyPackOptions"]
SP --> TX["IPackTransaction"]
```

**Diagram sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)
- [SpkHeader.cs:1-193](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L1-L193)
- [PackFileReader.cs:1-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L1-L119)
- [PackFileWriter.cs:1-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L1-L289)
- [DirectoryMap.cs:1-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L1-L149)
- [EntryCache.cs:1-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L1-L152)
- [WriteAheadLog.cs:1-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L1-L378)
- [FreeList.cs:1-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L1-L152)
- [DirectoryEntry.cs:1-54](file://src/SiliconLife.Speedy/Internal/DirectoryEntry.cs#L1-L54)
- [SpkFileInfo.cs:1-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L1-L32)
- [SpeedyPackOptions.cs:1-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L1-L41)
- [IPackTransaction.cs:1-49](file://src/SiliconLife.Speedy/IPackTransaction.cs#L1-L49)

**Section sources**
- [SpeedyPack.cs:1-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L584)

## Performance Considerations
- Reads benefit from EntryCache with TTL and LRU eviction; pinned entries avoid eviction until persistence.
- Writes are asynchronous via WriteQueue; batching reduces disk I/O overhead.
- 4K alignment minimizes fragmentation and aligns with filesystem clusters.
- FreeList merging reduces fragmentation over time; compaction rewrites file to reclaim space.
- Dual-header switching avoids partial updates and enables fast crash recovery.

## Troubleshooting Guide
Common issues and diagnostics:
- Both header slots invalid: indicates corruption or unsupported state; WAL-only recovery is not attempted when both headers are unreadable.
- No valid header found during read: throws an exception indicating neither slot is valid.
- WAL residue: truncated after successful commit or cleanup; incomplete batches are ignored during recovery.
- Compaction failures: temporary files are cleaned up automatically; ensure sufficient disk space.

Operational tips:
- Use GetFileInfo to inspect magic, version, flags, directory offsets, and entry counts.
- Monitor FreeList metrics (block count, total free bytes) to assess fragmentation.
- Ensure proper disposal to flush and close resources safely.

**Section sources**
- [SpeedyPack.cs:124-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L124-L173)
- [PackFileReader.cs:94-99](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L94-L99)
- [WriteAheadLog.cs:127-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L127-L183)
- [FreeList.cs:34-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L34-L57)
- [SpkFileInfo.cs:16-31](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L16-L31)

## Conclusion
The SpeedyPack v2 format provides a robust, crash-consistent binary container with dual-header atomicity, WAL-backed transactions, and efficient in-memory indexing. Its design supports low-latency reads, asynchronous writes, and reliable recovery from crashes, while offering straightforward migration from legacy v1 files.

## Appendices

### Example file structures
- Minimal v2 package:
  - HeaderSlotA: valid, DirectoryOffset=8192, DirectoryLength=0, Sequence=1
  - HeaderSlotB: empty
  - Data region: none
- Single-entry package:
  - HeaderSlotA: valid, DirectoryOffset=8192, DirectoryLength=N, Sequence=k
  - Directory: one DirectoryEntry pointing to a data block at offset >= 8192
  - Data block: aligned to 4K boundary

### API usage references
- Open/Create: [SpeedyPack.cs:92-202](file://src/SiliconLife.Speedy/SpeedyPack.cs#L92-L202)
- Write/Read/Delete: [SpeedyPack.cs:204-290](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L290)
- Transactions: [IPackTransaction.cs:16-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L48)
- Options: [SpeedyPackOptions.cs:16-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L16-L40)
- File info: [SpkFileInfo.cs:16-31](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L16-L31)