# Skin System & UI Customization

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [SkinManager.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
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
This document explains the skin system and UI customization framework used by the web UI. It covers the ISkin interface contract, skin registration mechanisms, theme application patterns, and the built-in skins (AdminSkin, ChatSkin, CreativeSkin, DevSkin). It also documents CSS/JS asset management, template inheritance, responsive design, and practical guidance for creating custom skins, overriding default styles, implementing dark/light themes, and maintaining consistency across screen sizes. Finally, it addresses skin switching mechanisms, user preference persistence, and performance considerations for asset loading.

## Project Structure
The skin system is centered around a small set of core abstractions and implementations:
- ISkin defines the skin contract and rendering APIs
- SkinManager handles discovery and instantiation of skins
- CssBuilder and JsBuilder provide fluent builders for CSS and JavaScript
- H provides a lightweight HTML builder used by skins and controllers
- Built-in skins implement the ISkin contract with distinct themes
- InitController integrates skin selection into the initialization flow
- Program initializes the SkinManager and registers skins at startup
- DefaultConfigData persists the chosen skin

```mermaid
graph TB
subgraph "Web Layer"
ISkin["ISkin<br/>interface"]
SkinManager["SkinManager<br/>discovery & registry"]
CssBuilder["CssBuilder<br/>CSS generator"]
JsBuilder["JsBuilder<br/>JS AST builder"]
H["H<br/>HTML builder"]
end
subgraph "Built-in Skins"
AdminSkin["AdminSkin"]
ChatSkin["ChatSkin"]
CreativeSkin["CreativeSkin"]
DevSkin["DevSkin"]
end
subgraph "Integration"
InitController["InitController<br/>skin selector UI"]
Program["Program<br/>startup & DI"]
Config["DefaultConfigData<br/>WebSkin persistence"]
end
ISkin --> AdminSkin
ISkin --> ChatSkin
ISkin --> CreativeSkin
ISkin --> DevSkin
SkinManager --> ISkin
AdminSkin --> CssBuilder
ChatSkin --> CssBuilder
CreativeSkin --> CssBuilder
DevSkin --> CssBuilder
InitController --> SkinManager
Program --> SkinManager
Program --> InitController
Config --> InitController
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [InitController.cs:19-127](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L127)
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [InitController.cs:19-127](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L127)
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

## Core Components
- ISkin: Defines the skin contract including rendering methods for HTML, error pages, form controls, and theme CSS. Also exposes preview metadata for the skin selector.
- SkinManager: Discovers and registers skins by scanning assemblies, resolves skins by code, and retrieves available skins and names.
- CssBuilder: Fluent builder for CSS with support for variables, selectors, media queries, keyframes, and indentation.
- JsBuilder: Fluent AST builder for JavaScript with typed nodes for expressions, statements, control flow, and DOM-like constructs.
- H: Lightweight HTML builder used to construct pages and widgets, supporting attributes, classes, and nested elements.

Key responsibilities:
- ISkin: Encapsulates presentation logic and theme variables per skin.
- SkinManager: Central registry enabling runtime selection and discovery.
- CssBuilder/JsBuilder: Provide safe, composable asset generation.
- H: Ensures consistent HTML construction across skins and controllers.

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)

## Architecture Overview
The skin system is initialized at application startup, registers built-in skins, and exposes them to the initialization UI. Users select a skin during first-run setup, and the choice is persisted to configuration. Subsequent requests render with the selected skin’s theme and components.

```mermaid
sequenceDiagram
participant User as "User"
participant Browser as "Browser"
participant Program as "Program"
participant Router as "Router"
participant Init as "InitController"
participant SkinMgr as "SkinManager"
participant Config as "DefaultConfigData"
User->>Browser : Open /init
Browser->>Router : GET /init
Router->>Init : Handle()
Init->>SkinMgr : GetAvailableSkins()
Init->>SkinMgr : GetSkin(code)
Init-->>Browser : HTML with skin cards and preview
User->>Browser : Submit skin selection
Browser->>Router : POST /init
Router->>Init : HandlePost()
Init->>Config : Save WebSkin
Init-->>Browser : Redirect to /
Note over Program,SkinMgr : SkinManager is registered in DI container
```

**Diagram sources**
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [InitController.cs:34-49](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L34-L49)
- [InitController.cs:164-217](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L164-L217)
- [InitController.cs:386-398](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L386-L398)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

## Detailed Component Analysis

### ISkin Contract and SkinManager
- ISkin defines:
  - Identity: Code, Name
  - Preview: SkinPreviewInfo with icon, description, and color palette
  - Rendering: RenderHtml, RenderError, Render* helpers for UI components
  - Assets: GetStyles, GetScripts, GetThemeCss
- SkinManager:
  - Discovers skins via reflection and registers them by Code
  - Resolves skins by Code or from configuration
  - Exposes available skins and skin names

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
+RenderButton(text, variant, size) H
+RenderInput(placeholder, size, value) H
+RenderTextarea(placeholder, rows) H
+RenderSelect(options, selected) H
+RenderCheckbox(label, isChecked) H
+RenderBadge(text, variant) H
+RenderTag(text) H
+RenderCard(title, content) H
+RenderAvatar(text, size) H
+RenderBubble(text, isMine) H
+RenderSwitch(isChecked) H
+RenderProgress(value, variant) H
+RenderTabs(tabs, activeIndex) H
+RenderListItem(title, subtitle, avatar, active) H
+RenderDivider() H
+RenderCode(code) H
+RenderStatCard(label, value, variant) H
+RenderBreadcrumb(items) H
+RenderTable(headers, rows) H
+RenderPagination(totalPages, currentPage) H
+RenderDropdown(triggerText, items) H
+RenderStatusIndicator(status) H
+RenderQuote(text) H
+RenderInspirationCard(icon, text) H
+GetThemeCss() CssBuilder
}
class SkinManager {
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(type) void
+DiscoverSkins(assembly) void
+GetSkin(code) ISkin?
+GetSkin() ISkin?
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class SkinPreviewInfo {
+string Icon
+string Description
+string BackgroundColor
+string CardColor
+string AccentColor
+string TextColor
+string BorderColor
}
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
ISkin <|.. CreativeSkin
ISkin <|.. DevSkin
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:21-41](file://src/SiliconLife.Default/Web/ISkin.cs#L21-L41)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

### CSS/JS Asset Management
- CssBuilder:
  - Variables via :root
  - Nested selectors with indentation
  - Media queries and keyframes
  - Font-face declarations
- JsBuilder:
  - Typed AST nodes for expressions, statements, control flow
  - Safe string escaping and property access
  - Functional composition via callbacks

```mermaid
flowchart TD
Start(["Generate Styles"]) --> Var["Define CSS Variables"]
Var --> Selectors["Define Selectors"]
Selectors --> Media["Optional: Media Queries"]
Media --> Keyframes["Optional: Keyframes"]
Keyframes --> Build["ToString()"]
Build --> Output["Emit CSS"]
Start2(["Generate Scripts"]) --> AST["Compose AST Nodes"]
AST --> BuildJS["Build()"]
BuildJS --> OutputJS["Emit JS"]
```

**Diagram sources**
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

**Section sources**
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

### Template Inheritance and Rendering
- H provides a fluent API to build HTML elements, attributes, classes, and nested structures.
- Skins render pages by composing H elements and injecting styles/scripts generated by CssBuilder/JsBuilder.
- Error pages and main layouts are constructed consistently across skins.

```mermaid
sequenceDiagram
participant Skin as "ISkin"
participant H as "H"
participant CSS as "CssBuilder"
participant JS as "JsBuilder"
Skin->>CSS : GetStyles()
Skin->>JS : GetScripts()
Skin->>H : RenderHtml(content)
H-->>Skin : H element tree
Skin->>H : RenderError(message)
H-->>Skin : H element tree
```

**Diagram sources**
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [AdminSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L32-L63)
- [ChatSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L32-L63)
- [CreativeSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L32-L63)
- [DevSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L32-L63)

**Section sources**
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [AdminSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L32-L63)
- [ChatSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L32-L63)
- [CreativeSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L32-L63)
- [DevSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L32-L63)

### Built-in Skins

#### AdminSkin
- Purpose: Classic dashboard theme with neutral backgrounds and primary accents.
- Styling approach: Uses a light-to-neutral palette with blue accents; emphasizes cards and tables with subtle borders and shadows.
- Components: Buttons, inputs, selects, badges, tags, cards, avatars, bubbles, switches, progress bars, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, inspiration cards.
- Theme CSS: Defines variables for backgrounds, borders, text, and accent colors; applies consistent spacing and typography.

**Section sources**
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

#### ChatSkin
- Purpose: Modern dark blue theme suitable for chat interfaces.
- Styling approach: Dark primary background with blue accents; card-based layout with muted secondary tones.
- Components: Similar to AdminSkin but adapted to dark theme with appropriate contrast and readability.
- Theme CSS: Defines dark theme variables and component styles.

**Section sources**
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

#### CreativeSkin
- Purpose: Warm artistic theme with serif fonts and elevated card designs.
- Styling approach: Warm color palette with rounded corners, soft shadows, and elevated cards; emphasizes typography and spacing.
- Components: Buttons with hover effects, inputs with focus states, cards with elevated design, badges, tags, avatars, bubbles, switches, progress bars, tabs, list items, inspiration cards, quotes.
- Theme CSS: Extensive use of gradients, transitions, and elevated card styles.

**Section sources**
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)

#### DevSkin
- Purpose: Geek dark theme optimized for developers.
- Styling approach: Monospace fonts, compact components, high contrast, and minimal borders; includes developer-centric UI elements.
- Components: Buttons, inputs, selects, cards, badges, avatars, bubbles, switches, progress bars, tabs, list items, status indicators.
- Theme CSS: Compact spacing, monospace typography, and developer-friendly color scheme.

**Section sources**
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)

### Skin Registration and Discovery
- At startup, Program creates a SkinManager and discovers skins in the assembly containing SkinManager.
- Skins are registered by their Code property; SkinManager exposes GetSkin(code) and GetAvailableSkins().
- During initialization, InitController lists available skins and renders a skin selector UI.

```mermaid
sequenceDiagram
participant Program as "Program"
participant Locator as "ServiceLocator"
participant SkinMgr as "SkinManager"
participant Assembly as "Assembly"
participant Init as "InitController"
Program->>SkinMgr : new SkinManager()
Program->>SkinMgr : DiscoverSkins(Assembly)
SkinMgr->>Assembly : GetTypes()
Assembly-->>SkinMgr : Types implementing ISkin
SkinMgr-->>Program : Registered skins
Program->>Locator : Register(SkinManager)
Init->>SkinMgr : GetAvailableSkins()
Init->>SkinMgr : GetSkin(code)
```

**Diagram sources**
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [SkinManager.cs:106-115](file://src/SiliconLife.Default/Web/ISkin.cs#L106-L115)
- [InitController.cs:164-217](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L164-L217)

**Section sources**
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [SkinManager.cs:106-115](file://src/SiliconLife.Default/Web/ISkin.cs#L106-L115)
- [InitController.cs:164-217](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L164-L217)

### Skin Selection and Persistence
- InitController builds a skin selector UI, collects the chosen skin code, and posts it back to /init.
- On POST, InitController saves the WebSkin value to DefaultConfigData and redirects to the home page (/).
- Subsequent requests render with the selected skin’s theme and components.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Init as "InitController"
participant Config as "DefaultConfigData"
Browser->>Init : GET /init
Init-->>Browser : HTML with skin cards
Browser->>Init : POST /init (webSkin)
Init->>Config : Save WebSkin
Init-->>Browser : Redirect /
```

**Diagram sources**
- [InitController.cs:34-49](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L34-L49)
- [InitController.cs:386-398](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L386-L398)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

**Section sources**
- [InitController.cs:34-49](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L34-L49)
- [InitController.cs:386-398](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L386-L398)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

### Responsive Design Implementation
- Skins define media queries and grid layouts to adapt to smaller screens.
- Example: Skin selector grid adjusts to two columns on small screens.
- Components adjust padding, font sizes, and spacing for mobile devices.

**Section sources**
- [InitController.cs:864-868](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L864-L868)
- [CreativeSkin.cs:562-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L562-L562)

### Practical Examples

#### Creating a Custom Skin
- Implement ISkin and provide:
  - Code and Name
  - PreviewInfo with icon, description, and color palette
  - RenderHtml, RenderError, and Render* methods
  - GetStyles and GetThemeCss using CssBuilder
  - GetScripts using JsBuilder (optional)
- Register the skin:
  - DiscoverSkins(Assembly) automatically registers all ISkin implementations
  - Alternatively, call RegisterSkin(Type) manually

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:93-115](file://src/SiliconLife.Default/Web/ISkin.cs#L93-L115)
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

#### Overriding Default Styles
- Override GetStyles to customize base styles and typography.
- Override GetThemeCss to redefine color variables and component styles.
- Use CssBuilder.WithVariable to centralize theme tokens.

**Section sources**
- [AdminSkin.cs:65-99](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L65-L99)
- [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566)
- [ChatSkin.cs:65-108](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L65-L108)
- [ChatSkin.cs:341-358](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L341-L358)
- [CreativeSkin.cs:65-99](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L65-L99)
- [CreativeSkin.cs:337-560](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L337-L560)
- [DevSkin.cs:65-99](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L65-L99)
- [DevSkin.cs:330-480](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L330-L480)

#### Implementing Dark/Light Themes
- Define CSS variables for backgrounds, borders, text, and accents.
- Provide separate GetThemeCss for each theme variant.
- Use media queries to detect user preference and apply appropriate theme.

**Section sources**
- [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566)
- [ChatSkin.cs:341-358](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L341-L358)
- [CreativeSkin.cs:337-560](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L337-L560)
- [DevSkin.cs:330-480](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L330-L480)

#### Maintaining Consistency Across Screen Sizes
- Use CssBuilder.Media to define responsive breakpoints.
- Apply grid layouts, flexible spacing, and scalable typography.
- Ensure interactive elements remain usable on touch devices.

**Section sources**
- [InitController.cs:864-868](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L864-L868)
- [CreativeSkin.cs:562-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L562-L562)

## Dependency Analysis
- Program depends on Router and ServiceLocator to register SkinManager and expose it to controllers.
- InitController depends on SkinManager to enumerate and resolve skins.
- Skins depend on CssBuilder/JsBuilder/H for rendering and theming.
- DefaultConfigData persists the selected skin.

```mermaid
graph LR
Program["Program"] --> Router["Router"]
Program --> SkinMgr["SkinManager"]
InitController["InitController"] --> SkinMgr
SkinMgr --> ISkin["ISkin"]
ISkin --> CssBuilder["CssBuilder"]
ISkin --> JsBuilder["JsBuilder"]
ISkin --> H["H"]
InitController --> Config["DefaultConfigData"]
```

**Diagram sources**
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [InitController.cs:19-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L32)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

**Section sources**
- [Program.cs:159-170](file://src/SiliconLife.Default/Program.cs#L159-L170)
- [InitController.cs:19-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L32)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)

## Performance Considerations
- Asset generation:
  - CssBuilder and JsBuilder compose strings efficiently; avoid excessive re-computation by caching results where appropriate.
- Rendering:
  - H.Build performs recursive traversal; keep component trees shallow and avoid unnecessary nesting.
- Startup:
  - Skin discovery scans assemblies; limit to known assemblies to reduce reflection overhead.
- Persistence:
  - Persisting WebSkin avoids repeated lookups; ensure minimal IO on hot paths.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Skin not appearing in selector:
  - Verify the skin type implements ISkin and is not abstract.
  - Ensure DiscoverSkins scanned the correct assembly.
- Incorrect skin applied:
  - Confirm WebSkin in DefaultConfigData matches the intended skin Code.
  - Check SkinManager.GetSkin() resolution order and fallback behavior.
- Styles not taking effect:
  - Ensure GetThemeCss variables are defined before selectors that use them.
  - Verify CssBuilder.ToString() emits :root variables and selectors in the correct order.
- JavaScript errors:
  - Validate JsBuilder AST nodes and ensure proper escaping of strings and identifiers.

**Section sources**
- [SkinManager.cs:93-115](file://src/SiliconLife.Default/Web/ISkin.cs#L93-L115)
- [DefaultConfigData.cs:100-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L100-L104)
- [CssBuilder.cs:107-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L107-L127)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

## Conclusion
The skin system provides a clean, extensible framework for UI customization. By adhering to the ISkin contract, leveraging CssBuilder/JsBuilder for assets, and using SkinManager for discovery and selection, teams can implement consistent, themeable experiences. Built-in skins demonstrate distinct approaches—classic dashboards, modern dark themes, artistic elevations, and developer-focused compactness—while the initialization flow ensures user preferences are captured and persisted. With responsive design patterns and careful asset generation, the system scales across devices and use cases.