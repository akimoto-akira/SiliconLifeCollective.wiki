# Data Management Controllers

<cite>
**Referenced Files in This Document**
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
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
This document explains the data management controllers responsible for specialized content and workflow operations in the platform. It covers:
- Knowledge graph management via KnowledgeController
- Project coordination via ProjectController
- Temporal documentation via WorkNoteController
- Secure code execution via ExecutorController and supporting executors

It details the data models, query patterns, persistence strategies, integration with storage systems, search capabilities, collaboration features, and performance considerations for large datasets and concurrent access.

## Project Structure
The controllers are located under the web layer and delegate to core domain services and storage implementations:
- Controllers: KnowledgeController, ProjectController, WorkNoteController, ExecutorController
- Domain models: KnowledgeGraph, KnowledgeEntry, KnowledgeTriple, ProjectSpace, WorkNoteEntry, WorkNoteSystem
- Storage: IStorage, FileSystemStorage, IWorkNoteStorage, FileSystemWorkNoteStorage
- Executors: ExecutorBase, DiskExecutor, NetworkExecutor, CommandLineExecutor
- Project management: ProjectManager

```mermaid
graph TB
subgraph "Web Layer"
KC["KnowledgeController"]
PC["ProjectController"]
WNC["WorkNoteController"]
EC["ExecutorController"]
end
subgraph "Domain Services"
PM["ProjectManager"]
WNS["WorkNoteSystem"]
KG["KnowledgeGraph"]
end
subgraph "Storage"
IS["IStorage"]
FSS["FileSystemStorage"]
IWN["IWorkNoteStorage"]
FWNS["FileSystemWorkNoteStorage"]
end
subgraph "Executors"
EB["ExecutorBase"]
DE["DiskExecutor"]
NE["NetworkExecutor"]
CE["CommandLineExecutor"]
end
KC --> KG
PC --> PM
WNC --> WNS
PM --> WNS
PM --> FSS
WNS --> FWNS
FWNS --> FSS
EC --> DE
EC --> NE
EC --> CE
```

**Diagram sources**
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)
- [ProjectController.cs:16-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L1370)
- [WorkNoteController.cs:18-252](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L18-L252)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:23-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L412)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

**Section sources**
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)
- [ProjectController.cs:16-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L1370)
- [WorkNoteController.cs:18-252](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L18-L252)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)

## Core Components
- KnowledgeController: Renders the knowledge UI and exposes an API endpoint to export the knowledge graph as nodes and edges for visualization.
- ProjectController: Full CRUD and orchestration for projects, including work notes and tasks, with assignment and archival/restore/destroy lifecycle.
- WorkNoteController: Retrieves, lists, reads, searches, and generates directories for work notes owned by silicon beings.
- ExecutorController: Provides a status view and endpoint for executor health.

These controllers rely on:
- KnowledgeGraph and KnowledgeTriple for knowledge representation and traversal
- ProjectManager and ProjectSpace for project lifecycle and storage
- WorkNoteSystem and IWorkNoteStorage for page-based note management
- Executors for secure disk, network, and command-line operations

**Section sources**
- [KnowledgeController.cs:26-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L26-L76)
- [ProjectController.cs:28-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L28-L89)
- [WorkNoteController.cs:30-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L30-L49)
- [ExecutorController.cs:26-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L26-L60)

## Architecture Overview
The controllers act as HTTP handlers that parse URLs and dispatch to service methods. They use ServiceLocator to obtain skins, managers, and systems. Persistence is layered:
- IStorage/FileSystemStorage for lightweight key-value persistence (e.g., project index)
- IWorkNoteStorage/FileSystemWorkNoteStorage for page-based note storage
- Executors encapsulate and secure system-level operations

```mermaid
sequenceDiagram
participant Client as "Client"
participant KC as "KnowledgeController"
participant SL as "ServiceLocator"
participant KNet as "IKnowledgeNetwork"
participant KG as "KnowledgeGraph"
Client->>KC : GET /api/knowledge/graph
KC->>SL : Get IKnowledgeNetwork
SL-->>KC : IKnowledgeNetwork
KC->>KNet : QueryKnowledge()
KNet-->>KC : Entries[]
KC->>KG : Iterate entries<br/>build nodes/edges
KC-->>Client : JSON {nodes[], edges[]}
```

**Diagram sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [KnowledgeGraph.cs:135-183](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L135-L183)

**Section sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [KnowledgeGraph.cs:135-183](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L135-L183)

## Detailed Component Analysis

### KnowledgeController
- Responsibilities:
  - Serve the knowledge UI
  - Export knowledge graph as nodes and edges for visualization
- Data model:
  - KnowledgeEntry and KnowledgeTriple represent knowledge units
  - KnowledgeGraph stores adjacency indices for efficient traversal
- Query patterns:
  - Query all triples and build a node-edge structure for rendering
- Persistence:
  - Delegates to IKnowledgeNetwork (resolved via ServiceLocator)
- Collaboration:
  - Uses SkinManager for UI rendering

```mermaid
classDiagram
class KnowledgeController {
+Handle()
-Index()
-GetGraph()
}
class KnowledgeGraph {
+SubjectIndex
+ObjectIndex
+PredicateIndex
+TripleIds
+Statistics
+AddTriple()
+RemoveTriple()
+GetSubjectRelations()
+GetObjectRelations()
+GetPredicateRelations()
+GetAllSubjects()
+GetAllObjects()
+GetAllPredicates()
}
class KnowledgeEntry {
+Id
+Triple
+Version
+CreatedBy
+ModifiedBy
+CreatedAt
+ModifiedAt
+ValidationStatus
+AccessLevel
+RelatedEntryIds
+AddChangeLog()
}
class KnowledgeTriple {
+Subject
+Predicate
+Object
+Id
+CreatedAt
+UpdatedAt
+Confidence
+Source
+Category
+Tags
+Properties
+IsValid()
}
KnowledgeController --> KnowledgeGraph : "consumes"
KnowledgeEntry --> KnowledgeTriple : "contains"
```

**Diagram sources**
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)

**Section sources**
- [KnowledgeController.cs:26-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L26-L76)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)

### ProjectController
- Responsibilities:
  - Project lifecycle: list, create, archive, restore, destroy
  - Project detail and updates
  - Assignment/removal of silicon beings
  - Work notes: list, read, create, update, delete
  - Tasks: list, create, update, delete, assign, complete/fail/cancel
- Data model:
  - ProjectSpace defines project identity, status, timestamps, and storage path
- Persistence:
  - ProjectManager persists projects via IStorage and manages WorkNoteSystem instances per project
- Collaboration:
  - Integrates with WorkNoteSystem for project work notes

```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "ProjectController"
participant PM as "ProjectManager"
participant WNS as "WorkNoteSystem"
participant FWS as "FileSystemWorkNoteStorage"
Client->>PC : POST /api/projects/create
PC->>PM : CreateProject(name, description, createdBy)
PM-->>PC : ProjectSpace
PC-->>Client : JSON {success, data}
Client->>PC : GET /api/projects/{id}/work-notes/list
PC->>PM : GetWorkNoteSystem(projectId)
PM-->>PC : WorkNoteSystem
PC->>WNS : ListNotes()
WNS->>FWS : ListNotes(...)
FWS-->>WNS : List<WorkNoteEntry>
WNS-->>PC : List<WorkNoteEntry>
PC-->>Client : JSON {success, data[]}
```

**Diagram sources**
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ProjectController.cs:546-590](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L590)
- [ProjectManager.cs:49-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L49-L87)
- [ProjectManager.cs:292-327](file://src/SiliconLife.Default/Project/ProjectManager.cs#L292-L327)
- [WorkNoteSystem.cs:195-198](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L195-L198)
- [FileSystemWorkNoteStorage.cs:149-157](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L149-L157)

**Section sources**
- [ProjectController.cs:28-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L28-L89)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [ProjectController.cs:546-590](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L590)
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [ProjectManager.cs:49-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L49-L87)
- [ProjectManager.cs:292-327](file://src/SiliconLife.Default/Project/ProjectManager.cs#L292-L327)

### WorkNoteController
- Responsibilities:
  - List, read, directory generation, and search for work notes
  - Validates ownership and delegates to WorkNoteSystem
- Data model:
  - WorkNoteEntry captures per-page content, metadata, and ownership
  - WorkNoteSystem orchestrates create/read/update/delete/search
- Persistence:
  - FileSystemWorkNoteStorage stores all notes in a single JSON file with page-based indexing

```mermaid
flowchart TD
Start(["Request: Search Notes"]) --> Validate["Validate parameters<br/>beingId, keyword, maxResults"]
Validate --> Valid{"Valid?"}
Valid --> |No| Error["Return error JSON"]
Valid --> |Yes| Resolve["Resolve SiliconBeingManager"]
Resolve --> GetBeing["GetBeing(beingId)"]
GetBeing --> Found{"Found?"}
Found --> |No| NotFound["Return error JSON"]
Found --> |Yes| GetWNS["Get WorkNoteSystem"]
GetWNS --> Search["SearchNotes(keyword, maxCount)"]
Search --> Results["Map to response DTO"]
Results --> Done(["Return JSON"])
```

**Diagram sources**
- [WorkNoteController.cs:203-250](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L203-L250)
- [WorkNoteSystem.cs:216-224](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L216-L224)
- [FileSystemWorkNoteStorage.cs:185-208](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L185-L208)

**Section sources**
- [WorkNoteController.cs:30-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L30-L49)
- [WorkNoteController.cs:203-250](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L203-L250)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)

### ExecutorController and Secure Execution
- Responsibilities:
  - ExecutorController exposes a status endpoint for executors
  - Executors encapsulate and secure system operations:
    - DiskExecutor: file read/write/append/delete, directory listing, existence checks, file info
    - NetworkExecutor: HTTP requests with timeout and permission checks
    - CommandLineExecutor: command execution with injection detection and timeouts
- Data model:
  - ExecutorRequest and ExecutorResult define the request/response contract
  - ExecutorBase provides queueing, timeouts, and worker thread management

```mermaid
classDiagram
class ExecutorController {
+Handle()
-Index()
-GetStatus()
}
class ExecutorBase {
+DefaultTimeout
+IsRunning
+QueueCount
+Execute()
+Enqueue()
+Start()
+Stop()
#ExecuteCore()
+Dispose()
}
class DiskExecutor {
+Execute()
-ExecuteCore()
-ExecuteReadFile()
-ExecuteWriteFile()
-ExecuteAppendFile()
-ExecuteDeleteFile()
-ExecuteListDirectory()
-ExecuteCreateDirectory()
-ExecuteExists()
-ExecuteGetFileInfo()
-DetectEncoding()
-DetectEncodingFromContent()
-MightBeGBK()
}
class NetworkExecutor {
+Execute()
-ExecuteCore()
-EnumerateStringKeyValuePairs()
}
class CommandLineExecutor {
+Execute()
-ExecuteCore()
-DetectDangerousSeparator()
}
ExecutorController --> ExecutorBase : "status"
DiskExecutor <|-- ExecutorBase : "static"
NetworkExecutor <|-- ExecutorBase : "static"
CommandLineExecutor <|-- ExecutorBase : "static"
```

**Diagram sources**
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:23-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L412)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

**Section sources**
- [ExecutorController.cs:26-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L26-L60)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:23-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L412)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

## Dependency Analysis
- Controllers depend on ServiceLocator for UI skins and domain services
- ProjectController depends on ProjectManager for project operations and WorkNoteSystem for project work notes
- WorkNoteController depends on SiliconBeingManager and WorkNoteSystem
- KnowledgeController depends on IKnowledgeNetwork resolved via ServiceLocator
- Executors depend on PermissionManager via ServiceLocator for access control
- Storage abstractions decouple persistence from controllers

```mermaid
graph LR
KC["KnowledgeController"] --> SL["ServiceLocator"]
PC["ProjectController"] --> PM["ProjectManager"]
WNC["WorkNoteController"] --> SBM["SiliconBeingManager"]
PM --> WNS["WorkNoteSystem"]
WNS --> IWN["IWorkNoteStorage"]
IWN --> FWNS["FileSystemWorkNoteStorage"]
FWNS --> FSS["FileSystemStorage"]
EC["ExecutorController"] --> DE["DiskExecutor"]
EC --> NE["NetworkExecutor"]
EC --> CE["CommandLineExecutor"]
```

**Diagram sources**
- [KnowledgeController.cs:19-24](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L19-L24)
- [ProjectController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L19-L26)
- [WorkNoteController.cs:21-28](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L21-L28)
- [ProjectManager.cs:22-47](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L47)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-43](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L43)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [ExecutorController.cs:19-24](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L19-L24)
- [DiskExecutor.cs:23-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L55)
- [NetworkExecutor.cs:24-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L57)
- [CommandLineExecutor.cs:22-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L54)

**Section sources**
- [ProjectManager.cs:22-47](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L47)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-43](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L43)
- [FileSystemStorage.cs:24-47](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L47)
- [DiskExecutor.cs:23-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L55)
- [NetworkExecutor.cs:24-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L57)
- [CommandLineExecutor.cs:22-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L54)

## Performance Considerations
- Knowledge graph:
  - Adjacency indices enable O(1) predicate lookups and reduce traversal cost
  - Prefer batched queries and avoid repeated scans over large triple sets
- Work notes:
  - Current FileSystemWorkNoteStorage loads/saves a single JSON file; consider pagination or partitioning for very large note sets
  - Use maxResults in search to bound memory and CPU usage
- Projects:
  - ProjectManager caches WorkNoteSystem instances per project to avoid repeated initialization
  - Batch operations on project lists and minimize filesystem writes
- Executors:
  - Default timeouts prevent runaway operations; tune per-operation as needed
  - Use Enqueue for asynchronous processing to avoid blocking the UI thread
- Concurrency:
  - Controllers use ServiceLocator and internal locks in managers (e.g., ProjectManager) to guard shared state
  - Storage implementations use locks around file access to prevent corruption

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Knowledge graph export returns empty:
  - Ensure IKnowledgeNetwork is registered and QueryKnowledge returns entries
  - Verify nodes/edges construction logic
- Project operations fail:
  - Confirm ProjectManager availability and valid project IDs extracted from path
  - Check storage path creation and cleanup during destroy
- Work notes not found:
  - Validate owner type and owner ID parameters
  - Confirm page number ordering and note existence
- Executor failures:
  - Check permission denials via PermissionManager
  - Inspect timeouts and dangerous command separators for CommandLineExecutor
  - Review encoding detection for DiskExecutor

**Section sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [ProjectController.cs:463-476](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L463-L476)
- [ProjectManager.cs:136-170](file://src/SiliconLife.Default/Project/ProjectManager.cs#L136-L170)
- [WorkNoteController.cs:121-174](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L121-L174)
- [WorkNoteSystem.cs:109-127](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L109-L127)
- [DiskExecutor.cs:405-410](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L405-L410)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

## Conclusion
The controllers provide cohesive APIs for knowledge graph visualization, project lifecycle management, temporal documentation, and secure system command processing. Their design leverages domain models, storage abstractions, and executors to balance functionality, safety, and extensibility. For large-scale deployments, consider optimizing storage access patterns and adding indexing/search infrastructure to improve performance and scalability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Models and Persistence Strategies
- Knowledge:
  - KnowledgeTriple as atomic unit; KnowledgeGraph maintains indices for fast lookups
- Projects:
  - ProjectSpace persisted via IStorage; WorkNoteSystem per project via IWorkNoteStorage
- Work notes:
  - WorkNoteEntry per page; FileSystemWorkNoteStorage serializes to a single JSON file
- Executors:
  - ExecutorBase queues and runs requests; DiskExecutor/NetworkExecutor/CommandLineExecutor enforce permissions and timeouts

**Section sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [FileSystemWorkNoteStorage.cs:24-216](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs#L24-L216)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:23-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L412)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)