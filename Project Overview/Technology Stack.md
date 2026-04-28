# Technology Stack

<cite>
**Referenced Files in This Document**
- [SiliconLife.Common.csproj](file://src/SiliconLife.Common/SiliconLife.Common.csproj)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [SiliconLifeCollective.sln](file://SiliconLifeCollective.sln)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [PlaywrightWebView.cs](file://src/SiliconLife.Default/WebView/PlaywrightWebView.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [README.md](file://README.md)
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
This document describes the technology stack used by Silicon Life Collective. The platform is built on .NET 9.0 and leverages modern C# language features and .NET capabilities to enable dynamic code compilation, web automation, and high-performance JSON processing. The solution consists of three main projects:
- SiliconLife.Common: Shared utilities and abstractions
- SiliconLife.Core: Core business logic and compilation infrastructure
- SiliconLife.Default: Concrete implementations, web server, and runtime host

Key technologies include:
- Microsoft.CodeAnalysis.CSharp for Roslyn-based dynamic compilation
- Microsoft.Playwright for cross-platform web automation
- System.Text.Json for high-performance JSON serialization/deserialization
- A lightweight HTTP server built with System.Net.HttpListener for the web UI

**Section sources**
- [README.md:1-35](file://README.md#L1-L35)

## Project Structure
The repository follows a layered architecture with three projects:
- SiliconLife.Common: Shared abstractions and utilities used by both Core and Default
- SiliconLife.Core: Business logic, compilation engine, and foundational services
- SiliconLife.Default: Application host, web server, concrete implementations, and tooling

```mermaid
graph TB
SLN["Solution<br/>SiliconLifeCollective.sln"]
Common["SiliconLife.Common<br/>Shared utilities"]
Core["SiliconLife.Core<br/>Core logic & compilation"]
Default["SiliconLife.Default<br/>Concrete impls & web server"]
SLN --> Common
SLN --> Core
SLN --> Default
Common --> Core
Default --> Core
Default --> Common
```

**Diagram sources**
- [SiliconLifeCollective.sln:6-12](file://SiliconLifeCollective.sln#L6-L12)

**Section sources**
- [SiliconLife.Common.csproj:1-14](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L14)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [SiliconLifeCollective.sln:6-12](file://SiliconLifeCollective.sln#L6-L12)

## Core Components
- Dynamic compilation engine: Uses Microsoft.CodeAnalysis.CSharp to compile C# code in-memory with configurable references and security scanning
- Web automation: Microsoft.Playwright-backed WebView abstraction for cross-platform browser automation
- JSON processing: System.Text.Json for fast, flexible serialization/deserialization with custom converters
- Web server: Lightweight HTTP server built on System.Net.HttpListener routing requests through a Router

**Section sources**
- [DynamicCompilationExecutor.cs:14-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L14-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Default/WebView/PlaywrightWebView.cs#L25-L463)
- [ConfigDataBaseConverter.cs:25-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L78)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

## Architecture Overview
The application starts from SiliconLife.Default.Program, initializes services, builds a CoreHost, and launches a WebHost. The web server routes requests to controllers and interacts with the runtime and storage systems.

```mermaid
graph TB
Program["Program.Main<br/>SiliconLife.Default"]
CoreHost["CoreHost<br/>Runtime host"]
WebHost["WebHost<br/>HTTP server"]
Router["Router<br/>Request routing"]
Controllers["Controllers<br/>Web API endpoints"]
Services["Services<br/>Chat, Audit, IM, etc."]
Storage["Storage<br/>File system"]
Compiler["Compiler<br/>Roslyn + Security"]
WebView["PlaywrightWebView<br/>Browser automation"]
Program --> CoreHost
Program --> WebHost
WebHost --> Router
Router --> Controllers
Controllers --> Services
Services --> Storage
Services --> Compiler
Services --> WebView
```

**Diagram sources**
- [Program.cs:41-244](file://src/SiliconLife.Default/Program.cs#L41-L244)
- [WebHost.cs:41-147](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L147)

## Detailed Component Analysis

### Dynamic Compilation Engine
The compilation pipeline uses Microsoft.CodeAnalysis.CSharp to parse and emit assemblies in-memory. It supports:
- Security scanning prior to compilation
- Controlled assembly references
- Target-type filtering
- Safe instantiation of compiled types

```mermaid
classDiagram
class DynamicCompilationExecutor {
-ILogger _logger
-CompilationCore _compilationCore
-string[] _allowedAssemblyPaths
+Compile~TBase~(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+CreateInstance(result) object
}
class CompilationCore {
-ILogger _logger
-MetadataReference[] _baseReferences
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object
}
class CompilationResult {
+bool Success
+Type CompiledType
+string[] Errors
+SecurityScanResult SecurityResult
+Assembly GeneratedAssembly
}
DynamicCompilationExecutor --> CompilationCore : "delegates"
DynamicCompilationExecutor --> CompilationResult : "produces"
CompilationCore --> CompilationResult : "produces"
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### Web Automation with Playwright
The WebView abstraction wraps Microsoft.Playwright to provide a unified cross-platform interface for browser automation. It handles initialization, navigation, element interaction, screenshots, downloads, and session persistence.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant WebView as "PlaywrightWebView"
participant PW as "Playwright"
participant Browser as "Browser/Context/Page"
Client->>WebView : NavigateAsync(url)
WebView->>WebView : EnsureInitializedAsync()
WebView->>PW : CreateAsync()
PW-->>WebView : Playwright instance
WebView->>Browser : Launch Chromium (headless)
WebView->>Browser : NewContext + NewPage
WebView->>Browser : Goto(url, WaitUntil=NetworkIdle)
Browser-->>WebView : Ready
WebView-->>Client : Completed
```

**Diagram sources**
- [PlaywrightWebView.cs:316-360](file://src/SiliconLife.Default/WebView/PlaywrightWebView.cs#L316-L360)

**Section sources**
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Default/WebView/PlaywrightWebView.cs#L25-L463)

### JSON Processing Pipeline
System.Text.Json is used extensively for configuration and storage. A custom polymorphic converter enables discriminated union-style deserialization based on a configType field.

```mermaid
flowchart TD
Start(["Deserialize ConfigDataBase"]) --> ReadDoc["Parse JSON document"]
ReadDoc --> GetType["Read 'configType' discriminator"]
GetType --> Lookup{"Known type?"}
Lookup --> |Yes| Deserialize["Deserialize into concrete type"]
Lookup --> |No| ThrowErr["Throw JsonException"]
Deserialize --> End(["Return ConfigDataBase"])
ThrowErr --> End
```

**Diagram sources**
- [ConfigDataBaseConverter.cs:48-67](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L67)

**Section sources**
- [ConfigDataBaseConverter.cs:25-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L78)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

### Web Server Infrastructure
The web server is a minimal HTTP listener that binds to localhost or all interfaces depending on configuration. Requests are routed through a Router to controller handlers.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Listener as "HttpListener"
participant Router as "Router"
participant Handler as "Controller Action"
Client->>Listener : HTTP Request
Listener->>Router : GetContext()
Router->>Handler : Route and Invoke
Handler-->>Router : Response
Router-->>Listener : Write response
Listener-->>Client : HTTP Response
```

**Diagram sources**
- [WebHost.cs:41-147](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L147)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

## Dependency Analysis
- Target frameworks: All projects target net9.0
- Microsoft.CodeAnalysis.CSharp: Used in SiliconLife.Core and referenced by SiliconLife.Default
- Microsoft.Playwright: Referenced by SiliconLife.Default
- ImplicitUsings and Nullable are enabled across projects
- Solution configuration supports Debug/Release and multiple architectures

```mermaid
graph LR
Common["SiliconLife.Common.csproj"]
Core["SiliconLife.Core.csproj"]
Default["SiliconLife.Default.csproj"]
Common --> Core
Default --> Core
Default --> Common
```

**Diagram sources**
- [SiliconLife.Common.csproj:9-11](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L9-L11)
- [SiliconLife.Core.csproj:10](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L10)
- [SiliconLife.Default.csproj:4-6](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L4-L6)

**Section sources**
- [SiliconLife.Common.csproj:1-14](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L1-L14)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [SiliconLifeCollective.sln:15-60](file://SiliconLifeCollective.sln#L15-L60)

## Performance Considerations
- Dynamic compilation emits optimized assemblies and loads them into memory; avoid excessive recompilations
- Use targeted assembly references to minimize compilation overhead
- Prefer streaming JSON for large payloads; the storage layer writes single-line JSON records
- Playwright browser instances are reused per being; dispose resources properly to prevent leaks
- The HTTP listener is lightweight but not intended for production-scale traffic; consider hosting behind a reverse proxy if scaling is required

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Port binding failures: The web server requires administrator privileges or reserved prefixes; the listener logs actionable guidance
- Playwright browser installation: On first run, the WebView attempts to install Chromium; ensure PowerShell execution policy allows scripts and verify the install script path
- Compilation errors: Review diagnostics returned by the compilation result; ensure only allowed references are used
- JSON deserialization: Missing or unknown configType will cause exceptions; ensure registration of concrete types before deserialization

**Section sources**
- [WebHost.cs:55-60](file://src/SiliconLife.Default/Web/WebHost.cs#L55-L60)
- [PlaywrightWebView.cs:365-433](file://src/SiliconLife.Default/WebView/PlaywrightWebView.cs#L365-L433)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [ConfigDataBaseConverter.cs:53-66](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L53-L66)

## Conclusion
Silicon Life Collective leverages .NET 9.0 to deliver a robust, extensible platform for multi-agent collaboration. The combination of Roslyn-based dynamic compilation, Playwright-powered web automation, and System.Text.Json ensures high performance and flexibility. The layered project structure promotes separation of concerns and maintainability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Version Compatibility and Upgrade Paths
- Target framework: net9.0 across all projects
- Microsoft.CodeAnalysis.CSharp: Version 4.13.0 in SiliconLife.Core and SiliconLife.Default
- Microsoft.Playwright: Version 1.40.0 in SiliconLife.Default
- ASP.NET Core: Not used in this repository; the web server is implemented with System.Net.HttpListener

Upgrade guidance:
- When upgrading to future .NET versions, verify Roslyn APIs and Playwright compatibility
- Keep Microsoft.CodeAnalysis.CSharp aligned with the target language version (C# 13 is used)
- Review Playwright release notes for breaking changes in browser automation APIs

**Section sources**
- [SiliconLife.Common.csproj:4](file://src/SiliconLife.Common/SiliconLife.Common.csproj#L4)
- [SiliconLife.Core.csproj:4](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L4)
- [SiliconLife.Default.csproj:15](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L15)
- [SiliconLife.Core.csproj:10](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L10)
- [SiliconLife.Default.csproj:10](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L10)