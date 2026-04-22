# Default Configuration Implementation

<cite>
**Referenced Files in This Document**
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [GuidConverter.cs](file://src/SiliconLife.Core/Config/GuidConverter.cs)
- [DirectoryInfoConverter.cs](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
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
This document explains the DefaultConfigData implementation that provides concrete configuration storage and retrieval for the SiliconLife Collective platform. It details how DefaultConfigData extends the abstract ConfigDataBase to define a complete configuration schema, how built-in configuration groups organize properties, and how attribute-based configuration management controls UI exposure and validation. It also covers the configuration file structure, default values, environment-specific overrides, and integration with the default implementation project and the core configuration system.

## Project Structure
The configuration system spans two projects:
- SiliconLife.Core: Defines the abstract configuration contract, attributes, converters, and the central Config manager.
- SiliconLife.Default: Provides the concrete DefaultConfigData implementation and integrates it into the application lifecycle.

```mermaid
graph TB
subgraph "SiliconLife.Core"
A["ConfigDataBase.cs"]
B["Config.cs"]
C["ConfigGroupAttribute.cs"]
D["ConfigIgnoreAttribute.cs"]
E["ConfigDataBaseConverter.cs"]
F["GuidConverter.cs"]
G["DirectoryInfoConverter.cs"]
H["AIClientConfigAttribute.cs"]
end
subgraph "SiliconLife.Default"
I["DefaultConfigData.cs"]
J["Program.cs"]
K["ConfigController.cs"]
end
A --> I
B --> J
C --> I
D --> I
E --> B
F --> B
G --> B
H --> K
I --> J
I --> K
```

**Diagram sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)

**Section sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)

## Core Components
- ConfigDataBase: Abstract base defining the configuration contract, including polymorphic discriminator ConfigType, reserved identifiers, and abstract properties for core settings.
- DefaultConfigData: Concrete implementation providing default values, file path resolution, JSON serialization/deserialization, and environment-specific overrides.
- Config: Singleton manager coordinating initialization, load/save operations, and delegating to the underlying ConfigDataBase instance.
- Attributes: ConfigGroupAttribute and ConfigIgnoreAttribute control UI grouping and visibility; AIClientConfigAttribute scopes properties to specific AI client types.
- Converters: Custom JSON converters enable robust serialization of complex types and polymorphic configuration deserialization.

**Section sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)

## Architecture Overview
The configuration system follows a layered design:
- Abstract contract (ConfigDataBase) defines the schema and operations.
- Concrete implementation (DefaultConfigData) provides defaults and persistence.
- Central manager (Config) orchestrates initialization and delegates IO operations.
- Attributes and converters enable UI-driven editing and robust serialization.
- Integration (Program.cs) registers the concrete type and initializes the system.
- Web UI (ConfigController) exposes configuration editing capabilities.

```mermaid
classDiagram
class ConfigDataBase {
+string ConfigType
+DirectoryInfo DataDirectory
+Guid CuratorGuid
+Language Language
+TimeSpan TickTimeout
+int MaxTimeoutCount
+TimeSpan WatchdogTimeout
+LogLevel MinimumLogLevel
+Guid UserGuid
+Guid BroadcastChannelGuid
+string UserNickname
+string AIClientType
+Dictionary~string,object~ AIConfig
+GetConfigPath() string
+LoadConfig() void
+SaveConfig() void
}
class DefaultConfigData {
+string ConfigType
+DirectoryInfo DataDirectory
+Guid CuratorGuid
+Language Language
+TimeSpan TickTimeout
+int MaxTimeoutCount
+TimeSpan WatchdogTimeout
+LogLevel MinimumLogLevel
+string UserNickname
+string AIClientType
+Dictionary~string,object~ AIConfig
+int WebPort
+bool AllowIntranet
+string WebSkin
+GetConfigPath() string
+LoadConfig() void
+SaveConfig() void
}
class Config {
-ConfigDataBase _data
+Initialize(data) void
+GetConfigPath() string
+LoadConfig() void
+SaveConfig() void
+Reload() void
}
ConfigDataBase <|-- DefaultConfigData
Config --> ConfigDataBase : "delegates"
```

**Diagram sources**
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

## Detailed Component Analysis

### DefaultConfigData: Concrete Configuration Implementation
DefaultConfigData extends ConfigDataBase to provide:
- Concrete defaults for all abstract properties.
- Environment-aware configuration file discovery and persistence.
- Robust JSON serialization with custom converters for complex types.
- Additional web-specific properties (WebPort, AllowIntranet, WebSkin).

Key behaviors:
- ConfigType is set to a concrete discriminator to support polymorphic deserialization.
- Defaults include language selection, runtime timeouts, logging level, AI client type, and AI configuration dictionary with sensible defaults.
- File path resolution prefers the application base directory and falls back to the current working directory.
- LoadConfig reads JSON, applies converters, and merges values into the current instance.
- SaveConfig writes JSON with the same converters and naming policy.

```mermaid
sequenceDiagram
participant App as "Program.cs"
participant ConfigMgr as "Config (Config.cs)"
participant Impl as "DefaultConfigData"
participant FS as "File System"
App->>ConfigMgr : Initialize(new DefaultConfigData())
App->>ConfigMgr : LoadConfig()
ConfigMgr->>Impl : GetConfigPath()
Impl->>FS : Read config.json
FS-->>Impl : JSON content
Impl->>Impl : Deserialize with converters
Impl-->>ConfigMgr : Loaded instance
ConfigMgr-->>App : Ready
App->>ConfigMgr : SaveConfig()
ConfigMgr->>Impl : SaveConfig()
Impl->>Impl : Serialize with converters
Impl->>FS : Write config.json
FS-->>Impl : OK
Impl-->>ConfigMgr : Done
ConfigMgr-->>App : Saved
```

**Diagram sources**
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)
- [Config.cs:67-104](file://src/SiliconLife.Core/Config/Config.cs#L67-L104)
- [DefaultConfigData.cs:125-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L125-L192)

**Section sources**
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Config.cs:67-104](file://src/SiliconLife.Core/Config/Config.cs#L67-L104)

### Configuration Schema and Built-in Groups
DefaultConfigData organizes properties into logical groups using ConfigGroupAttribute:
- Basic: DataDirectory, Language
- Runtime: TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinimumLogLevel
- User: UserNickname
- AI: AIClientType, AIConfig
- Web: WebPort, AllowIntranet, WebSkin

Hidden properties (marked with ConfigIgnoreAttribute) are excluded from UI editing, including ConfigType and CuratorGuid.

```mermaid
flowchart TD
Start(["Load Configuration"]) --> Resolve["Resolve config.json path"]
Resolve --> Exists{"File exists?"}
Exists --> |No| Defaults["Use default values"]
Exists --> |Yes| Read["Read JSON"]
Read --> Convert["Apply converters<br/>GuidConverter<br/>DirectoryInfoConverter<br/>ConfigDataBaseConverter"]
Convert --> Merge["Merge into current instance"]
Merge --> Save["Optionally save after edits"]
Defaults --> Save
Save --> End(["Ready"])
```

**Diagram sources**
- [DefaultConfigData.cs:112-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L112-L192)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)

**Section sources**
- [ConfigDataBase.cs:24-107](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L24-L107)
- [DefaultConfigData.cs:24-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L110)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

### Attribute-Based Configuration Management
- ConfigGroupAttribute: Assigns properties to named groups, orders them, and provides localization keys for display names and descriptions.
- ConfigIgnoreAttribute: Hides properties from the UI (e.g., internal identifiers).
- AIClientConfigAttribute: Associates properties with a specific AI client type for conditional display in the UI.

These attributes are consumed by the web configuration controller to build the UI, filter properties, and present AI-specific options.

**Section sources**
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigController.cs:281-444](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L281-L444)

### Configuration File Structure and Defaults
- File location: config.json resolved from the application base directory or current working directory.
- Serialization: camelCase property names, indented output, and custom converters for enums, Guid, DirectoryInfo, and polymorphic ConfigDataBase.
- Defaults:
  - DataDirectory: "./data"
  - Language: Language.ZhCN
  - TickTimeout: 10 minutes
  - MaxTimeoutCount: 3
  - WatchdogTimeout: 10 minutes
  - MinimumLogLevel: LogLevel.Trace
  - AIClientType: "OllamaClient"
  - AIConfig: endpoint, model, temperature, maxTokens
  - WebPort: 8080
  - AllowIntranet: false
  - WebSkin: null
  - UserNickname: "User"

Environment-specific overrides:
- The configuration file is read from the application base directory first; if not found, it falls back to the current working directory. This allows deployment scenarios where the working directory differs from the executable location.

**Section sources**
- [DefaultConfigData.cs:112-123](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L112-L123)
- [DefaultConfigData.cs:130-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L192)

### Defining Custom Configuration Properties
To add a new property with UI exposure:
1. Add a public property to DefaultConfigData with a ConfigGroupAttribute specifying the group, order, and localization keys.
2. Optionally add a ConfigIgnoreAttribute to hide internal properties.
3. The web controller will automatically discover the property via reflection, respecting the attributes.

Example property definition pattern:
- Property with ConfigGroupAttribute for grouping and ordering.
- Optional ConfigIgnoreAttribute for internal use.
- Default value assigned inline.

Note: The web controller filters out properties marked with ConfigIgnoreAttribute and builds UI groups based on ConfigGroupAttribute.

**Section sources**
- [DefaultConfigData.cs:24-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L110)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [ConfigController.cs:296-297](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L296-L297)

### Using Configuration Attributes
- ConfigGroupAttribute: Provides GroupKey, Order, DisplayNameKey, and DescriptionKey to control grouping and UI presentation.
- ConfigIgnoreAttribute: Marks properties as hidden from the UI.
- AIClientConfigAttribute: Associates properties with a specific AI client type for conditional rendering.

The web controller reads these attributes to:
- Build grouped UI forms.
- Populate enum dropdowns with localized display names.
- Filter AI-specific properties based on the selected AIClientType.

**Section sources**
- [ConfigController.cs:393-403](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L393-L403)
- [ConfigController.cs:407-412](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L407-L412)

### Implementing Configuration Validation
Validation occurs during save operations in the web controller:
- Type parsing: integers, longs, doubles, booleans, Guid, TimeSpan, DateTime, enums, and dictionaries.
- Dictionary values: parsed from JSON strings when the property type is Dictionary<string, object>.
- AIConfig filtering: when updating AIConfig, only keys supported by the selected AI client factory are retained.
- Error handling: localized error messages are returned for invalid requests, conversion failures, unsupported types, and save failures.

```mermaid
flowchart TD
Start(["Save Request"]) --> Parse["Parse JSON body"]
Parse --> Validate{"Has key and value?"}
Validate --> |No| ErrReq["Return invalid request error"]
Validate --> |Yes| FindProp["Find property by name"]
FindProp --> Exists{"Exists and writable?"}
Exists --> |No| ErrProp["Return property not found error"]
Exists --> |Yes| Cast["Parse value by property type"]
Cast --> Dict{"Is Dictionary?"}
Dict --> |Yes| ParseDict["Deserialize JSON string to Dictionary"]
Dict --> |No| Set["Set property value"]
ParseDict --> FilterAI{"Is AIConfig?"}
FilterAI --> |Yes| KeepSupported["Keep only supported keys"]
FilterAI --> |No| Set
KeepSupported --> Set
Set --> Save["Persist to config.json"]
Save --> Done(["Success"])
ErrReq --> Done
ErrProp --> Done
```

**Diagram sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [ConfigController.cs:192-231](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L192-L231)
- [ConfigController.cs:249-273](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L249-L273)

**Section sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [ConfigController.cs:192-231](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L192-L231)
- [ConfigController.cs:249-273](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L249-L273)

### Relationship with the Default Implementation Project
- Program.cs registers the concrete configuration type with the polymorphic converter and initializes the Config singleton with DefaultConfigData.
- The configuration instance is used to configure logging, storage, chat systems, ACL, and the web host.
- The web UI controller reads and updates the configuration, persisting changes to disk.

Integration highlights:
- Registration of config type: ConfigDataBaseConverter.RegisterConfigType("Default", typeof(DefaultConfigData)).
- Initialization and loading: Config.Instance.Initialize(new DefaultConfigData()) followed by LoadConfig().
- Runtime usage: Access to configuration values for system components and web server startup.

**Section sources**
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)
- [Program.cs:47-50](file://src/SiliconLife.Default/Program.cs#L47-L50)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

## Dependency Analysis
The configuration system exhibits low coupling and high cohesion:
- DefaultConfigData depends on ConfigDataBase for the contract and on custom converters for serialization.
- Config delegates all IO operations to the underlying ConfigDataBase instance.
- The web controller depends on attributes and converters to render and validate configuration.

```mermaid
graph LR
DefaultConfigData["DefaultConfigData.cs"] --> ConfigDataBase["ConfigDataBase.cs"]
DefaultConfigData --> GuidConverter["GuidConverter.cs"]
DefaultConfigData --> DirectoryInfoConverter["DirectoryInfoConverter.cs"]
DefaultConfigData --> ConfigDataBaseConverter["ConfigDataBaseConverter.cs"]
Config["Config.cs"] --> ConfigDataBase
Config --> ConfigDataBaseConverter
ConfigController["ConfigController.cs"] --> Config
ConfigController --> ConfigGroupAttribute["ConfigGroupAttribute.cs"]
ConfigController --> ConfigIgnoreAttribute["ConfigIgnoreAttribute.cs"]
Program["Program.cs"] --> Config
Program --> DefaultConfigData
```

**Diagram sources**
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [ConfigDataBase.cs:19-118](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L118)
- [GuidConverter.cs:24-69](file://src/SiliconLife.Core/Config/GuidConverter.cs#L24-L69)
- [DirectoryInfoConverter.cs:23-51](file://src/SiliconLife.Core/Config/DirectoryInfoConverter.cs#L23-L51)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)

**Section sources**
- [DefaultConfigData.cs:22-193](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L193)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)
- [Program.cs:41-44](file://src/SiliconLife.Default/Program.cs#L41-L44)

## Performance Considerations
- JSON serialization/deserialization uses camelCase and indented output; consider compact formatting for production environments if file size is a concern.
- Converter usage ensures robust parsing of complex types; avoid excessive writes by batching configuration updates.
- Reflection-based UI generation (property discovery) is acceptable for configuration pages; cache discovered metadata if frequent reloads occur.

## Troubleshooting Guide
Common issues and resolutions:
- Configuration load errors: The loader catches exceptions and logs a message; check the config.json path and format.
- Unknown config type during deserialization: Ensure the concrete type is registered with ConfigDataBaseConverter.RegisterConfigType.
- Conversion failures: The web controller returns localized error messages for unsupported types or invalid values; verify the submitted value matches the expected type.
- AIConfig filtering: Only supported keys are retained when saving AIConfig; confirm the selected AIClientType and factory availability.

**Section sources**
- [DefaultConfigData.cs:169-172](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L169-L172)
- [ConfigDataBaseConverter.cs:60-63](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L60-L63)
- [ConfigController.cs:114-116](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L114-L116)
- [ConfigController.cs:226-230](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L226-L230)

## Conclusion
DefaultConfigData delivers a robust, extensible configuration foundation by combining a strong abstract contract, concrete defaults, attribute-driven UI management, and reliable serialization. Its integration with the Config manager and the default implementation project enables seamless initialization, runtime usage, and web-based editing. Developers can extend the configuration surface by adding appropriately attributed properties and leveraging the existing converters and validation pipeline.