# Form Components

<cite>
**Referenced Files in This Document**
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [FormGroupComponent.cs](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs)
- [LabelComponent.cs](file://src/SiliconLife.App/Web/Component/LabelComponent.cs)
- [MessageComponent.cs](file://src/SiliconLife.App/Web/Component/MessageComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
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
This document provides comprehensive documentation for form-related components: FormComponent, FormGroupComponent, LabelComponent, and MessageComponent. It explains how to build forms with submission handling, group fields effectively, associate labels with inputs for accessibility, and display validation messages. It also covers form state management patterns, error handling, success feedback, and accessibility considerations. Practical examples include building complex forms with validation, implementing dynamic fields, creating reusable layouts, and handling asynchronous submissions.

## Project Structure
The form components are part of the Web UI layer under the SiliconLife.App project. They extend a common base component and use an HTML builder and CSS utilities to render markup. The key files involved are:
- FormComponent.cs: Renders <form> elements with action, method, and onsubmit behavior.
- FormGroupComponent.cs: Wraps related fields in a consistent grouping container.
- LabelComponent.cs: Produces accessible <label> elements with optional association via for attribute.
- MessageComponent.cs: Renders message blocks suitable for status or validation feedback.
- Supporting infrastructure: ComponentBase.cs (common attributes and rendering), H.cs (HTML builder), CssBuilder.cs (inline styles), Behavior.cs (client-side behavior).

```mermaid
graph TB
subgraph "Web Components"
FC["FormComponent"]
FGC["FormGroupComponent"]
LC["LabelComponent"]
MC["MessageComponent"]
end
subgraph "Infrastructure"
CB["ComponentBase"]
HB["H (HTML Builder)"]
CSB["CssBuilder"]
BEH["Behavior"]
end
FC --> CB
FGC --> CB
LC --> CB
MC --> CB
FC --> HB
FGC --> HB
LC --> HB
MC --> HB
FC --> CSB
FGC --> CSB
LC --> CSB
MC --> CSB
FC --> BEH
```

**Diagram sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)

## Core Components
- FormComponent
  - Purpose: Represents a form element with configurable action, HTTP method, and client-side submit handler.
  - Key behaviors:
    - Configures action URL and method (GET/POST).
    - Attaches onsubmit behavior that prevents default navigation when using client-side handlers.
    - Supports standard attributes, id, class, and inline styles.
    - Renders child components inside the form.
  - Typical usage: Enclose input groups and controls; wire OnSubmit to a Behavior for client-side logic.

- FormGroupComponent
  - Purpose: Groups related form controls and labels into a consistent container with a semantic class.
  - Key behaviors:
    - Adds a wrapper div with a “form-group” class by default.
    - Supports id, class, style, and arbitrary attributes.
    - Renders children sequentially.
  - Typical usage: Wrap each label-input pair or logical section of a form.

- LabelComponent
  - Purpose: Renders accessible labels and can be associated with a specific input via the for attribute.
  - Key behaviors:
    - Accepts text content and optional for attribute pointing to an input id.
    - Supports id, class, style, and arbitrary attributes.
    - Escapes text content for safe rendering.
  - Typical usage: Pair with inputs by setting For to the input’s id.

- MessageComponent
  - Purpose: Renders message blocks suitable for notifications, validation errors, or success feedback.
  - Key behaviors:
    - Supports content, sender, time, and avatar.
    - Builds a structured div with meta information and content area.
    - Provides Build() convenience method to produce final HTML string.
  - Typical usage: Display validation results, server responses, or system messages.

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)

## Architecture Overview
The form components follow a composable architecture:
- All components inherit from ComponentBase, sharing common attribute and style handling.
- Rendering is performed via an HTML builder (H) which constructs DOM-like structures and serializes them to HTML.
- Inline styling is managed through CssBuilder, enabling composition and merging of styles.
- Client-side interactions are encapsulated in Behavior objects, allowing declarative wiring of JavaScript behaviors without embedding raw strings.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+Style Style
+Dictionary Attributes
+Render() H
}
class FormComponent {
-ComponentBase[] _children
-string _action
-string _method
-string? _onsubmit
+Action(string)
+Method(string)
+Add(ComponentBase)
+OnSubmit(Behavior)
+Render() H
}
class FormGroupComponent {
-ComponentBase[] _children
+Add(ComponentBase)
+Render() H
}
class LabelComponent {
-string _text
-string? _for
+Text(string)
+For(string)
+Render() H
}
class MessageComponent {
-string _content
-string _sender
-DateTime? _time
-string _avatar
+Content(string)
+Sender(string)
+Time(DateTime)
+Avatar(string)
+Build() string
+Render() H
}
class H {
<<builder>>
}
class CssBuilder {
<<style helper>>
}
class Behavior {
<<client behavior>>
}
FormComponent --|> ComponentBase
FormGroupComponent --|> ComponentBase
LabelComponent --|> ComponentBase
MessageComponent --|> ComponentBase
FormComponent --> H : "renders"
FormGroupComponent --> H : "renders"
LabelComponent --> H : "renders"
MessageComponent --> H : "renders"
FormComponent --> CssBuilder : "uses"
FormGroupComponent --> CssBuilder : "uses"
LabelComponent --> CssBuilder : "uses"
MessageComponent --> CssBuilder : "uses"
FormComponent --> Behavior : "wires onsubmit"
```

**Diagram sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)

## Detailed Component Analysis

### FormComponent
- Responsibilities:
  - Configure form action and HTTP method.
  - Attach client-side submit behavior via OnSubmit.
  - Render children and propagate attributes/styles.
- Submission handling:
  - When OnSubmit is set, the component attaches an onsubmit attribute that invokes the provided Behavior and returns false to prevent default navigation.
  - Use this pattern for client-side validation or AJAX-style submissions.
- State management:
  - Maintains internal lists of children and configuration values.
  - Exposes fluent APIs for chaining configuration calls.
- Accessibility:
  - Supports id/class/style attributes for integration with external ARIA hooks if needed.
- Error handling:
  - Safe rendering of attributes and styles; does not embed raw user content directly.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant FC as "FormComponent"
participant Beh as "Behavior"
participant H as "HTML Builder"
App->>FC : Configure Action/Method/Add Children/OnSubmit
App->>FC : Render()
FC->>H : Create form element
FC->>FC : Apply action/method/id/class/style/attributes
FC->>Beh : Build() to get JS snippet
FC->>FC : Set onsubmit = "behavior; return false;"
FC->>H : Add rendered children
FC-->>App : H object
App->>H : Build() to serialize HTML
```

**Diagram sources**
- [FormComponent.cs:93-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L93-L131)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

### FormGroupComponent
- Responsibilities:
  - Provide a consistent wrapper around related form controls.
  - Apply a default “form-group” class for styling and semantics.
- Grouping strategies:
  - Use one FormGroup per logical field or section.
  - Nest multiple FormGroup instances within a FormComponent to structure complex forms.
- Styling and attributes:
  - Supports id, class, style, and arbitrary attributes.
  - Merges inline styles via CssBuilder.

```mermaid
flowchart TD
Start(["Create FormGroup"]) --> AddChildren["Add Label/Input/Controls"]
AddChildren --> RenderDiv["Render wrapper div<br/>with 'form-group' class"]
RenderDiv --> ApplyAttrs["Apply id/class/style/attributes"]
ApplyAttrs --> RenderChildren["Render child components"]
RenderChildren --> End(["Return H object"])
```

**Diagram sources**
- [FormGroupComponent.cs:69-95](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L69-L95)

**Section sources**
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)

### LabelComponent
- Responsibilities:
  - Render accessible labels with optional association to inputs.
- Association patterns:
  - Use For(id) to link the label to an input by its id.
  - Ensure the target input has a unique id to maintain correct association.
- Text safety:
  - Escapes text content to prevent XSS when rendering.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant LC as "LabelComponent"
participant H as "HTML Builder"
App->>LC : Text("...") / For("inputId")
App->>LC : Render()
LC->>H : Create label element
LC->>LC : Escape text content
LC->>H : Set for/id/class/style/attributes
LC-->>App : H object
```

**Diagram sources**
- [LabelComponent.cs:78-101](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L78-L101)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)

### MessageComponent
- Responsibilities:
  - Render message blocks with optional metadata (sender, time) and avatar.
- Feedback patterns:
  - Use for validation errors, success notices, or general notifications.
  - Can be appended dynamically to a page region to reflect real-time updates.
- Serialization:
  - Provides Build() to obtain a complete HTML string quickly.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant MC as "MessageComponent"
participant H as "HTML Builder"
App->>MC : Content/Sender/Time/Avatar
App->>MC : Render()
MC->>H : Create message div
MC->>H : Build meta div (sender/time)
MC->>H : Append content div
MC-->>App : H object
App->>MC : Build() to get HTML string
```

**Diagram sources**
- [MessageComponent.cs:62-116](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L62-L116)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)

**Section sources**
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)

## Dependency Analysis
- Inheritance:
  - All four components derive from ComponentBase, inheriting shared attribute and style handling.
- Rendering:
  - Components rely on H to construct and serialize HTML.
- Styling:
  - CssBuilder manages inline styles and merging.
- Interactions:
  - FormComponent integrates Behavior to attach client-side logic to onsubmit.

```mermaid
graph LR
CB["ComponentBase"] --> FC["FormComponent"]
CB --> FGC["FormGroupComponent"]
CB --> LC["LabelComponent"]
CB --> MC["MessageComponent"]
FC --> HB["H"]
FGC --> HB
LC --> HB
MC --> HB
FC --> CSB["CssBuilder"]
FGC --> CSB
LC --> CSB
MC --> CSB
FC --> BEH["Behavior"]
```

**Diagram sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)
- [MessageComponent.cs:19-117](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L19-L117)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)

## Performance Considerations
- Minimize re-renders:
  - Reuse components where possible and avoid unnecessary recreation of large trees.
- Efficient style application:
  - Prefer CssBuilder for composing inline styles to reduce redundant attribute writes.
- Avoid heavy client-side logic:
  - Keep Behavior snippets concise; offload complex processing to server endpoints.
- Batch message updates:
  - When appending many MessageComponent instances, consider batching DOM updates at the client level.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Form submission not triggering:
  - Ensure OnSubmit is configured and the Behavior builds valid JavaScript.
  - Verify that the returned false prevents default navigation when using client-side handlers.
- Label not focusing input:
  - Confirm that LabelComponent.For matches the input’s id exactly.
- Styles not applied:
  - Check that CssBuilder.HasInlineStyles is true before applying style attributes.
- Messages not appearing:
  - Ensure MessageComponent.Build() is called and the resulting HTML is inserted into the DOM.

**Section sources**
- [FormComponent.cs:93-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L93-L131)
- [LabelComponent.cs:78-101](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L78-L101)
- [MessageComponent.cs:113-116](file://src/SiliconLife.App/Web/Component/MessageComponent.cs#L113-L116)

## Conclusion
The form components provide a flexible, composable foundation for building accessible and interactive forms. By leveraging FormComponent for submission control, FormGroupComponent for layout grouping, LabelComponent for accessibility, and MessageComponent for feedback, developers can create robust forms with clear state management and effective error handling. Integrating Behavior enables seamless client-side interactions while maintaining clean separation between server-rendered markup and client logic.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Examples and Patterns

- Building a complex form with validation
  - Compose multiple FormGroupComponent instances within a FormComponent.
  - Use LabelComponent.For to associate labels with inputs.
  - Wire OnSubmit with a Behavior to perform client-side validation and show MessageComponent feedback.

- Implementing dynamic form fields
  - Conditionally add FormGroupComponent instances based on runtime data.
  - Update MessageComponent content to reflect changes or warnings.

- Creating reusable form layouts
  - Encapsulate common sections (e.g., personal info, preferences) as reusable component compositions.
  - Standardize classes and styles via FormGroupComponent defaults.

- Handling asynchronous form submissions
  - Use OnSubmit to call a Behavior that performs an async request.
  - Update MessageComponent to indicate loading, success, or error states.

[No sources needed since this section provides conceptual guidance]