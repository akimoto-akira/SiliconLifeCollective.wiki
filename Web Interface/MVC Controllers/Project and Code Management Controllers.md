# Project and Code Management Controllers

<cite>
**Referenced Files in This Document**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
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

## Introduction
This document explains the project and code management controllers:
- ProjectController for project lifecycle, roles, work notes, tasks, and think sessions
- CodeBrowserController for browsing registered types and their metadata
- ExecutorController for executor status and integration with execution infrastructure

It also covers file operations, dynamic compilation integration, and execution sandboxing, including security measures, file access controls, and resource isolation between projects.

## Project Structure
The controllers are part of the web layer and delegate to core services:
- ProjectController orchestrates project CRUD, assignments, roles, workflows, work notes, tasks, and think sessions via IProjectManager
- CodeBrowserController exposes type discovery and detail endpoints using WebCodeBrowser
- ExecutorController provides a simple UI and status endpoint for executors

```mermaid
graph TB
subgraph "Web Layer"
PC["ProjectController"]
CB["CodeBrowserController"]
EC["ExecutorController"]
end
subgraph "Core Services"
PM["IProjectManager"]
PS["ProjectSpace"]
WCB["WebCodeBrowser"]
DCE["DynamicCompilationExecutor"]
SS["SecurityScanner"]
EB["ExecutorBase"]
DE["DiskExecutor"]
NE["NetworkExecutor"]
end
PC --> PM
PM --> PS
CB --> WCB
EC --> EB
EB --> DE
EB --> NE
DCE --> SS
```

**Diagram sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)

**Section sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)

## Core Components
- ProjectController
  - Routes both HTML pages and JSON APIs for project management
  - Delegates to IProjectManager for all project operations
  - Exposes endpoints for listing, creating, updating, archiving, restoring, destroying, assigning beings, role management, workflow templates, work notes, tasks, and think sessions
- CodeBrowserController
  - Provides endpoints to list registered types and fetch detailed metadata
  - Uses WebCodeBrowser to reflect over types marked with WebCodeAttribute
- ExecutorController
  - Serves an executor dashboard page and a status endpoint
  - Integrates with executor subsystems (disk, network, command-line)

Key data model:
- ProjectSpace encapsulates project identity, lifecycle state, storage path, assigned beings, roles, tool permissions, and think session tracking

**Section sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

## Architecture Overview
The system separates concerns across layers:
- Web controllers handle HTTP routing and view rendering
- Core interfaces abstract project management and execution
- Executors enforce permission checks and timeouts for disk/network operations
- Dynamic compilation pipeline enforces static security scanning before Roslyn compilation

```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "ProjectController"
participant PM as "IProjectManager"
participant PS as "ProjectSpace"
Client->>PC : POST /api/projects/create {name, description, createdBy}
PC->>PM : CreateProject(name, description, createdBy, template?)
PM-->>PC : ProjectSpace
PC-->>Client : {success, data : ProjectSpace summary}
```

**Diagram sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

## Detailed Component Analysis

### ProjectController
Responsibilities:
- Route dispatch for project pages and APIs
- Project lifecycle: create, update, archive, restore, destroy
- Assign/remove silicon beings and manage roles within workflow templates
- List and retrieve workflow templates
- Work notes: list, read, create, update, delete
- Tasks: list, create, update, delete, assign, complete/fail/cancel
- Think sessions: list and detail retrieval

Data flow highlights:
- Extracts IDs from URL segments or query strings
- Validates request bodies and required fields
- Returns consistent JSON responses with success/error structure
- Renders views for UI pages using SkinManager and Views

Example flows:
- Project creation: parse body, validate name and creator, call manager, return created project summary
- Archive/restore/destroy: extract ID from path, call manager, return boolean result
- Being assignment/removal: validate projectId and beingId, call manager
- Role management: assign/remove by roleName and beingId
- Work notes: get project-scoped WorkNoteSystem and perform CRUD
- Tasks: get project-scoped TaskSystem and perform CRUD
- Think sessions: list/detail queries against project-scoped systems

Security and isolation:
- Projects have unique StoragePath for data isolation
- Roles restrict actions per workflow template definitions
- ToolActionPermissions can be set at project level to constrain allowed actions

**Section sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)

#### Project Lifecycle Sequence
```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "ProjectController"
participant PM as "IProjectManager"
Client->>PC : GET /api/projects/list?includeArchived=false
PC->>PM : ListProjects(includeArchived)
PM-->>PC : List<ProjectSpace>
PC-->>Client : {success, data : [...], total}
Client->>PC : POST /api/projects/create {name, description, createdBy}
PC->>PM : CreateProject(...)
PM-->>PC : ProjectSpace
PC-->>Client : {success, data : ProjectSpace summary}
Client->>PC : POST /api/projects/{id}/archive
PC->>PM : ArchiveProject(id)
PM-->>PC : bool
PC-->>Client : {success, error?}
```

**Diagram sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

### CodeBrowserController
Responsibilities:
- Serve a code browser page
- Provide API endpoints to enumerate registered types and fetch details

Integration:
- Uses WebCodeBrowser to discover types annotated with WebCodeAttribute
- Reflects properties and methods while hiding those marked with WebHiddenAttribute

Typical usage:
- Frontend calls /api/code/types to populate a type tree
- Selecting a type triggers /api/code/detail?name=FullName to show members

**Section sources**
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)

#### Code Browser Flow
```mermaid
sequenceDiagram
participant FE as "Frontend"
participant CB as "CodeBrowserController"
participant WCB as "WebCodeBrowser"
FE->>CB : GET /api/code/types
CB->>WCB : GetAllTypes()
WCB-->>CB : List<WebCodeTypeInfo>
CB-->>FE : JSON array
FE->>CB : GET /api/code/detail?name=Full.Type.Name
CB->>WCB : GetType(fullName)
WCB-->>CB : WebCodeTypeInfo?
CB-->>FE : JSON object or error
```

**Diagram sources**
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)

### ExecutorController
Responsibilities:
- Serve an executors dashboard page
- Provide a status endpoint returning current executor states and queue sizes

Integration:
- Status is currently a static snapshot; in production it should query live executors
- Executors implement ExecutorBase and provide DiskExecutor and NetworkExecutor capabilities

**Section sources**
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)

### File Operations and Execution Sandboxing
File operations:
- All disk operations go through DiskExecutor.Execute which:
  - Normalizes paths
  - Enforces timeout
  - Checks permissions via PermissionManager
  - Supports read/write/append/delete/list/create/exists/get info/search content/files
  - Safely handles encoding detection and large files

Network operations:
- NetworkExecutor.Execute performs HTTP requests with:
  - Timeout enforcement
  - Permission checks
  - Header/body handling
  - Error mapping to ExecutorResult

Command-line operations:
- Command line execution is supported via the executor framework (CommandLineExecutor exists in core), but not exposed directly by ExecutorController’s status endpoint

Sandboxing and security:
- Static security scanning blocks dangerous patterns (direct IO, process invocation, reflection abuse, P/Invoke, unsafe code)
- Assembly reference validation ensures only whitelisted assemblies are referenced during dynamic compilation
- Executors require explicit permission checks before performing sensitive operations

```mermaid
flowchart TD
Start(["Request to execute operation"]) --> CheckPerm["Check Permission via PermissionManager"]
CheckPerm --> |Denied| Deny["Return ExecutorResult.Failed('Permission denied')"]
CheckPerm --> |Allowed| Timeout["Apply default or provided timeout"]
Timeout --> Execute["Execute operation (Disk/Network/CLI)"]
Execute --> Success{"Success?"}
Success --> |Yes| ReturnOK["Return ExecutorResult.Successful(...)"]
Success --> |No| ReturnErr["Return ExecutorResult.Failed(message)"]
```

**Diagram sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)

**Section sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)

### Dynamic Compilation Integration
Pipeline:
- SecurityScanner scans source for banned patterns and validates assembly references
- DynamicCompilationExecutor compiles C# in-memory using Roslyn via CompilationCore
- Finds target type by hint or fallback to first assignable type
- Returns CompilationResult with success flag, compiled type, errors, and scan results

Security posture:
- Banned patterns include direct IO, process invocation, reflection abuse, AppDomain manipulation, Thread abort, P/Invoke, unsafe blocks, and non-public member access
- Allowed assembly names restrict runtime dependencies to safe libraries

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
Caller->>DCE : Compile<TBase>(source, typeNameHint?)
DCE->>SS : Scan(source)
SS-->>DCE : SecurityScanResult
alt Passed
DCE->>SS : ValidateReferences(names)
SS-->>DCE : (valid, unauthorized)
alt Valid refs
DCE->>CC : Compile(source, resolveType)
CC-->>DCE : CompilationResult
DCE-->>Caller : CompilationResult(success, type, errors, scan)
else Unauthorized refs
DCE-->>Caller : CompilationResult(failure, errors=[unauthorized])
end
else Failed scan
DCE-->>Caller : CompilationResult(failure, errors=[scan violations])
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

**Section sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

## Dependency Analysis
High-level relationships:
- ProjectController depends on IProjectManager and renders views/models
- CodeBrowserController depends on WebCodeBrowser for reflection-based type discovery
- ExecutorController depends on executor subsystems (status reporting)
- Executors depend on PermissionManager for authorization
- Dynamic compilation depends on SecurityScanner and CompilationCore

```mermaid
classDiagram
class ProjectController
class IProjectManager
class ProjectSpace
class CodeBrowserController
class WebCodeBrowser
class ExecutorController
class ExecutorBase
class DiskExecutor
class NetworkExecutor
class DynamicCompilationExecutor
class SecurityScanner
ProjectController --> IProjectManager : "uses"
IProjectManager --> ProjectSpace : "manages"
CodeBrowserController --> WebCodeBrowser : "uses"
ExecutorController --> ExecutorBase : "reports status"
ExecutorBase <|-- DiskExecutor : "implements"
ExecutorBase <|-- NetworkExecutor : "implements"
DynamicCompilationExecutor --> SecurityScanner : "scans"
```

**Diagram sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

**Section sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WebSecurity.cs (WebCodeBrowser)](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

## Performance Considerations
- Use pagination and filtering for large lists (projects, work notes, tasks)
- Cache frequently accessed metadata (e.g., workflow templates)
- Limit search scope and max results in DiskExecutor searches to avoid heavy I/O
- Apply timeouts consistently to prevent long-running operations from blocking threads
- Avoid loading entire projects into memory when not needed; prefer SaveProject for targeted persistence

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid project ID: Ensure GUID parsing succeeds in path/query extraction
- Missing required fields: Validate presence of name, description, createdBy, and other parameters
- Permission denied: Verify caller has appropriate permissions for file/network access
- Compilation failures: Review SecurityScanner violations and unauthorized assembly references
- Timeouts: Increase DefaultTimeout or operation-specific timeout if necessary

Operational tips:
- Inspect logs emitted by executors and scanners for detailed error messages
- Confirm that project-scoped systems (work notes, tasks) are available before invoking their APIs

**Section sources**
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

## Conclusion
The controllers provide a cohesive interface for managing projects, browsing code, and monitoring executors. Security is enforced at multiple layers:
- Static analysis and assembly allowlisting for dynamic compilation
- Permission checks and timeouts for file and network operations
- Project-scoped isolation via StoragePath and role-based constraints

Adhering to these patterns ensures safe, maintainable, and scalable project and code management workflows.