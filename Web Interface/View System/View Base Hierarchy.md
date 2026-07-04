# View Base Hierarchy

<cite>
**Referenced Files in This Document**
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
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
This document explains the view base hierarchy system used by the web framework. It focuses on the ViewBase class architecture, inheritance patterns, and lifecycle management for views. It also documents how views are instantiated, rendered, and disposed within the request pipeline, including integration with controllers and view models, data binding mechanisms, event handling patterns, caching strategies, performance optimization techniques, and memory management considerations.

## Project Structure
The view system is implemented as a server-side HTML rendering stack:
- Views extend a common base that composes pages using an HTML builder and CSS/JS helpers.
- Controllers handle HTTP requests and render views via helper methods.
- A router dispatches requests to controllers.
- View models encapsulate page state and metadata.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router"]
Controller["Controller (base)"]
ViewBase["ViewBase (base)"]
DashboardView["DashboardView"]
ViewModelBase["ViewModelBase"]
HtmlBuilder["H (HTML Builder)"]
end
Router --> Controller
Controller --> ViewBase
ViewBase --> HtmlBuilder
DashboardView --> ViewBase
DashboardView --> ViewModelBase
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

## Core Components
- ViewBase: Abstract base for all views; provides RenderPage and shared UI shell composition.
- H: HTML builder that constructs typed elements, attributes, and content trees, then serializes to HTML.
- Controller: Base controller with helpers to render responses directly or return structured results.
- Router: Matches routes to controllers and invokes Handle() per request.
- ViewModelBase: Common model base providing title, active menu, skin, localization, styles, scripts, meta, and arbitrary data.

Key responsibilities:
- ViewBase orchestrates page structure, theme variables, shell CSS, sidebar/header, and optional inline scripts/styles.
- H builds DOM-like structures and renders them to strings with proper escaping and indentation.
- Controller abstracts HTTP response writing and JSON serialization.
- Router manages route registration, parameter extraction, and request dispatching.
- ViewModelBase centralizes cross-cutting page metadata and resources.

**Section sources**
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)

## Architecture Overview
The request flow from client to rendered HTML:

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "ViewBase/Derived"
participant Model as "ViewModelBase/Derived"
participant H as "H (HTML Builder)"
Client->>Router : HTTP Request
Router->>Router : MatchRoute(path, method)
Router->>Ctrl : Instantiate controller + SetContext(context, parameters)
Router->>Ctrl : Handle()
Ctrl->>Model : Build ViewModel (title, skin, data, scripts, styles)
Ctrl->>View : new DerivedView().Render(model)
View->>View : RenderPage(skin, title, menu, localization, body, scripts, styles)
View->>H : Compose head/body/sidebar/header
H-->>View : HTML string
View-->>Ctrl : HTML string
Ctrl->>Client : RenderHtml(html)
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

## Detailed Component Analysis

### ViewBase Class Architecture
- Purpose: Provide a consistent page shell and rendering pipeline for all views.
- Public API:
  - Render(object model): Implemented by derived views to produce page content and wrap it in the shell.
- Protected helpers:
  - RenderPage(ISkin skin, string title, string activeMenu, DefaultLocalizationBase localization, H bodyContent, JsSyntax? inlineScripts = null, CssBuilder? inlineStyles = null, string? helpTopicId = null): Assembles head and body, injects theme variables, custom styles, shell CSS, common CSS, header, sidebar, main content, and optional inline scripts/styles.
- Internal utilities:
  - RenderHeader(DefaultLocalizationBase localization, string? helpTopicId): Renders top bar with brand and help link.
  - RenderSidebar(string activeMenu, DefaultLocalizationBase localization): Renders navigation items with active state.
  - GetShellCss(): Returns a CssBuilder defining layout, header, sidebar, content area, scrollbars, and responsive breakpoints.
  - GetCommonCss(): Returns a CssBuilder defining reusable UI primitives (cards, buttons, forms, tables, badges, pagination, search, stats grid, alerts).

Lifecycle:
- Instantiation: Created inside controller logic when rendering a page.
- Rendering: Render(model) calls RenderPage(...) which composes the full HTML document.
- Disposal: No explicit Dispose; objects are short-lived per request and eligible for GC after response completion.

Data binding:
- The model passed to Render is typically a concrete ViewModelBase-derived type.
- Views cast the model to the expected type and read properties such as Title, ActiveMenu, Skin, Localization, Data, Styles, Scripts, Meta.

Event handling:
- Server-side rendering does not implement server-side events.
- Client-side interactivity is enabled by injecting JsSyntax into the page via RenderPage’s inlineScripts parameter.

Caching:
- Responses set Cache-Control: no-cache for HTML and JSON outputs.
- Inline styles/scripts can be provided per view to avoid extra network round-trips.

Memory management:
- Uses StringBuilder internally for building HTML fragments.
- Avoids long-lived references; each request creates fresh instances.

**Section sources**
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)

### H (HTML Builder)
- Purpose: Type-safe, fluent API to build HTML trees and serialize them to strings.
- Key features:
  - Element factories for common tags (div, span, a, table, form, script, style, etc.).
  - Attribute setters (Attr, Id, Class, OnClick, OnChange, Placeholder, Data, Value, Href, Style, Selected, Checked, Disabled).
  - Child composition via Add and nested params.
  - Built-in void element handling and text escaping.
  - Conditional child insertion via When extension.
- Performance:
  - Builds output with controlled indentation and minimal allocations.
  - Escapes text and attributes to prevent XSS.

Usage in views:
- Views construct body content using H elements and pass them to RenderPage.
- Inline styles and scripts are represented as CssBuilder and JsSyntax respectively.

**Section sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

### Controller Base
- Purpose: Standardize HTTP response handling and provide helpers for rendering HTML, JSON, plain text, redirects, cookies, headers, status codes, and reading request bodies.
- Notable helpers:
  - RenderHtml, RenderJson, RenderText, Redirect.
  - Cookie and header manipulation.
  - Query and body parsing utilities.
- Integration with views:
  - Controllers typically build a ViewModelBase-derived instance and call a view’s Render method, then write the resulting HTML via RenderHtml.

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

### Router
- Purpose: Route incoming HTTP requests to controllers based on path and HTTP method.
- Features:
  - RegisterController for GET/POST and other methods.
  - Parameterized routes using {param} placeholders.
  - Static file detection and early redirects for initialization state.
  - SSE handler delegation.
- Request processing:
  - MatchRoute extracts parameters.
  - Instantiates controller, sets context and parameters, and invokes Handle().

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### ViewModelBase
- Purpose: Centralize cross-cutting page metadata and resources.
- Properties:
  - Title, ActiveMenu, Skin, Localization, Data, Styles, Scripts, Meta.
- Usage:
  - Controllers populate these fields before passing the model to views.
  - Views read these fields to configure page title, active menu, theme, localization, and to include additional styles/scripts/meta tags.

**Section sources**
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)

### Example: DashboardView
- Demonstrates typical view implementation:
  - Overrides Render(object model), casts to DashboardViewModel.
  - Builds body content using H elements.
  - Calls RenderPage with skin, localization, active menu, and optional scripts/styles.
- Shows how views integrate with view models and the shell renderer.

**Section sources**
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

#### Class Diagram: View Base Hierarchy
```mermaid
classDiagram
class ViewBase {
+Render(model) string
#RenderPage(skin,title,activeMenu,localization,body,scripts,styles,helpTopicId) string
#GetShellCss() CssBuilder
#GetCommonCss() CssBuilder
-Sb : StringBuilder
}
class DashboardView {
+Render(model) string
-RenderBody(vm) H
}
class ViewModelBase {
+Title : string
+ActiveMenu : string
+Skin : ISkin
+Localization : DefaultLocalizationBase
+Data : Dictionary~string,object~
+Styles : string[]
+Scripts : string[]
+Meta : Dictionary~string,string~
}
class H {
+Create(tagName, children) H
+Div(children) H
+Span(children) H
+A(children) H
+Script(children) H
+Style(children) H
+Build() string
+When(condition, child) H
}
class Controller {
+Handle() void
+RenderHtml(html, statusCode) void
+RenderJson(data, statusCode) void
+Redirect(location, statusCode) void
}
class Router {
+RegisterController(factory, basePath) void
+HandleRequest(context) Task
}
DashboardView --|> ViewBase
ViewBase --> H : "uses"
DashboardView --> ViewModelBase : "consumes"
Controller --> ViewBase : "renders"
Router --> Controller : "dispatches"
```

**Diagram sources**
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

#### Sequence Diagram: Custom View Creation and Rendering
```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Ctrl as "MyController"
participant VM as "MyViewModel"
participant View as "MyView"
participant Shell as "ViewBase.RenderPage"
participant Html as "H.Build"
Client->>Router : GET /my-page
Router->>Ctrl : New MyController + SetContext
Router->>Ctrl : Handle()
Ctrl->>VM : Create and populate ViewModel
Ctrl->>View : new MyView().Render(VM)
View->>Shell : RenderPage(skin, title, menu, localization, body, scripts, styles)
Shell->>Html : Compose head/body/sidebar/header
Html-->>Shell : HTML string
Shell-->>View : HTML string
View-->>Ctrl : HTML string
Ctrl->>Client : RenderHtml(html)
```

[No diagram sources needed since this diagram shows conceptual workflow, not actual code structure]

#### Flowchart: Page Rendering Pipeline
```mermaid
flowchart TD
Start(["Request Received"]) --> Match["Match Route and Parameters"]
Match --> Controller["Instantiate Controller and Set Context"]
Controller --> BuildVM["Build ViewModel (title, skin, data, scripts, styles)"]
BuildVM --> InvokeView["Invoke View.Render(model)"]
InvokeView --> Compose["Compose Body with H Elements"]
Compose --> WrapShell["Wrap in ViewBase.RenderPage"]
WrapShell --> Serialize["Serialize HTML via H.Build"]
Serialize --> Respond["Write Response (RenderHtml)"]
Respond --> End(["Done"])
```

[No diagram sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
- Router depends on Controller implementations and delegates request handling.
- Controllers depend on ViewBase-derived classes to generate HTML.
- Views depend on H for building HTML and on ViewModelBase-derived types for data.
- ViewBase depends on H, CssBuilder, and localization/skin abstractions to compose the shell.

```mermaid
graph LR
Router --> Controller
Controller --> ViewBase
ViewBase --> H
ViewBase --> CssBuilder
ViewBase --> Localization
ViewBase --> ISkin
DashboardView --> ViewBase
DashboardView --> ViewModelBase
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

## Performance Considerations
- Minimize per-request allocations:
  - Reuse heavy objects where safe (e.g., localized strings if cached at higher layers).
  - Prefer streaming large payloads when possible.
- Optimize CSS/JS inclusion:
  - Use inline styles/scripts sparingly; prefer external assets for cacheability.
  - Aggregate small CSS/JS fragments to reduce overhead.
- Avoid excessive string concatenation:
  - Rely on H’s efficient builder rather than manual concatenation.
- Reduce DOM size:
  - Keep page content focused; use lazy loading for heavy sections.
- Caching strategy:
  - Responses are marked no-cache; consider adding ETag/Last-Modified for static assets served elsewhere.
  - For dynamic content, implement application-level caching for expensive computations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Empty or missing page content:
  - Ensure Render(model) returns a non-empty string and that RenderPage is called with valid arguments.
- Incorrect active menu or title:
  - Verify ViewModelBase.ActiveMenu and Title are set correctly in the controller.
- Missing styles or scripts:
  - Confirm styles and scripts are added to ViewModelBase and passed to RenderPage.
- Routing issues:
  - Check route registration and parameter placeholders; ensure HTTP method matches.
- Initialization redirects:
  - If redirected to /init unexpectedly, verify initialization state and allowed paths.

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

## Conclusion
The view base hierarchy centers around ViewBase, which standardizes page composition and integrates tightly with the H HTML builder and ViewModelBase for data and metadata. Controllers orchestrate request handling and view rendering, while the Router ensures correct dispatch. The design emphasizes simplicity, consistency, and maintainability, with clear separation between routing, control flow, view composition, and HTML generation. By following the patterns outlined here, developers can create custom views efficiently, manage state through view models, and optimize performance and memory usage effectively.