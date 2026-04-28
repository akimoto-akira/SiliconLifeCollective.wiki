# About and Help Controllers

<cite>
**Referenced Files in This Document**
- [AboutController.cs](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
- [AboutViewModel.cs](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs)
- [HelpViewModel.cs](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs)
- [AboutView.cs](file://src/SiliconLife.Default/Web/Views/AboutView.cs)
- [HelpView.cs](file://src/SiliconLife.Default/Web/Views/HelpView.cs)
- [HelpTopics.cs](file://src/SiliconLife.Default/Help/HelpTopics.cs)
- [HelpLocalizationBase.cs](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs)
- [HelpLocalizationEnUS.cs](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs)
- [HelpLocalizationZhCN.cs](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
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
This document provides comprehensive documentation for the informational controllers that deliver system overview and assistance functionality. It focuses on:
- AboutController for displaying system information, version details, author metadata, license, and social links
- HelpController for contextual assistance, documentation access, topic navigation, and search
- Supporting view models and views for rendering About and Help pages
- Integration with localization systems for multi-language help content
- User guidance and onboarding flows

The goal is to explain how these controllers and supporting components work together to provide a cohesive user support experience, including system information presentation, help topic organization, and user onboarding flows.

## Project Structure
The About and Help systems are implemented within the web layer of the application. Key components include:
- Controllers: AboutController and HelpController
- Models: AboutViewModel and HelpViewModel
- Views: AboutView and HelpView
- Help system: HelpTopics catalog, HelpLocalizationBase, and HelpLocalizationFactory
- Localization: DefaultLocalizationBase and language-specific implementations

```mermaid
graph TB
subgraph "Web Layer"
AC["AboutController"]
HC["HelpController"]
AV["AboutView"]
HV["HelpView"]
AVM["AboutViewModel"]
HVM["HelpViewModel"]
end
subgraph "Help System"
HT["HelpTopics"]
HLB["HelpLocalizationBase"]
HLF["HelpLocalizationFactory"]
HLEn["HelpLocalizationEnUS"]
HLZh["HelpLocalizationZhCN"]
end
subgraph "Localization"
DLB["DefaultLocalizationBase"]
EN["EnUS"]
end
AC --> AV
AC --> AVM
HC --> HV
HC --> HVM
HC --> HT
HC --> HLF
HLF --> HLB
HLB --> HLEn
HLB --> HLZh
AV --> DLB
HV --> DLB
DLB --> EN
```

**Diagram sources**
- [AboutController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L49)
- [HelpController.cs:16-181](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L181)
- [AboutView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L18-L26)
- [HelpView.cs:13-26](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L13-L26)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [HelpViewModel.cs:11-47](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L47)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpLocalizationEnUS.cs:9-102](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L9-L102)
- [HelpLocalizationZhCN.cs:9-60](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs#L9-L60)
- [DefaultLocalizationBase.cs:23-541](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L541)
- [EnUS.cs:22-317](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L317)

**Section sources**
- [AboutController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L49)
- [HelpController.cs:16-181](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L181)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [HelpViewModel.cs:11-47](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L47)
- [AboutView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L18-L26)
- [HelpView.cs:13-26](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L13-L26)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpLocalizationEnUS.cs:9-102](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L9-L102)
- [HelpLocalizationZhCN.cs:9-60](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs#L9-L60)
- [DefaultLocalizationBase.cs:23-541](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L541)
- [EnUS.cs:22-317](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L317)

## Core Components
This section outlines the primary components and their responsibilities:
- AboutController: Handles routing for the About page, resolves skin, constructs AboutViewModel, renders AboutView, and returns HTML
- HelpController: Handles routing for Help index, topic pages, and API search; resolves language and skin overrides; builds HelpViewModel; renders HelpView
- AboutViewModel: Provides version, author, license, links, and social media metadata for rendering
- HelpViewModel: Holds topic list, current topic, content HTML, search query, navigation state, and UI flags
- AboutView: Renders About page with localized titles and content, styled cards, and social media links
- HelpView: Renders Help index grid, topic content, sidebar navigation, search box, and markdown rendering via marked.js

**Section sources**
- [AboutController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L49)
- [HelpController.cs:16-181](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L181)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [HelpViewModel.cs:11-47](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L47)
- [AboutView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L18-L26)
- [HelpView.cs:13-26](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L13-L26)

## Architecture Overview
The About and Help systems follow a standard MVC-like pattern:
- Controllers receive HTTP requests and decide actions
- Controllers build view models with data from services and localization
- Views render HTML using a templating builder and CSS/JS helpers
- Localization integrates with both UI text and help content

```mermaid
sequenceDiagram
participant Client as "Browser"
participant AC as "AboutController"
participant AV as "AboutView"
participant AVM as "AboutViewModel"
Client->>AC : GET /about
AC->>AC : Handle()
AC->>AC : Index()
AC->>AVM : Create AboutViewModel (Version, Author, License, Links)
AC->>AV : Render(AboutViewModel)
AV-->>AC : HTML
AC-->>Client : 200 OK HTML
```

**Diagram sources**
- [AboutController.cs:28-48](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L28-L48)
- [AboutView.cs:20-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L20-L26)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)

```mermaid
sequenceDiagram
participant Client as "Browser"
participant HC as "HelpController"
participant HLF as "HelpLocalizationFactory"
participant HT as "HelpTopics"
participant HV as "HelpView"
participant HVM as "HelpViewModel"
Client->>HC : GET /help
HC->>HC : Handle()
HC->>HC : Index()
HC->>HLF : Create(language)
HLF-->>HC : HelpLocalizationBase
HC->>HT : AllTopics
HC->>HVM : Build HelpViewModel (Topics, Skin, ActiveMenu)
HC->>HV : Render(HelpViewModel)
HV-->>HC : HTML
HC-->>Client : 200 OK HTML
Client->>HC : GET /help/chat-system
HC->>HC : ShowTopic("chat-system")
HC->>HT : GetById("chat-system")
HT-->>HC : HelpTopic
HC->>HLF : Create(language)
HLF-->>HC : HelpLocalizationBase
HC->>HC : GetDocumentByProperty(property)
HC->>HVM : Build HelpViewModel (CurrentTopic, ContentHtml, Previous/Next)
HC->>HV : Render(HelpViewModel)
HV-->>HC : HTML
HC-->>Client : 200 OK HTML
```

**Diagram sources**
- [HelpController.cs:26-131](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L26-L131)
- [HelpLocalizationFactory.cs:18-54](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L18-L54)
- [HelpTopics.cs:198-201](file://src/SiliconLife.Default/Help/HelpTopics.cs#L198-L201)
- [HelpView.cs:15-44](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L15-L44)

## Detailed Component Analysis

### AboutController Analysis
AboutController handles the About page request lifecycle:
- Route resolution: responds to /about and /about/index; returns 404 otherwise
- Skin resolution: retrieves current skin from SkinManager for themed rendering
- ViewModel construction: sets version, author, license, links, and social media list
- Rendering: creates AboutView, renders HTML, and returns response

```mermaid
flowchart TD
Start([Request /about]) --> CheckPath{"Path == '/about' or '/about/index'?"}
CheckPath --> |Yes| Index["Index()"]
CheckPath --> |No| NotFound["404 Response"]
Index --> GetSkin["Get Skin from SkinManager"]
GetSkin --> BuildVM["Build AboutViewModel<br/>Version, Author, License, Links, SocialMedia"]
BuildVM --> RenderView["Render AboutView"]
RenderView --> ReturnHTML["Return HTML Response"]
```

**Diagram sources**
- [AboutController.cs:28-48](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L28-L48)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [AboutView.cs:20-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L20-L26)

**Section sources**
- [AboutController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L49)
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)
- [AboutView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L18-L26)

### HelpController Analysis
HelpController manages Help documentation:
- Route handling: index, topic pages, and API search
- Query parameter overrides: lang and skin parameters override configuration temporarily
- Localization: resolves language via HelpLocalizationFactory
- Topic resolution: HelpTopics provides catalog and search
- Rendering: builds HelpViewModel with navigation and content; renders HelpView

```mermaid
sequenceDiagram
participant Client as "Browser"
participant HC as "HelpController"
participant CFG as "Config (DefaultConfigData)"
participant HLF as "HelpLocalizationFactory"
participant HT as "HelpTopics"
participant HV as "HelpView"
Client->>HC : GET /help?lang=zh-CN&skin=ChatSkin
HC->>CFG : Override Language and WebSkin
HC->>HC : Handle()
HC->>HC : Index()
HC->>HLF : Create(language)
HLF-->>HC : HelpLocalizationBase
HC->>HT : AllTopics
HC->>HV : Render(HelpViewModel with Topics)
HV-->>HC : HTML
HC-->>Client : 200 OK HTML
```

**Diagram sources**
- [HelpController.cs:26-92](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L26-L92)
- [HelpLocalizationFactory.cs:18-54](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L18-L54)
- [HelpTopics.cs:11-165](file://src/SiliconLife.Default/Help/HelpTopics.cs#L11-L165)
- [HelpView.cs:15-44](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L15-L44)

**Section sources**
- [HelpController.cs:16-181](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L181)
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpView.cs:13-26](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L13-L26)

### AboutViewModel Analysis
AboutViewModel encapsulates data for the About page:
- Version: application version string
- Author: localized author name from DefaultLocalizationBase
- License: fixed license text
- Links: GitHub and Gitee URLs
- SocialMediaList: platform metadata with icons and URLs

```mermaid
classDiagram
class AboutViewModel {
+string Version
+string Author
+string License
+string GitHubUrl
+string GiteeUrl
+SocialMedia[] SocialMediaList
}
class SocialMedia {
+string Platform
+string Url
+string IconContent
}
AboutViewModel --> SocialMedia : "contains"
```

**Diagram sources**
- [AboutViewModel.cs:16-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L16-L69)

**Section sources**
- [AboutViewModel.cs:23-69](file://src/SiliconLife.Default/Web/Models/AboutViewModel.cs#L23-L69)

### HelpViewModel Analysis
HelpViewModel carries Help page data:
- Topics: list of HelpTopic entries
- CurrentTopic: selected topic or null for index
- ContentHtml: raw markdown content for current topic
- SearchQuery and IsSearchResult: search UI state
- PreviousTopic and NextTopic: navigation context

```mermaid
classDiagram
class HelpViewModel {
+HelpTopic[] Topics
+HelpTopic CurrentTopic
+string ContentHtml
+string SearchQuery
+bool IsSearchResult
+HelpTopic PreviousTopic
+HelpTopic NextTopic
}
```

**Diagram sources**
- [HelpViewModel.cs:11-47](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L47)

**Section sources**
- [HelpViewModel.cs:11-47](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L47)

### AboutView Analysis
AboutView renders the About page:
- Uses skin and localization for page title and content
- Builds structured layout with app info card, version/license rows, and social media section
- Applies CSS styles for responsive design and interactive elements

```mermaid
flowchart TD
Render(["Render(model)"]) --> BuildBody["RenderBody(AboutViewModel)"]
BuildBody --> Header["Page Header with Title"]
BuildBody --> AppCard["App Info Card"]
BuildBody --> VersionRow["Version Row"]
BuildBody --> AuthorRow["Author Row"]
BuildBody --> LicenseRow["License Row"]
BuildBody --> LinksRow["GitHub/Gitee Links"]
BuildBody --> SocialSection["Social Media Section"]
BuildBody --> Footer["Copyright Footer"]
Render --> Styles["GetStyles() CSS"]
Render --> Page["RenderPage(...)"]
```

**Diagram sources**
- [AboutView.cs:20-66](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L20-L66)
- [AboutView.cs:88-174](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L88-L174)

**Section sources**
- [AboutView.cs:18-26](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L18-L26)
- [AboutView.cs:28-86](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L28-L86)
- [AboutView.cs:88-174](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L88-L174)

### HelpView Analysis
HelpView renders Help pages:
- Index view: grid of topic cards with icons and tags
- Topic view: single markdown content area with navigation
- Sidebar: topic list with active highlighting
- Search: input box with client-side search handler
- Markdown rendering: lazy loads marked.js and highlight.js for syntax highlighting

```mermaid
flowchart TD
Start([Render(model)]) --> CheckTopic{"CurrentTopic?"}
CheckTopic --> |Index| RenderIndex["RenderTopicList() Grid"]
CheckTopic --> |Topic| RenderTopic["RenderTopicContent() Markdown"]
RenderIndex --> Sidebar["RenderTopicSidebar() List"]
RenderTopic --> Sidebar
Sidebar --> Layout["Layout with Header, Search, Sidebar, Content"]
Layout --> Styles["GetStyles() CSS"]
Layout --> Scripts["GetScripts() JS (marked.js, hljs)"]
Layout --> Page["RenderPage(...)"]
```

**Diagram sources**
- [HelpView.cs:15-44](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L15-L44)
- [HelpView.cs:57-93](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L57-L93)
- [HelpView.cs:95-121](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L95-L121)
- [HelpView.cs:151-364](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L151-L364)
- [HelpView.cs:366-440](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L366-L440)

**Section sources**
- [HelpView.cs:13-26](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L13-L26)
- [HelpView.cs:28-140](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L28-L140)
- [HelpView.cs:151-364](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L151-L364)
- [HelpView.cs:366-440](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L366-L440)

### Help Content Management and Localization
Help content is managed through:
- HelpTopics: central catalog of topics with metadata (id, property names, icon, tags)
- HelpLocalizationBase: abstract base for localized help content and titles
- HelpLocalizationFactory: factory to create language-specific help localization instances
- Language-specific implementations: HelpLocalizationEnUS and HelpLocalizationZhCN provide content and tags

```mermaid
classDiagram
class HelpTopics {
+HelpTopic[] AllTopics
+Search(query, localization) HelpTopic[]
+GetById(id) HelpTopic
}
class HelpTopic {
+string Id
+string PropertyName
+string TitlePropertyName
+string TagsPropertyName
+string Icon
+GetTags(localization) string[]
}
class HelpLocalizationBase {
<<abstract>>
+string GettingStarted
+string BeingManagement
+string ChatSystem
+...
+string[] GettingStarted_Tags
+string[] BeingManagement_Tags
+...
}
class HelpLocalizationFactory {
+Create(language) HelpLocalizationBase
}
class HelpLocalizationEnUS
class HelpLocalizationZhCN
HelpTopics --> HelpTopic : "catalog"
HelpLocalizationFactory --> HelpLocalizationBase : "creates"
HelpLocalizationEnUS --|> HelpLocalizationBase
HelpLocalizationZhCN --|> HelpLocalizationBase
```

**Diagram sources**
- [HelpTopics.cs:9-230](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L230)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpLocalizationEnUS.cs:9-102](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L9-L102)
- [HelpLocalizationZhCN.cs:9-60](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs#L9-L60)

**Section sources**
- [HelpTopics.cs:9-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L202)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpLocalizationEnUS.cs:9-102](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L9-L102)
- [HelpLocalizationZhCN.cs:9-60](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs#L9-L60)

### User Guidance and Onboarding Flows
- About page provides essential system information for new users, including version, author, license, and social links
- Help index organizes documentation by functional areas with icons and tags for quick scanning
- Topic pages present detailed guidance with navigation to previous/next topics
- Search enables quick discovery of relevant help content
- Query parameters allow temporary language and skin overrides for testing and demonstration

```mermaid
flowchart TD
NewUser["New User"] --> VisitAbout["Visit /about"]
VisitAbout --> LearnInfo["Learn Version, Author, License"]
NewUser --> VisitHelp["Visit /help"]
VisitHelp --> BrowseTopics["Browse Topic Grid"]
BrowseTopics --> ReadTopic["Read Topic Content"]
ReadTopic --> NavigatePrev["Navigate Previous/Next"]
ReadTopic --> SearchHelp["Search Help Content"]
SearchHelp --> FindRelevant["Find Relevant Topic"]
FindRelevant --> ContinueLearning["Continue Learning"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
The following diagram illustrates dependencies among key components:

```mermaid
graph TB
AC["AboutController"] --> SKM["SkinManager (ServiceLocator)"]
AC --> AV["AboutView"]
AC --> AVM["AboutViewModel"]
HC["HelpController"] --> HLF["HelpLocalizationFactory"]
HC --> HT["HelpTopics"]
HC --> HV["HelpView"]
HC --> HVM["HelpViewModel"]
HLF --> HLB["HelpLocalizationBase"]
HLB --> HLEn["HelpLocalizationEnUS"]
HLB --> HLZh["HelpLocalizationZhCN"]
AV --> DLB["DefaultLocalizationBase"]
HV --> DLB
DLB --> EN["EnUS"]
```

**Diagram sources**
- [AboutController.cs:21-25](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L21-L25)
- [AboutView.cs:20-25](file://src/SiliconLife.Default/Web/Views/AboutView.cs#L20-L25)
- [HelpController.cs:20-24](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L20-L24)
- [HelpLocalizationFactory.cs:18-54](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L18-L54)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [HelpLocalizationEnUS.cs:9-102](file://src/SiliconLife.Default/Help/HelpLocalizationEnUS.cs#L9-L102)
- [HelpLocalizationZhCN.cs:9-60](file://src/SiliconLife.Default/Help/HelpLocalizationZhCN.cs#L9-L60)
- [DefaultLocalizationBase.cs:23-541](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L541)
- [EnUS.cs:22-317](file://src/SiliconLife.Common/Localization/EnUS.cs#L22-L317)

**Section sources**
- [AboutController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L49)
- [HelpController.cs:16-181](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L181)
- [HelpLocalizationFactory.cs:11-55](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L55)
- [HelpLocalizationBase.cs:10-194](file://src/SiliconLife.Default/Help/HelpLocalizationBase.cs#L10-L194)
- [DefaultLocalizationBase.cs:23-541](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L541)

## Performance Considerations
- Help content loading: HelpLocalization instances are created per request; caching could reduce overhead for repeated requests
- Markdown rendering: marked.js and highlight.js are lazy-loaded; ensure CDN availability for optimal performance
- CSS/JS bundling: styles and scripts are generated dynamically; consider bundling for production deployments
- Image assets: social media icons are embedded SVG or via data URIs; keep sizes minimal for fast loading
- Search: client-side search handler fetches JSON results; consider server-side search for large catalogs

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- 404 on About: Verify path is /about or /about/index
- Missing Help content: Ensure HelpLocalizationFactory returns a valid instance for the current language
- Incorrect language/skin: Check query parameters lang and skin; they override configuration temporarily
- Topic not found: HelpController returns 404 with a simple message when a topic ID is invalid
- Markdown not rendering: Confirm marked.js is loaded and renderMarkdownBody is executed
- Navigation issues: Verify PreviousTopic and NextTopic are populated from HelpTopics list

**Section sources**
- [AboutController.cs:34-38](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L34-L38)
- [HelpController.cs:98-105](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L98-L105)
- [HelpController.cs:136-153](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L136-L153)
- [HelpView.cs:386-398](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L386-L398)
- [HelpView.cs:400-410](file://src/SiliconLife.Default/Web/Views/HelpView.cs#L400-L410)

## Conclusion
The About and Help controllers provide a robust foundation for system information display and contextual assistance. They integrate tightly with localization and help content management to deliver a multilingual, navigable documentation experience. The modular design of view models and views enables easy customization of skins and content, while query parameter overrides facilitate flexible user experiences. Together, these components support effective user onboarding and ongoing user support.