# Skin System

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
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
This document explains the skin system and theming capabilities of the web UI. It covers the ISkin interface, built-in skins (Admin, Light, Creative, High Contrast, Chat, Dev, Minimal), CSS generation via CssBuilder, dynamic styling, theme switching, and practical guidance for creating custom skins, modifying color schemes, responsive design, inheritance patterns, and accessibility compliance.

## Project Structure
The skin system lives in the web layer of the application and consists of:
- An ISkin contract defining theme behavior and rendering
- A SkinManager for registration and discovery of skins
- A set of built-in skin implementations
- Utilities for generating CSS and HTML/JS

```mermaid
graph TB
subgraph "Web Layer"
IS["ISkin.cs<br/>Interface + SkinManager"]
SK["Skins/*.cs<br/>Built-in skins"]
CB["CssBuilder.cs<br/>CSS generator"]
HB["H.cs<br/>HTML builder"]
JB["JsBuilder.cs<br/>JS generator"]
end
IS --> SK
SK --> CB
SK --> HB
SK --> JB
```

**Diagram sources**
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

## Core Components
- ISkin: Defines the contract for a theme, including metadata, CSS variables, layout rendering, error page rendering, custom styles, and scripts.
- SkinManager: Registers and discovers skin implementations, resolves active skin from configuration, and enumerates available skins.
- CssBuilder: Fluent builder for CSS variables and rules, supporting selectors, media queries, keyframes, and font faces.
- H: Fluent HTML builder used to construct pages and embed generated CSS/JS.
- JsBuilder: Fluent JavaScript syntax tree for safe, composable script generation.

Key responsibilities:
- ISkin: centralizes theme identity and rendering pipeline
- SkinManager: lifecycle and discovery of themes
- CssBuilder: declarative CSS generation with variables and nesting
- H: safe HTML construction and embedding of CSS/JS
- JsBuilder: structured JS generation for theme-specific interactions

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

## Architecture Overview
The skin system follows a plugin-like architecture:
- Skins implement ISkin and provide theme variables and layout
- SkinManager loads and instantiates skins by code
- Each skin composes CssBuilder for variables and component styles
- H renders the page and injects CSS and scripts
- JsBuilder can supply interactive behaviors per skin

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
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(string) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(string) string
}
class CssBuilder {
+WithVariable(name,value)
+Selector(sel)
+Property(name,value)
+Media(cond)
+Keyframes(name,configure)
+Build() string
}
class H {
+PageElement(title,children)
+Div(children) H
+Style(children) H
+Script(children) H
+Build() string
}
class JsSyntax {
+Build() string
}
ISkin <|.. AdminSkin
ISkin <|.. LightSkin
ISkin <|.. CreativeSkin
ISkin <|.. HighContrastSkin
ISkin <|.. ChatSkin
ISkin <|.. DevSkin
ISkin <|.. MinimalSkin
SkinManager --> ISkin : "instantiates"
ISkin --> CssBuilder : "uses"
ISkin --> H : "renders"
ISkin --> JsSyntax : "provides"
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)
- [CreativeSkin.cs:18-343](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L18-L343)
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)
- [MinimalSkin.cs:22-139](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs#L22-L139)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

## Detailed Component Analysis

### ISkin Interface and SkinManager
- ISkin defines:
  - Identity: Code, Name, PreviewInfo
  - Theme variables: GetThemeVariables()
  - Layout rendering: RenderLayout(content), RenderErrorPage(message)
  - Custom styles: GetCustomStyles()
  - Scripts: GetScripts()
- SkinManager:
  - RegisterSkin(Type) validates and registers by Code
  - DiscoverSkins(Assembly) scans for ISkin implementations
  - GetSkin(code) returns an instance
  - GetSkin() resolves from configuration
  - Enumerates available skins and names

Implementation patterns:
- Each skin sets Code/Name and PreviewInfo for discovery and selection
- GetThemeVariables() returns a CssBuilder with CSS variables scoped to :root
- RenderLayout() composes H with injected styles and scripts
- GetCustomStyles() adds component-level rules
- GetScripts() returns JsSyntax for interactive behaviors

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

### CssBuilder Utility
CssBuilder enables programmatic CSS generation:
- Variables: WithVariable(name, value) emits :root CSS variables
- Selectors: Selector(sel).Property(name, value).EndSelector()
- Nesting: Media(cond).EndMedia(), nested selectors
- Animations: Keyframes(name, configure) with KeyframeBuilder
- Fonts: FontFace(fontFamily, source)
- Output: ToString()/Build() produces final CSS text

Usage in skins:
- Themes define a palette of variables (e.g., bg-primary, text-primary)
- Component rules reference variables for consistent theming
- Media queries enable responsive adjustments

**Section sources**
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)

### H HTML Builder
H composes HTML safely:
- Static factory methods for tags (Div, P, A, etc.)
- Attribute chaining (Id, Class, Href, Style)
- Child composition (Add, AddRendered, Add(CssBuilder), Add(JsSyntax))
- Escaping for attributes/text
- Build() renders complete HTML

In skins:
- RenderLayout(content) constructs the page head/body and injects Style/Script nodes
- Error pages reuse the same pattern with minimal markup

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

### JsBuilder Syntax Tree
JsBuilder provides a typed way to generate JavaScript:
- Base types: JsIdent, JsString, JsNumber, JsBool, JsNull
- Expressions: JsCall, JsPropAccess, JsIndex, JsBinOp, JsUnaryOp
- Control flow: JsIf, JsSwitch, JsFor, JsWhile
- Functions: JsFuncDecl, JsArrowFunc
- Statements: JsConst, JsLet, JsAssign, JsReturn, JsExprStmt
- JsBlock aggregates statements
- JsSyntax.Build() produces compact JS

In skins:
- GetScripts() returns JsSyntax for theme-specific interactions (e.g., toggles, analytics)
- Current skins return a JsBlock placeholder; custom skins can implement richer behaviors

**Section sources**
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

### Built-in Skins

#### Admin Skin
- Purpose: Enterprise console aesthetic
- Palette: Light primary with dark sidebar accents
- Components: Buttons, inputs, cards, badges, tables, progress, tabs, dropdowns, avatars, bubbles, dividers
- Layout: Full-page container with styled error state

**Section sources**
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

#### Light Skin
- Purpose: Clean, readable office theme
- Palette: Soft white backgrounds, muted borders, blue accents
- Typography: Sans-serif with fallbacks
- Components: Minimal component rules with card backgrounds

**Section sources**
- [LightSkin.cs:22-137](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L22-L137)

#### Creative Skin
- Purpose: Warm, artistic theme for content creators
- Palette: Cream/beige backgrounds, earthy accents, rounded elements
- Components: Elevated cards, soft shadows, animated buttons, gradient progress
- Typography: Serif fonts for readability

**Section sources**
- [CreativeSkin.cs:18-343](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L18-L343)

#### High Contrast Skin
- Purpose: Accessibility-first theme
- Palette: Black/white high contrast, bold borders
- Typography: Larger font sizes and line heights
- Components: Strong borders and underlined links for clarity

**Section sources**
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)

#### Chat Skin
- Purpose: Modern dark blue theme for chat-centric UIs
- Palette: Midnight blues with tech-friendly accents
- Components: Compact controls, subtle borders, info/accent differentiation

**Section sources**
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)

#### Dev Skin
- Purpose: Dark theme optimized for developers
- Palette: Dark grays with vibrant accent colors
- Typography: Monospace fonts
- Components: Minimalist controls, subtle hover states, status indicators

**Section sources**
- [DevSkin.cs:18-270](file://src/SiliconLife.App/Web/Skins/DevSkin.cs#L18-L270)

#### Minimal Skin
- Purpose: Distraction-free writing experience
- Palette: Light neutral backgrounds, minimal borders
- Typography: Serif with generous spacing
- Components: Emphasis on typography and whitespace

**Section sources**
- [MinimalSkin.cs:22-139](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs#L22-L139)

### Theme Switching Mechanism
- Active skin resolution: SkinManager.GetSkin() reads configuration and returns the requested skin instance
- Discovery: SkinManager.DiscoverSkins(assembly) scans for ISkin implementations
- Registration: RegisterSkin(Type) validates and binds Code to Type
- Rendering: Each skin’s RenderLayout(content) composes the page with its styles and scripts

```mermaid
sequenceDiagram
participant Client as "Client"
participant Manager as "SkinManager"
participant Skin as "ISkin"
participant H as "H"
participant CSS as "CssBuilder"
Client->>Manager : GetSkin()
Manager-->>Client : ISkin (resolved)
Client->>Skin : RenderLayout(content)
Skin->>CSS : GetThemeVariables()
Skin->>H : H.PageElement(title, H.Style(...), H.Script(...), H.Div(content))
H-->>Client : Complete HTML
```

**Diagram sources**
- [ISkin.cs:152-162](file://src/SiliconLife.App/Web/ISkin.cs#L152-L162)
- [ISkin.cs:143-150](file://src/SiliconLife.App/Web/ISkin.cs#L143-L150)
- [AdminSkin.cs:44-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L44-L56)
- [CssBuilder.cs:107-126](file://src/SiliconLife.App/Web/CssBuilder.cs#L107-L126)
- [H.cs:118-121](file://src/SiliconLife.App/Web/H.cs#L118-L121)

## Dependency Analysis
- Coupling:
  - Skins depend on CssBuilder for variables/rules and H for rendering
  - SkinManager depends on reflection to discover and instantiate skins
  - JsBuilder is optional; skins may return empty scripts
- Cohesion:
  - Each skin encapsulates its palette and component rules
  - CssBuilder centralizes CSS generation concerns
  - H centralizes HTML composition concerns
- External dependencies:
  - System.Reflection used by SkinManager for discovery
  - No external UI frameworks; theming is pure CSS/HTML/JS

```mermaid
graph LR
SM["SkinManager"] --> |resolves| IS["ISkin"]
IS --> |uses| CB["CssBuilder"]
IS --> |uses| HB["H"]
IS --> |optional| JB["JsBuilder"]
```

**Diagram sources**
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

**Section sources**
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

## Performance Considerations
- CSS variables reduce duplication and enable fast theme swaps
- CssBuilder uses StringBuilder to minimize allocations during build
- H escapes only text/attributes to keep rendering efficient
- JsBuilder avoids string concatenation and generates compact JS
- Keep media queries and keyframes scoped to reduce reflow costs
- Prefer component-level styles over global resets for maintainability

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Skin not found by code:
  - Verify SkinManager.RegisterSkin(Type) was called for the skin type
  - Ensure Code matches the requested code
- Styles not applied:
  - Confirm GetThemeVariables() emits variables and GetCustomStyles() adds component rules
  - Check that H.Style(...) includes both theme and custom CSS
- Scripts not executed:
  - Ensure GetScripts() returns a JsSyntax and H.Script(...) is included
- Responsive layout problems:
  - Add media queries via CssBuilder.Media(...)
- Accessibility concerns:
  - Use High Contrast skin as baseline
  - Increase contrast ratios and ensure focus visibility

**Section sources**
- [ISkin.cs:143-150](file://src/SiliconLife.App/Web/ISkin.cs#L143-L150)
- [CssBuilder.cs:73-87](file://src/SiliconLife.App/Web/CssBuilder.cs#L73-L87)
- [H.cs:102-121](file://src/SiliconLife.App/Web/H.cs#L102-L121)

## Conclusion
The skin system provides a flexible, composable theming framework centered on ISkin. CssBuilder and H enable clean, maintainable CSS/HTML generation, while JsBuilder supports interactive enhancements. Built-in skins demonstrate distinct palettes and component treatments, and SkinManager simplifies discovery and activation. Following the patterns outlined here ensures consistent, accessible, and extensible themes.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a Custom Skin
Steps:
1. Implement ISkin with Code, Name, PreviewInfo
2. Implement GetThemeVariables() returning CssBuilder with :root variables
3. Implement GetCustomStyles() for component rules
4. Implement RenderLayout(content) using H to compose the page
5. Optionally implement GetScripts() for JS behaviors
6. Register the skin with SkinManager.RegisterSkin(typeof(MySkin))

Guidelines:
- Use semantic variable names (e.g., bg-primary, text-primary, accent-primary)
- Keep component rules DRY by referencing CSS variables
- Provide a coherent palette and typography scale
- Test with High Contrast skin for accessibility baseline

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

### Modifying Color Schemes
- Adjust variables in GetThemeVariables() to change the palette
- Reference variables in component rules for consistency
- Use CssBuilder.WithVariable(name, value) to define new tokens
- Rebuild CSS and verify contrast and readability

**Section sources**
- [CssBuilder.cs:27-31](file://src/SiliconLife.App/Web/CssBuilder.cs#L27-L31)
- [AdminSkin.cs:120-137](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L120-L137)

### Implementing Responsive Designs
- Use CssBuilder.Media(condition) to wrap device-specific rules
- Define breakpoints via variables and reuse them across components
- Keep mobile-first defaults and progressively enhance

**Section sources**
- [CssBuilder.cs:73-87](file://src/SiliconLife.App/Web/CssBuilder.cs#L73-L87)
- [LightSkin.cs:81-115](file://src/SiliconLife.App/Web/Skins/LightSkin.cs#L81-L115)

### Browser Compatibility
- CSS variables are widely supported; ensure fallbacks if targeting legacy browsers
- CssBuilder output is vanilla CSS; no framework-specific polyfills required
- Validate across target browsers, especially around media queries and animations

[No sources needed since this section provides general guidance]

### Maintaining Consistency Across Themes
- Centralize brand tokens in variables
- Reuse component rules across skins
- Document palette and typography scales
- Use preview info to validate visual coherence

**Section sources**
- [ISkin.cs:23-48](file://src/SiliconLife.App/Web/ISkin.cs#L23-L48)
- [CreativeSkin.cs:118-341](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs#L118-L341)

### Accessibility Compliance
- Use High Contrast skin as a baseline
- Ensure sufficient contrast ratios for text and interactive elements
- Provide focus indicators and keyboard navigation support
- Avoid relying solely on color to convey meaning

**Section sources**
- [HighContrastSkin.cs:22-138](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs#L22-L138)