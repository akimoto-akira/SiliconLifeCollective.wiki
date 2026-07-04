# Input Components

<cite>
**Referenced Files in This Document**
- [InputComponent.cs](file://src/SiliconLife.App/Web/Component/InputComponent.cs)
- [TextareaComponent.cs](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs)
- [SelectComponent.cs](file://src/SiliconLife.App/Web/Component/SelectComponent.cs)
- [FileUploadComponent.cs](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [LabelComponent.cs](file://src/SiliconLife.App/Web/Component/LabelComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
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
This document provides comprehensive documentation for the input components: InputComponent, TextareaComponent, SelectComponent, and FileUploadComponent. It covers their properties, events, validation capabilities, styling options, data binding patterns, user interaction handling, accessibility features, form integration examples, real-time validation approaches, file upload handling, custom behaviors, cross-browser compatibility, mobile responsiveness, and security considerations for file uploads.

## Project Structure
The input components are part of a server-side HTML component system that renders native HTML elements with optional client-side enhancements. The base class provides common attributes (id, class, style, custom attributes), while each component specializes rendering behavior.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+CssBuilder Style
+Dictionary~string,string~ Attributes
+Render() H
}
class InputComponent {
-string _type
-string _name
-string _placeholder
-string _value
-bool _required
-bool _readonly
-string? _onchange
-string? _oninput
+Type(string)
+Name(string)
+Placeholder(string)
+Value(string)
+Required(bool)
+Readonly(bool)
+OnChange(Behavior)
+OnInput(Behavior)
+Render() H
}
class TextareaComponent {
-string _placeholder
-string _value
-int _rows
-bool _required
-bool _readonly
+Rows(int)
+Placeholder(string)
+Value(string)
+Required(bool)
+Readonly(bool)
+Render() H
}
class SelectComponent {
-List~(string,string,bool) _options
-string _name
-string? _selectedValue
-bool _multiple
-bool _required
-bool _searchable
-string _placeholder
-string _noResultText
-string _hint
+AddOption(string,string,bool)
+AddOptions(IEnumerable~(string,string)~)
+Selected(string)
+Multiple(bool)
+Required(bool)
+Searchable(bool)
+Placeholder(string)
+NoResultText(string)
+Hint(string)
+Render() H
+GetSearchableCss() CssBuilder
+GetSearchableGlobalScript() H
}
class FileUploadComponent {
-string _accept
-bool _multiple
-bool _required
-string _label
+Accept(string)
+Multiple(bool)
+Required(bool)
+Label(string)
+Render() H
}
class FormComponent {
-string _action
-string _method
-string? _onsubmit
+Action(string)
+Method(string)
+Add(ComponentBase)
+OnSubmit(Behavior)
+Render() H
}
class LabelComponent {
-string _text
-string? _for
+Text(string)
+For(string)
+Render() H
}
ComponentBase <|-- InputComponent
ComponentBase <|-- TextareaComponent
ComponentBase <|-- SelectComponent
ComponentBase <|-- FileUploadComponent
ComponentBase <|-- FormComponent
ComponentBase <|-- LabelComponent
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [InputComponent.cs:19-181](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L181)
- [TextareaComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L105)
- [SelectComponent.cs:21-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L847)
- [FileUploadComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L19-L104)
- [FormComponent.cs:19-133](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L133)
- [LabelComponent.cs:19-103](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L103)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Core Components
- InputComponent: Renders an HTML input element with configurable type, name, placeholder, value, required, readonly, change/input events, and standard styling/attributes.
- TextareaComponent: Renders a multi-line textarea with placeholder, value, rows, required, readonly, and standard styling/attributes.
- SelectComponent: Renders either a native select or a searchable dropdown wrapper with options, selection state, multiple selection, required, placeholder, no-result text, hint, and integrated CSS/JS for search mode.
- FileUploadComponent: Renders a file input wrapped in a container with accept filters, multiple selection, required, label, and standard styling/attributes.

Key shared capabilities from ComponentBase:
- id, class, inline styles via CssBuilder, and arbitrary attributes.
- Chainable setters for fluent configuration.

**Section sources**
- [InputComponent.cs:19-181](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L181)
- [TextareaComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L105)
- [SelectComponent.cs:21-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L847)
- [FileUploadComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L19-L104)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

## Architecture Overview
The components follow a consistent pattern:
- Server-side configuration via fluent APIs.
- Rendering to native HTML elements using an H builder.
- Optional client-side scripts/styles injected by components (e.g., SelectComponent’s searchable mode).
- Integration with forms via FormComponent and labels via LabelComponent.

```mermaid
graph TB
subgraph "Server-Side"
C["ComponentFactory<br/>Component.cs"] --> I["InputComponent.cs"]
C --> T["TextareaComponent.cs"]
C --> S["SelectComponent.cs"]
C --> F["FileUploadComponent.cs"]
C --> FR["FormComponent.cs"]
C --> L["LabelComponent.cs"]
I --> CB["ComponentBase.cs"]
T --> CB
S --> CB
F --> CB
FR --> CB
L --> CB
end
subgraph "Client-Side"
SCSS["Generated CSS<br/>SelectComponent.GetSearchableCss()"]
SJS["Generated JS<br/>SelectComponent.GetSearchableJs()"]
Browser["Browser DOM"]
end
S --> SCSS
S --> SJS
SCSS --> Browser
SJS --> Browser
```

**Diagram sources**
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [InputComponent.cs:19-181](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L181)
- [TextareaComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L105)
- [SelectComponent.cs:21-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L847)
- [FileUploadComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L19-L104)
- [FormComponent.cs:19-133](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L133)
- [LabelComponent.cs:19-103](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L103)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

## Detailed Component Analysis

### InputComponent
- Properties and methods:
  - Type, Name, Placeholder, Value, Required, Readonly
  - OnChange(Behavior), OnInput(Behavior)
  - Standard styling/attributes via inherited setters
- Events:
  - onchange mapped to OnChange
  - oninput mapped to OnInput
- Validation:
  - Native required attribute when enabled
- Styling:
  - id, class, inline styles, custom attributes
- Data binding:
  - Controlled via Value; event handlers can update server state through Behavior callbacks
- Accessibility:
  - Supports id and can be associated with LabelComponent via for/id pairing
- Cross-browser/mobile:
  - Uses native input types; ensure browser support for specific types
- Security:
  - No direct file handling; sanitize any values used in server logic

```mermaid
sequenceDiagram
participant Dev as "Developer Code"
participant IC as "InputComponent"
participant H as "H Builder"
participant Browser as "Browser"
Dev->>IC : Configure Type/Name/Value/Events
IC->>H : Build input element with attributes
H-->>IC : Rendered HTML node
IC-->>Dev : H object
Dev->>Browser : Render HTML
Browser->>Browser : User triggers input/change
Browser->>Browser : Execute oninput/onchange handlers
```

**Diagram sources**
- [InputComponent.cs:138-179](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L138-L179)

**Section sources**
- [InputComponent.cs:19-181](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L181)

### TextareaComponent
- Properties and methods:
  - Placeholder, Value, Rows, Required, Readonly
  - Standard styling/attributes via inherited setters
- Events:
  - Not directly exposed; use custom attributes if needed
- Validation:
  - Native required attribute when enabled
- Styling:
  - id, class, inline styles, custom attributes
- Data binding:
  - Controlled via Value; content is escaped during render
- Accessibility:
  - Supports id and can be associated with LabelComponent via for/id pairing
- Cross-browser/mobile:
  - Native textarea; responsive sizing via rows and CSS

```mermaid
flowchart TD
Start(["Configure TextareaComponent"]) --> SetProps["Set Placeholder/Value/Rows/Required/Readonly"]
SetProps --> Render["Render textarea with attributes"]
Render --> End(["HTML output"])
```

**Diagram sources**
- [TextareaComponent.cs:72-103](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L72-L103)

**Section sources**
- [TextareaComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L105)

### SelectComponent
- Properties and methods:
  - Options: AddOption(value, text, disabled), AddOptions(collection)
  - Selected(value), Multiple(bool), Required(bool)
  - Searchable(bool), Placeholder(text), NoResultText(text), Hint(text)
  - Standard styling/attributes via inherited setters
- Modes:
  - Standard: native select with options
  - Searchable: custom wrapper with hidden input, search input, dropdown, filtering, keyboard navigation, and change propagation
- Events:
  - Change propagated via hidden input dispatchEvent("change")
  - Optional onchange callback supported in global script path
- Validation:
  - Native required attribute when enabled
- Styling:
  - Integrated CSS via GetSearchableCss(); supports theme variables
- Data binding:
  - Hidden input holds selected value; UI reflects current selection
- Accessibility:
  - Keyboard navigation (ArrowUp/Down, Enter, Escape)
  - Focus management and aria-like semantics via classes and structure
- Cross-browser/mobile:
  - Custom dropdown uses absolute positioning and scroll; test on mobile for touch interactions
- Security:
  - Option values/text are escaped during render

```mermaid
sequenceDiagram
participant Dev as "Developer Code"
participant SC as "SelectComponent"
participant H as "H Builder"
participant Browser as "Browser"
Dev->>SC : Configure Options/Selection/Searchable
alt Searchable Mode
SC->>H : Build wrapper with hidden input, search input, dropdown
H-->>SC : Inject CSS and JS
SC-->>Dev : H object
Dev->>Browser : Render HTML/CSS/JS
Browser->>Browser : User types/filters/selects option
Browser->>Browser : Update hidden input value and dispatch "change"
else Standard Mode
SC->>H : Build native select with options
H-->>SC : Rendered HTML node
SC-->>Dev : H object
Dev->>Browser : Render HTML
Browser->>Browser : User selects option
end
```

**Diagram sources**
- [SelectComponent.cs:129-272](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L129-L272)
- [SelectComponent.cs:549-648](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L549-L648)
- [SelectComponent.cs:650-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L650-L847)

**Section sources**
- [SelectComponent.cs:21-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L847)

### FileUploadComponent
- Properties and methods:
  - Accept(string), Multiple(bool), Required(bool), Label(string)
  - Standard styling/attributes via inherited setters
- Events:
  - Not directly exposed; attach via custom attributes if needed
- Validation:
  - Native required attribute when enabled
- Styling:
  - Container div with class "file-upload", inner input with class "file-upload-input", label span, list container
- Data binding:
  - Uses native file input; server must handle multipart/form-data submission
- Accessibility:
  - Label text provided; associate with input via id if needed
- Cross-browser/mobile:
  - Native file picker; ensure accept filters work across browsers
- Security considerations:
  - Validate file types on server side beyond accept attribute
  - Enforce size limits and scan files for malware
  - Store uploads securely and avoid executing uploaded content

```mermaid
flowchart TD
Start(["Configure FileUploadComponent"]) --> SetProps["Set Accept/Multiple/Required/Label"]
SetProps --> Render["Render container with file input and label"]
Render --> Submit["User submits form with file(s)"]
Submit --> Server["Server receives multipart/form-data"]
Server --> Validate["Validate file type/size/content"]
Validate --> Save["Save securely"]
Save --> End(["Complete"])
```

**Diagram sources**
- [FileUploadComponent.cs:62-102](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L62-L102)

**Section sources**
- [FileUploadComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L19-L104)

### FormComponent and LabelComponent Integration
- FormComponent:
  - Action(url), Method(GET/POST), OnSubmit(Behavior)
  - Adds child components and renders them inside a form element
  - Prevents default submit when OnSubmit is set
- LabelComponent:
  - Text(string), For(id) to associate with input elements by id

```mermaid
sequenceDiagram
participant Dev as "Developer Code"
participant FC as "FormComponent"
participant IC as "InputComponent"
participant LC as "LabelComponent"
participant H as "H Builder"
participant Browser as "Browser"
Dev->>FC : Configure Action/Method/OnSubmit
Dev->>LC : Set Text/For(inputId)
Dev->>IC : Configure Name/Value/Events
FC->>H : Render form with children
H-->>FC : Rendered HTML nodes
FC-->>Dev : H object
Dev->>Browser : Render HTML
Browser->>Browser : User interacts with inputs
Browser->>Browser : Submit triggers OnSubmit handler
```

**Diagram sources**
- [FormComponent.cs:99-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L99-L131)
- [LabelComponent.cs:78-101](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L78-L101)

**Section sources**
- [FormComponent.cs:19-133](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L133)
- [LabelComponent.cs:19-103](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L103)

## Dependency Analysis
- All input components inherit from ComponentBase, sharing id/class/style/attributes infrastructure.
- SelectComponent depends on generated CSS and JS for searchable mode.
- FormComponent aggregates child components and manages submit behavior.
- LabelComponent associates with inputs via for/id.

```mermaid
graph LR
CB["ComponentBase.cs"] --> IC["InputComponent.cs"]
CB --> TC["TextareaComponent.cs"]
CB --> SC["SelectComponent.cs"]
CB --> FU["FileUploadComponent.cs"]
CB --> FC["FormComponent.cs"]
CB --> LC["LabelComponent.cs"]
SC --> CSS["GetSearchableCss()"]
SC --> JS["GetSearchableJs()"]
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [InputComponent.cs:19-181](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L181)
- [TextareaComponent.cs:19-105](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L105)
- [SelectComponent.cs:21-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L847)
- [FileUploadComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L19-L104)
- [FormComponent.cs:19-133](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L133)
- [LabelComponent.cs:19-103](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L103)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [SelectComponent.cs:549-648](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L549-L648)
- [SelectComponent.cs:650-847](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L650-L847)

## Performance Considerations
- Prefer native elements where possible (Input, Textarea, Select) for performance and accessibility.
- Use SelectComponent’s searchable mode judiciously; large option sets may impact client-side filtering performance.
- Avoid excessive inline styles; prefer CSS classes and theme variables.
- Debounce heavy client-side operations if attaching additional listeners.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- SelectComponent searchable mode not opening:
  - Ensure IDs for wrapper/search/dropdown are unique and not conflicting.
  - Verify CSS is injected and not overridden by page styles.
  - Check console for JavaScript errors related to event listeners.
- File upload not submitting:
  - Confirm form method is POST and enctype is multipart/form-data at the server level.
  - Validate server-side file size/type restrictions align with client accept/multiple settings.
- Real-time validation not triggering:
  - For InputComponent, ensure OnInput handler is configured and Behavior updates server state correctly.
  - For other components without built-in events, add custom attributes and handle on the client side.

**Section sources**
- [SelectComponent.cs:129-272](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L129-L272)
- [InputComponent.cs:138-179](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L138-L179)
- [FormComponent.cs:99-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L99-L131)

## Conclusion
The input components provide a robust, extensible foundation for building forms with native HTML semantics and optional client-side enhancements. They support validation, styling, accessibility, and integration with server-side logic. Follow best practices for security, performance, and cross-platform compatibility to deliver reliable user experiences.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Form integration with Input and Label:
  - Create a FormComponent, add LabelComponent with For pointing to InputComponent’s id, and configure InputComponent with Name/Value/Events.
  - Reference: [FormComponent.cs:99-131](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L99-L131), [LabelComponent.cs:78-101](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L78-L101), [InputComponent.cs:138-179](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L138-L179)

- Real-time validation with InputComponent:
  - Use OnInput to trigger client/server validation and update feedback dynamically.
  - Reference: [InputComponent.cs:132-136](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L132-L136)

- SelectComponent searchable usage:
  - Enable Searchable(true), add options, set Selected value, and customize placeholder/no-result/hint.
  - Reference: [SelectComponent.cs:99-127](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L99-L127), [SelectComponent.cs:188-272](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L188-L272)

- File upload handling:
  - Configure Accept and Multiple, ensure server handles multipart/form-data, validate and secure uploads.
  - Reference: [FileUploadComponent.cs:62-102](file://src/SiliconLife.App/Web/Component/FileUploadComponent.cs#L62-L102)

### Cross-Browser Compatibility and Mobile Responsiveness
- Use native input types for broad compatibility; test specific types on target browsers.
- For SelectComponent’s searchable mode, verify touch interactions and scrolling on mobile devices.
- Leverage CSS variables for theming and responsive design.

[No sources needed since this section provides general guidance]

### Security Considerations for File Uploads
- Always validate file types and sizes server-side.
- Scan uploaded files for malicious content.
- Store uploads outside web roots and avoid executing uploaded content.
- Limit concurrent uploads and enforce quotas.

[No sources needed since this section provides general guidance]