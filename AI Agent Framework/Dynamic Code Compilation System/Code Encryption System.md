# Code Encryption System

<cite>
**Referenced Files in This Document**
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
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
This document explains the CodeEncryption system used to protect silicon being source code at rest. It covers AES-256 encryption, key derivation from a being’s GUID using PBKDF2, secure storage formats, end-to-end workflows for encrypting and decrypting code, error handling for corrupted or tampered data, and security considerations tailored to protecting dynamic code. Concrete examples are provided via referenced code paths rather than raw code snippets.

## Project Structure
The encryption subsystem is implemented as a small set of focused components:
- Core cryptography utilities for AES-256-CBC with PBKDF2 key derivation
- File manager abstraction for saving/loading encrypted code
- Storage interface and file-system implementation
- Tooling that orchestrates compile-save and activate flows

```mermaid
graph TB
subgraph "Core"
CE["CodeEncryption<br/>AES-256 + PBKDF2"]
BCFM["BeingCodeFileManager<br/>code.enc I/O"]
IST["IStorage<br/>Key-value API"]
end
subgraph "Implementation"
FSS["FileSystemStorage<br/>JSON/text files"]
end
subgraph "Usage"
DCT["DynamicCompileTool<br/>save/activate/preview/clear"]
end
DCT --> CE
DCT --> BCFM
BCFM --> IST
IST --> FSS
```

**Diagram sources**
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [BeingCodeFileManager.cs:1-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L1-L115)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)

**Section sources**
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [BeingCodeFileManager.cs:1-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L1-L115)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)

## Core Components
- CodeEncryption: Provides AES-256-CBC encryption/decryption with PBKDF2-based key derivation from a being’s GUID. Output format includes salt and IV prepended to ciphertext.
- BeingCodeFileManager: Persists encrypted bytes under a stable key “code.enc” using the being’s IStorage instance.
- IStorage and FileSystemStorage: Abstract and implement on-disk persistence; encrypted bytes are stored as JSON-encoded byte arrays by default.
- DynamicCompileTool: Orchestrates save, activate, preview, and clear operations, integrating compilation, encryption, storage, and runtime replacement.

**Section sources**
- [CodeEncryption.cs:19-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L19-L188)
- [BeingCodeFileManager.cs:16-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L16-L115)
- [IStorage.cs:16-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L16-L57)
- [FileSystemStorage.cs:20-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L20-L173)
- [DynamicCompileTool.cs:114-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L321)

## Architecture Overview
End-to-end flow for saving and activating encrypted code:

```mermaid
sequenceDiagram
participant User as "Caller (Guid)"
participant Tool as "DynamicCompileTool"
participant Enc as "CodeEncryption"
participant FM as "BeingCodeFileManager"
participant Store as "IStorage"
participant FS as "FileSystemStorage"
User->>Tool : action="save", code=source
Tool->>Enc : Encrypt(source, callerId)
Enc-->>Tool : bytes = [Salt][IV][Ciphertext]
Tool->>FM : SaveCode(storage, bytes)
FM->>Store : Write("code.enc", bytes)
Store->>FS : Persist to disk
FS-->>Store : OK
Store-->>FM : OK
FM-->>Tool : saved=true
User->>Tool : action="activate"
Tool->>FM : LoadCode(storage)
FM->>Store : Read("code.enc")
Store->>FS : Read file
FS-->>Store : bytes
Store-->>FM : bytes
FM-->>Tool : bytes
Tool->>Enc : TryDecryptToString(bytes, callerId)
Enc-->>Tool : source or failure
Tool->>Tool : Compile and replace if valid
```

**Diagram sources**
- [DynamicCompileTool.cs:114-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L266)
- [CodeEncryption.cs:63-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L63-L186)
- [BeingCodeFileManager.cs:31-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L70)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)
- [FileSystemStorage.cs:54-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L104)

## Detailed Component Analysis

### CodeEncryption: AES-256-CBC with PBKDF2 Key Derivation
- Key derivation:
  - Password: GUID string converted to uppercase.
  - Salt: Randomly generated per encryption operation.
  - KDF: PBKDF2 with a high iteration count to resist brute-force attacks.
  - Output: 256-bit AES key derived from password and salt.
- Encryption:
  - Algorithm: AES-256-CBC with PKCS7 padding.
  - IV: Randomly generated per encryption operation.
  - Output format: [Salt (16B)] [IV (16B)] [Ciphertext].
- Decryption:
  - Parses salt and IV from the header.
  - Re-derives the same key using the same GUID and salt.
  - Decrypts ciphertext; returns success/failure without exposing internal exceptions.
- Error handling:
  - Rejects inputs shorter than expected header size.
  - Catches cryptographic exceptions and returns false instead of throwing.
  - Logs warnings for failures and debug info for successes.

```mermaid
flowchart TD
Start(["Encrypt Entry"]) --> GenSalt["Generate random Salt (16B)"]
GenSalt --> Derive["Derive AES Key via PBKDF2<br/>Password = GUID.ToUpper()"]
Derive --> GenIV["Generate random IV (16B)"]
GenIV --> AESEnc["AES-256-CBC Encrypt (PKCS7)"]
AESEnc --> Pack["Pack [Salt][IV][Ciphertext]"]
Pack --> End(["Return bytes"])
```

**Diagram sources**
- [CodeEncryption.cs:49-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L96)

**Section sources**
- [CodeEncryption.cs:24-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L96)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)

### BeingCodeFileManager: Secure Storage Wrapper
- Responsibilities:
  - Save encrypted bytes under a fixed key “code.enc”.
  - Load encrypted bytes, returning null when missing or unreadable.
  - Check existence and delete code safely.
- Error handling:
  - Wraps storage calls in try/catch and logs errors/warnings.
  - Returns booleans/nulls to callers to signal success/failure.

```mermaid
classDiagram
class BeingCodeFileManager {
+SaveCode(storage, encryptedCode) bool
+LoadCode(storage) byte[]?
+CodeExists(storage) bool
+DeleteCode(storage) bool
}
class IStorage {
<<interface>>
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
BeingCodeFileManager ..|> IStorage : "uses"
```

**Diagram sources**
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)

**Section sources**
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)

### DynamicCompileTool: Orchestration of Save/Activate/Preview/Clear
- Save:
  - Compiles code, then encrypts it with the caller’s GUID, and persists via BeingCodeFileManager.
- Activate:
  - Loads encrypted code, decrypts using the caller’s GUID, compiles, and replaces the running being if successful.
- Preview:
  - Loads and decrypts code for display (with truncation for large outputs).
- Clear:
  - Deletes persisted encrypted code.

```mermaid
sequenceDiagram
participant Caller as "Caller (Guid)"
participant Tool as "DynamicCompileTool"
participant Enc as "CodeEncryption"
participant FM as "BeingCodeFileManager"
participant Store as "IStorage"
Caller->>Tool : action="save", code
Tool->>Enc : Encrypt(code, callerId)
Enc-->>Tool : [Salt][IV][Cipher]
Tool->>FM : SaveCode(storage, bytes)
FM->>Store : Write("code.enc", bytes)
Store-->>FM : OK
FM-->>Tool : true
Caller->>Tool : action="activate"
Tool->>FM : LoadCode(storage)
FM->>Store : Read("code.enc")
Store-->>FM : bytes
FM-->>Tool : bytes
Tool->>Enc : TryDecryptToString(bytes, callerId)
Enc-->>Tool : source or failure
Tool->>Tool : Compile and ReplaceBeing if success
```

**Diagram sources**
- [DynamicCompileTool.cs:114-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L266)
- [CodeEncryption.cs:63-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L63-L186)
- [BeingCodeFileManager.cs:31-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L70)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)

**Section sources**
- [DynamicCompileTool.cs:114-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L321)

### Storage Layer: IStorage and FileSystemStorage
- IStorage defines a simple key-value API with JSON serialization for most types.
- FileSystemStorage maps keys to files:
  - Keys without extension get “.json”.
  - Writes single-line JSON records by default.
  - For .md strings, writes raw text.
- Encrypted bytes are serialized as JSON arrays of numbers (byte arrays), which is safe for persistence.

```mermaid
classDiagram
class IStorage {
<<interface>>
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class FileSystemStorage {
-_baseDirectory : string
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
FileSystemStorage ..|> IStorage
```

**Diagram sources**
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)

**Section sources**
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [FileSystemStorage.cs:24-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L173)

## Dependency Analysis
High-level dependencies between components:

```mermaid
graph LR
DCT["DynamicCompileTool"] --> CE["CodeEncryption"]
DCT --> BCFM["BeingCodeFileManager"]
BCFM --> IST["IStorage"]
IST --> FSS["FileSystemStorage"]
```

**Diagram sources**
- [DynamicCompileTool.cs:114-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L266)
- [CodeEncryption.cs:63-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L63-L186)
- [BeingCodeFileManager.cs:31-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L70)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)
- [FileSystemStorage.cs:54-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L104)

**Section sources**
- [DynamicCompileTool.cs:114-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L266)
- [CodeEncryption.cs:63-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L63-L186)
- [BeingCodeFileManager.cs:31-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L70)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)
- [FileSystemStorage.cs:54-104](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L54-L104)

## Performance Considerations
- PBKDF2 iterations: The chosen iteration count provides strong resistance to brute force but adds CPU cost during each encrypt/decrypt. Ensure this aligns with performance budgets and threat models.
- Randomness generation: Each encryption generates a new salt and IV; ensure underlying RNG remains performant under load.
- I/O overhead: Storing encrypted bytes as JSON arrays introduces serialization overhead. For very large codebases, consider binary transports or chunked storage strategies at higher layers.
- Memory usage: Large payloads increase memory pressure during encrypt/decrypt and JSON serialization/deserialization. Stream-based processing could be considered if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and how they are handled:
- Corrupted or truncated payload:
  - Decryption validates minimum length and returns false for too-short inputs.
  - Logging warns about short input sizes.
- Wrong GUID or tampered data:
  - Incorrect key derivation leads to decryption failure; exceptions are caught and logged as warnings.
- Storage errors:
  - BeingCodeFileManager wraps storage operations in try/catch and logs errors/warnings, returning false or null accordingly.
- Empty decrypted content:
  - Activation logic checks for empty decrypted strings and fails fast with a descriptive message.

Operational tips:
- Always verify the caller’s GUID matches the one used during encryption.
- If activation fails due to decryption, inspect logs for warnings indicating invalid data or wrong key.
- Use preview_saved to validate stored code integrity before activation.

**Section sources**
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [BeingCodeFileManager.cs:31-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L115)
- [DynamicCompileTool.cs:210-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L210-L321)

## Conclusion
The CodeEncryption system provides robust protection for silicon being source code at rest using AES-256-CBC with PBKDF2-derived keys tied to each being’s GUID. The design emphasizes deterministic key derivation from identity, randomized salts and IVs, strict output formatting, and resilient error handling. Integration with BeingCodeFileManager and IStorage ensures consistent, auditable persistence, while DynamicCompileTool ties together compilation, encryption, storage, and runtime replacement in a safe workflow.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Considerations for Protecting Silicon Being Source Code
- Defense-in-depth:
  - Compile-time reference control prevents dangerous APIs from being used.
  - Runtime static analysis scans for dangerous patterns.
  - Encrypted storage protects code at rest.
- Key management:
  - Keys are derived from the being’s GUID; losing or changing the GUID breaks decryption.
  - Do not hardcode secrets; rely on identity-bound derivation.
- Atomic replacement:
  - New code is compiled in-memory first; only after success is it persisted and activated.
- Auditability:
  - All permission decisions and relevant operations are logged for audit.

**Section sources**
- [security.md:224-265](file://docs/en/security.md#L224-L265)