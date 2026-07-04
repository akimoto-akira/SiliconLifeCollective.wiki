# Data Storage Tools

<cite>
**Referenced Files in This Document**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document provides comprehensive documentation for data persistence tools: DatabaseTool for structured data operations, DiskTool for file system interactions, and WorkNoteTool for work note management. It covers CRUD operations, file read/write permissions, path validation, and the work note lifecycle. Security considerations, performance optimization tips, and practical examples are included to help you use these tools effectively.

## Project Structure
The data storage tools are implemented as pluggable components that integrate with a permissioned execution pipeline and storage backends:
- Tools expose actions and parameter schemas for external invocation.
- DiskTool delegates actual file operations to DiskExecutor, which enforces permissions and performs safe IO.
- WorkNoteTool orchestrates work notes via WorkNoteSystem backed by IWorkNoteStorage implementations (filesystem or speedy pack).
- DatabaseTool defines a secure interface for database operations; current implementation is a placeholder awaiting connectivity integration.

```mermaid
graph TB
subgraph "Tools"
DBT["DatabaseTool"]
DKT["DiskTool"]
WNT["WorkNoteTool"]
end
subgraph "Execution & Storage"
DX["DiskExecutor"]
WNS["WorkNoteSystem"]
IWNS["IWorkNoteStorage"]
FSN["FileSystemWorkNoteStorage"]
SPN["SpeedyWorkNoteStorage"]
end
subgraph "Data Model"
WNE["WorkNoteEntry"]
end
DKT --> DX
WNT --> WNS
WNS --> IWNS
IWNS --> FSN
IWNS --> SPN
WNS --> WNE
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)

## Core Components
- DatabaseTool: Provides actions query, manage, list_connections with strict SQL safety checks and connection string masking. Currently returns placeholders pending real database connectivity.
- DiskTool: Exposes file and directory operations including read_file, write_file, search_files, search_content, and text-aware helpers like count_lines, read_lines, replace_text, replace_text_all, replace_lines, clear_file. Delegates to DiskExecutor for permissioned IO.
- WorkNoteTool: Manages page-based work notes with create, read, update, delete, list, directory, search. Uses WorkNoteSystem and IWorkNoteStorage implementations.

Key responsibilities:
- Parameter validation and action routing
- Security checks (SQL patterns, permissions)
- Text-only enforcement for certain operations
- Result formatting and truncation for large outputs

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)

## Architecture Overview
The architecture separates tool interfaces from execution and storage concerns:
- Tools define actions and parameters, validate inputs, and route to handlers.
- Disk operations go through DiskExecutor, which normalizes paths, checks permissions, and executes IO safely.
- Work notes flow through WorkNoteSystem into an IWorkNoteStorage backend (filesystem JSON or SpeedyPack index-backed).

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "DiskTool"
participant Exec as "DiskExecutor"
participant Perm as "PermissionManager"
participant FS as "File System"
Client->>Tool : Execute(action="read_file", path, params)
Tool->>Exec : Execute(ExecutorRequest)
Exec->>Perm : CheckPermission(callerId, PermissionType.FileAccess, path)
Perm-->>Exec : true/false
alt Allowed
Exec->>FS : Read file (encoding detection)
FS-->>Exec : content
Exec-->>Tool : ExecutorResult.Successful(content)
Tool-->>Client : ToolResult.Successful(truncated output)
else Denied
Exec-->>Tool : ExecutorResult.Failed("Permission denied")
Tool-->>Client : ToolResult.Failed(...)
end
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

## Detailed Component Analysis

### DatabaseTool
Purpose:
- Provide a controlled interface for querying and managing structured databases.
- Enforce security by blocking dangerous SQL patterns and masking sensitive connection strings.

Actions and parameters:
- query: Requires connection_string and sql; optional max_rows and parameters.
- manage: Supports create_table, insert, update, delete with table_name, schema/data, and where_clause constraints.
- list_connections: Lists configured connections (placeholder).

Security features:
- Dangerous SQL pattern detection blocks destructive operations.
- Connection string masking hides passwords and secrets in logs/responses.
- Delete requires a where_clause to prevent accidental full-table deletion.

Operational notes:
- Current implementation returns placeholders until database connectivity is integrated.

Practical example scenarios:
- Querying a table with parameterized inputs and row limits.
- Creating a table using a schema definition object.
- Inserting/updating records with explicit data payloads.
- Deleting rows only when a where_clause is provided.

```mermaid
flowchart TD
Start(["Execute(action='manage', operation='delete')"]) --> ValidateParams["Validate required params<br/>connection_string, table_name"]
ValidateParams --> HasWhere{"where_clause present?"}
HasWhere -- "No" --> Deny["Return error: 'where_clause' required"]
HasWhere -- "Yes" --> Placeholder["Placeholder response (connectivity pending)"]
Deny --> End(["Exit"])
Placeholder --> End
```

**Diagram sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)

### DiskTool
Purpose:
- Provide a rich set of file and directory operations with text-aware helpers and search capabilities.
- Enforce text-only access for specific actions and delegate all IO to DiskExecutor.

Key actions:
- read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info
- count_lines, read_lines, clear_file, replace_lines, replace_text, replace_text_all
- list_drives, search_files, search_content

Text-only enforcement:
- Actions such as read_file, count_lines, read_lines, replace_text, replace_text_all, replace_lines, clear_file require IsTextFile(path). Binary files are rejected with guidance to use get_file_info for metadata.

Path handling and encoding:
- Paths are normalized to absolute form before execution.
- Encoding detection supports explicit parameter, BOM detection, and heuristics (including GBK/GB2312), defaulting to UTF-8.

Search operations:
- search_files: Recursively find files by name with keyword, pattern, case sensitivity, and result limits.
- search_content: Recursively search file contents for keywords, skipping binary and oversized files, with configurable max_file_size.

Permissions:
- All operations pass through DiskExecutor.CheckPermission using PermissionManager.

Output control:
- Large file reads are truncated to avoid excessive output.

```mermaid
classDiagram
class DiskTool {
+Name : string
+Description : string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-IsTextFile(filePath) bool
}
class DiskExecutor {
+Execute(request, timeout) ExecutorResult
+IsTextFile(filePath) bool
-CheckPermission(request) bool
-DetectEncoding(path, parameters) Encoding
-SearchContentRecursive(...)
-SearchFilesRecursive(...)
}
DiskTool --> DiskExecutor : "delegates IO"
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

Practical example scenarios:
- Reading a text file with explicit encoding.
- Replacing a unique occurrence in a file safely (replace_text).
- Searching for files matching a pattern across directories.
- Listing drives and checking capacity/utilization.

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

### WorkNoteTool
Purpose:
- Manage page-based work notes for silicon beings or projects.
- Provide CRUD, listing, directory generation, and keyword search.

Lifecycle and storage:
- WorkNoteTool calls WorkNoteSystem, which coordinates with IWorkNoteStorage implementations.
- Two storage backends:
  - FileSystemWorkNoteStorage: Single JSON file per owner, simple and portable.
  - SpeedyWorkNoteStorage: Index-backed entries in a SpeedyPack (.spk) for better scalability.

Data model:
- WorkNoteEntry includes Id, PageNumber, Summary, Content, OwnerType, OwnerId, Visibility, timestamps, AuthorGuid, ModifiedByGuid, Version, Keywords.

Operations:
- create: Requires summary and content; optional keywords.
- read: By page_number or note_id.
- update: By page_number; optional fields updated if provided.
- delete: By page_number or note_id.
- list: Returns summaries and metadata.
- directory: Generates a concise overview.
- search: Case-insensitive search across summary, content, and keywords.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "WorkNoteTool"
participant Being as "SiliconBeingBase"
participant System as "WorkNoteSystem"
participant Store as "IWorkNoteStorage"
Client->>Tool : Execute(action="create", summary, content, keywords)
Tool->>Being : Get being by callerId
Being-->>Tool : WorkNoteSystem instance
Tool->>System : CreateNote(summary, content, keywords, authorGuid)
System->>Store : CreateNote(note)
Store-->>System : WorkNoteEntry
System-->>Tool : WorkNoteEntry
Tool-->>Client : ToolResult.Successful(entry)
```

**Diagram sources**
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)

Practical example scenarios:
- Creating a private note for a silicon being with keywords for indexing.
- Updating a note’s content and summary while preserving versioning.
- Generating a directory to provide AI context over available notes.
- Searching notes by keyword with result limits.

**Section sources**
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

## Dependency Analysis
- DiskTool depends on DiskExecutor for all filesystem operations and permission checks.
- WorkNoteTool depends on WorkNoteSystem, which depends on IWorkNoteStorage implementations.
- FileSystemWorkNoteStorage persists notes to a single JSON file under a base directory.
- SpeedyWorkNoteStorage uses an index per owner and individual note entries within a SpeedyPack.

```mermaid
graph LR
DKT["DiskTool"] --> DX["DiskExecutor"]
WNT["WorkNoteTool"] --> WNS["WorkNoteSystem"]
WNS --> IWNS["IWorkNoteStorage"]
IWNS --> FSN["FileSystemWorkNoteStorage"]
IWNS --> SPN["SpeedyWorkNoteStorage"]
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

## Performance Considerations
- DiskTool:
  - Use read_lines and count_lines for efficient line-based processing instead of reading entire files when possible.
  - Prefer replace_text for precise edits; replace_text_all can be expensive on large files.
  - Limit search results with max_results and constrain search depth/patterns to reduce IO overhead.
  - Set max_file_size for search_content to avoid scanning huge files.
- WorkNoteTool:
  - For high-volume notes, prefer SpeedyWorkNoteStorage to leverage indexed lookups and compact storage.
  - Keep summaries concise and use keywords to improve search efficiency.
  - Batch updates judiciously; each update increments version and writes to storage.
- DatabaseTool:
  - Use parameterized queries and limit rows with max_rows to reduce payload sizes.
  - Avoid destructive operations; enforce where_clause for deletes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied on disk operations:
  - Ensure the caller has FileAccess permission for the target path.
  - Verify the path is normalized and accessible.
- Text-only errors:
  - Operations like read_file, replace_text, replace_lines require text/code files. Use get_file_info for binary files.
- Invalid parameters:
  - Missing action, path, or required fields will return failures. Validate against the tool’s parameter schema.
- Search not finding results:
  - Adjust pattern, case_sensitive flags, and max_results. Confirm directory existence and permissions.
- Work note not found:
  - Verify page_number or note_id correctness. Check visibility and ownership constraints.

**Section sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)

## Conclusion
These tools provide a robust foundation for structured data and file operations with strong security and performance considerations. DatabaseTool offers a guarded interface for future database integrations. DiskTool ensures safe, permissioned file access with text-aware utilities and powerful search capabilities. WorkNoteTool delivers a complete lifecycle for page-based notes with flexible storage backends. Adopt the recommended practices for security, performance, and maintainability when integrating these tools into your workflows.