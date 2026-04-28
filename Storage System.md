# Storage System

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
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Default/Tools/ProjectWorkNoteTool.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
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
This document describes the storage system used by Silicon Life Collective for data persistence across the platform. It covers the storage interface architecture, time-based storage mechanisms, and work note storage implementations. It explains the file system storage backend, flexible storage options, and data serialization strategies. It also details the storage conversion system, incomplete date handling, performance optimization techniques, and practical examples for configuration, data migration, and backup procedures. Finally, it documents the relationships between storage systems and application components, data lifecycle management, retention policies, scalability, data integrity, and troubleshooting.

## Project Structure
The storage system is composed of:
- Core interfaces defining storage contracts for generic key-value, time-indexed, and work note persistence.
- Default implementations backed by the local file system.
- Serialization helpers for robust JSON handling of enums and incomplete dates.
- Application integration points that wire storage into runtime services and tools.

```mermaid
graph TB
subgraph "Core Interfaces"
IStorage["IStorage"]
ITimeStorage["ITimeStorage"]
IWorkNoteStorage["IWorkNoteStorage"]
end
subgraph "Default Implementations"
FSStorage["FileSystemStorage"]
FSTimeStorage["FileSystemTimeStorage"]
FSWorkNoteStorage["FileSystemWorkNoteStorage"]
end
subgraph "Serialization"
FlexEnum["FlexibleEnumConverter"]
IncompDateConv["IncompleteDateJsonConverter"]
end
subgraph "Domain Types"
IncompleteDate["IncompleteDate"]
WorkNoteEntry["WorkNoteEntry"]
end
subgraph "Integration"
Program["Program"]
CoreHostBuilder["CoreHostBuilder"]
ServiceLocator["ServiceLocator"]
WorkNoteSystem["WorkNoteSystem"]
WorkNoteTool["WorkNoteTool"]
ProjectWorkNoteTool["ProjectWorkNoteTool"]
Memory["Memory"]
end
IStorage --> FSStorage
ITimeStorage --> FSTimeStorage
IWorkNoteStorage --> FSWorkNoteStorage
FSStorage -. uses .-> FlexEnum
FSTimeStorage -. uses .-> FlexEnum
FSTimeStorage -. uses .-> IncompDateConv
ITimeStorage --> IncompleteDate
IWorkNoteStorage --> WorkNoteEntry
Program --> FSStorage
Program --> FSTimeStorage
Program --> FSWorkNoteStorage
CoreHostBuilder --> Program
ServiceLocator --> Program
WorkNoteSystem --> IWorkNoteStorage
WorkNoteTool --> WorkNoteSystem
ProjectWorkNoteTool --> WorkNoteSystem
Memory --> ITimeStorage
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L375)
- [ProjectWorkNoteTool.cs:24-380](file://src/SiliconLife.Default/Tools/ProjectWorkNoteTool.cs#L24-L380)
- [Memory.cs:288-341](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L288-L341)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L375)
- [ProjectWorkNoteTool.cs:24-380](file://src/SiliconLife.Default/Tools/ProjectWorkNoteTool.cs#L24-L380)
- [Memory.cs:288-341](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L288-L341)

## Core Components
- IStorage: Generic key-value storage with automatic JSON serialization/deserialization, existence checks, and deletion.
- ITimeStorage: Extends IStorage with time-indexed semantics, supporting queries by IncompleteDate ranges, counts, deletions, search, and level-based queries.
- IWorkNoteStorage: Manages page-based work notes with create/read/update/delete/list/search/generate-directory operations.
- FileSystemStorage: File system-backed IStorage implementation with single-line JSON per file and safe key-to-path mapping.
- FileSystemTimeStorage: File system-backed ITimeStorage implementation organizing entries by time hierarchy and supporting upsert-like behavior per file.
- FileSystemWorkNoteStorage: File system-backed IWorkNoteStorage implementation storing all notes in a single JSON file.
- FlexibleEnumConverter: JSON converter factory enabling enums to be read as strings or numbers and written as strings.
- IncompleteDateJsonConverter: JSON converter for IncompleteDate, required due to its readonly struct nature.
- IncompleteDate: Represents year-required, nullable components for time range matching and expansion.
- WorkNoteEntry: Domain model for a single work note page with ownership, visibility, metadata, and content.
- WorkNoteSystem: Business facade around IWorkNoteStorage providing validation, defaults, and convenience operations.
- Program/CoreHostBuilder/ServiceLocator: Integration points that construct and register storage implementations into the runtime.

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)

## Architecture Overview
The storage architecture separates concerns into interfaces, implementations, and domain types. The file system implementations provide concrete persistence for key-value, time-indexed, and work note data. Serialization converters ensure compatibility and robustness across data types. Integration wiring in Program registers storage instances and exposes them to higher-level systems like ChatSystem, AuditLogger, TokenUsageAuditManager, and WorkNoteSystem.

```mermaid
sequenceDiagram
participant App as "Program"
participant Builder as "CoreHostBuilder"
participant SL as "ServiceLocator"
participant Storage as "FileSystemStorage"
participant TimeStorage as "FileSystemTimeStorage"
participant WNS as "WorkNoteSystem"
App->>Builder : SetStorage(storage)
App->>Builder : SetTimeStorage(timeStorage)
App->>SL : Register<IProjectManager>()
App->>WNS : Construct with IWorkNoteStorage
App->>SL : Register<WorkNoteSystem>()
Builder-->>App : Build()
```

**Diagram sources**
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Detailed Component Analysis

### Storage Interfaces
- IStorage defines Read/Write/Exists/Delete for generic key-value persistence with automatic JSON serialization.
- ITimeStorage extends IStorage with time-indexed operations: Write with IncompleteDate, Read by exact timestamp, Exists, Delete, Query by key/range, Count, DeleteRange, Search, GetEarliest/GetLatestTimestamp, and QueryWithLevel.
- IWorkNoteStorage defines CRUD plus listing, directory generation, and search for page-based work notes.

```mermaid
classDiagram
class IStorage {
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
}
class ITimeStorage {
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
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(id) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(id) bool
+ListNotes(ownerType, ownerId) List<WorkNoteEntry>
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) List<WorkNoteEntry>
+GetPageCount(ownerType, ownerId) int
}
ITimeStorage --|> IStorage
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

### File System Storage Backend
- FileSystemStorage: Implements IStorage with a base directory. Keys are mapped to files; values are single-line JSON. Safe path handling strips path traversal sequences and ensures .json extension when missing. Uses FlexibleEnumConverter for robust enum serialization.
- FileSystemTimeStorage: Implements ITimeStorage with a base directory. Organizes entries by time hierarchy {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json. Supports upsert-like behavior per file by replacing lines with matching Id. Uses ReaderWriterLockSlim for thread safety and FlexibleEnumConverter + IncompleteDateJsonConverter for serialization. Provides Query, QueryAllKeys, Count, DeleteRange, Search, HasSummary, QueryWithLevel, and timestamp extremes.
- FileSystemWorkNoteStorage: Implements IWorkNoteStorage with a single-file JSON store. Uses a lock for thread safety and camelCase naming policy. Provides CreateNote, ReadNote, ReadNoteByPage, UpdateNote, DeleteNote, ListNotes, GenerateDirectory, SearchNotes, and GetPageCount.

```mermaid
classDiagram
class FileSystemStorage {
-string _baseDirectory
-JsonSerializerOptions _jsonOptions
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
-string GetFilePath(key) string
}
class FileSystemTimeStorage {
-string _baseDirectory
-ReaderWriterLockSlim _rwLock
-JsonSerializerOptions _jsonOptions
+Write<T>(key, data) void
+Write<T>(key, timestamp, data) void
+Read<T>(key) T?
+Read<T>(key, timestamp) T?
+Exists(key) bool
+Exists(key, timestamp) bool
+Delete(key) void
+Delete(key, timestamp) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
+HasSummary<T>(key, timestamp, selector) bool
+QueryWithLevel<T>(key, level) List<TimeEntry<T>>
+GetEarliestTimestamp(key) IncompleteDate?
+GetLatestTimestamp(key) IncompleteDate?
+GetEarliestTimestamp() IncompleteDate?
+GetLatestTimestamp() IncompleteDate?
}
class FileSystemWorkNoteStorage {
-string _filePath
-object _lock
-JsonSerializerOptions _jsonOptions
+CreateNote(note) WorkNoteEntry
+ReadNote(id) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(id) bool
+ListNotes(ownerType, ownerId) List<WorkNoteEntry>
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) List<WorkNoteEntry>
+GetPageCount(ownerType, ownerId) int
}
FileSystemStorage ..|> IStorage
FileSystemTimeStorage ..|> ITimeStorage
FileSystemWorkNoteStorage ..|> IWorkNoteStorage
```

**Diagram sources**
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

**Section sources**
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

### Serialization Strategies and Conversion System
- FlexibleEnumConverter: Automatically applied to all enums. Reads as string or number; writes as string. Enables backward compatibility and flexible input formats.
- IncompleteDateJsonConverter: Handles IncompleteDate serialization/deserialization as JSON objects with nullable fields for optional components.
- JsonSerializerOptions: Shared across implementations with camelCase naming, null-ignoring, and converter registration.

```mermaid
flowchart TD
Start(["Serialize/Deserialize"]) --> Detect["Detect type to convert"]
Detect --> IsEnum{"Is enum?"}
IsEnum --> |Yes| EnumConv["FlexibleEnumConverter"]
IsEnum --> |No| IsIncompleteDate{"Is IncompleteDate?"}
IsIncompleteDate --> |Yes| IncompConv["IncompleteDateJsonConverter"]
IsIncompleteDate --> |No| DefaultConv["Default JSON handling"]
EnumConv --> Output["Write as string<br/>Read as string or number"]
IncompConv --> Output
DefaultConv --> Output
Output --> End(["Complete"])
```

**Diagram sources**
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

**Section sources**
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

### Incomplete Date Handling
- IncompleteDate represents a time range with a required year and optional month/day/hour/minute/second. It supports:
  - Matches(DateTime): tests if a concrete datetime fits the range.
  - GetRange(): computes inclusive start/end bounds.
  - CompareTo/Comparison operators: compares from coarsest to finest granularity.
  - Expand(): expands to the next finer level (e.g., year→months, month→days, etc.), optionally recursively to seconds.
- FileSystemTimeStorage leverages IncompleteDate for path construction, range matching, and level-based queries.

```mermaid
flowchart TD
A["Provide IncompleteDate"] --> B{"Has Month?"}
B --> |No| C["Expand to Months (1..12)"]
B --> |Yes| D{"Has Day?"}
D --> |No| E["Expand to Days (1..daysInMonth)"]
D --> |Yes| F{"Has Hour?"}
F --> |No| G["Expand to Hours (0..23)"]
F --> |Yes| H{"Has Minute?"}
H --> |No| I["Expand to Minutes (0..59)"]
H --> |Yes| J{"Has Second?"}
J --> |No| K["Expand to Seconds (0..59)"]
J --> |Yes| L["Already finest level"]
```

**Diagram sources**
- [IncompleteDate.cs:190-262](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L190-L262)
- [FileSystemTimeStorage.cs:288-321](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L288-L321)

**Section sources**
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [FileSystemTimeStorage.cs:288-321](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L288-L321)

### Work Note Storage and System
- WorkNoteEntry: Immutable-like page model with ownership, visibility, metadata, and content.
- FileSystemWorkNoteStorage: Single-file JSON store with locking; assigns page numbers and enforces visibility rules based on owner type.
- WorkNoteSystem: Facade validating inputs, assigning defaults, and delegating to IWorkNoteStorage. Exposes directory generation and search.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant WNS as "WorkNoteSystem"
participant WNSStore as "IWorkNoteStorage"
participant FSStore as "FileSystemWorkNoteStorage"
Caller->>WNS : CreateNote(summary, content, keywords, visibility, authorGuid)
WNS->>WNSStore : CreateNote(note)
WNSStore-->>WNS : WorkNoteEntry
WNS-->>Caller : Created note
Caller->>WNS : SearchNotes(keyword, maxCount)
WNS->>WNSStore : SearchNotes(ownerType, ownerId, keyword, maxCount)
WNSStore-->>WNS : List<WorkNoteEntry>
WNS-->>Caller : Results
```

**Diagram sources**
- [WorkNoteSystem.cs:70-224](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L224)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:73-214](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L214)

**Section sources**
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

### Integration and Application Components
- Program constructs FileSystemStorage and multiple FileSystemTimeStorage instances for chat logs, audit trails, and token usage. It registers services and wires storage into higher-level systems.
- CoreHostBuilder and ServiceLocator manage service registration and retrieval across the application.
- WorkNoteTool and ProjectWorkNoteTool provide CLI-style operations for work notes, delegating to WorkNoteSystem.

```mermaid
graph LR
Program["Program"] --> Storage["FileSystemStorage"]
Program --> TimeStorage["FileSystemTimeStorage (chat)"]
Program --> AuditStorage["FileSystemTimeStorage (audit)"]
Program --> TokenStorage["FileSystemTimeStorage (token-usage)"]
Program --> WNS["WorkNoteSystem"]
CoreHostBuilder["CoreHostBuilder"] --> Program
ServiceLocator["ServiceLocator"] --> Program
WorkNoteTool["WorkNoteTool"] --> WNS
ProjectWorkNoteTool["ProjectWorkNoteTool"] --> WNS
```

**Diagram sources**
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L375)
- [ProjectWorkNoteTool.cs:24-380](file://src/SiliconLife.Default/Tools/ProjectWorkNoteTool.cs#L24-L380)

**Section sources**
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [CoreHostBuilder.cs:21-33](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L33)
- [ServiceLocator.cs:29-90](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L90)
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L375)
- [ProjectWorkNoteTool.cs:24-380](file://src/SiliconLife.Default/Tools/ProjectWorkNoteTool.cs#L24-L380)

## Dependency Analysis
- Coupling: FileSystem implementations depend on System.Text.Json and on serialization converters. They also depend on IncompleteDate for time indexing.
- Cohesion: Each implementation focuses on a single responsibility—generic key-value, time-indexed, or work notes.
- External dependencies: File system APIs, JSON serialization, and threading primitives (ReaderWriterLockSlim).
- Integration points: Program constructs and registers storage; ServiceLocator exposes them to consumers.

```mermaid
graph TB
FSStorage["FileSystemStorage"] --> Json["System.Text.Json"]
FSTime["FileSystemTimeStorage"] --> Json
FSWorkNote["FileSystemWorkNoteStorage"] --> Json
FSTime --> IncompDate["IncompleteDate"]
FSStorage --> FlexEnum["FlexibleEnumConverter"]
FSTime --> FlexEnum
FSTime --> IncompDateConv["IncompleteDateJsonConverter"]
```

**Diagram sources**
- [FileSystemStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L14-L33)
- [FileSystemTimeStorage.cs:14-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L14-L36)
- [FileSystemWorkNoteStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L14-L33)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)

**Section sources**
- [FileSystemStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L14-L33)
- [FileSystemTimeStorage.cs:14-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L14-L36)
- [FileSystemWorkNoteStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L14-L33)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)

## Performance Considerations
- File system overhead: Many small files in time hierarchy can increase filesystem overhead. Consider batching or compression for very high-frequency writes.
- Serialization cost: Single-line JSON per file minimizes parsing overhead but still incurs per-line costs. Using camelCase and ignoring nulls reduces size.
- Concurrency: FileSystemTimeStorage uses ReaderWriterLockSlim to guard directory operations and file writes; ensure minimal contention by grouping operations.
- Querying: QueryAllKeys scans all keys and directories; use key prefixes and narrow IncompleteDate ranges to reduce scan volume.
- Upsert behavior: Per-file upsert replaces lines with matching Id; ensure Id fields are present for efficient updates.
- Work notes: Single-file JSON store simplifies access but serializes entire dataset on each change; suitable for moderate page counts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Path traversal attempts: FileSystemStorage strips “..” and normalizes separators; ensure keys do not include path traversal sequences.
- Missing directories: FileSystem implementations create directories as needed; verify base directory permissions.
- Malformed JSON lines: FileSystemTimeStorage’s per-line parsing tolerates malformed lines by skipping; inspect files for corruption.
- Enum deserialization errors: FlexibleEnumConverter accepts string or numeric values; ensure values are valid enum names or defined numeric values.
- IncompleteDate mismatch: Verify IncompleteDate range components align with intended granularity; use Expand() to enumerate expected children.
- Work note visibility: Private/public constraints enforced by FileSystemWorkNoteStorage; confirm owner type and visibility mapping.
- Lock contention: FileSystemWorkNoteStorage uses a lock; avoid long-running operations inside updates.
- Search performance: Narrow keyword scope and maxCount; consider reducing frequency of heavy searches.

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FileSystemTimeStorage.cs:368-449](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L368-L449)
- [FlexibleEnumConverter.cs:41-62](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L41-L62)
- [FileSystemWorkNoteStorage.cs:63-70](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L63-L70)

## Conclusion
The storage system provides a clean separation between interfaces and file system implementations, robust serialization via custom converters, and domain-focused abstractions for time-indexed and work note data. Integration points in Program and ServiceLocator enable seamless use across the application. While the current implementation prioritizes simplicity and flexibility, performance and scalability can be improved through batching, compression, and caching strategies as usage grows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Storage configuration
  - Initialize generic storage and time-series storage in Program with base directories for data and chat logs respectively.
  - Example paths: data directory for general storage; separate subdirectories for chat, audit, and token-usage time storages.

- Data migration
  - Move from single-file work notes to time-series logs by reading legacy entries and writing them into time-indexed files with appropriate timestamps.
  - Use QueryAllKeys to enumerate existing entries and re-emit them into the new structure.

- Backup procedures
  - Back up the entire data directory; for knowledge network, copy entries.json and graph.json from the knowledge storage path.
  - Restore by copying backup files back into the storage directories and reloading.

- Retention policies
  - Use DeleteRange with an IncompleteDate range to remove old entries; periodically prune by month or year boundaries.
  - Combine with GetEarliestTimestamp and GetLatestTimestamp to compute retention windows.

- Relationship to components
  - ChatSystem uses ITimeStorage for message logs.
  - AuditLogger uses ITimeStorage for audit events.
  - TokenUsageAuditManager uses ITimeStorage for token usage metrics.
  - WorkNoteSystem uses IWorkNoteStorage for personal/project notes.
  - Memory uses ITimeStorage for memory entries and compression decisions.

**Section sources**
- [Program.cs:64-132](file://src/SiliconLife.Default/Program.cs#L64-L132)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [Memory.cs:288-341](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L288-L341)