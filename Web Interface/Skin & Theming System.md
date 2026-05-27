# Skin & Theming System

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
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
10. [Appendices](#appendices)

## Introduction
This document describes the Skin & Theming System that provides seven distinct visual themes for the web UI. It explains the ISkin interface contract, the implementation patterns used by each skin, and the runtime mechanisms that enable theme switching and customization. It also documents CSS styling patterns, color schemes, typography choices, and responsive design considerations for each theme, along with best practices for creating custom skins.

## Project Structure
The theming system is centered around a small set of core abstractions and implementations:
- ISkin defines the contract for all skins.
- SkinManager registers and discovers skin implementations and resolves the active skin from configuration.
- Each skin implements ISkin and provides theme variables, layout rendering, error pages, custom styles, and optional scripts.
- Supporting builders (CssBuilder, H, JsBuilder) generate CSS and HTML/JS for skins.
- Configuration (AppConfigData) stores the selected skin code.
- UI initialization (InitController) surfaces the skin selector and preview.

```mermaid
graph TB
subgraph "Web Layer"
ISkin["ISkin<br/>interface"]
SkinManager["SkinManager<br/>registration/discovery"]
AdminSkin["AdminSkin"]
ChatSkin["ChatSkin"]
CreativeSkin["CreativeSkin"]
DevSkin["DevSkin"]
HighContrastSkin["HighContrastSkin"]
LightSkin["LightSkin"]
MinimalSkin["MinimalSkin"]
CssBuilder["CssBuilder"]
H["H (HTML builder)"]
JsBuilder["JsBuilder"]
end
subgraph "Configuration"
AppConfigData["AppConfigData<br/>WebSkin"]
end
subgraph "UI"
InitController["InitController<br/>skin selector UI"]
end
ISkin --> AdminSkin
ISkin --> ChatSkin
ISkin --> CreativeSkin
ISkin --> DevSkin
ISkin --> HighContrastSkin
ISkin --> LightSkin
ISkin --> MinimalSkin
SkinManager --> ISkin
SkinManager --> AppConfigData
AdminSkin --> CssBuilder
ChatSkin --> CssBuilder
CreativeSkin --> CssBuilder
DevSkin --> CssBuilder
HighContrastSkin --> CssBuilder
LightSkin --> CssBuilder
MinimalSkin --> CssBuilder
AdminSkin --> H
ChatSkin --> H
CreativeSkin --> H
DevSkin --> H
HighContrastSkin --> H
LightSkin --> H
MinimalSkin --> H
AdminSkin --> JsBuilder
ChatSkin --> JsBuilder
CreativeSkin --> JsBuilder
DevSkin --> JsBuilder
HighContrastSkin --> JsBuilder
LightSkin --> JsBuilder
MinimalSkin --> JsBuilder
InitController --> SkinManager
InitController --> H
InitController --> CssBuilder
InitController --> JsBuilder
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)
- [CreativeSkin.cs:18-343](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L18-L343)
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)
- [MinimalSkin.cs:22-139](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs#L22-L139)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [AppConfigData.cs:62-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L62-L63)
- [InitController.cs:24-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L37)

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AppConfigData.cs:62-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L62-L63)
- [InitController.cs:24-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L37)

## Core Components
- ISkin: Defines the skin contract including code/name, preview info, theme variables, layout rendering, error page rendering, custom styles, and scripts.
- SkinManager: Registers skins, discovers implementations via reflection, resolves active skin from configuration, and enumerates available skins.
- Skin implementations: Seven concrete skins (AdminSkin, ChatSkin, CreativeSkin, DevSkin, HighContrastSkin, LightSkin, MinimalSkin) each encapsulate a cohesive visual identity.
- Builders:
  - CssBuilder: Composes CSS variables and rules, supports nesting selectors, media queries, keyframes, and inline styles.
  - H: Fluent HTML builder for constructing page layouts and error pages.
  - JsBuilder: Typed JavaScript syntax tree for generating scripts.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

## Architecture Overview
The theming system follows a plugin-like architecture:
- SkinManager performs discovery and resolution of skins.
- Each skin provides a complete rendering pipeline: theme variables, layout, error pages, custom styles, and scripts.
- The active skin is persisted in configuration and applied during initialization and page rendering.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Init as "InitController"
participant Manager as "SkinManager"
participant Skin as "ISkin (selected)"
participant Config as "AppConfigData"
Client->>Init : GET /init
Init->>Manager : GetAvailableSkins()
Manager-->>Init : List of skin codes
Init->>Config : Read WebSkin
alt WebSkin present
Init->>Manager : GetSkin(WebSkin)
else No WebSkin
Init->>Manager : GetSkin(first available)
end
Manager-->>Init : ISkin instance
Init->>Skin : RenderLayout(content)
Skin-->>Init : HTML with styles/scripts
Init-->>Client : Complete HTML response
```

**Diagram sources**
- [InitController.cs:39-61](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L61)
- [SkinManager.cs:152-162](file://src/SiliconLife.App/Web/ISkin.cs#L152-L162)
- [ISkin.cs:76-78](file://src/SiliconLife.App/Web/ISkin.cs#L76-L78)
- [AppConfigData.cs:62-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L62-L63)

## Detailed Component Analysis

### ISkin Contract and SkinManager
- ISkin exposes:
  - Code and Name for identification and display.
  - PreviewInfo for the skin selector UI.
  - GetThemeVariables(): emits CSS variables scoped to :root.
  - RenderLayout(content): renders the main page layout with embedded styles and scripts.
  - RenderErrorPage(message): renders an error page with theme-appropriate styling.
  - GetCustomStyles(): returns additional component-level styles.
  - GetScripts(): returns JavaScript for theme-specific interactions.
- SkinManager:
  - RegisterSkin(Type): validates and registers a skin type.
  - DiscoverSkins(Assembly): auto-discovers ISkin implementations.
  - GetSkin(code): instantiates a skin by code.
  - GetSkin(): resolves the active skin from AppConfigData.WebSkin.
  - GetAvailableSkins(), GetSkinName(code): introspection helpers.

Implementation patterns:
- Each skin sets PreviewInfo with emoji icon, short description, and color palette.
- Theme variables are emitted via CssBuilder.WithVariable(...) and collected into a :root block.
- Layout rendering composes H elements and injects CssBuilder.Build() and JsSyntax.Build().
- Custom styles define reusable component classes (.btn, .input, .card, etc.) with consistent spacing and typography.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

### AdminSkin
- Purpose: Enterprise console for administrative interfaces.
- Color scheme: Light backgrounds with dark accents; strong primary action color.
- Typography: System UI fonts for clarity and readability.
- Components: Buttons, inputs, cards, stat cards, badges, breadcrumbs, tables, nav items, sidebar, switches, progress bars, tabs, dropdowns, pagination, checkboxes, avatars, bubbles, dividers.
- Responsive considerations: Fixed container width with centered content; minimal responsive adjustments.

CSS styling patterns:
- Uses CSS variables for backgrounds, borders, text, and accent colors.
- Defines .btn variants (.btn-primary, .btn-success, .btn-warning, .btn-danger, .btn-outline).
- Inputs and selects styled with rounded corners and border tokens.
- Cards and stat cards emphasize elevation and padding.
- Sidebar with fixed width and inverse text for contrast.

**Section sources**
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

### ChatSkin
- Purpose: Modern dark blue theme optimized for conversational UI.
- Color scheme: Deep blues and indigos with vibrant accents for messages and actions.
- Typography: System UI fonts with consistent sizing.
- Components: Container, error box, buttons, inputs, cards, switches, progress indicators, tabs, tags, list items, avatars, bubbles (including user-side “mine” variant), dividers.

CSS styling patterns:
- Dark primary background with card-based secondary surfaces.
- Accent colors for primary actions and status indicators.
- Bubble messages with rounded edges and max widths for readability.
- Subtle hover and focus states for interactive elements.

**Section sources**
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)

### CreativeSkin
- Purpose: Warm artistic theme for creative and design-focused applications.
- Color scheme: Warm beige, parchment, and earth tones with soft accents.
- Typography: Serif fonts (Georgia, Songti SC) for a tactile, readable feel.
- Components: Enhanced buttons with transitions and shadows, inputs with focus glow, textarea with vertical resize, cards with elevated shadows, badges, avatars, bubbles, switches, progress bars, tabs, tags, list items with hover effects, inspiration cards with gradients, quotes, checkboxes with custom checked state.

CSS styling patterns:
- Extensive use of transitions and hover effects for interactivity.
- Gradient backgrounds for elevated cards and progress bars.
- Soft shadows and rounded corners for a handcrafted aesthetic.
- Emphasis on line height and spacing for long-form content.

**Section sources**
- [CreativeSkin.cs:18-343](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L18-L343)

### DevSkin
- Purpose: Developer-centric dark theme emphasizing legibility and productivity.
- Color scheme: Dark grays with bright, saturated accents (blues, greens, ambers).
- Typography: Monospace fonts (SF Mono, Consolas, Monaco) for code-like contexts.
- Components: Compact buttons, inputs, cards, badges, avatars, bubbles, switches, progress bars, tabs, tags, list items with hover highlights, status dots (online/offline/busy).

CSS styling patterns:
- Minimalist spacing and typography sizes for dense information density.
- High contrast between backgrounds and text for extended work sessions.
- Status indicators and subtle borders for clarity.

**Section sources**
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)

### HighContrastSkin
- Purpose: Accessibility-first theme for users with visual impairments and long-hour usage.
- Color scheme: High-contrast black-on-white with bold borders and large text.
- Typography: Clear sans-serif and fallback fonts; increased line height for readability.
- Components: Large error boxes with bold borders, links with underlines, minimal decorative elements.

CSS styling patterns:
- Pure white text on black backgrounds.
- Bold borders and underlined links for emphasis.
- Larger font sizes and generous spacing.

**Section sources**
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)

### LightSkin
- Purpose: Clean light theme for reading and writing comfort.
- Color scheme: Light backgrounds with soft secondary and card surfaces; muted accents.
- Typography: System UI fonts with Microsoft YaHei fallbacks for broader language support.
- Components: Standard layout with error presentation, minimal decorations.

CSS styling patterns:
- Subtle borders and soft shadows.
- Balanced spacing for content-heavy pages.

**Section sources**
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)

### MinimalSkin
- Purpose: Distraction-free writing experience.
- Color scheme: Very light backgrounds, white cards, neutral text, minimal borders.
- Typography: Serif fonts (Georgia, Microsoft YaHei) with generous line height for prose.
- Components: Narrow content container, large padding, underline links, minimal interactive elements.

CSS styling patterns:
- Focus on typography and whitespace.
- Underline links for clear affordance.
- Narrow max-width container for optimal reading.

**Section sources**
- [MinimalSkin.cs:22-139](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs#L22-L139)

### Builder Utilities
- CssBuilder:
  - WithVariable(name, value) to emit :root CSS variables.
  - Selector(...).Property(name, value) to nest rules.
  - Media(condition) and EndMedia() for responsive breakpoints.
  - Keyframes(name, configure) for animations.
  - InlineProperty(name, value) and BuildInline() for style attributes.
- H (HTML builder):
  - Fluent element creation (Div, Span, P, A, H1–H4, Button, Input, Textarea, Select, Table, etc.).
  - Attr, Class, Id, Href, Style, Text, Add for composition.
  - PageElement(title, head, body) for complete HTML documents.
- JsBuilder:
  - Typed AST nodes for JavaScript: identifiers, strings, numbers, arrays, objects, calls, expressions, blocks, control flow, regex, etc.
  - Functional composition via callbacks for safe and traceable code generation.

**Section sources**
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### Theme Switching Mechanism
- Selection UI:
  - InitController builds a grid of skin previews with color swatches and descriptions.
  - Clicking a skin sets a hidden input with the skin code and updates the live preview.
- Persistence:
  - The selected skin code is posted to the initialization endpoint and stored in AppConfigData.WebSkin.
- Resolution:
  - SkinManager.GetSkin() retrieves the active skin from configuration.
  - Each skin’s RenderLayout(content) composes the page with its theme variables and styles.

```mermaid
flowchart TD
Start(["Open /init"]) --> LoadSkins["Load available skins"]
LoadSkins --> RenderGrid["Render skin grid with previews"]
RenderGrid --> ClickSkin{"User clicks a skin?"}
ClickSkin --> |Yes| UpdateHidden["Set hidden input 'webSkin' to selected code"]
UpdateHidden --> UpdatePreview["Update live preview box"]
ClickSkin --> |No| Wait["Wait for selection"]
UpdatePreview --> Submit["Submit init form"]
Submit --> Persist["Persist AppConfigData.WebSkin"]
Persist --> Next["Redirect to home or continue init"]
```

**Diagram sources**
- [InitController.cs:204-268](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L204-L268)
- [AppConfigData.cs:62-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L62-L63)
- [SkinManager.cs:152-162](file://src/SiliconLife.App/Web/ISkin.cs#L152-L162)

**Section sources**
- [InitController.cs:204-268](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L204-L268)
- [AppConfigData.cs:62-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L62-L63)
- [SkinManager.cs:152-162](file://src/SiliconLife.App/Web/ISkin.cs#L152-L162)

## Dependency Analysis
- Coupling:
  - Skins depend on CssBuilder, H, and JsSyntax for rendering.
  - SkinManager depends on reflection to discover implementations and on AppConfigData for active skin resolution.
  - InitController depends on SkinManager and configuration to build the skin selector UI.
- Cohesion:
  - Each skin encapsulates its own theme variables, component styles, and layout concerns.
- External dependencies:
  - None beyond standard library builders and reflection.

```mermaid
classDiagram
class ISkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(content) H
+RenderErrorPage(message) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class SkinManager {
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string
}
class AdminSkin
class ChatSkin
class CreativeSkin
class DevSkin
class HighContrastSkin
class LightSkin
class MinimalSkin
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
ISkin <|.. CreativeSkin
ISkin <|.. DevSkin
ISkin <|.. HighContrastSkin
ISkin <|.. LightSkin
ISkin <|.. MinimalSkin
SkinManager --> ISkin : "resolves"
AdminSkin --> CssBuilder
ChatSkin --> CssBuilder
CreativeSkin --> CssBuilder
DevSkin --> CssBuilder
HighContrastSkin --> CssBuilder
LightSkin --> CssBuilder
MinimalSkin --> CssBuilder
AdminSkin --> H
ChatSkin --> H
CreativeSkin --> H
DevSkin --> H
HighContrastSkin --> H
LightSkin --> H
MinimalSkin --> H
AdminSkin --> JsBuilder
ChatSkin --> JsBuilder
CreativeSkin --> JsBuilder
DevSkin --> JsBuilder
HighContrastSkin --> JsBuilder
LightSkin --> JsBuilder
MinimalSkin --> JsBuilder
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)
- [CreativeSkin.cs:18-343](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L18-L343)
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)
- [MinimalSkin.cs:22-139](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs#L22-L139)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SkinManager.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

## Performance Considerations
- CSS variables reduce duplication and enable efficient theme toggling.
- CssBuilder composes styles incrementally; prefer batching WithVariable calls and reusing CssBuilder instances where possible.
- H builder constructs DOM trees; minimize unnecessary nesting and repeated attribute setting.
- JsBuilder generates JavaScript; keep generated scripts small and avoid heavy computations on the client.
- Skin discovery uses reflection; cache discovered skins in production environments if needed.

## Troubleshooting Guide
- Skin not appearing in selector:
  - Ensure the skin type is registered via SkinManager.RegisterSkin or discovered via SkinManager.DiscoverSkins.
  - Verify the skin implements ISkin and is not abstract.
- Active skin not applied:
  - Confirm AppConfigData.WebSkin contains a valid skin code.
  - Check SkinManager.GetSkin(code) returns a non-null instance.
- Styles not taking effect:
  - Verify GetThemeVariables() emits :root CSS variables and GetCustomStyles() defines component classes.
  - Ensure H.RenderLayout(content) includes both CssBuilder.Build() and JsSyntax.Build().

**Section sources**
- [SkinManager.cs:116-138](file://src/SiliconLife.App/Web/ISkin.cs#L116-L138)
- [SkinManager.cs:143-162](file://src/SiliconLife.App/Web/ISkin.cs#L143-L162)
- [ISkin.cs:70-97](file://src/SiliconLife.App/Web/ISkin.cs#L70-L97)

## Conclusion
The Skin & Theming System offers a robust, extensible foundation for visual themes. By adhering to the ISkin contract and leveraging CssBuilder, H, and JsBuilder, developers can implement new skins quickly while maintaining consistent rendering and styling patterns. The built-in skin selector and configuration-driven activation make it straightforward to switch themes at runtime.

## Appendices

### Best Practices for Creating Custom Skins
- Define a concise PreviewInfo with representative colors and a meaningful icon/description.
- Centralize color tokens in GetThemeVariables() using WithVariable for maintainability.
- Keep component styles in GetCustomStyles() with consistent naming conventions (e.g., .btn, .input, .card).
- Use H to compose layouts and ensure all styles and scripts are injected.
- Provide a minimal GetScripts() implementation; defer complex interactions to higher-level components.
- Test accessibility by verifying contrast ratios and keyboard navigation.
- Keep typography choices consistent with the theme’s intended use case (e.g., monospace for DevSkin, serif for Creative/Minimal).

### Theme Switching Checklist
- Ensure SkinManager.RegisterSkin or DiscoverSkins is invoked during startup.
- Persist the selected skin code in AppConfigData.WebSkin.
- Confirm SkinManager.GetSkin() resolves the intended skin.
- Validate that RenderLayout(content) includes theme variables and custom styles.