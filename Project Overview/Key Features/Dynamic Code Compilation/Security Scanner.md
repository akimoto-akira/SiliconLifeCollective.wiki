# Security Scanner

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [security.md](file://docs/en/security.md)
- [permission-system.md](file://docs/en/permission-system.md)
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
The SecurityScanner component provides static security analysis for dynamically compiled code in the Silicon Life Collective system. It serves as a critical defense mechanism against potentially dangerous code patterns, unauthorized API usage, and malicious intent by implementing a layered security approach that combines compile-time reference control with runtime pattern detection.

The scanner operates as part of the broader security framework that enforces the principle "All I/O operations must go through executors" and implements a defense-in-depth model with multiple security layers including executors, permission managers, and audit logging systems.

## Project Structure
The SecurityScanner component is integrated into several key areas of the compilation pipeline:

```mermaid
graph TB
subgraph "Compilation Pipeline"
DCE[DynamicCompilationExecutor]
DBL[DynamicBeingLoader]
CC[CompilationCore]
end
subgraph "Security Scanner"
SS[SecurityScanner]
SSR[SecurityScanResult]
end
subgraph "Security Infrastructure"
PM[PermissionManager]
AL[AuditLogger]
GA[GlobalACL]
IPC[IPermissionCallback]
end
DCE --> SS
DBL --> SS
SS --> SSR
SS --> PM
PM --> AL
PM --> GA
PM --> IPC
```

**Diagram sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

**Section sources**
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicBeingLoader.cs:1-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L453)

## Core Components

### SecurityScanResult Structure
The SecurityScanResult class encapsulates the outcome of security scanning operations with three primary properties:

- **Passed**: Boolean indicating whether all security checks passed
- **Violations**: List of detected security violations with descriptions
- **WorstSeverity**: String representing the highest severity level found

The structure provides a standardized way to communicate security analysis results throughout the compilation pipeline, enabling downstream components to make informed decisions about code acceptance.

**Section sources**
- [SecurityScanner.cs:21-38](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L21-L38)

### SecurityScanner Class
The SecurityScanner static class implements the core security analysis functionality with two primary methods:

#### Pattern Detection Engine
The scanner maintains a comprehensive collection of banned patterns covering:
- Direct file system access bypassing executors
- Process invocation bypassing executors  
- Network access bypassing executors
- Reflection abuse and dynamic assembly loading
- Dangerous runtime operations
- P/Invoke native code interop
- Unsafe code blocks
- Accessing private/internal members via reflection

Each pattern is categorized by severity (critical, high, medium) to enable appropriate risk assessment and response handling.

#### Reference Validation System
The scanner validates assembly references against an allowed assembly whitelist, preventing unauthorized dependencies on potentially dangerous APIs.

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

## Architecture Overview

```mermaid
sequenceDiagram
participant Client as "Client Code"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant PM as "PermissionManager"
participant AL as "AuditLogger"
Client->>DCE : Compile<TBase>(sourceCode)
DCE->>SS : Scan(sourceCode)
SS-->>DCE : SecurityScanResult
alt Security violations found
DCE->>DCE : Return compilation failure
else No violations
DCE->>SS : ValidateReferences(references)
SS-->>DCE : (IsValid, Unauthorized)
alt Unauthorized references
DCE->>DCE : Return compilation failure
else Authorized references
DCE->>CC : Compile(sourceCode)
CC-->>DCE : CompilationResult
DCE->>PM : CheckPermission()
PM->>AL : Log decision
PM-->>DCE : Permission result
DCE-->>Client : Final result
end
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Detailed Component Analysis

### Security Pattern Detection Algorithm

```mermaid
flowchart TD
Start([Code Analysis Start]) --> ValidateInput["Validate Input Parameters"]
ValidateInput --> CheckPattern{"Pattern Match?"}
CheckPattern --> |Yes| AddViolation["Add Violation to List"]
CheckPattern --> |No| NextPattern["Check Next Pattern"]
AddViolation --> UpdateSeverity["Update Worst Severity"]
UpdateSeverity --> NextPattern
NextPattern --> MorePatterns{"More Patterns?"}
MorePatterns --> |Yes| CheckPattern
MorePatterns --> |No| CheckViolations{"Any Violations?"}
CheckViolations --> |Yes| ReturnResult["Return SecurityScanResult"]
CheckViolations --> |No| ReturnSuccess["Return Success Result"]
ReturnResult --> End([Analysis Complete])
ReturnSuccess --> End
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

The pattern detection algorithm follows a linear scan approach with the following characteristics:
- **Time Complexity**: O(n × m) where n is the number of patterns and m is the source code length
- **Space Complexity**: O(k) where k is the number of violations found
- **Pattern Matching**: Uses compiled regular expressions for efficient matching
- **Severity Tracking**: Maintains worst-case severity level for risk assessment

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [SecurityScanner.cs:174-180](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L174-L180)

### Assembly Reference Validation

```mermaid
flowchart TD
Start([Reference Validation Start]) --> GetReferences["Get Referenced Assemblies"]
GetReferences --> CleanName["Clean Assembly Name"]
CleanName --> CheckAllowed{"Allowed Assembly?"}
CheckAllowed --> |Yes| NextRef["Check Next Reference"]
CheckAllowed --> |No| AddUnauthorized["Add to Unauthorized List"]
AddUnauthorized --> NextRef
NextRef --> MoreRefs{"More References?"}
MoreRefs --> |Yes| CheckAllowed
MoreRefs --> |No| ReturnResult["Return (IsValid, Unauthorized)"]
ReturnResult --> End([Validation Complete])
```

**Diagram sources**
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

The reference validation system implements strict assembly whitelisting with the following allowed assemblies:
- Core runtime assemblies (mscorlib, System.Private.CoreLib)
- Standard library assemblies (System.Runtime, System.Linq, System.Collections)
- Threading and concurrency assemblies (System.Threading, System.Threading.Tasks)
- Text processing assemblies (System.Text.Json, System.Text.RegularExpressions)
- Networking and I/O primitives (System.Net.Primitives, System.IO.FileSystem.Primitives)
- Memory and object model assemblies (System.Memory, System.ObjectModel)
- Internationalization and debugging assemblies (System.Globalization, System.Diagnostics.Debug)
- Project-specific assemblies (SiliconLife.Core)

**Section sources**
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)

### Integration with Compilation Pipeline

The SecurityScanner integrates seamlessly with the compilation pipeline through multiple entry points:

#### DynamicCompilationExecutor Integration
The DynamicCompilationExecutor performs security scanning before compilation:
1. **Pre-compilation Scan**: Validates source code against banned patterns
2. **Reference Validation**: Ensures only allowed assemblies are referenced
3. **Result Propagation**: Passes security results to compilation results

#### DynamicBeingLoader Integration  
The DynamicBeingLoader uses SecurityScanner for code persistence and verification:
1. **Save Operations**: Scans code before encrypting and storing
2. **Load Operations**: Validates references during custom code loading
3. **Preview Operations**: Performs security checks for code previews

**Section sources**
- [DynamicCompilationExecutor.cs:99-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L99-L128)
- [DynamicBeingLoader.cs:172-177](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L172-L177)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)

### Relationship with Permission System

The SecurityScanner works in conjunction with the permission system to provide comprehensive security coverage:

```mermaid
classDiagram
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(references) (bool, string[])
-BannedPatterns (Regex, string, string)[]
+AllowedAssemblyNames HashSet~string~
}
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
-callback IPermissionCallback
-globalAcl GlobalACL
-frequencyCache UserFrequencyCache
}
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
+Query(range) AuditEntry[]
}
class SecurityScanResult {
+Passed bool
+Violations string[]
+WorstSeverity string
}
SecurityScanner --> SecurityScanResult : "creates"
PermissionManager --> AuditLogger : "logs"
SecurityScanner ..> PermissionManager : "complements"
```

**Diagram sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Dependency Analysis

```mermaid
graph LR
subgraph "Security Scanner Dependencies"
SS[SecurityScanner]
SR[SecurityScanResult]
REGEX[System.Text.RegularExpressions]
LOG[LoggingManager]
end
subgraph "Compilation Dependencies"
DCE[DynamicCompilationExecutor]
DBL[DynamicBeingLoader]
CC[CompilationCore]
CE[CodeEncryption]
end
subgraph "Security Dependencies"
PM[PermissionManager]
AL[AuditLogger]
GA[GlobalACL]
IPC[IPermissionCallback]
end
SS --> REGEX
SS --> LOG
DCE --> SS
DBL --> SS
PM --> AL
PM --> GA
PM --> IPC
```

**Diagram sources**
- [SecurityScanner.cs:14](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L14)
- [DynamicCompilationExecutor.cs:14-16](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L14-L16)
- [DynamicBeingLoader.cs:14](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L14)

The SecurityScanner has minimal external dependencies, relying primarily on:
- **System.Text.RegularExpressions**: For pattern matching
- **Logging infrastructure**: For security event logging
- **Compilation pipeline**: For integration with code compilation
- **Security framework**: For permission enforcement and audit logging

**Section sources**
- [SecurityScanner.cs:14](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L14)
- [DynamicCompilationExecutor.cs:14-16](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L14-L16)

## Performance Considerations

### Pattern Matching Optimization
The SecurityScanner employs several optimization strategies:
- **Compiled Regular Expressions**: Patterns are compiled once and reused for efficiency
- **Early Termination**: Scanning stops when critical violations are found
- **Linear Complexity**: O(n × m) complexity with manageable constants for typical code sizes

### Memory Management
- **String Interning**: Assembly names use case-insensitive comparison to minimize memory overhead
- **List Allocation**: Violations are collected in lists that grow only when violations are found
- **Minimal Object Creation**: Results are created once per scan operation

### Scalability Factors
- **Pattern Count**: Current implementation uses ~20 patterns, providing good coverage with minimal overhead
- **Code Size Impact**: Scanning scales linearly with source code length
- **Reference Count**: Assembly validation scales with number of referenced assemblies

## Troubleshooting Guide

### Common Security Violations

#### Direct I/O Access
**Pattern**: `System\.IO\.(File|Directory)\.` methods
**Risk**: Bypasses executor layer for file operations
**Remediation**: Use provided executors instead of direct I/O calls

#### Process Execution
**Pattern**: `System\.Diagnostics\.Process\.` methods  
**Risk**: Allows arbitrary process execution
**Remediation**: Use `CommandLineExecutor` for controlled command execution

#### Network Access
**Pattern**: `System\.Net\.(HttpWebRequest|WebClient)`
**Risk**: Bypasses network security controls
**Remediation**: Use `NetworkExecutor` for HTTP requests

#### Reflection Abuse
**Pattern**: `Assembly\.(LoadFrom|LoadFile)` or `Activator\.CreateInstance`
**Risk**: Enables dynamic code loading and arbitrary instantiation
**Remediation**: Restrict reflection usage to approved patterns

#### Unsafe Code
**Pattern**: `unsafe` keyword
**Risk**: Allows pointer arithmetic and memory manipulation
**Remediation**: Avoid unsafe code blocks in compiled environments

### Reference Validation Issues

#### Unauthorized Assembly References
**Common Unauthorized Assemblies**:
- `System.IO` - File system operations
- `System.Reflection` - Dynamic loading
- `System.Runtime.InteropServices` - Native interop
- `System.Diagnostics` - Process management

**Resolution Steps**:
1. Review the unauthorized assembly list in validation results
2. Replace with equivalent functionality from allowed assemblies
3. Use provided executors for I/O operations
4. Leverage `System.Text.Json` instead of binary serialization

### Integration Problems

#### Compilation Failures Due to Security Scanning
**Symptoms**: Compilation returns security scan failed errors
**Causes**:
- Detected dangerous patterns in source code
- Unauthorized assembly references
- Mixed security violations

**Solutions**:
1. Review `SecurityScanResult.Violations` for specific issues
2. Modify code to remove prohibited patterns
3. Update assembly references to allowed ones only
4. Test with smaller code segments to isolate issues

#### Permission System Conflicts
**Symptoms**: Permission checks fail despite passing security scans
**Causes**:
- Security scanner passes but permission manager denies access
- Insufficient privileges for requested operations

**Solutions**:
1. Verify permission callback configuration
2. Check Global ACL rules for the requested resource
3. Review user frequency cache settings
4. Confirm curator status if bypass is expected

**Section sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)

## Conclusion

The SecurityScanner component provides essential security capabilities for the Silicon Life Collective's dynamic compilation system. Through its comprehensive pattern detection engine and strict reference validation, it prevents potentially dangerous code from reaching execution while maintaining performance and usability.

The component's integration with the broader security ecosystem ensures layered protection through:
- Compile-time reference control preventing dangerous APIs at the type level
- Runtime pattern analysis catching subtle security violations
- Permission system integration for contextual access control
- Audit logging for comprehensive security monitoring

The security scanner's design prioritizes safety without sacrificing flexibility, allowing legitimate use cases while blocking malicious or unintended operations. Its modular architecture enables easy maintenance and extension as security requirements evolve.

Future enhancements could include:
- Machine learning-based anomaly detection for previously unknown patterns
- Dynamic pattern updates based on threat intelligence feeds
- Enhanced reporting capabilities for security analysis
- Integration with external security scanning tools