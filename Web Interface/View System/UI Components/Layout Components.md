# Layout Components

<cite>
**Referenced Files in This Document**
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
- [DivComponent.cs](file://src/SiliconLife.App/Web/Component/DivComponent.cs)
- [SpanComponent.cs](file://src/SiliconLife.App/Web/Component/SpanComponent.cs)
- [PComponent.cs](file://src/SiliconLife.App/Web/Component/PComponent.cs)
- [HeadingComponent.cs](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs)
- [CardComponent.cs](file://src/SiliconLife.App/Web/Component/CardComponent.cs)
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
This document explains the layout components used to build page structures and reusable templates: DivComponent, SpanComponent, PComponent, HeadingComponent, and CardComponent. It covers their structural roles, CSS styling integration via CssBuilder, composition patterns for complex layouts, spacing and alignment strategies, and responsive design approaches. Examples illustrate how to combine these components to create modern web layouts with consistent behavior and maintainable code.

## Project Structure
The layout components are part of a server-side component framework that renders HTML through an H builder. Each component inherits from a common base class and exposes fluent APIs for configuration and composition. The factory class provides convenient entry points for creating components.

```mermaid
graph TB
subgraph "Layout Components"
DC["DivComponent"]
SC["SpanComponent"]
PC["PComponent"]
HC["HeadingComponent"]
CC["CardComponent"]
end
CB["ComponentBase"]
CF["Component (Factory)"]
HB["H Builder"]
DC --> CB
SC --> CB
PC --> CB
HC --> CB
CC --> CB
CF --> DC
CF --> SC
CF --> PC
CF --> HC
CF --> CC
DC --> HB
SC --> HB
PC --> HB
HC --> HB
CC --> HB
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [DivComponent.cs:19-121](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L121)
- [SpanComponent.cs:19-119](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L119)
- [PComponent.cs:19-101](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L101)
- [HeadingComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L100)
- [CardComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L19-L113)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Core Components
- DivComponent: A block container for composing child components or raw inner HTML. Supports id, class, inline styles, attributes, and children management.
- SpanComponent: An inline container for text and nested inline elements. Supports id, class, inline styles, attributes, text content, and child components.
- PComponent: A paragraph element with text content. Supports id, class, inline styles, attributes, and text rendering.
- HeadingComponent: A semantic heading element (h1–h6). Supports id, class, inline styles, attributes, and text content.
- CardComponent: A structured card with optional header (title or custom), body, and footer sections. Applies standard card classes and supports id, class, inline styles, and attributes.

All components inherit shared capabilities from ComponentBase: id/class/style/attributes, fluent setters, and attribute rendering helpers.

**Section sources**
- [DivComponent.cs:19-121](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L121)
- [SpanComponent.cs:19-119](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L119)
- [PComponent.cs:19-101](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L101)
- [HeadingComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L100)
- [CardComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L19-L113)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

## Architecture Overview
The layout system follows a simple composition model:
- Base layer: ComponentBase defines shared properties and fluent APIs.
- Component layer: Concrete layout components implement Render() to produce H nodes.
- Factory layer: Component static methods provide concise creation helpers.
- Rendering layer: H builder constructs final HTML trees.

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
}
class DivComponent {
+Add(child) DivComponent
+AddRange(children) DivComponent
+InnerHtml(html) DivComponent
+Render() H
}
class SpanComponent {
+Text(text) SpanComponent
+Add(child) SpanComponent
+Render() H
}
class PComponent {
+Text(text) PComponent
+Render() H
}
class HeadingComponent {
+Text(text) HeadingComponent
+Render() H
}
class CardComponent {
+Title(title) CardComponent
+Header(header) CardComponent
+Body(body) CardComponent
+Footer(footer) CardComponent
+Render() H
}
class Component {
+Div() DivComponent
+Span() SpanComponent
+P(text) PComponent
+H1(text) HeadingComponent
+H3(text) HeadingComponent
+H4(text) HeadingComponent
+Card() CardComponent
}
ComponentBase <|-- DivComponent
ComponentBase <|-- SpanComponent
ComponentBase <|-- PComponent
ComponentBase <|-- HeadingComponent
ComponentBase <|-- CardComponent
Component --> DivComponent
Component --> SpanComponent
Component --> PComponent
Component --> HeadingComponent
Component --> CardComponent
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [DivComponent.cs:19-121](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L121)
- [SpanComponent.cs:19-119](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L119)
- [PComponent.cs:19-101](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L101)
- [HeadingComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L100)
- [CardComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L19-L113)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Detailed Component Analysis

### DivComponent
- Purpose: Block-level container for layout composition.
- Key behaviors:
  - Accepts child components via Add/AddRange or raw HTML via InnerHtml.
  - Applies id, class, inline styles, and arbitrary attributes.
  - Renders as a div element with children or inner HTML.
- Composition tips:
  - Use AddRange for multiple children.
  - Prefer Add over InnerHtml for type safety and reusability.
- Styling:
  - Combine Class and Style for consistent theming.
  - Use CssBuilder to compose inline styles safely.

**Section sources**
- [DivComponent.cs:19-121](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L121)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

### SpanComponent
- Purpose: Inline container for text and nested inline elements.
- Key behaviors:
  - Text content via constructor or Text method.
  - Child components supported for rich inline compositions.
  - Applies id, class, inline styles, and attributes.
- Composition tips:
  - Nest other inline components inside Span for complex inline layouts.
  - Escape text automatically when rendered.

**Section sources**
- [SpanComponent.cs:19-119](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L119)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

### PComponent
- Purpose: Paragraph element for textual content.
- Key behaviors:
  - Text content via constructor or Text method.
  - Applies id, class, inline styles, and attributes.
  - Wraps text in a span internally for consistent rendering.
- Composition tips:
  - Use P for blocks of prose; nest spans for emphasis within paragraphs.

**Section sources**
- [PComponent.cs:19-101](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L101)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

### HeadingComponent
- Purpose: Semantic headings h1–h6.
- Key behaviors:
  - Tag determined at construction time.
  - Text content via Text method.
  - Applies id, class, inline styles, and attributes.
  - Wraps text in a span internally for consistent rendering.
- Composition tips:
  - Use appropriate heading levels for accessibility and SEO.
  - Combine with Div for sectioned layouts.

**Section sources**
- [HeadingComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L100)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

### CardComponent
- Purpose: Structured card with header/body/footer regions.
- Key behaviors:
  - Optional Title and Header; if both provided, title appears alongside custom header.
  - Body and Footer are optional sections.
  - Applies standard card classes and supports id, class, inline styles, and attributes.
- Composition tips:
  - Use Header for actions or metadata, Body for main content, Footer for secondary actions.
  - Compose cards using Div and other layout components for flexible internal structure.

**Section sources**
- [CardComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L19-L113)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)

### Rendering Flow Example (Card)
```mermaid
sequenceDiagram
participant App as "Caller"
participant Cmp as "CardComponent"
participant H as "H Builder"
App->>Cmp : Build with Title/Header/Body/Footer
Cmp->>H : Create root div with card classes
alt Has Title or Header
Cmp->>H : Create header div
Cmp->>H : Add title h3 if present
Cmp->>H : Add custom header if present
end
opt Has Body
Cmp->>H : Create body div
Cmp->>H : Render body component
end
opt Has Footer
Cmp->>H : Create footer div
Cmp->>H : Render footer component
end
Cmp-->>App : Return H node tree
```

**Diagram sources**
- [CardComponent.cs:62-111](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L62-L111)

## Dependency Analysis
- Inheritance: All layout components extend ComponentBase, sharing id/class/style/attributes and fluent setters.
- Composition: Components render by producing H nodes; Div and Card orchestrate child rendering.
- Factory: Component static methods centralize instantiation for Div, Span, P, Heading variants, and Card.

```mermaid
graph LR
CB["ComponentBase"] --> DC["DivComponent"]
CB --> SC["SpanComponent"]
CB --> PC["PComponent"]
CB --> HC["HeadingComponent"]
CB --> CC["CardComponent"]
CF["Component (Factory)"] --> DC
CF --> SC
CF --> PC
CF --> HC
CF --> CC
DC --> HB["H Builder"]
SC --> HB
PC --> HB
HC --> HB
CC --> HB
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [DivComponent.cs:19-121](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L19-L121)
- [SpanComponent.cs:19-119](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L19-L119)
- [PComponent.cs:19-101](file://src/SiliconLife.App/Web/Component/PComponent.cs#L19-L101)
- [HeadingComponent.cs:19-100](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L19-L100)
- [CardComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L19-L113)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Performance Considerations
- Prefer Add/AddRange over InnerHtml for predictable rendering and easier reuse.
- Minimize deep nesting to reduce render overhead.
- Reuse CssBuilder instances where possible to avoid repeated style merges.
- Keep Card sections minimal; move heavy UI into separate components and include via Body.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing styles: Ensure CssBuilder is set and has inline styles before rendering; otherwise, rely on CSS classes.
- Duplicate IDs: Avoid setting duplicate ids across the page; use unique identifiers per component instance.
- Empty content: For Span and P, ensure either text or children are provided to avoid empty elements.
- Card sections: If no header/body/footer is set, those sections will not render; verify expected sections are configured.

**Section sources**
- [ComponentBase.cs:117-136](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L117-L136)
- [DivComponent.cs:88-119](file://src/SiliconLife.App/Web/Component/DivComponent.cs#L88-L119)
- [SpanComponent.cs:86-117](file://src/SiliconLife.App/Web/Component/SpanComponent.cs#L86-L117)
- [PComponent.cs:75-99](file://src/SiliconLife.App/Web/Component/PComponent.cs#L75-L99)
- [HeadingComponent.cs:74-98](file://src/SiliconLife.App/Web/Component/HeadingComponent.cs#L74-L98)
- [CardComponent.cs:62-111](file://src/SiliconLife.App/Web/Component/CardComponent.cs#L62-L111)

## Conclusion
These layout components provide a cohesive, composable foundation for building structured pages and reusable templates. By leveraging shared base functionality, fluent APIs, and the H builder, you can create consistent, accessible, and maintainable layouts. Combine Div for structure, Span and P for text, Heading for semantics, and Card for grouped content to implement modern web designs efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Building Page Structures
- Use Div as the primary layout container.
- Place Heading and P for content sections.
- Wrap related groups in Card for visual separation.
- Apply consistent classes and styles via SetClass/SetStyle for theming.

### Creating Reusable Layout Templates
- Encapsulate common structures in higher-level components composed from Div, Span, P, Heading, and Card.
- Expose parameters for dynamic content while keeping internal structure stable.
- Use Component factory methods for concise instantiation.

### Implementing Responsive Behavior
- Apply CSS classes for breakpoints and grid/flex utilities.
- Use CssBuilder sparingly for responsive inline adjustments when necessary.
- Test across viewports to ensure readability and usability.

[No sources needed since this section provides general guidance]