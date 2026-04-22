# Configuration API

<cite>
**Referenced Files in This Document**
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [ConfigGroupAttribute.cs](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
- [ConfigIgnoreAttribute.cs](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [EnUS.cs](file://src/SiliconLife.Default/Localization/EnUS.cs)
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
This document provides comprehensive API documentation for the Configuration Management endpoints. It covers:
- Retrieving current system configuration via GET endpoints
- Updating configuration via POST endpoints
- Configuration categories: AI clients (Ollama, DashScope), storage settings, and system preferences
- JSON schemas, validation rules, and restart requirements
- Configuration persistence, default values, and environment-specific overrides
- Security considerations and audit trail guidance

## Project Structure
The configuration system spans three layers:
- Web controller layer exposes HTTP endpoints for configuration management
- Core configuration layer manages persistence and type conversion
- Default configuration implementation defines concrete configuration properties and defaults

```mermaid
graph TB
subgraph "Web Layer"
CC["ConfigController.cs"]
VM["ConfigViewModel.cs"]
end
subgraph "Core Config"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
CGA["ConfigGroupAttribute.cs"]
ACA["AIClientConfigAttribute.cs"]
CIA["ConfigIgnoreAttribute.cs"]
end
subgraph "Default Implementation"
DCD["DefaultConfigData.cs"]
OCF["OllamaClientFactory.cs"]
DSCF["DashScopeClientFactory.cs"]
OC["OllamaClient.cs"]
DC["DashScopeClient.cs"]
end
CC --> CFG
CC --> DCD
CC --> VM
CFG --> CDB
DCD --> CDB
DCD --> OCF
DCD --> DSCF
OCF --> OC
DSCF --> DC
CC --> CGA
CC --> ACA
CC --> CIA
```

**Diagram sources**
- [ConfigController.cs:18-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L626)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [ConfigViewModel.cs:16-65](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L65)
- [OllamaClientFactory.cs:23-160](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L160)
- [DashScopeClientFactory.cs:22-218](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L218)
- [OllamaClient.cs:124-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L644)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L676)

**Section sources**
- [ConfigController.cs:18-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L626)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)

## Core Components
- ConfigController: Exposes configuration UI and endpoints for saving configuration and retrieving AI client options.
- Config: Singleton manager for loading, saving, and reloading configuration data.
- ConfigDataBase: Abstract base defining configuration contract and groups.
- DefaultConfigData: Concrete implementation with default values and file persistence.
- ConfigViewModel: DTOs for rendering configuration UI groups and items.
- Attributes: Control UI grouping, visibility, and AI client scoping.
- AI Factories and Clients: Provide configuration metadata and options for AI clients.

Key capabilities:
- Retrieve configuration groups and items with localized labels and enumerations
- Update scalar and dictionary-based configuration
- Validate and convert values based on property types
- Persist configuration to disk

**Section sources**
- [ConfigController.cs:281-505](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L281-L505)
- [Config.cs:42-114](file://src/SiliconLife.Core/Config/Config.cs#L42-L114)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [ConfigViewModel.cs:16-65](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L65)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [AIClientConfigAttribute.cs:21-42](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs#L21-L42)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

## Architecture Overview
The configuration system follows a layered architecture:
- Web layer handles HTTP requests and renders configuration UI
- Core layer manages configuration lifecycle and serialization
- Default implementation provides concrete configuration and defaults
- AI factories integrate with configuration to provide dynamic options

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ConfigController"
participant ConfigMgr as "Config"
participant Data as "DefaultConfigData"
Client->>Controller : GET /config
Controller->>Data : Build groups and items
Data-->>Controller : Properties, enums, display names
Controller-->>Client : HTML with grouped config items
Client->>Controller : POST /config/save {key, value}
Controller->>Data : Validate property and convert value
Controller->>Data : Set property value
Controller->>ConfigMgr : SaveConfig()
ConfigMgr->>Data : Persist to file
Controller-->>Client : {success}
```

**Diagram sources**
- [ConfigController.cs:30-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L30-L247)
- [Config.cs:92-114](file://src/SiliconLife.Core/Config/Config.cs#L92-L114)
- [DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

## Detailed Component Analysis

### GET /config
Purpose: Render configuration UI with grouped settings and localized labels.

Behavior:
- Builds configuration groups from properties marked with ConfigGroupAttribute
- Resolves display names, descriptions, and order from localization
- Enumerates values for enum properties and special cases (WebSkin, AIClientType)
- Injects AI client configuration items derived from the active AI client factory

Response:
- HTML page rendering grouped configuration items with labels and current values

Notes:
- Does not expose raw JSON; use programmatic tools for JSON retrieval

**Section sources**
- [ConfigController.cs:47-60](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L47-L60)
- [ConfigController.cs:281-444](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L281-L444)
- [ConfigGroupAttribute.cs:20-50](file://src/SiliconLife.Core/Config/ConfigGroupAttribute.cs#L20-L50)
- [ConfigIgnoreAttribute.cs:20-40](file://src/SiliconLife.Core/Config/ConfigIgnoreAttribute.cs#L20-L40)

### POST /config/save
Purpose: Update a single configuration property or AI client configuration key.

Request body:
- key: string, the property name to update (or "AIConfig_<key>" for AI config)
- value: string, the new value (may be empty to reset to default/null)

Validation and conversion rules:
- Property existence and writability checked against DefaultConfigData
- Type conversion performed based on property type:
  - string, int, long, double, bool, guid, timespan, datetime
  - enum by name
  - DirectoryInfo wrapper
  - Dictionary<string, object> parsed from JSON string
- AI config items under AIConfig are stored as-is in the dictionary
- When updating AIConfig dictionary, only keys supported by the current AI client factory are retained

Persistence:
- On success, configuration is saved to disk immediately

Responses:
- On success: { success: true }
- On failure: { success: false, message: "<localized error>" }

Restart requirements:
- Some properties may require application restart to take effect (e.g., port changes)
- No automatic restart is performed by the endpoint

**Section sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)
- [EnUS.cs:576-580](file://src/SiliconLife.Default/Localization/EnUS.cs#L576-L580)

### GET /config/aioptions
Purpose: Retrieve available options for a specific AI configuration key based on the current AI client type and configuration.

Query parameters:
- key: string, the AI config key (e.g., "model", "region")
- clientType: string, optional, overrides current AIClientType

Response:
- { success: true, hasOptions: false } when no predefined options
- { success: true, hasOptions: true, options: { value: display } } when options are available

Behavior:
- Instantiates the appropriate AI client factory based on clientType
- Calls GetConfigKeyOptions to compute options
- Returns localized display names for options

**Section sources**
- [ConfigController.cs:580-624](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L580-L624)
- [OllamaClientFactory.cs:84-111](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L84-L111)
- [DashScopeClientFactory.cs:118-154](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L118-L154)

### Configuration Categories and Defaults

#### Basic Settings
- DataDirectory: DirectoryInfo, default "./data"
- Language: Language enum, default "ZhCN"
- UserNickname: string, default "User"

#### Runtime Settings
- TickTimeout: TimeSpan, default 10 minutes
- MaxTimeoutCount: int, default 3
- WatchdogTimeout: TimeSpan, default 10 minutes
- MinimumLogLevel: LogLevel enum, default "Trace"

#### Web Settings
- WebPort: int, default 8080
- AllowIntranet: bool, default false
- WebSkin: string, default unset (resolved by skin manager)

#### AI Settings
- AIClientType: string, default "OllamaClient"
- AIConfig: Dictionary<string, object>, default includes endpoint, model, temperature, maxTokens

Notes:
- AIConfig supports arbitrary keys; only keys recognized by the active AI client factory are persisted when saving AIConfig as a whole
- Changing AIClientType affects which keys are considered valid for AIConfig

**Section sources**
- [DefaultConfigData.cs:22-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L110)
- [DefaultConfigData.cs:125-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L125-L192)

### JSON Schemas

Note: The following schemas describe the structure of configuration data and request/response payloads. They are derived from the code and intended for documentation purposes.

- Configuration object (DefaultConfigData)
  - Properties:
    - configType: string (discriminator)
    - dataDirectory: string (DirectoryInfo serialized as string)
    - curatorGuid: string (guid)
    - language: string (Language enum serialized as string)
    - tickTimeout: string (timespan)
    - maxTimeoutCount: integer
    - watchdogTimeout: string (timespan)
    - minimumLogLevel: string (LogLevel enum)
    - userNickname: string
    - aIClientType: string
    - aIConfig: object (dictionary of string keys to values)
    - webPort: integer
    - allowIntranet: boolean
    - webSkin: string

- Save request (POST /config/save)
  - Required: key
  - Properties:
    - key: string
    - value: string

- AI options response (GET /config/aioptions)
  - Properties:
    - success: boolean
    - hasOptions: boolean
    - options: object (when hasOptions is true)

- Typical AIConfig default values
  - endpoint: string
  - model: string
  - temperature: number
  - maxTokens: integer

**Section sources**
- [DefaultConfigData.cs:125-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L125-L192)
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)
- [ConfigController.cs:580-624](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L580-L624)

### Validation Rules and Error Responses
Common validation errors returned as JSON:
- Invalid request parameters
- Configuration instance not found
- Property does not exist or is not writable
- Cannot convert value to expected type
- Unsupported type for configuration property
- Save failed with underlying error

Localization:
- Error messages are localized via the localization manager

**Section sources**
- [ConfigController.cs:70-246](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L70-L246)
- [EnUS.cs:576-580](file://src/SiliconLife.Default/Localization/EnUS.cs#L576-L580)

### Relationship Between Configuration Changes and System Behavior
- AI client selection (AIClientType) determines which AI configuration keys are valid and how they are interpreted
- AIConfig keys are passed to the active AI client factory to create the actual client
- Runtime settings (TickTimeout, WatchdogTimeout, MinimumLogLevel) influence system monitoring and logging behavior
- Web settings (WebPort, AllowIntranet, WebSkin) affect network accessibility and UI appearance
- Storage path (DataDirectory) controls where persistent data is stored

**Section sources**
- [DefaultConfigData.cs:70-110](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L70-L110)
- [OllamaClientFactory.cs:30-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L42)
- [DashScopeClientFactory.cs:62-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L79)

### Configuration Persistence, Defaults, and Environment Overrides
- Persistence: Configuration is saved to a JSON file named "config.json" located in the application base directory or current working directory
- Defaults: Defined in DefaultConfigData; applied when no configuration file exists or when properties are missing
- Environment overrides: Not implemented in the provided code; configuration is loaded from the JSON file

**Section sources**
- [DefaultConfigData.cs:112-123](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L112-L123)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

### Security Considerations and Audit Trails
- Sensitive configuration data: API does not expose secrets in GET responses; sensitive values should not be stored in configuration
- Authentication and authorization: Not covered by the provided code; ensure appropriate middleware secures configuration endpoints
- Audit: Not implemented in the provided code; consider adding audit logs around configuration saves

**Section sources**
- [ConfigController.cs:62-247](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L62-L247)

## Dependency Analysis
```mermaid
classDiagram
class ConfigController {
+Handle()
+Index()
+Save()
+GetAIConfigOptions()
}
class Config {
+Initialize(data)
+LoadConfig()
+SaveConfig()
+Reload()
+GetConfigPath()
}
class ConfigDataBase {
<<abstract>>
+GetConfigPath()
+LoadConfig()
+SaveConfig()
}
class DefaultConfigData {
+DataDirectory
+Language
+AIClientType
+AIConfig
+WebPort
+AllowIntranet
+WebSkin
}
class OllamaClientFactory {
+CreateClient(config)
+GetConfigKeysMetadata(language)
+GetConfigKeyOptions(key, currentConfig, language)
}
class DashScopeClientFactory {
+CreateClient(config)
+GetConfigKeysMetadata(language)
+GetConfigKeyOptions(key, currentConfig, language)
}
class OllamaClient
class DashScopeClient
ConfigController --> Config : "uses"
Config --> ConfigDataBase : "manages"
DefaultConfigData --|> ConfigDataBase
ConfigController --> DefaultConfigData : "reads/writes"
DefaultConfigData --> OllamaClientFactory : "uses"
DefaultConfigData --> DashScopeClientFactory : "uses"
OllamaClientFactory --> OllamaClient : "creates"
DashScopeClientFactory --> DashScopeClient : "creates"
```

**Diagram sources**
- [ConfigController.cs:18-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L626)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [OllamaClientFactory.cs:23-160](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L160)
- [DashScopeClientFactory.cs:22-218](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L218)
- [OllamaClient.cs:124-644](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L644)
- [DashScopeClient.cs:97-676](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L676)

**Section sources**
- [ConfigController.cs:18-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L626)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)

## Performance Considerations
- Configuration loads and saves are synchronous operations; avoid frequent writes during high-load periods
- AI client option retrieval may perform external HTTP calls; cache results at the application level if needed
- Large AIConfig dictionaries increase JSON parsing overhead; keep only necessary keys

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Property not found or not writable: Verify the property name matches DefaultConfigData exactly
- Type conversion errors: Ensure the value matches the expected type (e.g., boolean, integer, guid)
- JSON parse errors for dictionary values: Confirm the value is valid JSON
- AI client option fetch failures: Check network connectivity and API credentials for the selected AI provider

Operational checks:
- Confirm configuration file exists and is readable/writable
- Review logs for detailed error messages during load/save operations

**Section sources**
- [ConfigController.cs:70-246](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L70-L246)
- [EnUS.cs:576-580](file://src/SiliconLife.Default/Localization/EnUS.cs#L576-L580)

## Conclusion
The configuration management system provides a flexible, attribute-driven mechanism for exposing and updating system settings. It integrates tightly with AI client factories to offer dynamic configuration options and persists changes to a JSON file. For production deployments, ensure secure access to configuration endpoints, monitor persistence operations, and consider audit logging for compliance.