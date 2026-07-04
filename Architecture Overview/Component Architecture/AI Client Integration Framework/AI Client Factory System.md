# AI Client Factory System

<cite>
**Referenced Files in This Document**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)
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
This document explains the AI client factory system used to create and manage AI provider clients across the application. It covers:
- The IAIClientFactory interface and its role in creating provider-specific clients
- Automatic discovery and registration patterns via reflection
- Configuration validation, dynamic options, and help topic integration
- Client lifecycle management within the application
- Guidance for integrating new AI providers by implementing custom factories

The system is designed to be extensible, allowing new providers to be added without changing core logic.

## Project Structure
The AI client factory system spans multiple layers:
- Core interfaces define contracts for clients and factories
- Common implementations provide concrete factories for various providers
- Application controllers discover and instantiate factories at runtime
- Higher-level components use factories to build and rebuild clients based on configuration

```mermaid
graph TB
subgraph "Core"
ICF["IAIClientFactory"]
IC["IAIClient"]
IH["IAIClientFactoryHelp"]
end
subgraph "Common Providers"
OF["OllamaClientFactory"]
DF["DashScopeClientFactory"]
HF["HerdsmanClientFactory"]
LF["LongCatClientFactory"]
QF["QiniuAIClientFactory"]
VF["VolcengineArkClientFactory"]
end
subgraph "App Controllers"
ICtl["InitController"]
CCtl["ConfigController"]
end
subgraph "Runtime"
DS["DefaultSiliconBeing"]
end
ICF --> OF
ICF --> DF
ICF --> HF
ICF --> LF
ICF --> QF
ICF --> VF
IH --> OF
IH --> DF
IH --> HF
IH --> LF
IH --> QF
IH --> VF
ICtl --> ICF
CCtl --> ICF
DS --> ICF
```

**Diagram sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)

## Core Components
- IAIClientFactory: Defines how to create a provider client from a configuration dictionary and how to describe configuration keys and options for UI rendering.
- IAIClient: Defines the contract for chat/generate operations, streaming support, capability flags (tool calls, vision, audio), and context window size.
- IAIClientFactoryHelp: Optional interface that allows a factory to expose a help documentation topic ID for user guidance.

Key responsibilities:
- CreateClient(config): Validates configuration and constructs an IAIClient instance.
- GetConfigKeysMetadata(language): Returns localized labels for each configuration key.
- GetConfigKeyOptions(key, currentConfig, language): Returns dropdown options for specific keys or null for free-text inputs.
- GetHelpTopicId(): Provides a help topic identifier when implemented.

Configuration attributes:
- AIClientConfigAttribute: Marks configuration properties tied to specific client types for conditional display in UIs.

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [AIClientConfigAttribute.cs](file://src/SiliconLife.Core/Config/AIClientConfigAttribute.cs)

## Architecture Overview
The system uses automatic discovery to find all classes implementing IAIClientFactory. Controllers instantiate these factories to populate UI elements and fetch metadata. Runtime components use the discovered factory to create clients based on global or per-being configuration.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant InitCtl as "InitController"
participant ConfigCtl as "ConfigController"
participant Disc as "Reflection Discovery"
participant Fact as "IAIClientFactory"
participant Being as "DefaultSiliconBeing"
participant Client as "IAIClient"
UI->>InitCtl : Request AI client type list
InitCtl->>Disc : Enumerate assemblies for IAIClientFactory
Disc-->>InitCtl : List of factory types
InitCtl->>Fact : Activator.CreateInstance(factoryType)
Fact-->>InitCtl : IAIClientFactory instance
InitCtl->>Fact : GetConfigKeysMetadata(language)
Fact-->>InitCtl : Key-label map
InitCtl-->>UI : Rendered form fields
UI->>ConfigCtl : Request config options for key
ConfigCtl->>Disc : Discover factory by name
Disc-->>ConfigCtl : Factory type
ConfigCtl->>Fact : GetConfigKeyOptions(key, currentConfig, language)
Fact-->>ConfigCtl : Options or null
ConfigCtl-->>UI : Dropdown or text input
Being->>Fact : CreateClient(config)
Fact-->>Being : IAIClient instance
Being-->>UI : Ready to send requests
```

**Diagram sources**
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)

## Detailed Component Analysis

### IAIClientFactory Interface
Purpose:
- Provide a uniform way to construct IAIClient instances from a configuration dictionary.
- Describe configuration schema and options for dynamic UI generation.
- Optionally supply help topic IDs for setup guidance.

Behavior highlights:
- CreateClient(config): Extracts required values, applies defaults, validates constraints, and returns a configured IAIClient.
- GetConfigKeysMetadata(language): Returns localized labels for each configuration key.
- GetConfigKeyOptions(key, currentConfig, language): Returns predefined options for certain keys (e.g., models) or null for free-text inputs.

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)

### IAIClient Interface
Purpose:
- Standardize chat and generation APIs across providers.
- Expose capability flags for tool calls, vision, audio, and streaming mode.
- Provide context window token capacity for intelligent context trimming.

Capabilities:
- StreamingMode: Indicates whether streaming is mandatory, non-streaming only, or both with preference.
- SupportsToolCalls: Controls whether tools are injected into prompts.
- SupportsVision / SupportsAudio: Determines if media inputs can be sent natively or must be converted to text.
- ContextWindowTokens: Enables token-budget-based context trimming.

Operations:
- Chat variants and Generate variants, including async and streaming forms.

**Section sources**
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

### IAIClientFactoryHelp Interface
Purpose:
- Allow factories to expose a help topic ID for user-facing setup instructions.

Usage:
- Controllers query this interface to map selected factory types to help topics.

**Section sources**
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)

### OllamaClientFactory
Responsibilities:
- Creates Ollama clients using endpoint, model, and optional context window tokens.
- Provides localized configuration labels and dynamic model options by querying the local Ollama API.
- Supplies a help topic ID for setup guidance.

Validation and defaults:
- Defaults endpoint and model when missing.
- Caps context window tokens to provider maximum.

Dynamic options:
- Fetches available models from the Ollama API; falls back to free-text input on failure.

**Section sources**
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)

### DashScopeClientFactory
Responsibilities:
- Creates DashScope clients with apiKey, region, and model.
- Maps regions to endpoints and supports dynamic model listing via OpenAI-compatible /models endpoint.
- Provides fallback recommended models when API fetch fails.
- Supplies a help topic ID for setup guidance.

Validation and defaults:
- Defaults region and model when missing.
- Uses region-to-endpoint mapping.

Dynamic options:
- Region dropdown with localized names.
- Model dropdown populated dynamically or via fallback list.

**Section sources**
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)

### HerdsmanClientFactory
Responsibilities:
- Creates Herdsman clients using endpoint, model, and optional context window tokens.
- Provides localized configuration labels and dynamic model options via OpenAI-compatible /v1/models endpoint.
- Supplies a help topic ID for setup guidance.

Validation:
- Throws when endpoint is not configured.

Dynamic options:
- Attempts to fetch models from the provided endpoint; falls back to free-text input on failure.

**Section sources**
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)

### LongCatClientFactory
Responsibilities:
- Creates LongCat clients with endpoint, apiKey, model, and optional context window tokens.
- Provides localized configuration labels and dynamic model options via OpenAI-compatible /v1/models endpoint.
- Supplies a help topic ID for setup guidance.

Validation:
- Throws when apiKey is not configured.

Dynamic options:
- Adds Authorization header when apiKey is present; attempts to fetch models; falls back to free-text input on failure.

**Section sources**
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)

### QiniuAIClientFactory
Responsibilities:
- Creates Qiniu AI clients with endpoint, apiKey, model, and optional context window tokens.
- Provides localized configuration labels and dynamic model options via /models endpoint.
- Supplies a help topic ID for setup guidance.

Validation:
- Throws when apiKey is not configured.

Dynamic options:
- Adds Authorization header when apiKey is present; attempts to fetch models; falls back to free-text input on failure.

**Section sources**
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)

### VolcengineArkClientFactory
Responsibilities:
- Creates Volcengine Ark clients with apiKey and endpointId against a default base endpoint.
- Provides localized configuration labels and dynamic endpoint listing via /api/v3/endpoints.
- Supplies a help topic ID for setup guidance.

Validation and defaults:
- Uses a constant default endpoint base.

Dynamic options:
- Lists available inference endpoints with friendly display names; falls back to free-text input on failure.

**Section sources**
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)

### Automatic Discovery and Registration Patterns
Discovery mechanism:
- Controllers enumerate loaded assemblies for types implementing IAIClientFactory.
- Non-interface, non-abstract types are considered valid factories.
- Instances are created via Activator.CreateInstance for metadata retrieval and option fetching.

Registration pattern:
- No explicit registry is required; discovery is performed at runtime.
- Controllers cache or reuse discovered types for performance during a request.

Help topic mapping:
- Controllers check if a factory implements IAIClientFactoryHelp and collect help topic IDs for UI assistance.

**Section sources**
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)

### Configuration Validation and Dynamic Options
Validation strategies:
- Required fields: Some factories throw exceptions when essential configuration is missing (e.g., endpoint or apiKey).
- Defaults: Many factories apply sensible defaults for optional fields.
- Constraints: Context window tokens are capped to provider-defined maxima.

Dynamic options:
- For keys like model or endpointId, factories attempt to fetch live options from provider APIs.
- On network errors or timeouts, factories return null to allow free-text input.

Localization:
- All labels and option texts are localized through a localization manager.

**Section sources**
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)

### Client Lifecycle Management
Lifecycle overview:
- DefaultSiliconBeing selects a factory based on the configured client type.
- If a being has independent AI configuration, it creates a dedicated client; otherwise, it uses global AI configuration.
- Clients are rebuilt when configuration changes.

```mermaid
flowchart TD
Start(["Rebuild AI Client"]) --> CheckConfig["Check Being's AI Config"]
CheckConfig --> HasOwn{"Has independent config?"}
HasOwn --> |Yes| UseOwn["Use own config"]
HasOwn --> |No| UseGlobal["Use global AI config"]
UseOwn --> CreateClient["Factory.CreateClient(config)"]
UseGlobal --> CreateClient
CreateClient --> Assign["Assign IAIClient instance"]
Assign --> End(["Ready"])
```

**Diagram sources**
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)

**Section sources**
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)

### Creating Custom Factories and Integrating New Providers
Steps to integrate a new AI provider:
1. Implement IAIClientFactory:
   - Implement CreateClient(config) to validate and construct your IAIClient.
   - Implement GetConfigKeysMetadata(language) to return localized labels for each configuration key.
   - Implement GetConfigKeyOptions(key, currentConfig, language) to provide dropdown options where applicable.
2. Optionally implement IAIClientFactoryHelp:
   - Return a help topic ID string for setup guidance.
3. Ensure your factory class is public, non-abstract, and named with a “Factory” suffix (for consistent UI naming).
4. Place your factory in an assembly loaded by the application so reflection discovery can find it.
5. Test dynamic options by providing sample configuration and verifying UI renders correctly.

Best practices:
- Validate required configuration early and throw descriptive exceptions when missing.
- Apply safe defaults for optional fields.
- Cap numeric constraints (e.g., context window tokens) to provider limits.
- Handle network failures gracefully when fetching dynamic options; fall back to free-text input.
- Localize all labels and option texts.

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)

## Dependency Analysis
Relationships between core interfaces and concrete factories:

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config)
+GetConfigKeysMetadata(language)
+GetConfigKeyOptions(key, currentConfig, language)
}
class IAIClient {
+Endpoint
+DefaultModel
+StreamingMode
+SupportsToolCalls
+ContextWindowTokens
+SupportsVision
+SupportsAudio
+Chat(...)
+Generate(...)
}
class IAIClientFactoryHelp {
+GetHelpTopicId()
}
class OllamaClientFactory
class DashScopeClientFactory
class HerdsmanClientFactory
class LongCatClientFactory
class QiniuAIClientFactory
class VolcengineArkClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. HerdsmanClientFactory
IAIClientFactory <|.. LongCatClientFactory
IAIClientFactory <|.. QiniuAIClientFactory
IAIClientFactory <|.. VolcengineArkClientFactory
IAIClientFactoryHelp <|.. OllamaClientFactory
IAIClientFactoryHelp <|.. DashScopeClientFactory
IAIClientFactoryHelp <|.. HerdsmanClientFactory
IAIClientFactoryHelp <|.. LongCatClientFactory
IAIClientFactoryHelp <|.. QiniuAIClientFactory
IAIClientFactoryHelp <|.. VolcengineArkClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [HerdsmanClientFactory.cs](file://src/SiliconLife.Common/AI/HerdsmanClientFactory.cs)
- [LongCatClientFactory.cs](file://src/SiliconLife.Common/AI/LongCatClientFactory.cs)
- [QiniuAIClientFactory.cs](file://src/SiliconLife.Common/AI/QiniuAIClientFactory.cs)
- [VolcengineArkClientFactory.cs](file://src/SiliconLife.Common/AI/VolcengineArkClientFactory.cs)

## Performance Considerations
- Network calls for dynamic options should be short-lived and time-bound; factories already use small timeouts and catch exceptions to avoid blocking UI.
- Avoid heavy work in GetConfigKeyOptions; prefer lightweight HTTP calls and immediate fallbacks.
- Reuse HttpClient instances where possible to reduce socket churn (consider dependency injection in future enhancements).
- Cache discovered factory types at process start to minimize reflection overhead during requests.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing required configuration:
  - Some factories throw when essential fields (endpoint, apiKey) are absent. Ensure configuration includes required keys before creation.
- Dynamic options unavailable:
  - If provider APIs are unreachable, factories fall back to free-text inputs. Verify network connectivity and credentials.
- Help topics not shown:
  - Ensure your factory implements IAIClientFactoryHelp and returns a non-null topic ID.
- Reflection discovery failures:
  - Confirm your factory class is public, non-abstract, and loaded in the AppDomain. Controllers skip types that cannot be instantiated.

Operational references:
- Automatic discovery and instantiation logic in controllers.
- Help topic mapping via IAIClientFactoryHelp.

**Section sources**
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [IAIClientFactoryHelp.cs](file://src/SiliconLife.Common/AI/IAIClientFactoryHelp.cs)

## Conclusion
The AI client factory system provides a robust, extensible foundation for integrating diverse AI providers. By implementing IAIClientFactory and optionally IAIClientFactoryHelp, you can add new providers seamlessly. Automatic discovery, localized configuration metadata, and dynamic options enable a smooth user experience while maintaining strong separation of concerns and clear lifecycle management.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Adding a New Provider
- Implement IAIClientFactory and IAIClientFactoryHelp.
- Provide CreateClient with validation and defaults.
- Supply GetConfigKeysMetadata with localized labels.
- Implement GetConfigKeyOptions for any constrained fields.
- Return a help topic ID from GetHelpTopicId.
- Ensure your factory is discoverable by reflection.

[No sources needed since this section provides general guidance]