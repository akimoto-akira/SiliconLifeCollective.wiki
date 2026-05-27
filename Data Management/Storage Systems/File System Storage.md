# File System Storage

<cite>
**Referenced Files in This Document**
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDateJsonConverter.cs](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the file system storage implementation used by the default runtime. It covers the FileSystemStorage class for generic key-value persistence, the FileSystemTimeStorage class for time-indexed temporal data, and the FileSystemWorkNoteStorage class for work note storage. It also documents directory structure organization, JSON serialization mechanisms, custom converters for enums and partial dates, atomicity and concurrency handling, path resolution and naming conventions, storage location configuration, and migration strategies from other storage implementations.

## Project Structure
The file system storage is implemented in the default runtime project and integrates with core interfaces defined in the core library. The Program bootstrapper wires up storage instances and registers factories for DI.

```mermaid
graph TB
subgraph "Default Runtime"
FS["FileSystemStorage.cs"]
FTS["FileSystemTimeStorage.cs"]
FWN["FileSystemWorkNoteStorage.cs"]
FEC["FlexibleEnumConverter.cs"]
IDC["IncompleteDateJsonConverter.cs"]
end
subgraph "Core Interfaces"
IS["IStorage.cs"]
ITS["ITimeStorage.cs"]
IWN["IWorkNoteStorage.cs"]
end
subgraph "Runtime Bootstrap"
PRG["Program.cs"]
end
PRG --> FS
PRG --> FTS
PRG --> FWN
FS --> IS
FTS --> ITS
FWN --> IWN
FS -. uses .-> FEC
FTS -. uses .-> IDC
```

**Diagram sources**
- [Program.cs:85-95](file://src/SiliconLife.Default/Program.cs#L85-L95)
- [FileSystemStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24)
- [FileSystemTimeStorage.cs:26](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26)
- [FileSystemWorkNoteStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24)
- [IStorage.cs:19](file://src/SiliconLife.Core/Storage/IStorage.cs#L19)
- [ITimeStorage.cs:22](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22)
- [IWorkNoteStorage.cs:21](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21)
- [FlexibleEnumConverter.cs:25](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25)
- [IncompleteDateJsonConverter.cs:24](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24)

**Section sources**
- [Program.cs:85-95](file://src/SiliconLife.Default/Program.cs#L85-L95)

## Core Components
- FileSystemStorage: Implements IStorage with per-key file mapping, single-line JSON records, and special handling for .md files.
- FileSystemTimeStorage: Extends ITimeStorage with hierarchical directory layout by year/month/day/hour/minute/second and supports queries, latest retrieval, and keyword search.
- FileSystemWorkNoteStorage: Implements IWorkNoteStorage with a single JSON file containing all notes, page numbering, and owner-type-aware visibility defaults.
- FlexibleEnumConverter: Allows enums to be serialized as strings and deserialized from either strings or numbers.
- IncompleteDateJsonConverter: Enables serialization/deserialization of IncompleteDate for time-indexed storage.

**Section sources**
- [FileSystemStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24)
- [FileSystemTimeStorage.cs:26](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26)
- [FileSystemWorkNoteStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24)
- [FlexibleEnumConverter.cs:25](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25)
- [IncompleteDateJsonConverter.cs:24](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24)

## Architecture Overview
The storage stack consists of three layers:
- Generic key-value storage (FileSystemStorage) for simple persistence.
- Time-indexed storage (FileSystemTimeStorage) for temporal data with hierarchical directories.
- Work note storage (FileSystemWorkNoteStorage) for structured note management.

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
+Write<T>(key, timestamp, data) void
+Read<T>(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+QueryLatest<T>(key, limit) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
+HasSummary<T>(key, timestamp, selector) bool
+QueryWithLevel<T>(key, level) List<TimeEntry<T>>
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(ownerType, ownerId, noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(ownerType, ownerId, noteId) bool
+ListNotes(ownerType, ownerId) List<WorkNoteEntry>
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) List<WorkNoteEntry>
+GetPageCount(ownerType, ownerId) int
}
class FileSystemStorage {
-_baseDirectory : string
-_jsonOptions : JsonSerializerOptions
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
-GetFilePath(key) string
}
class FileSystemTimeStorage {
-_baseDirectory : string
-_rwLock : ReaderWriterLockSlim
-_jsonOptions : JsonSerializerOptions
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
+Write<T>(key, timestamp, data) void
+Read<T>(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
+HasSummary<T>(key, timestamp, selector) bool
+QueryWithLevel<T>(key, level) List<TimeEntry<T>>
-WriteSingleLine(filePath, data) void
-ReadSingleLine(filePath) T?
-ReadAllLines(filePath) IEnumerable<T>
-GetKeyDirectory(key) string
-GetTimeFilePath(key, timestamp) string
-EnsureDirectory(filePath) void
-TryParseTimestampFromFile(keyDir, filePath, out result) bool
-CleanEmptyDirs(rootDir) void
}
class FileSystemWorkNoteStorage {
-_filePath : string
-_lock : object
-_jsonOptions : JsonSerializerOptions
+CreateNote(note) WorkNoteEntry
+ReadNote(ownerType, ownerId, noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(ownerType, ownerId, noteId) bool
+ListNotes(ownerType, ownerId) List<WorkNoteEntry>
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) List<WorkNoteEntry>
+GetPageCount(ownerType, ownerId) int
-LoadData() NotesData
-SaveData(data) void
}
IStorage <|.. FileSystemStorage
ITimeStorage <|.. FileSystemTimeStorage
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
```

**Diagram sources**
- [IStorage.cs:19](file://src/SiliconLife.Core/Storage/IStorage.cs#L19)
- [ITimeStorage.cs:22](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22)
- [IWorkNoteStorage.cs:21](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21)
- [FileSystemStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24)
- [FileSystemTimeStorage.cs:26](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26)
- [FileSystemWorkNoteStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24)

## Detailed Component Analysis

### FileSystemStorage
- Purpose: Key-value storage where each key maps to a single file. Values are serialized as a single-line JSON record. Special-case handling for .md files stores raw text.
- Directory mapping: Keys are normalized and mapped to files under a base directory. Path traversal sequences are sanitized; keys without extensions receive a .json suffix.
- JSON serialization: Uses camelCase, ignores nulls, and applies FlexibleEnumConverter for enums.
- Atomicity: Writes replace the entire file content atomically via a single write operation.
- Concurrency: Not thread-safe; external synchronization is required if accessed concurrently from multiple threads.
- Examples:
  - Key "config/app" becomes baseDirectory/config/app.json.
  - Key "readme.md" is treated as raw text and stored as-is.

```mermaid
flowchart TD
Start(["Read<T>(key)"]) --> Resolve["Resolve file path<br/>Normalize key, ensure .json if missing"]
Resolve --> Exists{"File exists?"}
Exists --> |No| ReturnEmpty["Return empty array"]
Exists --> |Yes| IsMd{"Is .md and T is string?"}
IsMd --> |Yes| ReadText["ReadAllText and cast to T[]"]
IsMd --> |No| ReadLine["Iterate lines until first non-empty"]
ReadLine --> Deserialize["Deserialize first non-empty line"]
Deserialize --> ReturnResult["Return deserialized array"]
ReadText --> ReturnResult
```

**Diagram sources**
- [FileSystemStorage.cs:54](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54)
- [FileSystemStorage.cs:162](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162)

**Section sources**
- [FileSystemStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24)
- [FileSystemStorage.cs:54](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54)
- [FileSystemStorage.cs:86](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L86)
- [FileSystemStorage.cs:109](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109)
- [FileSystemStorage.cs:117](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L117)
- [FileSystemStorage.cs:129](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L129)
- [FileSystemStorage.cs:162](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162)

### FileSystemTimeStorage
- Purpose: Time-indexed storage with hierarchical directories by year/month/day/hour/minute/second. Each file contains one or more single-line JSON records.
- Directory structure: {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
- Naming conventions:
  - Keys are sanitized; path traversal is removed.
  - Missing extensions imply .json.
- JSON serialization: camelCase, ignores nulls, and applies FlexibleEnumConverter and IncompleteDateJsonConverter.
- Atomicity:
  - Single-line writes support upsert-like behavior by replacing lines with matching Id when present.
  - Range deletes remove entire files and prune empty directories.
- Concurrency: ReaderWriterLockSlim guards read/write operations to maintain consistency across queries and mutations.
- Key operations:
  - ReadLatest: scans all files under the key to find the latest timestamp and returns the most recent record.
  - ReadExact: resolves to a specific file path when all components down to seconds are specified.
  - Query: enumerates files under the key, parses timestamps, filters by range, and yields TimeEntry<T>.
  - QueryLatest: collects all entries under the key, sorts by timestamp descending, and returns top N.
  - Search: scans all files under the key, reflects Content and Keywords fields, and returns matches ordered by timestamp descending.
  - HasSummary: checks if any entry at a specific file location satisfies a summary predicate.
  - QueryWithLevel: expands an IncompleteDate to next finer level and reads direct children under that level.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TS as "FileSystemTimeStorage"
participant FS as "File System"
Caller->>TS : Write<T>(key, IncompleteDate, data)
TS->>TS : EnterWriteLock()
TS->>TS : GetTimeFilePath(key, timestamp)
TS->>FS : EnsureDirectory(filePath)
TS->>TS : WriteSingleLine(filePath, data)
TS->>TS : ExitWriteLock()
TS-->>Caller : Done
```

**Diagram sources**
- [FileSystemTimeStorage.cs:169](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169)
- [FileSystemTimeStorage.cs:431](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431)

```mermaid
flowchart TD
Start(["Read<T>(key)"]) --> EnterRL["EnterReadLock"]
EnterRL --> Dir["GetKeyDirectory(key)"]
Dir --> Exists{"Directory exists?"}
Exists --> |No| ExitRL["ExitReadLock"] --> ReturnEmpty["Return empty array"]
Exists --> |Yes| Scan["Enumerate *.json recursively"]
Scan --> Parse["TryParseTimestampFromFile(...)"]
Parse --> Compare["Compare with latest"]
Compare --> Update["Update latest and timestamp"]
Update --> Next{"More files?"}
Next --> |Yes| Scan
Next --> |No| ExitRL
ExitRL --> Return["Return latest or empty"]
```

**Diagram sources**
- [FileSystemTimeStorage.cs:51](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L51)
- [FileSystemTimeStorage.cs:565](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L565)

**Section sources**
- [FileSystemTimeStorage.cs:26](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26)
- [FileSystemTimeStorage.cs:51](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L51)
- [FileSystemTimeStorage.cs:169](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169)
- [FileSystemTimeStorage.cs:246](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246)
- [FileSystemTimeStorage.cs:279](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L279)
- [FileSystemTimeStorage.cs:323](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L323)
- [FileSystemTimeStorage.cs:431](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431)
- [FileSystemTimeStorage.cs:516](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L516)
- [FileSystemTimeStorage.cs:522](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L522)
- [FileSystemTimeStorage.cs:565](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L565)

### FileSystemWorkNoteStorage
- Purpose: Centralized storage of all work notes in a single JSON file named work_notes.json under the base directory.
- Data model: Encapsulated in a NotesData wrapper with a List<WorkNoteEntry>.
- Atomicity: Entire file is rewritten on updates; single-threaded via a lock object.
- Operations:
  - CreateNote: Assigns page number if missing and enforces visibility defaults based on owner type.
  - ReadNote/ReadNoteByPage: Retrieve by identifiers.
  - UpdateNote: Increments version, updates modified metadata, and persists.
  - DeleteNote: Removes by identifier.
  - ListNotes/SearchNotes: Filter and sort by page number or keyword search across summary, content, and keywords.
  - GenerateDirectory: Produces a markdown-formatted directory overview.
  - GetPageCount: Returns total page count.

```mermaid
flowchart TD
Start(["CreateNote(note)"]) --> Load["LoadData()"]
Load --> AssignPage{"PageNumber <= 0?"}
AssignPage --> |Yes| SetPage["Set PageNumber = max + 1"]
AssignPage --> |No| Defaults["Apply visibility defaults"]
SetPage --> Defaults
Defaults --> Add["Add note to list"]
Add --> Save["Serialize and write file"]
Save --> Return["Return note"]
```

**Diagram sources**
- [FileSystemWorkNoteStorage.cs:73](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73)
- [FileSystemWorkNoteStorage.cs:50](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L50)
- [FileSystemWorkNoteStorage.cs:63](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L63)

**Section sources**
- [FileSystemWorkNoteStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24)
- [FileSystemWorkNoteStorage.cs:73](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73)
- [FileSystemWorkNoteStorage.cs:100](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L100)
- [FileSystemWorkNoteStorage.cs:120](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L120)
- [FileSystemWorkNoteStorage.cs:141](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L141)
- [FileSystemWorkNoteStorage.cs:156](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L156)
- [FileSystemWorkNoteStorage.cs:166](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L166)
- [FileSystemWorkNoteStorage.cs:192](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L192)
- [FileSystemWorkNoteStorage.cs:217](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L217)

### JSON Serialization and Custom Converters
- FlexibleEnumConverter:
  - Converts enums to strings on serialization.
  - Deserializes from either string names (case-insensitive) or numeric values.
  - Applied globally via JsonSerializerOptions.Converters.
- IncompleteDateJsonConverter:
  - Handles IncompleteDate serialization/deserialization as an object with nullable components.
  - Required because IncompleteDate lacks a parameterless constructor.

**Section sources**
- [FlexibleEnumConverter.cs:25](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25)
- [FlexibleEnumConverter.cs:41](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L41)
- [IncompleteDateJsonConverter.cs:24](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24)
- [IncompleteDateJsonConverter.cs:26](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L26)

### Storage Location Configuration and Bootstrapping
- Storage instances are created from configuration data and registered in the service locator.
- Example registrations:
  - IStorage -> FileSystemStorage(baseDirectory)
  - ITimeStorage -> FileSystemTimeStorage(baseDirectory/chat)
  - IWorkNoteStorage -> FileSystemWorkNoteStorage(baseDirectory)
- These registrations enable dependency injection across the system.

**Section sources**
- [Program.cs:85](file://src/SiliconLife.Default/Program.cs#L85)
- [Program.cs:86](file://src/SiliconLife.Default/Program.cs#L86)
- [Program.cs:90](file://src/SiliconLife.Default/Program.cs#L90)
- [Program.cs:91](file://src/SiliconLife.Default/Program.cs#L91)
- [Program.cs:92](file://src/SiliconLife.Default/Program.cs#L92)

## Dependency Analysis
- FileSystemStorage depends on IStorage and uses a shared JsonSerializerOptions with FlexibleEnumConverter.
- FileSystemTimeStorage depends on ITimeStorage, uses ReaderWriterLockSlim for concurrency, and applies both FlexibleEnumConverter and IncompleteDateJsonConverter.
- FileSystemWorkNoteStorage depends on IWorkNoteStorage and the WorkNoteEntry model.
- Program wires up all storage implementations and exposes factory delegates for DI.

```mermaid
graph LR
PRG["Program.cs"] --> |registers| FS["FileSystemStorage"]
PRG --> |registers| FTS["FileSystemTimeStorage"]
PRG --> |registers| FWN["FileSystemWorkNoteStorage"]
FS --> |implements| IS["IStorage"]
FTS --> |implements| ITS["ITimeStorage"]
FWN --> |implements| IWN["IWorkNoteStorage"]
FTS --> IDC["IncompleteDateJsonConverter"]
FS --> FEC["FlexibleEnumConverter"]
```

**Diagram sources**
- [Program.cs:85-95](file://src/SiliconLife.Default/Program.cs#L85-L95)
- [FileSystemStorage.cs:27](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L27)
- [FileSystemTimeStorage.cs:31](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L31)

**Section sources**
- [IStorage.cs:19](file://src/SiliconLife.Core/Storage/IStorage.cs#L19)
- [ITimeStorage.cs:22](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22)
- [IWorkNoteStorage.cs:21](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21)

## Performance Considerations
- FileSystemStorage:
  - Single-line JSON per file simplifies reads/writes but requires full-file replacement for updates.
  - Suitable for small to medium-sized key-value pairs; not optimized for high-frequency updates.
- FileSystemTimeStorage:
  - Hierarchical directory layout scales well for time-series data; queries traverse directories and parse timestamps.
  - ReaderWriterLockSlim prevents contention; consider batching operations for heavy workloads.
  - Single-line writes with optional Id-based upsert reduce file churn.
- FileSystemWorkNoteStorage:
  - Single-file approach is simple but incurs full-file serialization on every change.
  - Consider partitioning or switching to a time-based or key-based storage if page counts grow large.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Key path resolution:
  - Ensure keys do not contain path traversal sequences; the implementations sanitize "..".
  - Keys without extensions are assumed to be JSON; verify extension when expecting raw text.
- Time-indexed queries:
  - When specifying only year/month/day, queries scan recursively under that directory; use QueryWithLevel to target a specific next level.
  - Timestamp parsing errors can occur if file paths deviate from the expected hierarchy; verify directory depth and numeric segments.
- Work notes:
  - Visibility defaults are enforced based on owner type; adjust accordingly when creating notes.
  - Search is case-insensitive and checks summary, content, and keywords fields.
- Concurrency:
  - FileSystemStorage is not thread-safe; synchronize access externally.
  - FileSystemTimeStorage uses ReaderWriterLockSlim internally; avoid long-running operations inside locks.
- Migration:
  - From other storage implementations: export data using the appropriate storage’s Read APIs, then write via the new implementation’s Write APIs. For time-indexed data, reconstruct the hierarchical directory structure and timestamps.

**Section sources**
- [FileSystemStorage.cs:162](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162)
- [FileSystemTimeStorage.cs:565](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L565)
- [FileSystemWorkNoteStorage.cs:83](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L83)
- [FileSystemWorkNoteStorage.cs:192](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L192)

## Conclusion
The file system storage implementations provide straightforward, human-readable persistence for key-value data, time-indexed logs, and work notes. They emphasize simplicity and portability with explicit directory layouts and JSON serialization. For high-throughput or large-scale scenarios, consider alternative implementations or introduce caching and batching strategies.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Key Naming Conventions and Path Resolution
- Keys are sanitized to remove path traversal sequences and normalized to OS-specific separators.
- Missing extensions imply .json.
- Time-indexed keys map to nested directories by year/month/day/hour/minute/second.

**Section sources**
- [FileSystemStorage.cs:162](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162)
- [FileSystemTimeStorage.cs:516](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L516)
- [FileSystemTimeStorage.cs:522](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L522)

### Concurrent Access Handling
- FileSystemStorage: Not thread-safe; synchronize externally.
- FileSystemTimeStorage: ReaderWriterLockSlim synchronizes reads and writes across all operations.

**Section sources**
- [FileSystemStorage.cs:24](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24)
- [FileSystemTimeStorage.cs:29](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L29)

### Data Integrity Guarantees
- Single-line JSON records and atomic file writes minimize corruption risks for FileSystemStorage and FileSystemTimeStorage.
- FileSystemWorkNoteStorage serializes the entire list on each update; ensure backups before major migrations.

**Section sources**
- [FileSystemStorage.cs:86](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L86)
- [FileSystemTimeStorage.cs:431](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431)
- [FileSystemWorkNoteStorage.cs:63](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L63)

### Storage Location Configuration
- Configure base directories via application configuration and pass them to storage constructors.
- Program.cs demonstrates registration of storage instances and factories.

**Section sources**
- [Program.cs:85](file://src/SiliconLife.Default/Program.cs#L85)
- [Program.cs:90](file://src/SiliconLife.Default/Program.cs#L90)
- [Program.cs:91](file://src/SiliconLife.Default/Program.cs#L91)
- [Program.cs:92](file://src/SiliconLife.Default/Program.cs#L92)

### Backup Strategies
- Back up the base directories regularly.
- For time-indexed data, preserve the hierarchical directory structure.
- For work notes, back up work_notes.json.

[No sources needed since this section provides general guidance]

### Migration Procedures
- Export from legacy storage using Read APIs.
- Import into new storage using Write APIs.
- For time-indexed data, recreate the directory hierarchy and timestamps.
- Validate data integrity post-migration.

[No sources needed since this section provides general guidance]