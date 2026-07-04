# Interactive Components

<cite>
**Referenced Files in This Document**
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TabsComponent.cs](file://src/SiliconLife.App/Web/Component/TabsComponent.cs)
- [AccordionComponent.cs](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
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
This document provides comprehensive documentation for interactive UI components: ButtonComponent, ModalComponent, TabsComponent, and AccordionComponent. It explains user interaction patterns, event handling, state management, animation support, modal lifecycle management, tab switching logic, accordion expansion/collapse behavior, and button states. It also covers accessibility requirements, keyboard navigation, touch interactions, and practical examples for building complex workflows using these components.

## Project Structure
The interactive components are implemented as server-side C# classes that render HTML via a lightweight DOM-like builder (H). Each component extends a common base class to share ID, CSS class, inline styles, and custom attributes. The rendering pipeline composes nested H elements into final HTML strings.

```mermaid
graph TB
subgraph "Components"
Btn["ButtonComponent"]
Modal["ModalComponent"]
Tabs["TabsComponent"]
Acc["AccordionComponent"]
end
Base["ComponentBase"]
HBuilder["H (HTML Builder)"]
BehaviorSys["Behavior (JS flow)"]
Btn --> Base
Modal --> Base
Tabs --> Base
Acc --> Base
Btn --> HBuilder
Modal --> HBuilder
Tabs --> HBuilder
Acc --> HBuilder
Btn --> BehaviorSys
```

**Diagram sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

## Core Components
- ButtonComponent: Renders a <button> with text, type, disabled state, custom attributes, and click handlers. Supports both typed behaviors and raw JavaScript.
- ModalComponent: Renders a Bootstrap-compatible modal dialog with title, body, footer, size, and backdrop behavior. Uses data attributes for toggling and ARIA attributes for accessibility.
- TabsComponent: Renders a tabbed interface with nav list and panes. Tracks active tab and renders appropriate roles and ARIA attributes.
- AccordionComponent: Renders collapsible sections with headers and bodies. Manages open/close state per item and uses collapse data attributes.

All components inherit from ComponentBase, which centralizes ID, class, style, and attribute management. Rendering is performed by composing H elements and converting them to HTML strings.

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

## Architecture Overview
The components follow a declarative composition pattern:
- Configuration methods set internal state (e.g., text, size, items).
- Render() builds an H tree representing the component’s DOM structure.
- H.Build() serializes the tree to HTML, including escaping and indentation.
- Event wiring uses either Behavior (typed JS flows) or raw JS strings.

```mermaid
classDiagram
class ComponentBase {
+string? Id
+string? Class
+CssBuilder? Style
+Dictionary~string,string~ Attributes
+Render() H
}
class ButtonComponent {
-string _text
-string _type
-bool _disabled
-string? _onclick
+Text(text)
+Type(type)
+Disabled(disabled)
+OnClick(behavior)
+OnClickRaw(js)
+Render() H
}
class ModalComponent {
-string _title
-ComponentBase? _body
-ComponentBase? _footer
-string _size
-bool _staticBackdrop
+Title(title)
+Body(body)
+Footer(footer)
+Size(size)
+StaticBackdrop(static_)
+Render() H
}
class TabsComponent {
-(Id,Label,Content)[] _tabs
-string _activeTabId
+AddTab(id,label,content)
+Active(tabId)
+Render() H
}
class AccordionComponent {
-(Id,Title,Content,IsOpen)[] _items
+AddItem(id,title,content,isOpen)
+Render() H
}
class H {
+Attr(name,value)
+Id(id)
+Class(className)
+OnClick(handler)
+Build() string
}
class Behavior {
+Call(js)
+Validate(validation)
+Then(action)
+OnSuccess(success)
+OnError(error)
+Step(js)
+Build() string
}
ButtonComponent --|> ComponentBase
ModalComponent --|> ComponentBase
TabsComponent --|> ComponentBase
AccordionComponent --|> ComponentBase
ButtonComponent --> H : "renders"
ModalComponent --> H : "renders"
TabsComponent --> H : "renders"
AccordionComponent --> H : "renders"
ButtonComponent --> Behavior : "uses"
```

**Diagram sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

## Detailed Component Analysis

### ButtonComponent
- Purpose: Provides a configurable button with text, type, disabled state, and click behavior.
- User Interaction Patterns:
  - Click triggers configured behavior or raw JS.
  - Disabled state prevents interaction and sets the disabled attribute.
- Event Handling:
  - OnClick(Behavior): Builds typed JS flow and attaches to onclick.
  - OnClickRaw(string): Attaches raw JS directly.
- State Management:
  - Internal fields store text, type, disabled, and onclick handler.
  - Inherits ID, class, style, and attributes from ComponentBase.
- Animation Support:
  - No built-in animations; styling can be applied via CSS classes or inline styles.
- Accessibility:
  - Renders a native <button>, ensuring default keyboard activation.
  - Use aria-* attributes via Attr() when needed.
- Keyboard Navigation:
  - Focusable by default; Enter/Space activates click.
- Touch Interactions:
  - Standard touch-to-click behavior on mobile.

```mermaid
sequenceDiagram
participant Dev as "Developer Code"
participant Btn as "ButtonComponent"
participant H as "H Builder"
participant Browser as "Browser"
Dev->>Btn : Configure Text/Type/Disabled/OnClick
Dev->>Btn : Render()
Btn->>H : Build button element with attrs/text
H-->>Btn : H node
Btn-->>Dev : H root
Dev->>H : Build() -> HTML string
H-->>Dev : HTML
Dev->>Browser : Render HTML
Browser->>Browser : User clicks button
Browser->>Browser : Execute onclick handler
```

**Diagram sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

### ModalComponent
- Purpose: Renders a modal dialog with header, body, footer, size options, and backdrop behavior.
- User Interaction Patterns:
  - Opened/closed via Bootstrap data attributes (data-bs-dismiss).
  - Optional static backdrop prevents closing on background click.
- Event Handling:
  - Close button wired with data-bs-dismiss="modal".
  - Custom actions can be added via Body/Footer components.
- State Management:
  - Title, body/footer components, size, and static backdrop flag stored internally.
  - tabindex="-1" enables programmatic focus.
- Animation Support:
  - Relies on Bootstrap’s modal transitions (fade/show) through CSS classes.
- Accessibility:
  - Uses role/tabindex and aria-label on close button.
  - Ensure unique IDs and proper focus management at the page level.
- Keyboard Navigation:
  - Escape closes modal if backdrop is not static.
  - Focus trap typically handled by Bootstrap.
- Touch Interactions:
  - Tap outside closes unless static backdrop is enabled.

```mermaid
flowchart TD
Start(["Render Modal"]) --> BuildRoot["Create root div with 'modal' class"]
BuildRoot --> SetAttrs["Set id/class/style/attributes"]
SetAttrs --> AddDialog["Create modal-dialog with optional size class"]
AddDialog --> AddContent["Create modal-content"]
AddContent --> Header["Create modal-header with title and close button"]
Header --> BodyCheck{"Has body?"}
BodyCheck --> |Yes| AddBody["Create modal-body and add content"]
BodyCheck --> |No| FooterCheck{"Has footer?"}
AddBody --> FooterCheck
FooterCheck --> |Yes| AddFooter["Create modal-footer and add content"]
FooterCheck --> |No| End(["Return modal"])
AddFooter --> End
```

**Diagram sources**
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

**Section sources**
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

### TabsComponent
- Purpose: Renders a tabbed interface with a navigation list and corresponding content panes.
- User Interaction Patterns:
  - Clicking a tab switches the active pane.
  - Default active tab can be set explicitly or defaults to first added tab.
- Event Handling:
  - Uses data-bs-toggle="tab" and data-bs-target to delegate switching to Bootstrap.
- State Management:
  - Maintains list of tabs and current active tab ID.
  - Computes active classes and ARIA attributes during render.
- Animation Support:
  - Uses fade and show/active classes for transitions.
- Accessibility:
  - Sets role="tablist", role="tab", role="tabpanel", aria-controls, aria-selected, aria-labelledby.
- Keyboard Navigation:
  - Arrow keys navigate tabs; Enter/Space activates selected tab (handled by Bootstrap).
- Touch Interactions:
  - Tap a tab to switch content.

```mermaid
flowchart TD
Start(["Render Tabs"]) --> InitContainer["Create container div with id/class/style/attrs"]
InitContainer --> NavUl["Create ul.nav-tabs with role='tablist'"]
NavUl --> ForEachTab["For each tab: create li.nav-item and button.nav-link"]
ForEachTab --> ActiveCheck{"Is tab active?"}
ActiveCheck --> |Yes| MarkActive["Add 'active' class and aria-selected='true'"]
ActiveCheck --> |No| MarkInactive["Mark inactive and aria-selected='false'"]
MarkActive --> ContentDiv["Create div.tab-content"]
MarkInactive --> ContentDiv
ContentDiv --> ForEachPane["For each tab: create div.tab-pane with id and ARIA"]
ForEachPane --> PaneActive{"Is pane active?"}
PaneActive --> |Yes| ShowPane["Add 'show active' classes"]
PaneActive --> |No| HidePane["Keep hidden"]
ShowPane --> End(["Return container"])
HidePane --> End
```

**Diagram sources**
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

**Section sources**
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

### AccordionComponent
- Purpose: Renders collapsible sections where clicking a header toggles its associated content.
- User Interaction Patterns:
  - Clicking a header expands/collapses the corresponding panel.
  - Multiple items can be defined; each has independent open state.
- Event Handling:
  - Uses data-bs-toggle="collapse" and data-bs-target to delegate toggling to Bootstrap.
- State Management:
  - Stores items with open flags; computes collapsed/expanded classes and aria-expanded accordingly.
- Animation Support:
  - Uses collapse and show classes for smooth transitions.
- Accessibility:
  - Uses aria-expanded, aria-controls, and aria-labelledby to convey state to assistive technologies.
- Keyboard Navigation:
  - Focus on header; Enter/Space toggles panel.
- Touch Interactions:
  - Tap header to toggle content.

```mermaid
flowchart TD
Start(["Render Accordion"]) --> Root["Create root div with 'accordion' class"]
Root --> ForEachItem["For each item: create div.accordion-item"]
ForEachItem --> Header["Create h2.accordion-header with button.accordion-button"]
Header --> ToggleAttrs["Set data-bs-toggle='collapse' and data-bs-target='#collapse-{id}'"]
ToggleAttrs --> ARIA["Set aria-expanded and aria-controls based on IsOpen"]
ARIA --> CollapseDiv["Create div.accordion-collapse with id 'collapse-{id}'"]
CollapseDiv --> Body["Create div.accordion-body and add item content"]
Body --> AppendItem["Append item to accordion"]
AppendItem --> Next{"More items?"}
Next --> |Yes| ForEachItem
Next --> |No| End(["Return accordion"])
```

**Diagram sources**
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

**Section sources**
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)

## Dependency Analysis
- All components depend on ComponentBase for shared configuration and rendering helpers.
- Components compose H nodes to build the DOM tree and serialize to HTML.
- ButtonComponent optionally depends on Behavior for structured JS flows.
- Modal, Tabs, and Accordion rely on Bootstrap data attributes for interactivity and animations.

```mermaid
graph LR
Base["ComponentBase"] --> Btn["ButtonComponent"]
Base --> Modal["ModalComponent"]
Base --> Tabs["TabsComponent"]
Base --> Acc["AccordionComponent"]
Btn --> H["H Builder"]
Modal --> H
Tabs --> H
Acc --> H
Btn --> Beh["Behavior"]
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

## Performance Considerations
- Rendering cost scales with number of tabs/accordion items due to iterative DOM construction.
- Avoid excessive inline styles; prefer CSS classes for better caching and reduced payload.
- Reuse component instances where possible to minimize object allocation.
- Keep modal content minimal; defer heavy rendering until the modal is opened if feasible.
- Prefer Behavior over raw JS for maintainability and potential optimization opportunities.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Buttons do not trigger events:
  - Verify OnClick or OnClickRaw is set and the rendered HTML includes onclick.
  - Check that the button is not disabled unintentionally.
- Modal does not close:
  - Ensure data-bs-dismiss="modal" is present on the close button.
  - If StaticBackdrop is true, confirm expected behavior (background click will not close).
- Tabs do not switch:
  - Confirm data-bs-toggle="tab" and data-bs-target point to correct pane IDs.
  - Ensure only one pane has show/active classes at any time.
- Accordion panels do not toggle:
  - Verify data-bs-toggle="collapse" and data-bs-target match the collapse IDs.
  - Check aria-expanded reflects actual state.
- Accessibility issues:
  - Validate presence of role, aria-controls, aria-labelledby, and aria-selected/aria-expanded.
  - Ensure focus management and keyboard activation work as expected.

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
- [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)
- [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)

## Conclusion
These components provide a robust foundation for interactive UIs within the application. They leverage a simple rendering system and Bootstrap conventions for consistent behavior and accessibility. By combining buttons, modals, tabs, and accordions, developers can construct complex workflows while maintaining clarity and performance.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Implementation Examples

- Complex workflow with modal confirmation:
  - Use ButtonComponent to trigger a ModalComponent containing confirmation content and action buttons.
  - Wire success/error callbacks via Behavior to update UI after confirmation.
  - Reference paths:
    - [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
    - [ModalComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/ModalComponent.cs#L19-L129)
    - [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

- Tabbed interface with dynamic content:
  - Create TabsComponent and add multiple tabs with distinct IDs and labels.
  - Set default active tab via Active method or rely on first-added default.
  - Reference paths:
    - [TabsComponent.cs:19-106](file://src/SiliconLife.App/Web/Component/TabsComponent.cs#L19-L106)

- Collapsible content sections:
  - Build AccordionComponent and add items with titles and content.
  - Control initial open state per item via isOpen parameter.
  - Reference paths:
    - [AccordionComponent.cs:19-87](file://src/SiliconLife.App/Web/Component/AccordionComponent.cs#L19-L87)

- Button states and interactions:
  - Toggle disabled state based on form validity or loading indicators.
  - Attach Behavior for validation, action, and success/error handling.
  - Reference paths:
    - [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
    - [Behavior.cs:19-99](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L99)

### Accessibility Checklist
- Buttons:
  - Use native <button> semantics; ensure aria-* attributes when needed.
- Modals:
  - Provide descriptive titles and close button with aria-label.
  - Manage focus and ensure Escape closes unless static backdrop is intended.
- Tabs:
  - Maintain role="tablist", role="tab", role="tabpanel", and correct aria relationships.
- Accordions:
  - Reflect expanded state via aria-expanded and link controls via aria-controls.

[No sources needed since this section provides general guidance]