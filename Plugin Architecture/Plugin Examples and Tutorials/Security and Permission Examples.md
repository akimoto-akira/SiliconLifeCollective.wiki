# Security and Permission Examples

<cite>
**Referenced Files in This Document**
- [04-SafeSystemIO/Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [06-TrustedDependency/Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [07-ForbiddenFileIO/Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork/Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess/Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [10-ForbiddenReflection/Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [11-ForbiddenPInvoke/Plugin.cs](file://PluginDemo/11-ForbiddenPInvoke/Plugin.cs)
- [12-ForbiddenStringBypass/Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)
- [13-CapabilityNetwork/Plugin.cs](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)
- [14-CapabilityFileIO/Plugin.cs](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)
- [15-CapabilityProcess/Plugin.cs](file://PluginDemo/15-CapabilityProcess/Plugin.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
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
This tutorial explains the security-focused plugin examples across the repository, focusing on the permission model and progressive examples:
- Safe operations: 04-SafeSystemIO (safe file operations), 06-TrustedDependency (secure dependency handling).
- Forbidden operations: 07-12 (file IO restrictions, network access limitations, process execution blocks, reflection security, P/Invoke restrictions, string bypass prevention).
- Capability-based permissions: 13-15 (network, file IO, process capabilities).

You will learn what security boundaries exist, why certain operations are restricted, how to work within these constraints, and how to implement secure plugins with an audit trail.

## Project Structure
The security examples are organized as individual plugin projects under PluginDemo. Each example demonstrates either a safe pattern or a forbidden anti-pattern, often paired with a capability-based counterpart that shows how to request elevated permissions when necessary.

```mermaid
graph TB
subgraph "Safe Patterns"
A["04-SafeSystemIO<br/>In-memory I/O"]
B["06-TrustedDependency<br/>Trusted assemblies"]
end
subgraph "Forbidden Anti-Patterns"
C["07-ForbiddenFileIO"]
D["08-ForbiddenNetwork"]
E["09-ForbiddenProcess"]
F["10-ForbiddenReflection"]
G["11-ForbiddenPInvoke"]
H["12-ForbiddenStringBypass"]
end
subgraph "Capability-Based Permissions"
I["13-CapabilityNetwork"]
J["14-CapabilityFileIO"]
K["15-CapabilityProcess"]
end
A --> C
B --> F
C --> J
D --> I
E --> K
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Core Components
- Safe System.IO: Demonstrates using only in-memory types allowed by default (e.g., MemoryStream, BinaryReader/Writer, GZipStream). These do not touch the filesystem and require no special permissions.
- Trusted Dependencies: Shows how trusted assemblies (e.g., Newtonsoft.Json) can be used without triggering scanner violations due to explicit whitelisting and transitive exemptions.
- Forbidden Categories: File IO, Network, Process, Reflection, P/Invoke, and String Bypass patterns demonstrate what is blocked and why.
- Capabilities: Declaring [PluginCapability(...)] relaxes specific scan rules for declared categories while keeping undeclarable capabilities (like P/Invoke) always blocked.

Key runtime components supporting permissions and auditing:
- PermissionType: Enumerates permission categories such as NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.
- GlobalACL: Prefix-matching ACL rules with persistence and logging; first match wins.

**Section sources**
- [04-SafeSystemIO/Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [06-TrustedDependency/Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

## Architecture Overview
The plugin loader enforces a multi-layer security model:
- TypeRef scanning: Detects direct references to forbidden types.
- MemberRef scanning: Detects calls to forbidden methods (e.g., dynamic type resolution).
- Unsafe marker scanning: Detects P/Invoke and unsafe code markers.
- #US heap scanning: Detects forbidden strings even if obfuscated via concatenation or interpolation.
- Capability declarations: Relax specific scan rules for declared capabilities.
- Runtime enforcement: Executors and factories mediate access (e.g., NetworkExecutor, CommandLineExecutor, PermissionedStreamFactory).

```mermaid
sequenceDiagram
participant Dev as "Plugin Developer"
participant Loader as "PluginLoader"
participant Scanner as "Security Scanner"
participant Runtime as "Executors/Factories"
participant Audit as "Audit Logger"
Dev->>Loader : Build plugin assembly
Loader->>Scanner : Scan TypeRef / MemberRef / Unsafe / #US
alt Violations found
Scanner-->>Loader : Reject plugin with details
Loader-->>Dev : Load failure
else No violations
Loader->>Runtime : Initialize plugin
Runtime->>Audit : Log capability usage and actions
Runtime-->>Dev : Plugin runs safely
end
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### 04-SafeSystemIO: Safe File Operations
- What it shows: Using only in-memory stream types that are explicitly allowed without permission checks.
- Why it matters: Avoids filesystem access entirely, eliminating sandbox boundary risks.
- How to work within constraints: Prefer MemoryStream, BinaryReader/Writer, and compression streams for data processing. For persistent storage, use SpeedyPack or PermissionedStreamFactory.

Practical guidance:
- Keep all I/O in memory during transformations.
- Persist structured data via SpeedyPack.
- Use PermissionedStreamFactory for audited file access when necessary.

**Section sources**
- [04-SafeSystemIO/Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)

### 06-TrustedDependency: Secure Dependency Handling
- What it shows: Using Newtonsoft.Json freely because it is listed as a trusted assembly. The scanner skips its dependencies and exempts transitive references in the plugin.
- Why it matters: Allows powerful libraries that rely on reflection without compromising security.
- How to work within constraints: Ensure third-party libraries are added to the trusted list. Avoid introducing untrusted dependencies.

Practical guidance:
- Only add vetted libraries to the trusted assembly list.
- Keep plugin code free of direct reflection on sensitive types.
- Prefer strongly-typed serialization where possible.

**Section sources**
- [06-TrustedDependency/Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)

### 07-ForbiddenFileIO: File IO Restrictions
- What it shows: Direct file system operations (File, FileStream, Directory, StreamReader(string)) are banned.
- Why it matters: Prevents unauthorized reads/writes, directory traversal, and bypassing audit trails.
- Correct approach: Use PermissionedStreamFactory for audited access or SpeedyPack for structured storage.

Practical guidance:
- Replace File.ReadAllText/WriteAllText with PermissionedStreamFactory + StreamReader/StreamWriter.
- Replace Directory.GetFiles with SpeedyPack enumeration.
- Always prefer audited paths and workspace-scoped resources.

**Section sources**
- [07-ForbiddenFileIO/Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)

### 08-ForbiddenNetwork: Network Access Limitations
- What it shows: Direct network types (HttpClient, TcpClient, UdpClient, Socket, SmtpClient, WebClient, ClientWebSocket, Dns) are banned.
- Why it matters: Prevents exfiltration, DNS rebinding, and bypassing ACLs.
- Correct approach: Use NetworkExecutor for HTTP/HTTPS endpoints; declare Capability.Network for broader access when justified.

Practical guidance:
- Route all network calls through NetworkExecutor.
- Declare Capability.Network with a clear reason when you need raw sockets or other protocols.
- Respect timeouts, circuit breakers, and audit logs provided by executors.

**Section sources**
- [08-ForbiddenNetwork/Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)

### 09-ForbiddenProcess: Process Execution Blocks
- What it shows: Process.Start, ProcessStartInfo, output redirection, and killing processes are banned.
- Why it matters: Prevents arbitrary command execution, malware launch, and resource abuse.
- Correct approach: Use CommandLineExecutor for safe, audited command execution with injection protection and timeouts.

Practical guidance:
- Use CommandLineExecutor for simple commands.
- If advanced control is required, consider Capability.Process and justify the need.
- Never attempt to bypass via reflection or native interop.

**Section sources**
- [09-ForbiddenProcess/Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)

### 10-ForbiddenReflection: Reflection Security
- What it shows: Dynamic type resolution (Type.GetType), arbitrary instantiation (Activator.CreateInstance), and dynamic loading (Assembly.Load/LoadFile/LoadFrom) are banned.
- Why it matters: Prevents bypassing static scans and accessing forbidden types at runtime.
- Correct approach: Use ITypeRegistry.FindType and IObjectFactory.CreateInstance for controlled discovery and creation.

Practical guidance:
- Register types in OnLoad and discover them via registry.
- Use typeof(X).Assembly for compile-time known types (safe).
- Avoid any string-based type resolution.

**Section sources**
- [10-ForbiddenReflection/Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)

### 11-ForbiddenPInvoke: P/Invoke Restrictions
- What it shows: DllImport, Marshal, NativeMemory, GCHandle, unsafe blocks, and NativeLibrary are hard-prohibited.
- Why it matters: Native interop bypasses managed safety and cannot be audited or sandboxed.
- Correct approach: There is no safe wrapper. If native code is essential, include it as a TrustedAssembly after manual audit.

Practical guidance:
- Do not attempt to call native functions from plugins.
- If your solution requires native code, build it as a trusted component outside the plugin boundary.

**Section sources**
- [11-ForbiddenPInvoke/Plugin.cs](file://PluginDemo/11-ForbiddenPInvoke/Plugin.cs)

### 12-ForbiddenStringBypass: String Bypass Prevention
- What it shows: Obfuscation attempts (concatenation, interpolation, const fields, partial fragments) are caught by #US heap scanning.
- Why it matters: Ensures forbidden strings cannot hide in metadata to enable runtime bypass.
- Correct approach: Avoid any forbidden prefixes in string constants; rephrase log messages to avoid false positives.

Practical guidance:
- Keep log messages free of forbidden namespace prefixes.
- Rely on the complete defense chain: TypeRef, MemberRef, Unsafe markers, and #US scanning.

**Section sources**
- [12-ForbiddenStringBypass/Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)

### Capability-Based Permissions: 13-15

#### 13-CapabilityNetwork: Network Capability
- What it shows: Declaring [PluginCapability(Capability.Network)] exempts System.Net namespaces from bans and ILString checks.
- Why it matters: Provides a controlled way to access network APIs with documented reasons and audit entries.
- Still forbidden: P/Invoke, unsafe, IL emission, AssemblyLoadContext, Registry remain blocked.

Practical guidance:
- Declare Capability.Network with a precise Reason.
- Prefer NetworkExecutor unless you truly need lower-level APIs.

**Section sources**
- [13-CapabilityNetwork/Plugin.cs](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)

#### 14-CapabilityFileIO: File IO Capability
- What it shows: Declaring [PluginCapability(Capability.FileIO)] exempts System.IO from bans and ILString checks.
- Why it matters: Enables direct file access when necessary, but still recommends PermissionedStreamFactory and SpeedyPack.
- Still forbidden: Same undeclarable capabilities as above.

Practical guidance:
- Prefer SpeedyPack or PermissionedStreamFactory first.
- Use Capability.FileIO only when those alternatives are insufficient.

**Section sources**
- [14-CapabilityFileIO/Plugin.cs](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)

#### 15-CapabilityProcess: Process Capability
- What it shows: Declaring [PluginCapability(Capability.Process)] exempts Process-related types under System.Diagnostics.
- Why it matters: Allows fine-grained process control when CommandLineExecutor is too restrictive.
- Still forbidden: Same undeclarable capabilities as above.

Practical guidance:
- Start with CommandLineExecutor for simplicity and safety.
- Escalate to Capability.Process only when advanced control is required.

**Section sources**
- [15-CapabilityProcess/Plugin.cs](file://PluginDemo/15-CapabilityProcess/Plugin.cs)

### Conceptual Overview
```mermaid
flowchart TD
Start(["Plugin Load"]) --> Scan["Multi-Layer Scan<br/>TypeRef / MemberRef / Unsafe / #US"]
Scan --> Violations{"Violations Found?"}
Violations --> |Yes| Reject["Reject Plugin<br/>Report Details"]
Violations --> |No| Init["Initialize Plugin"]
Init --> Actions{"Runtime Actions"}
Actions --> |I/O| StreamFactory["PermissionedStreamFactory / SpeedyPack"]
Actions --> |Network| NetExec["NetworkExecutor"]
Actions --> |Process| CmdExec["CommandLineExecutor"]
StreamFactory --> Audit["Audit Logging"]
NetExec --> Audit
CmdExec --> Audit
Audit --> End(["Run Safely"])
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
The examples illustrate clear separation between safe defaults and escalated permissions:
- Safe defaults: In-memory I/O, trusted assemblies, executors/factories.
- Escalated permissions: Capability declarations relax specific scan rules.
- Hard prohibitions: P/Invoke and unsafe code are never allowed.

```mermaid
graph LR
Safe["Safe Defaults"] --> Allowed["Allowed Types<br/>MemoryStream, BinaryReader/Writer, GZipStream"]
Trusted["Trusted Assemblies"] --> Exempt["Exempted Scans<br/>Newtonsoft.Json"]
Forbidden["Forbidden Patterns"] --> Blocked["Blocked by Scanner"]
Capabilities["Capabilities"] --> Relaxed["Relaxed Rules<br/>Network/FileIO/Process"]
Hard["Hard Prohibitions"] --> Unconditional["Always Blocked<br/>P/Invoke, Unsafe"]
```

[No sources needed since this diagram shows conceptual relationships, not actual code structure]

## Performance Considerations
- Prefer in-memory operations (04-SafeSystemIO) to minimize overhead and avoid disk I/O.
- Use SpeedyPack for structured data to benefit from caching and transactional semantics.
- NetworkExecutor provides timeouts and circuit breaking to prevent resource exhaustion.
- CommandLineExecutor enforces timeouts and prevents runaway processes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Plugin rejected due to TypeRef/MemberRef/#US violations: Review forbidden patterns in 07-12 and refactor to use safe APIs or declare appropriate capabilities.
- False positives in log messages containing forbidden prefixes: Rephrase logs to avoid matching forbidden prefixes (see 12-ForbiddenStringBypass).
- Need for network/file/process access: Add [PluginCapability(...)] with a clear Reason and ensure compliance with organizational policies.
- Auditing and visibility: Confirm that executors and factories are used so actions are logged and traceable.

**Section sources**
- [07-ForbiddenFileIO/Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork/Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess/Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [10-ForbiddenReflection/Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [11-ForbiddenPInvoke/Plugin.cs](file://PluginDemo/11-ForbiddenPInvoke/Plugin.cs)
- [12-ForbiddenStringBypass/Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)
- [13-CapabilityNetwork/Plugin.cs](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)
- [14-CapabilityFileIO/Plugin.cs](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)
- [15-CapabilityProcess/Plugin.cs](file://PluginDemo/15-CapabilityProcess/Plugin.cs)

## Conclusion
By following the progressive examples:
- Start with safe defaults (in-memory I/O, trusted dependencies).
- Avoid forbidden patterns and understand their risks.
- Use executors and factories for auditable operations.
- Declare capabilities only when necessary and document reasons.
- Accept that P/Invoke and unsafe code are permanently out of scope for plugins.

This approach ensures robust security boundaries, clear audit trails, and maintainable plugin ecosystems.