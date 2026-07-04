# Practical Examples and Tutorials

<cite>
**Referenced Files in This Document**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [21-WorkflowTemplate Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [TravelCodeWikiPublishWorkflow.cs](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs)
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
10. Appendices

## Introduction
This document provides step-by-step tutorials and practical examples for implementing workflows in the project, using PluginDemo as a starting point and TravelCodeWiki publish workflow as a real-world example. It covers:
- Creating basic workflow templates
- Assigning roles and enforcing role-based gating
- Implementing transition logic with conditions and actions
- Integrating workflows with silicon beings and external systems
- Testing and debugging strategies

The goal is to help you build robust, testable workflows that coordinate silicon beings across projects and integrate with task systems and chat channels.

## Project Structure
Workflows are implemented as template-driven state machines. Plugins can register new templates and inject transitions into existing ones. The engine drives transitions on a tick schedule, checks role requirements, persists instances and logs, and integrates with project tasks and chat.

```mermaid
graph TB
subgraph "Core Workflow"
WE["WorkflowEngine"]
WT["WorkflowTemplate"]
TR["Transition"]
RI["RoleDefinition"]
WI["WorkflowInstance"]
WL["WorkflowLog"]
WTK["WorkflowTickObject"]
end
subgraph "Plugins (Examples)"
P05["05-WorkflowPlugin<br/>Plugin.cs"]
P21["21-WorkflowTemplate<br/>Plugin.cs"]
end
subgraph "Real-World Example"
TCW["TravelCodeWikiPublishWorkflow.cs"]
end
P05 --> WE
P21 --> WE
TCW --> WE
WE --> WT
WT --> TR
WT --> RI
WE --> WI
WE --> WL
WTK --> WE
```

**Diagram sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)

## Core Components
- WorkflowEngine: Manages templates and instances, executes Tick-driven transitions, validates roles, persists data, and emits logs.
- WorkflowTemplate: Declares states, terminal states, transitions, roles, and metadata.
- Transition: Defines condition/action delegates, priority, timeout, required roles, and metadata.
- RoleDefinition: Encapsulates staffing constraints (min/max), status helpers, and localized status text.
- WorkflowInstance: Tracks current state, stage outputs, tasks, timestamps, and metadata.
- IWorkflowPlugin: Allows plugins to register templates and inject transitions into existing templates.
- WorkflowLog: Records state transitions for auditing.
- WorkflowTickObject: Drives WorkflowEngine.TickAsync() at a regular interval.

Key responsibilities:
- Template registration and lookup
- Instance lifecycle management
- Transition evaluation and execution
- Role validation and notifications
- Timeout handling and blocking
- Persistence and logging

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)

## Architecture Overview
The workflow system follows a template-driven state machine pattern. Plugins contribute templates and optional transitions. The engine evaluates applicable transitions per instance, enforces role constraints, executes actions, and persists results. A tick object periodically triggers evaluation.

```mermaid
sequenceDiagram
participant Tick as "WorkflowTickObject"
participant Engine as "WorkflowEngine"
participant Template as "WorkflowTemplate"
participant Inst as "WorkflowInstance"
participant Roles as "ProjectSpace.Roles"
participant Chat as "ChatSystem"
participant Storage as "ITimeStorage"
Tick->>Engine : TickAsync()
Engine->>Inst : Get active instances
loop For each instance
Engine->>Template : Find applicable transitions
Engine->>Inst : Evaluate Condition(instance, serviceProvider)
alt Condition met
Engine->>Roles : Check RequiredRoles
alt Roles satisfied
Engine->>Inst : Update CurrentState + MarkProgress()
Engine->>Inst : Execute Action(instance, serviceProvider)
Engine->>Storage : SaveInstance(instance)
Engine->>Engine : AddLog(...)
Engine->>Engine : If Terminal -> Set Completed
else Roles missing
Engine->>Chat : Broadcast role insufficiency (throttled)
Engine->>Inst : Record blocked info
end
else Condition not met
Engine-->>Engine : Skip transition
end
end
Engine->>Engine : CheckTimeoutAsync(instance, template)
```

**Diagram sources**
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)
- [WorkflowEngine.cs:235-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L235-L380)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)

## Detailed Component Analysis

### Tutorial 1: Basic Workflow Template Creation (PluginDemo 05)
Goal: Create a simple approval workflow and extend an existing one via injection.

Steps:
1. Implement IWorkflowPlugin alongside IPlugin.
2. In RegisterTemplates(), define a new template with states, terminal states, roles, and transitions.
3. In InjectTransitions(), add a fast-track transition to an existing template based on metadata flags.

Highlights:
- States: Submitted → Reviewing → Approved/Rejected
- Roles: Screener with min/max counts
- Transitions: Auto-transition when roles satisfied; conditional approvals/rejections
- Injection: Adds FastTrack from Draft to Approved if trusted author flag present

Practical tips:
- Use Priority to control multi-transition competition
- Store stage outputs in StageOutputs for auditability
- Use Metadata to pass business context between stages

**Section sources**
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [IWorkflowPlugin.cs:1-37](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs#L1-L37)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)

### Tutorial 2: Complete Business Workflow (PluginDemo 21)
Goal: Build a full “PluginOnboarding” workflow with multiple stages, timeouts, and cross-stage role gating.

Steps:
1. Define states: Submitted → Screening → Testing → Approved/Rejected
2. Define roles: Screener and Tester with staffing constraints
3. Add transitions:
   - BeginScreening: Requires Screener; validates submission fields
   - PassScreening/FailScreening: Based on screening result
   - ApprovePlugin: Requires Screener again; checks test coverage threshold
   - FailTesting: Rejects if tests fail
4. Inject expedited review into CodeReview by adding a high-priority transition when urgent flag is set

Best practices:
- Use RequiredRoles to enforce role-based gates declaratively
- Use TimeoutDays to detect stale stages and mark Blocked
- Persist rich metadata for diagnostics and UI display

**Section sources**
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [WorkflowEngine.cs:384-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L384-L495)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)

### Real-World Example: TravelCodeWiki Publish Workflow
Goal: Orchestrate a 7-step publishing pipeline with error handling and rework loops.

Flow overview:
- Main path: DataImport → POIClassify → CodeAssign → ContentCreation → Translation → WikiPublish → Published
- Error path: Any stage failure → Rejected → Rework → Return to original stage
- Roles: POIClassifier, CodeAssigner, ContentWriter, Translator
- Task integration: Each stage creates tasks and tracks completion/failure via TaskSystem

Implementation highlights:
- CreateTemplate() defines all states, roles, and transitions
- Conditions check TaskSystem for completion or failure of stage-specific tasks
- Actions create tasks, assign executors via round-robin from role pool, and notify via broadcast channel
- Rework flow records target state and returns to it after rework tasks complete

```mermaid
flowchart TD
Start(["Start"]) --> DI["DataImport"]
DI --> PC["POIClassify"]
PC --> CA["CodeAssign"]
CA --> CC["ContentCreation"]
CC --> TL["Translation"]
TL --> WP["WikiPublish"]
WP --> PUB["Published"]
PC -.fail.-> REJ["Rejected"]
CA -.fail.-> REJ
CC -.fail.-> REJ
TL -.fail.-> REJ
WP -.fail.-> REJ
REJ --> RW["Rework"]
RW --> PC
RW --> CA
RW --> CC
RW --> TL
RW --> WP
```

**Diagram sources**
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)

**Section sources**
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)

### Class Diagram: Workflow Core Types
```mermaid
classDiagram
class WorkflowTemplate {
+string Name
+string Description
+string[] States
+Transition[] Transitions
+string[] TerminalStates
+Dictionary~string, RoleDefinition~ RoleDefinitions
+Dictionary~string, object~ Metadata
+InitialState string
+ValidateRoleAssignments(roleAssignments, out unsatisfiedRoles) bool
}
class Transition {
+string TransitionName
+string FromState
+string ToState
+Condition Func
+Action Func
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
class WorkflowEngine {
+RegisterTemplate(template) void
+CreateInstanceAsync(projectId, templateName, businessKey, createdBy) Task~WorkflowInstance~
+GetInstance(id) WorkflowInstance?
+GetProjectInstances(projectId) WorkflowInstance[]
+GetAllInstances() WorkflowInstance[]
+TickAsync() Task
+GetInstanceLogs(instanceId) WorkflowLog[]
+GetAllLogs() WorkflowLog[]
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
WorkflowEngine --> WorkflowTemplate : "uses"
WorkflowEngine --> WorkflowInstance : "manages"
WorkflowEngine --> WorkflowLog : "records"
WorkflowTemplate --> Transition : "contains"
WorkflowTemplate --> RoleDefinition : "declares"
```

**Diagram sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [RoleDefinition.cs:1-189](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs#L1-L189)
- [WorkflowInstance.cs:1-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L1-L96)
- [WorkflowLog.cs:1-56](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs#L1-L56)

## Dependency Analysis
- PluginDemo examples depend on core workflow types to define templates and transitions.
- TravelCodeWikiPublishWorkflow depends on TaskSystem and ChatSystem through service provider and ServiceLocator for task creation and notifications.
- WorkflowEngine depends on ITimeStorage for persistence and IServiceProvider for services like IProjectManager and ChatSystem.

```mermaid
graph LR
P05["05-WorkflowPlugin"] --> CORE["Core Workflow Types"]
P21["21-WorkflowTemplate"] --> CORE
TCW["TravelCodeWikiPublishWorkflow"] --> CORE
CORE --> Storage["ITimeStorage"]
CORE --> Services["IServiceProvider"]
TCW --> Tasks["TaskSystem"]
TCW --> Chat["ChatSystem"]
```

**Diagram sources**
- [05-WorkflowPlugin Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)

**Section sources**
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)

## Performance Considerations
- Keep Transition.Condition and Action lightweight; avoid heavy I/O inside hot paths.
- Prefer declarative RequiredRoles to minimize custom checks.
- Use TimeoutDays to prevent long-running stuck states; monitor Blocked instances.
- Throttle broadcasts (already implemented) to reduce noise.
- Batch operations where possible; persist only necessary changes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Workflow cannot start: Ensure template exists and initial state is defined; verify project has a bound template.
- State transitions not executing: Confirm Tick is running; check logs for exceptions in TryTransitionAsync; validate conditions and role assignments.
- Role assignment failures: Verify beings are assigned to roles; use role pool validation messages and broadcast notices.
- Timeouts and blocked states: Inspect LastProgressAt and TimeoutDays; clear blockers by completing tasks or assigning roles.
- Integration problems: Validate TaskSystem availability and ChatSystem connectivity; ensure service provider resolves correctly.

Useful tools:
- Logs: Access via WorkflowEngine logs and file-based logs.
- Debugging: Run in Debug configuration; attach debugger to process.
- Web UI: Monitor workflow instances, logs, and role assignments.

**Section sources**
- [WorkflowEngine.cs:235-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L235-L380)
- [WorkflowEngine.cs:384-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L384-L495)
- [WorkflowTickObject.cs:1-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L1-L55)

## Conclusion
You now have practical steps to implement workflows from simple templates to complex pipelines. Use PluginDemo examples to learn patterns, then apply them to real-world scenarios like TravelCodeWiki publishing. Focus on clear state design, robust conditions/actions, role-based gating, and thorough logging for maintainability and observability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Step-by-Step Checklist
- Define template: states, terminal states, roles, metadata
- Add transitions: name, from/to, priority, timeout, required roles, condition, action
- Test conditions: ensure they read metadata and external systems safely
- Validate roles: confirm role pool satisfies min/max constraints
- Integrate tasks: create tasks per stage and track completion/failure
- Notify stakeholders: broadcast role assignments and block reasons
- Persist and log: rely on engine’s SaveInstance and AddLog

**Section sources**
- [WorkflowTemplate.cs:1-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L1-L103)
- [Transition.cs:1-75](file://src/SiliconLife.Core/Workflow/Transition.cs#L1-L75)
- [WorkflowEngine.cs:1-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L1-L571)

### Appendix B: Common Patterns
- Auto-transition on role satisfaction: set RequiredRoles and simple Condition(true)
- Conditional gating: use metadata flags and thresholds (e.g., coverage percentage)
- Cross-stage role checks: require roles even in later stages (e.g., final approval)
- Rework loops: record target state and return after rework tasks complete
- Round-robin executor selection: distribute load evenly among role members

**Section sources**
- [21-WorkflowTemplate Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)
- [TravelCodeWikiPublishWorkflow.cs:1-697](file://src/TravelCodeWikiWithAI/TravelCodeWikiWithAIWorkflow/TravelCodeWikiPublishWorkflow.cs#L1-L697)