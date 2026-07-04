# Styling System

<cite>
**Referenced Files in This Document**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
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
This document explains the CSS styling system and skin architecture used by the web UI. It covers:
- Programmatic CSS generation via CssBuilder
- Skin abstraction through ISkin and runtime management via SkinManager
- Built-in skins (Admin, Light, High Contrast, Dev)
- How to create custom skins and apply styles to components
- Responsive design patterns using media queries
- Optimization strategies for large applications

The system is designed for clarity, extensibility, and performance, enabling theme-driven rendering with minimal overhead.

## Project Structure
The styling system lives under the Web layer and integrates with the HTML builder and JavaScript builder to produce complete pages per skin.

```mermaid
graph TB
subgraph "Web Layer"
A["ISkin.cs<br/>Interface + SkinManager"]
B["CssBuilder.cs<br/>Programmatic CSS"]
C["H.cs<br/>HTML Builder"]
D["JsBuilder.cs<br/>JS AST Builder"]
E["Skins/*<br/>Built-in Skins"]
F["InitController.cs<br/>Uses SkinManager"]
end
A --> B
A --> C
A --> D
E --> A
F --> A
F --> E
C --> B
C --> D
```

**Diagram sources**
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [CssBuilder.cs:1-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L192)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [JsBuilder.cs:1-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L527)
- [AdminSkin.cs:1-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L1-L359)
- [LightSkin.cs:1-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L1-L137)
- [HighContrastSkin.cs:1-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L1-L138)
- [DevSkin.cs:1-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L1-L270)
- [InitController.cs:1-35](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L1-L35)

**Section sources**
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [CssBuilder.cs:1-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L192)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [JsBuilder.cs:1-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L527)
- [AdminSkin.cs:1-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L1-L359)
- [LightSkin.cs:1-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L1-L137)
- [HighContrastSkin.cs:1-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L1-L138)
- [DevSkin.cs:1-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L1-L270)
- [InitController.cs:1-35](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L1-L35)

## Core Components
- CssBuilder: Fluent API to build CSS strings programmatically, including variables, selectors, nested blocks, media queries, keyframes, and inline style fragments.
- ISkin: Defines a skin’s identity, preview metadata, theme variables, layout rendering, error page rendering, custom styles, and optional scripts.
- SkinManager: Registers and discovers skins, resolves active skin from configuration, and exposes available skins.
- H: HTML builder that can embed CssBuilder output as <style> content and supports inline styles via CssBuilder.BuildInline().
- JsBuilder: Type-safe JS AST builder used by skins to inject small scripts when needed.

Key responsibilities:
- Theme variables are emitted as :root CSS variables for consistent theming across components.
- Each skin composes its own base styles and component-level overrides.
- Layouts wrap application content and inject styles/scripts produced by the skin.

**Section sources**
- [CssBuilder.cs:1-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L192)
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [JsBuilder.cs:1-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L527)

## Architecture Overview
The skin system separates visual appearance (skin) from structure (layout) and behavior (scripts). Skins provide:
- Theme variables (CSS custom properties)
- Base and component styles
- Optional scripts
- Page layout wrappers

At runtime, controllers or views request the active skin via SkinManager and render the page using the skin’s layout method.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Controller as "InitController"
participant Manager as "SkinManager"
participant Skin as "ISkin Implementation"
participant Html as "H Builder"
participant Css as "CssBuilder"
participant Js as "JsBuilder"
Client->>Controller : GET /init
Controller->>Manager : GetSkin()
Manager-->>Controller : ISkin instance
Controller->>Skin : RenderLayout(content)
Skin->>Css : GetThemeVariables()
Skin->>Css : GetCustomStyles()
Skin->>Js : GetScripts()
Skin->>Html : Build HTML with <style> and <script>
Html-->>Client : HTML response
```

**Diagram sources**
- [InitController.cs:1-35](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L1-L35)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [AdminSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L44-L56)
- [CssBuilder.cs:129-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L129-L149)
- [JsBuilder.cs:318-328](file://src/SiliconLife.App/Web/JsBuilder.cs#L318-L328)
- [H.cs:118-121](file://src/SiliconLife.App/Web/H.cs#L118-L121)

## Detailed Component Analysis

### CssBuilder: Programmatic CSS Generation
- Variables: WithVariable adds CSS custom properties at :root.
- Selectors and nesting: Selector/EndSelector manage indentation and block boundaries; Media/EndMedia support responsive rules; Keyframes enables animations.
- Inline styles: InlineProperty collects name/value pairs; BuildInline produces a single style attribute string; MergeInlineFrom allows composition.
- Output: ToString/Build emits the full CSS, including :root variables if any.

Complexity:
- Building CSS is O(n) in the number of calls (selectors, properties, media blocks).
- Memory usage scales linearly with generated size.

Optimization opportunities:
- Reuse shared CssBuilder instances for common parts (e.g., base reset).
- Avoid excessive nesting; prefer flat selectors where possible.
- Use BuildInline only when necessary; prefer <style> blocks for bulk rules.

**Section sources**
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)

### ISkin and SkinManager: Abstraction and Discovery
- ISkin members:
  - Code, Name, PreviewInfo for identification and UI previews
  - GetThemeVariables returns a CssBuilder with :root variables
  - RenderLayout wraps application content
  - RenderErrorPage renders error pages
  - GetCustomStyles provides additional CSS beyond variables
  - GetScripts returns JsSyntax for theme-specific interactions
- SkinManager:
  - RegisterSkin and DiscoverSkins enable registration and reflection-based discovery
  - GetSkin(code) and GetSkin() resolve current skin from configuration
  - GetAvailableSkins and GetSkinName expose metadata

Design notes:
- Skins are stateless and instantiated on demand.
- PreviewInfo drives the skin selector UI with color swatches and descriptions.

**Section sources**
- [ISkin.cs:19-174](file://src/SiliconLife.App/Web/ISkin.cs#L19-L174)

### Built-in Skins

#### AdminSkin
- Purpose: Enterprise console look-and-feel with comprehensive component styles (buttons, cards, badges, tables, sidebar, tabs, avatars, etc.).
- Highlights:
  - Extensive component selectors and variable set
  - Provides both theme variables and detailed component styles
  - Error page layout included

**Section sources**
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

#### LightSkin
- Purpose: Clean light office theme optimized for readability.
- Highlights:
  - Minimal but effective variable set
  - Base styles and error page layout
  - Suitable for content-heavy interfaces

**Section sources**
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)

#### HighContrastSkin
- Purpose: Accessibility-focused high contrast theme.
- Highlights:
  - Strong contrast colors and thicker borders
  - Larger font sizes and line-height for legibility
  - Emphasized interactive elements

**Section sources**
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)

#### DevSkin
- Purpose: Developer-oriented dark theme with monospace fonts and compact UI.
- Highlights:
  - Dark palette with accent highlights
  - Component styles tailored for dev workflows (badges, status dots, list items)
  - Includes chat bubble variants and progress indicators

**Section sources**
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)

Note: There is no separate DarkSkin class in the repository; DevSkin serves as the primary dark developer theme.

### Integration with HTML and Scripts
- H.PageElement builds the root HTML structure.
- H.Style accepts a CssBuilder and outputs a <style> block containing the built CSS.
- H.Script accepts a JsSyntax and outputs a <script> block.
- H.Style(CssBuilder) also supports inline styles via CssBuilder.BuildInline().

```mermaid
classDiagram
class ISkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(H content) H
+RenderErrorPage(H message) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class AdminSkin
class LightSkin
class HighContrastSkin
class DevSkin
class CssBuilder {
+WithVariable(name, value) CssBuilder
+Selector(selector) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+Keyframes(name, configure) CssBuilder
+InlineProperty(name, value) CssBuilder
+MergeInlineFrom(other) CssBuilder
+BuildInline() string
+Build() string
}
class H {
+PageElement(title, headChildren, bodyChildren) H
+Style(CssBuilder) H
+Script(JsSyntax) H
}
class SkinManager {
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(string) ISkin?
+GetSkin() ISkin?
+GetAvailableSkins() IEnumerable<string>
+GetSkinName(string) string?
}
AdminSkin ..|> ISkin
LightSkin ..|> ISkin
HighContrastSkin ..|> ISkin
DevSkin ..|> ISkin
ISkin --> CssBuilder : "uses"
ISkin --> H : "renders"
ISkin --> JsSyntax : "optional scripts"
SkinManager --> ISkin : "resolves"
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [AdminSkin.cs:18-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L56)
- [LightSkin.cs:22-60](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L60)
- [HighContrastSkin.cs:22-60](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L60)
- [DevSkin.cs:18-56](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L56)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [H.cs:118-121](file://src/SiliconLife.App/Web/H.cs#L118-L121)

### Creating Custom Skins
Steps:
1. Implement ISkin:
   - Provide Code and Name
   - Define PreviewInfo for the skin selector UI
   - Implement GetThemeVariables to emit :root variables
   - Implement GetCustomStyles for base/component overrides
   - Implement RenderLayout and RenderErrorPage
   - Optionally implement GetScripts for theme-specific behavior
2. Register the skin:
   - Use SkinManager.RegisterSkin(typeof(MySkin))
   - Or call SkinManager.DiscoverSkins(assembly) for auto-discovery
3. Set the active skin:
   - Configure the app config’s WebSkin property so SkinManager.GetSkin() returns your skin

Applying styles to components:
- Use H.Div(...).Class("card") and rely on skin-provided .card styles.
- For dynamic inline styles, use H.Style(CssBuilder.Create().InlineProperty(...).BuildInline()).

Responsive design patterns:
- Use CssBuilder.Media(...) to define breakpoints and override properties inside.
- Combine with flexible layouts (flex/grid) and relative units.

Example references:
- See how skins compose styles and inject them into the page via H.Style and H.Script.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [AdminSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L44-L56)
- [LightSkin.cs:48-60](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L48-L60)
- [HighContrastSkin.cs:48-60](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L48-L60)
- [DevSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L44-L56)
- [H.cs:118-121](file://src/SiliconLife.App/Web/H.cs#L118-L121)
- [CssBuilder.cs:75-89](file://src/SiliconLife.App/Web/CssBuilder.cs#L75-L89)

## Dependency Analysis
- Skins depend on CssBuilder and JsBuilder to generate CSS/JS.
- Skins depend on H to construct HTML responses.
- Controllers depend on SkinManager to obtain the active skin.
- SkinManager depends on configuration to determine the active skin code.

```mermaid
graph LR
InitController["InitController.cs"] --> SkinManager["SkinManager (ISkin.cs)"]
SkinManager --> AdminSkin["AdminSkin.cs"]
SkinManager --> LightSkin["LightSkin.cs"]
SkinManager --> HighContrastSkin["HighContrastSkin.cs"]
SkinManager --> DevSkin["DevSkin.cs"]
AdminSkin --> CssBuilder["CssBuilder.cs"]
LightSkin --> CssBuilder
HighContrastSkin --> CssBuilder
DevSkin --> CssBuilder
AdminSkin --> H["H.cs"]
LightSkin --> H
HighContrastSkin --> H
DevSkin --> H
AdminSkin --> JsBuilder["JsBuilder.cs"]
LightSkin --> JsBuilder
HighContrastSkin --> JsBuilder
DevSkin --> JsBuilder
```

**Diagram sources**
- [InitController.cs:1-35](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L1-L35)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AdminSkin.cs:18-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L56)
- [LightSkin.cs:22-60](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L60)
- [HighContrastSkin.cs:22-60](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L60)
- [DevSkin.cs:18-56](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L56)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [H.cs:118-121](file://src/SiliconLife.App/Web/H.cs#L118-L121)
- [JsBuilder.cs:318-328](file://src/SiliconLife.App/Web/JsBuilder.cs#L318-L328)

**Section sources**
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [InitController.cs:1-35](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L1-L35)

## Performance Considerations
- Prefer CSS variables for theming to minimize reflows and avoid duplicating values.
- Keep skin CSS concise; avoid overly deep nesting and redundant selectors.
- Use CssBuilder.Media sparingly; group related rules to reduce duplication.
- Minify and cache CSS/JS in production:
  - Strip comments and whitespace before sending responses.
  - Cache static assets with appropriate headers.
- Reduce script payload:
  - Only include essential logic in GetScripts.
  - Defer non-critical scripts.
- Avoid heavy inline styles; prefer classes and CSS variables.
- For large apps, consider splitting styles into modules and loading only what’s needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Active skin not applied:
  - Ensure the skin is registered via SkinManager.RegisterSkin or discovered via DiscoverSkins.
  - Verify the configuration’s WebSkin matches the skin’s Code.
- Styles not visible:
  - Confirm the skin’s RenderLayout includes H.Style(GetCustomStyles() + GetThemeVariables().Build()).
  - Check that component classes match those defined in the skin’s styles.
- Responsive rules not taking effect:
  - Validate CssBuilder.Media conditions and ensure EndMedia is called.
- Inline styles missing:
  - Use H.Style(CssBuilder.Create().InlineProperty(...).BuildInline()) on the element.

**Section sources**
- [ISkin.cs:155-162](file://src/SiliconLife.App/Web/ISkin.cs#L155-L162)
- [AdminSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L44-L56)
- [LightSkin.cs:48-60](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L48-L60)
- [HighContrastSkin.cs:48-60](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L48-L60)
- [DevSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L44-L56)
- [CssBuilder.cs:109-128](file://src/SiliconLife.App/Web/CssBuilder.cs#L109-L128)

## Conclusion
The styling system combines a fluent CSS generator, a clean skin abstraction, and an HTML/JS builder to deliver flexible, themeable UIs. Built-in skins demonstrate different design intents, while the interface and manager make it straightforward to add new themes and switch between them at runtime. By following the recommended practices—using CSS variables, keeping styles modular, and optimizing payloads—you can maintain a performant and accessible interface even in large applications.