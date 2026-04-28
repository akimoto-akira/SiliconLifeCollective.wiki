# Security Scanner

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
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
This document describes the security scanner system that validates dynamic code compilation and enforces security policies in the SiliconLifeCollective platform. It explains how the SecurityScanner performs static analysis on source code, how the dynamic compilation pipeline integrates security checks, and how permission systems govern access to sensitive operations. It also covers interactive message security, policy violation handling, and practical guidance for configuration, custom rules, and compliance validation.

## Project Structure
The security scanner and related components are organized primarily under the Compilation and Security namespaces in the core library, with supporting utilities for encryption and permission handling in the Default project.

```mermaid
graph TB
subgraph "Compilation"
SS["SecurityScanner.cs"]
DCE["DynamicCompilationExecutor.cs"]
CC["CompilationCore.cs"]
DBL["DynamicBeingLoader.cs"]
CE["CodeEncryption.cs"]
end
subgraph "Security"
PM["PermissionManager.cs"]
IPC["IPermissionCallback.cs"]
IPA["IPermissionAskHandler.cs"]
GA["GlobalACL.cs"]
UFC["UserFrequencyCache.cs"]
PR["PermissionResult.cs"]
PT["PermissionType.cs"]
DPC["DefaultPermissionCallback.cs"]
IMPAH["IMPermissionAskHandler.cs"]
end
DCE --> SS
DCE --> CC
DBL --> SS
DBL --> CC
DBL --> CE
PM --> IPC
PM --> IPA
PM --> GA
PM --> UFC
DPC -.implements.-> IPC
IMPAH -.implements.-> IPA
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Core Components
- SecurityScanner: Performs static analysis on source code and validates referenced assemblies against an allowlist. It defines banned patterns and severity thresholds.
- DynamicCompilationExecutor: Orchestrates compilation with pre-checks. It runs SecurityScanner before delegating to CompilationCore and attaches security results to compilation outcomes.
- CompilationCore: Low-level Roslyn-based compiler without security scanning. Used for standalone compilation tasks.
- DynamicBeingLoader: Manages persistent custom code and permission callbacks for silicon beings. Integrates encryption and references validation.
- PermissionManager: Central permission decision engine with priority chains: frequency cache, custom callback, user prompt (curator), global ACL (non-curator).
- PermissionCallback implementations: Domain-specific rules (e.g., DefaultPermissionCallback) evaluate network, command-line, and file access.
- Interactive message security: IMPermissionAskHandler generates random codes and defers to an IM provider for user consent.
- Encryption utilities: CodeEncryption provides AES-256-CBC with PBKDF2-derived keys for secure storage of custom code and permission callbacks.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

## Architecture Overview
The security scanner sits upstream of dynamic compilation and interacts with permission systems to enforce safe execution. The flow below illustrates the primary integration points.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant PM as "PermissionManager"
Caller->>DCE : "Compile(source)"
DCE->>SS : "Scan(source)"
SS-->>DCE : "SecurityScanResult"
alt "Violations found"
DCE-->>Caller : "CompilationResult(Failure)"
else "Passed"
DCE->>SS : "ValidateReferences(names)"
SS-->>DCE : "IsValid, Unauthorized"
alt "Unauthorized references"
DCE-->>Caller : "CompilationResult(Failure)"
else "References OK"
DCE->>CC : "Compile(source, filter)"
CC-->>DCE : "CompilationResult"
DCE-->>Caller : "CompilationResult"
Note over DCE,PM : "Later, during execution, PermissionManager may be consulted"
end
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Detailed Component Analysis

### SecurityScanner
- Purpose: Static analysis of source code and assembly reference validation.
- Banned patterns: Detects direct IO, process invocation, HTTP clients, reflection abuse, unsafe code, thread aborts, AppDomain, environment exit, and P/Invoke.
- Severity model: Critical, high, medium, none. The worst severity is tracked for reporting.
- Reference allowlist: Only specific framework and core assemblies are permitted by default.
- Outputs: SecurityScanResult indicating pass/fail and violations.

```mermaid
classDiagram
class SecurityScanner {
+HashSet~string~ AllowedAssemblyNames
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(references) (bool, string[])
-GetSeverityLevel(severity) int
}
class SecurityScanResult {
+bool Passed
+string[] Violations
+string WorstSeverity
}
SecurityScanner --> SecurityScanResult : "produces"
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### DynamicCompilationExecutor
- Responsibilities:
  - Pre-compilation security scan.
  - Reference validation against SecurityScanner’s allowlist.
  - Delegation to CompilationCore for Roslyn compilation.
  - Attaching SecurityScanResult to CompilationResult.
- Specialized path for IPermissionCallback: Separate compile method targeting permission callback interface.

```mermaid
sequenceDiagram
participant Client as "Client"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
Client->>DCE : "Compile<TBase>(source, hint?)"
DCE->>SS : "Scan(source)"
SS-->>DCE : "SecurityScanResult"
alt "Fail"
DCE-->>Client : "CompilationResult(Fail)"
else "Pass"
DCE->>SS : "ValidateReferences(names)"
SS-->>DCE : "IsValid, Unauthorized"
alt "Unauthorized"
DCE-->>Client : "CompilationResult(Fail)"
else "OK"
DCE->>CC : "Compile(source, filter)"
CC-->>DCE : "CompilationResult"
DCE-->>Client : "CompilationResult"
end
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

### CompilationCore
- Low-level compiler using Roslyn.
- Provides standard references and emits an in-memory assembly.
- No security scanning here; used for standalone compilation and for DynamicBeingLoader.

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### DynamicBeingLoader
- Manages persistent custom code and permission callbacks for silicon beings.
- Integrates encryption utilities for secure storage.
- Validates default references against SecurityScanner’s allowlist.
- Offers preview/verification modes without persistence.

```mermaid
flowchart TD
Start(["Load/Save Request"]) --> CheckFile["Check presence of code.enc/permission.enc"]
CheckFile --> Decrypt["Decrypt with CodeEncryption"]
Decrypt --> ValidateRefs["Validate default references"]
ValidateRefs --> RefsOK{"References valid?"}
RefsOK --> |No| ReturnErr["Return failure"]
RefsOK --> |Yes| Compile["Compile via CompilationCore"]
Compile --> CompileOK{"Compilation success?"}
CompileOK --> |No| ReturnErr
CompileOK --> |Yes| Persist["Persist encrypted code"]
Persist --> Done(["Done"])
```

**Diagram sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:104-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L188)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

### PermissionManager and Policy Enforcement
- Decision hierarchy:
  1) UserFrequencyCache (high-frequency user decisions).
  2) IPermissionCallback (domain-specific rules).
  3) If callback returns AskUser or no callback:
     - Curator: IPermissionAskHandler prompts user.
     - Non-curator: GlobalACL rule lookup; default deny if none.
- EvaluatePermission provides a non-blocking pre-evaluation to inform whether user confirmation will be needed.

```mermaid
flowchart TD
A["CheckPermission(caller, type, resource)"] --> B["Query UserFrequencyCache"]
B --> Hit{"Cache hit?"}
Hit --> |Yes| ReturnCache["Return cached result"]
Hit --> |No| C["Evaluate IPermissionCallback"]
C --> CallbackRes{"Allowed/Denied/AskUser"}
CallbackRes --> |Allowed| ReturnAllowed["Return Allowed"]
CallbackRes --> |Denied| ReturnDenied["Return Denied"]
CallbackRes --> |AskUser| D{"IsCurator?"}
D --> |Yes| E["AskUser via IPermissionAskHandler"]
E --> RecordCache["Record decision in UserFrequencyCache"]
RecordCache --> ReturnUser["Return user decision"]
D --> |No| F["Query GlobalACL"]
F --> ACLHit{"ACL match?"}
ACLHit --> |Yes| ReturnACL["Return ACL result"]
ACLHit --> |No| DefaultDeny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)

### DefaultPermissionCallback
- Implements IPermissionCallback with domain-specific rules:
  - NetworkAccess: whitelist/blacklist, private IP ranges, ask-user cases.
  - CommandLine: OS-aware allowlists/denylists for read-only/system queries.
  - FileAccess: deny dangerous extensions, protect system directories, allow user/public folders, allow per-being Temp.
- Returns Allowed, Denied, or AskUser based on resource evaluation.

**Section sources**
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### IMPermissionAskHandler
- Generates two random 6-digit codes and defers to an IM provider to collect user consent asynchronously.
- Returns AskPermissionResult including cache preferences.

**Section sources**
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### CodeEncryption
- AES-256-CBC with PBKDF2-derived key from GUID (uppercase string).
- Stores salt and IV with ciphertext; supports encryption/decryption and string conversions.

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

## Dependency Analysis
- SecurityScanner is consumed by:
  - DynamicCompilationExecutor (pre-compilation scan and reference validation).
  - DynamicBeingLoader (validation before saving and preview modes).
- DynamicCompilationExecutor depends on:
  - SecurityScanner for safety checks.
  - CompilationCore for compilation.
- DynamicBeingLoader depends on:
  - SecurityScanner for reference validation.
  - CodeEncryption for secure persistence.
- PermissionManager depends on:
  - IPermissionCallback for domain rules.
  - IPermissionAskHandler for user prompts (curator).
  - GlobalACL for non-curator rules.
  - UserFrequencyCache for high-frequency decisions.

```mermaid
graph LR
SS["SecurityScanner"] --> DCE["DynamicCompilationExecutor"]
SS --> DBL["DynamicBeingLoader"]
DCE --> CC["CompilationCore"]
DBL --> CC
DBL --> CE["CodeEncryption"]
PM["PermissionManager"] --> IPC["IPermissionCallback"]
PM --> IPA["IPermissionAskHandler"]
PM --> GA["GlobalACL"]
PM --> UFC["UserFrequencyCache"]
DPC["DefaultPermissionCallback"] -.implements.-> IPC
IMPAH["IMPermissionAskHandler"] -.implements.-> IPA
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Performance Considerations
- SecurityScanner uses compiled Regex patterns for fast matching; ensure patterns remain minimal and targeted to avoid excessive overhead.
- ValidateReferences iterates over referenced names; keep AllowedAssemblyNames concise to reduce comparisons.
- PermissionManager’s frequency cache reduces repeated user prompts; tune cache expiration to balance responsiveness and security.
- DynamicCompilationExecutor’s compilation cost dominates; security checks are lightweight compared to Roslyn emission.
- Encryption operations occur on save/load; consider batching writes to minimize cryptographic overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Security scan failures:
  - Review violations reported in SecurityScanResult and adjust source to avoid banned patterns.
  - Ensure referenced assemblies are in AllowedAssemblyNames; unauthorized references cause rejection.
- Compilation failures:
  - Check CompilationResult.Errors for Roslyn diagnostics.
  - Verify the target type satisfies the base type constraint and is not abstract.
- Permission denials:
  - Confirm IPermissionCallback rules for the requested PermissionType/resource.
  - For AskUser results, ensure IPermissionAskHandler is configured for curators.
  - Review GlobalACL rules for non-curators.
- Encrypted code persistence:
  - Verify GUID correctness and encryption key derivation.
  - Ensure sufficient disk space and permissions for the being’s directory.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:131-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L131-L173)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [CodeEncryption.cs:118-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L188)

## Conclusion
The security scanner and permission system form a layered defense around dynamic code compilation and execution. Static analysis prevents dangerous constructs, reference validation limits attack surface, and permission policies govern access to sensitive operations. Interactive prompts and caches improve usability while maintaining strong safeguards. Together, these components enable safe experimentation and customization within controlled boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Scanning Criteria and Threat Detection
- Banned patterns include direct IO, process invocation, HTTP clients, reflection abuse, unsafe code, thread aborts, AppDomain, environment exit, and P/Invoke.
- Severity thresholds guide prioritization of violations.
- Reference allowlist restricts assemblies to a trusted subset.

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)

### Policy Violation Handling
- Fail-fast on security violations during compilation.
- Unauthorized assembly references are rejected before compilation.
- Permission decisions follow a strict hierarchy with user prompts for ambiguous cases.

**Section sources**
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Practical Examples
- Configure custom permission callback:
  - Implement IPermissionCallback and register it via PermissionManager.SetCustomCallback.
  - Use EvaluatePermission to pre-validate decisions without prompting.
- Define GlobalACL rules:
  - Add AclRule entries for specific PermissionType and resource prefixes.
  - Persisted via IStorage-backed GlobalACL.
- Interactive message security:
  - Provide an IPermissionAskHandler implementation (e.g., IMPermissionAskHandler) to handle user prompts.

**Section sources**
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [PermissionManager.cs:99-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L99-L112)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### Compliance Validation
- Validate that compiled assemblies reference only allowed assemblies.
- Ensure custom code and permission callbacks are encrypted and persisted securely.
- Audit logs are emitted through the audit logger integration in PermissionManager.

**Section sources**
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CodeEncryption.cs:104-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L188)
- [PermissionManager.cs:231-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L231-L235)