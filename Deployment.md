# Deployment

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [SiliconLife.App.csproj](file://src/SiliconLife.App/SiliconLife.App.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLife.Fast.csproj](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [PlaywrightWebView.cs](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs)
- [TrayStatusWindow.axaml](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)
- [App.axaml](file://src/SiliconLife.Fast/App.axaml)
- [App.cs](file://src/SiliconLife.Fast/App.cs)
- [playwright.ps1](file://src/SiliconLife.App/bin/Debug/net9.0/playwright.ps1)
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
This document provides comprehensive deployment guidance for the Silicon Life Collective platform. It covers production deployment strategies, desktop application deployment with system tray integration and auto-start, containerization and cloud deployment options, monitoring and logging, health checks, scaling and high availability, maintenance and disaster recovery, and CI/CD and release management. It also explains the differences between a security-focused and a performance-optimized deployment profile, and outlines system requirements and environment configuration.

## Project Structure
The repository contains multiple projects that define distinct deployment profiles:
- SiliconLife.App: Shared web application layer and routing.
- SiliconLife.Default: Standard desktop application with console logging and filesystem-backed storage.
- SiliconLife.Fast: High-performance desktop application with Avalonia UI, system tray, and SpeedyPack storage.

```mermaid
graph TB
subgraph "Desktop Applications"
Default["SiliconLife.Default<br/>Console + FileSystem"]
Fast["SiliconLife.Fast<br/>Avalonia + Tray + SpeedyPack"]
end
subgraph "Shared Layer"
AppProj["SiliconLife.App<br/>Web + Router"]
end
Default --> AppProj
Fast --> AppProj
```

**Diagram sources**
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)

**Section sources**
- [SiliconLife.Default.csproj:1-30](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L30)
- [SiliconLife.Fast.csproj:1-41](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L1-L41)
- [SiliconLife.App.csproj:1-19](file://src/SiliconLife.App/SiliconLife.App.csproj#L1-L19)

## Core Components
- Application entry points:
  - Default: Console application that initializes logging, loads configuration, starts CoreHost, and launches the embedded web server.
  - Fast: Avalonia desktop application with tray integration, optional auto-open browser, and high-performance storage.
- Configuration:
  - AppConfigData defines shared configuration groups (Basic, Runtime, AI, Web, User).
  - DefaultConfigData persists to JSON on disk.
  - FastConfigData persists to SpeedyPack for performance.
- Logging:
  - Default uses console and filesystem providers.
  - Fast uses a speed-optimized provider.
- Web hosting:
  - WebHost serves the web UI and routes requests via Router.
- Desktop UI and tray:
  - Fast integrates Avalonia with a system tray window and localized tray messages.

**Section sources**
- [Program.cs (Default):46-207](file://src/SiliconLife.Default/Program.cs#L46-L207)
- [Program.cs (Fast):65-290](file://src/SiliconLife.Fast/Program.cs#L65-L290)
- [AppConfigData.cs:23-77](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L77)
- [DefaultConfigData.cs (Default):24-126](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L126)
- [DefaultConfigData.cs (Fast):25-77](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L25-L77)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TrayStatusWindow.axaml](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)
- [App.axaml](file://src/SiliconLife.Fast/App.axaml)
- [App.cs](file://src/SiliconLife.Fast/App.cs)

## Architecture Overview
The desktop applications initialize the core runtime, configure storage and AI clients, and expose a web UI. The Fast variant adds a system tray and optional browser auto-open.

```mermaid
graph TB
Default["Default Program.cs<br/>Main()"] --> Host["CoreHost"]
Fast["Fast Program.cs<br/>StartAsync()"] --> Host
Host --> Web["WebHost<br/>Router"]
Fast --> Tray["TrayStatusWindow<br/>Avalonia"]
Default --> Logger["ConsoleLoggerProvider<br/>FileSystemLoggerProvider"]
Fast --> LoggerFast["SpeedyLoggerProvider"]
Host --> Storage["Storage/TimeStorage"]
Host --> ACL["GlobalACL"]
Host --> Chat["ChatSystem"]
Host --> IM["IMManager"]
Host --> WF["WorkflowEngine"]
```

**Diagram sources**
- [Program.cs (Default):160-177](file://src/SiliconLife.Default/Program.cs#L160-L177)
- [Program.cs (Fast):191-204](file://src/SiliconLife.Fast/Program.cs#L191-L204)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)

## Detailed Component Analysis

### Desktop Application Deployment (Default vs Fast)
- Default profile:
  - Console application with filesystem logging and JSON configuration.
  - Starts CoreHost and embedded web server on a configurable port.
  - Suitable for security-focused deployments where explicit file-based auditing and minimal dependencies are desired.
- Fast profile:
  - Avalonia desktop application with system tray and optional browser auto-open.
  - Uses SpeedyPack for high-performance storage and a speed-optimized logger.
  - Provides a richer desktop UX with tray notifications and status window.

```mermaid
sequenceDiagram
participant OS as "Operating System"
participant App as "Desktop App"
participant Host as "CoreHost"
participant Web as "WebHost"
participant Tray as "TrayStatusWindow"
OS->>App : Launch executable
App->>Host : Initialize and StartAsync()
App->>Web : StartAsync(port)
Web-->>App : Running on localhost : port
App->>Tray : Initialize tray (non-Linux)
App-->>OS : Ready (console/UI)
```

**Diagram sources**
- [Program.cs (Default):193-285](file://src/SiliconLife.Default/Program.cs#L193-L285)
- [Program.cs (Fast):224-290](file://src/SiliconLife.Fast/Program.cs#L224-L290)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)

**Section sources**
- [Program.cs (Default):46-207](file://src/SiliconLife.Default/Program.cs#L46-L207)
- [Program.cs (Fast):65-290](file://src/SiliconLife.Fast/Program.cs#L65-L290)
- [DefaultConfigData.cs (Default):34-35](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L34-L35)
- [DefaultConfigData.cs (Fast):30-31](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L30-L31)

### Configuration and Environment
- Configuration groups:
  - Basic: Language, CuratorGuid.
  - Runtime: TickTimeout, MaxTimeoutCount, WatchdogTimeout, MinLogLevel.
  - AI: AIClientType, AIConfig (endpoint, model, temperature, maxTokens).
  - Web: WebPort, WebSkin.
  - User: UserNickname.
- Persistence:
  - Default: JSON file on disk.
  - Fast: SpeedyPack registry.
- Environment variables and overrides:
  - Not explicitly defined in the referenced files; rely on configuration classes and command-line arguments (e.g., --no-tray).

```mermaid
flowchart TD
Start(["Load Config"]) --> CheckType{"Profile Type?"}
CheckType --> |Default| ReadJSON["Read config.json"]
CheckType --> |Fast| ReadPack["Read SpeedyPack key"]
ReadJSON --> Apply["Apply to AppConfigData"]
ReadPack --> Apply
Apply --> SaveOpt{"Save Required?"}
SaveOpt --> |Yes| Persist["Write config.json or SpeedyPack"]
SaveOpt --> |No| End(["Done"])
Persist --> End
```

**Diagram sources**
- [AppConfigData.cs:23-77](file://src/SiliconLife.App/Data/AppConfigData.cs#L23-L77)
- [DefaultConfigData.cs (Default):60-104](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L60-L104)
- [DefaultConfigData.cs (Fast):38-61](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L38-L61)

**Section sources**
- [AppConfigData.cs:32-66](file://src/SiliconLife.App/Data/AppConfigData.cs#L32-L66)
- [DefaultConfigData.cs (Default):34-96](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L34-L96)
- [DefaultConfigData.cs (Fast):30-55](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L30-L55)

### System Tray Integration (Fast)
- Tray initialization:
  - Creates a status window and tray icon on Windows/macOS.
  - Skips tray on Linux due to inconsistent desktop environment support.
  - Supports a --no-tray argument to disable tray behavior.
- Auto-open browser:
  - On Linux, the application can auto-open the web UI in a browser.
- Exit handling:
  - Graceful shutdown updates tray status and closes resources.

```mermaid
sequenceDiagram
participant User as "User"
participant App as "Fast Program"
participant Tray as "TrayStatusWindow"
participant Browser as "System Browser"
User->>App : Launch with args
App->>Tray : Create status window
alt Windows/macOS and not --no-tray
App->>Tray : Initialize tray icon
else Linux or --no-tray
App->>Tray : Show status window
App->>Browser : Open http : //localhost : port/
end
User->>Tray : Exit
App->>App : ShutdownAsync()
```

**Diagram sources**
- [Program.cs (Fast):231-290](file://src/SiliconLife.Fast/Program.cs#L231-L290)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)

**Section sources**
- [Program.cs (Fast):231-290](file://src/SiliconLife.Fast/Program.cs#L231-L290)
- [TrayStatusWindow.axaml](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.axaml)
- [TrayStatusWindow.cs](file://src/SiliconLife.Fast/Tray/TrayStatusWindow.cs)

### Monitoring, Logging, and Health Checks
- Logging:
  - Default: Console and filesystem providers.
  - Fast: Speedy logger provider.
- Health checks:
  - No explicit HTTP health endpoint is defined in the referenced files; the web server exposes the UI and APIs but does not include a dedicated /health handler.
- Recommendations:
  - Add a lightweight /health endpoint returning 200 OK when CoreHost and WebHost are running.
  - Integrate structured logs with external log aggregation systems.

```mermaid
graph TB
Logger["Logger Providers"] --> Console["ConsoleLoggerProvider"]
Logger --> FS["FileSystemLoggerProvider"]
Logger --> Speed["SpeedyLoggerProvider"]
Web["WebHost"] --> Routes["Router"]
Routes --> Health["Health Endpoint (recommended)"]
```

**Diagram sources**
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

**Section sources**
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### Containerization Strategies
- Base image:
  - Use a .NET 9 runtime image (e.g., mcr.microsoft.com/dotnet/runtime:9.0).
- Entrypoint:
  - Default profile: run the Default executable.
  - Fast profile: run the Fast executable with optional --no-tray for headless environments.
- Ports:
  - Expose the configured WebPort (default 8080).
- Volumes:
  - Mount persistent volumes for data directories (Default) or ensure SpeedyPack persistence is handled by the container’s writable layer.
- Playwright:
  - Install browser dependencies and run playwright.ps1 during container startup to ensure browser binaries are downloaded and cached.

```mermaid
flowchart TD
Build["Build Artifacts"] --> Image["Container Image"]
Image --> Run["Run Container"]
Run --> Env["Set WebPort, DataDir, AI endpoints"]
Run --> Volume["Mount Persistent Volume"]
Run --> Playwright["Install Browser Binaries"]
```

**Diagram sources**
- [playwright.ps1](file://src/SiliconLife.App/bin/Debug/net9.0/playwright.ps1)

**Section sources**
- [playwright.ps1](file://src/SiliconLife.App/bin/Debug/net9.0/playwright.ps1)
- [DefaultConfigData.cs (Default):34-35](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L34-L35)
- [DefaultConfigData.cs (Fast):30-31](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L30-L31)

### Kubernetes Deployment Patterns
- Deployments:
  - One replica for single-instance desktop-like usage; scale horizontally behind a load balancer for multi-user scenarios.
- Services:
  - ClusterIP service for internal routing; optional LoadBalancer or Ingress for external access.
- ConfigMaps:
  - Store configuration keys (AI endpoints, language, skins) and mount as environment variables or files.
- Secrets:
  - Store sensitive values (e.g., AI credentials) as Kubernetes Secrets.
- Probes:
  - Liveness and readiness probes can target a /health endpoint (recommended).
- PersistentVolumes:
  - Bind mount or use PVCs for data directories (Default) or ensure SpeedyPack writes are durable.

[No sources needed since this section provides general guidance]

### Scaling, Load Balancing, and High Availability
- Horizontal scaling:
  - Run multiple replicas behind a reverse proxy or ingress controller.
  - Use sticky sessions if stateful per-user sessions are required; otherwise, design stateless APIs.
- Load balancing:
  - Use Nginx, HAProxy, or cloud LBs; enable health checks.
- High availability:
  - Multi-zone deployments with persistent storage; implement leader election if needed.
- Stateless design:
  - Keep CoreHost stateless; persist data externally (filesystem or database) and use shared storage or replication.

[No sources needed since this section provides general guidance]

### Maintenance, Backup, and Disaster Recovery
- Backups:
  - Regularly snapshot data directories (Default) or SpeedyPack archives (Fast).
  - Export configuration snapshots (config.json or SpeedyPack).
- Rollbacks:
  - Maintain tagged container images and configuration versions.
- DR:
  - Replicate data across zones; test restore procedures periodically.

[No sources needed since this section provides general guidance]

### CI/CD Pipeline Integration and Release Management
- Build:
  - Restore packages, build projects for net9.0, publish artifacts.
- Test:
  - Unit/integration tests; optionally run headless UI tests.
- Package:
  - Produce executables for Default and Fast profiles; package container images.
- Release:
  - Tag releases; publish container images; manage changelogs.
- Automation:
  - Use GitHub Actions or Azure DevOps to automate build, test, package, and deploy stages.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- Project references:
  - Default and Fast both reference SiliconLife.App and SiliconLife.Common.
  - Fast additionally references SiliconLife.Speedy and SiliconLife.Speedy.Manager.
- Runtime dependencies:
  - .NET 9 SDK and runtime.
  - Avalonia desktop stack for Fast.
  - Playwright for WebView rendering.

```mermaid
graph LR
Default["SiliconLife.Default"] --> App["SiliconLife.App"]
Default --> Common["SiliconLife.Common"]
Fast["SiliconLife.Fast"] --> App
Fast --> Common
Fast --> Speedy["SiliconLife.Speedy"]
Fast --> Manager["SiliconLife.Speedy.Manager"]
```

**Diagram sources**
- [SiliconLife.Default.csproj:3-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L6)
- [SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

**Section sources**
- [SiliconLife.Default.csproj:3-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L6)
- [SiliconLife.Fast.csproj:3-9](file://src/SiliconLife.Fast/SiliconLife.Fast.csproj#L3-L9)

## Performance Considerations
- Security-focused (Default):
  - Filesystem logging and JSON configuration for transparency and auditability.
  - Slower storage I/O compared to SpeedyPack.
- Performance-focused (Fast):
  - SpeedyPack storage and optimized logger reduce latency and improve throughput.
  - Avalonia UI with tray integration for responsive desktop UX.
- Recommendations:
  - Use Fast for interactive desktop workloads.
  - Use Default for environments requiring strict file-based auditing.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Web server fails to start:
  - Verify WebPort is free; check logs for exceptions.
  - Ensure AI endpoints are reachable if AI client initialization depends on them.
- Tray icon missing:
  - Confirm slc.ico exists; Linux skips tray by design.
- Playwright errors:
  - Run playwright.ps1 to install browser dependencies.
- Logs:
  - Default: Console and filesystem logs; Fast: Speedy logs.

**Section sources**
- [Program.cs (Default):281-284](file://src/SiliconLife.Default/Program.cs#L281-L284)
- [Program.cs (Fast):382-391](file://src/SiliconLife.Fast/Program.cs#L382-L391)
- [playwright.ps1](file://src/SiliconLife.App/bin/Debug/net9.0/playwright.ps1)

## Conclusion
This guide outlined deployment strategies for the Silicon Life Collective across desktop and containerized environments. It distinguished between security-focused and performance-optimized profiles, described configuration and logging, and provided recommendations for monitoring, scaling, and CI/CD. For production, pair the Fast desktop profile with container orchestration and robust backup/recovery procedures, and consider adding a dedicated health endpoint for operational visibility.

## Appendices

### System Requirements
- Operating systems:
  - Windows, macOS, Linux desktop environments.
- Hardware:
  - Modern CPU and sufficient RAM for AI client and browser rendering.
- Software:
  - .NET 9 runtime; browser dependencies for WebView.

[No sources needed since this section provides general guidance]

### Environment Configuration Checklist
- Set WebPort and AI endpoints.
- Configure language and skins.
- Persist data directories or SpeedyPack storage.
- Configure logging level and retention.

[No sources needed since this section provides general guidance]