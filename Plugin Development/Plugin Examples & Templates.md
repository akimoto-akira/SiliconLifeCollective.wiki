# Plugin Examples & Templates

<cite>
**Referenced Files in This Document**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [README.md](file://PluginDemo/04-SafeSystemIO/README.md)
- [Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [README.md](file://PluginDemo/05-WorkflowPlugin/README.md)
- [Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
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
This document presents practical plugin examples and reusable templates for building secure, maintainable plugins in the SiliconLife ecosystem. It covers 11 focused demos progressing from minimal scaffolding to advanced scenarios involving workflow integration and forbidden-operation demonstrations. Each example explains purpose, implementation approach, and security considerations. You will also find template code for common patterns (tool registration, object creation, and security-aware operations), step-by-step tutorials, testing strategies, deployment procedures, and debugging tips.

## Project Structure
The PluginDemo folder contains 11 self-contained examples, each with a small C# plugin class and a localized README that documents the concept, API surface, and security notes.

```mermaid
graph TB
subgraph "PluginDemo"
M["01-MinimalPlugin"]
TR["02-TypeRegistryUsage"]
OF["03-ObjectFactoryUsage"]
SI["04-SafeSystemIO"]
WF["05-WorkflowPlugin"]
TD["06-TrustedDependency"]
FI["07-ForbiddenFileIO"]
NW["08-ForbiddenNetwork"]
PR["09-ForbiddenProcess"]
RF["10-ForbiddenReflection"]
end
```

**Diagram sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)

**Section sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)

## Core Components
- IPlugin lifecycle: Every plugin must implement Id, Version, GetName, GetDescription, GetAuthor, and the four lifecycle hooks (OnLoad, OnStart, OnStop, OnUnload). See [IPlugin:9-22](file://PluginDemo/01-MinimalPlugin/README.md#L9-L22).
- Type discovery and instantiation: Use ITypeRegistry to register and discover types; use IObjectFactory to create instances via registered factories. See [ITypeRegistry:9-19](file://PluginDemo/02-TypeRegistryUsage/README.md#L9-L19) and [IObjectFactory:9-20](file://PluginDemo/03-ObjectFactoryUsage/README.md#L9-L20).
- Safe I/O: Use whitelist System.IO types (e.g., MemoryStream, BinaryReader/Writer, GZipStream) for in-memory operations; use PermissionedStreamFactory for file access. See [SystemIOAllowedTypes:5-17](file://PluginDemo/04-SafeSystemIO/README.md#L5-L17).
- Workflow integration: Implement IWorkflowPlugin to register templates and inject transitions into existing workflows. See [IWorkflowPlugin:9-16](file://PluginDemo/05-WorkflowPlugin/README.md#L9-L16).
- Trusted dependencies: Certain assemblies (e.g., Newtonsoft.Json) are whitelisted and exempt from deep scanning; use them for serialization/deserialization. See [TrustedDependency:20-34](file://PluginDemo/06-TrustedDependency/Plugin.cs#L20-L34).
- Forbidden operations: Demonstrations of banned APIs (file I/O, network, process, reflection) and correct alternatives. See [ForbiddenFileIO:21-41](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L21-L41), [ForbiddenNetwork:25-48](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L25-L48), [ForbiddenProcess:20-45](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L20-L45), and [ForbiddenReflection:20-47](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L20-L47).

**Section sources**
- [README.md:9-22](file://PluginDemo/01-MinimalPlugin/README.md#L9-L22)
- [README.md:9-19](file://PluginDemo/02-TypeRegistryUsage/README.md#L9-L19)
- [README.md:9-20](file://PluginDemo/03-ObjectFactoryUsage/README.md#L9-L20)
- [README.md:5-17](file://PluginDemo/04-SafeSystemIO/README.md#L5-L17)
- [README.md:9-16](file://PluginDemo/05-WorkflowPlugin/README.md#L9-L16)
- [Plugin.cs:20-34](file://PluginDemo/06-TrustedDependency/Plugin.cs#L20-L34)
- [Plugin.cs:21-41](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L21-L41)
- [Plugin.cs:25-48](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L25-L48)
- [Plugin.cs:20-45](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L20-L45)
- [Plugin.cs:20-47](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L20-L47)

## Architecture Overview
The plugin system separates concerns across discovery, instantiation, I/O, networking, process execution, reflection, and workflow orchestration. Security scanners enforce namespace-level and member-level restrictions, while controlled APIs provide safe alternatives.

```mermaid
graph TB
Host["Host Runtime"]
SL["ServiceLocator"]
TR["ITypeRegistry"]
OF["IObjectFactory"]
PSF["PermissionedStreamFactory"]
NE["NetworkExecutor"]
CE["CommandLineExecutor"]
Host --> SL
SL --> TR
SL --> OF
SL --> PSF
SL --> NE
SL --> CE
```

**Diagram sources**
- [Plugin.cs:69-80](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L80)
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)
- [Plugin.cs:41-50](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L41-L50)
- [Plugin.cs:258-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L258-L299)
- [Plugin.cs:187-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L187-L221)

## Detailed Component Analysis

### Minimal Plugin
Purpose: Provide the smallest viable IPlugin implementation to learn lifecycle hooks and localization helpers.
Implementation approach:
- Hardcode Id, Version, and localized strings via GetName/GetDescription/GetAuthor.
- Implement OnLoad/OnStart/OnStop/OnUnload with empty bodies to observe call order.
Security considerations:
- Even minimal plugins are scanned for forbidden namespaces; keep properties static and avoid runtime reflection.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "MinimalPlugin"
Host->>Plugin : "OnLoad()"
Host->>Plugin : "OnStart()"
Host->>Plugin : "OnStop()"
Host->>Plugin : "OnUnload()"
```

**Diagram sources**
- [Plugin.cs:40-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L40-L68)
- [README.md:34-48](file://PluginDemo/01-MinimalPlugin/README.md#L34-L48)

**Section sources**
- [Plugin.cs:18-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L18-L68)
- [README.md:34-56](file://PluginDemo/01-MinimalPlugin/README.md#L34-L56)

### Type Registry Usage
Purpose: Demonstrate registering and discovering custom types via ITypeRegistry.
Implementation approach:
- Define an abstract base class and several subtypes.
- In OnLoad, obtain ITypeRegistry from ServiceLocator and register types (or use RegisterFromAssembly).
- In OnStart, query subtypes with FindSubtypesOf and iterate results.
Security considerations:
- Only types explicitly registered during OnLoad are discoverable; avoid AppDomain scanning.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "TypeRegistryUsagePlugin"
participant TR as "ITypeRegistry"
Host->>Plugin : "OnLoad()"
Plugin->>TR : "RegisterType/RegisterFromAssembly"
Host->>Plugin : "OnStart()"
Plugin->>TR : "FindSubtypesOf(baseType)"
TR-->>Plugin : "IEnumerable<Type>"
```

**Diagram sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [README.md:32-50](file://PluginDemo/02-TypeRegistryUsage/README.md#L32-L50)

**Section sources**
- [Plugin.cs:18-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L18-L107)
- [README.md:32-80](file://PluginDemo/02-TypeRegistryUsage/README.md#L32-L80)

### Object Factory Usage
Purpose: Demonstrate registering factories and creating instances via IObjectFactory.
Implementation approach:
- Obtain IObjectFactory from ServiceLocator in OnLoad.
- Register factories using RegisterAutoFactory (analyzes constructors) or custom RegisterFactory delegates.
- In OnStart, create instances using CreateInstance (non-generic and generic).
Security considerations:
- Prevent arbitrary instantiation; only registered factories can produce instances.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "ObjectFactoryUsagePlugin"
participant OF as "IObjectFactory"
Host->>Plugin : "OnLoad()"
Plugin->>OF : "RegisterAutoFactory(type)"
Host->>Plugin : "OnStart()"
Plugin->>OF : "CreateInstance(type)/CreateInstance<T>(args)"
OF-->>Plugin : "object?/T?"
```

**Diagram sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [README.md:68-83](file://PluginDemo/03-ObjectFactoryUsage/README.md#L68-L83)

**Section sources**
- [Plugin.cs:18-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L18-L111)
- [README.md:34-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L34-L98)

### Safe System.IO
Purpose: Show allowed in-memory System.IO operations and explain why FileStream requires PermissionedStreamFactory.
Implementation approach:
- Use MemoryStream, BinaryReader/Writer, GZipStream for in-memory pipelines.
- Demonstrate compression/decompression and binary serialization/deserialization.
Security considerations:
- Direct file I/O is blocked; use PermissionedStreamFactory for audited access.

```mermaid
flowchart TD
Start(["OnStart"]) --> Mem["MemoryStream demo"]
Mem --> Comp["Compression pipeline"]
Comp --> Bin["BinaryReader/Writer"]
Bin --> Stop(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:45-108](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L45-L108)
- [README.md:46-65](file://PluginDemo/04-SafeSystemIO/README.md#L46-L65)

**Section sources**
- [Plugin.cs:21-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L21-L118)
- [README.md:32-78](file://PluginDemo/04-SafeSystemIO/README.md#L32-L78)

### Workflow Plugin
Purpose: Implement IWorkflowPlugin to define custom workflows and inject transitions into existing ones.
Implementation approach:
- Implement both IPlugin and IWorkflowPlugin in one class.
- RegisterTemplates returns a list of WorkflowTemplate with states, roles, and transitions.
- InjectTransitions extends existing templates (e.g., adding FastTrack to CodeReview).
Security considerations:
- PluginId must match IPlugin.Id; transitions are evaluated by WorkflowEngine.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "WorkflowPluginDemo"
participant Engine as "WorkflowEngine"
Host->>Plugin : "OnLoad()"
Host->>Plugin : "RegisterTemplates()"
Plugin-->>Host : "List<WorkflowTemplate>"
Host->>Engine : "RegisterTemplate(template)"
loop For each template
Host->>Plugin : "InjectTransitions(template)"
Plugin-->>Engine : "Add transitions"
end
Host->>Plugin : "OnStart()"
```

**Diagram sources**
- [Plugin.cs:51-76](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L51-L76)
- [Plugin.cs:91-204](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L91-L204)
- [Plugin.cs:215-247](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L215-L247)
- [README.md:94-116](file://PluginDemo/05-WorkflowPlugin/README.md#L94-L116)

**Section sources**
- [Plugin.cs:21-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L21-L249)
- [README.md:24-131](file://PluginDemo/05-WorkflowPlugin/README.md#L24-L131)

### Trusted Dependency
Purpose: Demonstrate using a trusted assembly (e.g., Newtonsoft.Json) that is exempt from deep scanning.
Implementation approach:
- Use JsonConvert, JObject/JArray/JToken for serialization/deserialization and dynamic JSON manipulation.
- Trust is granted because the assembly is whitelisted; internal reflection is allowed.
Security considerations:
- Only trusted assemblies are exempt; verify the TrustedAssemblies list.

```mermaid
flowchart TD
Start(["OnStart"]) --> Ser["Serialize object"]
Ser --> Deser["Deserialize JSON"]
Deser --> Dyn["Dynamic JSON manipulation"]
Dyn --> End(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:50-123](file://PluginDemo/06-TrustedDependency/Plugin.cs#L50-L123)

**Section sources**
- [Plugin.cs:20-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L20-L144)

### Forbidden File I/O
Purpose: Demonstrate file I/O operations that are banned and show correct alternatives.
Implementation approach:
- Document violations (File.ReadAllText, FileStream, Directory.GetFiles, StreamReader with direct path).
- Provide correct alternatives using PermissionedStreamFactory and SpeedyPack.
Security considerations:
- Direct file I/O bypasses permission checks; use audited APIs.

```mermaid
flowchart TD
Start(["OnStart"]) --> V1["File.ReadAllText"]
V1 --> V2["File.WriteAllText"]
V2 --> V3["Direct FileStream"]
V3 --> V4["Directory.GetFiles"]
V4 --> V5["StreamReader with direct path"]
V5 --> Alt["Correct: PermissionedStreamFactory / SpeedyPack"]
Alt --> End(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:56-189](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L56-L189)

**Section sources**
- [Plugin.cs:21-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L21-L200)

### Forbidden Network
Purpose: Demonstrate network operations that are banned and show correct alternatives.
Implementation approach:
- Document violations (HttpClient, HttpWebRequest, TcpClient, UdpClient, Socket, Dns, SmtpClient, WebClient, ClientWebSocket).
- Provide correct alternative using NetworkExecutor with permission checks and audit logging.
Security considerations:
- Unaudited network access is blocked; use NetworkExecutor for all outbound requests.

```mermaid
flowchart TD
Start(["OnStart"]) --> N1["HttpClient"]
N1 --> N2["HttpWebRequest"]
N2 --> N3["TcpClient/UdpClient/Socket"]
N3 --> N4["Dns/SmtpClient/WebClient"]
N4 --> N5["ClientWebSocket"]
N5 --> Alt["Correct: NetworkExecutor.Execute(...)"]
Alt --> End(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:64-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L64-L299)

**Section sources**
- [Plugin.cs:25-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L25-L309)

### Forbidden Process
Purpose: Demonstrate process operations that are banned and show correct alternatives.
Implementation approach:
- Document violations (Process.Start, ProcessStartInfo, Process.Kill, output redirection).
- Provide correct alternative using CommandLineExecutor for safe, audited command execution.
Security considerations:
- Arbitrary command execution is blocked; use CommandLineExecutor with injection protections.

```mermaid
flowchart TD
Start(["OnStart"]) --> P1["Process.Start"]
P1 --> P2["ProcessStartInfo"]
P2 --> P3["Process with args"]
P3 --> P4["Output redirection"]
P4 --> P5["Process.Kill"]
P5 --> Alt["Correct: CommandLineExecutor.Execute(...)"]
Alt --> End(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:61-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L61-L221)

**Section sources**
- [Plugin.cs:20-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L20-L232)

### Forbidden Reflection
Purpose: Demonstrate reflection operations that are banned and show correct alternatives.
Implementation approach:
- Document violations (Type.GetType, Activator.CreateInstance, Assembly.Load/LoadFile/LoadFrom, Assembly.GetType).
- Show safe patterns (typeof(X).Assembly, typeof(X).GetMembers, generic constraints) and correct approach using ITypeRegistry + IObjectFactory.
Security considerations:
- String-based reflection can bypass scanning; use controlled discovery and instantiation.

```mermaid
flowchart TD
Start(["OnStart"]) --> R1["Type.GetType"]
R1 --> R2["Activator.CreateInstance"]
R2 --> R3["Assembly.Load/LoadFile/LoadFrom"]
R3 --> R4["Assembly.GetType"]
R4 --> Safe["Safe patterns (compile-time known types)"]
Safe --> Alt["Correct: ITypeRegistry + IObjectFactory"]
Alt --> End(["OnStop"])
```

**Diagram sources**
- [Plugin.cs:64-263](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L64-L263)

**Section sources**
- [Plugin.cs:20-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L20-L274)

## Dependency Analysis
- Discovery and instantiation: Plugins depend on ServiceLocator to obtain ITypeRegistry and IObjectFactory during OnLoad.
- I/O and networking: Plugins depend on PermissionedStreamFactory and NetworkExecutor respectively for audited access.
- Process and reflection: Plugins must avoid Process and reflection APIs; use CommandLineExecutor and controlled discovery instead.
- Workflow: Plugins depend on WorkflowEngine to register templates and apply injected transitions.

```mermaid
graph LR
Plugin["Plugin (IPlugin)"] --> TR["ITypeRegistry"]
Plugin --> OF["IObjectFactory"]
Plugin --> PSF["PermissionedStreamFactory"]
Plugin --> NE["NetworkExecutor"]
Plugin --> CE["CommandLineExecutor"]
Plugin --> WF["IWorkflowPlugin"]
```

**Diagram sources**
- [Plugin.cs:69-80](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L80)
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)
- [Plugin.cs:41-50](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L41-L50)
- [Plugin.cs:258-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L258-L299)
- [Plugin.cs:187-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L187-L221)
- [Plugin.cs:78-84](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L78-L84)

**Section sources**
- [Plugin.cs:69-105](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L105)
- [Plugin.cs:71-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L110)
- [Plugin.cs:41-116](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L41-L116)
- [Plugin.cs:78-247](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L78-L247)
- [Plugin.cs:258-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L258-L309)
- [Plugin.cs:187-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L187-L232)
- [Plugin.cs:20-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L20-L274)

## Performance Considerations
- Prefer in-memory System.IO operations (whitelist types) for lightweight transformations; avoid unnecessary disk I/O.
- Use IObjectFactory.RegisterAutoFactory to minimize reflection overhead at runtime.
- Limit heavy network operations; leverage caching and batching via NetworkExecutor.
- Keep workflow templates concise; avoid excessive transitions and conditions.
- Avoid repeated type discovery; cache results from ITypeRegistry where appropriate.

## Troubleshooting Guide
Common pitfalls:
- Forgetting to register types/factories during OnLoad leads to null results at runtime.
- Attempting direct file/network/process/reflection operations causes PluginLoader rejection.
- Mismatched PluginId in IWorkflowPlugin prevents template registration.

Debugging techniques:
- Add verbose logging in OnLoad/OnStart/OnStop to confirm call order and state.
- Validate ITypeRegistry and IObjectFactory availability via ServiceLocator.
- Replace direct I/O with PermissionedStreamFactory and verify path permissions.
- Replace direct network calls with NetworkExecutor and inspect request parameters.
- Replace Process calls with CommandLineExecutor and sanitize inputs.
- Replace reflection with ITypeRegistry + IObjectFactory; confirm types are registered.

**Section sources**
- [Plugin.cs:35-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L35-L68)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [Plugin.cs:41-116](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L41-L116)
- [Plugin.cs:78-84](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L78-L84)
- [Plugin.cs:56-189](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L56-L189)
- [Plugin.cs:64-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L64-L299)
- [Plugin.cs:61-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L61-L221)
- [Plugin.cs:64-263](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L64-L263)

## Conclusion
These examples provide a clear learning path from minimal scaffolding to advanced integration patterns, while emphasizing security-first practices. Use ITypeRegistry and IObjectFactory for controlled discovery and instantiation, whitelist System.IO for in-memory operations, and rely on PermissionedStreamFactory, NetworkExecutor, and CommandLineExecutor for audited access. For workflow integration, implement IWorkflowPlugin to contribute and extend templates. When in doubt, prefer safe, audited APIs over direct operations.

## Appendices

### Template: Minimal Plugin Skeleton
- Implement IPlugin with Id, Version, GetName, GetDescription, GetAuthor.
- Implement lifecycle hooks with logging to observe call order.
- Keep properties static and avoid runtime reflection.

**Section sources**
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [README.md:34-56](file://PluginDemo/01-MinimalPlugin/README.md#L34-L56)

### Template: Tool Registration and Discovery
- In OnLoad: obtain ITypeRegistry from ServiceLocator and register types or use RegisterFromAssembly.
- In OnStart: query subtypes with FindSubtypesOf and iterate results.

**Section sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [README.md:32-50](file://PluginDemo/02-TypeRegistryUsage/README.md#L32-L50)

### Template: Object Factory Registration and Instance Creation
- In OnLoad: obtain IObjectFactory and register factories (RegisterAutoFactory or RegisterFactory).
- In OnStart: create instances using CreateInstance (non-generic and generic).

**Section sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [README.md:68-83](file://PluginDemo/03-ObjectFactoryUsage/README.md#L68-L83)

### Template: Safe File I/O Pipeline
- Use whitelist System.IO types (MemoryStream, BinaryReader/Writer, GZipStream) for in-memory operations.
- For actual file access, use PermissionedStreamFactory and SpeedyPack.

**Section sources**
- [Plugin.cs:41-108](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L41-L108)
- [README.md:32-65](file://PluginDemo/04-SafeSystemIO/README.md#L32-L65)

### Template: Workflow Plugin
- Implement both IPlugin and IWorkflowPlugin.
- In RegisterTemplates: define WorkflowTemplate with states, roles, and transitions.
- In InjectTransitions: extend existing templates with additional transitions.

**Section sources**
- [Plugin.cs:39-247](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L39-L247)
- [README.md:94-116](file://PluginDemo/05-WorkflowPlugin/README.md#L94-L116)

### Step-by-Step Tutorial: Creating a Plugin from Scratch
1. Create a new class implementing IPlugin.
2. Implement Id, Version, GetName, GetDescription, GetAuthor.
3. Implement OnLoad/OnStart/OnStop/OnUnload with logging.
4. Build and deploy to the host’s plugin directory.
5. Observe lifecycle logs to confirm loading and startup.

**Section sources**
- [README.md:34-48](file://PluginDemo/01-MinimalPlugin/README.md#L34-L48)

### Testing Strategies
- Unit tests for pure logic inside OnStart (mock ITypeRegistry/IObjectFactory where feasible).
- Integration tests verifying ServiceLocator availability and factory registration.
- Security tests ensuring forbidden APIs are not referenced (compile-time checks).
- Workflow tests validating template registration and transition injection.

### Deployment Procedures
- Package plugin binaries and dependencies.
- Place in the host’s plugin directory.
- Confirm logs show OnLoad → OnStart sequence.
- Validate that ITypeRegistry and IObjectFactory are accessible.

### Common Pitfalls and Fixes
- Forgetting OnLoad registration → Add ITypeRegistry/IObjectFactory setup in OnLoad.
- Direct file/network/process/reflection usage → Replace with audited APIs.
- Mismatched PluginId → Ensure IWorkflowPlugin.PluginId equals IPlugin.Id.