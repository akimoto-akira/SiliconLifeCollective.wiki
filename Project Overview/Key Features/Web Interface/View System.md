# View System

<cite>
**Referenced Files in This Document**
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [SkinManager.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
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
This document describes the View System used by the web UI of the project. It explains the ViewBase architecture, view rendering mechanisms, model-view binding patterns, and the MVC-like separation between views, models, and controllers. It also documents the skin system and how different view types (dashboard, chat, configuration panels, and specialized components) integrate with the rendering pipeline. Practical guidance is included for creating custom views, implementing view models, handling user interactions, and managing view state.

## Project Structure
The View System is organized around a small set of core abstractions:
- ViewBase: Base class for all HTML views, responsible for layout scaffolding and page composition.
- ViewModelBase: Base class for view models carrying metadata such as title, active menu, skin, localization, and assets.
- ISkin and SkinManager: Abstraction and manager for skins, enabling theme switching and consistent UI primitives.
- H: A lightweight HTML builder for constructing DOM nodes programmatically.
- CssBuilder: A fluent CSS builder for generating scoped styles and media queries.
- Concrete views: DashboardView and ChatView demonstrate rendering patterns for dashboard metrics and chat UI respectively.

```mermaid
graph TB
subgraph "Web Layer"
VB["ViewBase.cs"]
VM["ViewModelBase.cs"]
SK["ISkin.cs<br/>SkinManager.cs"]
HB["H.cs"]
CB["CssBuilder.cs"]
DV["DashboardView.cs"]
CV["ChatView.cs"]
AS["AdminSkin.cs"]
CS["ChatSkin.cs"]
end
DV --> VB
CV --> VB
VB --> HB
VB --> CB
DV --> VM
CV --> VM
DV --> SK
CV --> SK
AS --> SK
CS --> SK
```

**Diagram sources**
- [ViewBase.cs:1-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L1-L457)
- [ViewModelBase.cs:1-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L1-L31)
- [ISkin.cs:1-140](file://src/SiliconLife.Default/Web/ISkin.cs#L1-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [H.cs:1-282](file://src/SiliconLife.Default/Web/H.cs#L1-L282)
- [CssBuilder.cs:1-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L1-L170)
- [DashboardView.cs:1-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L1-L115)
- [ChatView.cs:1-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1-L800)
- [AdminSkin.cs:1-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L1-L568)
- [ChatSkin.cs:1-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L1-L360)

**Section sources**
- [ViewBase.cs:1-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L1-L457)
- [ViewModelBase.cs:1-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L1-L31)
- [ISkin.cs:1-140](file://src/SiliconLife.Default/Web/ISkin.cs#L1-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [H.cs:1-282](file://src/SiliconLife.Default/Web/H.cs#L1-L282)
- [CssBuilder.cs:1-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L1-L170)
- [DashboardView.cs:1-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L1-L115)
- [ChatView.cs:1-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1-L800)
- [AdminSkin.cs:1-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L1-L568)
- [ChatSkin.cs:1-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L1-L360)

## Core Components
- ViewBase: Provides shared rendering infrastructure for all views. It composes a page shell with header, sidebar, and main content area, and integrates skin-provided styles and scripts. It exposes helpers for escaping HTML and building common UI structures.
- ViewModelBase: Supplies common view metadata (title, active menu, skin, localization) and asset lists (styles, scripts, meta) used by views during rendering.
- ISkin and SkinManager: Define the skin contract and manage discovery and selection of skins. Skins encapsulate theme variables, reusable UI primitives, and page-level HTML wrappers.
- H: A fluent builder for HTML elements supporting attributes, classes, event handlers, and nested content. It escapes text safely and supports raw HTML insertion.
- CssBuilder: A fluent CSS builder that emits scoped styles, media queries, and CSS variables, enabling consistent theming across skins.

**Section sources**
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)

## Architecture Overview
The View System follows an MVC-like separation:
- Model: ViewModelBase and view-specific view models carry data and metadata.
- View: ViewBase and concrete views (DashboardView, ChatView) render HTML via H and CssBuilder.
- Controller: Not shown here; controllers prepare view models and select skins, then pass them to views for rendering.
- Skin: ISkin implementations provide theme variables, UI primitives, and page wrappers.

```mermaid
classDiagram
class ViewModelBase {
+string Title
+string ActiveMenu
+ISkin Skin
+DefaultLocalizationBase Localization
+Dictionary~string,object~ Data
+string[] Styles
+string[] Scripts
+Dictionary~string,string~ Meta
}
class ViewBase {
+Render(model) string
-EscapeHtml(text) string
-RenderPage(skin,title,activeMenu,localization,body,inlineScripts,inlineStyles,helpTopicId) string
-GetShellCss() CssBuilder
-GetCommonCss() CssBuilder
}
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+RenderHtml(content) H
+RenderError(message) H
+GetStyles() CssBuilder
+GetScripts() JsSyntax
+RenderButton(...)
+RenderInput(...)
+RenderTextarea(...)
+RenderSelect(...)
+RenderCheckbox(...)
+RenderBadge(...)
+RenderTag(...)
+RenderCard(...)
+RenderAvatar(...)
+RenderBubble(...)
+RenderSwitch(...)
+RenderProgress(...)
+RenderTabs(...)
+RenderListItem(...)
+RenderDivider()
+RenderCode(...)
+RenderStatCard(...)
+RenderBreadcrumb(...)
+RenderTable(...)
+RenderPagination(...)
+RenderDropdown(...)
+RenderStatusIndicator(...)
+RenderQuote(...)
+RenderInspirationCard(...)
+GetThemeCss() CssBuilder
}
class SkinManager {
+RegisterSkin(skinType) void
+DiscoverSkins(assembly) void
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class H {
+Create(tagName, children) H
+Attr(name,value) H
+Class(className) H
+Text(text) H
+Build() string
}
class CssBuilder {
+WithVariable(name,value) CssBuilder
+Selector(selector) CssBuilder
+Property(name,value) CssBuilder
+Media(condition) CssBuilder
+EndSelector() CssBuilder
+EndMedia() CssBuilder
+Build() string
}
class DashboardView
class ChatView
class AdminSkin
class ChatSkin
DashboardView --|> ViewBase
ChatView --|> ViewBase
AdminSkin ..|> ISkin
ChatSkin ..|> ISkin
ViewBase --> H : "builds"
ViewBase --> CssBuilder : "builds"
ViewModelBase --> ISkin : "consumes"
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)
- [ChatView.cs:20-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L800)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

## Detailed Component Analysis

### ViewBase: Rendering Pipeline and Shell Composition
ViewBase centralizes page scaffolding and shell layout:
- RenderPage composes the HTML head and body, integrating skin styles, theme CSS, and optional inline styles/scripts.
- RenderHeader and RenderSidebar build the global header and navigation sidebar, with active state highlighting.
- GetShellCss and GetCommonCss define foundational layout and component styles used across views.
- EscapeHtml ensures safe HTML emission.

```mermaid
sequenceDiagram
participant VM as "ViewModelBase"
participant V as "ViewBase"
participant SK as "ISkin"
participant HB as "H"
participant CB as "CssBuilder"
VM->>V : "Render(model)"
V->>SK : "GetThemeCss()"
V->>SK : "GetStyles()"
V->>CB : "GetShellCss()"
V->>CB : "GetCommonCss()"
V->>HB : "RenderHeader(...)"
V->>HB : "RenderSidebar(activeMenu, ...)"
V->>HB : "Main(bodyContent)"
V-->>VM : "HTML string"
```

**Diagram sources**
- [ViewBase.cs:25-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L25-L80)
- [ViewBase.cs:82-123](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L82-L123)
- [ViewBase.cs:125-456](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L125-L456)
- [H.cs:105-108](file://src/SiliconLife.Default/Web/H.cs#L105-L108)
- [CssBuilder.cs:107-126](file://src/SiliconLife.Default/Web/CssBuilder.cs#L107-L126)

**Section sources**
- [ViewBase.cs:25-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L25-L80)
- [ViewBase.cs:82-123](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L82-L123)
- [ViewBase.cs:125-456](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L125-L456)
- [H.cs:105-108](file://src/SiliconLife.Default/Web/H.cs#L105-L108)
- [CssBuilder.cs:107-126](file://src/SiliconLife.Default/Web/CssBuilder.cs#L107-L126)

### ViewModelBase: Model-View Binding and Metadata
ViewModelBase provides:
- Title and ActiveMenu for page metadata and navigation highlighting.
- Skin and Localization for skin-aware rendering and internationalization.
- Data dictionary for arbitrary payload data.
- Styles and Scripts lists for injecting additional assets.
- Meta dictionary for HTML meta tags.

This enables views to bind to strongly-typed view models while remaining decoupled from controller logic.

**Section sources**
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)

### ISkin and SkinManager: Theming and UI Primitives
ISkin defines:
- Theme variables via GetThemeCss and skin-specific styles via GetStyles.
- UI primitives (buttons, inputs, badges, cards, avatars, bubbles, switches, progress bars, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, inspiration cards).
- Page-level wrappers via RenderHtml and RenderError.
- Inline scripts via GetScripts.

SkinManager:
- Discovers and registers skins by scanning assemblies.
- Instantiates skins by code and resolves human-readable names.

```mermaid
classDiagram
class ISkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+RenderHtml(content) H
+RenderError(message) H
+GetStyles() CssBuilder
+GetScripts() JsSyntax
+RenderButton(...)
+RenderInput(...)
+RenderTextarea(...)
+RenderSelect(...)
+RenderCheckbox(...)
+RenderBadge(...)
+RenderTag(...)
+RenderCard(...)
+RenderAvatar(...)
+RenderBubble(...)
+RenderSwitch(...)
+RenderProgress(...)
+RenderTabs(...)
+RenderListItem(...)
+RenderDivider()
+RenderCode(...)
+RenderStatCard(...)
+RenderBreadcrumb(...)
+RenderTable(...)
+RenderPagination(...)
+RenderDropdown(...)
+RenderStatusIndicator(...)
+RenderQuote(...)
+RenderInspirationCard(...)
+GetThemeCss() CssBuilder
}
class SkinManager {
+RegisterSkin(skinType) void
+DiscoverSkins(assembly) void
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)

### H: Fluent HTML Builder
H provides a fluent API to construct HTML:
- Static factory methods for common tags.
- Attribute and class setters.
- Nested content support and raw HTML insertion.
- Safe text and attribute escaping.
- Build method to emit HTML strings.

This enables views to compose complex UI trees declaratively.

**Section sources**
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

### CssBuilder: Fluent CSS Builder
CssBuilder offers:
- Variable scoping via WithVariable.
- Selector nesting and property assignment.
- Media query support.
- Keyframes and font-face helpers.
- Build method to emit CSS strings.

This powers consistent theming across skins and views.

**Section sources**
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)

### DashboardView: Metrics and Charts
DashboardView demonstrates:
- Rendering a stats grid and chart container.
- Injecting inline styles for chart containers.
- Embedding JavaScript to periodically fetch stats and draw charts.

```mermaid
flowchart TD
Start(["Render(model)"]) --> Cast["Cast to DashboardViewModel"]
Cast --> Body["RenderBody(vm)"]
Body --> Compose["RenderPage(...) with inline styles/scripts"]
Compose --> End(["Return HTML"])
```

**Diagram sources**
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)
- [DashboardView.cs:26-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L26-L57)
- [DashboardView.cs:59-69](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L59-L69)
- [DashboardView.cs:71-113](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L113)

**Section sources**
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)
- [DashboardView.cs:26-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L26-L57)
- [DashboardView.cs:59-69](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L59-L69)
- [DashboardView.cs:71-113](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L113)

### ChatView: Rich Messaging UI
ChatView showcases:
- Conversation sidebar with active selection.
- Message stream with user and AI bubbles, collapsible tool calls, and token stats.
- Input area with send, stop, and file upload controls.
- File source dialog and permission overlay.

```mermaid
sequenceDiagram
participant VM as "ChatViewModel"
participant V as "ChatView"
participant HB as "H"
participant SK as "ISkin"
VM->>V : "Render(model)"
V->>V : "RenderChatBody(vm)"
V->>HB : "RenderMessage(...)"
V->>SK : "GetThemeCss()"
V-->>VM : "HTML string"
```

**Diagram sources**
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)
- [ChatView.cs:32-156](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L32-L156)
- [ChatView.cs:158-231](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L158-L231)

**Section sources**
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)
- [ChatView.cs:32-156](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L32-L156)
- [ChatView.cs:158-231](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L158-L231)

### Skins: AdminSkin and ChatSkin
Both AdminSkin and ChatSkin provide:
- Theme variables via GetThemeCss.
- Base styles via GetStyles.
- UI primitives for buttons, inputs, cards, avatars, bubbles, switches, progress bars, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, and inspiration cards.
- Page-level wrappers via RenderHtml and RenderError.
- Empty inline scripts via GetScripts.

These skins demonstrate how to encapsulate theme and component styling consistently.

**Section sources**
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

## Dependency Analysis
- Views depend on ViewBase for page scaffolding and on H/CssBuilder for HTML/CSS generation.
- View models depend on ViewModelBase for shared metadata and on ISkin for theming.
- SkinManager depends on ISkin implementations to resolve skins by code.
- Skins depend on CssBuilder for theme variables and selectors.

```mermaid
graph LR
VM["ViewModelBase"] --> SK["ISkin"]
DV["DashboardView"] --> VB["ViewBase"]
CV["ChatView"] --> VB
VB --> HB["H"]
VB --> CB["CssBuilder"]
SM["SkinManager"] --> SK
AS["AdminSkin"] --> SK
CS["ChatSkin"] --> SK
```

**Diagram sources**
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

**Section sources**
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

## Performance Considerations
- Prefer CssBuilder for centralized, reusable styles to minimize duplication and improve maintainability.
- Use media queries judiciously to optimize responsiveness without bloating CSS.
- Keep inline script injection minimal and scoped to reduce runtime overhead.
- Avoid excessive DOM updates; batch updates when refreshing metrics or chat content.
- Leverage theme variables to reduce CSS recalculations across skins.

## Troubleshooting Guide
- If rendered HTML lacks styles, verify that skin theme CSS and base/common CSS are included via RenderPage and that CssBuilder.Build is called.
- If user interactions do not work, ensure inline scripts are attached and that event handlers (e.g., onclick) are properly set on interactive elements.
- If navigation highlights incorrectly, confirm ActiveMenu matches the expected menu ID and that RenderSidebar receives the correct value.
- If skins fail to load, check SkinManager registration and availability of skin code in configuration.

**Section sources**
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [H.cs:114-139](file://src/SiliconLife.Default/Web/H.cs#L114-L139)
- [SkinManager.cs:117-133](file://src/SiliconLife.Default/Web/ISkin.cs#L117-L133)

## Conclusion
The View System provides a robust, skin-aware rendering framework centered on ViewBase, ViewModelBase, and a set of builders (H and CssBuilder). Skins encapsulate themes and UI primitives, enabling consistent and extensible presentation. DashboardView and ChatView illustrate how to compose complex pages with data binding, asset injection, and interactive behaviors. Following the patterns documented here allows developers to create custom views, implement view models, and integrate seamlessly with the skin system while maintaining clean separation of concerns.