# Silicon Being Management API

<cite>
**Referenced Files in This Document**
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [api-reference.md](file://docs/en/api-reference.md)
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
This document provides comprehensive API documentation for the Silicon Being Management endpoints. It covers all CRUD operations for silicon beings, including listing beings, retrieving details, and managing their lifecycle. It also documents the relationship between beings and soul files, status transitions, and integration with the permission system. Authentication is handled via session cookies managed by the Web UI.

## Project Structure
The Silicon Being Management API is implemented within the Web layer and integrates with the core Silicon Being runtime and security systems.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Routes HTTP requests"]
BeingController["BeingController<br/>Handles /api/beings endpoints"]
end
subgraph "Core Runtime"
Manager["SiliconBeingManager<br/>Manages beings lifecycle"]
Base["SiliconBeingBase<br/>Base entity model"]
DefaultBeing["DefaultSiliconBeing<br/>Default implementation"]
SoulMgr["SoulFileManager<br/>Load/Save soul.md"]
end
subgraph "Security"
PermMgr["PermissionManager<br/>Permission checks"]
end
Router --> BeingController
BeingController --> Manager
Manager --> Base
Base --> DefaultBeing
Base --> SoulMgr
DefaultBeing --> PermMgr
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [BeingController.cs:20-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L57)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [BeingController.cs:20-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L57)

## Core Components
- Router: Registers routes for the BeingController and dispatches requests.
- BeingController: Implements the Silicon Being Management endpoints and delegates to the SiliconBeingManager.
- SiliconBeingManager: Central manager for beings, handles registration, lifecycle, and execution.
- SiliconBeingBase: Base class for all silicon beings, defines properties and lifecycle hooks.
- DefaultSiliconBeing: Default implementation of a silicon being with AI client management and task processing.
- SoulFileManager: Handles loading and saving of soul files (soul.md) for beings.
- PermissionManager: Enforces permission policies for silicon beings.

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

## Architecture Overview
The API follows a layered architecture:
- HTTP routing maps URLs to controller actions.
- Controllers validate inputs, enforce authentication, and call the manager.
- Managers orchestrate beings and their subsystems (AI clients, timers, tasks, memory).
- Persistence is handled via soul files and internal state.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Controller as "BeingController"
participant Manager as "SiliconBeingManager"
Client->>Router : HTTP request
Router->>Controller : Dispatch to controller action
Controller->>Controller : Validate path and parameters
Controller->>Manager : Call manager method
Manager-->>Controller : Return result
Controller-->>Client : JSON response
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [BeingController.cs:32-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L32-L57)
- [SiliconBeingManager.cs:240-254](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L240-L254)

## Detailed Component Analysis

### Endpoint: GET /api/beings/list
- Purpose: Retrieve a list of all silicon beings with basic metadata.
- Authentication: Requires session cookie.
- Response: Array of beings with id, name, isIdle, isCustomCompiled, customTypeName.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "BeingController"
participant Manager as "SiliconBeingManager"
Client->>Controller : GET /api/beings/list
Controller->>Manager : GetAllBeings()
Manager-->>Controller : List<SiliconBeingBase>
Controller-->>Client : JSON array of beings
```

**Diagram sources**
- [BeingController.cs:68-81](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L68-L81)
- [SiliconBeingManager.cs:248-254](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L248-L254)

**Section sources**
- [BeingController.cs:68-81](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L68-L81)
- [SiliconBeingManager.cs:248-254](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L248-L254)

### Endpoint: GET /api/beings/detail
- Purpose: Retrieve detailed information for a specific silicon being.
- Authentication: Requires session cookie.
- Path Parameters:
  - id: UUID of the silicon being.
- Response: Detailed object including id, name, isIdle, isCustomCompiled, customTypeName, soulContent, timerCount, taskCount, aiClientType, aiClientConfig.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "BeingController"
participant Manager as "SiliconBeingManager"
Client->>Controller : GET /api/beings/detail?id={id}
Controller->>Controller : Parse and validate id
Controller->>Manager : GetBeing(id)
Manager-->>Controller : SiliconBeingBase
Controller-->>Client : JSON object with details
```

**Diagram sources**
- [BeingController.cs:83-114](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L83-L114)
- [SiliconBeingManager.cs:240-246](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L240-L246)

**Section sources**
- [BeingController.cs:83-114](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L83-L114)
- [SiliconBeingManager.cs:240-246](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L240-L246)

### Endpoint: POST /api/beings/soul/save
- Purpose: Save or update the soul content for a silicon being.
- Authentication: Requires session cookie.
- Query Parameters:
  - beingId: UUID of the silicon being.
- Request Body: JSON object containing Markdown content.
- Response: success flag and optional error message.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "BeingController"
participant Manager as "SiliconBeingManager"
Client->>Controller : POST /api/beings/soul/save?beingId={id}
Controller->>Controller : Parse and validate beingId
Controller->>Manager : GetBeing(id)
Manager-->>Controller : SiliconBeingBase
Controller->>Controller : Deserialize request body
Controller->>Controller : Update being.SoulContent
Controller-->>Client : JSON { success, error? }
```

**Diagram sources**
- [BeingController.cs:148-187](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L148-L187)
- [SiliconBeingManager.cs:240-246](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L240-L246)
- [SoulFileManager.cs:58-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L58-L77)

**Section sources**
- [BeingController.cs:148-187](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L148-L187)
- [SoulFileManager.cs:58-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L58-L77)

### Endpoint: POST /api/beings/ai-config/save
- Purpose: Save AI client configuration for a silicon being.
- Authentication: Requires session cookie.
- Request Body: JSON object with fields beingId, useIndependent, aiClientType, aiConfig.
- Response: success flag and optional error message.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "BeingController"
participant Manager as "SiliconBeingManager"
Client->>Controller : POST /api/beings/ai-config/save
Controller->>Controller : Deserialize request body
Controller->>Manager : GetBeing(id)
Manager-->>Controller : SiliconBeingBase
Controller->>Controller : Apply AIClientType/AIClientConfig
Controller-->>Client : JSON { success, error? }
```

**Diagram sources**
- [BeingController.cs:285-332](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L285-L332)
- [SiliconBeingManager.cs:240-246](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L240-L246)

**Section sources**
- [BeingController.cs:285-332](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L285-L332)

### Endpoint: GET /api/beings/ai-config/models
- Purpose: Discover AI client models based on provided clientType and credentials.
- Authentication: Requires session cookie.
- Query Parameters:
  - clientType: AI client factory type.
  - apiKey: Provider API key.
  - region: Optional region.
- Response: JSON object with models array.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "BeingController"
Client->>Controller : GET /api/beings/ai-config/models?clientType={type}&apiKey={key}&region={r}
Controller->>Controller : Validate parameters
Controller->>Controller : Auto-discover factories and build model list
Controller-->>Client : JSON { models }
```

**Diagram sources**
- [BeingController.cs:334-383](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L334-L383)

**Section sources**
- [BeingController.cs:334-383](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L334-L383)

### Relationship Between Beings and Soul Files
- Soul content is persisted to a file named soul.md in the being’s directory.
- When a being’s SoulContent property is set, the system automatically saves it to disk.
- Loading occurs from the soul.md file when the being is initialized.

```mermaid
flowchart TD
Start(["Set SoulContent"]) --> CheckDir["Check BeingDirectory exists"]
CheckDir --> Save["Save to soul.md"]
Save --> Log["Log success"]
Log --> End(["Done"])
```

**Diagram sources**
- [SiliconBeingBase.cs:72-84](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L72-L84)
- [SoulFileManager.cs:58-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L58-L77)

**Section sources**
- [SiliconBeingBase.cs:72-84](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L72-L84)
- [SoulFileManager.cs:58-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L58-L77)

### Status Transitions and Lifecycle
- Beings are registered with the SiliconBeingManager and executed on each tick.
- Execution is performed on a separate thread with timeout handling and circuit breaker logic.
- The default being’s IsIdle indicates whether it is currently processing or idle.

```mermaid
stateDiagram-v2
[*] --> Registered
Registered --> Running : "Manager tick"
Running --> Idle : "No work"
Idle --> Running : "Pending tasks/work"
Running --> Stopped : "Removed/Stopped"
Stopped --> Registered : "Re-added"
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [DefaultSiliconBeing.cs:32](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L32)

**Section sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [DefaultSiliconBeing.cs:32](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L32)

### Integration with Permission System
- Each silicon being maintains its own PermissionManager.
- Permission checks follow a priority chain: frequency cache, callback, curator ask handler, global ACL.
- The permission system governs tool access and resource usage for each being.

```mermaid
flowchart TD
Caller["Caller Being"] --> CheckCache["UserFrequencyCache"]
CheckCache --> |Found| ReturnCache["Return cached decision"]
CheckCache --> |Not Found| Callback["IPermissionCallback"]
Callback --> |Not AskUser| ReturnCallback["Return callback decision"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| AskHandler["IPermissionAskHandler"]
AskHandler --> RecordCache["Record in cache"]
RecordCache --> ReturnUser["Return user decision"]
Curator --> |No| GlobalACL["GlobalACL"]
GlobalACL --> ReturnACL["Return ACL decision"]
ReturnCache --> End(["Decision"])
ReturnCallback --> End
ReturnUser --> End
ReturnACL --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Dependency Analysis
- Router registers the BeingController for specific paths.
- BeingController depends on SiliconBeingManager for data retrieval and state updates.
- SiliconBeingBase encapsulates shared properties and behaviors; DefaultSiliconBeing provides concrete implementations.
- SoulFileManager persists soul content to disk.
- PermissionManager enforces access control policies.

```mermaid
graph LR
Router["Router"] --> BeingController["BeingController"]
BeingController --> SiliconBeingManager["SiliconBeingManager"]
SiliconBeingManager --> SiliconBeingBase["SiliconBeingBase"]
SiliconBeingBase --> DefaultSiliconBeing["DefaultSiliconBeing"]
SiliconBeingBase --> SoulFileManager["SoulFileManager"]
DefaultSiliconBeing --> PermissionManager["PermissionManager"]
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [BeingController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L30)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [BeingController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L30)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)

## Performance Considerations
- Each being executes its Tick on a separate thread with a configurable timeout.
- Circuit breaker logic prevents runaway executions by skipping beings that exceed timeout thresholds.
- Manager sorts runners to prioritize the curator being.

**Section sources**
- [SiliconBeingManager.cs:47-162](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L162)
- [SiliconBeingManager.cs:281-302](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L281-L302)

## Troubleshooting Guide
- Invalid ID parsing: Requests with malformed or missing IDs return error responses.
- Being not found: Accessing non-existent beings yields appropriate error responses.
- Exception handling: Controller methods catch exceptions and return structured error messages.
- IP allow/deny lists: WebSecurity supports IP filtering when enabled.

**Section sources**
- [BeingController.cs:86-96](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L86-L96)
- [BeingController.cs:150-162](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L150-L162)
- [BeingController.cs:183-186](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L183-L186)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)

## Conclusion
The Silicon Being Management API provides a robust foundation for managing silicon beings, including listing, retrieving details, updating soul content, and configuring AI clients. It integrates tightly with the runtime lifecycle, persistence layer, and permission system to ensure secure and reliable operation.