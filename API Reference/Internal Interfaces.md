# Internal Interfaces

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [PermissionRequestQueue.cs](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [IWorkflowPlugin.cs](file://src/SiliconLife.Core/Workflow/IWorkflowPlugin.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [ServiceProvider.cs](file://src/SiliconLife.Core/Workflow/ServiceProvider.cs)
- [RoleDefinition.cs](file://src/SiliconLife.Core/Workflow/RoleDefinition.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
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
This document describes the internal service interfaces and extension points that enable developers to extend the platform. It covers:
- Tooling interfaces for building custom tools invoked by AI
- Plugin lifecycle and integration patterns
- Storage interfaces for key-value, time-indexed, and work-note data
- Permission callback interfaces and security integration
- Audit logging interfaces for token usage
- Implementation examples, best practices, and integration guidelines

## Project Structure
The relevant internal interfaces and implementations are primarily located under:
- src/SiliconLife.Core: Core abstractions and managers
- src/SiliconLife.Common: Common defaults and utilities
- src/SiliconLife.Default: Reference implementations
- src/SiliconLife.Fast: Fast implementations and pack-based storage
- src/SiliconLife.Speedy: Low-level pack and transaction primitives

```mermaid
graph TB
subgraph "Core Abstractions"
IT["ITool"]
TD["ToolDefinition"]
TC["ToolCall"]
TR["ToolResult"]
IP["IPlugin"]
IS["IStorage"]
ITS["ITimeStorage"]
IWN["IWorkNoteStorage"]
IPC["IPermissionCallback"]
AL["AuditLogger"]
end
subgraph "Defaults"
FS["FileSystemStorage"]
FTS["FileSystemTimeStorage"]
FWS["FileSystemWorkNoteStorage"]
DPC["DefaultPermissionCallback"]
end
subgraph "Fast"
SS["SpeedyStorage"]
STS["SpeedyTimeStorage"]
SWS["SpeedyWorkNoteStorage"]
SPA["SpeedyPackAutoCompactor"]
SPR["SpeedyPackRegistry"]
end
IT --> TD
IT --> TR
IP --> IT
ITS --> IS
IWN --> WNE["WorkNoteEntry"]
IPC --> PM["PermissionManager"]
AL --> TUA["TokenUsageAuditManager"]
FS --> IS
FTS --> ITS
FWS --> IWN
SS --> IS
STS --> ITS
SWS --> IWN
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
- [SpeedyPackRegistry.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackRegistry.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [IPlugin.cs:14-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L14-L74)
- [IStorage.cs:14-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L14-L56)
- [ITimeStorage.cs:14-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L14-L145)
- [IWorkNoteStorage.cs:14-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L14-L98)
- [IPermissionCallback.cs:14-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L14-L34)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)

## Core Components
This section documents the primary extension interfaces and their roles.

- ITool: Defines a callable tool with a name, description, localized display name, JSON Schema parameter specification, and an Execute method returning a ToolResult.
- IPlugin: Defines the plugin lifecycle (load/start/stop/unload) and metadata (id, name, version, description, author).
- IStorage: Provides generic key-value persistence with typed read/write, existence checks, deletion, and key listing.
- ITimeStorage: Extends IStorage with time-indexed operations, range queries, counts, search, and level traversal.
- IWorkNoteStorage: Manages work note pages with create/read/update/delete, listing, directory generation, search, and page counting.
- IPermissionCallback: Evaluates permission requests for resources and returns Allowed/Denied/AskUser decisions.
- AuditLogger and TokenUsageAuditManager: Provide token usage auditing and reporting.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Architecture Overview
The extension architecture centers around tools and plugins that integrate with the runtime and storage systems. Permissions are enforced via callbacks and managers. Audit logs track token usage.

```mermaid
graph TB
Caller["Silicon Being<br/>CallerId"] --> TM["ToolManager"]
TM --> T["ITool"]
T --> SRV["Underlying Service"]
T --> ST["IStorage / ITimeStorage / IWorkNoteStorage"]
subgraph "Security"
IPCB["IPermissionCallback"]
PM["PermissionManager"]
IPCB --> PM
end
subgraph "Audit"
AL["AuditLogger"]
TUAM["TokenUsageAuditManager"]
end
Caller -. "Permission Request" .-> PM
PM --> IPCB
AL --> TUAM
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Detailed Component Analysis

### ITool Interface
ITool defines the contract for tools that AI can invoke. It includes:
- Metadata: Name, Description, GetDisplayName(language)
- Parameter specification: GetParameterSchema() returns a JSON Schema object describing parameters
- Execution: Execute(callerId, parameters) -> ToolResult

Key requirements:
- Name must be unique and suitable as a function name in AI requests
- Parameter schema must be a top-level object type
- Execute must handle the caller’s identity and validate/transform parameters internally

Best practices:
- Keep parameter schemas minimal and explicit
- Validate inputs early and return structured ToolResult errors
- Avoid side effects outside of controlled operations

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### ToolDefinition, ToolCall, and ToolResult
These structures define the tool schema, invocation request, and response format respectively.

- ToolDefinition: Declares tool metadata and parameter schema for AI consumption
- ToolCall: Carries the invocation payload (name, arguments) from AI
- ToolResult: Encapsulates the execution outcome and optional error details

Processing logic:
- ToolManager validates ToolCall against ToolDefinition.GetParameterSchema()
- ITool.Execute receives validated parameters and returns ToolResult
- Results propagate back to the caller

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Store as "IStorage/ITimeStorage/IWorkNoteStorage"
AI->>TM : "ToolCall(name, arguments)"
TM->>Tool : "GetParameterSchema()"
TM->>TM : "Validate arguments"
TM->>Tool : "Execute(callerId, validatedParameters)"
Tool->>Store : "Read/Write/Search/Query"
Store-->>Tool : "Data"
Tool-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)

**Section sources**
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

### IPlugin Interface
IPlugin defines the plugin lifecycle and metadata:
- Identity: Id, GetName(language), Version, GetDescription(language), GetAuthor(language)
- Lifecycle: OnLoad(), OnStart(), OnStop(), OnUnload()

Integration patterns:
- Register tools during OnLoad()
- Initialize long-running services during OnStart()
- Release resources during OnStop()/OnUnload()

Security constraints:
- Prefer sandboxed operations; delegate risky actions to safe executors
- Use permission callbacks for dynamic checks

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)

### Storage Interfaces

#### IStorage
- Read<T>(key): returns array of T
- Write<T>(key, data): serializes and persists
- Exists(key), Delete(key), ListKeys(prefix)

Implementation requirements:
- Thread-safe operations
- Atomic writes where possible
- Efficient key listing semantics

Reference implementations:
- FileSystemStorage (default)
- SpeedyStorage (fast pack-based)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)

#### ITimeStorage
Extends IStorage with time indexing:
- Write<T>(key, timestamp, data)
- Read<T>(key, timestamp), Exists, Delete
- Query<T>(key, range), Query<T>(range), QueryLatest<T>(key, limit)
- Count(key, range), Count(range)
- DeleteRange(key, range)
- Search<T>(key, keyword, maxCount)
- GetEarliestTimestamp, GetLatestTimestamp
- HasSummary<T>, QueryWithLevel<T>(key, level)

Data access patterns:
- Range queries support partial dates via IncompleteDate
- Level traversal enables hierarchical enumeration across time granularities

**Section sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)

#### IWorkNoteStorage
- CreateNote(note), ReadNote(ownerType, ownerId, noteId), ReadNoteByPage(...)
- UpdateNote(note), DeleteNote(ownerType, ownerId, noteId)
- ListNotes(ownerType, ownerId), GenerateDirectory(ownerType, ownerId)
- SearchNotes(ownerType, ownerId, keyword, maxCount)
- GetPageCount(ownerType, ownerId)

WorkNoteEntry ownership:
- Supports silicon being-owned and project-owned notes
- Page numbering is 1-based

**Section sources**
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

### Permission Callback Interfaces and Security Integration
- IPermissionCallback.Evaluate(callerId, permissionType, resource) -> PermissionResult
- PermissionManager coordinates evaluation and caching
- PermissionResult enumerates Allowed, Denied, AskUser
- PermissionType categorizes resource types (e.g., network, filesystem, process)
- DefaultPermissionCallback provides baseline rules
- IMPermissionAskHandler integrates with UI for interactive decisions

```mermaid
flowchart TD
Start(["Permission Request"]) --> CheckCache["Check Frequency Cache"]
CheckCache --> Cached{"Cached Decision?"}
Cached --> |Yes| ReturnCache["Return Cached Decision"]
Cached --> |No| Eval["IPermissionCallback.Evaluate(...)"]
Eval --> Decision{"Allowed / Denied / AskUser"}
Decision --> |Allowed| Allow["Proceed"]
Decision --> |Denied| Deny["Block Access"]
Decision --> |AskUser| UI["Open IMPermissionAskHandler UI"]
UI --> UserDecision{"User Grants?"}
UserDecision --> |Yes| Allow
UserDecision --> |No| Deny
ReturnCache --> End(["Done"])
Allow --> End
Deny --> End
End --> End
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [PermissionRequestQueue.cs](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [PermissionRequestQueue.cs](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs)

### Audit Logging Interfaces
- AuditLogger: central logging facility for audit events
- TokenUsageAuditManager: records and aggregates token usage
- TokenUsageRecord, TokenUsageQuery, TokenUsageSummary: data models for usage tracking

```mermaid
classDiagram
class AuditLogger
class TokenUsageAuditManager
class TokenUsageRecord {
+Guid callerId
+DateTime timestamp
+string model
+int promptTokens
+int completionTokens
}
class TokenUsageQuery {
+Guid? callerId
+DateTime? from
+DateTime? to
}
class TokenUsageSummary {
+int totalPrompt
+int totalCompletion
+Dictionary<string,int> byModel
}
AuditLogger --> TokenUsageAuditManager : "logs"
TokenUsageAuditManager --> TokenUsageRecord : "stores"
TokenUsageAuditManager --> TokenUsageQuery : "queries"
TokenUsageAuditManager --> TokenUsageSummary : "aggregates"
```

**Diagram sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)

### Integration Patterns and Examples
- Tool development:
  - Implement ITool, define GetParameterSchema() as a top-level object
  - Use IStorage/ITimeStorage/IWorkNoteStorage for persistence
  - Return ToolResult with structured outcomes
- Plugin development:
  - Implement IPlugin, register tools in OnLoad()
  - Use PermissionManager and IPermissionCallback for access control
- Storage usage:
  - Choose FileSystem* for simplicity, Speedy* for performance
  - Use ITimeStorage.QueryWithLevel for hierarchical traversal
- Audit:
  - Log token usage via AuditLogger and TokenUsageAuditManager

Best practices:
- Keep tool parameters minimal and strongly typed
- Validate inputs and sanitize outputs
- Use permission callbacks for dynamic policy enforcement
- Prefer immutable data models and atomic operations where possible

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Dependency Analysis
The following diagram shows key dependencies among interfaces and implementations:

```mermaid
graph LR
IT["ITool"] --> TD["ToolDefinition"]
IT --> TR["ToolResult"]
IP["IPlugin"] --> IT
ITS["ITimeStorage"] --> IS["IStorage"]
IWN["IWorkNoteStorage"] --> WNE["WorkNoteEntry"]
IPC["IPermissionCallback"] --> PM["PermissionManager"]
AL["AuditLogger"] --> TUAM["TokenUsageAuditManager"]
FS["FileSystemStorage"] --> IS
FTS["FileSystemTimeStorage"] --> ITS
FWS["FileSystemWorkNoteStorage"] --> IWN
SS["SpeedyStorage"] --> IS
STS["SpeedyTimeStorage"] --> ITS
SWS["SpeedyWorkNoteStorage"] --> IWN
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [IWorkNoteStorage.cs:21-98](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L98)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)

## Performance Considerations
- Prefer ITimeStorage.QueryLatest and QueryWithLevel for efficient hierarchical scans
- Use ITimeStorage.Search for keyword-based retrieval; cap maxCount to bound results
- Use Speedy* implementations for high-throughput scenarios; tune compaction and registry policies
- Minimize cross-boundary calls; batch writes where feasible
- Cache frequent reads using in-memory caches layered atop storage interfaces

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool parameter validation failures:
  - Ensure GetParameterSchema() returns a top-level object schema
  - Validate inputs in Execute and return structured ToolResult errors
- Permission denials:
  - Implement IPermissionCallback.Evaluate with precise resource matching
  - Use PermissionManager to cache and enforce decisions
- Storage consistency:
  - Use atomic write patterns; avoid partial updates
  - For time-series data, leverage ITimeStorage.Range and QueryWithLevel
- Audit discrepancies:
  - Verify AuditLogger wiring and TokenUsageAuditManager aggregation
  - Confirm TokenUsageQuery filters and TokenUsageSummary grouping

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

## Conclusion
The platform exposes a cohesive set of extension interfaces enabling robust tool and plugin development, secure permission enforcement, and scalable storage. By adhering to the documented contracts and best practices, developers can build reliable extensions that integrate seamlessly with the runtime, storage, and security subsystems.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Example Implementation References
- Tool example: [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- Plugin example: [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- Storage implementations:
  - [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
  - [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- Time storage implementations:
  - [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
  - [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- Work note storage implementations:
  - [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
  - [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- Permission callback:
  - [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- Audit:
  - [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
  - [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)

[No sources needed since this appendix lists references already cited above]