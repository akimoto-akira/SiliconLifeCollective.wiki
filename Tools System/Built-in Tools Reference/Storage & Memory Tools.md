# Storage & Memory Tools

<cite>
**Referenced Files in This Document**
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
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

## Introduction
This document explains the storage and memory management tools that power persistent silicon being memories, configuration management, and work documentation. It focuses on four tools:
- MemoryTool: manage silicon being memories with time-based queries and statistics
- ConfigTool: read system configuration (curator-only)
- WorkNoteTool: manage personal work notes for silicon beings
- ProjectWorkNoteTool: manage project-related work notes

It documents data persistence patterns, memory serialization, configuration schemas, and note-taking workflows. It also provides examples of memory operations, configuration reads, and documentation management, along with guidance on data integrity, backup strategies, and access control for sensitive information.

## Project Structure
The storage and memory tools span three layers:
- Tools layer: user-facing tool implementations that validate parameters and orchestrate operations
- Core domain layer: models and systems for memory and work notes, plus storage abstractions
- Storage implementations: file-system-backed persistence for time-series memory, generic key-value, and work notes

```mermaid
graph TB
subgraph "Tools Layer"
MT["MemoryTool.cs"]
CT["ConfigTool.cs"]
WNT["WorkNoteTool.cs"]
PWNT["ProjectWorkNoteTool.cs"]
end
subgraph "Core Domain"
MEM["Memory.cs"]
WN_SYS["WorkNoteSystem.cs"]
WN_ENTRY["WorkNoteEntry.cs"]
IST["ITimeStorage.cs"]
IS["IStorage.cs"]
IWN["IWorkNoteStorage.cs"]
end
subgraph "Storage Implementations"
FST["FileSystemTimeStorage.cs"]
FS["FileSystemStorage.cs"]
FSWN["FileSystemWorkNoteStorage.cs"]
end
subgraph "Config"
CFG["Config.cs"]
APP_CFG["AppConfigData.cs"]
DEF_CFG["DefaultConfigData.cs"]
end
MT --> MEM
MT --> IST
WNT --> WN_SYS
WNT --> IWN
PWNT --> WN_SYS
PWNT --> IWN
WN_SYS --> IWN
MEM --> IST
IST --> FST
IWN --> FSWN
IS --> FS
CFG --> APP_CFG
APP_CFG --> DEF_CFG
```

**Diagram sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [ConfigTool.cs:27-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L27-L98)
- [WorkNoteTool.cs:24-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L149)
- [ProjectWorkNoteTool.cs:24-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L24-L159)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [WorkNoteEntry.cs:20-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L102)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemTimeStorage.cs:26-186](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L186)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [AppConfigData.cs:23-82](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L82)
- [DefaultConfigData.cs:23-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L23-L117)

**Section sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [WorkNoteTool.cs:24-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L149)
- [ProjectWorkNoteTool.cs:24-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L24-L159)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

## Core Components
This section introduces the primary building blocks used by the tools.

- MemoryTool orchestrates memory operations for a silicon being, supporting add, recent, query, and stats actions. It validates parameters, resolves localization, and delegates to the silicon being’s memory subsystem.
- ConfigTool reads configuration data for administrators only. It supports listing all fields, grouping by categories, reading a single field, and enumerating enum values while respecting attributes that hide internal fields.
- WorkNoteTool manages personal work notes for a silicon being, enabling create, read, update, delete, list, directory generation, and search.
- ProjectWorkNoteTool mirrors the above for project-owned notes, requiring a project identifier and delegating to the project’s work note system.

Key domain models:
- MemoryEntry: a single memory record with content, timestamp, related beings, summary flag, type, and keywords
- MemoryStatistics: totals and oldest/newest timestamps
- WorkNoteEntry: a note page with identifiers, ownership, visibility, timestamps, authorship, versioning, and keywords
- WorkNoteSystem: high-level manager for note lifecycle and search, backed by IWorkNoteStorage

Storage abstractions:
- IStorage: generic key-value persistence with JSON serialization
- ITimeStorage: time-indexed storage with IncompleteDate ranges
- IWorkNoteStorage: note CRUD, listing, directory, search, and page counting

**Section sources**
- [MemoryTool.cs:23-239](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L239)
- [ConfigTool.cs:27-263](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L27-L263)
- [WorkNoteTool.cs:24-375](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L375)
- [ProjectWorkNoteTool.cs:24-380](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L24-L380)
- [Memory.cs:19-108](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L19-L108)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

## Architecture Overview
The tools rely on service locators to resolve the silicon being or project managers, then delegate to domain systems and storage implementations. Time-series memory uses a hierarchical file layout keyed by timestamps, while work notes and generic data use JSON files per key or per file respectively.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "MemoryTool"
participant Being as "SiliconBeingBase"
participant Mem as "Memory"
participant TS as "ITimeStorage"
participant FS as "FileSystemTimeStorage"
Caller->>Tool : Execute(action, params)
Tool->>Tool : Validate parameters
Tool->>Being : Resolve silicon being
Tool->>Mem : Delegate action (add/recent/query/stats)
Mem->>TS : Write/Query/Statistics
TS->>FS : Persist/read by timestamp path
FS-->>TS : Success/Failure
TS-->>Mem : Results
Mem-->>Tool : Result
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)

## Detailed Component Analysis

### MemoryTool
- Purpose: Manage silicon being memories with add, recent, query, and stats actions
- Parameter schema includes action selection and optional time components for query
- Execution:
  - add: validates content, creates entry, persists via Memory
  - recent: retrieves N most recent entries across day/month/year/all windows
  - query: accepts year/month/day/hour/minute/second wildcards; returns ordered results
  - stats: computes total entries and oldest/newest timestamps
- Localization: displays messages in configured language
- Error handling: returns ToolResult.Failed on missing parameters, invalid ranges, or exceptions

Example operations:
- Add a memory entry with content
- Retrieve recent entries (default N=10)
- Query by partial date/time range
- Get memory statistics

**Section sources**
- [MemoryTool.cs:46-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L46-L132)
- [Memory.cs:242-305](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L242-L305)

### ConfigTool
- Purpose: Read configuration for administrators only (SiliconManagerOnly attribute)
- Actions:
  - get_all: prints grouped fields with descriptions
  - get_group: filters by group name
  - get_field: reads a single property by name (respects [ConfigIgnore])
  - get_enum_values: enumerates allowed values for an enum field
- Reflection-based discovery of properties with [ConfigGroup] and [ConfigIgnore] attributes
- Returns formatted output via ToolResult.Successful

Configuration schema highlights:
- Basic: DataDirectory, Language
- Runtime: TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinLogLevel
- AI: AIClientType, AIConfig (endpoint, model, temperature, maxTokens)
- Web: WebPort, WebSkin
- User: UserNickname

**Section sources**
- [ConfigTool.cs:46-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L46-L204)
- [Config.cs:48-114](file://src/SiliconLife.Core/Config/Config.cs#L48-L114)
- [AppConfigData.cs:23-82](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L82)
- [DefaultConfigData.cs:23-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L23-L117)

### WorkNoteTool
- Purpose: Manage personal work notes for a silicon being
- Actions:
  - create: summary, content, optional keywords; assigns page number and note ID
  - read: by page_number or note_id
  - update: by page_number; supports partial updates
  - delete: by page_number or note_id
  - list: summaries for all pages
  - directory: generates a directory overview
  - search: keyword search across content, summary, and keywords
- Validation: ensures required parameters and non-empty content/summary
- Visibility defaults: private for silicon being, public for project

**Section sources**
- [WorkNoteTool.cs:52-375](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L52-L375)
- [WorkNoteSystem.cs:70-224](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L224)
- [WorkNoteEntry.cs:20-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L102)

### ProjectWorkNoteTool
- Purpose: Manage project work notes with a required project_id
- Actions mirror WorkNoteTool but scoped to a project’s WorkNoteSystem
- Validation: project_id required and must be a GUID; delegates to IProjectManager.GetWorkNoteSystem

**Section sources**
- [ProjectWorkNoteTool.cs:52-379](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L52-L379)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)

### Memory Serialization and Persistence
- MemoryEntry is persisted as single-line JSON per timestamp file under a hierarchical directory structure keyed by year/month/day/hour/minute/second
- Memory uses ITimeStorage.Write to persist entries and Query to retrieve by IncompleteDate ranges
- Compression summaries are supported to reduce storage footprint for older periods

```mermaid
flowchart TD
Start(["Add Memory"]) --> Parse["Parse content and optional related beings"]
Parse --> Save["Save via ITimeStorage.Write(key, timestamp, entry)"]
Save --> Path["Resolve path by year/month/day/hour/minute/second"]
Path --> Persist["Write single-line JSON to file"]
Persist --> Done(["Done"])
```

**Diagram sources**
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [ITimeStorage.cs:27-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L34)
- [FileSystemTimeStorage.cs:169-182](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L169-L182)

**Section sources**
- [Memory.cs:113-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L210)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-186](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L186)

### Work Notes Persistence
- WorkNoteEntry is stored in a single JSON file (work_notes.json) with a list of entries
- WorkNoteSystem coordinates CRUD operations and delegates to FileSystemWorkNoteStorage
- Visibility rules are enforced during create (e.g., silicon being notes default to private)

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
class WorkNoteSystem {
-IWorkNoteStorage _storage
-Guid _beingId
-WorkNoteOwnerType _ownerType
+CreateNote(...)
+ReadNote(...)
+UpdateNote(...)
+DeleteNote(...)
+ListNotes()
+GenerateDirectory()
+SearchNotes(keyword, maxCount)
}
class FileSystemWorkNoteStorage {
-string _filePath
+CreateNote(note)
+ReadNote(noteId)
+ReadNoteByPage(ownerType, ownerId, pageNumber)
+UpdateNote(note)
+DeleteNote(noteId)
+ListNotes(ownerType, ownerId)
+GenerateDirectory(ownerType, ownerId)
+SearchNotes(ownerType, ownerId, keyword, maxCount)
+GetPageCount(ownerType, ownerId)
}
WorkNoteSystem --> IWorkNoteStorage : "uses"
FileSystemWorkNoteStorage ..|> IWorkNoteStorage
WorkNoteSystem --> WorkNoteEntry : "manages"
```

**Diagram sources**
- [WorkNoteEntry.cs:20-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L102)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

**Section sources**
- [WorkNoteSystem.cs:70-189](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L189)
- [FileSystemWorkNoteStorage.cs:73-147](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L147)

### Configuration Management
- Config is a singleton that initializes with a ConfigDataBase implementation
- DefaultConfigData loads/saves configuration from a JSON file with typed converters
- AppConfigData defines common fields and groups for UI/localization support

```mermaid
sequenceDiagram
participant App as "Application"
participant Cfg as "Config"
participant Data as "ConfigDataBase"
participant Impl as "DefaultConfigData"
participant FS as "FileSystemStorage"
App->>Cfg : Initialize(data)
App->>Cfg : LoadConfig()
Cfg->>Data : LoadConfig()
Data->>Impl : Deserialize JSON
Impl->>FS : Read/Write config.json
FS-->>Impl : JSON content
Impl-->>Data : Populated data
Data-->>Cfg : Ready
Cfg-->>App : Config ready
```

**Diagram sources**
- [Config.cs:42-114](file://src/SiliconLife.Core/Config/Config.cs#L42-L114)
- [DefaultConfigData.cs:54-115](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L54-L115)
- [FileSystemStorage.cs:54-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L104)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [AppConfigData.cs:23-82](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L82)
- [DefaultConfigData.cs:23-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L23-L117)

## Dependency Analysis
- Tools depend on ServiceLocator to resolve silicon being/project managers and localization
- MemoryTool depends on Memory, which depends on ITimeStorage
- WorkNoteTool and ProjectWorkNoteTool depend on WorkNoteSystem and IWorkNoteStorage
- Storage implementations depend on file system APIs and JSON serialization
- ConfigTool depends on reflection to enumerate properties and respects attributes for hiding internal fields

```mermaid
graph LR
MT["MemoryTool"] --> MEM["Memory"]
MEM --> IST["ITimeStorage"]
IST --> FST["FileSystemTimeStorage"]
WNT["WorkNoteTool"] --> WNS["WorkNoteSystem"]
WNS --> IWN["IWorkNoteStorage"]
IWN --> FSWN["FileSystemWorkNoteStorage"]
PWNT["ProjectWorkNoteTool"] --> WNS
WNS --> IWN
CT["ConfigTool"] --> CFG["Config"]
CFG --> DCFG["DefaultConfigData"]
```

**Diagram sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-186](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L186)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)
- [ConfigTool.cs:79-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L79-L98)
- [Config.cs:42-114](file://src/SiliconLife.Core/Config/Config.cs#L42-L114)
- [DefaultConfigData.cs:54-115](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L54-L115)

**Section sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)
- [ConfigTool.cs:79-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L79-L98)

## Performance Considerations
- Memory queries traverse hierarchical directories by resolving IncompleteDate ranges; recent queries progressively widen the window to balance freshness and performance
- Work notes are stored in a single JSON file; for large datasets, consider pagination or indexing strategies
- File system operations are synchronized with locks to prevent corruption; avoid concurrent heavy writes
- Compression summaries reduce storage and improve query performance for older periods

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid parameters: Tools return ToolResult.Failed with descriptive messages; ensure required fields are present (e.g., content for add, page_number or note_id for read/update/delete)
- Invalid GUID formats: Work note tools validate note_id; ensure proper GUID formatting
- Field not found or internal field: ConfigTool respects [ConfigIgnore]; only public, non-ignored fields are readable
- Storage path traversal: FileSystemStorage strips path traversal sequences; ensure keys do not include “..”
- No results:
  - MemoryTool recent/query returns appropriate messages when no entries are found
  - WorkNoteTool search returns a message when no matches are found

**Section sources**
- [MemoryTool.cs:134-206](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L134-L206)
- [WorkNoteTool.cs:189-296](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L189-L296)
- [ProjectWorkNoteTool.cs:199-301](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L199-L301)
- [ConfigTool.cs:139-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L139-L204)
- [FileSystemStorage.cs:162-171](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L162-L171)

## Conclusion
The storage and memory tools provide a robust foundation for silicon being memories, configuration, and work documentation. They emphasize:
- Clear separation of concerns between tools, domain systems, and storage implementations
- Strong typing and JSON serialization for persistence
- Access control for sensitive operations (e.g., ConfigTool restricted to curators)
- Practical workflows for adding, querying, and organizing memories and notes

Adopt the recommended backup and integrity practices to maintain reliable operations as your dataset grows.