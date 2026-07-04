# Tool Permissions and Security

<cite>
**Referenced Files in This Document**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)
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
This document explains the tool permissions and security model, focusing on action-level control for tools. It covers how actions are declared and enforced, how per-being and project-level configurations combine to determine effective permissions, and how this integrates with the broader permission system (curator vs non-curator roles, capability-based access control, and audit logging). Practical guidance is provided for securing sensitive tools, implementing custom permission checks, and handling permission denials gracefully.

## Project Structure
The tool permission subsystem spans core tooling, configuration models, helpers, and the general permission framework:
- Action declaration and enforcement live in the Tools layer.
- Configuration and merging logic provide a blacklist-driven approach for fine-grained control.
- The broader PermissionManager orchestrates external access decisions using callbacks, user prompts, ACLs, and caching.
- Audit logging records all permission decisions.

```mermaid
graph TB
subgraph "Tools Layer"
TAA["ToolActionAttribute"]
TM["ToolManager"]
DT["DiskTool"]
NT["NetworkTool"]
PT["PermissionTool"]
end
subgraph "Permissions Config"
TAPC["ToolActionPermissionConfig"]
TAPH["ToolActionPermissionHelper"]
end
subgraph "General Permission System"
PM["PermissionManager"]
GACL["GlobalACL"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
PR["PermissionResult"]
PTYPE["PermissionType"]
AUD["AuditLogger"]
end
subgraph "Web API"
TPCTRL["ToolPermissionController"]
end
DT --> TAA
NT --> TAA
PT --> TAA
TM --> TAA
TM --> TAPC
TM --> TAPH
PM --> GACL
PM --> IPCB
PM --> IPAH
PM --> AUD
PM --> PR
PM --> PTYPE
TPCTRL --> TM
TPCTRL --> TAPC
```

**Diagram sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)

## Core Components
- ToolActionAttribute: Declares the set of valid actions for a tool class. Used by the tool manager to filter schemas and enforce runtime checks.
- ToolActionPermissionConfig: Blacklist-style configuration mapping tool names to sets of disabled actions. Provides helper methods to check allow/deny status and manage entries.
- ToolActionPermissionHelper: Merges global (being-level) and project-level configs into an effective config; computes effective permissions given a being and optional project context.
- ToolManager: Discovers tools, builds parameter schemas, filters action enums based on permissions, and enforces action-level checks at execution time.
- PermissionManager: Orchestrates broader permission decisions via frequency cache, domain-specific callback, curator/user prompt path, or GlobalACL fallback. Logs decisions to AuditLogger.
- GlobalACL: Prefix-matching rule table shared across beings, persisted to storage.
- IPermissionCallback / IPermissionAskHandler: Interfaces for domain-specific rules and user prompting.
- PermissionResult / PermissionType: Three-state decision result and typed categories including ToolAction.
- AuditLogger: Persists and queries permission decisions with timestamps.

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Architecture Overview
The tool permission model sits alongside the general permission system:
- At schema generation time, ToolManager filters out disabled actions from the “action” enum so AI clients only see allowed options.
- At execution time, ToolManager validates that the requested action is permitted under the effective (merged) permissions.
- Broader external access (network, file, command, data, function, tool action) is governed by PermissionManager, which consults caches, callbacks, user prompts (for curators), and ACLs, then logs outcomes.

```mermaid
sequenceDiagram
participant Client as "AI Client"
participant TM as "ToolManager"
participant Helper as "ToolActionPermissionHelper"
participant Being as "SiliconBeingBase"
participant Proj as "ProjectSpace"
participant Tool as "ITool"
Client->>TM : GetToolDefinitions(scenario, beingId, permissions)
TM->>TM : FilterActionEnum(schema, declaredActions, permissions)
TM-->>Client : Definitions with filtered action enums
Client->>TM : ExecuteTool(name, parameters, being, projectId)
TM->>Helper : GetEffectivePermissions(being, projectId)
Helper->>Being : Read ToolActionPermissions
alt projectId present
Helper->>Proj : GetProject(projectId)
Proj-->>Helper : ProjectSpace.ToolActionPermissions
end
Helper-->>TM : Effective merged config
TM->>TM : IsActionAllowed(toolName, actionName, effective)
alt Allowed
TM->>Tool : Execute(callerId, params)
Tool-->>TM : ToolResult
TM-->>Client : ToolResult
else Denied
TM-->>Client : Failed("not allowed")
end
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)

## Detailed Component Analysis

### ToolActionAttribute
Purpose:
- Declares the enumerated actions supported by a tool.
- Enables schema filtering and runtime enforcement.

Key behaviors:
- Attribute applied at the tool class level.
- Actions array maps directly to the “action” parameter’s enum values in the tool schema.

Usage examples:
- DiskTool declares many file operations as actions.
- NetworkTool declares HTTP methods as actions.
- PermissionTool declares administrative actions.

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

### ToolActionPermissionConfig
Purpose:
- Blacklist configuration of disabled actions per tool.
- Backward compatible: empty config means all actions allowed.

API highlights:
- DisabledActions map: tool name → set of disabled actions.
- IsActionDisabled / IsActionAllowed for quick checks.
- DisableAction / EnableAction to mutate state.
- GetRestrictedToolNames to enumerate affected tools.

Complexity:
- Lookup O(1) average due to HashSet.
- Mutation operations are O(1) average.

**Section sources**
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)

### ToolActionPermissionHelper
Purpose:
- Computes effective permissions by merging global (being-level) and project-level configs.
- Merge rule: union of restrictions — project cannot override global to allow something globally denied.

Key methods:
- MergePermissions(global, project) → new config with combined disabled actions.
- GetEffectivePermissions(being, projectId) → resolves project-level config via ServiceLocator and merges.

Design notes:
- If no project context, returns being’s global config (or empty if null).
- Ensures consistent enforcement even when schemas are cached.

**Section sources**
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)

### ToolManager
Responsibilities:
- Registers and scans tools.
- Builds parameter schemas and filters action enums based on permissions.
- Enforces action-level checks at execution time using effective permissions.

Important flows:
- Schema filtering: removes disabled actions from the “action” enum; skips entire tool if all actions are disabled.
- Execution validation: merges global + project permissions when projectId is provided; denies if action not allowed.

Integration points:
- Uses ToolActionAttribute to discover declared actions.
- Uses ToolActionPermissionHelper to compute effective permissions.
- Records tool executions to memory for observability.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Integration with the General Permission System
PermissionManager coordinates broader access decisions:
- Priority chain:
  1) Frequency cache (fast-path for frequent decisions).
  2) Domain-specific IPermissionCallback.
  3) Curator vs non-curator branching:
     - Curator: prompts user via IPermissionAskHandler.
     - Non-curator: falls back to GlobalACL prefix rules; default deny if no match.
- All decisions are logged via AuditLogger.

Curator vs non-curator:
- Curator beings can trigger interactive prompts for uncertain requests.
- Non-curator beings rely on static ACL rules and default deny.

Capability-based access control:
- PermissionType includes ToolAction among others (NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
- GlobalACL provides prefix-based allow/deny rules for resources.

Audit logging:
- AuditLogger persists decisions with timestamps and supports querying by time range.

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

### Web UI and API for Tool Permissions
ToolPermissionController exposes endpoints to:
- List tool action matrices for a being (including enabled/disabled states).
- Update being-level tool action permissions.
- Provide templates for quick application.

It uses ToolManager to enumerate tools and declared actions, and ToolActionPermissionConfig to evaluate enable/disable status.

**Section sources**
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)

## Dependency Analysis
Relationships between components:
- ToolManager depends on ToolActionAttribute, ToolActionPermissionConfig, and ToolActionPermissionHelper.
- ToolActionPermissionHelper depends on SiliconBeingBase and ProjectSpace (via ServiceLocator).
- PermissionManager depends on GlobalACL, IPermissionCallback, IPermissionAskHandler, and AuditLogger.
- Tools like DiskTool, NetworkTool, and PermissionTool declare actions via ToolActionAttribute.

```mermaid
classDiagram
class ToolActionAttribute {
+string[] Actions
}
class ToolActionPermissionConfig {
+Dictionary~string,HashSet~string~~ DisabledActions
+IsActionDisabled(toolName, actionName) bool
+IsActionAllowed(toolName, actionName) bool
+DisableAction(toolName, actionName) void
+EnableAction(toolName, actionName) void
+GetRestrictedToolNames() string[]
}
class ToolActionPermissionHelper {
+MergePermissions(global, project) ToolActionPermissionConfig
+GetEffectivePermissions(being, projectId) ToolActionPermissionConfig
}
class ToolManager {
+GetToolDefinitions(...)
+ExecuteTool(...)
+IsActionAllowed(...)
+GetDeclaredActions(...)
}
class DiskTool
class NetworkTool
class PermissionTool
class PermissionManager {
+CheckPermission(...)
+EvaluatePermission(...)
}
class GlobalACL
class IPermissionCallback
class IPermissionAskHandler
class AuditLogger
ToolManager --> ToolActionAttribute : "reads"
ToolManager --> ToolActionPermissionConfig : "uses"
ToolManager --> ToolActionPermissionHelper : "uses"
DiskTool ..|> ToolActionAttribute
NetworkTool ..|> ToolActionAttribute
PermissionTool ..|> ToolActionAttribute
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionCallback : "evaluates"
PermissionManager --> IPermissionAskHandler : "prompts"
PermissionManager --> AuditLogger : "logs"
```

**Diagram sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

## Performance Considerations
- Blacklist lookups are O(1) average due to HashSet usage in ToolActionPermissionConfig.
- Schema filtering creates shallow copies of dictionaries and arrays; keep action lists concise to minimize overhead.
- Effective permission computation merges two configs once per execution when projectId is provided; consider caching effective results per being+project pair if needed.
- PermissionManager’s frequency cache reduces repeated user prompts and callback evaluations for high-frequency decisions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool appears but all actions are hidden:
  - Cause: All declared actions are disabled for the being/project.
  - Resolution: Adjust ToolActionPermissionConfig to enable required actions or remove project-level overrides.
- Action allowed in schema but denied at runtime:
  - Cause: Stale schema or missing project context during execution.
  - Resolution: Ensure ExecuteTool is called with projectId so effective permissions are merged; refresh tool definitions after updating permissions.
- Unexpected broad denial for non-curators:
  - Cause: No matching GlobalACL rule; default deny applies.
  - Resolution: Add appropriate ACL rules for the resource prefix and permission type.
- Curator prompts not appearing:
  - Cause: No IPermissionAskHandler configured.
  - Resolution: Register an ask handler implementation for curator beings.
- Auditing gaps:
  - Cause: AuditLogger not persisted or storage unavailable.
  - Resolution: Ensure AuditLogger is constructed with ITimeStorage and verify write permissions.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Conclusion
The tool permission model provides precise, action-level control through declarative attributes, configurable blacklists, and effective permission merging across being and project scopes. It integrates seamlessly with the broader permission system, supporting curator interactivity, capability-based ACLs, and comprehensive audit logging. By following least-privilege principles and leveraging templates and APIs, administrators can secure sensitive tools while maintaining flexibility for legitimate use cases.