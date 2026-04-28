# Internationalization

<cite>
**Referenced Files in This Document**
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [CsCZ.cs](file://src/SiliconLife.Common/Localization/CsCZ.cs)
- [EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [HelpLocalizationBase.cs](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs)
- [HelpLocalizationCsCZ.cs](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs)
- [HelpTopics.cs](file://src/SiliconLife.Default/Help/HelpTopics.cs)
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
This document explains the internationalization (i18n) system that powers multi-language support and cultural adaptations across the application. It covers the localization manager, language support enumeration, base classes for localization, calendar localization integration, help system internationalization, and practical workflows for adding new languages and configuring regional settings. It also provides guidance on dynamic locale switching, translation management, quality assurance, best practices, and troubleshooting.

## Project Structure
The i18n system is organized around shared core abstractions and concrete implementations per language. The core localization abstractions live in the core library, while default UI and help content are implemented in the common and default libraries respectively. Calendar-specific localization extends the common calendar infrastructure.

```mermaid
graph TB
subgraph "Core"
LM["LocalizationManager.cs"]
LB["LocalizationBase.cs"]
LANG["Language.cs"]
end
subgraph "Common"
DLB["DefaultLocalizationBase.cs"]
CS_CZ["CsCZ.cs"]
EN_US["EnUS.cs"]
CHL["ChineseHistoricalLocalizationBase.cs"]
end
subgraph "Default"
HL["HelpLocalizationBase.cs"]
HCS["HelpLocalizationCsCZ.cs"]
HT["HelpTopics.cs"]
end
LM --> LB
LM --> LANG
DLB --> LB
CS_CZ --> DLB
EN_US --> DLB
CHL --> DLB
HCS --> HL
HT --> HL
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)

## Core Components
- LocalizationManager: Singleton registry and cache for locale-specific localization instances. Supports registration via factory or generic type, retrieval with caching, and inspection of registered languages.
- LocalizationBase: Abstract base defining core language metadata and localized strings for chat, memory events, timers, and prompts. Provides formatting helpers for UI text.
- DefaultLocalizationBase: Extends LocalizationBase with comprehensive UI and permission-related strings for the default application experience.
- Language: Enumerates supported locales with region variants (e.g., en-US, en-GB, zh-HK, cs-CZ).
- HelpLocalizationBase: Defines help content and metadata (titles, tags) for the built-in help system.
- ChineseHistoricalLocalizationBase: Defines localized dynasty and era names for the Chinese Historical calendar.

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)

## Architecture Overview
The i18n architecture separates concerns between discovery and selection of locales, and the provision of localized content. The manager acts as a factory and cache, while concrete localization classes supply the actual strings and content.

```mermaid
classDiagram
class LocalizationManager {
+Instance
+Register(language, factory)
+Register~T~(language)
+GetLocalization(language) LocalizationBase
+TryGetLocalization(language, out) bool
+ClearCache()
+GetRegisteredLanguages() IEnumerable~Language~
+IsRegistered(language) bool
}
class LocalizationBase {
<<abstract>>
+LanguageCode string
+LanguageName string
+MemoryCompressionSystemPrompt string
+CommonSystemPrompt string
+GetMemoryCompressionUserPrompt(level, range, content) string
+SingleChatNameFormat string
+GetSingleChatDisplayName(partnerName) string
+GetLogLevelName(logLevel) string
+FormatMemoryEventSingleChat(speaker, listener, content) string
+FormatMemoryEventGroupChat(sessionId, content) string
+FormatMemoryEventToolCall(toolNames) string
+FormatMemoryEventTask(content) string
+FormatMemoryEventTimer(content) string
+FormatMemoryEventTimerError(timerName, error) string
+FormatTimerStartNotification(timerName) string
+FormatTimerEndNotification(timerName, result) string
+FormatTimerErrorNotification(timerName, error) string
}
class DefaultLocalizationBase {
<<abstract>>
+WelcomeMessage string
+BrandName string
+InputPrompt string
+ShutdownMessage string
+ConfigCorruptedError string
+ConfigCreatedWithDefaults string
+AIConnectionError string
+AIRequestError string
+DataDirectoryCreateError string
+ThinkingMessage string
+ToolCallMessage string
+ErrorMessage string
+UnexpectedErrorMessage string
+PermissionDeniedMessage string
+PermissionAskPrompt string
+... many UI and permission strings ...
}
class CsCZ
class EnUS
class HelpLocalizationBase {
<<abstract>>
+GettingStarted string
+BeingManagement string
+... many help documents ...
+GettingStarted_Title string
+... titles ...
+GettingStarted_Tags string[]
+... tags ...
}
class HelpLocalizationCsCZ
class HelpTopics {
+AllTopics HelpTopic[]
+Search(query, helpLocalization) HelpTopic[]
+GetById(id) HelpTopic?
}
LocalizationManager --> LocalizationBase : "manages"
DefaultLocalizationBase --|> LocalizationBase
CsCZ --|> DefaultLocalizationBase
EnUS --|> DefaultLocalizationBase
HelpLocalizationCsCZ --|> HelpLocalizationBase
HelpTopics --> HelpLocalizationBase : "uses"
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)

## Detailed Component Analysis

### Localization Manager
The manager centralizes locale registration and retrieval. It maintains:
- A dictionary of language-to-factory mapping
- A cache of previously instantiated localization instances
- Methods to register, fetch, test presence, enumerate, and clear

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Manager as "LocalizationManager"
participant Factory as "Factory Function"
participant Cache as "Instance Cache"
Client->>Manager : Register(language, factory)
Manager->>Manager : Store factory and remove cached instance
Client->>Manager : GetLocalization(language)
Manager->>Cache : Try get cached instance
alt cache hit
Cache-->>Manager : instance
Manager-->>Client : instance
else cache miss
Manager->>Factory : create instance
Factory-->>Manager : instance
Manager->>Cache : store instance
Manager-->>Client : instance
end
```

**Diagram sources**
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

### Base Classes and Concrete Localizations
- LocalizationBase defines the contract for language metadata and formatting helpers.
- DefaultLocalizationBase adds UI and permission strings for the default application experience.
- Concrete localizations (e.g., CsCZ, EnUS) implement the abstract properties for their locales.

```mermaid
classDiagram
class LocalizationBase {
+LanguageCode
+LanguageName
+MemoryCompressionSystemPrompt
+CommonSystemPrompt
+GetMemoryCompressionUserPrompt(...)
+SingleChatNameFormat
+GetSingleChatDisplayName(...)
+GetLogLevelName(...)
+FormatMemoryEventSingleChat(...)
+FormatMemoryEventGroupChat(...)
+FormatMemoryEventToolCall(...)
+FormatMemoryEventTask(...)
+FormatMemoryEventTimer(...)
+FormatMemoryEventTimerError(...)
+FormatTimerStartNotification(...)
+FormatTimerEndNotification(...)
+FormatTimerErrorNotification(...)
}
class DefaultLocalizationBase {
+WelcomeMessage
+BrandName
+InputPrompt
+ShutdownMessage
+ConfigCorruptedError
+ConfigCreatedWithDefaults
+AIConnectionError
+AIRequestError
+DataDirectoryCreateError
+ThinkingMessage
+ToolCallMessage
+ErrorMessage
+UnexpectedErrorMessage
+PermissionDeniedMessage
+PermissionAskPrompt
+... many UI and permission strings ...
}
class CsCZ
class EnUS
DefaultLocalizationBase --|> LocalizationBase
CsCZ --|> DefaultLocalizationBase
EnUS --|> DefaultLocalizationBase
```

**Diagram sources**
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)

**Section sources**
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)

### Language Support and Dynamic Locale Switching
- Language enumerates supported locales, including region variants (e.g., en-US, en-GB, zh-HK, cs-CZ).
- To switch locales dynamically, register factories for desired languages and retrieve via the manager. The manager caches instances to avoid repeated construction.

```mermaid
flowchart TD
Start(["Start"]) --> Choose["Choose target Language"]
Choose --> Register["Register factory for Language"]
Register --> Get["GetLocalization(Language)"]
Get --> CacheHit{"Cached?"}
CacheHit --> |Yes| Use["Use cached instance"]
CacheHit --> |No| Build["Instantiate via factory"]
Build --> Store["Store in cache"]
Store --> Use
Use --> End(["End"])
```

**Diagram sources**
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)

**Section sources**
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

### Calendar Localization Integration
The Chinese Historical calendar defines localized dynasty and era names through an abstract base. Concrete calendars and their localization bases expose era names and dynasty names for translation.

```mermaid
classDiagram
class ChineseHistoricalLocalizationBase {
<<abstract>>
+Xia
+Shang
+Zhou
+Qin
+Han
+... 28 dynasties ...
+EraXiaDynasty
+EraEarlyShang
+EraLateShang
+... 296 era names ...
}
```

**Diagram sources**
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)

**Section sources**
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)

### Help System Internationalization
The help system uses a metadata-driven approach:
- HelpLocalizationBase defines abstract properties for help documents, titles, and tags.
- HelpTopics provides a registry of help topics and a search mechanism that scores topics by tag matches against the current help localization.
- Concrete help localizations (e.g., HelpLocalizationCsCZ) implement localized content and tags.

```mermaid
sequenceDiagram
participant UI as "Help UI"
participant Topics as "HelpTopics"
participant HL as "HelpLocalizationCsCZ"
UI->>Topics : Search(query, HL)
Topics->>HL : Get tags for each topic
HL-->>Topics : Tag arrays
Topics-->>UI : Ranked topic list
UI->>HL : Load GettingStarted_Title/Content
HL-->>UI : Localized strings
```

**Diagram sources**
- [HelpTopics.cs:167-193](file://src/SiliconLife.Default/Help/HelpTopics.cs#L167-L193)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)

**Section sources**
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)

### Practical Examples

- Adding a new language
  - Create a new class inheriting from DefaultLocalizationBase and implement all abstract properties for the new locale.
  - Register the new locale with the manager using Register(language, factory) or Register<T>(language).
  - Verify retrieval via GetLocalization(language) and ensure caching works as expected.

- Translating content
  - For UI strings, populate the corresponding properties in the new localization class.
  - For help content, implement the help document properties and tags in a new help localization class.
  - For calendars, implement localized dynasty and era names in the appropriate calendar localization base.

- Configuring regional settings
  - Use the Language enum to select the desired locale.
  - Register the corresponding localization factory and retrieve it through the manager.

**Section sources**
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)
- [Language.cs:19-150](file://src/SiliconLife.Core/Localization/Language.cs#L19-L150)
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)

## Dependency Analysis
The i18n system exhibits low coupling and high cohesion:
- LocalizationManager depends on Language and factory delegates; it caches LocalizationBase instances.
- DefaultLocalizationBase depends on LocalizationBase and supplies UI strings.
- HelpLocalizationBase depends on HelpTopics for metadata and provides localized content.
- Concrete localizations depend on their respective base classes.

```mermaid
graph LR
LM["LocalizationManager"] --> LB["LocalizationBase"]
DLB["DefaultLocalizationBase"] --> LB
CS["CsCZ"] --> DLB
EN["EnUS"] --> DLB
HL["HelpLocalizationBase"] --> HT["HelpTopics"]
HCS["HelpLocalizationCsCZ"] --> HL
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [CsCZ.cs:12-183](file://src/SiliconLife.Common/Localization/CsCZ.cs#L12-L183)
- [EnUS.cs:22-200](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L200)
- [HelpLocalizationBase.cs:10-193](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L193)
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)
- [HelpLocalizationCsCZ.cs:10-106](file://src/SiliconLife.Default/Help/HelpLocalizationCsCZ.cs#L10-L106)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-138](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L138)
- [DefaultLocalizationBase.cs:23-799](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L799)
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)

## Performance Considerations
- Caching: The manager caches localization instances to avoid repeated construction. Clear the cache when replacing factories or during hot-reload scenarios.
- Factory registration: Prefer registering factories once at startup to minimize runtime overhead.
- Help search: Tag-based search is linear in the number of topics and tag lists; keep tag sets concise and representative.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No localization registered for language
  - Symptom: KeyNotFoundException when calling GetLocalization(language).
  - Resolution: Ensure Register(language, factory) or Register<T>(language) is invoked before retrieval.

- Missing translation keys
  - Symptom: Null or empty strings returned for certain properties.
  - Resolution: Implement all abstract properties in the concrete localization class or provide fallbacks.

- Help content not appearing
  - Symptom: Empty or unranked help results.
  - Resolution: Verify HelpTopics metadata and ensure HelpLocalizationBase properties are implemented and tags are populated.

- Cache inconsistencies
  - Symptom: Outdated strings after updating localization.
  - Resolution: Call ClearCache() after registering new factories or hot-swapping implementations.

**Section sources**
- [LocalizationManager.cs:68-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L103)
- [HelpTopics.cs:167-193](file://src/SiliconLife.Default/Help/HelpTopics.cs#L167-L193)

## Conclusion
The i18n system provides a robust foundation for multi-language support and cultural adaptation. By leveraging a centralized manager, abstract base classes, and metadata-driven help localization, the system enables easy addition of new locales, dynamic locale switching, and scalable content management. Following the outlined workflows and best practices ensures maintainable, high-quality multilingual deployments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Best Practices
- Keep localized strings cohesive and context-aware; use formatting helpers for consistent presentation.
- Provide comprehensive tag sets for help topics to improve discoverability.
- Use region variants judiciously; prefer canonical regions when available.
- Validate translations across UI, permissions, help, and calendar components.

### Cultural Sensitivity Considerations
- Respect right-to-left layouts and text directionality if supporting RTL languages.
- Avoid idioms and metaphors that are not universally understood.
- Ensure date/time, number, and currency formats align with regional expectations.

### Quality Assurance for Multilingual Deployments
- Conduct peer reviews for translations.
- Validate UI layout with translated strings to prevent overflow or truncation.
- Test help search and filtering across locales.
- Verify calendar era and dynasty names are accurate and culturally appropriate.

[No sources needed since this section provides general guidance]