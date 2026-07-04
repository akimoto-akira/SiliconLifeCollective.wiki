# Configuration and Settings Controllers

<cite>
**Referenced Files in This Document**
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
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
This document explains the configuration and permission management controllers that power application settings, access control, and tool-specific permissions:
- ConfigController: Application settings UI and API for dynamic updates with strong validation and type-safe persistence.
- PermissionController: Global ACL management and dynamic permission callback code editing per being.
- ToolPermissionController: Fine-grained tool action permissions at both being-level and project-level, including templates and bulk operations.

It covers configuration validation, permission hierarchy, audit logging, dynamic updates, permission inheritance, bulk operations, security implications, and input validation best practices.

## Project Structure
The relevant components are organized under Web controllers and core services:
- Web controllers handle HTTP routing, request parsing, validation, and responses.
- Core services provide configuration storage, permission evaluation, and audit logging.

```mermaid
graph TB
subgraph "Web Layer"
CC["ConfigController"]
PC["PermissionController"]
TPC["ToolPermissionController"]
AC["AuditController"]
end
subgraph "Core Services"
CFG["Config (singleton)"]
PM["PermissionManager"]
AL["AuditLogger"]
end
subgraph "Data Models"
ACD["AppConfigData"]
end
CC --> CFG
CFG --> ACD
PC --> PM
TPC --> PM
PC --> AL
TPC --> AL
AC --> AL
```

**Diagram sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [ToolPermissionController.cs:41-58](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L41-L58)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)

**Section sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [ToolPermissionController.cs:41-58](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L41-L58)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)

## Core Components
- ConfigController
  - Serves a configuration page and exposes endpoints to save individual properties and AI client options.
  - Validates incoming values against target property types and persists changes via Config.Instance.SaveConfig().
  - Supports dynamic discovery of AI clients and their config keys/options.
- PermissionController
  - Provides a UI and API to list and save global ACL rules for a specific being.
  - Allows saving custom permission callback code with compile-time validation and runtime replacement.
- ToolPermissionController
  - Manages tool action permissions at being-level and project-level.
  - Offers preset templates and bulk application across multiple beings.
  - Enforces strict validation against declared tool actions.

**Section sources**
- [ConfigController.cs:67-271](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L67-L271)
- [PermissionController.cs:105-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L280)
- [ToolPermissionController.cs:87-206](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L87-L206)

## Architecture Overview
End-to-end flows for configuration and permissions:

```mermaid
sequenceDiagram
participant Client as "Client"
participant CC as "ConfigController"
participant CFG as "Config"
participant ACD as "AppConfigData"
Client->>CC : POST /config/save {key,value}
CC->>CC : Validate key/type/value
CC->>ACD : Set property value
CC->>CFG : SaveConfig()
CFG-->>CC : Persisted
CC-->>Client : {success : true}
```

```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "PermissionController"
participant PM as "PermissionManager"
participant DCL as "DynamicBeingLoader"
participant BL as "BeingManager"
Client->>PC : GET /api/permissions/list?beingId=...
PC->>PM : GetGlobalAcl()
PM-->>PC : Rules[]
PC-->>Client : JSON rules
Client->>PC : POST /api/permissions/save?beingId=... {code}
PC->>DCL : CompilePermissionCallback(code)
DCL-->>PC : CompilationResult
alt success
PC->>DCL : SavePermissionCallback(beingId, Storage, code)
PC->>BL : ReplacePermissionCallback(beingId, compiledType)
PC-->>Client : {success : true}
else failure
PC-->>Client : {success : false,error,...}
end
```

```mermaid
sequenceDiagram
participant Client as "Client"
participant TPC as "ToolPermissionController"
participant BM as "BeingManager"
participant TM as "ToolManager"
participant LOG as "AuditLogger"
Client->>TPC : PUT /api/beings/tool-permissions?beingId=... {disabledActions}
TPC->>BM : GetBeing(beingId)
TPC->>TM : GetAllDeclaredActions()
TPC->>TPC : FilterDisabledActions(...)
TPC->>BM : Update ToolActionPermissions + SaveState()
TPC->>LOG : Info("Updated tool action permissions")
TPC-->>Client : {success : true, ignoredActions}
```

**Diagram sources**
- [ConfigController.cs:67-271](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L67-L271)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)
- [ToolPermissionController.cs:165-206](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L165-L206)

## Detailed Component Analysis

### ConfigController
Responsibilities:
- Render configuration UI grouped by attributes and localized labels.
- Accept single-property updates with robust type conversion and validation.
- Support AI client configuration via dynamic metadata and option retrieval.
- Provide directory browsing helper for path-based settings.

Key behaviors:
- Route handling for index, save, browse, and AI options endpoints.
- Property reflection on AppConfigData with attribute-driven grouping and display names.
- Type-safe parsing for primitives, enums, Guid, TimeSpan, DateTime, directories, lists, dictionaries.
- Special handling for AIConfig dictionary filtering based on selected client’s supported keys.
- Dynamic discovery of available AI clients and their config key options.

Validation and safety:
- Rejects unknown or non-writable properties.
- Returns detailed error messages for invalid conversions.
- Filters AIConfig to only accepted keys for the active client.
- Persists changes atomically through Config.Instance.SaveConfig().

Examples:
- Dynamic configuration update:
  - Endpoint: POST /config/save
  - Body: { "key": "WebPort", "value": "8081" }
  - Behavior: Parses int, sets property, saves config.
- AI client option dropdown:
  - Endpoint: GET /config/aioptions?key=model&clientType=OllamaClient
  - Behavior: Returns allowed options for the specified key and client.

Security considerations:
- Only whitelisted properties from AppConfigData can be updated.
- AIConfig is filtered to supported keys; arbitrary keys are rejected.
- Directory browsing is read-only and safe-guarded against missing paths.

**Section sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [ConfigController.cs:67-271](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L67-L271)
- [ConfigController.cs:273-297](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L273-L297)
- [ConfigController.cs:305-487](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L305-L487)
- [ConfigController.cs:550-598](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L550-L598)
- [ConfigController.cs:623-696](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L623-L696)
- [ConfigController.cs:698-768](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L698-L768)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)

### PermissionController
Responsibilities:
- Serve a permissions management page for a given being.
- List current global ACL rules.
- Save custom permission callback code with compilation and security checks.

Key behaviors:
- Index validates beingId and loads existing callback code if present; otherwise renders default template.
- GetList returns all ACL rules for the being’s PermissionManager.
- Save performs:
  - Input validation (beingId, code presence).
  - Optional deletion of custom callback when code is empty.
  - Compile-time validation before persisting.
  - Security scan during save.
  - Runtime replacement of the callback for the being.

Permission hierarchy and inheritance:
- Global ACL provides baseline allow/deny rules.
- Custom IPermissionCallback can override behavior per request.
- AskUser flow integrates with user decision handlers.

Audit logging:
- Permission decisions are logged via AuditLogger with result and reason.

Examples:
- List permissions:
  - GET /api/permissions/list?beingId={guid}
- Save custom callback:
  - POST /api/permissions/save?beingId={guid}
  - Body: { "code": "..." }

Security considerations:
- Code is compiled and scanned before saving.
- Empty code removes custom callback, reverting to defaults.
- Errors return structured messages without leaking internals.

**Section sources**
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [PermissionController.cs:45-101](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L45-L101)
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

### ToolPermissionController
Responsibilities:
- Manage tool action permissions at two scopes:
  - Being-level: per-being disabled actions.
  - Project-level: unified disabled actions for all beings in a project.
- Provide preset templates and bulk apply functionality.
- Validate inputs against declared tool actions.

Key behaviors:
- GET /api/beings/tool-permissions?beingId=... returns matrix of tools/actions and enabled status.
- PUT /api/beings/tool-permissions?beingId=... updates disabled actions after validation.
- Templates:
  - GET /api/beings/tool-permissions/templates lists presets.
  - POST /api/beings/tool-permissions/apply-template applies to one or many beings.
- Project-level:
  - GET/PUT /api/projects/{id}/tool-permissions manages project-wide restrictions.
  - Effective permissions = union of being-level and project-level disabled actions.

Validation and safety:
- All submitted tool/action pairs are validated against declared actions; invalid entries are ignored and reported.
- Template definitions are dynamically generated from declared actions to avoid drift.
- Changes are persisted to state and logged.

Examples:
- Bulk apply template:
  - POST /api/beings/tool-permissions/apply-template
  - Body: { "templateId": "chat_only", "beingIds": ["uuid1","uuid2"] }
- Update being-level permissions:
  - PUT /api/beings/tool-permissions?beingId={guid}
  - Body: { "disabledActions": { "disk": ["write_file"], "network": ["POST"] } }

Security considerations:
- Strict validation prevents enabling/disabling undeclared actions.
- Logging captures updates for auditability.

**Section sources**
- [ToolPermissionController.cs:41-58](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L41-L58)
- [ToolPermissionController.cs:87-158](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L87-L158)
- [ToolPermissionController.cs:165-206](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L165-L206)
- [ToolPermissionController.cs:211-248](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L211-L248)
- [ToolPermissionController.cs:254-312](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L254-L312)
- [ToolPermissionController.cs:319-446](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L319-L446)
- [ToolPermissionController.cs:507-549](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L507-L549)
- [ToolPermissionController.cs:559-628](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L559-L628)
- [ToolPermissionController.cs:630-693](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L630-L693)

## Dependency Analysis
High-level dependencies between controllers and core services:

```mermaid
classDiagram
class ConfigController {
+Handle()
+Save()
+GetAIConfigOptions()
}
class PermissionController {
+Handle()
+GetList()
+Save()
}
class ToolPermissionController {
+Handle()
+GetBeingToolPermissions()
+UpdateBeingToolPermissions()
+ApplyTemplate()
+GetProjectToolPermissions()
+UpdateProjectToolPermissions()
}
class Config {
+Instance
+Data
+SaveConfig()
}
class PermissionManager {
+GlobalAcl
+ReplacePermissionCallback()
}
class AuditLogger {
+Log()
+Query()
}
class AppConfigData
ConfigController --> Config : "reads/writes"
ConfigController --> AppConfigData : "reflects properties"
PermissionController --> PermissionManager : "lists/saves callbacks"
ToolPermissionController --> PermissionManager : "uses being/project permissions"
PermissionController --> AuditLogger : "logs decisions"
ToolPermissionController --> AuditLogger : "logs updates"
```

**Diagram sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [ToolPermissionController.cs:41-58](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L41-L58)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)

**Section sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [ToolPermissionController.cs:41-58](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs#L41-L58)
- [Config.cs:32-84](file://src/SiliconLife.Core/Config/Config.cs#L32-L84)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [AppConfigData.cs:23-80](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L80)

## Performance Considerations
- Reflection usage in ConfigController should be limited to initialization and save paths; caching discovered metadata (e.g., AI client options) can reduce overhead.
- ToolPermissionController queries tool declarations once per operation; consider memoizing declared actions within a request scope if needed.
- Bulk template application iterates over multiple beings; ensure SaveState calls are efficient and batch-friendly where possible.
- AuditLogger writes to time-indexed storage; ensure storage backend is tuned for high write throughput.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid configuration key or type mismatch:
  - Symptom: Save fails with conversion error message.
  - Resolution: Verify property name exists in AppConfigData and value matches expected type.
- AI client not found or unsupported keys:
  - Symptom: Options endpoint returns factory not found or empty options.
  - Resolution: Ensure selected client type is discoverable and keys match IAIClientFactory metadata.
- Permission callback compilation errors:
  - Symptom: Save returns compilation failures.
  - Resolution: Fix syntax or reference issues in the provided code; re-submit.
- Unknown tool/action in permission updates:
  - Symptom: Response includes ignoredActions.
  - Resolution: Align disabled actions with actual ToolActionAttribute declarations.
- Audit logs not visible:
  - Symptom: AuditController shows zero entries.
  - Resolution: Confirm AuditLogger is initialized with persistent storage and query parameters are correct.

Operational references:
- Audit log querying and summary:
  - [AuditController.cs:140-178](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L140-L178)
- Audit logger persistence and query:
  - [AuditLogger.cs:63-138](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L138)
- Log tool integration for querying audit entries:
  - [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

**Section sources**
- [AuditController.cs:140-178](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L140-L178)
- [AuditLogger.cs:63-138](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L138)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

## Conclusion
These controllers provide a secure, validated, and auditable foundation for managing application configuration and permissions:
- ConfigController ensures safe, typed updates to AppConfigData with dynamic AI client support.
- PermissionController enables flexible, code-driven permission logic with compile-time safeguards and runtime replacement.
- ToolPermissionController enforces fine-grained, validated tool action controls with templates and bulk operations.

Together, they implement clear separation of concerns, strong input validation, and comprehensive audit logging to maintain system integrity and security.