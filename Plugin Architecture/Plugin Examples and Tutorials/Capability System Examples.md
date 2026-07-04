# Capability System Examples

<cite>
**Referenced Files in This Document**
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [Plugin.cs (13-CapabilityNetwork)](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)
- [README.md (13-CapabilityNetwork)](file://PluginDemo/13-CapabilityNetwork/README.md)
- [Plugin.cs (14-CapabilityFileIO)](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)
- [README.md (14-CapabilityFileIO)](file://PluginDemo/14-CapabilityFileIO/README.md)
- [Plugin.cs (15-CapabilityProcess)](file://PluginDemo/15-CapabilityProcess/Plugin.cs)
- [Plugin.cs (16-CapabilityAI)](file://PluginDemo/16-CapabilityAI/Plugin.cs)
- [Plugin.cs (17-CapabilityStacked)](file://PluginDemo/17-CapabilityStacked/Plugin.cs)
- [Plugin.cs (18-CapabilityDenied)](file://PluginDemo/18-CapabilityDenied/Plugin.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This tutorial explains the capability-based permission system with practical examples from the plugin demos. It covers:
- Individual capabilities: Network, File I/O, Process, and AI
- Stacked capabilities for combining multiple permissions
- Denied scenarios and undeclarable capabilities
- How to request capabilities, handle prompts, and design resilient plugins
- Inheritance and composition patterns for building secure plugins

The goal is to help you declare only what you need, understand how exemptions work at load time, and implement runtime permission checks that gracefully handle missing or pending approvals.

## Project Structure
The capability system spans two layers:
- Load-time capability declarations via attributes on plugin classes (e.g., [PluginCapability])
- Runtime permission evaluation through PermissionManager, callbacks, and ACL rules

```mermaid
graph TB
subgraph "Plugin Demos"
P13["13-CapabilityNetwork<br/>Plugin.cs"]
P14["14-CapabilityFileIO<br/>Plugin.cs"]
P15["15-CapabilityProcess<br/>Plugin.cs"]
P16["16-CapabilityAI<br/>Plugin.cs"]
P17["17-CapabilityStacked<br/>Plugin.cs"]
P18["18-CapabilityDenied<br/>Plugin.cs"]
end
subgraph "Core Security"
PT["PermissionType.cs"]
PR["PermissionResult.cs"]
PM["PermissionManager.cs"]
IC["IPermissionCallback.cs"]
GA["GlobalACL.cs"]
AH["IPermissionAskHandler.cs"]
end
P13 --> PM
P14 --> PM
P15 --> PM
P16 --> PM
P17 --> PM
P18 --> PM
PM --> PT
PM --> PR
PM --> IC
PM --> GA
PM --> AH
```

**Diagram sources**
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [Plugin.cs (13-CapabilityNetwork):1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [Plugin.cs (14-CapabilityFileIO):1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [Plugin.cs (15-CapabilityProcess):1-141](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L1-L141)
- [Plugin.cs (16-CapabilityAI):1-145](file://PluginDemo/16-CapabilityAI/Plugin.cs#L1-L145)
- [Plugin.cs (17-CapabilityStacked):1-128](file://PluginDemo/17-CapabilityStacked/Plugin.cs#L1-L128)
- [Plugin.cs (18-CapabilityDenied):1-148](file://PluginDemo/18-CapabilityDenied/Plugin.cs#L1-L148)

**Section sources**
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [Plugin.cs (13-CapabilityNetwork):1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [README.md (13-CapabilityNetwork):1-122](file://PluginDemo/13-CapabilityNetwork/README.md#L1-L122)
- [Plugin.cs (14-CapabilityFileIO):1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [README.md (14-CapabilityFileIO):1-94](file://PluginDemo/14-CapabilityFileIO/README.md#L1-L94)
- [Plugin.cs (15-CapabilityProcess):1-141](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L1-L141)
- [Plugin.cs (16-CapabilityAI):1-145](file://PluginDemo/16-CapabilityAI/Plugin.cs#L1-L145)
- [Plugin.cs (17-CapabilityStacked):1-128](file://PluginDemo/17-CapabilityStacked/Plugin.cs#L1-L128)
- [Plugin.cs (18-CapabilityDenied):1-148](file://PluginDemo/18-CapabilityDenied/Plugin.cs#L1-L148)

## Core Components
- PermissionType: Enumerates resource categories such as NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.
- PermissionResult: Three-state outcome Allowed, Denied, AskUser.
- PermissionManager: Central orchestrator that evaluates requests using a priority chain: frequency cache → callback → curator branch (ask user) → GlobalACL → default deny.
- IPermissionCallback: Domain-specific rule evaluator returning Allowed/Denied/AskUser.
- GlobalACL: Prefix-matching allow/deny rules persisted across beings.
- IPermissionAskHandler: Prompts users when AskUser is needed.

These components define the runtime permission model. The PluginCapability attribute (used in demos) controls load-time type reference exemptions; it is separate from runtime permission checks but complements them by enabling specific APIs.

**Section sources**
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)

## Architecture Overview
The capability system has two complementary phases:
- Load-time: PluginCapability attributes relax security scan rules for specific namespaces/types.
- Runtime: PermissionManager enforces access control based on cached decisions, callbacks, user prompts, and ACL rules.

```mermaid
sequenceDiagram
participant Plugin as "Plugin Code"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Plugin->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cached decision exists
Cache-->>PM : Result
PM-->>Plugin : Allow/Deny
else No cache
PM->>CB : Evaluate(callerId, type, resource)
alt Callback decides
CB-->>PM : Allowed/Denied
PM-->>Plugin : Allow/Deny
else Callback returns AskUser or no callback
alt Curator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : Decision (+cache options)
PM-->>Plugin : Allow/Deny
else Non-curator
PM->>ACL : Query(type, resource)
ACL-->>PM : Allowed/Denied or null
alt Match found
PM-->>Plugin : Allow/Deny
else No match
PM-->>Plugin : Deny (default)
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

## Detailed Component Analysis

### Capability.Network (13-CapabilityNetwork)
Purpose: Declare network access so that System.Net.* types are exempted from the security scan.

What it does:
- Exempts namespaces like System.Net.Http, WebSockets, Sockets, Mail, NetworkInformation, Security, and certain per-type bans under System.Net.
- Also exempts ILString prefixes starting with those namespaces.
- Does not bypass undeclarable capabilities (P/Invoke, Unsafe, Reflection.Emit, etc.).

How to use:
- Place [PluginCapability(Capability.Network, Reason = "...")] on the plugin class.
- Provide a clear Reason for auditability.

Best practices:
- Prefer controlled entry points (e.g., NetworkExecutor) when possible to avoid needing this capability.
- Keep Reasons specific and meaningful.

```mermaid
flowchart TD
Start(["Load plugin"]) --> ReadAttrs["Read [PluginCapability] declarations"]
ReadAttrs --> ApplyExemptions["Apply namespace/type exemptions for System.Net.*"]
ApplyExemptions --> Scan["Run security scan"]
Scan --> |No undeclarable violations| LoadOK["Plugin loaded"]
Scan --> |Undeclarable violation| Reject["Plugin rejected"]
```

**Diagram sources**
- [README.md (13-CapabilityNetwork):19-24](file://PluginDemo/13-CapabilityNetwork/README.md#L19-L24)
- [Plugin.cs (13-CapabilityNetwork):40-41](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L40-L41)

**Section sources**
- [Plugin.cs (13-CapabilityNetwork):1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [README.md (13-CapabilityNetwork):1-122](file://PluginDemo/13-CapabilityNetwork/README.md#L1-L122)

### Capability.FileIO (14-CapabilityFileIO)
Purpose: Declare direct file system access by exempting the entire System.IO namespace beyond the built-in whitelist.

What it does:
- Lifts the blanket ban on System.IO types (File, Directory, FileStream, StreamReader(path), etc.).
- Exemits ILString prefixes starting with "System.IO.".
- Still blocks undeclarable capabilities.

Recommended alternatives:
- SpeedyPack for structured data storage without any capability.
- PermissionedStreamFactory for audited, validated file access without capability.

When to use:
- Only when higher-level abstractions cannot meet your needs.

```mermaid
flowchart TD
Start(["Load plugin"]) --> ReadAttrs["Read [PluginCapability(FileIO)]"]
ReadAttrs --> ExemptIO["Exempt System.IO namespace and ILString prefixes"]
ExemptIO --> Scan["Run security scan"]
Scan --> |No undeclarable violations| LoadOK["Plugin loaded"]
Scan --> |Undeclarable violation| Reject["Plugin rejected"]
```

**Diagram sources**
- [README.md (14-CapabilityFileIO):14-19](file://PluginDemo/14-CapabilityFileIO/README.md#L14-L19)
- [Plugin.cs (14-CapabilityFileIO):37-38](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L37-L38)

**Section sources**
- [Plugin.cs (14-CapabilityFileIO):1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [README.md (14-CapabilityFileIO):1-94](file://PluginDemo/14-CapabilityFileIO/README.md#L1-L94)

### Capability.Process (15-CapabilityProcess)
Purpose: Declare process execution by exempting Process-related types under System.Diagnostics.

What it does:
- Exempts Process, ProcessStartInfo, and related Process* types.
- Leaves always-safe types like Stopwatch, Debug, Trace unaffected.
- Still blocks undeclarable capabilities.

Preferred approach:
- Use CommandLineExecutor for sandboxed command execution with timeouts and logging.

```mermaid
flowchart TD
Start(["Load plugin"]) --> ReadAttrs["Read [PluginCapability(Process)]"]
ReadAttrs --> ExemptProc["Exempt System.Diagnostics.Process* types"]
ExemptProc --> Scan["Run security scan"]
Scan --> |No undeclarable violations| LoadOK["Plugin loaded"]
Scan --> |Undeclarable violation| Reject["Plugin rejected"]
```

**Diagram sources**
- [Plugin.cs (15-CapabilityProcess):33-34](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L33-L34)

**Section sources**
- [Plugin.cs (15-CapabilityProcess):1-141](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L1-L141)

### Capability.AI (16-CapabilityAI)
Purpose: Enable IAIService injection from the host. Unlike other capabilities, it does not exempt forbidden namespaces; it enables a controlled entry point.

Key behaviors:
- Alone, it does NOT grant network access. If you also need HttpClient, stack Capability.Network.
- Host injects IAIService based on the declaration.

Controlled entry point pattern:
- Files → PermissionedStreamFactory
- Network → NetworkExecutor
- Process → CommandLineExecutor
- AI Service → IAIService (requires Capability.AI)

```mermaid
classDiagram
class CapabilityAIPlugin {
+OnLoad()
+OnStart()
-_aiService
}
class IAIService {
+ChatCompletionAsync(prompt, maxTokens)
}
CapabilityAIPlugin --> IAIService : "host-injected"
```

**Diagram sources**
- [Plugin.cs (16-CapabilityAI):39-40](file://PluginDemo/16-CapabilityAI/Plugin.cs#L39-L40)

**Section sources**
- [Plugin.cs (16-CapabilityAI):1-145](file://PluginDemo/16-CapabilityAI/Plugin.cs#L1-L145)

### Capability Stacking (17-CapabilityStacked)
Purpose: Combine multiple capabilities on one plugin by stacking [PluginCapability] attributes.

Highlights:
- Multiple attributes are allowed and merged by the loader.
- Each capability’s Reason is logged independently.
- Undeclarable capabilities remain blocked regardless of stacking.

Typical scenario:
- Network + AI: Use HttpClient to call remote endpoints and receive IAIService injection.

```mermaid
classDiagram
class CapabilityStackedPlugin {
+OnLoad()
+OnStart()
}
CapabilityStackedPlugin ..> Capability.Network : "declared"
CapabilityStackedPlugin ..> Capability.AI : "declared"
```

**Diagram sources**
- [Plugin.cs (17-CapabilityStacked):37-39](file://PluginDemo/17-CapabilityStacked/Plugin.cs#L37-L39)

**Section sources**
- [Plugin.cs (17-CapabilityStacked):1-128](file://PluginDemo/17-CapabilityStacked/Plugin.cs#L1-L128)

### Denied Capabilities (18-CapabilityDenied)
Purpose: Demonstrate anti-patterns where declared capabilities do not bypass undeclarable capability bans.

Key takeaways:
- Declaring Capability.Network does not allow P/Invoke, Unsafe, Reflection.Emit, AssemblyLoadContext, or Registry access.
- Invalid/undefined Capability enum values are silently ignored.
- Plugins attempting undeclarable capabilities will be rejected by the loader.

```mermaid
flowchart TD
Start(["Load plugin"]) --> ReadAttrs["Read [PluginCapability(Network)]"]
ReadAttrs --> AttemptBad["Attempt undeclarable ops (P/Invoke/Unsafe/Emit/Registry)"]
AttemptBad --> Violation{"Undeclarable violation?"}
Violation --> |Yes| Reject["Plugin rejected"]
Violation --> |No| LoadOK["Plugin loaded"]
```

**Diagram sources**
- [Plugin.cs (18-CapabilityDenied):35-36](file://PluginDemo/18-CapabilityDenied/Plugin.cs#L35-L36)

**Section sources**
- [Plugin.cs (18-CapabilityDenied):1-148](file://PluginDemo/18-CapabilityDenied/Plugin.cs#L1-L148)

## Dependency Analysis
- Capability declarations affect load-time scanning and exemption rules.
- Runtime permission checks depend on PermissionManager, which composes:
  - Frequency cache for high-frequency decisions
  - Custom callback for domain rules
  - Curator/user prompt path
  - Global ACL prefix matching
  - Default deny fallback

```mermaid
graph LR
Attr["[PluginCapability] Attributes"] --> Loader["PluginLoader Scan Rules"]
Loader --> Exemptions["Namespace/Type Exemptions"]
Exemptions --> LoadedPlugin["Loaded Plugin"]
LoadedPlugin --> PM["PermissionManager"]
PM --> Cache["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> ACL["GlobalACL"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)

## Performance Considerations
- Frequency cache reduces repeated prompts and ACL lookups for frequent operations.
- GlobalACL uses first-match prefix evaluation; keep rules concise and ordered for efficiency.
- Avoid excessive capability declarations; each added exemption increases the attack surface and audit complexity.
- Prefer controlled entry points (e.g., NetworkExecutor, CommandLineExecutor, PermissionedStreamFactory) to minimize runtime overhead and risk.

## Troubleshooting Guide
Common issues and resolutions:
- Unexpected denial:
  - Verify IsCurator status and whether an ask handler is configured.
  - Check HighDeny entries in the frequency cache.
  - Inspect GlobalACL rules for conflicting or overly restrictive prefixes.
  - Review custom callback logic for unintended AskUser/Denied paths.
- Permissions not expiring:
  - Confirm cache expiration settings and time synchronization.
- Audit logs missing:
  - Ensure audit logger is registered and storage backend is accessible.

Operational tips:
- Use EvaluatePermission to pre-check outcomes without triggering prompts.
- Provide clear Reasons in capability declarations to aid audits and reviews.
- Design plugins to degrade gracefully when permissions are denied or pending.

**Section sources**
- [PermissionManager.cs:180-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L180-L225)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

## Conclusion
The capability system combines declarative load-time exemptions with robust runtime enforcement:
- Declare only necessary capabilities with clear Reasons.
- Stack capabilities carefully and understand merged exemptions.
- Implement runtime checks using PermissionManager to handle Allowed, Denied, and AskUser flows.
- Prefer controlled entry points to reduce risk and simplify auditing.
- Design plugins to operate safely even when permissions are missing or pending.