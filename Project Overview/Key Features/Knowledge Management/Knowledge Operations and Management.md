# Knowledge Operations and Management

<cite>
**Referenced Files in This Document**
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [KnowledgeView.cs](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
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
This document describes the Knowledge Operations and Management subsystem. It covers:
- CRUD operations for knowledge entries: Add, Update, Delete
- Validation and approval workflow: Validate and Reject
- Backup and restore mechanisms: Backup and Restore
- Persistence and concurrency: Save/Load and ReaderWriterLockSlim
- Practical curation workflows, quality assurance, and administrative operations
- Transaction-like semantics, rollback considerations, and error recovery
- Integration with the web interface and the tool system for automated knowledge processing

## Project Structure
The knowledge subsystem spans the Core and Default layers:
- Core defines the domain models, graph structure, and the IKnowledgeNetwork interface
- Default provides a concrete implementation backed by in-memory structures and JSON file persistence
- Web integrates the knowledge graph visualization and exposes a lightweight API
- Tools expose a standardized KnowledgeTool for AI-driven automation

```mermaid
graph TB
subgraph "Core"
IKN["IKnowledgeNetwork.cs"]
KE["KnowledgeEntry.cs"]
KT["KnowledgeTriple.cs"]
KG["KnowledgeGraph.cs"]
end
subgraph "Default"
KN["KnowledgeNetwork.cs"]
KC["KnowledgeController.cs"]
KV["KnowledgeView.cs"]
KVM["KnowledgeViewModel.cs"]
end
subgraph "Common"
KTl["KnowledgeTool.cs"]
end
IKN --> KN
KE --> KN
KT --> KN
KG --> KN
KC --> IKN
KV --> KC
KTl --> IKN
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L32)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)

**Section sources**
- [IKnowledgeNetwork.cs:17-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L17-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

## Core Components
- KnowledgeTriple: minimal, canonical triple with validation and identity
- KnowledgeEntry: triple plus metadata, versioning, validation, access control, change logs, related entries
- KnowledgeGraph: adjacency-indexed graph supporting fast lookups and traversal
- IKnowledgeNetwork: complete API surface for knowledge operations
- KnowledgeNetwork: default implementation with concurrency, persistence, and backup/restore

**Section sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

## Architecture Overview
The system follows a layered design:
- Domain layer (Core): models and interface define the contract
- Implementation layer (Default): concrete persistence and graph operations
- Web layer: renders knowledge graph and serves a simple API endpoint
- Tool layer: exposes a standardized tool for AI automation

```mermaid
classDiagram
class IKnowledgeNetwork {
+Initialize(storagePath)
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDescription) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry?
+QueryKnowledge(subject?, predicate?, obj?) KnowledgeEntry[]
+SearchKnowledge(searchTerm, maxResults) KnowledgeEntry[]
+GetRelationshipPath(startEntity, endEntity, maxDepth) RelationshipPath[]
+ValidateKnowledge(entryId, validator) bool
+RejectKnowledge(entryId, rejector) bool
+GetStatistics() GraphStatistics
+BfsTraversal(startEntity, maxDepth) string[]
+DfsTraversal(startEntity, maxDepth) string[]
+HasCycle() bool
+Save() void
+Load() void
+Backup(backupPath) void
+Restore(backupPath) void
}
class KnowledgeNetwork {
-Dictionary~string,KnowledgeEntry~ _entries
-KnowledgeGraph _graph
-string _storagePath
-ReaderWriterLockSlim _lock
+Initialize(...)
+AddKnowledge(...)
+UpdateKnowledge(...)
+DeleteKnowledge(...)
+GetKnowledgeById(...)
+QueryKnowledge(...)
+SearchKnowledge(...)
+GetRelationshipPath(...)
+ValidateKnowledge(...)
+RejectKnowledge(...)
+GetStatistics()
+BfsTraversal(...)
+DfsTraversal(...)
+HasCycle()
+Save()
+Load()
+Backup(...)
+Restore(...)
}
class KnowledgeTriple {
+string Subject
+string Predicate
+string Object
+string Id
+DateTime CreatedAt
+DateTime UpdatedAt
+double Confidence
+string Source
+string Category
+string[] Tags
+Dictionary~string,object~ Properties
+IsValid() bool
}
class KnowledgeEntry {
+string Id
+KnowledgeTriple Triple
+int Version
+string CreatedBy
+string ModifiedBy
+DateTime CreatedAt
+DateTime ModifiedAt
+KnowledgeValidationStatus ValidationStatus
+string[] ValidatedBy
+KnowledgeAccessLevel AccessLevel
+KnowledgeChangeLog[] ChangeHistory
+string[] RelatedEntryIds
+AddChangeLog(modifier, changeDescription) void
}
class KnowledgeGraph {
+Dictionary~string,Dictionary~string,string[]~ SubjectIndex
+Dictionary~string,Dictionary~string,string[]~ ObjectIndex
+Dictionary~string,(string, string)[]~ PredicateIndex
+HashSet~string~ TripleIds
+GraphStatistics Statistics
+AddTriple(subject, predicate, obj, tripleId) void
+RemoveTriple(subject, predicate, obj, tripleId) void
+GetSubjectRelations(subject) (string,string)[]
+GetObjectRelations(obj) (string,string)[]
+GetPredicateRelations(predicate) (string,string)[]
+GetAllSubjects() HashSet~string~
+GetAllObjects() HashSet~string~
+GetAllPredicates() HashSet~string~
+Clear() void
}
IKnowledgeNetwork <|.. KnowledgeNetwork
KnowledgeNetwork --> KnowledgeTriple : "stores"
KnowledgeNetwork --> KnowledgeEntry : "manages"
KnowledgeNetwork --> KnowledgeGraph : "indexes"
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

## Detailed Component Analysis

### CRUD Operations: Add, Update, Delete
- AddKnowledge
  - Validates triple via KnowledgeTriple.IsValid
  - Creates a KnowledgeEntry with initial metadata and adds it to in-memory dictionary and graph
  - Persists immediately via Save
- UpdateKnowledge
  - Removes old triple from graph, updates entry triple, appends change log, re-adds triple to graph
  - Persists immediately via Save
- DeleteKnowledge
  - Removes triple from graph and dictionary
  - Persists immediately via Save

Concurrency and persistence:
- All mutating operations acquire a write lock; reads acquire a read lock
- Save writes entries and graph indices to JSON files in the configured storage path

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Net as "KnowledgeNetwork"
participant Graph as "KnowledgeGraph"
participant FS as "File System"
Caller->>Net : AddKnowledge(triple, createdBy)
Net->>Net : EnterWriteLock()
Net->>Net : Validate triple
Net->>Net : Create KnowledgeEntry
Net->>Graph : AddTriple(subject,predicate,obj,id)
Net->>FS : Save()
FS-->>Net : OK
Net-->>Caller : KnowledgeEntry
Net->>Net : ExitWriteLock()
```

**Diagram sources**
- [KnowledgeNetwork.cs:49-76](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L76)
- [KnowledgeTriple.cs:81-86](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L81-L86)

**Section sources**
- [KnowledgeNetwork.cs:49-135](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L135)
- [KnowledgeTriple.cs:81-86](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L81-L86)

### Validation and Approval Workflow: Validate, Reject
- ValidateKnowledge
  - Marks entry as Verified, records validator, logs change
  - Persists immediately
- RejectKnowledge
  - Marks entry as Rejected and logs change
  - Persists immediately

```mermaid
flowchart TD
Start(["Validate/Reject Entry"]) --> CheckExists{"Entry exists?"}
CheckExists --> |No| ReturnFalse["Return false"]
CheckExists --> |Yes| Action{"Action type?"}
Action --> |Validate| SetVerified["Set status=Verified<br/>Add validator<br/>Add change log"]
Action --> |Reject| SetRejected["Set status=Rejected<br/>Add change log"]
SetVerified --> Persist["Save()"]
SetRejected --> Persist
Persist --> Done(["Done"])
ReturnFalse --> Done
```

**Diagram sources**
- [KnowledgeNetwork.cs:242-288](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L242-L288)
- [KnowledgeEntry.cs:85-96](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L85-L96)

**Section sources**
- [KnowledgeNetwork.cs:242-288](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L242-L288)
- [KnowledgeEntry.cs:58-96](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L58-L96)

### Backup and Restore
- Backup
  - Ensures backup directory exists
  - Copies entries.json and graph.json from storage path to backup path
- Restore
  - Copies backup files back to storage path
  - Calls Load to rebuild in-memory state

```mermaid
sequenceDiagram
participant Admin as "Admin"
participant Net as "KnowledgeNetwork"
participant FS as "File System"
Admin->>Net : Backup(backupPath)
Net->>FS : Copy entries.json and graph.json
FS-->>Net : OK
Admin->>Net : Restore(backupPath)
Net->>FS : Copy backup -> storage
Net->>Net : Load()
FS-->>Net : OK
```

**Diagram sources**
- [KnowledgeNetwork.cs:486-532](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L486-L532)

**Section sources**
- [KnowledgeNetwork.cs:486-532](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L486-L532)

### Save/Load Operations and Concurrency
- Save
  - Serializes entries dictionary and graph indices to JSON files
  - Uses camelCase and indented formatting
- Load
  - Deserializes JSON files into in-memory structures
  - Clears and rebuilds dictionaries and indices
- Concurrency
  - ReaderWriterLockSlim ensures mutual exclusion between writers and readers
  - All public operations are guarded by appropriate locks

```mermaid
flowchart TD
A["Save()"] --> B["Serialize entries to entries.json"]
B --> C["Serialize graph indices to graph.json"]
C --> D["Write files"]
E["Load()"] --> F{"entries.json exists?"}
F --> |Yes| G["Deserialize entries"]
G --> H["Rebuild _entries dict"]
F --> |No| I["Skip entries"]
E --> J{"graph.json exists?"}
J --> |Yes| K["Deserialize graph data"]
K --> L["Rebuild indices and stats"]
J --> |No| M["Skip graph"]
```

**Diagram sources**
- [KnowledgeNetwork.cs:399-481](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L399-L481)

**Section sources**
- [KnowledgeNetwork.cs:399-481](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L399-L481)

### Web Interface Integration
- KnowledgeController
  - Renders KnowledgeView for /knowledge
  - Exposes /api/knowledge/graph returning nodes and edges derived from stored triples
- KnowledgeView
  - Renders a page with a canvas-based graph visualization
  - Fetches graph data via JavaScript and draws nodes/edges

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant KC as "KnowledgeController"
participant Net as "IKnowledgeNetwork"
participant View as "KnowledgeView"
Browser->>KC : GET /knowledge
KC->>View : Render(KnowledgeViewModel)
View-->>Browser : HTML with JS
Browser->>KC : GET /api/knowledge/graph
KC->>Net : QueryKnowledge()
Net-->>KC : List<KnowledgeEntry>
KC-->>Browser : JSON { nodes, edges }
```

**Diagram sources**
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [IKnowledgeNetwork.cs:69-77](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L69-L77)

**Section sources**
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L32)

### Tool System Integration
- KnowledgeTool
  - Registers as tool "knowledge"
  - Accepts actions: add, query, update, delete, search, get_path, validate, stats
  - Delegates to IKnowledgeNetwork and returns structured ToolResult

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant Tool as "KnowledgeTool"
participant Net as "IKnowledgeNetwork"
AI->>Tool : Execute(action=add, params...)
Tool->>Net : AddKnowledge(triple, callerId)
Net-->>Tool : KnowledgeEntry
Tool-->>AI : ToolResult.success with entry_id
AI->>Tool : Execute(action=query/search/get_path/validate/stats)
Tool->>Net : Delegate
Net-->>Tool : Results
Tool-->>AI : ToolResult
```

**Diagram sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [IKnowledgeNetwork.cs:35-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L35-L153)

**Section sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [IKnowledgeNetwork.cs:35-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L35-L153)

## Dependency Analysis
- Coupling
  - KnowledgeNetwork depends on KnowledgeTriple, KnowledgeEntry, KnowledgeGraph, and System.Text.Json
  - Web layer depends on ServiceLocator to resolve IKnowledgeNetwork
  - Tool layer depends on IKnowledgeNetwork and ServiceLocator
- Cohesion
  - IKnowledgeNetwork encapsulates all knowledge operations, promoting high cohesion
- External dependencies
  - JSON serialization for persistence
  - File system for storage and backup
  - Web framework primitives for rendering and routing

```mermaid
graph LR
IKN["IKnowledgeNetwork"] <--implements --> KN["KnowledgeNetwork"]
KN --> KT["KnowledgeTriple"]
KN --> KE["KnowledgeEntry"]
KN --> KG["KnowledgeGraph"]
KC["KnowledgeController"] --> IKN
KV["KnowledgeView"] --> KC
KTl["KnowledgeTool"] --> IKN
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)

**Section sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)

## Performance Considerations
- Graph indexing
  - Adjacency indices enable O(1) average-time lookups for subject/object/predicate relations
- Traversal algorithms
  - BFS/DFS are bounded by maxDepth and graph density; consider limiting maxResults and maxDepth in UI/tool calls
- Serialization cost
  - Full JSON serialization on every write; consider batching or incremental updates for very large graphs
- Concurrency
  - ReaderWriterLockSlim allows concurrent reads; long-running write operations block readers

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Operation fails with invalid triple
  - Ensure subject, predicate, and object are non-empty before invoking Add or Update
- Validation/Reject returns false
  - Entry ID may not exist; verify the ID and retry
- Save/Load errors
  - Verify storage path initialization and file permissions
- Backup/Restore issues
  - Confirm both entries.json and graph.json exist in backup/source; ensure paths are correct
- Web graph not loading
  - Check /api/knowledge/graph endpoint returns nodes/edges; inspect browser console for fetch errors

**Section sources**
- [KnowledgeTriple.cs:81-86](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L81-L86)
- [KnowledgeNetwork.cs:49-135](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L135)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

## Conclusion
The Knowledge Operations and Management subsystem provides a robust, graph-backed knowledge engine with:
- Complete CRUD and validation workflows
- Built-in persistence and backup/restore
- Concurrent access control
- Web visualization and tool integration for automation

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Workflows and Examples
- Knowledge curation workflow
  - Add new facts via AddKnowledge
  - Validate entries using ValidateKnowledge after review
  - Update or delete as needed; each change increments Version and logs to ChangeHistory
- Quality assurance process
  - Use SearchKnowledge and QueryKnowledge to audit content
  - Use GetRelationshipPath to verify logical connections
  - Use GetStatistics to monitor growth and density
- Administrative operations
  - Use Backup to snapshot state before bulk operations
  - Use Restore to roll back after failed updates
  - Use Save/Load to migrate or repair corrupted state

[No sources needed since this section provides general guidance]