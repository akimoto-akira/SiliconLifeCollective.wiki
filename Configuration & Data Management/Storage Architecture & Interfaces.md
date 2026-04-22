# Storage Architecture & Interfaces

<cite>
**Referenced Files in This Document**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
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
This document explains the storage architecture and interfaces that power data persistence in the system. It focuses on:
- The IStorage interface contract for generic key-value persistence with automatic JSON serialization.
- The ITimeStorage interface for time-series data handling, including temporal queries, time-based operations, and search.
- Separation of concerns between generic storage and time-series storage.
- Data persistence patterns, storage abstraction benefits, and integration with the broader system.
- Guidance for implementing custom storage backends, handling different data types, and managing storage transactions.
- Performance considerations, data integrity guarantees, and practical integration patterns.

## Project Structure
The storage subsystem is split into:
- Core abstractions in the SiliconLife.Core project (interfaces and shared types).
- Default implementations in the SiliconLife.Default project (file-system-based).
- Integration points across runtime, chat, security, and audit modules.

```mermaid
graph TB
subgraph "Core Abstractions"
IStorage["IStorage.cs"]
ITimeStorage["ITimeStorage.cs"]
IncompleteDate["IncompleteDate.cs"]
end
subgraph "Default Implementations"
FS["FileSystemStorage.cs"]
FTS["FileSystemTimeStorage.cs"]
Conv["FlexibleEnumConverter.cs"]
end
subgraph "Integration"
Builder["CoreHostBuilder.cs"]
Host["CoreHost.cs"]
BC["BroadcastChannel.cs"]
AL["AuditLogger.cs"]
TUM["TokenUsageAuditManager.cs"]
end
IStorage --> FS
ITimeStorage --> FTS
IncompleteDate --> ITimeStorage
IncompleteDate --> FTS
Conv --> FS
Conv --> FTS
Builder --> Host
Host --> BC
Host --> AL
Host --> TUM
BC --> ITimeStorage
AL --> ITimeStorage
TUM --> ITimeStorage
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Core Components
- IStorage: Defines generic key-value operations with automatic JSON serialization/deserialization. Methods include typed read/write, existence checks, and deletion.
- ITimeStorage: Extends IStorage with time-indexed operations. Adds overloads for DateTime and IncompleteDate timestamps, temporal queries, counts, range deletes, and keyword search across time levels.
- IncompleteDate: A compact time-range descriptor supporting partial specification (year required, month/day/hour/minute/second optional) with matching and range computation.
- FileSystemStorage: File-system-backed IStorage implementation. Each key maps to a single JSON file; supports single-line records per file.
- FileSystemTimeStorage: File-system-backed ITimeStorage implementation. Entries are stored under a hierarchical directory structure keyed by year/month/day/hour/minute/second. Supports upsert by Id when present, single-line JSON per record, and ReaderWriterLockSlim concurrency control.
- FlexibleEnumConverter: A System.Text.Json converter factory enabling enums to be serialized as strings and deserialized from either strings or numbers.

Benefits of the abstraction:
- Decoupling of business logic from storage implementation.
- Pluggable backends (e.g., file system, database, cloud storage).
- Consistent JSON serialization/deserialization across implementations.
- Time-aware operations for temporal analytics and auditing.

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)

## Architecture Overview
The storage architecture separates concerns:
- Generic storage (IStorage) handles simple key-value persistence.
- Time-series storage (ITimeStorage) adds temporal semantics and rich querying.
- Integrators inject storage implementations via CoreHostBuilder and consume them through services.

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
+Write<T>(key, timestamp, data) void
+Read<T>(key, timestamp) T?
+Read<T>(key, timestamp) T?
+Exists(key, timestamp) bool
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Delete(key, timestamp) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
}
class FileSystemStorage {
-_baseDirectory string
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
}
class FileSystemTimeStorage {
-_baseDirectory string
-_rwLock ReaderWriterLockSlim
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+Write<T>(key, dt, data) void
+Write<T>(key, idt, data) void
+Read<T>(key, dt) T?
+Read<T>(key, idt) T?
+Exists(key, dt) bool
+Exists(key, idt) bool
+Delete(key, dt) void
+Delete(key, idt) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+Count(key, range) int
+Count(range) int
+DeleteRange(key, range) int
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
}
class IncompleteDate {
+Year int
+Month int?
+Day int?
+Hour int?
+Minute int?
+Second int?
+Matches(dateTime) bool
+GetRange(refMonth) (Start, End)
}
class TimeEntry<T> {
+Key string
+Timestamp DateTime
+Data T
}
ITimeStorage --|> IStorage
FileSystemTimeStorage ..|> ITimeStorage
FileSystemStorage ..|> IStorage
FileSystemTimeStorage --> IncompleteDate : "queries/ranges"
FileSystemTimeStorage --> TimeEntry<T> : "returns"
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [ITimeStorage.cs:110-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L110-L127)

**Section sources**
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Detailed Component Analysis

### IStorage Contract
- Purpose: Provide generic key-value persistence with automatic JSON serialization.
- Key methods:
  - Read<T>(string key): Deserialize stored JSON to type T; return default if missing.
  - Write<T>(string key, T data): Serialize and write data for the given key.
  - Exists(string key): Check presence of a key.
  - Delete(string key): Remove data for the key.
- Implementation requirements:
  - Ensure thread-safe reads/writes when applicable.
  - Maintain single-line JSON records for simplicity in file-based implementations.
  - Support flexible enum serialization via converters.

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)

### ITimeStorage Contract
- Purpose: Extend IStorage with time-indexed semantics and temporal operations.
- Temporal operations:
  - Overloads for DateTime and IncompleteDate timestamps in Write, Read, Exists, Delete.
  - Query<T>(string key, IncompleteDate? range): Retrieve entries within a time range, ordered ascending by timestamp.
  - Query<T>(IncompleteDate? range): Across all keys, ordered ascending by timestamp.
  - Count(...): Count entries matching a time range.
  - DeleteRange(...): Delete entries within a time range, returning count deleted.
  - Search<T>(string key, string keyword, int maxCount): Keyword search across content and keywords fields, ordered by timestamp descending.
- TimeEntry<T>: Encapsulates Key, Timestamp, and Data for query results.
- IncompleteDate: Enables wildcard-like temporal queries by leaving components unspecified.

**Section sources**
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [ITimeStorage.cs:110-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L110-L127)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)

### FileSystemStorage Implementation
- Behavior:
  - Each key maps to a single file; value is a single-line JSON record.
  - Safe path handling: strips path traversal sequences and ensures directory creation.
  - Uses a shared JsonSerializerOptions with camelCase naming, null omission, and FlexibleEnumConverter.
- Concurrency: Not guarded; suitable for single-writer scenarios or external synchronization.
- Integrity: Single-line records simplify atomicity; multi-line support exists elsewhere (time-series).

**Section sources**
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)

### FileSystemTimeStorage Implementation
- Storage layout:
  - Hierarchical directories: {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
  - One record per file; supports upsert by Id when present.
- Concurrency:
  - ReaderWriterLockSlim guards all operations to prevent race conditions during reads/writes.
- Upsert logic:
  - If data has an Id property and file exists, parse existing lines, replace the matching Id, and rewrite the file; otherwise append a new line.
- Time parsing and resolution:
  - Extracts DateTime from path segments; resolves IncompleteDate to concrete DateTime by filling unspecified components with minimum values.
- Search:
  - Reflection-based search across Content and Keywords fields; case-insensitive substring match; returns ordered results with optional limit.
- Cleanup:
  - After deletions, recursively removes empty directories.

```mermaid
flowchart TD
Start(["Write<T>(key, timestamp, data)"]) --> Lock["Enter Write Lock"]
Lock --> Resolve["Resolve timestamp if IncompleteDate"]
Resolve --> BuildPath["Build time path<br/>{key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json"]
BuildPath --> Ensure["Ensure directory exists"]
Ensure --> HasId{"Data has 'Id'?"}
HasId --> |Yes| ReadFile["Read existing lines"]
ReadFile --> Replace{"Replace matching Id?"}
Replace --> |Yes| Rewrite["Rewrite file with replacement"]
Replace --> |No| Append["Append new line"]
HasId --> |No| Append
Append --> Unlock["Exit Write Lock"]
Rewrite --> Unlock
Unlock --> End(["Done"])
```

**Diagram sources**
- [FileSystemTimeStorage.cs:131-165](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L165)
- [FileSystemTimeStorage.cs:388-429](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L388-L429)

**Section sources**
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

### Integration Patterns
- CoreHostBuilder: Exposes SetStorage and SetTimeStorage to inject storage implementations into the system.
- CoreHost: Registers services and exposes Storage/TimeStorage for downstream consumers.
- BroadcastChannel: Uses ITimeStorage to persist chat messages with time indexing and supports read receipts by updating stored entries.
- AuditLogger: Persists permission decisions to ITimeStorage for time-indexed querying.
- TokenUsageAuditManager: Records and queries token usage metrics using ITimeStorage with IncompleteDate ranges.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant BC as "BroadcastChannel"
participant Store as "ITimeStorage"
Client->>Builder : SetTimeStorage(ITimeStorage)
Builder-->>Client : Ok
Client->>Host : Build()
Host->>Host : Register services
Client->>BC : Construct(channelId, ITimeStorage, name)
BC->>Store : Write(storageKey, message.Timestamp, message)
Store-->>BC : Ack
BC-->>Client : Channel ready
```

**Diagram sources**
- [CoreHostBuilder.cs:66-80](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L66-L80)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [BroadcastChannel.cs:49-115](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L49-L115)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

**Section sources**
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Dependency Analysis
- Coupling:
  - Services depend on IStorage/ITimeStorage rather than concrete implementations, reducing coupling.
  - IncompleteDate is a shared value type enabling consistent temporal queries across implementations.
- Cohesion:
  - FileSystemStorage and FileSystemTimeStorage encapsulate file-system concerns separately.
- External dependencies:
  - System.Text.Json for serialization/deserialization.
  - ReaderWriterLockSlim for concurrency control in time storage.
- Potential circular dependencies:
  - None observed; storage interfaces are in Core, implementations in Default, and integrators in Core modules.

```mermaid
graph LR
IStorage --> FileSystemStorage
ITimeStorage --> FileSystemTimeStorage
IncompleteDate --> ITimeStorage
IncompleteDate --> FileSystemTimeStorage
FlexibleEnumConverter --> FileSystemStorage
FlexibleEnumConverter --> FileSystemTimeStorage
CoreHostBuilder --> CoreHost
CoreHost --> BroadcastChannel
CoreHost --> AuditLogger
CoreHost --> TokenUsageAuditManager
BroadcastChannel --> ITimeStorage
AuditLogger --> ITimeStorage
TokenUsageAuditManager --> ITimeStorage
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Performance Considerations
- File system layout:
  - Time-series entries are split across many small files; this reduces contention but increases filesystem overhead.
  - Hierarchical directories improve enumeration performance compared to flat layouts.
- Concurrency:
  - ReaderWriterLockSlim prevents deadlocks and improves throughput for mixed read/write workloads.
- Serialization:
  - Single-line JSON minimizes parsing overhead; flexible enum converter avoids extra conversion steps.
- Querying:
  - Query across all keys enumerates directories recursively; consider narrowing ranges and using key prefixes to reduce scan cost.
  - Search uses reflection and string comparisons; avoid excessive keyword searches on large datasets.
- Upsert:
  - In-place replacement requires scanning existing lines; batch updates or coarser-grained timestamps can reduce frequency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Serialization errors:
  - Ensure data types are serializable; enums are supported via FlexibleEnumConverter.
  - Verify JSON formatting and encoding options.
- Path safety:
  - FileSystemStorage sanitizes keys; avoid path traversal sequences and ensure base directory is writable.
- Time parsing failures:
  - Verify file paths match expected structure {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
  - Confirm IncompleteDate values are within valid ranges.
- Concurrency issues:
  - Time storage uses ReaderWriterLockSlim internally; avoid manual concurrent writes to the same path.
- Search not finding content:
  - Ensure target types expose Content and Keywords properties; search is case-insensitive substring match.

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FileSystemTimeStorage.cs:521-540](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L521-L540)
- [FileSystemTimeStorage.cs:614-642](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L614-L642)
- [FlexibleEnumConverter.cs:25-71](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L71)

## Conclusion
The storage architecture cleanly separates generic key-value persistence from time-series operations, enabling flexible backends and robust temporal analytics. The abstractions and default implementations provide strong foundations for building scalable, maintainable persistence layers. Integrations across chat, security, and audit modules demonstrate practical usage patterns and highlight the value of time-indexed storage for observability and compliance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing a Custom Storage Backend
Steps to implement a custom IStorage or ITimeStorage:
- Define a class implementing IStorage or ITimeStorage.
- Choose a persistence medium (e.g., database, cloud storage).
- Implement serialization/deserialization using System.Text.Json with compatible options.
- Handle concurrency appropriately (e.g., locks, transactions).
- Support IncompleteDate semantics for time-series implementations.
- Register the implementation via CoreHostBuilder.SetStorage/SetTimeStorage.

Guidance highlights:
- Maintain single-line JSON records for simplicity (as in FileSystemStorage).
- For time-series, organize entries by hierarchical time paths (as in FileSystemTimeStorage).
- Provide upsert semantics when possible (as demonstrated by Id-based replacement).
- Ensure thread safety for concurrent access.

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [CoreHostBuilder.cs:66-80](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L66-L80)