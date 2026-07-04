# Configuration Interfaces

<cite>
**Referenced Files in This Document**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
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
This document provides detailed API documentation for the configuration management interfaces used across the application. It focuses on:
- Config class for runtime configuration access
- ConfigDataBase and AppConfigData for configuration schema definitions
- Attributes that control UI visibility, grouping, and AI client-specific properties
- JSON serialization and type conversion behavior
- Validation and error handling during updates
- Hierarchical configuration structures and persistence strategies
- Practical examples for creating custom configuration classes, validating values, and accessing configuration at runtime

The goal is to enable developers to understand how configuration is modeled, persisted, updated, and consumed safely and efficiently.

## Project Structure
Configuration-related code is primarily located under the Core and App layers, with concrete storage implementations in Default and Fast packages. The following diagram shows the key components and their relationships.

```mermaid
graph TB
subgraph "Core"
Cfg["Config"]
Base["ConfigDataBase"]
AttrGroup["ConfigGroupAttribute"]
AttrIgnore["ConfigIgnoreAttribute"]
AttrAI["AIClientConfigAttribute"]
ConvBase["ConfigDataBaseConverter"]
ConvGuid["GuidConverter"]
ConvDir["DirectoryInfoConverter"]
end
subgraph "App"
AppCfg["AppConfigData"]
Ctrl["ConfigController"]
Tool["ConfigTool"]
end
subgraph "Implementations"
Def["DefaultConfigData (Default)"]
Fast["DefaultConfigData (Fast)"]
end
Cfg --> Base
Base --> AppCfg
AppCfg --> Def
AppCfg --> Fast
Cfg --> ConvBase
Cfg --> ConvGuid
Cfg --> ConvDir
Ctrl --> Cfg
Tool --> Cfg
```

**Diagram sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:110-264](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L110-L264)
- [ConfigTool.cs:81-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L127)

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigController.cs:110-264](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L110-L264)
- [ConfigTool.cs:81-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L127)

## Core Components
- Config: Singleton manager providing thread-safe access to configuration data, initialization, load/save/reload operations, and logging integration.
- ConfigDataBase: Abstract base defining core configuration fields (e.g., language, runtime timeouts, log level, AI settings), plus abstract methods for path resolution, existence checks, and I/O.
- AppConfigData: Application-level base extending ConfigDataBase with default values and common properties (web port, skin, plugin directories).
- DefaultConfigData (Default): File-based JSON persistence using System.Text.Json with custom converters.
- DefaultConfigData (Fast): High-performance persistence via SpeedyPackRegistry.
- Attributes:
  - ConfigGroupAttribute: Groups properties and controls display order and localized names/descriptions.
  - ConfigIgnoreAttribute: Hides properties from UI or ignores them for certain processing.
  - AIClientConfigAttribute: Marks properties specific to a particular AI client implementation.
- Converters:
  - ConfigDataBaseConverter: Polymorphic deserialization based on a discriminator property.
  - GuidConverter: Supports string and byte-array inputs; always serializes as string.
  - DirectoryInfoConverter: Serializes directory paths as strings.

Key behaviors:
- Thread safety: Config uses ReaderWriterLockSlim for concurrent reads and exclusive writes.
- Serialization: CamelCase naming, enum string conversion, and custom converters are configured centrally.
- Persistence: Implementations decide file vs. pack storage; both use consistent JSON semantics where applicable.

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)

## Architecture Overview
The configuration system follows a layered design:
- Runtime access layer (Config) exposes a singleton interface and coordinates loading/saving.
- Schema layer (ConfigDataBase/AppConfigData) defines typed configuration with attributes for UI and metadata.
- Storage layer (DefaultConfigData variants) implements persistence strategy.
- Web/UI layer (ConfigController) validates and applies updates, then persists changes.
- Tools layer (ConfigTool) provides programmatic introspection and retrieval.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Config as "Config"
participant Data as "ConfigDataBase/AppConfigData"
participant Impl as "DefaultConfigData/FastConfigData"
participant Store as "File/SpeedyPack"
Client->>Config : Initialize(data)
Config->>Data : set instance
Client->>Config : LoadConfig()
Config->>Impl : GetConfigPath()
Config->>Impl : LoadConfig()
Impl->>Store : Read JSON/Pack
Store-->>Impl : Deserialized object
Impl-->>Config : Updated state
Config-->>Client : Success
Client->>Config : SaveConfig()
Config->>Impl : GetConfigPath()
Config->>Impl : SaveConfig()
Impl->>Store : Write JSON/Pack
Store-->>Impl : Persisted
Impl-->>Config : Success
Config-->>Client : Success
```

**Diagram sources**
- [Config.cs:55-193](file://src/SiliconLife.Core/Config/Config.cs#L55-L193)
- [DefaultConfigData.cs (Default):60-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L60-L125)
- [DefaultConfigData.cs (Fast):38-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L76)

## Detailed Component Analysis

### Config Class
Responsibilities:
- Singleton access to configuration data
- Thread-safe read/write operations
- Initialization, load, save, reload workflows
- Logging integration and global minimum log level update

Concurrency model:
- ReaderWriterLockSlim ensures multiple readers can proceed concurrently while writers have exclusive access.

Serialization options:
- Indented output, camelCase naming, enum string converter, GUID and config base converters.

Error handling:
- Exceptions during load/save are caught before logging to avoid lock recursion; failures result in informative logs and exceptions thrown to callers.

Runtime usage:
- Access current data via Data property
- Initialize with a concrete ConfigDataBase implementation
- Use LoadConfig/SaveConfig/Reload for lifecycle operations

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

### ConfigDataBase and AppConfigData
Schema definition:
- Core fields include curator GUID, language, runtime timeouts, minimum log level, user nickname, AI client selection, and AI configuration dictionary.
- Plugin directories list supports auto-discovery.

Attributes:
- Properties are annotated with ConfigGroupAttribute to group and order fields in UI.
- Internal/system fields are marked with ConfigIgnoreAttribute to hide them from UI.

Persistence contract:
- Implementations must provide GetConfigPath, ConfigExists, LoadConfig, SaveConfig.

Application-level defaults:
- AppConfigData sets sensible defaults for web port, skin, AI client type, and AI configuration dictionary.

**Section sources**
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)

### Attributes: Grouping, Ignoring, and AI-Specific Metadata
- ConfigGroupAttribute:
  - Defines group name localization key, display order, and optional display name/description keys.
  - Used extensively to organize configuration sections like Basic, Runtime, User, AI, Web.
- ConfigIgnoreAttribute:
  - Marks internal or reserved properties not intended for manual editing.
  - Can include an optional reason for transparency.
- AIClientConfigAttribute:
  - Associates a property with a specific AI client type.
  - Enables conditional UI rendering when a particular AI client is selected.

These attributes drive UI generation and filtering logic in controllers and tools.

**Section sources**
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)

### Type Conversion and Serialization
Converters:
- ConfigDataBaseConverter:
  - Polymorphic deserialization using a discriminator property.
  - Requires registration of concrete types prior to deserialization.
  - Throws descriptive errors for missing or unknown config types.
- GuidConverter:
  - Accepts string or 16-byte array input; outputs standard string format.
  - Returns empty GUID for invalid inputs.
- DirectoryInfoConverter:
  - Reads/writes directory paths as strings.
  - Defaults to current directory for null/empty inputs.

JSON options:
- Centralized in Config constructor and concrete implementations.
- Consistent naming policy and enum handling ensure stable file formats.

**Section sources**
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)
- [Config.cs:76-89](file://src/SiliconLife.Core/Config/Config.cs#L76-L89)

### Configuration Validation and Update Flow
Validation occurs primarily in the web controller when updating configuration via API:
- Supported primitive types: string, int, long, double, bool, Guid, TimeSpan, DateTime
- Special types: DirectoryInfo, List<string>, Dictionary<string, object>
- Enum parsing with explicit error messages
- For Dictionary updates (notably AIConfig), supported keys are filtered against the active AI client factory’s metadata

Update sequence:
- Parse incoming value according to target property type
- Validate and convert with clear error responses
- Apply value to configuration object
- Persist changes immediately

```mermaid
flowchart TD
Start(["Update Request"]) --> ResolveProp["Resolve Target Property"]
ResolveProp --> CheckType{"Property Type?"}
CheckType --> |Primitive| TryParse["Try Parse Value"]
CheckType --> |DirectoryInfo| NewDir["Create DirectoryInfo"]
CheckType --> |List<string>| ParseList["Deserialize JSON Array"]
CheckType --> |Dictionary| ParseDict["Deserialize JSON Object"]
CheckType --> |Enum| ParseEnum["Parse Enum String"]
TryParse --> Valid{"Valid?"}
ParseList --> Valid
ParseDict --> Valid
ParseEnum --> Valid
Valid --> |No| ReturnErr["Return Error Response"]
Valid --> |Yes| SetValue["Set Property Value"]
SetValue --> FilterAI{"Is AIConfig?"}
FilterAI --> |Yes| FilterKeys["Filter Keys by Active AI Client"]
FilterAI --> |No| Persist["Persist Config"]
FilterKeys --> Persist
Persist --> Done(["Success Response"])
ReturnErr --> Done
```

**Diagram sources**
- [ConfigController.cs:110-264](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L110-L264)

**Section sources**
- [ConfigController.cs:110-264](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L110-L264)

### Configuration File Formats and Storage Strategies
- Default implementation:
  - Persists to a JSON file named config.json in the application base directory or current working directory if not found.
  - Uses System.Text.Json with camelCase naming, reference preservation, max depth, and custom converters.
- Fast implementation:
  - Persists to a high-performance pack registry using a logical key.
  - Provides similar semantics but optimized for speed.

Both approaches maintain consistent JSON structure for shared properties and rely on polymorphic converters for extensibility.

**Section sources**
- [DefaultConfigData.cs (Default):37-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L37-L125)
- [DefaultConfigData.cs (Fast):32-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L32-L76)

### Environment Variable Overrides
- No built-in mechanism is present in the configuration subsystem to automatically override configuration values via environment variables.
- Environment variable access is available through general system tools, which can be used to inspect or manipulate environment variables externally.

Recommendation:
- If environment overrides are required, implement a wrapper around configuration loading to apply environment-sourced values after initial load.

**Section sources**
- [ConfigTool.cs:81-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L127)

### Configuration Migration Strategies
- Polymorphic deserialization:
  - Use the discriminator property to support multiple configuration versions/types.
  - Register new concrete types before deserialization to handle evolving schemas.
- Backward compatibility:
  - Maintain default values in AppConfigData to gracefully handle missing fields.
  - Use nullable or optional patterns where appropriate.
- Versioning:
  - Increment ConfigType or introduce version fields to signal schema changes.
  - Provide migration logic within LoadConfig to transform legacy structures into current models.

**Section sources**
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)

## Dependency Analysis
The configuration system exhibits clear separation of concerns:
- Config depends on ConfigDataBase and JSON converters.
- AppConfigData extends ConfigDataBase and adds application-level defaults.
- Concrete implementations encapsulate storage details.
- Controllers and tools depend on Config for runtime access and reflection-based introspection.

```mermaid
classDiagram
class Config {
+Instance
+Data
+Initialize(data)
+LoadConfig()
+SaveConfig()
+Reload()
}
class ConfigDataBase {
<<abstract>>
+ConfigType
+CuratorGuid
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+UserNickname
+AIClientType
+AIConfig
+PluginDirectories
+GetConfigPath()
+ConfigExists()
+LoadConfig()
+SaveConfig()
}
class AppConfigData {
+WebPort
+WebSkin
}
class DefaultConfigData_Default
class DefaultConfigData_Fast
class ConfigGroupAttribute
class ConfigIgnoreAttribute
class AIClientConfigAttribute
class ConfigDataBaseConverter
class GuidConverter
class DirectoryInfoConverter
Config --> ConfigDataBase : "uses"
ConfigDataBase <|-- AppConfigData
AppConfigData <|-- DefaultConfigData_Default
AppConfigData <|-- DefaultConfigData_Fast
Config --> ConfigDataBaseConverter : "serializes"
Config --> GuidConverter : "serializes"
Config --> DirectoryInfoConverter : "serializes"
```

**Diagram sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigGroupAttribute.cs:1-51](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L1-L51)
- [ConfigIgnoreAttribute.cs:1-41](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L1-L41)
- [AIClientConfigAttribute.cs:1-43](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L1-L43)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [GuidConverter.cs:1-70](file://src/SiliconLife.Core/Config/GuidConverter.cs#L1-L70)
- [DirectoryInfoConverter.cs:1-52](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L1-L52)

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)

## Performance Considerations
- Concurrency:
  - ReaderWriterLockSlim allows high read throughput with exclusive write locks.
- Serialization:
  - Custom converters minimize overhead and ensure robust parsing.
  - Reference preservation and max depth protect against circular references and deep structures.
- Storage:
  - Default implementation uses file I/O suitable for moderate workloads.
  - Fast implementation leverages a high-performance pack registry for reduced latency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing discriminator property:
  - Ensure the configuration JSON includes the expected discriminator field for polymorphic deserialization.
- Unknown config type:
  - Register all concrete ConfigDataBase implementations before attempting deserialization.
- Invalid type conversions:
  - Verify input values match expected formats for primitives, enums, Guid, TimeSpan, DateTime, and complex types.
- Save failures:
  - Check file permissions or pack registry availability; review logs for detailed error messages.

Operational tips:
- Use ConfigTool actions to introspect groups and fields programmatically.
- Inspect logs emitted by Config during load/save operations to diagnose issues.

**Section sources**
- [ConfigDataBaseConverter.cs:48-67](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L67)
- [Config.cs:112-193](file://src/SiliconLife.Core/Config/Config.cs#L112-L193)
- [ConfigTool.cs:81-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L127)

## Conclusion
The configuration system provides a robust, extensible framework for managing application settings:
- Strong typing and attributes enable clear schema definitions and UI organization.
- Polymorphic serialization supports flexible storage backends and future migrations.
- Validation and error handling ensure safe updates and reliable persistence.
- Clear separation between runtime access, schema, and storage promotes maintainability and performance.

Adopting these patterns will help you create custom configuration classes, validate values effectively, and manage hierarchical configurations with confidence.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a Custom Configuration Class
Steps:
- Extend AppConfigData to inherit common defaults and behaviors.
- Annotate properties with ConfigGroupAttribute to define groups and ordering.
- Mark internal fields with ConfigIgnoreAttribute to exclude them from UI.
- Implement storage-specific LoadConfig/SaveConfig in your concrete class.
- Register any new ConfigDataBase subtype with the polymorphic converter before deserialization.

Example references:
- See AppConfigData for default values and common properties.
- See DefaultConfigData (Default) for file-based persistence.
- See DefaultConfigData (Fast) for pack-based persistence.

**Section sources**
- [AppConfigData.cs:1-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L80)
- [DefaultConfigData.cs (Default):1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [DefaultConfigData.cs (Fast):1-78](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L78)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)

### Validating Configuration Values
- Use the web controller’s validation flow as a reference for supported types and error handling.
- For Dictionary updates (especially AIConfig), filter keys based on the active AI client’s supported metadata.

**Section sources**
- [ConfigController.cs:110-264](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L110-L264)

### Accessing Configuration at Runtime
- Obtain the singleton instance and access Data for reading.
- Call Initialize with a concrete ConfigDataBase implementation during startup.
- Use LoadConfig/SaveConfig/Reload to manage lifecycle.

**Section sources**
- [Config.cs:32-74](file://src/SiliconLife.Core/Config/Config.cs#L32-L74)