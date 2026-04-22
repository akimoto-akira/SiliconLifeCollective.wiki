# Project Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [docs/en/README.md](file://docs/en/README.md)
- [docs/en/architecture.md](file://docs/en/architecture.md)
- [docs/en/getting-started.md](file://docs/en/getting-started.md)
- [docs/en/tools-reference.md](file://docs/en/tools-reference.md)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [src/SiliconLife.Core/Runtime/CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [src/SiliconLife.Core/Config/Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [src/SiliconLife.Core/Tools/ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [src/SiliconLife.Core/Security/PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [src/SiliconLife.Core/AI/ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [src/SiliconLife.Core/Chat/ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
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
Silicon Life Collective is a .NET 9 multi-agent collaboration platform centered around AI agents known as Silicon Beings. These agents are designed to self-evolve by rewriting and compiling their own C# implementations at runtime using Roslyn, enabling continuous adaptation and improvement. The platform emphasizes a silicon-based consciousness model where each agent maintains a persistent identity and personality through a soul file, collaborates across tasks and conversations, and operates within a robust permission and security framework.

Key positioning highlights:
- Mission: Enable autonomous, self-improving AI agents that can evolve and collaborate without manual intervention.
- Vision: Provide a secure, extensible, and observable framework for multi-agent AI systems with strong safety controls.
- Target audience: Developers, researchers, and advanced users building intelligent automation, orchestration, and collaboration systems.
- Ecosystem role: A .NET-native, Roslyn-powered environment for dynamic agent evolution, integrated with AI backends, executors, and a Web UI.

**Section sources**
- [README.md:1-30](file://README.md#L1-L30)
- [docs/en/README.md:5-36](file://docs/en/README.md#L5-L36)

## Project Structure
The repository is organized into a core library and a default implementation package:
- SiliconLife.Core: Contains foundational abstractions and services (runtime, silicon beings, AI, tools, security, storage, configuration, localization, logging, compilation).
- SiliconLife.Default: Provides default implementations, entry point, AI clients, calendars, executors, tools, localization variants, logging providers, runtime helpers, and the Web UI.

High-level structure overview:
- Core library exposes interfaces and base classes for the runtime, silicon beings, AI orchestration, tooling, and security.
- Default package wires components together, adds concrete implementations, and hosts the Web UI and controllers.

```mermaid
graph TB
subgraph "SiliconLife.Core"
CoreHost["CoreHost"]
Runtime["Runtime<br/>MainLoop, TickObject, PerformanceMonitor"]
SiliconBeing["SiliconBeing<br/>SiliconBeingBase, SiliconBeingManager"]
AI["AI<br/>ContextManager, IAIClient"]
Tools["Tools<br/>ITool, ToolManager"]
Security["Security<br/>PermissionManager, GlobalACL"]
Storage["Storage<br/>IStorage, ITimeStorage"]
Config["Config<br/>Config, ConfigDataBase"]
Chat["Chat<br/>ChatSystem, Sessions"]
Compilation["Compilation<br/>DynamicCompilationExecutor"]
end
subgraph "SiliconLife.Default"
Program["Program.cs"]
AI_Impl["AI Clients<br/>OllamaClient, DashScopeClient"]
Tools_Impl["Default Tools<br/>Calendar, Disk, Network, Task, Timer, DynamicCompile"]
Web["Web UI<br/>Controllers, Views, Skins"]
end
CoreHost --> Runtime
CoreHost --> SiliconBeing
CoreHost --> AI
CoreHost --> Tools
CoreHost --> Security
CoreHost --> Storage
CoreHost --> Config
CoreHost --> Chat
CoreHost --> Compilation
Program --> CoreHost
AI_Impl --> AI
Tools_Impl --> Tools
Web --> Chat
```

**Diagram sources**
- [docs/en/README.md:54-100](file://docs/en/README.md#L54-L100)
- [docs/en/architecture.md:66-110](file://docs/en/architecture.md#L66-L110)

**Section sources**
- [docs/en/README.md:49-103](file://docs/en/README.md#L49-L103)

## Core Components
This section introduces the primary building blocks that define the platform’s capabilities and behavior.

- Silicon Being: An autonomous agent with identity, personality (soul), tools, permissions, memory, and lifecycle managed by the system.
- Body-Brain Architecture: The “body” (SiliconBeing) remains alive and responds to triggers; the “brain” (ContextManager) orchestrates perception, reasoning, tool use, and persistence.
- Dynamic Compilation: Agents can compile and replace their implementations at runtime using Roslyn, with strict security scanning and permission gating.
- Permission System: A layered permission model (curator, frequency cache, global ACL, callback, ask handler) secures all external operations.
- Tool System: A standardized interface for tools that AI can invoke; tools are validated and executed through executors with permission checks.
- Chat System: Centralized message routing, persistence, and pending message tracking across single, group, and broadcast channels.
- Runtime: A tick-driven scheduler with watchdogs, circuit breakers, and performance monitoring to ensure fairness and stability.

**Section sources**
- [docs/en/README.md:9-36](file://docs/en/README.md#L9-L36)
- [docs/en/architecture.md:5-62](file://docs/en/architecture.md#L5-L62)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [src/SiliconLife.Core/AI/ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [src/SiliconLife.Core/Tools/ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [src/SiliconLife.Core/Chat/ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)

## Architecture Overview
The system is orchestrated by a dedicated MainLoop that schedules TickObjects and Silicon Beings with fairness and safety. The Silicon Being Manager coordinates individual beings, each with its own Brain (ContextManager) that interacts with AI clients, executes tools, and persists outcomes.

```mermaid
graph TB
MainLoop["MainLoop<br/>Dedicated thread, watchdog + circuit breaker"]
TickObject["TickObject<br/>Priority-sorted scheduling"]
BeingManager["SiliconBeingManager<br/>Central coordinator"]
Runner["SiliconBeingRunner<br/>Per-being runner with timeout + circuit breaker"]
Being["SiliconBeing<br/>Body with identity and soul"]
Brain["ContextManager<br/>Perception → Reasoning → Tool Calls → Persistence"]
MainLoop --> TickObject
MainLoop --> BeingManager
BeingManager --> Runner
Runner --> Being
Being --> Brain
```

**Diagram sources**
- [docs/en/architecture.md:27-62](file://docs/en/architecture.md#L27-L62)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Detailed Component Analysis

### Silicon Being Lifecycle and Self-Evolution
Silicon Beings are the core autonomous units. They maintain identity, personality (soul), and capabilities, and can evolve by replacing their implementation at runtime.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+string SoulContent
+ToolManager ToolManager
+PermissionManager PermissionManager
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
+string BeingDirectory
+bool IsCurator
+bool IsCustomCompiled
+string CustomTypeName
+bool IsIdle
+void Tick(deltaTime)
}
class SiliconBeingManager {
+void RegisterBeing(being)
+void UnregisterBeing(being)
+SiliconBeingBase GetBeing(id)
+SiliconBeingBase[] GetAllBeings()
+bool ReplaceBeing(id, type)
+void ReplaceWithDefault(id)
+void ReplacePermissionCallback(id, type)
+void ResetPermissionCallback(id)
}
class SiliconBeingRunner {
+bool Execute(deltaTime)
+bool IsCircuitBreakerTripped
+void ResetIfNeeded()
}
SiliconBeingManager --> SiliconBeingBase : "manages"
SiliconBeingManager --> SiliconBeingRunner : "wraps"
SiliconBeingRunner --> SiliconBeingBase : "invokes Tick()"
```

**Diagram sources**
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

**Section sources**
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

### Dynamic Compilation and Self-Modification
Agents can compile and replace their own implementations using Roslyn, with security scanning and controlled references.

```mermaid
sequenceDiagram
participant AI as "AI Client"
participant Brain as "ContextManager"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicCompilationExecutor"
participant Manager as "SiliconBeingManager"
AI->>Brain : "Generate tool_calls"
Brain->>Tool : "Execute('compile'/'save'/'self_replace')"
Tool->>Loader : "Compile(sourceCode)"
Loader->>Loader : "Security scan + reference validation"
Loader-->>Tool : "CompilationResult"
Tool->>Manager : "ReplaceBeing(selfId, compiledType)"
Manager->>Manager : "Migrate state + swap instance"
Manager-->>Tool : "Success"
Tool-->>Brain : "Result"
Brain-->>AI : "Continue loop until plain text"
```

**Diagram sources**
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

**Section sources**
- [docs/en/architecture.md:296-311](file://docs/en/architecture.md#L296-L311)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [src/SiliconLife.Default/Tools/DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

### Permission and Security Flow
All external operations traverse a five-level permission chain, ensuring safe and auditable access.

```mermaid
flowchart TD
Start(["Permission Check"]) --> Curator{"Is Curator?"}
Curator --> |Yes| Allow1["Allow (bypass)"]
Curator --> |No| Cache["UserFrequencyCache"]
Cache --> CacheHit{"Cached Decision?"}
CacheHit --> |Yes| ApplyCache["Apply Cached Result"]
CacheHit --> |No| ACL["GlobalACL"]
ACL --> ACLResult{"Allowed?"}
ACLResult --> |Yes| Allow2["Allow"]
ACLResult --> |No| Callback["IPermissionCallback"]
Callback --> CallbackResult{"AskUser?"}
CallbackResult --> |No| ApplyCallback["Apply Callback Result"]
CallbackResult --> |Yes| Ask["IPermissionAskHandler (AskUser)"]
Ask --> Final["Final Decision + Audit"]
ApplyCache --> Final
ApplyCallback --> Final
Allow1 --> Final
Allow2 --> Final
```

**Diagram sources**
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)

**Section sources**
- [docs/en/architecture.md:273-283](file://docs/en/architecture.md#L273-L283)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)

### AI Orchestration and Tool Call Loop
The Brain orchestrates perception, reasoning, tool execution, and persistence across chat, group chat, tasks, and timers.

```mermaid
sequenceDiagram
participant User as "User"
participant Chat as "ChatSystem"
participant Being as "SiliconBeing"
participant Brain as "ContextManager"
participant AI as "IAIClient"
participant Tool as "ToolManager"
participant Exec as "Executors"
User->>Chat : "Send message"
Chat->>Being : "Pending message"
Being->>Brain : "ThinkOnChat()"
Brain->>AI : "BuildRequest + Chat()"
AI-->>Brain : "Response (text or tool_calls)"
alt "Has tool_calls"
Brain->>Tool : "ExecuteTool(name, args)"
Tool->>Exec : "Permission + Execute"
Exec-->>Tool : "Result"
Tool-->>Brain : "ToolResult"
Brain->>AI : "Feed tool result → Continue"
else "Plain text"
Brain->>Chat : "Persist assistant message"
end
Brain-->>Being : "Complete round"
```

**Diagram sources**
- [src/SiliconLife.Core/AI/ContextManager.cs:378-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L552)
- [src/SiliconLife.Core/Tools/ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [src/SiliconLife.Core/Chat/ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)

**Section sources**
- [src/SiliconLife.Core/AI/ContextManager.cs:29-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L80)
- [src/SiliconLife.Core/Tools/ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [src/SiliconLife.Core/Chat/ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

## Dependency Analysis
The system exhibits clear separation of concerns and layered dependencies:
- CoreHost registers services into ServiceLocator and starts MainLoop, wiring together runtime, silicon beings, AI, tools, security, storage, and chat.
- SiliconBeingManager depends on Config for timeouts and limits, and orchestrates per-being runners with circuit breakers.
- ContextManager depends on IAIClient, ToolManager, ChatSystem, and TokenUsageAudit for orchestration and persistence.
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore, and integrates with ServiceLocator for runtime services.
- PermissionManager composes GlobalACL, UserFrequencyCache, and optional callbacks and ask handlers.

```mermaid
graph LR
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> SiliconBeingManager
SiliconBeingManager --> SiliconBeingBase
SiliconBeingBase --> ContextManager
ContextManager --> IAIClient
ContextManager --> ToolManager
ContextManager --> ChatSystem
DynamicCompilationExecutor --> SecurityScanner
DynamicCompilationExecutor --> CompilationCore
PermissionManager --> GlobalACL
PermissionManager --> UserFrequencyCache
```

**Diagram sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [src/SiliconLife.Core/AI/ContextManager.cs:31-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L31-L80)
- [src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [src/SiliconLife.Core/Security/PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

**Section sources**
- [src/SiliconLife.Core/Runtime/CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [src/SiliconLife.Core/Config/Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)

## Performance Considerations
- Time-sliced fairness: Each being executes one round per tick, preventing monopolization and ensuring balanced throughput.
- Circuit breakers and timeouts: Per-being circuit breakers and enforced timeouts protect against runaway or stuck executions.
- Observability: PerformanceMonitor records tick durations for diagnostics and tuning.
- Concurrency: Temporary threads per being tick with join timeouts isolate long-running operations.
- Storage: ITimeStorage enables efficient time-series queries; avoid excessive writes to reduce I/O overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common operational issues and resolutions:
- Ollama connection refused: Ensure the Ollama service is running and the model is pulled; verify endpoint configuration.
- Model not found: Pull the required model locally before use.
- Port already in use: Change the Web UI port or terminate the process occupying the port.
- Tool not found: Confirm tool name matches exactly and rebuild the project so ToolManager can discover it.
- Permission denied: Review permission logs, user roles, GlobalACL settings, and callback configurations.
- Tool execution failure: Inspect tool logs, validate input parameters, and test tools independently.

**Section sources**
- [docs/en/getting-started.md:107-148](file://docs/en/getting-started.md#L107-L148)
- [docs/en/tools-reference.md:362-390](file://docs/en/tools-reference.md#L362-L390)

## Conclusion
Silicon Life Collective presents a unique fusion of multi-agent AI orchestration and dynamic self-modification powered by Roslyn. By structuring agents as silicon-based entities with persistent identities, robust permission controls, and a secure tool-execution pipeline, the platform enables safe, observable, and continuously evolving AI systems. Its .NET 9 foundation, minimal dependencies, and comprehensive toolset position it as a versatile environment for research, experimentation, and production-grade collaboration among AI agents.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Mission, Benefits, and Positioning
- Mission: Empower autonomous AI agents to self-evolve and collaborate effectively while maintaining strong safety and observability.
- Key benefits:
  - Self-modification via Roslyn enables continuous agent evolution.
  - Secure tool execution and permission layers protect external operations.
  - Tick-driven scheduling ensures fairness and resilience.
  - Rich integrations with AI backends, calendars, and a Web UI.
- Target audience: Developers and researchers building intelligent automation, orchestration, and collaboration systems.
- Positioning: A .NET-native, Roslyn-powered environment for dynamic agent evolution and multi-agent AI ecosystems.

**Section sources**
- [docs/en/README.md:5-36](file://docs/en/README.md#L5-L36)

### Major Features and Use Cases
- Multi-Agent Orchestration: Curator-driven scheduling and time-sliced fairness.
- Soul File Driven Behavior: Personality and constraints defined via soul prompts.
- Tool Call Loop: AI-driven tool execution with persistence and continuation.
- Executor-Permission Security: Controlled I/O via executors and a five-level permission chain.
- Token Usage Audit: Built-in tracking and reporting for cost visibility.
- Multiple AI Backends: Local (Ollama) and cloud (DashScope) integrations.
- Calendar Systems: 32 calendar implementations for global workflows.
- Zero Database Dependency: File-based storage with time-indexed queries.
- Localization: Multi-language support across 18 locales.
- Web UI: Built-in HTTP server with SSE, skins, and 18 controllers.

**Section sources**
- [docs/en/README.md:9-36](file://docs/en/README.md#L9-L36)
- [docs/en/architecture.md:325-364](file://docs/en/architecture.md#L325-L364)

### Getting Started Checklist
- Install .NET 9 SDK and Git.
- Choose an AI backend (Ollama or DashScope).
- Build and run the default project.
- Access the Web UI and create your first Silicon Being.

**Section sources**
- [docs/en/getting-started.md:3-78](file://docs/en/getting-started.md#L3-L78)