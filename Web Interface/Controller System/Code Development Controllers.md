# Code Development Controllers

<cite>
**Referenced Files in This Document**
- [CodeBrowserController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs)
- [CodeHoverController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs)
- [CodeBrowserViewModel.cs](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs)
- [CodeBrowserView.cs](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs)
- [CodeEditorCacheModel.cs](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs)
- [IdentifierExtractor.cs](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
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
This document explains the code development controllers that power the integrated development environment (IDE) functionality in the web application. It focuses on:
- CodeBrowserController for file system navigation, code browsing, and project exploration
- CodeHoverController for contextual code information, hover tooltips, and development assistance
- Supporting view models, editor caching, and Roslyn-based identifier extraction
- Workflow patterns for code navigation, syntax-aware hover tips, and dynamic compilation coordination
- Security considerations for code access, file system permissions, and environment isolation

## Project Structure
The IDE-related functionality spans controllers, models, views, and shared tools:
- Controllers: CodeBrowserController and CodeHoverController
- Models: CodeBrowserViewModel, CodeEditorCacheModel
- Views: CodeBrowserView
- Tools: IdentifierExtractor (Roslyn-based)
- Base infrastructure: Controller base class and WebCodeBrowser registry

```mermaid
graph TB
subgraph "Web Layer"
CB["CodeBrowserController"]
CH["CodeHoverController"]
VM["CodeBrowserViewModel"]
V["CodeBrowserView"]
CEM["CodeEditorCacheModel"]
end
subgraph "Shared Tools"
IE["IdentifierExtractor"]
CTRL["Controller base"]
WCB["WebCodeBrowser registry"]
end
CB --> WCB
CH --> CEM
CH --> IE
V --> VM
CB --> V
CH --> CTRL
CB --> CTRL
```

**Diagram sources**
- [CodeBrowserController.cs:16-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L16-L79)
- [CodeHoverController.cs:24-318](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L24-L318)
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [IdentifierExtractor.cs:24-313](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L24-L313)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

**Section sources**
- [CodeBrowserController.cs:16-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L16-L79)
- [CodeHoverController.cs:24-318](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L24-L318)
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [IdentifierExtractor.cs:24-313](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L24-L313)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

## Core Components
- CodeBrowserController: Renders the code browser page and exposes APIs to list and inspect types in the code registry.
- CodeHoverController: Provides hover tooltips for identifiers, supports editor registration, updates, and unregistration, and integrates Roslyn-based analysis.
- CodeBrowserViewModel and CodeBrowserView: Bind UI layout and client-side scripts to render the type list and details.
- CodeEditorCacheModel: Manages per-editor code snapshots and metadata with expiration/cleanup.
- IdentifierExtractor: Parses C# code with Roslyn to extract full identifiers and classify word types.
- Controller base: Standardized response helpers for HTML, JSON, and redirects.
- WebCodeBrowser: Registry of types annotated with WebCode attributes, exposing introspection data.

**Section sources**
- [CodeBrowserController.cs:16-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L16-L79)
- [CodeHoverController.cs:24-318](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L24-L318)
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)
- [IdentifierExtractor.cs:24-313](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L24-L313)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

## Architecture Overview
The controllers act as thin orchestration layers:
- CodeBrowserController delegates to WebCodeBrowser for type introspection and renders a static HTML page via CodeBrowserView.
- CodeHoverController manages editor sessions via CodeEditorCacheModel, optionally enriches hover content with Roslyn via IdentifierExtractor, and returns localized HTML tooltips.

```mermaid
sequenceDiagram
participant U as "User Browser"
participant CB as "CodeBrowserController"
participant WCB as "WebCodeBrowser"
participant V as "CodeBrowserView"
participant VM as "CodeBrowserViewModel"
U->>CB : GET /code
CB->>WCB : GetAllTypes()
WCB-->>CB : List<WebCodeTypeInfo>
CB->>VM : Construct ViewModel
CB->>V : Render(ViewModel)
V-->>U : HTML page with JS to fetch types
U->>CB : GET /api/code/types
CB->>WCB : GetAllTypes()
WCB-->>CB : List<WebCodeTypeInfo>
CB-->>U : JSON types
```

**Diagram sources**
- [CodeBrowserController.cs:29-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L79)
- [WebSecurity.cs:196-235](file://src/SiliconLife.Default/Web/WebSecurity.cs#L196-L235)
- [CodeBrowserView.cs:18-24](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L24)
- [CodeBrowserViewModel.cs:16-21](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L21)

```mermaid
sequenceDiagram
participant E as "Editor Client"
participant CH as "CodeHoverController"
participant CEM as "CodeEditorCacheModel"
participant IE as "IdentifierExtractor"
participant L as "Localization"
E->>CH : POST /api/code/register {language}
CH->>CEM : Register(language)
CEM-->>CH : {editorGuid}
CH-->>E : {editorGuid}
E->>CH : POST /api/code/update {editorGuid, code}
CH->>CEM : Update(editorGuid, code)
CEM-->>CH : {success}
CH-->>E : {success}
E->>CH : POST /api/code/hover {editorGuid?, word, lang?, line?, col?}
alt editorGuid present and C# code
CH->>CEM : GetCode(editorGuid)
CH->>IE : ExtractIdentifier(code, line, col)
IE-->>CH : {FullIdentifier, WordType}
else
CH->>L : Resolve tooltip content
end
CH-->>E : HTML tooltip
```

**Diagram sources**
- [CodeHoverController.cs:40-291](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L40-L291)
- [CodeEditorCacheModel.cs:35-90](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L35-L90)
- [IdentifierExtractor.cs:33-82](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L33-L82)

## Detailed Component Analysis

### CodeBrowserController
Responsibilities:
- Route handling for the code browser page and API endpoints (/api/code/types, /api/code/detail)
- Render the HTML page with a skin and active menu
- Delegate type listing and detail retrieval to WebCodeBrowser

Key behaviors:
- Index action constructs a ViewModel and renders the CodeBrowserView
- GetTypes returns serialized type metadata
- GetDetail validates the name parameter and returns type info or error

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path matches?"}
Path --> |"/code" or "/code/index"| Index["Index()"]
Path --> |"/api/code/types"| Types["GetTypes()"]
Path --> |"/api/code/detail"| Detail["GetDetail()"]
Path --> |other| NotFound["404 Not Found"]
Index --> RenderIdx["Render Html via CodeBrowserView"]
Types --> RenderTypes["RenderJson(types)"]
Detail --> ValidateName{"name provided?"}
ValidateName --> |No| ErrName["RenderJson({error})"]
ValidateName --> |Yes| Lookup["WebCodeBrowser.GetType(name)"]
Lookup --> Found{"Found?"}
Found --> |No| ErrNotFound["RenderJson({error})"]
Found --> |Yes| RenderDetail["RenderJson(type)"]
```

**Diagram sources**
- [CodeBrowserController.cs:29-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L79)
- [WebSecurity.cs:196-273](file://src/SiliconLife.Default/Web/WebSecurity.cs#L196-L273)

**Section sources**
- [CodeBrowserController.cs:29-79](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L79)
- [Controller.cs:35-63](file://src/SiliconLife.Default/Web/Controller.cs#L35-L63)

### CodeHoverController
Responsibilities:
- Manage editor lifecycle: register, update, unregister
- Compute hover tooltips: resolve editor content, extract identifiers with Roslyn, localize content, and render HTML

Key behaviors:
- RegisterEditor: Validates POST body and language, registers a new editor session
- UpdateCode: Validates POST body and updates cached code for the given editor
- UnregisterEditor: Removes an editor session
- GetHoverTip: Prefers POST payload, falls back to query parameters; resolves editor-guid to code; uses Roslyn to extract full identifier and type; localizes tooltip content; returns HTML

```mermaid
sequenceDiagram
participant Client as "Client"
participant CH as "CodeHoverController"
participant CEM as "CodeEditorCacheModel"
participant IE as "IdentifierExtractor"
participant LM as "LocalizationManager"
Client->>CH : POST /api/code/hover {EditorGuid?, Word, Language?, Line?, Col?}
alt POST body parsed
CH->>LM : GetLocalization(lang)
else fallback
CH->>LM : GetLocalization(default)
end
alt EditorGuid provided and C# code
CH->>CEM : GetCode(EditorGuid)
CH->>IE : ExtractIdentifier(code, line, col)
IE-->>CH : {FullIdentifier, WordType}
end
CH-->>Client : HTML tooltip
```

**Diagram sources**
- [CodeHoverController.cs:40-291](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L40-L291)
- [CodeEditorCacheModel.cs:63-70](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L63-L70)
- [IdentifierExtractor.cs:33-82](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L33-L82)

**Section sources**
- [CodeHoverController.cs:40-291](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L40-L291)
- [Controller.cs:35-63](file://src/SiliconLife.Default/Web/Controller.cs#L35-L63)

### CodeBrowserViewModel and CodeBrowserView
- CodeBrowserViewModel: Holds current path, items list, and selected file content for rendering
- CodeBrowserView: Renders the page header, type list container, and type detail container; defines styles and JavaScript to fetch types and show details

```mermaid
classDiagram
class CodeBrowserViewModel {
+string CurrentPath
+FileSystemItem[] Items
+string SelectedFileContent
}
class FileSystemItem {
+string Name
+string Path
+bool IsDirectory
+long Size
+DateTime ModifiedAt
}
class CodeBrowserView {
+Render(model) string
-RenderBody(vm) H
-GetStyles() CssBuilder
-GetScripts() JsSyntax
}
CodeBrowserView --> CodeBrowserViewModel : "renders"
CodeBrowserViewModel --> FileSystemItem : "contains"
```

**Diagram sources**
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeBrowserView.cs:16-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L16-L122)

**Section sources**
- [CodeBrowserViewModel.cs:16-31](file://src/SiliconLife.Default/Web/Models/CodeBrowserViewModel.cs#L16-L31)
- [CodeBrowserView.cs:18-122](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L122)

### CodeEditorCacheModel
Responsibilities:
- Maintain a concurrent dictionary of editor sessions keyed by GUID
- Provide methods to register, update, retrieve, and unregister editors
- Enforce cache limits and expiration with periodic cleanup

```mermaid
flowchart TD
Reg["Register(language)"] --> PutReg["Store entry with GUID"]
Upd["Update(guid, code)"] --> Exists{"Entry exists?"}
Exists --> |No| Fail["Return false"]
Exists --> |Yes| PutUpd["Update code and last access"]
GetCode["GetCode(guid)"] --> Hit{"Entry exists?"}
Hit --> |No| Null["Return null"]
Hit --> |Yes| ReturnCode["Return code and refresh timestamp"]
GetLang["GetLanguage(guid)"] --> LangHit{"Entry exists?"}
LangHit --> |No| NullLang["Return null"]
LangHit --> |Yes| ReturnLang["Return language"]
Unreg["Unregister(guid)"] --> TryRem["Try remove entry"]
Clean["Cleanup()"] --> Lock["Acquire lock"]
Lock --> Expired["Remove expired entries (>30 min)"]
Expired --> Size["Trim to max size (100)"]
Size --> Done["Release lock"]
```

**Diagram sources**
- [CodeEditorCacheModel.cs:35-131](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L35-L131)

**Section sources**
- [CodeEditorCacheModel.cs:21-133](file://src/SiliconLife.Default/Web/Models/CodeEditorCacheModel.cs#L21-L133)

### IdentifierExtractor (Roslyn-based)
Responsibilities:
- Parse C# code into a syntax tree
- Determine whether a position is inside a comment or identifier
- Extract the full identifier chain (e.g., System.Net.IPAddress)
- Classify word types (class, method, property, namespace, keyword, etc.)

```mermaid
flowchart TD
StartIE["ExtractIdentifier(code, line, col)"] --> Parse["Parse C# syntax tree"]
Parse --> Pos["Compute char position from line/col"]
Pos --> Token["Find token at position"]
Token --> Comment{"In comment?"}
Comment --> |Yes| Word["Extract word around caret"]
Word --> KW{"Is keyword?"}
KW --> |Yes| RetKW["Set WordType=keyword"]
KW --> |No| RetComm["Set WordType=comment"]
Comment --> |No| Id["Extract identifier from token"]
Id --> Build["Build full identifier chain"]
Build --> Type["Determine word type by parent node"]
Type --> RetOk["Return success with FullIdentifier and WordType"]
```

**Diagram sources**
- [IdentifierExtractor.cs:33-298](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L33-L298)

**Section sources**
- [IdentifierExtractor.cs:24-313](file://src/SiliconLife.Common/Web/Tools/IdentifierExtractor.cs#L24-L313)

### WebCodeBrowser (Type Registry)
Responsibilities:
- Register types annotated with WebCodeAttribute
- Enumerate all registered types and return metadata (name, full name, description, members)
- Retrieve detailed metadata for a specific type

```mermaid
classDiagram
class WebCodeBrowser {
-Dictionary~string,Type~ _registeredTypes
+RegisterType(type) void
+RegisterAssemblyTypes(assemblyName) void
+GetAllTypes() WebCodeTypeInfo[]
+GetType(fullName) WebCodeTypeInfo?
}
class WebCodeTypeInfo {
+string Name
+string FullName
+string Description
+bool IsClass
+bool IsInterface
+bool IsEnum
+string Namespace
+WebCodePropertyInfo[] Properties
+WebCodeMethodInfo[] Methods
}
WebCodeBrowser --> WebCodeTypeInfo : "produces"
```

**Diagram sources**
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

**Section sources**
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

## Dependency Analysis
- CodeBrowserController depends on WebCodeBrowser and SkinManager via ServiceLocator
- CodeHoverController depends on CodeEditorCacheModel and IdentifierExtractor
- Both controllers inherit from Controller and use standardized rendering helpers
- CodeBrowserView depends on CodeBrowserViewModel and generates inline CSS/JS for client interactions

```mermaid
graph LR
CB["CodeBrowserController"] --> WCB["WebCodeBrowser"]
CB --> SKIN["SkinManager"]
CH["CodeHoverController"] --> CEM["CodeEditorCacheModel"]
CH --> IE["IdentifierExtractor"]
CB --> CTRL["Controller"]
CH --> CTRL
V["CodeBrowserView"] --> VM["CodeBrowserViewModel"]
```

**Diagram sources**
- [CodeBrowserController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L19-L27)
- [CodeHoverController.cs:34-38](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L34-L38)
- [CodeBrowserView.cs:18-24](file://src/SiliconLife.Default/Web/Views/CodeBrowserView.cs#L18-L24)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

**Section sources**
- [CodeBrowserController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L19-L27)
- [CodeHoverController.cs:34-38](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L34-L38)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

## Performance Considerations
- CodeEditorCacheModel uses a concurrent dictionary and periodic cleanup to cap memory usage and evict stale entries after 30 minutes. Consider tuning MaxCacheSize and CacheExpiration for high-concurrency scenarios.
- IdentifierExtractor performs Roslyn parsing; avoid frequent hover requests for large files by debouncing client-side events and caching results per session.
- CodeBrowserController returns JSON for type listings; ensure pagination or lazy loading if the number of types grows large.
- Controller base serializes JSON with camelCase and disables caching headers; keep payloads compact and avoid unnecessary fields.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- 404 Not Found on /code routes: Verify routing conditions in CodeBrowserController.Handle()
- Missing name parameter in /api/code/detail: Ensure the client passes the required name query string
- Type not found in /api/code/detail: Confirm the type is registered via WebCodeBrowser.RegisterType or assembly scanning
- EditorGuid errors in hover endpoints: Validate POST body and ensure RegisterEditor was called prior to UpdateCode/GetHoverTip
- Roslyn parsing failures: IdentifierExtractor tolerates parse errors and returns empty results; check code content and language detection
- CORS or content-type issues: Use Controller helpers to set appropriate Content-Type and cache-control headers

**Section sources**
- [CodeBrowserController.cs:40-43](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L40-L43)
- [CodeHoverController.cs:68-86](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs#L68-L86)
- [Controller.cs:35-63](file://src/SiliconLife.Default/Web/Controller.cs#L35-L63)

## Conclusion
The code development controllers provide a cohesive IDE-like experience:
- CodeBrowserController offers a browsable registry of annotated types with a lightweight UI
- CodeHoverController enables contextual assistance with editor session management and Roslyn-powered identifier extraction
- Together with CodeBrowserViewModel/View and CodeEditorCacheModel, they support efficient development workflows
- Security and performance are addressed through controlled registries, cache policies, and tolerant parsing

[No sources needed since this section summarizes without analyzing specific files]