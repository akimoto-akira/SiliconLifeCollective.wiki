# View System

<cite>
**Referenced Files in This Document**
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [BeingView.cs](file://src/SiliconLife.App/Web/Views/BeingView.cs)
- [DivComponent.cs](file://src/SiliconLife.App/Web/Component/DivComponent.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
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
This document explains the view rendering system used by the application’s web layer. It covers:
- The ViewBase class hierarchy and how pages are composed and rendered
- Component composition patterns for reusable UI elements
- HTML generation using a strongly-typed builder API
- CSS and JavaScript builders for type-safe style and script generation
- Responsive design patterns and client-side interactivity
- Concrete examples of views, forms, and dynamic content
- Template composition, partial views, and caching strategies
- Accessibility considerations and cross-browser compatibility approaches

The system is designed to be composable, testable, and consistent across skins and themes while keeping server-side rendering efficient and safe.

## Project Structure
The view system lives under the Web module with clear separation between:
- Views and view base classes
- HTML, CSS, and JS builders
- Skins and layout orchestration
- Controllers that render responses
- Models that carry view state and metadata

```mermaid
graph TB
subgraph "Web Layer"
Controller["Controller"]
ViewBase["ViewBase"]
H["H (HTML Builder)"]
Css["CssBuilder"]
Js["JsBuilder (JS DSL)"]
ISkin["ISkin + SkinManager"]
ViewModel["ViewModelBase"]
BeingView["BeingView"]
DivComp["DivComponent"]
ComponentFactory["Component (factory)"]
end
Controller --> ViewBase
ViewBase --> H
ViewBase --> Css
ViewBase --> Js
ViewBase --> ISkin
ViewBase --> ViewModel
BeingView --> ViewBase
BeingView --> H
BeingView --> Css
DivComp --> H
ComponentFactory --> DivComp
```

**Diagram sources**
- [Controller.cs:1-162](file://src/SiliconLife.App/Web/Controller.cs#L1-L162)
- [ViewBase.cs:1-542](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L1-L542)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [CssBuilder.cs:1-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L192)
- [JsBuilder.cs:1-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L527)
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [ViewModelBase.cs:1-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L1-L30)
- [BeingView.cs:1-120](file://src/SiliconLife.App/Web/Views/BeingView.cs#L1-L120)
- [DivComponent.cs:1-94](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L1-L94)
- [Component.cs:41-105](file://src/SiliconLife.App/Web/Component/Component.cs#L41-L105)

**Section sources**
- [Controller.cs:1-162](file://src/SiliconLife.App/Web/Controller.cs#L1-L162)
- [ViewBase.cs:1-542](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L1-L542)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [CssBuilder.cs:1-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L192)
- [JsBuilder.cs:1-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L527)
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [ViewModelBase.cs:1-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L1-L30)
- [BeingView.cs:1-120](file://src/SiliconLife.App/Web/Views/BeingView.cs#L1-L120)
- [DivComponent.cs:1-94](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L1-L94)
- [Component.cs:41-105](file://src/SiliconLife.App/Web/Component/Component.cs#L41-L105)

## Core Components
- ViewBase: Abstract base for all views; orchestrates page shell, header, sidebar, and common styles; provides RenderPage helper to assemble final HTML.
- H: Strongly-typed HTML builder with fluent APIs for tags, attributes, children, and escaping. Integrates with CSS and JS builders.
- CssBuilder: Type-safe CSS generator supporting variables, selectors, media queries, keyframes, and inline styles.
- JsBuilder: A typed JavaScript DSL with expression trees for control flow, DOM manipulation, and event wiring.
- ISkin and SkinManager: Theme abstraction and discovery; provide theme variables, custom styles, scripts, and layout wrappers.
- Controller: HTTP response helpers including RenderHtml, RenderJson, and utilities for cookies, headers, and request parsing.
- ViewModelBase: Shared model fields for title, active menu, skin, localization, meta, styles, and scripts.

Key responsibilities:
- ViewBase composes the page shell and injects styles/scripts from skin and view-specific builders.
- H ensures safe HTML output and integrates with CssBuilder and JsBuilder for inline styles and scripts.
- CssBuilder and JsBuilder generate deterministic, readable CSS/JS without string concatenation pitfalls.
- ISkin decouples visual theming and layout structure from view logic.
- Controller renders final responses and sets appropriate headers and cache policies.

**Section sources**
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)

## Architecture Overview
The rendering pipeline:
- Controller receives an HTTP request and constructs or retrieves a view instance.
- ViewBase.RenderPage assembles head/body with skin-provided theme variables, custom styles, shell styles, and common styles.
- H builds the HTML tree, integrating inline styles and scripts via CssBuilder and JsBuilder.
- ISkin supplies theme variables and optional layout wrappers.
- Controller writes the final HTML response with appropriate headers.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Controller as "Controller"
participant View as "ViewBase"
participant Skin as "ISkin"
participant Html as "H"
participant Css as "CssBuilder"
participant Js as "JsBuilder"
Client->>Controller : "HTTP GET /page"
Controller->>View : "Render(model)"
View->>Skin : "GetThemeVariables()"
Skin-->>View : "CssBuilder (theme vars)"
View->>View : "GetShellCss()/GetCommonCss()"
View->>Html : "Build Head/Body with H"
View->>Css : "Inline styles (optional)"
View->>Js : "Inline scripts (optional)"
Html-->>View : "HTML string"
View-->>Controller : "HTML string"
Controller-->>Client : "text/html response"
```

**Diagram sources**
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [ISkin.cs:70-98](file://src/SiliconLife.App/Web/ISkin.cs#L70-L98)
- [H.cs:194-255](file://src/SiliconLife.App/Web/H.cs#L194-L255)
- [CssBuilder.cs:129-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L129-L149)
- [JsBuilder.cs:26-45](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L45)

## Detailed Component Analysis

### ViewBase Class and Page Composition
Responsibilities:
- Provides RenderPage to assemble a complete HTML document with head and body.
- Injects skin theme variables, custom styles, shell styles, and common styles into <style> blocks.
- Renders header and sidebar based on localization and active menu.
- Supports optional inline styles and scripts.
- Defines GetShellCss and GetCommonCss for consistent layout and component styling.

Composition pattern:
- Uses H to build nested structures (html > head/body > shell > header/sidebar/main).
- Leverages CssBuilder for responsive breakpoints and shared UI primitives (cards, buttons, forms, tables, badges, alerts).
- Integrates JsBuilder for inline scripts when needed.

Responsive behavior:
- Media queries adjust sidebar width and text visibility at 1024px, 768px, and 480px breakpoints.

Accessibility:
- Semantic tags (header, aside, main) improve structure.
- Consistent focus styles and color contrast via CSS variables.

**Section sources**
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [ViewBase.cs:72-114](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L72-L114)
- [ViewBase.cs:116-272](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L116-L272)
- [ViewBase.cs:274-541](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L274-L541)

#### ViewBase Class Diagram
```mermaid
classDiagram
class ViewBase {
+Render(model) string
#RenderPage(skin,title,activeMenu,localization,bodyContent,inlineScripts,inlineStyles,helpTopicId) string
#GetShellCss() CssBuilder
#GetCommonCss() CssBuilder
}
class ISkin {
<<interface>>
+Code string
+Name string
+PreviewInfo SkinPreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(content) H
+RenderErrorPage(message) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class H {
+Create(tag,children) H
+Attr(name,value) H
+Class(className) H
+Style(css) H
+Add(child) H
+Build() string
}
class CssBuilder {
+Create() CssBuilder
+Selector(sel) CssBuilder
+Property(name,value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+Build() string
}
class JsBuilder {
<<namespace>>
+Id(name) JsIdent
+Str(value) JsString
+Obj() JsObj
+If(branches) JsIf
+Switch(expr,cases) JsSwitch
+Func(name,params,body) JsFuncDecl
+Arrow(params,body) JsArrowFunc
}
ViewBase --> ISkin : "uses"
ViewBase --> H : "builds HTML"
ViewBase --> CssBuilder : "generates CSS"
ViewBase --> JsBuilder : "generates JS"
```

**Diagram sources**
- [ViewBase.cs:21-542](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L542)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### HTML Generation with H
Highlights:
- Fluent API for creating tags, setting attributes, adding children, and building strings.
- Automatic handling of void elements and proper closing tags.
- Escaping for attribute values and text content to prevent XSS.
- Integration with CssBuilder and JsBuilder for inline styles and scripts.
- Conditional rendering helper When for optional children.

Usage patterns:
- Build entire pages or fragments.
- Compose complex layouts with nested H calls.
- Embed JsSyntax and CssBuilder directly as children.

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

### CSS Builder and Responsive Design
Capabilities:
- Variables via :root for theming.
- Nested selectors and media queries for responsive layouts.
- Keyframe animations support.
- Inline style aggregation for per-element overrides.

Responsive patterns:
- Sidebar width adjustments and label hiding at smaller breakpoints.
- Scrollbar customization and hover transitions.
- Grid-based stats cards and flexible layouts.

Best practices:
- Use theme variables for colors and spacing.
- Keep media queries close to related selectors.
- Prefer inline styles only for dynamic overrides.

**Section sources**
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [ViewBase.cs:116-272](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L116-L272)
- [ViewBase.cs:274-541](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L274-L541)

### JavaScript Builder and Client-Side Interactivity
Design rules:
- All syntax elements inherit from JsSyntax.
- Control flow uses dictionary-like parameters instead of separate methods.
- Body/cases must be JsSyntax instances.
- No direct string concatenation; use callbacks for lazy evaluation.

Features:
- Expressions, operators, ternary, indexing, property access.
- Declarations (const/let), assignments, returns, expressions.
- Functions (declared and arrow), loops (for/while), conditionals (if/switch).
- Helpers for calling methods and invoking functions.

Interactivity patterns:
- Attach event handlers via H attributes and wire up with JsSyntax.
- Build DOM updates and data transformations safely.
- Generate minimal, readable scripts for performance.

**Section sources**
- [JsBuilder.cs:14-21](file://src/SiliconLife.App/Web/JsBuilder.cs#L14-L21)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### Component Composition Patterns
Approach:
- Reusable components built on top of H and CssBuilder.
- Base component properties (id, class, style, attributes) with fluent chaining.
- Factory helpers to create common components quickly.

Example components:
- DivComponent: container with Add/AddRange, InnerHtml, and style merging.
- Form-related components (via factory): form, input, textarea, select.

Composition strategy:
- Combine small components into larger ones.
- Use CssBuilder for shared styles and JsBuilder for behaviors.
- Keep rendering pure and side-effect free.

**Section sources**
- [DivComponent.cs:1-94](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L1-L94)
- [Component.cs:41-105](file://src/SiliconLife.App/Web/Component/Component.cs#L41-L105)

### Concrete Examples

#### View Example: BeingView
- Builds a page header with localized title and total count placeholder.
- Assembles grid and detail panel using component abstractions.
- Generates view-specific styles via CssBuilder.

Implementation references:
- Header and grid assembly
- Style generation

**Section sources**
- [BeingView.cs:30-69](file://src/SiliconLife.App/Web/Views/BeingView.cs#L30-L69)
- [BeingView.cs:64-69](file://src/SiliconLife.App/Web/Views/BeingView.cs#L64-L69)

#### Form Handling Pattern
Recommended approach:
- Use H.Form and form-group classes for structure.
- Bind inputs with Id and Value attributes.
- Submit via JavaScript using JsBuilder to serialize and POST JSON.
- Validate on client and server sides; display errors using alert classes.

References:
- Form and input helpers in H
- Common form styles in ViewBase

**Section sources**
- [H.cs:101-106](file://src/SiliconLife.App/Web/H.cs#L101-L106)
- [ViewBase.cs:368-392](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L368-L392)

#### Dynamic Content Rendering
Patterns:
- Use H.When for conditional rendering.
- Build lists with loops in JsBuilder and update DOM dynamically.
- Merge inline styles for per-item overrides.

References:
- Conditional rendering helper
- Dynamic list rendering with JsBuilder

**Section sources**
- [H.cs:269-283](file://src/SiliconLife.App/Web/H.cs#L269-L283)
- [JsBuilder.cs:426-470](file://src/SiliconLife.App/Web/JsBuilder.cs#L426-L470)

### Template Composition, Partial Views, and Caching
Template composition:
- Use ViewBase.RenderPage to wrap any H body content.
- Compose reusable sections (header, sidebar, cards) via components and H.

Partial views:
- Build partials as standalone H trees or components and include them in parent views.
- Use Add and AddRange to compose partials into larger layouts.

Caching strategies:
- Controller sets Cache-Control: no-cache for HTML responses.
- For static assets (not covered here), consider versioned URLs and browser caching.
- Avoid expensive recomputation by memoizing heavy parts of the view if needed.

**Section sources**
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [Controller.cs:35-45](file://src/SiliconLife.App/Web/Controller.cs#L35-L45)

### Accessibility Considerations
- Semantic structure: header, aside, main, nav, section, article, footer.
- Focus management: ensure interactive elements have visible focus states.
- Color contrast: rely on theme variables to maintain sufficient contrast.
- Labels and roles: associate labels with inputs; add aria-* attributes where necessary.
- Keyboard navigation: ensure links and buttons are reachable via keyboard.

Cross-browser compatibility:
- Use widely supported CSS features and fallbacks.
- Avoid vendor-specific hacks unless necessary; prefer standard properties.
- Test media queries and flexbox/grid behavior across browsers.

[No sources needed since this section provides general guidance]

## Dependency Analysis
High-level dependencies:
- ViewBase depends on ISkin, H, CssBuilder, JsBuilder, and ViewModelBase.
- H integrates with CssBuilder and JsBuilder for inline styles and scripts.
- Controller depends on ViewBase and outputs HTML via RenderHtml.
- Components depend on H and CssBuilder.

```mermaid
graph LR
Controller["Controller"] --> ViewBase["ViewBase"]
ViewBase --> ISkin["ISkin"]
ViewBase --> H["H"]
ViewBase --> Css["CssBuilder"]
ViewBase --> Js["JsBuilder"]
ViewBase --> ViewModel["ViewModelBase"]
Components["Components"] --> H
Components --> Css
```

**Diagram sources**
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [H.cs:180-190](file://src/SiliconLife.App/Web/H.cs#L180-L190)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-45](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L45)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)

**Section sources**
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [H.cs:180-190](file://src/SiliconLife.App/Web/H.cs#L180-L190)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-45](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L45)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)

## Performance Considerations
- Minimize inline styles and scripts; prefer shared CSS and modular JS.
- Use CssBuilder.MergeInlineFrom sparingly to avoid large style blocks.
- Avoid deep nesting in H trees; keep component boundaries clear.
- Defer non-critical JS initialization until after DOM ready.
- Consider caching repeated heavy computations in view models.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues:
- Missing viewport meta tag causing mobile layout problems: ensure RenderPage includes viewport meta.
- Incorrect escaping leading to broken HTML: verify H.Escape usage for user-supplied text.
- Overlapping inline styles overriding theme variables: review CssBuilder.MergeInlineFrom usage.
- Non-responsive layouts: check media queries and breakpoint logic in GetShellCss/GetCommonCss.
- Scripts not executing: confirm JsSyntax is embedded within H.Script and not escaped.

Debugging tips:
- Inspect generated HTML and CSS to validate structure and styles.
- Log JsSyntax.Build output to inspect client-side code.
- Use browser dev tools to verify focus states and accessibility attributes.

**Section sources**
- [ViewBase.cs:35-42](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L35-L42)
- [H.cs:19-28](file://src/SiliconLife.App/Web/H.cs#L19-L28)
- [CssBuilder.cs:115-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L115-L127)
- [ViewBase.cs:244-271](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L244-L271)
- [JsBuilder.cs:26-45](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L45)

## Conclusion
The view system provides a robust, composable foundation for server-rendered HTML with strong typing for CSS and JS. ViewBase centralizes page composition, while H, CssBuilder, and JsBuilder enable safe and expressive rendering. Skins decouple theming and layout, and controllers handle response delivery. By following the patterns outlined here, teams can build accessible, responsive, and maintainable interfaces consistently across the application.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: Key Methods and Classes
- ViewBase.RenderPage: Assemble full HTML with skin, styles, and scripts.
- H.Create and Tag Helpers: Build HTML nodes with attributes and children.
- CssBuilder.Create and Media: Generate CSS with variables and responsive rules.
- JsBuilder.Id/Str/Obj/If/Switch/Func/Arrow: Construct JS expressions and statements.
- ISkin.GetThemeVariables/GetCustomStyles/GetScripts: Provide theme-driven CSS/JS.
- Controller.RenderHtml: Write HTML responses with headers.

**Section sources**
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [H.cs:42-121](file://src/SiliconLife.App/Web/H.cs#L42-L121)
- [CssBuilder.cs:27-89](file://src/SiliconLife.App/Web/CssBuilder.cs#L27-L89)
- [JsBuilder.cs:472-508](file://src/SiliconLife.App/Web/JsBuilder.cs#L472-L508)
- [ISkin.cs:70-98](file://src/SiliconLife.App/Web/ISkin.cs#L70-L98)
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)