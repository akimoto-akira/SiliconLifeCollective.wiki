# Project Spaces

<cite>
**Referenced Files in This Document**
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [security.md](file://docs/en/security.md)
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
This document explains the Project Space system in the Silicon Life Collective. It covers the ProjectSpace class architecture, lifecycle management (create, archive, restore, destroy), metadata fields, isolation mechanisms, the IProjectManager interface and its default implementation, project assignment workflows, permission-based access control, and practical examples for creating projects, updating configuration, and assigning silicon beings. It also documents the relationship between projects and silicon beings, data persistence, and cleanup procedures during project destruction.

## Project Structure
The Project Space system spans several layers:
- Core abstractions and models live in the core library (ProjectSpace, IProjectManager, WorkNoteSystem, ProjectTaskSystem).
- The default implementation uses file-system-backed storage via IStorage and FileSystemStorage.
- Web APIs expose project management operations through ProjectController and routing.

```mermaid
graph TB
subgraph "Core"
PS["ProjectSpace"]
IPM["IProjectManager"]
WNS["WorkNoteSystem"]
PTS["ProjectTaskSystem"]
end
subgraph "Default Implementation"
PM["ProjectManager"]
FS["FileSystemStorage"]
IS["IStorage"]
end
subgraph "Web Layer"
PC["ProjectController"]
RT["Router"]
end
IPM --> PM
PM --> PS
PM --> WNS
PM --> PTS
PM --> IS
FS --> IS
PC --> IPM
RT --> PC
```

**Diagram sources**
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [ProjectController.cs:17-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L200)
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)

**Section sources**
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [ProjectController.cs:17-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L200)
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)

## Core Components
- ProjectSpace: Immutable identity and metadata container with lifecycle status and assignment list.
- IProjectManager: Contract for project lifecycle and membership operations.
- ProjectManager: Default implementation using file-system storage and per-project subsystems.
- WorkNoteSystem and ProjectTaskSystem: Project-scoped collaboration systems integrated by ProjectManager.
- IStorage and FileSystemStorage: Key-value persistence abstraction and concrete file-based implementation.
- ProjectController and Router: Web entry points for project operations.

Key responsibilities:
- ProjectSpace encapsulates identity, timestamps, status, and assigned beings.
- ProjectManager validates inputs, manages filesystem directories, persists index, and caches subsystems.
- WorkNoteSystem and ProjectTaskSystem provide project-level collaboration features.
- Router and ProjectController expose REST endpoints for project management.

**Section sources**
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ProjectController.cs:17-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L200)
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)

## Architecture Overview
The system follows a layered design:
- Domain model: ProjectSpace and enums define the project entity and status.
- Interface contract: IProjectManager defines operations and subsystem accessors.
- Implementation: ProjectManager orchestrates persistence, filesystem directories, and subsystem caching.
- Persistence: IStorage abstracts JSON serialization; FileSystemStorage maps keys to files.
- Collaboration: WorkNoteSystem and ProjectTaskSystem provide project-level features.
- Web: Router registers endpoints; ProjectController delegates to IProjectManager.

```mermaid
classDiagram
class ProjectSpace {
+Guid Id
+string Name
+string Description
+ProjectStatus Status
+Guid CreatedBy
+DateTime CreatedAt
+DateTime UpdatedAt
+DateTime? ArchivedAt
+Guid[] AssignedBeings
+string StoragePath
}
class IProjectManager {
+CreateProject(name, description, createdBy) ProjectSpace
+ArchiveProject(projectId) bool
+RestoreProject(projectId) bool
+DestroyProject(projectId) bool
+GetProject(projectId) ProjectSpace?
+ListProjects(includeArchived) ProjectSpace[]
+AssignBeing(projectId, beingId) bool
+RemoveBeing(projectId, beingId) bool
+IsBeingAssigned(projectId, beingId) bool
+UpdateProject(projectId, name?, description?) ProjectSpace?
+ActiveProjectCount int
+ArchivedProjectCount int
+GetWorkNoteSystem(projectId) WorkNoteSystem?
+GetTaskSystem(projectId) ProjectTaskSystem?
}
class ProjectManager {
-IStorage _storage
-string _baseDirectory
-Dictionary~Guid, WorkNoteSystem~ _workNoteSystems
-Dictionary~Guid, ProjectTaskSystem~ _projectTaskSystems
+CreateProject(...)
+ArchiveProject(...)
+RestoreProject(...)
+DestroyProject(...)
+GetProject(...)
+ListProjects(...)
+AssignBeing(...)
+RemoveBeing(...)
+IsBeingAssigned(...)
+UpdateProject(...)
+GetWorkNoteSystem(...)
+GetTaskSystem(...)
}
class WorkNoteSystem {
+CreateNote(...)
+ReadNote(...)
+UpdateNote(...)
+DeleteNote(...)
+ListNotes()
}
class ProjectTaskSystem {
+Create(...)
+Get(...)
+GetAll(status?)
+GetPending()
+Update(...)
+Save()
}
class IStorage {
+Read~T~(key) T?
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
}
class FileSystemStorage {
-string _baseDirectory
+Read~T~(key)
+Write~T~(key, data)
+Exists(key)
+Delete(key)
}
IProjectManager <|.. ProjectManager
ProjectManager --> ProjectSpace : "manages"
ProjectManager --> WorkNoteSystem : "creates/caches"
ProjectManager --> ProjectTaskSystem : "creates/caches"
ProjectManager --> IStorage : "uses"
FileSystemStorage ..|> IStorage
```

**Diagram sources**
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

## Detailed Component Analysis

### ProjectSpace Class
ProjectSpace is a sealed data container representing a project’s identity and metadata:
- Identity: Id, CreatedBy, StoragePath.
- Metadata: Name, Description, CreatedAt, UpdatedAt, ArchivedAt.
- Lifecycle: Status with Active, Archived, Destroyed.
- Membership: AssignedBeings list of silicon being GUIDs.

Lifecycle status semantics:
- Active: Fully operational.
- Archived: Read-only; can be restored.
- Destroyed: Data cleanup occurs; subsystems are removed from cache.

Practical implications:
- ProjectManager sets StoragePath upon creation and ensures directory existence.
- Status transitions are enforced by ProjectManager methods.

**Section sources**
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)

### IProjectManager Interface
Defines the contract for project lifecycle and collaboration:
- Lifecycle: CreateProject, ArchiveProject, RestoreProject, DestroyProject.
- Query: GetProject, ListProjects.
- Assignment: AssignBeing, RemoveBeing, IsBeingAssigned.
- Update: UpdateProject.
- Counts: ActiveProjectCount, ArchivedProjectCount.
- Subsystems: GetWorkNoteSystem, GetTaskSystem.

Access control context:
- Creation is restricted to curators (silicon curators have elevated privileges).
- Member management and lifecycle operations are curated features.

**Section sources**
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [security.md:39-47](file://docs/en/security.md#L39-L47)

### ProjectManager Implementation
Default implementation with file-system persistence:
- Storage: Uses IStorage keyed by a projects index; writes/reads a list of ProjectSpace.
- Directory management: Creates a project directory under a base path; deletes recursively on destroy.
- Concurrency: Uses a lock around index reads/writes and subsystem caches.
- Subsystems:
  - WorkNoteSystem: Cached per project; lazily initialized with project storage path.
  - ProjectTaskSystem: Cached per project; persisted under a project key.

Key behaviors:
- CreateProject validates name, initializes metadata, creates storage directory, initializes WorkNoteSystem, and persists index.
- ArchiveProject/RestoreProject change status and timestamps; only affects Active/Archived states respectively.
- DestroyProject marks Destroyed, attempts recursive directory deletion, removes subsystems from cache, and persists index.
- AssignBeing/RemoveBeing maintain AssignedBeings and update UpdatedAt.
- UpdateProject trims and applies name/description changes for Active projects.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ProjectController"
participant Manager as "ProjectManager"
participant Storage as "IStorage"
participant FS as "FileSystemStorage"
Client->>Controller : "POST /api/projects/create"
Controller->>Controller : "Parse request (name, description, createdBy)"
Controller->>Manager : "CreateProject(name, description, createdBy)"
Manager->>FS : "Ensure project directory exists"
Manager->>Storage : "Write projects index"
Manager-->>Controller : "ProjectSpace"
Controller-->>Client : "JSON response"
```

**Diagram sources**
- [ProjectController.cs:150-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L200)
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)

**Section sources**
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [ProjectController.cs:150-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L200)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

### WorkNoteSystem and ProjectTaskSystem
Project-level collaboration:
- WorkNoteSystem: Manages page-based notes with summaries, content, keywords, visibility, and authorship. Integrates with IWorkNoteStorage (not shown here) and logs operations.
- ProjectTaskSystem: Manages tasks scoped to a project with assignees, priorities, statuses, and dependencies. Persists to IStorage under a project key and supports filtering and counting.

Integration with ProjectManager:
- ProjectManager caches WorkNoteSystem and ProjectTaskSystem instances per project and lazily initializes them if missing or legacy.

**Section sources**
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [ProjectManager.cs:293-364](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L364)

### Web API and Routing
Endpoints registered by Router:
- Project listing, creation, archival, restoration, destruction, detail, update, assignment, removal, and work-note operations.

ProjectController delegates:
- Parses request bodies and query parameters.
- Validates inputs (e.g., name presence, GUID parsing).
- Calls IProjectManager methods and returns structured JSON responses.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Router as "Router"
participant Controller as "ProjectController"
participant Manager as "IProjectManager"
Browser->>Router : "GET /api/projects/list?includeArchived=true"
Router->>Controller : "Dispatch to GetList()"
Controller->>Controller : "Parse query"
Controller->>Manager : "ListProjects(includeArchived)"
Manager-->>Controller : "List<ProjectSpace>"
Controller-->>Browser : "JSON { success, data, total }"
```

**Diagram sources**
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [IProjectManager.cs:62-66](file://src/SiliconLife.Core/Project/IProjectManager.cs#L62-L66)

**Section sources**
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)
- [ProjectController.cs:17-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L200)

### Permission-Based Access Control
- Silicon Curator role: Elevated privileges; permission checks short-circuit to Allowed for curator actions unless overridden.
- Private PermissionManager per silicon being: Ensures state isolation between beings.
- Permission types: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.

Implications for projects:
- Project creation and lifecycle operations are curated features.
- Member assignment and updates require appropriate permissions; access to project resources (notes/tasks) is governed by membership and visibility.

**Section sources**
- [security.md:39-47](file://docs/en/security.md#L39-L47)
- [security.md:17-47](file://docs/en/security.md#L17-L47)

### Practical Examples

- Create a project:
  - Endpoint: POST /api/projects/create
  - Request body: name, description, createdBy (GUID)
  - Outcome: New ProjectSpace created with Active status, storage directory, and WorkNoteSystem initialized.

- Update project configuration:
  - Endpoint: POST /api/projects/update
  - Parameters: project_id, optional name, optional description
  - Outcome: Project metadata updated if Active; UpdatedAt refreshed.

- Assign a silicon being to a project:
  - Endpoint: POST /api/projects/assign
  - Parameters: project_id, being_id
  - Outcome: Being added to AssignedBeings; UpdatedAt refreshed.

- Archive/Restore/Destroy a project:
  - Endpoints: POST /api/projects/{id}/archive, POST /api/projects/{id}/restore, POST /api/projects/{id}/destroy
  - Archive: Transitions Active -> Archived; timestamps updated.
  - Restore: Transitions Archived -> Active; ArchivedAt cleared.
  - Destroy: Marks Destroyed, attempts recursive directory deletion, clears subsystem cache, persists index.

- Retrieve project data:
  - List projects: GET /api/projects/list?includeArchived=true/false
  - Detail: GET /api/projects/detail?id={project_id}

**Section sources**
- [ProjectController.cs:150-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L200)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [ProjectController.cs:38-63](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L38-L63)
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [ProjectManager.cs:90-133](file://src/SiliconLife.Default/Project/ProjectManager.cs#L90-L133)
- [ProjectManager.cs:135-170](file://src/SiliconLife.Default/Project/ProjectManager.cs#L135-L170)
- [ProjectManager.cs:197-250](file://src/SiliconLife.Default/Project/ProjectManager.cs#L197-L250)

## Dependency Analysis
- ProjectManager depends on IStorage for persistence and FileSystemStorage for file-based storage.
- ProjectManager caches WorkNoteSystem and ProjectTaskSystem instances keyed by project ID.
- ProjectController depends on IProjectManager and ServiceLocator for DI resolution.
- Router registers all project-related endpoints.

```mermaid
graph LR
PC["ProjectController"] --> IPM["IProjectManager"]
PM["ProjectManager"] --> IS["IStorage"]
FS["FileSystemStorage"] --> IS
PM --> WNS["WorkNoteSystem"]
PM --> PTS["ProjectTaskSystem"]
RT["Router"] --> PC
```

**Diagram sources**
- [ProjectController.cs:20-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L20-L26)
- [ProjectManager.cs:25-47](file://src/SiliconLife.Default/Project/ProjectManager.cs#L25-L47)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)

**Section sources**
- [ProjectController.cs:20-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L20-L26)
- [ProjectManager.cs:25-47](file://src/SiliconLife.Default/Project/ProjectManager.cs#L25-L47)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [Router.cs:100-114](file://src/SiliconLife.Default/Web/Router.cs#L100-L114)

## Performance Considerations
- Concurrency: ProjectManager uses a lock around index operations and subsystem caches to prevent race conditions.
- Persistence: IStorage writes are single-line JSON records; ensure minimal churn by batching updates where possible.
- Caching: WorkNoteSystem and ProjectTaskSystem are cached per project to avoid repeated initialization overhead.
- Directory operations: DestroyProject attempts recursive deletion; failures are logged and do not block index updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Project creation fails with invalid name:
  - Ensure name is non-empty; ProjectManager validates and throws exceptions for empty names.
- Archive/Restore errors:
  - Archive requires Active state; Restore requires Archived state. Verify current status via ListProjects or GetProject.
- Destroy failure:
  - Directory deletion may fail due to permissions or locks; check logs for warnings. Destroy still updates index and clears caches.
- Member assignment returns false:
  - Project not found or project not Active. Confirm project exists and status is Active.
- Work notes or tasks not loading:
  - For legacy projects without StoragePath, ProjectManager initializes directories on demand. If still failing, verify filesystem permissions and base directory configuration.

**Section sources**
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [ProjectManager.cs:90-133](file://src/SiliconLife.Default/Project/ProjectManager.cs#L90-L133)
- [ProjectManager.cs:135-170](file://src/SiliconLife.Default/Project/ProjectManager.cs#L135-L170)
- [ProjectManager.cs:197-250](file://src/SiliconLife.Default/Project/ProjectManager.cs#L197-L250)
- [ProjectManager.cs:293-364](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L364)

## Conclusion
The Project Space system provides a robust, curated-first framework for organizing silicon beings into isolated, persistent workspaces. ProjectManager implements lifecycle management, filesystem-backed persistence, and project-scoped collaboration systems. Access control is enforced via the silicon curator role and permission checks. The web layer exposes comprehensive APIs for project operations, while internal subsystems ensure scalability and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Project Lifecycle Flow
```mermaid
flowchart TD
Start(["Start"]) --> Create["CreateProject"]
Create --> Active["Active"]
Active --> Archive["ArchiveProject"]
Archive --> Archived["Archived"]
Archived --> Restore["RestoreProject"]
Restore --> Active
Active --> Destroy["DestroyProject"]
Destroy --> Destroyed["Destroyed"]
Destroyed --> Cleanup["Cleanup storage and caches"]
Cleanup --> End(["End"])
```

**Diagram sources**
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [ProjectManager.cs:90-133](file://src/SiliconLife.Default/Project/ProjectManager.cs#L90-L133)
- [ProjectManager.cs:135-170](file://src/SiliconLife.Default/Project/ProjectManager.cs#L135-L170)

### Relationship Between Projects and Silicon Beings
- Projects maintain an AssignedBeings list of GUIDs.
- WorkNoteSystem and ProjectTaskSystem are owned by the project (WorkNoteOwnerType.Project), enabling project-level collaboration.
- Access to project resources is governed by membership and permission policies.

**Section sources**
- [ProjectSpace.cs:64-67](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L64-L67)
- [WorkNoteSystem.cs:21-200](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L200)
- [ProjectTaskSystem.cs:20-200](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L200)
- [security.md:39-47](file://docs/en/security.md#L39-L47)

### Data Persistence Details
- Projects index: Stored under a fixed key in IStorage; ProjectManager reads/writes the list of ProjectSpace.
- Work notes: Managed by WorkNoteSystem; storage path derived from project StoragePath.
- Project tasks: Managed by ProjectTaskSystem; persisted under a project-specific key in IStorage.

**Section sources**
- [ProjectManager.cs:281-290](file://src/SiliconLife.Default/Project/ProjectManager.cs#L281-L290)
- [ProjectManager.cs:293-364](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L364)
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)