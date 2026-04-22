# Configuration Tools

<cite>
**Referenced Files in This Document**
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document describes the Configuration Tools subsystem that manages system configuration settings across the SiliconLife platform. It covers configuration reading, updating, validation, and persistence mechanisms. It also documents parameter schemas for configuration operations, validation rules, default values, configuration categories, and integration with the central configuration management system. Practical examples illustrate dynamic configuration updates, configuration backup/restore, and integration with the web UI and CLI-like tooling.

## Project Structure
The configuration system spans several assemblies:
- Core configuration abstractions and converters live in the core library.
- Default configuration implementation and web controller reside in the default implementation.
- A CLI-like tool enables administrators to inspect configuration at runtime.

```mermaid
graph TB
subgraph "Core Library"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CGA["ConfigGroupAttribute.cs"]
CIA["ConfigIgnoreAttribute.cs"]
ACIA["AIClientConfigAttribute.cs"]
CDC["ConfigDataBaseConverter.cs"]
GUC["GuidConverter.cs"]
DIC["DirectoryInfoConverter.cs"]
end
subgraph "Default Implementation"
DCD["DefaultConfigData.cs"]
CT["ConfigTool.cs"]
CC["ConfigController.cs"]
CVM["ConfigViewModel.cs"]
PRG["Program.cs"]
end
CFG --> CDB
CDB --> DCD
CT --> CFG
CC --> CFG
CC --> DCD
PRG --> CFG
PRG --> DCD
CFG --> CDC
CFG --> GUC
CFG --> DIC
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)

## Core Components
- Central configuration manager: a singleton that loads, saves, and reloads configuration data.
- Configuration data abstraction: an abstract base class defining typed configuration properties and persistence hooks.
- Default configuration implementation: concrete implementation with defaults and JSON serialization/deserialization.
- Web configuration controller: exposes a UI and API for reading/writing configuration, including AI client-specific settings.
- CLI-like configuration tool: allows administrators to read configuration groups, fields, and enum values.
- Configuration attributes and converters: define grouping, visibility, polymorphism, and JSON conversion behavior.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)

## Architecture Overview
The configuration system follows a layered design:
- Application bootstraps the configuration manager and registers the default configuration type.
- The configuration manager delegates persistence to the configuration data implementation.
- The web controller reads configuration metadata and values, validates inputs, and persists changes.
- The CLI-like tool enumerates configuration groups and fields and respects visibility attributes.

```mermaid
sequenceDiagram
participant Boot as "Program.cs"
participant CfgMgr as "Config (singleton)"
participant CfgData as "DefaultConfigData"
participant Web as "ConfigController"
participant Tool as "ConfigTool"
Boot->>CfgMgr : Initialize(DefaultConfigData)
Boot->>CfgMgr : LoadConfig()
CfgMgr->>CfgData : LoadConfig()
Note over CfgMgr,CfgData : JSON deserialization with converters
Web->>CfgMgr : Data (runtime values)
Web->>CfgData : SaveConfig() (on change)
CfgMgr->>CfgData : SaveConfig()
Tool->>CfgMgr : Data (runtime values)
Tool->>Tool : Enumerate groups/fields (respect attributes)
```

**Diagram sources**
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)
- [Config.cs:42-113](file://src/SiliconLife.Core/Config/Config.cs#L42-L113)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [ConfigTool.cs:77-202](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L77-L202)

## Detailed Component Analysis

### Central Configuration Manager (Config)
- Singleton pattern with lazy initialization.
- Exposes Data for runtime access and provides LoadConfig/SaveConfig/Reload methods.
- Uses System.Text.Json with custom converters for enums, GUIDs, DirectoryInfo, and polymorphic ConfigDataBase.

Validation and error handling:
- Wraps persistence operations in try/catch and logs errors.
- Reloading triggers a fresh load from disk.

Persistence:
- Delegates to ConfigDataBase.LoadConfig/SaveConfig.
- Uses camelCase naming policy and indented output.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

### Configuration Data Abstraction (ConfigDataBase)
- Defines abstract properties for all configuration keys.
- Provides ConfigType discriminator for polymorphic deserialization.
- Exposes GetConfigPath, LoadConfig, SaveConfig for persistence.
- Uses attributes to categorize and hide properties.

Categories and defaults:
- Basic: DataDirectory, Language.
- Runtime: TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinimumLogLevel.
- AI: AIClientType, AIConfig.
- User: UserNickname.
- Web: WebPort, AllowIntranet, WebSkin (in DefaultConfigData).

Reserved identifiers:
- UserGuid and BroadcastChannelGuid are fixed constants.

**Section sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)

### Default Configuration Implementation (DefaultConfigData)
- Implements ConfigDataBase with concrete defaults and property setters.
- Determines configuration file path by probing base directory and current directory.
- Deserializes JSON with converters and merges values into the current instance.
- Serializes JSON with the same converters and writes to disk.

Defaults:
- DataDirectory: "./data".
- Language: Language.ZhCN.
- TickTimeout: 10 minutes.
- MaxTimeoutCount: 3.
- WatchdogTimeout: 10 minutes.
- MinimumLogLevel: LogLevel.Trace.
- AIClientType: "OllamaClient".
- AIConfig: endpoint, model, temperature, maxTokens.
- WebPort: 8080.
- AllowIntranet: false.
- WebSkin: null (resolved later).
- UserNickname: "User".

**Section sources**
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)

### Web Configuration Controller (ConfigController)
- Serves the configuration UI and handles AJAX save requests.
- Validates incoming parameters and converts values to target types.
- Handles special cases:
  - AIConfig_ prefixed keys for dictionary entries.
  - Dictionary<string, object> parsing with filtering for AI client-specific keys.
  - Enum display names localized via localization manager.
  - AIClient discovery and metadata-driven rendering.

Save validation rules:
- Rejects missing or empty keys.
- Rejects unknown properties or non-writable properties.
- Converts values based on property type (string, int, long, double, bool, guid, timespan, datetime, directoryinfo, enum, dictionary).
- For dictionaries, parses JSON and filters unsupported keys for AIConfig based on the selected AI client.

Persistence:
- Applies validated values to the configuration instance and calls Config.Instance.SaveConfig().

**Section sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

### CLI-like Configuration Tool (ConfigTool)
- A tool accessible only to the Silicon Curator.
- Actions:
  - get_all: prints all configuration fields grouped by category.
  - get_group: prints fields in a specific group.
  - get_field: prints a single field’s value and description.
  - get_enum_values: lists all enum values for an enum field.
- Respects attributes:
  - Ignores fields marked with ConfigIgnoreAttribute.
  - Uses ConfigGroupAttribute for grouping and description keys.

Parameter schema:
- action: required, one of get_all, get_group, get_field, get_enum_values.
- group: required for get_group.
- field: required for get_field.
- enum_field: required for get_enum_values.

**Section sources**
- [ConfigTool.cs:44-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L44-L96)
- [ConfigTool.cs:98-202](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L98-L202)

### Configuration Attributes and Converters
- ConfigGroupAttribute: groups properties and provides ordering and localization keys.
- ConfigIgnoreAttribute: hides properties from UI and tooling.
- AIClientConfigAttribute: marks properties specific to a given AI client type.
- ConfigDataBaseConverter: polymorphic deserialization based on discriminator.
- GuidConverter: supports string and byte-array GUID formats.
- DirectoryInfoConverter: serializes directory paths as strings.

**Section sources**
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)

### Bootstrapping and Integration
- Program registers the default configuration type with the polymorphic converter.
- Initializes Config singleton with DefaultConfigData and loads configuration.
- Integrates configuration with logging, storage, and web server startup.

**Section sources**
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

## Architecture Overview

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
+DataDirectory
+CuratorGuid
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+AIClientType
+AIConfig
+UserNickname
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class DefaultConfigData {
+ConfigType
+DataDirectory
+Language
+TickTimeout
+MaxTimeoutCount
+WatchdogTimeout
+MinimumLogLevel
+AIClientType
+AIConfig
+WebPort
+AllowIntranet
+WebSkin
+UserNickname
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class ConfigTool {
+Name
+Description
+GetParameterSchema()
+Execute(callerId, parameters)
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
Config --> ConfigDataBase : "manages"
DefaultConfigData --|> ConfigDataBase : "implements"
ConfigTool --> Config : "reads Data"
ConfigController --> Config : "reads/writes Data"
ConfigController --> DefaultConfigData : "casts Data"
ConfigController --> ConfigViewModel : "renders"
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

## Detailed Component Analysis

### Parameter Schema for ConfigTool
- action: required string, one of get_all, get_group, get_field, get_enum_values.
- group: string, required for get_group.
- field: string, required for get_field.
- enum_field: string, required for get_enum_values.

Validation rules:
- Missing required parameters produce failure responses.
- Unknown actions are rejected.
- get_field/get_enum_values require existing properties and respect ConfigIgnoreAttribute.

**Section sources**
- [ConfigTool.cs:44-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L44-L96)

### Validation Rules in ConfigController
- Rejects empty or invalid keys.
- Rejects non-existent or non-writable properties.
- Converts values according to property type with explicit parsing failures reported.
- For dictionaries, parses JSON and filters unsupported keys for AIConfig based on the selected AI client.

**Section sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)

### Configuration Categories and Defaults
- Basic: DataDirectory, Language.
- Runtime: TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinimumLogLevel.
- AI: AIClientType, AIConfig.
- User: UserNickname.
- Web: WebPort, AllowIntranet, WebSkin.

Defaults are defined in DefaultConfigData.

**Section sources**
- [ConfigDataBase.cs:29-110](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L29-L110)
- [DefaultConfigData.cs:29-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L29-L110)

### Dynamic Configuration Updates
- Web UI: Save() applies validated values and persists immediately.
- CLI tool: get_all/get_group/get_field/get_enum_values read current runtime values.
- Example flow:
  - User edits a field in the web UI.
  - ConfigController validates and converts the value.
  - ConfigController updates the property and calls Config.Instance.SaveConfig().
  - Subsequent reads reflect the updated value.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Ctrl as "ConfigController"
participant Cfg as "Config"
participant Data as "DefaultConfigData"
UI->>Ctrl : POST /config/save {key, value}
Ctrl->>Ctrl : validate & convert
Ctrl->>Data : set property
Ctrl->>Cfg : SaveConfig()
Cfg->>Data : SaveConfig()
Ctrl-->>UI : {success}
```

**Diagram sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [Config.cs:92-104](file://src/SiliconLife.Core/Config/Config.cs#L92-L104)
- [DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

### Configuration Backup and Restore
- Backup: Read current configuration via ConfigTool or ConfigController and write to a separate file.
- Restore: Deserialize the backup into a temporary ConfigDataBase instance, apply to the running Config.Instance, and persist.
- Notes:
  - Use Config.Instance.Reload() to refresh runtime values from disk.
  - Ensure the backup includes the discriminator (ConfigType) for polymorphic configurations.

**Section sources**
- [ConfigTool.cs:98-113](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L98-L113)
- [Config.cs:109-113](file://src/SiliconLife.Core/Config/Config.cs#L109-L113)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)

### Integration with Central Configuration Management
- Program initializes Config with DefaultConfigData and loads configuration at startup.
- ConfigManager delegates persistence to ConfigDataBase implementations.
- Web UI and CLI tool both read from Config.Instance.Data.

**Section sources**
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)
- [Config.cs:42-113](file://src/SiliconLife.Core/Config/Config.cs#L42-L113)

## Dependency Analysis

```mermaid
graph LR
PRG["Program.cs"] --> CFG["Config.cs"]
PRG --> DCD["DefaultConfigData.cs"]
CFG --> CDB["ConfigDataBase.cs"]
CFG --> CDC["ConfigDataBaseConverter.cs"]
CFG --> GUC["GuidConverter.cs"]
CFG --> DIC["DirectoryInfoConverter.cs"]
CC["ConfigController.cs"] --> CFG
CC --> DCD
CT["ConfigTool.cs"] --> CFG
```

**Diagram sources**
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)

**Section sources**
- [Program.cs:36-46](file://src/SiliconLife.Default/Program.cs#L36-L46)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigController.cs:19-625](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L625)
- [ConfigTool.cs:25-260](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L260)

## Performance Considerations
- JSON serialization/deserialization occurs on save/load; consider batching updates to reduce IO.
- Large dictionary configurations (e.g., AIConfig) should be filtered and validated before persistence.
- Reflection-based enumeration in tools and controllers is acceptable for infrequent operations but avoid repeated reflection in hot paths.

## Troubleshooting Guide
Common issues and resolutions:
- Unknown action in ConfigTool: Verify action parameter matches get_all, get_group, get_field, or get_enum_values.
- Field not found: Ensure the property exists and is readable; check ConfigIgnoreAttribute.
- Enum conversion failure: Confirm the enum value exists for the target enum type.
- Dictionary parsing error: Validate JSON format and supported keys for the selected AI client.
- Save failed: Check file permissions and disk availability; review logs for exceptions.

**Section sources**
- [ConfigTool.cs:77-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L77-L96)
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [Config.cs:75-104](file://src/SiliconLife.Core/Config/Config.cs#L75-L104)

## Conclusion
The Configuration Tools subsystem provides a robust, extensible mechanism for managing system configuration. It supports categorized properties, strong typing, JSON persistence, and both web UI and CLI access. The design emphasizes safety through validation, attribute-driven visibility, and polymorphic configuration support. Administrators can dynamically update settings, back up and restore configurations, and integrate seamlessly with the central configuration management system.

## Appendices

### Configuration Categories and Defaults
- Basic: DataDirectory (default "./data"), Language (default Language.ZhCN).
- Runtime: TickTimeout (default 10 min), MaxTimeoutCount (default 3), WatchdogTimeout (default 10 min), MinimumLogLevel (default Trace).
- AI: AIClientType (default "OllamaClient"), AIConfig (endpoint, model, temperature, maxTokens).
- User: UserNickname (default "User").
- Web: WebPort (default 8080), AllowIntranet (default false), WebSkin (resolved dynamically).

**Section sources**
- [ConfigDataBase.cs:29-110](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L29-L110)
- [DefaultConfigData.cs:29-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L29-L110)

### Parameter Schema Reference
- ConfigTool:
  - action: required string, one of get_all, get_group, get_field, get_enum_values.
  - group: string, required for get_group.
  - field: string, required for get_field.
  - enum_field: string, required for get_enum_values.

**Section sources**
- [ConfigTool.cs:44-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L44-L96)