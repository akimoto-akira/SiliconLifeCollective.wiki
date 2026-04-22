# Security & Permission System

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [permission-system.md](file://docs/en/permission-system.md)
- [security.md](file://docs/en/security.md)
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
This document explains the security and permission system that governs silicon being operations and access control. It covers the GlobalACL hierarchical permission model, PermissionManager coordination, permission callback mechanisms, and rate-limiting via UserFrequencyCache. It also documents PermissionResult handling, permission types, access control patterns, and security validation workflows. Practical examples show how to implement custom permission handlers, configure access controls, integrate with external authentication systems, and apply security best practices, audit logging, compliance considerations, and mitigation of common pitfalls in multi-agent environments.

## Project Structure
The security subsystem resides primarily under src/SiliconLife.Core/Security and is complemented by default implementations under src/SiliconLife.Default/Security. Documentation for the permission system and security design is provided in docs/en.

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
GACL["GlobalACL"]
CB["IPermissionCallback"]
AH["IPermissionAskHandler"]
UFC["UserFrequencyCache"]
AR["AuditLogger"]
PT["PermissionType"]
PR["PermissionResult"]
end
subgraph "Default Implementations"
DPC["DefaultPermissionCallback"]
IMH["IMPermissionAskHandler"]
end
SL["ServiceLocator"]
PM --> UFC
PM --> CB
PM --> GACL
PM --> AH
PM --> AR
AH --> IMH
CB --> DPC
SL --> PM
SL --> AR
SL --> GACL
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

**Section sources**
- [permission-system.md:1-294](file://docs/en/permission-system.md#L1-L294)
- [security.md:1-305](file://docs/en/security.md#L1-L305)

## Core Components
- PermissionManager: Orchestrates permission checks across frequency cache, callback, and GlobalACL, and coordinates user prompts for AskUser decisions.
- GlobalACL: Shared, ordered, prefix-matching rule table persisted to storage; first-match-wins policy.
- IPermissionCallback: Domain-specific callback interface for evaluating permissions.
- IPermissionAskHandler: Handler for prompting users when callback returns AskUser.
- UserFrequencyCache: In-memory, prefix-based cache for frequent decisions with expiration and opt-in caching.
- PermissionType and PermissionResult: Enumerations defining permission categories and outcomes.
- AuditLogger: Persists and queries audit entries for permission decisions.
- DefaultPermissionCallback and IMPermissionAskHandler: Concrete implementations for network/file/command rules and IM-based user prompts.
- ServiceLocator: Central registry for services and per-being PermissionManager instances.

**Section sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

## Architecture Overview
The permission system enforces layered security around silicon being operations. Executors initiate I/O and delegate permission checks to the owning being’s PermissionManager. PermissionManager evaluates decisions in a strict priority order and logs outcomes.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant GACL as "GlobalACL"
participant AH as "IPermissionAskHandler"
participant AUD as "AuditLogger"
Tool->>Exec : "Request resource"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Result"
PM->>AUD : "AuditLog(reason='Frequency cache')"
PM-->>Exec : "Allowed/Denied"
else "Cache miss"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "Callback Allowed/Denied"
CB-->>PM : "Result"
PM->>AUD : "AuditLog(reason='Callback')"
PM-->>Exec : "Allowed/Denied"
else "Callback AskUser"
PM->>AH : "AskUser(callerId, type, resource)"
AH-->>PM : "AskPermissionResult"
PM->>Cache : "Record(type, resource, result, cachePref)"
PM->>AUD : "AuditLog(reason='User decision (curator)')"
PM-->>Exec : "Allowed/Denied"
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33)
- [IPermissionAskHandler.cs:31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31)
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)

**Section sources**
- [security.md:47-120](file://docs/en/security.md#L47-L120)
- [permission-system.md:7-25](file://docs/en/permission-system.md#L7-L25)

## Detailed Component Analysis

### GlobalACL Hierarchical Permission Model
- Purpose: Shared, ordered, prefix-matching rule table for global access control.
- Behavior: First match wins; returns null if no rule matches.
- Persistence: Optional IStorage-backed persistence keyed by a constant key.
- Management: Add/remove rules and enumerate all rules; supports description metadata.

```mermaid
flowchart TD
Start(["Query(permissionType, resource)"]) --> Iterate["Iterate rules in order"]
Iterate --> Match{"Matches type AND prefix?"}
Match --> |Yes| ReturnRes["Return rule result"]
Match --> |No| Next["Next rule"]
Next --> Iterate
Iterate --> |End| NoMatch["Return null"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

### PermissionManager Coordination
- Ownership: Each silicon being has a private PermissionManager.
- Priority:
  1) UserFrequencyCache (memory-only, prefix match)
  2) IPermissionCallback (domain-specific logic)
  3) Curator path: IPermissionAskHandler (IM prompt)
  4) Non-curator path: GlobalACL (first-match-wins)
- Audit logging: Centralized via AuditLogger via ServiceLocator.

```mermaid
classDiagram
class PermissionManager {
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+IPermissionCallback CustomCallback
+IPermissionAskHandler AskHandler
+CheckPermission(callerId, type, resource) bool
#AuditLog(callerId, type, resource, result, reason) void
}
class UserFrequencyCache {
+int Count
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
+Remove(type, prefix) bool
+Clear() void
+GetAll() List
}
class GlobalACL {
+int RuleCount
+AddRule(rule) void
+RemoveRule(type, prefix) int
+GetAllRules() List
+Query(type, resource) PermissionResult?
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, type, resource) AskPermissionResult
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionCallback : "calls"
PermissionManager --> IPermissionAskHandler : "delegates"
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

### Permission Callback Mechanisms
- IPermissionCallback.Evaluate returns Allowed, Denied, or AskUser.
- DefaultPermissionCallback implements network/file/command rules with platform-aware allowances and denials.
- PermissionManager routes AskUser to IPermissionAskHandler when appropriate.

```mermaid
flowchart TD
A["Evaluate(callerId, type, resource)"] --> Net{"NetworkAccess?"}
Net --> |Yes| NetEval["Network evaluation"]
Net --> |No| Cmd{"CommandLine?"}
Cmd --> |Yes| CmdEval["Command evaluation"]
Cmd --> |No| File{"FileAccess?"}
File --> |Yes| FileEval["File evaluation"]
File --> |No| Fallback["Other types default Allowed<br/>or AskUser"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-350](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L75-L350)
- [DefaultPermissionCallback.cs:354-509](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L354-L509)
- [DefaultPermissionCallback.cs:513-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L513-L666)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)

### IPermissionCallback and IPermissionAskHandler Interfaces
- IPermissionCallback: Provides Evaluate for domain-specific checks.
- IPermissionAskHandler: Prompts user for decisions when callback returns AskUser.
- IMPermissionAskHandler: Generates random allow/deny codes and delegates to IIMProvider.

```mermaid
classDiagram
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, type, resource) AskPermissionResult
}
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, type, resource) AskPermissionResult
}
IPermissionAskHandler <|.. IMPermissionAskHandler
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

### UserFrequencyCache for Rate Limiting and Caching
- Purpose: Reduce repetitive prompts by caching frequent decisions with expiration.
- Features: Prefix-based matching, opt-in caching, configurable expiration, memory-only, automatic cleanup of expired entries.
- Integration: PermissionManager consults cache first; records user decisions and optionally adds to cache.

```mermaid
flowchart TD
QStart["Query(type, resource)"] --> Scan["Scan cache entries"]
Scan --> Expired{"Entry expired?"}
Expired --> |Yes| Skip["Skip expired"]
Expired --> |No| Prefix{"Matches prefix?"}
Prefix --> |Yes| Hit["Return cached result"]
Prefix --> |No| NextQ["Next entry"]
Skip --> NextQ
NextQ --> Scan
Scan --> |End| Miss["Return null"]
```

**Diagram sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [UserFrequencyCache.cs:187-194](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L187-L194)

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

### PermissionResult Handling
- Allowed: Immediate permission.
- Denied: Immediate block.
- AskUser: Prompt user; result may be cached depending on user choice.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Permission Types and Access Control Patterns
- NetworkAccess: Host-based allow/deny lists, private IP ranges, ask-user for unlisted domains.
- CommandLine: OS-aware allow/deny lists for safe/read-only vs destructive commands.
- FileAccess: Extension-based deny rules, system directories deny, user directories allow, per-being Temp allowance.
- Function/DataAccess: Default allowed unless overridden by callback.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [DefaultPermissionCallback.cs:75-350](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L75-L350)
- [DefaultPermissionCallback.cs:354-509](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L354-L509)
- [DefaultPermissionCallback.cs:513-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L513-L666)

### Security Validation Workflows
- Executors enforce a security boundary; they receive a boolean from PermissionManager and block or proceed accordingly.
- For AskUser, executors remain locked while awaiting user response; timeouts lead to denial.
- Curator bypasses most checks; non-curators rely on GlobalACL or callback.

**Section sources**
- [security.md:90-120](file://docs/en/security.md#L90-L120)
- [security.md:187-213](file://docs/en/security.md#L187-L213)

### Practical Examples

#### Implementing a Custom Permission Handler
- Implement IPermissionCallback.Evaluate to return Allowed/Denied/AskUser based on your domain rules.
- Optionally, implement IPermissionAskHandler to integrate with your IM or UI layer.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

#### Configuring Access Controls
- Curator manages GlobalACL rules; rules are evaluated in order with first-match-wins semantics.
- Use prefix-based resource matching to granularly allow/deny operations.

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [security.md:138-156](file://docs/en/security.md#L138-L156)

#### Integrating with External Authentication Systems
- Use ServiceLocator to register services (e.g., AuditLogger, GlobalACL) and manage per-being PermissionManager instances.
- Integrate IMPermissionAskHandler with your IM provider to handle AskUser prompts.

**Section sources**
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

## Dependency Analysis
- PermissionManager depends on UserFrequencyCache, GlobalACL, IPermissionCallback, and IPermissionAskHandler.
- DefaultPermissionCallback depends on platform APIs and environment directories.
- IMPermissionAskHandler depends on IIMProvider for user interaction.
- ServiceLocator provides centralized access to services and per-being PermissionManager instances.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> GACL["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
DPC["DefaultPermissionCallback"] --> CB
IMH["IMPermissionAskHandler"] --> AH
SL["ServiceLocator"] --> PM
SL --> AR["AuditLogger"]
SL --> GACL
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

**Section sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations.
- GlobalACL iteration is linear; keep rule counts reasonable and leverage prefix specificity to minimize scans.
- Memory-only caches avoid persistence overhead; ensure cache expiration aligns with operational needs.
- Executor thread locks during AskUser; choose appropriate timeouts to balance responsiveness and security.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission Denied Unexpectedly:
  - Verify IsCurator status, frequency cache hits, GlobalACL rules, callback logic, and AskUser timeouts.
- Permission Not Expiring:
  - Confirm cache expiration configuration and time zone correctness.
- Audit Logs Not Recording:
  - Ensure AuditLogger is registered via ServiceLocator and storage backend is accessible.

**Section sources**
- [permission-system.md:263-287](file://docs/en/permission-system.md#L263-L287)
- [security.md:281-293](file://docs/en/security.md#L281-L293)

## Conclusion
The permission system employs a layered, prioritized model: immediate cache decisions, domain-specific callbacks, and curated user prompts, with GlobalACL as a shared safety net. ServiceLocator centralizes service discovery and per-being permission management. Robust audit logging, configurable caching, and executor-enforced boundaries provide strong security guarantees for multi-agent silicon being operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Best Practices
- Principle of least privilege: grant minimal permissions with expirations.
- Monitor audit logs for anomalies and escalations.
- Implement custom callbacks for complex scenarios (time-based, resource-based).
- Use IMPermissionAskHandler for secure, single-use code prompts.

**Section sources**
- [permission-system.md:176-222](file://docs/en/permission-system.md#L176-L222)
- [security.md:176-213](file://docs/en/security.md#L176-L213)

### Compliance Considerations
- Persist audit logs to meet regulatory requirements.
- Ensure user consent and opt-in caching for frequent decisions.
- Maintain separation of duties: Curator role for GlobalACL management.

**Section sources**
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)
- [security.md:138-156](file://docs/en/security.md#L138-L156)

### Common Security Pitfalls in Multi-Agent Environments
- Over-reliance on AskUser without caching: increased friction and potential denial-of-service.
- Broad allow rules: weaken GlobalACL effectiveness.
- Unsafe callback logic: insufficient validation leading to unintended access.
- Ignoring executor timeouts: prolonged lock contention.

**Section sources**
- [security.md:187-213](file://docs/en/security.md#L187-L213)
- [permission-system.md:263-287](file://docs/en/permission-system.md#L263-L287)