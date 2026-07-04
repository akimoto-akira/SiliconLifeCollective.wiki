# Data Display Components

<cite>
**Referenced Files in This Document**
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [ChartComponent.cs](file://src/SiliconLife.App/Web/Component/ChartComponent.cs)
- [TreeComponent.cs](file://src/SiliconLife.App/Web/Component/TreeComponent.cs)
- [DetailsComponent.cs](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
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
This document provides comprehensive documentation for data display components: TableComponent, ChartComponent, TreeComponent, and DetailsComponent. It explains their data binding patterns, rendering behavior, styling capabilities, and integration points with the underlying HTML builder and CSS utilities. It also includes guidance on extending these components to support sorting, filtering, pagination, interactive CRUD operations, hierarchical navigation, expandable details, and external data sources.

## Project Structure
The data display components are implemented as server-side UI components that build an HTML tree using a lightweight DSL. Each component inherits from a common base class and uses a shared HTML builder and CSS builder to render output.

```mermaid
graph TB
subgraph "Components"
TC["TableComponent"]
CC["ChartComponent"]
TRC["TreeComponent"]
DC["DetailsComponent"]
end
subgraph "Shared"
CB["ComponentBase"]
H["H (HTML Builder)"]
CSS["CssBuilder"]
CF["Component Factory"]
end
TC --> CB
CC --> CB
TRC --> CB
DC --> CB
TC --> H
CC --> H
TRC --> H
DC --> H
CB --> CSS
CF --> TC
CF --> CC
CF --> TRC
CF --> DC
```

**Diagram sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [ChartComponent.cs:19-84](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L84)
- [TreeComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L19-L99)
- [DetailsComponent.cs:21-129](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L21-L129)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

**Section sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [ChartComponent.cs:19-84](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L84)
- [TreeComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L19-L99)
- [DetailsComponent.cs:21-129](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L21-L129)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Core Components
- TableComponent: Renders tabular data with headers and rows. Supports border and striped styles via CSS classes.
- ChartComponent: Placeholder for chart library integration; renders configuration attributes and a canvas container.
- TreeComponent: Renders hierarchical data with collapsible nodes and toggle indicators.
- DetailsComponent: Wraps native details/summary semantics; supports open state, summary content, and expandable children.

All components inherit from ComponentBase, which provides Id, Class, Style, Attributes, and chainable setters. They use H to construct the DOM tree and CssBuilder for inline styles.

**Section sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [ChartComponent.cs:19-84](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L84)
- [TreeComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L19-L99)
- [DetailsComponent.cs:21-129](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L21-L129)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)

## Architecture Overview
The components follow a consistent pattern:
- Configuration via fluent APIs
- Rendering by building an H tree
- Styling via CssBuilder and CSS classes
- Attribute propagation to the root element

```mermaid
classDiagram
class ComponentBase {
+string? Id
+string? Class
+CssBuilder? Style
+Dictionary~string,string~ Attributes
+Render() H
}
class TableComponent {
+AddHeader(params string[])
+AddRow(params string[])
+AddRows(IEnumerable~string[]~)
+Bordered(bool)
+Striped(bool)
+Render() H
}
class ChartComponent {
+Type(string)
+AddData(string,double)
+Title(string)
+Render() H
}
class TreeComponent {
+AddNode(string,TreeNode[],bool)
+Render() H
}
class TreeNode {
+string Label
+TreeNode[] Children
+bool Expanded
}
class DetailsComponent {
+Open(bool)
+AddSummary(ComponentBase)
+Add(ComponentBase)
+Render() H
}
class H {
+Attr(name,value)
+Id(id)
+Class(className)
+Style(CssBuilder)
+Build() string
}
class CssBuilder {
+InlineProperty(name,value)
+BuildInline() string
+HasInlineStyles bool
}
TableComponent --|> ComponentBase
ChartComponent --|> ComponentBase
TreeComponent --|> ComponentBase
DetailsComponent --|> ComponentBase
TableComponent --> H : "renders"
ChartComponent --> H : "renders"
TreeComponent --> H : "renders"
DetailsComponent --> H : "renders"
ComponentBase --> CssBuilder : "uses"
```

**Diagram sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [ChartComponent.cs:19-84](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L84)
- [TreeComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L19-L99)
- [DetailsComponent.cs:21-129](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L21-L129)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)

## Detailed Component Analysis

### TableComponent
Purpose: Render tabular data with headers and rows, supporting basic visual styles.

Key behaviors:
- Adds headers and rows via fluent methods
- Applies table-bordered and table-striped classes when enabled
- Escapes cell text for safe rendering
- Propagates Id, Class, Style, and Attributes to the root table element

Data binding pattern:
- Use AddHeader and AddRow/AddRows to bind data
- For complex cells, pre-render them into strings before adding rows

Sorting and filtering:
- Not built-in; can be implemented by transforming data before calling AddRow/AddRows or by attaching client-side handlers via Attributes

Pagination strategies:
- Not built-in; implement by slicing datasets and rendering only the current page’s rows

Performance considerations:
- Avoid constructing extremely large row sets on the server; prefer server-side paging or virtualization on the client

Example usage paths:
- [TableComponent.cs:29-54](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L29-L54)
- [TableComponent.cs:74-128](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L74-L128)

**Section sources**
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [H.cs:89-94](file://src/SiliconLife.App/Web/H.cs#L89-L94)

### ChartComponent
Purpose: Provide a placeholder for chart library integration by emitting configuration attributes and a canvas container.

Key behaviors:
- Type selection (bar/line/pie)
- Data points added as label-value pairs
- Title rendering
- Emits data-chart-type and data-chart-data attributes for client-side consumption

Chart configuration options:
- Set type via Type
- Add multiple data points via AddData
- Set title via Title

Integration with external libraries:
- Client code can read data-chart-type and data-chart-data attributes to initialize a charting library

Example usage paths:
- [ChartComponent.cs:28-50](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L28-L50)
- [ChartComponent.cs:52-83](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L52-L83)

**Section sources**
- [ChartComponent.cs:19-84](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L19-L84)
- [H.cs:76-77](file://src/SiliconLife.App/Web/H.cs#L76-L77)

### TreeComponent
Purpose: Render hierarchical data with collapsible nodes and toggle indicators.

Key behaviors:
- AddNode supports nested children and initial expanded state
- Renders a toggle indicator based on node expansion
- Applies collapsed class when children are not expanded

Tree navigation patterns:
- Controlled by TreeNode.Expanded flag
- Can be extended to handle click-to-toggle logic on the client side

Complex data structures:
- Map domain models to TreeNode trees before rendering

Example usage paths:
- [TreeComponent.cs:26-30](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L26-L30)
- [TreeComponent.cs:60-87](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L60-L87)
- [TreeComponent.cs:93-98](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L93-L98)

**Section sources**
- [TreeComponent.cs:19-99](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L19-L99)
- [H.cs:98-99](file://src/SiliconLife.App/Web/H.cs#L98-L99)

### DetailsComponent
Purpose: Wrap native details/summary semantics with a convenient API for summary and expandable content.

Key behaviors:
- Open state controlled via Open
- Summary content rendered inside <summary>
- Additional children rendered inside <details> but outside <summary>, visible when expanded
- Overrides Id, Class, Style, Attr to return DetailsComponent for chaining

Expandable details implementation:
- Use AddSummary for always-visible header content
- Use Add for content shown only when expanded

Example usage paths:
- [DetailsComponent.cs:66-91](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L66-L91)
- [DetailsComponent.cs:93-127](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L93-L127)

**Section sources**
- [DetailsComponent.cs:21-129](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L21-L129)
- [H.cs:104-105](file://src/SiliconLife.App/Web/H.cs#L104-L105)

## Dependency Analysis
The components depend on shared infrastructure:
- ComponentBase provides common properties and attribute rendering helpers
- H constructs the DOM tree and serializes it to HTML
- CssBuilder manages inline styles and variables
- Component factory exposes static entry points for creating components

```mermaid
graph LR
CF["Component Factory"] --> TC["TableComponent"]
CF --> CC["ChartComponent"]
CF --> TRC["TreeComponent"]
CF --> DC["DetailsComponent"]
TC --> CB["ComponentBase"]
CC --> CB
TRC --> CB
DC --> CB
CB --> CSS["CssBuilder"]
TC --> H["H"]
CC --> H
TRC --> H
DC --> H
```

**Diagram sources**
- [Component.cs:86-155](file://src/SiliconLife.App/Web/Component/Component.cs#L86-L155)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)

**Section sources**
- [Component.cs:86-155](file://src/SiliconLife.App/Web/Component/Component.cs#L86-L155)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)

## Performance Considerations
- Server-side pagination: Slice datasets before calling AddRow/AddRows to limit DOM size.
- Virtualization: Offload heavy rendering to the client by providing data attributes (e.g., data-chart-data) and letting the browser render large lists efficiently.
- Minimize object allocations: Reuse collections where possible and avoid unnecessary string concatenations.
- Escape early: Ensure all user-provided strings are escaped before insertion to prevent re-processing overhead.
- Lazy loading: For trees, consider lazy-loading child nodes on demand rather than building entire hierarchies upfront.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty tables: Verify headers and rows are added before rendering. Check that AddHeader and AddRow/AddRows are called with correct counts.
- Missing styles: Ensure table-bordered/table-striped classes are applied when Bordered/Striped are set. Confirm CSS is available.
- Chart not rendering: Inspect data-chart-type and data-chart-data attributes on the rendered element. Validate JSON serialization of data points.
- Tree not expanding: Confirm TreeNode.Expanded flags are set appropriately and client-side toggles update state if needed.
- Details not opening: Ensure Open(true) is used when default open state is required. Verify summary and children are added correctly.

**Section sources**
- [TableComponent.cs:74-128](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L74-L128)
- [ChartComponent.cs:52-83](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L52-L83)
- [TreeComponent.cs:60-87](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L60-L87)
- [DetailsComponent.cs:93-127](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L93-L127)

## Conclusion
These data display components provide a consistent, extensible foundation for rendering tables, charts, trees, and expandable details. By leveraging the shared base class, HTML builder, and CSS utilities, they offer predictable rendering and styling while remaining easy to extend for advanced features such as sorting, filtering, pagination, and interactivity.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Data Binding Patterns
- Tables: Bind via AddHeader and AddRow/AddRows; transform complex objects into strings or pre-rendered fragments.
- Charts: Bind via AddData and Type; serialize structured data into data attributes for client consumption.
- Trees: Build TreeNode hierarchies and pass to AddNode; control initial expansion with Expanded.
- Details: Use AddSummary for headers and Add for expandable content; control open state with Open.

**Section sources**
- [TableComponent.cs:29-54](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L29-L54)
- [ChartComponent.cs:28-50](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L28-L50)
- [TreeComponent.cs:26-30](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L26-L30)
- [DetailsComponent.cs:66-91](file://src/SiliconLife.App/Web/Component/DetailsComponent.cs#L66-L91)

### Sorting and Filtering Strategies
- Pre-filter/sort data on the server before rendering rows.
- Attach client-side event handlers via Attributes to enable interactive sorting/filtering.
- Combine with pagination to reduce payload sizes.

**Section sources**
- [TableComponent.cs:74-128](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L74-L128)
- [H.cs:127-151](file://src/SiliconLife.App/Web/H.cs#L127-L151)

### Pagination Strategies
- Implement server-side paging by slicing datasets and rendering only the current page.
- Use Attributes to pass metadata (e.g., total count, page size) to the client for UI controls.

**Section sources**
- [TableComponent.cs:74-128](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L74-L128)
- [H.cs:127-151](file://src/SiliconLife.App/Web/H.cs#L127-L151)

### Interactive Tables with CRUD Operations
- Add action buttons or links per row using pre-rendered HTML or additional columns.
- Wire up client-side handlers via Attributes to perform create, update, delete actions.
- Refresh table content after mutations by re-rendering with updated data.

**Section sources**
- [TableComponent.cs:74-128](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L74-L128)
- [H.cs:127-151](file://src/SiliconLife.App/Web/H.cs#L127-L151)

### Hierarchical Data Views
- Construct TreeNode trees representing your domain model.
- Control initial expansion and add client-side toggles to update Expanded state.

**Section sources**
- [TreeComponent.cs:26-30](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L26-L30)
- [TreeComponent.cs:60-87](file://src/SiliconLife.App/Web/Component/TreeComponent.cs#L60-L87)

### Integrating with External Data Sources
- Fetch data from services, map to component-friendly structures, then render.
- For charts, serialize data to JSON and emit data attributes for client initialization.

**Section sources**
- [ChartComponent.cs:52-83](file://src/SiliconLife.App/Web/Component/ChartComponent.cs#L52-L83)
- [H.cs:127-151](file://src/SiliconLife.App/Web/H.cs#L127-L151)