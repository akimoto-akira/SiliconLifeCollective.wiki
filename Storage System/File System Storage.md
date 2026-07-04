# File System Storage

<cite>
**Referenced Files in This Document**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDateJsonConverter.cs](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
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
This document explains the file system storage implementations used by the application:
- FileSystemStorage: default JSON-based key-value store with single-line records and optional raw text for .md files.
- FileSystemTimeStorage: time-indexed storage using a hierarchical directory structure keyed by year/month/day/hour/minute/second, with range queries and search capabilities.
- FileSystemWorkNoteStorage: page-based work notes persisted to a single JSON file per owner scope.

It covers file organization patterns, directory structures, JSON serialization settings, file locking mechanisms, configuration examples, handling large datasets, backup strategies, and migration procedures between different storage backends.

## Project Structure
The storage layer is split into interfaces (core contracts) and default implementations (file system backed). The default program wires these implementations into the runtime via factories.

```mermaid
graph TB
subgraph "Interfaces"
ISt["IStorage"]
ITs["ITimeStorage"]
IWN["IWorkNoteStorage"]
end
subgraph "Default Implementations"
FSS["FileSystemStorage"]
FTS["FileSystemTimeStorage"]
FWS["FileSystemWorkNoteStorage"]
end
subgraph "Runtime Wiring"
Prog["Program.cs"]
SL["ServiceLocator.cs"]
PM["ProjectManager.cs"]
end
ISt --> FSS
ITs --> FTS
IWN --> FWS
Prog --> FSS
Prog --> FTS
Prog --> FWS
Prog --> SL
PM --> FWS
```

**Diagram sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)

**Section sources**
- [Program.cs:98-109](file://src/SiliconLife.Default/Program.cs#L98-L109)
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)
- [ProjectManager.cs:113-116](file://src/SiliconLife.Default/Project/ProjectManager.cs#L113-L116)

## Core Components
- IStorage: Key-value persistence with Read<T>, Write<T>, Exists, Delete, ListKeys. Designed for single-line JSON records; supports raw text for .md files.
- ITimeStorage: Extends IStorage with time-indexed operations: Write(key, timestamp, data), Read(key, timestamp), Query(range), Count, DeleteRange, Search, GetEarliestTimestamp, GetLatestTimestamp, HasSummary, QueryWithLevel.
- IWorkNoteStorage: Page-based note management: CreateNote, ReadNote, ReadNoteByPage, UpdateNote, DeleteNote, ListNotes, GenerateDirectory, SearchNotes, GetPageCount.

Key data types:
- IncompleteDate: Represents partial timestamps (year required; month/day/hour/minute/second nullable) used for time-range matching and path mapping.
- WorkNoteEntry: Note page model including metadata like OwnerType, Visibility, Versioning, Keywords, etc.

JSON converters:
- FlexibleEnumConverter: Serializes enums as strings but accepts both string and numeric values during deserialization.
- IncompleteDateJsonConverter: Custom serializer/deserializer for IncompleteDate due to its readonly struct nature.

**Section sources**
- [IStorage.cs:16-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L56)
- [ITimeStorage.cs:16-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L168)
- [IWorkNoteStorage.cs:16-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L16-L99)
- [IncompleteDate.cs:18-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L18-L268)
- [WorkNoteEntry.cs:16-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L16-L140)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)
- [IncompleteDateJsonConverter.cs:19-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L19-L102)

## Architecture Overview
The default program initializes storage instances and registers factories so components can request storages by base directory. Time series are stored under dedicated directories (e.g., chat, audit, token-usage). Projects get their own work notes storage rooted at project directories.

```mermaid
sequenceDiagram
participant App as "Program.cs"
participant FS as "FileSystemStorage"
participant FTS as "FileSystemTimeStorage"
participant FWS as "FileSystemWorkNoteStorage"
participant SL as "ServiceLocator"
App->>FS : new FileSystemStorage(dataDir)
App->>FTS : new FileSystemTimeStorage(Path.Combine(dataDir, "chat"))
App->>FWS : register factory(dir => new FileSystemWorkNoteStorage(dir))
App->>SL : Register<Func<string, IStorage>>(...)
App->>SL : Register<Func<string, ITimeStorage>>(...)
App->>SL : Register<Func<string, IWorkNoteStorage>>(...)
Note over App,SL : Factories enable per-being or per-project storage roots
```

**Diagram sources**
- [Program.cs:98-109](file://src/SiliconLife.Default/Program.cs#L98-L109)
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)

## Detailed Component Analysis

### FileSystemStorage
- Purpose: Default key-value store backed by flat files. Each key maps to a file; values are single-line JSON records. Special case: .md keys store raw text without JSON wrapping.
- Directory structure: Keys map directly to relative paths under the configured base directory. Missing extensions default to .json. Path traversal sequences are sanitized.
- JSON settings: Compact single-line output, camelCase property naming, ignore nulls, flexible enum converter.
- Concurrency: No explicit lock; each operation opens/closes files independently. Suitable for low contention or external coordination.
- Notable behaviors:
  - Read<T>: Returns array with one element if found; empty array otherwise. For .md and T=string, returns raw content.
  - Write<T>: Overwrites entire file; appends newline after JSON line.
  - ListKeys(prefix): Lists files and directories under prefix; directories appended with trailing slash.

```mermaid
flowchart TD
Start(["Write<T>(key, data)"]) --> Resolve["Resolve file path from key<br/>Normalize separators<br/>Ensure extension (.json if missing)"]
Resolve --> EnsureDir["Create parent directories if needed"]
EnsureDir --> IsMd{"T is string AND key ends with '.md'?"}
IsMd --> |Yes| RawText["Write raw text content"]
IsMd --> |No| Serialize["Serialize to single-line JSON"]
Serialize --> AppendNL["Append newline"]
RawText --> End(["Done"])
AppendNL --> End
```

**Diagram sources**
- [FileSystemStorage.cs:86-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L86-L104)
- [FileSystemStorage.cs:162-171](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162-L171)

**Section sources**
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [FileSystemStorage.cs:54-79](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L79)
- [FileSystemStorage.cs:86-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L86-L104)
- [FileSystemStorage.cs:129-156](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L129-L156)
- [FileSystemStorage.cs:162-171](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162-L171)

### FileSystemTimeStorage
- Purpose: Time-indexed storage with hierarchical directories representing time precision. Supports range queries, latest retrieval, counting, deletion ranges, keyword search, and level-based queries.
- Directory structure: {base}/{key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json. Unspecified components produce shallower directories.
- JSON settings: Compact single-line output, no property naming policy, includes FlexibleEnumConverter and IncompleteDateJsonConverter.
- Concurrency: Uses ReaderWriterLockSlim for read/write protection across operations.
- Upsert behavior: When writing multiple records to the same timestamp file, it attempts to replace an existing record whose Id matches the incoming record’s Id; otherwise appends a new line.
- Search: Scans all files under a key directory, deserializes entries, and searches Content and Keywords fields (via reflection) case-insensitively.
- Level query: Expands an IncompleteDate to the next finer level and reads direct child files.

```mermaid
classDiagram
class FileSystemTimeStorage {
-string _baseDirectory
-ReaderWriterLockSlim _rwLock
+Write<T>(key, timestamp, data)
+Read<T>(key, timestamp)
+Query<T>(key, range)
+Query<T>(range)
+QueryLatest<T>(key, limit)
+DeleteRange(key, range)
+Search<T>(key, keyword, maxCount)
+GetEarliestTimestamp(key)
+GetLatestTimestamp(key)
+HasSummary<T>(key, timestamp, selector)
+QueryWithLevel<T>(key, level)
}
class IncompleteDate {
+int Year
+int? Month
+int? Day
+int? Hour
+int? Minute
+int? Second
+Matches(DateTime)
+Expand(bool)
}
FileSystemTimeStorage --> IncompleteDate : "uses for path/query"
```

**Diagram sources**
- [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)
- [FileSystemTimeStorage.cs:246-273](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246-L273)
- [FileSystemTimeStorage.cs:323-347](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L323-L347)
- [FileSystemTimeStorage.cs:390-421](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L390-L421)
- [FileSystemTimeStorage.cs:677-757](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L677-L757)
- [IncompleteDate.cs:18-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L18-L268)

**Section sources**
- [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)
- [FileSystemTimeStorage.cs:51-79](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L51-L79)
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)
- [FileSystemTimeStorage.cs:246-273](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246-L273)
- [FileSystemTimeStorage.cs:323-347](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L323-L347)
- [FileSystemTimeStorage.cs:390-421](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L390-L421)
- [FileSystemTimeStorage.cs:431-475](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431-L475)
- [FileSystemTimeStorage.cs:516-551](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L516-L551)
- [FileSystemTimeStorage.cs:565-605](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L565-L605)
- [FileSystemTimeStorage.cs:677-757](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L677-L757)

### FileSystemWorkNoteStorage
- Purpose: Page-based work notes persisted to a single JSON file per owner scope. Provides CRUD, listing, directory generation, and search.
- Data layout: A single file named work_notes.json under the provided base directory. All notes are loaded into memory on each operation.
- JSON settings: Pretty-printed output, camelCase naming, ignore nulls.
- Concurrency: Uses a simple object lock around load/save to prevent concurrent corruption.
- Behavior highlights:
  - CreateNote: Auto-assigns page number and sets default visibility based on owner type.
  - UpdateNote: Increments version and updates timestamps; throws if note not found.
  - SearchNotes: Case-insensitive search across Summary, Content, and Keywords.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant WNS as "FileSystemWorkNoteStorage"
participant FS as "File System"
Client->>WNS : CreateNote(note)
WNS->>WNS : LoadData()
WNS->>WNS : Assign PageNumber & Visibility defaults
WNS->>WNS : SaveData(NotesData)
WNS-->>Client : Created note
Client->>WNS : UpdateNote(note)
WNS->>WNS : LoadData()
WNS->>WNS : Find existing by Id
WNS->>WNS : Increment Version & update timestamps
WNS->>WNS : SaveData(NotesData)
WNS-->>Client : Updated note
```

**Diagram sources**
- [FileSystemWorkNoteStorage.cs:73-97](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L97)
- [FileSystemWorkNoteStorage.cs:120-138](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L120-L138)
- [FileSystemWorkNoteStorage.cs:50-70](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L50-L70)

**Section sources**
- [FileSystemWorkNoteStorage.cs:24-43](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L43)
- [FileSystemWorkNoteStorage.cs:50-70](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L50-L70)
- [FileSystemWorkNoteStorage.cs:73-97](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L97)
- [FileSystemWorkNoteStorage.cs:120-138](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L120-L138)
- [FileSystemWorkNoteStorage.cs:156-163](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L156-L163)
- [FileSystemWorkNoteStorage.cs:192-214](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L192-L214)

## Dependency Analysis
- Interfaces define contracts; implementations depend on System.Text.Json and custom converters.
- Program.cs constructs and wires storage instances and registers factories in ServiceLocator for dynamic resolution.
- ProjectManager creates per-project work note storage instances.

```mermaid
graph LR
ISt["IStorage"] --> FSS["FileSystemStorage"]
ITs["ITimeStorage"] --> FTS["FileSystemTimeStorage"]
IWN["IWorkNoteStorage"] --> FWS["FileSystemWorkNoteStorage"]
FSS --> FEC["FlexibleEnumConverter"]
FTS --> FEC
FTS --> IDC["IncompleteDateJsonConverter"]
FWS --> INC["WorkNoteEntry"]
Prog["Program.cs"] --> FSS
Prog --> FTS
Prog --> FWS
PM["ProjectManager.cs"] --> FWS
```

**Diagram sources**
- [FileSystemStorage.cs:24-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L33)
- [FileSystemTimeStorage.cs:31-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L31-L36)
- [FileSystemWorkNoteStorage.cs:28-33](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L28-L33)
- [Program.cs:98-109](file://src/SiliconLife.Default/Program.cs#L98-L109)
- [ProjectManager.cs:113-116](file://src/SiliconLife.Default/Project/ProjectManager.cs#L113-L116)
- [WorkNoteEntry.cs:16-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L16-L140)

**Section sources**
- [Program.cs:98-109](file://src/SiliconLife.Default/Program.cs#L98-L109)
- [ProjectManager.cs:113-116](file://src/SiliconLife.Default/Project/ProjectManager.cs#L113-L116)

## Performance Considerations
- FileSystemStorage:
  - Single-file per key; ideal for small-to-medium datasets.
  - Avoid frequent writes to very large files; consider sharding keys into subdirectories.
- FileSystemTimeStorage:
  - Hierarchical directories scale well for time-series growth.
  - Range scans iterate all files under a key; prefer narrower ranges and use QueryWithLevel when possible.
  - Search uses reflection to access Content/Keywords; minimize full-key searches or pre-filter by time.
- FileSystemWorkNoteStorage:
  - Entire dataset loaded into memory per operation; suitable for moderate note counts.
  - For high write throughput, consider batching or switching to a backend that supports append-only logs and compaction.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- JSON parsing errors:
  - Verify single-line JSON format for FileSystemStorage and FileSystemTimeStorage.
  - Ensure enums are serialized as strings; deserialization accepts both strings and numbers via FlexibleEnumConverter.
- Missing files or empty results:
  - Confirm base directories exist and have correct permissions.
  - For time storage, ensure timestamp components match expected directory depth.
- Concurrency issues:
  - FileSystemTimeStorage uses ReaderWriterLockSlim; avoid holding locks externally.
  - FileSystemWorkNoteStorage uses a simple lock; batch operations to reduce contention.
- Large datasets:
  - Prefer time-scoped queries and limits (QueryLatest).
  - Use DeleteRange to prune old data periodically.

**Section sources**
- [FileSystemStorage.cs:54-79](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L79)
- [FileSystemTimeStorage.cs:246-273](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246-L273)
- [FileSystemTimeStorage.cs:323-347](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L323-L347)
- [FileSystemTimeStorage.cs:390-421](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L390-L421)
- [FileSystemWorkNoteStorage.cs:50-70](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L50-L70)

## Conclusion
The file system storage implementations provide a pragmatic, portable foundation:
- FileSystemStorage offers simplicity and human-readable files.
- FileSystemTimeStorage enables efficient time-series organization and querying.
- FileSystemWorkNoteStorage delivers straightforward page-based note management.

Adopt appropriate directory layouts, leverage time scoping, and apply pruning strategies to maintain performance as data grows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples
- Initialize storages at application startup and register factories:
  - See initialization and registration in Program.cs.
- Per-project work notes:
  - ProjectManager creates a FileSystemWorkNoteStorage rooted at the project directory.

**Section sources**
- [Program.cs:98-109](file://src/SiliconLife.Default/Program.cs#L98-L109)
- [ProjectManager.cs:113-116](file://src/SiliconLife.Default/Project/ProjectManager.cs#L113-L116)

### Handling Large Datasets
- Use time-scoped queries and limits.
- Periodically delete ranges with DeleteRange.
- Consider moving cold data to archives outside the active base directory.

[No sources needed since this section provides general guidance]

### Backup Strategies
- FileSystemStorage: Copy base directory or individual files.
- FileSystemTimeStorage: Back up entire key trees; incremental backups by year/month/day are feasible due to directory structure.
- FileSystemWorkNoteStorage: Back up the single work_notes.json file.

[No sources needed since this section provides general guidance]

### Migration Procedures Between Backends
- To migrate from FileSystem* to another backend (e.g., SpeedyPack-backed storages):
  - Export data using current storage APIs (ListKeys, Query, ListNotes).
  - Transform payloads as needed (enum formats, property naming).
  - Import into target backend using its API.
  - Validate counts and sample entries post-migration.
- Keep a rollback snapshot of the original file system data until validation completes.

[No sources needed since this section provides general guidance]