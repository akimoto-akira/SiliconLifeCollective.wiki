# AI Agent and Being Management Controllers

<cite>
**Referenced Files in This Document**
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [KnowledgeGraph.cs](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [KnowledgeNetwork.cs (Default)](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs)
- [KnowledgeNetwork.cs (Fast)](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs)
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
This document explains the controllers and core subsystems that manage AI agents (“silicon beings”), their memory, and shared knowledge graphs. It focuses on:
- BeingController for agent lifecycle and configuration via the web interface
- MemoryController for browsing, filtering, and visualizing per-agent memory
- KnowledgeController for exposing knowledge graph data to the UI
It also covers agent creation, state management, memory persistence, evolution (dynamic replacement), knowledge sharing, memory optimization, performance considerations for large graphs, and proper cleanup of agent resources.

## Project Structure
The relevant components are organized across Web controllers and Core services:
- Web controllers expose HTTP endpoints for listing, editing, and querying beings, memory, and knowledge
- Core provides the runtime manager for beings, the memory system with fading and compression, and the knowledge graph with traversal and statistics

```mermaid
graph TB
subgraph "Web Layer"
BC["BeingController"]
MC["MemoryController"]
KC["KnowledgeController"]
end
subgraph "Core Runtime"
SBM["SiliconBeingManager"]
SBB["SiliconBeingBase"]
MEM["Memory"]
end
subgraph "Knowledge"
IKN["IKnowledgeNetwork"]
KN_D["KnowledgeNetwork (Default)"]
KN_F["KnowledgeNetwork (Fast)"]
KG["KnowledgeGraph"]
end
BC --> SBM
MC --> SBM
KC --> IKN
IKN --> KN_D
IKN --> KN_F
KN_D --> KG
KN_F --> KG
SBB --> MEM
```

**Diagram sources**
- [BeingController.cs:24-428](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L428)
- [MemoryController.cs:19-811](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L811)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs (Default):23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)
- [KnowledgeNetwork.cs (Fast):24-800](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L24-L800)
- [KnowledgeGraph.cs:20-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L20-L267)

**Section sources**
- [BeingController.cs:24-428](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L428)
- [MemoryController.cs:19-811](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L811)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs (Default):23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)
- [KnowledgeNetwork.cs (Fast):24-800](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L24-L800)
- [KnowledgeGraph.cs:20-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L20-L267)

## Core Components
- BeingController: Provides endpoints to list beings, view details, edit soul content, configure AI client settings, and manage tool permissions. It delegates to SiliconBeingManager for runtime access.
- MemoryController: Exposes endpoints to list, search, filter, and visualize memory timelines for a given being. It uses each being’s Memory instance.
- KnowledgeController: Exposes an endpoint to render the knowledge graph as nodes and edges by querying IKnowledgeNetwork.

Key responsibilities:
- Agent lifecycle: register/unregister, tick execution, dynamic replacement, permission callback updates
- State management: load/save per-being state, AI client config, tool permissions
- Memory persistence: time-indexed storage, access tracking, decay, archival, hierarchical compression
- Knowledge operations: add/update/delete triples, query, traverse, degree analysis, backup/restore

**Section sources**
- [BeingController.cs:24-428](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L428)
- [MemoryController.cs:19-811](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L811)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)

## Architecture Overview
The controllers act as thin HTTP handlers over core services. The SiliconBeingManager orchestrates agent ticks with timeouts and circuit breakers. Each agent owns its Memory and can share knowledge through IKnowledgeNetwork implementations.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant BC as "BeingController"
participant SBM as "SiliconBeingManager"
participant KB as "SiliconBeingBase"
participant MEM as "Memory"
participant KN as "IKnowledgeNetwork"
Client->>BC : GET /api/beings/list
BC->>SBM : GetAllBeings()
SBM-->>BC : List<SiliconBeingBase>
BC-->>Client : JSON list
Client->>BC : POST /api/beings/soul/save
BC->>SBM : GetBeing(id)
SBM-->>BC : SiliconBeingBase
BC->>KB : SoulContent = ...
BC->>KB : SaveState()
BC-->>Client : {success}
Client->>MC : GET /api/memory/list?beingId=...
MC->>SBM : GetBeing(id)
SBM-->>MC : SiliconBeingBase
MC->>MEM : QueryAll()/Search()/filters
MC-->>Client : Paged results
Client->>KC : GET /api/knowledge/graph
KC->>KN : QueryKnowledge()
KN-->>KC : List<KnowledgeEntry>
KC-->>Client : {nodes, edges}
```

**Diagram sources**
- [BeingController.cs:77-220](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L77-L220)
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)
- [SiliconBeingManager.cs:323-337](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L323-L337)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)
- [IKnowledgeNetwork.cs:68-76](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L68-L76)

## Detailed Component Analysis

### BeingController: Agent Lifecycle and Configuration
Responsibilities:
- List all beings and fetch detail/activity
- Edit soul content and persist it
- Configure per-being AI client type and config (independent vs global)
- Provide tool permission editor page

Key flows:
- Listing and detail retrieval use SiliconBeingManager to locate beings
- Saving soul content persists via SiliconBeingBase.SoulContent setter and SaveState
- AI config save toggles independent mode and persists state

```mermaid
flowchart TD
Start(["Request /api/beings/soul/save"]) --> ParseID["Parse beingId from query"]
ParseID --> FindBeing{"GetBeing(id) found?"}
FindBeing -- "No" --> ErrNotFound["Return error Not Found"]
FindBeing -- "Yes" --> ReadBody["Read JSON body"]
ReadBody --> UpdateSoul["Set SoulContent"]
UpdateSoul --> Persist["SaveState()"]
Persist --> Ok["Return success"]
ErrNotFound --> End(["End"])
Ok --> End
```

**Diagram sources**
- [BeingController.cs:181-220](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L181-L220)
- [SiliconBeingBase.cs:107-119](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L107-L119)
- [SiliconBeingBase.cs:262-287](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L287)

Agent evolution (dynamic replacement):
- ReplaceBeing creates a new instance from a compiled type, migrates state, swaps registration, and re-registers PermissionManager
- ReplaceWithDefault reverts to default implementation using factory and migrates state

```mermaid
classDiagram
class SiliconBeingManager {
+RegisterBeing(being)
+UnregisterBeing(being)
+ReplaceBeing(beingId, newType) bool
+ReplaceWithDefault(beingId) void
-MigrateState(oldBeing, newBeing) void
}
class SiliconBeingBase {
+Guid Id
+string Name
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+ToolActionPermissionConfig ToolActionPermissions
+SaveState()
+LoadState() bool
}
SiliconBeingManager --> SiliconBeingBase : "manages instances"
```

**Diagram sources**
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- [SiliconBeingManager.cs:466-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L466-L503)
- [SiliconBeingManager.cs:594-639](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L594-L639)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)

Proper cleanup:
- Stop clears runners and beings
- UnregisterBeing removes runner and instance references

**Section sources**
- [BeingController.cs:77-220](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L77-L220)
- [SiliconBeingManager.cs:216-256](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L256)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- [SiliconBeingManager.cs:466-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L466-L503)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)

### MemoryController: Memory Management and Timeline Visualization
Responsibilities:
- List memory entries with pagination and filters (type, keyword, date range, summary-only)
- Build timeline HTML grouped by year/month/day/hour/minute
- Provide stats and trace original entry details

Key flows:
- GetList queries all entries, applies filters, paginates, and converts to items
- GetTimelineHtml builds hierarchical HTML blocks with summaries where available

```mermaid
flowchart TD
Start(["GET /api/memory/list"]) --> Validate["Validate beingId and params"]
Validate --> Fetch["GetBeing(id) and Memory"]
Fetch --> All["QueryAll()"]
All --> Keyword{"keyword provided?"}
Keyword -- "Yes" --> Search["Search(keyword)"]
Keyword -- "No" --> KeepAll["Use all entries"]
Search --> Filters["Apply type/date/summary filters"]
KeepAll --> Filters
Filters --> Page["Compute pagination"]
Page --> Convert["Convert to MemoryItem"]
Convert --> Return["Return JSON with data and pagination"]
```

**Diagram sources**
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)

Memory persistence and optimization:
- Entries are persisted via time-indexed storage; access is tracked and saved
- Decay reduces importance over time and transitions states (Active/Cold/Fading/Archived)
- Hierarchical compression identifies levels needing summarization and writes summary entries

```mermaid
flowchart TD
Entry(["New MemoryEntry"]) --> Store["Write to time storage"]
Store --> Access["On read: RecordAccess() + Save(entry)"]
Access --> Decay["Periodic ApplyDecay(): update Importance and State"]
Decay --> Archive["ArchiveFadingMemories() when needed"]
Decay --> Compress["ShouldCompress()? FindLevelToCompress() -> AddSummary(level)"]
```

**Diagram sources**
- [Memory.cs:239-271](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L239-L271)
- [Memory.cs:348-380](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L348-L380)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)
- [Memory.cs:442-461](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L442-L461)
- [Memory.cs:530-564](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L564)

Examples:
- Agent evolution: ReplaceBeing or ReplaceWithDefault to swap implementations while preserving state
- Knowledge sharing: Use IKnowledgeNetwork to add triples and traverse relationships
- Memory optimization: Periodically call ApplyDecay and compress summaries at appropriate levels

**Section sources**
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- [SiliconBeingManager.cs:466-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L466-L503)

### KnowledgeController: Knowledge Graph Operations
Responsibilities:
- Render knowledge graph as nodes and edges by querying IKnowledgeNetwork
- Support downstream features like path finding, traversal, and degree analysis via the network

```mermaid
sequenceDiagram
participant UI as "UI"
participant KC as "KnowledgeController"
participant KN as "IKnowledgeNetwork"
participant KG as "KnowledgeGraph"
UI->>KC : GET /api/knowledge/graph
KC->>KN : QueryKnowledge()
KN->>KG : Subject/Object/Predicate indexes
KN-->>KC : List<KnowledgeEntry>
KC-->>UI : {nodes, edges}
```

**Diagram sources**
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)
- [KnowledgeGraph.cs:20-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L20-L267)
- [IKnowledgeNetwork.cs:68-76](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L68-L76)

Knowledge sharing examples:
- Add triple with creator/modifier metadata
- Update or delete entries with change logs
- Traverse paths and compute degrees for analytics

**Section sources**
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)
- [KnowledgeNetwork.cs (Default):48-134](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L48-L134)
- [KnowledgeNetwork.cs (Fast):59-145](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L59-L145)
- [KnowledgeGraph.cs:53-129](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L53-L129)

## Dependency Analysis
High-level dependencies among controllers and core services:

```mermaid
graph LR
BC["BeingController"] --> SBM["SiliconBeingManager"]
MC["MemoryController"] --> SBM
KC["KnowledgeController"] --> IKN["IKnowledgeNetwork"]
IKN --> KND["KnowledgeNetwork (Default)"]
IKN --> KNF["KnowledgeNetwork (Fast)"]
KND --> KG["KnowledgeGraph"]
KNF --> KG
SBM --> SBB["SiliconBeingBase"]
SBB --> MEM["Memory"]
```

**Diagram sources**
- [BeingController.cs:24-428](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L428)
- [MemoryController.cs:19-811](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L811)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs (Default):23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)
- [KnowledgeNetwork.cs (Fast):24-800](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L24-L800)
- [KnowledgeGraph.cs:20-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L20-L267)

Observations:
- Controllers depend on ServiceLocator to obtain managers and services
- KnowledgeNetwork implementations encapsulate graph operations and persistence
- Memory depends on time storage abstraction for efficient time-based queries

**Section sources**
- [BeingController.cs:24-428](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L428)
- [MemoryController.cs:19-811](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L811)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [IKnowledgeNetwork.cs:20-174](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs#L20-L174)
- [KnowledgeNetwork.cs (Default):23-789](file://src/SiliconLife.Default/Knowledge/KnowledgeNetwork.cs#L23-L789)
- [KnowledgeNetwork.cs (Fast):24-800](file://src/SiliconLife.Fast/Knowledge/KnowledgeNetwork.cs#L24-L800)
- [KnowledgeGraph.cs:20-267](file://src/SiliconLife.Core/Knowledge/KnowledgeGraph.cs#L20-L267)

## Performance Considerations
- Large knowledge graphs:
  - Prefer targeted queries (subject/predicate/object filters) and limit result sets
  - Use BFS/DFS with bounded depth to avoid explosion
  - Monitor degree distribution and hub nodes to identify hotspots
  - Use Fast implementation backed by SpeedyStorage for better throughput
- Memory systems:
  - Use pagination and selective filters to reduce payload size
  - Leverage hierarchical summaries for timeline rendering
  - Schedule ApplyDecay and compression periodically to keep memory footprint manageable
- Agent lifecycle:
  - Respect timeout and circuit breaker behavior to prevent runaway ticks
  - Avoid frequent SaveState calls; batch changes where possible

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Being not found or invalid ID: Ensure GUID parsing succeeds and the being exists before operations
- Memory system unavailable: Verify being has a Memory instance initialized
- Knowledge graph empty: Confirm IKnowledgeNetwork is registered and initialized
- Timeout/circuit breaker tripped: Investigate long-running ticks; adjust TickTimeout and MaxTimeoutCount if necessary
- State not persisted: Check Storage availability and SaveState calls after modifications

**Section sources**
- [BeingController.cs:92-147](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L92-L147)
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingBase.cs:262-287](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L287)

## Conclusion
The controllers provide a cohesive web surface for managing silicon beings, their memories, and shared knowledge. Underneath, SiliconBeingManager ensures safe execution, Memory offers robust persistence and optimization, and IKnowledgeNetwork enables powerful graph operations. By following the patterns and recommendations here, you can evolve agents safely, maintain performant knowledge graphs, and optimize memory usage over time.