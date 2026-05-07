# Knowledge Management Tools

<cite>
**Referenced Files in This Document**
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [KnowledgeTriple.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs)
- [KnowledgeEntry.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs)
- [KnowledgeNetwork.cs (Default)](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeNetwork.cs (Fast)](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [api-reference.md](file://docs/en/api-reference.md)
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
This document provides comprehensive documentation for the knowledge management tools in the Silicon Life Collective platform, focusing on:
- KnowledgeTool for knowledge graph operations
- CuratorTool for content curation and silicon being management
- Knowledge storage, retrieval, and manipulation APIs
- Knowledge graph construction, triple operations, and semantic relationships
- Examples of knowledge queries, graph traversals, and content organization patterns
- Performance considerations for large knowledge networks
- Integration with the broader knowledge infrastructure

The knowledge management system is built around a triple-based knowledge graph with robust indexing, validation, and persistence mechanisms. It supports both default and high-performance implementations tailored for different deployment scenarios.

## Project Structure
The knowledge management system spans multiple layers of the application architecture:

```mermaid
graph TB
subgraph "Application Layer"
Web[Web Controllers]
UI[User Interface]
end
subgraph "Core Layer"
Tools[Tool Manager]
Services[Service Locator]
Storage[Storage Abstractions]
end
subgraph "Knowledge Infrastructure"
ITF[IKnowledgeNetwork Interface]
Graph[KnowledgeGraph]
Triple[KnowledgeTriple]
Entry[KnowledgeEntry]
end
subgraph "Implementations"
Default[Default KnowledgeNetwork]
Fast[Fast KnowledgeNetwork]
end
subgraph "Management Tools"
KTool[KnowledgeTool]
CTool[CuratorTool]
end
Web --> Tools
UI --> Tools
Tools --> KTool
Tools --> CTool
KTool --> ITF
CTool --> Services
ITF --> Graph
ITF --> Triple
ITF --> Entry
Graph --> Default
Graph --> Fast
```

**Diagram sources**
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [ServiceLocator.cs:20-31](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L31)
- [IKnowledgeNetwork.cs:21-27](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L27)

**Section sources**
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)

## Core Components
This section covers the fundamental building blocks of the knowledge management system.

### KnowledgeTriple Model
The KnowledgeTriple represents the atomic unit of knowledge in the system, structured as a subject-predicate-object relationship with rich metadata support.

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
+AddChangeLog(modifier, description) void
}
class KnowledgeGraph {
+Dictionary~string,Dictionary~string,string[]~~ SubjectIndex
+Dictionary~string,Dictionary~string,string[]~~ ObjectIndex
+Dictionary~string,(string,string)[]~ PredicateIndex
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
KnowledgeEntry --> KnowledgeTriple : "contains"
KnowledgeGraph --> KnowledgeTriple : "indexes"
```

**Diagram sources**
- [KnowledgeTriple.cs:21-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L21-L117)
- [KnowledgeEntry.cs:20-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L20-L166)
- [KnowledgeGraph.cs:21-231](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L21-L231)

### Knowledge Network Interfaces
The IKnowledgeNetwork interface defines the contract for knowledge graph operations, providing methods for CRUD operations, querying, graph traversals, and validation.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Network as "IKnowledgeNetwork"
participant Graph as "KnowledgeGraph"
participant Storage as "Persistence Layer"
Client->>Network : AddKnowledge(triple, createdBy)
Network->>Graph : AddTriple(subject, predicate, object, entryId)
Graph->>Graph : UpdateIndexes()
Network->>Storage : Save()
Storage-->>Network : Success
Network-->>Client : KnowledgeEntry
Client->>Network : QueryKnowledge(subject, predicate, obj)
Network->>Graph : LookupIndexes()
Graph-->>Network : MatchingEntries
Network-->>Client : List<KnowledgeEntry>
```

**Diagram sources**
- [IKnowledgeNetwork.cs:35-108](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L35-L108)
- [KnowledgeGraph.cs:54-89](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L54-L89)

**Section sources**
- [KnowledgeTriple.cs:1-117](file://src/SiliconLife.Core/Knowledge/KnowledgeTriple.cs#L1-L117)
- [KnowledgeEntry.cs:1-166](file://src/SiliconLife.Core/Knowledge/KnowledgeEntry.cs#L1-L166)
- [KnowledgeGraph.cs:1-268](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L1-L268)
- [IKnowledgeNetwork.cs:1-192](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L1-L192)

## Architecture Overview
The knowledge management system follows a layered architecture with clear separation of concerns:

```mermaid
graph TB
subgraph "Presentation Layer"
WebUI[Web UI]
API[REST API]
end
subgraph "Application Layer"
Controllers[Controllers]
Views[Views]
Models[Models]
end
subgraph "Domain Layer"
Tools[Tool Manager]
KnowledgeTool[KnowledgeTool]
CuratorTool[CuratorTool]
end
subgraph "Infrastructure Layer"
ServiceLocator[Service Locator]
IKnowledgeNetwork[IKnowledgeNetwork]
KnowledgeGraph[KnowledgeGraph]
Storage[Storage Providers]
end
subgraph "Implementations"
DefaultImpl[Default Implementation]
FastImpl[Fast Implementation]
end
WebUI --> Controllers
API --> Controllers
Controllers --> Tools
Tools --> KnowledgeTool
Tools --> CuratorTool
KnowledgeTool --> IKnowledgeNetwork
CuratorTool --> ServiceLocator
IKnowledgeNetwork --> KnowledgeGraph
IKnowledgeNetwork --> Storage
KnowledgeGraph --> DefaultImpl
KnowledgeGraph --> FastImpl
```

**Diagram sources**
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [ServiceLocator.cs:20-90](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L90)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

The architecture supports both default and high-performance implementations through the IKnowledgeNetwork abstraction, allowing deployment flexibility based on requirements.

## Detailed Component Analysis

### KnowledgeTool Component
KnowledgeTool serves as the primary interface for AI agents to interact with the knowledge graph, providing a unified entry point for all knowledge operations.

```mermaid
classDiagram
class KnowledgeTool {
-IKnowledgeNetwork _knowledgeNetwork
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-ExecuteAddKnowledge(callerId, parameters) ToolResult
-ExecuteQueryKnowledge(parameters) ToolResult
-ExecuteUpdateKnowledge(callerId, parameters) ToolResult
-ExecuteDeleteKnowledge(callerId, parameters) ToolResult
-ExecuteSearchKnowledge(parameters) ToolResult
-ExecuteGetRelationshipPath(parameters) ToolResult
-ExecuteValidateKnowledge(callerId, parameters) ToolResult
-ExecuteGetKnowledgeStats() ToolResult
-SafeConvertToDouble(value, defaultValue) double
-SafeConvertToInt32(value, defaultValue) int
}
class ITool {
<<interface>>
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolResult {
<<class>>
+bool Success
+string Message
+object Data
+Failed(message) ToolResult
+Successful(message, data) ToolResult
}
KnowledgeTool ..|> ITool
KnowledgeTool --> ToolResult : "returns"
```

**Diagram sources**
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [ToolManager.cs:24-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L282)

#### Knowledge Operations
The KnowledgeTool supports comprehensive knowledge operations:

| Operation | Purpose | Parameters | Output |
|-----------|---------|------------|---------|
| add | Add new knowledge triple | subject, predicate, object, confidence, source, category, tags | KnowledgeEntry |
| query | Exact match query | subject, predicate, object | List of KnowledgeEntry |
| update | Modify existing knowledge | entry_id, subject, predicate, object, change_description | Success boolean |
| delete | Remove knowledge entry | entry_id | Success boolean |
| search | Fuzzy search | search_term, max_results | List of KnowledgeEntry |
| get_path | Find relationship paths | start_entity, end_entity, max_depth | RelationshipPath list |
| validate | Mark knowledge as verified | entry_id | Success boolean |
| stats | Get network statistics | None | GraphStatistics |

**Section sources**
- [KnowledgeTool.cs:77-162](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L77-L162)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L201)

### CuratorTool Component
CuratorTool provides administrative capabilities for silicon being management, restricted to silicon curators with elevated privileges.

```mermaid
sequenceDiagram
participant Curator as "Silicon Curator"
participant CuratorTool as "CuratorTool"
participant Factory as "ISiliconBeingFactory"
participant Manager as "SiliconBeingManager"
participant Storage as "Storage Provider"
Curator->>CuratorTool : create_being(name, soul)
CuratorTool->>Factory : CreateBeing(id, name)
Factory-->>CuratorTool : SiliconBeingBase
CuratorTool->>Storage : SaveSoul(content)
Storage-->>CuratorTool : Success
CuratorTool->>Manager : RegisterBeing(being)
Manager-->>CuratorTool : Registration Complete
CuratorTool-->>Curator : Success Response
```

**Diagram sources**
- [CuratorTool.cs:131-169](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L169)

#### Curator Operations
The CuratorTool provides four primary operations:

| Action | Purpose | Required Parameters | Output |
|--------|---------|-------------------|--------|
| list_beings | List all silicon beings | None | Being status information |
| create_being | Create new silicon being | name, soul | New being ID |
| get_code | View custom code | being_id | Encrypted source code |
| reset | Reset to default implementation | being_id | Confirmation |

**Section sources**
- [CuratorTool.cs:45-76](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L45-L76)
- [CuratorTool.cs:78-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L129)

### Knowledge Network Implementations
The system provides two knowledge network implementations to balance functionality and performance.

#### Default Implementation
The default implementation uses JSON serialization for persistence and provides comprehensive feature support.

```mermaid
flowchart TD
Start([Knowledge Operation]) --> Lock[Acquire Write Lock]
Lock --> Validate[Validate Input]
Validate --> Operation{Select Operation}
Operation --> |Add| AddTriple[Add Triple to Graph]
Operation --> |Update| RemoveOld[Remove Old Triple]
Operation --> |Delete| RemoveTriple[Remove Triple]
Operation --> |Query/Search| ReadLock[Acquire Read Lock]
Operation --> |Traverse| ReadLock
AddTriple --> UpdateGraph[Update Graph Indexes]
RemoveOld --> UpdateGraph
RemoveTriple --> UpdateGraph
UpdateGraph --> Save[Save to JSON Files]
Save --> Release[Release Lock]
ReadLock --> Execute[Execute Operation]
Execute --> Release
Release --> End([Return Result])
```

**Diagram sources**
- [KnowledgeNetwork.cs (Default):49-76](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L49-L76)
- [KnowledgeNetwork.cs (Default):399-425](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L399-L425)

#### Fast Implementation
The fast implementation leverages SpeedyStorage for high-performance operations and compact serialization.

**Section sources**
- [KnowledgeNetwork.cs (Default):24-632](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L24-L632)
- [KnowledgeNetwork.cs (Fast):25-661](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L25-L661)

### Graph Traversal and Path Finding
The knowledge graph supports sophisticated traversal operations for relationship discovery and path analysis.

```mermaid
flowchart TD
Start([Find Relationship Path]) --> Init[Initialize Variables]
Init --> CheckDepth{Max Depth Exceeded?}
CheckDepth --> |Yes| ReturnEmpty[Return Empty Results]
CheckDepth --> |No| CheckTarget{Reached Target?}
CheckTarget --> |Yes & Count>1| AddPath[Add Path to Results]
CheckTarget --> |No| ExploreNeighbors[Explore Neighbors]
ExploreNeighbors --> VisitNeighbor{Visit Neighbor?}
VisitNeighbor --> |Yes| AddToPath[Add to Path & Relations]
AddToPath --> Recursive[Recursive Call]
Recursive --> Backtrack[Backtrack & Remove From Path]
Backtrack --> ExploreNeighbors
VisitNeighbor --> |No| ExploreNeighbors
AddPath --> ExploreNeighbors
ReturnEmpty --> End([End])
ExploreNeighbors --> End
```

**Diagram sources**
- [KnowledgeNetwork.cs (Default):585-617](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L585-L617)
- [KnowledgeNetwork.cs (Fast):603-635](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L603-L635)

**Section sources**
- [KnowledgeGraph.cs:135-183](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L135-L183)
- [KnowledgeNetwork.cs (Default):219-237](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L219-L237)

## Dependency Analysis
The knowledge management system exhibits well-defined dependencies and loose coupling between components.

```mermaid
graph TB
subgraph "External Dependencies"
JSON[System.Text.Json]
Storage[File System]
FastStorage[SpeedyStorage]
end
subgraph "Internal Dependencies"
ITool[ITool Interface]
IKnowledgeNetwork[IKnowledgeNetwork]
KnowledgeTriple[KnowledgeTriple]
KnowledgeEntry[KnowledgeEntry]
KnowledgeGraph[KnowledgeGraph]
end
subgraph "Tool Dependencies"
ToolManager[ToolManager]
ServiceLocator[ServiceLocator]
CuratorTool[CuratorTool]
KnowledgeTool[KnowledgeTool]
end
subgraph "Implementation Dependencies"
DefaultImpl[Default KnowledgeNetwork]
FastImpl[Fast KnowledgeNetwork]
end
JSON --> KnowledgeTriple
JSON --> KnowledgeEntry
Storage --> DefaultImpl
FastStorage --> FastImpl
ITool --> ToolManager
IKnowledgeNetwork --> DefaultImpl
IKnowledgeNetwork --> FastImpl
KnowledgeTriple --> IKnowledgeNetwork
KnowledgeEntry --> IKnowledgeNetwork
KnowledgeGraph --> IKnowledgeNetwork
ToolManager --> CuratorTool
ToolManager --> KnowledgeTool
ServiceLocator --> CuratorTool
ServiceLocator --> DefaultImpl
ServiceLocator --> FastImpl
```

**Diagram sources**
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [ServiceLocator.cs:20-90](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L90)
- [IKnowledgeNetwork.cs:21-153](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L21-L153)

**Section sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)

## Performance Considerations
The knowledge management system is designed with performance optimization in mind, particularly for large-scale knowledge networks.

### Indexing Strategy
The system employs a multi-index approach for optimal query performance:

- **Subject Index**: Enables fast lookup of all relations for a given subject
- **Object Index**: Optimizes queries for object-centric operations  
- **Predicate Index**: Supports efficient filtering by relationship types
- **Triple ID Set**: Maintains unique triple identification

### Concurrency Control
The implementations use ReaderWriterLockSlim to balance concurrent access patterns:

- **Write Operations**: Exclusive access for modifications (add, update, delete)
- **Read Operations**: Shared access for queries and traversals
- **Lock Granularity**: Minimizes contention in high-concurrency scenarios

### Storage Optimization
Two distinct storage approaches address different performance requirements:

#### Default Implementation
- JSON serialization for human-readable persistence
- File-based storage with atomic write operations
- Suitable for moderate-scale deployments

#### Fast Implementation  
- Compact binary serialization using SpeedyStorage
- High-throughput operations with minimal overhead
- Optimized for large-scale knowledge networks

### Memory Management
The system implements several memory optimization strategies:

- **Lazy Loading**: Knowledge entries loaded on-demand
- **Weak References**: Prevents memory leaks in caches
- **Object Pooling**: Reuses frequently allocated objects
- **Garbage Collection Awareness**: Minimizes GC pressure

**Section sources**
- [KnowledgeGraph.cs:27-49](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L27-L49)
- [KnowledgeNetwork.cs (Default):29](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L29)
- [KnowledgeNetwork.cs (Fast):29](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L29)

## Troubleshooting Guide

### Common Issues and Solutions

#### KnowledgeTool Initialization Failures
**Problem**: KnowledgeTool reports "IKnowledgeNetwork not found in ServiceLocator"
**Solution**: Verify that the knowledge network is properly registered in the ServiceLocator during application startup.

#### Invalid Knowledge Triple Errors
**Problem**: Adding knowledge fails with validation errors
**Solution**: Ensure subject, predicate, and object fields are non-empty strings. Check that confidence values are within the 0.0-1.0 range.

#### Performance Degradation
**Problem**: Slow query performance with large knowledge networks
**Solution**: Consider switching to the Fast implementation or optimizing query patterns to leverage appropriate indexes.

#### Storage Corruption
**Problem**: Knowledge network fails to load from storage
**Solution**: Use the backup/restore functionality to recover from corrupted storage files.

### Error Handling Patterns
The system implements comprehensive error handling across all components:

```mermaid
flowchart TD
Input[User Input] --> Validate[Parameter Validation]
Validate --> Valid{Valid?}
Valid --> |No| ValidationError[Return Validation Error]
Valid --> |Yes| Execute[Execute Operation]
Execute --> Success{Success?}
Success --> |No| OperationError[Return Operation Error]
Success --> |Yes| SuccessResult[Return Success Result]
ValidationError --> Log[Log Error]
OperationError --> Log
SuccessResult --> Log
Log --> Return[Return to Caller]
```

**Diagram sources**
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L201)
- [ToolManager.cs:262-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L262-L282)

**Section sources**
- [KnowledgeTool.cs:49-52](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L49-L52)
- [ToolManager.cs:273-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L273-L282)

## Conclusion
The knowledge management tools in the Silicon Life Collective platform provide a robust, scalable foundation for knowledge graph operations and content curation. The system's architecture emphasizes:

- **Modularity**: Clear separation of concerns with well-defined interfaces
- **Performance**: Dual implementation strategy supporting both functionality and speed
- **Extensibility**: Plugin-based tool system enabling easy addition of new capabilities
- **Reliability**: Comprehensive error handling and persistence mechanisms

The KnowledgeTool and CuratorTool work together to provide a complete knowledge management solution, from AI-driven knowledge operations to administrative silicon being management. The underlying knowledge graph infrastructure ensures efficient storage, retrieval, and manipulation of semantic relationships, making it suitable for both small-scale applications and large enterprise deployments.

## Appendices

### API Reference Examples
The system provides comprehensive API endpoints for knowledge network operations:

#### Knowledge Network API Endpoints
- **GET** `/api/knowledge/stats` - Retrieve knowledge network statistics
- **POST** `/api/knowledge/triples` - Add new knowledge triple
- **GET** `/api/knowledge/query` - Query knowledge with filters
- **GET** `/api/knowledge/search` - Fuzzy search across knowledge base
- **GET** `/api/knowledge/path` - Find relationship paths between entities
- **POST** `/api/knowledge/validate` - Validate knowledge entries
- **DELETE** `/api/knowledge/triples/{id}` - Remove knowledge entry

#### Web Interface Integration
The KnowledgeController provides web-based access to knowledge graph visualization and management interfaces, supporting real-time graph rendering and interactive exploration of knowledge relationships.

**Section sources**
- [api-reference.md:669-743](file://docs/en/api-reference.md#L669-L743)
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)