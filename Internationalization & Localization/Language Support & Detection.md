# Language Support & Detection

<cite>
**Referenced Files in This Document**
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Default/Localization/EnUS.cs)
- [ZhCN.cs](file://src/SiliconLife.Default/Localization/ZhCN.cs)
- [JaJP.cs](file://src/SiliconLife.Default/Localization/JaJP.cs)
- [KoKR.cs](file://src/SiliconLife.Default/Localization/KoKR.cs)
- [ZhHK.cs](file://src/SiliconLife.Default/Localization/ZhHK.cs)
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
This document explains the language support and automatic detection mechanisms in the project. It covers the Language enumeration system, locale codes, regional variant handling, and how the application selects and applies localization. It also documents right-to-left language considerations, character encoding, font rendering requirements, practical language switching examples, locale-aware formatting, cultural adaptation patterns, and multilingual UI considerations. Finally, it outlines fallback strategies, regional customization options, and best practices for supporting diverse linguistic communities.

## Project Structure
The localization system is composed of:
- A core abstraction that defines language metadata and localized text templates
- A registry and manager that bind languages to their implementations
- Concrete localization implementations for supported locales
- Application startup logic that registers localizations and applies the configured language

```mermaid
graph TB
subgraph "Core"
L["Language (enum)"]
LB["LocalizationBase (abstract)"]
LM["LocalizationManager (singleton)"]
end
subgraph "Default Implementations"
DLB["DefaultLocalizationBase (abstract)"]
ZHCN["ZhCN"]
ENUS["EnUS"]
ZHHK["ZhHK"]
JAJP["JaJP"]
KOKR["KoKR"]
end
subgraph "Application"
P["Program.Main"]
end
L --> LM
LB --> LM
DLB --> ZHCN
DLB --> ENUS
DLB --> ZHHK
DLB --> JAJP
DLB --> KOKR
P --> LM
P --> DLB
```

**Diagram sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [ZhHK.cs:21-800](file://src/SiliconLife.Default/Localization/ZhHK.cs#L21-L800)
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)
- [Program.cs:23-295](file://src/SiliconLife.Default/Program.cs#L23-L295)

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)

## Core Components
- Language enumeration: Defines supported languages and regional variants (e.g., EnUS, EnGB, EnCA, ZhCN, ZhHK, JaJP, KoKR).
- LocalizationBase: Declares language metadata (code, name) and localized text templates for UI, logging, memory compression, and notifications.
- DefaultLocalizationBase: Extends LocalizationBase with extensive UI strings and configuration labels.
- LocalizationManager: Singleton registry that binds Language keys to factory functions and caches instances.
- Program registration: Registers all localization implementations during application startup.

Key responsibilities:
- Language selection: Derived from configuration (e.g., DefaultConfigData.Language).
- Factory pattern: LocalizationManager lazily instantiates implementations and caches them.
- Locale-aware formatting: Implemented via localized templates and helpers (e.g., calendar and tool names).

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)

## Architecture Overview
The application initializes configuration, registers localizations, selects a language from configuration, and retrieves the corresponding localization instance from the manager. The UI and services consume localized strings from the active localization.

```mermaid
sequenceDiagram
participant App as "Program.Main"
participant Config as "Config"
participant LM as "LocalizationManager"
participant Impl as "DefaultLocalizationBase"
App->>Config : Load configuration
App->>LM : Register localizations
App->>LM : GetLocalization(Language)
LM-->>App : DefaultLocalizationBase instance
App->>Impl : Use localized strings (UI, logs, etc.)
```

**Diagram sources**
- [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

## Detailed Component Analysis

### Language Enumeration System
- Purpose: Centralized enumeration of supported languages and regional variants.
- Coverage: Simplified and Traditional Chinese variants, major English variants, Japanese, and Korean.
- Usage: Passed to LocalizationManager to retrieve the appropriate localization implementation.

```mermaid
classDiagram
class Language {
<<enumeration>>
+ZhCN
+EnUS
+EnGB
+EnCA
+EnAU
+EnIN
+EnSG
+EnZA
+EnIE
+EnNZ
+EnMY
+ZhHK
+ZhSG
+ZhMO
+ZhTW
+ZhMY
+JaJP
+KoKR
}
```

**Diagram sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

### Localization Abstractions
- LocalizationBase: Declares language metadata (LanguageCode, LanguageName) and localized templates for memory compression, chat, logs, and timer notifications.
- DefaultLocalizationBase: Adds extensive UI strings for pages, navigation, dialogs, configuration, and tool names.

```mermaid
classDiagram
class LocalizationBase {
+string LanguageCode
+string LanguageName
+string MemoryCompressionSystemPrompt
+string GetMemoryCompressionUserPrompt(levelDesc, rangeDesc, contentText)
+string SingleChatNameFormat
+string GetSingleChatDisplayName(partnerName)
+string GetLogLevelName(logLevel)
+string FormatMemoryEventSingleChat(partnerName, content)
+string FormatMemoryEventGroupChat(sessionId, content)
+string FormatMemoryEventToolCall(toolNames)
+string FormatMemoryEventTask(content)
+string FormatMemoryEventTimer(content)
+string FormatMemoryEventTimerError(timerName, error)
+string FormatTimerStartNotification(timerName)
+string FormatTimerEndNotification(timerName, result)
+string FormatTimerErrorNotification(timerName, error)
}
class DefaultLocalizationBase {
+string WelcomeMessage
+string BrandName
+string InputPrompt
+string ShutdownMessage
+string ConfigCorruptedError
+string ConfigCreatedWithDefaults
+string AIConnectionError
+string AIRequestError
+string DataDirectoryCreateError
+string ThinkingMessage
+string ToolCallMessage
+string ErrorMessage
+string UnexpectedErrorMessage
+string PermissionDeniedMessage
+string PermissionAskPrompt
+string PermissionRequestHeader
+string PermissionRequestDescription
+string PermissionRequestTypeLabel
+string PermissionRequestResourceLabel
+string PermissionRequestAllowButton
+string PermissionRequestDenyButton
+string PermissionRequestCacheLabel
+string PermissionRequestDurationLabel
+string PermissionRequestWaitingMessage
+string AllowCodeLabel
+string DenyCodeLabel
+string PermissionReplyInstruction
+string AddToCachePrompt
+string PermissionCacheLabel
+string PermissionCacheDurationLabel
+string PermissionCacheDuration1Hour
+string PermissionCacheDuration24Hours
+string PermissionCacheDuration7Days
+string PermissionCacheDuration30Days
+string GetPermissionTypeName(permissionType)
+string PermissionDialogTitle
+string PermissionTypeLabel
+string PermissionResourceLabel
+string PermissionDetailLabel
+string PermissionAllowButton
+string PermissionDenyButton
+string PermissionRespondFailed
+string PermissionRespondError
+string GetPermissionRuleComment(key)
+string PermissionRulesSection
+string PermissionEditorSection
+string PermissionSaveMissingBeingId
+string PermissionSaveMissingCode
+string PermissionSaveLoaderNotAvailable
+string PermissionSaveRemoveFailed
+string PermissionSaveRemoveSuccess
+string PermissionSaveSecurityScanFailed
+string PermissionSaveCompilationFailed
+string PermissionSaveSuccess
+string PermissionSaveError
+string KnowledgePageHeader
+string KnowledgeLoadingState
+string SingleChatNameFormat
+string ChatConversationsHeader
+string ChatNoConversationSelected
+string ChatMessageInputPlaceholder
+string ChatSendButton
+string ChatUserDisplayName
+string ChatUserAvatarName
+string ChatDefaultBeingName
+string ChatThinkingSummary
+string GetChatToolCallsSummary(count)
+string DashboardPageHeader
+string DashboardStatTotalBeings
+string DashboardStatActiveBeings
+string DashboardStatUptime
+string DashboardStatMemory
+string DashboardChartMessageFrequency
+string BeingsPageHeader
+string BeingsTotalCount
+string BeingsNoSelectionPlaceholder
+string BeingsEmptyState
+string BeingsStatusIdle
+string BeingsStatusRunning
+string BeingsDetailIdLabel
+string BeingsDetailStatusLabel
+string BeingsDetailCustomCompileLabel
+string BeingsDetailSoulContentLabel
+string BeingsDetailSoulContentEditLink
+string BeingsBackToList
+string SoulEditorSubtitle
+string BeingsDetailMemoryLabel
+string BeingsDetailMemoryViewLink
+string BeingsDetailPermissionLabel
+string BeingsDetailPermissionEditLink
+string BeingsDetailTimersLabel
+string BeingsDetailTasksLabel
+string BeingsDetailAIClientLabel
+string BeingsDetailAIClientEditLink
+string BeingsYes
+string BeingsNo
+string BeingsNotSet
+string TimersPageHeader
+string TimersTotalCount
+string TimersEmptyState
+string TimersStatusActive
+string TimersStatusPaused
+string TimersStatusTriggered
+string TimersStatusCancelled
+string TimersTypeRecurring
+string TimersTriggerTimeLabel
+string TimersIntervalLabel
+string TimersCalendarLabel
+string TimersTriggeredCountLabel
+string AboutPageHeader
+string AboutAppName
+string AboutVersionLabel
+string AboutDescription
+string AboutAuthorLabel
+string AboutAuthorName
+string AboutLicenseLabel
+string AboutCopyright
+string AboutGitHubLink
+string AboutGiteeLink
+string AboutSocialMediaLabel
+string GetSocialMediaName(platform)
+string ConfigPageHeader
+string ConfigPropertyNameLabel
+string ConfigPropertyValueLabel
+string ConfigActionLabel
+string ConfigEditButton
+string ConfigEditModalTitle
+string ConfigEditPropertyLabel
+string ConfigEditValueLabel
+string ConfigBrowseButton
+string ConfigTimeSettingsLabel
+string ConfigDaysLabel
+string ConfigHoursLabel
+string ConfigMinutesLabel
+string ConfigSecondsLabel
+string ConfigSaveButton
+string ConfigCancelButton
+string ConfigNullValue
+string ConfigEditPrefix
+string ConfigDefaultGroupName
+string ConfigErrorInvalidRequest
+string ConfigErrorInstanceNotFound
+string ConfigErrorPropertyNotFound
+string ConfigErrorConvertInt
+string ConfigErrorConvertLong
+string ConfigErrorConvertDouble
+string ConfigErrorConvertBool
+string ConfigErrorConvertGuid
+string ConfigErrorConvertTimeSpan
+string ConfigErrorConvertDateTime
+string ConfigErrorConvertEnum
+string ConfigErrorUnsupportedType
+string ConfigErrorSaveFailed
+string ConfigSaveFailed
+string ConfigDictionaryLabel
+string ConfigDictKeyLabel
+string ConfigDictValueLabel
+string ConfigDictAddButton
+string ConfigDictDeleteButton
+string ConfigDictEmptyMessage
+string GetConfigGroupName(groupKey)
+string GetConfigDisplayName(displayNameKey, out found)
+string GetConfigDescription(descriptionKey)
+string LogsPageHeader
+string LogsTotalCount
+string LogsStartTime
+string LogsEndTime
+string LogsLevelAll
+string LogsFilterButton
+string LogsEmptyState
+string LogsExceptionLabel
+string LogsPrevPage
+string LogsNextPage
+string AuditPageHeader
+string AuditTotalTokens
+string AuditTotalRequests
+string AuditSuccessCount
+string AuditFailureCount
+string AuditPromptTokens
+string AuditCompletionTokens
+string AuditStartTime
+string AuditEndTime
+string AuditFilterButton
+string AuditEmptyState
+string AuditAIClientType
+string AuditAllClientTypes
+string AuditGroupByClient
+string AuditGroupByBeing
+string AuditPrevPage
+string AuditNextPage
+string AuditBeing
+string AuditAllBeings
+string AuditTimeToday
+string AuditTimeWeek
+string AuditTimeMonth
+string AuditTimeYear
+string AuditExport
+string AuditTrendTitle
+string AuditTrendPrompt
+string AuditTrendCompletion
+string AuditTrendTotal
+string AuditTooltipDate
+string AuditTooltipPrompt
+string AuditTooltipCompletion
+string AuditTooltipTotal
+string GetLogLevelName(logLevel)
+string GetToolDisplayName(toolName)
+string DefaultCuratorSoul
}
LocalizationBase <|-- DefaultLocalizationBase
```

**Diagram sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

### Localization Manager
- Singleton registry that maps Language to factory functions and caches instances.
- Provides methods to register, retrieve, and check availability of localizations.
- Throws KeyNotFoundException when a language is not registered.

```mermaid
classDiagram
class LocalizationManager {
-Dictionary~Language, Func~LocalizationBase~~ _localizationFactories
-Dictionary~Language, LocalizationBase~ _cache
+Register(language, factory)
+Register~T~(language)
+GetLocalization(language) LocalizationBase
+TryGetLocalization(language, out localization) bool
+ClearCache()
+GetRegisteredLanguages() IEnumerable~Language~
+IsRegistered(language) bool
}
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

### Regional Variants and Locale Codes
- LanguageCode: Used for locale identification (e.g., "en-US", "zh-CN", "ja-JP", "ko-KR").
- Regional variants: English (GB, CA, AU, IN, SG, ZA, IE, NZ, MY) and Chinese (HK, SG, MO, TW, MY).
- Implementation classes: Each locale provides localized strings for UI, permissions, logs, and configuration.

Examples of locale codes and implementations:
- EnUS: "en-US"
- EnGB: "en-GB"
- ZhCN: "zh-CN"
- ZhHK: "zh-HK"
- JaJP: "ja-JP"
- KoKR: "ko-KR"

**Section sources**
- [EnUS.cs:26](file://src/SiliconLife.Default/Localization/EnUS.cs#L26)
- [ZhCN.cs:26](file://src/SiliconLife.Default/Localization/ZhCN.cs#L26)
- [ZhHK.cs:26](file://src/SiliconLife.Default/Localization/ZhHK.cs#L26)
- [JaJP.cs:26](file://src/SiliconLife.Default/Localization/JaJP.cs#L26)
- [KoKR.cs:26](file://src/SiliconLife.Default/Localization/KoKR.cs#L26)

### Automatic Language Detection and Selection
- Language selection is driven by configuration (e.g., DefaultConfigData.Language).
- At startup, the application loads configuration, registers localizations, and retrieves the localization instance matching the configured language.
- The manager caches the instance to avoid repeated instantiation.

```mermaid
sequenceDiagram
participant Startup as "Program.Main"
participant Config as "Config"
participant LM as "LocalizationManager"
participant Loc as "DefaultLocalizationBase"
Startup->>Config : Initialize and LoadConfig
Startup->>LM : Register<ZhCN>, Register<EnUS>, Register<ZhHK>, Register<JaJP>, Register<KoKR>
Startup->>LM : GetLocalization(configData.Language)
LM-->>Startup : Loc instance
Startup->>Loc : Use localized strings
```

**Diagram sources**
- [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)

**Section sources**
- [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)

### Right-to-Left Language Support
- No explicit RTL layout or directionality APIs are present in the localization abstractions or implementations.
- UI directionality is not handled in the provided code; therefore, RTL languages are not supported in the current implementation.

Recommendations:
- Introduce a Direction property on LocalizationBase and DefaultLocalizationBase.
- Apply CSS direction and writing-mode properties conditionally in the UI layer.
- Ensure text alignment, icon mirroring, and layout adjustments for RTL languages.

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

### Character Encoding and Font Rendering
- Character encoding: The project uses UTF-8 for source files and stores localized strings as UTF-8 text. Ensure web server and file systems preserve UTF-8.
- Font rendering: Implement font stacks that include glyphs for target scripts (e.g., Han for Chinese, Hiragana/Katakana for Japanese, Hangul for Korean).
- UI text rendering: Use CSS font-family fallback lists and ensure emoji and symbol coverage.

[No sources needed since this section provides general guidance]

### Practical Examples

#### Language Switching
- Configure the application language via configuration (e.g., DefaultConfigData.Language).
- On restart, the application loads the new language and applies localized strings.

Example paths:
- Configuration load and localization retrieval: [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- Registration of localizations: [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)

#### Locale-Aware Formatting
- Use localized templates for memory compression prompts and chat summaries.
- Example: [DefaultLocalizationBase.cs:227-235](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L227-L235), [DefaultLocalizationBase.cs:472-473](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L472-L473)

#### Cultural Adaptation Patterns
- Permission rule comments and UI labels reflect cultural nuances (e.g., Chinese, Japanese, Korean).
- Example: [ZhCN.cs:360-440](file://src/SiliconLife.Default/Localization/ZhCN.cs#L360-L440), [JaJP.cs:360-440](file://src/SiliconLife.Default/Localization/JaJP.cs#L360-L440), [KoKR.cs:360-440](file://src/SiliconLife.Default/Localization/KoKR.cs#L360-L440)

#### Multilingual UI Considerations
- Use localized strings for page titles, navigation menus, and dialog buttons.
- Example: [EnUS.cs:271-300](file://src/SiliconLife.Default/Localization/EnUS.cs#L271-L300), [ZhCN.cs:271-300](file://src/SiliconLife.Default/Localization/ZhCN.cs#L271-L300), [ZhHK.cs:126-155](file://src/SiliconLife.Default/Localization/ZhHK.cs#L126-L155), [JaJP.cs:271-300](file://src/SiliconLife.Default/Localization/JaJP.cs#L271-L300), [KoKR.cs:271-300](file://src/SiliconLife.Default/Localization/KoKR.cs#L271-L300)

### Language Fallback Strategies
- If a language is not registered, LocalizationManager throws a KeyNotFoundException when retrieving it.
- Fallback strategy: Register a default language (e.g., EnUS) and validate configuration to ensure a valid Language is always available.

Validation and caching:
- TryGetLocalization provides a safe retrieval path that returns false when unavailable.
- ClearCache allows refreshing localization instances after dynamic updates.

**Section sources**
- [LocalizationManager.cs:68-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L103)

### Regional Customization Options
- Regional variants: English (multiple), Chinese (multiple), Japanese, and Korean.
- Calendar and tool name localizations are included in DefaultLocalizationBase implementations.
- Example: [DefaultLocalizationBase.cs:596-758](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L596-L758)

**Section sources**
- [DefaultLocalizationBase.cs:596-758](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L596-L758)

## Dependency Analysis
The application depends on:
- Configuration for language selection
- LocalizationManager for language resolution
- DefaultLocalizationBase implementations for localized resources

```mermaid
graph TB
Config["Config (DefaultConfigData)"]
LM["LocalizationManager"]
Impl["DefaultLocalizationBase implementations"]
Config --> LM
LM --> Impl
```

**Diagram sources**
- [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)

**Section sources**
- [Program.cs:43-54](file://src/SiliconLife.Default/Program.cs#L43-L54)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)

## Performance Considerations
- Caching: LocalizationManager caches instances to avoid repeated factory invocations.
- Lazy initialization: Factories are invoked only when a language is first requested.
- Recommendations: Keep localized strings compact; avoid heavy computations inside localized templates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- KeyNotFoundException on language retrieval: Indicates the language is not registered. Verify registration in Program.cs and that the configuration value matches a registered Language.
- Incorrect language after switching: Ensure configuration is saved and the application restarted to reload localization.
- Missing localized strings: Confirm the specific localization implementation provides the required string; otherwise, add it to the appropriate DefaultLocalizationBase subclass.

**Section sources**
- [LocalizationManager.cs:82](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L82)
- [Program.cs:216-242](file://src/SiliconLife.Default/Program.cs#L216-L242)

## Conclusion
The project implements a robust, extensible localization system centered on a Language enumeration, a LocalizationManager registry, and concrete DefaultLocalizationBase implementations. Language selection is driven by configuration, with caching and safe retrieval mechanisms. While the system supports multiple regional variants and extensive UI localization, it currently lacks explicit RTL support and directionality handling. By following the best practices outlined here, developers can extend support to additional languages, improve RTL readiness, and maintain high-quality cultural adaptations.

## Appendices

### Appendix A: Supported Languages and Locale Codes
- Simplified Chinese: ZhCN ("zh-CN")
- Traditional Chinese (Hong Kong): ZhHK ("zh-HK")
- English (United States): EnUS ("en-US")
- English (United Kingdom): EnGB ("en-GB")
- English (Canada): EnCA ("en-CA")
- English (Australia): EnAU ("en-AU")
- English (India): EnIN ("en-IN")
- English (Singapore): EnSG ("en-SG")
- English (South Africa): EnZA ("en-ZA")
- English (Ireland): EnIE ("en-IE")
- English (New Zealand): EnNZ ("en-NZ")
- English (Malaysia): EnMY ("en-MY")
- Japanese: JaJP ("ja-JP")
- Korean: KoKR ("ko-KR")

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [EnUS.cs:26](file://src/SiliconLife.Default/Localization/EnUS.cs#L26)
- [ZhCN.cs:26](file://src/SiliconLife.Default/Localization/ZhCN.cs#L26)
- [ZhHK.cs:26](file://src/SiliconLife.Default/Localization/ZhHK.cs#L26)
- [JaJP.cs:26](file://src/SiliconLife.Default/Localization/JaJP.cs#L26)
- [KoKR.cs:26](file://src/SiliconLife.Default/Localization/KoKR.cs#L26)