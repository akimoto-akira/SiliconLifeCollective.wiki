# Storage System

<cite>
**Referenced Files in This Document**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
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
This document explains the storage system architecture, focusing on:
- The storage abstraction layer with IStorage, ITimeStorage, and IWorkNoteStorage interfaces
- The SpeedyPack high-performance binary serialization engine, including Write-Ahead Log (WAL), automatic compaction, and cache management
- Concrete examples from FileSystemStorage and SpeedyStorage implementations
- Transaction support, time-series optimization, and performance tuning strategies
- Storage backend selection criteria and migration procedures

The design provides a consistent API over multiple backends: a simple file-system-based implementation for portability and a high-performance .spk pack-backed implementation optimized for throughput and crash consistency.

## Project Structure
The storage subsystem is organized by abstraction and implementation layers:
- Abstractions are defined in SiliconLife.Core/Storage
- Default file-system implementations live in SiliconLife.Default/Storage
- High-performance pack-backed implementations live in SiliconLife.Fast/Storage
- The core pack engine resides in SiliconLife.Speedy

```mermaid
graph TB
subgraph "Abstractions"
A["IStorage"]
B["ITimeStorage"]
C["IWorkNoteStorage"]
end
subgraph "Default Filesystem Backends"
D["FileSystemStorage"]
E["FileSystemTimeStorage"]
F["FileSystemWorkNoteStorage"]
end
subgraph "Fast Pack Backends"
G["SpeedyStorage"]
H["SpeedyTimeStorage"]
I["SpeedyWorkNoteStorage"]
J["SpeedyPackRegistry"]
end
subgraph "Core Engine"
K["SpeedyPack"]
L["WriteAheadLog"]
M["EntryCache"]
N["DirectoryMap"]
O["PackFileWriter / PackFileReader"]
end
A --> D
B --> E
C --> F
A --> G
B --> H
C --> I
G --> J
H --> J
I --> J
J --> K
K --> L
K --> M
K --> N
K --> O
```

**Diagram sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

## Core Components
- IStorage: Key-value persistence with JSON serialization and directory-like listing.
- ITimeStorage: Extends IStorage with timestamped entries and range queries; returns TimeEntry<T>.
- IWorkNoteStorage: Page-based note management with owner scoping, search, and directory generation.

Key behaviors:
- IStorage.Read<T>(key) returns an array to accommodate multi-record files or empty results.
- ITimeStorage supports hierarchical timestamps via IncompleteDate and offers Query, Count, DeleteRange, Search, and level-aware operations.
- IWorkNoteStorage maintains per-owner indexes and page numbering.

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)

## Architecture Overview
The system exposes three primary abstractions implemented by two families of backends:
- Default filesystem backends: portable, human-readable, single-line JSON records
- Fast pack backends: high-throughput, crash-consistent, compacted .spk files with WAL and caching

```mermaid
classDiagram
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
}
class ITimeStorage {
+Write~T~(key, timestamp, data) void
+Read~T~(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query~T~(key, range) TimeEntry[]T~~
+Query~T~(range) TimeEntry[]T~~
+QueryLatest~T~(key, limit) TimeEntry[]T~~
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search~T~(key, keyword, maxCount) TimeEntry[]T~~
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
+HasSummary~T~(key, timestamp, selector) bool
+QueryWithLevel~T~(key, level) TimeEntry[]T~~
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(ownerType, ownerId, noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(ownerType, ownerId, noteId) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
class FileSystemStorage
class FileSystemTimeStorage
class FileSystemWorkNoteStorage
class SpeedyStorage
class SpeedyTimeStorage
class SpeedyWorkNoteStorage
class SpeedyPack
class SpeedyPackRegistry
class IPackTransaction
IStorage <|.. FileSystemStorage
IStorage <|.. SpeedyStorage
ITimeStorage <|.. FileSystemTimeStorage
ITimeStorage <|.. SpeedyTimeStorage
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
IWorkNoteStorage <|.. SpeedyWorkNoteStorage
SpeedyStorage --> SpeedyPack : "uses"
SpeedyTimeStorage --> SpeedyPack : "uses"
SpeedyWorkNoteStorage --> SpeedyStorage : "uses"
SpeedyPackRegistry --> SpeedyPack : "owns singleton"
SpeedyPack ..> IPackTransaction : "BeginTransaction()"
```

**Diagram sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)

## Detailed Component Analysis

### Storage Abstraction Layer
- IStorage defines key-value semantics with JSON serialization and directory-like listing. It returns arrays to represent zero-to-many records per key.
- ITimeStorage adds timestamped writes and rich querying capabilities using IncompleteDate ranges, plus search and level-aware queries.
- IWorkNoteStorage encapsulates page-based notes with owner scoping, indexing, and search across content, summary, and keywords.

Practical implications:
- Consumers can switch between filesystem and pack backends without changing business logic.
- Time-indexed APIs enable efficient time-range scans and latest-entry retrieval patterns.

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)

### SpeedyPack High-Performance Binary Serialization Engine
SpeedyPack is a crash-consistent, high-throughput .spk container that integrates:
- In-memory DirectoryMap for fast path lookups
- EntryCache with TTL/LRU and pinning for hot entries
- WriteAheadLog for batch atomicity and crash recovery
- Dual-header PackFileWriter protocol for safe header switching
- Automatic compaction to reclaim space and rebuild directory

Key features:
- Copy-on-write writes: new data and directory written to new locations; old versions remain readable until header switch
- Dual Header slots: alternated and fsynced to ensure at least one valid slot
- WAL replay: committed but not applied batches are reapplied on restart
- Read-only mode support
- Legacy v1 migration to v2 dual-header format during Open

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant WR as "PackFileWriter"
participant RD as "PackFileReader"
participant DC as "DirectoryMap"
participant EC as "EntryCache"
App->>SP : Write(path, value)
SP->>EC : Set(path, bytes, pinned=true)
SP->>WQ : Enqueue(WriteEntry)
Note over WQ,WAL : Batch accumulates asynchronously
App->>SP : FlushAsync()
SP->>WQ : FlushAsync()
WQ->>WR : AppendBatch(data)
WQ->>WAL : Commit(batch)
WQ->>DC : Update directory snapshot
WQ->>WR : SwitchHeader(dual-slot)
WQ-->>App : Done
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

### Transactions Support
SpeedyPack exposes transactions through BeginTransaction(), returning IPackTransaction. Operations are buffered locally and atomically applied on Commit(). Disposing without committing rolls back changes. Internally, ApplyTransactionBatch updates both the in-memory cache and write queue for immediate visibility after commit.

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack"
participant TX as "IPackTransaction"
participant EC as "EntryCache"
participant WQ as "WriteQueue"
App->>SP : BeginTransaction()
SP-->>App : TX
App->>TX : Write/Delete(...)
App->>TX : Commit()
TX->>SP : ApplyTransactionBatch(ops)
SP->>EC : Set/Invalidate entries
SP->>WQ : EnqueueBatch(ops)
WQ-->>App : Persisted and visible
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)

### Automatic Compaction and Cache Management
- Auto-compaction runs periodically via SpeedyPackAutoCompactor, which calls CompactAsync() to rewrite the file, remove free-list holes, and rebuild the directory.
- Compaction uses a temporary file and atomically replaces the original, then reinitializes readers/writers and clears WAL.
- EntryCache manages TTL and LRU eviction; pinned entries are used for recently written data to avoid disk reads.

```mermaid
flowchart TD
Start(["CompactAsync"]) --> Flush["Flush pending writes"]
Flush --> Snapshot["Snapshot DirectoryMap"]
Snapshot --> TempWriter["Create temp writer"]
TempWriter --> Rebuild["Rewrite all entries into temp file"]
Rebuild --> CloseHandles["Close reader/writer/WAL"]
CloseHandles --> Replace["Atomic File.Move(temp -> main)"]
Replace --> ClearWal["Delete .wal if present"]
ClearWal --> Reload["Reload DirectoryMap and reopen handles"]
Reload --> End(["Done"])
```

**Diagram sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)

### FileSystemStorage Example
- Maps keys to files under a base directory; keys without extension get .json appended
- Special handling for .md files stores raw text
- Single-line JSON records for typed data; Read returns arrays to support multi-record files
- ListKeys enumerates files and directories under the prefix

Use cases:
- Human-readable storage for configuration or small datasets
- Easy debugging and manual edits

**Section sources**
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)

### SpeedyStorage Example
- Wraps the shared SpeedyPack instance from SpeedyPackRegistry
- Path mapping identical to FileSystemStorage (extension rules and .md raw text)
- Base path isolation supported for multi-tenant scenarios
- ListKeys delegates to Pack.ListEntries and Pack.ListDirectories, stripping base path prefix

Use cases:
- High-throughput key-value workloads
- Large datasets requiring compact storage and fast reads

**Section sources**
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)

### Time-Series Optimization: FileSystemTimeStorage vs SpeedyTimeStorage
- FileSystemTimeStorage organizes entries as nested directories by year/month/day/hour/minute/second and stores each record as a single-line JSON file. Supports upsert by Id within a timestamp file and full-scan queries.
- SpeedyTimeStorage maps the same logical hierarchy into paths inside a single .spk file, storing arrays of records per timestamp path. It uses enumeration helpers to traverse the virtual directory tree efficiently.

Both provide:
- Range queries, counts, delete ranges, search, earliest/latest timestamps, and level-aware queries

```mermaid
flowchart TD
A["Write(key, timestamp, data)"] --> B{"Backend?"}
B --> |FileSystem| C["Compute path: key/yyyy/MM/dd/HH/mm/ss.json"]
C --> D["Append or replace line by Id"]
B --> |Speedy| E["Compute path: key/yyyy/MM/dd/HH/mm/ss.json"]
E --> F["Read array, upsert by Id, write array"]
D --> G["Return"]
F --> G
```

**Diagram sources**
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)

**Section sources**
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)

### Work Notes Storage: FileSystem vs Speedy
- FileSystemWorkNoteStorage persists all notes in a single JSON file with locking; suitable for low-volume usage
- SpeedyWorkNoteStorage uses per-note files and a per-owner index stored in .spk, enabling scalable reads and updates

```mermaid
sequenceDiagram
participant Client as "Client"
participant FS as "FileSystemWorkNoteStorage"
participant FW as "File"
Client->>FS : CreateNote(note)
FS->>FS : Compute next PageNumber
FS->>FW : WriteAllText(work_notes.json)
FW-->>Client : Success
```

**Diagram sources**
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)

**Section sources**
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

## Dependency Analysis
- Abstractions depend only on core types (e.g., IncompleteDate, WorkNoteEntry).
- Default backends depend on System.IO and System.Text.Json.
- Fast backends depend on SpeedyPack and its registry; they do not directly touch the filesystem except via the pack.
- SpeedyPack depends on internal components: DirectoryMap, EntryCache, WriteAheadLog, PackFileWriter/Reader.

```mermaid
graph LR
Core["Core Interfaces"] --> Def["Default Implementations"]
Core --> Fast["Fast Implementations"]
Fast --> Pack["SpeedyPack"]
Pack --> Int["Internal: WAL, Cache, DirMap, Writer/Reader"]
```

**Diagram sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)

## Performance Considerations
- Use SpeedyPack for high-throughput workloads; it provides asynchronous writes, in-memory caching, and compact storage.
- Tune SpeedyPackOptions:
  - EntryCacheTtl: adjust based on read patterns and memory constraints
  - MaxCacheEntries: set according to working set size
  - ReadOnly: use for analytics or backup processes
- Enable auto-compaction via SpeedyPackAutoCompactor to maintain file compactness over time.
- Prefer transactions for batched updates to reduce overhead and ensure atomicity.
- For time-series data, consider batching writes and leveraging QueryLatest for recent access patterns.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Both headers corrupted: Recovery from WAL alone is not supported when both headers are unreadable; restore from backup or reinitialize.
- Read-only mode errors: Attempting writes on a read-only SpeedyPack throws an exception; open with ReadOnly=false for write operations.
- Compaction failures: Auto-compaction logs errors but does not stop the main loop; inspect logs and retry compaction manually.
- Migration stalls: Legacy v1 migration occurs automatically on Open; ensure sufficient disk space for temporary files during upgrade.

Operational tips:
- Always call SpeedyPackRegistry.Initialize at startup and Dispose at shutdown to flush and close handles.
- After unexpected shutdown, rely on WAL replay; verify that .wal exists and is not truncated mid-batch.

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)

## Conclusion
The storage system provides a clean abstraction over two complementary backends:
- FileSystem backends for simplicity and portability
- SpeedyPack-backed fast backends for performance, crash consistency, and scalability

Adopt the appropriate backend based on workload characteristics, and leverage transactions, time-series APIs, and compaction to optimize performance and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Backend Selection Criteria
- Choose FileSystemStorage/Time/WorkNote for:
  - Small datasets, easy inspection, minimal dependencies
- Choose SpeedyStorage/Time/WorkNote for:
  - High throughput, large datasets, need for crash consistency and compaction

### Migration Procedures
- From legacy v1 to v2:
  - On Open, SpeedyPack detects v1 format and migrates in place using a temporary file and atomic replacement
- From filesystem to .spk:
  - Export data from filesystem backends and import into corresponding Speedy-backed implementations using matching path conventions
- Rollback plan:
  - Keep backups before migration; if both headers are corrupted, restore from backup

**Section sources**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)