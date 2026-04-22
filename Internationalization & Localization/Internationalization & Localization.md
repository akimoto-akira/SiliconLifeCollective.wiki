# Internationalization & Localization

<cite>
**Referenced Files in This Document**
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Default/Localization/EnUS.cs)
- [ZhCN.cs](file://src/SiliconLife.Default/Localization/ZhCN.cs)
- [JaJP.cs](file://src/SiliconLife.Default/Localization/JaJP.cs)
- [EnOther.cs](file://src/SiliconLife.Default/Localization/EnOther.cs)
- [ZhOther.cs](file://src/SiliconLife.Default/Localization/ZhOther.cs)
- [CalendarBase.cs](file://src/SiliconLife.Default/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs)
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
This document explains the internationalization and localization systems used by the project. It covers the LocalizationManager singleton, the LocalizationBase abstraction, and DefaultLocalizationBase implementations for multiple languages. It also documents the calendar system with over thirty cultural calendar implementations, calendar-aware timer resolution, and practical guidance for adding new languages, calendars, and localization providers. The guide emphasizes locale detection, cultural sensitivity, calendar calculations, and best practices for global deployments.

## Project Structure
The internationalization stack is split into two layers:
- Core abstractions and manager live in the core library.
- Default implementations and cultural calendars live in the default application package.

```mermaid
graph TB
subgraph "Core"
LM["LocalizationManager"]
LB["LocalizationBase"]
LG["Language enum"]
end
subgraph "Default"
DLB["DefaultLocalizationBase"]
ENUS["EnUS"]
ZHCN["ZhCN"]
JAJP["JaJP"]
ENOTH["EnOther*"]
ZHOTH["ZhOther*"]
CB["CalendarBase"]
GC["GregorianCalendar"]
CLC["ChineseLunarCalendar"]
HC["HebrewCalendar"]
IC["IslamicCalendar"]
CTR["CalendarTimerResolvers"]
end
LM --> LB
LB --> DLB
DLB --> ENUS
DLB --> ZHCN
DLB --> JAJP
ENUS --> ENOTH
ZHCN --> ZHOTH
CTR --> CB
CB --> GC
CB --> CLC
CB --> HC
CB --> IC
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-200](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L200)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)

## Core Components
- LocalizationManager: Singleton registry and factory for localization providers. It caches instances, exposes registration APIs, and enumerates supported languages.
- LocalizationBase: Abstract contract for localization providers. Defines language metadata and localized strings for UI, logging, memory events, and notifications.
- DefaultLocalizationBase: Extends LocalizationBase with extensive UI and system text for the default application. Provides localized tool names, permission texts, and page titles.
- Language: Enumerates supported locales (e.g., zh-CN, en-US, ja-JP, ko-KR, and regional variants).

Key responsibilities:
- Centralized registration and retrieval of localization providers.
- Consistent contract for localized UI and messaging.
- Extensible language set with regional variants.

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

## Architecture Overview
The system follows a layered pattern:
- Core defines the contract and manager.
- Default implements the contract for multiple languages and calendars.
- CalendarTimerResolvers bridge timers with calendar systems.

```mermaid
classDiagram
class LocalizationManager {
+Instance
+Register(language, factory)
+Register~T~(language)
+GetLocalization(language) LocalizationBase
+TryGetLocalization(language, out) bool
+ClearCache()
+GetRegisteredLanguages() IEnumerable
+IsRegistered(language) bool
}
class LocalizationBase {
<<abstract>>
+LanguageCode string
+LanguageName string
+MemoryCompressionSystemPrompt string
+GetMemoryCompressionUserPrompt(levelDesc, rangeDesc, contentText) string
+SingleChatNameFormat string
+GetSingleChatDisplayName(partnerName) string
+GetLogLevelName(logLevel) string
+FormatMemoryEventSingleChat(partnerName, content) string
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
+PermissionRequestHeader string
+PermissionRequestDescription string
+PermissionRequestTypeLabel string
+PermissionRequestResourceLabel string
+PermissionRequestAllowButton string
+PermissionRequestDenyButton string
+PermissionRequestCacheLabel string
+PermissionRequestDurationLabel string
+PermissionRequestWaitingMessage string
+AllowCodeLabel string
+DenyCodeLabel string
+PermissionReplyInstruction string
+AddToCachePrompt string
+PermissionCacheLabel string
+PermissionCacheDurationLabel string
+PermissionCacheDuration1Hour string
+PermissionCacheDuration24Hours string
+PermissionCacheDuration7Days string
+PermissionCacheDuration30Days string
+GetPermissionTypeName(permissionType) string
+PermissionDialogTitle string
+PermissionTypeLabel string
+PermissionResourceLabel string
+PermissionDetailLabel string
+PermissionAllowButton string
+PermissionDenyButton string
+PermissionRespondFailed string
+PermissionRespondError string
+InitPageTitle string
+InitDescription string
+InitNicknameLabel string
+InitNicknamePlaceholder string
+InitEndpointLabel string
+InitEndpointPlaceholder string
+InitAIClientTypeLabel string
+InitModelLabel string
+InitModelPlaceholder string
+InitSkinLabel string
+InitSkinPlaceholder string
+InitDataDirectoryLabel string
+InitDataDirectoryPlaceholder string
+InitDataDirectoryBrowse string
+InitSkinSelected string
+InitSkinPreviewTitle string
+InitSkinPreviewCardTitle string
+InitSkinPreviewCardContent string
+InitSkinPreviewPrimaryBtn string
+InitSkinPreviewSecondaryBtn string
+InitSubmitButton string
+InitFooterHint string
+InitNicknameRequiredError string
+InitDataDirectoryRequiredError string
+InitCuratorNameLabel string
+InitCuratorNamePlaceholder string
+InitCuratorNameRequiredError string
+InitLanguageLabel string
+InitLanguageSwitchBtn string
+NavMenuChat string
+NavMenuDashboard string
+NavMenuBeings string
+NavMenuAudit string
+NavMenuTasks string
+NavMenuMemory string
+NavMenuKnowledge string
+NavMenuProjects string
+NavMenuLogs string
+NavMenuConfig string
+NavMenuHelp string
+NavMenuAbout string
+PageTitleChat string
+PageTitleDashboard string
+PageTitleBeings string
+PageTitleTasks string
+PageTitleTimers string
+PageTitleMemory string
+PageTitleKnowledge string
+PageTitleProjects string
+PageTitleLogs string
+PageTitleAudit string
+PageTitleConfig string
+PageTitleExecutor string
+PageTitleCodeBrowser string
+PageTitlePermission string
+PageTitleAbout string
+DashboardPageHeader string
+DashboardStatTotalBeings string
+DashboardStatActiveBeings string
+DashboardStatUptime string
+DashboardStatMemory string
+DashboardChartMessageFrequency string
+BeingsPageHeader string
+BeingsTotalCount string
+BeingsNoSelectionPlaceholder string
+BeingsEmptyState string
+BeingsStatusIdle string
+BeingsStatusRunning string
+BeingsDetailIdLabel string
+BeingsDetailStatusLabel string
+BeingsDetailCustomCompileLabel string
+BeingsDetailSoulContentLabel string
+BeingsDetailSoulContentEditLink string
+BeingsBackToList string
+SoulEditorSubtitle string
+BeingsDetailMemoryLabel string
+BeingsDetailMemoryViewLink string
+BeingsDetailPermissionLabel string
+BeingsDetailPermissionEditLink string
+BeingsDetailTimersLabel string
+BeingsDetailTasksLabel string
+BeingsDetailAIClientLabel string
+BeingsDetailAIClientEditLink string
+BeingsYes string
+BeingsNo string
+BeingsNotSet string
+TimersPageHeader string
+TimersTotalCount string
+TimersEmptyState string
+TimersStatusActive string
+TimersStatusPaused string
+TimersStatusTriggered string
+TimersStatusCancelled string
+TimersTypeRecurring string
+TimersTriggerTimeLabel string
+TimersIntervalLabel string
+TimersCalendarLabel string
+TimersTriggeredCountLabel string
+ChatConversationsHeader string
+ChatNoConversationSelected string
+ChatMessageInputPlaceholder string
+ChatSendButton string
+ChatUserDisplayName string
+ChatUserAvatarName string
+ChatDefaultBeingName string
+ChatThinkingSummary string
+GetChatToolCallsSummary(count) string
+AboutPageHeader string
+GetSocialMediaName(platform) string
+ConfigPageHeader string
+ConfigPropertyNameLabel string
+ConfigPropertyValueLabel string
+ConfigActionLabel string
+ConfigEditButton string
+ConfigEditModalTitle string
+ConfigEditPropertyLabel string
+ConfigEditValueLabel string
+ConfigBrowseButton string
+ConfigTimeSettingsLabel string
+ConfigDaysLabel string
+ConfigHoursLabel string
+ConfigMinutesLabel string
+ConfigSecondsLabel string
+ConfigSaveButton string
+ConfigCancelButton string
+ConfigNullValue string
+ConfigEditPrefix string
+ConfigDefaultGroupName string
+ConfigErrorInvalidRequest string
+ConfigErrorInstanceNotFound string
+ConfigErrorPropertyNotFound string
+ConfigErrorConvertInt string
+ConfigErrorConvertLong string
+ConfigErrorConvertDouble string
+ConfigErrorConvertBool string
+ConfigErrorConvertGuid string
+ConfigErrorConvertTimeSpan string
+ConfigErrorConvertDateTime string
+ConfigErrorConvertEnum string
+ConfigErrorUnsupportedType string
+ConfigErrorSaveFailed string
+ConfigSaveFailed string
+ConfigDictionaryLabel string
+ConfigDictKeyLabel string
+ConfigDictValueLabel string
+ConfigDictAddButton string
+ConfigDictDeleteButton string
+ConfigDictEmptyMessage string
+LogsPageHeader string
+LogsTotalCount string
+LogsStartTime string
+LogsEndTime string
+LogsLevelAll string
+LogsFilterButton string
+LogsEmptyState string
+LogsExceptionLabel string
+LogsPrevPage string
+LogsNextPage string
+AuditPageHeader string
+AuditTotalTokens string
+AuditTotalRequests string
+AuditSuccessCount string
+AuditFailureCount string
+AuditPromptTokens string
+AuditCompletionTokens string
+AuditStartTime string
+AuditEndTime string
+AuditFilterButton string
+AuditEmptyState string
+AuditAIClientType string
+AuditAllClientTypes string
+AuditGroupByClient string
+AuditGroupByBeing string
+AuditPrevPage string
+AuditNextPage string
+AuditBeing string
+AuditAllBeings string
+AuditTimeToday string
+AuditTimeWeek string
+AuditTimeMonth string
+AuditTimeYear string
+AuditExport string
+AuditTrendTitle string
+AuditTrendPrompt string
+AuditTrendCompletion string
+AuditTrendTotal string
+AuditTooltipDate string
+AuditTooltipPrompt string
+AuditTooltipCompletion string
+AuditTooltipTotal string
+GetConfigGroupName(groupKey) string
+GetConfigDisplayName(displayNameKey, out found) string
+GetConfigDescription(descriptionKey) string
+GetLogLevelName(logLevel) string
+GetToolDisplayName(toolName) string
+DefaultCuratorSoul string
}
class CalendarBase {
<<abstract>>
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class GregorianCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class ChineseLunarCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class HebrewCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class IslamicCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class CalendarTimerResolvers {
+CreateResolver(registryFactory) CalendarNextOccurrenceResolver
+CreateConverter(registryFactory) CalendarDateTimeConverter
+CreatePendingChecker() TimerPendingChecker
}
LocalizationManager --> LocalizationBase : "manages"
LocalizationBase <|-- DefaultLocalizationBase : "implements"
DefaultLocalizationBase <|-- EnUS
DefaultLocalizationBase <|-- ZhCN
DefaultLocalizationBase <|-- JaJP
EnUS <|-- EnOther
ZhCN <|-- ZhOther
CalendarTimerResolvers --> CalendarBase : "uses"
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseLunarCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- IslamicCalendar
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-200](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L200)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

## Detailed Component Analysis

### LocalizationManager
Responsibilities:
- Singleton access via a lazy-initialized instance.
- Registration of localization factories keyed by Language.
- Caching of localization instances to avoid repeated construction.
- Safe retrieval with exceptions for unregistered languages.
- Enumeration and registration checks for supported languages.

Implementation highlights:
- Thread-safe lazy initialization.
- Factory-based registration decouples consumers from concrete types.
- Cache invalidation via ClearCache.

```mermaid
sequenceDiagram
participant Client as "Client"
participant LM as "LocalizationManager"
participant Cache as "Cache"
participant Factory as "Factory"
participant Provider as "LocalizationBase"
Client->>LM : GetLocalization(language)
LM->>Cache : TryGetValue(language)
alt cache hit
Cache-->>LM : provider
LM-->>Client : provider
else cache miss
LM->>Factory : TryGetValue(language)
Factory-->>LM : factory
LM->>Factory : new()
Factory-->>LM : provider
LM->>Cache : store(provider)
LM-->>Client : provider
end
```

**Diagram sources**
- [LocalizationManager.cs:67-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L83)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)

### LocalizationBase and DefaultLocalizationBase
LocalizationBase defines the minimal contract for localization providers:
- Language metadata (code, name).
- Memory compression prompts.
- Chat session naming.
- Log level names.
- Memory event formatting for various contexts.
- Timer notification formatting.

DefaultLocalizationBase extends the contract with comprehensive UI text for:
- Initialization page (labels, placeholders, buttons).
- Navigation menus and page titles.
- Dashboard statistics and charts.
- Beings management (status, detail views).
- Timers management (status, intervals, calendar condition).
- Chat UI (conversations, input, tool calls).
- About page and social media labels.
- Configuration page (groups, display names, descriptions, errors).
- Logs and audit pages.
- Tool display names.
- Default curator soul prompt.

Practical implications:
- All UI strings are centralized in language-specific classes.
- Regional variants reuse base classes with minimal overrides.
- Consistent formatting methods for memory and timer events.

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-200](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L200)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

### Calendar System and Cultural Calendars
CalendarBase provides a uniform interface for calendar systems:
- Unique calendar ID and display name.
- Component definitions (e.g., year, month, day, hour, minute, second, weekday).
- Conversion from DateTime to calendar components.
- Localization of component values.
- Formatting and parsing of date strings.
- Human-readable localization.

Concrete calendars demonstrate diverse algorithms:
- GregorianCalendar: Solar calendar with localized month/day/weekday names.
- ChineseLunarCalendar: Lunisolar calendar with leap month support and fixed data tables.
- HebrewCalendar: Lunisolar calendar with Metonic cycle rules.
- IslamicCalendar: Tabular Hijri calendar.

```mermaid
classDiagram
class CalendarBase {
<<abstract>>
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class GregorianCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class ChineseLunarCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class HebrewCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
class IslamicCalendar {
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(componentId, componentValue, out result) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
}
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseLunarCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- IslamicCalendar
```

**Diagram sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)

### CalendarTimerResolvers
Purpose:
- Bridge timer system with calendar-based scheduling.
- Provide next occurrence resolution, date-time conversion, and pending checks.
- Support both real calendars and a virtual “interval” calendar for time-only conditions.

Behavior:
- Resolver: For non-interval calendars, iterates days until conditions match; for interval, computes directly from time-span conditions.
- Converter: Converts DateTime to calendar components via CalendarBase.
- Pending checker: Determines if a timer should trigger based on status and conditions.

```mermaid
flowchart TD
Start(["Resolve Calendar Next Occurrence"]) --> CheckInterval{"calendarId == 'interval'?"}
CheckInterval --> |Yes| Interval["Compute from time-span conditions"]
CheckInterval --> |No| Registry["Load calendar registry"]
Registry --> Lookup{"calendarId found?"}
Lookup --> |No| ReturnNull["Return null"]
Lookup --> |Yes| Iterate["Iterate days from anchor"]
Iterate --> Match{"Components match conditions?"}
Match --> |Yes| ReturnCandidate["Return candidate + time-of-day"]
Match --> |No| NextDay["Advance one day"] --> Iterate
Interval --> End(["Resolved DateTime"])
ReturnCandidate --> End
ReturnNull --> End
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-176](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L176)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

### Practical Examples

#### Adding a New Language
Steps:
1. Define a new class inheriting from DefaultLocalizationBase.
2. Override language metadata (LanguageCode, LanguageName).
3. Provide localized strings for UI, permissions, navigation, pages, and tools.
4. Register the language with LocalizationManager.Register(Language, factory).

Example paths:
- Base contract: [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- Example implementations: [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800), [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800), [JaJP.cs:21-200](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L200)
- Registration: [LocalizationManager.cs:41-60](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L60)

#### Implementing a Cultural Calendar
Steps:
1. Create a class inheriting from CalendarBase.
2. Implement CalendarId, CalendarName, GetComponents, FromDateTime, TryGetComponentValueLocalization, Format, Parse, and Localize.
3. Use localization provider for month/day/weekday/year names.
4. Integrate with CalendarTimerResolvers for scheduling.

Example paths:
- Base contract: [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- Examples: [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129), [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218), [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191), [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)
- Timer integration: [CalendarTimerResolvers.cs:39-176](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L176)

#### Customizing Localization Providers
- Override DefaultLocalizationBase methods to tailor UI text, error messages, and tool names.
- Regional variants reuse base classes (e.g., EnOther, ZhOther) to minimize duplication.

Example paths:
- Regional variants: [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160), [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)

#### Handling Right-to-Left Languages
- The provided calendars and localization classes do not include explicit RTL layout adjustments.
- For RTL languages, consider:
  - Applying CSS directionality in UI skins.
  - Ensuring text rendering libraries support bidirectional text.
  - Validating calendar formatting and date parsing with locale-specific cultures.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- LocalizationManager depends on Language keys and factory delegates.
- DefaultLocalizationBase implementations depend on shared UI text contracts.
- CalendarBase implementations depend on DefaultLocalizationBase for localized names.
- CalendarTimerResolvers depend on CalendarBase registry and timer system contracts.

```mermaid
graph LR
LM["LocalizationManager"] --> LB["LocalizationBase"]
LB --> DLB["DefaultLocalizationBase"]
DLB --> ENUS["EnUS"]
DLB --> ZHCN["ZhCN"]
DLB --> JAJP["JaJP"]
ENUS --> ENOTH["EnOther*"]
ZHCN --> ZHOTH["ZhOther*"]
CTR["CalendarTimerResolvers"] --> CB["CalendarBase"]
CB --> GC["GregorianCalendar"]
CB --> CLC["ChineseLunarCalendar"]
CB --> HC["HebrewCalendar"]
CB --> IC["IslamicCalendar"]
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-200](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L200)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

## Performance Considerations
- Caching: LocalizationManager caches providers to avoid repeated instantiation.
- Minimal allocations: Calendar conversions compute component dictionaries on demand; reuse where possible.
- Parsing/formatting: Prefer invariant culture parsing for calendar strings to avoid locale overhead.
- Timer resolution: CalendarTimerResolvers iterate days for non-interval calendars; keep conditions minimal to reduce search space.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unregistered language: Ensure the language is registered via LocalizationManager.Register before retrieval.
- Missing localized strings: Verify DefaultLocalizationBase overrides for the target language.
- Calendar parsing failures: Confirm input format matches expected patterns (e.g., yyyy-MM-dd or extended).
- Timer not triggering: Check timer status and conditions; ensure calendarId exists in the registry.

**Section sources**
- [LocalizationManager.cs:67-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L83)
- [CalendarTimerResolvers.cs:39-176](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L176)

## Conclusion
The project’s internationalization and localization system centers on a clean separation of concerns:
- Core abstractions define contracts and a singleton manager.
- Default implementations provide comprehensive UI text for multiple languages and regional variants.
- The calendar system offers a robust, extensible framework for cultural calendars integrated with timer scheduling.

Adhering to the provided patterns enables safe extension for new languages, calendars, and localization providers while maintaining consistency and performance.

## Appendices

### Locale Detection and Regional Preferences
- Language selection is driven by the Language enum and DefaultLocalizationBase implementations.
- Regional variants (e.g., en-GB, zh-SG) inherit from base language classes to minimize duplication.
- Calendar-aware timers use calendar IDs to resolve occurrences; ensure the appropriate calendar is registered.

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [EnOther.cs:21-160](file://src/SiliconLife.Default/Localization/EnOther.cs#L21-L160)
- [ZhOther.cs:21-81](file://src/SiliconLife.Default/Localization/ZhOther.cs#L21-L81)
- [CalendarTimerResolvers.cs:39-176](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L176)