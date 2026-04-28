# Code Development Views

<cite>
**Referenced Files in This Document**
- [CodeBrowserView.cs](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs)
- [CodeEditorView.cs](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs)
- [MarkdownEditorView.cs](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs)
- [CodeBrowserViewModel.cs](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs)
- [CodeEditorCacheModel.cs](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [WebCodeBrowser.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [CodeHoverController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs)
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
This document explains the integrated development environment functionality centered around three views:
- CodeBrowserView: file and type browsing for navigating the codebase.
- CodeEditorView: Monaco Editor-based code editing with live hover tooltips and backend caching.
- MarkdownEditorView: authoring experience for documentation with edit/preview/split modes and syntax highlighting.

It covers navigation flows, syntax highlighting, file management, editor customization, and integration with the project system and development tools. Practical examples illustrate typical workflows and best practices for optimizing development tasks.

## Project Structure
The development views are part of the web frontend stack:
- Views: server-rendered HTML widgets and client-side scripts for editors.
- Controllers: server endpoints backing the views (browser, hover, and caching).
- Models: view models and editor cache storage.
- Infrastructure: a lightweight HTML builder and shared view base.

```mermaid
graph TB
subgraph "Views"
CBV["CodeBrowserView.cs"]
CEV["CodeEditorView.cs"]
MEV["MarkdownEditorView.cs"]
end
subgraph "Controllers"
CBC["CodeBrowserController.cs"]
CHC["CodeHoverController.cs"]
end
subgraph "Models"
CBVM["CodeBrowserViewModel.cs"]
CECM["CodeEditorCacheModel.cs"]
end
subgraph "Infrastructure"
VB["ViewBase.cs"]
H["H.cs"]
WCB["WebCodeBrowser.cs"]
end
CBV --> CBC
CBV --> CBVM
CBV --> VB
CBV --> H
CEV --> CBC
CEV --> CECM
CEV --> VB
CEV --> H
MEV --> VB
MEV --> H
CBC --> WCB
CHC --> CECM
```

**Diagram sources**
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorView.cs:16-536](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L16-L536)
- [MarkdownEditorView.cs:16-568](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L16-L568)
- [CodeBrowserController.cs:17-80](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L17-L80)
- [CodeHoverController.cs:255-290](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L255-L290)
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [WebCodeBrowser.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

**Section sources**
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorView.cs:16-536](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L16-L536)
- [MarkdownEditorView.cs:16-568](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L16-L568)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)

## Core Components
- CodeBrowserView: renders a two-panel layout with a types list and a detail area. It initializes client-side scripts to fetch types and show type details via JSON endpoints.
- CodeEditorView: renders a Monaco Editor widget with toolbar, language mapping, theme support, minimap, line numbers, word wrap, and a save endpoint hook. It registers the editor in a backend cache and provides hover tooltips by querying a hover endpoint.
- MarkdownEditorView: renders a CodeMirror-powered editor with edit/preview/split modes, toolbar buttons, and optional save endpoint. It loads Markdown parsing and syntax highlighting libraries dynamically.

Key capabilities:
- Code browsing: lists and drills into types and members.
- Code editing: Monaco-based with hover tooltips powered by Roslyn-like analysis.
- Markdown authoring: live preview with syntax highlighting for fenced code blocks.

**Section sources**
- [CodeBrowserView.cs:18-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L122)
- [CodeEditorView.cs:28-536](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L28-L536)
- [MarkdownEditorView.cs:23-568](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L23-L568)

## Architecture Overview
The views integrate with controllers and models to deliver a cohesive IDE-like experience.

```mermaid
sequenceDiagram
participant U as "User"
participant V as "CodeBrowserView"
participant C as "CodeBrowserController"
participant WB as "WebCodeBrowser"
participant M as "CodeBrowserViewModel"
U->>V : Open Code Browser
V->>C : GET /code
C->>M : Build ViewModel
C->>V : Render HTML
U->>V : Click a type
V->>C : GET /api/code/types
C->>WB : GetAllTypes()
WB-->>C : Types[]
C-->>V : JSON Types
V->>C : GET /api/code/detail?name=...
C->>WB : GetType(name)
WB-->>C : TypeDetail
C-->>V : JSON Detail
V-->>U : Update detail panel
```

**Diagram sources**
- [CodeBrowserView.cs:18-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L122)
- [CodeBrowserController.cs:29-78](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L78)
- [WebCodeBrowser.cs:196-273](file://src/SiliconLife.Default/Web/WebSecurity.cs#L196-L273)
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)

## Detailed Component Analysis

### CodeBrowserView
Responsibilities:
- Render a page shell with sidebar and header.
- Provide a types list and a detail panel.
- Initialize client-side scripts to populate types and show details.

Client-side behavior:
- Loads types from a JSON endpoint.
- Renders type items and attaches click handlers to show details.
- Fetches type detail via another endpoint and updates the detail panel.

```mermaid
flowchart TD
Start(["Load Types"]) --> FetchTypes["GET /api/code/types"]
FetchTypes --> ParseTypes["Parse JSON Types"]
ParseTypes --> RenderList["Render Types List"]
RenderList --> ClickType{"User clicks type?"}
ClickType --> |Yes| FetchDetail["GET /api/code/detail?name=FullName"]
FetchDetail --> ParseDetail["Parse JSON Detail"]
ParseDetail --> UpdatePanel["Update Detail Panel"]
ClickType --> |No| Wait["Wait for interaction"]
```

**Diagram sources**
- [CodeBrowserView.cs:92-120](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L92-L120)
- [CodeBrowserController.cs:55-78](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L55-L78)

**Section sources**
- [CodeBrowserView.cs:18-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L122)
- [CodeBrowserController.cs:29-78](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L78)

### CodeEditorView
Responsibilities:
- Render a Monaco Editor widget with toolbar and hidden inputs for code and dirty state.
- Provide styles and scripts for initialization, hover tooltips, and saving.

Initialization and features:
- Dynamically loads Monaco if not present.
- Creates a language-mapped editor model and registers it with the backend cache.
- Debounced updates to the backend cache on content change.
- Hover provider queries a hover endpoint and falls back to updating code when needed.
- Optional save endpoint for persisting content server-side.

```mermaid
sequenceDiagram
participant U as "User"
participant W as "Widget"
participant M as "Monaco Editor"
participant C as "CodeHoverController"
participant E as "CodeEditorCacheModel"
U->>W : Initialize Editor
W->>M : createModel + createEditor
W->>E : POST /api/code/register (language)
E-->>W : {editorGuid}
W->>E : POST /api/code/update (code)
U->>M : Edit code
M->>W : onDidChangeModelContent
W->>W : Debounce timer (1s)
W->>E : POST /api/code/update (code)
U->>M : Hover over symbol
M->>C : POST /api/code/hover (editorGuid, word, pos)
C-->>M : HTML tooltip
M-->>U : Show tooltip
```

**Diagram sources**
- [CodeEditorView.cs:185-510](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L185-L510)
- [CodeHoverController.cs:255-290](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L255-L290)
- [CodeEditorCacheModel.cs:35-70](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L35-L70)

**Section sources**
- [CodeEditorView.cs:28-536](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L28-L536)
- [CodeHoverController.cs:255-290](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L255-L290)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)

### MarkdownEditorView
Responsibilities:
- Render a CodeMirror-based editor with edit/preview/split modes.
- Provide toolbar buttons to switch modes and save content.
- Dynamically load CodeMirror, Markdown parser, and syntax highlighter.

Modes and behavior:
- Edit: raw Markdown input.
- Preview: rendered HTML with syntax-highlighted code blocks.
- Split: side-by-side edit and preview panes.
- Saves content to a configured endpoint when provided.

```mermaid
flowchart TD
Init(["Initialize Markdown Editor"]) --> LoadLibs{"Libraries loaded?"}
LoadLibs --> |No| LoadCM["Load CodeMirror + Markdown mode"]
LoadLibs --> |Yes| CreateEditor["Create CodeMirror editor"]
LoadCM --> LoadMarked["Load Marked + Highlight.js"]
LoadMarked --> CreateEditor
CreateEditor --> Change["on change -> getValue()"]
Change --> UpdateDirty["Set dirty flag"]
Change --> Save["Optional: POST save endpoint"]
ModeBtn{"Mode changed?"} --> Edit["Edit mode"]
ModeBtn --> Preview["Preview mode"]
ModeBtn --> Split["Split mode"]
Preview --> Render["Parse Markdown + HLJS"]
Split --> Render
```

**Diagram sources**
- [MarkdownEditorView.cs:302-556](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L302-L556)

**Section sources**
- [MarkdownEditorView.cs:23-568](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L23-L568)

### Supporting Infrastructure
- ViewBase: Provides shared rendering helpers for page shells, header, sidebar, and common CSS/JS injection.
- H: Lightweight HTML builder for constructing DOM nodes and attributes safely.

**Section sources**
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [H.cs:28-281](file://src/SiliconLife.Default/Web/H.cs#L28-L281)

## Dependency Analysis
- CodeBrowserView depends on CodeBrowserController for data and ViewBase for page rendering.
- CodeEditorView depends on CodeHoverController for hover tooltips and CodeEditorCacheModel for backend caching.
- MarkdownEditorView depends on external libraries (CodeMirror, Marked, Highlight.js) and optionally a save endpoint.
- WebCodeBrowser provides metadata for the browser view.

```mermaid
graph LR
CBV["CodeBrowserView"] --> CBC["CodeBrowserController"]
CBV --> VB["ViewBase"]
CBV --> H["H"]
CEV["CodeEditorView"] --> CHC["CodeHoverController"]
CEV --> CECM["CodeEditorCacheModel"]
CEV --> VB
CEV --> H
MEV["MarkdownEditorView"] --> VB
MEV --> H
CBC --> WCB["WebCodeBrowser"]
```

**Diagram sources**
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorView.cs:16-536](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L16-L536)
- [MarkdownEditorView.cs:16-568](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L16-L568)
- [CodeBrowserController.cs:17-80](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L17-L80)
- [CodeHoverController.cs:255-290](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L255-L290)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [WebCodeBrowser.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)

**Section sources**
- [CodeBrowserController.cs:17-80](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L17-L80)
- [CodeHoverController.cs:255-290](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L255-L290)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [WebCodeBrowser.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

## Performance Considerations
- Debounced updates: CodeEditorView defers backend updates to reduce network traffic during rapid edits.
- Backend cache: CodeEditorCacheModel maintains per-instance code and language with LRU-style cleanup to cap memory usage.
- Lazy library loading: MarkdownEditorView and CodeEditorView load external libraries only when needed, reducing initial payload.
- Minimap and hover delay: Monaco settings balance responsiveness with resource usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Hover tooltips not appearing:
  - Ensure the editor is registered and the editorGuid is populated before hover requests.
  - Verify the hover endpoint returns HTML; if a 404 is returned, the system retries after updating code.
- Save failures:
  - For CodeEditorView and MarkdownEditorView, inspect the save endpoint response and console logs for HTTP errors or structured error messages.
- Editor not initializing:
  - Confirm Monaco loader script is present or allow dynamic loading.
  - For MarkdownEditorView, ensure CodeMirror, Marked, and Highlight.js are loaded in sequence.

**Section sources**
- [CodeEditorView.cs:416-510](file://src/SiliconLife.Default/Web/Views/CodeEditorView.cs#L416-L510)
- [MarkdownEditorView.cs:502-556](file://src/SiliconLife.Default/Web/Views/MarkdownEditorView.cs#L502-L556)

## Conclusion
The code development views provide a cohesive IDE-like experience:
- CodeBrowserView enables quick navigation across types and members.
- CodeEditorView delivers a powerful editing surface with hover tooltips and backend-backed caching.
- MarkdownEditorView supports efficient documentation authoring with live preview and syntax highlighting.

By leveraging the provided APIs, controllers, and models, teams can customize editors, integrate with project systems, and optimize workflows for both code and documentation tasks.