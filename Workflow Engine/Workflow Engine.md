# Workflow Engine

<cite>
**Referenced Files in This Document**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [ProjectManager.cs](file://src/SiliconLife.Fast/Project/ProjectManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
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
This document explains the workflow engine system, focusing on:
- WorkflowTemplate definition and state machine semantics
- Transition management with conditions, actions, timeouts, and role-based gating
- RoleDefinition for role-based access control within workflows
- WorkflowInstance lifecycle management
- Persistence, monitoring, and debugging capabilities
- Composition patterns via plugin interfaces
- Integration with silicon beings through project roles and notifications

The goal is to provide both a high-level understanding and code-level details so that developers can design, implement, and operate robust workflows.

## Project Structure
The workflow engine resides under the core module and integrates with projects, plugins, and runtime services. Key areas:
- Core workflow types and engine logic
- Tick-driven execution integration
- Plugin extension points for templates and transitions
- Example workflows and demo plugins

```mermaid
graph TB
subgraph "Core"
WE["WorkflowEngine"]
WT["WorkflowTemplate"]
TR["Transition"]
RI["RoleDefinition"]
WI["WorkflowInstance"]
WL["WorkflowLog"]
WTO["WorkflowTickObject"]
IWP["IWorkflowPlugin"]
SP["ServiceProvider"]
end
subgraph "Projects"
PS["ProjectSpace"]
PM["ProjectManager"]
end
subgraph "AI"
CM["ContextManager"]
end
subgraph "Plugins"
D21["21-WorkflowTemplate Plugin"]
D05["05-WorkflowPlugin Plugin"]
end
WE --> WT
WT --> TR
WT --> RI
WE --> WI
WE --> WL
WTO --> WE
WE --> SP
WE --> PM
PM --> PS
CM --> PM
D21 --> IWP
D05 --> IWP
```

**Diagram sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [ServiceProvider.cs:1-42](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs#L1-L42)
- [ProjectSpace.cs:1-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L1-L155)
- [ProjectManager.cs:531-573](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L531-L573)
- [ContextManager.cs:2036-2069](file://src/SiliconLife.Core/AI/ContextManager.cs#L2036-L2069)
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [ServiceProvider.cs:1-42](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs#L1-L42)
- [ProjectSpace.cs:1-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L1-L155)
- [ProjectManager.cs:531-573](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L531-L573)
- [ContextManager.cs:2036-2069](file://src/SiliconLife.Core/AI/ContextManager.cs#L2036-L2069)
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

## Core Components
- WorkflowTemplate: Defines states, terminal states, transitions, and role definitions for a workflow. It also validates role assignments against defined requirements.
- Transition: Encapsulates a rule from one state to another, including async condition/action delegates, timeout configuration, priority, and required roles.
- RoleDefinition: Declares staffing constraints (min/max) for functional roles used by workflows; provides status checks and localized messages.
- WorkflowInstance: Represents an active execution of a template, tracking current state, tasks, outputs, timestamps, and metadata.
- WorkflowEngine: Manages templates and instances, drives tick-based transitions, enforces role constraints, handles timeouts, persists data, and logs events.
- WorkflowTickObject: Schedules periodic ticks to drive the engine.
- IWorkflowPlugin: Extension point for plugins to register templates and inject transitions into existing ones.
- ServiceProvider: Bridges service resolution to the global locator for use inside transition conditions/actions.

Key responsibilities:
- Template registration and lookup
- Instance creation and lifecycle
- Tick-driven evaluation of applicable transitions
- Declarative role-based gating and notifications
- Timeout detection and exception flow handling
- Persistence of instances and logs

**Section sources**
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [ServiceProvider.cs:1-42](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs#L1-L42)

## Architecture Overview
The workflow engine is a tick-driven state machine orchestrator. Plugins contribute templates and transitions. Projects define role pools that gate transitions. The engine evaluates transitions per tick, executes actions, persists state, and emits logs. Notifications are sent when role requirements are not met.

```mermaid
sequenceDiagram
participant Tick as "WorkflowTickObject"
participant Engine as "WorkflowEngine"
participant ProjMgr as "ProjectManager"
participant Project as "ProjectSpace"
participant Chat as "ChatSystem"
participant Storage as "ITimeStorage"
Tick->>Engine : "TickAsync()"
Engine->>Engine : "Load active instances"
loop For each instance
Engine->>Engine : "TryTransitionAsync(instance)"
Engine->>Engine : "Find applicable transitions (FromState == CurrentState)"
Engine->>Engine : "Sort by Priority"
alt Condition met
Engine->>Engine : "Check RequiredRoles"
alt Roles satisfied
Engine->>Engine : "Update CurrentState + MarkProgress"
Engine->>Engine : "Execute Action"
Engine->>Storage : "SaveInstance(instance)"
Engine->>Engine : "AddLog(transition)"
alt Terminal state reached
Engine->>Engine : "Set Status=Completed"
Engine->>Storage : "SaveInstance(instance)"
end
else Roles unsatisfied
Engine->>Engine : "Record blocked info in Metadata"
Engine->>ProjMgr : "Get Project"
Engine->>Project : "Read RoleAssignments"
Engine->>Chat : "Broadcast notification (throttled)"
Engine->>Storage : "SaveInstance(instance)"
end
else Condition not met
Engine-->>Engine : "Skip transition"
end
end
Engine->>Engine : "CheckTimeoutAsync(instance)"
alt Timeout exceeded
Engine->>Engine : "Set Status=Blocked"
Engine->>Storage : "SaveInstance(instance)"
Engine->>Engine : "Notify curator being"
Engine->>Engine : "AddLog(timeout)"
end
```

**Diagram sources**
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [WorkflowEngine.cs:235-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L235-L380)
- [ProjectManager.cs:531-573](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L531-L573)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

## Detailed Component Analysis

### WorkflowTemplate
- Purpose: Describes a complete state machine flow including states, terminal states, transitions, and role definitions.
- Validation: Provides a method to validate role assignments against declared role definitions and returns unsatisfied roles with reasons.
- Extensibility: Supports arbitrary metadata for plugin-specific fields.

```mermaid
classDiagram
class WorkflowTemplate {
+string Name
+string Description
+string[] States
+Transition[] Transitions
+string InitialState
+string[] TerminalStates
+Dictionary~string, RoleDefinition~ RoleDefinitions
+Dictionary~string, object~ Metadata
+bool ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles)
}
```

**Diagram sources**
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)

**Section sources**
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)

### Transition
- Purpose: Encapsulates a single rule to move from one state to another.
- Features:
  - Async condition and action delegates receive the instance and a service provider.
  - TimeoutDays enables stale-state detection.
  - Priority controls ordering among competing transitions.
  - RequiredRoles enforces declarative role-based gating before condition evaluation.
  - Metadata allows plugin-specific annotations.

```mermaid
classDiagram
class Transition {
+string TransitionName
+string FromState
+string ToState
+Func~WorkflowInstance, IServiceProvider, Task~bool~~ Condition
+Func~WorkflowInstance, IServiceProvider, Task~~ Action
+int TimeoutDays
+int Priority
+string[] RequiredRoles
+Dictionary~string, object~ Metadata
}
```

**Diagram sources**
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)

**Section sources**
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)

### RoleDefinition
- Purpose: Declares staffing constraints for roles used by workflows.
- Behavior:
  - IsSatisfied checks min/max counts.
  - GetStaffingStatus returns Understaffed/Overstaffed/Full/Sufficient.
  - GetStatusText produces localized or fallback English descriptions.
- Integration: Used by WorkflowTemplate.ValidateRoleAssignments and by the engine’s role checks.

```mermaid
classDiagram
class RoleDefinition {
+string RoleName
+string Description
+int MinCount
+int MaxCount
+bool IsSatisfied(assignedCount)
+RoleStaffingStatus GetStaffingStatus(assignedCount)
+string GetStatusText(assignedCount)
}
class RoleStaffingStatus {
<<enumeration>>
Understaffed
Overstaffed
Full
Sufficient
}
RoleDefinition --> RoleStaffingStatus : "returns"
```

**Diagram sources**
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)

**Section sources**
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)

### WorkflowInstance
- Purpose: Tracks a specific workflow execution.
- Fields include unique ID, project association, template name, business key, current state, linked task IDs, stage outputs, status, timestamps, creator, and metadata.
- Utility: MarkProgress updates UpdatedAt and LastProgressAt for timeout checks.

```mermaid
classDiagram
class WorkflowInstance {
+Guid Id
+Guid ProjectId
+string TemplateName
+string BusinessKey
+string CurrentState
+Guid[] CurrentTaskIds
+Dictionary~string, object~ StageOutputs
+string Status
+DateTime CreatedAt
+DateTime UpdatedAt
+DateTime LastProgressAt
+Guid CreatedBy
+Dictionary~string, object~ Metadata
+void MarkProgress()
}
```

**Diagram sources**
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)

**Section sources**
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)

### WorkflowEngine
- Responsibilities:
  - Template management: register, retrieve, list.
  - Instance management: create, query, filter by project.
  - Tick-driven transitions: evaluate applicable transitions, enforce role constraints, execute actions, persist, log, detect terminal states.
  - Timeout handling: mark Blocked, notify curator, log timeout.
  - Role validation: check RequiredRoles, broadcast notifications (throttled), record block reasons in metadata.
  - Persistence: save instances and logs via ITimeStorage.
  - Logging: in-memory lists plus persisted entries.

```mermaid
flowchart TD
Start([Tick Entry]) --> LoadActive["Load active instances"]
LoadActive --> ForEach["For each instance"]
ForEach --> FindTrans["Find applicable transitions<br/>FromState == CurrentState"]
FindTrans --> SortPrio["Sort by Priority"]
SortPrio --> TryCond{"Condition met?"}
TryCond --> |No| NextTrans["Next transition"]
TryCond --> |Yes| CheckRoles{"RequiredRoles satisfied?"}
CheckRoles --> |No| BlockInfo["Record blocked info in Metadata"]
BlockInfo --> Notify["Broadcast notification (throttled)"]
Notify --> SaveInst["SaveInstance"]
SaveInst --> NextTrans
CheckRoles --> |Yes| UpdateState["Update CurrentState + MarkProgress"]
UpdateState --> ExecAction["Execute Action"]
ExecAction --> Persist["SaveInstance + AddLog"]
Persist --> Term{"Terminal state?"}
Term --> |Yes| Complete["Set Status=Completed + SaveInstance"]
Term --> |No| NextTrans
NextTrans --> EndTick([End Tick])
EndTick --> Timeout["CheckTimeoutAsync"]
Timeout --> Exceeded{"Exceeded TimeoutDays?"}
Exceeded --> |Yes| MarkBlocked["Set Status=Blocked + SaveInstance + Notify Curator + Log"]
Exceeded --> |No| Done([Done])
```

**Diagram sources**
- [WorkflowEngine.cs:235-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L235-L380)

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)

### WorkflowTickObject
- Purpose: Drives the engine on a regular interval (default 60 seconds).
- Behavior: Calls engine.TickAsync() and logs errors if any occur.

```mermaid
classDiagram
class WorkflowTickObject {
-WorkflowEngine _engine
+OnTick(deltaTime)
}
WorkflowTickObject --> WorkflowEngine : "calls TickAsync"
```

**Diagram sources**
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)

**Section sources**
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)

### IWorkflowPlugin and ServiceProvider
- IWorkflowPlugin: Allows plugins to register new templates and inject transitions into existing ones.
- ServiceProvider: Delegates service resolution to ServiceLocator for use inside transition conditions/actions.

```mermaid
classDiagram
class IWorkflowPlugin {
+string PluginId
+WorkflowTemplate[] RegisterTemplates()
+void InjectTransitions(template)
}
class ServiceProvider {
+object GetService(serviceType)
}
```

**Diagram sources**
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [ServiceProvider.cs:1-42](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs#L1-L42)

**Section sources**
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [ServiceProvider.cs:1-42](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs#L1-L42)

### CodeReviewWorkflow (Example Template)
- Demonstrates a multi-stage review process with approval/rejection loops and merge completion.
- Uses transitions with conditions that inspect tasks and metadata, and actions that produce stage outputs.

```mermaid
stateDiagram-v2
[*] --> Draft
Draft --> Reviewing : "SubmitForReview"
Reviewing --> Approved : "Approve"
Reviewing --> Rejected : "Reject"
Rejected --> Rework : "StartRework"
Rework --> Reviewing : "Resubmit"
Approved --> Merged : "Merge"
Merged --> [*]
```

**Diagram sources**
- [CodeReviewWorkflow.cs:1-265](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L1-L265)

**Section sources**
- [CodeReviewWorkflow.cs:1-265](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L1-L265)

### PluginDemo Examples
- 21-WorkflowTemplate Plugin:
  - Registers a full “PluginOnboarding” workflow with multiple states, transitions, role definitions, timeouts, and cross-stage role gating.
  - Demonstrates InjectTransitions to extend the built-in “CodeReview” workflow with an expedited path.
- 05-WorkflowPlugin Plugin:
  - Shows how to implement IWorkflowPlugin to register a simple approval workflow and inject additional transitions into existing templates.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Demo as "WorkflowTemplateDemo"
participant Engine as "WorkflowEngine"
Host->>Demo : "RegisterTemplates()"
Demo-->>Host : "List<WorkflowTemplate>"
Host->>Engine : "RegisterTemplate(...)"
Host->>Demo : "InjectTransitions(CodeReview)"
Demo-->>Host : "Adds ExpediteReview transition"
```

**Diagram sources**
- [21-WorkflowTemplate Plugin.cs:80-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L80-L349)
- [05-WorkflowPlugin Plugin.cs:91-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L91-L249)
- [WorkflowEngine.cs:43-83](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L43-L83)

**Section sources**
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

## Dependency Analysis
- WorkflowEngine depends on:
  - ITimeStorage for persistence
  - IServiceProvider for resolving services like IProjectManager
  - ProjectManager to read ProjectSpace and role assignments
  - ChatSystem (via ServiceLocator) to send broadcast notifications
  - Logger for auditability
- ProjectSpace exposes RoleAssignments and BroadcastChannelId used by the engine.
- ContextManager uses ProjectManager and WorkflowEngine to determine attention reasons based on missing templates or unsatisfied roles.

```mermaid
graph LR
WE["WorkflowEngine"] --> IS["ITimeStorage"]
WE --> SP["IServiceProvider"]
WE --> PM["IProjectManager"]
PM --> PS["ProjectSpace"]
WE --> CL["ChatSystem (via ServiceLocator)"]
CM["ContextManager"] --> PM
CM --> WE
```

**Diagram sources**
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)
- [ContextManager.cs:2036-2069](file://src/SiliconLife.Core/AI/ContextManager.cs#L2036-L2069)

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [ProjectSpace.cs:1-155](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L1-L155)
- [ContextManager.cs:2036-2069](file://src/SiliconLife.Core/AI/ContextManager.cs#L2036-L2069)

## Performance Considerations
- Tick frequency: Default 60 seconds balances responsiveness and overhead. Adjust only if necessary.
- Transition evaluation: Keep conditions lightweight; avoid heavy I/O. Use metadata and cached results where possible.
- Role checks: RequiredRoles are evaluated once per candidate transition; ensure RoleAssignments are maintained efficiently.
- Persistence writes: Batch or coalesce writes if needed; current implementation writes per transition and per log entry.
- Logging: Logs are persisted per event; consider log rotation policies at storage level.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Template not found: Ensure RegisterTemplate was called and template names match exactly.
- Role blocking: Check instance metadata for RoleCheckStatus and MissingRoles; verify ProjectSpace.RoleAssignments and RoleDefinitions.
- Timeouts: If Status becomes Blocked, inspect TimeoutAt and TimeoutState in metadata; adjust TimeoutDays or improve progress.
- Notifications: Confirm BroadcastChannelId is set on ProjectSpace and ChatSystem is available.
- Logs: Use GetInstanceLogs and GetAllLogs to trace transitions and timeouts.

Operational tips:
- Inspect instance metadata keys such as RoleValidationStatus, UnsatisfiedRoles, RoleCheckStatus, MissingRoles, BlockedTransition, TimeoutAt, TimeoutState.
- Use project tools to assign/remove roles and confirm changes reflect in RoleAssignments.

**Section sources**
- [WorkflowEngine.cs:384-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L384-L495)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

## Conclusion
The workflow engine provides a flexible, extensible, and auditable state machine framework. Templates define behavior, transitions encapsulate logic, and roles enforce governance. The tick-driven model ensures consistent progression, while persistence and logging support observability. Plugins can compose and extend workflows seamlessly, integrating with silicon beings through project roles and notifications.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- WorkflowEngine
  - RegisterTemplate, GetTemplate, GetAllTemplates
  - CreateInstanceAsync, GetInstance, GetProjectInstances, GetAllInstances
  - TickAsync, GetInstanceLogs, GetAllLogs
- WorkflowTemplate
  - ValidateRoleAssignments
- Transition
  - Condition, Action, TimeoutDays, Priority, RequiredRoles
- RoleDefinition
  - IsSatisfied, GetStaffingStatus, GetStatusText
- WorkflowInstance
  - MarkProgress
- IWorkflowPlugin
  - RegisterTemplates, InjectTransitions

**Section sources**
- [WorkflowEngine.cs:43-231](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L43-L231)
- [WorkflowTemplate.cs:66-101](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L66-L101)
- [Transition.cs:17-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L17-L74)
- [RoleDefinition.cs:122-185](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L122-L185)
- [WorkflowInstance.cs:88-95](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L88-L95)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)