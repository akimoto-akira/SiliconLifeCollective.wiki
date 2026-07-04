# Component Base Architecture

<cite>
**Referenced Files in This Document**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
- [AComponent.cs](file://src/SiliconLife.App/Web/Component/AComponent.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [DivComponent.cs](file://src/SiliconLife.App/Web/Component/DivComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [Js.cs](file://src/SiliconLife.App/Web/Component/Js.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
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
This document explains the component base architecture used by the web UI layer. It focuses on the ComponentBase class hierarchy, rendering pipeline, property binding patterns, event handling via Behavior and Js helpers, and DOM manipulation through H and DomUpdate. It also provides guidance for extending components, managing state, performance considerations, memory management, and best practices.

## Project Structure
The component system is implemented under the Web/Component folder with a small set of foundational classes:
- ComponentBase: abstract base providing common attributes and rendering helpers
- Concrete components (e.g., ButtonComponent, DivComponent, FormComponent, AComponent) that implement Render()
- Component factory static class to create components fluently
- Behavior and Js helpers for declarative client-side logic
- DomUpdate for server-driven partial DOM updates
- H helper for building HTML trees

```mermaid
graph TB
subgraph "Web Component Layer"
CB["ComponentBase"]
BC["ButtonComponent"]
DC["DivComponent"]
FC["FormComponent"]
AC["AComponent"]
CF["Component (factory)"]
BH["Behavior"]
JS["Js / JsExpression / JsValidation"]
HU["H (HTML builder)"]
DU["DomUpdate"]
end
BC --> CB
DC --> CB
FC --> CB
AC --> CB
CF --> BC
CF --> DC
CF --> FC
CF --> AC
BC --> HU
DC --> HU
FC --> HU
AC --> HU
BC --> BH
FC --> BH
BH --> JS
DU --> HU
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

## Core Components
- ComponentBase
  - Provides shared properties: Id, Class, Style (CssBuilder), Attributes dictionary
  - Fluent setters: SetId/SetClass/SetStyle/SetAttr (and legacy With* variants)
  - Abstract Render() method returning an H node
  - Protected RenderAttributes() helper to serialize attributes into HTML attribute strings
- Concrete Components
  - Implement Render() to build H nodes, apply base attributes, and render children or content
  - Provide typed fluent APIs for their specific features (e.g., ButtonComponent.Text, Disabled, OnClick)
- Component Factory
  - Static Component class exposes methods to construct concrete components for ergonomic usage
- Behavior and Js Helpers
  - Behavior composes validation, action, success, error steps into a single JavaScript string
  - Js helpers generate type-safe expressions and statements for DOM access and operations
- DOM Update
  - DomUpdate represents server-driven instructions to append/replace/remove/prepend HTML fragments to the client DOM

Key responsibilities:
- Rendering: Each component builds an H tree in Render()
- Attribute binding: Shared attributes are applied consistently via base helpers
- Event wiring: Components accept Behavior or raw JS strings and attach them as event handlers
- Client-side logic: Js helpers produce safe, readable JavaScript code

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Architecture Overview
The rendering pipeline is a simple, deterministic process:
- Build component tree using fluent APIs
- Call Render() on root component
- Traverse subtree; each component returns an H node
- H node accumulates attributes, child nodes, and rendered content
- Final H tree is serialized to HTML and sent to the client

```mermaid
sequenceDiagram
participant App as "Application Code"
participant Comp as "ComponentBase-derived"
participant H as "H (HTML Builder)"
participant Browser as "Browser DOM"
App->>Comp : Configure component (fluent API)
App->>Comp : Render()
Comp->>H : Create element and set attributes
Comp->>H : Add children or inner HTML
H-->>Comp : H node
Comp-->>App : H node
App->>H : Serialize to HTML
H-->>Browser : Inject HTML into DOM
```

**Diagram sources**
- [ComponentBase.cs:112-136](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L112-L136)
- [DivComponent.cs:88-119](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L88-L119)
- [ButtonComponent.cs:107-134](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L107-L134)
- [FormComponent.cs:99-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L99-L131)
- [AComponent.cs:85-112](file://src/SiliconLife.App/Web/Component/AComponent.cs#L85-L112)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

## Detailed Component Analysis

### ComponentBase Class
- Purpose: Common foundation for all components
- Properties:
  - Id: unique identifier for the element
  - Class: CSS class names
  - Style: CssBuilder instance for inline styles
  - Attributes: custom key-value pairs
- Fluent API:
  - SetId/SetClass/SetStyle/SetAttr (with legacy With* aliases)
- Rendering:
  - Abstract Render() must be implemented by derived types
  - RenderAttributes() serializes Id, Class, Style, and Attributes into HTML attribute strings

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
+Render() H
#RenderAttributes() string
}
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

### ButtonComponent
- Adds button-specific configuration: text, type, disabled state, click behavior
- Renders <button> with attributes and optional onclick handler
- Supports both Behavior-based and raw JS click handlers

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
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)

### DivComponent
- Container component that holds child components or raw inner HTML
- Renders <div> and applies base attributes
- Iterates over child components and renders each into the H tree

```mermaid
classDiagram
class DivComponent {
-ComponentBase[] _children
-string _innerHTML
+Add(child) DivComponent
+AddRange(children) DivComponent
+InnerHtml(html) DivComponent
+Render() H
}
DivComponent --|> ComponentBase
```

**Diagram sources**
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)

### FormComponent
- Represents a form with action, method, and submit behavior
- Attaches onsubmit handler that prevents default submission when provided
- Renders <form> with attributes and child components

```mermaid
classDiagram
class FormComponent {
-ComponentBase[] _children
-string _action
-string _method
-string? _onsubmit
+Action(url) FormComponent
+Method(method) FormComponent
+OnSubmit(behavior) FormComponent
+Add(child) FormComponent
+Render() H
}
FormComponent --|> ComponentBase
```

**Diagram sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

### AComponent
- Anchor link component with text and href
- Applies base attributes and escapes text content safely

```mermaid
classDiagram
class AComponent {
-string _text
-string _href
+Text(text) AComponent
+Href(href) AComponent
+Render() H
}
AComponent --|> ComponentBase
```

**Diagram sources**
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)

### Behavior System and Event Handling
- Behavior composes:
  - Validation condition
  - Action to execute if valid
  - Success callback
  - Error callback
  - Additional steps
- Components like ButtonComponent and FormComponent accept Behavior and convert it to a JavaScript string for event handlers
- Js helpers provide type-safe construction of expressions and statements

```mermaid
flowchart TD
Start(["Build Behavior"]) --> Validate{"Has validation?"}
Validate --> |Yes| IfBranch["If validation passes"]
IfBranch --> Action["Execute action"]
Action --> Success["Execute onSuccess"]
Validate --> |No| Direct["Execute action directly"]
Direct --> Success
Success --> Steps["Append custom steps"]
Steps --> End(["Build JS string"])
```

**Diagram sources**
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [ButtonComponent.cs:92-105](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L92-L105)
- [FormComponent.cs:93-97](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L93-L97)

**Section sources**
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [ButtonComponent.cs:92-105](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L92-L105)
- [FormComponent.cs:93-97](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L93-L97)

### DOM Manipulation Approaches
- Server-side rendering:
  - Components build H trees and return them from Render()
  - H nodes accumulate attributes and children, then serialize to HTML
- Client-side updates:
  - DomUpdate instructs the browser to append/replace/remove/prepend HTML fragments to target selectors
  - Useful for real-time updates via SSE or similar mechanisms

```mermaid
sequenceDiagram
participant Server as "Server"
participant DU as "DomUpdate"
participant Client as "Client"
participant DOM as "DOM"
Server->>DU : Create update instruction
DU-->>Server : JSON payload
Server->>Client : Send DomUpdate JSON
Client->>DOM : Apply action (append/replace/remove/prepend)
```

**Diagram sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

**Section sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

### Relationship Between Component, AComponent, and ComponentBase
- ComponentBase defines the contract and shared functionality
- AComponent extends ComponentBase to implement anchor link rendering
- Component factory provides convenient creation of various components including AComponent

```mermaid
classDiagram
class Component {
+AComponent A(text)
}
class ComponentBase
class AComponent {
+Render() H
}
Component --> AComponent : "creates"
AComponent --|> ComponentBase
```

**Diagram sources**
- [Component.cs:216-219](file://src/SiliconLife.App/Web/Component/Component.cs#L216-L219)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

**Section sources**
- [Component.cs:216-219](file://src/SiliconLife.App/Web/Component/Component.cs#L216-L219)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

## Dependency Analysis
- ComponentBase depends on:
  - CssBuilder (for inline styles)
  - H (for building HTML nodes)
- Concrete components depend on:
  - ComponentBase for shared attributes and rendering helpers
  - H for element creation and attribute setting
  - Behavior and Js for event wiring
- DomUpdate is independent and used by higher-level services to push updates

```mermaid
graph LR
CB["ComponentBase"] --> H["H"]
BC["ButtonComponent"] --> CB
DC["DivComponent"] --> CB
FC["FormComponent"] --> CB
AC["AComponent"] --> CB
BC --> BH["Behavior"]
FC --> BH
BH --> JS["Js"]
DU["DomUpdate"] --> H
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)
- [Js.cs:19-186](file://src/SiliconLife.App/Web/Component/Js.cs#L19-L186)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

## Performance Considerations
- Prefer adding child components via Add/AddRange instead of InnerHtml to maintain a consistent render tree and avoid unnecessary reflows
- Reuse CssBuilder instances where possible to minimize style recomputation
- Avoid excessive nested components; flatten structures when feasible to reduce serialization overhead
- Use DomUpdate for targeted updates rather than full page re-renders to minimize network and DOM work
- Keep Behavior scripts concise; prefer server-side processing for heavy logic and only send minimal client actions

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing attributes in rendered output
  - Ensure base attributes are applied before adding children; verify RenderAttributes() usage in derived components
- Event handlers not firing
  - Confirm Behavior.Build() produces valid JavaScript and that components attach it to the correct event attribute
- DOM updates not applied
  - Verify DomUpdate.Target selector matches existing elements and Action is supported
- Memory leaks
  - Avoid retaining references to large DOM fragments or long-lived closures in Behavior scripts
  - Dispose of resources in application lifecycle hooks outside the component scope

**Section sources**
- [Behavior.cs:84-125](file://src/SiliconLife.App/Web/Component/Behavior.cs#L84-L125)
- [DomUpdate.cs:44-91](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L44-L91)

## Conclusion
The component base architecture centers around a simple, extensible ComponentBase with a clear Render() contract, consistent attribute binding, and a straightforward rendering pipeline. Behavior and Js helpers enable expressive client-side interactions without sacrificing readability. DomUpdate supports efficient partial updates. Following the recommended patterns ensures maintainable, performant UI components.