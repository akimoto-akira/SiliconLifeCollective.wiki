# Workflow Instances

<cite>
**Referenced Files in This Document**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [CodeReviewWorkflow.cs](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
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
This document explains the lifecycle management of workflow instances: creation, state tracking, progress monitoring, metadata handling, persistence, querying, and relationships to projects. It also covers instance recovery, debugging techniques, and performance considerations for high-volume execution. The system uses a declarative template-based state machine with tick-driven transitions, role-based gating, timeouts, and robust logging.

## Project Structure
The workflow subsystem is implemented under the Core project and integrates with storage and project management. Key elements include:
- Template definition and validation (states, transitions, roles)
- Instance model and progress tracking
- Engine orchestration (creation, transition, timeout, persistence)
- Logging for auditability
- Integration with MainLoop for periodic processing
- Storage abstraction for persistence
- Project integration for role assignments and auto-instance creation

```mermaid
graph TB
subgraph "Workflow Core"
A["WorkflowTemplate"]
B["Transition"]
C["WorkflowInstance"]
D["WorkflowEngine"]
E["WorkflowLog"]
F["RoleDefinition"]
end
subgraph "Runtime"
G["MainLoop"]
end
subgraph "Storage"
H["ITimeStorage"]
end
subgraph "Projects"
I["IProjectManager"]
J["ProjectSpace"]
K["ProjectManager"]
end
A --> D
B --> D
C --> D
E --> D
F --> A
G --> D
D --> H
D --> I
I --> J
K --> I
```

**Diagram sources**
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [WorkflowTemplate.cs:19-63](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L63)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [WorkflowInstance.cs:19-95](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L95)
- [WorkflowLog.cs:19-55](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L55)
- [RoleDefinition.cs:96-188](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L188)
- [MainLoop.cs:18-49](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L49)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IProjectManager.cs:21-162](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L162)
- [ProjectSpace.cs:21-133](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L133)
- [ProjectManager.cs:23-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L150)

**Section sources**
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [WorkflowTemplate.cs:19-63](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L63)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [WorkflowInstance.cs:19-95](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L95)
- [WorkflowLog.cs:19-55](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L55)
- [RoleDefinition.cs:96-188](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L188)
- [MainLoop.cs:18-49](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L49)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IProjectManager.cs:21-162](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L162)
- [ProjectSpace.cs:21-133](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L133)
- [ProjectManager.cs:23-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L150)

## Core Components
- WorkflowTemplate: Declarative state machine with states, transitions, terminal states, and role definitions.
- Transition: Defines condition/action pairs, priority, optional timeout, required roles, and metadata.
- WorkflowInstance: Runtime entity representing an active or completed workflow execution with state, tasks, outputs, timestamps, and metadata.
- WorkflowEngine: Orchestrates templates, instances, transitions, timeouts, role checks, persistence, and logs.
- WorkflowLog: Audit trail for each state transition.
- RoleDefinition: Role constraints (min/max counts) and status reporting.
- IWorkflowPlugin: Optional plugin hook to register templates and inject transitions.

Key responsibilities:
- Creation: Validate template, initialize instance, validate roles, persist.
- Progress: MarkProgress updates UpdatedAt and LastProgressAt.
- Transitions: Tick-driven evaluation of applicable transitions; one per tick.
- Timeouts: Block instance if no progress beyond configured days.
- Roles: Enforce RequiredRoles at transition time; notify via broadcast when missing.
- Persistence: Save instance and logs using ITimeStorage-backed IStorage.
- Querying: In-memory accessors for instances and logs; project-scoped queries.

**Section sources**
- [WorkflowTemplate.cs:19-102](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L102)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)
- [WorkflowInstance.cs:19-95](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L95)
- [WorkflowEngine.cs:85-233](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L85-L233)
- [WorkflowLog.cs:19-55](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L19-L55)
- [RoleDefinition.cs:96-188](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L188)
- [IWorkflowPlugin.cs:20-36](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L20-L36)

## Architecture Overview
The engine drives state transitions on a schedule via MainLoop. Each tick evaluates all active instances and attempts the highest-priority applicable transition. Role requirements are enforced against project role assignments. Timeouts block stalled instances. All changes are persisted and logged.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant WE as "WorkflowEngine"
participant TMPL as "WorkflowTemplate"
participant PROJ as "IProjectManager"
participant PS as "ProjectSpace"
participant ST as "ITimeStorage"
participant LOG as "WorkflowLog"
ML->>WE : "TickAsync()"
WE->>WE : "Get active instances (InProgress)"
loop For each instance
WE->>TMPL : "Find transitions from CurrentState"
WE->>WE : "Evaluate Condition(instance, serviceProvider)"
alt RequiredRoles set
WE->>PROJ : "GetProject(projectId)"
PROJ-->>WE : "ProjectSpace"
WE->>PS : "Read RoleAssignments"
WE->>WE : "CheckRequiredRoles(...)"
end
alt Condition met and roles satisfied
WE->>WE : "Update CurrentState + MarkProgress()"
WE->>WE : "Execute Action(instance, serviceProvider)"
WE->>ST : "SaveInstance(instance)"
WE->>LOG : "AddLog(transition)"
WE->>ST : "Persist log"
alt Terminal state reached
WE->>WE : "Set Status=Completed"
WE->>ST : "SaveInstance(instance)"
end
else Timeout check
WE->>WE : "CheckTimeoutAsync(instance, template)"
end
end
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [WorkflowEngine.cs:241-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L330)
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)
- [WorkflowEngine.cs:535-567](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L567)
- [IProjectManager.cs:21-162](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L162)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

## Detailed Component Analysis

### WorkflowInstance Lifecycle
- Creation:
  - Resolve template by name; throw if not found.
  - Initialize instance with project ID, template name, business key, initial state, and creator.
  - Non-blocking role pool validation; record status in metadata.
  - Persist instance immediately.
- State tracking:
  - CurrentState reflects current stage.
  - CurrentTaskIds link to TaskSystem for stage-specific work.
  - StageOutputs store JSON-like data keyed by stage.
- Progress monitoring:
  - MarkProgress updates UpdatedAt and LastProgressAt.
  - Used by transitions and actions to signal activity.
- Status transitions:
  - InProgress -> Completed when reaching terminal state.
  - Blocked when timeout exceeded.
- Metadata:
  - Extension fields for plugin use and runtime diagnostics.
  - Includes role validation results and notifications.

```mermaid
flowchart TD
Start(["CreateInstanceAsync"]) --> LoadTmpl["Load template by name"]
LoadTmpl --> TmplFound{"Template exists?"}
TmplFound -- No --> ThrowErr["Throw ArgumentException"]
TmplFound -- Yes --> NewInst["Initialize WorkflowInstance<br/>with InitialState"]
NewInst --> ValidateRoles["ValidateRolePoolForInstance(template, instance)"]
ValidateRoles --> Persist["SaveInstance(instance)"]
Persist --> ReturnInst["Return instance"]
```

**Diagram sources**
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)
- [WorkflowEngine.cs:132-193](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L132-L193)
- [WorkflowEngine.cs:535-546](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L546)

**Section sources**
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)
- [WorkflowEngine.cs:132-193](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L132-L193)
- [WorkflowInstance.cs:19-95](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L95)

### Tick-Driven Transitions and Timeouts
- TickAsync collects all InProgress instances and calls TryTransitionAsync for each.
- TryTransitionAsync:
  - Finds applicable transitions from CurrentState ordered by Priority.
  - Evaluates Condition asynchronously.
  - Enforces RequiredRoles via CheckRequiredRoles.
  - Executes Action, persists instance, logs transition.
  - If terminal state reached, sets Status to Completed and persists.
  - Otherwise, checks timeout via CheckTimeoutAsync.
- Timeout logic:
  - If LastProgressAt exceeds TimeoutDays for current transition, marks instance Blocked and records metadata.
  - Attempts curator notification and logs a Timeout event.

```mermaid
flowchart TD
Enter(["TryTransitionAsync(instance)"]) --> GetTmpl["Get template by instance.TemplateName"]
GetTmpl --> FindTrans["Filter transitions where FromState == CurrentState<br/>Order by Priority"]
FindTrans --> LoopT{"Any transitions?"}
LoopT -- No --> TimeoutCheck["CheckTimeoutAsync(instance, template)"]
LoopT -- Yes --> EvalCond["Evaluate Condition(instance, serviceProvider)"]
EvalCond --> CondMet{"Condition true?"}
CondMet -- No --> NextTrans["Next transition"]
NextTrans --> LoopT
CondMet -- Yes --> Roles{"RequiredRoles set?"}
Roles -- Yes --> RoleCheck["CheckRequiredRoles(...)"]
RoleCheck --> RoleOk{"Roles satisfied?"}
RoleOk -- No --> NextTrans
RoleOk -- Yes --> DoTransition["Set ToState, MarkProgress(), Execute Action()"]
DoTransition --> Persist["SaveInstance + AddLog"]
Persist --> Terminal{"Terminal state?"}
Terminal -- Yes --> SetCompleted["Status = Completed + SaveInstance"]
Terminal -- No --> Done(["Return"])
TimeoutCheck --> End(["End"])
```

**Diagram sources**
- [WorkflowEngine.cs:241-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L330)
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)

**Section sources**
- [WorkflowEngine.cs:241-330](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L330)
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)

### Role-Based Gating and Notifications
- RoleDefinitions define min/max staffing for functional roles.
- ValidateRoleAssignments checks project RoleAssignments against template RoleDefinitions.
- During transitions, CheckRequiredRoles enforces RequiredRoles:
  - Computes missing roles based on assigned beings and role constraints.
  - Records blocked status and missing roles in instance metadata.
  - Throttles broadcast notifications per transition (once per 24 hours).
  - Broadcasts via ChatSystem to project channel with localized message.

```mermaid
classDiagram
class RoleDefinition {
+string RoleName
+string Description
+int MinCount
+int MaxCount
+bool IsSatisfied(int assignedCount)
+RoleStaffingStatus GetStaffingStatus(int assignedCount)
+string GetStatusText(int assignedCount)
}
class WorkflowTemplate {
+string[] States
+Transition[] Transitions
+string[] TerminalStates
+Dictionary~string, RoleDefinition~ RoleDefinitions
+bool ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles)
}
class Transition {
+string TransitionName
+string FromState
+string ToState
+Func~Task~ Condition
+Func~Task~ Action
+int TimeoutDays
+int Priority
+string[] RequiredRoles
}
WorkflowTemplate --> RoleDefinition : "uses"
WorkflowTemplate --> Transition : "contains"
```

**Diagram sources**
- [RoleDefinition.cs:96-188](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L188)
- [WorkflowTemplate.cs:19-102](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L102)
- [Transition.cs:19-74](file://src/SiliconLife.Core/Workflow/Transition.cs#L19-L74)

**Section sources**
- [RoleDefinition.cs:96-188](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L96-L188)
- [WorkflowTemplate.cs:66-102](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L66-L102)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)

### Persistence and Querying
- Persistence:
  - SaveInstance writes instance JSON under a project-scoped path using IStorage.
  - AddLog persists transition logs under a logs directory.
- Querying:
  - GetInstance by ID.
  - GetProjectInstances returns active instances for a project, sorted by UpdatedAt.
  - GetAllInstances returns all instances sorted by UpdatedAt.
  - GetInstanceLogs and GetAllLogs provide audit trails.

```mermaid
sequenceDiagram
participant WE as "WorkflowEngine"
participant ST as "ITimeStorage"
WE->>ST : "Write('workflow/instances/{projectId}/{id}.json', instance)"
WE->>ST : "Write('workflow/logs/{instanceId}/{logId}.json', log)"
WE-->>Caller : "GetInstance(id)"
WE-->>Caller : "GetProjectInstances(projectId)"
WE-->>Caller : "GetAllInstances()"
WE-->>Caller : "GetInstanceLogs(instanceId)"
WE-->>Caller : "GetAllLogs()"
```

**Diagram sources**
- [WorkflowEngine.cs:535-567](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L567)
- [WorkflowEngine.cs:206-231](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L206-L231)
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

**Section sources**
- [WorkflowEngine.cs:535-567](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L535-L567)
- [WorkflowEngine.cs:206-231](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L206-L231)
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

### Relationship to Projects
- ProjectSpace holds RoleAssignments mapping role names to being GUIDs.
- ProjectManager can auto-create a workflow instance when a project is created with a workflow template name.
- WorkflowEngine reads project role assignments via IProjectManager to enforce role constraints.

```mermaid
sequenceDiagram
participant PM as "ProjectManager"
participant WE as "WorkflowEngine"
PM->>PM : "CreateProject(..., workflowTemplateName)"
alt Has workflow template and engine available
PM->>WE : "CreateInstanceAsync(projectId, templateName, businessKey, createdBy)"
WE-->>PM : "WorkflowInstance"
end
```

**Diagram sources**
- [ProjectManager.cs:52-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L52-L150)
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

**Section sources**
- [ProjectManager.cs:52-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L52-L150)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)

### Example Patterns and Status Transitions
- Code review example demonstrates multi-state flow with conditions/actions tied to task completion and metadata markers.
- Typical statuses:
  - InProgress: Active transitions possible.
  - Completed: Reached terminal state.
  - Blocked: Timeout exceeded or role gating prevents progression.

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
- [CodeReviewWorkflow.cs:31-263](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L31-L263)

**Section sources**
- [CodeReviewWorkflow.cs:31-263](file://src/SiliconLife.Core/Workflow/CodeReviewWorkflow.cs#L31-L263)

### Monitoring Approaches
- Use GetInstanceLogs and GetAllLogs to trace transitions and identify bottlenecks.
- Inspect instance metadata for role validation status, missing roles, and timeout details.
- Monitor UpdatedAt and LastProgressAt to detect stalls.
- Leverage MainLoop heartbeat and watchdog for overall system health.

**Section sources**
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)
- [WorkflowEngine.cs:206-231](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L206-L231)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)

## Dependency Analysis
- WorkflowEngine depends on:
  - ITimeStorage for persistence.
  - IServiceProvider to resolve IProjectManager and other services.
  - IProjectManager to read ProjectSpace and role assignments.
  - LocalizationManager and ChatSystem for notifications.
- MainLoop orchestrates periodic ticks that drive WorkflowEngine.TickAsync.
- ProjectManager integrates with WorkflowEngine to auto-create instances and provides role assignment APIs.

```mermaid
graph LR
ML["MainLoop"] --> WE["WorkflowEngine"]
WE --> IT["ITimeStorage"]
WE --> SP["IServiceProvider"]
SP --> IPM["IProjectManager"]
IPM --> PS["ProjectSpace"]
WE --> CHAT["ChatSystem"]
WE --> LOC["LocalizationManager"]
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)
- [IProjectManager.cs:21-162](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L162)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

**Section sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)
- [IProjectManager.cs:21-162](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L162)
- [ProjectSpace.cs:92-97](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L92-L97)

## Performance Considerations
- Tick frequency: MainLoop executes ticks periodically; ensure TickAsync remains efficient by minimizing heavy operations in Conditions/Actions.
- One transition per tick: Prevents cascading transitions within a single cycle; consider splitting long-running actions into background tasks.
- Concurrency: WorkflowEngine uses locks around collections; keep critical sections minimal.
- Storage writes: Batch or coalesce writes where possible; avoid excessive logging in hot paths.
- Role checks: Cache project role assignments if frequently accessed; throttle broadcasts to reduce messaging overhead.
- Timeouts: Tune TimeoutDays per transition to balance responsiveness and tolerance for slow external dependencies.
- Circuit breaker: MainLoop includes circuit breaker behavior for tick objects; leverage this to protect the system from failing components.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Instance stuck in InProgress:
  - Check logs for failed transitions and exceptions.
  - Verify Condition predicates and RequiredRoles satisfaction.
  - Inspect LastProgressAt and UpdatedAt to detect stalls.
- Blocked due to timeout:
  - Look for metadata entries indicating TimeoutAt and TimeoutState.
  - Ensure actions call MarkProgress regularly.
- Role gating blocking transitions:
  - Review MissingRoles and BlockedTransition in metadata.
  - Assign beings to required roles via ProjectManager.AssignRole.
- Recovery strategies:
  - Update instance metadata to satisfy conditions (e.g., mark merge completion).
  - Adjust role assignments to meet RequiredRoles.
  - Resume by allowing next tick to evaluate transitions again.
- Debugging techniques:
  - Use GetInstanceLogs and GetAllLogs to reconstruct timeline.
  - Enable detailed logging in transitions and actions.
  - Monitor MainLoop heartbeat and watchdog events for system health.

**Section sources**
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)
- [WorkflowEngine.cs:390-444](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L390-L444)
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)

## Conclusion
The workflow instance lifecycle is built around a robust, tick-driven state machine with strong observability and persistence. Templates define clear state transitions, while the engine enforces role-based gating and timeout policies. Projects integrate seamlessly through role assignments and auto-instance creation. With comprehensive logging and metadata, operators can monitor, troubleshoot, and recover workflows effectively.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- CreateInstanceAsync(projectId, templateName, businessKey, createdBy): Creates and persists a new instance.
- GetInstance(instanceId): Retrieves an instance by ID.
- GetProjectInstances(projectId): Lists active instances for a project.
- GetAllInstances(): Lists all instances.
- GetInstanceLogs(instanceId): Returns transition logs for an instance.
- GetAllLogs(): Returns all transition logs.

**Section sources**
- [WorkflowEngine.cs:92-125](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L92-L125)
- [WorkflowEngine.cs:198-231](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L198-L231)
- [WorkflowEngine.cs:504-526](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L504-L526)