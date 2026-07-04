# Global ACL Management

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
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
This document explains how Global ACL provides centralized access control policies for non-curator beings. It covers rule definition, prefix-based pattern matching, policy inheritance via the permission chain, dynamic updates, and enforcement behavior. It also clarifies the relationship between Global ACL and default deny policies, and provides guidance on performance optimization, rule prioritization, and debugging techniques.

## Project Structure
The Global ACL system is implemented in the core security layer and integrated with a per-being Permission Manager. The key components are:
- Global ACL: shared, persistent rule table with prefix matching
- Permission Manager: orchestrates evaluation across frequency cache, callback, curator branch, and Global ACL
- Audit Logger: records all decisions with reasons
- Tools and documentation: expose management APIs and explain flows

```mermaid
graph TB
subgraph "Security Core"
PM["PermissionManager"]
GACL["GlobalACL"]
UFC["UserFrequencyCache"]
CB["IPermissionCallback"]
AH["IPermissionAskHandler"]
AUD["AuditLogger"]
end
subgraph "Management"
PT["PermissionTool"]
end
subgraph "Docs"
PS["permission-system.md"]
SEC["security.md"]
end
PM --> UFC
PM --> CB
PM --> AH
PM --> GACL
PM --> AUD
PT --> GACL
PS --> PM
PS --> GACL
SEC --> PM
SEC --> GACL
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)
- [permission-system.md:218-225](file://docs/en/permission-system.md#L218-L225)
- [security.md:146-163](file://docs/en/security.md#L146-L163)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)
- [permission-system.md:218-225](file://docs/en/permission-system.md#L218-L225)
- [security.md:146-163](file://docs/en/security.md#L146-L163)

## Core Components
- GlobalACL: maintains an ordered list of AclRule entries; first match wins; supports persistence via IStorage; thread-safe operations.
- PermissionManager: implements the full permission decision pipeline with priority order and integrates Global ACL for non-curators.
- UserFrequencyCache: high-frequency user decisions cached per being (memory-only).
- IPermissionCallback: domain-specific rules that can short-circuit or defer to user.
- IPermissionAskHandler: prompts users when AskUser is required (curator path).
- AuditLogger: persists and logs every decision with reason.

Key behaviors:
- Non-curator beings rely on Global ACL when no explicit allow/deny is found earlier in the chain.
- If no Global ACL rule matches, the request is denied by default.
- Rules are evaluated in insertion order; first match wins.

**Section sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Architecture Overview
The permission evaluation flow determines whether an operation is allowed, denied, or requires user confirmation. For non-curator beings, Global ACL is consulted after frequency cache and callback stages. If no rule matches, the system denies by default.

```mermaid
sequenceDiagram
participant Caller as "Caller Being"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant GACL as "GlobalACL"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cached result exists
Cache-->>PM : Allowed/Denied
PM->>AUD : Log(reason="Frequency cache")
PM-->>Caller : boolean
else No cache hit
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allow/Deny
CB-->>PM : Allowed/Denied
PM->>AUD : Log(reason="Callback")
PM-->>Caller : boolean
else Callback returns AskUser or no callback
alt Curator
PM->>AH : AskUser(...)
AH-->>PM : Decision (+ cache options)
PM->>AUD : Log(reason="User decision (curator)")
PM-->>Caller : boolean
else Non-curator
PM->>GACL : Query(type, resource)
alt Rule matched
GACL-->>PM : Allowed/Denied
PM->>AUD : Log(reason="Global ACL")
PM-->>Caller : boolean
else No match
PM->>AUD : Log(reason="No matching rule, default deny")
PM-->>Caller : false
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### GlobalACL: Centralized Policy Store
GlobalACL holds an ordered list of AclRule entries. Each rule binds a PermissionType, a ResourcePrefix, and a PermissionResult. Matching uses case-insensitive prefix comparison. Persistence is optional via IStorage.

- Rule evaluation: First match wins; if none match, returns null to indicate “no rule”.
- Mutations: AddRule appends at the end; RemoveRule removes exact prefix matches; GetAllRules exposes current state.
- Persistence: SaveToStorage serializes rules; LoadFromStorage restores them at initialization.

```mermaid
classDiagram
class GlobalACL {
+int RuleCount
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
+GetAllRules() AclRule[]
-SaveToStorage() void
-LoadFromStorage() void
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
class PermissionType
class PermissionResult
GlobalACL --> AclRule : "contains"
AclRule --> PermissionType : "uses"
AclRule --> PermissionResult : "uses"
```

**Diagram sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:119-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L158)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

**Section sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:119-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L158)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### PermissionManager: Orchestration and Default Deny
PermissionManager coordinates the decision pipeline. For non-curator beings, it consults Global ACL after frequency cache and callback. If no rule matches, it denies by default.

- Priority order: Frequency cache → Callback → Curator branch → Global ACL → Default deny.
- Evaluation methods:
  - CheckPermission: executes the full chain including user prompts for curators.
  - EvaluatePermission: read-only pre-evaluation without invoking user prompts.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> Cache["Query UserFrequencyCache"]
Cache --> |Hit| ReturnCache["Return cached decision"]
Cache --> |Miss| Callback["Invoke IPermissionCallback.Evaluate"]
Callback --> |Allowed/Denied| ReturnCB["Return callback decision"]
Callback --> |AskUser or None| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> RecordCache["Record to frequency cache (optional)"]
RecordCache --> ReturnAsk["Return user decision"]
Branch --> |No| GACL["GlobalACL.Query"]
GACL --> |Match| ReturnGACL["Return ACL decision"]
GACL --> |No Match| DefaultDeny["Default deny"]
DefaultDeny --> End(["Exit"])
ReturnCache --> End
ReturnCB --> End
ReturnAsk --> End
ReturnGACL --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

### Pattern Matching and Rule Prioritization
- Prefix matching: Case-insensitive startswith against ResourcePrefix.
- Order matters: Rules are evaluated in insertion order; the first matching rule wins.
- No inheritance: There is no hierarchical inheritance among rules; only positional precedence applies.

Practical implications:
- Place more specific rules before broader ones to ensure correct prioritization.
- Use descriptive prefixes to avoid accidental over-matching.

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### Dynamic Rule Updates
Dynamic updates are supported through:
- Programmatic API: AddRule and RemoveRule mutate the in-memory list and persist changes immediately.
- Tooling: PermissionTool exposes actions to add/remove/list rules, enabling runtime management.

```mermaid
sequenceDiagram
participant Admin as "Admin/Curator"
participant PT as "PermissionTool"
participant GACL as "GlobalACL"
participant Storage as "IStorage"
Admin->>PT : manage_acl(add_rule | remove_rule | list_rules)
alt add_rule
PT->>GACL : AddRule(AclRule)
GACL->>Storage : Write("acl/rules", rules)
PT-->>Admin : Success
else remove_rule
PT->>GACL : RemoveRule(type, prefix)
GACL->>Storage : Write("acl/rules", rules)
PT-->>Admin : Removed count
else list_rules
PT->>GACL : GetAllRules()
GACL-->>PT : List<AclRule>
PT-->>Admin : Formatted rules
end
```

**Diagram sources**
- [GlobalACL.cs:119-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L158)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)

**Section sources**
- [GlobalACL.cs:119-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L158)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)

### Relationship Between Global ACL and Default Deny
- When a non-curator’s request reaches Global ACL and no rule matches, the system denies by default.
- This ensures a secure baseline: only explicitly permitted resources are accessible.

Operational note:
- To allow new resources for non-curators, create appropriate AclRule entries early enough in the list to take effect.

**Section sources**
- [PermissionManager.cs:167-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L167-L178)
- [security.md:146-163](file://docs/en/security.md#L146-L163)

### Practical Examples of ACL Configuration
Examples below illustrate typical configurations used in practice. They demonstrate how to structure rules for different resource types and outcomes.

- Network access whitelist:
  - Example concept: Allow outbound requests to known domains using a network-prefixed resource string.
- Filesystem restrictions:
  - Example concept: Deny access to sensitive directories while allowing project paths.
- Command-line safety:
  - Example concept: Block destructive commands by prefixing command patterns.

These examples align with documented formats and usage patterns.

**Section sources**
- [permission-system.md:117-147](file://docs/en/permission-system.md#L117-L147)
- [security.md:146-163](file://docs/en/security.md#L146-L163)

### Policy Enforcement Flow
Enforcement occurs within PermissionManager.CheckPermission and EvaluatePermission. The latter provides a read-only view of what would happen without prompting the user.

```mermaid
sequenceDiagram
participant AI as "AI/Being"
participant PM as "PermissionManager"
participant GACL as "GlobalACL"
AI->>PM : EvaluatePermission(callerId, type, resource)
PM->>PM : Check frequency cache
PM->>PM : Invoke callback if present
alt Curator
PM-->>AI : AskUser (would prompt at execution)
else Non-curator
PM->>GACL : Query(type, resource)
alt Matched
GACL-->>PM : Allowed/Denied
PM-->>AI : Allowed/Denied
else Not matched
PM-->>AI : Denied (default)
end
end
```

**Diagram sources**
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

## Dependency Analysis
Global ACL depends on logging and storage abstractions and is consumed by PermissionManager and management tools.

```mermaid
graph LR
GACL["GlobalACL"] --> LOG["ILogger (LogManager)"]
GACL --> STORAGE["IStorage"]
PM["PermissionManager"] --> GACL
PM --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> AUD["AuditLogger"]
PT["PermissionTool"] --> GACL
```

**Diagram sources**
- [GlobalACL.cs:58-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L58-L88)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)

**Section sources**
- [GlobalACL.cs:58-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L58-L88)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)

## Performance Considerations
- Rule evaluation complexity: O(n) per query due to linear scan of rules. Keep rule sets small and well-ordered to minimize average-case cost.
- Lock contention: GlobalACL uses a lock around reads/writes. Batch updates where possible and avoid frequent hot-path mutations.
- Frequency cache: High-frequency decisions bypass Global ACL entirely, reducing overhead significantly.
- Persistence writes: Every AddRule/RemoveRule triggers storage write. Coalesce changes or throttle UI-driven updates to reduce I/O.
- Logging: Audit logging adds overhead; consider log levels and sampling in high-throughput environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Unexpected denial for non-curators:
  - Verify Global ACL contains a matching rule with the correct PermissionType and ResourcePrefix.
  - Confirm rule ordering; a broader deny earlier in the list may shadow intended allows.
- No audit entries:
  - Ensure AuditLogger is configured and time storage is available.
  - Check for exceptions during persistence and verify disk space.
- Frequent prompts despite repeated approvals:
  - Confirm frequency cache is enabled and entries are not expiring too quickly.
  - Validate that user decisions opt-in to caching.

Useful queries:
- List current ACL rules via tooling to inspect effective policy.
- Review audit logs to identify which stage returned the final decision.

**Section sources**
- [PermissionTool.cs:240-327](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L240-L327)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [permission-system.md:404-428](file://docs/en/permission-system.md#L404-L428)

## Conclusion
Global ACL offers a simple yet powerful mechanism for centrally controlling access for non-curator beings. With prefix-based rules, first-match semantics, and immediate persistence, it integrates cleanly into the broader permission pipeline. Combined with frequency caching, callbacks, and auditing, it enables secure, observable, and maintainable access control.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Key Types and Contracts
- PermissionType: enumerates categories such as NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.
- PermissionResult: three-state outcome Allowed, Denied, AskUser.
- IPermissionCallback: domain-specific evaluator returning one of the three results.
- IPermissionAskHandler: resolves AskUser prompts for curators.

**Section sources**
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

### Appendix B: Best Practices for Rule Design
- Prefer narrow, specific prefixes to avoid unintended matches.
- Order rules deliberately: most specific first, then broader categories.
- Use descriptions to document intent and ownership of each rule.
- Regularly review and prune unused rules to keep evaluation fast.

[No sources needed since this section provides general guidance]