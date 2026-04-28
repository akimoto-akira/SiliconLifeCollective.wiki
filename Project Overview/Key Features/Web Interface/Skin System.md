# Skin System

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
The Skin System provides a flexible theming framework for the web interface, enabling runtime selection of visual themes and consistent UI component rendering across the application. It defines a unified interface for skin implementations, manages discovery and registration of skins, and integrates with the initialization flow to let users choose their preferred theme during first-run setup. Each skin encapsulates its own HTML templates, CSS variable sets, and component rendering logic, ensuring cohesive styling and user experience customization.

## Project Structure
The Skin System resides in the web layer alongside HTML rendering helpers, CSS/JS builders, and the initialization controller that exposes skin selection to users.

```mermaid
graph TB
subgraph "Web Layer"
ISkin["ISkin.cs"]
Admin["AdminSkin.cs"]
Chat["ChatSkin.cs"]
Creative["CreativeSkin.cs"]
Dev["DevSkin.cs"]
Manager["SkinManager (ISkin.cs)"]
H["H.cs"]
Css["CssBuilder.cs"]
Js["JsBuilder.cs"]
InitCtrl["InitController.cs"]
Program["Program.cs"]
end
ISkin --> Admin
ISkin --> Chat
ISkin --> Creative
ISkin --> Dev
Manager --> Admin
Manager --> Chat
Manager --> Creative
Manager --> Dev
InitCtrl --> Manager
InitCtrl --> H
InitCtrl --> Js
Admin --> Css
Chat --> Css
Creative --> Css
Dev --> Css
Program --> Manager
```

**Diagram sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [InitController.cs:23-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L800)
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)

**Section sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)

## Core Components
- ISkin: Defines the contract for skin implementations, including preview metadata, HTML rendering, error rendering, CSS/JS retrieval, and UI component renderers.
- SkinManager: Discovers and registers skin implementations, resolves skins by code, and provides available skin identifiers and names.
- Skins: Concrete implementations (AdminSkin, ChatSkin, CreativeSkin, DevSkin) that implement ISkin with distinct styles and component rendering logic.
- CssBuilder: Fluent builder for generating CSS with variables, selectors, media queries, and keyframes.
- JsBuilder: Fluent builder for constructing JavaScript syntax trees safely and deterministically.
- H: HTML builder for constructing DOM nodes and serializing them to HTML strings.
- InitController: Integrates skin selection into the initialization flow, renders skin cards, and generates client-side JavaScript for live preview and selection.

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
- [InitController.cs:174-227](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L174-L227)

## Architecture Overview
The Skin System follows a plugin-like architecture:
- Discovery: SkinManager automatically discovers all ISkin implementations via reflection.
- Registration: Discovered skins are registered by their unique code and mapped to human-readable names.
- Resolution: During initialization, the current skin is resolved from configuration and rendered in the init form.
- Rendering: Each skin provides RenderHtml and RenderError methods that embed computed CSS/JS and render themed content.
- Theme Customization: Skins define CSS variables and component renderers to ensure consistent theming across UI elements.

```mermaid
sequenceDiagram
participant Program as "Program.cs"
participant Locator as "ServiceLocator"
participant Router as "Router"
participant Manager as "SkinManager"
participant Controller as "InitController"
participant Browser as "Browser"
Program->>Manager : new SkinManager()
Program->>Manager : DiscoverSkins(Assembly)
Program->>Locator : Register(SkinManager)
Program->>Router : RegisterControllers()
Program->>Router : SetOnFirstInit(callback)
Browser->>Controller : GET /init
Controller->>Manager : GetAvailableSkins()
Controller->>Manager : GetSkin(webSkin)
Controller->>Controller : Build skin cards and preview
Controller->>Browser : Render HTML with embedded CSS/JS
Browser->>Controller : POST /init (with webSkin)
Controller->>Controller : Save config and redirect
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [InitController.cs:38-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L137)
- [InitController.cs:428-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L428-L441)

## Detailed Component Analysis

### ISkin Interface and SkinManager
- ISkin defines:
  - Identity: Code and Name for identification and display.
  - PreviewInfo: Icon, description, and color palette for the init skin selector.
  - Rendering: RenderHtml, RenderError, and component renderers for buttons, inputs, badges, cards, avatars, bubbles, switches, progress bars, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, and quotes.
  - Assets: GetStyles and GetScripts for CSS and JavaScript injection.
  - Theming: GetThemeCss to define CSS variables and component styles.
- SkinManager:
  - Discovers skins via reflection and registers them by code.
  - Resolves skins by code or by reading the configured skin from DefaultConfigData.
  - Exposes available skins and skin names for UI consumption.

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
+H RenderButton(text, variant, size)
+H RenderInput(placeholder, size, value)
+H RenderTextarea(placeholder, rows)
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
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string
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
SkinManager --> ISkin : "manages"
ISkin --> SkinPreviewInfo : "provides"
```

**Diagram sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:21-41](file://src/SiliconLife.Default/Web/ISkin.cs#L21-L41)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

### AdminSkin
- Purpose: Classic dashboard theme with light backgrounds and blue accents.
- Key styling:
  - CSS variables for primary, secondary, tertiary, white, card, sidebar, borders, and text/accent colors.
  - Component styles for buttons, inputs, selects, cards, stat cards, badges, breadcrumbs, tables, nav items, switches, progress bars, tabs, tags, dropdown menus, page buttons, checkboxes, avatars, bubbles, dividers.
- Rendering:
  - RenderHtml injects combined styles and scripts into the page.
  - RenderError displays a themed error page with centered message and link.

```mermaid
flowchart TD
Start(["AdminSkin.GetThemeCss"]) --> Vars["Define CSS variables<br/>bg-primary, bg-secondary,<br/>bg-card, border, text-primary,<br/>accent-primary, etc."]
Vars --> Buttons["Style .btn variants<br/>primary, success, warning, danger"]
Vars --> Inputs["Style .input and .select"]
Vars --> Cards["Style .card and .stat-card"]
Vars --> Badges["Style .badge variants"]
Vars --> Lists["Style .nav-item and .list-item"]
Vars --> Misc["Style .switch, .progress, .tab, .tag,<br/>.dropdown-menu, .page-btn, .checkbox-box"]
Buttons --> End(["Return CssBuilder"])
Inputs --> End
Cards --> End
Badges --> End
Lists --> End
Misc --> End
```

**Diagram sources**
- [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566)

**Section sources**
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

### ChatSkin
- Purpose: Modern dark blue theme optimized for chat and messaging.
- Key styling:
  - Dark primary and card backgrounds with vibrant blue accents.
  - Component styles tailored for messaging UI: bubbles, list items, status indicators, quotes.
- Rendering:
  - RenderHtml and RenderError provide themed containers and layouts.

**Section sources**
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

### CreativeSkin
- Purpose: Warm artistic theme with serif fonts and rounded elements.
- Key styling:
  - Warm color palette with soft browns and creams.
  - Elevated cards, rounded corners, subtle shadows, and hover effects.
  - Specialized styles for inspiration cards, quotes, and enhanced input focus states.
- Rendering:
  - RenderHtml and RenderError reflect the warm, elevated aesthetic.

**Section sources**
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)

### DevSkin
- Purpose: Geometric developer-friendly dark theme with monospace typography.
- Key styling:
  - Dark backgrounds with bright blue accents and subtle green success indicators.
  - Minimalist button and input styles with precise spacing and typography.
  - Specialized rendering for code blocks and dev-oriented UI elements.
- Rendering:
  - RenderHtml and RenderError emphasize terminal-like aesthetics.

**Section sources**
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)

### CSS and JavaScript Asset Management
- CssBuilder:
  - Fluent API to define CSS variables, selectors, properties, media queries, and keyframes.
  - Supports indentation and structured output for maintainable CSS generation.
- JsBuilder:
  - Strongly-typed AST for JavaScript generation, preventing string concatenation errors.
  - Provides constructs for identifiers, strings, numbers, arrays, objects, function declarations, arrow functions, conditionals, loops, and expressions.
- H:
  - HTML builder that composes tag trees, attributes, and children, with safe escaping and pretty-printing.

```mermaid
classDiagram
class CssBuilder {
+WithVariable(name, value) CssBuilder
+Selector(selector) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+Keyframes(name, configure) CssBuilder
+Build() string
}
class JsSyntax {
<<abstract>>
+Build() string
+Prop(property) JsPropAccess
+Call(method, args) JsCall
+Index(index) JsIndex
+Op(op, right) JsBinOp
+Not() JsUnaryOp
}
class H {
+Create(tagName, children) H
+Div(children) H
+Span(children) H
+Button(children) H
+InputText(children) H
+Textarea(children) H
+Select(children) H
+Table(children) H
+... (other helpers)
+Attr(name, value) H
+Class(className) H
+Build() string
}
CssBuilder <.. ISkin : "used by skins"
JsSyntax <.. InitController : "used by skin switch script"
H <.. ISkin : "used by RenderHtml/RenderError"
```

**Diagram sources**
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

**Section sources**
- [CssBuilder.cs:18-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

### Skin Selection Mechanisms and Integration
- Discovery and Registration:
  - SkinManager.DiscoverSkins scans an assembly for types implementing ISkin and registers them.
- Current Skin Resolution:
  - SkinManager.GetSkin() reads the configured skin code from DefaultConfigData and returns an instance.
- Init Form Integration:
  - InitController.BuildSkinFormGroup enumerates available skins, renders interactive cards with preview info, and binds click handlers.
  - InitController.GetSkinSwitchScript generates client-side JavaScript to update previews and persist selections.
- Post-Submission:
  - InitController.HandlePost saves the chosen skin code to configuration and redirects to the app.

```mermaid
sequenceDiagram
participant User as "User"
participant Init as "InitController"
participant Manager as "SkinManager"
participant Config as "DefaultConfigData"
participant Browser as "Browser"
User->>Init : GET /init
Init->>Manager : GetAvailableSkins()
Init->>Manager : GetSkin(Config.WebSkin)
Init->>Browser : Render skin cards and preview
User->>Browser : Click skin card
Browser->>Init : selectSkin(code) (via generated JS)
Init->>Browser : Update preview and hidden input
User->>Init : Submit form (POST /init)
Init->>Config : Save WebSkin
Init-->>Browser : Redirect /
```

**Diagram sources**
- [InitController.cs:174-227](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L174-L227)
- [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)
- [ISkin.cs:126-133](file://src/SiliconLife.Default/Web/ISkin.cs#L126-L133)

**Section sources**
- [ISkin.cs:117-133](file://src/SiliconLife.Default/Web/ISkin.cs#L117-L133)
- [InitController.cs:174-227](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L174-L227)
- [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)

### Practical Examples

- Creating a Custom Skin
  - Implement ISkin in a new class, define Code and Name, provide PreviewInfo, and implement RenderHtml/RenderError plus component renderers.
  - Implement GetStyles to define base styles and GetThemeCss to define CSS variables and component styles.
  - Optionally implement GetScripts to inject JavaScript assets.
  - Example paths:
    - [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
    - [AdminSkin.cs:65-104](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L65-L104)
    - [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566)

- Implementing Skin-Specific Styling
  - Use CssBuilder.WithVariable to define theme variables.
  - Use CssBuilder.Selector and Property to define component styles.
  - Reference variables in selectors for consistent theming.
  - Example paths:
    - [CssBuilder.cs:27-64](file://src/SiliconLife.Default/Web/CssBuilder.cs#L27-L64)
    - [CreativeSkin.cs:337-560](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L337-L560)

- Integrating with the Overall Web Interface
  - Ensure RenderHtml injects styles and scripts via H.Style and H.Script.
  - Use H helpers to construct semantic markup for consistent rendering.
  - Example paths:
    - [H.cs:89-108](file://src/SiliconLife.Default/Web/H.cs#L89-L108)
    - [ChatSkin.cs:32-63](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L32-L63)

- Skin Switching Mechanisms
  - Server-side: SkinManager.GetSkin resolves the configured skin.
  - Client-side: Generated JS updates preview visuals and sets hidden input values.
  - Example paths:
    - [ISkin.cs:126-133](file://src/SiliconLife.Default/Web/ISkin.cs#L126-L133)
    - [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [CssBuilder.cs:27-64](file://src/SiliconLife.Default/Web/CssBuilder.cs#L27-L64)
- [H.cs:89-108](file://src/SiliconLife.Default/Web/H.cs#L89-L108)
- [ISkin.cs:126-133](file://src/SiliconLife.Default/Web/ISkin.cs#L126-L133)
- [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)

## Dependency Analysis
- Coupling:
  - Skins depend on CssBuilder for styles and optionally JsBuilder for scripts.
  - InitController depends on SkinManager for skin enumeration and preview info, and on H/JsBuilder for rendering and client-side logic.
  - SkinManager depends on DefaultConfigData for resolving the current skin.
- Cohesion:
  - Each skin encapsulates its own styling and rendering logic, promoting high cohesion per skin.
- External Dependencies:
  - Reflection is used for skin discovery and instantiation.
  - ServiceLocator is used to register and resolve SkinManager.

```mermaid
graph LR
Program["Program.cs"] --> Manager["SkinManager"]
Manager --> Admin["AdminSkin"]
Manager --> Chat["ChatSkin"]
Manager --> Creative["CreativeSkin"]
Manager --> Dev["DevSkin"]
InitCtrl["InitController"] --> Manager
InitCtrl --> H["H"]
InitCtrl --> Js["JsBuilder"]
Admin --> Css["CssBuilder"]
Chat --> Css
Creative --> Css
Dev --> Css
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [InitController.cs:23-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L800)

**Section sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [InitController.cs:23-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L800)

## Performance Considerations
- CSS Generation: CssBuilder builds CSS incrementally; keep selector counts reasonable and reuse variables to minimize repetition.
- JavaScript Generation: JsBuilder avoids string concatenation pitfalls and supports compact generation; keep generated scripts minimal and cacheable.
- Rendering: H.Build performs recursive serialization; avoid deeply nested structures in skin templates to reduce overhead.
- Discovery: Assembly scanning occurs once during startup; ensure only intended assemblies are scanned to limit reflection cost.

## Troubleshooting Guide
- Skin Not Appearing in Selector
  - Verify the skin class implements ISkin and is not abstract.
  - Ensure SkinManager.DiscoverSkins includes the skin assembly.
  - Confirm the skin’s Code is unique and registered.
  - Section sources
    - [ISkin.cs:106-115](file://src/SiliconLife.Default/Web/ISkin.cs#L106-L115)
    - [Program.cs:193-194](file://src/SiliconLife.Default/Program.cs#L193-L194)
- Incorrect Current Skin After Selection
  - Check that InitController.HandlePost saves the webSkin value to DefaultConfigData.
  - Verify SkinManager.GetSkin reads the saved value.
  - Section sources
    - [InitController.cs:428-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L428-L441)
    - [ISkin.cs:126-133](file://src/SiliconLife.Default/Web/ISkin.cs#L126-L133)
- Styles Not Applied
  - Ensure GetStyles and GetThemeCss return concatenated CSS via CssBuilder.Build().
  - Confirm H.Style receives the built CSS string.
  - Section sources
    - [AdminSkin.cs:65-99](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L65-L99)
    - [H.cs:89-108](file://src/SiliconLife.Default/Web/H.cs#L89-L108)
- JavaScript Errors on Skin Switch
  - Validate generated JS syntax via JsBuilder and ensure client-side functions match expectations.
  - Section sources
    - [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)
    - [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)

## Conclusion
The Skin System offers a robust, extensible theming framework that separates concerns between skin identity, styling, and rendering. Through SkinManager, skins are discovered and resolved, while InitController integrates user-driven skin selection into the application lifecycle. CssBuilder and JsBuilder provide safe, fluent mechanisms for asset generation, and H ensures consistent HTML construction. Together, these components enable rich theme customization and a cohesive user experience across the web interface.