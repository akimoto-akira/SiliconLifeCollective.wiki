# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [web-ui-guide.md](file://docs/en/web-ui-guide.md)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Prerequisites and Environment Setup](#prerequisites-and-environment-setup)
4. [Installation and First Build](#installation-and-first-build)
5. [First Run and Default Configuration](#first-run-and-default-configuration)
6. [Your First Silicon Being](#your-first-silicon-being)
7. [Basic Chat Interactions](#basic-chat-interactions)
8. [Initial Project Management Tasks](#initial-project-management-tasks)
9. [Web Interface Startup and Navigation](#web-interface-startup-and-navigation)
10. [Quick Verification Checklist](#quick-verification-checklist)
11. [Common Setup Issues and Solutions](#common-setup-issues-and-solutions)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
Silicon Life Collective is a .NET 9 multi-agent collaboration platform where AI agents—called Silicon Beings—self-evolve through Roslyn dynamic compilation. This guide walks you through installing prerequisites, building the project, configuring AI backends, launching the web interface, and performing your first tasks with Silicon Beings.

## Project Structure
The repository is a .NET solution with three projects:
- SiliconLife.Core: Core abstractions and shared configuration
- SiliconLife.Default: Default implementation, entry point, web server, and UI controllers
- SiliconLife.Common: Shared utilities, localization, and common components

```mermaid
graph TB
SLN["SiliconLifeCollective.sln"]
CORE["SiliconLife.Core<br/>.NET 9 library"]
COMMON["SiliconLife.Common<br/>.NET 9 library"]
DEFAULT["SiliconLife.Default<br/>.NET 9 console app"]
SLN --> CORE
SLN --> COMMON
SLN --> DEFAULT
DEFAULT --> CORE
DEFAULT --> COMMON
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-70](file://SiliconLifeCollective.sln#L1-L70)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)

**Section sources**
- [SiliconLifeCollective.sln:1-70](file://SiliconLifeCollective.sln#L1-L70)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)

## Prerequisites and Environment Setup
Before building and running Silicon Life Collective, install the following:
- .NET 9 SDK
- Git
- Optional: Ollama (local AI) or DashScope API key (cloud AI)

These are required for building, running, and integrating with AI backends.

**Section sources**
- [getting-started.md:7-13](file://docs/en/getting-started.md#L7-L13)

## Installation and First Build
Follow these steps to clone, build, and run the project:

1) Clone the repository
```bash
git clone https://github.com/akimoto-akira/SiliconLifeCollective.git
cd SiliconLifeCollective
```

2) Build the project
```bash
dotnet build
```

3) Run the default application
```bash
cd src/SiliconLife.Default
dotnet run
```

The application will:
- Initialize configuration and logging
- Start the Core runtime host
- Launch the embedded web server on port 8080
- Open the browser automatically to the dashboard

**Section sources**
- [getting-started.md:16-27](file://docs/en/getting-started.md#L16-L27)
- [getting-started.md:60-67](file://docs/en/getting-started.md#L60-L67)
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [Program.cs:182-237](file://src/SiliconLife.Default/Program.cs#L182-L237)
- [WebHost.cs:41-68](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L68)

## First Run and Default Configuration
On first run, the system creates a default configuration file and initializes the Curator (administrator) being. The default configuration includes:
- Data directory for persistent storage
- Language and runtime settings
- AI client type and model defaults
- Web server port and access controls
- User nickname

Key behaviors during first run:
- If no configuration exists, defaults are written to disk
- The Curator GUID is generated and saved
- A default Curator soul file is created and registered
- The web server starts and the browser opens automatically

You can adjust AI backend settings via the configuration panel in the Web UI or by editing the configuration file directly.

**Section sources**
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [Program.cs:48-57](file://src/SiliconLife.Default/Program.cs#L48-L57)
- [Program.cs:194-211](file://src/SiliconLife.Default/Program.cs#L194-L211)
- [Program.cs:204-208](file://src/SiliconLife.Default/Program.cs#L204-L208)

## Your First Silicon Being
Creating your first Silicon Being involves:
1) Navigating to the Beings section in the Web UI
2) Clicking “Create New Being”
3) Providing a name and writing a soul file (personality and behavior)
4) Starting the being

Example soul file structure:
- Personality: define the being’s character
- Capabilities: list skills and abilities
- Behavior: specify communication style and constraints

Once started, the being will appear in the beings list and can be selected for chat.

**Section sources**
- [getting-started.md:83-110](file://docs/en/getting-started.md#L83-L110)
- [web-ui-guide.md:81-90](file://docs/en/web-ui-guide.md#L81-L90)

## Basic Chat Interactions
Interacting with Silicon Beings:
1) Select a being from the beings list
2) Type a message in the chat input
3) Observe streaming responses
4) Watch tool calls execute in real-time

The chat interface supports:
- Real-time message streaming
- Message history
- Multi-session support
- Tool call visualization

**Section sources**
- [web-ui-guide.md:92-117](file://docs/en/web-ui-guide.md#L92-L117)

## Initial Project Management Tasks
Project management capabilities include:
- Creating projects with metadata and tags
- Managing associated tasks and work notes
- Tracking progress and archiving projects

Use the Projects section to organize your work and leverage work notes for personal reflections and insights.

**Section sources**
- [web-ui-guide.md:437-484](file://docs/en/web-ui-guide.md#L437-L484)

## Web Interface Startup and Navigation
After running the application, the web server starts on port 8080 and the browser opens automatically. The Web UI provides:
- Dashboard: system metrics and quick actions
- Beings: manage silicon beings
- Chat: real-time interaction with beings
- Tasks and Timers: personal and scheduled automation
- Config: AI clients, localization, and storage settings
- Permissions: access control and audit
- Logs and Audit: system logs and token usage
- Memory and Knowledge: being memory and knowledge graph
- Code Browser and Editor: code exploration and editing
- Projects: workspace and task management
- Executo rs: executor management
- Help: multi-language help system
- About: system information

Navigation is handled by the Router, which registers controllers and routes requests to appropriate handlers.

**Section sources**
- [getting-started.md:67-76](file://docs/en/getting-started.md#L67-L76)
- [web-ui-guide.md:11-37](file://docs/en/web-ui-guide.md#L11-L37)
- [WebHost.cs:32-68](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L68)
- [Router.cs:180-190](file://src/SiliconLife.Default/Web/Router.cs#L180-L190)

## Quick Verification Checklist
To confirm a successful installation and run:
- Build succeeds without errors
- Web server starts on port 8080
- Browser opens to the dashboard
- Curator being appears in the beings list
- Chat responds to test messages
- Logs show normal startup entries

If the web server fails to start, check for port conflicts and firewall settings.

**Section sources**
- [getting-started.md:60-67](file://docs/en/getting-started.md#L60-L67)
- [WebHost.cs:41-68](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L68)

## Common Setup Issues and Solutions
- Ollama connection refused
  - Ensure Ollama is running and the model is pulled locally
- Model not found
  - Pull the required model using Ollama
- Port already in use
  - Change the web server port in configuration or free the port

These scenarios are commonly encountered during first-time setup and can be resolved quickly with the provided commands.

**Section sources**
- [getting-started.md:111-151](file://docs/en/getting-started.md#L111-L151)

## Troubleshooting Guide
- Cannot connect to the web UI
  - Verify the server is running and the port is accessible
  - Check firewall and antivirus settings
- SSE not working
  - Confirm browser support and network stability
- Slow performance
  - Reduce log verbosity and clean old audit data
- Permission-related errors
  - Review permission rules and cached decisions in the UI

For deeper diagnostics, inspect the logs and audit trails in the Web UI.

**Section sources**
- [web-ui-guide.md:507-530](file://docs/en/web-ui-guide.md#L507-L530)

## Conclusion
You are now ready to explore Silicon Life Collective. Start by creating your first Silicon Being, experimenting with chat, and organizing your work with projects and work notes. Use the Web UI to configure AI backends, monitor system health, and manage permissions. Refer to the documentation for advanced topics and development extensions.