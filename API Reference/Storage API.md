# Storage API

<cite>
**Referenced Files in This Document**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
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
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive API documentation for the Storage Management endpoints. It focuses on:
- GET /api/storage: reading key-value pairs with automatic JSON deserialization
- POST /api/storage: writing values with key management
- GET /api/storage/time: time-series queries with start/end timestamps and key prefixes

It also covers key naming conventions, value serialization formats, storage backends, security considerations, access control, limits, cleanup policies, backups, and practical integration patterns for configuration data, project metadata, and temporal data.

## Project Structure
The storage subsystem is implemented as a layered architecture:
- Core abstractions define storage contracts for key-value and time-indexed storage
- Default implementations provide file-system-backed storage
- Web layer exposes HTTP endpoints via a router and controllers
- Application bootstrapping wires storage instances into services

```mermaid
graph TB
subgraph "Core"
IStorage["IStorage<br/>Key-value contract"]
ITimeStorage["ITimeStorage<br/>Time-indexed contract"]
end
subgraph "Default Implementation"
FS["FileSystemStorage<br/>Single JSON line per key"]
FTS["FileSystemTimeStorage<br/>Hierarchical time-path per record"]
end
subgraph "Web Layer"
Router["Router<br/>Route mapping"]
Controller["Controller<br/>HTTP helpers"]
end
subgraph "App Bootstrap"
Program["Program<br/>Initialize storage and services"]
Config["DefaultConfigData<br/>DataDirectory"]
end
IStorage --> FS
ITimeStorage --> FTS
Router --> Controller
Program --> FS
Program --> FTS
Program --> Config
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [DefaultConfigData.cs:22-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L31)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [DefaultConfigData.cs:22-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L31)

## Core Components
- IStorage: Defines Read/Write/Exists/Delete for key-value storage with automatic JSON serialization/deserialization.
- ITimeStorage: Extends IStorage with time-indexed operations, including exact timestamp reads/deletes, range queries, counts, and keyword search.
- FileSystemStorage: File-system-backed key-value storage; each key maps to a single JSON line in a file.
- FileSystemTimeStorage: File-system-backed time-indexed storage; organizes records by hierarchical time paths and supports multi-record per timestamp with upsert logic.

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

## Architecture Overview
The storage API is exposed through the web router and controller base. The application initializes storage instances during startup and injects them into services.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "Controller"
participant Store as "IStorage/ITimeStorage"
Client->>Router : HTTP request
Router->>Ctrl : Match route and instantiate controller
Ctrl->>Store : Read/Write/Query operations
Store-->>Ctrl : Serialized data or query results
Ctrl-->>Client : JSON response
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)
- [ITimeStorage.cs:70-104](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L70-L104)

**Section sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)

## Detailed Component Analysis

### Storage Endpoints

#### GET /api/storage
- Purpose: Read a value by key with automatic JSON deserialization.
- Behavior:
  - Deserialize stored JSON into type T.
  - Return default(T) if key does not exist.
- Serialization:
  - Uses camelCase property naming and omits nulls.
  - Supports enums via FlexibleEnumConverter.
- Path traversal safety:
  - Keys are sanitized to prevent directory traversal; missing extensions imply .json.

Example usage patterns:
- Configuration data: store structured settings under keys like "app/settings".
- Project metadata: store project descriptors under keys like "projects/{projectId}".
- Temporal data: read latest entry for a logical key using time storage.

**Section sources**
- [IStorage.cs:27-27](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L27)
- [FileSystemStorage.cs:53-68](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L68)
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)

#### POST /api/storage
- Purpose: Write a value by key with automatic JSON serialization.
- Behavior:
  - Serialize value as a single-line JSON.
  - Overwrite existing content.
- Path traversal safety:
  - Sanitized key with .json extension appended if absent.
- Notes:
  - For time-indexed writes, see POST /api/storage/time.

Example usage patterns:
- Configuration data: update settings atomically.
- Project metadata: persist project updates.
- Temporal data: write new records with timestamps.

**Section sources**
- [IStorage.cs:35-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L35-L35)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)

#### GET /api/storage/time
- Purpose: Time-series queries with start/end timestamps and key prefixes.
- Parameters:
  - key: logical key prefix to match.
  - range: time range with unspecified components as wildcards; null means all entries.
- Behavior:
  - Query entries matching the key prefix and time range.
  - Results ordered by timestamp ascending.
  - Supports keyword search across content and keywords fields.
- Path structure:
  - Records stored under {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
  - Multi-record per timestamp supported; last-write-wins semantics per line.

Example usage patterns:
- Configuration data: historical settings snapshots.
- Project metadata: change logs keyed by project id.
- Temporal data: chat logs, audit trails, token usage trends.

**Section sources**
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)
- [ITimeStorage.cs:104-104](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L104-L104)
- [FileSystemTimeStorage.cs:277-302](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L302)
- [FileSystemTimeStorage.cs:308-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L308-L337)
- [FileSystemTimeStorage.cs:583-663](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L583-L663)

### API Workflows

#### GET /api/storage Workflow
```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "Controller"
participant Store as "FileSystemStorage"
Client->>Router : GET /api/storage?key=...
Router->>Ctrl : Match route
Ctrl->>Store : Read<T>(key)
Store-->>Ctrl : T?
Ctrl-->>Client : JSON{T?}
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [FileSystemStorage.cs:53-68](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L68)

#### POST /api/storage Workflow
```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "Controller"
participant Store as "FileSystemStorage"
Client->>Router : POST /api/storage
Router->>Ctrl : Match route
Ctrl->>Ctrl : GetJsonBody<T>()
Ctrl->>Store : Write<T>(key, data)
Store-->>Ctrl : void
Ctrl-->>Client : JSON{status : "ok"}
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:94-109](file://src/SiliconLife.Default/Web/Controller.cs#L94-L109)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)

#### GET /api/storage/time Workflow
```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "Controller"
participant TStore as "FileSystemTimeStorage"
Client->>Router : GET /api/storage/time?key=...&range=...
Router->>Ctrl : Match route
Ctrl->>TStore : Query<T>(key, range)
TStore-->>Ctrl : List<TimeEntry<T>>
Ctrl-->>Client : JSON{entries : [...]}
Client->>Router : GET /api/storage/time?range=...
Router->>Ctrl : Match route
Ctrl->>TStore : Query<T>(range)
TStore-->>Ctrl : List<TimeEntry<T>>
Ctrl-->>Client : JSON{entries : [...]}
Client->>Router : GET /api/storage/time?key=...&keyword=...
Router->>Ctrl : Match route
Ctrl->>TStore : Search<T>(key, keyword, maxCount)
TStore-->>Ctrl : List<TimeEntry<T>>
Ctrl-->>Client : JSON{entries : [...]}
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [FileSystemTimeStorage.cs:277-302](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L302)
- [FileSystemTimeStorage.cs:308-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L308-L337)
- [FileSystemTimeStorage.cs:583-663](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L583-L663)

### Data Models and Serialization

```mermaid
classDiagram
class IStorage {
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
}
class ITimeStorage {
+Write<T>(key, DateTime, data) void
+Write<T>(key, IncompleteDate, data) void
+Read<T>(key, DateTime) T?
+Read<T>(key, IncompleteDate) T?
+Exists(key, DateTime) bool
+Exists(key, IncompleteDate) bool
+Delete(key, DateTime) void
+Delete(key, IncompleteDate) void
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
+Read<T>(key) T?
+Write<T>(key, data) void
+Write<T>(key, DateTime, data) void
+Write<T>(key, IncompleteDate, data) void
+Query<T>(key, range) List<TimeEntry<T>>
+Query<T>(range) List<TimeEntry<T>>
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
}
class TimeEntry_T_ {
+string Key
+DateTime Timestamp
+T Data
}
ITimeStorage --|> IStorage
FileSystemTimeStorage ..|> ITimeStorage
FileSystemStorage ..|> IStorage
FileSystemTimeStorage --> TimeEntry_T_
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ITimeStorage.cs:110-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L110-L127)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ITimeStorage.cs:110-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L110-L127)

### Storage Backends and Path Layout

- FileSystemStorage
  - Each key maps to a single file; value is a single-line JSON record.
  - Sanitized key path with .json extension if none provided.
- FileSystemTimeStorage
  - Records stored under hierarchical time paths: {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
  - Supports multiple records per timestamp file; last-write-wins per line.
  - Keyword search scans Content and Keywords fields.

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FileSystemTimeStorage.cs:476-486](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L476-L486)
- [FileSystemTimeStorage.cs:583-663](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L583-L663)

### Key Naming Conventions
- Avoid path traversal sequences; keys are sanitized.
- Keys without an extension implicitly receive .json.
- Logical keys can encode hierarchy (e.g., "projects/abc/settings").

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [FileSystemTimeStorage.cs:470-474](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L470-L474)

### Value Serialization Formats
- CamelCase property naming.
- Nulls omitted by default.
- Enum support via FlexibleEnumConverter.
- Single-line JSON for FileSystemStorage; multi-line support for time series via upsert logic.

**Section sources**
- [FileSystemStorage.cs:27-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L27-L33)
- [FileSystemTimeStorage.cs:31-36](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L31-L36)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)

### Integration Patterns

- Configuration data
  - Use IStorage for simple key-value settings.
  - Example: store "app/settings" and "ui/theme".
- Project metadata
  - Use ITimeStorage with key prefixes like "projects/{id}".
  - Example: store project snapshots and change logs.
- Temporal data
  - Use ITimeStorage for time-series logs, audits, and metrics.
  - Example: chat messages, token usage, audit events.

**Section sources**
- [Memory.cs:142-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L142-L147)
- [Program.cs:57-72](file://src/SiliconLife.Default/Program.cs#L57-L72)

## Dependency Analysis

```mermaid
graph LR
Program["Program.cs"] --> FS["FileSystemStorage"]
Program --> FTS["FileSystemTimeStorage"]
Program --> Config["DefaultConfigData"]
Router["Router.cs"] --> Controller["Controller.cs"]
FTS --> ITimeStorage["ITimeStorage.cs"]
FS --> IStorage["IStorage.cs"]
```

**Diagram sources**
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

**Section sources**
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

## Performance Considerations
- File system I/O:
  - Single-line JSON minimizes parsing overhead.
  - Hierarchical time paths enable efficient enumeration within ranges.
- Concurrency:
  - FileSystemTimeStorage uses ReaderWriterLockSlim for thread-safe operations.
- Query efficiency:
  - Range queries traverse only matching time directories.
  - Keyword search scans files and uses reflection to access Content and Keywords fields.
- Upsert behavior:
  - Last-write-wins per line; multi-record per timestamp supported.

**Section sources**
- [FileSystemStorage.cs:27-33](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L27-L33)
- [FileSystemTimeStorage.cs:29-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L29-L43)
- [FileSystemTimeStorage.cs:583-663](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L583-L663)

## Troubleshooting Guide
- 404 Not Found:
  - No matching route registered; verify endpoint path and HTTP method.
- 500 Internal Server Error:
  - Exceptions caught by Router; check server logs for details.
- Malformed JSON:
  - Ensure values conform to JSON; enum values handled by FlexibleEnumConverter.
- Path traversal attempts:
  - Keys sanitized; avoid using ../ in keys.
- Empty or missing keys:
  - Read returns default(T); verify key existence with Exists.

**Section sources**
- [Router.cs:255-273](file://src/SiliconLife.Default/Web/Router.cs#L255-L273)
- [Controller.cs:94-109](file://src/SiliconLife.Default/Web/Controller.cs#L94-L109)
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)

## Conclusion
The Storage API provides robust key-value and time-indexed persistence backed by file-system storage. It supports automatic JSON serialization/deserialization, safe key handling, and efficient time-range queries. The documented endpoints and patterns enable reliable configuration, project metadata, and temporal data management across the application.

## Appendices

### API Definitions

- GET /api/storage
  - Query parameters:
    - key: string, required
  - Response:
    - JSON serialized value of type T
- POST /api/storage
  - Body:
    - JSON serialized value of type T
  - Response:
    - JSON { status: "ok" }
- GET /api/storage/time
  - Query parameters:
    - key: string, optional (logical key prefix)
    - range: string, optional (time range wildcard)
    - keyword: string, optional (search term)
    - maxCount: number, optional (limit results)
  - Response:
    - JSON { entries: [ { key, timestamp, data }, ... ] }

**Section sources**
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)
- [ITimeStorage.cs:67-104](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L104)
- [Controller.cs:88-109](file://src/SiliconLife.Default/Web/Controller.cs#L88-L109)

### Security and Access Control
- Path traversal protection:
  - Keys sanitized; directory traversal sequences removed.
- Data directory:
  - Base directory configurable via DefaultConfigData.DataDirectory.
- Access control:
  - ACL managed by GlobalACL using IStorage for access policies.
- Encryption at rest:
  - No built-in encryption in the storage layer; consider filesystem-level encryption or application-level encryption before serialization.

**Section sources**
- [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
- [DefaultConfigData.cs:29-31](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L29-L31)
- [Program.cs:74-74](file://src/SiliconLife.Default/Program.cs#L74-L74)

### Limits, Cleanup, and Backups
- Limits:
  - No explicit storage quotas; constrained by disk capacity.
- Cleanup:
  - DeleteRange removes entries within a time range and prunes empty directories.
  - Delete removes all records for a key and cleans empty directories.
- Backups:
  - Backups not implemented in code; recommended to snapshot DataDirectory externally.

**Section sources**
- [ITimeStorage.cs:94-94](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L94-L94)
- [ITimeStorage.cs:57-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L57-L57)
- [FileSystemTimeStorage.cs:349-378](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L349-L378)
- [FileSystemTimeStorage.cs:110-123](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L110-L123)
- [FileSystemTimeStorage.cs:567-576](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L567-L576)