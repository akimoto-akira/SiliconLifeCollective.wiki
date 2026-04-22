# Dynamic Compilation Tool

<cite>
**Referenced Files in This Document**
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
</cite>

## Update Summary
**Changes Made**
- Clarified the distinction between DynamicCompileTool (comprehensive dynamic compilation suite) and ExecuteCodeTool (specialized C# compilation tool)
- Updated architecture diagrams to reflect the specialized roles of each tool
- Enhanced documentation to explain the separation of concerns between silicon being code management and general C# script execution
- Added new sections explaining the permission-based access control system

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
The Dynamic Compilation Tool system provides two complementary approaches to runtime code compilation and execution within the silicon being ecosystem. The **DynamicCompileTool** serves as a comprehensive dynamic compilation suite focused on silicon being code management, including code persistence, self-replacement, and multi-action support. The **ExecuteCodeTool** acts as a specialized C# compilation tool designed for general-purpose script execution with security scanning and execution capabilities.

This dual-tool architecture enables both individual silicon beings to safely extend their capabilities through persistent code management and trusted administrators to execute C# scripts with comprehensive security validation. The system maintains strict security boundaries while providing flexible compilation pathways tailored to different use cases.

## Project Structure
The dynamic compilation system is organized into specialized modules that handle different aspects of the compilation pipeline:

```mermaid
graph TB
subgraph "Tool Layer"
DCT[DynamicCompileTool<br/>Silicon Being Code Manager]
ECT[ExecuteCodeTool<br/>General C# Script Executor]
IT[ITool Interface]
TM[ToolManager]
end
subgraph "Compilation Core"
CC[CompilationCore<br/>Roslyn-based Engine]
DCE[DynamicCompilationExecutor<br/>Security-Scanning Compiler]
DBL[DynamicBeingLoader<br/>Silicon Being Code Manager]
end
subgraph "Security Layer"
SS[SecurityScanner<br/>Pattern Detection]
CE[CodeEncryption<br/>AES-256 Encryption]
end
subgraph "Runtime Layer"
SB[SiliconBeingBase<br/>Base Class]
IPC[IPermissionCallback<br/>Permission System]
end
DCT --> IT
DCT --> TM
DCT --> DBL
ECT --> DCE
DCE --> CC
DCE --> SS
DBL --> CC
DBL --> SS
DBL --> CE
CC --> SB
CC --> IPC
```

**Diagram sources**
- [DynamicCompileTool.cs:18-31](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L31)
- [ExecuteCodeTool.cs:25-41](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L41)
- [CompilationCore.cs:25-42](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L42)
- [SecurityScanner.cs:44-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L83)

**Section sources**
- [DynamicCompileTool.cs:18-31](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L31)
- [ExecuteCodeTool.cs:25-41](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L41)
- [CompilationCore.cs:25-42](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L42)

## Core Components

### DynamicCompileTool
The **DynamicCompileTool** serves as the comprehensive dynamic compilation suite for silicon beings, providing six distinct actions focused on silicon being code management:

- **compile**: Validates code without saving (security scan + compilation)
- **save**: Compiles and saves encrypted code to disk for future use
- **self_replace**: Compiles, saves, and immediately replaces the silicon being with new code
- **activate**: Activates previously saved code, replacing the current implementation
- **preview_saved**: Views decrypted saved code for review
- **clear_saved**: Removes saved code from persistent storage

Each action follows a consistent parameter schema requiring an "action" field and optional "code" parameter for code-related operations. This tool is designed specifically for silicon being self-modification and persistence scenarios.

**Section sources**
- [DynamicCompileTool.cs:41-62](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L41-L62)
- [DynamicCompileTool.cs:73-82](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L73-L82)

### ExecuteCodeTool
The **ExecuteCodeTool** serves as a specialized C# compilation tool designed for general-purpose script execution. Unlike the DynamicCompileTool, this tool focuses on immediate execution rather than persistent code management. It provides:

- **run_script**: Compiles and executes C# code with security scanning and timeout control
- **Restricted Access**: Available only to Silicon Curator (main administrator) users
- **Immediate Execution**: Code is compiled and executed in-memory without persistence
- **Timeout Control**: Configurable execution timeouts for safety

This tool is ideal for administrative tasks, testing, and temporary script execution where persistence is not required.

**Section sources**
- [ExecuteCodeTool.cs:51-77](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L51-L77)
- [ExecuteCodeTool.cs:95-121](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L95-L121)

### CompilationCore
The foundational compilation engine built on Microsoft.CodeAnalysis (Roslyn). Provides low-level C# compilation without security scanning, focusing purely on syntax parsing and assembly emission. Supports custom metadata references and type filtering for target assembly selection.

Key features include:
- C# 13 language support with release optimization
- Assembly reference management
- In-memory compilation with error diagnostics
- Type discovery and filtering

**Section sources**
- [CompilationCore.cs:25-42](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L42)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

### SecurityScanner
Static security analysis engine that detects dangerous patterns and validates assembly references. Implements a comprehensive banned patterns database covering:
- Direct file system access bypassing executors
- Process invocation bypassing command executors
- Network access bypassing network executors
- Reflection abuse and unsafe code patterns
- Private member access via reflection
- P/Invoke native code interop

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

### DynamicBeingLoader
Manages the complete lifecycle of silicon being code, including loading, compiling, and persisting custom implementations. Handles both standard silicon being code and permission callback code with separate encryption keys and validation.

**Section sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)

## Architecture Overview

```mermaid
sequenceDiagram
participant User as "Silicon Being/Administrator"
participant DCT as "DynamicCompileTool"
participant ECT as "ExecuteCodeTool"
participant Loader as "DynamicBeingLoader"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
participant FS as "File System"
participant BE as "SiliconBeingBase"
User->>DCT : Execute(action="save", code="...")
DCT->>Loader : SaveBeingCode(callerId, directory, code)
Loader->>Scanner : Scan(sourceCode)
Scanner-->>Loader : SecurityScanResult
alt Security PASSED
Loader->>Loader : Encrypt(code, callerId)
Loader->>FS : Write encrypted code.enc
FS-->>Loader : Success/Failure
alt Write Success
DCT->>Loader : CompileBeing(code, callerId)
Loader->>Core : Compile(sourceCode, typeFilter)
Core-->>Loader : CompilationResult
Loader-->>DCT : CompilationResult
DCT-->>User : Success with security scan result
else Write Failure
DCT-->>User : Failed to save code
end
else Security FAILED
DCT-->>User : Security scan rejected code
end
User->>ECT : Execute(action="run_script", code="...", timeout=30)
ECT->>ECT : WrapCodeInClass(code)
ECT->>Core : CompileAndExecuteCode(wrappedCode)
Core-->>ECT : CompilationResult
ECT->>ECT : Execute wrapped code with timeout
ECT-->>User : Execution result
```

**Diagram sources**
- [DynamicCompileTool.cs:110-140](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L110-L140)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [ExecuteCodeTool.cs:123-199](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L123-L199)

## Detailed Component Analysis

### Security Validation Pipeline

```mermaid
flowchart TD
Start([Code Submission]) --> ValidateAction["Validate Action Parameter"]
ValidateAction --> CheckCode{"Has 'code' parameter?"}
CheckCode --> |No| ReturnError["Return Error: Missing code parameter"]
CheckCode --> |Yes| SecurityScan["Security Scanner: Scan(sourceCode)"]
SecurityScan --> ScanResult{"Security PASSED?"}
ScanResult --> |No| ReturnScanFail["Return Error: Security scan failed"]
ScanResult --> |Yes| ReferenceValidation["Validate Assembly References"]
ReferenceValidation --> RefResult{"References Valid?"}
RefResult --> |No| ReturnRefFail["Return Error: Unauthorized references"]
RefResult --> |Yes| Compile["Compile with CompilationCore"]
Compile --> CompileResult{"Compilation Success?"}
CompileResult --> |No| ReturnCompFail["Return Error: Compilation failed"]
CompileResult --> |Yes| Success["Return Success with type info"]
```

**Diagram sources**
- [DynamicCompileTool.cs:85-108](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L108)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)

### Code Encryption and Persistence

```mermaid
classDiagram
class CodeEncryption {
+GuidToPassword(guid) string
+DeriveKey(guid, salt) (byte[], byte[])
+Encrypt(plainBytes, guid) byte[]
+Encrypt(plainText, guid) byte[]
+TryDecrypt(encryptedBytes, guid, out) bool
+TryDecryptToString(encryptedBytes, guid, out) bool
}
class DynamicBeingLoader {
+SaveBeingCode(beingId, directory, sourceCode) bool
+LoadBeingType(beingId, directory) Type?
+CompileBeing(sourceCode, beingId) CompilationResult
+DeleteCustomCode(beingDirectory) bool
}
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(references) (bool, string[])
}
CodeEncryption --> DynamicBeingLoader : "encrypts/decrypts"
SecurityScanner --> DynamicBeingLoader : "validates code"
DynamicBeingLoader --> CompilationCore : "compiles code"
```

**Diagram sources**
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

### Execution Environment Management

The system maintains separate execution environments for different types of code:

1. **Standard Compilation Environment**: Uses DynamicCompilationExecutor with comprehensive security scanning
2. **Silicon Being Environment**: Uses DynamicBeingLoader for silicon being code with specialized validation
3. **Permission Callback Environment**: Separate compilation path for dynamic permission logic

Each environment enforces different security policies while sharing the underlying CompilationCore infrastructure.

**Section sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)

### Permission-Based Access Control

The system implements a hierarchical permission model that distinguishes between general silicon beings and the Silicon Curator:

```mermaid
graph TB
subgraph "Access Control"
SC[Silicon Curator<br/>(Administrator)]
SB[General Silicon Being]
end
subgraph "Available Tools"
DCT[DynamicCompileTool<br/>Full Suite]
ECT[ExecuteCodeTool<br/>Restricted Access]
end
SC --> DCT
SC --> ECT
SB --> DCT
SB -.-> ECT
```

**Diagram sources**
- [ExecuteCodeTool.cs:25-26](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L26)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

**Section sources**
- [ExecuteCodeTool.cs:25-26](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L26)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

## Dependency Analysis

```mermaid
graph LR
subgraph "External Dependencies"
RC[Microsoft.CodeAnalysis]
RT[System.Runtime]
Linq[System.Linq]
TextJson[System.Text.Json]
end
subgraph "Internal Dependencies"
ITool[ITool Interface]
ToolManager[ToolManager]
CompilationCore[CompilationCore]
SecurityScanner[SecurityScanner]
CodeEncryption[CodeEncryption]
end
subgraph "Core Types"
SiliconBeingBase[SiliconBeingBase]
IPermissionCallback[IPermissionCallback]
ToolResult[ToolResult]
end
DynamicCompileTool --> ITool
DynamicCompileTool --> ToolManager
DynamicCompileTool --> DynamicBeingLoader
ExecuteCodeTool --> DynamicCompilationExecutor
DynamicCompilationExecutor --> CompilationCore
DynamicCompilationExecutor --> SecurityScanner
DynamicBeingLoader --> CompilationCore
DynamicBeingLoader --> SecurityScanner
DynamicBeingLoader --> CodeEncryption
CompilationCore --> RT
CompilationCore --> Linq
CompilationCore --> TextJson
IPermissionCallback --> ToolResult
SiliconBeingBase --> ToolResult
```

**Diagram sources**
- [DynamicCompileTool.cs:18-20](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L20)
- [ExecuteCodeTool.cs:28-33](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L33)
- [CompilationCore.cs:36-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L36-L103)
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)

**Section sources**
- [DynamicCompileTool.cs:18-20](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L20)
- [ExecuteCodeTool.cs:28-33](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L33)
- [CompilationCore.cs:36-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L36-L103)

## Performance Considerations

### Compilation Performance
- **In-Memory Compilation**: All compilation occurs in memory using Roslyn's CSharpCompilation API
- **Assembly Loading**: Compiled assemblies are loaded into the current AppDomain
- **Optimization Level**: Release optimization reduces runtime overhead
- **Reference Management**: Pre-configured metadata references minimize compilation overhead

### Security Validation Performance
- **Pattern Matching**: Regular expression-based security scanning with compiled patterns
- **Reference Validation**: HashSet-based allowed assembly name checking for O(1) lookup
- **Early Termination**: Security scanning stops at first violation detection

### Storage Performance
- **AES-256 Encryption**: Efficient PBKDF2 key derivation with configurable iteration count
- **File I/O**: Minimal file operations with proper buffering
- **Memory Management**: Proper disposal of encryption contexts and streams

## Troubleshooting Guide

### Common Compilation Issues

**Compilation Failed - Unknown Error**
- Verify C# syntax validity
- Check for missing using statements
- Ensure proper inheritance from SiliconBeingBase

**Unauthorized Assembly References**
- Review SecurityScanner.AllowedAssemblyNames
- Remove references to non-whitelisted assemblies
- Use allowed alternatives (e.g., System.Text.Json instead of Newtonsoft.Json)

**Security Scan Rejection**
- Review banned patterns in SecurityScanner.BannedPatterns
- Replace prohibited patterns with allowed alternatives
- Use executors instead of direct system calls

### Runtime Issues

**Failed to Load Saved Code**
- Verify GUID matches original encryption key
- Check file corruption or modification
- Ensure proper file permissions

**Permission Denied**
- Verify silicon being has appropriate permissions
- Check GlobalACL configuration
- Review permission callback implementation

**Section sources**
- [DynamicCompileTool.cs:142-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L142-L182)
- [DynamicBeingLoader.cs:115-155](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L115-L155)

## Conclusion

The Dynamic Compilation Tool system provides a sophisticated, security-focused framework for runtime code compilation and execution within the silicon being ecosystem. Through its dual-tool architecture, comprehensive validation pipeline, and careful separation of concerns, it enables both persistent silicon being code management and immediate general-purpose script execution while maintaining strict safety boundaries.

The **DynamicCompileTool** excels at silicon being self-modification, offering persistent code storage, self-replacement capabilities, and comprehensive multi-action support. The **ExecuteCodeTool** provides specialized C# script execution for administrators with security scanning and timeout control. Together, they form a complete solution that balances flexibility with security, enabling powerful self-modification capabilities while preventing unauthorized access to sensitive operations.

The system's modular architecture allows for easy extension and customization, while its encryption and validation mechanisms ensure that dynamic code execution remains safe and auditable. The integration with the broader silicon being infrastructure provides seamless access to system resources while preventing unauthorized access to sensitive operations.

Future enhancements could include support for additional languages, more granular permission controls, and expanded validation rules for emerging security threats.