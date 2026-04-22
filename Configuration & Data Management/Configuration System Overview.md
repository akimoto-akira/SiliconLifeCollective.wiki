# Configuration System Overview

<cite>
**Referenced Files in This Document**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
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
This document explains the central configuration management system used by the SiliconLifeCollective platform. It focuses on the singleton pattern implementation of the Config facade, the abstract ConfigDataBase architecture, and the JSON serialization pipeline with custom converters. It also documents the configuration lifecycle (initialization, loading, saving, and reloading), practical usage patterns, error handling, thread-safety considerations, and integration with the broader system.

## Project Structure
The configuration system spans two assemblies:
- SiliconLife.Core: Defines the core abstractions and the Config facade, plus JSON converters and attributes used across the platform.
- SiliconLife.Default: Provides a default configuration implementation and bootstrapping logic.

```mermaid
graph TB
subgraph "SiliconLife.Core"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CDC["ConfigDataBaseConverter.cs"]
GUC["GuidConverter.cs"]
DIC["DirectoryInfoConverter.cs"]
SL["ServiceLocator.cs"]
end
subgraph "SiliconLife.Default"
DCD["DefaultConfigData.cs"]
PRG["Program.cs"]
IC["InitController.cs"]
end
CFG --> CDB
CFG --> GUC
CFG --> CDC
DCD --> CDB
PRG --> DCD
PRG --> CFG
IC --> CFG
SL --> CFG
```

**Diagram sources**
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)
- [ConfigDataBaseConverter.cs:19-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L78)
- [GuidConverter.cs:19-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L70)
- [DirectoryInfoConverter.cs:19-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L52)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)
- [InitController.cs:19-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L32)

**Section sources**
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)

## Core Components
- Config (singleton facade): Exposes a single entry point for configuration operations, holds a ConfigDataBase instance, and delegates file I/O to it. It configures JSON serialization options and logs lifecycle events.
- ConfigDataBase (abstract base): Defines the contract for configuration data, including typed properties, metadata attributes, and methods for loading/saving and path resolution.
- DefaultConfigData (concrete implementation): Implements ConfigDataBase with defaults and file I/O logic, including path discovery and JSON serialization with custom converters.
- ConfigDataBaseConverter (polymorphic converter): Enables deserializing to the correct ConfigDataBase subtype using a discriminator field.
- GuidConverter and DirectoryInfoConverter: Provide robust JSON conversion for GUIDs and directory paths.
- Program and ServiceLocator: Bootstrapping and service registration that initialize configuration and expose it to the rest of the system.

**Section sources**
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)
- [ConfigDataBaseConverter.cs:19-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L78)
- [GuidConverter.cs:19-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L70)
- [DirectoryInfoConverter.cs:19-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L52)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)

## Architecture Overview
The configuration system follows a facade pattern: Config acts as the front door to configuration operations, delegating persistence to ConfigDataBase. Polymorphic deserialization is supported via ConfigDataBaseConverter, which requires registration of concrete types. JSON serialization uses custom converters for types like GUID and DirectoryInfo, and the Config facade registers these converters globally.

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
+UserNickname
+AIClientType
+AIConfig
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class DefaultConfigData {
+ConfigType
+DataDirectory
+CuratorGuid
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+UserNickname
+AIClientType
+AIConfig
+WebPort
+AllowIntranet
+WebSkin
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class ConfigDataBaseConverter {
+RegisterConfigType(type, concreteType)
+Read(reader, typeToConvert, options)
+Write(writer, value, options)
}
class GuidConverter {
+Read(reader, typeToConvert, options)
+Write(writer, value, options)
}
class DirectoryInfoConverter {
+Read(reader, typeToConvert, options)
+Write(writer, value, options)
}
Config --> ConfigDataBase : "holds"
DefaultConfigData --|> ConfigDataBase
Config --> ConfigDataBaseConverter : "uses"
Config --> GuidConverter : "uses"
Config --> DirectoryInfoConverter : "uses"
```

**Diagram sources**
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)
- [ConfigDataBaseConverter.cs:19-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L78)
- [GuidConverter.cs:19-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L70)
- [DirectoryInfoConverter.cs:19-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L52)

## Detailed Component Analysis

### Config Singleton Facade
- Singleton pattern: Implemented with Lazy<T> to ensure thread-safe, one-time initialization.
- Initialization: Accepts a ConfigDataBase instance and stores it for later operations.
- JSON options: Configured with indentation, camelCase naming, and a set of converters including the polymorphic ConfigDataBaseConverter.
- Lifecycle delegation: LoadConfig, SaveConfig, and Reload forward to the underlying ConfigDataBase and log outcomes.

```mermaid
sequenceDiagram
participant App as "Application"
participant Program as "Program.Main"
participant SL as "ServiceLocator"
participant CFG as "Config"
participant DCD as "DefaultConfigData"
App->>Program : "Start"
Program->>CFG : "Initialize(new DefaultConfigData())"
CFG->>CFG : "Store ConfigDataBase instance"
Program->>SL : "Register services"
App->>CFG : "LoadConfig()"
CFG->>DCD : "LoadConfig()"
DCD-->>CFG : "Populate properties"
CFG-->>App : "Ready"
```

**Diagram sources**
- [Config.cs:38-46](file://src/SiliconLife.Core/Config/Config.cs#L38-L46)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)

**Section sources**
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)

### ConfigDataBase Architecture
- Contract: Defines typed properties for application settings, grouped via attributes for UI presentation and ignored for serialization when needed.
- Abstract methods: GetConfigPath, LoadConfig, SaveConfig must be implemented by concrete types.
- Reserved identifiers: Provides fixed GUIDs for system-reserved identities.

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
+UserNickname
+AIClientType
+AIConfig
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
```

**Diagram sources**
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)

**Section sources**
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)

### DefaultConfigData Implementation
- Defaults: Supplies sensible defaults for directories, language, timeouts, logging, AI client selection, and web settings.
- Path resolution: Determines the configuration file location by probing base directory and current directory.
- JSON pipeline: Uses converters for GUID, DirectoryInfo, and polymorphic ConfigDataBase deserialization.
- Persistence: Reads/writes JSON with the same converter set.

```mermaid
flowchart TD
Start(["LoadConfig Entry"]) --> CheckFile["Check if config file exists"]
CheckFile --> Exists{"Exists?"}
Exists --> |No| ReturnEmpty["Return with defaults"]
Exists --> |Yes| ReadText["Read file as UTF-8 text"]
ReadText --> Parse["Deserialize with converters"]
Parse --> Apply["Apply properties to instance"]
Apply --> Done(["Done"])
ReturnEmpty --> Done
```

**Diagram sources**
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)

**Section sources**
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)

### Polymorphic JSON Conversion
- Discriminator-driven deserialization: The ConfigDataBaseConverter reads a "configType" field and dispatches to the registered concrete type.
- Registration: Program registers "Default" -> DefaultConfigData before any deserialization occurs.
- Serialization: Writes using the actual runtime type to preserve the discriminator and concrete shape.

```mermaid
sequenceDiagram
participant Program as "Program"
participant Converter as "ConfigDataBaseConverter"
participant DCD as "DefaultConfigData"
Program->>Converter : "RegisterConfigType('Default', typeof(DefaultConfigData))"
Note over Program,Converter : "Registration happens at startup"
Program->>DCD : "Deserialize JSON with converter"
Converter->>Converter : "Read 'configType'"
Converter->>DCD : "Create instance of registered type"
DCD-->>Program : "Deserialized object"
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)

**Section sources**
- [ConfigDataBaseConverter.cs:19-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L78)
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)

### Custom Converters
- GuidConverter: Accepts string or byte-array forms during deserialization and writes standard GUID strings.
- DirectoryInfoConverter: Serializes DirectoryInfo to its absolute path string and reconstructs from string.

**Section sources**
- [GuidConverter.cs:19-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L70)
- [DirectoryInfoConverter.cs:19-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L52)

### Configuration Lifecycle
- Initialization: Application constructs a ConfigDataBase instance (e.g., DefaultConfigData) and passes it to Config.Initialize.
- Loading: Config.LoadConfig invokes the underlying data’s LoadConfig, which reads and applies settings from disk.
- Saving: Config.SaveConfig invokes the underlying data’s SaveConfig, which serializes settings to disk.
- Reloading: Config.Reload calls LoadConfig to refresh settings from disk.

```mermaid
sequenceDiagram
participant App as "Application"
participant CFG as "Config"
participant DCD as "DefaultConfigData"
App->>CFG : "Initialize(data)"
App->>CFG : "LoadConfig()"
CFG->>DCD : "LoadConfig()"
App->>CFG : "SaveConfig()"
CFG->>DCD : "SaveConfig()"
App->>CFG : "Reload()"
CFG->>DCD : "LoadConfig()"
```

**Diagram sources**
- [Config.cs:72-113](file://src/SiliconLife.Core/Config/Config.cs#L72-L113)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)

**Section sources**
- [Config.cs:72-113](file://src/SiliconLife.Core/Config/Config.cs#L72-L113)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)

### Practical Usage Examples
- Initializing configuration:
  - Construct a ConfigDataBase instance (e.g., DefaultConfigData).
  - Call Config.Instance.Initialize(data).
  - Optionally call Config.Instance.LoadConfig() to apply persisted settings.
- Accessing configuration data:
  - Read values from Config.Instance.Data (typed properties exposed by ConfigDataBase).
- Handling configuration errors:
  - Config facade logs failures during load/save and rethrows exceptions.
  - DefaultConfigData catches and logs deserialization errors during LoadConfig.

**Section sources**
- [Config.cs:38-46](file://src/SiliconLife.Core/Config/Config.cs#L38-L46)
- [Config.cs:72-113](file://src/SiliconLife.Core/Config/Config.cs#L72-L113)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)

### Thread Safety and Singleton Benefits
- Thread-safe singleton: Config uses Lazy<T> to ensure a single, safely constructed instance.
- Centralized control: All configuration operations funnel through Config, simplifying logging, error handling, and JSON options management.
- Loose coupling: Consumers depend on Config.Instance.Data rather than concrete types, enabling future substitution of ConfigDataBase implementations.

**Section sources**
- [Config.cs:23-31](file://src/SiliconLife.Core/Config/Config.cs#L23-L31)
- [Config.cs:48-61](file://src/SiliconLife.Core/Config/Config.cs#L48-L61)

### Integration with the Broader System
- Program bootstraps the configuration by registering the polymorphic converter and constructing DefaultConfigData, then passing it to Config.
- ServiceLocator provides a central registry for services; configuration is often used to initialize services (e.g., storage paths).
- InitController accesses Config.Instance.Data to drive UI behavior and routing based on configuration.

**Section sources**
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)
- [InitController.cs:26-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L26-L32)

## Dependency Analysis
The following diagram shows how components depend on each other and how the polymorphic converter is wired at startup.

```mermaid
graph LR
PRG["Program.cs"] --> DCD["DefaultConfigData.cs"]
PRG --> CFG["Config.cs"]
CFG --> CDB["ConfigDataBase.cs"]
CFG --> CDC["ConfigDataBaseConverter.cs"]
CFG --> GUC["GuidConverter.cs"]
CFG --> DIC["DirectoryInfoConverter.cs"]
IC["InitController.cs"] --> CFG
SL["ServiceLocator.cs"] --> CFG
```

**Diagram sources**
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [ConfigDataBase.cs:16-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L119)
- [ConfigDataBaseConverter.cs:19-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L78)
- [GuidConverter.cs:19-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L70)
- [DirectoryInfoConverter.cs:19-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L52)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)
- [InitController.cs:19-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L32)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)

**Section sources**
- [Program.cs:1-90](file://src/SiliconLife.Default/Program.cs#L1-L90)
- [Config.cs:18-115](file://src/SiliconLife.Core/Config/Config.cs#L18-L115)
- [DefaultConfigData.cs:19-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L194)

## Performance Considerations
- JSON serialization options: Indented output improves readability but increases file size; consider disabling indentation for production if storage is constrained.
- Converter overhead: Custom converters add minimal overhead compared to the cost of file I/O; keep converter logic efficient.
- File I/O: LoadConfig/SaveConfig operations should be invoked sparingly; cache frequently accessed values in memory where appropriate.
- Polymorphic deserialization: Registration of converters should occur once at startup to avoid repeated reflection costs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing or unknown configType: If the JSON lacks a discriminator or contains an unrecognized value, polymorphic deserialization throws an exception. Ensure Program registers the correct mapping before deserialization.
- Invalid GUID or DirectoryInfo values: Validate input formats; GuidConverter accepts strings and byte arrays; DirectoryInfoConverter expects a string path.
- Load failure: Config facade logs errors during LoadConfig and rethrows; check file permissions and JSON validity.
- Save failure: Config facade logs errors during SaveConfig and rethrows; verify write permissions and disk availability.
- UI integration: InitController reads Config.Instance.Data; ensure Config is initialized and loaded before rendering.

**Section sources**
- [ConfigDataBaseConverter.cs:48-67](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L67)
- [GuidConverter.cs:32-60](file://src/SiliconLife.Core/Config/GuidConverter.cs#L32-L60)
- [DirectoryInfoConverter.cs:29-50](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L29-L50)
- [Config.cs:75-104](file://src/SiliconLife.Core/Config/Config.cs#L75-L104)
- [InitController.cs:26-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L26-L32)

## Conclusion
The configuration system centers on a thread-safe singleton facade (Config) that encapsulates a ConfigDataBase implementation (DefaultConfigData). Polymorphic deserialization is enabled via a dedicated converter that must be registered at startup. JSON serialization leverages custom converters for robust handling of GUIDs and directory paths. The system integrates cleanly with the broader architecture, enabling services to access configuration consistently and safely.