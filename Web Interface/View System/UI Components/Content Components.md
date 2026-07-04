# Content Components

<cite>
**Referenced Files in This Document**
- [MarkdownEditorComponent.cs](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs)
- [RichTextComponent.cs](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs)
- [ChatMessageComponent.cs](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs)
- [LoadingComponent.cs](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [ChatHistoryDetailView.cs](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs)
- [WorkNoteView.cs](file://src/SiliconLife.App/Web/Views/WorkNoteView.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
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
This document explains the content display and editing components used across the web UI: MarkdownEditorComponent, RichTextComponent, ChatMessageComponent, and LoadingComponent. It covers rich text editing capabilities, markdown processing, chat interface patterns, loading state management, content sanitization, formatting options, real-time collaboration via streaming, and performance optimization for large content. Practical examples show how to implement text editors, create chat interfaces, handle streaming content, and manage loading states consistently.

## Project Structure
The components are implemented as server-side HTML builder classes that render DOM elements and optional client-side scripts. Markdown rendering is performed on the client using a lightweight library, while code editing integrates with an external editor library. Real-time updates use Server-Sent Events (SSE).

```mermaid
graph TB
subgraph "Web Components"
MEC["MarkdownEditorComponent"]
RTC["RichTextComponent"]
CMC["ChatMessageComponent"]
LC["LoadingComponent"]
end
subgraph "Views"
CV["ChatView"]
CHD["ChatHistoryDetailView"]
WNV["WorkNoteView"]
end
subgraph "Runtime"
SSE["SSEHandler"]
HAPI["H (HTML Builder)"]
end
MEC --> HAPI
RTC --> HAPI
CMC --> HAPI
LC --> HAPI
CV --> CMC
CHD --> CMC
WNV --> CMC
CV --> SSE
CHD --> SSE
```

**Diagram sources**
- [MarkdownEditorComponent.cs:74-121](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L74-L121)
- [RichTextComponent.cs:52-94](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs#L52-L94)
- [ChatMessageComponent.cs:162-279](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L162-L279)
- [LoadingComponent.cs:52-68](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs#L52-L68)
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatHistoryDetailView.cs:33-68](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L33-L68)
- [WorkNoteView.cs:243-258](file://src/SiliconLife.App/Web/Views/WorkNoteView.cs#L243-L258)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [H.cs:18-28](file://src/SiliconLife.App/Web/H.cs#L18-L28)

**Section sources**
- [MarkdownEditorComponent.cs:74-121](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L74-L121)
- [RichTextComponent.cs:52-94](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs#L52-L94)
- [ChatMessageComponent.cs:162-279](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L162-L279)
- [LoadingComponent.cs:52-68](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs#L52-L68)
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatHistoryDetailView.cs:33-68](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L33-L68)
- [WorkNoteView.cs:243-258](file://src/SiliconLife.App/Web/Views/WorkNoteView.cs#L243-L258)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [H.cs:18-28](file://src/SiliconLife.App/Web/H.cs#L18-L28)

## Core Components
- MarkdownEditorComponent: A full-featured markdown editor with CodeMirror integration, live preview, mode switching (edit/preview/split), and save-to-endpoint support. It dynamically loads required libraries if not present and applies syntax highlighting in previews.
- RichTextComponent: A minimal rich-text placeholder with a toolbar and a contenteditable area, ready for future editor integration.
- ChatMessageComponent: Renders user or AI messages, including thinking sections, tool call summaries, token usage stats, and time stamps. AI message bodies are marked for client-side markdown rendering.
- LoadingComponent: A reusable spinner with optional text and CSS animations, controlled by an active flag.

Key responsibilities:
- Rendering: All components build HTML via the H API.
- Client behavior: MarkdownEditorComponent injects scripts for CodeMirror, marked, and highlight.js; views include functions to lazily render markdown blocks.
- Streaming: Chat views integrate with SSE for real-time updates.

**Section sources**
- [MarkdownEditorComponent.cs:74-121](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L74-L121)
- [RichTextComponent.cs:52-94](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs#L52-L94)
- [ChatMessageComponent.cs:162-279](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L162-L279)
- [LoadingComponent.cs:52-68](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs#L52-L68)

## Architecture Overview
The system composes server-rendered HTML with targeted client-side enhancements:
- Markdown rendering is deferred until marked is available, then applied only once per element using dataset flags.
- The editor component initializes CodeMirror and preview logic when dependencies load.
- Chat UI uses SSE to push incremental updates and history.

```mermaid
sequenceDiagram
participant View as "ChatView"
participant Comp as "ChatMessageComponent"
participant Browser as "Browser"
participant SSE as "SSEHandler"
View->>Comp : Build message nodes (markdown-body[data-md-raw])
Comp-->>Browser : Rendered HTML
Browser->>Browser : Load marked (if needed)
Browser->>Browser : renderMarkdownBody(root)
Browser->>Browser : Parse .markdown-body with marked
SSE-->>Browser : event stream (heartbeat, data)
Browser->>View : Update UI on events
```

**Diagram sources**
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatMessageComponent.cs:222-225](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L222-L225)
- [ChatView.cs:1184-1218](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1184-L1218)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### MarkdownEditorComponent
Responsibilities:
- Provides edit/preview/split modes with a toolbar.
- Initializes CodeMirror from a textarea, tracks dirty state, and syncs values.
- Renders markdown preview using marked and highlights code blocks with highlight.js.
- Supports saving content to a configurable endpoint via POST JSON.
- Dynamically loads CodeMirror, marked, and highlight.js if not already present.

Key behaviors:
- Editor initialization and change handling update a hidden dirty flag and persist value back to the textarea.
- Mode switching toggles visibility of panes and refreshes preview when needed.
- Save flow sends JSON { markdown } to the configured endpoint and clears dirty flag on success.

```mermaid
flowchart TD
Start(["Init"]) --> CheckCM["Is CodeMirror loaded?"]
CheckCM --> |No| LoadCM["Load CodeMirror CSS + JS"]
LoadCM --> LoadMDMode["Load Markdown mode"]
LoadMDMode --> LoadMarked["Load marked"]
LoadMarked --> LoadHLJS["Load highlight.js"]
LoadHLJS --> InitEditor["Initialize CodeMirror"]
CheckCM --> |Yes| CheckMarked["Is marked loaded?"]
CheckMarked --> |No| LoadMarked
CheckMarked --> |Yes| InitEditor
InitEditor --> OnChange["On change -> set dirty, save, sync"]
OnChange --> ModeSwitch{"Mode changed?"}
ModeSwitch --> |Preview/Split| RenderPreview["Render markdown preview"]
ModeSwitch --> |Edit| End(["Idle"])
RenderPreview --> End
```

**Diagram sources**
- [MarkdownEditorComponent.cs:358-405](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L358-L405)
- [MarkdownEditorComponent.cs:450-489](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L450-L489)
- [MarkdownEditorComponent.cs:491-549](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L491-L549)
- [MarkdownEditorComponent.cs:556-609](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L556-L609)

Implementation notes:
- IDs are sanitized to ensure valid JavaScript identifiers.
- Preview pane renders markdown into innerHTML only when marked is available; otherwise falls back to plain text.
- Syntax highlighting is applied to pre/code blocks after markdown parsing.

Usage example path:
- [MarkdownEditorComponent.cs:74-121](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L74-L121)

**Section sources**
- [MarkdownEditorComponent.cs:74-121](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L74-L121)
- [MarkdownEditorComponent.cs:358-405](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L358-L405)
- [MarkdownEditorComponent.cs:450-489](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L450-L489)
- [MarkdownEditorComponent.cs:491-549](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L491-L549)
- [MarkdownEditorComponent.cs:556-609](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L556-L609)

### RichTextComponent
Responsibilities:
- Renders a simple rich-text editor shell with a toolbar and a contenteditable area.
- Supports placeholder text and read-only mode.
- Designed as a placeholder for integrating a full rich-text editor later.

Behavior:
- Toolbar buttons carry data-command attributes for future command dispatching.
- Content area can be initialized with pre-rendered HTML.

Usage example path:
- [RichTextComponent.cs:52-94](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs#L52-L94)

**Section sources**
- [RichTextComponent.cs:52-94](file://src/SiliconLife.App/Web/Component/RichTextComponent.cs#L52-L94)

### ChatMessageComponent
Responsibilities:
- Renders user and AI messages with avatars, names, timestamps, and optional thinking/tool-call/token sections.
- Marks AI message bodies for client-side markdown rendering using a data attribute.

Rendering details:
- User messages: bubble layout with avatar and time.
- AI messages: collapsible thinking section, main body (markdown), collapsible tool calls list, token stats, and time.

Client-side markdown:
- Views provide a function to find all elements with class markdown-body and data-md-raw, parse them with marked, and mark them as rendered to avoid reprocessing.

```mermaid
classDiagram
class ChatMessageComponent {
-bool _isUser
-string _text
-string? _thinking
-string? _senderName
-string? _time
-ToolCallInfo[]? _toolCalls
-int? _promptTokens
-int? _completionTokens
-int? _totalTokens
+Render() H
-RenderUserMessage() H
-RenderBeingMessage() H
}
class ToolCallInfo {
+string Name
+string? Target
+bool Success
}
ChatMessageComponent --> ToolCallInfo : "uses"
```

**Diagram sources**
- [ChatMessageComponent.cs:19-24](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L19-L24)
- [ChatMessageComponent.cs:29-161](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L29-L161)
- [ChatMessageComponent.cs:162-279](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L162-L279)

Usage example path:
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatMessageComponent.cs:222-225](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L222-L225)

**Section sources**
- [ChatMessageComponent.cs:19-24](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L19-L24)
- [ChatMessageComponent.cs:29-161](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L29-L161)
- [ChatMessageComponent.cs:162-279](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L162-L279)
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)

### LoadingComponent
Responsibilities:
- Displays a spinner and optional text.
- Controlled by Active flag; CSS toggles visibility and animation.

Usage example path:
- [LoadingComponent.cs:52-68](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs#L52-L68)
- [ChatHistoryDetailView.cs:62-68](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L62-L68)

**Section sources**
- [LoadingComponent.cs:52-68](file://src/SiliconLife.App/Web/Component/LoadingComponent.cs#L52-L68)
- [ChatHistoryDetailView.cs:62-68](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L62-L68)

## Dependency Analysis
- MarkdownEditorComponent depends on:
  - External libraries: CodeMirror, marked, highlight.js (loaded dynamically if missing).
  - H API for building HTML structure and styles.
- ChatMessageComponent depends on:
  - H API for building message layouts.
  - Client-side markdown rendering invoked by views.
- Views depend on:
  - ChatMessageComponent for message rendering.
  - SSEHandler for real-time updates.
  - Client-side functions to lazily render markdown.

```mermaid
graph LR
MEC["MarkdownEditorComponent"] --> CM["CodeMirror"]
MEC --> MK["marked"]
MEC --> HLJS["highlight.js"]
MEC --> HAPI["H API"]
CMC["ChatMessageComponent"] --> HAPI
CMC --> MK
CV["ChatView"] --> CMC
CV --> SSE["SSEHandler"]
CHD["ChatHistoryDetailView"] --> CMC
CHD --> MK
WNV["WorkNoteView"] --> MK
```

**Diagram sources**
- [MarkdownEditorComponent.cs:556-609](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L556-L609)
- [ChatMessageComponent.cs:222-225](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L222-L225)
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatHistoryDetailView.cs:766-787](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L766-L787)
- [WorkNoteView.cs:243-258](file://src/SiliconLife.App/Web/Views/WorkNoteView.cs#L243-L258)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [MarkdownEditorComponent.cs:556-609](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L556-L609)
- [ChatMessageComponent.cs:222-225](file://src/SiliconLife.App/Web/Component/ChatMessageComponent.cs#L222-L225)
- [ChatView.cs:179-200](file://src/SiliconLife.App/Web/Views/ChatView.cs#L179-L200)
- [ChatHistoryDetailView.cs:766-787](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L766-L787)
- [WorkNoteView.cs:243-258](file://src/SiliconLife.App/Web/Views/WorkNoteView.cs#L243-L258)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Performance Considerations
- Lazy markdown rendering:
  - Elements are processed only once using a dataset flag to prevent repeated parsing.
  - Markdown is parsed only when marked is available; otherwise, plain text is shown.
- Efficient DOM updates:
  - Use targeted selectors to find only relevant elements before rendering.
- Large content strategies:
  - Defer heavy operations until dependencies load.
  - Avoid re-parsing by marking elements as rendered.
  - Consider virtualization for very long histories (conceptual guidance).
- Editor performance:
  - CodeMirror settings like line wrapping and tab size are tuned for readability.
  - Preview rendering runs on demand when switching to preview/split modes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Markdown not rendering:
  - Ensure marked is loaded; views include logic to load it if missing.
  - Verify elements have the expected class and data attribute for lazy rendering.
- Editor not initializing:
  - Confirm CodeMirror is loaded; the component auto-loads it if absent.
  - Check that the sanitized editor ID matches between HTML and script functions.
- Save failures:
  - Inspect network requests to the configured save endpoint.
  - Review error responses and alert messages for details.
- SSE connectivity:
  - Verify heartbeat events are received and connections are maintained.
  - Handle disconnects and reconnections gracefully in client code.

**Section sources**
- [ChatView.cs:1184-1218](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1184-L1218)
- [ChatHistoryDetailView.cs:766-787](file://src/SiliconLife.App/Web/Views/ChatHistoryDetailView.cs#L766-L787)
- [MarkdownEditorComponent.cs:556-609](file://src/SiliconLife.App/Web/Component/MarkdownEditorComponent.cs#L556-L609)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Conclusion
These components provide a cohesive foundation for content editing and display:
- MarkdownEditorComponent offers robust editing and preview with dynamic dependency loading.
- RichTextComponent serves as a flexible placeholder for future rich-text integrations.
- ChatMessageComponent standardizes chat message presentation and supports thinking, tool calls, and token stats.
- LoadingComponent centralizes loading state visuals.
Combined with client-side markdown rendering and SSE-based streaming, they enable responsive, secure, and performant content experiences.

[No sources needed since this section summarizes without analyzing specific files]