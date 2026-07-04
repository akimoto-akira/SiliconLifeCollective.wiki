# Configuration Management

<cite>
**Referenced Files in This Document**
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the configuration management system used across the application. It covers the base class for configuration data, attribute-driven grouping and visibility, polymorphic serialization, custom type converters, loading and saving mechanisms, runtime validation and application, AI client-specific configuration, environment-specific storage backends, and migration strategies. The goal is to help you create custom configuration classes, organize them with attributes, implement custom converters, and integrate with the AI client configuration pipeline safely and efficiently.

## Project Structure
The configuration subsystem spans core abstractions, concrete implementations, and UI integration:
- Core abstractions and attributes define how configuration is modeled and described.
- Converters enable JSON serialization/deserialization for complex types and polymorphic config types.
- Concrete AppConfigData implementations provide storage-specific persistence (file-based or high-performance pack).
- The Config singleton orchestrates initialization, load/save, and global settings updates.
- The Web controller exposes a dynamic API to read, validate, and update configuration properties at runtime.

```mermaid
graph TB
subgraph "Core"
CDB["ConfigDataBase"]
CGA["ConfigGroupAttribute"]
CIA["AIClientConfigAttribute"]
CIG["ConfigIgnoreAttribute"]
CDC["ConfigDataBaseConverter"]
DIC["DirectoryInfoConverter"]
GIC["GuidConverter"]
CFG["Config (Singleton)"]
end
subgraph "App Data"
ACD["AppConfigData"]
DFD["DefaultConfigData (File)"]
FFD["DefaultConfigData (Fast)"]
end
subgraph "Web"
CC["ConfigController"]
end
CDB --> ACD
ACD --> DFD
ACD --> FFD
CFG --> CDB
CFG --> CDC
CFG --> GIC
CFG --> DIC
CC --> CFG
CC --> CGA
CC --> CIA
CC --> CIG
```

**Diagram sources**
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)

**Section sources**
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)

## Core Components
- ConfigDataBase: Abstract base defining common configuration fields, grouping metadata, and lifecycle methods (GetConfigPath, ConfigExists, LoadConfig, SaveConfig).
- AppConfigData: Application-level base that provides default values and shared properties such as Language, timeouts, logging level, AI client selection, web settings, plugin directories, and user nickname.
- DefaultConfigData (File): File-backed implementation using JSON with camelCase naming and specific converters.
- DefaultConfigData (Fast): High-performance implementation backed by SpeedyPackRegistry.
- Attributes:
  - ConfigGroupAttribute: Groups properties and controls display order and localization keys.
  - AIClientConfigAttribute: Marks property visibility based on selected AI client type.
  - ConfigIgnoreAttribute: Hides internal/system properties from UI.
- Converters:
  - ConfigDataBaseConverter: Polymorphic JSON converter dispatching deserialization via a discriminator field.
  - DirectoryInfoConverter: Serializes DirectoryInfo as path string; deserializes to DirectoryInfo.
  - GuidConverter: Supports both string and byte-array formats during deserialization; always serializes as string.
- Config (Singleton): Initializes JSON options, loads/saves configuration, and updates global logging levels.

Key responsibilities:
- Model configuration shape and behavior via attributes.
- Provide pluggable storage backends through AppConfigData implementations.
- Serialize/deserialize robustly with custom converters and polymorphic support.
- Expose safe, validated updates via the Web controller.

**Section sources**
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Architecture Overview
The configuration system follows a layered design:
- Abstraction layer: ConfigDataBase and AppConfigData define the model and lifecycle.
- Attribute layer: Describes grouping, visibility, and conditional rendering.
- Serialization layer: Custom converters handle complex types and polymorphism.
- Persistence layer: File-based or high-performance pack storage.
- Orchestration layer: Config singleton manages JSON options and I/O.
- Integration layer: Web controller reads/writes configuration with validation and filtering.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Ctrl as "ConfigController"
participant Cfg as "Config (Singleton)"
participant Impl as "AppConfigData impl"
participant Ser as "JsonSerializer + Converters"
UI->>Ctrl : GET /config/metadata
Ctrl->>Cfg : Read Data (properties, groups, attributes)
Ctrl-->>UI : Return grouped metadata
UI->>Ctrl : PUT /config/property {key, value}
Ctrl->>Ctrl : Validate and convert value
Ctrl->>Impl : Set property via reflection
Ctrl->>Cfg : SaveConfig()
Cfg->>Impl : SaveConfig()
Impl->>Ser : Serialize with converters
Ser-->>Impl : JSON bytes
Impl-->>Cfg : Persisted
Cfg-->>Ctrl : Success
Ctrl-->>UI : OK
```

**Diagram sources**
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)

## Detailed Component Analysis

### ConfigDataBase Base Class
Defines the canonical configuration contract:
- Discriminator and reserved identifiers for system use.
- Common runtime settings (timeouts, log level), language, user info, and AI client selection/configuration.
- Lifecycle hooks for file/path resolution, existence checks, and load/save operations.

Design notes:
- Properties are annotated with grouping and ignore attributes to drive UI and serialization behavior.
- Reserved GUIDs ensure consistent identity for human user and broadcast channel.

**Section sources**
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)

### Attribute-Based Configuration
- ConfigGroupAttribute: Declares group membership, ordering, and localization keys for display name and description.
- AIClientConfigAttribute: Declares dependency on AIClientType; properties only visible when the specified client is active.
- ConfigIgnoreAttribute: Marks internal/system properties hidden from UI.

Usage patterns:
- Group related settings under Basic, Runtime, AI, Web, User.
- Use Order to control presentation within groups.
- Hide sensitive or system-managed fields.

**Section sources**
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)

### Serialization and Converters
- ConfigDataBaseConverter: Polymorphic JSON converter that uses a discriminator to select the concrete type. Requires registration before deserialization.
- DirectoryInfoConverter: Converts between DirectoryInfo and path strings.
- GuidConverter: Accepts string or byte array input; always outputs string.

Integration points:
- Config singleton registers essential converters into JsonSerializerOptions.
- File-backed DefaultConfigData includes additional converters for directory handling and polymorphic config.

```mermaid
classDiagram
class ConfigDataBaseConverter {
+RegisterConfigType(configType, type) void
+Read(ref reader, typeToConvert, options) ConfigDataBase?
+Write(writer, value, options) void
}
class DirectoryInfoConverter {
+Read(ref reader, typeToConvert, options) DirectoryInfo
+Write(writer, value, options) void
}
class GuidConverter {
+Read(ref reader, typeToConvert, options) Guid
+Write(writer, value, options) void
}
ConfigDataBaseConverter <.. Config : "registered in"
DirectoryInfoConverter <.. DefaultConfigData : "used in"
GuidConverter <.. Config : "registered in"
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

**Section sources**
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

### Configuration Loading, Validation, and Conversion
Loading:
- Config.LoadConfig delegates to the current AppConfigData implementation’s LoadConfig.
- File-backed DefaultConfigData reads JSON, applies naming policy and converters, then maps loaded values into the instance.
- Fast-backed DefaultConfigData reads from SpeedyPackRegistry.

Validation and conversion:
- ConfigController validates incoming values per target property type (bool, Guid, TimeSpan, DateTime, enum, List<string>, Dictionary<string, object>).
- For AIConfig updates, the controller filters dictionary entries to only those supported by the currently selected AI client.

Saving:
- Config.SaveConfig delegates to the current AppConfigData implementation’s SaveConfig.
- File-backed implementation writes pretty-printed JSON with camelCase naming and registered converters.
- Fast-backed implementation persists via SpeedyPackRegistry.

```mermaid
flowchart TD
Start(["Update Property"]) --> GetProp["Resolve property and type"]
GetProp --> Validate{"Type supports conversion?"}
Validate --> |No| Error["Return error message"]
Validate --> |Yes| Convert["Parse/convert value"]
Convert --> FilterAI{"Is key 'AIConfig'?"}
FilterAI --> |Yes| Filter["Filter keys by selected AIClientType"]
FilterAI --> |No| Apply["Apply to config instance"]
Filter --> Apply
Apply --> Save["SaveConfig()"]
Save --> Done(["Success"])
Error --> Done
```

**Diagram sources**
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

**Section sources**
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

### Relationships with AI Client Configuration
- AIClientType selects the active AI client factory/type.
- AIConfig holds provider-specific parameters; it is filtered on write to include only keys supported by the selected client.
- AIClientConfigAttribute allows UI to conditionally show client-specific properties based on AIClientType.

Runtime application:
- After successful load/save, Config updates global minimum log level and other runtime effects.
- Controllers expose available AI clients and normalize display names.

**Section sources**
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [ConfigController.cs:427-457](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L427-L457)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

### Environment-Specific Settings and Storage Backends
- File-based backend (Default): Uses config.json in application base directory or current working directory. Suitable for development and simple deployments.
- Fast backend (Fast): Uses SpeedyPackRegistry for high-performance storage keyed by a stable identifier. Suitable for performance-sensitive environments.

Migration considerations:
- When switching backends, persist current state to the new backend and verify integrity.
- Ensure discriminator values and property mappings remain compatible across versions.

**Section sources**
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

### Creating Custom Configuration Classes
Steps:
- Derive from AppConfigData to inherit shared defaults and behaviors.
- Override ConfigType to identify your configuration variant.
- Implement GetConfigPath, ConfigExists, LoadConfig, SaveConfig according to your storage strategy.
- Annotate properties with ConfigGroupAttribute for grouping and ordering.
- Use AIClientConfigAttribute to bind properties to specific AI clients.
- Use ConfigIgnoreAttribute for internal/system-only fields.

Example pattern references:
- See AppConfigData for shared defaults and typical annotations.
- See DefaultConfigData (File) for file-based persistence and JSON options.
- See DefaultConfigData (Fast) for pack-based persistence.

**Section sources**
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)

### Implementing Custom Converters
When you need to serialize/deserialize non-trivial types:
- Create a JsonConverter<T> implementing Read and Write.
- Register the converter in JsonSerializerOptions used by your AppConfigData implementation.
- For polymorphic config types, consider using ConfigDataBaseConverter and register concrete types.

Examples:
- DirectoryInfoConverter shows path-to-object mapping.
- GuidConverter demonstrates multi-format deserialization.

**Section sources**
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

## Dependency Analysis
High-level dependencies:
- Config depends on ConfigDataBase and registers converters.
- AppConfigData extends ConfigDataBase and defines shared properties.
- DefaultConfigData (File/Fast) implements persistence specifics.
- ConfigController depends on Config and uses attributes to build metadata and enforce validation.

```mermaid
graph LR
Config["Config"] --> ConfigDataBase["ConfigDataBase"]
Config --> ConfigDataBaseConverter["ConfigDataBaseConverter"]
Config --> GuidConverter["GuidConverter"]
AppConfigData["AppConfigData"] --> ConfigDataBase
DefaultFile["DefaultConfigData (File)"] --> AppConfigData
DefaultFast["DefaultConfigData (Fast)"] --> AppConfigData
ConfigController["ConfigController"] --> Config
ConfigController --> ConfigGroupAttribute["ConfigGroupAttribute"]
ConfigController --> AIClientConfigAttribute["AIClientConfigAttribute"]
```

**Diagram sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)

## Performance Considerations
- Prefer the Fast backend for high-throughput scenarios where frequent reads/writes occur.
- Keep configuration payloads small; avoid large nested structures unless necessary.
- Use appropriate logging levels to reduce overhead in production.
- Batch updates if possible to minimize repeated save operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing discriminator: Ensure the configuration JSON contains the expected discriminator field and that the corresponding type is registered.
- Unknown config type: Verify that all concrete configuration types are registered before deserialization.
- Invalid property values: The controller returns localized error messages for unsupported conversions; check request payload format.
- AIConfig mismatch: Only keys supported by the selected AI client are retained; remove unsupported keys.
- Save failures: Check filesystem permissions for file-based backend or pack store availability for fast backend.

Operational tips:
- Inspect logs emitted by Config and AppConfigData implementations around load/save operations.
- Use the metadata endpoint to confirm grouping, visibility, and allowed values for properties.

**Section sources**
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [ConfigController.cs:144-234](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L144-L234)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

## Conclusion
The configuration system provides a flexible, attribute-driven model with robust serialization and multiple storage backends. By leveraging attributes for grouping and conditional visibility, custom converters for complex types, and a validated update pipeline, applications can maintain safe, portable, and efficient configuration management across environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration File Formats
- File-based backend: Pretty-printed JSON with camelCase property names. Includes standard converters for enums, GUIDs, directories, and polymorphic config types.
- Fast backend: Binary pack storage keyed by a stable identifier; not directly human-readable.

**Section sources**
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

### Migration Strategies
- Export current configuration from one backend and import into another by reading and writing via their respective LoadConfig/SaveConfig paths.
- Maintain backward compatibility by preserving discriminator values and property names.
- Validate after migration by reloading and checking critical settings (e.g., AIClientType, timeouts, paths).

**Section sources**
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)