# Knowledge Management

<cite>
**Referenced Files in This Document**
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [KnowledgeView.cs](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [HelpLocalizationEnUS.cs](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs)
- [api-reference.md](file://docs/zh-HK/api-reference.md)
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
This document describes the knowledge management system enabling silicon beings to construct and utilize interconnected knowledge networks. It covers knowledge graph construction, triple management, semantic search, network visualization, and integration with silicon beings, chat, and project systems. Practical examples illustrate knowledge creation, network expansion, and search optimization, along with quality assurance and maintenance procedures for large-scale knowledge networks.

## Project Structure
The knowledge management system spans the Core and Default layers:
- Core defines the knowledge domain models and the network interface.
- Default implements the knowledge network, integrates with tools and web UI, and persists state.

```mermaid
graph TB
subgraph "Core"
IK["IKnowledgeNetwork.cs"]
KE["KnowledgeEntry.cs"]
KT["KnowledgeTriple.cs"]
KG["KnowledgeGraph.cs"]
end
subgraph "Default"
KN["KnowledgeNetwork.cs"]
KTl["KnowledgeTool.cs"]
KC["KnowledgeController.cs"]
KV["KnowledgeView.cs"]
KVM["KnowledgeViewModel.cs"]
end
IK --> KN
KE --> KN
KT --> KN
KG --> KN
KTl --> IK
KC --> IK
KV --> KC
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L32)

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

## Core Components
- KnowledgeTriple: Minimal unit of knowledge with subject, predicate, object, confidence, source, category, tags, and metadata.
- KnowledgeEntry: Triple plus metadata (versioning, creator/modifier, timestamps, validation, access level, related entries).
- KnowledgeGraph: Adjacency-list graph with subject/object/predicate indices for efficient traversal and queries.
- IKnowledgeNetwork: Complete API for CRUD, search, validation, traversal, and persistence.

**Section sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

## Architecture Overview
The system centers on a graph-backed knowledge network with:
- A default implementation persisting to JSON files.
- A tool for AI-driven operations.
- A web controller and view for visualization.
- Integration points with silicon beings, chat, and project systems.

```mermaid
graph TB
AI["AI/Chat/Tools"] --> Tool["KnowledgeTool.cs"]
Tool --> Net["KnowledgeNetwork.cs"]
Net --> Graph["KnowledgeGraph.cs"]
Net --> Store["JSON Storage<br/>entries.json / graph.json"]
UI["KnowledgeController.cs"] --> Net
UI --> View["KnowledgeView.cs"]
View --> VM["KnowledgeViewModel.cs"]
Proj["IProjectManager.cs"] -.-> Net
Chat["IChatService.cs"] -.-> Net
SB["SiliconBeingManager.cs"] -.-> Net
```

**Diagram sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Detailed Component Analysis

### Knowledge Graph Construction and Indices
The KnowledgeGraph maintains three indices:
- SubjectIndex: subject -> predicate -> [objects]
- ObjectIndex: object -> predicate -> [subjects]
- PredicateIndex: predicate -> [(subject, object)]

It also tracks all triple IDs and computes statistics.

```mermaid
classDiagram
class KnowledgeGraph {
+Dictionary~string,Dictionary~string,string[]~~ SubjectIndex
+Dictionary~string,Dictionary~string,string[]~~ ObjectIndex
+Dictionary~string,(string,string)[]~ PredicateIndex
+HashSet~string~ TripleIds
+GraphStatistics Statistics
+AddTriple(subject,predicate,obj,tripleId) void
+RemoveTriple(subject,predicate,obj,tripleId) void
+GetSubjectRelations(subject) (string,string)[]
+GetObjectRelations(obj) (string,string)[]
+GetPredicateRelations(predicate) (string,string)[]
+GetAllSubjects() HashSet~string~
+GetAllObjects() HashSet~string~
+GetAllPredicates() HashSet~string~
}
class GraphStatistics {
+int TotalTriples
+int TotalSubjects
+int TotalObjects
+int TotalPredicates
+double AverageRelationsPerSubject
+double AverageRelationsPerObject
}
KnowledgeGraph --> GraphStatistics : "has"
```

**Diagram sources**
- [KnowledgeGraph.cs:21-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L268)

**Section sources**
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

### Triple Management and Validation
- KnowledgeTriple encapsulates the triple with confidence, source, category, tags, and metadata.
- KnowledgeEntry augments triples with versioning, timestamps, validators, access control, and change logs.
- IKnowledgeNetwork exposes add, update, delete, query, search, validation, and traversal APIs.

```mermaid
classDiagram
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
+ToString() string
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
+AddChangeLog(modifier,desc) void
}
class IKnowledgeNetwork {
<<interface>>
+Initialize(storagePath) void
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDesc) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry
+QueryKnowledge(subject,predicate,obj) KnowledgeEntry[]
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
KnowledgeEntry --> KnowledgeTriple : "contains"
IKnowledgeNetwork --> KnowledgeEntry : "manages"
IKnowledgeNetwork --> KnowledgeTriple : "operates on"
```

**Diagram sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

**Section sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

### Default Knowledge Network Implementation
The default implementation manages an in-memory dictionary of entries and a KnowledgeGraph. It serializes to JSON files and supports concurrency via ReaderWriterLockSlim.

```mermaid
classDiagram
class KnowledgeNetwork {
-Dictionary~string,KnowledgeEntry~ _entries
-KnowledgeGraph _graph
-string _storagePath
-ReaderWriterLockSlim _lock
+Initialize(storagePath) void
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDesc) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry
+QueryKnowledge(subject,predicate,obj) KnowledgeEntry[]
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
KnowledgeNetwork --> KnowledgeGraph : "uses"
KnowledgeNetwork --> KnowledgeEntry : "stores"
```

**Diagram sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

**Section sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

### Semantic Search and Path Discovery
- Exact match query filters entries by substring matches against subject, predicate, and object.
- Fuzzy search considers subject, predicate, object, tags, and category.
- Relationship path discovery uses DFS/backtracking with a depth limit.

```mermaid
flowchart TD
Start(["Start Search"]) --> Mode{"Mode"}
Mode --> |Exact Match| Q["Filter by subject/predicate/object substrings"]
Mode --> |Fuzzy| F["Search subject/predicate/object/tags/category"]
Q --> Limit["Apply max results"]
F --> Limit
Limit --> Results(["Return entries"])
```

**Diagram sources**
- [KnowledgeNetwork.cs:156-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L214)

**Section sources**
- [KnowledgeNetwork.cs:156-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L214)

### Knowledge Extraction and Tool Integration
The KnowledgeTool provides a unified entry point for AI to add, query, update, delete, search, validate, and discover knowledge paths. It validates parameters and delegates to IKnowledgeNetwork.

```mermaid
sequenceDiagram
participant Caller as "Caller (AI)"
participant Tool as "KnowledgeTool"
participant Net as "IKnowledgeNetwork"
Caller->>Tool : Execute(action, params)
Tool->>Net : Add/Query/Update/Delete/Search/Validate/Path/Stats
Net-->>Tool : Result
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L167-L201)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

**Section sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

### Network Visualization and Web Integration
The KnowledgeController serves the knowledge graph page and exposes a JSON endpoint returning nodes and edges derived from stored triples. The KnowledgeView renders a canvas-based visualization with interactive dragging and statistics display.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Ctrl as "KnowledgeController"
participant Net as "IKnowledgeNetwork"
Browser->>Ctrl : GET /api/knowledge/graph
Ctrl->>Net : QueryKnowledge()
Net-->>Ctrl : List<KnowledgeEntry>
Ctrl-->>Browser : {nodes, edges}
Browser->>Ctrl : GET /knowledge
Ctrl-->>Browser : HTML with embedded JS
Browser->>Browser : JS loads graph JSON and draws canvas
```

**Diagram sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [KnowledgeView.cs:331-370](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L331-L370)
- [IKnowledgeNetwork.cs:56-77](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L56-L77)

**Section sources**
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)
- [KnowledgeView.cs:18-372](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L372)
- [KnowledgeViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L32)

### Integration with Silicon Beings, Chat, and Projects
- SiliconBeingManager orchestrates silicon beings’ ticks and can incorporate knowledge operations into their workflows.
- IChatService delivers messages to silicon beings, who can learn and store knowledge via KnowledgeTool.
- IProjectManager manages project spaces; knowledge can be scoped to projects and associated with tasks and work notes.

```mermaid
graph LR
Chat["IChatService.cs"] --> SB["SiliconBeingManager.cs"]
SB --> Tool["KnowledgeTool.cs"]
Tool --> Net["IKnowledgeNetwork.cs"]
Proj["IProjectManager.cs"] --> SB
Proj --> Net
```

**Diagram sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

**Section sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)

## Dependency Analysis
- Coupling: Default KnowledgeNetwork depends on Core models and IKnowledgeNetwork; KnowledgeTool depends on IKnowledgeNetwork; Web layer depends on IKnowledgeNetwork.
- Cohesion: Knowledge domain is cohesive in Core; Default adds persistence and tooling; Web adds visualization.
- Persistence: JSON serialization of entries and graph indices; ReaderWriterLockSlim ensures thread-safe reads/writes.
- External integration: ServiceLocator resolves IKnowledgeNetwork for tools and controllers.

```mermaid
graph TB
Core["Core Models"] --> Impl["Default Implementation"]
Impl --> Tool["KnowledgeTool"]
Impl --> Web["Web Layer"]
Tool --> Ext["External Systems"]
Web --> Ext
```

**Diagram sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)

**Section sources**
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:17-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L78)

## Performance Considerations
- Index-based lookups: Subject/Object/Predicate indices enable O(1) average-case relation retrieval.
- Serialization: JSON serialization is straightforward but may benefit from binary formats or streaming for very large graphs.
- Concurrency: ReaderWriterLockSlim allows concurrent reads; write operations are serialized.
- Traversals: BFS/DFS are bounded by maxDepth; cycle detection uses recursion stack to avoid infinite loops.
- Search limits: Fuzzy search applies maxResults to cap response size.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty knowledge graph: Ensure triples are added via KnowledgeTool or chat; verify storage files exist.
- Validation failures: Confirm entry exists and validator is authorized; check change logs.
- Search yields no results: Adjust search term or increase maxResults; verify tags and categories.
- Persistence errors: Check storage path permissions and disk availability; use Backup/Restore routines.
- Concurrency conflicts: Avoid simultaneous writes; rely on built-in locking.

**Section sources**
- [KnowledgeNetwork.cs:398-532](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L398-L532)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L167-L201)

## Conclusion
The knowledge management system provides a robust foundation for silicon beings to accumulate, organize, and utilize interconnected knowledge. Its graph-centric design, tool-driven operations, and web visualization enable scalable knowledge networks suitable for collaboration, exploration, and intelligent assistance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Knowledge creation
  - Use KnowledgeTool with action=add and parameters subject, predicate, object, confidence, source, category, tags.
  - Example parameters align with the tool’s parameter schema and help documentation.

- Network expansion
  - Add related triples incrementally; leverage fuzzy search to discover related concepts.
  - Use relationship path discovery to expand understanding between concepts.

- Search optimization
  - Prefer exact-match queries for known entities; use fuzzy search for exploratory discovery.
  - Apply tags and categories to improve recall and precision.

- Quality assurance
  - Set appropriate confidence scores; validate critical knowledge; maintain change logs.
  - Periodically review validation status and prune rejected or outdated entries.

- Maintenance
  - Back up knowledge graph regularly; monitor statistics for anomalies.
  - Use traversal APIs to detect cycles and ensure logical consistency.

**Section sources**
- [KnowledgeTool.cs:77-162](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L77-L162)
- [HelpLocalizationEnUS.cs:3215-3299](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L3215-L3299)
- [api-reference.md:660-728](file://docs/zh-HK/api-reference.md#L660-L728)