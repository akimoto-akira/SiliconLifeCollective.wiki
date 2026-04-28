# Configuration Management

<cite>
**Referenced Files in This Document**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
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
This document explains the configuration management system that controls application behavior and silicon being settings. It covers the singleton configuration pattern, data binding and validation mechanisms, runtime configuration updates, the configuration attribute system for property grouping and localization, serialization customization, and the configuration hierarchy from global settings to silicon being-specific configurations. Practical examples, environment-specific settings, backup/restore procedures, security considerations, and troubleshooting guidance are included.

## Project Structure
The configuration system spans core configuration abstractions, default implementations, converters, localization, and a web controller for runtime editing.

```mermaid
graph TB
subgraph "Core Config"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CGA["ConfigGroupAttribute.cs"]
ACIA["AIClientConfigAttribute.cs"]
CIG["ConfigIgnoreAttribute.cs"]
CDC["ConfigDataBaseConverter.cs"]
GUC["GuidConverter.cs"]
DIC["DirectoryInfoConverter.cs"]
LM["LocalizationManager.cs"]
end
subgraph "Default Implementation"
DCD["DefaultConfigData.cs"]
end
subgraph "Web UI"
CC["ConfigController.cs"]
VM["ConfigViewModel.cs"]
LOC["DefaultLocalizationBase.cs"]
end
CFG --> CDB
CDB --> DCD
CFG --> CDC
CFG --> GUC
CFG --> DIC
CC --> CFG
CC --> VM
CC --> LOC
CC --> LM
DCD --> GUC
DCD --> DIC
DCD --> CDC
```

**Diagram sources**
- [Config.cs:18-114](file://src/SiliconLife.Core/Config/Config.cs#L18-L114)
- [ConfigDataBase.cs:16-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L118)
- [DefaultConfigData.cs:19-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L193)
- [ConfigGroupAttribute.cs:16-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L16-L50)
- [AIClientConfigAttribute.cs:16-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L16-L42)
- [ConfigIgnoreAttribute.cs:16-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L16-L40)
- [ConfigDataBaseConverter.cs:19-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L19-L77)
- [GuidConverter.cs:19-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L19-L69)
- [DirectoryInfoConverter.cs:19-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L19-L51)
- [LocalizationManager.cs:16-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L16-L131)
- [ConfigController.cs:21-628](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L21-L628)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)
- [DefaultLocalizationBase.cs:1552-1676](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L1552-L1676)

**Section sources**
- [Config.cs:18-114](file://src/SiliconLife.Core/Config/Config.cs#L18-L114)
- [ConfigDataBase.cs:16-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L16-L118)
- [DefaultConfigData.cs:19-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L19-L193)
- [ConfigController.cs:21-628](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L21-L628)

## Core Components
- Singleton configuration manager: centralizes initialization, loading, saving, and reloading of configuration data.
- Abstract configuration data: defines the contract for configuration properties and persistence.
- Default configuration implementation: concrete storage of settings with file path resolution and JSON serialization.
- Attributes for grouping and filtering: organize properties into logical groups, hide internal fields, and scope AI client-specific settings.
- Polymorphic serialization: supports registering and deserializing different configuration types via a discriminator.
- Web controller for runtime editing: exposes endpoints to list, validate, and persist configuration changes.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)

## Architecture Overview
The configuration system follows a layered design:
- Core abstractions define the configuration contract and attributes.
- Default implementation provides concrete settings and persistence.
- Converters customize JSON serialization for complex types and polymorphism.
- Web controller orchestrates runtime updates and UI rendering.
- Localization manager supplies localized labels and messages.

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
class ConfigGroupAttribute {
+GroupKey
+Order
+DescriptionKey
+DisplayNameKey
}
class AIClientConfigAttribute {
+ClientType
+Order
}
class ConfigIgnoreAttribute {
+Reason
}
class ConfigDataBaseConverter {
+RegisterConfigType(typeId, type)
+Read(reader, type, options)
+Write(writer, value, options)
}
class GuidConverter {
+Read(reader, type, options)
+Write(writer, value, options)
}
class DirectoryInfoConverter {
+Read(reader, type, options)
+Write(writer, value, options)
}
class LocalizationManager {
+Instance
+Register(language, factory)
+Register<T>(language)
+GetLocalization(language)
+TryGetLocalization(language, out)
+ClearCache()
+GetRegisteredLanguages()
+IsRegistered(language)
}
class ConfigController {
+Handle()
+Index()
+Save()
+GetAIConfigOptions()
}
class ConfigViewModel {
+Groups
+AvailableAIClients
}
Config --> ConfigDataBase : "holds"
DefaultConfigData --|> ConfigDataBase
Config --> ConfigDataBaseConverter : "uses"
Config --> GuidConverter : "uses"
Config --> DirectoryInfoConverter : "uses"
DefaultConfigData --> GuidConverter : "uses"
DefaultConfigData --> DirectoryInfoConverter : "uses"
DefaultConfigData --> ConfigDataBaseConverter : "uses"
ConfigController --> Config : "reads/writes"
ConfigController --> ConfigViewModel : "renders"
ConfigController --> LocalizationManager : "uses"
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [ConfigController.cs:22-628](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L628)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

## Detailed Component Analysis

### Singleton Configuration Manager
- Purpose: Ensures a single configuration instance, manages JSON serialization options, and delegates persistence to the active configuration data.
- Responsibilities:
  - Initialize with a concrete configuration data instance.
  - Load, save, and reload configuration.
  - Provide configuration file path to the underlying data.
- Design: Uses lazy initialization for thread-safe singleton behavior and centralized logging.

```mermaid
sequenceDiagram
participant App as "Application"
participant Cfg as "Config"
participant Data as "ConfigDataBase"
participant FS as "File System"
App->>Cfg : Initialize(data)
App->>Cfg : LoadConfig()
Cfg->>Data : LoadConfig()
Data->>FS : Read config.json
FS-->>Data : JSON text
Data-->>Cfg : Parsed data
Cfg-->>App : Ready
App->>Cfg : SaveConfig()
Cfg->>Data : SaveConfig()
Data->>FS : Write config.json
FS-->>Data : OK
Data-->>Cfg : OK
Cfg-->>App : Saved
```

**Diagram sources**
- [Config.cs:42-113](file://src/SiliconLife.Core/Config/Config.cs#L42-L113)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

### Abstract Configuration Data Contract
- Defines the canonical configuration surface area:
  - Basic settings: data directory, language, user nickname.
  - Runtime settings: tick timeout, max timeout count, watchdog timeout, minimum log level.
  - AI settings: client type and global AI configuration dictionary.
  - Reserved identifiers: curator and broadcast channel GUIDs.
- Provides abstract methods for file path resolution and persistence.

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
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)

**Section sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)

### Default Configuration Implementation
- Concrete implementation with sensible defaults and file path resolution logic.
- Integrates custom converters for GUID and DirectoryInfo during load/save.
- Supports polymorphic deserialization via discriminator registration.

```mermaid
flowchart TD
Start(["LoadConfig Entry"]) --> ResolvePath["Resolve config.json path"]
ResolvePath --> Exists{"File exists?"}
Exists --> |No| End(["Return with defaults"])
Exists --> |Yes| Read["Read JSON text"]
Read --> Deserialize["Deserialize with converters"]
Deserialize --> Apply["Apply values to properties"]
Apply --> End
SaveStart(["SaveConfig Entry"]) --> Serialize["Serialize with converters"]
Serialize --> Write["Write JSON to file"]
Write --> SaveEnd(["Saved"])
```

**Diagram sources**
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)
- [GuidConverter.cs:32-68](file://src/SiliconLife.Core/Config/GuidConverter.cs#L32-L68)
- [DirectoryInfoConverter.cs:29-50](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L29-L50)
- [ConfigDataBaseConverter.cs:48-76](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L76)

**Section sources**
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)

### Configuration Attribute System
- Grouping: ConfigGroupAttribute organizes properties into named groups with ordering and localization keys for display name and description.
- Filtering: ConfigIgnoreAttribute hides internal or reserved properties from UI.
- AI scoping: AIClientConfigAttribute binds properties to a specific AI client type, controlling visibility based on selection.

```mermaid
classDiagram
class ConfigGroupAttribute {
+GroupKey
+Order
+DescriptionKey
+DisplayNameKey
}
class AIClientConfigAttribute {
+ClientType
+Order
}
class ConfigIgnoreAttribute {
+Reason
}
class Property {
+ConfigGroupAttribute
+AIClientConfigAttribute
+ConfigIgnoreAttribute
}
Property --> ConfigGroupAttribute : "groups"
Property --> AIClientConfigAttribute : "scopes"
Property --> ConfigIgnoreAttribute : "hides"
```

**Diagram sources**
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

**Section sources**
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

### Serialization Customization and Polymorphism
- Polymorphic deserialization: ConfigDataBaseConverter reads a discriminator and dispatches to the registered concrete type.
- Converter chain: System.Text.Json options include JsonStringEnumConverter, GuidConverter, DirectoryInfoConverter, and ConfigDataBaseConverter.
- Registration: Call RegisterConfigType before deserialization to bind discriminator values to types.

```mermaid
sequenceDiagram
participant Reader as "JsonDocument"
participant Conv as "ConfigDataBaseConverter"
participant Reg as "Registered Types"
participant Target as "Concrete Type"
Reader->>Conv : Read(root)
Conv->>Reader : Extract "configType"
Conv->>Reg : Lookup type by discriminator
Reg-->>Conv : Target type
Conv->>Target : Deserialize JSON to target type
Target-->>Conv : Instance
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:48-76](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L76)
- [Config.cs:50-60](file://src/SiliconLife.Core/Config/Config.cs#L50-L60)
- [DefaultConfigData.cs:139-149](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L139-L149)

**Section sources**
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [Config.cs:50-60](file://src/SiliconLife.Core/Config/Config.cs#L50-L60)

### Runtime Configuration Updates via Web Controller
- Endpoint routing: /config, /config/index, /config/save, /config/aioptions.
- Property validation and conversion: robust parsing per property type with localized error messages.
- AI configuration dictionary editing: supports dynamic keys and client-specific options retrieval.
- Persistence: writes changes back to disk and logs success/failure.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Ctrl as "ConfigController"
participant Loc as "LocalizationManager"
participant Cfg as "Config"
participant Data as "DefaultConfigData"
Client->>Ctrl : POST /config/save {key, value}
Ctrl->>Loc : Get localization for current language
Ctrl->>Ctrl : Parse and validate value by property type
alt AIConfig_* key
Ctrl->>Data : Update AIConfig dictionary
else Direct property
Ctrl->>Data : Set property value
end
Ctrl->>Cfg : SaveConfig()
Cfg->>Data : SaveConfig()
Data-->>Cfg : OK
Cfg-->>Ctrl : OK
Ctrl-->>Client : {success : true}
```

**Diagram sources**
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [Config.cs:92-104](file://src/SiliconLife.Core/Config/Config.cs#L92-L104)
- [DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

**Section sources**
- [ConfigController.cs:33-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L33-L48)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

### Configuration Hierarchy and Scope
- Global settings: managed by Config.Instance.Data (ConfigDataBase) and persisted to config.json.
- AI client-specific settings: stored in AIConfig dictionary and filtered/validated against the selected client’s supported keys.
- Per-silicon being overrides: not shown in the referenced code; consult silicon being subsystem for entity-specific configuration extension points.

```mermaid
graph TB
Global["Global Settings<br/>Config.Instance.Data"] --> AI["AI Settings<br/>AIConfig dictionary"]
AI --> Clients["Client-Specific Keys<br/>Filtered by AIClientType"]
Global --> Runtime["Runtime Controls<br/>Timeouts, Watchdog, Log Level"]
Global --> UI["UI & Environment<br/>Language, Web Port, Skin"]
```

[No sources needed since this diagram shows conceptual hierarchy, not actual code structure]

## Dependency Analysis
- Config depends on ConfigDataBase and converters for serialization.
- DefaultConfigData depends on custom converters and the polymorphic converter for itself.
- ConfigController depends on Config, LocalizationManager, and IAIClientFactory discovery to render and validate AI settings.
- LocalizationManager supplies localized strings for UI labels and error messages.

```mermaid
graph LR
Config --> ConfigDataBase
Config --> ConfigDataBaseConverter
Config --> GuidConverter
Config --> DirectoryInfoConverter
DefaultConfigData --> ConfigDataBase
DefaultConfigData --> ConfigDataBaseConverter
DefaultConfigData --> GuidConverter
DefaultConfigData --> DirectoryInfoConverter
ConfigController --> Config
ConfigController --> ConfigViewModel
ConfigController --> LocalizationManager
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigController.cs:22-628](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L628)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigController.cs:22-628](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L628)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

## Performance Considerations
- JSON serialization options are preconfigured for readability and camelCase naming; avoid excessive indents for large documents.
- Converter usage adds minimal overhead; ensure converters are reused via JsonSerializerOptions.
- File I/O is synchronous; consider async alternatives if scaling to high-frequency updates.
- Localization caching in LocalizationManager reduces repeated factory invocations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Load failures: Verify config.json path resolution and file permissions. Check logs for exceptions during LoadConfig.
- Save failures: Confirm write permissions to the resolved config path and that the value type matches the property type.
- Type conversion errors: Ensure values conform to expected formats (GUID, TimeSpan, enum names, JSON for dictionaries).
- Unknown config type: Register the discriminator mapping using ConfigDataBaseConverter.RegisterConfigType before deserialization.
- AI config mismatch: Only keys supported by the selected AI client are retained; use /config/aioptions to discover available keys and values.

**Section sources**
- [Config.cs:75-104](file://src/SiliconLife.Core/Config/Config.cs#L75-L104)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)
- [ConfigController.cs:100-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L100-L250)
- [ConfigDataBaseConverter.cs:48-67](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L67)

## Conclusion
The configuration management system provides a robust, extensible foundation for application-wide and AI-specific settings. Its singleton pattern, attribute-driven grouping, polymorphic serialization, and web-based runtime editing enable safe, localized, and maintainable configuration workflows. Extending to per-entity overrides requires integrating with the silicon being subsystem.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Modify a global setting at runtime:
  - Navigate to the configuration UI and locate the desired property.
  - Enter the new value and click Save; the controller validates the type and persists to disk.

- Switch AI client and adjust client-specific settings:
  - Change AIClientType to the target client.
  - Use the AI configuration editor to set keys returned by /config/aioptions for the selected client.

- Environment-specific settings:
  - Adjust DataDirectory to point to environment-specific storage.
  - Configure Language for localization and UI labels.

- Backup and restore:
  - Backup: Copy config.json to a secure location.
  - Restore: Replace config.json with the backed-up file and reload the configuration.

- Relationship between configuration changes and system behavior:
  - TickTimeout and WatchdogTimeout influence runtime scheduling and health checks.
  - MinimumLogLevel affects diagnostic output volume.
  - AIConfig drives model endpoint, temperature, and token limits.

- Validation rules:
  - Strict type parsing with localized error messages.
  - AIConfig filtering ensures only supported keys are saved.
  - Required properties must be present in JSON for polymorphic deserialization.

- Security considerations:
  - Treat sensitive values (e.g., API keys) as dictionary entries in AIConfig; avoid exposing raw secrets in logs.
  - Restrict write access to config.json and the hosting directory.
  - Prefer environment variables or secret stores outside the repository for deployment-specific secrets.

[No sources needed since this section provides general guidance]