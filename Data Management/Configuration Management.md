# Configuration Management

<cite>
**Referenced Files in This Document**
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs)
- [ConfigView.cs](file://src/SiliconLife.App/Web/Views/ConfigView.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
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
This document explains the JSON-based configuration management system used by the application. It covers the Config class singleton, the ConfigDataBase abstraction, attribute-driven configuration mapping, type conversion mechanisms, and runtime configuration updates. It also documents multi-language configuration support, localization integration, validation and conversion logic, migration and versioning strategies, and security considerations for sensitive data.

## Project Structure
The configuration system spans several assemblies:
- Core configuration abstractions and converters live in SiliconLife.Core.
- Application-level defaults and concrete implementations live in SiliconLife.App and SiliconLife.Default/Fast.
- Web UI and tool integrations live in SiliconLife.App and SiliconLife.Common.

```mermaid
graph TB
subgraph "Core"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CGA["ConfigGroupAttribute.cs"]
ACIA["AIClientConfigAttribute.cs"]
CIA["ConfigIgnoreAttribute.cs"]
CDC["ConfigDataBaseConverter.cs"]
GUC["GuidConverter.cs"]
DIC["DirectoryInfoConverter.cs"]
end
subgraph "App"
ACD["AppConfigData.cs"]
DCD_D["DefaultConfigData.cs (Default)"]
DCD_F["DefaultConfigData.cs (Fast)"]
CC["ConfigController.cs"]
CVM["ConfigViewModel.cs"]
CV["ConfigView.cs"]
CT["ConfigTool.cs"]
LOC["DefaultLocalizationBase.cs"]
ENUS["EnUS.cs"]
end
CFG --> CDB
CFG --> CDC
CFG --> GUC
CFG --> DIC
CDB --> CGA
CDB --> ACIA
CDB --> CIA
ACD --> CDB
DCD_D --> ACD
DCD_F --> ACD
CC --> CVM
CC --> CDB
CC --> LOC
CC --> ENUS
CV --> CVM
CT --> CDB
```

**Diagram sources**
- [Config.cs:23-89](file://src/SiliconLife.Core/Config/Config.cs#L23-L89)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [ConfigGroupAttribute.cs:20-49](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L49)
- [AIClientConfigAttribute.cs:21-41](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L41)
- [ConfigIgnoreAttribute.cs:20-39](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L39)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-68](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L68)
- [DirectoryInfoConverter.cs:23-49](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L49)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)
- [DefaultConfigData.cs (Default):24-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L125)
- [DefaultConfigData.cs (Fast):25-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L76)
- [ConfigController.cs:22-671](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L22-L671)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs#L16-L64)
- [ConfigView.cs:60-116](file://src/SiliconLife.App/Web/Views/ConfigView.cs#L60-L116)
- [ConfigTool.cs:26-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L127)
- [DefaultLocalizationBase.cs:2002-2498](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2002-L2498)
- [EnUS.cs:750-769](file://src/SiliconLife.Common/Localization/EnUS.cs#L750-L769)

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [AppConfigData.cs:1-77](file://src/SiliconLife.App/Data/AppConfigData.cs#L1-L77)

## Core Components
- Config: Singleton configuration manager with thread-safe read/write operations, JSON serialization options, and lifecycle hooks for initialization, load, save, and reload.
- ConfigDataBase: Abstract base exposing typed configuration properties, reserved identifiers, and contract methods for persistence.
- AppConfigData: Application-level default implementation with built-in defaults, group annotations, and storage-specific overrides.
- Concrete Implementations:
  - DefaultConfigData (Default): File-based JSON persistence with explicit path resolution and converters.
  - DefaultConfigData (Fast): Registry-backed persistence using a pack registry for performance.
- Attributes:
  - ConfigGroupAttribute: Groups properties and provides localization keys for display and ordering.
  - AIClientConfigAttribute: Marks properties that apply only to a specific AI client type.
  - ConfigIgnoreAttribute: Hides properties from UI and serialization.
- Converters:
  - ConfigDataBaseConverter: Polymorphic discriminator-based deserialization.
  - GuidConverter: String and byte-array GUID handling.
  - DirectoryInfoConverter: Directory path serialization/deserialization.

**Section sources**
- [Config.cs:23-198](file://src/SiliconLife.Core/Config/Config.cs#L23-L198)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)
- [DefaultConfigData.cs (Default):24-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L125)
- [DefaultConfigData.cs (Fast):25-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L76)
- [ConfigGroupAttribute.cs:20-49](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L49)
- [AIClientConfigAttribute.cs:21-41](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L41)
- [ConfigIgnoreAttribute.cs:20-39](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L39)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-68](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L68)
- [DirectoryInfoConverter.cs:23-49](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L49)

## Architecture Overview
The configuration system centers on a singleton Config manager that delegates persistence to a ConfigDataBase implementation. The UI and tools read and write configuration via reflection and typed conversion, with localization keys driving display and validation messages.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Ctrl as "ConfigController"
participant VM as "ConfigViewModel"
participant Model as "AppConfigData"
participant Cfg as "Config"
participant Conv as "Converters"
UI->>Ctrl : GET /config
Ctrl->>Cfg : Data
Cfg-->>Ctrl : ConfigDataBase
Ctrl->>Model : Reflection over properties
Ctrl->>Conv : Apply converters
Ctrl-->>UI : Render grouped config with localization
UI->>Ctrl : POST /config/save {key,value}
Ctrl->>Model : Convert and set property
Ctrl->>Cfg : SaveConfig()
Cfg->>Model : SaveConfig()
Model-->>Cfg : Persisted
Cfg-->>Ctrl : Saved
Ctrl-->>UI : {success : true}
```

**Diagram sources**
- [ConfigController.cs:50-250](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L50-L250)
- [Config.cs:112-183](file://src/SiliconLife.Core/Config/Config.cs#L112-L183)
- [AppConfigData.cs:70-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L70-L76)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs#L16-L64)

## Detailed Component Analysis

### Config Manager
- Responsibilities:
  - Thread-safe access to configuration data using ReaderWriterLockSlim.
  - Centralized JSON options for camelCase naming, enum string conversion, and custom converters.
  - Lifecycle: Initialize, LoadConfig, SaveConfig, Reload, Dispose.
- Concurrency:
  - Read locks for Data and SaveConfig; write locks for LoadConfig and Initialize to prevent race conditions during state changes.
- Logging:
  - Emits info/error logs on load/save success/failure and updates global log level accordingly.

```mermaid
classDiagram
class Config {
-ILogger _logger
-Lazy~Config~ _instance
-ReaderWriterLockSlim _lock
-ConfigDataBase _data
-JsonSerializerOptions _jsonOptions
+Initialize(data)
+LoadConfig()
+SaveConfig()
+Reload()
+GetConfigPath() string
+Data : ConfigDataBase
+Dispose()
}
class ConfigDataBase {
<<abstract>>
+string ConfigType
+Guid CuratorGuid
+Language Language
+TimeSpan TickTimeout
+int MaxTimeoutCount
+TimeSpan WatchdogTimeout
+LogLevel MinimumLogLevel
+string AIClientType
+Dictionary~string,object~ AIConfig
+string GetConfigPath()
+bool ConfigExists()
+void LoadConfig()
+void SaveConfig()
}
class AppConfigData {
+string ConfigType
+Guid CuratorGuid
+Language Language
+TimeSpan TickTimeout
+int MaxTimeoutCount
+TimeSpan WatchdogTimeout
+LogLevel MinimumLogLevel
+string AIClientType
+Dictionary~string,object~ AIConfig
+int WebPort
+string WebSkin
+string UserNickname
+string GetConfigPath()
+bool ConfigExists()
+void LoadConfig()
+void SaveConfig()
}
class DefaultConfigData_Default {
+string ConfigType
+DirectoryInfo DataDirectory
+string GetConfigPath()
+bool ConfigExists()
+void LoadConfig()
+void SaveConfig()
}
class DefaultConfigData_Fast {
+string ConfigType
+string GetConfigPath()
+bool ConfigExists()
+void LoadConfig()
+void SaveConfig()
}
Config --> ConfigDataBase : "holds"
ConfigDataBase <|-- AppConfigData
AppConfigData <|-- DefaultConfigData_Default
AppConfigData <|-- DefaultConfigData_Fast
```

**Diagram sources**
- [Config.cs:23-198](file://src/SiliconLife.Core/Config/Config.cs#L23-L198)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)
- [DefaultConfigData.cs (Default):24-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L125)
- [DefaultConfigData.cs (Fast):25-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L76)

**Section sources**
- [Config.cs:23-198](file://src/SiliconLife.Core/Config/Config.cs#L23-L198)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)

### Attribute-Based Configuration Mapping
- ConfigGroupAttribute:
  - Associates a property with a group key, optional display/description localization keys, and ordering.
  - Used by UI to group and sort configuration items.
- AIClientConfigAttribute:
  - Marks properties that apply only to a specific AI client type; UI uses DependsOn to show/hide items.
- ConfigIgnoreAttribute:
  - Hides properties from UI and serialization; useful for internal identifiers and system-reserved values.

```mermaid
classDiagram
class ConfigGroupAttribute {
+string GroupKey
+int Order
+string DescriptionKey
+string DisplayNameKey
}
class AIClientConfigAttribute {
+string ClientType
+int Order
}
class ConfigIgnoreAttribute {
+string Reason
}
class ConfigDataBase {
<<abstract>>
}
ConfigDataBase ..> ConfigGroupAttribute : "annotates properties"
ConfigDataBase ..> AIClientConfigAttribute : "annotates properties"
ConfigDataBase ..> ConfigIgnoreAttribute : "annotates properties"
```

**Diagram sources**
- [ConfigGroupAttribute.cs:20-49](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L49)
- [AIClientConfigAttribute.cs:21-41](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L41)
- [ConfigIgnoreAttribute.cs:20-39](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L39)
- [ConfigDataBase.cs:24-95](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L24-L95)

**Section sources**
- [ConfigGroupAttribute.cs:20-49](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L49)
- [AIClientConfigAttribute.cs:21-41](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L41)
- [ConfigIgnoreAttribute.cs:20-39](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L39)
- [ConfigDataBase.cs:24-95](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L24-L95)

### Type Conversion Mechanisms
- Enum and GUID:
  - System.Text.Json.JsonStringEnumConverter and a custom GuidConverter support string and byte-array GUIDs.
- Polymorphic Config:
  - ConfigDataBaseConverter reads a discriminator field and dispatches to registered concrete types.
- DirectoryInfo:
  - DirectoryInfoConverter serializes to full path string and deserializes from string.
- Web Controller Conversion:
  - ConfigController performs targeted conversions for primitive types, enums, dictionaries, and special types, returning localized error messages for invalid inputs.

```mermaid
flowchart TD
Start(["Deserialize JSON"]) --> CheckDiscriminator["Check 'configType' discriminator"]
CheckDiscriminator --> |Found| ResolveType["Resolve concrete type"]
CheckDiscriminator --> |Missing| ThrowMissing["Throw JsonException"]
ResolveType --> Deserialize["Deserialize with concrete type"]
Deserialize --> ApplyConverters["Apply registered converters<br/>GuidConverter, DirectoryInfoConverter, EnumConverter"]
ApplyConverters --> End(["Config instance ready"])
ThrowMissing --> End
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:48-76](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L76)
- [GuidConverter.cs:32-68](file://src/SiliconLife.Core/Config/GuidConverter.cs#L32-L68)
- [DirectoryInfoConverter.cs:29-49](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L29-L49)
- [Config.cs:78-88](file://src/SiliconLife.Core/Config/Config.cs#L78-L88)

**Section sources**
- [Config.cs:78-88](file://src/SiliconLife.Core/Config/Config.cs#L78-L88)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-68](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L68)
- [DirectoryInfoConverter.cs:23-49](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L49)
- [ConfigController.cs:100-239](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L100-L239)

### Configuration Loading and Persistence
- Default Implementation:
  - Resolves config.json path from base or current directory, loads JSON with custom converters, and copies values into the current instance.
- Fast Implementation:
  - Persists to a registry-backed pack using a key; load and save operations are delegated to the registry.
- Save and Reload:
  - SaveConfig serializes the current instance to JSON or registry depending on implementation.
  - Reload is an alias for LoadConfig followed by logging.

```mermaid
sequenceDiagram
participant App as "App Startup"
participant Cfg as "Config"
participant Impl as "DefaultConfigData/FastConfigData"
App->>Cfg : Initialize(Impl)
App->>Cfg : LoadConfig()
Cfg->>Impl : GetConfigPath()
Cfg->>Impl : LoadConfig()
Impl-->>Cfg : Loaded values
App->>Cfg : SaveConfig()
Cfg->>Impl : SaveConfig()
Impl-->>Cfg : Persisted
```

**Diagram sources**
- [Config.cs:59-193](file://src/SiliconLife.Core/Config/Config.cs#L59-L193)
- [DefaultConfigData.cs (Default):60-124](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L60-L124)
- [DefaultConfigData.cs (Fast):38-75](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L75)

**Section sources**
- [DefaultConfigData.cs (Default):37-124](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L37-L124)
- [DefaultConfigData.cs (Fast):32-75](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L32-L75)
- [Config.cs:59-193](file://src/SiliconLife.Core/Config/Config.cs#L59-L193)

### Runtime Configuration Updates
- Web UI:
  - ConfigController handles save requests, validates and converts values, applies changes to AppConfigData, persists via Config, and returns success or localized error messages.
- AI Client Configuration:
  - Special handling for AIConfig dictionary updates and filtering based on the selected AI client’s supported keys.
- Tool Access:
  - ConfigTool exposes curated actions to read configuration programmatically for authorized callers.

```mermaid
sequenceDiagram
participant User as "User"
participant View as "ConfigView"
participant Ctrl as "ConfigController"
participant Cfg as "Config"
participant Data as "AppConfigData"
User->>View : Edit property
View->>Ctrl : POST /config/save {key,value}
Ctrl->>Data : Convert and set property
alt AIConfig item
Ctrl->>Data : Update AIConfig dictionary
end
Ctrl->>Cfg : SaveConfig()
Cfg->>Data : SaveConfig()
Ctrl-->>View : {success : true}
```

**Diagram sources**
- [ConfigController.cs:65-250](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L65-L250)
- [Config.cs:151-183](file://src/SiliconLife.Core/Config/Config.cs#L151-L183)
- [ConfigView.cs:60-116](file://src/SiliconLife.App/Web/Views/ConfigView.cs#L60-L116)

**Section sources**
- [ConfigController.cs:65-276](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L65-L276)
- [ConfigTool.cs:81-127](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L127)

### Multi-Language Configuration Support and Localization Integration
- Localization Keys:
  - ConfigGroupAttribute provides DisplayNameKey and DescriptionKey; ConfigController uses localization to resolve display names and descriptions.
- Enum Display Names:
  - For Language and LogLevel enums, localized display names are resolved via the localization manager.
- UI Rendering:
  - ConfigView renders localized labels and placeholders using localization resources.

```mermaid
flowchart TD
A["Property with ConfigGroupAttribute"] --> B["Get DisplayNameKey/DescriptionKey"]
B --> C["LocalizationManager resolves display name/description"]
C --> D["Rendered in ConfigView"]
E["Enum property"] --> F["Resolve localized enum display names"]
F --> D
```

**Diagram sources**
- [ConfigGroupAttribute.cs:25-40](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L25-L40)
- [ConfigController.cs:304-397](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L304-L397)
- [DefaultLocalizationBase.cs:2474-2490](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2474-L2490)
- [EnUS.cs:750-769](file://src/SiliconLife.Common/Localization/EnUS.cs#L750-L769)

**Section sources**
- [ConfigController.cs:284-462](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L284-L462)
- [DefaultLocalizationBase.cs:2002-2498](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2002-L2498)
- [EnUS.cs:750-769](file://src/SiliconLife.Common/Localization/EnUS.cs#L750-L769)

### Configuration Validation and Type Conversion
- Validation:
  - ConfigController validates presence of keys, checks writability, and parses values according to property types.
  - Returns localized error messages for unsupported types, invalid conversions, and malformed JSON.
- Conversion:
  - Supports string, numeric, boolean, GUID, TimeSpan, DateTime, enum, DirectoryInfo, and Dictionary<string, object>.
- AI Config Filtering:
  - When updating AIConfig, only keys supported by the selected AI client are retained.

**Section sources**
- [ConfigController.cs:100-239](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L100-L239)
- [ConfigController.cs:209-227](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L209-L227)

### Configuration Migration Strategies, Version Compatibility, and Backward Compatibility
- Polymorphic Discriminator:
  - ConfigDataBaseConverter uses a discriminator field to select the correct concrete type during deserialization, enabling versioned configurations to evolve without breaking older readers by introducing new configType values.
- Registration:
  - Concrete types must be registered with ConfigDataBaseConverter.RegisterConfigType prior to deserialization.
- Backward Compatibility:
  - New properties can be added to concrete implementations with defaults; missing properties in older JSON will be populated by defaults during deserialization.
- Migration:
  - To migrate, register the new configType and provide a compatible concrete implementation; existing JSON can be read by selecting the appropriate type.

**Section sources**
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)

### Security, Sensitive Data Handling, and Encrypted Configuration Storage
- Sensitive Data Handling:
  - No built-in encryption for configuration storage is present in the configuration system. Encryption of secrets should be implemented at the application layer when persisting sensitive values.
- Encrypted Storage:
  - The repository includes a code encryption utility that demonstrates secure encryption/decryption patterns. While not used by the configuration system, it can serve as a model for protecting sensitive configuration values if needed.
- Recommendations:
  - For sensitive configuration values, consider encrypting at rest and decrypting at runtime.
  - Restrict file system permissions for config.json and registry-backed stores.
  - Avoid logging sensitive values.

**Section sources**
- [CodeEncryption.cs:94-125](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L94-L125)

## Dependency Analysis
- Config depends on:
  - ConfigDataBase for the active configuration instance.
  - Custom converters for JSON serialization/deserialization.
- ConfigController depends on:
  - Config.Instance for runtime data.
  - AppConfigData for property reflection and conversion.
  - Localization for display and error messages.
- Concrete implementations depend on:
  - File system or registry for persistence.

```mermaid
graph LR
Config["Config.cs"] --> CDB["ConfigDataBase.cs"]
Config --> Conv["Converters"]
Conv --> CDC["ConfigDataBaseConverter.cs"]
Conv --> GUC["GuidConverter.cs"]
Conv --> DIC["DirectoryInfoConverter.cs"]
CDB --> ACD["AppConfigData.cs"]
ACD --> DCD_D["DefaultConfigData.cs (Default)"]
ACD --> DCD_F["DefaultConfigData.cs (Fast)"]
CC["ConfigController.cs"] --> CDB
CC --> LOC["DefaultLocalizationBase.cs"]
CC --> ENUS["EnUS.cs"]
CC --> CVM["ConfigViewModel.cs"]
```

**Diagram sources**
- [Config.cs:23-89](file://src/SiliconLife.Core/Config/Config.cs#L23-L89)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [AppConfigData.cs:23-76](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L76)
- [DefaultConfigData.cs (Default):24-125](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L125)
- [DefaultConfigData.cs (Fast):25-76](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L76)
- [ConfigController.cs:22-671](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L22-L671)
- [DefaultLocalizationBase.cs:2474-2490](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2474-L2490)
- [EnUS.cs:750-769](file://src/SiliconLife.Common/Localization/EnUS.cs#L750-L769)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs#L16-L64)

**Section sources**
- [Config.cs:23-198](file://src/SiliconLife.Core/Config/Config.cs#L23-L198)
- [ConfigController.cs:22-671](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L22-L671)

## Performance Considerations
- Concurrency:
  - ReaderWriterLockSlim allows multiple concurrent readers and exclusive writes, minimizing contention during frequent reads and occasional writes.
- Serialization Options:
  - Indented output and preserved references improve readability and graph fidelity but increase file size; adjust for production environments if needed.
- Converter Efficiency:
  - Custom converters are lightweight; ensure only necessary converters are registered.
- Persistence Strategy:
  - Fast implementation uses a registry-backed pack for improved performance; choose the appropriate implementation per deployment needs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Load/Save Failures:
  - Config emits error logs on failures and throws exceptions; check logs for the specific path and cause.
- Invalid Requests:
  - ConfigController returns localized error messages for missing parameters, unknown actions, and conversion failures.
- Unsupported Types:
  - If a property type is not supported, the controller returns an error indicating unsupported type.
- AI Config Issues:
  - Only supported keys for the selected AI client are accepted; ensure AIClientType matches a known client and keys align with the client’s metadata.

**Section sources**
- [Config.cs:135-144](file://src/SiliconLife.Core/Config/Config.cs#L135-L144)
- [ConfigController.cs:73-98](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L73-L98)
- [ConfigController.cs:235-239](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L235-L239)
- [DefaultLocalizationBase.cs:2015-2042](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2015-L2042)

## Conclusion
The configuration system provides a robust, extensible, and localized JSON-based framework. It leverages attributes for grouping and visibility, custom converters for type safety, and a singleton manager for thread-safe access. With polymorphic support and clear separation between data and persistence, it enables versioning, localization, and performance-tuned storage strategies while offering clear validation and error reporting.

## Appendices
- Attribute Reference
  - ConfigGroupAttribute: Grouping, ordering, and localization keys.
  - AIClientConfigAttribute: Client-type scoping for properties.
  - ConfigIgnoreAttribute: Hidden properties.
- Converter Reference
  - ConfigDataBaseConverter: Polymorphic discriminator-based deserialization.
  - GuidConverter: String and byte-array GUID handling.
  - DirectoryInfoConverter: Directory path serialization/deserialization.

[No sources needed since this section summarizes previously cited material]