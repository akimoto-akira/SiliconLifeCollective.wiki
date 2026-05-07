# Execution & Development Tools

<cite>
**Referenced Files in This Document**
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [HotReloadTool.cs](file://src/SiliconLife.Common/Tools/HotReloadTool.cs)
- [WebViewBrowserTool.cs](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IWebViewCore.cs](file://src/SiliconLife.Core/WebView/IWebViewCore.cs)
- [PlaywrightWebView.cs](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs)
- [WebViewModels.cs](file://src/SiliconLife.Core/WebView/WebViewModels.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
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
This document explains the execution and development tools that enable secure, dynamic code execution, runtime compilation, development workflow optimization, and browser automation for silicon beings. It covers:
- ExecuteCodeTool for safe, sandboxed code execution with security scanning
- DynamicCompileTool for dynamic compilation, encryption, and activation of silicon beings
- HotReloadTool for self-hosted development and deployment updates
- WebViewBrowserTool for cross-platform browser automation

It also documents the underlying compilation pipeline, security controls, and performance characteristics to help developers integrate and operate these tools safely and efficiently.

## Project Structure
The tools are implemented across two layers:
- Common tools (SiliconLife.Common): ExecuteCodeTool, DynamicCompileTool, HotReloadTool, WebViewBrowserTool
- Core compilation and runtime (SiliconLife.Core): Compilation engines, security scanners, executors, and web view abstractions

```mermaid
graph TB
subgraph "Common Tools"
ECT["ExecuteCodeTool.cs"]
DCT["DynamicCompileTool.cs"]
HRT["HotReloadTool.cs"]
WVT["WebViewBrowserTool.cs"]
end
subgraph "Core Compilation"
DCE["DynamicCompilationExecutor.cs"]
CC["CompilationCore.cs"]
SSL["SecurityScanner.cs"]
DBL["DynamicBeingLoader.cs"]
end
subgraph "Core Runtime"
ITool["ITool.cs"]
TM["ToolManager.cs"]
EXB["ExecutorBase.cs"]
IWC["IWebViewCore.cs"]
PWV["PlaywrightWebView.cs"]
WVM["WebViewModels.cs"]
CH["CoreHost.cs"]
ACL["GlobalACL.cs"]
end
ECT --> DCE
DCT --> DBL
HRT --> CH
WVT --> IWC
IWC --> PWV
DCE --> CC
DCE --> SSL
DBL --> CC
TM --> ITool
CH --> TM
CH --> ACL
```

**Diagram sources**
- [ExecuteCodeTool.cs:1-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L1-L220)
- [DynamicCompileTool.cs:1-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L322)
- [HotReloadTool.cs:1-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L1-L284)
- [WebViewBrowserTool.cs:1-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L1-L425)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [DynamicBeingLoader.cs:1-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L432)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [IWebViewCore.cs:1-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L1-L171)
- [PlaywrightWebView.cs:1-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L1-L463)
- [WebViewModels.cs:1-63](file://src/SiliconLife.Core/WebView/WebViewModels.cs#L1-L63)
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)

**Section sources**
- [ExecuteCodeTool.cs:1-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L1-L220)
- [DynamicCompileTool.cs:1-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L322)
- [HotReloadTool.cs:1-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L1-L284)
- [WebViewBrowserTool.cs:1-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L1-L425)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [DynamicBeingLoader.cs:1-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L432)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [IWebViewCore.cs:1-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L1-L171)
- [PlaywrightWebView.cs:1-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L1-L463)
- [WebViewModels.cs:1-63](file://src/SiliconLife.Core/WebView/WebViewModels.cs#L1-L63)
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)

## Core Components
- ExecuteCodeTool: Compiles and executes C# code with security scanning and timeouts. Wraps user code into a class with an Execute method and runs it inside a compiled assembly.
- DynamicCompileTool: Validates, compiles, encrypts, saves, and activates custom silicon being code; supports preview, self-replace, and activation flows.
- HotReloadTool: Builds the Fast project via dotnet CLI and triggers an external updater to restart the running instance with new binaries.
- WebViewBrowserTool: Provides a unified browser automation interface for navigation, interaction, scripting, screenshots, and session management.

**Section sources**
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [WebViewBrowserTool.cs:25-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L425)

## Architecture Overview
The tools are orchestrated by a central tool manager and leverage a layered compilation and security pipeline.

```mermaid
graph TB
Caller["Silicon Being"]
TM["ToolManager"]
ECT["ExecuteCodeTool"]
DCT["DynamicCompileTool"]
HRT["HotReloadTool"]
WVT["WebViewBrowserTool"]
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SSL["SecurityScanner"]
DBL["DynamicBeingLoader"]
IWC["IWebViewCore"]
PWV["PlaywrightWebView"]
Caller --> TM
TM --> ECT
TM --> DCT
TM --> HRT
TM --> WVT
ECT --> DCE
DCE --> SSL
DCE --> CC
DCT --> DBL
DBL --> CC
WVT --> IWC
IWC --> PWV
```

**Diagram sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [WebViewBrowserTool.cs:25-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L425)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L432)
- [IWebViewCore.cs:20-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L171)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L463)

## Detailed Component Analysis

### ExecuteCodeTool
Purpose:
- Safely compile and execute C# scripts provided by callers with security scanning and execution limits.

Key behaviors:
- Wraps user code into a class with an Execute method
- Delegates compilation to DynamicCompilationExecutor
- Enforces timeouts and captures runtime exceptions
- Returns structured ToolResult with success or failure messages

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant ECT as "ExecuteCodeTool"
participant DCE as "DynamicCompilationExecutor"
participant CC as "CompilationCore"
participant SSL as "SecurityScanner"
Caller->>TM : ExecuteTool("execute_code", params)
TM->>ECT : Execute(...)
ECT->>ECT : Wrap code in class
ECT->>DCE : Compile<T>(wrappedCode, "ScriptExecutor")
DCE->>SSL : Scan(source)
SSL-->>DCE : SecurityScanResult
DCE->>CC : Compile(source, filter)
CC-->>DCE : CompilationResult
DCE-->>ECT : CompilationResult
ECT->>ECT : CreateInstance + Invoke Execute()
ECT-->>TM : ToolResult
TM-->>Caller : Result
```

**Diagram sources**
- [ExecuteCodeTool.cs:81-201](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L81-L201)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

Security and safety:
- Security scanning rejects dangerous patterns (direct IO, process invocation, reflection abuse, unsafe code)
- Assembly references are validated against an allowed list
- Execution runs with a timeout to prevent hangs

Performance:
- Compilation occurs per invocation; consider caching compiled assemblies if repeated executions are frequent

**Section sources**
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### DynamicCompileTool
Purpose:
- Allow silicon beings to compile and manage custom code with optional encryption and activation.

Key actions:
- compile: validate code without saving
- save: compile and encrypt+persist code
- self_replace: compile, save, and immediately replace the caller’s implementation
- activate: load saved code, compile, and replace
- preview_saved: show saved code (truncated)
- clear_saved: delete saved code

```mermaid
flowchart TD
Start(["Action: save/self_replace/activate"]) --> CheckCode["Validate 'code' parameter"]
CheckCode --> Compile["Compile via DynamicBeingLoader.CompileBeing"]
Compile --> CompileOK{"Compilation success?"}
CompileOK --> |No| Fail["Return compilation errors"]
CompileOK --> |Yes| Encrypt["Encrypt code with CodeEncryption"]
Encrypt --> Persist["Persist to BeingCodeFileManager"]
Persist --> Replace{"self_replace or activate?"}
Replace --> |self_replace| ReplaceNow["SiliconBeingManager.ReplaceBeing"]
Replace --> |activate| ReplaceNow
ReplaceNow --> Done(["Success"])
Fail --> Done
```

**Diagram sources**
- [DynamicCompileTool.cs:66-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L322)
- [DynamicBeingLoader.cs:205-234](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L205-L234)

Security and safety:
- Saved code is encrypted with a per-being key
- Activation requires successful compilation and type validation
- Reference validation ensures allowed assemblies only

**Section sources**
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [DynamicBeingLoader.cs:24-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L432)

### HotReloadTool
Purpose:
- Self-hosted development workflow: build the Fast project and restart the running instance with new binaries.

Key actions:
- execute: full build + external updater launch
- build_only: compile only

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant HRT as "HotReloadTool"
participant Dotnet as "dotnet CLI"
participant Updater as "HotReload.exe"
Caller->>TM : ExecuteTool("hot_reload", {"action" : "execute", ...})
TM->>HRT : Execute(...)
HRT->>Dotnet : build project (Debug/Release)
Dotnet-->>HRT : exit code + logs
HRT->>Updater : Launch with source/port args
Updater-->>HRT : started
HRT-->>TM : Success message
TM-->>Caller : Result
```

Operational notes:
- Paths and ports are configurable via parameters
- Build timeout is enforced and kills the process if exceeded
- External updater performs graceful shutdown and restart

**Diagram sources**
- [HotReloadTool.cs:102-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L102-L284)

**Section sources**
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [CoreHost.cs:58-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L169)

### WebViewBrowserTool
Purpose:
- Unified browser automation for silicon beings using Playwright under the hood.

Supported actions:
- open/close, navigate, click, input, scroll, execute_script
- get_page_text, get_screenshot, wait_for_element, get_element_info
- upload_file, get_browser_status, set_timeout, clear_session

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant WVT as "WebViewBrowserTool"
participant IWC as "IWebViewCore"
participant PWV as "PlaywrightWebView"
Caller->>TM : ExecuteTool("webview_browser", {"action" : "navigate","url" : "...","timeout_seconds" : 60})
TM->>WVT : Execute(...)
WVT->>IWC : GetWebView() from DefaultSiliconBeing
IWC-->>WVT : IWebViewCore
WVT->>PWV : NavigateAsync(url)
PWV-->>WVT : Success
WVT-->>TM : ToolResult
TM-->>Caller : Result
```

**Diagram sources**
- [WebViewBrowserTool.cs:137-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L137-L425)
- [IWebViewCore.cs:20-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L171)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L463)

**Section sources**
- [WebViewBrowserTool.cs:25-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L425)
- [IWebViewCore.cs:20-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L171)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L463)
- [WebViewModels.cs:19-63](file://src/SiliconLife.Core/WebView/WebViewModels.cs#L19-L63)

## Dependency Analysis
- ToolManager discovers and invokes tools, converting JSON parameters to native types and recording execution history.
- ExecuteCodeTool and DynamicCompileTool depend on DynamicCompilationExecutor and CompilationCore for Roslyn-based compilation.
- SecurityScanner validates source code and referenced assemblies to enforce allowed patterns and assemblies.
- WebViewBrowserTool depends on IWebViewCore abstraction, implemented by PlaywrightWebView.
- HotReloadTool integrates with CoreHost and relies on external process orchestration.

```mermaid
graph LR
TM["ToolManager"] --> ECT["ExecuteCodeTool"]
TM --> DCT["DynamicCompileTool"]
TM --> HRT["HotReloadTool"]
TM --> WVT["WebViewBrowserTool"]
ECT --> DCE["DynamicCompilationExecutor"]
DCE --> SSL["SecurityScanner"]
DCE --> CC["CompilationCore"]
DCT --> DBL["DynamicBeingLoader"]
DBL --> CC
WVT --> IWC["IWebViewCore"]
IWC --> PWV["PlaywrightWebView"]
HRT --> CH["CoreHost"]
CH --> TM
```

**Diagram sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [WebViewBrowserTool.cs:25-425](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L425)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L432)
- [IWebViewCore.cs:20-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L171)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L463)
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)

**Section sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-432](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L432)
- [IWebViewCore.cs:20-171](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L171)
- [PlaywrightWebView.cs:25-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L463)
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)

## Performance Considerations
- DynamicCompilationExecutor and CompilationCore use Roslyn to compile in-memory; compilation cost increases with code complexity and referenced assemblies. Consider caching frequently used compiled assemblies when repeated execution is expected.
- SecurityScanner performs regex-based pattern matching; keep code concise to minimize scanning overhead.
- WebView operations (navigation, screenshots) are I/O bound; tune timeouts and avoid excessive screenshots to reduce latency.
- HotReloadTool spawns external processes; ensure adequate CPU/memory for build and restart cycles.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation failures:
  - Review errors returned by ToolResult and CompilationResult
  - Verify allowed assembly references and banned patterns flagged by SecurityScanner
- Execution timeouts:
  - Increase timeout parameter for ExecuteCodeTool
  - Simplify long-running operations or split into smaller tasks
- WebView errors:
  - Confirm browser initialization and session state
  - Adjust timeouts and ensure selectors are correct
- Hot reload failures:
  - Check dotnet CLI availability and project path correctness
  - Verify external updater executable and working directory permissions

**Section sources**
- [ExecuteCodeTool.cs:115-201](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L115-L201)
- [DynamicCompilationExecutor.cs:100-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [PlaywrightWebView.cs:316-463](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L316-L463)
- [HotReloadTool.cs:197-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L197-L284)

## Conclusion
These tools provide a robust foundation for secure, dynamic execution, compilation, development workflow automation, and browser integration. By leveraging layered security, controlled compilation, and abstraction boundaries, the system enables silicon beings to safely experiment, iterate, and automate while maintaining operational stability.