# Knowledge Tool Integration

<cite>
**Referenced Files in This Document**
- [KnowledgeTool.cs](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeNetwork.cs](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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
This document explains how silicon beings integrate with knowledge networks through the standardized KnowledgeTool. It covers the tool’s design, registration, execution, and how it fits into silicon being workflows. It also documents knowledge extraction, contextual application, parameter handling, result processing, error management, and guidance for extending and optimizing the KnowledgeTool within silicon being operations.

## Project Structure
The KnowledgeTool resides in the default tools package and integrates with the core tooling and knowledge infrastructure. The relevant components are organized by responsibility:
- Tool contracts and runtime: ITool, ToolManager, ToolDefinition, ToolCall, ToolResult
- Knowledge network contracts and default implementation: IKnowledgeNetwork, KnowledgeNetwork
- Knowledge data models: KnowledgeEntry, KnowledgeTriple, KnowledgeGraph
- Silicon being integration: SiliconBeingBase (holds ToolManager per being)

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool"]
ToolManager["ToolManager"]
ToolDefinition["ToolDefinition"]
ToolCall["ToolCall"]
ToolResult["ToolResult"]
end
subgraph "Knowledge"
IKN["IKnowledgeNetwork"]
KNet["KnowledgeNetwork"]
KEntry["KnowledgeEntry"]
KTriple["KnowledgeTriple"]
KGraph["KnowledgeGraph"]
end
subgraph "Silicon Being"
Being["SiliconBeingBase"]
end
ITool --> ToolManager
ToolManager --> ToolDefinition
ToolManager --> ToolCall
ToolManager --> ToolResult
ToolManager --> ITool
IKN --> KNet
KNet --> KEntry
KNet --> KTriple
KNet --> KGraph
Being --> ToolManager
ToolManager --> IKN
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)

## Core Components
- KnowledgeTool: Implements ITool to provide a unified entry point for knowledge network operations (add, query, update, delete, search, path finding, validation, statistics).
- ToolManager: Discovers and manages tools via reflection, converts JSON parameters to native types, executes tools, records execution to memory, and handles errors.
- IKnowledgeNetwork and KnowledgeNetwork: Define and implement knowledge graph operations including triple CRUD, exact/fuzzy search, path finding, validation, and persistence.
- Data models: KnowledgeEntry, KnowledgeTriple, KnowledgeGraph encapsulate knowledge units, triple structure, and graph indices/statistics.

Key responsibilities:
- Standardized tool interface: ITool defines Name, Description, localization, parameter schema, and Execute.
- Tool lifecycle: ToolManager scans assemblies, registers tools, resolves parameters, and records outcomes.
- Knowledge operations: KnowledgeNetwork exposes a complete graph API backed by in-memory structures and persisted storage.

**Section sources**
- [KnowledgeTool.cs:26-61](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L61)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:34-425](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L34-L425)
- [KnowledgeEntry.cs:20-97](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L97)
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

## Architecture Overview
The KnowledgeTool sits between silicon beings and the knowledge network. Silicon beings use ToolManager to discover and execute tools. KnowledgeTool delegates to IKnowledgeNetwork, which is implemented by KnowledgeNetwork. KnowledgeNetwork maintains in-memory indices and persists state.

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant TM as "ToolManager"
participant KT as "KnowledgeTool"
participant KNI as "IKnowledgeNetwork"
participant KNet as "KnowledgeNetwork"
Being->>TM : "ExecuteTool('knowledge', args)"
TM->>KT : "Resolve tool by name"
KT->>KNI : "Perform operation (add/query/update/delete/search/get_path/validate/stats)"
KNI-->>KT : "Result or entries"
KT-->>TM : "ToolResult"
TM-->>Being : "ToolResult"
Note over TM,KNet : "Parameters converted from JSON to native types<br/>Execution recorded to memory"
```

**Diagram sources**
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L167-L201)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:34-425](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L34-L425)

## Detailed Component Analysis

### KnowledgeTool Implementation
KnowledgeTool implements ITool and provides:
- Name and Description for tool identification
- Localized display name via localization manager
- JSON Schema parameter definition covering all actions and parameters
- Execute method routing to action-specific handlers
- Robust parameter conversion and validation
- Structured success/error results

Actions supported:
- add: Adds a triple with optional confidence, source, category, and tags
- query: Exact match query by subject/predicate/object
- update: Updates an existing entry with change description
- delete: Removes an entry
- search: Fuzzy search by term with capped results
- get_path: Finds relationship paths between entities up to a depth
- validate: Marks an entry as verified
- stats: Returns graph statistics

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class KnowledgeTool {
-IKnowledgeNetwork _knowledgeNetwork
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
-ToolResult ExecuteAddKnowledge(...)
-ToolResult ExecuteQueryKnowledge(...)
-ToolResult ExecuteUpdateKnowledge(...)
-ToolResult ExecuteDeleteKnowledge(...)
-ToolResult ExecuteSearchKnowledge(...)
-ToolResult ExecuteGetRelationshipPath(...)
-ToolResult ExecuteValidateKnowledge(...)
-ToolResult ExecuteGetKnowledgeStats()
-double SafeConvertToDouble(value, default)
-int SafeConvertToInt32(value, default)
}
ITool <|.. KnowledgeTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)

**Section sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L26-L461)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### Tool Registration and Discovery
ToolManager supports:
- Reflection-based discovery of ITool implementations
- Filtering by SiliconManagerOnly attribute for curator-only vs regular tools
- Registration of tool instances
- Parameter conversion from JSON to native types
- Execution orchestration and memory recording

```mermaid
flowchart TD
Start(["Scan Assembly"]) --> Iterate["Iterate Types"]
Iterate --> CheckITool{"Implements ITool<br/>and is concrete?"}
CheckITool --> |No| Iterate
CheckITool --> |Yes| AttrCheck["Check SiliconManagerOnly Attribute"]
AttrCheck --> Filter{"Curator-only mode?"}
Filter --> |Yes & NoAttr| Skip["Skip"]
Filter --> |No & HasAttr| Skip
Filter --> |Pass| Instantiate["Create Instance"]
Instantiate --> Register["Register Tool"]
Register --> Iterate
Iterate --> Done(["Done"])
```

**Diagram sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)

**Section sources**
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)

### Knowledge Network Operations
IKnowledgeNetwork defines the contract for knowledge operations. KnowledgeNetwork implements:
- Triple CRUD with change logs and validation tracking
- Exact and fuzzy search across subjects, predicates, objects, tags, and categories
- Path finding via DFS-style traversal with depth limits
- Graph traversals (BFS/DFS), cycle detection, and statistics
- Persistence to and from JSON files

```mermaid
classDiagram
class IKnowledgeNetwork {
+void Initialize(storagePath)
+KnowledgeEntry AddKnowledge(triple, createdBy)
+bool UpdateKnowledge(entryId, updatedTriple, modifiedBy, changeDesc)
+bool DeleteKnowledge(entryId, deletedBy)
+KnowledgeEntry GetKnowledgeById(entryId)
+KnowledgeEntry[] QueryKnowledge(subject?, predicate?, obj?)
+KnowledgeEntry[] SearchKnowledge(searchTerm, maxResults)
+RelationshipPath[] GetRelationshipPath(startEntity, endEntity, maxDepth)
+bool ValidateKnowledge(entryId, validator)
+bool RejectKnowledge(entryId, rejector)
+GraphStatistics GetStatistics()
+string[] BfsTraversal(startEntity, maxDepth)
+string[] DfsTraversal(startEntity, maxDepth)
+bool HasCycle()
+void Save()
+void Load()
+void Backup(backupPath)
+void Restore(backupPath)
}
class KnowledgeNetwork {
-Dictionary~string,KnowledgeEntry~ _entries
-KnowledgeGraph _graph
-string _storagePath
+void Initialize(storagePath)
+KnowledgeEntry AddKnowledge(...)
+bool UpdateKnowledge(...)
+bool DeleteKnowledge(...)
+KnowledgeEntry GetKnowledgeById(...)
+KnowledgeEntry[] QueryKnowledge(...)
+KnowledgeEntry[] SearchKnowledge(...)
+RelationshipPath[] GetRelationshipPath(...)
+bool ValidateKnowledge(...)
+bool RejectKnowledge(...)
+GraphStatistics GetStatistics()
+string[] BfsTraversal(...)
+string[] DfsTraversal(...)
+bool HasCycle()
+void Save()
+void Load()
+void Backup(...)
+void Restore(...)
}
class KnowledgeGraph {
+Dictionary~string,Dictionary~string,string[]~~ SubjectIndex
+Dictionary~string,Dictionary~string,string[]~~ ObjectIndex
+Dictionary~string,(string,string)[]~ PredicateIndex
+HashSet~string~ TripleIds
+GraphStatistics Statistics
+void AddTriple(subject, predicate, obj, tripleId)
+void RemoveTriple(subject, predicate, obj, tripleId)
+(string,string)[] GetSubjectRelations(subject)
+(string,string)[] GetObjectRelations(obj)
+(string,string)[] GetPredicateRelations(predicate)
+HashSet~string~ GetAllSubjects()
+HashSet~string~ GetAllObjects()
+HashSet~string~ GetAllPredicates()
+void Clear()
}
IKnowledgeNetwork <|.. KnowledgeNetwork
KnowledgeNetwork --> KnowledgeGraph
```

**Diagram sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

**Section sources**
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:34-425](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L34-L425)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

### Execution Patterns and Parameter Handling
- ToolManager.ExecuteTool resolves the tool, converts parameters from JSON to native types, executes, and records outcomes to memory.
- KnowledgeTool.Execute routes to action handlers, validates required parameters, and returns structured ToolResult.
- Parameter conversion supports nested arrays and objects, numbers, booleans, and strings.

```mermaid
sequenceDiagram
participant TM as "ToolManager"
participant KT as "KnowledgeTool"
participant KNI as "IKnowledgeNetwork"
TM->>TM : "ConvertParameters(JSON -> native)"
TM->>KT : "Execute(callerId, params)"
KT->>KT : "Validate 'action' and required fields"
KT->>KNI : "Delegate operation"
KNI-->>KT : "Return data or success flag"
KT-->>TM : "ToolResult.Successful/Failure"
TM->>TM : "Record to memory"
TM-->>TM : "Return result"
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ToolManager.cs:260-294](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L294)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L167-L201)

**Section sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ToolManager.cs:260-294](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L294)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L167-L201)

### Integration with Silicon Being Workflows
- Each silicon being has its own ToolManager instance.
- Tool execution is logged to the being’s memory for traceability.
- Curator beings can access additional tools via a separate scanning mode.

```mermaid
graph LR
Being["SiliconBeingBase"] -- "owns" --> TM["ToolManager"]
TM -- "executes" --> KT["KnowledgeTool"]
KT -- "delegates to" --> KNI["IKnowledgeNetwork"]
TM -- "records to" --> Memory["SiliconBeingBase.Memory"]
```

**Diagram sources**
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)
- [ToolManager.cs:312-339](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L339)
- [KnowledgeTool.cs:28-53](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L28-L53)

**Section sources**
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)
- [ToolManager.cs:312-339](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L339)

### Knowledge Extraction and Contextual Application
- Knowledge extraction pathways include conversations, file analysis, and task execution.
- KnowledgeTool enables explicit addition and refinement of knowledge triples.
- Contextual application occurs when silicon beings use ToolManager to invoke KnowledgeTool with appropriate parameters.

[No sources needed since this section provides general guidance]

### Examples of Knowledge Tool Usage
- Chat context: Add a new fact as a triple; query or search for related facts; validate newly added knowledge.
- Project tasks: Store task-relevant knowledge triples; search for patterns; compute graph statistics.
- Decision-making: Use path-finding to explore relationships between concepts; validate knowledge before acting on it.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- KnowledgeTool depends on IKnowledgeNetwork and uses ServiceLocator to resolve the implementation.
- ToolManager depends on ITool and performs reflection-based discovery and parameter conversion.
- KnowledgeNetwork depends on KnowledgeGraph and file system for persistence.
- SiliconBeingBase aggregates ToolManager for tool access.

```mermaid
graph TB
KT["KnowledgeTool"] --> IKN["IKnowledgeNetwork"]
IKN --> KNet["KnowledgeNetwork"]
KNet --> KGraph["KnowledgeGraph"]
TM["ToolManager"] --> ITool["ITool"]
TM --> KT
Being["SiliconBeingBase"] --> TM
```

**Diagram sources**
- [KnowledgeTool.cs:47-53](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L47-L53)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [SiliconBeingBase.cs:89-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L89-L91)

**Section sources**
- [KnowledgeTool.cs:47-53](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L47-L53)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [KnowledgeNetwork.cs:24-621](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L621)

## Performance Considerations
- Parameter conversion avoids repeated JSON parsing overhead by converting once per execution.
- KnowledgeNetwork uses ReaderWriterLockSlim to guard concurrent reads/writes.
- Graph indices (subject/object/predicate) enable fast lookups and reduce traversal costs.
- Persistence writes are batched per operation to minimize I/O.
- Path-finding and traversals are bounded by maxDepth to control cost.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool registration and assembly scanning. Check ToolManager logs for warnings.
- Missing required parameters: Ensure action-specific parameters are present (e.g., entry_id for update/delete/validate).
- Knowledge network not initialized: Confirm initialization with a valid storage path and successful load.
- Execution failures: Inspect ToolManager error logging and ToolResult messages; check underlying IKnowledgeNetwork exceptions.
- Parameter type mismatches: Use ToolManager.ConvertParameters to normalize JSON values to native types.

**Section sources**
- [ToolManager.cs:187-191](file://src/SiliconLife.Core/Tools/ToolManager.cs#L187-L191)
- [ToolManager.cs:205-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L205-L213)
- [KnowledgeTool.cs:169-172](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L169-L172)
- [KnowledgeNetwork.cs:34-44](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L34-L44)

## Conclusion
The KnowledgeTool provides a robust, standardized interface for silicon beings to interact with knowledge networks. Through ToolManager, silicon beings can discover, invoke, and track tool usage. KnowledgeNetwork offers a scalable graph abstraction with efficient indexing, persistence, and traversal capabilities. Together, these components enable effective knowledge extraction, contextual application, and informed decision-making within silicon being workflows.

## Appendices

### Tool Parameter Reference
- action: Required. One of add, query, update, delete, search, get_path, validate, stats.
- subject, predicate, object: Required for add, query, update.
- entry_id: Required for update, delete, validate.
- search_term: Required for search.
- start_entity, end_entity: Required for get_path.
- max_depth: Optional integer for get_path (default applied).
- confidence: Optional number 0.0–1.0 for add (default applied).
- source, category: Optional strings for add.
- tags: Optional array of strings for add.
- max_results: Optional integer for search (default applied).
- change_description: Optional string for update.

**Section sources**
- [KnowledgeTool.cs:77-162](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs#L77-L162)