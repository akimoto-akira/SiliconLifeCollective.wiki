# Component Framework

<cite>
**Referenced Files in This Document**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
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
This document describes the declarative UI component framework with 27 built-in components. It explains the base class, lifecycle and rendering model, property binding via fluent APIs, event handling through behaviors and inline handlers, and composition patterns for building complex views. It also documents the HTML builder (H), CSS builder (CssBuilder), and JavaScript builders (JsBuilder and Js helpers) used to generate dynamic content. Examples are provided for ButtonComponent, FormComponent, TableComponent, and ModalComponent, along with guidance on creating custom components and integrating with the view rendering pipeline.

## Project Structure
The framework is implemented under the Web layer:
- Component base and built-ins live in src/SiliconLife.App/Web/Component
- Builders for HTML, CSS, and JS live in src/SiliconLife.App/Web
- The H class provides a fluent API to build HTML trees
- CssBuilder generates CSS including variables, selectors, media queries, and keyframes
- JsBuilder provides a strongly-typed AST for generating client-side JavaScript
- Behavior and Js helpers provide a type-safe way to wire interactions into components

```mermaid
graph TB
subgraph "Web Layer"
H["H.cs<br/>HTML Builder"]
CSS["CssBuilder.cs<br/>CSS Builder"]
JSB["JsBuilder.cs<br/>JS AST Builder"]
JSH["Js.cs<br/>JS Helpers"]
BEH["Behavior.cs<br/>Declarative Behaviors"]
DOMU["DomUpdate.cs<br/>SSE DOM Updates"]
end
subgraph "Components"
CB["ComponentBase.cs"]
BTN["ButtonComponent.cs"]
FORM["FormComponent.cs"]
MODAL["ModalComponent.cs"]
TABLE["TableComponent.cs"]
end
CB --> H
BTN --> H
FORM --> H
MODAL --> H
TABLE --> H
H --> CSS
H --> JSB
BEH --> JSB
JSH --> BEH
DOMU --> H
```

**Diagram sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)

**Section sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

## Core Components
- ComponentBase defines shared properties (Id, Class, Style, Attributes) and a Render() contract that returns an H tree. It provides fluent setters for Id, Class, Style, and Attributes, plus a helper to render attributes as a string.
- Built-in components extend ComponentBase and implement Render() using H to produce HTML. They expose typed configuration methods (e.g., Text, Type, Disabled, Action, Method, Title, Body, Footer, Size).
- Event wiring uses either:
  - Inline handler strings attached via H.OnClick/H.Attr or component-specific OnClick/OnSubmit methods
  - Behavior objects that compile to JS statements with optional validation and success/error callbacks
- Composition is achieved by nesting components inside container components (e.g., FormComponent.Add(child)) and composing H trees.

Key responsibilities:
- Rendering: Each component’s Render() builds an H tree representing its markup.
- Styling: Use CssBuilder to create inline styles or full CSS; merge inline styles across components.
- Interactivity: Attach behaviors or raw JS snippets to events.
- Streaming updates: DomUpdate models partial DOM changes for SSE-driven updates.

**Section sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

## Architecture Overview
The rendering pipeline is declarative:
- Controllers or views construct component trees using fluent APIs
- Components render to H trees
- H.Build() serializes to HTML
- CssBuilder produces CSS (inline or stylesheet)
- JsBuilder/Js helpers generate client-side logic
- Optional SSE pushes use DomUpdate to patch the DOM

```mermaid
sequenceDiagram
participant View as "View/Controller"
participant Comp as "ComponentBase.Render()"
participant H as "H.Build()"
participant Client as "Browser"
View->>Comp : Build component tree
Comp-->>View : H tree
View->>H : Build()
H-->>View : HTML string
View-->>Client : Render HTML + CSS + JS
Note over Client : User interacts -> JS executes
Client-->>Server : Events / SSE requests
Server-->>Client : Optional DomUpdate patches
```

**Diagram sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

## Detailed Component Analysis

### ComponentBase and Lifecycle
- Properties: Id, Class, Style (CssBuilder), Attributes (Dictionary)
- Fluent setters: SetId/SetClass/SetStyle/SetAttr (and legacy With* variants)
- RenderAttributes(): Produces id/class/style/custom attributes string
- Contract: abstract H Render(); each concrete component implements this

Lifecycle notes:
- Construction sets defaults
- Configuration via fluent setters
- Rendering via Render() which composes H nodes
- No explicit mount/unmount hooks are present; state is held in instance fields

```mermaid
classDiagram
class ComponentBase {
+string? Id
+string? Class
+CssBuilder? Style
+Dictionary~string,string~ Attributes
+SetId(id) T
+SetClass(className) T
+SetStyle(style) T
+SetAttr(name,value) T
+RenderAttributes() string
<<abstract>> +Render() H
}
```

**Diagram sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)

**Section sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)

### ButtonComponent
- Purpose: Renders a button with text, type, disabled state, and click behavior
- Key methods: Text, Type, Disabled, OnClick(Behavior), OnClickRaw(string)
- Rendering: Builds H.Button(), applies Id/Class/Style/Attributes, sets onclick if provided

```mermaid
classDiagram
class ButtonComponent {
-string _text
-string _type
-bool _disabled
-string? _onclick
+Text(text) ButtonComponent
+Type(type) ButtonComponent
+Disabled(disabled) ButtonComponent
+OnClick(behavior) ButtonComponent
+OnClickRaw(js) ButtonComponent
+Render() H
}
ButtonComponent --|> ComponentBase
```

**Diagram sources**
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)

**Section sources**
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)

### FormComponent
- Purpose: Container for form inputs with action/method and submit behavior
- Key methods: Action, Method, Add(ComponentBase), OnSubmit(Behavior)
- Rendering: Builds H.Form(), attaches action/method/onsubmit, renders child components

```mermaid
classDiagram
class FormComponent {
-ComponentBase[] _children
-string _action
-string _method
-string? _onsubmit
+Action(url) FormComponent
+Method(method) FormComponent
+Add(child) FormComponent
+OnSubmit(behavior) FormComponent
+Render() H
}
FormComponent --|> ComponentBase
```

**Diagram sources**
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)

**Section sources**
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)

### ModalComponent
- Purpose: Bootstrap-style modal dialog with title, body, footer, size, and backdrop behavior
- Key methods: Title, Body, Footer, Size, StaticBackdrop
- Rendering: Composes nested divs with modal classes and data attributes

```mermaid
classDiagram
class ModalComponent {
-string _title
-ComponentBase? _body
-ComponentBase? _footer
-string _size
-bool _staticBackdrop
+Title(title) ModalComponent
+Body(body) ModalComponent
+Footer(footer) ModalComponent
+Size(size) ModalComponent
+StaticBackdrop(flag) ModalComponent
+Render() H
}
ModalComponent --|> ComponentBase
```

**Diagram sources**
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)

**Section sources**
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)

### TableComponent
- Purpose: Declarative table builder supporting headers, rows, and cells
- Typical usage: Configure columns/headers, add rows with cell values, optionally attach actions per row
- Rendering: Uses H.Table/H.Tr/H.Td to compose the table structure

```mermaid
flowchart TD
Start(["Configure Table"]) --> Headers["Define Columns/Headers"]
Headers --> Rows["Add Rows"]
Rows --> Cells["Populate Cells"]
Cells --> Actions{"Row Actions?"}
Actions --> |Yes| Btn["Attach Buttons/Links"]
Actions --> |No| Render
Btn --> Render["Render H.Tree"]
Render --> End(["HTML Output"])
```

**Diagram sources**
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)

### Event Handling and Behaviors
- Behavior compiles a sequence of JS statements with optional validation and success/error branches
- Js helpers provide safe accessors for DOM elements and expressions
- Components accept Behavior or raw JS strings for event handlers

```mermaid
sequenceDiagram
participant Comp as "Component"
participant Beh as "Behavior"
participant JS as "JsBuilder/Js"
participant Browser as "Browser"
Comp->>Beh : Then(action)/Validate(condition)/OnSuccess()/OnError()
Beh->>JS : Build() -> JS string
Comp-->>Browser : onclick="...built code..."
Browser->>Browser : Execute JS on user action
```

**Diagram sources**
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

**Section sources**
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

### HTML Builder (H)
- Provides fluent creation of HTML elements with attributes, children, and text
- Supports void elements, nested structures, and integration with CssBuilder and JsSyntax
- Includes utility methods like When for conditional inclusion

```mermaid
classDiagram
class H {
+Create(tagName, children) H
+Tag : string
+Attr(name,value) H
+Id(id) H
+Class(class) H
+Style(css) H
+OnClick(handler) H
+Text(text) H
+Add(child) H
+Build() string
}
```

**Diagram sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

### CSS Builder (CssBuilder)
- Generates CSS with variables, selectors, media queries, keyframes, and comments
- Supports inline style merging for components

```mermaid
classDiagram
class CssBuilder {
+WithVariable(name,value) CssBuilder
+Selector(selector) CssBuilder
+Property(name,value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+Keyframes(name, configure) CssBuilder
+InlineProperty(name,value) CssBuilder
+MergeInlineFrom(other) CssBuilder
+BuildInline() string
+Build() string
}
```

**Diagram sources**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)

**Section sources**
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)

### JavaScript Builder (JsBuilder)
- Strongly-typed AST for generating client-side JavaScript
- Provides primitives (identifiers, literals, calls, control flow) and utilities for safe escaping and formatting

```mermaid
classDiagram
class JsSyntax {
<<abstract>> +Build() string
}
class JsIdent
class JsString
class JsNumber
class JsBool
class JsNull
class JsCall
class JsIf
class JsSwitch
class JsFuncDecl
class JsArrowFunc
class JsObj
class JsArrayLiteral
class JsFor
class JsWhile
class JsReturn
class JsAssign
class JsIndex
class JsPropAccess
class JsTernary
class JsRegex
class JsNew
class JsBinOp
class JsUnaryOp
class JsParen
class JsBlock
class JsConst
class JsLet
class JsExprStmt
class JsFuncCall
JsSyntax <|-- JsIdent
JsSyntax <|-- JsString
JsSyntax <|-- JsNumber
JsSyntax <|-- JsBool
JsSyntax <|-- JsNull
JsSyntax <|-- JsCall
JsSyntax <|-- JsIf
JsSyntax <|-- JsSwitch
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
JsSyntax <|-- JsObj
JsSyntax <|-- JsArrayLiteral
JsSyntax <|-- JsFor
JsSyntax <|-- JsWhile
JsSyntax <|-- JsReturn
JsSyntax <|-- JsAssign
JsSyntax <|-- JsIndex
JsSyntax <|-- JsPropAccess
JsSyntax <|-- JsTernary
JsSyntax <|-- JsRegex
JsSyntax <|-- JsNew
JsSyntax <|-- JsBinOp
JsSyntax <|-- JsUnaryOp
JsSyntax <|-- JsParen
JsSyntax <|-- JsBlock
JsSyntax <|-- JsConst
JsSyntax <|-- JsLet
JsSyntax <|-- JsExprStmt
JsSyntax <|-- JsFuncCall
```

**Diagram sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

**Section sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

### Real-time DOM Updates (SSE)
- DomUpdate represents server-to-client instructions to append/replace/remove/prepend HTML fragments
- Useful for chat feeds, notifications, and incremental UI updates

```mermaid
classDiagram
class DomUpdate {
+string Target
+string Action
+string Html
+ToJson() string
+Append(target, html) DomUpdate
+Replace(target, html) DomUpdate
+Remove(target) DomUpdate
+Prepend(target, html) DomUpdate
}
```

**Diagram sources**
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

**Section sources**
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

## Dependency Analysis
- Components depend on H for rendering and CssBuilder for styling
- Behavior depends on JsBuilder types to generate JS
- Js helpers bridge between component configuration and DOM operations
- DomUpdate is independent but consumed by the view pipeline for streaming updates

```mermaid
graph LR
ComponentBase --> H
ButtonComponent --> H
FormComponent --> H
ModalComponent --> H
TableComponent --> H
Behavior --> JsBuilder
JsHelpers --> Behavior
DomUpdate --> H
```

**Diagram sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

## Performance Considerations
- Prefer composing small, focused components to minimize re-rendering overhead when using partial updates
- Use CssBuilder.MergeInlineFrom to avoid redundant style duplication
- For large tables, consider pagination or virtualization strategies at the view/controller level
- Avoid excessive inline JS; prefer structured JsBuilder constructs for maintainability and debugging

## Troubleshooting Guide
- Missing ID or class: Ensure SetId/SetClass are called before Render; verify RenderAttributes includes them
- Styles not applied: Confirm CssBuilder has inline styles and HasInlineStyles is true; check Style merging
- Events not firing: Verify OnClick/OnSubmit handlers are set and rendered as attributes; ensure returned false where needed to prevent default navigation
- SSE updates not appearing: Validate DomUpdate.Target matches client selector and Action is supported

**Section sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ModalComponent.cs](file://src/SiliconLife.App/Web/Component/ModalComponent.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)

## Conclusion
The framework offers a cohesive, declarative approach to building web UIs with strong typing for HTML, CSS, and JS generation. ComponentBase standardizes configuration and rendering, while H, CssBuilder, and JsBuilder provide expressive APIs for layout, styling, and interactivity. Built-in components demonstrate composition patterns and event wiring, enabling rapid development of rich interfaces with optional real-time updates via DomUpdate.

## Appendices

### Using Built-in Components

- ButtonComponent
  - Configure text, type, disabled state
  - Attach click behavior via Behavior or raw JS
  - Apply styling and attributes via fluent setters

- FormComponent
  - Set action and method
  - Add child components (inputs, buttons)
  - Wire submit behavior with validation and callbacks

- TableComponent
  - Define headers/columns
  - Add rows and cells
  - Optionally attach row-level actions

- ModalComponent
  - Set title, body, footer
  - Choose size and backdrop behavior
  - Compose any components as modal content

[No sources needed since this section summarizes usage without analyzing specific files]

### Creating Custom Components
- Derive from ComponentBase
- Implement Render() to return an H tree
- Expose fluent configuration methods for your props
- Use CssBuilder for styling and Behavior/Js helpers for interactions
- Compose other components within your Render() to reuse functionality

**Section sources**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)

### Integrating with the View Rendering Pipeline
- Build component trees in controllers/views
- Serialize to HTML via H.Build()
- Inject CSS from CssBuilder and JS from JsBuilder
- Optionally push DomUpdate messages for real-time updates

**Section sources**
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)