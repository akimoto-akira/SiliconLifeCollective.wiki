# File System Storage Implementation

<cite>
**Referenced Files in This Document**
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs)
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
This document explains the file system storage implementations used by the project, focusing on:
- FileSystemStorage for general-purpose key-value data persistence
- FileSystemTimeStorage for time-series data with hierarchical directory organization
It covers file naming conventions, directory structures, serialization strategies, configuration management, and operational practices for production environments.

## Project Structure
The storage implementations reside in the default application package alongside related interfaces and converters:
- Interfaces define the contract for storage operations
- Implementations provide file system-backed persistence
- Converter enables flexible enum serialization
- Configuration and program bootstrap demonstrate how storage is wired into the system

```mermaid
graph TB
subgraph "Core Interfaces"
IStorage["IStorage.cs"]
ITimeStorage["ITimeStorage.cs"]
end
subgraph "Default Storage Implementations"
FS["FileSystemStorage.cs"]
FTS["FileSystemTimeStorage.cs"]
end
subgraph "Supporting Types"
Conv["FlexibleEnumConverter.cs"]
IncDate["IncompleteDate.cs"]
end
subgraph "Configuration & Bootstrap"
Program["Program.cs"]
Cfg["DefaultConfigData.cs"]
LoggerProv["FileSystemLoggerProvider.cs"]
BeingFac["DefaultSiliconBeingFactory.cs"]
end
IStorage --> FS
ITimeStorage --> FTS
FS --> Conv
FTS --> Conv
FTS --> IncDate
Program --> FS
Program --> FTS
LoggerProv --> FTS
BeingFac --> FTS
BeingFac --> FS
Cfg --> Program
```

**Diagram sources**
- [IStorage.cs:16-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L50)
- [ITimeStorage.cs:16-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L128)
- [FileSystemStorage.cs:20-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L20-L120)
- [FileSystemTimeStorage.cs:20-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L20-L665)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)
- [IncompleteDate.cs:16-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L16-L169)
- [Program.cs:56-72](file://src/SiliconLife.Default/Program.cs#L56-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)
- [FileSystemLoggerProvider.cs:23-38](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L23-L38)
- [DefaultSiliconBeingFactory.cs:177-181](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L177-L181)

**Section sources**
- [IStorage.cs:16-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L50)
- [ITimeStorage.cs:16-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L128)
- [FileSystemStorage.cs:20-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L20-L120)
- [FileSystemTimeStorage.cs:20-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L20-L665)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)
- [IncompleteDate.cs:16-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L16-L169)
- [Program.cs:56-72](file://src/SiliconLife.Default/Program.cs#L56-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)
- [FileSystemLoggerProvider.cs:23-38](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L23-L38)
- [DefaultSiliconBeingFactory.cs:177-181](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L177-L181)

## Core Components
- FileSystemStorage: Key-value persistence with single-line JSON records per file. Supports read, write, existence checks, and deletion. Sanitizes keys and ensures directory creation.
- FileSystemTimeStorage: Hierarchical time-series storage with per-second granularity. Supports exact timestamp reads/writes, range queries, counts, deletions, and keyword search across nested directories. Uses a reader-writer lock for thread safety.

**Section sources**
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [IStorage.cs:16-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L50)
- [ITimeStorage.cs:16-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L128)

## Architecture Overview
The storage layer integrates with configuration and higher-level systems:
- Program initializes storage instances using configuration-provided directories
- ChatSystem, AuditLogger, and TokenUsageAuditManager depend on time-series storage
- FileSystemLoggerProvider uses time-series storage for logging
- DefaultSiliconBeingFactory creates per-being storage directories and instances

```mermaid
sequenceDiagram
participant Cfg as "DefaultConfigData"
participant Prog as "Program"
participant FS as "FileSystemStorage"
participant FTS as "FileSystemTimeStorage"
participant Chat as "ChatSystem"
participant Audit as "AuditLogger"
participant Token as "TokenUsageAuditManager"
Prog->>Cfg : Load configuration
Prog->>FS : new FileSystemStorage(DataDirectory)
Prog->>FTS : new FileSystemTimeStorage(DataDirectory/chat)
Prog->>Chat : new ChatSystem(FTS)
Prog->>FTS : new FileSystemTimeStorage(DataDirectory/audit)
Prog->>Audit : new AuditLogger(FTS)
Prog->>FTS : new FileSystemTimeStorage(DataDirectory/token-usage)
Prog->>Token : new TokenUsageAuditManager(FTS)
```

**Diagram sources**
- [Program.cs:43-72](file://src/SiliconLife.Default/Program.cs#L43-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)

**Section sources**
- [Program.cs:43-72](file://src/SiliconLife.Default/Program.cs#L43-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)

## Detailed Component Analysis

### FileSystemStorage
- Purpose: General-purpose key-value persistence where each key maps to a single file containing one JSON record
- File naming and directory structure:
  - Keys are sanitized to prevent path traversal; missing extensions are defaulted to .json
  - Files are placed under the configured base directory
- Serialization:
  - Uses System.Text.Json with camelCase naming and null-ignoring
  - Applies FlexibleEnumConverter for robust enum handling
- Operations:
  - Read: returns the first non-empty line deserialized as JSON
  - Write: serializes to a single line and writes the file
  - Exists/Delete: file existence checks and removal

```mermaid
flowchart TD
Start(["Write<T>(key,data)"]) --> GetPath["GetFilePath(key)"]
GetPath --> EnsureDir["Ensure directory exists"]
EnsureDir --> Serialize["Serialize to single-line JSON"]
Serialize --> WriteFile["WriteAllText with newline"]
WriteFile --> End(["Done"])
```

**Diagram sources**
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)

**Section sources**
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)

### FileSystemTimeStorage
- Purpose: Time-series persistence with hierarchical directory layout by year/month/day/hour/minute/second
- Directory structure:
  - Base/key/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json
  - Files contain one or more single-line JSON records
- Concurrency:
  - ReaderWriterLockSlim guards read/write operations
- Operations:
  - Read<T>(key): returns the latest entry by timestamp
  - Write<T>(key, DateTime): writes at UTC timestamp
  - Write<T>(key, IncompleteDate): resolves to start of range and writes
  - Read<T>(key, DateTime): nearest timestamp match
  - Read<T>(key, IncompleteDate): first record in matching directory
  - Exists/Delete variants for exact and range-based operations
  - Query: range-based retrieval across a key or all keys
  - Count: count entries in a range
  - DeleteRange: remove entries in a range and clean empty directories
  - Search: keyword search across content and keywords fields

```mermaid
classDiagram
class FileSystemTimeStorage {
-string _baseDirectory
-ReaderWriterLockSlim _rwLock
+Read<T>(key) T?
+Write<T>(key, DateTime, data) void
+Write<T>(key, IncompleteDate, data) void
+Read<T>(key, DateTime) T?
+Read<T>(key, IncompleteDate) T?
+Exists(key, DateTime) bool
+Exists(key, IncompleteDate) bool
+Delete(key, DateTime) void
+Delete(key, IncompleteDate) void
+Query<T>(key, IncompleteDate?) List<TimeEntry<T>>
+Query<T>(IncompleteDate?) List<TimeEntry<T>>
+Count(key, IncompleteDate) int
+Count(IncompleteDate) int
+DeleteRange(key, IncompleteDate) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
}
class IncompleteDate {
+int Year
+int? Month
+int? Day
+int? Hour
+int? Minute
+int? Second
+Matches(dateTime) bool
+GetRange(refMonth) (Start,End)
}
class FlexibleEnumConverter
FileSystemTimeStorage --> IncompleteDate : "uses"
FileSystemTimeStorage --> FlexibleEnumConverter : "uses"
```

**Diagram sources**
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)

**Section sources**
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ITimeStorage.cs:16-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L128)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)

### Relationship to Configuration Management
- Storage paths are configured via DefaultConfigData.DataDirectory
- Program constructs:
  - FileSystemStorage using DataDirectory
  - FileSystemTimeStorage for chat, audit, and token-usage subdirectories
- Per-being storage:
  - DefaultSiliconBeingFactory creates separate directories and instances for each being

```mermaid
sequenceDiagram
participant Cfg as "DefaultConfigData"
participant Prog as "Program"
participant FS as "FileSystemStorage"
participant FTS as "FileSystemTimeStorage"
Prog->>Cfg : Initialize + LoadConfig()
Prog->>FS : new FileSystemStorage(Cfg.DataDirectory)
Prog->>FTS : new FileSystemTimeStorage(Cfg.DataDirectory/chat)
Prog->>FTS : new FileSystemTimeStorage(Cfg.DataDirectory/audit)
Prog->>FTS : new FileSystemTimeStorage(Cfg.DataDirectory/token-usage)
```

**Diagram sources**
- [Program.cs:43-72](file://src/SiliconLife.Default/Program.cs#L43-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)

**Section sources**
- [Program.cs:43-72](file://src/SiliconLife.Default/Program.cs#L43-L72)
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)
- [DefaultSiliconBeingFactory.cs:177-181](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L177-L181)

## Dependency Analysis
- FileSystemStorage depends on:
  - System.Text.Json for serialization
  - FlexibleEnumConverter for enum support
- FileSystemTimeStorage depends on:
  - ReaderWriterLockSlim for concurrency
  - IncompleteDate for time-range matching
  - FlexibleEnumConverter for enum support
- Program orchestrates storage wiring using configuration
- FileSystemLoggerProvider uses time-series storage for logs

```mermaid
graph LR
IStorage["IStorage.cs"] --> FS["FileSystemStorage.cs"]
ITimeStorage["ITimeStorage.cs"] --> FTS["FileSystemTimeStorage.cs"]
FS --> Conv["FlexibleEnumConverter.cs"]
FTS --> Conv
FTS --> IncDate["IncompleteDate.cs"]
Program["Program.cs"] --> FS
Program --> FTS
LoggerProv["FileSystemLoggerProvider.cs"] --> FTS
```

**Diagram sources**
- [IStorage.cs:16-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L50)
- [ITimeStorage.cs:16-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L128)
- [FileSystemStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L14-L33)
- [FileSystemTimeStorage.cs:14-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L14-L36)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)
- [IncompleteDate.cs:16-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L16-L169)
- [Program.cs:56-72](file://src/SiliconLife.Default/Program.cs#L56-L72)
- [FileSystemLoggerProvider.cs:23-38](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L23-L38)

**Section sources**
- [FileSystemStorage.cs:14-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L14-L33)
- [FileSystemTimeStorage.cs:14-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L14-L36)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)
- [IncompleteDate.cs:16-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L16-L169)
- [Program.cs:56-72](file://src/SiliconLife.Default/Program.cs#L56-L72)
- [FileSystemLoggerProvider.cs:23-38](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L23-L38)

## Performance Considerations
- Directory traversal and file enumeration:
  - Query and search operations traverse directories recursively; large directory trees can impact performance
  - Consider limiting directory depth or using range queries to constrain scans
- Single-line JSON per file:
  - Efficient for append-only writes and last-record reads
  - For high-frequency updates, consider batching or merging strategies
- Concurrency:
  - ReaderWriterLockSlim reduces contention; avoid long-running operations inside locks
- Serialization:
  - FlexibleEnumConverter adds minimal overhead; ensure enums are consistently defined
- Disk I/O:
  - Batch writes where possible
  - Prefer SSD storage for time-series workloads
  - Monitor filesystem fragmentation and inode limits

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- File permissions:
  - Ensure the process has read/write permissions to the configured base directory
  - On Unix-like systems, verify umask and ownership
- Path traversal:
  - Keys are sanitized; avoid injecting path separators; verify base directory is correctly set
- Corrupted or malformed lines:
  - ReadSingleLine skips empty lines; malformed lines in WriteSingleLine are caught and skipped
  - Validate JSON schema and enum values to prevent runtime errors
- Empty directories after deletes:
  - DeleteRange and Delete operations trigger CleanEmptyDirs to remove orphaned directories
- Logging to storage:
  - FileSystemLoggerProvider uses time-series storage; ensure the log directory exists and is writable

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FileSystemTimeStorage.cs:388-429](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L388-L429)
- [FileSystemTimeStorage.cs:567-576](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L567-L576)
- [FileSystemLoggerProvider.cs:23-38](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L23-L38)

## Conclusion
The file system storage implementations provide a straightforward, JSON-based persistence layer suitable for general key-value and time-series data. They integrate cleanly with configuration-driven bootstrapping and offer practical features for production use, including flexible enum serialization, hierarchical organization, and concurrency controls. For large-scale deployments, monitor directory sizes, optimize queries with range filters, and ensure proper disk performance and permissions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Configuration Examples
- Configure storage paths:
  - Set DataDirectory in configuration to control base storage location
  - Use subdirectories for different subsystems (chat, audit, token-usage)
- File permissions:
  - Grant the application account read/write access to the base directory
  - On shared systems, consider restricting access via OS ACLs
- Data serialization:
  - Enums are serialized as strings and deserialized from either strings or numbers
- Compression:
  - The implementations do not include built-in compression; consider external compression tools or filesystem-level compression if needed
- Performance tuning:
  - Keep directory trees shallow for frequent queries
  - Use range queries to limit file enumeration
  - Monitor disk I/O and adjust retention policies

**Section sources**
- [DefaultConfigData.cs:27-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L27-L31)
- [Program.cs:56-72](file://src/SiliconLife.Default/Program.cs#L56-L72)
- [FileSystemTimeStorage.cs:277-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L337)
- [FlexibleEnumConverter.cs:19-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L19-L71)