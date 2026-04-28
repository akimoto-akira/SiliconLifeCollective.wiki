# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/getting-started.md](file://docs/en/getting-started.md)
- [src/SiliconLife.Default/Program.cs](file://src/SiliconLife.Default/Program.cs)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [src/SiliconLife.Default/Web/Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [src/SiliconLife.Common/Localization/EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
- [src/SiliconLife.Default/Web/Controllers/BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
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
This guide helps you install, configure, and run Silicon Life Collective quickly. It covers prerequisites, building the project, configuring AI backends, launching the application, and completing the first-time setup wizard. You will learn how to create your first silicon being, engage in basic chat interactions, and access the dashboard. It also includes troubleshooting common installation issues and verification steps to ensure a smooth setup.

## Project Structure
The repository is organized into:
- docs/: Multi-language documentation (English included)
- src/: Source code for the core library and default implementation
  - SiliconLife.Core: Core abstractions and runtime
  - SiliconLife.Default: Default implementation, entry point, web UI, controllers, and configuration
- Root README with quick links to documentation

```mermaid
graph TB
A["Repository Root"] --> B["docs/ (Multi-language docs)"]
A --> C["src/"]
C --> C1["SiliconLife.Core/"]
C --> C2["SiliconLife.Default/"]
C2 --> C2A["Program.cs (Entry Point)"]
C2 --> C2B["Config/DefaultConfigData.cs"]
C2 --> C2C["Web/"]
C2C --> C2C1["Router.cs"]
C2C --> C2C2["Controllers/InitController.cs"]
C2C --> C2C3["Controllers/DashboardController.cs"]
C2C --> C2C4["Controllers/BeingController.cs"]
C2C --> C2C5["Controllers/ChatController.cs"]
C2C --> C2C6["Views/DashboardView.cs"]
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:1-328](file://src/SiliconLife.Default/Program.cs#L1-L328)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:1-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L194)
- [src/SiliconLife.Default/Web/Router.cs:1-330](file://src/SiliconLife.Default/Web/Router.cs#L1-L330)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:1-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L1-L800)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:1-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L1-L93)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs:1-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L1-L115)
- [src/SiliconLife.Default/Web/Controllers/BeingController.cs:1-400](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L1-L400)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:1-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L1-L885)

**Section sources**
- [README.md:1-35](file://README.md#L1-L35)
- [docs/en/getting-started.md:162-179](file://docs/en/getting-started.md#L162-L179)

## Core Components
- Entry point and host initialization: The application starts in the default project and initializes core systems, logging, storage, chat, knowledge, ACL, and the web server.
- Configuration: Default configuration data defines runtime settings, AI client selection, and web server options.
- First-time setup wizard: A dedicated controller renders and processes the initial configuration form.
- Web routing: A router registers controllers and redirects unauthenticated users to the setup wizard.
- Dashboard: Provides stats and metrics for beings, tasks, CPU, and memory.
- Being management: Lists beings, shows details, and allows editing souls and AI configs.
- Chat: Streams responses via Server-Sent Events, manages conversations, and supports file uploads.

**Section sources**
- [src/SiliconLife.Default/Program.cs:37-157](file://src/SiliconLife.Default/Program.cs#L37-L157)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:36-439](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L36-L439)
- [src/SiliconLife.Default/Web/Router.cs:144-241](file://src/SiliconLife.Default/Web/Router.cs#L144-L241)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)
- [src/SiliconLife.Default/Web/Controllers/BeingController.cs:34-116](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L34-L116)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:44-84](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L84)

## Architecture Overview
The system boots the core host, initializes services, and starts the web server. Uninitialized users are redirected to the setup wizard. After setup, the dashboard becomes the default landing page.

```mermaid
sequenceDiagram
participant OS as "Operating System"
participant App as "Program.Main()"
participant Host as "CoreHost"
participant Web as "WebHost"
participant Router as "Router"
participant Init as "InitController"
participant Dash as "DashboardController"
OS->>App : Start process
App->>Host : Build and start CoreHost
App->>Router : Register controllers
App->>Web : Start WebHost on configured port
Router->>Init : Route GET /init
Init-->>Router : Render setup form
Router->>Dash : Route GET /dashboard (after init)
Dash-->>Router : Render dashboard HTML
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:178-233](file://src/SiliconLife.Default/Program.cs#L178-L233)
- [src/SiliconLife.Default/Web/Router.cs:144-241](file://src/SiliconLife.Default/Web/Router.cs#L144-L241)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:36-135](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L36-L135)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:49-56](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L49-L56)

## Detailed Component Analysis

### Installation and Prerequisites
- Prerequisites:
  - .NET 9 SDK
  - Git
  - Optional: Ollama (local AI)
  - Optional: DashScope API Key (cloud AI)
- Quick steps:
  - Clone the repository
  - Build the project
  - Run the default project to start the web server

Verification:
- Confirm the web server starts and listens on the configured port.

**Section sources**
- [docs/en/getting-started.md:7-27](file://docs/en/getting-started.md#L7-L27)

### Configuration and First-Time Setup Wizard
- The setup wizard is exposed at /init and supports:
  - Selecting language
  - Setting user nickname
  - Naming the first silicon being (curator)
  - Choosing AI client type (e.g., Ollama or DashScope)
  - Providing AI configuration fields dynamically
  - Selecting a web skin
  - Choosing the data directory
- On submission, the wizard saves configuration and notifies initialization completion.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Router as "Router"
participant Init as "InitController"
participant Config as "DefaultConfigData"
participant Program as "Program"
Browser->>Router : GET /init
Router->>Init : Dispatch
Init-->>Browser : Render setup form
Browser->>Router : POST /init
Router->>Init : HandlePost()
Init->>Config : Save user inputs
Init->>Router : NotifyInitialized(curatorName)
Router->>Program : Invoke first-init callback
Program->>Program : Create curator, write default soul
Program-->>Browser : Redirect to /
```

**Diagram sources**
- [src/SiliconLife.Default/Web/Router.cs:144-173](file://src/SiliconLife.Default/Web/Router.cs#L144-L173)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:385-439](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L385-L439)
- [src/SiliconLife.Default/Program.cs:190-207](file://src/SiliconLife.Default/Program.cs#L190-L207)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

**Section sources**
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:36-439](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L36-L439)
- [src/SiliconLife.Default/Program.cs:190-207](file://src/SiliconLife.Default/Program.cs#L190-L207)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:176-192](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L176-L192)

### Basic Application Launch and Initial Dashboard Access
- Launch:
  - Build and run the default project
  - The web server starts and opens the browser automatically
- Access:
  - Default URL is http://localhost:8080
  - After setup, the dashboard is the default landing page
- Dashboard features:
  - Stats cards (total beings, active beings, uptime, memory)
  - Message frequency chart

```mermaid
flowchart TD
Start(["Start Application"]) --> CheckInit["Check Initialized?"]
CheckInit --> |No| RedirectInit["Redirect to /init"]
CheckInit --> |Yes| ServeDash["Serve /dashboard"]
ServeDash --> Stats["Fetch /api/dashboard/stats"]
ServeDash --> Metrics["Fetch /api/dashboard/metrics"]
Stats --> RenderDash["Render DashboardView"]
Metrics --> RenderDash
```

**Diagram sources**
- [src/SiliconLife.Default/Web/Router.cs:216-241](file://src/SiliconLife.Default/Web/Router.cs#L216-L241)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs:71-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L114)

**Section sources**
- [docs/en/getting-started.md:60-75](file://docs/en/getting-started.md#L60-L75)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)

### Creating Your First Silicon Being
- Steps:
  - Go to the “Beings” section
  - Create a new being
  - Configure the soul file (Markdown) with personality and behavior
  - Start the being
- Example soul content is provided in the documentation.

```mermaid
flowchart TD
A["Navigate to Beings"] --> B["Create New Being"]
B --> C["Edit Soul (Markdown)"]
C --> D["Save and Start Being"]
D --> E["Verify in Dashboard"]
```

**Section sources**
- [docs/en/getting-started.md:83-109](file://docs/en/getting-started.md#L83-L109)
- [src/SiliconLife.Default/Web/Controllers/BeingController.cs:61-116](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L61-L116)

### Basic Chat Interactions
- Access the chat interface at /chat
- Features:
  - Conversation list
  - Real-time streaming responses via Server-Sent Events
  - Stop thinking for a channel
  - File upload (local path reference or multipart upload)
- Typical workflow:
  - Select a conversation or start a new one
  - Type a message and send
  - Observe streamed responses
  - Optionally stop thinking mid-response
  - Upload files to share context

```mermaid
sequenceDiagram
participant User as "User"
participant Chat as "ChatController"
participant SSE as "SSE Handler"
participant IM as "IM Provider"
User->>Chat : GET /chat
Chat-->>User : Render chat UI
User->>Chat : POST /api/chat/send {channelId, content}
Chat->>IM : HandleChatMessage(userId, channelId, content)
IM-->>SSE : Stream events
SSE-->>User : Streamed response chunks
User->>Chat : POST /api/chat/stop {channelId}
Chat-->>User : {success : true/false}
User->>Chat : POST /api/chat/upload (JSON or multipart)
Chat-->>User : {success, messageId, fileName}
```

**Diagram sources**
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:44-84](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L84)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

**Section sources**
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:87-186](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L87-L186)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

### Essential Configuration Options
- AI backends:
  - Ollama: Base URL and model
  - DashScope: API key, region, model
- Other settings:
  - Data directory
  - Web port
  - Allow intranet access
  - Web skin
  - Language
  - Runtime settings (tick timeout, watchdog, min log level)

These are editable in the setup wizard or via the configuration panel after setup.

**Section sources**
- [docs/en/getting-started.md:29-67](file://docs/en/getting-started.md#L29-L67)
- [src/SiliconLife.Default/Config/DefaultConfigData.cs:70-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L70-L104)
- [src/SiliconLife.Default/Web/Controllers/InitController.cs:413-427](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L413-L427)

### Default Admin Credentials and Initial Access
- There is no default admin account or credentials. The first silicon being created during setup acts as the initial curator.
- Access the dashboard at http://localhost:8080 after the first-time setup completes.

**Section sources**
- [docs/en/getting-started.md:60-75](file://docs/en/getting-started.md#L60-L75)
- [src/SiliconLife.Default/Program.cs:190-207](file://src/SiliconLife.Default/Program.cs#L190-L207)

### Quick Start Examples
- Create your first silicon being:
  - Go to Beings → Create New Being → Edit soul → Save and Start
- Start a chat:
  - Open /chat → Select or create a conversation → Send a message → Observe streamed response
- Upload a file:
  - Use the file upload feature to reference a local path or upload via multipart form

**Section sources**
- [docs/en/getting-started.md:83-109](file://docs/en/getting-started.md#L83-L109)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

## Dependency Analysis
The default program orchestrates core services and web hosting. The router dispatches requests to controllers. Controllers depend on service locator to access managers and providers.

```mermaid
graph LR
Program["Program.cs"] --> Host["CoreHost"]
Program --> Web["WebHost"]
Program --> Router["Router"]
Router --> Init["InitController"]
Router --> Dash["DashboardController"]
Router --> Being["BeingController"]
Router --> Chat["ChatController"]
Dash --> VM["DashboardViewModel"]
Dash --> View["DashboardView"]
Being --> Manager["SiliconBeingManager"]
Chat --> ChatSys["ChatSystem"]
```

**Diagram sources**
- [src/SiliconLife.Default/Program.cs:116-130](file://src/SiliconLife.Default/Program.cs#L116-L130)
- [src/SiliconLife.Default/Web/Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [src/SiliconLife.Default/Web/Controllers/DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [src/SiliconLife.Default/Web/Views/DashboardView.cs:16-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L24)
- [src/SiliconLife.Default/Web/Controllers/BeingController.cs:24-32](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L24-L32)
- [src/SiliconLife.Default/Web/Controllers/ChatController.cs:28-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L28-L42)

**Section sources**
- [src/SiliconLife.Default/Program.cs:116-130](file://src/SiliconLife.Default/Program.cs#L116-L130)
- [src/SiliconLife.Default/Web/Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

## Performance Considerations
- Keep the default model and temperature reasonable for interactive chat.
- Limit concurrent uploads and avoid extremely large files to reduce memory pressure.
- Monitor dashboard metrics to track uptime and memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Ollama connection refused:
  - Ensure Ollama is running locally and reachable at the configured endpoint.
  - Pull the required model if missing.
- Port already in use:
  - Change the web port in configuration or terminate the process currently using the port.
- AI configuration issues:
  - Verify the selected AI client type and keys.
  - Use the configuration panel to adjust settings.

**Section sources**
- [docs/en/getting-started.md:111-151](file://docs/en/getting-started.md#L111-L151)
- [src/SiliconLife.Common/Localization/EnUS.cs:65-72](file://src/SiliconLife.Common/Localization/EnUS.cs#L65-L72)

## Conclusion
You now have the essentials to install Silicon Life Collective, configure AI backends, complete the first-time setup, and start interacting with silicon beings through the dashboard and chat. Refer to the extended documentation for advanced configuration and deeper system insights.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Additional resources and links are available in the repository’s documentation index.

**Section sources**
- [README.md:18-23](file://README.md#L18-L23)