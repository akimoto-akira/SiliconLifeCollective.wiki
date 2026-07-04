# Workflow Templates

<cite>
**Referenced Files in This Document**
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [README.md](file://PluginDemo/21-WorkflowTemplate/README.md)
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
This document explains how to design and define workflow templates using the system’s state machine model. It covers the structure of WorkflowTemplate, including states, transitions, initial state, terminal states, and role definitions. It documents Transition configuration with conditions, actions, priorities, timeouts, and required roles. Concrete examples from PluginDemo demonstrate template creation patterns, state machine design principles, and transition logic implementation. The guide also addresses template validation, versioning considerations, and best practices for building robust workflows.

## Project Structure
The workflow subsystem is implemented under the core module and demonstrated by a plugin example:
- Core types: WorkflowTemplate, Transition, RoleDefinition, WorkflowEngine, WorkflowInstance, WorkflowLog, IWorkflowPlugin, CodeReviewWorkflow, WorkflowTickObject
- Demo plugin: 21-WorkflowTemplate demonstrates a complete business workflow and transition injection

```mermaid
graph TB
subgraph "Core"
WT["WorkflowTemplate"]
TR["Transition"]
RD["RoleDefinition"]
WE["WorkflowEngine"]
WI["WorkflowInstance"]
WL["WorkflowLog"]
IFW["IWorkflowPlugin"]
CRW["CodeReviewWorkflow"]
WTO["WorkflowTickObject"]
end
subgraph "Demo"
DEMO["Plugin.cs (21-WorkflowTemplate)"]
end
DEMO --> IFW
DEMO --> WT
DEMO --> TR
DEMO --> RD
WE --> WT
WE --> WI
WE --> WL
WE --> IFW
WTO --> WE
CRW --> WT
```

**Diagram sources**
- [WorkflowTemplate.cs:19-64](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L64)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:24-82](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L82)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowLog.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L56)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)
- [CodeReviewWorkflow.cs:26-50](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L26-L50)
- [WorkflowTickObject.cs:22-38](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L38)
- [Plugin.cs:35-80](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L35-L80)

**Section sources**
- [WorkflowTemplate.cs:19-64](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L64)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:24-82](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L82)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowLog.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L56)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)
- [CodeReviewWorkflow.cs:26-50](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L26-L50)
- [WorkflowTickObject.cs:22-38](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L38)
- [Plugin.cs:35-80](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L35-L80)

## Core Components
- WorkflowTemplate: Declares a state machine with States, Transitions, InitialState (derived), TerminalStates, RoleDefinitions, and Metadata. Provides ValidateRoleAssignments to check project role pool compliance.
- Transition: Defines FromState, ToState, Condition (async predicate), Action (async side effects), Priority, TimeoutDays, RequiredRoles, and Metadata.
- RoleDefinition: Encapsulates MinCount/MaxCount staffing constraints, IsSatisfied, GetStaffingStatus, and localized status text.
- WorkflowEngine: Registers templates, creates instances, drives TickAsync evaluation, enforces RequiredRoles, handles timeouts, persists instances/logs, and logs events.
- WorkflowInstance: Runtime snapshot of a workflow execution with CurrentState, StageOutputs, Status, timestamps, and Metadata.
- WorkflowLog: Auditable record of transitions.
- IWorkflowPlugin: Optional interface for plugins to register templates and inject transitions into existing templates.
- CodeReviewWorkflow: Built-in example template demonstrating review lifecycle.
- WorkflowTickObject: Drives WorkflowEngine.TickAsync on a regular interval.

**Section sources**
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowLog.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L56)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)
- [CodeReviewWorkflow.cs:26-265](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L26-L265)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

## Architecture Overview
The workflow engine orchestrates template-driven state machines. Plugins implement IWorkflowPlugin to register templates and optionally inject transitions into built-in templates. A tick object periodically triggers the engine to evaluate transitions based on priority, conditions, and role requirements. Timeouts mark stalled instances as Blocked and notify curators.

```mermaid
sequenceDiagram
participant MainLoop as "MainLoop"
participant TickObj as "WorkflowTickObject"
participant Engine as "WorkflowEngine"
participant Template as "WorkflowTemplate"
participant Instance as "WorkflowInstance"
participant Trans as "Transition"
participant Storage as "ITimeStorage"
MainLoop->>TickObj : OnTick() every 60s
TickObj->>Engine : TickAsync()
Engine->>Engine : Load InProgress instances
loop For each instance
Engine->>Template : Get applicable transitions (FromState == CurrentState)
Engine->>Trans : Evaluate Condition(instance, serviceProvider)
alt Condition true
Engine->>Engine : Check RequiredRoles (if any)
alt Roles satisfied
Engine->>Instance : Update CurrentState, MarkProgress()
Engine->>Trans : Execute Action(instance, serviceProvider)
Engine->>Storage : SaveInstance(instance)
Engine->>Engine : Add log entry
Engine->>Engine : If ToState in TerminalStates -> Set Completed
else Roles unsatisfied
Engine->>Engine : Block transition, broadcast notification (throttled)
end
else Condition false
Engine-->>Engine : Skip transition
end
end
Engine->>Engine : CheckTimeoutAsync per instance
```

**Diagram sources**
- [WorkflowTickObject.cs:43-53](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L43-L53)
- [WorkflowEngine.cs:241-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L380)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [WorkflowEngine.cs:535-567](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L567)

## Detailed Component Analysis

### WorkflowTemplate Design
- States: Enumerated list of all possible states; InitialState defaults to the first element.
- TerminalStates: When reached, the instance status becomes Completed.
- Transitions: Declarative rules that drive state changes.
- RoleDefinitions: Functional roles with MinCount/MaxCount constraints used for gating and validation.
- Metadata: Extension fields for plugin-specific data.
- Validation: ValidateRoleAssignments checks if project role assignments satisfy all defined roles.

Best practices:
- Keep State names stable and descriptive.
- Define clear TerminalStates to avoid open-ended flows.
- Use RoleDefinitions to enforce staffing requirements at the template level.
- Store only transient or derived data in Metadata; persist important outputs via StageOutputs.

**Section sources**
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)

### Transition Configuration
- FromState/ToState: Source and target states.
- Condition: Async predicate evaluated every tick; returns true to allow transition.
- Action: Async side-effect handler executed after successful transition.
- Priority: Lower number means higher priority when multiple transitions match.
- TimeoutDays: If no progress exceeds this threshold, the instance is marked Blocked and curator notified.
- RequiredRoles: Declarative role-based gating; blocks transition if roles are unsatisfied and sends throttled notifications.
- Metadata: Extension fields for auditability and diagnostics.

Implementation notes:
- Conditions should be idempotent and fast; offload heavy work to Actions or external services.
- Actions should update StageOutputs and call MarkProgress to reset timeout counters.
- Use RequiredRoles to enforce cross-stage governance (e.g., approval requires a specific role).

**Section sources**
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [WorkflowEngine.cs:260-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L260-L330)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)

### Role Definitions and Staffing Constraints
- RoleDefinition models functional responsibilities with MinCount and MaxCount.
- IsSatisfied validates assigned counts against constraints.
- GetStaffingStatus and GetStatusText provide localized reporting.
- WorkflowEngine uses these to gate transitions and validate role pools during instance creation.

Operational behavior:
- During CreateInstanceAsync, the engine attempts to validate the project’s role pool against RoleDefinitions and records results in instance metadata without blocking creation.
- At runtime, RequiredRoles on transitions block progression until staffing requirements are met, with throttled broadcasts to prompt assignment.

**Section sources**
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:92-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L183)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)

### Engine Lifecycle and Persistence
- RegisterTemplate: Adds templates to the registry.
- CreateInstanceAsync: Creates an instance initialized to InitialState, validates role pool, persists, and logs.
- TickAsync: Iterates active instances, evaluates transitions by priority, executes one transition per tick, and checks timeouts.
- Logging: Records transitions and timeouts.
- Persistence: Saves instances and logs via ITimeStorage.

Error handling:
- Exceptions in transitions are caught and logged; the engine continues processing other instances.
- Timeout detection marks instances Blocked and notifies curators.

**Section sources**
- [WorkflowEngine.cs:48-82](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L48-L82)
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)
- [WorkflowEngine.cs:241-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L330)
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)
- [WorkflowEngine.cs:535-567](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L567)

### Example: PluginOnboarding Workflow (PluginDemo)
The demo defines a “PluginOnboarding” workflow with five states and multiple transitions:
- States: Submitted → Screening → Testing → Approved/Rejected
- RoleDefinitions: Screener (min 1, max 3), Tester (min 1, unlimited)
- RequiredRoles: Enforced on transitions such as ApprovePlugin requiring Screener
- Timeouts: Configured per stage to detect stale states
- InjectTransitions: Extends the built-in CodeReview workflow by adding ExpediteReview

Key patterns:
- Use async Condition to validate metadata and external signals.
- Use Action to record stage outputs and mark progress.
- Use RequiredRoles for declarative gating across stages.
- Use InjectTransitions to extend existing templates without modifying core code.

**Section sources**
- [Plugin.cs:80-303](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L80-L303)
- [Plugin.cs:311-347](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L311-L347)
- [README.md:5-197](file://PluginDemo/21-WorkflowTemplate/README.md#L5-L197)

### Built-in Example: CodeReview Workflow
A reference template illustrating a review lifecycle:
- States: Draft → Reviewing → Approved → Merged (terminal)
- Rejection path: Reviewing → Rejected → Rework → Reviewing
- Integration with TaskSystem: Creates tasks for reviewers and rework authors
- Merge condition: Checks metadata markers and stage outputs

This example shows how to integrate with project task systems and use metadata to coordinate multi-step processes.

**Section sources**
- [CodeReviewWorkflow.cs:26-265](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L26-L265)

### Class Relationships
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
+ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles) bool
}
class Transition {
+string TransitionName
+string FromState
+string ToState
+Condition(instance, serviceProvider) Task~bool~
+Action(instance, serviceProvider) Task
+int TimeoutDays
+int Priority
+string[] RequiredRoles
+Dictionary~string, object~ Metadata
}
class RoleDefinition {
+string RoleName
+string Description
+int MinCount
+int MaxCount
+IsSatisfied(assignedCount) bool
+GetStaffingStatus(assignedCount) RoleStaffingStatus
+GetStatusText(assignedCount) string
}
class WorkflowEngine {
+RegisterTemplate(template) void
+CreateInstanceAsync(projectId, templateName, businessKey, createdBy) Task~WorkflowInstance~
+TickAsync() Task
-CheckRequiredRoles(instance, template, transition) bool
-CheckTimeoutAsync(instance, template) Task
-SaveInstance(instance) void
-AddLog(log) void
}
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
+MarkProgress() void
}
class WorkflowLog {
+Guid Id
+Guid InstanceId
+string FromState
+string ToState
+string TransitionName
+DateTime CreatedAt
+string Note
}
class IWorkflowPlugin {
<<interface>>
+string PluginId
+RegisterTemplates() WorkflowTemplate[]
+InjectTransitions(template) void
}
WorkflowEngine --> WorkflowTemplate : "uses"
WorkflowEngine --> WorkflowInstance : "manages"
WorkflowEngine --> WorkflowLog : "creates"
WorkflowTemplate --> Transition : "contains"
WorkflowTemplate --> RoleDefinition : "declares"
IWorkflowPlugin --> WorkflowTemplate : "registers/injects"
```

**Diagram sources**
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowLog.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L56)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)

## Dependency Analysis
- WorkflowEngine depends on ITimeStorage for persistence and IServiceProvider for resolving services like IProjectManager and ChatSystem.
- IWorkflowPlugin implementations depend on WorkflowTemplate and Transition to declare behavior.
- CodeReviewWorkflow depends on IProjectManager and TaskSystem integration through service provider resolution.
- WorkflowTickObject depends on WorkflowEngine and integrates with the main loop scheduler.

Potential coupling points:
- Service resolution inside transitions and engine methods can introduce runtime dependencies; ensure graceful fallbacks when services are unavailable.
- Broadcast notifications rely on ChatSystem availability; failures are logged but do not block transitions.

Circular dependencies:
- None observed between core workflow components.

External integrations:
- ProjectSpace.RoleAssignments accessed via IProjectManager for role validation.
- ChatSystem used for broadcasting role insufficiency notices.

**Section sources**
- [WorkflowEngine.cs:37-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L37-L41)
- [WorkflowEngine.cs:132-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L132-L183)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [CodeReviewWorkflow.cs:60-102](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L60-L102)
- [WorkflowTickObject.cs:32-38](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L32-L38)

## Performance Considerations
- Tick interval: Default 60 seconds balances responsiveness and overhead. Adjust only if necessary.
- Transition evaluation: Only one transition executes per instance per tick; keep Conditions lightweight and deterministic.
- Role checks: RequiredRoles checks are O(n) over declared roles; minimize excessive role lists.
- Persistence: Each transition saves instance and log entries; batch operations are not supported, so avoid frequent micro-transitions.
- Timeouts: Ensure Actions call MarkProgress to prevent unnecessary Blocked states.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Template not found: Ensure RegisterTemplate is called before creating instances.
- Role pool unsatisfied: Assign beings to required roles; engine will broadcast notifications and block transitions until satisfied.
- Stuck in state: Verify Condition logic and ensure Actions update StageOutputs and call MarkProgress.
- Timeout Blocked: Investigate missing progress updates; assign roles or resolve blockers to resume flow.
- Missing services: If IProjectManager or ChatSystem is unavailable, engine logs warnings; ensure proper initialization.

Diagnostic artifacts:
- Instance Metadata: Contains RoleValidationStatus, UnsatisfiedRoles, RoleCheckStatus, MissingRoles, BlockedTransition, TimeoutAt, TimeoutState.
- Logs: Retrieve via GetInstanceLogs or GetAllLogs to trace transitions and timeouts.

**Section sources**
- [WorkflowEngine.cs:92-183](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L183)
- [WorkflowEngine.cs:390-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L495)
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)

## Conclusion
Workflow templates provide a declarative, extensible way to model business processes. By combining states, transitions, role definitions, and engine-driven ticks, you can build robust, auditable workflows with built-in safeguards like timeouts and role-based gating. The PluginDemo illustrates practical patterns for designing state machines, implementing async conditions/actions, enforcing staffing constraints, and extending existing templates. Follow the best practices outlined here to create maintainable and resilient workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- WorkflowTemplate: Name, Description, States, Transitions, InitialState, TerminalStates, RoleDefinitions, Metadata, ValidateRoleAssignments
- Transition: TransitionName, FromState, ToState, Condition, Action, TimeoutDays, Priority, RequiredRoles, Metadata
- RoleDefinition: RoleName, Description, MinCount, MaxCount, IsSatisfied, GetStaffingStatus, GetStatusText
- WorkflowEngine: RegisterTemplate, GetTemplate, GetAllTemplates, CreateInstanceAsync, GetInstance, GetProjectInstances, GetAllInstances, TickAsync, GetInstanceLogs, GetAllLogs
- WorkflowInstance: Id, ProjectId, TemplateName, BusinessKey, CurrentState, CurrentTaskIds, StageOutputs, Status, CreatedAt, UpdatedAt, LastProgressAt, CreatedBy, Metadata, MarkProgress
- WorkflowLog: Id, InstanceId, FromState, ToState, TransitionName, CreatedAt, Note
- IWorkflowPlugin: PluginId, RegisterTemplates, InjectTransitions

**Section sources**
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [RoleDefinition.cs:96-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L189)
- [WorkflowEngine.cs:48-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L48-L526)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowLog.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L56)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)

### Versioning and Compatibility Considerations
- Template name stability: Treat Name as a stable identifier; changing it breaks references.
- State naming: Avoid renaming states in-place; prefer additive evolution and migration strategies.
- Transition ordering: Priority determines precedence; changes may alter flow outcomes—document carefully.
- Role definitions: Increasing MinCount or decreasing MaxCount can cause more transitions to block; plan capacity accordingly.
- Metadata schema: Evolve cautiously; provide backward-compatible defaults and handle missing keys gracefully.
- InjectTransitions: Use to add optional paths (e.g., expedited reviews) without altering base templates.

[No sources needed since this section provides general guidance]

### Best Practices Checklist
- Define clear, minimal states and explicit terminal states.
- Keep Conditions simple and fast; move heavy work to Actions or external services.
- Always call MarkProgress in Actions to avoid timeouts.
- Use RequiredRoles to enforce governance and send timely notifications.
- Record meaningful StageOutputs and Metadata for auditing and UI display.
- Test transitions thoroughly with varied metadata scenarios.
- Monitor logs and instance metadata to diagnose blocked or timed-out workflows.

[No sources needed since this section provides general guidance]