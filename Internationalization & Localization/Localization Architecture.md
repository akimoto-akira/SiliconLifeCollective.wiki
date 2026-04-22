# Localization Architecture

<cite>
**Referenced Files in This Document**
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Default/Localization/EnUS.cs)
- [ZhCN.cs](file://src/SiliconLife.Default/Localization/ZhCN.cs)
- [JaJP.cs](file://src/SiliconLife.Default/Localization/JaJP.cs)
- [KoKR.cs](file://src/SiliconLife.Default/Localization/KoKR.cs)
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
This document explains the localization architecture used by the SiliconLifeCollective project. It covers the singleton LocalizationManager, the factory registration mechanism, the caching strategy, the abstract LocalizationBase design, language enumeration, and the inheritance patterns used by default localization implementations. Practical guidance is included for registering custom localizations, implementing new language providers, and managing the localization lifecycle. Thread-safety considerations, performance optimizations via caching, and best practices for extensibility are also addressed.

## Project Structure
The localization system is composed of:
- Core abstractions and manager in the SiliconLife.Core.Localization namespace
- Default implementations in SiliconLife.Default.Localization
- Language enumeration shared across both layers

```mermaid
graph TB
subgraph "Core"
LM["LocalizationManager.cs"]
LB["LocalizationBase.cs"]
LG["Language.cs"]
end
subgraph "Default Implementations"
DLB["DefaultLocalizationBase.cs"]
EN["EnUS.cs"]
ZH["ZhCN.cs"]
JA["JaJP.cs"]
KO["KoKR.cs"]
end
LM --> LG
LM --> LB
LB --> DLB
DLB --> EN
DLB --> ZH
DLB --> JA
DLB --> KO
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

## Core Components
- LocalizationManager: Singleton that registers factories for languages and caches instances. Provides lookup, try-get, clearing cache, and registration inspection.
- LocalizationBase: Abstract base defining the contract for localization providers, including language metadata and UI/logic text placeholders.
- Language: Enumerates supported locales used as keys for registration and retrieval.
- DefaultLocalizationBase: Extends LocalizationBase with extensive UI and configuration text properties for the default implementation.

Key responsibilities:
- Registration: Register<T>() and Register(language, factory) accept factory delegates or generic types.
- Retrieval: GetLocalization(language) returns cached instances or creates on demand.
- Caching: Instances are cached per language; cache is cleared when a language’s factory is re-registered.
- Inspection: GetRegisteredLanguages() and IsRegistered() expose registration state.

**Section sources**
- [LocalizationManager.cs:30-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L30-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

## Architecture Overview
The system follows a singleton manager with a factory registry and in-memory cache. Clients request a localization provider by Language; the manager returns a cached instance if present, otherwise invokes the registered factory to construct and cache it.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Manager as "LocalizationManager"
participant Factory as "Registered Factory"
participant Cache as "Instance Cache"
Client->>Manager : GetLocalization(language)
Manager->>Cache : TryGetValue(language)
alt Found in cache
Cache-->>Manager : instance
Manager-->>Client : instance
else Not found
Manager->>Factory : factory()
Factory-->>Manager : new instance
Manager->>Cache : store(instance)
Manager-->>Client : instance
end
```

**Diagram sources**
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)

## Detailed Component Analysis

### LocalizationManager (Singleton)
- Singleton pattern: Uses Lazy<T> to ensure thread-safe, single-instance creation.
- Factory registry: Stores Func<LocalizationBase> keyed by Language.
- Instance cache: Stores LocalizationBase instances keyed by Language.
- Public API:
  - Register(Language, Func<LocalizationBase>) and Register<T>(Language)
  - GetLocalization(Language) with KeyNotFoundException on missing registration
  - TryGetLocalization(Language, out instance) for safe retrieval
  - ClearCache(), GetRegisteredLanguages(), IsRegistered(Language)

Thread-safety:
- Lazy<T> ensures thread-safe singleton initialization.
- Dictionary access is not synchronized; concurrent reads/writes to factories/cache are not protected. If concurrent registration is required, consider adding locks around dictionary mutations.

Caching behavior:
- On successful registration, the manager removes the language from cache to force recreation on next access.
- Subsequent GetLocalization calls return the cached instance until ClearCache() is invoked.

**Section sources**
- [LocalizationManager.cs:21-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L21-L131)

### LocalizationBase (Abstract Base)
Defines the contract for localization providers:
- Language metadata: LanguageCode, LanguageName
- Memory compression prompts: MemoryCompressionSystemPrompt and GetMemoryCompressionUserPrompt
- Chat-related: SingleChatNameFormat and GetSingleChatDisplayName
- Log level display: GetLogLevelName
- Memory events: FormatMemoryEventSingleChat, FormatMemoryEventGroupChat, FormatMemoryEventToolCall, FormatMemoryEventTask, FormatMemoryEventTimer, FormatMemoryEventTimerError
- Timer notifications: FormatTimerStartNotification, FormatTimerEndNotification, FormatTimerErrorNotification

DefaultLocalizationBase extends LocalizationBase with UI text and configuration labels, enabling rich localization for the default implementation.

**Section sources**
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

### Language Enumeration
Enumerates supported locales used as keys for registration and retrieval. Examples include:
- ZhCN, EnUS, EnGB, EnCA, EnAU, EnIN, EnSG, EnZA, EnIE, EnNZ, EnMY, ZhHK, ZhSG, ZhMO, ZhTW, ZhMY, JaJP, KoKR

These values are used to register factories and to retrieve localized providers.

**Section sources**
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

### Default Localization Implementations
Each locale (e.g., EnUS, ZhCN, JaJP, KoKR) implements DefaultLocalizationBase, overriding:
- Language metadata (LanguageCode, LanguageName)
- UI text and configuration labels
- Permission, navigation, page titles, dashboard, beings, timers, chat, knowledge, logs, audit, and config sections
- Tool display names and other localized strings

These implementations demonstrate the contract defined by DefaultLocalizationBase and LocalizationBase.

**Section sources**
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)

### Registration and Factory Pattern
Registration flow:
- Register<T>(Language) stores a factory that constructs new T() instances.
- Register(Language, Func<LocalizationBase>) stores a custom factory delegate.
- On registration, the cached instance for that language is removed to ensure fresh instantiation on next retrieval.

Retrieval flow:
- GetLocalization(language) checks cache; if absent, invokes factory and caches the result.
- TryGetLocalization(language, out instance) avoids exceptions and returns a boolean success indicator.

```mermaid
flowchart TD
Start(["Register or Get"]) --> RegCheck{"Register call?"}
RegCheck --> |Yes| StoreFactory["Store factory for Language"]
StoreFactory --> ClearCache["Remove cached instance"]
RegCheck --> |No| GetCall["GetLocalization(language)"]
GetCall --> CacheHit{"Cached?"}
CacheHit --> |Yes| ReturnCached["Return cached instance"]
CacheHit --> |No| InvokeFactory["Invoke factory()"]
InvokeFactory --> CacheStore["Cache instance"]
CacheStore --> ReturnNew["Return new instance"]
ReturnCached --> End(["Done"])
ReturnNew --> End
ClearCache --> End
```

**Diagram sources**
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)

**Section sources**
- [LocalizationManager.cs:41-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L83)

### Practical Examples

- Register a custom localization provider:
  - Use Register<T>(Language) where T is a class deriving from LocalizationBase.
  - Alternatively, use Register(Language, () => new MyProvider()) to supply a custom factory.

- Retrieve a localization provider:
  - Call LocalizationManager.Instance.GetLocalization(Language).
  - For non-fatal usage, use TryGetLocalization to avoid exceptions.

- Manage lifecycle:
  - After changing provider logic, call ClearCache() to force re-instantiation.
  - Use GetRegisteredLanguages() to enumerate currently registered languages.

- Implement a new language provider:
  - Create a class deriving from DefaultLocalizationBase (or LocalizationBase if you only need core prompts).
  - Override all abstract members required by the base class.
  - Register the provider with the desired Language enum value.

- Best practices:
  - Keep providers immutable once constructed; rely on factory for instantiation.
  - Ensure thread-safety if registering concurrently; consider synchronizing factory/cache updates if needed.
  - Centralize registration during application startup to avoid runtime churn.

**Section sources**
- [LocalizationManager.cs:41-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L41-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)

## Dependency Analysis
The default implementations depend on the core abstractions. The manager depends on the Language enum and the base localization types.

```mermaid
classDiagram
class LocalizationManager {
+Instance
+Register(language, factory)
+Register<T>(language)
+GetLocalization(language)
+TryGetLocalization(language, out instance)
+ClearCache()
+GetRegisteredLanguages()
+IsRegistered(language)
}
class LocalizationBase {
<<abstract>>
+LanguageCode
+LanguageName
+MemoryCompressionSystemPrompt
+GetMemoryCompressionUserPrompt(...)
+SingleChatNameFormat
+GetSingleChatDisplayName(partnerName)
+GetLogLevelName(logLevel)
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
<<abstract>>
}
class Language {
<<enum>>
}
class EnUS
class ZhCN
class JaJP
class KoKR
LocalizationManager --> Language : "uses as keys"
LocalizationManager --> LocalizationBase : "stores factories"
DefaultLocalizationBase --|> LocalizationBase
EnUS --|> DefaultLocalizationBase
ZhCN --|> DefaultLocalizationBase
JaJP --|> DefaultLocalizationBase
KoKR --|> DefaultLocalizationBase
```

**Diagram sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [EnUS.cs:21-800](file://src/SiliconLife.Default/Localization/EnUS.cs#L21-L800)
- [ZhCN.cs:21-800](file://src/SiliconLife.Default/Localization/ZhCN.cs#L21-L800)
- [JaJP.cs:21-800](file://src/SiliconLife.Default/Localization/JaJP.cs#L21-L800)
- [KoKR.cs:21-800](file://src/SiliconLife.Default/Localization/KoKR.cs#L21-L800)

**Section sources**
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [LocalizationBase.cs:20-131](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L20-L131)
- [DefaultLocalizationBase.cs:22-800](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L800)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)

## Performance Considerations
- Caching: The manager caches localization instances per language, minimizing repeated construction costs. ClearCache() resets the cache to force re-instantiation.
- Factory cost: Factories should be lightweight; heavy initialization should be deferred to first use.
- Concurrency: Lazy<T> ensures thread-safe singleton creation, but dictionary operations are not synchronized. If concurrent registration is required, synchronize access to factory/cache dictionaries.
- Memory footprint: Providers can be substantial (many UI strings). Consider lazy-loading or resource-backed providers if memory usage is a concern.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No localization registered for language:
  - Symptom: GetLocalization throws KeyNotFoundException.
  - Resolution: Ensure Register<T>(Language) or Register(Language, factory) is called before retrieval.

- Silent failures with TryGetLocalization:
  - Use TryGetLocalization to avoid exceptions and handle false returns gracefully.

- Stale provider instances:
  - Symptom: Changes to provider logic not reflected.
  - Resolution: Call ClearCache() after re-registering the language’s factory.

- Concurrent registration issues:
  - Symptom: Race conditions during registration.
  - Resolution: Synchronize registration calls or avoid runtime re-registration.

**Section sources**
- [LocalizationManager.cs:68-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L103)

## Conclusion
The localization architecture centers on a singleton LocalizationManager that registers factories and caches instances, paired with a robust abstract base (LocalizationBase/DefaultLocalizationBase) and a language enumeration. This design enables extensible, performant localization with clear separation between core abstractions and default implementations. Following the recommended registration and lifecycle practices ensures maintainability and thread-safe operation.