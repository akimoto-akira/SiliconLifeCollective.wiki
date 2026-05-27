# Storage Abstraction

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
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDateJsonConverter.cs](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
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
This document explains the storage abstraction layer that provides a unified, key-value-oriented persistence model with automatic JSON serialization/deserialization. It covers:
- The IStorage interface and generic type handling
- Temporal indexing via ITimeStorage and time-based queries
- Work note management via IWorkNoteStorage
- Storage provider pattern and configuration-based selection
- Atomic operation guarantees and consistency models
- Extension points for custom providers and migrations
- Performance characteristics and comparisons between implementations

## Project Structure
The storage abstraction spans three layers:
- Core interfaces define the contract for storage operations
- Default providers implement the core interfaces using the file system
- Fast providers adapt the same interfaces to a high-performance packed format

```mermaid
graph TB
subgraph "Core Interfaces"
IStorage["IStorage"]
ITimeStorage["ITimeStorage"]
IWorkNoteStorage["IWorkNoteStorage"]
end
subgraph "Default Providers"
FSStorage["FileSystemStorage"]
FSTime["FileSystemTimeStorage"]
FSNotes["FileSystemWorkNoteStorage"]
end
subgraph "Fast Providers"
SPStorage["SpeedyStorage"]
SPT["SpeedyTimeStorage"]
SPNotes["SpeedyWorkNoteStorage"]
end
subgraph "Underlying Engine"
SpeedyPack["SpeedyPack"]
end
IStorage --> FSStorage
IStorage --> SPStorage
ITimeStorage --> FSTime
ITimeStorage --> SPT
IWorkNoteStorage --> FSNotes
IWorkNoteStorage --> SPNotes
SPStorage --> SpeedyPack
SPT --> SpeedyPack
SPNotes --> SPStorage
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)
- [SpeedyPack.cs:37-200](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L200)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)

## Core Components
- IStorage: Defines generic key-value operations with automatic JSON serialization/deserialization for any type T. It supports existence checks, deletion, and listing child keys under a prefix.
- ITimeStorage: Extends IStorage with time-indexed semantics. Entries are associated with an IncompleteDate timestamp and can be queried by time ranges, latest entries, counts, and keyword search. It also supports level-wise queries and summary detection.
- IWorkNoteStorage: Provides CRUD and search operations for work notes, organized by owner type and ID, with pagination-like page numbering and directory generation.

These interfaces are implemented by:
- FileSystem* implementations for local file system storage
- Speedy* implementations backed by a packed container for performance

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)

## Architecture Overview
The abstraction separates concerns:
- Contract: Interfaces define operations and semantics
- Serialization: Automatic JSON serialization/deserialization with converters for enums and IncompleteDate
- Provider: Pluggable implementations (file system vs. packed container)
- Transactionality: Underlying engine provides atomicity and crash consistency

```mermaid
classDiagram
class IStorage {
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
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
ITimeStorage --|> IStorage
FileSystemStorage ..|> IStorage
FileSystemTimeStorage ..|> ITimeStorage
FileSystemWorkNoteStorage ..|> IWorkNoteStorage
SpeedyStorage ..|> IStorage
SpeedyTimeStorage ..|> ITimeStorage
SpeedyWorkNoteStorage ..|> IWorkNoteStorage
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

## Detailed Component Analysis

### IStorage: Generic Key-Value Semantics and JSON Serialization
- Generic type handling: Methods accept a type parameter T and return arrays of T for reads, enabling zero-copy deserialization into strongly typed objects.
- Automatic JSON serialization: Both read and write operations rely on System.Text.Json with custom converters for robustness.
- Key-value semantics: Keys map to files or entries depending on provider; prefix-based listing enumerates children semantically akin to directory traversal.
- Existence and deletion: Existence checks and deletions are provided for convenience and completeness.

Implementation highlights:
- Default provider: FileSystemStorage stores each key as a single-line JSON record (or raw text for .md) and lists keys by scanning directories and files.
- Fast provider: SpeedyStorage adapts IStorage to a packed container, mapping keys to paths inside the package and delegating read/write to the underlying engine.

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)

### ITimeStorage: Temporal Data Management
- Time-indexed storage: Entries are stored under a hierarchical path based on IncompleteDate (year/month/day/hour/minute/second), allowing efficient range scans and level-wise queries.
- Automatic JSON serialization: Each timestamp file contains a single-line JSON record (or multiple lines for array-backed implementations).
- Query capabilities:
  - Exact timestamp reads and deletes
  - Range queries across a key or globally
  - Latest N entries ordering
  - Counts and range deletes
  - Keyword search across content and keywords fields
  - Earliest/latest timestamp discovery
  - Level expansion to enumerate finer-grained entries
  - Summary detection via a selector function

Default implementation specifics:
- FileSystemTimeStorage uses ReaderWriterLockSlim for concurrency, recursive directory scanning, and path parsing to resolve timestamps.
- Fast implementation (SpeedyTimeStorage) stores arrays per timestamp and leverages the packed container’s directory enumeration and path parsing.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant IT as "ITimeStorage"
participant Impl as "FileSystemTimeStorage"
participant Conv as "Converters"
Client->>IT : Query(key, range)
IT->>Impl : Query<T>(key, range)
Impl->>Impl : Enumerate *.json under key directory
Impl->>Impl : TryParseTimestampFromFile()
Impl->>Conv : Deserialize line(s) to T[]
Impl-->>IT : List<TimeEntry<T>>
IT-->>Client : Results ordered by timestamp
```

**Diagram sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

**Section sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

### IWorkNoteStorage: Work Note Management
- Ownership model: Notes are owned by either a silicon being or a project, with visibility rules enforced.
- Pagination: Notes are numbered sequentially; page numbers are managed and validated.
- CRUD and search: Create, read by ID/page, update (version bump), delete, list, directory generation, and keyword search across summary, content, and keywords.
- Default implementation: Stores all notes in a single JSON file with a lock for thread safety.
- Fast implementation: Uses SpeedyStorage to store individual note entries and maintains an index per owner.

```mermaid
flowchart TD
Start(["CreateNote(note)"]) --> Load["Load existing data"]
Load --> AssignPage{"PageNumber set?"}
AssignPage --> |No| SetPage["Set next page number"]
AssignPage --> |Yes| CheckVis["Adjust visibility by owner type"]
SetPage --> CheckVis
CheckVis --> Persist["Append note and save"]
Persist --> Done(["Return created note"])
```

**Diagram sources**
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

**Section sources**
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)

### Serialization and Converters
- FlexibleEnumConverter: Allows enums to be serialized as strings and deserialized from either string names or numeric values, supporting backward compatibility across enum changes.
- IncompleteDateJsonConverter: Handles the readonly struct IncompleteDate, which lacks a parameterless constructor, by mapping its fields to/from JSON.

**Section sources**
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

### Storage Provider Pattern and DI Integration
- Factory registration: ServiceLocator exposes factories for creating IStorage, ITimeStorage, and IWorkNoteStorage instances keyed by a string identifier (e.g., base directory or isolation prefix).
- Configuration-driven selection: Applications can register different factories to choose between default and fast providers, or to configure isolation prefixes for multi-tenant scenarios.
- Base path isolation (fast): SpeedyStorage and SpeedyTimeStorage prepend a configurable base path to isolate keys within the same pack.

```mermaid
sequenceDiagram
participant App as "Application"
participant SL as "ServiceLocator"
participant Factory as "Registered Factory"
participant Impl as "Concrete Storage"
App->>SL : Get StorageFactory
SL-->>App : Func<string, IStorage>
App->>Factory : Invoke(basePath)
Factory-->>App : IStorage (FileSystem/Speedy)
```

**Diagram sources**
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)
- [SpeedyStorage.cs:40-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L40-L48)
- [SpeedyTimeStorage.cs:39-43](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L39-L43)

**Section sources**
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)
- [SpeedyStorage.cs:40-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L40-L48)
- [SpeedyTimeStorage.cs:39-43](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L39-L43)

### Atomic Operation Guarantees and Consistency
- Underlying engine: SpeedyPack provides crash-consistent, atomic writes with a write-ahead log and dual-header commit protocol. Batch operations are buffered and applied atomically.
- Transactions: IPackTransaction allows buffering multiple operations and committing them atomically; rolling back discards buffered changes.
- Default provider: FileSystemTimeStorage uses ReaderWriterLockSlim to guard concurrent reads/writes and cleans empty directories after deletions.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Writing : "Write(...)"
Writing --> Committed : "Commit()"
Writing --> RolledBack : "Rollback()"
Committed --> Idle
RolledBack --> Idle
```

**Diagram sources**
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpeedyPack.cs:37-200](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L200)

**Section sources**
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpeedyPack.cs:37-200](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L200)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)

## Dependency Analysis
- Coupling: Implementations depend on System.Text.Json and, for fast variants, on SpeedyPack internals (directory map, cache, WAL, writer/reader).
- Cohesion: Each provider encapsulates its own path mapping, serialization strategy, and concurrency controls.
- External dependencies: MessagePack compression and JSON options are configured in the engine; converters are registered per provider.

```mermaid
graph LR
IStorage --> FileSystemStorage
IStorage --> SpeedyStorage
ITimeStorage --> FileSystemTimeStorage
ITimeStorage --> SpeedyTimeStorage
IWorkNoteStorage --> FileSystemWorkNoteStorage
IWorkNoteStorage --> SpeedyWorkNoteStorage
FileSystemStorage -.uses.-> FlexibleEnumConverter
FileSystemTimeStorage -.uses.-> IncompleteDateJsonConverter
SpeedyStorage --> SpeedyPack
SpeedyTimeStorage --> SpeedyPack
SpeedyWorkNoteStorage --> SpeedyStorage
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [FileSystemTimeStorage.cs:26-800](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L800)
- [FileSystemWorkNoteStorage.cs:24-222](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L222)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)
- [SpeedyTimeStorage.cs:29-460](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L29-L460)
- [SpeedyWorkNoteStorage.cs:29-178](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs#L29-L178)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [SpeedyPack.cs:37-200](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L200)

**Section sources**
- [SpeedyPack.cs:37-200](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L200)

## Performance Considerations
- File system (Default):
  - Pros: Simplicity, portability, human-readable storage
  - Cons: Directory scans, per-file I/O, less efficient for large-scale temporal queries
- Packed container (Fast):
  - Pros: Low-latency reads, asynchronous writes, atomic batches, compression, crash consistency
  - Cons: Single-pack contention, need for registry-managed lifecycle

Practical guidance:
- Prefer the fast provider for high-throughput temporal workloads and multi-tenant isolation via base path
- Use the default provider for development, diagnostics, or environments requiring direct file access

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Deserialization errors for enums or IncompleteDate: Ensure the appropriate converters are registered in JsonSerializerOptions for the provider.
- Missing or malformed lines in time files: The fast time implementation replaces by Id when present; otherwise appends. Verify that objects expose an Id property for upsert behavior.
- Concurrency and cleanup: The default time implementation cleans empty directories after deletions; ensure proper disposal of long-lived engines in fast implementations.
- Visibility constraints for work notes: Private/public visibility is enforced by owner type; verify owner type and visibility combinations.

**Section sources**
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [FileSystemTimeStorage.cs:431-475](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431-L475)
- [SpeedyTimeStorage.cs:124-143](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L124-L143)
- [FileSystemWorkNoteStorage.cs:83-91](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L83-L91)

## Conclusion
The storage abstraction cleanly separates concerns between contract, serialization, and provider implementations. It offers both simplicity and high performance through pluggable providers, with strong support for temporal data and work note management. The fast provider adds atomicity and crash consistency, while the default provider remains accessible and portable.

## Appendices

### Implementing a Custom Storage Provider
Steps:
- Implement IStorage (and optionally ITimeStorage/IWorkNoteStorage) with your chosen backend
- Provide automatic JSON serialization/deserialization using System.Text.Json
- Register a factory in ServiceLocator keyed by a configuration string to enable runtime selection

Reference implementations:
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)

**Section sources**
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)
- [FileSystemStorage.cs:24-172](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L172)
- [SpeedyStorage.cs:30-155](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L155)

### Storage Migration Strategies
- Enum evolution: Use FlexibleEnumConverter to accept both string names and numeric values during deserialization, enabling gradual rollout of enum changes.
- IncompleteDate handling: Use IncompleteDateJsonConverter to maintain compatibility with persisted structures.
- Backward compatibility: Keep converter registrations consistent across provider versions to avoid breaking reads.

**Section sources**
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

### Versioning and Extension Points
- Interface stability: Core interfaces define stable semantics; new methods can be added to extend functionality without breaking existing implementations.
- Converter extensibility: Add custom converters to handle evolving data models.
- Provider isolation: Use base path isolation in fast providers to coexist multiple tenants or environments within a single pack.

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [SpeedyStorage.cs:40-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L40-L48)
- [SpeedyTimeStorage.cs:47-65](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs#L47-L65)