# Runtime Framework

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [TestTickObject.cs](file://src/SiliconLife.Default/Runtime/TestTickObject.cs)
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
This document describes the runtime framework powering Silicon Life Collective’s execution engine. It covers the orchestration system (CoreHost), the MainLoop execution engine with performance monitoring, and the TickObject scheduling mechanism. It also explains application lifecycle management, service registration patterns, graceful shutdown procedures, performance monitoring, circuit breaker protection, resource management, and practical customization and tuning guidance. The goal is to help developers operate, extend, and troubleshoot the runtime safely and efficiently.

## Project Structure
The runtime framework resides primarily under src/SiliconLife.Core/Runtime and integrates with broader subsystems such as configuration, logging, silicon beings, and service location. The default implementation in SiliconLife.Default wires up services and demonstrates runtime customization and startup/shutdown.

```mermaid
graph TB
subgraph "Core Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
PM["PerformanceMonitor"]
SO["ServiceLocator"]
SBM["SiliconBeingManager"]
TO["TickObject"]
end
subgraph "Configuration"
CFG["Config"]
CDB["ConfigDataBase"]
DCD["DefaultConfigData"]
end
subgraph "Logging"
LM["LogManager"]
end
subgraph "Default Implementation"
PRG["Program"]
TTO["TestTickObject"]
end
CH --> CHB
CH --> SO
CH --> ML
ML --> PM
ML --> SBM
ML --> TO
PRG --> CH
PRG --> CFG
PRG --> LM
CFG --> CDB
CDB --> DCD
LM --> CFG
```

**Diagram sources**
- [CoreHost.cs:1-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L152)
- [CoreHostBuilder.cs:1-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L180)
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [SiliconBeingManager.cs:1-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L1-L544)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)
- [Config.cs:1-115](file://src/SiliconLife.Core/Config/Config.cs#L1-L115)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [DefaultConfigData.cs:1-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L194)
- [LogManager.cs:1-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L399)
- [Program.cs:1-330](file://src/SiliconLife.Default/Program.cs#L1-L330)
- [TestTickObject.cs:1-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L1-L43)

**Section sources**
- [CoreHost.cs:1-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L152)
- [CoreHostBuilder.cs:1-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L180)
- [MainLoop.cs:1-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L375)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [Config.cs:1-115](file://src/SiliconLife.Core/Config/Config.cs#L1-L115)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [DefaultConfigData.cs:1-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L194)
- [LogManager.cs:1-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L399)
- [Program.cs:1-330](file://src/SiliconLife.Default/Program.cs#L1-L330)
- [TestTickObject.cs:1-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L1-L43)

## Core Components
- CoreHost orchestrates application lifecycle: service registration into ServiceLocator, starting MainLoop, and managing graceful shutdown. It also optionally starts an IM manager.
- CoreHostBuilder provides a fluent API to configure and build CoreHost with services such as ChatSystem, IMManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, TokenUsageAuditManager, StreamCancellationManager, and storage backends.
- MainLoop is a dedicated execution thread that drives periodic ticks, executes pre/post callbacks, ticks SiliconBeingManager, and iterates registered TickObject instances with timeout/circuit-breaker protection and watchdog supervision.
- TickObject defines the scheduling contract for periodic work with priority, interval, and automatic registration to MainLoop.
- PerformanceMonitor records execution times for named operations and computes rolling statistics.
- ServiceLocator is a thread-safe registry for core services and per-being permission managers.
- SiliconBeingManager manages silicon beings’ lifecycle and execution with per-being timeouts and circuit breakers.
- Config and ConfigDataBase define configuration data and defaults; DefaultConfigData provides concrete values and persistence.
- LogManager centralizes logging providers and distributes log entries globally.

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [DefaultConfigData.cs:22-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L22-L194)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

## Architecture Overview
The runtime architecture centers around MainLoop as the primary scheduler, with CoreHost coordinating service registration and lifecycle. SiliconBeingManager is ticked directly by MainLoop and executes individual beings with per-being protections. PerformanceMonitor captures timing metrics, and ServiceLocator provides centralized access to services. Logging is managed by LogManager, which reads global minimum level from configuration.

```mermaid
sequenceDiagram
participant App as "Program"
participant Host as "CoreHost"
participant Builder as "CoreHostBuilder"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant PM as "PerformanceMonitor"
App->>Builder : Configure services and backends
App->>Host : Build() and StartAsync()
Host->>SL : Register services
Host->>ML : SetConfig() and Start()
ML->>SBM : Tick(deltaTime)
SBM->>PM : Record("SiliconBeing-{id}", elapsed)
ML-->>App : Running with watchdog and callbacks
```

**Diagram sources**
- [Program.cs:118-135](file://src/SiliconLife.Default/Program.cs#L118-L135)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

## Detailed Component Analysis

### CoreHost Orchestration
CoreHost encapsulates application lifecycle:
- Service Registration: Registers ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IMProvider, TokenUsageAuditManager, StreamCancellationManager into ServiceLocator.
- Startup: Sets configuration into MainLoop, starts MainLoop, and optionally starts IMManager asynchronously.
- Shutdown: Signals cancellation, stops MainLoop, awaits IM manager completion, and clears ServiceLocator.

```mermaid
sequenceDiagram
participant App as "Program"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant IM as "IMManager"
App->>Host : StartAsync()
Host->>SL : Register services
Host->>ML : SetConfig() and Start()
alt IMManager configured
Host->>IM : StartAsync()
end
App-->>Host : Running
App->>Host : StopAsync()
Host->>ML : Stop()
Host->>IM : Await completion
Host->>SL : Clear()
```

**Diagram sources**
- [CoreHost.cs:57-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L150)
- [ServiceLocator.cs:137-145](file://src/SiliconLife.Core/ServiceLocator.cs#L137-L145)

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)

### MainLoop Execution Engine
MainLoop runs on a dedicated thread and a watchdog thread:
- Heartbeat: Updates heartbeat periodically; watchdog considers the thread hung if no heartbeat within WatchdogTimeout.
- Tick Execution: Computes deltaTime, invokes pre-tick callbacks, ticks SiliconBeingManager, then iterates registered TickObject instances.
- Timeout Protection: Executes callbacks and TickObject.Tick on temporary threads with configurable timeout; tracks consecutive timeouts.
- Circuit Breaker: Skips TickObject execution during cooldown; after MaxTimeoutCount consecutive timeouts, enters 1-minute cooldown.
- Callback Hooks: Supports registering/unregistering pre/post tick callbacks.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure deltaTime"]
Measure --> Heartbeat["UpdateHeartbeat()"]
Heartbeat --> PreCB["Execute pre-tick callbacks with timeout"]
PreCB --> TickSBM["SiliconBeingManager.Tick(deltaTime)"]
TickSBM --> Iterate["Iterate registered TickObject"]
Iterate --> CBCheck{"Circuit breaker cooldown?"}
CBCheck --> |Yes| Skip["Skip TickObject"]
CBCheck --> |No| Exec["Execute TickObject.Tick with timeout"]
Exec --> Timeout{"Timed out?"}
Timeout --> |No| ResetCount["Reset consecutive timeout count"]
Timeout --> |Yes| IncCount["Increment consecutive timeout count"]
IncCount --> Threshold{">= MaxTimeoutCount?"}
Threshold --> |Yes| Cooldown["Enter 1-min cooldown"]
Threshold --> |No| Next["Next TickObject"]
ResetCount --> Next
Cooldown --> Next
Skip --> Next
Next --> PostCB["Execute post-tick callbacks with timeout"]
PostCB --> Iterate
```

**Diagram sources**
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [ConfigDataBase.cs:46-63](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L46-L63)

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)

### TickObject Scheduling Mechanism
TickObject provides a base scheduling abstraction:
- Priority: Lower value indicates higher priority; MainLoop sorts registered TickObject instances accordingly.
- Interval: If zero, OnTick is invoked on every update; otherwise accumulates deltaTime and triggers OnTick when interval elapses.
- Auto-registration: By default, constructed TickObject instances register themselves to MainLoop.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime)
<<abstract>> +OnTick(deltaTime)
}
class MainLoop {
+Register(tickObject)
+Unregister(tickObject)
+RegisterPreTickCallback(cb)
+UnregisterPreTickCallback(cb)
+RegisterPostTickCallback(cb)
+UnregisterPostTickCallback(cb)
}
TickObject <.. MainLoop : "registered and ticked"
```

**Diagram sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [MainLoop.cs:64-124](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L124)

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [MainLoop.cs:64-124](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L124)

### Performance Monitoring
PerformanceMonitor maintains rolling windows of execution times:
- Rolling Window: Maintains up to MaxSamples (100) per operation name; oldest sample discarded upon overflow.
- Statistics: Computes average, min, max, and last execution time for a named operation.
- Thread Safety: Uses a lock to protect concurrent updates and queries.

```mermaid
classDiagram
class PerformanceMonitor {
-Dictionary~string, TimeSpan[]~ _executionTimes
-object _lock
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string, PerformanceRecord~
+Clear()
}
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
PerformanceMonitor --> PerformanceRecord : "produces"
```

**Diagram sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### Service Registration Patterns
ServiceLocator provides a central registry:
- Registration: Register<T>(service) stores by concrete type key.
- Retrieval: Get<T>() returns the registered service instance or null.
- Permission Managers: Per-being PermissionManager registration and retrieval.
- Clear: Clears all services and permission managers during shutdown.

```mermaid
classDiagram
class ServiceLocator {
-Dictionary~Type, object~ _services
-Dictionary~Guid, PermissionManager~ _permissionManagers
+Register~T~(service)
+Get~T~() T?
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId)
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

### Application Lifecycle Management and Graceful Shutdown
Lifecycle management is orchestrated by Program and CoreHost:
- Program initializes configuration, logging providers, storage, chat, audit, knowledge, ACL, stream cancellation manager, router, IM provider, IM manager, and silicon being factory/loader.
- Program builds CoreHost via CoreHostBuilder and starts it.
- Program handles Ctrl+C to trigger shutdown sequence: stop web host, stop CoreHost, and exit cleanly.

```mermaid
sequenceDiagram
participant P as "Program"
participant C as "Config"
participant L as "LogManager"
participant SL as "ServiceLocator"
participant CH as "CoreHost"
participant WH as "WebHost"
P->>C : Initialize and LoadConfig()
P->>L : AddProviders(Console, FileSystem)
P->>SL : Register services (ProjectManager, Router, etc.)
P->>CH : Build() and StartAsync()
P->>WH : StartAsync()
Note over P : On Ctrl+C
P->>WH : StopAsync()
P->>CH : StopAsync()
```

**Diagram sources**
- [Program.cs:39-179](file://src/SiliconLife.Default/Program.cs#L39-L179)
- [CoreHost.cs:57-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L150)
- [LogManager.cs:71-235](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L235)

**Section sources**
- [Program.cs:39-179](file://src/SiliconLife.Default/Program.cs#L39-L179)
- [CoreHost.cs:57-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L150)

### Silicon Being Execution and Circuit Breaker
SiliconBeingManager executes beings sequentially with per-being protections:
- Per-being Runner: Each being has a SiliconBeingRunner that executes Tick on a temporary thread with timeout and tracks consecutive timeouts.
- Circuit Breaker: After MaxTimeoutCount, the runner enters a 1-minute cooldown; ResetIfNeeded checks and clears cooldown.
- Priority: Curator being is prioritized; otherwise order is maintained.
- Performance Tracking: Records execution time per being via PerformanceMonitor.

```mermaid
classDiagram
class SiliconBeingManager {
-SiliconBeingBase[] _beings
-Dictionary~SiliconBeingBase, SiliconBeingRunner~ _runners
+RegisterBeing(being)
+UnregisterBeing(being)
+OnTick(deltaTime)
+ReplaceBeing(beingId, newType) bool
+ReplaceWithDefault(beingId)
+ReplacePermissionCallback(beingId, callbackType)
}
class SiliconBeingRunner {
-SiliconBeingBase _being
-int _maxTimeoutCount
-int _consecutiveTimeoutCount
-bool _circuitBreakerTripped
-DateTime _circuitBreakerResetTime
+Execute(deltaTime) bool
+ResetIfNeeded()
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
```

**Diagram sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

**Section sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

### Practical Examples and Customization
- Creating a custom TickObject: Extend TickObject with desired Priority and Interval; it auto-registers to MainLoop. Example test implementation demonstrates a 1-second tick.
- Customizing runtime behavior: Adjust TickTimeout, MaxTimeoutCount, WatchdogTimeout, and MinimumLogLevel via ConfigDataBase (DefaultConfigData).
- Adding services: Use CoreHostBuilder.Set* methods to supply ChatSystem, IMManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, TokenUsageAuditManager, StreamCancellationManager, and storage backends.

**Section sources**
- [TestTickObject.cs:21-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L21-L43)
- [DefaultConfigData.cs:48-67](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L48-L67)
- [CoreHostBuilder.cs:62-155](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L62-L155)

## Dependency Analysis
The runtime components exhibit clear separation of concerns:
- CoreHost depends on CoreHostBuilder, ServiceLocator, and MainLoop.
- MainLoop depends on SiliconBeingManager, PerformanceMonitor, and configuration for timeouts and watchdog.
- SiliconBeingManager depends on individual beings and configuration for timeouts.
- ServiceLocator is a cross-cutting dependency for services.
- Logging is decoupled via LogManager, which reads configuration for global minimum level.

```mermaid
graph LR
CH["CoreHost"] --> CHB["CoreHostBuilder"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
ML --> SBM["SiliconBeingManager"]
ML --> PM["PerformanceMonitor"]
ML --> CFG["ConfigDataBase"]
SBM --> CFG
LM["LogManager"] --> CFG
PRG["Program"] --> CH
PRG --> CFG
PRG --> LM
```

**Diagram sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [Program.cs:118-135](file://src/SiliconLife.Default/Program.cs#L118-L135)

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

## Performance Considerations
- Tune TickTimeout and MaxTimeoutCount to balance responsiveness and stability. Higher values allow longer-running tasks but risk blocking the loop.
- WatchdogTimeout should exceed typical tick durations to avoid false positives; adjust based on workload characteristics.
- Use PerformanceMonitor to track hotspots and optimize heavy TickObject implementations.
- Keep TickObject intervals reasonable; frequent ticks increase overhead.
- Prefer lightweight pre/post callbacks; avoid heavy work inside callbacks.
- Monitor logs at appropriate MinimumLogLevel to reduce overhead without losing visibility.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- MainLoop appears stuck: Watchdog will interrupt and restart the main thread if no heartbeat updates within WatchdogTimeout. Investigate long-running TickObject or callbacks.
- TickObject timing out frequently: Reduce workload or increase TickTimeout; consider splitting work across multiple TickObjects with different priorities/intervals.
- Circuit breaker tripping for a TickObject: Indicates repeated timeouts; address underlying cause or increase MaxTimeoutCount cautiously.
- Being execution timeouts: Review silicon being logic; ensure timely completion of Tick operations.
- Logging not appearing: Verify GlobalMinimumLevel from configuration and provider availability.
- Service not found: Confirm registration via ServiceLocator.Register<T>(service) and check for typos in type keys.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:47-100](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L100)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)

## Conclusion
The runtime framework provides a robust, configurable, and resilient execution engine. CoreHost coordinates lifecycle and services, MainLoop schedules work with timeout and circuit breaker protections, and PerformanceMonitor offers actionable insights. SiliconBeingManager ensures safe execution of individual beings. With clear patterns for customization and monitoring, the system supports scalable and maintainable extensions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options Reference
- TickTimeout: Per-tick timeout for callbacks and TickObject.Tick.
- MaxTimeoutCount: Consecutive timeout threshold before circuit breaker activation.
- WatchdogTimeout: Timeout for heartbeat detection; triggers restart if exceeded.
- MinimumLogLevel: Global minimum log level for all providers.

**Section sources**
- [ConfigDataBase.cs:46-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L46-L70)
- [DefaultConfigData.cs:48-67](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L48-L67)

### Practical Tuning Examples
- Increase TickTimeout for long-running tasks to reduce timeouts.
- Raise MaxTimeoutCount for unstable environments temporarily.
- Adjust WatchdogTimeout to match expected tick durations.
- Lower MinimumLogLevel for diagnostics; raise for production.

**Section sources**
- [MainLoop.cs:252-253](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L252-L253)
- [ConfigDataBase.cs:58-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L58-L70)