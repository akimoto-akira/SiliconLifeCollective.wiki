# Web View and Browser Tool

<cite>
**Referenced Files in This Document**
- [IWebViewCore.cs](file://src/SiliconLife.Core/WebView/IWebViewCore.cs)
- [WebViewModels.cs](file://src/SiliconLife.Core/WebView/WebViewModels.cs)
- [PlaywrightWebView.cs](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs)
- [WebViewBrowserTool.cs](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [architecture.md](file://docs/en/architecture.md)
- [web-ui-guide.md](file://docs/en/web-ui-guide.md)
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
This document describes the WebViewBrowserTool that enables silicon beings to interact with web content and automate browser operations. It covers web page rendering capabilities, DOM manipulation features, and browser automation functions. It also documents navigation patterns, content extraction methods, interactive element handling, security considerations, integration with the broader web interface system, and performance optimization strategies.

## Project Structure
The WebView system is composed of:
- A core abstraction (IWebViewCore) that defines cross-platform browser operations
- A Playwright-backed implementation (PlaywrightWebView) that provides concrete browser automation
- A tool wrapper (WebViewBrowserTool) that exposes a standardized action interface for silicon beings
- A per-being integration (DefaultSiliconBeing) that lazily creates and manages the browser instance
- A service locator mechanism that supplies the WebView factory to silicon beings

```mermaid
graph TB
subgraph "Core Abstraction"
IWC["IWebViewCore"]
end
subgraph "Implementation"
PWV["PlaywrightWebView"]
end
subgraph "Tool Layer"
WBT["WebViewBrowserTool"]
end
subgraph "Integration"
DSB["DefaultSiliconBeing"]
SL["ServiceLocator"]
end
IWC --> PWV
WBT --> DSB
DSB --> SL
SL --> PWV
```

**Diagram sources**
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)
- [PlaywrightWebView.cs:25-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L462)
- [WebViewBrowserTool.cs:25-424](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L424)
- [DefaultSiliconBeing.cs:644-671](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L671)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

**Section sources**
- [IWebViewCore.cs:14-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L14-L170)
- [PlaywrightWebView.cs:19-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L19-L462)
- [WebViewBrowserTool.cs:19-424](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L19-L424)
- [DefaultSiliconBeing.cs:644-671](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L671)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

## Core Components
- IWebViewCore: Defines the cross-platform contract for browser operations including navigation, DOM interaction, script execution, content retrieval, element inspection, file operations, timeouts, and session management.
- PlaywrightWebView: Implements IWebViewCore using Playwright, providing headless Chromium automation with robust element waiting, screenshot capture, downloads, and session persistence.
- WebViewBrowserTool: Exposes a standardized tool interface for silicon beings to perform browser actions such as open/close, navigate, click, input, scroll, execute_script, get_page_text, get_screenshot, wait_for_element, get_element_info, upload_file, get_browser_status, set_timeout, and clear_session.
- DefaultSiliconBeing: Integrates browser lifecycle with each silicon being, creating a per-being browser instance on demand and cleaning it up when requested.
- ServiceLocator: Supplies the WebView factory to DefaultSiliconBeing, enabling lazy instantiation of browser instances.

Key capabilities:
- Navigation: Navigate, go back, go forward, refresh
- DOM interaction: Click, input, hover, scroll
- Scripting: Execute arbitrary JavaScript and call functions
- Content extraction: Get page text, HTML, element text, element info
- Screenshotting: Full-page or clipped region screenshots in PNG/JPEG
- Element waiting: Wait for element appearance, animations, and style changes
- File operations: Upload files and download files via browser downloads
- State management: Set timeouts, clear sessions, get status

**Section sources**
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)
- [PlaywrightWebView.cs:46-300](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L46-L300)
- [WebViewBrowserTool.cs:25-191](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L191)
- [DefaultSiliconBeing.cs:644-671](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L671)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

## Architecture Overview
The WebView system follows a layered design:
- Tool layer: WebViewBrowserTool translates high-level actions into browser operations
- Integration layer: DefaultSiliconBeing manages per-being browser instances
- Implementation layer: PlaywrightWebView encapsulates Playwright operations
- Contract layer: IWebViewCore defines the interface for portability

```mermaid
classDiagram
class IWebViewCore {
+bool IsOpen
+string CurrentUrl
+string PageTitle
+bool IsLoading
+NavigateAsync(url)
+GoBackAsync()
+GoForwardAsync()
+RefreshAsync()
+ClickAsync(selector)
+InputAsync(selector, text)
+ScrollAsync(x, y)
+HoverAsync(selector)
+ExecuteScriptAsync(script)
+ExecuteFunctionAsync(name, args)
+GetPageTextAsync()
+GetHtmlAsync()
+GetScreenshotAsync(options)
+GetElementInfoAsync(selector)
+GetElementTextAsync(selector)
+WaitForElementAsync(selector, timeoutMs)
+WaitForAnimationAsync(selector, timeoutMs)
+WaitForStyleAsync(selector, property, value, timeoutMs)
+UploadFileAsync(selector, filePath)
+DownloadFileAsync(url, savePath)
+SetTimeout(timeoutSeconds)
+ClearSessionAsync()
+GetStatus() BrowserStatus
}
class PlaywrightWebView {
-IBrowser _browser
-IPage _page
-DefaultSiliconBeing _being
-int _timeoutSeconds
-DateTime _lastOperationTime
+EnsureInitializedAsync()
+InstallBrowsersIfNeeded()
+GetSessionStoragePath()
}
class WebViewBrowserTool {
+string Name
+string Description
+GetDisplayName(language)
+GetParameterSchema()
+Execute(callerId, parameters)
}
class DefaultSiliconBeing {
-IWebViewCore _webView
+GetWebView()
+CloseWebView()
}
class ServiceLocator {
+Func<SiliconBeingBase, object> WebViewFactory
}
IWebViewCore <|.. PlaywrightWebView
WebViewBrowserTool --> DefaultSiliconBeing : "uses"
DefaultSiliconBeing --> ServiceLocator : "resolves factory"
DefaultSiliconBeing --> IWebViewCore : "holds"
PlaywrightWebView --> DefaultSiliconBeing : "owns"
```

**Diagram sources**
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)
- [PlaywrightWebView.cs:25-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L462)
- [WebViewBrowserTool.cs:25-424](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L424)
- [DefaultSiliconBeing.cs:644-671](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L671)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

## Detailed Component Analysis

### IWebViewCore: Cross-Platform Browser Contract
IWebViewCore defines a comprehensive set of browser operations:
- Navigation: Navigate, GoBack, GoForward, Refresh
- Interaction: Click, Input, Scroll, Hover
- Scripting: ExecuteScript, ExecuteFunction
- Content retrieval: GetPageText, GetHtml, GetScreenshot
- Element operations: GetElementInfo, GetElementText, WaitForElement, WaitForAnimation, WaitForStyle
- File operations: UploadFile, DownloadFile
- State management: SetTimeout, ClearSession, GetStatus

These methods are designed to be platform-agnostic while enabling rich automation scenarios.

**Section sources**
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)

### PlaywrightWebView: Headless Chromium Automation
PlaywrightWebView implements IWebViewCore using Playwright:
- Lazy initialization: Creates browser context and page on first use
- Headless mode: Runs Chromium without a visible UI
- Robust waits: Network idle on navigation, explicit element waits
- Session persistence: Loads browser state from per-being storage
- Screenshotting: Supports full-page and clipped regions, PNG/JPEG
- Downloads: Captures downloads and saves to disk
- Timeouts: Centralized timeout management

Initialization flow:
- Ensures Playwright browsers are installed (first-run auto-install)
- Launches Chromium with headless and sandbox arguments
- Creates a new browser context and page
- Applies default timeout and optional session storage

```mermaid
sequenceDiagram
participant Being as "DefaultSiliconBeing"
participant Factory as "ServiceLocator.WebViewFactory"
participant Impl as "PlaywrightWebView"
participant PW as "Playwright"
Being->>Factory : Resolve factory
Factory-->>Being : Factory delegate
Being->>Impl : Instantiate with being
Impl->>PW : CreateAsync()
PW-->>Impl : Playwright instance
Impl->>PW : Chromium.LaunchAsync(headless=true)
PW-->>Impl : IBrowser
Impl->>PW : NewContextAsync(storageStatePath?)
PW-->>Impl : IBrowserContext
Impl->>PW : NewPageAsync()
PW-->>Impl : IPage
Impl->>Impl : Set default timeout
```

**Diagram sources**
- [PlaywrightWebView.cs:316-360](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L316-L360)

**Section sources**
- [PlaywrightWebView.cs:25-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L462)

### WebViewBrowserTool: Standardized Tool Interface
WebViewBrowserTool provides a standardized action interface for silicon beings:
- Actions: open, close, navigate, click, input, scroll, execute_script, get_page_text, get_screenshot, wait_for_element, get_element_info, upload_file, get_browser_status, set_timeout, clear_session
- Parameter validation: Strict schema enforcement for each action
- Caller isolation: Validates caller identity and restricts to DefaultSiliconBeing
- Result formatting: Returns ToolResult with success or failure messages

Action-specific behaviors:
- open/close: Manage browser lifecycle
- navigate: Validates URL and navigates to target page
- click/input: Targets elements via CSS selectors
- execute_script: Runs JavaScript and returns evaluation result
- get_page_text/get_html: Extracts textual or HTML content
- get_screenshot: Captures screenshot and persists to being’s directory
- wait_for_element: Waits for element presence with configurable timeout
- get_element_info: Inspects tag, text, visibility, enabled state, and attributes
- upload_file: Uploads local files to input elements
- get_browser_status: Reports browser state and timing
- set_timeout: Adjusts operation timeouts
- clear_session: Closes browser and cleans up resources

```mermaid
flowchart TD
Start(["Tool Execute"]) --> Validate["Validate 'action' parameter"]
Validate --> CheckCaller["Resolve caller and cast to DefaultSiliconBeing"]
CheckCaller --> Dispatch{"Action type?"}
Dispatch --> |navigate| Nav["Validate URL<br/>NavigateAsync(url)"]
Dispatch --> |click| Click["Validate selector<br/>ClickAsync(selector)"]
Dispatch --> |input| Inp["Validate selector and text<br/>InputAsync(selector, text)"]
Dispatch --> |execute_script| Script["Validate script<br/>ExecuteScriptAsync(script)"]
Dispatch --> |get_page_text| PgTxt["GetPageTextAsync()"]
Dispatch --> |get_screenshot| Shot["Build ScreenshotOptions<br/>GetScreenshotAsync(options)"]
Dispatch --> |wait_for_element| Wait["Validate selector and timeout<br/>WaitForElementAsync(selector, timeoutMs)"]
Dispatch --> |get_element_info| Elem["Validate selector<br/>GetElementInfoAsync(selector)"]
Dispatch --> |upload_file| Up["Validate selector and file_path<br/>UploadFileAsync(selector, filePath)"]
Dispatch --> |get_browser_status| Status["GetStatus()"]
Dispatch --> |set_timeout| Tmo["SetTimeout(timeoutSeconds)"]
Dispatch --> |clear_session| Clr["ClearSessionAsync()"]
Dispatch --> |open/close| OpenClose["Open/Close browser"]
Nav --> Done(["Return ToolResult"])
Click --> Done
Inp --> Done
Script --> Done
PgTxt --> Done
Shot --> Done
Wait --> Done
Elem --> Done
Up --> Done
Status --> Done
Tmo --> Done
Clr --> Done
OpenClose --> Done
```

**Diagram sources**
- [WebViewBrowserTool.cs:137-191](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L137-L191)
- [WebViewBrowserTool.cs:205-423](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L205-L423)

**Section sources**
- [WebViewBrowserTool.cs:25-424](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L25-L424)

### DefaultSiliconBeing: Per-Being Browser Lifecycle
DefaultSiliconBeing integrates browser lifecycle with each silicon being:
- Lazy creation: GetWebView() instantiates the browser only when needed
- Factory resolution: Uses ServiceLocator.WebViewFactory to create IWebViewCore
- Cleanup: CloseWebView() disposes the browser instance
- Isolation: Each being maintains its own browser instance and session storage

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Being as "DefaultSiliconBeing"
participant Factory as "ServiceLocator.WebViewFactory"
participant Impl as "IWebViewCore"
Caller->>Being : GetWebView()
alt _webView is null
Being->>Factory : Resolve factory
Factory-->>Being : Factory delegate
Being->>Impl : Construct with being
Being->>Being : Store _webView
else _webView exists
Being-->>Caller : Return _webView
end
Caller-->>Caller : Use IWebViewCore methods
```

**Diagram sources**
- [DefaultSiliconBeing.cs:644-657](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L657)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

**Section sources**
- [DefaultSiliconBeing.cs:644-671](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L671)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)

### Data Models and Options
The system defines several data models for status reporting and configuration:
- BrowserStatus: Encapsulates browser state including open status, current URL, page title, loading state, last operation time, timeout setting, and session ID
- ElementInfo: Captures element tag name, text content, attributes dictionary, visibility, and enabled state
- ScreenshotOptions: Controls format (PNG/JPEG), clipping region (X, Y, Width, Height), and full-page capture
- ScreenshotFormat: Enumerates supported image formats

```mermaid
classDiagram
class BrowserStatus {
+bool IsOpen
+string CurrentUrl
+string PageTitle
+bool IsLoading
+DateTime LastOperationTime
+int TimeoutSetting
+string SessionId
}
class ElementInfo {
+string TagName
+string Text
+Dictionary~string,string~ Attributes
+bool IsVisible
+bool IsEnabled
}
class ScreenshotOptions {
+ScreenshotFormat Format
+int X
+int Y
+int Width
+int Height
+bool FullPage
}
class ScreenshotFormat {
<<enumeration>>
Png
Jpeg
}
```

**Diagram sources**
- [WebViewModels.cs:19-62](file://src/SiliconLife.Core/WebView/WebViewModels.cs#L19-L62)

**Section sources**
- [WebViewModels.cs:19-62](file://src/SiliconLife.Core/WebView/WebViewModels.cs#L19-L62)

## Dependency Analysis
The WebView system exhibits clean separation of concerns:
- WebViewBrowserTool depends on DefaultSiliconBeing for browser access
- DefaultSiliconBeing depends on ServiceLocator for WebView factory resolution
- PlaywrightWebView implements IWebViewCore and depends on Playwright runtime
- IWebViewCore decouples tooling from implementation specifics

```mermaid
graph LR
WBT["WebViewBrowserTool"] --> DSB["DefaultSiliconBeing"]
DSB --> SL["ServiceLocator"]
SL --> PWV["PlaywrightWebView"]
PWV --> IWC["IWebViewCore"]
WBT --> IWC
```

**Diagram sources**
- [WebViewBrowserTool.cs:137-191](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L137-L191)
- [DefaultSiliconBeing.cs:644-657](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L657)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)
- [PlaywrightWebView.cs:25-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L462)
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)

**Section sources**
- [WebViewBrowserTool.cs:137-191](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L137-L191)
- [DefaultSiliconBeing.cs:644-657](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L644-L657)
- [ServiceLocator.cs:69-70](file://src/SiliconLife.Core/ServiceLocator.cs#L69-L70)
- [PlaywrightWebView.cs:25-462](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L25-L462)
- [IWebViewCore.cs:20-170](file://src/SiliconLife.Core/WebView/IWebViewCore.cs#L20-L170)

## Performance Considerations
- Headless operation: Chromium runs without a UI, reducing overhead and enabling background automation
- Lazy initialization: Browser instances are created only when needed, minimizing resource usage
- Timeout management: Centralized SetTimeout allows tuning for slow pages or heavy scripts
- Network idle waits: Navigation waits for network idle to ensure content readiness
- Efficient element waits: Explicit waits avoid polling and reduce CPU usage
- Screenshot optimization: Optional clipping reduces memory and I/O overhead
- Session persistence: Reusing state avoids repeated logins and re-authentication
- First-run installation: Auto-installation occurs once, subsequent runs are fast

Best practices:
- Use wait_for_element for dynamic content to avoid race conditions
- Prefer clipped screenshots for large pages
- Tune timeouts based on page complexity
- Clear sessions periodically to free memory
- Avoid excessive concurrent browser operations

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid action parameters: The tool validates required parameters and returns descriptive failures
- Caller identity: Only DefaultSiliconBeing instances are supported; ensure the caller is properly identified
- Browser initialization failures: First-run installation requires PowerShell execution policy adjustments; ensure the install script is present and executable
- Timeout exceeded: Increase timeout via set_timeout for slow networks or heavy pages
- Element not found: Use wait_for_element before interacting with elements
- Download failures: Verify URL validity and ensure download events are captured
- Resource cleanup: Use clear_session to dispose browser resources when finished

Operational tips:
- Monitor browser status with get_browser_status to track state and timing
- Persist screenshots to diagnose rendering issues
- Use get_page_text and get_html for content analysis and debugging

**Section sources**
- [WebViewBrowserTool.cs:137-191](file://src/SiliconLife.Common/Tools/WebViewBrowserTool.cs#L137-L191)
- [PlaywrightWebView.cs:365-433](file://src/SiliconLife.Common/WebView/PlaywrightWebView.cs#L365-L433)

## Conclusion
The WebViewBrowserTool provides a robust, standardized interface for silicon beings to automate browser interactions. Through IWebViewCore, PlaywrightWebView, and DefaultSiliconBeing integration, it delivers reliable navigation, DOM manipulation, content extraction, and session management. The system emphasizes security, isolation, and performance, making it suitable for autonomous web automation scenarios.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Integration with the Web Interface System
The WebView system operates independently of the Web UI but complements it:
- The Web UI provides human-facing dashboards and controls
- Tools like WebViewBrowserTool enable automated browser operations
- Both share underlying services such as logging, configuration, and permission systems

**Section sources**
- [architecture.md:482-492](file://docs/en/architecture.md#L482-L492)
- [web-ui-guide.md:1-538](file://docs/en/web-ui-guide.md#L1-L538)

### Example Workflows
- Web scraping: navigate to target page, wait_for_element for content, get_page_text/get_html, optionally take screenshots
- Form submission: navigate to form page, input field values, click submit button, wait_for_element for confirmation
- Content analysis: extract page text, run JavaScript to compute metrics, persist results

[No sources needed since this section provides general guidance]