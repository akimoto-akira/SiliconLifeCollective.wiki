# Permission Handlers

<cite>
**Referenced Files in This Document**
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
This document explains the Permission Handler system, focusing on the IPermissionAskHandler interface and its role in user interaction workflows. It details the AskUser decision pathway, user notification mechanisms, and approval processes. It also documents the AskPermissionResult structure, including Allowed flag, AddToCache option, and CacheDuration settings. Practical examples show how to implement custom permission handlers, integrate with instant messaging systems, and handle user consent flows. Finally, it covers handler registration and integration with the PermissionManager’s curator decision tree.

## Project Structure
The Permission Handler system spans several core modules:
- Security interfaces and managers define permission evaluation and user interaction contracts.
- IM integration provides user prompts and collects consent.
- Default implementations demonstrate practical usage patterns.
- Global ACL and frequency cache support policy enforcement and user decision caching.

```mermaid
graph TB
subgraph "Security Core"
PM["PermissionManager"]
IFH["IPermissionAskHandler"]
IPCB["IPermissionCallback"]
PRes["PermissionResult"]
PType["PermissionType"]
UFC["UserFrequencyCache"]
GA["GlobalACL"]
end
subgraph "Instant Messaging"
IIM["IIMProvider"]
IMPAH["IMPermissionAskHandler"]
end
subgraph "Defaults"
DPC["DefaultPermissionCallback"]
end
PM --> IFH
PM --> IPCB
PM --> UFC
PM --> GA
IMPAH --> IIM
PM --> DPC
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)
- [IIMProvider.cs:16-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L45)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)
- [IIMProvider.cs:16-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L45)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

## Core Components
- IPermissionAskHandler: Defines the AskUser method to prompt users for permission decisions during curator workflows.
- IIMProvider: Provides AskPermissionAsync to present prompts and collect user responses, returning AskPermissionResult.
- IMPermissionAskHandler: Default handler that generates allow/deny codes and delegates to IIMProvider.
- PermissionManager: Orchestrates permission checks across frequency cache, callback, curator IM prompt, and Global ACL.
- AskPermissionResult: Captures Allowed, AddToCache, and CacheDuration from user consent.
- UserFrequencyCache: Stores high-frequency user decisions with prefix matching and expiration.
- GlobalACL: Shared rule table for prefix-based allow/deny decisions.
- DefaultPermissionCallback: Domain-specific rules for network, command line, and file access.

**Section sources**
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

## Architecture Overview
The Permission Handler system follows a layered decision pipeline:
- Frequency cache: fast-path for repeated user decisions.
- Domain callback: evaluates resource-specific rules.
- Curator branch: prompts user via IM when callback returns AskUser.
- Non-curator branch: consults Global ACL; defaults to deny.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant IM as "IIMProvider"
Caller->>PM : CheckPermission(callerId, permissionType, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : PermissionResult
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Decision
PM-->>Caller : Allowed/Denied
else AskUser
PM->>AH : AskUser(callerId, type, resource)
AH->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>AH : AskPermissionResult
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, AddToCache, CacheDuration)
PM-->>Caller : Allowed/Denied
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)

## Detailed Component Analysis

### IPermissionAskHandler
- Purpose: Prompt users for permission when PermissionManager’s callback returns AskUser in a curator context.
- Contract: AskUser(callerId, permissionType, resource) -> AskPermissionResult.
- Interaction: Typically implemented by delegating to an IM layer that renders localized prompts and captures user intent.

```mermaid
classDiagram
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)

**Section sources**
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)

### AskPermissionResult
- Allowed: Boolean decision from the user.
- AddToCache: Whether the user opted to cache this decision for future similar resources.
- CacheDuration: Optional custom expiration; null means using the default cache lifetime.

```mermaid
classDiagram
class AskPermissionResult {
+bool Allowed
+bool AddToCache
+TimeSpan CacheDuration
}
```

**Diagram sources**
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

**Section sources**
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

### IMPermissionAskHandler
- Role: Default handler that generates two random 6-digit codes and delegates to IIMProvider.AskPermissionAsync.
- Outcome: Returns AskPermissionResult with Allowed, AddToCache, and CacheDuration as provided by the IM layer.

```mermaid
classDiagram
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
IMPermissionAskHandler --> IIMProvider : "delegates AskPermissionAsync"
```

**Diagram sources**
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

**Section sources**
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

### PermissionManager Decision Tree
- Priority 1: UserFrequencyCache (prefix match).
- Priority 2: IPermissionCallback.Evaluate.
- Priority 3: Curator path prompts user via IPermissionAskHandler; Non-curator path checks GlobalACL; default deny if no rule.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QF["Query Frequency Cache"]
QF --> |Hit| ReturnCache["Return cached result"]
QF --> |Miss| QCB["Evaluate Callback"]
QCB --> |Allowed/Denied| ReturnCB["Return callback result"]
QCB --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["AskUser via IPermissionAskHandler"]
Ask --> Record["Record decision in Frequency Cache"]
Record --> ReturnUser["Return user decision"]
Curator --> |No| GAC["Query Global ACL"]
GAC --> |Match| ReturnACL["Return ACL result"]
GAC --> |No Match| Deny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### User Notification Mechanisms and Approval Processes
- IM-based prompts: IIMProvider.AskPermissionAsync displays a localized prompt with allow/deny codes and returns AskPermissionResult.
- IMPermissionAskHandler generates two random codes and forwards them to IIMProvider.
- IM implementations are free to localize and render prompts; the handler remains agnostic to UI specifics.

```mermaid
sequenceDiagram
participant AH as "IMPermissionAskHandler"
participant IM as "IIMProvider"
AH->>AH : Generate allowCode, denyCode
AH->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>AH : AskPermissionResult
AH-->>AH : Return AskPermissionResult
```

**Diagram sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

**Section sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

### AskUser Decision Pathway
- When PermissionManager.CheckPermission reaches AskUser:
  - Curator: IPermissionAskHandler.AskUser invoked.
  - Non-curator: PermissionManager falls back to GlobalACL; if no match, deny.
- The AskPermissionResult is recorded in UserFrequencyCache according to user preferences.

```mermaid
flowchart TD
A["PermissionManager.CheckPermission"] --> B{"Callback returns AskUser?"}
B --> |Yes| C{"Owner is Curator?"}
C --> |Yes| D["IPermissionAskHandler.AskUser"]
D --> E["Build PermissionResult (Allowed/Denied)"]
E --> F["Record in UserFrequencyCache"]
F --> G["Return decision"]
C --> |No| H["Query GlobalACL"]
H --> I{"ACL matched?"}
I --> |Yes| J["Return ACL result"]
I --> |No| K["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:148-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L177)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

**Section sources**
- [PermissionManager.cs:148-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L177)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

### Implementing a Custom Permission Handler
- Implement IPermissionAskHandler to define how user prompts are generated and collected.
- Example pattern: delegate to a UI framework or external service to render prompts and capture responses.
- Register the handler when constructing PermissionManager or via DI container.

Implementation notes:
- The AskUser method receives callerId, permissionType, and resource; use these to build a localized prompt.
- Return an AskPermissionResult with Allowed set appropriately.
- Honor AddToCache and CacheDuration to align with user preferences.

**Section sources**
- [IPermissionAskHandler.cs:20-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L31)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

### Integrating with Instant Messaging Systems
- Use IMPermissionAskHandler as a baseline for IM integration.
- Customize IIMProvider to render prompts and collect allow/deny codes.
- Ensure AskPermissionResult reflects user selection and any cache preferences.

Integration steps:
- Construct IMPermissionAskHandler with your IIMProvider.
- Pass the handler to PermissionManager during initialization.
- Verify that your IM layer localizes prompts and supports cancellation or retries.

**Section sources**
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)

### Handling User Consent Flows
- Use AskPermissionResult.Allowed to decide immediate action.
- Honor AddToCache to populate UserFrequencyCache for frequent resources.
- Respect CacheDuration to control how long a decision remains cached.

Consent handling tips:
- Present clear explanations of resource and permissionType in prompts.
- Offer explicit choices for caching and duration.
- Persist user preferences consistently across sessions.

**Section sources**
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

### Handler Registration and Integration with PermissionManager
- Construct PermissionManager with an optional IPermissionAskHandler.
- Curator owners trigger AskUser via the handler; Non-curators bypass user prompts and rely on Global ACL.
- The handler integrates seamlessly into PermissionManager’s decision tree.

Registration examples:
- Pass IPermissionAskHandler to PermissionManager constructor.
- For dynamic scenarios, replace callbacks via SiliconBeingManager.ReplacePermissionCallback.

**Section sources**
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [SiliconBeingManager.cs:424-478](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L478)

## Dependency Analysis
- PermissionManager depends on:
  - IPermissionAskHandler (optional) for curator user prompts.
  - IPermissionCallback (optional) for domain-specific rules.
  - UserFrequencyCache for high-frequency decisions.
  - GlobalACL for non-curator fallback.
- IMPermissionAskHandler depends on IIMProvider for user interaction.
- DefaultPermissionCallback provides baseline rules for network, command line, and file access.

```mermaid
graph LR
PM["PermissionManager"] --> IFH["IPermissionAskHandler"]
PM --> IPCB["IPermissionCallback"]
PM --> UFC["UserFrequencyCache"]
PM --> GA["GlobalACL"]
IMPAH["IMPermissionAskHandler"] --> IIM["IIMProvider"]
DPC["DefaultPermissionCallback"] --> PM
```

**Diagram sources**
- [PermissionManager.cs:30-35](file://src/SiliconLife.Core/Security/PermissionManager.cs#L30-L35)
- [IMPermissionAskHandler.cs:26-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L26-L35)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

**Section sources**
- [PermissionManager.cs:30-35](file://src/SiliconLife.Core/Security/PermissionManager.cs#L30-L35)
- [IMPermissionAskHandler.cs:26-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L26-L35)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

## Performance Considerations
- Frequency cache reduces repeated user prompts for similar resources using prefix matching and configurable expiration.
- Callback evaluation short-circuits decisions when possible, avoiding IM prompts.
- Global ACL queries are linear in rule count; keep rule sets concise and ordered by specificity.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No AskHandler for Curator: PermissionManager logs and denies when a curator needs user confirmation but no handler is configured.
- Default deny outcomes: Occur when no callback matches and Global ACL has no rule; verify ACL rules and resource prefixes.
- Cache not applied: Ensure AddToCache is true and CacheDuration is set appropriately; verify UserFrequencyCache recording logic.
- IM prompt not appearing: Confirm IIMProvider is properly wired and AskPermissionAsync is awaited by IMPermissionAskHandler.

**Section sources**
- [PermissionManager.cs:163-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L163-L177)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

## Conclusion
The Permission Handler system provides a robust, extensible framework for permission evaluation and user consent. IPermissionAskHandler integrates tightly with PermissionManager’s decision tree, enabling curated workflows to solicit user approval while non-curators rely on Global ACL policies. AskPermissionResult encapsulates user intent and caching preferences, ensuring both usability and security. With IMPermissionAskHandler as a baseline and DefaultPermissionCallback for domain rules, developers can implement custom handlers and policies tailored to their environments.