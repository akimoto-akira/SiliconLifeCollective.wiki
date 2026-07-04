# Role-Based Access Control

<cite>
**Referenced Files in This Document**
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [LocalizationBase.cs](file://src/SiliconLife.Core/Localization/LocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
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
This document explains role-based access control within workflows, focusing on how roles are defined, validated, and enforced during workflow transitions. It covers the RoleDefinition structure (minimum/maximum staffing requirements, status text generation, and satisfaction checks), integration with project assignments, validation at instance creation and transition execution, assignment patterns, notification systems for missing roles, and how this system integrates with the broader permission framework.

## Project Structure
The role-based access control spans several core modules:
- Workflow definitions and runtime engine
- Project space and role assignments
- Transition rules that enforce required roles
- Localization for human-readable status messages
- Tools for assigning/removing/listing roles
- Permission subsystem for broader access control

```mermaid
graph TB
subgraph "Workflow"
WD["WorkflowTemplate"]
WT["Transition"]
WI["WorkflowInstance"]
WE["WorkflowEngine"]
RD["RoleDefinition"]
end
subgraph "Project"
PS["ProjectSpace"]
end
subgraph "Security"
PM["PermissionManager"]
PT["PermissionType"]
end
subgraph "Tools"
PTool["ProjectTool"]
end
subgraph "Localization"
LBase["LocalizationBase"]
LEn["EnUS"]
end
WE --> WD
WE --> WT
WE --> WI
WE --> PS
WE --> RD
WE --> LBase
WE --> LEn
WE --> PM
WE --> PT
PTool --> PS
PTool --> WE
LBase --> LEn
```

**Diagram sources**
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L75)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [ProjectSpace.cs:21-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L155)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

**Section sources**
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L75)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [ProjectSpace.cs:21-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L155)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

## Core Components
- RoleDefinition: Defines a role’s name, description, MinCount, MaxCount, and provides IsSatisfied, GetStaffingStatus, and GetStatusText to compute and display staffing status.
- Transition: Declares RequiredRoles; if present, the engine enforces them before allowing a transition.
- WorkflowTemplate: Holds RoleDefinitions and validates overall role pool via ValidateRoleAssignments.
- WorkflowEngine: Creates instances, validates role pools non-blockingly, and enforces RequiredRoles during transitions with throttled notifications.
- ProjectSpace: Stores RoleAssignments mapping role names to assigned being GUIDs.
- ProjectTool: Provides assign_role, remove_role, list_roles operations and shows role status using localization.
- LocalizationBase/EnUS: Supplies localized strings for role staffing statuses and blocked notifications.
- PermissionManager/PermissionType: Broader permission system used by beings; not directly invoked by role checks but part of the overall security model.

**Section sources**
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [Transition.cs:62-68](file://src/SiliconLife.Core/Workflow/Transition.cs#L62-L68)
- [WorkflowTemplate.cs:52-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L52-L103)
- [WorkflowEngine.cs:92-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L183)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)

## Architecture Overview
The role-based access control is declarative and enforced at two points:
- Instance creation: Non-blocking validation of the project’s role pool against template-defined roles.
- Transition execution: Blocking enforcement of RequiredRoles per transition, with throttled broadcast notifications when roles are missing.

```mermaid
sequenceDiagram
participant Curator as "Curator / Admin"
participant Tool as "ProjectTool"
participant PM as "IProjectManager"
participant PS as "ProjectSpace"
participant WE as "WorkflowEngine"
participant TPL as "WorkflowTemplate"
participant TR as "Transition"
participant CH as "ChatSystem"
Curator->>Tool : assign_role(project_id, role_name, being_id)
Tool->>PM : AssignBeing / AssignRole
PM-->>PS : Update RoleAssignments
Curator->>WE : CreateInstanceAsync(projectId, templateName, businessKey, createdBy)
WE->>TPL : GetTemplate(templateName)
WE->>WE : ValidateRolePoolForInstance(TPL, instance)
WE-->>Curator : Return instance (non-blocking)
Note over WE,TPL : Roles may be assigned later; warnings logged if unsatisfied
loop Tick
WE->>TR : Evaluate Condition()
alt RequiredRoles specified
WE->>WE : CheckRequiredRoles(instance, TPL, TR)
alt Roles satisfied
WE->>TR : Execute Action()
WE-->>WE : Persist instance + log
else Roles missing
WE->>CH : BroadcastRoleInsufficiency(...)
WE-->>WE : Block transition (throttled)
end
else No RequiredRoles
WE->>TR : Execute Action()
WE-->>WE : Persist instance + log
end
end
```

**Diagram sources**
- [ProjectTool.cs:412-475](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L475)
- [WorkflowEngine.cs:92-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L183)
- [WorkflowEngine.cs:260-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L260-L330)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [WorkflowTemplate.cs:77-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L77-L103)
- [Transition.cs:62-68](file://src/SiliconLife.Core/Workflow/Transition.cs#L62-L68)

## Detailed Component Analysis

### RoleDefinition: Staffing Requirements and Status Text
- Purpose: Encapsulates a role’s staffing policy and provides utilities to evaluate and describe its current state.
- Key fields:
  - RoleName: Unique identifier within a template.
  - Description: Human-readable responsibilities.
  - MinCount: Minimum number of beings required.
  - MaxCount: Maximum allowed (0 means unlimited).
- Methods:
  - IsSatisfied(assignedCount): Returns true if assignedCount is within [MinCount, MaxCount] (or >= MinCount when MaxCount is 0).
  - GetStaffingStatus(assignedCount): Enumerates Understaffed, Overstaffed, Full, or Sufficient.
  - GetStatusText(assignedCount): Produces localized detail text with fallback English formatting.

Complexity: All methods are O(1).

Error handling: Localization failures fall back to English templates.

**Section sources**
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

#### Class Diagram: RoleDefinition and Related Types
```mermaid
classDiagram
class RoleDefinition {
+string RoleName
+string Description
+int MinCount
+int MaxCount
+IsSatisfied(assignedCount) bool
+GetStaffingStatus(assignedCount) RoleStaffingStatus
+GetStatusText(assignedCount) string
}
class RoleStaffingStatus {
<<enumeration>>
+Understaffed
+Overstaffed
+Full
+Sufficient
}
class LocalizationBase {
+GetRoleStaffingStatusName(status) string
+GetRoleStaffingStatusText(status, minCount, maxCount, assignedCount) string
}
class EnUS {
}
RoleDefinition --> RoleStaffingStatus : "uses"
RoleDefinition --> LocalizationBase : "localizes"
LocalizationBase <|-- EnUS : "implements"
```

**Diagram sources**
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

### Transition: Declarative Role Constraints
- RequiredRoles: A list of role names that must be satisfied for the transition to proceed.
- Integration: The engine evaluates these constraints after the condition function returns true and before executing the action.

**Section sources**
- [Transition.cs:62-68](file://src/SiliconLife.Core/Workflow/Transition.cs#L62-L68)

### WorkflowTemplate: Aggregate Role Validation
- RoleDefinitions: Maps role names to their definitions.
- ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles): Checks all role definitions against provided assignments and reports unsatisfied roles with details.

Complexity: O(R) where R is the number of role definitions.

**Section sources**
- [WorkflowTemplate.cs:52-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L52-L103)

### WorkflowEngine: Instance Creation and Transition Enforcement
- CreateInstanceAsync:
  - Validates role pool non-blockingly.
  - Records metadata indicating whether validation was skipped, satisfied, or unsatisfied.
- TryTransitionAsync:
  - Evaluates transition conditions.
  - If RequiredRoles are set, calls CheckRequiredRoles.
  - Executes action only if all constraints pass.
- CheckRequiredRoles:
  - Reads project RoleAssignments via IProjectManager.
  - Compares counts against RoleDefinition.IsSatisfied.
  - Blocks transition and records metadata when roles are missing.
  - Throttles broadcast notifications to once per 24 hours per transition.
- BroadcastRoleInsufficiency:
  - Uses ChatSystem to send a localized message to the project’s broadcast channel.

Complexity: Per transition, O(K) where K is the number of RequiredRoles.

**Section sources**
- [WorkflowEngine.cs:92-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L183)
- [WorkflowEngine.cs:260-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L260-L330)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)

#### Flowchart: Role Satisfaction Check During Transition
```mermaid
flowchart TD
Start(["Transition Evaluation"]) --> Cond["Evaluate Transition.Condition()"]
Cond --> CondOk{"Condition met?"}
CondOk --> |No| EndNo["Skip transition"]
CondOk --> |Yes| HasRoles{"Has RequiredRoles?"}
HasRoles --> |No| ExecAction["Execute Action()"]
ExecAction --> Save["Persist instance + log"]
Save --> EndOk(["Allow transition"])
HasRoles --> |Yes| LoadProject["Load ProjectSpace via IProjectManager"]
LoadProject --> ForEachRole["For each RequiredRole"]
ForEachRole --> Count["Get assigned count from RoleAssignments"]
Count --> CheckDef{"RoleDefinition exists?"}
CheckDef --> |Yes| Sat["roleDef.IsSatisfied(count)"]
CheckDef --> |No| ZeroCheck{"assignedCount == 0?"}
ZeroCheck --> |Yes| MarkMissing["Mark role as missing"]
ZeroCheck --> |No| NextRole["Next role"]
Sat --> SatOk{"Satisfied?"}
SatOk --> |No| MarkMissing
SatOk --> |Yes| NextRole
MarkMissing --> NextRole
NextRole --> DoneCheck{"All roles checked?"}
DoneCheck --> |No| ForEachRole
DoneCheck --> |Yes| AnyMissing{"Any missing?"}
AnyMissing --> |No| ExecAction
AnyMissing --> |Yes| Throttle["Throttle check (24h)"]
Throttle --> Notify["BroadcastRoleInsufficiency()"]
Notify --> Block["Block transition"]
Block --> EndBlocked(["Do not execute action"])
```

**Diagram sources**
- [WorkflowEngine.cs:260-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L260-L330)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [RoleDefinition.cs:126-155](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L126-L155)

### ProjectSpace: Role Assignments Storage
- RoleAssignments: Dictionary mapping role names to lists of being GUIDs.
- Used by both tools and the workflow engine to determine staffing levels.

**Section sources**
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

### ProjectTool: Role Assignment Patterns
- assign_role:
  - Ensures the being is assigned to the project first if needed.
  - Adds the being to the role’s list in ProjectSpace.RoleAssignments.
- remove_role:
  - Removes the being from the specified role.
- list_roles:
  - Displays current assignments and unassigned required roles.
  - Uses RoleDefinition.GetStatusText to show staffing status.

**Section sources**
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [RoleDefinition.cs:163-185](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L163-L185)

### Notification System for Missing Roles
- When RequiredRoles are not satisfied, the engine:
  - Records metadata about the block and missing roles.
  - Sends a single broadcast per 24 hours per transition to avoid spam.
  - Formats messages using localization with a fallback English template.

**Section sources**
- [WorkflowEngine.cs:420-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L420-L495)
- [LocalizationBase.cs:363-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L363-L370)
- [EnUS.cs:2108-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2108-L2111)

### Integration With the Broader Permission System
- Role-based workflow constraints are separate from the permission system used by beings to perform actions (network, file, command, data, tool actions).
- PermissionManager governs operation-level permissions and user prompts, while RoleDefinition/Transition enforce staffing constraints for workflow progression.
- Both systems can coexist: a transition may require specific roles and still respect permission checks inside its Action logic.

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)

## Dependency Analysis
```mermaid
graph LR
WE["WorkflowEngine"] --> TPL["WorkflowTemplate"]
WE --> TR["Transition"]
WE --> RD["RoleDefinition"]
WE --> PS["ProjectSpace"]
WE --> LBase["LocalizationBase"]
WE --> PMgr["PermissionManager"]
PTool["ProjectTool"] --> PS
PTool --> WE
LBase --> LEn["EnUS"]
```

**Diagram sources**
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L75)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [ProjectSpace.cs:21-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L155)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

**Section sources**
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)

## Performance Considerations
- Role checks are lightweight: O(K) per transition where K is the number of RequiredRoles.
- Instance creation validation is O(R) where R is the number of role definitions; it is non-blocking and intended for monitoring rather than hard gating.
- Notifications are throttled per transition to reduce overhead and noise.
- Avoid heavy work in Transition.Condition; keep it fast and deterministic. Use Action for side effects like task creation or notifications.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Transition blocked due to missing roles:
  - Inspect instance metadata keys RoleCheckStatus and MissingRoles to identify which roles are insufficient.
  - Use list_roles to see current assignments and required roles with status text.
  - Assign missing roles via assign_role; the next tick will re-evaluate and proceed if satisfied.
- No broadcast received:
  - Ensure the project has a BroadcastChannelId configured.
  - Check throttling: notifications are sent at most once per 24 hours per transition.
- Role validation skipped at instance creation:
  - If RoleAssignments are not yet available, validation is skipped and recorded in metadata. Assign roles before expecting transitions to proceed.

Operational references:
- Role validation and blocking logic: [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- Listing and managing roles: [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- Localized messages and fallbacks: [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370), [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

**Section sources**
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [ProjectTool.cs:412-582](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L412-L582)
- [LocalizationBase.cs:342-370](file://src/SiliconLife.Core/Localization/LocalizationBase.cs#L342-L370)
- [EnUS.cs:2094-2111](file://src/SiliconLife.Common/Localization/EnUS.cs#L2094-L2111)

## Conclusion
Role-based access control in workflows is implemented through clear, declarative role definitions and transition constraints. RoleDefinition encapsulates staffing policies and provides robust status reporting. WorkflowEngine enforces these policies at instance creation (non-blocking) and during transitions (blocking with throttled notifications). ProjectTool offers straightforward assignment patterns, and the system integrates seamlessly with localization and the broader permission framework. By combining RequiredRoles with localized feedback and metadata tracking, teams can maintain well-staffed workflows with transparent, actionable alerts.

[No sources needed since this section summarizes without analyzing specific files]