# Skin Theming System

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
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the skin theming system that enables multiple visual themes across the web UI. It covers the ISkin interface, built-in skins (AdminSkin, ChatSkin, CreativeSkin, DevSkin, HighContrastSkin, LightSkin, MinimalSkin), and how skins are discovered and switched at runtime. It also documents CSS organization via CssBuilder, theme variables, responsive design patterns, accessibility considerations, and how to create custom skins, override styles, and implement dark/light mode support. Finally, it clarifies the relationship between skins, components, and localization.

## Project Structure
The skinning system is implemented under the Web layer:
- Interface and manager: ISkin.cs
- Built-in skins: Skins/*.cs
- CSS generation utilities: CssBuilder.cs
- Controllers use the active skin for rendering pages

```mermaid
graph TB
subgraph "Web Layer"
A["ISkin.cs"]
B["CssBuilder.cs"]
C["Skins/AdminSkin.cs"]
D["Skins/ChatSkin.cs"]
E["Skins/CreativeSkin.cs"]
F["Skins/DevSkin.cs"]
G["Skins/HighContrastSkin.cs"]
H["Skins/LightSkin.cs"]
I["Skins/MinimalSkin.cs"]
J["Controllers/* (use SkinManager)"]
end
A --> C
A --> D
A --> E
A --> F
A --> G
A --> H
A --> I
B --> C
B --> D
B --> E
B --> F
B --> G
B --> H
B --> I
J --> A
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

## Core Components
- ISkin interface: Defines the contract for a visual theme including metadata, theme variables, layout rendering, error page rendering, custom styles, and optional scripts.
- SkinPreviewInfo: Provides preview metadata (icon, description, palette) used by the skin selector UI.
- SkinManager: Registers and discovers skins, resolves the active skin from configuration, and exposes helper methods to list available skins and names.
- CssBuilder: Fluent API to generate CSS with variables, selectors, media queries, keyframes, and inline styles.

Key responsibilities:
- Theme definition: Each skin implements ISkin and provides consistent variable sets and component styles.
- Layout composition: RenderLayout wraps content with head elements (styles/scripts) and a container.
- Error handling: RenderErrorPage renders an error view using the same theme.
- Customization: GetCustomStyles and GetScripts allow per-skin overrides.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)

## Architecture Overview
At runtime, controllers request the active skin through SkinManager. The active skin produces CSS variables and styles, which are injected into the page head. Content is then wrapped by the skin’s layout.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Controller as "Controller"
participant Manager as "SkinManager"
participant Skin as "ISkin implementation"
participant CSS as "CssBuilder"
Client->>Controller : "HTTP GET /page"
Controller->>Manager : "GetSkin()"
Manager-->>Controller : "ISkin instance or null"
alt "No configured skin"
Controller->>Controller : "Fallback to default skin"
end
Controller->>Skin : "RenderLayout(content)"
Skin->>CSS : "GetThemeVariables().Build()"
Skin->>CSS : "GetCustomStyles().Build()"
Skin-->>Controller : "HTML with <style> and <script>"
Controller-->>Client : "Response HTML"
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

## Detailed Component Analysis

### ISkin Contract and Data Model
- Code and Name: Unique identifier and display name for selection and logging.
- PreviewInfo: Palette and icon for the skin selector UI.
- GetThemeVariables(): Returns CSS variables defining colors, typography tokens, and semantic roles.
- RenderLayout(H content): Wraps content with head resources and a root container.
- RenderErrorPage(H message): Renders an error page styled by the current skin.
- GetCustomStyles(): Additional CSS beyond variables (component-level rules).
- GetScripts(): Optional JavaScript for theme interactions.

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
class SkinPreviewInfo {
+string Icon
+string Description
+string BackgroundColor
+string SecondaryBgColor
+string CardColor
+string AccentColor
+string TextColor
+string BorderColor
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
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)

### Built-in Skins Overview
Each built-in skin follows the same pattern:
- Provide a unique Code and Name.
- Define PreviewInfo for the selector UI.
- Implement GetThemeVariables() to set CSS variables.
- Implement GetCustomStyles() for component-level styling.
- Implement RenderLayout/H and RenderError/H to produce complete HTML.

Highlights:
- AdminSkin: Enterprise console look with light backgrounds and structured components.
- ChatSkin: Modern dark blue theme optimized for chat interfaces.
- CreativeSkin: Warm artistic theme with soft gradients and rounded components.
- DevSkin: Dark developer-focused theme with monospace fonts and compact controls.
- HighContrastSkin: Accessibility-first high contrast theme with strong color differentiation.
- LightSkin: Clean light office theme suitable for reading and writing.
- MinimalSkin: Distraction-free minimal theme with generous line-height and serif typography.

**Section sources**
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

### CSS Organization and Theme Variables
- CssBuilder supports:
  - WithVariable(name, value) to define CSS variables under :root.
  - Selector(...).Property(...) to build rule blocks.
  - Media(condition) ... EndMedia() for responsive rules.
  - Keyframes(...) for animations.
  - InlineProperty(...) and BuildInline() for element-level styles.
- Skins typically:
  - Set semantic variables (e.g., --bg-primary, --text-primary, --accent-primary).
  - Apply variables to base components (.btn, .card, .input, .badge, etc.).
  - Optionally add media queries for responsiveness.

Best practices:
- Prefer semantic variables over hard-coded colors.
- Keep component classes stable across skins; vary only variables and small overrides.
- Use GetCustomStyles() for skin-specific tweaks without duplicating base rules.

**Section sources**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

### Responsive Design Patterns
- Use CssBuilder.Media(condition) to define breakpoints and adjust layouts.
- Common patterns:
  - Adjust container max-width and padding on smaller screens.
  - Switch from multi-column to single-column layouts.
  - Increase touch targets and font sizes for mobile.
- Ensure all interactive components remain accessible and legible at various sizes.

[No sources needed since this section provides general guidance]

### Accessibility Considerations
- HighContrastSkin demonstrates strong color contrast and clear focus indicators.
- Recommendations:
  - Maintain sufficient contrast ratios for text and interactive elements.
  - Avoid relying solely on color to convey meaning; use icons/text where possible.
  - Ensure keyboard navigation and focus order are logical.
  - Provide descriptive labels and ARIA attributes when adding custom components.

**Section sources**
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)

### Skin Switching Mechanisms
- SkinManager.GetSkin() reads the active skin code from application configuration and returns the corresponding ISkin instance.
- If no skin is configured, controllers fall back to a default skin (e.g., ChatSkin).
- Some controllers support selecting a skin via query parameters for testing and development.

```mermaid
flowchart TD
Start(["Request Received"]) --> Resolve["Resolve Active Skin<br/>from Config"]
Resolve --> HasSkin{"Skin Found?"}
HasSkin --> |Yes| UseSkin["Use Configured Skin"]
HasSkin --> |No| Fallback["Fallback to Default Skin"]
UseSkin --> Render["Render Layout with Styles/Scripts"]
Fallback --> Render
Render --> End(["Return HTML"])
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

### Relationship Between Skins, Components, and Localization
- Skins provide visual presentation; they do not manage content strings.
- Localization is handled separately (e.g., HelpLocalization* files) and is independent of skin selection.
- Components should consume localized strings via the localization system while applying skin-driven styles.

[No sources needed since this section doesn't analyze specific files]

### Creating Custom Skins
Steps:
1. Create a new class implementing ISkin.
2. Provide a unique Code and Name.
3. Define PreviewInfo for the skin selector UI.
4. Implement GetThemeVariables() to set CSS variables.
5. Implement GetCustomStyles() for component-level styling.
6. Implement RenderLayout(H content) and RenderError(H message) to wrap content and errors.
7. Optionally implement GetScripts() for theme-specific interactions.
8. Register the skin type with SkinManager (manual registration or discovery).

Example references:
- See any built-in skin for a complete example structure.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

### Overriding Styles
Approaches:
- Prefer overriding CSS variables in GetThemeVariables() to change colors and tokens globally.
- Use GetCustomStyles() to add or refine component rules specific to your skin.
- Avoid duplicating entire style blocks; keep shared component classes stable.

**Section sources**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)

### Implementing Dark/Light Mode Support
Options:
- Provide separate skins (e.g., LightSkin vs. DevSkin) and switch via configuration or query parameter.
- Extend GetScripts() to toggle a data attribute or class on the document root and use CSS variables to adapt colors dynamically.
- Persist user preference in client storage and apply on load.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- Skins depend on CssBuilder for generating CSS.
- Controllers depend on SkinManager to resolve the active skin.
- SkinManager depends on application configuration to determine the active skin code.

```mermaid
graph LR
Controllers["Controllers"] --> Manager["SkinManager"]
Manager --> ISkin["ISkin"]
ISkin --> Skins["Built-in Skins"]
Skins --> CSSB["CssBuilder"]
```

**Diagram sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

## Performance Considerations
- Minimize redundant CSS: prefer variables and shared component classes.
- Defer heavy JS: only include necessary scripts per skin.
- Cache generated CSS if appropriate for your hosting model.
- Avoid excessive media queries; group related rules.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues:
- No skin applied: ensure a valid skin code is configured or verify fallback behavior in controllers.
- Styles not updating: confirm that GetThemeVariables() and GetCustomStyles() are included in the page head.
- Error pages look wrong: verify RenderError(H message) uses the same theme variables and styles.

Diagnostic tips:
- Inspect the rendered HTML to see if <style> tags contain expected variables.
- Check browser dev tools for CSS variable values and computed styles.
- Validate that the active skin instance is resolved correctly by SkinManager.

**Section sources**
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)

## Conclusion
The skin theming system provides a clean, extensible way to customize the web UI appearance. By adhering to the ISkin contract, leveraging CssBuilder for CSS generation, and following best practices for variables and component classes, you can create maintainable, accessible, and responsive themes. Skin switching is driven by configuration with sensible defaults, enabling both global and per-request customization.

## Appendices

### Quick Reference: Built-in Skins
- AdminSkin: Enterprise console style.
- ChatSkin: Modern dark blue chat theme.
- CreativeSkin: Warm artistic theme.
- DevSkin: Developer-focused dark theme.
- HighContrastSkin: Accessibility-focused high contrast.
- LightSkin: Clean light office theme.
- MinimalSkin: Distraction-free minimal theme.

**Section sources**
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.App/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.App/Web/Skins/DevSkin.cs)
- [HighContrastSkin.cs](file://src/SiliconLife.App/Web/Skins/HighContrastSkin.cs)
- [LightSkin.cs](file://src/SiliconLife.App/Web/Skins/LightSkin.cs)
- [MinimalSkin.cs](file://src/SiliconLife.App/Web/Skins/MinimalSkin.cs)