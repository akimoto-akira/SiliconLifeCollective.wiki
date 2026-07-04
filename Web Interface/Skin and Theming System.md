# Skin and Theming System

<cite>
**Referenced Files in This Document**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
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
This document explains the skin and theming system used by the Web UI. It covers the ISkin interface contract, built-in skins (Admin, Chat, Creative, Dev, Light, Minimal, High Contrast), how CSS variables are defined and consumed, layout rendering, and runtime theme switching via configuration. It also provides guidance for creating custom skins, overriding styles, and considerations for performance and browser compatibility.

## Project Structure
The skinning subsystem is implemented in the Web layer:
- Interface and manager: ISkin.cs
- CSS generation helpers: CssBuilder.cs
- HTML builder helpers: H.cs
- Configuration key for active skin: AppConfigData.cs
- Built-in skins: AdminSkin.cs, ChatSkin.cs, CreativeSkin.cs, DevSkin.cs, LightSkin.cs, MinimalSkin.cs, HighContrastSkin.cs

```mermaid
graph TB
subgraph "Web Layer"
IS["ISkin.cs"]
CM["CssBuilder.cs"]
HT["H.cs"]
AC["AppConfigData.cs"]
SK1["AdminSkin.cs"]
SK2["ChatSkin.cs"]
SK3["CreativeSkin.cs"]
SK4["DevSkin.cs"]
SK5["LightSkin.cs"]
SK6["MinimalSkin.cs"]
SK7["HighContrastSkin.cs"]
end
IS --> CM
IS --> HT
AC --> IS
SK1 --> IS
SK2 --> IS
SK3 --> IS
SK4 --> IS
SK5 --> IS
SK6 --> IS
SK7 --> IS
SK1 --> CM
SK2 --> CM
SK3 --> CM
SK4 --> CM
SK5 --> CM
SK6 --> CM
SK7 --> CM
SK1 --> HT
SK2 --> HT
SK3 --> HT
SK4 --> HT
SK5 --> HT
SK6 --> HT
SK7 --> HT
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

## Core Components
- ISkin interface defines the contract for a skin:
  - Code and Name identify the skin.
  - PreviewInfo supplies metadata for the skin selector UI.
  - GetThemeVariables returns CSS variables defining colors and tokens.
  - RenderLayout renders the full page shell around content.
  - RenderErrorPage renders an error page shell.
  - GetCustomStyles returns additional component-level CSS beyond variables.
  - GetScripts returns optional JavaScript for theme interactions.
- SkinManager manages registration, discovery, and retrieval of skins by code or from configuration.
- CssBuilder builds CSS strings with support for :root variables, selectors, media queries, and inline styles.
- H provides a fluent API to build HTML elements and embed CSS/JS into pages.
- AppConfigData exposes WebSkin configuration key that determines the active skin at runtime.

Key responsibilities:
- Theme tokenization via CSS variables ensures consistent color usage across components.
- Layout composition via RenderLayout allows each skin to define its own structure and styling.
- Error handling via RenderErrorPage ensures consistent error presentation per skin.
- Extensibility via GetCustomStyles and GetScripts enables advanced customization.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

## Architecture Overview
The skinning architecture separates concerns between:
- Contract definition (ISkin)
- Implementation (built-in skins)
- Rendering helpers (CssBuilder, H)
- Runtime selection (SkinManager + AppConfigData)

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
-Dictionary~string, Type~ _skins
-Dictionary~string, string~ _skinNames
+RegisterSkin(skinType) void
+DiscoverSkins(assembly) void
+GetSkin(code) ISkin?
+GetSkin() ISkin?
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class CssBuilder {
+WithVariable(name, value) CssBuilder
+Selector(selector) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+Build() string
}
class H {
+PageElement(title, children) H
+Style(css) H
+Script(js) H
+Div(children) H
+Class(name) H
+Attr(name, value) H
+Build() string
}
class AdminSkin
class ChatSkin
class CreativeSkin
class DevSkin
class LightSkin
class MinimalSkin
class HighContrastSkin
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
ISkin <|.. CreativeSkin
ISkin <|.. DevSkin
ISkin <|.. LightSkin
ISkin <|.. MinimalSkin
ISkin <|.. HighContrastSkin
SkinManager --> ISkin : "creates instances"
AdminSkin --> CssBuilder : "uses"
ChatSkin --> CssBuilder : "uses"
CreativeSkin --> CssBuilder : "uses"
DevSkin --> CssBuilder : "uses"
LightSkin --> CssBuilder : "uses"
MinimalSkin --> CssBuilder : "uses"
HighContrastSkin --> CssBuilder : "uses"
AdminSkin --> H : "renders"
ChatSkin --> H : "renders"
CreativeSkin --> H : "renders"
DevSkin --> H : "renders"
LightSkin --> H : "renders"
MinimalSkin --> H : "renders"
HighContrastSkin --> H : "renders"
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)

## Detailed Component Analysis

### ISkin Interface Contract
- Identifiers: Code and Name provide stable identification and display names.
- PreviewInfo: Supplies icon emoji, description, and representative colors for the skin selector UI.
- Theme variables: GetThemeVariables returns a CssBuilder containing :root variable definitions and base rules.
- Layouts: RenderLayout wraps application content; RenderErrorPage renders error shells consistently per skin.
- Customization: GetCustomStyles adds component-specific CSS; GetScripts injects theme-related JavaScript.

Implementation notes:
- Each built-in skin implements these methods and typically delegates to internal helper methods for styles and scripts.
- The preview palette aligns with the skin’s visual identity and helps users choose themes.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)

### SkinManager and Runtime Selection
- Registration: RegisterSkin validates types implementing ISkin and stores mappings.
- Discovery: DiscoverSkins scans assemblies for concrete classes implementing ISkin and registers them automatically.
- Retrieval: GetSkin(code) instantiates a skin by code; GetSkin() reads the active skin from configuration.
- Metadata: GetAvailableSkins lists codes; GetSkinName maps codes to display names.

Runtime flow:
- Application config contains WebSkin which holds the active skin code.
- SkinManager.GetSkin() resolves the current skin instance based on this setting.

```mermaid
sequenceDiagram
participant Cfg as "AppConfigData"
participant SM as "SkinManager"
participant Sk as "ISkin"
Cfg->>SM : Read WebSkin
SM->>SM : GetSkin(WebSkin)
SM-->>Cfg : ISkin instance
Note over Cfg,Sk : Active skin resolved from configuration
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

### CSS Variables and Color Schemes
Each skin defines a set of CSS variables under :root using CssBuilder.WithVariable. Common tokens include:
- Backgrounds: --bg-primary, --bg-secondary, --bg-card, --bg-sidebar
- Borders: --border, --border-color
- Text: --text-primary, --text-secondary, --text-inverse
- Accents: --accent-primary, --accent-success, --accent-warning, --accent-danger, --accent-error, --accent-info

Usage patterns:
- Base styles reference variables for body background and text color.
- Component styles (buttons, inputs, cards, badges, avatars, bubbles, progress bars, tabs, tags) consume variables for consistent theming.
- Some skins add extra tokens like --accent-warm or --accent-secondary for nuanced palettes.

Examples of variable sets:
- Admin: enterprise console palette with neutral backgrounds and blue accent.
- Chat: modern dark blue with vibrant accents.
- Creative: warm artistic tones with soft shadows and gradients.
- Dev: GitHub-style dark theme with monospace typography.
- Light: clean light office theme optimized for readability.
- Minimal: distraction-free minimalism with serif fonts and high legibility.
- High Contrast: accessibility-focused with stark contrast and vivid accents.

**Section sources**
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)

### Layout Variations and Page Rendering
- RenderLayout produces a complete HTML page wrapping content with skin-specific styles and scripts.
- RenderErrorPage provides a consistent error shell per skin.
- H.PageElement constructs html/head/body structure; H.Style and H.Script embed generated CSS and JS.
- H.Div(content).Class("container") places application content within a themed container.

Built-in skins follow a similar pattern:
- Inject styles and scripts into head.
- Wrap content in a container div.
- Provide error page rendering with localized headings and links.

**Section sources**
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

### Responsive Breakpoints and Media Queries
- CssBuilder supports @media blocks via Media and EndMedia methods.
- While built-in skins primarily rely on CSS variables and flexible layouts, you can add responsive rules inside GetCustomStyles or GetThemeCss using CssBuilder.Media.
- Recommended breakpoints:
  - Mobile: max-width 480px
  - Tablet: max-width 768px
  - Desktop: min-width 1024px
- Use relative units (rem, em, %) and fluid spacing to improve adaptability.

[No sources needed since this section provides general guidance]

### Creating Custom Skins
Steps:
1. Implement ISkin:
   - Define Code and Name.
   - Provide PreviewInfo with representative colors and description.
   - Implement GetThemeVariables to return CSS variables.
   - Implement RenderLayout and RenderErrorPage to render shells.
   - Optionally implement GetCustomStyles and GetScripts for advanced behavior.
2. Register the skin:
   - Use SkinManager.RegisterSkin(type) or SkinManager.DiscoverSkins(assembly) to auto-register.
3. Activate the skin:
   - Set WebSkin in configuration to your skin’s Code.

Example references:
- See any built-in skin file for a complete implementation pattern.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)

### Overriding Styles and Enhancing Interactions
- Override styles:
  - Extend GetCustomStyles to add or refine component rules.
  - Use CssBuilder.Selector and Property to target existing classes.
  - Leverage variables to maintain consistency.
- Add interactions:
  - Implement GetScripts to return JsSyntax for theme toggles or dynamic behaviors.
  - Embed scripts via H.Script in RenderLayout.

References:
- CssBuilder APIs for building CSS and media queries.
- H APIs for embedding styles and scripts.

**Section sources**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

### Runtime Theme Switching
- Change WebSkin in configuration to switch the active skin at runtime.
- SkinManager.GetSkin() resolves the current skin based on the configured code.
- Pages rendered after the change will use the new skin’s variables, styles, and layout.

```mermaid
flowchart TD
Start(["User changes WebSkin"]) --> UpdateCfg["Update AppConfigData.WebSkin"]
UpdateCfg --> Resolve["SkinManager.GetSkin()"]
Resolve --> NewSkin{"Skin found?"}
NewSkin --> |Yes| Apply["Next page renders with new skin"]
NewSkin --> |No| Fallback["Fallback to default or null"]
Apply --> End(["Done"])
Fallback --> End
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

## Dependency Analysis
- ISkin depends on CssBuilder and H for generating CSS and HTML.
- Built-in skins depend on ISkin, CssBuilder, and H.
- SkinManager depends on ISkin and uses reflection to discover implementations.
- AppConfigData provides the WebSkin configuration key consumed by SkinManager.

```mermaid
graph LR
IS["ISkin"] --> CB["CssBuilder"]
IS --> HT["H"]
AM["AdminSkin"] --> IS
CH["ChatSkin"] --> IS
CR["CreativeSkin"] --> IS
DV["DevSkin"] --> IS
LG["LightSkin"] --> IS
MM["MinimalSkin"] --> IS
HC["HighContrastSkin"] --> IS
SM["SkinManager"] --> IS
CFG["AppConfigData"] --> SM
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

## Performance Considerations
- Prefer CSS variables for colors and tokens to minimize style duplication and enable fast theme switches.
- Keep GetCustomStyles focused; avoid overly broad selectors that cause reflows.
- Use CssBuilder.Media sparingly; large rule sets increase payload size.
- Minimize GetScripts complexity; defer heavy logic until needed.
- Avoid excessive inline styles; prefer class-based rules driven by variables.
- Consider lazy-loading non-critical styles or scripts if expanding to many skins.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Skin not applied:
  - Verify WebSkin in configuration matches a registered skin code.
  - Ensure the skin type is registered via RegisterSkin or discovered via DiscoverSkins.
- Missing styles:
  - Confirm GetThemeVariables and GetCustomStyles are returning expected variables and rules.
  - Check that RenderLayout includes both styles and scripts.
- Error page looks incorrect:
  - Validate RenderErrorPage uses the same variables and classes as RenderLayout.
- Variable not recognized:
  - Ensure variables are defined in :root via CssBuilder.WithVariable before being referenced.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

## Conclusion
The skin and theming system centers on a clear ISkin contract, composable CSS variables, and straightforward layout rendering. Built-in skins demonstrate diverse aesthetics while sharing a common foundation. By leveraging CssBuilder and H, developers can create custom skins, override styles, and add interactive scripts. Runtime switching is driven by configuration, enabling flexible user experiences. Following the performance and compatibility recommendations ensures smooth operation across devices and browsers.

## Appendices

### CSS Variable Reference Summary
Common variables used across skins:
- Backgrounds: --bg-primary, --bg-secondary, --bg-card, --bg-sidebar
- Borders: --border, --border-color
- Text: --text-primary, --text-secondary, --text-inverse
- Accents: --accent-primary, --accent-success, --accent-warning, --accent-danger, --accent-error, --accent-info
- Extended tokens (optional): --accent-warm, --accent-secondary

[No sources needed since this section summarizes concepts]

### Browser Compatibility Strategies
- Use standard CSS variables supported by all modern browsers.
- Provide fallback values where appropriate (e.g., var(--token, fallback)).
- Avoid experimental features in core styles; keep them optional in GetScripts or advanced GetCustomStyles.
- Test across desktop and mobile viewports using recommended breakpoints.

[No sources needed since this section provides general guidance]