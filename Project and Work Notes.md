# Project and Work Notes

<cite>
**Referenced Files in This Document**
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [ProjectTool.cs](file://src/SiliconLife.Default/Tools/ProjectTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs)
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
This document describes the project management and work notes system that organizes tasks and tracks progress across silicon beings and projects. It covers:
- Project space lifecycle and ownership
- Timeline tracking via work notes
- Structured note-taking and search
- Task management for individuals and projects
- Integration between projects, tasks, and silicon beings
- Practical examples for creation, assignment, note management, and progress tracking
- Relationship with calendar systems, knowledge networks, and chat systems for comprehensive project visibility

## Project Structure
The system is organized around three core areas:
- Project management: creation, archiving, restoration, destruction, and assignment of silicon beings
- Work notes: page-based structured note-taking with search and directory generation
- Task management: individual and project-level tasks with status tracking and dependencies

```mermaid
graph TB
subgraph "Core"
PM["IProjectManager<br/>ProjectManager"]
P["ProjectSpace"]
WNS["WorkNoteSystem"]
TN["WorkNoteEntry"]
TS["TaskSystem"]
PTS["ProjectTaskSystem"]
end
subgraph "Storage"
IWS["IWorkNoteStorage"]
FWS["FileSystemWorkNoteStorage"]
FS["FileSystemStorage"]
IS["IStorage"]
end
subgraph "Web"
PC["ProjectController"]
WNC["WorkNoteController"]
TC["TaskController"]
end
subgraph "Tools"
PT["ProjectTool"]
WNT["WorkNoteTool"]
end
PM --> P
PM --> WNS
PM --> PTS
WNS --> IWS
IWS --> FWS
PTS --> FS
TS --> FS
PC --> PM
PC --> WNS
PC --> PTS
WNC --> WNS
TC --> TS
PT --> PM
WNT --> WNS
```

**Diagram sources**
- [IProjectManager.cs:21-126](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L126)
- [ProjectManager.cs:22-365](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L365)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TaskSystem.cs:242-717](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L717)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ProjectTool.cs:26-347](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L26-L347)
- [WorkNoteTool.cs:24-374](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L374)

**Section sources**
- [IProjectManager.cs:21-126](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L126)
- [ProjectSpace.cs:21-103](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L103)
- [ProjectManager.cs:22-365](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L365)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TaskSystem.cs:242-717](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L717)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ProjectTool.cs:26-347](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L26-L347)
- [WorkNoteTool.cs:24-374](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L24-L374)

## Core Components
- Project space lifecycle: creation, archive/restore, destroy, listing, and assignment of silicon beings
- Work notes: page-based entries with summaries, content, keywords, visibility, and search
- Task systems: individual and project-level tasks with statuses, priorities, dependencies, and assignees
- Storage abstractions: pluggable persistence for notes and tasks
- Web controllers and tools: API endpoints and CLI-like tools for management

**Section sources**
- [IProjectManager.cs:21-126](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L126)
- [ProjectSpace.cs:21-103](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L103)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TaskSystem.cs:242-717](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L717)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

## Architecture Overview
The system separates concerns across interfaces, implementations, storage, and presentation layers. Controllers expose REST endpoints; tools provide programmatic actions; storage backends persist data.

```mermaid
classDiagram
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
-IWorkNoteStorage _storage
-Guid _beingId
-WorkNoteOwnerType _ownerType
+CreateNote(summary, content, keywords, visibility?, authorGuid)
+ReadNote(pageNumber) WorkNoteEntry?
+ReadNote(noteId) WorkNoteEntry?
+UpdateNote(pageNumber, content?, summary?, keywords?, modifiedByGuid)
+DeleteNote(pageNumber) bool
+ListNotes() WorkNoteEntry[]
+GenerateDirectory() string
+SearchNotes(keyword, maxCount) WorkNoteEntry[]
}
class ProjectTaskSystem {
-Guid _projectId
-IStorage _storage
+Create(title, description, createdBy, priority, assigneeGuids?, dependencies?)
+Get(taskId) TaskItem?
+GetAll(status?) TaskItem[]
+GetPending() TaskItem[]
+Update(taskId, title?, description?, priority?)
+Assign(taskId, beingGuid) bool
+RemoveAssignee(taskId, beingGuid) bool
+Start(taskId) bool
+Complete(taskId) bool
+Fail(taskId, error) bool
+Cancel(taskId) bool
+Delete(taskId) bool
+GetStatistics() TaskStatistics
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(noteId) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
class FileSystemWorkNoteStorage {
-string _filePath
+CreateNote(...)
+ReadNote(...)
+ReadNoteByPage(...)
+UpdateNote(...)
+DeleteNote(...)
+ListNotes(...)
+GenerateDirectory(...)
+SearchNotes(...)
+GetPageCount(...)
}
class FileSystemStorage {
-string _baseDirectory
+Read<T>(key) T?
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
}
IProjectManager <|.. ProjectManager
WorkNoteSystem --> IWorkNoteStorage
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
ProjectTaskSystem --> FileSystemStorage
WorkNoteSystem --> WorkNoteEntry
ProjectTaskSystem --> TaskItem
TaskSystem --> TaskItem
```

**Diagram sources**
- [IProjectManager.cs:21-126](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L126)
- [ProjectManager.cs:22-365](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L365)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

## Detailed Component Analysis

### Project Management
- Lifecycle: create, archive, restore, destroy, list, get, update
- Assignment: assign/remove silicon beings; check assignments
- Systems: per-project work note and task systems

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ProjectController"
participant Manager as "ProjectManager"
participant Storage as "FileSystemStorage"
Client->>Controller : POST /api/projects/create
Controller->>Manager : CreateProject(name, description, createdBy)
Manager->>Storage : Write("projects/index", projects)
Manager-->>Controller : ProjectSpace
Controller-->>Client : {success, data}
Client->>Controller : GET /api/projects/list?includeArchived=true
Controller->>Manager : ListProjects(includeArchived)
Manager-->>Controller : List<ProjectSpace>
Controller-->>Client : {success, data, total}
```

**Diagram sources**
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [FileSystemStorage.cs:53-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L84)

**Section sources**
- [IProjectManager.cs:21-126](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L126)
- [ProjectSpace.cs:21-103](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L103)
- [ProjectManager.cs:50-194](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L194)
- [ProjectController.cs:150-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L148)

### Work Notes System
- Page-based entries with summaries, content, keywords, visibility, timestamps, authors, modifiers, and versions
- Operations: create, read by page or ID, update, delete, list, directory, search
- Storage abstraction supports pluggable backends

```mermaid
flowchart TD
Start(["Create Note"]) --> Validate["Validate summary and content"]
Validate --> Build["Build WorkNoteEntry<br/>set OwnerType/Id, AuthorGuid, ModifiedByGuid"]
Build --> DefaultVis["Normalize visibility<br/>Private vs Public"]
DefaultVis --> Persist["Persist via IWorkNoteStorage"]
Persist --> Return["Return created WorkNoteEntry"]
style Start fill:#fff,stroke:#333
```

**Diagram sources**
- [WorkNoteSystem.cs:70-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L102)
- [WorkNoteEntry.cs:20-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L102)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:73-97](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L97)

**Section sources**
- [WorkNoteSystem.cs:70-224](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L224)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:73-214](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L73-L214)
- [WorkNoteController.cs:83-250](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L83-L250)

### Task Management
- Individual tasks per silicon being with status transitions and statistics
- Project tasks with assignees, dependencies, and project-scoped metadata

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Running : Start
Pending --> Cancelled : Cancel
Running --> Completed : Complete
Running --> Failed : Fail(error)
```

**Diagram sources**
- [TaskSystem.cs:21-47](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L21-L47)
- [TaskSystem.cs:167-200](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L167-L200)

**Section sources**
- [TaskSystem.cs:242-717](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L717)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

### Integration Between Projects, Tasks, and Silicon Beings
- ProjectManager creates per-project task systems and work note systems
- ProjectTaskSystem stores tasks scoped to a project and supports assignees
- WorkNoteSystem supports both silicon being-owned and project-owned notes

```mermaid
sequenceDiagram
participant PM as "ProjectManager"
participant Proj as "ProjectSpace"
participant WNS as "WorkNoteSystem"
participant PTS as "ProjectTaskSystem"
participant FS as "FileSystemStorage"
PM->>Proj : Create ProjectSpace
PM->>FS : Create directory for project
PM->>WNS : Initialize WorkNoteSystem(Project)
PM->>PTS : Initialize ProjectTaskSystem(Project)
PM->>FS : Persist project index
```

**Diagram sources**
- [ProjectManager.cs:50-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L50-L87)
- [ProjectManager.cs:293-364](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L364)
- [ProjectSpace.cs:21-82](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L82)
- [WorkNoteSystem.cs:53-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L53-L59)
- [ProjectTaskSystem.cs:55-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L55-L64)

**Section sources**
- [ProjectManager.cs:293-364](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L364)
- [WorkNoteSystem.cs:53-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L53-L59)
- [ProjectTaskSystem.cs:55-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L55-L64)

### Practical Examples
- Project creation
  - Use controller endpoint or tool to create a project with a name and description
  - The system initializes storage and work note system for the project
- Task assignment
  - Assign silicon beings to a project so they can collaborate on project tasks
- Work note management
  - Create, read, update, delete, list, search, and generate directories for notes
- Progress tracking
  - Use task statistics and lists to monitor completion and status

**Section sources**
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ProjectTool.cs:146-164](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L146-L164)
- [WorkNoteController.cs:121-174](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L121-L174)
- [WorkNoteTool.cs:151-187](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L151-L187)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

### Relationship with Calendar Systems, Knowledge Networks, and Chat Systems
- Calendar systems: timeline tracking aligns with work notes’ chronological page numbering and timestamps
- Knowledge networks: work notes can serve as indexed knowledge entries with keywords and summaries
- Chat systems: notes and tasks can be referenced during conversations for context and progress updates

[No sources needed since this section provides conceptual relationships without analyzing specific files]

## Dependency Analysis
The system exhibits clear separation of concerns:
- Interfaces define contracts for managers, storage, and tools
- Default implementations provide concrete behavior
- Controllers and tools orchestrate operations
- Storage implementations persist data

```mermaid
graph LR
PC["ProjectController"] --> PM["IProjectManager"]
WNC["WorkNoteController"] --> WNS["WorkNoteSystem"]
TC["TaskController"] --> TS["TaskSystem"]
PT["ProjectTool"] --> PM
WNT["WorkNoteTool"] --> WNS
PM --> FSPM["ProjectManager"]
WNS --> IWS["IWorkNoteStorage"]
IWS --> FWS["FileSystemWorkNoteStorage"]
PTS["ProjectTaskSystem"] --> FS["FileSystemStorage"]
TS --> FS
```

**Diagram sources**
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ProjectTool.cs:96-144](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L96-L144)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L106-L149)
- [ProjectManager.cs:22-365](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L365)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

**Section sources**
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ProjectTool.cs:96-144](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L96-L144)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L106-L149)
- [ProjectManager.cs:22-365](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L365)
- [WorkNoteSystem.cs:21-225](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L225)
- [ProjectTaskSystem.cs:20-380](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L380)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [FileSystemWorkNoteStorage.cs:24-215](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L215)
- [FileSystemStorage.cs:24-119](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L119)

## Performance Considerations
- Work notes are stored in a single JSON file; operations are linear in the number of pages
- Consider indexing or splitting storage for very large note sets
- Task dependency resolution traverses all tasks; avoid excessive inter-task dependencies
- Use pagination and limits for search and listing APIs

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Project not found or not active/archived: verify project ID and status before archive/restore/destroy/update
- Work note not found: confirm page number or note ID; ensure correct owner type and ID
- Storage errors: check base directory permissions and disk availability
- Task dependency cycles: detect and prevent circular dependencies before adding

**Section sources**
- [ProjectController.cs:209-285](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L209-L285)
- [WorkNoteController.cs:121-174](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L121-L174)
- [WorkNoteTool.cs:189-230](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs#L189-L230)
- [ProjectManager.cs:90-170](file://src/SiliconLife.Default/Project/ProjectManager.cs#L90-L170)
- [TaskSystem.cs:684-716](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L684-L716)

## Conclusion
The project management and work notes system provides a robust foundation for organizing tasks, tracking progress, and maintaining structured knowledge. Its modular design supports scalable growth, while controllers and tools enable flexible integration with calendars, knowledge networks, and chat systems for comprehensive project visibility.

## Appendices
- API endpoints and tool parameters are defined in the controllers and tools for creating, reading, updating, deleting, listing, and searching notes and tasks
- Storage backends can be swapped by implementing the storage interfaces

[No sources needed since this section summarizes without analyzing specific files]