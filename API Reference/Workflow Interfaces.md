# Workflow Interfaces

<cite>
**Referenced Files in This Document**
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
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
This document provides comprehensive API documentation for the workflow engine interfaces and core classes used to define, execute, and manage workflows. It focuses on:
- IWorkflowPlugin interface for registering templates and injecting transitions
- WorkflowTemplate class for defining state machines and roles
- RoleDefinition for permission and staffing constraints
- Transition for declarative conditions, actions, timeouts, and role-based gating
- WorkflowInstance as the execution context
- WorkflowEngine orchestration including persistence, monitoring, and debugging via logs
- Integration with project management and chat systems for notifications

The goal is to enable developers to create custom workflows, implement business logic transitions, integrate with the permission system, and operate robustly with persistence and observability.

## Project Structure
The workflow subsystem resides under the Core module and integrates with project management and plugin infrastructure. Key files include:
- Interface and model definitions (IWorkflowPlugin, WorkflowTemplate, RoleDefinition, Transition, WorkflowInstance, WorkflowLog)
- Engine and tick-driven scheduler (WorkflowEngine, WorkflowTickObject)
- Service provider bridge (ServiceProvider)
- Example workflow template (CodeReviewWorkflow)
- Demo plugins demonstrating registration and injection patterns

```mermaid
graph TB
subgraph "Workflow Core"
IWP["IWorkflowPlugin"]
WT["WorkflowTemplate"]
RD["RoleDefinition"]
TR["Transition"]
WI["WorkflowInstance"]
WE["WorkflowEngine"]
WL["WorkflowLog"]
WTO["WorkflowTickObject"]
SP["ServiceProvider"]
end
subgraph "Project Integration"
IPM["IProjectManager"]
PS["ProjectSpace"]
end
subgraph "Examples"
CRW["CodeReviewWorkflow"]
P5["05-WorkflowPlugin Plugin.cs"]
P21["21-WorkflowTemplate Plugin.cs"]
end
IWP --> WT
WT --> RD
WT --> TR
WE --> WT
WE --> WI
WE --> WL
WTO --> WE
WE --> SP
WE --> IPM
IPM --> PS
CRW --> WT
P5 --> IWP
P21 --> IWP
```

**Diagram sources**
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)

**Section sources**
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)

## Core Components
- IWorkflowPlugin: Optional plugin interface enabling registration of workflow templates and injection of transitions into existing templates.
- WorkflowTemplate: Declarative definition of states, transitions, terminal states, and role requirements; includes validation helpers for role assignments.
- RoleDefinition: Defines staffing constraints (min/max), status computation, and localized status text.
- Transition: Encapsulates condition/action delegates, priority, timeout, required roles, and metadata.
- WorkflowInstance: Execution context carrying current state, tasks, outputs, timestamps, and metadata.
- WorkflowEngine: Orchestrates lifecycle, tick-driven transitions, role checks, timeouts, logging, and persistence.
- WorkflowLog: Auditable record of state transitions.
- WorkflowTickObject: Drives periodic ticks to evaluate transitions.
- ServiceProvider: Bridges IServiceProvider to ServiceLocator for dependency resolution inside transitions.

**Section sources**
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)

## Architecture Overview
The workflow engine uses a tick-driven loop to evaluate applicable transitions per instance. Transitions can be guarded by conditions, role requirements, and timeouts. The engine persists instances and logs transitions, and it can notify stakeholders when role requirements are unmet.

```mermaid
sequenceDiagram
participant Tick as "WorkflowTickObject"
participant Engine as "WorkflowEngine"
participant Template as "WorkflowTemplate"
participant ProjMgr as "IProjectManager"
participant Chat as "ChatSystem"
participant Storage as "ITimeStorage"
Tick->>Engine : TickAsync()
Engine->>Engine : Get active instances
loop For each instance
Engine->>Template : Find applicable transitions (FromState == CurrentState)
Engine->>Engine : Evaluate Condition(instance, serviceProvider)
alt RequiredRoles present
Engine->>ProjMgr : Get project and RoleAssignments
Engine->>Engine : Check role satisfaction
alt Roles missing
Engine->>Chat : Broadcast notification (throttled)
Engine-->>Engine : Block transition
else Roles satisfied
Engine-->>Engine : Proceed
end
end
Engine->>Engine : Update CurrentState, MarkProgress()
Engine->>Engine : Execute Action(instance, serviceProvider)
Engine->>Storage : SaveInstance(instance)
Engine->>Engine : AddLog(transition)
alt ToState is Terminal
Engine->>Engine : Set Status = Completed
Engine->>Storage : SaveInstance(instance)
end
end
Engine->>Engine : CheckTimeoutAsync(instance, template)
```

**Diagram sources**
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

## Detailed Component Analysis

### IWorkflowPlugin Interface
Purpose:
- Provide a unique identifier for the plugin.
- Register new workflow templates at startup.
- Inject additional transitions into existing templates.

Key members:
- PluginId: Unique identifier aligned with the host plugin identity.
- RegisterTemplates(): Returns a list of WorkflowTemplate objects to register.
- InjectTransitions(template): Extends an existing template by adding transitions.

Usage pattern:
- Implement both IPlugin and IWorkflowPlugin in one class.
- Return templates from RegisterTemplates during plugin load/start.
- Use InjectTransitions to add optional paths (e.g., fast-track or expedite).

**Section sources**
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)

### WorkflowTemplate Class
Purpose:
- Define a complete state machine flow for a workflow type.

Key properties:
- Name, Description: Human-readable identifiers.
- States: All possible states.
- Transitions: Ordered rules with priorities.
- InitialState: Derived from first state if not specified.
- TerminalStates: End-of-workflow states.
- RoleDefinitions: Required roles with staffing constraints.
- Metadata: Extension fields for plugin use.

Validation:
- ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles): Checks whether assigned beings satisfy min/max constraints for all roles.

Integration:
- Used by WorkflowEngine to drive transitions and enforce role requirements.

**Section sources**
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)

### RoleDefinition Class
Purpose:
- Model functional roles within a workflow and their staffing requirements.

Key properties:
- RoleName, Description: Identity and responsibilities.
- MinCount, MaxCount: Staffing bounds (MaxCount=0 means unlimited).

Methods:
- IsSatisfied(assignedCount): Validates count against bounds.
- GetStaffingStatus(assignedCount): Enumerates Understaffed/Overstaffed/Full/Sufficient.
- GetStatusText(assignedCount): Localized human-readable status string with fallback.

Related types:
- RoleStaffingStatus enum.
- ProjectAttentionReason and ProjectAttentionInfo support curator attention reporting.

**Section sources**
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)

### Transition Class
Purpose:
- Declare how a workflow moves between states.

Key properties:
- TransitionName, FromState, ToState: Identity and direction.
- Condition(instance, serviceProvider): Async predicate to allow transition.
- Action(instance, serviceProvider): Async side effects after state change.
- TimeoutDays: Triggers exception flow if no progress exceeds threshold.
- Priority: Lower value wins when multiple transitions apply.
- RequiredRoles: Declarative role names that must be satisfied before evaluation.
- Metadata: Extension fields.

Behavior:
- Engine evaluates conditions in priority order.
- If RequiredRoles are set, engine checks role satisfaction and may broadcast notifications when blocked.

**Section sources**
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)

### WorkflowInstance Class
Purpose:
- Represent a single execution of a workflow template.

Key properties:
- Id, ProjectId, TemplateName, BusinessKey: Identification and context.
- CurrentState: Active state.
- CurrentTaskIds: Linked tasks for the current stage.
- StageOutputs: Per-stage results (JSON-like dictionary).
- Status: InProgress/Completed/Blocked/Cancelled.
- CreatedAt, UpdatedAt, LastProgressAt: Time tracking.
- CreatedBy: Originator being GUID.
- Metadata: Extension fields.

Utilities:
- MarkProgress(): Updates UpdatedAt and LastProgressAt.

**Section sources**
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)

### WorkflowEngine Class
Responsibilities:
- Template management: Register, retrieve, enumerate.
- Instance management: Create, query, list.
- Tick-driven transitions: Evaluate conditions, enforce roles, execute actions, persist, log.
- Role validation: Non-blocking validation at creation; blocking checks per transition.
- Timeout handling: Detect stale states and mark Blocked; notify curator.
- Logging: Record transitions for auditing.
- Persistence: Save instances and logs via ITimeStorage.

Important methods:
- RegisterTemplate(template)
- GetTemplate(name), GetAllTemplates()
- CreateInstanceAsync(projectId, templateName, businessKey, createdBy)
- GetInstance(id), GetProjectInstances(projectId), GetAllInstances()
- TickAsync(), TryTransitionAsync(instance)
- CheckTimeoutAsync(instance, template)
- GetInstanceLogs(id), GetAllLogs()

Service integration:
- Uses IServiceProvider to resolve services like IProjectManager and ChatSystem.
- Integrates with ProjectSpace.RoleAssignments for role checks.

Persistence:
- Writes instances and logs to storage keys under workflow/instances and workflow/logs.

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

### WorkflowLog Class
Purpose:
- Audit trail for state transitions.

Key properties:
- Id, InstanceId, FromState, ToState, TransitionName, CreatedAt, Note.

**Section sources**
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)

### WorkflowTickObject Class
Purpose:
- Periodically invoke WorkflowEngine.TickAsync().

Configuration:
- Default interval 60 seconds; configurable via constructor.
- Priority tuned relative to other tick objects.

**Section sources**
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

### ServiceProvider Bridge
Purpose:
- Implements IServiceProvider by delegating to ServiceLocator.Instance.Get<T>().

Use case:
- Allows transitions to access services without tight coupling.

**Section sources**
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)

### CodeReviewWorkflow Example
Purpose:
- Demonstrates a realistic code review state machine with approval/rework cycles.

Highlights:
- States: Draft → Reviewing → Approved → Merged; Rejected → Rework → Reviewing.
- Transitions: SubmitForReview, Approve, Reject, StartRework, Resubmit, Merge.
- Integrates with TaskSystem via IProjectManager to check task statuses.
- Uses metadata and stage outputs to track approvals and merges.

**Section sources**
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)

### Conceptual Overview
Conceptual workflow lifecycle:
- A project is created with an associated workflow template name.
- An instance is auto-created and initialized to the initial state.
- On each tick, the engine evaluates transitions based on conditions, roles, and timeouts.
- Successful transitions update state, run actions, persist, and log.
- Terminal states mark the workflow completed; timeouts block and notify.

```mermaid
flowchart TD
Start(["Create Project with Template"]) --> Init["Create Instance<br/>Set Initial State"]
Init --> TickLoop["Every Tick"]
TickLoop --> FindTrans["Find Applicable Transitions"]
FindTrans --> CheckCond{"Condition Met?"}
CheckCond --> |No| NextTrans["Try Next Transition"]
CheckCond --> |Yes| CheckRoles{"Required Roles Satisfied?"}
CheckRoles --> |No| Notify["Broadcast Notification<br/>Block Transition"]
Notify --> NextTrans
CheckRoles --> |Yes| Apply["Update State<br/>Execute Action<br/>Mark Progress"]
Apply --> Persist["Save Instance & Log"]
Persist --> Terminal{"Terminal State?"}
Terminal --> |Yes| Complete["Set Status = Completed"]
Terminal --> |No| TimeoutCheck["Check Timeout"]
TimeoutCheck --> TickLoop
NextTrans --> TimeoutCheck
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
The workflow engine depends on several external components and contracts:

```mermaid
classDiagram
class WorkflowEngine {
+RegisterTemplate(template)
+GetTemplate(name)
+CreateInstanceAsync(projectId, templateName, businessKey, createdBy)
+TickAsync()
+GetInstanceLogs(id)
}
class IProjectManager {
+GetProject(projectId)
+GetTaskSystem(projectId)
}
class ProjectSpace {
+RoleAssignments : Dictionary<string,List<Guid>>
+BroadcastChannelId : Guid?
}
class WorkflowTemplate {
+ValidateRoleAssignments(...)
}
class WorkflowInstance
class WorkflowLog
class Transition
class RoleDefinition
class ServiceProvider
class WorkflowTickObject
WorkflowEngine --> IProjectManager : "uses"
WorkflowEngine --> ProjectSpace : "reads RoleAssignments"
WorkflowEngine --> WorkflowTemplate : "evaluates"
WorkflowEngine --> WorkflowInstance : "manages"
WorkflowEngine --> WorkflowLog : "records"
WorkflowEngine --> ServiceProvider : "resolves services"
WorkflowTickObject --> WorkflowEngine : "drives"
WorkflowTemplate --> RoleDefinition : "declares"
WorkflowTemplate --> Transition : "contains"
```

**Diagram sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

## Performance Considerations
- Tick frequency: Default 60-second intervals balance responsiveness and overhead. Adjust only if necessary.
- Transition evaluation: Keep Condition functions efficient; avoid heavy I/O. Prefer lightweight checks and cache where appropriate.
- Role checks: RequiredRoles checks are O(n) over declared roles; keep role sets small and meaningful.
- Persistence: Each transition writes instance and log entries; batch operations are not supported by the engine, so minimize unnecessary transitions.
- Notifications: Broadcast throttling prevents spam; ensure messages are concise.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Missing template: Ensure template is registered before creating instances.
- Role insufficiency: Check RoleAssignments in ProjectSpace and RoleDefinitions in WorkflowTemplate. The engine records unsatisfied roles in instance metadata and may broadcast notifications.
- Stuck workflows: Inspect TimeoutDays and LastProgressAt; blocked instances will have Status=Blocked and metadata indicating timeout details.
- Logs: Use GetInstanceLogs(id) to trace transitions and reasons for blocks.
- Service availability: Conditions/actions rely on IServiceProvider; verify services like IProjectManager and ChatSystem are available.

Operational tips:
- Monitor logs for warnings about role validation and broadcasts.
- Use Metadata fields such as RoleValidationStatus, UnsatisfiedRoles, RoleCheckStatus, MissingRoles, BlockedTransition, TimeoutAt, TimeoutState to diagnose issues.
- Ensure project has BroadcastChannelId configured for notifications.

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

## Conclusion
The workflow engine provides a flexible, declarative framework for modeling business processes with strong role-based controls, asynchronous conditions/actions, and robust observability. By combining IWorkflowPlugin for extensibility, WorkflowTemplate for schema definition, and WorkflowEngine for execution, teams can build reliable, auditable workflows integrated with projects, tasks, and communication channels.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating Custom Workflows
Steps:
- Implement IWorkflowPlugin and return WorkflowTemplate(s) from RegisterTemplates.
- Optionally extend existing templates via InjectTransitions.
- Define states, terminal states, and transitions with conditions and actions.
- Use RoleDefinitions and RequiredRoles to enforce staffing constraints.
- Integrate with services via IServiceProvider (e.g., IProjectManager, ChatSystem).

References:
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)

**Section sources**
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)

### Defining State Machines
Guidelines:
- List all states and identify terminal states.
- Order transitions by Priority to resolve conflicts.
- Use TimeoutDays to detect and handle stalled stages.
- Leverage RequiredRoles for declarative gating.

References:
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)

**Section sources**
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)

### Implementing Business Logic Transitions
Patterns:
- Use Condition to read external state (tasks, metadata, services).
- Use Action to perform side effects (create tasks, update outputs, notify).
- Update StageOutputs and Metadata to carry information across stages.
- Call MarkProgress to refresh timestamps and avoid timeouts.

References:
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)

### Integrating with the Permission System
Approach:
- Define RoleDefinitions with MinCount/MaxCount to constrain staffing.
- Use RequiredRoles on transitions to enforce role satisfaction.
- Validate role pool at instance creation; engine records status in metadata.
- When roles are missing, engine broadcasts notifications to the project channel.

References:
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

**Section sources**
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

### Workflow Persistence, Monitoring, and Debugging
Persistence:
- Instances and logs are persisted via ITimeStorage under dedicated keys.

Monitoring:
- Query GetInstanceLogs(id) and GetAllLogs() for audit trails.
- Inspect instance metadata for role validation and timeout details.

Debugging:
- Review logs for warnings/errors around transitions and broadcasts.
- Verify service availability through ServiceProvider usage in conditions/actions.

References:
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)