# Storage Abstractions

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
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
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
This document explains the storage abstraction layer that provides a consistent, type-safe API for persistence across multiple backends. It covers:
- IStorage: key-value persistence with automatic JSON serialization and special handling for raw text files.
- ITimeStorage: time-indexed storage extending IStorage with range queries, latest retrieval, search, and level-based navigation.
- IWorkNoteStorage: page-based work note management with CRUD, directory generation, and search.

The design emphasizes interface-driven development, enabling implementations to be swapped without changing application code. Two concrete backends are provided:
- File system-backed implementations (default).
- SpeedyPack-backed implementations (fast, single-file pack).

## Project Structure
The storage abstractions live in the core project, while implementations are split into default and fast packages.

```mermaid
graph TB
subgraph "Core"
A["IStorage"]
B["ITimeStorage"]
C["IWorkNoteStorage"]
D["IncompleteDate"]
E["WorkNoteEntry"]
end
subgraph "Default Backend"
F["FileSystemStorage"]
G["FileSystemTimeStorage"]
H["FileSystemWorkNoteStorage"]
end
subgraph "Fast Backend"
I["SpeedyStorage"]
J["SpeedyTimeStorage"]
end
A --> F
B --> G
C --> H
A --> I
B --> J
B --> D
C --> E
```

**Diagram sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

## Core Components
- IStorage defines a generic key-value store with Read<T>, Write<T>, Exists, Delete, and ListKeys. It automatically serializes/deserializes values as JSON and supports raw text for .md keys when T is string.
- ITimeStorage extends IStorage and adds timestamp-aware operations using IncompleteDate for flexible ranges and levels. It returns TimeEntry<T> wrappers containing Key, Timestamp, and Data.
- IWorkNoteStorage manages WorkNoteEntry pages per owner (SiliconBeing or Project), supporting create/read/update/delete/list/search and directory generation.

Key design principles:
- Interface segregation: each concern has its own interface.
- Type safety via generics and strongly typed models.
- Pluggable backends: implementations can be swapped at composition time.
- Consistent semantics across backends for path mapping and behavior.

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)

## Architecture Overview
The storage layer separates contracts from implementations. Application code depends only on interfaces; concrete backends are injected at runtime.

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
IStorage <|.. FileSystemStorage
IStorage <|.. SpeedyStorage
ITimeStorage <|.. FileSystemTimeStorage
ITimeStorage <|.. SpeedyTimeStorage
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
```

**Diagram sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)

## Detailed Component Analysis

### IStorage: Key-Value Persistence with Automatic JSON Serialization
Responsibilities:
- Generic read/write with JSON serialization.
- Existence checks and deletion by key.
- Hierarchical listing via prefix-based enumeration.

Behavior highlights:
- Keys map to file paths; missing extensions get .json appended.
- Special case: when T is string and key ends with .md, raw UTF-8 text is used instead of JSON.
- ListKeys returns both files and directories (directories end with "/").

Implementation examples:
- File system backend: maps keys to files under a base directory, handles .md raw text, and enumerates files and directories.
- SpeedyPack backend: maps keys to entries within a compressed pack, preserving same semantics for .md and directory listing.

Best practices:
- Use consistent key naming with forward slashes for hierarchy.
- Prefer small, serializable types for performance.
- For large text assets, use .md extension and T = string to avoid JSON overhead.

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)

### ITimeStorage: Time-Series Operations
Responsibilities:
- Extend IStorage with timestamp-aware operations.
- Support partial timestamps via IncompleteDate for flexible ranges and levels.
- Provide query, count, delete-range, search, and earliest/latest helpers.

Data model:
- TimeEntry<T> wraps Key, Timestamp (IncompleteDate), and Data.

Path layout:
- Entries stored under {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
- Each file may contain one or more records (line-delimited JSON in file system implementation; array in SpeedyPack).

Concurrency:
- File system implementation uses a ReaderWriterLockSlim to protect concurrent access.

Key methods:
- Write/Read/Delete with exact timestamp.
- Query by key and optional range; also global query across all keys.
- QueryLatest for most recent entries per key.
- Count and DeleteRange for bulk operations.
- Search by keyword across Content and Keywords fields.
- GetEarliestTimestamp/GetLatestTimestamp per key and globally.
- HasSummary to check summary flags at a specific timestamp location.
- QueryWithLevel to enumerate next finer time-level entries.

Usage patterns:
- Use IncompleteDate ranges to filter by year/month/day/hour/minute/second.
- Use QueryWithLevel to drill down hierarchically (e.g., month to days).

**Section sources**
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)

#### Sequence: Writing a time-series entry (File System)
```mermaid
sequenceDiagram
participant App as "Application"
participant TS as "FileSystemTimeStorage"
participant FS as "File System"
App->>TS : Write(key, timestamp, data)
TS->>TS : EnsureDirectory(path)
TS->>FS : WriteSingleLine(filePath, data)
FS-->>TS : success
TS-->>App : done
```

**Diagram sources**
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)
- [FileSystemTimeStorage.cs:431-475](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431-L475)

#### Flowchart: Querying by range (File System)
```mermaid
flowchart TD
Start(["Function Entry"]) --> CheckDir["Check key directory exists"]
CheckDir --> |No| ReturnEmpty["Return empty list"]
CheckDir --> |Yes| ScanFiles["Scan *.json recursively"]
ScanFiles --> ParseTS["Parse timestamp from file path"]
ParseTS --> MatchRange{"Matches range?"}
MatchRange --> |No| NextFile["Next file"]
MatchRange --> |Yes| ReadRecords["Read all records from file"]
ReadRecords --> AddEntries["Add TimeEntry<T> to results"]
AddEntries --> NextFile
NextFile --> Done{"More files?"}
Done --> |Yes| ScanFiles
Done --> |No| SortAsc["Sort by timestamp ascending"]
SortAsc --> End(["Return results"])
```

**Diagram sources**
- [FileSystemTimeStorage.cs:246-273](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L246-L273)

### IWorkNoteStorage: Work Note Management
Responsibilities:
- Create, read, update, delete, list, search, and generate directory summaries for work notes.
- Notes are page-based and owned by either a silicon being (private by default) or a project (public by default).

Data model:
- WorkNoteEntry includes Id, PageNumber, Summary, Content, OwnerType, OwnerId, Visibility, CreatedAt, UpdatedAt, AuthorGuid, ModifiedByGuid, Version, Keywords.

Implementation example:
- File system backend stores all notes in a single JSON file under the base directory, with thread-safety via a lock.

Operational details:
- CreateNote assigns PageNumber if not set and enforces visibility defaults based on OwnerType.
- UpdateNote increments Version and updates timestamps.
- GenerateDirectory produces a human-readable overview for AI context.
- SearchNotes performs case-insensitive matching across Summary, Content, and Keywords.

**Section sources**
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

#### Class Diagram: WorkNoteEntry and related enums
```mermaid
classDiagram
class WorkNoteEntry {
+Guid Id
+int PageNumber
+string Summary
+string Content
+WorkNoteOwnerType OwnerType
+string OwnerId
+WorkNoteVisibility Visibility
+DateTime CreatedAt
+DateTime UpdatedAt
+Guid AuthorGuid
+Guid ModifiedByGuid
+int Version
+string Keywords
}
enum WorkNoteOwnerType {
SiliconBeing
Project
}
enum WorkNoteVisibility {
Private
Public
Shared
}
WorkNoteEntry --> WorkNoteOwnerType : "uses"
WorkNoteEntry --> WorkNoteVisibility : "uses"
```

**Diagram sources**
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

## Dependency Analysis
The following diagram shows how implementations depend on core types and their relationships.

```mermaid
graph LR
IS["IStorage"] --> FSS["FileSystemStorage"]
IS --> SS["SpeedyStorage"]
ITS["ITimeStorage"] --> FSTS["FileSystemTimeStorage"]
ITS --> STS["SpeedyTimeStorage"]
IWN["IWorkNoteStorage"] --> FWSN["FileSystemWorkNoteStorage"]
ITS --> ID["IncompleteDate"]
IWN --> WNE["WorkNoteEntry"]
```

**Diagram sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [IWorkNoteStorage.cs:1-99](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L1-L99)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [FileSystemWorkNoteStorage.cs:1-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L1-L222)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)
- [IncompleteDate.cs:1-268](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L268)
- [WorkNoteEntry.cs:1-139](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L139)

## Performance Considerations
- File system backend:
  - Single-line JSON records minimize parsing overhead.
  - Directory traversal cost grows with number of entries; prefer appropriate key scoping.
  - Concurrency protected by ReaderWriterLockSlim; write-heavy workloads should batch writes where possible.
- SpeedyPack backend:
  - Single-file pack reduces OS calls and improves throughput.
  - Array-based storage per timestamp simplifies upserts but requires reading/writing entire arrays.
  - Avoid excessive fragmentation by grouping related entries and pruning old data.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing files or empty reads:
  - Verify key path mapping and ensure correct extension (.json or .md).
  - Confirm base directory existence and permissions.
- Unexpected nulls on Read<T>:
  - Ensure the serialized type matches the deserialization target.
  - For time storage, confirm timestamp precision and path structure.
- Search returns no results:
  - Confirm keywords exist in Content or Keywords fields.
  - Check case sensitivity and whitespace normalization.
- Concurrency anomalies:
  - File system time storage uses locks; ensure proper disposal and avoid long-running locks.
  - SpeedyPack lifetime is managed externally; do not dispose prematurely.

**Section sources**
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)

## Conclusion
The storage abstraction layer provides a clean, type-safe contract for key-value, time-series, and work note persistence. By depending on interfaces rather than implementations, applications can swap backends seamlessly. The provided file system and SpeedyPack implementations cover common scenarios, while the design encourages custom backends adhering to the same semantics.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing a Custom Storage Backend
Steps:
- Implement IStorage or ITimeStorage (or both) with consistent semantics:
  - Map keys to underlying storage paths safely (sanitize path traversal).
  - Serialize/deserialize JSON consistently; handle .md raw text for IStorage when applicable.
  - For ITimeStorage, follow the hierarchical timestamp path convention and support IncompleteDate ranges.
- Provide ListKeys semantics that return files and directories (directories ending with "/").
- Ensure thread-safety if your backend supports concurrency.
- Register your implementation at application startup via dependency injection or service locator.

Example references:
- See FileSystemStorage and SpeedyStorage for IStorage patterns.
- See FileSystemTimeStorage and SpeedyTimeStorage for ITimeStorage patterns.

**Section sources**
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [SpeedyStorage.cs:1-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L1-L155)
- [FileSystemTimeStorage.cs:1-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L929)
- [SpeedyTimeStorage.cs:1-469](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L1-L469)

### Best Practices for Using Storage Interfaces
- Prefer small, serializable DTOs for better performance.
- Use meaningful key prefixes to organize data and simplify ListKeys queries.
- For time-series data, choose appropriate IncompleteDate precision to balance granularity and storage size.
- When updating frequently, consider upsert strategies and versioning to avoid conflicts.
- Always validate inputs and sanitize keys to prevent path traversal.

[No sources needed since this section provides general guidance]