# Security & Authentication

<cite>
**Referenced Files in This Document**
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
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
This document explains the web security and authentication system of the project, focusing on the WebSecurity implementation, authentication mechanisms, authorization patterns, and security middleware. It details user authentication workflows, session management, token validation, access control enforcement, security headers, CORS policy implementation, CSRF protection, and input sanitization. It also covers implementing custom authentication providers, role-based access control, API key management, secure credential storage, security best practices, vulnerability mitigation strategies, audit logging for security events, compliance considerations, threat modeling, penetration testing approaches, and incident response procedures for security breaches.

## Project Structure
The security subsystem spans both the core library and the default web implementation:
- Core security abstractions and enforcement live in the core library.
- Web-specific security utilities and the Web UI IM provider live in the default web package.
- Documentation outlines the layered permission model and security design.

```mermaid
graph TB
subgraph "Core Library"
PM["PermissionManager"]
GACL["GlobalACL"]
UCache["UserFrequencyCache"]
IPCallback["IPermissionCallback"]
IAsk["IPermissionAskHandler"]
Audit["AuditLogger"]
PT["PermissionType"]
PR["PermissionResult"]
IIM["IIMProvider"]
end
subgraph "Default Web"
WS["WebSecurity"]
WUI["WebUIProvider"]
DPC["DefaultPermissionCallback"]
IMAsk["IMPermissionAskHandler"]
end
PM --> GACL
PM --> UCache
PM --> IPCallback
PM --> IAsk
PM --> Audit
PM --> PT
PM --> PR
WUI --> IIM
DPC --> GACL
IMAsk --> IIM
WS -. "IP allow/block lists" .- PM
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [IIMProvider.cs:16-63](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L63)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [security.md:1-305](file://docs/en/security.md#L1-L305)

## Core Components
- WebSecurity: Manages IP allow/block lists and mode selection (whitelist vs blacklist). Provides configuration loading and runtime checks.
- PermissionManager: Central authorization engine per silicon being. Implements a three-tier decision pipeline: frequency cache, callback, and user ask handler or global ACL.
- DefaultPermissionCallback: Built-in rules for network access, command execution, and file access with allow/deny lists and heuristics.
- GlobalACL: Shared, persisted ACL rule table evaluated by permission callbacks and non-curator beings.
- UserFrequencyCache: In-memory, per-being cache of frequent allow/deny decisions with expiration and prefix matching.
- AuditLogger: Persists and queries audit entries for permission decisions.
- IPermissionCallback and IPermissionAskHandler: Extension points for custom policies and user interaction.
- IIMProvider and WebUIProvider: Real-time user prompts for permission decisions via Web UI and SSE.
- IMPermissionAskHandler: Generates random codes and defers to IIMProvider for user decisions.

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IIMProvider.cs:16-63](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L63)
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

## Architecture Overview
The system enforces a layered, deterministic authorization model:
- Executions originate from tools and route through executors.
- Each executor consults the owning silicon being’s PermissionManager.
- PermissionManager evaluates:
  1) Frequency cache (memory-only),
  2) Domain-specific callback,
  3) AskUser via IM (only for curators) or Global ACL (for non-curators).
- Decisions are audited and, for AskUser, require explicit user consent with optional caching.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Ask as "IPermissionAskHandler"
participant IM as "IIMProvider"
participant ACL as "GlobalACL"
Tool->>Exec : "Request resource"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Allowed/Denied"
PM-->>Exec : "Result"
else "Cache miss"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "Callback Allowed/Denied"
CB-->>PM : "Result"
PM-->>Exec : "Result"
else "Callback AskUser"
PM->>Ask : "AskUser(callerId, type, resource)"
alt "Curator"
Ask->>IM : "AskPermissionAsync(...)"
IM-->>Ask : "AskPermissionResult"
Ask-->>PM : "Result"
PM->>Cache : "Record(type, resource, result, cacheOpts)"
PM-->>Exec : "Result"
else "Non-curator"
PM->>ACL : "Query(type, resource)"
alt "ACL match"
ACL-->>PM : "Allowed/Denied"
PM-->>Exec : "Result"
else "No match"
PM-->>Exec : "Denied"
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L71)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:44-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L44-L45)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [security.md:47-120](file://docs/en/security.md#L47-L120)

## Detailed Component Analysis

### WebSecurity: IP Allow/Block Lists and Configuration
WebSecurity centralizes IP-based access control:
- Modes: whitelist or blacklist.
- Thread-safe operations for adding/removing/clearing IPs.
- Configuration-driven loading from dictionary keys:
  - web_security_enabled
  - ip_whitelist
  - ip_blacklist
- Runtime check: IsAllowed(ip) returns true/false based on mode and lists.

```mermaid
flowchart TD
Start(["IsAllowed(ip)"]) --> Lock["Lock internal sets"]
Lock --> CheckDeny{"Denied set contains ip?"}
CheckDeny --> |Yes| Deny["Return false"]
CheckDeny --> |No| Mode{"Using blacklist mode?"}
Mode --> |Yes| AllowAll["Return true"]
Mode --> |No| CheckWhitelist{"Whitelist empty?"}
CheckWhitelist --> |Yes| AllowAll
CheckWhitelist --> |No| CheckAllow{"Whitelist contains ip?"}
CheckAllow --> |Yes| Allow["Return true"]
CheckAllow --> |No| Deny
```

**Diagram sources**
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

### PermissionManager: Authorization Pipeline
PermissionManager orchestrates authorization decisions:
- Priority:
  1) UserFrequencyCache (memory-only),
  2) IPermissionCallback,
  3) AskUser via IPermissionAskHandler (curator) or GlobalACL (non-curator).
- Audit logging for each decision.
- Supports replacing callbacks dynamically (e.g., during stealth channel compilation).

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
+SetCustomCallback(callback) void
+ResetCallback() void
-AuditLog(callerId, type, resource, result, reason) void
}
class UserFrequencyCache {
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
+Remove(type, prefix) bool
+Clear() void
+GetAll() List
}
class GlobalACL {
+AddRule(rule) void
+RemoveRule(type, prefix) int
+Query(type, resource) PermissionResult?
+GetAllRules() List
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

### DefaultPermissionCallback: Network, CLI, and File Policies
DefaultPermissionCallback implements domain-specific rules:
- NetworkAccess:
  - Loopback/private IP ranges allowed.
  - Hostname matching with deny/allow lists and special cases.
  - AskUser for unlisted domains.
- CommandLine:
  - OS-aware allow/deny prefixes and exact matches.
  - Multi-command splitting and evaluation.
- FileAccess:
  - Dangerous extensions blocked.
  - Assembly/data directories blocked except per-being Temp.
  - Public/user directories allowed with OS-specific allowances.
  - System directories blocked per OS.

```mermaid
flowchart TD
A["EvaluateNetwork(resource)"] --> HasScheme{"Has absolute URI scheme?"}
HasScheme --> |No| AskUser["Return AskUser"]
HasScheme --> |Yes| ParseHost["Parse host"]
ParseHost --> Loopback{"Loopback/Private IP?"}
Loopback --> |Yes| Allow["Return Allowed"]
Loopback --> |No| HostLower["Lowercase host"]
HostLower --> DeniedContains{"Denied substring match?"}
DeniedContains --> |Yes| Deny["Return Denied"]
DeniedContains --> |No| SpecialStart{"StartsWith 'sakura-cat'?"}
SpecialStart --> |Yes| Deny
SpecialStart --> |No| AllowedEnds{"Allowed suffix match?"}
AllowedEnds --> |Yes| Allow
AllowedEnds --> |No| AllowedExact{"Allowed exact match?"}
AllowedExact --> |Yes| Allow
AllowedExact --> |No| AskUser
```

**Diagram sources**
- [DefaultPermissionCallback.cs:75-350](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L75-L350)

**Section sources**
- [DefaultPermissionCallback.cs:44-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L666)

### GlobalACL: Shared Access Control
GlobalACL provides a shared, persisted rule table:
- First-match-wins prefix rules.
- Managed by Curator; non-curator beings query it on AskUser.
- Persistence via IStorage.

```mermaid
classDiagram
class GlobalACL {
+int RuleCount
+Query(type, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(type, prefix) int
+GetAllRules() List
-SaveToStorage() void
-LoadFromStorage() void
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

**Section sources**
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

### UserFrequencyCache: High-Frequency Decision Cache
UserFrequencyCache reduces repeated prompts:
- Memory-only, per-being cache.
- Prefix-based matching.
- Optional user-driven caching with custom expiration.
- Automatic cleanup of expired entries.

```mermaid
flowchart TD
QStart["Query(type, resource)"] --> Iterate["Iterate entries"]
Iterate --> Expired{"Entry expired?"}
Expired --> |Yes| Next["Skip"]
Expired --> |No| Match{"Same type AND resource startsWith(prefix)?"}
Match --> |Yes| Hit["Return cached result"]
Match --> |No| Next
Next --> Iterate
Iterate --> Done["No match -> null"]
```

**Diagram sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

### AuditLogger: Persistent Audit Trail
AuditLogger persists permission decisions to time-indexed storage:
- Structured entries with timestamp, caller, type, resource, result, reason.
- Query by time range.
- Console output for immediate visibility.

```mermaid
classDiagram
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
+Query(range) AuditEntry[]
}
class AuditEntry {
+DateTime Timestamp
+Guid CallerId
+PermissionType PermissionType
+string Resource
+PermissionResult Result
+string Reason
}
AuditLogger --> AuditEntry : "persists"
```

**Diagram sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

**Section sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

### IM Integration: Web UI and Random Code
- WebUIProvider integrates with SSE and the Web UI to present permission prompts.
- IMPermissionAskHandler generates random 6-digit codes and delegates to IIMProvider.
- AskPermissionResult carries Allow decision and optional cache preferences.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant IMAsk as "IMPermissionAskHandler"
participant IIM as "IIMProvider"
participant WUI as "WebUIProvider"
PM->>IMAsk : "AskUser(callerId, type, resource)"
IMAsk->>IIM : "AskPermissionAsync(type, resource, allowCode, denyCode)"
IIM-->>WUI : "Prompt via SSE"
WUI-->>IIM : "User response"
IIM-->>IMAsk : "AskPermissionResult"
IMAsk-->>PM : "Decision"
```

**Diagram sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:44-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L44-L45)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)

**Section sources**
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [IIMProvider.cs:16-63](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L63)
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache (memory),
  - IPermissionCallback (domain rules),
  - IPermissionAskHandler (user prompts),
  - GlobalACL (fallback for non-curators).
- DefaultPermissionCallback optionally consults GlobalACL for additional context.
- WebSecurity is orthogonal to the permission pipeline but can gate inbound traffic at the web boundary.

```mermaid
graph LR
PM["PermissionManager"] --> UCache["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> Ask["IPermissionAskHandler"]
PM --> ACL["GlobalACL"]
CB --> ACL
WS["WebSecurity"] -. "IP allow/block" .- PM
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

**Section sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [DefaultPermissionCallback.cs:25-669](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L669)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Performance Considerations
- Frequency cache minimizes repeated user prompts and callback evaluations.
- Executor isolation prevents cross-executor contention and improves throughput.
- Short-circuit evaluation: Curator decisions are allowed unless overridden.
- Timeouts on AskUser prevent executor thread starvation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Check UserFrequencyCache for stale entries and clear if needed.
  - Verify DefaultPermissionCallback rules and GlobalACL for conflicting entries.
- No user prompts appear:
  - Confirm IIMProvider availability and WebUIProvider SSE connectivity.
  - Ensure AskUser is not being short-circuited by cache or ACL.
- IP access blocked:
  - Review WebSecurity configuration and lists; toggle blacklist mode if required.
- Audit logs missing:
  - Verify AuditLogger persistence backend and query range.

**Section sources**
- [UserFrequencyCache.cs:150-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L150-L182)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)
- [WebSecurity.cs:129-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L129-L162)
- [AuditLogger.cs:128-161](file://src/SiliconLife.Core/Security/AuditLogger.cs#L128-L161)

## Conclusion
The system employs a robust, layered security model centered on executors and per-being authorization. IP allow/block lists, domain-specific callbacks, user prompts, and shared ACL rules collectively enforce access control. Audit logging and caching improve operability and security visibility. Extensibility points enable custom authentication providers, RBAC, and API key management while maintaining strong safeguards.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authentication Mechanisms and Workflows
- Authentication: Not explicitly implemented in the referenced files. If needed, integrate an authentication provider conforming to the Web UI and IM interfaces.
- Authorization: Role-based controls are implicit via Curator status and GlobalACL rules.
- Session Management: Not present in the referenced files; consider integrating cookie/session stores with WebSecurity IP gating.
- Token Validation: Not present in the referenced files; implement JWT or API key validation at the web boundary.
- Access Control Enforcement: Enforced by PermissionManager and executors.

[No sources needed since this section provides general guidance]

### Security Headers, CORS, CSRF, and Input Sanitization
- Security Headers: Not implemented in the referenced files; configure at the web server or middleware layer.
- CORS Policy: Not implemented in the referenced files; define origins/methods/headers at the web boundary.
- CSRF Protection: Not implemented in the referenced files; add anti-CSRF tokens and SameSite cookies.
- Input Sanitization: Not implemented in the referenced files; sanitize and validate inputs at the web boundary and controllers.

[No sources needed since this section provides general guidance]

### Implementing Custom Authentication Providers
- Implement IIMProvider for user prompts and permission decisions.
- Integrate with WebUIProvider for SSE-based UI interactions.
- Use IMPermissionAskHandler to generate random codes for non-UI channels.

**Section sources**
- [IIMProvider.cs:16-63](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L63)
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

### Role-Based Access Control (RBAC)
- Curator role: Elevated privileges; decisions short-circuit to Allowed unless overridden.
- GlobalACL: Shared rules applied to non-curators.
- Per-being PermissionManager: Private authorization state.

**Section sources**
- [PermissionManager.cs:44-45](file://src/SiliconLife.Core/Security/PermissionManager.cs#L44-L45)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### API Key Management
- Not implemented in the referenced files; manage API keys outside the permission pipeline and validate at the web boundary.
- Store keys securely using encrypted storage and rotate regularly.

[No sources needed since this section provides general guidance]

### Secure Credential Storage
- Encrypted storage for compiled code and sensitive artifacts.
- PBKDF2-derived keys keyed by entity identifiers.

**Section sources**
- [security.md:238-245](file://docs/en/security.md#L238-L245)

### Security Best Practices
- Principle of least privilege for executors and beings.
- Regular review of GlobalACL rules and callback policies.
- Monitor audit logs and anomaly detection for token usage.

**Section sources**
- [security.md:281-305](file://docs/en/security.md#L281-L305)

### Vulnerability Mitigation Strategies
- Dynamic compilation with allowed reference lists and static analysis.
- Atomic replacement and fallback to defaults on failure.
- Executor circuit breakers and timeouts.

**Section sources**
- [security.md:216-257](file://docs/en/security.md#L216-L257)

### Compliance Considerations
- Audit trails and time-series logging support compliance reporting.
- Curator-only access to sensitive tools and token audits.

**Section sources**
- [AuditLogger.cs:128-161](file://src/SiliconLife.Core/Security/AuditLogger.cs#L128-L161)
- [security.md:296-305](file://docs/en/security.md#L296-L305)

### Threat Modeling, Penetration Testing, and Incident Response
- Threat modeling: Identify attack surfaces (executors, dynamic compilation, IM prompts).
- Penetration testing: Validate IP allow/block lists, callback rules, and UI prompts.
- Incident response: Use audit logs to trace decisions, isolate affected executors, and adjust GlobalACL rules.

**Section sources**
- [security.md:1-305](file://docs/en/security.md#L1-L305)