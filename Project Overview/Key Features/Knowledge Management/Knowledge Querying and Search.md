# Knowledge Querying and Search

<cite>
**Referenced Files in This Document**
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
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
This document explains the Knowledge Querying and Search subsystem, covering exact match queries, fuzzy search, relationship path finding, and traversal algorithms. It also documents the GraphStatistics collection and network analysis capabilities, along with practical examples, optimization techniques, and performance tuning for large knowledge networks.

## Project Structure
The knowledge querying and search functionality spans several layers:
- Core abstractions define the contract and data models.
- Default implementation provides concrete operations and persistence.
- Tools expose the functionality to AI agents and external systems.
- Web controller surfaces graph visualization and basic API endpoints.

```mermaid
graph TB
subgraph "Core Layer"
IKN["IKnowledgeNetwork.cs"]
KG["KnowledgeGraph.cs"]
KE["KnowledgeEntry.cs"]
KT["KnowledgeTriple.cs"]
end
subgraph "Default Implementation"
KN["KnowledgeNetwork.cs"]
end
subgraph "Common Layer"
KTl["KnowledgeTool.cs"]
end
subgraph "Web Layer"
KC["KnowledgeController.cs"]
end
IKN --> KN
KG --> KN
KE --> KN
KT --> KN
KTl --> IKN
KC --> IKN
```

**Diagram sources**
- [IKnowledgeNetwork.cs:1-192](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L1-L192)
- [KnowledgeGraph.cs:1-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L1-L268)
- [KnowledgeEntry.cs:1-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L1-L166)
- [KnowledgeTriple.cs:1-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L1-L117)
- [KnowledgeNetwork.cs:1-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L1-L632)
- [KnowledgeTool.cs:1-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L1-L461)
- [KnowledgeController.cs:1-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L1-L78)

**Section sources**
- [IKnowledgeNetwork.cs:1-192](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L1-L192)
- [KnowledgeGraph.cs:1-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L1-L268)
- [KnowledgeNetwork.cs:1-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L1-L632)
- [KnowledgeTool.cs:1-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L1-L461)
- [KnowledgeController.cs:1-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L1-L78)

## Core Components
- IKnowledgeNetwork: Defines the contract for knowledge operations including exact match query, fuzzy search, relationship path finding, traversals, validation, statistics, and persistence.
- KnowledgeGraph: Adjacency-list backed graph with subject/object/predicate indices and statistics.
- KnowledgeEntry and KnowledgeTriple: Data models for knowledge units and triples, including metadata and validation.
- KnowledgeNetwork: Default implementation providing thread-safe operations, locking, persistence, and traversal algorithms.
- KnowledgeTool: Tool wrapper exposing actions to AI agents (add, query, update, delete, search, get_path, validate, stats).
- KnowledgeController: Web endpoint for graph visualization.

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeGraph.cs:21-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L267)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)

## Architecture Overview
The system is layered:
- Core defines the interface and graph/statistics models.
- Default implements the interface with concurrency control and persistence.
- Tools and Web integrate with the interface to expose operations externally.

```mermaid
classDiagram
class IKnowledgeNetwork {
+Initialize(storagePath)
+AddKnowledge(triple, createdBy) KnowledgeEntry
+UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDescription) bool
+DeleteKnowledge(entryId, deletedBy) bool
+GetKnowledgeById(entryId) KnowledgeEntry?
+QueryKnowledge(subject?, predicate?, obj?) KnowledgeEntry[]
+SearchKnowledge(searchTerm, maxResults=50) KnowledgeEntry[]
+GetRelationshipPath(startEntity, endEntity, maxDepth=5) RelationshipPath[]
+ValidateKnowledge(entryId, validator) bool
+RejectKnowledge(entryId, rejector) bool
+GetStatistics() GraphStatistics
+BfsTraversal(startEntity, maxDepth=3) string[]
+DfsTraversal(startEntity, maxDepth=3) string[]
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
+GetStatistics() GraphStatistics
+BfsTraversal(...)
+DfsTraversal(...)
+HasCycle() bool
+Save()
+Load()
+Backup(...)
+Restore(...)
-DfsRecursive(...)
-HasCycleRecursive(...)
-FindPaths(...)
}
class KnowledgeGraph {
+Dictionary~string, Dictionary~string, string[]~ SubjectIndex
+Dictionary~string, Dictionary~string, string[]~ ObjectIndex
+Dictionary~string, (string Subject, string Object)[]~ PredicateIndex
+HashSet~string~ TripleIds
+GraphStatistics Statistics
+AddTriple(subject, predicate, obj, tripleId)
+RemoveTriple(subject, predicate, obj, tripleId)
+GetSubjectRelations(subject) (string, string)[]
+GetObjectRelations(obj) (string, string)[]
+GetPredicateRelations(predicate) (string, string)[]
+GetAllSubjects() HashSet~string~
+GetAllObjects() HashSet~string~
+GetAllPredicates() HashSet~string~
+Clear()
}
class GraphStatistics {
+int TotalTriples
+int TotalSubjects
+int TotalObjects
+int TotalPredicates
+double AverageRelationsPerSubject
+double AverageRelationsPerObject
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
+AddChangeLog(modifier, changeDescription)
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
IKnowledgeNetwork <|.. KnowledgeNetwork
KnowledgeNetwork --> KnowledgeGraph : "uses"
KnowledgeNetwork --> KnowledgeEntry : "manages"
KnowledgeEntry --> KnowledgeTriple : "contains"
KnowledgeGraph --> GraphStatistics : "updates"
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeGraph.cs:21-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L267)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)

## Detailed Component Analysis

### Exact Match Query: QueryKnowledge
- Purpose: Filter knowledge entries by subject, predicate, and/or object using substring matching (case-insensitive).
- Behavior:
  - Accepts optional filters for subject, predicate, and object.
  - Applies case-insensitive substring checks against triple fields.
  - Returns a list of matching KnowledgeEntry objects.
- Concurrency: Uses reader lock during read operations.
- Complexity:
  - Linear scan over entries: O(N).
  - Filtering cost depends on string comparison per entry.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "KnowledgeTool"
participant Net as "KnowledgeNetwork"
participant Graph as "KnowledgeGraph"
Client->>Tool : "action=query, subject=?, predicate=?, object=?"
Tool->>Net : QueryKnowledge(subject?, predicate?, obj?)
Net->>Net : Enter read lock
Net->>Net : Iterate entries and apply filters
Net-->>Tool : List<KnowledgeEntry>
Net->>Net : Exit read lock
Tool-->>Client : Results payload
```

**Diagram sources**
- [KnowledgeTool.cs:246-271](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L246-L271)
- [KnowledgeNetwork.cs:156-184](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L184)

**Section sources**
- [IKnowledgeNetwork.cs:62-69](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L62-L69)
- [KnowledgeNetwork.cs:156-184](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L184)
- [KnowledgeTool.cs:246-271](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L246-L271)

### Fuzzy Search: SearchKnowledge
- Purpose: Perform substring search across subject, predicate, object, tags, and category fields.
- Behavior:
  - Converts search term to lowercase.
  - Filters entries where any of the above fields contain the term.
  - Limits results to maxResults (default 50).
- Concurrency: Uses reader lock during read operations.
- Complexity:
  - Linear scan over entries: O(N).
  - Per-entry checks involve lowercasing and substring operations.

```mermaid
flowchart TD
Start(["SearchKnowledge(searchTerm, maxResults)"]) --> CheckEmpty["Is searchTerm empty?"]
CheckEmpty --> |Yes| ReturnEmpty["Return empty list"]
CheckEmpty --> |No| LowerTerm["term = searchTerm.ToLower()"]
LowerTerm --> Iterate["Iterate entries"]
Iterate --> Match{"Any field contains term?"}
Match --> |Yes| Collect["Collect entry"]
Match --> |No| Next["Next entry"]
Collect --> Limit{"Reached maxResults?"}
Limit --> |Yes| Done["Return collected"]
Limit --> |No| Iterate
Next --> Iterate
Done --> End(["Exit"])
ReturnEmpty --> End
```

**Diagram sources**
- [KnowledgeNetwork.cs:189-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L189-L214)

**Section sources**
- [IKnowledgeNetwork.cs:71-77](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L71-L77)
- [KnowledgeNetwork.cs:189-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L189-L214)
- [KnowledgeTool.cs:322-351](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L322-L351)

### Relationship Path Finding: GetRelationshipPath
- Purpose: Find all paths between two entities up to a given depth, returning node sequences and relation labels.
- Algorithm:
  - Backtracking DFS variant.
  - Maintains visited set to avoid revisiting nodes in the current path.
  - Builds path and relations lists incrementally.
  - Stops when target reached and path length > 1.
- Output:
  - List of RelationshipPath objects with Nodes and Relations sequences.
- Concurrency: Uses reader lock during read operations.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "KnowledgeTool"
participant Net as "KnowledgeNetwork"
participant Graph as "KnowledgeGraph"
Client->>Tool : "action=get_path, start_entity, end_entity, max_depth"
Tool->>Net : GetRelationshipPath(start, end, maxDepth)
Net->>Net : Enter read lock
Net->>Net : visited={}, path=[start], relations=[]
Net->>Net : FindPaths(current=start, ...)
alt Found target
Net-->>Net : Add path to results
end
Net-->>Tool : List<RelationshipPath>
Net->>Net : Exit read lock
Tool-->>Client : Paths payload
```

**Diagram sources**
- [KnowledgeTool.cs:356-381](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L356-L381)
- [KnowledgeNetwork.cs:219-237](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L219-L237)
- [KnowledgeNetwork.cs:585-617](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L585-L617)

**Section sources**
- [IKnowledgeNetwork.cs:79-86](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L79-L86)
- [KnowledgeNetwork.cs:219-237](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L219-L237)
- [KnowledgeNetwork.cs:585-617](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L585-L617)
- [IKnowledgeNetwork.cs:158-191](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L158-L191)

### Traversal Algorithms: BFSTraversal and DfsTraversal
- BFS:
  - Level-order traversal with queue.
  - Visits entities up to maxDepth.
  - Returns ordered list of visited entities.
- DFS:
  - Recursive traversal with visited set.
  - Respects maxDepth and avoids cycles via visited.
- Both use reader locks and leverage KnowledgeGraph.GetSubjectRelations for neighbor discovery.

```mermaid
flowchart TD
BFSStart(["BfsTraversal(startEntity, maxDepth)"]) --> Init["visited={}, queue.enqueue((start,0)), visited.add(start)"]
Init --> LoopQ{"queue not empty?"}
LoopQ --> |Yes| Deq["(current, depth)=dequeue"]
Deq --> AddRes["result.add(current)"]
AddRes --> Depth{"depth >= maxDepth?"}
Depth --> |Yes| LoopQ
Depth --> |No| Neigh["GetSubjectRelations(current)"]
Neigh --> VisitNeigh{"for each (pred,obj) not visited"}
VisitNeigh --> |Yes| Enq["visited.add(obj); enqueue((obj,depth+1))"]
VisitNeigh --> |No| LoopQ
Enq --> LoopQ
LoopQ --> |No| BFSEnd(["Return result"])
DFSStart(["DfsTraversal(startEntity, maxDepth)"]) --> DFSInit["visited={}, dfsRecursive(start,0,maxDepth)"]
DFSInit --> DFSRec["DfsRecursive(entity, depth, ...)"]
DFSRec --> DFSStop{"depth>maxDepth or visited?"}
DFSStop --> |Yes| DFSReturn["return"]
DFSStop --> |No| DFSVisit["visited.add(entity); result.add(entity)"]
DFSVisit --> DFSNeigh["GetSubjectRelations(entity)"]
DFSNeigh --> DFSLoop{"for each (pred,obj) not visited"}
DFSLoop --> |Yes| DFSRecurse["dfsRecursive(obj, depth+1, ...)"]
DFSLoop --> |No| DFSReturn
DFSRecurse --> DFSReturn
DFSReturn --> DFSEnd(["Return result"])
```

**Diagram sources**
- [KnowledgeNetwork.cs:309-346](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L309-L346)
- [KnowledgeNetwork.cs:351-367](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L351-L367)
- [KnowledgeNetwork.cs:539-555](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L539-L555)

**Section sources**
- [IKnowledgeNetwork.cs:111-124](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L111-L124)
- [KnowledgeNetwork.cs:309-346](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L309-L346)
- [KnowledgeNetwork.cs:351-367](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L351-L367)
- [KnowledgeNetwork.cs:539-555](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L539-L555)

### GraphStatistics and Network Analysis
- GraphStatistics provides counts and averages:
  - TotalTriples, TotalSubjects, TotalObjects, TotalPredicates.
  - AverageRelationsPerSubject and AverageRelationsPerObject computed from totals.
- KnowledgeNetwork exposes GetStatistics() via reader lock.
- KnowledgeController renders a graph visualization by querying all triples and building nodes/edges.

```mermaid
classDiagram
class GraphStatistics {
+int TotalTriples
+int TotalSubjects
+int TotalObjects
+int TotalPredicates
+double AverageRelationsPerSubject
+double AverageRelationsPerObject
}
class KnowledgeNetwork {
+GetStatistics() GraphStatistics
}
class KnowledgeController {
+GetGraph()
}
KnowledgeNetwork --> GraphStatistics : "returns"
KnowledgeController --> KnowledgeNetwork : "queries"
```

**Diagram sources**
- [KnowledgeGraph.cs:236-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L236-L267)
- [KnowledgeNetwork.cs:293-304](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L293-L304)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

**Section sources**
- [KnowledgeGraph.cs:236-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L236-L267)
- [KnowledgeNetwork.cs:293-304](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L293-L304)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

### Practical Examples and Patterns
- Exact match query:
  - Filter by subject/predicate/object to narrow down triples.
  - Combine filters to refine results.
- Fuzzy search:
  - Use SearchKnowledge with a term to discover related knowledge across fields.
  - Adjust maxResults to control response size.
- Relationship path finding:
  - Use GetRelationshipPath to explore multi-hop relationships between entities.
  - Tune maxDepth to balance completeness and performance.
- Traversals:
  - BfsTraversal to discover nearby entities within a radius.
  - DfsTraversal to explore deeper branches with cycle prevention.
- Semantic search patterns:
  - Combine fuzzy search with exact match filters to locate relevant triples.
  - Use relationship paths to validate or expand reasoning chains.

[No sources needed since this section provides conceptual examples]

## Dependency Analysis
- IKnowledgeNetwork defines the contract used by KnowledgeTool and KnowledgeController.
- KnowledgeNetwork implements IKnowledgeNetwork and depends on KnowledgeGraph for indices and statistics.
- KnowledgeTool depends on IKnowledgeNetwork to execute actions.
- KnowledgeController depends on IKnowledgeNetwork to render graph data.

```mermaid
graph LR
IKN["IKnowledgeNetwork.cs"] <--implements --> KN["KnowledgeNetwork.cs"]
KN --> KG["KnowledgeGraph.cs"]
KN --> KE["KnowledgeEntry.cs"]
KE --> KT["KnowledgeTriple.cs"]
KTl["KnowledgeTool.cs"] --> IKN
KC["KnowledgeController.cs"] --> IKN
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeGraph.cs:21-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L267)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-620](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L620)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [KnowledgeController.cs:16-78](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L78)

## Performance Considerations
- Current implementation:
  - QueryKnowledge performs linear scan over entries; complexity O(N).
  - SearchKnowledge performs linear scan with substring checks; complexity O(N).
  - Traversals and path finding depend on graph density and depth limit.
- Optimization opportunities:
  - Indexing: Maintain separate indices for subject/predicate/object categories to accelerate exact and fuzzy filters.
  - Prefix/Trie indices: For faster prefix-based searches on subject/predicate/object/tags.
  - In-memory caching: Cache frequently accessed entries or precomputed neighbor sets.
  - Pagination: Introduce paging for large result sets in SearchKnowledge and QueryKnowledge.
  - Parallelism: Use parallel LINQ for independent computations where safe.
  - Persistence: Optimize JSON serialization/deserialization and batch writes.
  - Lock granularity: Consider partitioning entries by hash to reduce contention.
- Tuning guidelines:
  - Adjust maxResults and maxDepth based on workload characteristics.
  - Monitor GraphStatistics to detect imbalances (e.g., skewed predicates).
  - Use BFS for shallow exploration; DFS for deep exploration with cycle detection.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No results from QueryKnowledge/SearchKnowledge:
  - Verify filters are not overly restrictive.
  - Confirm case-insensitive matching expectations.
- Empty paths from GetRelationshipPath:
  - Increase maxDepth or verify entities exist in the graph.
  - Check for cycles or disconnected components.
- Slow traversals:
  - Reduce maxDepth or consider BFS vs DFS trade-offs.
  - Ensure graph indices are populated and consistent.
- Validation failures:
  - Confirm entryId exists and caller has permissions.
- Stats discrepancies:
  - Ensure Save/Load operations are not interrupted mid-write.
  - Recompute statistics after bulk operations.

**Section sources**
- [KnowledgeNetwork.cs:156-184](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L156-L184)
- [KnowledgeNetwork.cs:189-214](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L189-L214)
- [KnowledgeNetwork.cs:219-237](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L219-L237)
- [KnowledgeNetwork.cs:309-367](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L309-L367)
- [KnowledgeNetwork.cs:293-304](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L293-L304)

## Conclusion
The Knowledge Querying and Search subsystem provides robust primitives for exact match queries, fuzzy search, relationship path discovery, and traversal. Its design separates concerns across layers, enabling extensibility and integration with tools and web endpoints. For large-scale deployments, consider targeted indexing, caching, and pagination to improve performance while maintaining correctness.