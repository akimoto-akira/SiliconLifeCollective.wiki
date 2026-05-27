# Storage Systems

<cite>
**Referenced Files in This Document**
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
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [SpkHeader.cs](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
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
This document describes the storage systems in the project, focusing on the IStorage abstraction and its concrete implementations. It covers:
- File system storage for general key-value and time-series data
- Work notes storage optimized for page-based note management
- High-performance SpeedyPack engine with write-ahead logging, dual-header atomic commits, CRC32 integrity checks, and transactional operations
- Internal architecture: pack file format, directory maps, free lists, write queues, and caches
- Optimization strategies, concurrency, migration, and data portability

## Project Structure
The storage subsystem is split across three layers:
- Core abstractions define the storage contracts
- Default implementations provide human-readable file system storage
- Fast implementations wrap SpeedyPack for high-performance scenarios

```mermaid
graph TB
subgraph "Core Abstractions"
ISt["IStorage"]
ITSt["ITimeStorage"]
IWNSt["IWorkNoteStorage"]
end
subgraph "Default Implementations"
FSS["FileSystemStorage"]
FSTS["FileSystemTimeStorage"]
FSWNS["FileSystemWorkNoteStorage"]
end
subgraph "Fast Implementations"
SS["SpeedyStorage"]
STS["SpeedyTimeStorage"]
SWNS["SpeedyWorkNoteStorage"]
end
subgraph "SpeedyPack Engine"
SP["SpeedyPack"]
WQ["WriteQueue"]
WAL["WriteAheadLog"]
PFWR["PackFileWriter"]
PFRD["PackFileReader"]
DM["DirectoryMap"]
FL["FreeList"]
EC["EntryCache"]
end
ISt --> FSS
ISt --> SS
ITSt --> FSTS
ITSt --> STS
IWNSt --> FSWNS
IWNSt --> SWNS
SS --> SP
STS --> SP
SWNS --> SS
SP --> WQ
SP --> DM
SP --> EC
SP --> PFWR
SP --> PFRD
SP --> WAL
PFWR --> FL
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L99)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [WriteAheadLog.cs:42-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L378)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [PackFileReader.cs:22-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L119)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L99)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)

## Core Components
- IStorage: Defines generic key-value operations with automatic JSON serialization/deserialization for arrays of typed objects.
- ITimeStorage: Extends IStorage with time indexing, range queries, latest-first retrieval, counts, deletions, search, and level-aware queries.
- IWorkNoteStorage: Manages page-based work notes with create/read/update/delete/list/generate directory/search/page count.

These interfaces guide both file system and SpeedyPack-backed implementations.

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L99)

## Architecture Overview
The default implementations use the file system:
- FileSystemStorage: One JSON line per key; special handling for .md as raw text.
- FileSystemTimeStorage: Hierarchical directory structure by time; single-line JSON per file; ReaderWriterLockSlim for concurrency.
- FileSystemWorkNoteStorage: Single JSON file containing all notes; simple locking around file I/O.

The fast implementations wrap SpeedyPack:
- SpeedyStorage: Adapts SpeedyPack to IStorage semantics; path normalization mirrors file system behavior.
- SpeedyTimeStorage: Adapts SpeedyPack to ITimeStorage semantics; time paths map to .json arrays; supports multi-record per timestamp.
- SpeedyWorkNoteStorage: Adapts SpeedyPack to IWorkNoteStorage semantics; per-note entries plus an index per owner.

```mermaid
classDiagram
class IStorage {
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
}
class ITimeStorage {
+Write<T>(key, ts, data) void
+Read<T>(key, ts) T?
+Exists(key, ts) bool
+Delete(key, ts) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+QueryLatest<T>(key, limit) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+HasSummary<T>(key, ts, selector) bool
+QueryWithLevel<T>(key, level) List<TimeEntry<T>>
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(ownerType, ownerId, noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNum) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(ownerType, ownerId, noteId) bool
+ListNotes(ownerType, ownerId) List<WorkNoteEntry>
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) List<WorkNoteEntry>
+GetPageCount(ownerType, ownerId) int
}
class FileSystemStorage
class FileSystemTimeStorage
class FileSystemWorkNoteStorage
class SpeedyStorage
class SpeedyTimeStorage
class SpeedyWorkNoteStorage
IStorage <|.. FileSystemStorage
IStorage <|.. SpeedyStorage
ITimeStorage <|.. FileSystemTimeStorage
ITimeStorage <|.. SpeedyTimeStorage
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
IWorkNoteStorage <|.. SpeedyWorkNoteStorage
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L99)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

## Detailed Component Analysis

### File System Storage (FileSystemStorage)
- Purpose: Store arbitrary key-value data as single-line JSON records; .md keys are stored as raw text.
- Serialization: System.Text.Json with camelCase and flexible enum converters; indented disabled.
- Path mapping: Keys without extension get .json; .. is stripped; forward slashes normalized to OS path separator.
- Atomicity: Writes replace entire file; deletes remove file; existence checks use File.Exists.
- Listing: Scans base directory for files and subdirectories under a prefix.

```mermaid
flowchart TD
Start(["Write<T>(key,data)"]) --> Map["Normalize key<br/>Ensure directory exists"]
Map --> IsMd{"Is string key ending with .md?"}
IsMd --> |Yes| WriteRaw["WriteAllText(raw string)"]
IsMd --> |No| Serialize["Serialize to single-line JSON"]
Serialize --> WriteFile["WriteAllText(JSON line + newline)"]
WriteRaw --> End(["Done"])
WriteFile --> End
ReadStart(["Read<T>(key)"]) --> Exists{"File exists?"}
Exists --> |No| ReturnEmpty["Return empty array"]
Exists --> |Yes| MdCheck{"Is T==string and key ends with .md?"}
MdCheck --> |Yes| ReadText["ReadAllText and cast to T[]"]
MdCheck --> |No| ReadLine["Read first non-empty line and deserialize"]
ReadText --> EndRead(["Return T[]"])
ReadLine --> EndRead
```

**Diagram sources**
- [FileSystemStorage.cs:86-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L86-L104)
- [FileSystemStorage.cs:54-79](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L79)

**Section sources**
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)

### File System Time Storage (FileSystemTimeStorage)
- Purpose: Time-indexed storage with hierarchical directory structure by year/month/day/hour/minute/second.
- Concurrency: ReaderWriterLockSlim to guard directory scans and mutations.
- Path mapping: IncompleteDate expands to path segments; seconds file path ends with .json.
- Upsert logic: For JSON files, if data has an Id property, attempts in-place replace of matching Id line; otherwise appends.
- Queries: Recursive directory scans; TryParseTimestampFromFile extracts timestamps from path segments; sorting by timestamp.
- Search: Reflection-based search across Content and Keywords fields; case-insensitive.
- Earliest/Latest: Walks directory tree to find min/max numeric segments at each level.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant FTS as "FileSystemTimeStorage"
participant Lock as "ReaderWriterLockSlim"
participant Dir as "Directory/File System"
Client->>FTS : Write(key, IncompleteDate, data)
FTS->>Lock : EnterWriteLock()
FTS->>FTS : GetTimeFilePath(key, timestamp)
FTS->>Dir : EnsureDirectory(filePath)
FTS->>FTS : WriteSingleLine(filePath, data)
FTS->>Lock : ExitWriteLock()
FTS-->>Client : Done
Note over FTS,Dir : WriteSingleLine attempts in-place upsert by Id if present
```

**Diagram sources**
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)
- [FileSystemTimeStorage.cs:431-475](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431-L475)

**Section sources**
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)

### File System Work Notes Storage (FileSystemWorkNoteStorage)
- Purpose: Single JSON file for all notes; prioritizes correctness over performance.
- Visibility rules: Enforces owner-type-specific visibility defaults.
- Page numbering: Auto-incremented when not set.
- Search: Case-insensitive substring search across Summary, Content, and Keywords.
- Directory generation: Produces a formatted directory string for owners.

**Section sources**
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)

### SpeedyPack Engine Overview
SpeedyPack is a high-performance embedded package file (.spk) with:
- Dual-header atomic commit: Two 4K header slots with CRC and monotonic Sequence
- Write-ahead logging: Pre-commit durability and crash recovery
- Copy-on-Write data writes: New data and Directory written to new locations
- In-memory directory map, entry cache, and free list for efficient I/O
- Asynchronous write queue batching and WAL pre-write

```mermaid
sequenceDiagram
participant API as "Public API"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PFWR as "PackFileWriter"
participant PFRD as "PackFileReader"
participant DM as "DirectoryMap"
participant EC as "EntryCache"
API->>SP : Write(path, data)
SP->>EC : Set(normalizedPath, bytes, pinned=true)
SP->>WQ : Enqueue(WriteEntry)
WQ->>WAL : AppendBatch(ops) + fsync
WQ->>PFWR : AppendEntry(...) + WriteDirectoryAndCommit(...)
PFWR->>DM : Snapshot() and update entries
PFWR->>PFWR : Write new Header to opposite slot + fsync
PFWR->>WAL : Truncate()
WQ->>EC : Unpin(normalizedPath)
SP-->>API : Return
Note over SP,WAL : Crash-safe via WAL replay and dual-header selection
```

**Diagram sources**
- [SpeedyPack.cs:204-290](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L290)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [PackFileReader.cs:49-99](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L99)
- [DirectoryMap.cs:129-147](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L129-L147)
- [EntryCache.cs:55-120](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L55-L120)

**Section sources**
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [WriteAheadLog.cs:42-378](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L378)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [PackFileReader.cs:22-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L119)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

### SpeedyPack File Format and Internals
- Header: Dual 4K slots with Magic, Version, Flags, DirectoryOffset, DirectoryLength, Sequence, CRC
- Directory: Serialized dictionary of normalized paths to DirectoryEntry metadata
- Data blocks: Aligned to 4KB boundaries; FreeList tracks free regions
- Commit protocol: Write data -> write Directory -> write opposite Header -> fsync -> switch active -> release old Directory to FreeList
- Integrity: CRC32 on WAL records; CRC32 on header body; Sequence monotonic increase

```mermaid
erDiagram
DIRECTORY_ENTRY {
long Offset
int Length
string ContentType
datetime CreatedAt
datetime UpdatedAt
}
SPEEDYPACK_FILE {
bytes HeaderSlotA
bytes HeaderSlotB
bytes DataBlocks
bytes DirectoryArea
}
DIRECTORY_ENTRY ||--o{ SPEEDYPACK_FILE : "referenced by"
```

**Diagram sources**
- [SpkHeader.cs:45-192](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L192)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)

**Section sources**
- [SpkHeader.cs:45-192](file://src/SiliconLife.Speedy/Internal/SpkHeader.cs#L45-L192)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)

### Speedy Storage Adapters
- SpeedyStorage: Implements IStorage over SpeedyPack; path normalization mirrors file system behavior; md handling as UTF-8 text; ListKeys enumerates entries and directories under prefix.
- SpeedyTimeStorage: Implements ITimeStorage over SpeedyPack; time paths map to .json arrays; UpsertIntoArray supports Id-based updates; QueryWithLevel expands to next finer level; timestamp parsing from path segments.
- SpeedyWorkNoteStorage: Implements IWorkNoteStorage over SpeedyStorage; per-note entries at work_notes/{ownerType}/{ownerId}/{noteId}.json; index maintained at work_notes/{ownerType}/{ownerId}/_index.json.

```mermaid
classDiagram
class SpeedyStorage {
-SpeedyPack _pack
-string _basePath
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
}
class SpeedyTimeStorage {
-SpeedyPack _pack
-string _keyPrefix
+Read<T>(key) T[]
+Write<T>(key, data) void
+Read<T>(key, ts) T?
+Write<T>(key, ts, data) void
+Query<T>(...) List<TimeEntry<T>>
+QueryLatest<T>(...) List<TimeEntry<T>>
+Search<T>(...) List<TimeEntry<T>>
+QueryWithLevel<T>(...) List<TimeEntry<T>>
}
class SpeedyWorkNoteStorage {
-SpeedyStorage _storage
+CreateNote(note) WorkNoteEntry
+ReadNote(...) WorkNoteEntry?
+ReadNoteByPage(...) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(...) bool
+ListNotes(...) List<WorkNoteEntry>
+GenerateDirectory(...) string
+SearchNotes(...) List<WorkNoteEntry>
+GetPageCount(...) int
}
SpeedyStorage --> SpeedyPack
SpeedyTimeStorage --> SpeedyPack
SpeedyWorkNoteStorage --> SpeedyStorage
```

**Diagram sources**
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

**Section sources**
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

## Dependency Analysis
- Coupling: Default implementations depend on System.Text.Json and the file system; Fast implementations depend on SpeedyPack and internal components.
- Cohesion: Each adapter encapsulates path mapping and query semantics for its domain (general, time-indexed, work notes).
- External dependencies: MessagePack for directory serialization; System.Text.Json for JSON I/O; CRC32 for integrity checks.

```mermaid
graph LR
ISt["IStorage"] --> FSS["FileSystemStorage"]
ISt --> SS["SpeedyStorage"]
ITSt["ITimeStorage"] --> FSTS["FileSystemTimeStorage"]
ITSt --> STS["SpeedyTimeStorage"]
IWNSt["IWorkNoteStorage"] --> FSWNS["FileSystemWorkNoteStorage"]
IWNSt --> SWNS["SpeedyWorkNoteStorage"]
SS --> SP["SpeedyPack"]
STS --> SP
SWNS --> SS
SP --> WQ["WriteQueue"]
SP --> DM["DirectoryMap"]
SP --> EC["EntryCache"]
SP --> PFWR["PackFileWriter"]
SP --> PFRD["PackFileReader"]
SP --> WAL["WriteAheadLog"]
PFWR --> FL["FreeList"]
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L99)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [PackFileReader.cs:22-119](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L119)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [FreeList.cs:28-152](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L152)
- [EntryCache.cs:21-152](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L152)

**Section sources**
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)

## Performance Considerations
- File system storage:
  - Linear scans for queries and listings; suitable for small datasets or infrequent queries.
  - ReaderWriterLockSlim reduces contention for concurrent reads/writes.
- SpeedyPack engine:
  - Asynchronous write queue batches operations and persists via WAL and dual-header commit.
  - In-memory DirectoryMap and EntryCache reduce disk reads; TTL/LRU eviction with pinned entries for pending writes.
  - FreeList with first-fit allocation and adjacent block merging minimizes fragmentation.
  - 4KB alignment and Copy-on-Write ensure predictable I/O and crash safety.
- Recommendations:
  - Prefer SpeedyPack for high write throughput and strong durability guarantees.
  - Use ListKeys/QueryWithLevel judiciously; consider limiting ranges and counts.
  - Compact periodically to reclaim space and reduce directory size.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Crash recovery:
  - SpeedyPack selects the valid header with the higher Sequence; if both are invalid, legacy upgrade is attempted.
  - WAL is replayed to apply committed batches; after successful commit, WAL is truncated.
- Common issues:
  - Corrupted headers: Open fails; manual intervention may be required if both slots are unreadable.
  - Stalled writes: FlushAsync waits for pending operations; ensure proper disposal and timeout handling.
  - Legacy files: Automatic v1 to v2 migration via temporary file and atomic move.
- Diagnostics:
  - Use GetFileInfo to inspect file size, entry counts by content type, and header stats.
  - Monitor cache hit rate and free list utilization via exposed properties.

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [SpeedyPack.cs:303-333](file://src/SiliconLife.Speedy/SpeedyPack.cs#L303-L333)
- [PackFileReader.cs:49-99](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L99)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:516-582](file://src/SiliconLife.Speedy/SpeedyPack.cs#L516-L582)

## Conclusion
The storage subsystem offers a clear separation between simple, portable file-based storage and a high-performance, crash-safe engine. The abstractions enable interchangeable implementations, while the SpeedyPack engine delivers atomicity, durability, and scalability through WAL, dual headers, and efficient caching and allocation strategies.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Migration Between Implementations
- From file system to SpeedyPack:
  - Export existing keys and time entries; import into SpeedyPack using adapters.
  - For time series, reconstruct hierarchical paths from IncompleteDate to .json arrays.
- From SpeedyPack to file system:
  - Enumerate entries via ListEntries/ListDirectories; write to file system paths.
  - For time series, convert .json arrays back to per-second files.
- Portability:
  - SpeedyPack is self-contained with headers and directory; ensure consistent path normalization and content types.

[No sources needed since this section provides general guidance]

### Storage Sizing and Capacity Planning
- Estimate entries per second: multiply writes per second by retention period (seconds).
- Directory overhead: Each entry adds metadata; compact to reduce directory size.
- Free space: Periodic compaction consolidates data and frees fragmented regions.
- Practical guidance:
  - Monitor TotalFreeBytes and BlockCount to detect fragmentation trends.
  - Schedule compaction when free space exceeds acceptable thresholds.

**Section sources**
- [FreeList.cs:37-57](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L37-L57)
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)