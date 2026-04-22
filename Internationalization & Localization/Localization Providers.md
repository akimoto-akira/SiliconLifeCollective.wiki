# Localization Providers

<cite>
**Referenced Files in This Document**
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Default/Localization/EnUS.cs)
- [EnOther.cs](file://src/SiliconLife.Default/Localization/EnOther.cs)
- [JaJP.cs](file://src/SiliconLife.Default/Localization/JaJP.cs)
- [KoKR.cs](file://src/SiliconLife.Default/Localization/KoKR.cs)
- [ZhCN.cs](file://src/SiliconLife.Default/Localization/ZhCN.cs)
- [ZhHK.cs](file://src/SiliconLife.Default/Localization/ZhHK.cs)
- [ZhOther.cs](file://src/SiliconLife.Default/Localization/ZhOther.cs)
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
This document explains the localization provider architecture and implementations in the project. It covers the core abstractions, built-in providers for English variants (US, GB, CA, AU, IN, SG, ZA, IE, NZ, MY), Japanese (Japan), Korean (South Korea), and Chinese (Simplified/Traditional) with regional adaptations (Singapore, Macau, Taiwan, Malaysia). It also documents provider registration, caching, fallback behavior, resource management, and practical guidance for building custom providers and handling complex grammatical needs.

## Project Structure
The localization system is composed of:
- Core abstractions in the SiliconLife.Core project
- Default provider implementations in SiliconLife.Default
- Built-in language variants mapped to the Language enumeration

```mermaid
graph TB
subgraph "Core"
LB["LocalizationBase"]
LM["LocalizationManager"]
Lng["Language enum"]
end
subgraph "Default Providers"
DLB["DefaultLocalizationBase"]
ENUS["EnUS"]
ENGB["EnGB"]
ENCA["EnCA"]
ENAU["EnAU"]
ENIN["EnIN"]
ENSG["EnSG"]
ENZA["EnZA"]
ENIE["EnIE"]
ENNZ["EnNZ"]
ENMY["EnMY"]
JAJP["JaJP"]
KOKR["KoKR"]
ZHCN["ZhCN"]
ZHHK["ZhHK"]
ZHTW["ZhTW"]
ZHMO["ZhMO"]
ZHSG["ZhSG"]
ZHMY["ZhMY"]
end
Lng --> LM
LB --> DLB
DLB --> ENUS
DLB --> JAJP
DLB --> KOKR
DLB --> ZHCN
DLB --> ZHHK
ENUS --> ENGB
ENUS --> ENCA
ENUS --> ENAU
ENUS --> ENIN
ENUS --> ENSG
ENUS --> ENZA
ENUS --> ENIE
ENUS --> ENNZ
ENUS --> ENMY
ZHCN --> ZHSG
ZHCN --> ZHMY
ZHHK --> ZHTW
ZHHK --> ZHMO
```

**Diagram sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [ZhHK.cs:21-800](file://src/SiliconLife.Default/Localization/ZhHK.cs#L21-L800)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

## Core Components
- Language: Enumerates supported locales (e.g., EnUS, EnGB, JaJP, KoKR, ZhCN, ZhHK, ZhSG, ZhMO, ZhTW, ZhMY).
- LocalizationBase: Defines the contract for localization providers, including language metadata, chat and memory event formatting, and logging level names.
- DefaultLocalizationBase: Extends LocalizationBase with extensive UI text resources and permission-related strings.
- LocalizationManager: Singleton registry and cache for providers keyed by Language.

Key responsibilities:
- Provider registration via factory delegates or generic constructors
- Instance caching with clear-cache capability
- Safe retrieval with fallback behavior when missing

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

## Architecture Overview
The system follows a factory-and-cache pattern:
- Applications register providers for Language keys using Registration APIs
- LocalizationManager stores factories and caches instances
- Retrieval returns cached instances or constructs on demand
- Providers inherit from DefaultLocalizationBase to supply UI and permission texts

```mermaid
sequenceDiagram
participant App as "Application"
participant LM as "LocalizationManager"
participant Factory as "Provider Factory"
participant Prov as "Localization Instance"
App->>LM : Register(Language, factory)
LM->>LM : Store factory<br/>Clear cache
App->>LM : GetLocalization(Language)
LM->>LM : Lookup cache
alt cache hit
LM-->>App : Cached instance
else cache miss
LM->>Factory : Create()
Factory-->>LM : New instance
LM->>LM : Cache instance
LM-->>App : Instance
end
```

**Diagram sources**
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)
- [LocalizationManager.cs:108-120](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L108-L120)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

## Detailed Component Analysis

### Language Enumeration
Defines supported locales. Examples include:
- English variants: EnUS, EnGB, EnCA, EnAU, EnIN, EnSG, EnZA, EnIE, EnNZ, EnMY
- Japanese: JaJP
- Korean: KoKR
- Chinese variants: ZhCN, ZhHK, ZhSG, ZhMO, ZhTW, ZhMY

These values are used as keys for provider registration and retrieval.

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

### LocalizationBase Contract
Defines:
- Language metadata: LanguageCode, LanguageName
- Memory compression prompts and templates
- Chat formatting: session name format and helpers
- Memory event formatting: single-chat, group-chat, tool-call, task, timer, timer-error
- Timer notifications: start, end, error
- Logging level names

This contract ensures consistent access to localized strings across UI and runtime components.

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)

### DefaultLocalizationBase (UI and Permission Texts)
Provides:
- Branding and prompts (welcome, shutdown, input prompt)
- Configuration and error messages
- Permission dialogs and caching options
- Navigation menus, page titles, dashboards, beings, timers, chat, about, config, logs, audit
- Tool display names
- Default curator soul content
- Logging level names
- Permission rule comments and rule sections
- Configuration group names, display names, and descriptions

This class serves as the base for all locale-specific providers.

**Section sources**
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

### Built-in Providers

#### English Variants (US, GB, CA, AU, IN, SG, ZA, IE, NZ, MY)
- Base: EnUS
- Variants: EnGB, EnCA, EnAU, EnIN, EnSG, EnZA, EnIE, EnNZ, EnMY
- Implementation strategy: Override LanguageCode and LanguageName; reuse most UI strings from EnUS

```mermaid
classDiagram
class EnUS
class EnGB
class EnCA
class EnAU
class EnIN
class EnSG
class EnZA
class EnIE
class EnNZ
class EnMY
EnGB --|> EnUS
EnCA --|> EnUS
EnAU --|> EnUS
EnIN --|> EnUS
EnSG --|> EnUS
EnZA --|> EnUS
EnIE --|> EnUS
EnNZ --|> EnUS
EnMY --|> EnUS
```

**Diagram sources**
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)

**Section sources**
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)

#### Japanese (Japan)
- Base: JaJP
- Provides localized UI strings, permission dialogs, configuration labels, and audit messages
- Uses Japanese grammar and cultural conventions for UI text

**Section sources**
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)

#### Korean (South Korea)
- Base: KoKR
- Provides localized UI strings, permission dialogs, configuration labels, and audit messages
- Uses Korean grammar and cultural conventions for UI text

**Section sources**
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)

#### Chinese (Simplified)
- Base: ZhCN
- Provides localized UI strings, permission dialogs, configuration labels, and audit messages
- Regional variants: ZhSG (Singapore), ZhMY (Malaysia) inherit from ZhCN

```mermaid
classDiagram
class ZhCN
class ZhSG
class ZhMY
ZhSG --|> ZhCN
ZhMY --|> ZhCN
```

**Diagram sources**
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

**Section sources**
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

#### Chinese (Traditional)
- Base: ZhHK
- Provides localized UI strings, permission dialogs, configuration labels, and audit messages
- Regional variants: ZhTW (Taiwan), ZhMO (Macau) inherit from ZhHK

```mermaid
classDiagram
class ZhHK
class ZhTW
class ZhMO
ZhTW --|> ZhHK
ZhMO --|> ZhHK
```

**Diagram sources**
- [ZhHK.cs:21-800](file://src/SiliconLife.Default/Localization/ZhHK.cs#L21-L800)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

**Section sources**
- [ZhHK.cs:21-800](file://src/SiliconLife.Default/Localization/ZhHK.cs#L21-L800)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

### Provider Registration and Retrieval
- Register(Language, factory) or Register<T>() registers a provider factory keyed by Language
- GetLocalization(Language) returns a cached instance or constructs a new one
- TryGetLocalization provides safe retrieval with boolean success indicator
- ClearCache clears the instance cache
- GetRegisteredLanguages enumerates registered keys
- IsRegistered checks registration presence

```mermaid
flowchart TD
Start(["Register or Get"]) --> Reg["Register(Language, factory)"]
Reg --> CacheClear["Clear cache for key"]
Start --> Get["GetLocalization(Language)"]
Get --> CacheLookup{"Cached?"}
CacheLookup --> |Yes| ReturnCached["Return cached instance"]
CacheLookup --> |No| MakeNew["Invoke factory()<br/>Create new instance"]
MakeNew --> CacheStore["Store in cache"]
CacheStore --> ReturnNew["Return instance"]
```

**Diagram sources**
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)
- [LocalizationManager.cs:108-120](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L108-L120)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

### Resource Management and Cultural Formatting
- DefaultLocalizationBase centralizes all UI and permission strings, enabling consistent localization across pages and dialogs.
- Permission rule comments and configuration metadata are provided as dictionaries for extensibility and maintainability.
- Some providers (e.g., ZhHK) include calendar and era-specific formatting helpers for richer cultural adaptation.

**Section sources**
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [ZhHK.cs:686-800](file://src/SiliconLife.Default/Localization/ZhHK.cs#L686-L800)

### Pluralization and Complex Grammar
- The built-in providers do not implement separate pluralization rules; they expose formatted placeholders and templates.
- For languages with complex morphology (e.g., Slavic plurals, Arabic gender/number agreement), implement custom providers by:
  - Extending DefaultLocalizationBase
  - Adding methods that accept counts and return localized phrases
  - Using conditional logic or resource dictionaries to handle forms
- Example pattern: add a method like GetToolCallsSummary(int count) and localize per provider.

Note: The existing providers include a helper method GetChatToolCallsSummary(int count) as a reference for parameterized formatting.

**Section sources**
- [LocalizationBase.cs:69-95](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L69-L95)
- [EnUS.cs:473](file://src/SiliconLife.Default/Localization/EnUS.cs#L473)
- [JaJP.cs:473](file://src/SiliconLife.Default/Localization/JaJP.cs#L473)
- [KoKR.cs:473](file://src/SiliconLife.Default/Localization/KoKR.cs#L473)
- [ZhCN.cs:473](file://src/SiliconLife.Default/Localization/ZhCN.cs#L473)
- [ZhHK.cs:328](file://src/SiliconLife.Default/Localization/ZhHK.cs#L328)

### Practical Examples

#### Implementing a Custom Localization Provider
Steps:
- Create a class inheriting from DefaultLocalizationBase
- Override LanguageCode and LanguageName
- Provide localized values for all abstract members
- Optionally add specialized formatting helpers (e.g., pluralization)
- Register the provider via LocalizationManager.Register(Language, factory) or Register<T>()

```mermaid
classDiagram
class DefaultLocalizationBase
class MyCustomProvider
MyCustomProvider --|> DefaultLocalizationBase
```

**Diagram sources**
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

**Section sources**
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [LocalizationManager.cs:41-60](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L60)

#### Adding a New Language Variant
- Choose a base provider (e.g., EnUS, ZhCN, ZhHK)
- Create a new class inheriting from the base
- Override LanguageCode and LanguageName
- Keep UI strings aligned with the base unless culturally necessary

**Section sources**
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

#### Handling Complex Grammatical Rules
- Implement custom providers with parameterized formatting helpers
- Use conditional logic or resource dictionaries to reflect morphological differences
- Maintain backward compatibility by keeping shared contracts intact

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

#### Managing Translation Workflows
- Centralize strings in DefaultLocalizationBase-derived classes
- Use dictionaries for permission rule comments and configuration metadata to streamline maintenance
- Encourage contributors to update only the relevant provider files

**Section sources**
- [EnUS.cs:360-456](file://src/SiliconLife.Default/Localization/EnUS.cs#L360-L456)
- [JaJP.cs:360-456](file://src/SiliconLife.Default/Localization/JaJP.cs#L360-L456)
- [KoKR.cs:360-456](file://src/SiliconLife.Default/Localization/KoKR.cs#L360-L456)
- [ZhCN.cs:360-456](file://src/SiliconLife.Default/Localization/ZhCN.cs#L360-L456)
- [ZhHK.cs:215-311](file://src/SiliconLife.Default/Localization/ZhHK.cs#L215-L311)

## Dependency Analysis
- Language enum drives provider selection
- DefaultLocalizationBase defines the surface area for all providers
- LocalizationManager depends on Language keys and factory delegates
- Providers depend on shared UI and permission contracts

```mermaid
graph LR
Lng["Language enum"] --> LM["LocalizationManager"]
LM --> Prov["Provider Instances"]
Prov --> Contracts["LocalizationBase"]
Contracts --> UI["DefaultLocalizationBase"]
```

**Diagram sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

## Performance Considerations
- Caching: LocalizationManager caches provider instances to avoid repeated construction
- Lazy registration: Factories are invoked only on first retrieval
- Resource locality: Keeping all strings in DefaultLocalizationBase reduces cross-provider duplication
- Recommendations:
  - Prefer Register<T>() for type-safe instantiation
  - Clear cache only when providers change or during testing
  - Avoid heavy computation in provider constructors; defer to lazy initialization

**Section sources**
- [LocalizationManager.cs:108-120](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L108-L120)
- [LocalizationManager.cs:67-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L83)

## Troubleshooting Guide
Common issues and resolutions:
- No localization registered for language
  - Cause: Language not registered
  - Resolution: Call Register(...) before GetLocalization(...)
- KeyNotFoundException on retrieval
  - Cause: Attempted to retrieve an unregistered language
  - Resolution: Verify registration and Language enum value
- Provider not reflecting updates
  - Cause: Cached instance
  - Resolution: Call ClearCache() or restart the process
- Incorrect language variant
  - Cause: Wrong Language enum value or missing variant provider
  - Resolution: Ensure correct Language and that the variant provider exists

Operational helpers:
- TryGetLocalization for safe retrieval
- GetRegisteredLanguages to enumerate supported languages
- IsRegistered to check registration status

**Section sources**
- [LocalizationManager.cs:67-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L103)
- [LocalizationManager.cs:117-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L117-L131)

## Conclusion
The localization system provides a robust, extensible foundation for delivering culturally appropriate experiences across multiple languages and regional variants. By leveraging the core abstractions, centralized resource management, and the factory/cache pattern, developers can efficiently add new locales, adapt existing ones, and maintain high-quality internationalization with minimal overhead.

## Appendices

### Best Practices
- Keep UI strings in DefaultLocalizationBase-derived classes
- Use parameterized formatting helpers for counts and dynamic content
- Maintain consistent naming for keys and categories
- Use dictionaries for structured metadata (e.g., permission rule comments, configuration groups)
- Test provider registration and caching behavior in multi-language scenarios

### Example Paths for Reference
- Provider registration: [LocalizationManager.cs:41-60](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L60)
- Safe retrieval: [LocalizationManager.cs:85-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L85-L103)
- Caching and clearing: [LocalizationManager.cs:108-120](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L108-L120)
- Contract surface: [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- UI and permission resources: [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- English variants: [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- Chinese variants: [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)