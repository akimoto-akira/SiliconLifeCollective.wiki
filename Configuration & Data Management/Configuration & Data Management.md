# Configuration & Data Management

<cite>
**Referenced Files in This Document**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigView.cs](file://src/SiliconLife.Default/Web/Views/ConfigView.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)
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
This document explains the configuration management and data storage subsystems. It focuses on:
- Centralized configuration via the Config singleton and the ConfigDataBase abstraction
- Default configuration implementation and polymorphic deserialization
- Storage interfaces and file-based implementations for key-value and time-series data
- Configuration schemas, runtime updates, environment-specific settings, and persistence strategies
- Practical examples for custom configurations, storage backends, configuration hierarchies, and data migrations
- Validation, security, backups, and performance optimization for large-scale deployments

## Project Structure
The configuration and storage systems span two assemblies:
- SiliconLife.Core: Interfaces, abstractions, converters, and shared types
- SiliconLife.Default: Concrete defaults for configuration and storage, plus web and tool integrations

```mermaid
graph TB
subgraph "SiliconLife.Core"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CDConv["ConfigDataBaseConverter.cs"]
CGrp["ConfigGroupAttribute.cs"]
CIgn["ConfigIgnoreAttribute.cs"]
GConv["GuidConverter.cs"]
DInfoConv["DirectoryInfoConverter.cs"]
IST["IStorage.cs"]
ITS["ITimeStorage.cs"]
IDT["IncompleteDate.cs"]
end
subgraph "SiliconLife.Default"
DCfg["DefaultConfigData.cs"]
FSS["FileSystemStorage.cs"]
FTS["FileSystemTimeStorage.cs"]
FEC["FlexibleEnumConverter.cs"]
CCtrl["ConfigController.cs"]
CVM["ConfigViewModel.cs"]
CV["ConfigView.cs"]
CT["ConfigTool.cs"]
end
CFG --> CDB
CDB --> CDConv
CDB --> GConv
CDB --> DInfoConv
DCfg --> CDB
IST --> FSS
ITS --> FTS
ITS --> IDT
FTS --> FEC
CCtrl --> CFG
CCtrl --> CVM
CV --> CVM
CT --> CFG
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigView.cs](file://src/SiliconLife.Default/Web/Views/ConfigView.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)

**Section sources**
- [Config.cs:1-115](file://src/SiliconLife.Core/Config/Config.cs#L1-L115)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [DefaultConfigData.cs:1-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L194)
- [IStorage.cs:1-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L50)
- [ITimeStorage.cs:1-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L128)
- [FileSystemStorage.cs:1-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L120)
- [FileSystemTimeStorage.cs:1-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L1-L665)
- [IncompleteDate.cs:1-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L169)

## Core Components
- Centralized Config: Singleton wrapper around ConfigDataBase with JSON serialization options and logging. It delegates load/save/reload to the underlying data.
- ConfigDataBase: Abstract base defining typed configuration properties, reserved identifiers, and contract methods for persistence.
- DefaultConfigData: Concrete implementation with defaults, file discovery logic, and JSON conversion for complex types.
- Polymorphic Config Deserialization: Converter and registration mechanism to support multiple ConfigDataBase derivatives.
- Storage Abstractions:
  - IStorage: Key-value persistence with JSON serialization.
  - ITimeStorage: Extends IStorage with time indexing, range queries, counts, deletions, and keyword search.
- File-Based Implementations:
  - FileSystemStorage: One record per file, single-line JSON, path-safe key normalization.
  - FileSystemTimeStorage: Hierarchical directory layout by year/month/day/hour/minute/second, single-line JSON per record, ReaderWriterLockSlim concurrency, optional upsert by Id, and keyword search.
- Shared Types:
  - IncompleteDate: Represents time ranges with nullable components for flexible matching and range computation.
  - FlexibleEnumConverter: String/number enum compatibility for JSON.
  - GuidConverter and DirectoryInfoConverter: Robust JSON conversions for cross-platform paths and identifiers.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)

## Architecture Overview
The configuration system centers on a singleton Config that holds a ConfigDataBase instance. DefaultConfigData persists to a config.json discovered from base or current directory. Polymorphic deserialization allows future config types to be registered and loaded seamlessly. Storage interfaces enable pluggable persistence backends, with file-based implementations for both key-value and time-series data.

```mermaid
classDiagram
class Config {
+Instance
+Data
+Initialize(data)
+GetConfigPath()
+LoadConfig()
+SaveConfig()
+Reload()
}
class ConfigDataBase {
<<abstract>>
+ConfigType
+DataDirectory
+CuratorGuid
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+UserGuid
+BroadcastChannelGuid
+UserNickname
+AIClientType
+AIConfig
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class DefaultConfigData {
+WebPort
+AllowIntranet
+WebSkin
+LoadConfig()
+SaveConfig()
}
class ConfigDataBaseConverter {
+RegisterConfigType(configType, type)
+Read(...)
+Write(...)
}
class IStorage {
<<interface>>
+Read<T>(key)
+Write<T>(key, data)
+Exists(key)
+Delete(key)
}
class ITimeStorage {
<<interface>>
+Write<T>(key, timestamp, data)
+Write<T>(key, timestamp, data)
+Read<T>(key, timestamp)
+Read<T>(key, timestamp)
+Exists(key, timestamp)
+Exists(key, timestamp)
+Delete(key, timestamp)
+Delete(key, timestamp)
+Query<T>(key, range)
+Query<T>(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search<T>(key, keyword, maxCount)
}
class FileSystemStorage {
-_baseDirectory
+Read<T>(key)
+Write<T>(key, data)
+Exists(key)
+Delete(key)
}
class FileSystemTimeStorage {
-_baseDirectory
-_rwLock
+Read<T>(key)
+Write<T>(key, data)
+Write<T>(key, timestamp, data)
+Read<T>(key, timestamp)
+Query<T>(key, range)
+Query<T>(range)
+Count(key, range)
+Count(range)
+DeleteRange(key, range)
+Search<T>(key, keyword, maxCount)
}
class IncompleteDate {
+Year
+Month
+Day
+Hour
+Minute
+Second
+Matches(dateTime)
+GetRange(refMonth)
}
Config --> ConfigDataBase : "holds"
DefaultConfigData --|> ConfigDataBase
ConfigDataBase --> ConfigDataBaseConverter : "serialized/deserialized"
IStorage <|.. FileSystemStorage
ITimeStorage <|.. FileSystemTimeStorage
FileSystemTimeStorage --> IncompleteDate : "queries"
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)

## Detailed Component Analysis

### Centralized Config System
- Purpose: Provide a single entry point for configuration lifecycle and access.
- Responsibilities:
  - Initialize with a ConfigDataBase instance
  - Load, save, and reload configuration
  - Delegate file path resolution to the data provider
  - Configure JSON serialization options and logging
- Usage pattern:
  - Initialize once at startup with a ConfigDataBase implementation
  - Use Data to access strongly-typed settings
  - Call LoadConfig/SaveConfig/Reload as needed

```mermaid
sequenceDiagram
participant App as "Application"
participant C as "Config"
participant D as "ConfigDataBase"
App->>C : Initialize(data)
App->>C : LoadConfig()
C->>D : GetConfigPath()
C->>D : LoadConfig()
App->>C : SaveConfig()
C->>D : SaveConfig()
App->>C : Reload()
C->>D : LoadConfig()
```

**Diagram sources**
- [Config.cs:42-113](file://src/SiliconLife.Core/Config/Config.cs#L42-L113)
- [ConfigDataBase.cs:107-117](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L107-L117)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

### ConfigDataBase Architecture and DefaultConfigData
- ConfigDataBase defines:
  - Polymorphic discriminator ConfigType
  - Basic settings (DataDirectory, Language)
  - Runtime controls (TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinimumLogLevel)
  - Reserved identifiers (UserGuid, BroadcastChannelGuid)
  - User and AI settings (UserNickname, AIClientType, AIConfig)
  - Contract methods for persistence
- DefaultConfigData provides:
  - Defaults for all properties
  - Automatic config.json discovery
  - JSON converters for Guid, DirectoryInfo, and ConfigDataBase polymorphism
  - Overridable properties for web settings

```mermaid
classDiagram
class ConfigDataBase {
<<abstract>>
+ConfigType
+DataDirectory
+CuratorGuid
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+UserGuid
+BroadcastChannelGuid
+UserNickname
+AIClientType
+AIConfig
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class DefaultConfigData {
+WebPort
+AllowIntranet
+WebSkin
+LoadConfig()
+SaveConfig()
}
DefaultConfigData --|> ConfigDataBase
```

**Diagram sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)

**Section sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)

### Polymorphic Configuration Deserialization
- ConfigDataBaseConverter enables loading different ConfigDataBase implementations by a discriminator field.
- Registration is required before deserialization.
- Ensures backward compatibility and extensibility.

```mermaid
flowchart TD
Start(["Deserialize Config"]) --> ReadDisc["Read 'configType'"]
ReadDisc --> Known{"Known Type?"}
Known --> |No| Error["Throw JsonException"]
Known --> |Yes| Resolve["Resolve Target Type"]
Resolve --> Deserialize["Deserialize Payload"]
Deserialize --> End(["Return Config Instance"])
Error --> End
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:48-66](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L66)

**Section sources**
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)

### IStorage and FileSystemStorage
- IStorage: Generic key-value storage with JSON serialization, existence checks, and deletion.
- FileSystemStorage:
  - One record per file (single-line JSON)
  - Safe key normalization and directory creation
  - Path traversal prevention
  - Uses FlexibleEnumConverter for enums

```mermaid
sequenceDiagram
participant Client as "Client"
participant FS as "FileSystemStorage"
participant OS as "File System"
Client->>FS : Write(key, data)
FS->>FS : Normalize key, ensure directory
FS->>OS : WriteAllText(file, line)
Client->>FS : Read<T>(key)
FS->>OS : ReadAllLines(file)
OS-->>FS : Lines
FS-->>Client : Deserialized T or default
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)

### ITimeStorage and FileSystemTimeStorage
- ITimeStorage extends IStorage with:
  - Timestamped writes/read/existence/deletion
  - Range queries via IncompleteDate
  - Counts and bulk deletions
  - Keyword search across content and keywords
- FileSystemTimeStorage:
  - Hierarchical path layout by year/month/day/hour/minute/second
  - Single-line JSON per record
  - ReaderWriterLockSlim for concurrency
  - Optional upsert by Id when present
  - Keyword search via reflection on Content and Keywords fields

```mermaid
sequenceDiagram
participant Client as "Client"
participant FTS as "FileSystemTimeStorage"
participant FS as "File System"
Client->>FTS : Write(key, timestamp, data)
FTS->>FTS : Build path yyyy/MM/dd/HH/mm/ss.json
FTS->>FS : WriteAllText(file, line)
Client->>FTS : Query<T>(key, range)
FTS->>FS : Enumerate *.json under key
FS-->>FTS : Matching files
FTS-->>Client : Sorted TimeEntry<T> list
```

**Diagram sources**
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)

**Section sources**
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)

### Configuration Attributes and Schemas
- ConfigGroupAttribute: Groups properties for UI presentation and ordering.
- ConfigIgnoreAttribute: Hides properties from UI with optional reason.
- These attributes decorate ConfigDataBase properties to drive schema generation and UI rendering.

**Section sources**
- [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
- [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
- [ConfigDataBase.cs:24-101](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L24-L101)

### Web Integration and Tools
- ConfigController: Exposes configuration endpoints for the web UI.
- ConfigViewModel and ConfigView: Bind configuration data to views.
- ConfigTool: Provides administrative operations for configuration.

**Section sources**
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigView.cs](file://src/SiliconLife.Default/Web/Views/ConfigView.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)

## Dependency Analysis
- Config depends on ConfigDataBase and JSON options.
- DefaultConfigData depends on converters for Guid, DirectoryInfo, and ConfigDataBase polymorphism.
- FileSystemStorage and FileSystemTimeStorage depend on FlexibleEnumConverter and IncompleteDate semantics.
- Web stack depends on ConfigController, ConfigViewModel, and ConfigView.

```mermaid
graph LR
Config["Config.cs"] --> CDBase["ConfigDataBase.cs"]
CDBase --> Conv["ConfigDataBaseConverter.cs"]
CDBase --> GConv["GuidConverter.cs"]
CDBase --> DConv["DirectoryInfoConverter.cs"]
DefCfg["DefaultConfigData.cs"] --> CDBase
FStore["FileSystemStorage.cs"] --> FEnum["FlexibleEnumConverter.cs"]
FTStore["FileSystemTimeStorage.cs"] --> FEnum
FTStore --> Incomp["IncompleteDate.cs"]
WebCtrl["ConfigController.cs"] --> Config
WebCtrl --> CVM["ConfigViewModel.cs"]
View["ConfigView.cs"] --> CVM
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [IncompleteDate.cs:27-168](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L168)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigView.cs](file://src/SiliconLife.Default/Web/Views/ConfigView.cs)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

## Performance Considerations
- File-based storage:
  - FileSystemStorage: Single-line JSON per file; minimal overhead but many small files.
  - FileSystemTimeStorage: Hierarchical directory structure scales to millions of records; ReaderWriterLockSlim reduces contention.
- Serialization:
  - Disable indentation and minimize converters for production throughput.
  - Prefer stable JSON property naming policies.
- Time queries:
  - Use IncompleteDate to constrain searches to reduce directory scans.
  - Limit search results with maxCount to avoid scanning entire trees.
- Concurrency:
  - FileSystemTimeStorage uses ReaderWriterLockSlim; batch operations to reduce lock contention.
- Enum handling:
  - FlexibleEnumConverter adds parsing overhead; ensure it is only used where needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Configuration load failures:
  - Verify config.json location and permissions.
  - Check JSON validity and presence of required fields.
  - Ensure ConfigType matches a registered type.
- Storage errors:
  - FileSystemStorage: Confirm base directory exists and is writable; sanitize keys to prevent path traversal.
  - FileSystemTimeStorage: Validate timestamps and hierarchical paths; ensure seconds-based filenames are correct.
- Search issues:
  - Ensure target types expose Content and Keywords properties for keyword search.
- Logging:
  - Config logs load/save events; inspect logs for exceptions.

**Section sources**
- [Config.cs:75-104](file://src/SiliconLife.Core/Config/Config.cs#L75-L104)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [FileSystemStorage.cs:53-103](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L103)
- [FileSystemTimeStorage.cs:583-663](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L583-L663)

## Conclusion
The configuration and storage subsystems provide a robust, extensible foundation:
- Centralized configuration with polymorphic deserialization and strong typing
- File-based persistence with clear separation of concerns
- Rich time-series capabilities for analytics and auditing
- Web and tool integrations for operational control
Adopt the provided patterns for custom configurations, storage backends, and data migrations while following the performance and security recommendations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Define a custom configuration:
  - Derive from ConfigDataBase and implement contract members
  - Add ConfigGroup and ConfigIgnore attributes for UI exposure
  - Provide defaults and implement GetConfigPath, LoadConfig, SaveConfig
  - Register the ConfigType discriminator via ConfigDataBaseConverter.RegisterConfigType

  **Section sources**
  - [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
  - [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
  - [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
  - [ConfigDataBaseConverter.cs:35-38](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L35-L38)

- Implement a storage backend:
  - For key-value: implement IStorage and handle JSON serialization/deserialization
  - For time-series: implement ITimeStorage and manage hierarchical paths and timestamped records
  - Ensure thread safety and efficient file operations

  **Section sources**
  - [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
  - [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
  - [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
  - [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

- Manage configuration hierarchies:
  - Use ConfigGroupAttribute to organize settings
  - Use ConfigIgnoreAttribute to hide internal fields
  - Persist environment-specific overrides by merging or replacing fields in LoadConfig

  **Section sources**
  - [ConfigGroupAttribute.cs:19-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L19-L50)
  - [ConfigIgnoreAttribute.cs:19-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L19-L40)
  - [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)

- Handle data migrations:
  - Introduce a new ConfigType discriminator
  - Register the new type with ConfigDataBaseConverter.RegisterConfigType
  - In LoadConfig, detect old schema and migrate fields to new structure
  - Save with the new ConfigType to finalize migration

  **Section sources**
  - [ConfigDataBaseConverter.cs:35-38](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L35-L38)
  - [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)

- Configuration validation and security:
  - Validate required fields and ranges in LoadConfig
  - Sanitize keys and paths in storage implementations
  - Restrict filesystem permissions and avoid exposing sensitive paths
  - Use secure defaults for ports and access controls

  **Section sources**
  - [FileSystemStorage.cs:109-118](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L109-L118)
  - [FileSystemTimeStorage.cs:470-486](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L470-L486)

- Backup strategies:
  - For FileSystemStorage/FileSystemTimeStorage, back up the base directories regularly
  - For time-series, consider snapshotting by date ranges using DeleteRange and Query
  - Automate backups with retention policies

  **Section sources**
  - [FileSystemStorage.cs:38-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L38-L47)
  - [FileSystemTimeStorage.cs:38-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L38-L43)
  - [ITimeStorage.cs:94-94](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L94-L94)

- Large-scale deployment tips:
  - Prefer SSD-backed storage for FileSystemTimeStorage
  - Batch writes and queries; avoid excessive small files
  - Tune IncompleteDate ranges to minimize directory traversal
  - Monitor disk usage and implement cleanup policies

  **Section sources**
  - [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)
  - [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)