# Getting Started

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/getting-started.md](file://docs/en/getting-started.md)
- [docs/en/troubleshooting.md](file://docs/en/troubleshooting.md)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [SiliconLife.App.csproj](file://src/SiliconLife.App/SiliconLife.App.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [SiliconLife.Speedy.csproj](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [System Requirements and Prerequisites](#system-requirements-and-prerequisites)
4. [Installation and Build](#installation-and-build)
5. [Deployment Modes](#deployment-modes)
6. [Initial Configuration](#initial-configuration)
7. [First Run and Basic Usage](#first-run-and-basic-usage)
8. [Runtime Profiles and Choosing a Mode](#runtime-profiles-and-choosing-a-mode)
9. [Verification and Testing](#verification-and-testing)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction
Silicon Life Collective is a .NET 9 multi-agent collaboration platform where AI agents called Silicon Beings self-evolve through Roslyn dynamic compilation. The platform offers multiple deployment modes optimized for different scenarios: Default (console, file-based storage), Fast (Windows Forms with in-memory SpeedyPack storage), and Speedy (high-performance storage engine). This guide helps you install, configure, and run the platform across these modes, with troubleshooting and verification steps.

**Section sources**
- [README.md:1-39](file://README.md#L1-L39)

## Project Structure
The repository is a multi-project solution organized by runtime profile and shared components:
- Core abstractions and services: SiliconLife.Core
- Shared utilities and common features: SiliconLife.Common
- Application layer shared by Default and Fast: SiliconLife.App
- Default implementation (console): SiliconLife.Default
- Fast implementation (Windows Forms): SiliconLife.Fast
- High-performance storage engine: SiliconLife.Speedy
- SpeedyPack management tool: SiliconLife.Speedy.Manager
- Additional tools: tools/HotReload

```mermaid
graph TB
sln["SiliconLifeCollective.sln"]
core["SiliconLife.Core"]
common["SiliconLife.Common"]
app["SiliconLife.App"]
def["SiliconLife.Default"]
fast["SiliconLife.Fast"]
speedy["SiliconLife.Speedy"]
mgr["SiliconLife.Speedy.Manager"]
sln --> core
sln --> common
sln --> app
sln --> def
sln --> fast
sln --> speedy
sln --> mgr
app --> core
app --> common
app --> speedy
def --> app
def --> core
def --> common
fast --> app
fast --> core
fast --> common
fast --> speedy
fast --> mgr
speedy --> core
```

**Diagram sources**
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)
- [SiliconLife.App.csproj:1-15](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L15)
- [SiliconLife.Default.csproj:1-29](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L29)
- [SiliconLife.Fast.csproj:1-23](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L23)
- [SiliconLife.Speedy.csproj:1-24](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L1-L24)

**Section sources**
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)

## System Requirements and Prerequisites
- .NET 9 SDK
- Git (recommended)
- Optional: Ollama for local AI inference
- Optional: DashScope API key for cloud AI

These prerequisites enable building and running the platform in any supported mode.

**Section sources**
- [docs/en/getting-started.md:29-35](file://docs/en/getting-started.md#L29-L35)

## Installation and Build
Follow these steps to build the solution from source:

1. Clone the repository
   - Use git to clone the repository and enter the project directory.

2. Build the solution
   - Run dotnet build from the repository root to compile all projects.

3. Restore packages if needed
   - If build fails due to missing dependencies, run dotnet restore followed by dotnet build.

Notes:
- The solution targets net9.0 for most projects, ensuring compatibility with .NET 9.
- The Fast mode targets net9.0-windows with Windows Forms enabled.

**Section sources**
- [docs/en/getting-started.md:38-49](file://docs/en/getting-started.md#L38-L49)
- [docs/en/troubleshooting.md:11-22](file://docs/en/troubleshooting.md#L11-L22)
- [SiliconLifeCollective.sln:1-162](file://SiliconLifeCollective.sln#L1-L162)
- [SiliconLife.Default.csproj:16-26](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L16-L26)
- [SiliconLife.Fast.csproj:11-19](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L11-L19)

## Deployment Modes
The platform ships with two primary runtime modes, each suited to different use cases:

- Default (SiliconLife.Default)
  - Runtime: Console application
  - Storage: File system JSON storage
  - Platform: Windows, Linux, macOS
  - Use case: Architecture feasibility, small data volumes, development and debugging
  - Recommended for first-time users to verify the system quickly

- Fast (SiliconLife.Fast)
  - Runtime: Windows Forms application (system tray)
  - Storage: SpeedyPack in-memory storage + asynchronous persistence (.spk)
  - Platform: Windows only
  - Use case: High concurrency, low latency, large data volumes, production environments
  - Recommended for long-term operation and production deployments

Additional components:
- SiliconLife.Speedy: High-performance storage engine with configurable options
- SiliconLife.Speedy.Manager: Management tool for SpeedyPack files

**Section sources**
- [docs/en/getting-started.md:11-27](file://docs/en/getting-started.md#L11-L27)
- [docs/en/getting-started.md:204-206](file://docs/en/getting-started.md#L204-L206)
- [docs/en/getting-started.md:208-217](file://docs/en/getting-started.md#L208-L217)
- [docs/en/getting-started.md:219-225](file://docs/en/getting-started.md#L219-L225)
- [SiliconLife.Speedy.csproj:1-24](file://src/SiliconLife.Speedy/SiliconLife.Speedy.csproj#L1-L24)

## Initial Configuration
Configuration is handled per mode with distinct storage mechanisms:

- Default mode configuration
  - Stored as JSON in the application directory
  - Editable via config.json or through the Web UI
  - Key areas: AI backend selection, language, ports, skins, and runtime tuning

- Fast mode configuration
  - Stored using SpeedyPack registry for high-performance access
  - Persisted in-memory with asynchronous persistence to .spk files

Common configuration keys and defaults:
- DataDirectory: ./data
- Language: ZhCN
- TickTimeout: 10 minutes
- MaxTimeoutCount: 3
- WatchdogTimeout: 10 minutes
- MinimumLogLevel: Trace
- AIClientType: OllamaClient
- AIConfig: endpoint, model, temperature, maxTokens
- WebPort: 8080
- WebSkin: empty (default skin)
- UserNickname: User

AI backends:
- Local (Ollama): Set BaseUrl and Model in AIConfig
- Cloud (DashScope): Set ApiKey, Model, Region in AIConfig

**Section sources**
- [docs/en/getting-started.md:51-81](file://docs/en/getting-started.md#L51-L81)
- [AppConfigData.cs:23-82](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L82)
- [DefaultConfigData.cs (Default):23-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L23-L117)
- [DefaultConfigData.cs (Fast):25-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L72)

## First Run and Basic Usage
After building, start the chosen mode:

- Default mode
  - Navigate to src/SiliconLife.Default and run dotnet run
  - The web server starts at http://localhost:8080
  - The dashboard includes Silicon Being Management, Chat, Configuration, and System Monitoring

- Fast mode (Windows)
  - Navigate to src/SiliconLife.Fast and run dotnet run
  - The application starts in system tray with the web server at http://localhost:8080

Create your first Silicon Being:
- Go to Being Management in the Web UI
- Create a new being and configure its soul file (soul.md) with personality and capabilities
- Start the being

Example soul.md structure is provided in the documentation.

**Section sources**
- [docs/en/getting-started.md:82-143](file://docs/en/getting-started.md#L82-L143)
- [docs/en/getting-started.md:116-143](file://docs/en/getting-started.md#L116-L143)

## Runtime Profiles and Choosing a Mode
- Default (Console)
  - Pros: Cross-platform, simple, file-based storage, ideal for development and architecture verification
  - Cons: Lower performance, higher latency compared to Fast
  - Best for: First-time users, debugging, small-scale testing

- Fast (Windows Forms)
  - Pros: Optimized for Windows, in-memory SpeedyPack storage, production-ready
  - Cons: Windows-only, higher memory footprint
  - Best for: Production environments, high concurrency, large datasets

Recommendation:
- Beginners: Start with Default to verify architecture feasibility
- Production: Migrate to Fast for long-term operation

**Section sources**
- [docs/en/getting-started.md:11-27](file://docs/en/getting-started.md#L11-L27)

## Verification and Testing
Ensure successful installation and basic functionality:

1. Build verification
   - Confirm dotnet build succeeds without dependency errors

2. Web UI accessibility
   - Open http://localhost:8080 in your browser
   - Verify dashboard components are present

3. AI backend connectivity
   - For Ollama: confirm the service is running and models are available
   - For DashScope: verify API key, model name, and region

4. Port availability
   - Ensure port 8080 is free or adjust WebPort in configuration

5. First Silicon Being
   - Create and start a being via the Web UI
   - Check logs for initialization success

6. Logs and diagnostics
   - Review logs in the logs/ directory for errors or warnings

**Section sources**
- [docs/en/getting-started.md:102-108](file://docs/en/getting-started.md#L102-L108)
- [docs/en/getting-started.md:144-184](file://docs/en/getting-started.md#L144-L184)
- [docs/en/troubleshooting.md:489-511](file://docs/en/troubleshooting.md#L489-L511)

## Troubleshooting Guide
Common issues and resolutions:

- Build failures
  - Missing dependencies: Run dotnet restore then dotnet build
  - .NET SDK not found: Install .NET 9 SDK and verify with dotnet --version

- AI connection problems
  - Ollama connection refused: Ensure Ollama is running and reachable
  - Model not found: Pull the required model via Ollama
  - DashScope 404 error: Verify API key, model name, region, and account access

- Runtime issues
  - Port already in use: Kill the process using port 8080 or change WebPort
  - Being won't start: Check soul file validity and AI configuration
  - Out of memory: Reduce concurrent beings or clean old data

- Permission issues
  - Permission denied: Grant required permissions via API or Web UI
  - Permissions not expiring: Check system clock and expiresAt field

- Storage issues (Fast)
  - SpeedyPack corruption: Use SiliconLife.Speedy.Manager to check and repair
  - Auto-compaction failure: Manually trigger compaction or adjust thresholds

- Plugin issues
  - Load failure: Ensure plugin implements IPlugin and references allowed namespaces
  - Tools not registered: Confirm tool implements ITool and scanning is invoked

- Web UI issues
  - Cannot access Web UI: Verify server is running and firewall allows traffic
  - SSE not working: Check browser support and disable proxy buffering
  - UI layout broken: Clear cache, switch skins, or disable extensions

- Debugging
  - Enable verbose logging via configuration
  - Tail logs for real-time insight
  - Run with Debug configuration and attach a debugger

**Section sources**
- [docs/en/troubleshooting.md:9-37](file://docs/en/troubleshooting.md#L9-L37)
- [docs/en/troubleshooting.md:40-89](file://docs/en/troubleshooting.md#L40-L89)
- [docs/en/troubleshooting.md:92-157](file://docs/en/troubleshooting.md#L92-L157)
- [docs/en/troubleshooting.md:161-198](file://docs/en/troubleshooting.md#L161-L198)
- [docs/en/troubleshooting.md:201-237](file://docs/en/troubleshooting.md#L201-L237)
- [docs/en/troubleshooting.md:240-293](file://docs/en/troubleshooting.md#L240-L293)
- [docs/en/troubleshooting.md:296-352](file://docs/en/troubleshooting.md#L296-L352)
- [docs/en/troubleshooting.md:484-532](file://docs/en/troubleshooting.md#L484-L532)

## Conclusion
You now have the essentials to install, configure, and run Silicon Life Collective across Default and Fast modes. Start with Default for quick verification, then migrate to Fast for production. Use the troubleshooting guide for common issues and verification steps to confirm proper installation and basic functionality.

[No sources needed since this section summarizes without analyzing specific files]