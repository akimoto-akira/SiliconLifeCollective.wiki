# Knowledge and Project Views

<cite>
**Referenced Files in This Document**
- [KnowledgeView.cs](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs)
- [ProjectView.cs](file://src/SiliconLife.Default/Web/Views/ProjectView.cs)
- [WorkNoteView.cs](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs)
- [ProjectTaskView.cs](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs)
- [ProjectViewModel.cs](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs)
- [WorkNoteViewModel.cs](file://src/SiliconLife.Default/Web/Models/WorkNoteViewModel.cs)
- [ProjectTaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/ProjectTaskViewModel.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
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
This document explains the knowledge management and project management views that power information organization and task tracking in the platform. It covers:
- KnowledgeView for interactive knowledge graph exploration
- ProjectView for browsing and navigating projects
- WorkNoteView for timeline-style note organization and reading
- ProjectTaskView for task assignment and tracking within projects

It also documents the integration with knowledge networks, project systems, and timeline management, along with data visualization patterns, collaboration features, and information organization strategies.

## Project Structure
The relevant components are organized into:
- Views: server-rendered HTML with embedded client-side scripts and styles
- Models: strongly typed view models passed from controllers to views
- Controllers: HTTP endpoints serving both HTML pages and JSON APIs
- Core services: knowledge graph, project management, and storage abstractions

```mermaid
graph TB
subgraph "Web Views"
KV["KnowledgeView.cs"]
PV["ProjectView.cs"]
WNV["WorkNoteView.cs"]
PTV["ProjectTaskView.cs"]
end
subgraph "Web Models"
KVM["KnowledgeViewModel.cs"]
PVM["ProjectViewModel.cs"]
WNM["WorkNoteViewModel.cs"]
PTM["ProjectTaskViewModel.cs"]
end
subgraph "Controllers"
KC["KnowledgeController.cs"]
PC["ProjectController.cs"]
WNC["WorkNoteController.cs"]
TC["TaskController.cs"]
end
subgraph "Core Services"
KG["KnowledgeGraph.cs"]
KN["KnowledgeNetwork.cs"]
IPM["IProjectManager.cs"]
PM["ProjectManager.cs"]
end
KV --> KVM
PV --> PVM
WNV --> WNM
PTV --> PTM
KC --> KN
PC --> PM
WNC --> PM
TC --> PM
KN --> KG
PM --> IPM
```

**Diagram sources**
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [ProjectView.cs:18-171](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L18-L171)
- [WorkNoteView.cs:20-295](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L20-L295)
- [ProjectTaskView.cs:20-283](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L20-L283)
- [KnowledgeViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L32)
- [ProjectViewModel.cs:16-34](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16-L34)
- [WorkNoteViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/WorkNoteViewModel.cs#L16-L32)
- [ProjectTaskViewModel.cs:16-22](file://src/SiliconLife.Default/Web/Models/ProjectTaskViewModel.cs#L16-L22)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [ProjectController.cs:17-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L1370)
- [WorkNoteController.cs:19-252](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L252)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [KnowledgeNetwork.cs:24-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L632)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)

**Section sources**
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [ProjectView.cs:18-171](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L18-L171)
- [WorkNoteView.cs:20-295](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L20-L295)
- [ProjectTaskView.cs:20-283](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L20-L283)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [ProjectController.cs:17-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L1370)
- [WorkNoteController.cs:19-252](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L252)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)

## Core Components
- KnowledgeView: Renders a knowledge graph page with a canvas-based visualization, stats panel, and drag-and-drop interactivity. It loads graph data via a JSON endpoint and renders nodes/edges with arrowheads and labels.
- ProjectView: Displays a paginated list of projects with counts and links to tasks and notes. It fetches project lists via an API and renders cards with status badges and metadata.
- WorkNoteView: Presents a grid of note cards with summaries and update timestamps, and a modal detail panel for reading full content. It supports Markdown rendering and lazy-loading of the Markdown parser.
- ProjectTaskView: Shows tasks scoped to a project with status indicators, priority badges, assignees, and creators. It fetches task lists via an API and renders cards with hover and status animations.

**Section sources**
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [ProjectView.cs:18-171](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L18-L171)
- [WorkNoteView.cs:20-295](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L20-L295)
- [ProjectTaskView.cs:20-283](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L20-L283)

## Architecture Overview
The views are rendered server-side and hydrated client-side with JavaScript. Controllers expose REST endpoints for data retrieval and mutations. Core services encapsulate domain logic for knowledge graphs and project/task/note systems.

```mermaid
sequenceDiagram
participant U as "User"
participant KV as "KnowledgeView"
participant KC as "KnowledgeController"
participant KN as "KnowledgeNetwork"
participant KG as "KnowledgeGraph"
U->>KV : Open Knowledge page
KV->>KC : GET /api/knowledge/graph
KC->>KN : QueryKnowledge()
KN->>KG : Get triples and indices
KG-->>KN : Graph statistics and triples
KN-->>KC : Entries and nodes/edges
KC-->>KV : JSON {nodes, edges}
KV-->>U : Draw graph on canvas
```

**Diagram sources**
- [KnowledgeView.cs:331-364](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L331-L364)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [KnowledgeNetwork.cs:156-184](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L184)
- [KnowledgeGraph.cs:135-183](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L135-L183)

## Detailed Component Analysis

### KnowledgeView: Knowledge Graph Exploration
- Rendering pipeline:
  - Server-side HTML with a canvas element and stats panel
  - Client-side initialization of canvas and event handlers
  - Circular layout algorithm for node placement
  - Drawing routines for edges (with arrows) and nodes (with labels)
  - Interactive drag-and-drop for nodes
- Data flow:
  - Fetches graph JSON from the KnowledgeController
  - Populates nodes and edges arrays
  - Updates stats panel and draws the graph
- Practical example:
  - Open the knowledge page to see a dynamic graph of knowledge triples
  - Drag nodes to reposition them
  - Hover to change cursor behavior

```mermaid
flowchart TD
Start(["User opens Knowledge page"]) --> LoadGraph["Fetch /api/knowledge/graph"]
LoadGraph --> Parse["Parse JSON {nodes, edges}"]
Parse --> Layout["Circular layout nodes"]
Layout --> Draw["Draw edges and nodes"]
Draw --> Stats["Update stats panel"]
Stats --> Interact{"User drags node?"}
Interact --> |Yes| Redraw["Redraw graph"]
Interact --> |No| Idle["Idle"]
Redraw --> Interact
```

**Diagram sources**
- [KnowledgeView.cs:107-150](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L107-L150)
- [KnowledgeView.cs:118-137](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L118-L137)
- [KnowledgeView.cs:152-221](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L152-L221)
- [KnowledgeView.cs:223-255](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L223-L255)
- [KnowledgeView.cs:257-318](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L257-L318)
- [KnowledgeView.cs:331-364](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L331-L364)

**Section sources**
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

### ProjectView: Project Management Overview
- Rendering pipeline:
  - Server-side HTML with project stats and a list container
  - Client-side fetch of project list via API
  - Dynamic rendering of project cards with status badges and links
- Data flow:
  - Fetches projects from ProjectController
  - Renders cards with links to tasks and notes
- Practical example:
  - Navigate to the projects page to browse active and archived projects
  - Click “Tasks” or “Notes” links to go to respective subsystems

```mermaid
sequenceDiagram
participant U as "User"
participant PV as "ProjectView"
participant PC as "ProjectController"
participant PM as "ProjectManager"
U->>PV : Open Projects page
PV->>PC : GET /api/projects/list
PC->>PM : ListProjects(includeArchived)
PM-->>PC : List<ProjectSpace>
PC-->>PV : JSON {success, data, total}
PV-->>U : Render project cards
```

**Diagram sources**
- [ProjectView.cs:162-168](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L162-L168)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [ProjectManager.cs:183-194](file://src/SiliconLife.Default/Project/ProjectManager.cs#L183-L194)

**Section sources**
- [ProjectView.cs:18-171](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L18-L171)
- [ProjectController.cs:91-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L91-L148)
- [ProjectManager.cs:183-194](file://src/SiliconLife.Default/Project/ProjectManager.cs#L183-L194)

### WorkNoteView: Timeline Management
- Rendering pipeline:
  - Server-side HTML with a grid for note cards and a detail panel
  - Client-side fetch of note list and detail content
  - Lazy-loading of Markdown renderer for content
  - Modal detail panel with close button
- Data flow:
  - Lists notes via WorkNoteController or ProjectController (project-scoped)
  - Reads individual note content via read endpoint
  - Renders summaries and metadata in cards
- Practical example:
  - Open a being’s work notes or a project’s work notes
  - Click a note card to open the detail panel
  - Close the panel to return to the grid

```mermaid
sequenceDiagram
participant U as "User"
participant WNV as "WorkNoteView"
participant WNC as "WorkNoteController"
participant PC as "ProjectController"
U->>WNV : Open Work Notes page
alt Project-scoped
WNV->>PC : GET /api/projects/{id}/work-notes/list
PC-->>WNV : JSON {success, data, total}
else Being-scoped
WNV->>WNC : GET /api/work-notes/list?beingId=...
WNC-->>WNV : JSON {success, data, total}
end
U->>WNV : Click note card
WNV->>WNC : GET /api/work-notes/read?beingId=...&pageNumber=N
WNC-->>WNV : JSON {success, data}
WNV-->>U : Show detail panel with Markdown
```

**Diagram sources**
- [WorkNoteView.cs:164-292](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L164-L292)
- [WorkNoteController.cs:83-119](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L83-L119)
- [ProjectController.cs:546-590](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L590)

**Section sources**
- [WorkNoteView.cs:20-295](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L20-L295)
- [WorkNoteController.cs:51-119](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L51-L119)
- [ProjectController.cs:493-542](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L493-L542)

### ProjectTaskView: Task Assignment and Tracking
- Rendering pipeline:
  - Server-side HTML with a back link and a tasks list container
  - Client-side fetch of tasks scoped to a project
  - Dynamic rendering of task cards with status, priority, assignees, and creators
- Data flow:
  - Fetches tasks from ProjectController
  - Renders cards with animated status indicators and priority badges
- Practical example:
  - Navigate to a project’s tasks page
  - Review task statuses and priorities
  - Use links to manage tasks (creation, updates, assignments, completion)

```mermaid
sequenceDiagram
participant U as "User"
participant PTV as "ProjectTaskView"
participant PC as "ProjectController"
U->>PTV : Open Project Tasks page
PTV->>PC : GET /api/projects/{id}/tasks/list
PC-->>PTV : JSON {success, data}
PTV-->>U : Render task cards with status/priority/assignees
```

**Diagram sources**
- [ProjectTaskView.cs:274-281](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L274-L281)
- [ProjectController.cs:66-84](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L66-L84)

**Section sources**
- [ProjectTaskView.cs:20-283](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L20-L283)
- [ProjectController.cs:64-84](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L64-L84)

### Knowledge Visualization Components
- Canvas-based rendering:
  - Nodes and edges are drawn with 2D context
  - Edges include arrowheads and midpoint labels
  - Nodes include labels and circular outlines
- Interaction:
  - Mouse events for dragging nodes
  - Cursor changes based on hover state
- Layout:
  - Circular layout centers nodes around the canvas center
- Practical example:
  - Explore knowledge relationships by dragging nodes to organize clusters

```mermaid
flowchart TD
Init["initCanvas()"] --> Layout["layoutNodes()"]
Layout --> Draw["drawGraph()"]
Draw --> Edges["drawEdges()"]
Draw --> Nodes["drawNodes()"]
Edges --> Stats["updateStats()"]
Nodes --> Stats
Stats --> Interact["onMouseDown/onMouseMove/onMouseUp"]
```

**Diagram sources**
- [KnowledgeView.cs:107-115](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L107-L115)
- [KnowledgeView.cs:118-137](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L118-L137)
- [KnowledgeView.cs:139-150](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L139-L150)
- [KnowledgeView.cs:152-221](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L152-L221)
- [KnowledgeView.cs:223-255](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L223-L255)
- [KnowledgeView.cs:320-329](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L320-L329)
- [KnowledgeView.cs:277-318](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L277-L318)

**Section sources**
- [KnowledgeView.cs:92-370](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L92-L370)

### Project Workflow Management
- Lifecycle:
  - Create, archive, restore, and destroy projects
  - Assign and remove silicon beings from projects
- Data access:
  - ProjectController exposes CRUD and membership endpoints
  - ProjectManager persists and manages project data
- Practical example:
  - Create a project, assign team members, and navigate to tasks and notes

```mermaid
sequenceDiagram
participant U as "User"
participant PC as "ProjectController"
participant PM as "ProjectManager"
U->>PC : POST /api/projects/create
PC->>PM : CreateProject(name, description, createdBy)
PM-->>PC : ProjectSpace
PC-->>U : {success, data}
U->>PC : POST /api/projects/{id}/archive
PC->>PM : ArchiveProject(id)
PM-->>PC : bool
PC-->>U : {success, error?}
```

**Diagram sources**
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ProjectController.cs:209-233](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L209-L233)
- [ProjectManager.cs:49-87](file://src/SiliconLife.Default/Project/ProjectManager.cs#L49-L87)
- [ProjectManager.cs:89-110](file://src/SiliconLife.Default/Project/ProjectManager.cs#L89-L110)

**Section sources**
- [ProjectController.cs:32-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L32-L89)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)

### Work Note Organization Systems
- Scoping:
  - Being-scoped: per-silicon-being notes
  - Project-scoped: shared notes within a project
- Operations:
  - List, read, create, update, and delete notes
  - Directory generation and keyword search
- Practical example:
  - Create a project note, update it, and view it in the detail panel with Markdown rendering

```mermaid
sequenceDiagram
participant U as "User"
participant PC as "ProjectController"
participant PM as "ProjectManager"
participant WNS as "WorkNoteSystem"
U->>PC : POST /api/projects/{id}/work-notes/create
PC->>PM : GetWorkNoteSystem(id)
PM-->>PC : WorkNoteSystem
PC->>WNS : CreateNote(summary, content, keywords, authorId)
WNS-->>PC : WorkNote
PC-->>U : {success, data}
```

**Diagram sources**
- [ProjectController.cs:654-728](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L654-L728)
- [ProjectManager.cs:293-327](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L327)

**Section sources**
- [WorkNoteController.cs:51-174](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L51-L174)
- [ProjectController.cs:546-652](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L652)
- [ProjectManager.cs:293-327](file://src/SiliconLife.Default/Project/ProjectManager.cs#L293-L327)

### Data Visualization Patterns
- Knowledge graph:
  - Adjacency list indices for fast lookups
  - Canvas drawing for scalable rendering
  - Interactive node manipulation
- Project and tasks:
  - Card-based layouts with status badges and priority indicators
  - Hover effects and subtle animations for feedback
- Timeline notes:
  - Grid layout for dense information density
  - Modal detail panels for focused reading

**Section sources**
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [KnowledgeNetwork.cs:24-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L632)
- [ProjectView.cs:44-92](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L44-L92)
- [ProjectTaskView.cs:46-174](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L46-L174)
- [WorkNoteView.cs:47-162](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L47-L162)

### Collaborative Features and Information Organization
- Collaboration:
  - Project membership management (assign/remove beings)
  - Task assignees and creators displayed in task cards
  - Work notes authored by individuals or projects
- Organization:
  - Hierarchical navigation: projects → tasks → notes
  - Status-driven filtering and sorting
  - Priority-based emphasis in task cards
  - Tagging and keyword indexing in knowledge and notes

**Section sources**
- [ProjectController.cs:387-461](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L387-L461)
- [ProjectTaskView.cs:176-281](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L176-L281)
- [WorkNoteController.cs:203-250](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L203-L250)

## Dependency Analysis
- Views depend on:
  - Models for data binding
  - Controllers for API endpoints
- Controllers depend on:
  - Core services (ProjectManager, KnowledgeNetwork)
  - Storage implementations for persistence
- Core services depend on:
  - Domain models (ProjectSpace, KnowledgeGraph)
  - Storage abstractions

```mermaid
graph LR
KV["KnowledgeView"] --> KVM["KnowledgeViewModel"]
PV["ProjectView"] --> PVM["ProjectViewModel"]
WNV["WorkNoteView"] --> WNM["WorkNoteViewModel"]
PTV["ProjectTaskView"] --> PTM["ProjectTaskViewModel"]
KC["KnowledgeController"] --> KN["KnowledgeNetwork"]
PC["ProjectController"] --> PM["ProjectManager"]
WNC["WorkNoteController"] --> PM
TC["TaskController"] --> PM
KN --> KG["KnowledgeGraph"]
PM --> IPM["IProjectManager"]
```

**Diagram sources**
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [ProjectView.cs:18-171](file://src/SiliconLife.Default/Web/Views/ProjectView.cs#L18-L171)
- [WorkNoteView.cs:20-295](file://src/SiliconLife.Default/Web/Views/WorkNoteView.cs#L20-L295)
- [ProjectTaskView.cs:20-283](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L20-L283)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [ProjectController.cs:17-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L1370)
- [WorkNoteController.cs:19-252](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L252)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [KnowledgeNetwork.cs:24-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L632)
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)

**Section sources**
- [KnowledgeNetwork.cs:24-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L632)
- [ProjectManager.cs:22-366](file://src/SiliconLife.Default/Project/ProjectManager.cs#L22-L366)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)

## Performance Considerations
- Knowledge graph:
  - Adjacency indices enable fast relation queries
  - Canvas rendering scales to moderate graph sizes; consider virtualization for very large graphs
- Project and tasks:
  - Client-side rendering of cards is lightweight; pagination or infinite scroll could improve UX for large datasets
- Work notes:
  - Lazy-loading of Markdown reduces initial payload
  - Consider debounced search and caching for frequent queries

## Troubleshooting Guide
- Knowledge graph not rendering:
  - Verify the graph endpoint returns nodes and edges
  - Check browser console for errors during canvas initialization
- Project list empty:
  - Confirm the API returns data and the view populates the list container
  - Ensure includeArchived parameter is set appropriately
- Work notes detail fails to load:
  - Validate beingId or project ID parameters
  - Confirm the note exists and is readable
- Task list empty:
  - Ensure the project ID is valid and tasks exist
  - Check status filters and visibility settings

**Section sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [WorkNoteController.cs:83-119](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L83-L119)
- [ProjectTaskView.cs:274-281](file://src/SiliconLife.Default/Web/Views/ProjectTaskView.cs#L274-L281)

## Conclusion
The knowledge and project views provide a cohesive system for exploring knowledge graphs, organizing projects, and managing timelines and tasks. The server-rendered views integrate seamlessly with client-side scripts to deliver responsive, interactive experiences. The underlying controllers and core services ensure robust data access and persistence, enabling collaboration and scalable information organization.