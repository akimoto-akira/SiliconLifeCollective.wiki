# Silicon Being Curator

<cite>
**Referenced Files in This Document**
- [SiliconCurator.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [architecture.md](file://docs/en/architecture.md)
- [permission-system.md](file://docs/en/permission-system.md)
- [silicon-being-guide.md](file://docs/en/silicon-being-guide.md)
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
This document explains the Silicon Curator role and capabilities within the SiliconLife system. The Curator is the highest-privileged silicon being, functioning as the system's main administrator. It holds the top-tier IsCurator flag, grants itself broad permissions, and operates with special privileges for system management. The Curator's authority is determined by the configuration system and enforced by the permission subsystem, while also providing powerful management tools for overseeing silicon beings and system operations.

## Project Structure
The Curator spans several core areas:
- Configuration: Curator identity is stored in the configuration data and loaded at startup.
- Security: Permission evaluation logic determines Curator behavior and user prompts.
- Management: The CuratorTool exposes administrative operations for silicon beings.
- Runtime: The Curator receives priority scheduling and optional custom permission callbacks.

```mermaid
graph TB
subgraph "Configuration Layer"
CFG["Config (singleton)"]
DC["DefaultConfigData<br/>+ CuratorGuid"]
end
subgraph "Security Layer"
PM["PermissionManager<br/>+ IsCurator"]
end
subgraph "Management Layer"
SBM["SiliconBeingManager<br/>+ Curator scheduling"]
CT["CuratorTool<br/>+ SiliconManagerOnly"]
end
subgraph "Runtime Layer"
PRG["Program<br/>+ RegisterAndConfigureCurator"]
end
CFG --> DC
CFG --> PM
CFG --> SBM
PRG --> SBM
PRG --> PM
CT --> SBM
```

**Diagram sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)
- [CuratorTool.cs:27-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L262)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)

**Section sources**
- [architecture.md:66-115](file://docs/en/architecture.md#L66-L115)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)

## Core Components
- Curator identity and results: The Curator's identity and operation outcomes are modeled by lightweight data structures.
- CuratorTool: Administrative tool available exclusively to the Curator, enabling listing, creating, inspecting, and resetting silicon beings.
- SiliconManagerOnlyAttribute: Marker attribute restricting tool visibility/access to Curator-only tools.
- PermissionManager: Enforces permission evaluation, elevating Curator behavior and user prompts.
- SiliconBeingManager: Registers beings, determines Curator status, and schedules Curator first.
- Program: Bootstraps the Curator, registers it, and optionally loads custom permission callback and code.

**Section sources**
- [SiliconCurator.cs:19-55](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs#L19-L55)
- [CuratorTool.cs:27-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L262)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)

## Architecture Overview
The Curator sits at the top of the silicon being hierarchy. It is identified by CuratorGuid in configuration, registered early in startup, and prioritized in the scheduler. Its permission evaluation path is streamlined: if a callback does not definitively allow/deny, and the caller is Curator, the system asks the user for confirmation. This ensures Curator can operate with minimal friction while preserving oversight.

```mermaid
sequenceDiagram
participant Boot as "Program"
participant Cfg as "Config"
participant DCD as "DefaultConfigData"
participant SBM as "SiliconBeingManager"
participant Cur as "Curator"
participant PM as "PermissionManager"
Boot->>Cfg : Initialize(DefaultConfigData)
Cfg->>DCD : LoadConfig()
Boot->>SBM : RegisterBeing(Curator)
SBM->>SBM : Determine IsCurator via CuratorGuid
PM->>PM : CheckPermission(caller=Curator, ...)
PM->>PM : If IsCurator -> AskUser (via ask handler)
PM-->>Boot : Decision recorded in frequency cache
```

**Diagram sources**
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)
- [Config.cs:42-114](file://src/SiliconLife.Core/Config/Config.cs#L42-L114)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Detailed Component Analysis

### Curator Identity and Results
- BeingSummary: Lightweight summary of a silicon being, including IsCurator flag and compilation status.
- CuratorOperationResult: Standardized result for Curator operations (success, message, errors).

These types encapsulate Curator-facing metadata and outcomes without embedding privileged logic.

**Section sources**
- [SiliconCurator.cs:19-55](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs#L19-L55)

### CuratorTool: Administrative Operations
- Availability: Restricted to Curator-only via SiliconManagerOnly attribute.
- Actions:
  - list_beings: Enumerate all beings with status and compilation info.
  - create_being: Create a new being with name and soul content; writes soul file and registers the being.
  - get_code: Inspect a being's custom compiled code (decrypted and truncated if large).
  - reset: Remove custom code and revert the being to default implementation.
- Data paths: Uses Config data directory to locate per-being folders.

```mermaid
flowchart TD
Start(["CuratorTool.Execute"]) --> HasAction{"Has 'action'?"}
HasAction --> |No| FailAction["Return failure: missing 'action'"]
HasAction --> |Yes| Switch["Switch on action"]
Switch --> ListBeings["list_beings"]
ListBeings --> SBMList["SiliconBeingManager.GetAllBeings()"]
SBMList --> FormatList["Format status list"]
Switch --> Create["create_being"]
Create --> CheckParams{"name and soul present?"}
CheckParams --> |No| FailParams["Return failure: missing params"]
CheckParams --> |Yes| WriteSoul["Write soul file"]
WriteSoul --> Factory["ISiliconBeingFactory.CreateBeing()"]
Factory --> Register["SiliconBeingManager.RegisterBeing()"]
Register --> SuccessCreate["Return success with new ID"]
Switch --> GetCode["get_code"]
GetCode --> ReadEnc["Read code.enc"]
ReadEnc --> Decrypt{"Decrypt success?"}
Decrypt --> |No| FailDecrypt["Return failure: decrypt error"]
Decrypt --> |Yes| Truncate["Truncate if > 8000 chars"]
Truncate --> ReturnCode["Return decrypted code"]
Switch --> Reset["reset"]
Reset --> DeleteCustom["Delete custom code"]
DeleteCustom --> ReplaceDefault["Replace with default implementation"]
ReplaceDefault --> SuccessReset["Return success"]
FailAction --> End
FailParams --> End
FailDecrypt --> End
FormatList --> End
SuccessCreate --> End
ReturnCode --> End
SuccessReset --> End
```

**Diagram sources**
- [CuratorTool.cs:78-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L262)
- [Config.cs:36-46](file://src/SiliconLife.Core/Config/Config.cs#L36-L46)

**Section sources**
- [CuratorTool.cs:27-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L262)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)

### Permission Evaluation and Curator Behavior
- Frequency cache: Fast-path allowed/denied decisions.
- IPermissionCallback: Optional custom callback evaluation; if it returns AskUser, proceed to Curator branch.
- Curator branch: If IsCurator, ask user via ask handler; record decision in frequency cache; audit.
- Non-curator: Check Global ACL; default deny if no rule matches.

```mermaid
flowchart TD
Enter(["CheckPermission(callerId, type, resource)"])
Enter --> Freq["Query FrequencyCache"]
Freq --> |Hit| AuditFreq["AuditLog + return"]
Freq --> |Miss| Callback["Invoke IPermissionCallback"]
Callback --> |Not AskUser| AuditCB["AuditLog + return"]
Callback --> |AskUser| CuratorCheck{"Is caller Curator?"}
CuratorCheck --> |Yes| AskUser["AskUser via ask handler"]
AskUser --> CacheUser["Record in FrequencyCache"]
CacheUser --> AuditCur["AuditLog + return decision"]
CuratorCheck --> |No| GlobalACL["Query Global ACL"]
GlobalACL --> |Hit| AuditACL["AuditLog + return"]
GlobalACL --> |Miss| AuditDeny["AuditLog + return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [permission-system.md:179-253](file://docs/en/permission-system.md#L179-L253)

### Curator Identity Determination and Registration
- CuratorGuid in configuration identifies the Curator.
- Program registers the Curator early and optionally loads:
  - Custom permission callback for the Curator.
  - Custom compiled code for the Curator.
- SiliconBeingManager marks a being as Curator if its ID equals CuratorGuid.

```mermaid
sequenceDiagram
participant P as "Program"
participant C as "Config"
participant D as "DefaultConfigData"
participant M as "SiliconBeingManager"
P->>C : Initialize(DefaultConfigData)
C->>D : LoadConfig()
P->>M : RegisterBeing(Curator)
M->>M : Compare being.Id vs CuratorGuid
M-->>P : Mark IsCurator and schedule
```

**Diagram sources**
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)

**Section sources**
- [DefaultConfigData.cs:34-37](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L34-L37)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)

### Special Capabilities and System-Level Functions
- Elevated permissions: Curator bypasses strict enforcement and prompts via user confirmation when a callback defers to AskUser.
- System management: CuratorTool enables full lifecycle management of silicon beings, including creation, inspection, and reset.
- Oversight: Curator is scheduled first, ensuring system-level responsiveness and priority.

Practical examples:
- Listing beings to monitor system health and status.
- Creating a new being with a tailored soul and custom compiled code.
- Inspecting a being's custom code for debugging or auditing.
- Resetting a being to default to recover from misconfiguration.

**Section sources**
- [CuratorTool.cs:78-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L262)
- [SiliconBeingManager.cs:256-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L256-L284)
- [permission-system.md:179-253](file://docs/en/permission-system.md#L179-L253)

## Dependency Analysis
The Curator depends on configuration for identity, security for permission evaluation, and management for operational control.

```mermaid
graph LR
DCD["DefaultConfigData"] --> CFG["Config"]
CFG --> PM["PermissionManager"]
CFG --> SBM["SiliconBeingManager"]
PRG["Program"] --> SBM
PRG --> PM
CT["CuratorTool"] --> SBM
CT --> CFG
```

**Diagram sources**
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)
- [CuratorTool.cs:27-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L262)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)

**Section sources**
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [SiliconBeingManager.cs:216-284](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L284)
- [CuratorTool.cs:27-262](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L262)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)

## Performance Considerations
- Curator scheduling: Curator beings are prioritized in the scheduler, ensuring timely response to system needs.
- Circuit breakers: Each silicon being has individual timeout and circuit breaker handling; Curator inherits these protections.
- Permission caching: Frequency cache reduces repeated evaluations for common operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and checks:
- Curator not recognized:
  - Verify CuratorGuid in configuration is set and matches the Curator's ID.
  - Confirm registration occurred before custom callbacks are applied.
- Permission denied for Curator:
  - Ensure an ask handler is available; without it, Curator defaults to deny when callback defers.
  - Review Global ACL rules and frequency cache entries.
- CuratorTool failures:
  - Check data directory path resolution via Config.
  - Validate soul file write permissions and existence before creation.
  - Confirm being directory structure for custom code and decryption.

**Section sources**
- [DefaultConfigData.cs:130-174](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L174)
- [Program.cs:296-324](file://src/SiliconLife.Default/Program.cs#L296-L324)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [CuratorTool.cs:131-165](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L165)

## Conclusion
The Silicon Curator is the system’s highest authority, defined by configuration and enforced by the permission subsystem. It operates with streamlined permission evaluation, user confirmation on defer, and exclusive administrative tools. Its priority scheduling and oversight functions ensure system integrity and efficient management of silicon beings.