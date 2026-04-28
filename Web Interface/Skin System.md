# Skin System

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [SkinManager.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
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
This document describes the skin system that powers visual customization and theming for the web interface. It covers the ISkin interface contract, the skin registration and discovery mechanism, the theme application pipeline, and the built-in skin implementations. It also documents the CSS and JavaScript asset management infrastructure, including how assets are generated, bundled, and applied to views. Practical examples demonstrate skin customization, theme switching, and styling visual components. Finally, it addresses inheritance patterns, override mechanisms, integration with view rendering, responsive design, accessibility, and cross-browser compatibility considerations.

## Project Structure
The skin system is centered around a small set of cohesive components:
- ISkin interface and SkinManager for registration and retrieval
- Built-in skin implementations for distinct user experiences
- Asset builders for CSS and JavaScript generation
- HTML builder for constructing pages and components
- Integration points in the web host and router for runtime selection and application

```mermaid
graph TB
subgraph "Skin System"
ISkin["ISkin Interface"]
SM["SkinManager"]
Admin["AdminSkin"]
Chat["ChatSkin"]
Creative["CreativeSkin"]
Dev["DevSkin"]
end
subgraph "Asset Builders"
CSSB["CssBuilder"]
JSB["JsBuilder"]
H["H (HTML Builder)"]
end
subgraph "Web Integration"
Router["Router"]
InitCtrl["InitController"]
Program["Program"]
Host["WebHost"]
end
ISkin --> Admin
ISkin --> Chat
ISkin --> Creative
ISkin --> Dev
Admin --> CSSB
Chat --> CSSB
Creative --> CSSB
Dev --> CSSB
Admin --> JSB
Chat --> JSB
Creative --> JSB
Dev --> JSB
Admin --> H
Chat --> H
Creative --> H
Dev --> H
Program --> SM
Program --> Router
InitCtrl --> SM
Router --> InitCtrl
Host --> Router
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)

**Section sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)

## Core Components
- ISkin: Defines the skin contract for rendering HTML, error pages, components, and providing CSS/JS assets.
- SkinManager: Discovers and registers skin implementations, resolves skins by code, and exposes available skins.
- Built-in skins: AdminSkin, ChatSkin, CreativeSkin, and DevSkin implement ISkin with distinct themes and component styles.
- Asset builders: CssBuilder generates CSS with variables, selectors, media queries, and keyframes; JsBuilder composes JavaScript syntax safely and declaratively.
- HTML builder: H constructs DOM-like structures for pages and components, supporting attributes, classes, and nested content.

Key responsibilities:
- ISkin: Rendering pipeline, component primitives, and theme CSS generation.
- SkinManager: Registration/discovery, lookup, and default skin resolution.
- CssBuilder/JsBuilder: Centralized asset generation with composability and safety.
- H: Declarative HTML construction for views and pages.

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

## Architecture Overview
The skin system integrates with the web framework at startup and during initialization. The Program creates a SkinManager, discovers skins, and registers them in the service locator. The InitController renders the initialization form and allows users to choose a skin. The selected skin’s CSS and JS are injected into the page, and the skin’s rendering methods are used to build UI components consistently.

```mermaid
sequenceDiagram
participant User as "User Browser"
participant Program as "Program"
participant Router as "Router"
participant Init as "InitController"
participant SM as "SkinManager"
participant Skin as "ISkin Implementation"
User->>Program : Launch app
Program->>SM : new SkinManager()
Program->>SM : DiscoverSkins(assembly)
Program->>Router : RegisterControllers()
User->>Router : GET /init
Router->>Init : HandleRequest()
Init->>SM : GetAvailableSkins()
Init->>SM : GetSkin(selectedCode)
SM-->>Init : ISkin instance
Init->>Skin : RenderHtml(content)
Skin-->>Init : H (HTML)
Init-->>User : Rendered page with skin CSS/JS
```

**Diagram sources**
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [InitController.cs:38-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L137)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

## Detailed Component Analysis

### ISkin Interface and SkinManager
- ISkin defines:
  - Identity: Code and Name
  - PreviewInfo: Icon, description, and color palette for the skin selector
  - Rendering: RenderHtml, RenderError, and a suite of component renderers (buttons, inputs, badges, cards, avatars, bubbles, switches, progress bars, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, inspiration cards)
  - Assets: GetStyles (global CSS), GetScripts (JavaScript), and GetThemeCss (theme variables and component styles)
- SkinManager:
  - Registers skins by type, validates ISkin implementation
  - Discovers skins via reflection in an assembly
  - Resolves skins by code or by default configuration
  - Exposes available skins and skin names

Implementation highlights:
- Strong typing via generic activator to instantiate skins
- Safe dictionary-based lookup for skins and names
- Default skin resolution from configuration

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

### Built-in Skin Implementations
Each skin implements ISkin with a cohesive theme and component styling:

- AdminSkin
  - Classic dashboard theme with light backgrounds and blue accents
  - Provides comprehensive component styling including buttons, inputs, cards, stats, tables, pagination, dropdowns, and status indicators
  - Uses semantic class names and CSS variables for consistent theming

- ChatSkin
  - Modern dark blue theme optimized for conversational UI
  - Emphasizes bubbles, status indicators, and subtle borders
  - Includes hover and focus states for interactive elements

- CreativeSkin
  - Warm artistic theme with serif fonts and elevated card designs
  - Features rounded corners, soft shadows, and gradient progress bars
  - Includes specialized styling for quotes and inspiration cards

- DevSkin
  - Geometric dark theme tailored for developers
  - Uses monospace fonts and compact component sizes
  - Optimizes readability and keyboard-friendly interactions

All skins share a common rendering contract and asset pipeline, enabling consistent behavior across themes.

**Section sources**
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)

### CSS and JavaScript Asset Management
- CssBuilder
  - Fluent API for generating CSS with variables, selectors, properties, comments, media queries, and keyframes
  - Supports nested selectors via a stack and indentation
  - Emits a single concatenated stylesheet string
- JsBuilder
  - Declarative JavaScript syntax tree with typed nodes for expressions, statements, control flow, and function definitions
  - Prevents unsafe string concatenation and supports escaping and formatting
  - Provides helpers for common constructs (objects, arrays, conditionals, loops, calls)

Asset application:
- Skins return CssBuilder instances from GetStyles and GetThemeCss
- Skins return JsSyntax from GetScripts
- Pages constructed via H embed these assets into <style> and <script> tags

```mermaid
classDiagram
class ISkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+H RenderHtml(content)
+H RenderError(message)
+CssBuilder GetStyles()
+JsSyntax GetScripts()
+H RenderButton(...)
+H RenderInput(...)
+H RenderTextarea(...)
+H RenderSelect(options, selected)
+H RenderCheckbox(label, isChecked)
+H RenderBadge(text, variant)
+H RenderTag(text)
+H RenderCard(title, content)
+H RenderAvatar(text, size)
+H RenderBubble(text, isMine)
+H RenderSwitch(isChecked)
+H RenderProgress(value, variant)
+H RenderTabs(tabs, activeIndex)
+H RenderListItem(title, subtitle, avatar, active)
+H RenderDivider()
+H RenderCode(code)
+H RenderStatCard(label, value, variant)
+H RenderBreadcrumb(items)
+H RenderTable(headers, rows)
+H RenderPagination(totalPages, currentPage)
+H RenderDropdown(triggerText, items)
+H RenderStatusIndicator(status)
+H RenderQuote(text)
+H RenderInspirationCard(icon, text)
+CssBuilder GetThemeCss()
}
class SkinManager {
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code) ISkin?
+GetSkin() ISkin?
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class CssBuilder {
+Create() CssBuilder
+WithVariable(name, value) CssBuilder
+Selector(selector) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Comment(text) CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+FontFace(fontFamily, source) CssBuilder
+Keyframes(name, configure) CssBuilder
+Build() string
}
class JsSyntax {
+Build() string
+Prop(property) JsPropAccess
+Call(method, args) JsCall
+Index(index) JsIndex
+Op(op, right) JsBinOp
+Not() JsUnaryOp
}
class H {
+Div(children) H
+Span(children) H
+Button(children) H
+InputText(...) H
+Select(...) H
+Table(...) H
+PageElement(title, head, body) H
+Build() string
}
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
ISkin <|.. CreativeSkin
ISkin <|.. DevSkin
SkinManager --> ISkin : "instantiates"
AdminSkin --> CssBuilder : "returns"
ChatSkin --> CssBuilder : "returns"
CreativeSkin --> CssBuilder : "returns"
DevSkin --> CssBuilder : "returns"
AdminSkin --> JsSyntax : "returns"
ChatSkin --> JsSyntax : "returns"
CreativeSkin --> JsSyntax : "returns"
DevSkin --> JsSyntax : "returns"
AdminSkin --> H : "renders"
ChatSkin --> H : "renders"
CreativeSkin --> H : "renders"
DevSkin --> H : "renders"
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

### Theme Application Process
- Startup: Program initializes SkinManager and registers it in the service locator
- Discovery: SkinManager discovers all ISkin implementations in its assembly
- Selection: InitController builds the skin selector and injects skin metadata into the page
- Rendering: Selected skin’s RenderHtml and component renderers are used to construct pages and components
- Assets: Skin CSS and JS are embedded into the page via H

```mermaid
sequenceDiagram
participant Program as "Program"
participant SM as "SkinManager"
participant Router as "Router"
participant Init as "InitController"
participant Skin as "ISkin"
participant Page as "H"
Program->>SM : DiscoverSkins(assembly)
Router->>Init : HandleRequest()
Init->>SM : GetAvailableSkins()
Init->>SM : GetSkin(selectedCode)
SM-->>Init : ISkin
Init->>Skin : GetStyles()
Init->>Skin : GetThemeCss()
Init->>Skin : GetScripts()
Init->>Skin : RenderHtml(Page)
Skin-->>Init : H
Init-->>Router : RenderHtml(H)
```

**Diagram sources**
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [InitController.cs:38-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L137)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

### Practical Examples

- Skin customization
  - Extend ISkin to define new component renderers and theme CSS
  - Use CssBuilder.WithVariable to introduce theme tokens and CssBuilder.Selector to apply styles
  - Return assets from GetStyles and GetThemeCss for consistent application

- Theme switching
  - During initialization, the InitController reads the selected skin code and persists it to configuration
  - On subsequent requests, SkinManager.GetSkin() resolves the configured skin
  - The skin’s assets are injected into the page automatically

- Visual component styling
  - Use Skin.RenderButton, RenderInput, RenderCard, RenderAvatar, RenderBubble, RenderSwitch, RenderProgress, RenderTabs, RenderListItem, RenderDivider, RenderCode, RenderStatCard, RenderBreadcrumb, RenderTable, RenderPagination, RenderDropdown, RenderStatusIndicator, RenderQuote, and RenderInspirationCard
  - Override or extend styles by adding new CSS rules in GetThemeCss with appropriate selectors and variables

- Responsive design
  - Use CssBuilder.Media to define breakpoints and adjust component layouts
  - Prefer relative units and flexible grids for adaptability

- Accessibility and cross-browser compatibility
  - Ensure sufficient color contrast using theme variables
  - Validate keyboard navigation and focus styles in GetThemeCss
  - Keep CSS vendor prefixes minimal; rely on modern browser support where possible

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [InitController.cs:428-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L428-L441)
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [CssBuilder.cs:73-87](file://src/SiliconLife.Default/Web/CssBuilder.cs#L73-L87)

## Dependency Analysis
The skin system exhibits low coupling and high cohesion:
- ISkin decouples rendering logic from asset generation
- SkinManager centralizes discovery and lookup, reducing coupling in controllers
- CssBuilder and JsBuilder encapsulate asset generation concerns
- H provides a unified way to assemble pages and components

```mermaid
graph LR
ISkin --> AdminSkin
ISkin --> ChatSkin
ISkin --> CreativeSkin
ISkin --> DevSkin
SkinManager --> ISkin
InitController --> SkinManager
InitController --> ISkin
AdminSkin --> CssBuilder
ChatSkin --> CssBuilder
CreativeSkin --> CssBuilder
DevSkin --> CssBuilder
AdminSkin --> JsBuilder
ChatSkin --> JsBuilder
CreativeSkin --> JsBuilder
DevSkin --> JsBuilder
AdminSkin --> H
ChatSkin --> H
CreativeSkin --> H
DevSkin --> H
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)

**Section sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)

## Performance Considerations
- Asset generation
  - CssBuilder and JsBuilder use StringBuilder and efficient concatenation; keep selector nesting shallow to minimize indentation overhead
  - Avoid excessive media queries and keyframes; consolidate where possible
- Runtime rendering
  - Skin rendering methods compose H nodes; prefer batching component creation where feasible
- Caching
  - Consider caching computed CSS/JS per skin and configuration to reduce repeated generation
- Minification
  - The current implementation does not include minification; integrate a post-processing step if needed for production deployments

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Skin not appearing in selector
  - Ensure the skin type implements ISkin and is discoverable by SkinManager.DiscoverSkins
  - Verify the skin’s Code and Name are set correctly
- Incorrect theme application
  - Confirm GetStyles and GetThemeCss return consistent CSS variable names
  - Check that H embeds the skin’s CSS and JS into the page
- Component rendering anomalies
  - Inspect the skin’s component renderer methods for proper class names and attributes
  - Validate CSS selectors match rendered class names
- Initialization failures
  - Verify Program registers SkinManager and Router in the service locator
  - Ensure InitController retrieves SkinManager from the service locator

**Section sources**
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [Program.cs:189-244](file://src/SiliconLife.Default/Program.cs#L189-L244)
- [InitController.cs:38-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L137)

## Conclusion
The skin system provides a robust, extensible foundation for visual customization and theming. Through ISkin, SkinManager, and the asset builders, it enables consistent rendering, easy theme switching, and maintainable styling. The built-in skins demonstrate distinct design philosophies suitable for different user scenarios. By leveraging the provided APIs and following the recommended practices, developers can extend the system with new skins and refine the visual experience across devices and accessibility needs.