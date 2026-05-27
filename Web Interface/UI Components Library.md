# UI Components Library

<cite>
**Referenced Files in This Document**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
- [AComponent.cs](file://src/SiliconLife.App/Web/Component/AComponent.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [DivComponent.cs](file://src/SiliconLife.App/Web/Component/DivComponent.cs)
- [InputComponent.cs](file://src/SiliconLife.App/Web/Component/InputComponent.cs)
- [SelectComponent.cs](file://src/SiliconLife.App/Web/Component/SelectComponent.cs)
- [TextareaComponent.cs](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [FormGroupComponent.cs](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs)
- [HeadingComponent.cs](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs)
- [PComponent.cs](file://src/SiliconLife.App/Web/Component/PComponent.cs)
- [SpanComponent.cs](file://src/SiliconLife.App/Web/Component/SpanComponent.cs)
- [LabelComponent.cs](file://src/SiliconLife.App/Web/Component/LabelComponent.cs)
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
This document describes the UI Components Library used by the web application. The library provides a fluent, chainable API for building HTML UIs in a type-safe manner. It centers around a shared ComponentBase abstraction that standardizes common attributes (ID, class, style, and arbitrary attributes) and rendering behavior. A factory class exposes convenient constructors for all built-in components. The library integrates with the broader MVC model by generating renderable HTML nodes that can be embedded into views and processed by the server-side rendering pipeline.

## Project Structure
The UI components live under the Web/Component folder. The most important files are:
- ComponentBase: Shared base class for all components.
- Component: Factory class that creates component instances.
- Individual components: AComponent, ButtonComponent, FormComponent, DivComponent, InputComponent, SelectComponent, TextareaComponent, TableComponent, FormGroupComponent, HeadingComponent, PComponent, SpanComponent, LabelComponent.

```mermaid
graph TB
subgraph "Web/Component"
CB["ComponentBase.cs"]
CF["Component.cs"]
AC["AComponent.cs"]
BC["ButtonComponent.cs"]
FC["FormComponent.cs"]
DC["DivComponent.cs"]
IC["InputComponent.cs"]
SC["SelectComponent.cs"]
TC["TextareaComponent.cs"]
TAB["TableComponent.cs"]
FGC["FormGroupComponent.cs"]
HC["HeadingComponent.cs"]
PC["PComponent.cs"]
SP["SpanComponent.cs"]
LBL["LabelComponent.cs"]
end
CF --> AC
CF --> BC
CF --> FC
CF --> DC
CF --> IC
CF --> SC
CF --> TC
CF --> TAB
CF --> FGC
CF --> HC
CF --> PC
CF --> SP
CF --> LBL
AC --> CB
BC --> CB
FC --> CB
DC --> CB
IC --> CB
SC --> CB
TC --> CB
TAB --> CB
FGC --> CB
HC --> CB
PC --> CB
SP --> CB
LBL --> CB
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

## Core Components
This section explains the foundational pieces and the component factory.

- ComponentBase
  - Purpose: Provides a uniform foundation for all UI components.
  - Key capabilities:
    - Identity and styling: Id, Class, Style, Attributes.
    - Fluent setters: SetId/SetClass/SetStyle/SetAttr and legacy With* aliases.
    - Rendering contract: Render() returns an H node.
    - Attribute serialization: RenderAttributes() builds the HTML attribute string.
  - Chainability: All setters return the concrete component type to enable fluent chaining.

- Component factory
  - Purpose: Centralized entry point to construct components.
  - Coverage: Buttons, Inputs, Divs, Forms, Spans, Labels, Textareas, Selects, Tables, Cards, Messages, Modals, Tabs, Accordions, Calendars, Trees, Charts, FileUploads, RichText editors, FormGroups, Headings (h1,h3,h4), Paragraphs, Anchors, Details, MarkdownEditor.

- Rendering pattern
  - Each component overrides Render() to produce an H node with appropriate attributes and nested children.
  - ComponentBase.RenderAttributes() ensures consistent attribute emission.

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

## Architecture Overview
The library follows a layered architecture:
- Factory layer: Component.cs
- Base abstraction: ComponentBase.cs
- Concrete components: AComponent.cs, ButtonComponent.cs, FormComponent.cs, DivComponent.cs, InputComponent.cs, SelectComponent.cs, TextareaComponent.cs, TableComponent.cs, FormGroupComponent.cs, HeadingComponent.cs, PComponent.cs, SpanComponent.cs, LabelComponent.cs
- Rendering target: H nodes (HTML nodes) produced via H.* APIs.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+CssBuilder Style
+Dictionary~string,string~ Attributes
+SetId(id) T
+WithId(id) T
+SetClass(className) T
+WithClass(className) T
+SetStyle(style) T
+WithStyle(style) T
+SetAttr(name,value) T
+WithAttribute(name,value) T
+Render() H
#RenderAttributes() string
}
class Component {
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
class AComponent
class ButtonComponent
class FormComponent
class DivComponent
class InputComponent
class SelectComponent
class TextareaComponent
class TableComponent
class FormGroupComponent
class HeadingComponent
class PComponent
class SpanComponent
class LabelComponent
Component --> AComponent
Component --> ButtonComponent
Component --> FormComponent
Component --> DivComponent
Component --> InputComponent
Component --> SelectComponent
Component --> TextareaComponent
Component --> TableComponent
Component --> FormGroupComponent
Component --> HeadingComponent
Component --> PComponent
Component --> SpanComponent
Component --> LabelComponent
AComponent --|> ComponentBase
ButtonComponent --|> ComponentBase
FormComponent --|> ComponentBase
DivComponent --|> ComponentBase
InputComponent --|> ComponentBase
SelectComponent --|> ComponentBase
TextareaComponent --|> ComponentBase
TableComponent --|> ComponentBase
FormGroupComponent --|> ComponentBase
HeadingComponent --|> ComponentBase
PComponent --|> ComponentBase
SpanComponent --|> ComponentBase
LabelComponent --|> ComponentBase
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [SelectComponent.cs:21-846](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L846)
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [HeadingComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L99)
- [PComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L100)
- [SpanComponent.cs:19-118](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L118)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)

## Detailed Component Analysis

### ComponentBase
- Responsibilities:
  - Standardizes identity and styling.
  - Provides fluent setters for ID, class, style, and custom attributes.
  - Implements attribute serialization for consistent HTML emission.
- Rendering contract:
  - Render() must be implemented by derived classes to produce an H node.
- Fluent API:
  - Set*/With* methods return the concrete component type to support chaining.

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)

### Component factory
- Responsibilities:
  - Offers static methods to instantiate all supported components.
  - Some convenience constructors pre-apply text content (e.g., HeadingComponent h1/h3/h4, PComponent, AComponent).
- Usage pattern:
  - Call Component.Button(), Component.Div(), etc., then chain setters and add children where applicable.

**Section sources**
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)

### AComponent (Anchor)
- Properties:
  - Text: link text.
  - Href: target URL.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits an anchor element with href, id, class, style, and custom attributes.
  - Escapes text content safely.

**Section sources**
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)

### ButtonComponent
- Properties:
  - Text: button text.
  - Type: button type (button/submit/reset).
  - Disabled: boolean state.
  - OnClick: behavior or raw JavaScript.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a button element with type, text, disabled state, and event handlers.
  - Applies id, class, style, and custom attributes.

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)

### FormComponent
- Properties:
  - Action: form action URL.
  - Method: GET/POST.
  - OnSubmit: behavior to run on submit.
  - Children: child components added via Add().
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a form element with method, action, and onsubmit handler.
  - Renders and appends all child components.

**Section sources**
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

### DivComponent
- Properties:
  - Children: child components added via Add/AddRange.
  - InnerHtml: raw HTML string (alternative to children).
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a div element with id, class, style, and custom attributes.
  - Either renders children or inserts inner HTML.

**Section sources**
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)

### InputComponent
- Properties:
  - Type: input type (e.g., text, password).
  - Name, Placeholder, Value.
  - Required, Readonly.
  - OnChange, OnInput: behaviors or raw JavaScript.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits an input element with type, name, placeholder, value, required/readonly flags, and event handlers.
  - Applies id, class, style, and custom attributes.

**Section sources**
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)

### SelectComponent
- Properties:
  - Name, Selected, Multiple, Required.
  - Options: AddOption/AddOptions.
  - Searchable: enables a searchable dropdown with filter and keyboard navigation.
  - Placeholder, NoResultText, Hint.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Standard mode: emits a select with option elements and optional multiple/required attributes.
  - Searchable mode: generates a wrapper with hidden input, visible search input, arrow, and dropdown with options.
  - Includes CSS and JavaScript assets for searchable behavior (global script and inline CSS/JS).

```mermaid
flowchart TD
Start(["Render()"]) --> Mode{"Searchable enabled<br/>and not multiple?"}
Mode --> |Yes| RenderSearchable["RenderSearchable()"]
Mode --> |No| RenderStandard["RenderStandard()"]
RenderSearchable --> BuildWrapper["Build wrapper div<br/>with hidden input"]
BuildWrapper --> Control["Control: search input + arrow"]
BuildWrapper --> Dropdown["Dropdown: options + no-result + hint"]
BuildWrapper --> Assets["Inject CSS + Script"]
RenderStandard --> Select["Emit select element"]
Select --> OptionsLoop["Add options with selected/disabled"]
```

**Diagram sources**
- [SelectComponent.cs:129-272](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L129-L272)

**Section sources**
- [SelectComponent.cs:21-846](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L846)

### TextareaComponent
- Properties:
  - Placeholder, Value, Rows, Required, Readonly.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a textarea element with placeholder, rows, required/readonly flags.
  - Applies id, class, style, and custom attributes.

**Section sources**
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)

### TableComponent
- Properties:
  - Headers: AddHeader.
  - Rows: AddRow/AddRows.
  - Bordered, Striped: style toggles.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a table with optional thead/tbody and styled classes (e.g., table-bordered, table-striped).
  - Escapes header and cell content.

**Section sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)

### FormGroupComponent
- Properties:
  - Children: child components added via Add().
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Wraps children in a div with class "form-group".
  - Applies id, class, style, and custom attributes.

**Section sources**
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)

### HeadingComponent
- Properties:
  - Tag: h1/h2/h3/h4/h5/h6 (set at construction).
  - Text: heading text.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Creates the specified heading tag with id, class, style, and custom attributes.
  - Escapes text content.

**Section sources**
- [HeadingComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L99)

### PComponent
- Properties:
  - Text: paragraph text.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a paragraph element with id, class, style, and custom attributes.
  - Escapes text content.

**Section sources**
- [PComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L100)

### SpanComponent
- Properties:
  - Text: inline text.
  - Children: child components added via Add().
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a span element with id, class, style, and custom attributes.
  - Renders either text or child components.

**Section sources**
- [SpanComponent.cs:19-118](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L118)

### LabelComponent
- Properties:
  - Text: label text.
  - For: associates with a form control by ID.
  - Inherits identity and styling from ComponentBase.
- Rendering:
  - Emits a label element with for attribute and id, class, style, and custom attributes.
  - Escapes text content.

**Section sources**
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)

## Dependency Analysis
- Cohesion:
  - Each component encapsulates its own rendering logic and property setters.
- Coupling:
  - All components depend on ComponentBase for shared attributes and rendering contract.
  - Component factory centralizes instantiation and reduces caller coupling to individual component classes.
- External dependencies:
  - Components rely on H.* APIs for HTML node construction and on CssBuilder/Js builders for styling and scripts (not shown here).
- Composition:
  - Container components (DivComponent, FormComponent, FormGroupComponent) accept and render child components.

```mermaid
graph LR
CB["ComponentBase"] --> AC["AComponent"]
CB --> BC["ButtonComponent"]
CB --> FC["FormComponent"]
CB --> DC["DivComponent"]
CB --> IC["InputComponent"]
CB --> SC["SelectComponent"]
CB --> TC["TextareaComponent"]
CB --> TAB["TableComponent"]
CB --> FGC["FormGroupComponent"]
CB --> HC["HeadingComponent"]
CB --> PC["PComponent"]
CB --> SP["SpanComponent"]
CB --> LBL["LabelComponent"]
CF["Component"] --> AC
CF --> BC
CF --> FC
CF --> DC
CF --> IC
CF --> SC
CF --> TC
CF --> TAB
CF --> FGC
CF --> HC
CF --> PC
CF --> SP
CF --> LBL
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [Component.cs:19-236](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L236)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [DivComponent.cs:19-120](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L120)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [SelectComponent.cs:21-846](file://src/SiliconLife.App/Web/Component/SelectComponent.cs#L21-L846)
- [TextareaComponent.cs:19-104](file://src/SiliconLife.App/Web/Component/TextareaComponent.cs#L19-L104)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [FormGroupComponent.cs:19-96](file://src/SiliconLife.App/Web/Component/FormGroupComponent.cs#L19-L96)
- [HeadingComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L99)
- [PComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L100)
- [SpanComponent.cs:19-118](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L118)
- [LabelComponent.cs:19-102](file://src/SiliconLife.App/Web/Component/LabelComponent.cs#L19-L102)

## Performance Considerations
- Prefer fluent setters over repeated attribute assignments to minimize dictionary churn.
- For SelectComponent in searchable mode, CSS and JavaScript are injected per instance; consider reusing global assets via the provided static helpers to reduce duplication.
- When rendering large tables, avoid excessive escaping by preparing data beforehand.
- Use DivComponent.InnerHtml sparingly; prefer Add() for safer, escaped rendering.

## Troubleshooting Guide
- Attributes not applied:
  - Ensure RenderAttributes() is invoked by the base class and that custom attributes are added via SetAttr/Attr.
- SelectComponent searchable behavior not working:
  - Verify that the global script and CSS are included in the page; use the provided static helpers to inject them.
- Event handlers not firing:
  - Confirm that OnClick/OnChange/OnInput are set with Behavior.Build() or OnClickRaw with valid JavaScript.
- Styling conflicts:
  - Merge styles carefully using SetStyle/Style to avoid overwriting inline styles unintentionally.

## Conclusion
The UI Components Library offers a cohesive, fluent API for building HTML UIs. ComponentBase establishes a consistent foundation, Component factory simplifies instantiation, and individual components encapsulate rendering logic. Together, they integrate cleanly with the MVC model by producing renderable HTML nodes suitable for server-side rendering and client interactivity.