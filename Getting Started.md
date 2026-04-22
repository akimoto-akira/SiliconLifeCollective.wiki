# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [getting-started.md](file://docs/en/getting-started.md)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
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
Silicon Life Collective is a .NET 9 multi-agent collaboration platform where AI agents (called Silicon Beings) self-evolve through Roslyn dynamic compilation. It provides a web-based dashboard for managing beings, chatting, configuration, and system monitoring. This guide helps you install prerequisites, build the project, configure AI backends, create your first Silicon Being, and run basic operations.

## Project Structure
The repository is a .NET solution with two primary projects:
- SiliconLife.Core: Core abstractions and interfaces (AI clients, chat, runtime, security, tools, storage).
- SiliconLife.Default: Default implementations, web UI, and the application entry point.

```mermaid
graph TB
SL["SiliconLifeCollective.sln"]
CoreProj["SiliconLife.Core<br/>.NET 9, Roslyn"]
DefaultProj["SiliconLife.Default<br/>.NET 9, Web Host"]
SL --> CoreProj
SL --> DefaultProj
DefaultProj --> CoreProj
```

**Diagram sources**
- [SiliconLifeCollective.sln:8-11](file://SiliconLifeCollective.sln#L8-L11)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

**Section sources**
- [SiliconLifeCollective.sln:1-55](file://SiliconLifeCollective.sln#L1-L55)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Core Components
- Configuration: Centralized configuration with JSON persistence and runtime overrides via Web UI.
- AI Clients: Pluggable AI client factories for Ollama and DashScope, with dynamic discovery and metadata-driven UI.
- Web UI: First-run initialization wizard, being management, soul editor, and AI configuration per being.
- Runtime: Core host, chat system, audit logging, token usage tracking, and permission system.

**Section sources**
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [OllamaClientFactory.cs:23-160](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L160)
- [DashScopeClientFactory.cs:22-218](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L218)
- [InitController.cs:19-400](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L400)
- [BeingController.cs:20-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L398)

## Architecture Overview
High-level startup flow and runtime composition:

```mermaid
graph TB
Program["Program.cs<br/>Main entry"]
Config["DefaultConfigData.cs<br/>Load/Save config"]
Host["CoreHost<br/>Runtime orchestration"]
Web["WebHost<br/>HTTP server"]
AI["IAIClientFactory<br/>Ollama/DashScope"]
UI["InitController.cs<br/>First-run wizard"]
Beings["BeingController.cs<br/>Manage souls & AI"]
Program --> Config
Program --> Host
Program --> Web
Program --> AI
Program --> UI
Program --> Beings
Web --> UI
Web --> Beings
```

**Diagram sources**
- [Program.cs:36-138](file://src/SiliconLife.Default/Program.cs#L36-L138)
- [DefaultConfigData.cs:130-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L194)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [InitController.cs:19-400](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L19-L400)
- [BeingController.cs:20-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L398)

## Detailed Component Analysis

### Installation and Build
- Prerequisites: .NET 9 SDK, Git.
- Build: Restore packages and build the solution.
- Run: Start the default project to launch the web server.

```mermaid
flowchart TD
Start(["Start"]) --> Prereq["Install .NET 9 SDK and Git"]
Prereq --> Clone["Clone repository"]
Clone --> Build["dotnet build"]
Build --> Run["dotnet run in src/SiliconLife.Default"]
Run --> WebUI["Open http://localhost:8080"]
WebUI --> End(["Ready"])
```

**Section sources**
- [getting-started.md:3-23](file://docs/en/getting-started.md#L3-L23)
- [SiliconLife.Default.csproj:11-16](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L11-L16)

### Configuration and First-Time Setup
- Configuration location: JSON file loaded from the default project’s directory.
- First-run wizard: Initializes user nickname, curator name, AI client type, AI config, data directory, skin, and language.
- Web UI: Provides dynamic forms driven by AI client factory metadata.

```mermaid
sequenceDiagram
participant User as "User"
participant Browser as "Browser"
participant Init as "InitController"
participant Config as "DefaultConfigData"
participant Router as "Router"
User->>Browser : Visit /init
Browser->>Init : GET /init
Init->>Browser : Render wizard form
User->>Browser : Submit form
Browser->>Init : POST /init
Init->>Config : Save user inputs
Init->>Router : NotifyInitialized(curatorName)
Router-->>Init : Callback registered
Init-->>Browser : Redirect "/"
```

**Diagram sources**
- [InitController.cs:34-399](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L34-L399)
- [DefaultConfigData.cs:130-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L130-L194)
- [Program.cs:171-188](file://src/SiliconLife.Default/Program.cs#L171-L188)

**Section sources**
- [DefaultConfigData.cs:112-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L112-L194)
- [InitController.cs:62-399](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L62-L399)
- [Program.cs:171-188](file://src/SiliconLife.Default/Program.cs#L171-L188)

### AI Backends: Ollama and DashScope
- Factory abstraction: IAIClientFactory defines how to create clients and expose metadata for UI.
- Ollama: Local model inference with endpoint and model selection; attempts to auto-discover available models.
- DashScope: Cloud provider with region mapping and dynamic model listing via API.

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, currentConfig, language) Dictionary?
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, currentConfig, language) Dictionary?
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, currentConfig, language) Dictionary?
}
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [OllamaClientFactory.cs:23-160](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L160)
- [DashScopeClientFactory.cs:22-218](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L218)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [OllamaClientFactory.cs:30-111](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L111)
- [DashScopeClientFactory.cs:62-154](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L154)

### Creating Your First Silicon Being
- From the dashboard, navigate to the Being management area and create a new being.
- Configure the soul file (personality, capabilities, behavior).
- Start the being; it will appear in the beings list.

```mermaid
sequenceDiagram
participant User as "User"
participant Browser as "Browser"
participant BeingCtl as "BeingController"
participant Manager as "SiliconBeingManager"
User->>Browser : Open Being management
Browser->>BeingCtl : GET /beings
BeingCtl-->>Browser : Render index
User->>Browser : Click "Create New Being"
Browser->>BeingCtl : POST /api/beings/create
BeingCtl->>Manager : Create/Load being
Manager-->>BeingCtl : Being instance
BeingCtl-->>Browser : JSON success
User->>Browser : Edit soul (soul.md)
Browser->>BeingCtl : POST /api/beings/soul/save
BeingCtl-->>Browser : JSON saved
```

**Diagram sources**
- [BeingController.cs:59-187](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L59-L187)

**Section sources**
- [BeingController.cs:59-187](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L59-L187)
- [getting-started.md:79-106](file://docs/en/getting-started.md#L79-L106)

### Running Basic Operations and Collaboration
- Chat: Use the chat interface to communicate with beings.
- Tools and Permissions: The PermissionTool supports querying and auditing permissions; access to certain tools requires curator designation or attribute adjustments.
- Token Audit: Token usage is tracked and stored for monitoring.

**Section sources**
- [BeingController.cs:116-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L116-L398)
- [getting-started.md:73-77](file://docs/en/getting-started.md#L73-L77)

## Dependency Analysis
- Target frameworks: Both projects target net9.0.
- Project references: Default project references Core.
- External dependencies: Microsoft.CodeAnalysis.CSharp is referenced in both projects.

```mermaid
graph LR
Core["SiliconLife.Core.csproj"]
Default["SiliconLife.Default.csproj"]
Roslyn["Microsoft.CodeAnalysis.CSharp"]
Default --> Core
Core --> Roslyn
Default --> Roslyn
```

**Diagram sources**
- [SiliconLife.Core.csproj:9-11](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L9-L11)
- [SiliconLife.Default.csproj:3-9](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L9)

**Section sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Performance Considerations
- Choose appropriate AI models and resource limits for your hardware.
- Monitor token usage and adjust model parameters to balance cost and performance.
- Keep the web server port unused; resolve conflicts early to avoid startup delays.

## Troubleshooting Guide
Common setup issues and resolutions:
- Ollama connection refused: Ensure the Ollama service is running and the model is pulled.
- Model not found: Pull the required model locally.
- Port already in use: Change the web server port or terminate the process occupying port 8080.

**Section sources**
- [getting-started.md:107-147](file://docs/en/getting-started.md#L107-L147)

## Conclusion
You now have the essentials to install, configure, and run Silicon Life Collective. Use the first-run wizard to set up your environment, choose an AI backend, create your first Silicon Being, and explore the dashboard. Refer to the documentation links for deeper dives into architecture, development, and security.

## Appendices

### Quick Commands
- Build: dotnet build
- Run: cd src/SiliconLife.Default && dotnet run
- Open UI: http://localhost:8080

**Section sources**
- [getting-started.md:19-71](file://docs/en/getting-started.md#L19-L71)