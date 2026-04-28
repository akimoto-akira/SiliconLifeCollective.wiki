# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/README.md](file://docs/en/README.md)
- [docs/en/architecture.md](file://docs/en/architecture.md)
- [src/SiliconLife.Core/README.md](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [src/SiliconLife.Default/README.md](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [src/SiliconLife.Core/Runtime/CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [src/SiliconLife.Core/Runtime/MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [src/SiliconLife.Core/Tools/ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [src/SiliconLife.Core/AI/ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [src/SiliconLife.Core/Security/PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [src/SiliconLife.Default/Program.cs](file://src/SiliconLife.Default/Program.cs)
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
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
Silicon Life Collective is a .NET 9 multi-agent collaboration platform where AI agents—called Silicon Beings—can self-evolve through Roslyn dynamic compilation. The platform enables autonomous AI entities with distinct personalities, persistent memory, and the ability to improve themselves by rewriting their own behavior at runtime. It emphasizes secure, auditable operations, hot-swappable behaviors, and a flexible web-based management interface.

Key positioning:
- Autonomous AI agents with personality-driven behavior (via soul files)
- Self-improvement via dynamic compilation and hot-swapping
- Strong permission and security model with layered validation
- Multi-agent orchestration with time-sliced fairness
- Rich tool ecosystem and knowledge graph for extended capabilities

## Project Structure
The repository is organized into:
- src/SiliconLife.Core: Core framework, interfaces, runtime, AI, tools, security, and compilation
- src/SiliconLife.Default: Default implementations, web UI, controllers, and application entry point
- docs: Multi-language documentation (architecture, guides, API references)

```mermaid
graph TB
subgraph "Core Framework (SiliconLife.Core)"
CoreProj["SiliconLife.Core.csproj"]
Runtime["Runtime<br/>CoreHost, MainLoop"]
SiliconBeing["SiliconBeing<br/>SiliconBeingBase"]
AI["AI<br/>ContextManager, IAIClient"]
Tools["Tools<br/>ToolManager, ITool"]
Security["Security<br/>PermissionManager"]
Compilation["Compilation<br/>DynamicCompilationExecutor, DynamicBeingLoader"]
end
subgraph "Default Implementation (SiliconLife.Default)"
DefaultProj["SiliconLife.Default.csproj"]
Program["Program.cs<br/>entry point"]
Web["Web UI<br/>WebHost, Controllers"]
DefaultBeing["DefaultSiliconBeing"]
ToolsImpl["Built-in Tools<br/>DynamicCompileTool"]
end
CoreProj --> DefaultProj
DefaultProj --> Program
Program --> Runtime
Program --> Web
Runtime --> SiliconBeing
SiliconBeing --> AI
SiliconBeing --> Tools
SiliconBeing --> Security
SiliconBeing --> Compilation
DefaultBeing --> SiliconBeing
ToolsImpl --> Tools
```

**Diagram sources**
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [src/SiliconLife.Core/Runtime/MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [src/SiliconLife.Core/AI/ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [src/SiliconLife.Core/Tools/ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [src/SiliconLife.Default/Program.cs:24-328](file://src/SiliconLife.Default/Program.cs#L24-L328)
- [src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs:25-669](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L25-L669)
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs:20-267](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L20-L267)

**Section sources**
- [README.md:1-35](file://README.md#L1-L35)
- [docs/en/README.md:60-119](file://docs/en/README.md#L60-L119)
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)

## Core Components
- Silicon Beings: Autonomous agents with personality (soul file), memory, tasks, timers, and tools. Base class defines identity, AI client binding, and the Tick lifecycle hook.
- Runtime: Centralized MainLoop with watchdog and circuit breakers, plus CoreHost for service registration and startup/shutdown.
- AI and Brain: ContextManager orchestrates perception (history), thinking (AI calls), acting (tool execution), speaking (responses), and remembering (chat persistence).
- Tools: Extensible tool system with reflection-based discovery and execution, parameter conversion, and memory recording.
- Security: Five-level permission chain (frequency cache → callback → curator ask handler → global ACL → default deny) with audit logging.
- Compilation: Roslyn-based dynamic compilation with security scanning and encryption for hot-swapping behaviors and permission callbacks.

**Section sources**
- [docs/en/README.md:7-46](file://docs/en/README.md#L7-L46)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [src/SiliconLife.Core/Runtime/MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [src/SiliconLife.Core/AI/ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [src/SiliconLife.Core/Tools/ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

## Architecture Overview
High-level system architecture:
- Core Host assembles services and starts Main Loop
- Main Loop schedules Silicon Being Manager, which proxies all beings
- Each Silicon Being encapsulates Body (DefaultSiliconBeing) and Brain (ContextManager)
- AI clients (Ollama, DashScope) integrate via IAIClient
- Tools execute through ToolManager with permission gating
- Dynamic compilation enables hot-swapping of behaviors and permission callbacks

```mermaid
graph TB
CoreHost["CoreHost<br/>service registration"] --> MainLoop["MainLoop<br/>watchdog + circuit breaker"]
MainLoop --> BeingMgr["SiliconBeingManager<br/>proxy for all beings"]
BeingMgr --> Being["SiliconBeingBase<br/>identity + Tick"]
Being --> DefaultBeing["DefaultSiliconBeing<br/>Body: triggers + orchestration"]
Being --> Brain["ContextManager<br/>Brain: think/act/speak/memorize"]
Brain --> AIClient["IAIClient<br/>Ollama/DashScope"]
Brain --> ToolMgr["ToolManager<br/>tool discovery + execution"]
ToolMgr --> Security["PermissionManager<br/>5-level chain"]
Being -. hot-swap .-> Loader["DynamicBeingLoader<br/>load/save compiled code"]
Loader -. compile .-> Roslyn["DynamicCompilationExecutor<br/>Roslyn + security scan"]
```

**Diagram sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [src/SiliconLife.Core/Runtime/MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs:25-669](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L25-L669)
- [src/SiliconLife.Core/AI/ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [src/SiliconLife.Core/Tools/ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

**Section sources**
- [docs/en/architecture.md:66-115](file://docs/en/architecture.md#L66-L115)
- [docs/en/README.md:121-134](file://docs/en/README.md#L121-L134)

## Detailed Component Analysis

### Silicon Beings and Personality Management
- Identity and lifecycle: Each Silicon Being has a unique GUID, name, and soul file that defines personality and behavior patterns.
- Body-Brain architecture: DefaultSiliconBeing (Body) detects triggers and orchestrates ContextManager (Brain) for AI reasoning and tool execution.
- Hot-swapping: DynamicBeingLoader loads encrypted custom code and replaces a being’s implementation safely; DynamicCompileTool exposes actions to compile, save, preview, and activate new behaviors.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+bool IsCurator
+bool IsCustomCompiled
+string CustomTypeName
+void Tick(TimeSpan)
}
class DefaultSiliconBeing {
+bool IsIdle
+void Tick(TimeSpan)
+void SaveState()
+bool LoadState()
+IWebViewCore GetWebView()
+void CloseWebView()
}
class ContextManager {
+bool HasWork
+AIResponse ThinkOnChat()
+Task~AIResponse~ ThinkOnChatStreamAsync()
+AIResponse ThinkOnTask(TaskItem)
+AIResponse ThinkOnTimerStep(TimerItem)
+AIResponse ThinkOnMemoryCompress(...)
}
SiliconBeingBase <|-- DefaultSiliconBeing
DefaultSiliconBeing --> ContextManager : "orchestrates"
```

**Diagram sources**
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs:25-669](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L25-L669)
- [src/SiliconLife.Core/AI/ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)

**Section sources**
- [docs/en/architecture.md:9-27](file://docs/en/architecture.md#L9-L27)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs:25-669](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L25-L669)

### Dynamic Compilation and Self-Evolution
- Security-first compilation: DynamicCompilationExecutor performs security scanning and validates assembly references before delegating to Roslyn.
- Hot-swapping: DynamicBeingLoader decrypts and compiles custom code, validates references, and persists encrypted code; ReplaceBeing migrates state and activates new implementation.
- Stealth channel: Custom permission callbacks can be compiled and injected independently.

```mermaid
sequenceDiagram
participant Curator as "Silicon Being (Curator)"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Manager as "SiliconBeingManager"
participant Roslyn as "DynamicCompilationExecutor"
Curator->>Tool : "action=self_replace, code=..."
Tool->>Loader : "CompileBeing(code, beingId)"
Loader->>Roslyn : "Compile<TBase>(sourceCode)"
Roslyn-->>Loader : "CompilationResult"
Loader->>Loader : "SaveBeingCode(encrypted)"
Loader-->>Tool : "Success"
Tool->>Manager : "ReplaceBeing(beingId, compiledType)"
Manager-->>Curator : "Hot-swapped successfully"
```

**Diagram sources**
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs:20-267](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L20-L267)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

**Section sources**
- [docs/en/architecture.md:336-350](file://docs/en/architecture.md#L336-L350)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

### AI Reasoning and Tool Execution Loop
- ContextManager builds AI requests with system prompts, memory context, and tool definitions.
- Tool call loop: AI returns tool calls → ToolManager executes tools → Results fed back → Continue until pure text response.
- Streaming support with cancellation and token usage tracking.

```mermaid
flowchart TD
Start(["Begin Tick"]) --> LoadCtx["Load history + memory context"]
LoadCtx --> BuildReq["Build AIRequest with tools"]
BuildReq --> AI["IAIClient.Chat/ChatAsync"]
AI --> HasToolCalls{"Has tool calls?"}
HasToolCalls --> |Yes| ExecTools["Execute tools via ToolManager"]
ExecTools --> Persist["Persist tool results"]
Persist --> AI
HasToolCalls --> |No| Speak["Add assistant message to chat"]
Speak --> End(["Commit read + finish"])
```

**Diagram sources**
- [src/SiliconLife.Core/AI/ContextManager.cs:564-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L753)
- [src/SiliconLife.Core/Tools/ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)

**Section sources**
- [docs/en/architecture.md:218-300](file://docs/en/architecture.md#L218-L300)
- [src/SiliconLife.Core/AI/ContextManager.cs:564-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L753)
- [src/SiliconLife.Core/Tools/ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)

### Permission and Security Model
- Five-level chain: UserFrequencyCache → IPermissionCallback → Curator Ask Handler → Global ACL → Default Deny.
- Audit logging for all decisions; permission evaluation without prompting; ask handler for interactive approvals.

```mermaid
flowchart TD
Req["Permission Request"] --> Cache["UserFrequencyCache"]
Cache --> |Allowed/Denied| Done["Decision"]
Cache --> |AskUser| Callback["IPermissionCallback"]
Callback --> |Allowed/Denied| Done
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler"]
Ask --> Done
Curator --> |No| Global["GlobalACL"]
Global --> Done
```

**Diagram sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [docs/en/architecture.md:135-141](file://docs/en/architecture.md#L135-L141)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### Runtime and Scheduling
- MainLoop runs on a dedicated thread with watchdog and circuit breakers; schedules TickObjects and SiliconBeingManager.
- SiliconBeingManager proxies beings and ensures fairness; each being executes one round per tick.

```mermaid
sequenceDiagram
participant Main as "MainLoop"
participant Watchdog as "Watchdog Thread"
participant Manager as "SiliconBeingManager"
participant Being as "SiliconBeingBase"
Main->>Main : "ExecuteTick(deltaTime)"
Main->>Manager : "Tick(deltaTime)"
Manager->>Being : "Tick(deltaTime) (wrapped thread)"
alt Timeout
Being-->>Manager : "Timeout"
Manager->>Manager : "Circuit breaker cooldown"
else Success
Being-->>Manager : "Completed"
end
Watchdog->>Main : "Heartbeat check"
```

**Diagram sources**
- [src/SiliconLife.Core/Runtime/MainLoop.cs:172-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L375)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)

**Section sources**
- [docs/en/architecture.md:29-63](file://docs/en/architecture.md#L29-L63)
- [src/SiliconLife.Core/Runtime/MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)

## Dependency Analysis
- SiliconLife.Core depends on Microsoft.CodeAnalysis.CSharp for Roslyn-based compilation.
- SiliconLife.Default references SiliconLife.Core and SiliconLife.Common, adds Playwright for WebView, and defines the application entry point.
- Program.cs wires up services (storage, chat, audit, knowledge, ACL, managers) and starts CoreHost and WebHost.

```mermaid
graph LR
SL_Default["SiliconLife.Default.csproj"] --> SL_Core["SiliconLife.Core.csproj"]
SL_Common["SiliconLife.Common.csproj"] --> SL_Default
SL_Default --> ProgramCS["Program.cs"]
SL_Default --> Web["WebHost + Controllers"]
SL_Core --> Runtime["CoreHost, MainLoop"]
SL_Core --> SiliconBeing["SiliconBeingBase"]
SL_Core --> AI["ContextManager"]
SL_Core --> Tools["ToolManager"]
SL_Core --> Security["PermissionManager"]
SL_Core --> Compilation["DynamicCompilationExecutor, DynamicBeingLoader"]
```

**Diagram sources**
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [src/SiliconLife.Default/Program.cs:116-130](file://src/SiliconLife.Default/Program.cs#L116-L130)

**Section sources**
- [src/SiliconLife.Default/SiliconLife.Default.csproj:1-21](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L21)
- [src/SiliconLife.Core/SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [src/SiliconLife.Default/Program.cs:116-130](file://src/SiliconLife.Default/Program.cs#L116-L130)

## Performance Considerations
- Time-sliced fairness: Each being executes one round per tick; no monopolization of the main loop.
- Circuit breakers and watchdog: Prevent hangs and isolate failing components.
- Streaming AI responses: Reduces latency and improves user experience.
- Parameter conversion and context window: Bounds token usage and memory footprint.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common areas to inspect:
- Permission denials: Review PermissionManager decision chain and audit logs.
- Tool execution failures: Check ToolManager execution results and memory recording.
- Compilation errors: Validate security scan results and assembly references.
- Web UI connectivity: Confirm WebHost startup and controller registration.

**Section sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [src/SiliconLife.Core/Tools/ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [src/SiliconLife.Default/Program.cs:178-233](file://src/SiliconLife.Default/Program.cs#L178-L233)

## Conclusion
Silicon Life Collective presents a robust, self-evolving multi-agent system grounded in .NET 9 and Roslyn. Its architecture balances autonomy, security, and extensibility: Silicon Beings act as both bodies and brains, guided by personality-driven soul files; the runtime ensures fair, safe scheduling; and dynamic compilation enables hot-swapping behaviors and permission logic. With a comprehensive toolset, permission model, and web-based management, it positions itself as a flexible platform for AI-assisted collaboration and experimentation.