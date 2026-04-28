# Knowledge Tools

<cite>
**Referenced Files in This Document**
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs)
- [KnowledgeView.cs](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs)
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
This document describes the knowledge management tools that enable silicon beings to interact with knowledge networks. It focuses on the KnowledgeTool, which provides a unified entry point for AI agents to perform knowledge graph operations such as triple creation, querying, updates, deletions, semantic search, and network traversal. It also documents the underlying knowledge graph model, persistence, and web integration for visualization and discovery workflows.

## Project Structure
The knowledge management system spans three layers:
- Core abstractions and models define the knowledge graph and network contract.
- Default implementation provides a concrete knowledge network backed by an in-memory adjacency-list graph and JSON persistence.
- Common tools expose a standardized tool interface for AI agents to operate the knowledge network.
- Web integration renders a knowledge graph visualization and exposes a lightweight API for graph rendering.

```mermaid
graph TB
subgraph "Core"
IKN["IKnowledgeNetwork.cs"]
KG["KnowledgeGraph.cs"]
KT["KnowledgeTriple.cs"]
KE["KnowledgeEntry.cs"]
end
subgraph "Default Implementation"
KN["KnowledgeNetwork.cs"]
end
subgraph "Common Tools"
KTool["KnowledgeTool.cs"]
end
subgraph "Web Integration"
KC["KnowledgeController.cs"]
KVM["KnowledgeViewModel.cs"]
KV["KnowledgeView.cs"]
end
IKN --> KN
KT --> KN
KE --> KN
KG --> KN
KTool --> IKN
KC --> IKN
KV --> KC
KVM --> KC
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [KnowledgeTriple.cs:21-116](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L116)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)
- [KnowledgeViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L31)
- [KnowledgeView.cs:18-371](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L371)

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)
- [KnowledgeView.cs:18-371](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L371)

## Core Components
- KnowledgeTriple: The atomic unit of knowledge with subject, predicate, object, confidence, source, category, tags, and properties. Includes validation and equality semantics.
- KnowledgeEntry: A persisted knowledge unit wrapping a triple with metadata (versioning, timestamps, validation status, access level, change logs, and related entry references).
- KnowledgeGraph: An adjacency-list graph storing indices for subjects, objects, predicates, and IDs, enabling efficient traversals and queries.
- IKnowledgeNetwork: The contract defining initialization, CRUD operations, exact/fuzzy search, path finding, traversal, validation, statistics, and persistence.
- KnowledgeNetwork: The default implementation of IKnowledgeNetwork, coordinating an in-memory KnowledgeEntry dictionary and KnowledgeGraph, with thread-safe read/write locks and JSON persistence.
- KnowledgeTool: A tool implementing ITool for AI agents to add, query, update, delete, search, validate, compute stats, and discover relationship paths.
- Web Integration: A controller and view to render a knowledge graph visualization and expose a lightweight API endpoint for graph data.

**Section sources**
- [KnowledgeTriple.cs:21-116](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L116)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)
- [KnowledgeView.cs:18-371](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L371)

## Architecture Overview
The system separates concerns across layers:
- Model and graph live in the Core layer for portability and reuse.
- Default implementation encapsulates persistence and concurrency.
- Tools provide a standardized interface for AI agents.
- Web layer visualizes the knowledge graph and surfaces operational endpoints.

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
+Save()
+Load()
+Backup(backupPath)
+Restore(backupPath)
}
class KnowledgeNetwork {
-Dictionary~string, KnowledgeEntry~ _entries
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
+Dictionary~string, object~ Properties
+IsValid() bool
+ToString() string
+GetHashCode() int
+Equals(obj) bool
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
+Dictionary~string, Dictionary~string, string[]~ SubjectIndex
+Dictionary~string, Dictionary~string, string[]~ ObjectIndex
+Dictionary~string, (string, string)[]~ PredicateIndex
+HashSet~string~ TripleIds
+GraphStatistics Statistics
+AddTriple(subject, predicate, obj, tripleId) void
+RemoveTriple(subject, predicate, obj, tripleId) void
+GetSubjectRelations(subject) (string, string)[]
+GetObjectRelations(obj) (string, string)[]
+GetPredicateRelations(predicate) (string, string)[]
+GetAllSubjects() HashSet~string~
+GetAllObjects() HashSet~string~
+GetAllPredicates() HashSet~string~
+Clear() void
}
class KnowledgeTool {
-IKnowledgeNetwork _knowledgeNetwork
+Name string
+Description string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
IKnowledgeNetwork <|.. KnowledgeNetwork
KnowledgeNetwork --> KnowledgeGraph : "uses"
KnowledgeNetwork --> KnowledgeEntry : "stores"
KnowledgeEntry --> KnowledgeTriple : "contains"
KnowledgeTool --> IKnowledgeNetwork : "invokes"
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTriple.cs:21-116](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L116)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)

## Detailed Component Analysis

### KnowledgeTriple
- Purpose: Atomic knowledge unit with validation and identity.
- Key attributes: Subject, predicate, object, confidence, source, category, tags, properties.
- Equality and hashing: Based on subject/predicate/object tuple.
- Complexity: Validation is O(1); hashing uses a stable combination of core fields.

**Section sources**
- [KnowledgeTriple.cs:21-116](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L116)

### KnowledgeEntry
- Purpose: Persisted knowledge unit with lifecycle metadata and governance.
- Governance: Validation status, validators, access level, change history, related entries.
- Versioning: Incremental version on updates; last modified tracking.

**Section sources**
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)

### KnowledgeGraph
- Purpose: Efficient adjacency-list graph for triple indexing and traversal.
- Indices:
  - SubjectIndex: subject -> predicate -> objects
  - ObjectIndex: object -> predicate -> subjects
  - PredicateIndex: predicate -> pairs(subject, object)
- Operations:
  - AddTriple/RemoveTriple maintain indices and IDs.
  - Queries: GetSubjectRelations, GetObjectRelations, GetPredicateRelations.
  - Stats: Total triples, subjects, objects, predicates, averages.

```mermaid
flowchart TD
Start(["AddTriple(subject,predicate,obj,tripleId)"]) --> CheckSubject["Ensure SubjectIndex entry"]
CheckSubject --> CheckObject["Ensure ObjectIndex entry"]
CheckObject --> CheckPredicate["Ensure PredicateIndex entry"]
CheckPredicate --> InsertId["Insert tripleId into TripleIds"]
InsertId --> UpdateStats["UpdateStatistics()"]
UpdateStats --> End(["Done"])
```

**Diagram sources**
- [KnowledgeGraph.cs:54-89](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L54-L89)
- [KnowledgeGraph.cs:212-218](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L212-L218)

**Section sources**
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

### IKnowledgeNetwork and KnowledgeNetwork
- Contract: Full knowledge network operations including initialization, CRUD, search, pathfinding, traversal, validation, statistics, and persistence.
- Implementation:
  - Thread-safety: ReaderWriterLockSlim guards reads/writes.
  - Persistence: JSON serialization of entries and graph indices; separate files for entries and graph.
  - Traversals: BFS/DFS with configurable depth; cycle detection via recursion stack.
  - Pathfinding: Recursive backtracking with visited sets and path recording.

```mermaid
sequenceDiagram
participant Agent as "Caller"
participant Tool as "KnowledgeTool"
participant Net as "KnowledgeNetwork"
participant Graph as "KnowledgeGraph"
Agent->>Tool : Execute(action=add, params)
Tool->>Net : AddKnowledge(triple, createdBy)
Net->>Net : lock EnterWriteLock
Net->>Graph : AddTriple(subject,predicate,obj,id)
Graph-->>Net : indices updated
Net->>Net : Save()
Net-->>Tool : KnowledgeEntry
Tool-->>Agent : ToolResult.success
Net->>Net : lock ExitWriteLock
```

**Diagram sources**
- [KnowledgeTool.cs:167-241](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L241)
- [KnowledgeNetwork.cs:49-76](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L76)
- [KnowledgeGraph.cs:54-89](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L54-L89)

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)

### KnowledgeTool
- Purpose: Standardized tool interface for AI agents to operate the knowledge network.
- Actions: add, query, update, delete, search, get_path, validate, stats.
- Parameterization: JSON schema defines required and optional parameters per action.
- Execution: Dispatches to KnowledgeNetwork and returns structured ToolResult.

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant Tool as "KnowledgeTool"
participant Net as "KnowledgeNetwork"
AI->>Tool : Execute(action=search, search_term="quantum")
Tool->>Tool : parse parameters
Tool->>Net : SearchKnowledge("quantum", 50)
Net-->>Tool : List<KnowledgeEntry>
Tool-->>AI : ToolResult.success(entries)
```

**Diagram sources**
- [KnowledgeTool.cs:167-351](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L351)
- [KnowledgeNetwork.cs:189-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L189-L214)

**Section sources**
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)

### Web Integration (Visualization)
- Controller: Exposes GET /api/knowledge/graph returning nodes and edges derived from knowledge entries.
- View: Renders a canvas-based graph with interactive dragging and dynamic statistics panel.
- ViewModel: Provides typed model for page rendering.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Controller as "KnowledgeController"
participant Net as "KnowledgeNetwork"
Browser->>Controller : GET /api/knowledge/graph
Controller->>Net : QueryKnowledge()
Net-->>Controller : List<KnowledgeEntry>
Controller-->>Browser : JSON { nodes, edges }
```

**Diagram sources**
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)
- [KnowledgeNetwork.cs:156-184](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L184)
- [KnowledgeView.cs:332-364](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L332-L364)

**Section sources**
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)
- [KnowledgeViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L31)
- [KnowledgeView.cs:18-371](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L371)

## Dependency Analysis
- Coupling:
  - KnowledgeTool depends on IKnowledgeNetwork abstraction.
  - KnowledgeNetwork depends on KnowledgeGraph and KnowledgeEntry.
  - Web layer depends on IKnowledgeNetwork for rendering.
- Cohesion:
  - Core models encapsulate domain logic; Default implementation encapsulates persistence and concurrency.
  - Tools encapsulate parameter parsing and response formatting.
- External dependencies:
  - JSON serialization for persistence.
  - ReaderWriterLockSlim for concurrency.
  - Web rendering pipeline for visualization.

```mermaid
graph LR
KTool["KnowledgeTool.cs"] --> IKN["IKnowledgeNetwork.cs"]
KN["KnowledgeNetwork.cs"] --> KG["KnowledgeGraph.cs"]
KN --> KE["KnowledgeEntry.cs"]
KC["KnowledgeController.cs"] --> IKN
KV["KnowledgeView.cs"] --> KC
```

**Diagram sources**
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)
- [KnowledgeView.cs:18-371](file://src/SiliconLife.Default/Web/Views/KnowledgeView.cs#L18-L371)

**Section sources**
- [KnowledgeTool.cs:26-460](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L460)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeController.cs:17-77](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L77)

## Performance Considerations
- Indexing:
  - Adjacency-list indices enable O(1) average insertions and lookups per relation type.
  - Predicate index supports efficient filtering by relation.
- Querying:
  - Exact match query filters by substring containment; consider case-insensitive normalization and prefix/suffix indices for large datasets.
  - Fuzzy search scans entries and applies lowercasing; consider tokenization and inverted indices for scalability.
- Traversal:
  - BFS/DFS are O(V + E) with depth limits; ensure maxDepth bounds to prevent explosion.
  - Cycle detection uses recursion stack; monitor stack depth for very deep graphs.
- Concurrency:
  - ReaderWriterLockSlim allows concurrent reads; batch operations under write locks to minimize contention.
- Persistence:
  - JSON serialization is straightforward but may be improved with binary formats or streaming for large graphs.
  - Separate files for entries and graph reduce contention during save/load.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Initialization errors:
  - Ensure storage path is provided and accessible; initialize before operations.
- Validation failures:
  - Verify triples pass validation (non-empty subject/predicate/object).
- Operation failures:
  - Check entry existence for update/delete/validate; handle missing IDs gracefully.
- Serialization issues:
  - Confirm JSON property naming and case-insensitive deserialization options.
- Web rendering:
  - Verify /api/knowledge/graph endpoint returns nodes and edges; inspect browser console for fetch errors.

**Section sources**
- [KnowledgeNetwork.cs:34-44](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L34-L44)
- [KnowledgeNetwork.cs:49-76](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L76)
- [KnowledgeNetwork.cs:82-135](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L82-L135)
- [KnowledgeNetwork.cs:242-288](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L242-L288)
- [KnowledgeNetwork.cs:429-481](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L429-L481)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

## Conclusion
The knowledge management system provides a robust foundation for silicon beings to create, query, and traverse knowledge networks. The separation of concerns across Core, Default, Common, and Web layers enables extensibility, safety, and observability. By leveraging the KnowledgeTool and KnowledgeNetwork, agents can perform discovery workflows, concept linking, and information retrieval while maintaining graph integrity and performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Knowledge Discovery Workflow Examples
- Concept linking:
  - Add triples representing entities and relations.
  - Use BFS/DFS to explore connected concepts.
  - Validate and tag triples to improve trust and categorization.
- Information retrieval patterns:
  - Exact match queries for precise matches.
  - Fuzzy search for broad exploration.
  - Relationship path queries to discover multi-hop connections.
- Organization patterns:
  - Use categories and tags to group related triples.
  - Maintain access levels and validation statuses for governance.
  - Track change history for auditability.

[No sources needed since this section provides general guidance]