# Model Classes & View Models

<cite>
**Referenced Files in This Document**
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [AboutViewModel.cs](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs)
- [BeingViewModel.cs](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs)
- [ChatViewModel.cs](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs)
- [TaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs)
- [LogViewModel.cs](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs)
- [ProjectViewModel.cs](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs)
- [ExecutorViewModel.cs](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs)
- [CodeBrowserViewModel.cs](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs)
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
This document explains the model classes and view model architecture used by the web UI layer. It focuses on the base class ViewModelBase, the structure and responsibilities of each view model, and how data flows from backend services into UI-bound models. It also covers data validation, serialization/deserialization, real-time synchronization, asynchronous operations, memory management, performance optimization for large datasets, and debugging techniques for data binding issues.

## Project Structure
The view models live under the Web Models folder and are organized by feature. They inherit from a common base class that standardizes metadata and localization support for rendering.

```mermaid
graph TB
VMBase["ViewModelBase<br/>Defines Title, ActiveMenu, Skin, Localization, Data, Styles, Scripts, Meta"]
subgraph "Feature ViewModels"
About["AboutViewModel"]
Being["BeingViewModel"]
Chat["ChatViewModel"]
Config["ConfigViewModel"]
Dash["DashboardViewModel"]
Mem["MemoryViewModel"]
Task["TaskViewModel"]
Timer["TimerViewModel"]
Perm["PermissionViewModel"]
Log["LogViewModel"]
Knowl["KnowledgeViewModel"]
Proj["ProjectViewModel"]
Exec["ExecutorViewModel"]
Code["CodeBrowserViewModel"]
end
VMBase --> About
VMBase --> Being
VMBase --> Chat
VMBase --> Config
VMBase --> Dash
VMBase --> Mem
VMBase --> Task
VMBase --> Timer
VMBase --> Perm
VMBase --> Log
VMBase --> Knowl
VMBase --> Proj
VMBase --> Exec
VMBase --> Code
```

**Diagram sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [AboutViewModel.cs:23](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23)
- [BeingViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16)
- [ChatViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16)
- [ConfigViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16)
- [DashboardViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16)
- [MemoryViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16)
- [TaskViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16)
- [TimerViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16)
- [PermissionViewModel.cs:19](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19)
- [LogViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16)
- [KnowledgeViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16)
- [ProjectViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16)
- [ExecutorViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16)
- [CodeBrowserViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16)

**Section sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [AboutViewModel.cs:23](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23)
- [BeingViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16)
- [ChatViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16)
- [ConfigViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16)
- [DashboardViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16)
- [MemoryViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16)
- [TaskViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16)
- [TimerViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16)
- [PermissionViewModel.cs:19](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19)
- [LogViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16)
- [KnowledgeViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16)
- [ProjectViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16)
- [ExecutorViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16)
- [CodeBrowserViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16)

## Core Components
- ViewModelBase: Provides shared UI metadata and localization integration for all view models.
- Feature ViewModels: Encapsulate domain-specific data and presentation state for each screen.

Key characteristics:
- Strongly typed collections for lists of items (e.g., sessions, messages, tasks).
- Optional identifiers and computed properties (e.g., localized author name).
- Lightweight DTOs suitable for JSON serialization and client rendering.

**Section sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [BeingViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16-L31)
- [ChatViewModel.cs:16-30](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L30)
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)
- [MemoryViewModel.cs:16-103](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L103)
- [TaskViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L32)
- [TimerViewModel.cs:16-38](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L38)
- [PermissionViewModel.cs:19-838](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19-L838)
- [LogViewModel.cs:16-34](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L34)
- [KnowledgeViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L31)
- [ProjectViewModel.cs:16-29](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16-L29)
- [ExecutorViewModel.cs:16-18](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L18)
- [CodeBrowserViewModel.cs:16-30](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L30)

## Architecture Overview
The view model architecture follows a unidirectional data flow:
- Backend services prepare domain data.
- Controllers map domain data to view models.
- View models carry strongly typed data and metadata to the views.
- Views bind to view model properties and trigger controller actions via routing and forms.

```mermaid
graph TB
subgraph "Controllers"
C_About["AboutController"]
C_Being["BeingController"]
C_Chat["ChatController"]
C_Config["ConfigController"]
end
subgraph "Services"
S_AI["AI Services"]
S_IM["IM Services"]
S_Silicon["SiliconBeing Services"]
S_Storage["Storage Services"]
end
subgraph "Models"
VM_About["AboutViewModel"]
VM_Being["BeingViewModel"]
VM_Chat["ChatViewModel"]
VM_Config["ConfigViewModel"]
end
C_About --> VM_About
C_Being --> VM_Being
C_Chat --> VM_Chat
C_Config --> VM_Config
S_AI --> C_Chat
S_IM --> C_Chat
S_Silicon --> C_Being
S_Storage --> C_Config
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### ViewModelBase
- Purpose: Centralized UI metadata and localization provider for all view models.
- Responsibilities:
  - Title and active menu for layout rendering.
  - Skin selection for theming.
  - Localization provider resolved from configuration.
  - Arbitrary data bag for ad-hoc UI data.
  - Lists for injecting styles and scripts.
  - Meta tags for SEO and head injection.

Implementation highlights:
- Localization is resolved from configuration language.
- Data, Styles, Scripts, and Meta are initialized as empty collections for convenience.

**Section sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)

### AboutViewModel
- Purpose: Render application metadata and social links.
- Data structures:
  - Version, author, license, and platform URLs.
  - SocialMedia list with platform, URL, and icon content.
- Business logic integration:
  - Author name is localized via the localization manager.
- Validation:
  - No explicit validation in the model; validation would occur at controller boundaries or during persistence.
- Serialization:
  - Suitable for JSON serialization; icons embedded as inline SVG content.

**Section sources**
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)

### BeingViewModel
- Purpose: Present silicon beings with status and task metrics.
- Data structures:
  - Beings: list of BeingItem with identifiers, names, types, statuses, timestamps, and task counts.
  - BeingTypes: list of supported types.
- Business logic integration:
  - Used by BeingView to render lists and filter by type.
- Validation:
  - No explicit validation here; filtering and sorting handled by the view or controller.
- Serialization:
  - Strongly typed properties enable straightforward JSON serialization.

**Section sources**
- [BeingViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16-L31)

### ChatViewModel
- Purpose: Manage chat sessions and messages with tool name mapping.
- Data structures:
  - Sessions: list of ChatSessionItem with identifiers, names, last message, timestamps, and unread counts.
  - Messages: list of ChatMessage instances.
  - UserId, CurrentBeingId, CurrentBeingName.
  - ToolDisplayNames: dictionary mapping tool names to localized display names.
- Business logic integration:
  - ToolDisplayNames populated at render time by ChatController to avoid repeated server calls.
- Validation:
  - No validation in the model; validation occurs at the controller or service layer.
- Serialization:
  - Designed for efficient client-server communication; tool name mapping reduces client-side localization overhead.

**Section sources**
- [ChatViewModel.cs:16-30](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L30)

### ConfigViewModel
- Purpose: Render configuration groups and items with optional AI client metadata.
- Data structures:
  - Groups: list of ConfigGroup containing ConfigItem entries.
  - AvailableAIClients: list of AIClientInfo for AI client selection.
- ConfigItem features:
  - PropertyName, DisplayName, Value, Description, Order, PropertyType.
  - EnumValues and EnumDisplayNames for dropdowns.
  - DependsOn and DependsOnValue for conditional visibility.
  - IsAIConfigItem, AIConfigKey, AIClientType for AI-specific configuration storage.
- Business logic integration:
  - Supports dynamic configuration UI generation and conditional rendering.
- Validation:
  - PropertyType and EnumValues inform client-side validation and rendering.
- Serialization:
  - Suitable for JSON; supports both regular and AI-config dictionaries.

**Section sources**
- [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

### DashboardViewModel
- Purpose: Provide high-level system metrics for the dashboard.
- Data structures:
  - Totals and counts for beings, tasks, CPU/memory usage, uptime.
- Business logic integration:
  - Aggregated from runtime and task systems.
- Validation:
  - No validation required; values are numeric aggregates.
- Serialization:
  - Lightweight DTO for charting and summary displays.

**Section sources**
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)

### MemoryViewModel
- Purpose: Paginated and filtered memory browsing with statistics.
- Data structures:
  - Memories: list of MemoryItem with content, summaries, related beings, timestamps, type, and keywords.
  - CurrentBeingId, SearchQuery, CurrentPage, PageSize, TotalCount, TotalPages.
  - Statistics: MemoryStatisticsModel with totals and date ranges.
  - Filters: FilterType, FilterStartDate, FilterEndDate, ShowSummariesOnly.
  - AvailableBeings: BeingInfo for selectors.
- Business logic integration:
  - Supports pagination, filtering, and summary-only modes.
- Validation:
  - Validation typically occurs at the controller boundary; model exposes filters and paging parameters.
- Serialization:
  - Designed for efficient client-side pagination and filtering.

**Section sources**
- [MemoryViewModel.cs:16-103](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L103)

### TaskViewModel
- Purpose: Present task lists with status and progress.
- Data structures:
  - Tasks: list of TaskItem with identifiers, names, status, progress, timestamps, and assignment.
  - Filter: string to control visible tasks (e.g., all, pending, running).
- Business logic integration:
  - Used by TaskView to render task lists and apply filters.
- Validation:
  - No validation in the model; filtering handled by the view or controller.
- Serialization:
  - Simple DTO suitable for JSON.

**Section sources**
- [TaskViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L32)

### TimerViewModel
- Purpose: Manage timers associated with a being and calendar conditions.
- Data structures:
  - Timers: list of TimerItemModel with identifiers, names, descriptions, types, statuses, triggers, calendar metadata, and counters.
  - BeingId, BeingName for context.
- Business logic integration:
  - Integrates with calendar systems and scheduling.
- Validation:
  - Validation occurs at the controller or service layer.
- Serialization:
  - Includes calendar condition dictionaries for precise scheduling.

**Section sources**
- [TimerViewModel.cs:16-38](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L38)

### PermissionViewModel
- Purpose: Generate a permission callback template and evaluate permissions for network, command-line, and file access.
- Data structures:
  - BeingId, CurrentCallbackCode for template generation.
- Template generation:
  - GenerateDefaultTemplateCode builds a C# class implementing IPermissionCallback with localized comments.
- Evaluation logic:
  - Evaluate delegates to specialized methods for network, command-line, and file access.
  - Network evaluation checks protocol presence, loopback, private IP ranges, whitelists, blacklists, and special cases.
  - Command-line evaluation handles OS-specific commands and separators, denying risky operations.
  - File access evaluation checks extensions, assembly directories, app data boundaries, user folders, public folders, and system directories.
- Validation:
  - Template generation ensures consistent structure; evaluation logic validates resource access against policy.
- Serialization:
  - Not serialized; used for code generation and runtime permission checks.

```mermaid
flowchart TD
Start(["Evaluate(callerId, type, resource)"]) --> CheckNet{"NetworkAccess?"}
CheckNet --> |Yes| NetEval["EvaluateNetwork(resource)"]
CheckNet --> |No| CheckCmd{"CommandLine?"}
CheckCmd --> |Yes| CmdEval["EvaluateCommandLine(callerId, resource)"]
CheckCmd --> |No| CheckFile{"FileAccess?"}
CheckFile --> |Yes| FileEval["EvaluateFileAccess(callerId, resource)"]
CheckFile --> |No| Default["Switch on type -> Allowed/AskUser"]
NetEval --> NetResult["Allowed/Denied/AskUser"]
CmdEval --> CmdResult["Allowed/Denied/AskUser"]
FileEval --> FileResult["Allowed/Denied/AskUser"]
NetResult --> End(["Return"])
CmdResult --> End
FileResult --> End
Default --> End
```

**Diagram sources**
- [PermissionViewModel.cs:102-129](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L102-L129)
- [PermissionViewModel.cs:133-177](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L133-L177)
- [PermissionViewModel.cs:473-542](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L473-L542)
- [PermissionViewModel.cs:652-692](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L652-L692)

**Section sources**
- [PermissionViewModel.cs:19-838](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19-L838)

### LogViewModel
- Purpose: Paginated logs with level and date filters.
- Data structures:
  - Logs: list of LogItem with timestamps, levels, categories, messages, and optional details/exception.
  - LevelFilter, StartDate, EndDate, Page, TotalPages.
- Business logic integration:
  - Filtering and pagination handled by the view or controller.
- Validation:
  - No validation in the model; filtering parameters are passed to the backend.
- Serialization:
  - Suitable for JSON; supports client-side filtering and pagination.

**Section sources**
- [LogViewModel.cs:16-34](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L34)

### KnowledgeViewModel
- Purpose: Browse knowledge base items with search and categorization.
- Data structures:
  - KnowledgeBase: list of KnowledgeItem with identifiers, titles, content, category, tags, and timestamps.
  - SearchQuery for filtering.
- Business logic integration:
  - Used by KnowledgeView to render searchable knowledge entries.
- Validation:
  - No validation in the model; search handled by the view or controller.
- Serialization:
  - Simple DTO suitable for JSON.

**Section sources**
- [KnowledgeViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16-L31)

### ProjectViewModel
- Purpose: Manage projects with status and timestamps.
- Data structures:
  - Projects: list of ProjectItem with identifiers, names, descriptions, creation/update timestamps, and status.
- Business logic integration:
  - Used by ProjectView to render project lists.
- Validation:
  - No validation in the model; status and dates are informational.
- Serialization:
  - Simple DTO suitable for JSON.

**Section sources**
- [ProjectViewModel.cs:16-29](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16-L29)

### ExecutorViewModel
- Purpose: Placeholder for executor-related UI state.
- Data structures:
  - Minimal; intended to be extended by specific executor features.
- Business logic integration:
  - Extensible for execution results and logs.
- Serialization:
  - Empty model; future executor models will define serialization contracts.

**Section sources**
- [ExecutorViewModel.cs:16-18](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L18)

### CodeBrowserViewModel
- Purpose: Browse file system with selection and content preview.
- Data structures:
  - CurrentPath, Items (FileSystemItem), SelectedFileContent.
- FileSystemItem:
  - Name, Path, IsDirectory, Size, ModifiedAt.
- Business logic integration:
  - Used by CodeBrowserView to navigate and preview files.
- Validation:
  - No validation in the model; navigation handled by the view or controller.
- Serialization:
  - Suitable for JSON; supports directory tree and file content retrieval.

**Section sources**
- [CodeBrowserViewModel.cs:16-30](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L30)

## Dependency Analysis
- ViewModelBase is a shared dependency for all feature view models.
- Feature view models depend on:
  - Domain models (e.g., BeingItem, TaskItem, TimerItemModel).
  - Localization for labels and comments.
  - Configuration for language and skin selection.
- Controllers orchestrate mapping from services to view models.

```mermaid
graph LR
VMBase["ViewModelBase"]
About["AboutViewModel"]
Being["BeingViewModel"]
Chat["ChatViewModel"]
Config["ConfigViewModel"]
Dash["DashboardViewModel"]
Mem["MemoryViewModel"]
Task["TaskViewModel"]
Timer["TimerViewModel"]
Perm["PermissionViewModel"]
Log["LogViewModel"]
Knowl["KnowledgeViewModel"]
Proj["ProjectViewModel"]
Exec["ExecutorViewModel"]
Code["CodeBrowserViewModel"]
VMBase --> About
VMBase --> Being
VMBase --> Chat
VMBase --> Config
VMBase --> Dash
VMBase --> Mem
VMBase --> Task
VMBase --> Timer
VMBase --> Perm
VMBase --> Log
VMBase --> Knowl
VMBase --> Proj
VMBase --> Exec
VMBase --> Code
```

**Diagram sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [AboutViewModel.cs:23](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23)
- [BeingViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16)
- [ChatViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16)
- [ConfigViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16)
- [DashboardViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16)
- [MemoryViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16)
- [TaskViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16)
- [TimerViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16)
- [PermissionViewModel.cs:19](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19)
- [LogViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16)
- [KnowledgeViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16)
- [ProjectViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16)
- [ExecutorViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16)
- [CodeBrowserViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16)

**Section sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [AboutViewModel.cs:23](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23)
- [BeingViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/BeingViewModel.cs#L16)
- [ChatViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16)
- [ConfigViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16)
- [DashboardViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16)
- [MemoryViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16)
- [TaskViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16)
- [TimerViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16)
- [PermissionViewModel.cs:19](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L19)
- [LogViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16)
- [KnowledgeViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/KnowledgeViewModel.cs#L16)
- [ProjectViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ProjectViewModel.cs#L16)
- [ExecutorViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16)
- [CodeBrowserViewModel.cs:16](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16)

## Performance Considerations
- Large datasets:
  - Use pagination (e.g., MemoryViewModel.PageSize, CurrentPage) to limit payload sizes.
  - Apply server-side filtering (e.g., MemoryViewModel filters, TaskViewModel.Filter) to reduce client work.
- Real-time updates:
  - Consider server-sent events or WebSocket streams to push incremental updates to ChatViewModel.Messages and MemoryViewModel.Memories.
- Serialization:
  - Keep view models flat and avoid deep object graphs to minimize JSON size.
  - Prefer primitive types and enumerations for flags and statuses.
- Memory management:
  - Dispose of large buffers and images after rendering.
  - Avoid retaining references to previous view models in single-page applications.
- Asynchronous operations:
  - Use async/await in controllers and services; avoid blocking the UI thread.
- Caching:
  - Cache frequently accessed metadata (e.g., ToolDisplayNames) on the server to reduce client-server round trips.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Data binding issues:
  - Verify property names match view bindings; ensure properties are public setters.
  - Confirm localization keys exist for computed properties (e.g., AboutViewModel.Author).
- Validation errors:
  - Validate input at the controller boundary; expose validation messages via view model properties or a dedicated error bag.
- Serialization problems:
  - Ensure enums and nullable types are serializable; avoid cyclic references.
- Real-time synchronization:
  - Implement incremental updates and optimistic UI; reconcile on conflict.
- Debugging techniques:
  - Log serialized payloads on the server; inspect browser network tab for malformed JSON.
  - Add temporary properties to view models for quick inspection during development.

[No sources needed since this section doesn't analyze specific files]

## Conclusion
The view model architecture provides a clean separation between domain data and UI concerns. ViewModelBase centralizes shared UI metadata and localization, while feature view models encapsulate domain-specific data and presentation logic. By leveraging pagination, server-side filtering, and efficient serialization, the system remains responsive even with large datasets. Robust asynchronous patterns and real-time update strategies further enhance user experience.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Creating a custom view model:
  - Derive from ViewModelBase and add strongly typed properties for your domain.
  - Example pattern: [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28), [AboutViewModel.cs:23](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23)

- Implementing complex data transformations:
  - Convert domain entities to view models in controllers; compute derived properties (e.g., AboutViewModel.Author).
  - Example pattern: [AboutViewModel.cs:26](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L26)

- Handling asynchronous operations:
  - Use async/await in controllers and services; keep view models immutable after construction.
  - Reference: [PermissionViewModel.cs:102-129](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L102-L129)

- Maintaining data consistency across the UI layer:
  - Use server-sent events or polling to synchronize ChatViewModel.Messages and MemoryViewModel.Memories.
  - Reference: [ChatViewModel.cs:16-30](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L30), [MemoryViewModel.cs:16-103](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L103)

- Data validation:
  - Validate at the controller boundary; surface errors to the view via model state or a dedicated error property.
  - Reference: [PermissionViewModel.cs:133-177](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L133-L177)

- Serialization/deserialization:
  - Keep view models simple and serializable; avoid complex converters.
  - Reference: [ConfigViewModel.cs:16-64](file://src/SiliconLife.Default/Web/Models/ConfigViewModel.cs#L16-L64)

- Memory management and performance:
  - Paginate, filter, and cache aggressively; avoid retaining large payloads.
  - Reference: [MemoryViewModel.cs:30-40](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L30-L40)