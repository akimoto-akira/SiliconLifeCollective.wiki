# Executor Isolation and Security Boundaries

<cite>
**Referenced Files in This Document**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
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
This document explains how the system enforces isolation and security boundaries for AI-initiated operations through dedicated executors and a permission system. It covers:
- How Disk, Network, and CommandLine executors implement security restrictions and permission checks
- Reflection and P/Invoke limitations enforced by static scanning
- Process isolation mechanisms for command execution
- Capability-based permissions via IPermissionCallback and Global ACLs
- Security scanning of dynamically compiled code
- Memory isolation considerations between executors
- Mitigation strategies for common attack vectors
- The relationship between executors and the permission system

## Project Structure
The executor subsystem is implemented under the Executors namespace with supporting security and compilation components:
- Executors provide a controlled interface to external resources (disk, network, shell)
- PermissionManager orchestrates policy evaluation using frequency cache, callbacks, user prompts, and global ACLs
- DynamicCompilationExecutor and SecurityScanner enforce safe dynamic code loading and reference whitelisting

```mermaid
graph TB
subgraph "Executors"
DE["DiskExecutor"]
NE["NetworkExecutor"]
CE["CommandLineExecutor"]
EB["ExecutorBase"]
ER["ExecutorRequest"]
ERes["ExecutorResult"]
end
subgraph "Security"
PM["PermissionManager"]
ACL["GlobalACL"]
CB["IPermissionCallback"]
AH["IPermissionAskHandler"]
PT["PermissionType"]
end
subgraph "Compilation"
DCE["DynamicCompilationExecutor"]
SS["SecurityScanner"]
end
DE --> PM
NE --> PM
CE --> PM
PM --> ACL
PM --> CB
PM --> AH
PM --> PT
DCE --> SS
```

**Diagram sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

**Section sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

## Core Components
- Executors (Disk, Network, CommandLine): Provide secure, permission-gated access to external resources. Each executor validates permissions before performing any operation and returns standardized results.
- PermissionManager: Central policy engine that evaluates requests using a priority chain: frequency cache, domain-specific callback, user prompt (for curators), or global ACL; defaults to deny when no rule matches.
- GlobalACL: Prefix-matching rules persisted across beings, evaluated if no callback decision is available.
- IPermissionCallback: Domain-specific rules returning Allowed, Denied, or AskUser.
- IPermissionAskHandler: User interaction mechanism used when AskUser is required.
- DynamicCompilationExecutor + SecurityScanner: Static analysis and allowed assembly references to prevent unsafe patterns in dynamically compiled code.

Key data contracts:
- ExecutorRequest: Identifies caller, resource path, operation type, and parameters.
- ExecutorResult: Unified success/failure output including exit codes where applicable.

**Section sources**
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

## Architecture Overview
The security boundary is enforced at two layers:
- Policy layer: PermissionManager decides whether an operation is allowed based on cached decisions, callbacks, user prompts, and ACLs.
- Execution layer: Executors perform the actual work only after permission is granted, applying timeouts and input validation.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant Perm as "PermissionManager"
participant Exec as "Executor (Disk/Network/CLI)"
participant ACL as "GlobalACL"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
Caller->>Exec : Execute(request)
Exec->>Perm : CheckPermission(callerId, type, resource)
Perm->>Perm : Query frequency cache
alt Cache hit
Perm-->>Exec : Allow/Deny
else No cache
Perm->>CB : Evaluate()
alt Callback allows/denies
Perm-->>Exec : Allow/Deny
else Callback asks user
alt Curator
Perm->>AH : AskUser()
AH-->>Perm : Decision (+cache options)
Perm-->>Exec : Allow/Deny
else Non-curator
Perm->>ACL : Query(type, resource)
ACL-->>Perm : Allow/Deny/None
Perm-->>Exec : Allow/Deny
end
end
end
Exec-->>Caller : ExecutorResult
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

## Detailed Component Analysis

### DiskExecutor
- Purpose: Safe wrapper for file system operations initiated by AI tools.
- Security controls:
  - Permission check before any IO using PermissionManager with FileAccess type and normalized resource path.
  - Path normalization to absolute paths to mitigate traversal attacks.
  - Timeouts around operations to avoid hanging.
  - Input validation and parameter parsing for search operations.
  - Graceful handling of UnauthorizedAccessException and IOException during recursive scans.
- Operational features:
  - Read/write/append/delete/list/create/exists/get info/search content/search files.
  - Text-only search with size limits and binary file filtering.
  - Encoding detection with BOM and heuristic fallbacks.

```mermaid
flowchart TD
Start(["Execute(request)"]) --> PermCheck["CheckPermission(FileAccess, ResourcePath)"]
PermCheck --> |Denied| Deny["Return Failed('Permission denied')"]
PermCheck --> |Allowed| Normalize["Normalize path to absolute"]
Normalize --> Dispatch{"Operation Type"}
Dispatch --> |read_file| Read["Read file with encoding detection"]
Dispatch --> |write_file| Write["Write file (create dirs if needed)"]
Dispatch --> |append_file| Append["Append to file"]
Dispatch --> |delete_file| Delete["Delete file or directory"]
Dispatch --> |list_directory| List["List entries"]
Dispatch --> |create_directory| Mkdir["Create directory"]
Dispatch --> |exists| Exists["Check existence"]
Dispatch --> |get_file_info| Info["Get metadata"]
Dispatch --> |search_content| SearchContent["Recursive text search with limits"]
Dispatch --> |search_files| SearchFiles["Recursive name search with limits"]
Dispatch --> |unknown| Unknown["Return Failed('Unknown operation')"]
Read --> End(["ExecutorResult"])
Write --> End
Append --> End
Delete --> End
List --> End
Mkdir --> End
Exists --> End
Info --> End
SearchContent --> End
SearchFiles --> End
Unknown --> End
Deny --> End
```

**Diagram sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)

**Section sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)

### NetworkExecutor
- Purpose: Secure HTTP client wrapper for AI-initiated network requests.
- Security controls:
  - Permission check before request using PermissionManager with NetworkAccess type and URL resource.
  - Default timeout applied to all requests.
  - Controlled headers enumeration from structured inputs.
- Operational features:
  - Supports GET/POST/PUT/PATCH methods with JSON body and headers.
  - Returns status code and response content; maps errors to failed results.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Net as "NetworkExecutor"
participant Perm as "PermissionManager"
participant HTTP as "HttpClient"
Client->>Net : Execute(request)
Net->>Perm : CheckPermission(NetworkAccess, URL)
Perm-->>Net : Allow/Deny
alt Allowed
Net->>HTTP : SendAsync(method, url, headers, body)
HTTP-->>Net : HttpResponseMessage
Net-->>Client : ExecutorResult(success/fail, status, content)
else Denied
Net-->>Client : ExecutorResult(failed, 'Permission denied')
end
```

**Diagram sources**
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

**Section sources**
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

### CommandLineExecutor
- Purpose: Secure command-line execution with process isolation and injection prevention.
- Security controls:
  - Dangerous separator detection to block multi-command chaining and injection attempts.
  - Platform-specific invocation via cmd.exe (Windows) or bash (Unix-like).
  - Redirected stdout/stderr and non-interactive flags to minimize side effects.
  - Timeout enforcement with process kill on expiration.
- Operational features:
  - Captures combined output and exit codes.
  - Cross-platform separator detection and logging.

```mermaid
flowchart TD
Start(["Execute(request)"]) --> Validate["Validate command not empty"]
Validate --> DetectSep["Detect dangerous separators"]
DetectSep --> |Found| Block["Return Failed('Dangerous separator')"]
DetectSep --> |Not found| BuildPSI["Build ProcessStartInfo (platform-specific)"]
BuildPSI --> Run["Start process, redirect streams"]
Run --> Wait["WaitForExit(timeout)"]
Wait --> |Timeout| Kill["Kill process and return Failed('timed out')"]
Wait --> |Exit| Collect["Collect stdout/stderr"]
Collect --> ExitCode{"Exit code == 0?"}
ExitCode --> |Yes| Success["Return Successful(output, exitCode)"]
ExitCode --> |No| Fail["Return Failed(error, exitCode)"]
```

**Diagram sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

### Permission System and Relationship to Executors
- Permission types include NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.
- PermissionManager evaluation order:
  1) Frequency cache (fast-path for frequent decisions)
  2) IPermissionCallback (domain-specific rules)
  3) If AskUser: curator uses IPermissionAskHandler; non-curator falls back to GlobalACL prefix matching
  4) Default deny if no rule matches
- Executors call PermissionManager.CheckPermission with their specific PermissionType and resource path prior to executing.

```mermaid
classDiagram
class PermissionManager {
+OwnerId Guid
+IsCurator bool
+FrequencyCache
+GlobalAcl
+CustomCallback
+AskHandler
+CheckPermission(callerId, permissionType, resource) bool
+EvaluatePermission(callerId, permissionType, resource) PermissionResult
}
class GlobalACL {
+RuleCount int
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
+GetAllRules() AclRule[]
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class PermissionType {
<<enum>>
+NetworkAccess
+CommandLine
+FileAccess
+Function
+DataAccess
+ToolAction
}
PermissionManager --> GlobalACL : "uses"
PermissionManager --> IPermissionCallback : "evaluates"
PermissionManager --> IPermissionAskHandler : "prompts"
PermissionManager --> PermissionType : "checks"
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)

### Dynamic Compilation and Static Security Scanning
- DynamicCompilationExecutor compiles C# source in-memory and enforces:
  - Pre-compilation security scan for banned patterns (direct IO, process/network bypass, reflection abuse, P/Invoke, unsafe blocks, AppDomain/thread abort, etc.)
  - Reference validation against an allow-list of assemblies
  - Targeting specific base types or interfaces (e.g., IPermissionCallback)
- SecurityScanner provides:
  - Pattern-based detection with severity levels
  - Assembly reference allow-list validation

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
Dev->>DCE : Compile<TBase>(source)
DCE->>SS : Scan(source)
SS-->>DCE : SecurityScanResult(pass/fail)
alt Failed
DCE-->>Dev : CompilationResult(failed, violations)
else Passed
DCE->>SS : ValidateReferences(names)
SS-->>DCE : (valid, unauthorized)
alt Invalid refs
DCE-->>Dev : CompilationResult(failed, unauthorized list)
else Valid refs
DCE->>CC : Compile(source, resolveType)
CC-->>DCE : CompilationResult
DCE-->>Dev : CompilationResult(success/type/errors/securityResult)
end
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

**Section sources**
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

### Conceptual Overview
- Capability-based permissions: Use IPermissionCallback to encode domain policies (e.g., whitelist URLs, restrict file paths, limit commands). Combine with GlobalACL for baseline rules.
- Sandboxing techniques:
  - Static scanning prevents dangerous APIs in dynamic code
  - Reference allow-list limits loaded assemblies
  - Executors enforce timeouts and input validation
  - Command execution isolates processes and rejects injection patterns
- Memory isolation:
  - Executors run within the same process but are logically isolated by policy and resource scoping
  - For stronger isolation, consider running executors in separate processes or containers (conceptual guidance)

[No sources needed since this section doesn't analyze specific files]

## Dependency Analysis
The following diagram shows key dependencies among executors, permission system, and compilation components.

```mermaid
graph LR
DE["DiskExecutor"] --> PM["PermissionManager"]
NE["NetworkExecutor"] --> PM
CE["CommandLineExecutor"] --> PM
PM --> ACL["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> PT["PermissionType"]
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
```

**Diagram sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

**Section sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

## Performance Considerations
- Executors apply default timeouts to prevent long-running operations from blocking callers.
- PermissionManager uses a frequency cache to reduce repeated evaluations for high-frequency decisions.
- DiskExecutor’s search functions cap result counts and skip oversized/binary files to limit CPU and memory usage.
- NetworkExecutor uses a shared HttpClient with a default timeout to control resource consumption.
- CommandLineExecutor kills timed-out processes to avoid lingering child processes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Permission denied errors:
  - Ensure the caller has appropriate permissions via IPermissionCallback or GlobalACL for the requested resource.
  - Verify the resource path matches expected prefixes and permission types.
- Timeouts:
  - Increase executor timeouts if legitimate operations exceed defaults.
  - Investigate slow disk/network operations or large file searches.
- Command injection warnings:
  - Avoid passing untrusted input directly into commands; sanitize or use parameterized approaches.
- Dynamic compilation failures:
  - Review SecurityScanner violations and remove banned patterns.
  - Ensure referenced assemblies are in the allow-list.

**Section sources**
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)

## Conclusion
The system enforces strong isolation and security boundaries through:
- Dedicated executors that gate external operations behind permission checks
- A flexible permission model combining caching, callbacks, user prompts, and global ACLs
- Static security scanning and reference allow-listing for dynamically compiled code
- Process isolation and injection prevention for command execution
These mechanisms collectively mitigate common attack vectors while enabling powerful, capability-scoped automation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Patterns for Secure Executor Usage
- Disk operations: Always pass normalized paths and rely on executor-provided search functions with caps.
- Network operations: Use whitelisted domains via IPermissionCallback and keep payloads minimal.
- Command-line operations: Avoid raw user input; validate and constrain allowed commands.

[No sources needed since this section provides general guidance]