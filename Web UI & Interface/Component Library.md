# Component Library

<cite>
**Referenced Files in This Document**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [ChartComponent.cs](file://src/SiliconLife.App/Web/Component/ChartComponent.cs)
- [CalendarComponent.cs](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [InputComponent.cs](file://src/SiliconLife.App/Web/Component/InputComponent.cs)
- [SelectComponent.cs](file://src/SiliconLife.App/Web/Component/SelectComponent.cs)
- [TextareaComponent.cs](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs)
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
This document describes the component library system used in the Web UI layer. It explains the ComponentBase architecture and inheritance patterns, details individual components (forms, buttons, charts, calendars, tables, and interactive elements), and documents properties, events, styling, and customization. It also covers component lifecycle, state management via Behavior and DOM updates, DOM manipulation, reusability, performance, accessibility, and guidelines for creating custom components.

## Project Structure
The component library resides under the Web UI project and is organized around a small set of core abstractions:
- ComponentBase: shared base for all UI components
- H: a lightweight HTML builder for constructing nodes and serializing to strings
- Behavior and Js: a declarative behavior DSL and JavaScript code generator
- DomUpdate: a model for server-sent DOM updates
- Component factory: centralized creation of components
- Concrete components: forms, inputs, selects, textareas, buttons, tables, calendars, charts, and others

```mermaid
graph TB
subgraph "Core Abstractions"
CB["ComponentBase.cs"]
H["H.cs"]
Beh["Behavior.cs"]
JS["Js.cs"]
DU["DomUpdate.cs"]
end
subgraph "Factory"
CF["Component.cs"]
end
subgraph "Concrete Components"
FC["FormComponent.cs"]
BC["ButtonComponent.cs"]
CC["ChartComponent.cs"]
CalC["CalendarComponent.cs"]
TC["TableComponent.cs"]
IC["InputComponent.cs"]
SC["SelectComponent.cs"]
TAC["TextareaComponent.cs"]
end
CF --> BC
CF --> FC
CF --> TC
CF --> CalC
CF --> CC
CF --> IC
CF --> SC
CF --> TAC
BC --> CB
FC --> CB
TC --> CB
CalC --> CB
CC --> CB
IC --> CB
SC --> CB
TAC --> CB
BC --> H
FC --> H
TC --> H
CalC --> H
CC --> H
IC --> H
SC --> H
TAC --> H
FC --> Beh
BC --> Beh
IC --> Beh
SC --> Beh
TAC --> Beh
Beh --> JS
DU --> H
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ChartComponent.cs:19-86](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L86)
- [CalendarComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L19-L105)
- [TableComponent.cs:19-131](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L131)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [SelectComponent.cs:19-169](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L19-L169)
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

## Core Components
- ComponentBase: Provides identity, styling, and attributes plus chainable setters and attribute rendering helpers.
- H: A fluent HTML builder with escaping, void-element handling, and indentation-aware serialization.
- Behavior: Declarative behavior builder for composing JS actions, validations, and callbacks.
- Js: Type-safe JS expression and validation builders.
- DomUpdate: JSON-serializable DOM update instructions for SSE-driven partial updates.

Key capabilities:
- Chainable setters for Id, Class, Style, and custom Attributes
- RenderAttributes helper to produce HTML attribute strings
- Fluent H builder for tag creation, attributes, text, and children
- Behavior composition with validation, steps, success/error handlers
- DOM updates via SSE with append/replace/remove/prepend actions

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Architecture Overview
The component architecture follows a layered pattern:
- Factory layer: Component.cs centralizes component creation
- Base layer: ComponentBase defines common properties and rendering hooks
- Builder layer: H constructs DOM nodes and serializes them
- Behavior layer: Behavior + Js define client-side interaction logic
- Update layer: DomUpdate models server-to-client DOM mutations

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+string Style
+Dictionary~string,string~ Attributes
+SetId(id) T
+SetClass(className) T
+SetStyle(style) T
+SetAttr(name,value) T
+Render() string
#RenderAttributes() string
}
class H {
+string TagName
+Attr(name,value) H
+Id(id) H
+Class(className) H
+Text(text) H
+Add(child) H
+Build() string
}
class Behavior {
+Then(js) Behavior
+OnSuccess(js) Behavior
+OnError(js) Behavior
+Step(js) Behavior
+Build() string
}
class Js {
+Id(id) JsExpression
+Query(selector) JsExpression
+Call(target,method,args) JsExpression
+Str(value) JsExpression
+Num(n) JsExpression
+Value(el) JsExpression
+SetValue(el,val) JsExpression
+Validate(cond) JsValidation
}
class DomUpdate {
+string Target
+string Action
+string Html
+ToJson() string
}
class ComponentFactory {
+Button() ButtonComponent
+Input() InputComponent
+Div() DivComponent
+Form() FormComponent
+Span() SpanComponent
+Label() LabelComponent
+Textarea() TextareaComponent
+Select() SelectComponent
+Table() TableComponent
+Card() CardComponent
+Message() MessageComponent
+Modal() ModalComponent
+Tabs() TabsComponent
+Accordion() AccordionComponent
+Calendar() CalendarComponent
+Tree() TreeComponent
+Chart() ChartComponent
+FileUpload() FileUploadComponent
+RichText() RichTextComponent
+FormGroup() FormGroupComponent
+H1(text) HeadingComponent
+H3(text) HeadingComponent
+H4(text) HeadingComponent
+P(text) PComponent
+A(text) AComponent
+Details() DetailsComponent
+MarkdownEditor() MarkdownEditorComponent
}
ComponentFactory --> ButtonComponent
ComponentFactory --> FormComponent
ComponentFactory --> TableComponent
ComponentFactory --> CalendarComponent
ComponentFactory --> ChartComponent
ComponentFactory --> InputComponent
ComponentFactory --> SelectComponent
ComponentFactory --> TextareaComponent
ButtonComponent --|> ComponentBase
FormComponent --|> ComponentBase
TableComponent --|> ComponentBase
CalendarComponent --|> ComponentBase
ChartComponent --|> ComponentBase
InputComponent --|> ComponentBase
SelectComponent --|> ComponentBase
TextareaComponent --|> ComponentBase
ButtonComponent --> H
FormComponent --> H
TableComponent --> H
CalendarComponent --> H
ChartComponent --> H
InputComponent --> H
SelectComponent --> H
TextareaComponent --> H
FormComponent --> Behavior
ButtonComponent --> Behavior
InputComponent --> Behavior
SelectComponent --> Behavior
TextareaComponent --> Behavior
Behavior --> Js
DomUpdate --> H
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [TableComponent.cs:19-131](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L131)
- [CalendarComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L19-L105)
- [ChartComponent.cs:19-86](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L86)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [SelectComponent.cs:19-169](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L19-L169)
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)

## Detailed Component Analysis

### ComponentBase and Factory
- ComponentBase exposes Id, Class, Style, Attributes and chainable setters. It renders attributes via RenderAttributes and requires subclasses to implement Render().
- Component factory provides static methods to instantiate all supported components, enabling a uniform creation surface.

Implementation highlights:
- Chainable setters return the concrete component type to support fluent APIs
- RenderAttributes escapes and concatenates attributes safely
- Component factory centralizes construction and supports convenience methods for headings, paragraphs, links, and details

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

### Forms and Inputs
- FormComponent composes child components, supports action/method, and integrates Behavior for onsubmit handling. It delegates rendering to H and applies base attributes.
- InputComponent supports type, name, placeholder, value, required, readonly, and event bindings via Behavior.
- SelectComponent supports options, multiple, required, and selected values.
- TextareaComponent supports placeholder, value, rows, required, and readonly.

Common patterns:
- Use Behavior.OnChange/OnInput for input events
- Use Behavior.Then/OnSuccess/OnError for structured client-side logic
- Apply base Id/Class/Style and custom Attributes for styling and targeting

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [SelectComponent.cs:19-169](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L19-L169)
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)

### Buttons
- ButtonComponent supports text, type, disabled state, and click behavior via Behavior or raw JS. It applies base attributes and toggles disabled when requested.

Usage patterns:
- Compose with Behavior to trigger server-side actions or client-side effects
- Combine with forms for submission control

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)

### Charts
- ChartComponent is a placeholder that attaches data via data-* attributes and renders a container with optional title and canvas area. It is designed for integration with a charting library on the client side.

Customization:
- Configure chart type and data points
- Apply base styling and attributes for layout and theme integration

**Section sources**
- [ChartComponent.cs:19-86](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L86)

### Calendar
- CalendarComponent renders a month grid with navigation buttons, weekday headers, and day cells. It marks today’s date and supports toggling week numbers.

Extensibility:
- Extend to emit click handlers for day selection using Behavior and integrate with DomUpdate for partial refreshes

**Section sources**
- [CalendarComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L19-L105)

### Tables
- TableComponent supports headers, rows, bordered, and striped styles. It escapes text content and builds semantic table markup.

Composition:
- AddHeader/AddRow/AddRows enable dynamic population
- Combine with Behavior for interactive features (sorting, filtering) on the client side

**Section sources**
- [TableComponent.cs:19-131](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L131)

### Behavior and JavaScript Integration
- Behavior composes validation, steps, and success/error handlers into a single JS statement string suitable for event handlers.
- Js provides safe expression building for DOM queries, element accessors, and validations.

```mermaid
sequenceDiagram
participant U as "User"
participant BTN as "ButtonComponent"
participant BEH as "Behavior"
participant JS as "Js"
participant H as "H"
U->>BTN : Click
BTN->>BEH : OnClick(Behavior)
BEH->>JS : Build()
JS-->>BEH : JS code string
BEH-->>BTN : JS code string
BTN->>H : OnClick(JS code)
H-->>BTN : HTML with onclick
BTN-->>U : Rendered button
```

**Diagram sources**
- [ButtonComponent.cs:92-134](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L92-L134)
- [Behavior.cs:84-125](file://src/SiliconLife.App/Web/Component/Behavior.cs#L84-L125)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [H.cs:127-151](file://src/SiliconLife.App/Web/H.cs#L127-L151)

**Section sources**
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)

### DOM Updates and Partial Rendering
- DomUpdate encapsulates target selector, action (append/replace/remove/prepend), and HTML payload. It serializes to JSON for SSE transport.

```mermaid
flowchart TD
Start(["Server-side Event"]) --> BuildDU["Create DomUpdate<br/>Target + Action + Html"]
BuildDU --> Serialize["Serialize to JSON"]
Serialize --> Send["Send via SSE"]
Send --> Browser["Client receives update"]
Browser --> Apply["Apply DOM mutation"]
Apply --> End(["UI Updated"])
```

**Diagram sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

**Section sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Dependency Analysis
- Concrete components depend on ComponentBase for identity and attributes, and on H for HTML construction.
- Forms and interactive components depend on Behavior and Js for event wiring.
- DomUpdate depends on JSON serialization for SSE payloads.

```mermaid
graph LR
CB["ComponentBase"] --> BC["ButtonComponent"]
CB --> FC["FormComponent"]
CB --> TC["TableComponent"]
CB --> CalC["CalendarComponent"]
CB --> CC["ChartComponent"]
CB --> IC["InputComponent"]
CB --> SC["SelectComponent"]
CB --> TAC["TextareaComponent"]
H["H"] --> BC
H --> FC
H --> TC
H --> CalC
H --> CC
H --> IC
H --> SC
H --> TAC
Beh["Behavior"] --> FC
Beh --> BC
Beh --> IC
Beh --> SC
Beh --> TAC
JS["Js"] --> Beh
DU["DomUpdate"] -.->|"JSON"| Client["Client"]
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Performance Considerations
- Prefer batching DOM updates: minimize frequent re-renders by composing Behavior steps and using DomUpdate actions strategically.
- Use data-* attributes for client-side libraries (e.g., charts) to avoid heavy client-side initialization work.
- Escape text content consistently via H.Escape and ComponentBase.RenderAttributes to prevent unnecessary reflows and XSS overhead.
- Keep attribute lists concise; leverage base Class and Style setters to reduce per-component attribute churn.
- Avoid excessive nesting in H trees; compose components thoughtfully to limit DOM depth.

## Troubleshooting Guide
- Attribute conflicts: If both base Class and explicit class are set, ensure proper concatenation via base setters.
- Escaping issues: Verify that text content is escaped using H.Escape or the provided helpers to avoid malformed HTML or XSS.
- Event wiring: Confirm that Behavior.Build produces a valid JS statement and that event attributes (e.g., onclick) are applied by the component’s Render method.
- SSE updates: Validate DomUpdate JSON shape and ensure the target selector matches an existing element.

**Section sources**
- [H.cs:19-283](file://src/SiliconLife.App/Web/H.cs#L19-L283)
- [Behavior.cs:84-125](file://src/SiliconLife.App/Web/Component/Behavior.cs#L84-L125)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Conclusion
The component library offers a cohesive, extensible foundation for building interactive UIs. ComponentBase unifies identity and styling; H streamlines HTML construction; Behavior and Js enable structured client-side logic; and DomUpdate facilitates efficient, partial DOM updates. By following the documented patterns, developers can build reusable, maintainable, and accessible components while preserving performance and composability.

## Appendices

### Component Lifecycle and State Management
- Lifecycle: Components are constructed via Component factory, configured via fluent setters, and rendered to HTML strings. Interactive state is modeled via Behavior and executed via JS expressions.
- State: ComponentBase holds identity and styling; concrete components manage their own properties (e.g., form action/method, input value). Behavior encapsulates event logic; DomUpdate drives incremental UI updates.

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

### Accessibility Compliance Guidelines
- Use semantic HTML: Prefer native elements (button, input, select, textarea, table) generated by H.
- Provide labels: Associate labels with inputs and controls; expose aria attributes via Attributes.
- Keyboard navigation: Ensure focus order and keyboard operability; consider tabindex and role attributes via Attributes.
- Text escaping: Always escape user-provided text to prevent injection and preserve semantics.

**Section sources**
- [H.cs:19-283](file://src/SiliconLife.App/Web/H.cs#L19-L283)
- [ComponentBase.cs:39-136](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L39-L136)

### Creating Custom Components
Steps:
1. Derive from ComponentBase and implement Render to produce HTML via H.
2. Expose fluent setters for properties and delegate to base setters for Id/Class/Style/Attributes.
3. Integrate Behavior for event handling when appropriate.
4. Use Attributes for arbitrary HTML attributes and data-* for client-side integrations.
5. For partial updates, construct DomUpdate instances and serialize to JSON for SSE.

Patterns:
- Composition: Build complex components from smaller components.
- Escaping: Use H.Escape for text content.
- Validation: Use Js.Validate and Behavior to model validation and branching logic.

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:19-283](file://src/SiliconLife.App/Web/H.cs#L19-L283)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-187](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L187)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)