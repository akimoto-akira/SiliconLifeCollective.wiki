# Service Locator and Dependency Injection

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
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
This document explains the ServiceLocator component, a thread-safe singleton registry that provides centralized access to core services across the application. It covers how services are registered, discovered, and used by components such as ChatSystem, IMManager, PermissionManager, and others. It also documents per-being permission manager registration and isolation patterns, plus examples for registering custom services and best practices for managing dependencies.

## Project Structure
The ServiceLocator is part of the core runtime and is populated during host startup. The default application bootstraps many services and registers them into the locator before starting the main loop and IM subsystems.

```mermaid
graph TB
A["Program.cs<br/>Default app bootstrap"] --> B["CoreHost.cs<br/>StartAsync()"]
B --> C["ServiceLocator.cs<br/>Register<T>() / Get<T>()"]
A --> D["ChatSystem.cs<br/>Central chat sessions"]
A --> E["IMManager.cs<br/>IM bridge"]
A --> F["PermissionManager.cs<br/>Per-being permissions"]
A --> G["GlobalACL.cs<br/>Shared ACL rules"]
H["Plugin.cs (Demo)<br/>IObjectFactory usage"] --> C
```

**Diagram sources**
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)

**Section sources**
- [ServiceLocator.cs:18-34](file://src/SiliconLife.Core/ServiceLocator.cs#L18-L34)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [Program.cs:62-110](file://src/SiliconLife.Default/Program.cs#L62-L110)

## Core Components
- ServiceLocator: Thread-safe singleton registry with typed service lookup, per-being PermissionManager registry, and tool assembly discovery.
- CoreHost: Orchestrates startup and registers core services into ServiceLocator.
- Program (default app): Bootstraps storage, chat, audit, knowledge network, ACL, IM provider, being factory, and other services; registers them via ServiceLocator or CoreHostBuilder.
- ChatSystem: Central session management for single and group chats; persisted via ITimeStorage.
- IMManager: Bridges external IM providers to ChatSystem, queues messages per channel, and notifies queue status.
- PermissionManager: Per-being permission evaluation with frequency cache, callback chain, curator ask flow, and GlobalACL fallback.
- GlobalACL: Shared prefix-matching rule table persisted to storage.

Key responsibilities:
- Registration: Register<T>(T), Register(Func<...>) factories, RegisterToolAssembly(Assembly).
- Discovery: Get<T>(), GetService<T>(), GetPermissionManager(Guid), ToolAssemblies.
- Lifecycle: Clear() on shutdown.

**Section sources**
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [ServiceLocator.cs:195-205](file://src/SiliconLife.Core/ServiceLocator.cs#L195-L205)
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [Program.cs:99-110](file://src/SiliconLife.Default/Program.cs#L99-L110)
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

## Architecture Overview
The following diagram shows how services are registered at startup and consumed at runtime.

```mermaid
sequenceDiagram
participant App as "Program.cs"
participant Host as "CoreHost.StartAsync()"
participant SL as "ServiceLocator"
participant CS as "ChatSystem"
participant IM as "IMManager"
participant PM as "PermissionManager"
participant ACL as "GlobalACL"
App->>App : Create storage, chat, audit, ACL, IM provider
App->>SL : Register<ITypeRegistry>, Register<IObjectFactory>
App->>SL : Register<Func<...>> factories
App->>Host : Build + StartAsync()
Host->>SL : Register<ChatSystem>, Register<IMManager>, Register<SiliconBeingManager>
Host->>SL : Register<AuditLogger>, Register<GlobalACL>, Register<ISiliconBeingFactory>
Host->>SL : Register<TokenUsageAuditManager>, Register<StreamCancellationManager>
Host-->>IM : StartAsync()
Note over IM,CS : IMManager enqueues incoming IM messages and adds to ChatSystem
Note over PM,ACL : Each being has its own PermissionManager; GlobalACL is shared
```

**Diagram sources**
- [Program.cs:99-110](file://src/SiliconLife.Default/Program.cs#L99-L110)
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [CoreHost.cs:151-155](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L151-L155)
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

## Detailed Component Analysis

### ServiceLocator: Singleton Registry and Per-Being Permissions
- Thread safety: All registrations and lookups are guarded by a lock.
- Typed registry: Dictionary<Type, object> stores instances keyed by type.
- Convenience accessors: Properties like ChatSystem, IMManager, AuditLogger, etc., delegate to Get<T>().
- Factories: Supports Func-based registrations for storage and view creation.
- Per-being permissions: Maps Guid -> PermissionManager for isolation.
- Tool assembly discovery: Additional assemblies can be registered for tool scanning.
- Cleanup: Clear() resets all registries.

```mermaid
classDiagram
class ServiceLocator {
+static Instance : ServiceLocator
+Get<T>() T?
+Register<T>(service) void
+RegisterPermissionManager(beingId, manager) void
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId) void
+RegisterToolAssembly(assembly) void
+ToolAssemblies IReadOnlyList<Assembly>
+Clear() void
+ChatSystem ChatSystem?
+IMManager IMManager?
+AuditLogger AuditLogger?
+GlobalAcl GlobalACL?
+BeingFactory ISiliconBeingFactory?
+BeingManager SiliconBeingManager?
+DynamicBeingLoader DynamicBeingLoader?
+TokenUsageAudit ITokenUsageAudit?
+TokenUsageAuditManager TokenUsageAuditManager?
+TimeStorageFactory Func<string, ITimeStorage>?
+StorageFactory Func<string, IStorage>?
+WorkNoteStorageFactory Func<string, IWorkNoteStorage>?
+BeingPathResolver Func<Guid, string>?
+WebViewFactory Func<SiliconBeingBase, object>?
+ProjectManager IProjectManager?
+TypeRegistry ITypeRegistry?
+ObjectFactory IObjectFactory?
}
```

**Diagram sources**
- [ServiceLocator.cs:22-87](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L87)
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [ServiceLocator.cs:195-205](file://src/SiliconLife.Core/ServiceLocator.cs#L195-L205)

**Section sources**
- [ServiceLocator.cs:18-34](file://src/SiliconLife.Core/ServiceLocator.cs#L18-L34)
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [ServiceLocator.cs:195-205](file://src/SiliconLife.Core/ServiceLocator.cs#L195-L205)

### CoreHost: Startup and Service Registration
- Registers ChatSystem, IMManager, BeingManager, AuditLogger, GlobalACL, BeingFactory, DynamicBeingLoader, IMProvider, TokenUsageAuditManager, StreamCancellationManager.
- Ensures TypeRegistry and ObjectFactory are present if not already registered.
- Starts MainLoop, MemoryFadeService, and IMManager.

```mermaid
flowchart TD
Start(["CoreHost.StartAsync"]) --> CheckChat["If ChatSystem configured"]
CheckChat --> |Yes| RegChat["Register<ChatSystem>"]
CheckChat --> |No| Next1["Skip"]
RegChat --> Next1
Next1 --> CheckIM["If IMManager configured"]
CheckIM --> |Yes| RegIM["Register<IMManager>"]
CheckIM --> |No| Next2["Skip"]
RegIM --> Next2
Next2 --> EnsureRegistries["Ensure TypeRegistry/ObjectFactory"]
EnsureRegistries --> StartMainLoop["Start MainLoop"]
StartMainLoop --> StartIM["Start IMManager if present"]
StartIM --> End(["Started"])
```

**Diagram sources**
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [CoreHost.cs:142-155](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L155)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)

### Default Application Bootstrap (Program.cs)
- Initializes logging, configuration, and localization.
- Pre-registers TypeRegistry and ObjectFactory so plugins can use them during OnLoad.
- Resolves plugin directories and loads plugins; registers PluginLoader and tool assemblies.
- Creates storage backends and registers Func-based factories for time/storage/worknote and path resolution.
- Initializes project manager, workflow engine, chat system, audit logger, token usage audit, knowledge network, global ACL, stream cancellation manager.
- Builds IM provider and IM manager; constructs being factory and dynamic loader; builds and starts CoreHost.

```mermaid
sequenceDiagram
participant P as "Program.Main"
participant SL as "ServiceLocator"
participant CH as "CoreHost"
P->>SL : Register<ITypeRegistry>, Register<IObjectFactory>
P->>P : Load plugins, register PluginLoader
P->>SL : Register<Func<...>> factories
P->>P : Initialize ChatSystem, AuditLogger, TokenUsageAuditManager
P->>P : Initialize KnowledgeNetwork, GlobalACL, StreamCancellationManager
P->>P : Create IMProvider, IMManager, BeingFactory, DynamicBeingLoader
P->>CH : Build(...).StartAsync()
CH->>SL : Register core services
CH->>IMManager : StartAsync()
```

**Diagram sources**
- [Program.cs:62-110](file://src/SiliconLife.Default/Program.cs#L62-L110)
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [CoreHost.cs:151-155](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L151-L155)

**Section sources**
- [Program.cs:62-110](file://src/SiliconLife.Default/Program.cs#L62-L110)
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)

### ChatSystem: Central Session Management
- Manages single and group chat sessions backed by ITimeStorage.
- Provides methods to add messages, retrieve recent messages, create sessions, mark read, and broadcast.
- Loads existing group sessions from storage on initialization.

```mermaid
classDiagram
class ChatSystem {
-ITimeStorage _storage
-Dictionary<Guid, SessionBase> _sessions
-Dictionary<Guid, BroadcastChannel> _broadcastChannels
+AddMessage(...)
+GetMessages(...)
+GetOrCreateSession(...)
+CreateGroupSession(...)
+GetPendingMessages(...)
+MarkMessageAsRead(...)
+Broadcast(...)
+GetPendingBroadcasts(...)
}
```

**Diagram sources**
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [ChatSystem.cs:41-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L101)
- [ChatSystem.cs:123-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L123-L141)
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [ChatSystem.cs:269-313](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L269-L313)
- [ChatSystem.cs:393-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L431)

**Section sources**
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [ChatSystem.cs:41-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L101)
- [ChatSystem.cs:123-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L123-L141)
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [ChatSystem.cs:269-313](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L269-L313)
- [ChatSystem.cs:393-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L431)

### IMManager: IM Bridge and Queueing
- Subscribes to IIMProvider.MessageReceived and enqueues messages per channel.
- Delegates message processing to ChatSystem.AddMessage.
- Notifies frontend about queue status and processes next queued message when available.
- Exposes Send* APIs for outbound messaging and streaming updates.

```mermaid
sequenceDiagram
participant Provider as "IIMProvider"
participant IM as "IMManager"
participant QS as "Queue Status"
participant CS as "ChatSystem"
Provider-->>IM : MessageReceived(e)
IM->>IM : Enqueue(channelId, message)
IM->>QS : NotifyQueueStatus(channelId, position)
IM->>IM : TryDequeue(channelId)
alt dequeued
IM->>CS : AddMessage(senderId, channelId, content)
else empty
IM-->>IM : No-op
end
Note over IM,CS : When AI finishes, NotifyMessageProcessed triggers next dequeue
```

**Diagram sources**
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [IMManager.cs:91-102](file://src/SiliconLife.Core/IM/IMManager.cs#L91-L102)
- [IMManager.cs:109-120](file://src/SiliconLife.Core/IM/IMManager.cs#L109-L120)

**Section sources**
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [IMManager.cs:91-102](file://src/SiliconLife.Core/IM/IMManager.cs#L91-L102)
- [IMManager.cs:109-120](file://src/SiliconLife.Core/IM/IMManager.cs#L109-L120)

### PermissionManager: Per-Being Permission Evaluation
- Maintains a per-being instance with an owner reference and a shared GlobalACL.
- Evaluation priority:
  1) Frequency cache (high-frequency decisions)
  2) Domain-specific IPermissionCallback
  3) If AskUser or no callback:
     - Curator: IPermissionAskHandler (e.g., IM prompt)
     - Non-curator: GlobalACL query; default deny if no match
- Supports EvaluatePermission for pre-evaluation without prompting.

```mermaid
flowchart TD
Start(["CheckPermission(callerId, type, resource)"]) --> Cache["Query frequency cache"]
Cache --> |Hit| ReturnCache["Return cached result"]
Cache --> |Miss| Callback["Invoke IPermissionCallback.Evaluate"]
Callback --> |Allowed/Denied| ReturnCB["Return callback result"]
Callback --> |AskUser or null| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record decision in frequency cache"]
Record --> ReturnAsk["Return user decision"]
Branch --> |No| ACL["GlobalACL.Query"]
ACL --> |Match| ReturnACL["Return ACL result"]
ACL --> |No match| Deny["Default deny"]
ReturnCache --> End(["Done"])
ReturnCB --> End
ReturnAsk --> End
ReturnACL --> End
Deny --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### Per-Being Permission Manager Registry and Isolation
- ServiceLocator maintains a mapping from being GUID to PermissionManager.
- Registration: RegisterPermissionManager(Guid, PermissionManager).
- Lookup: GetPermissionManager(Guid).
- Unregistration: UnregisterPermissionManager(Guid).
- Isolation pattern: Each being owns its PermissionManager; GlobalACL remains shared across beings.

```mermaid
classDiagram
class ServiceLocator {
-Dictionary<Guid, PermissionManager> _permissionManagers
+RegisterPermissionManager(beingId, manager) void
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId) void
}
class PermissionManager {
+OwnerId Guid
+IsCurator bool
+EvaluatePermission(...)
+CheckPermission(...)
}
class GlobalACL {
+Query(permissionType, resource) PermissionResult?
}
ServiceLocator --> PermissionManager : "per-being map"
PermissionManager --> GlobalACL : "shared"
```

**Diagram sources**
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### Custom Services and Plugins: Using ServiceLocator and IObjectFactory
- Plugins can obtain IObjectFactory from ServiceLocator during OnLoad and register auto-factories for their types.
- During OnStart, plugins can create instances using IObjectFactory.
- Applications may also register custom services directly into ServiceLocator.

```mermaid
sequenceDiagram
participant PL as "Plugin.OnLoad"
participant SL as "ServiceLocator"
participant OF as "IObjectFactory"
PL->>SL : GetService<IObjectFactory>()
SL-->>PL : IObjectFactory
PL->>OF : RegisterAutoFactory(typeof(MyService))
PL->>PL : OnStart()
PL->>OF : CreateInstance(typeof(MyService))
```

**Diagram sources**
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)
- [Plugin.cs:85-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L85-L100)
- [ServiceLocator.cs:87-87](file://src/SiliconLife.Core/ServiceLocator.cs#L87-L87)

**Section sources**
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)
- [Plugin.cs:85-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L85-L100)
- [ServiceLocator.cs:87-87](file://src/SiliconLife.Core/ServiceLocator.cs#L87-L87)

## Dependency Analysis
- CoreHost depends on ServiceLocator to publish services.
- Program composes concrete implementations and wires them into CoreHostBuilder and ServiceLocator.
- IMManager depends on ChatSystem and SiliconBeingManager (via constructor injection).
- PermissionManager depends on GlobalACL and optional IPermissionAskHandler.
- Plugins depend on ServiceLocator to discover IObjectFactory and other services.

```mermaid
graph LR
Program["Program.cs"] --> CoreHost["CoreHost.cs"]
CoreHost --> ServiceLocator["ServiceLocator.cs"]
Program --> ChatSystem["ChatSystem.cs"]
Program --> IMManager["IMManager.cs"]
Program --> PermissionManager["PermissionManager.cs"]
Program --> GlobalACL["GlobalACL.cs"]
Plugin["Plugin.cs (Demo)"] --> ServiceLocator
IMManager --> ChatSystem
PermissionManager --> GlobalACL
```

**Diagram sources**
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)

**Section sources**
- [Program.cs:128-188](file://src/SiliconLife.Default/Program.cs#L128-L188)
- [CoreHost.cs:62-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L132)
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)
- [Plugin.cs:71-78](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L78)

## Performance Considerations
- ServiceLocator uses a lock around dictionary operations; keep registrations minimal and performant.
- IMManager queues messages per channel to avoid concurrent AI processing; ensure downstream consumers call NotifyMessageProcessed promptly.
- PermissionManager’s frequency cache reduces repeated prompts; tune expiration based on domain needs.
- ChatSystem persists sessions via ITimeStorage; batch writes where possible and avoid excessive reads.

## Troubleshooting Guide
- Service not found: Verify registration order; some services must be registered before consumers start.
- Null references: Many ServiceLocator properties return null if unregistered; guard against nulls.
- Permission denied unexpectedly: Check GlobalACL rules and whether the caller is a curator; confirm frequency cache entries.
- IM queue backlog: Ensure NotifyMessageProcessed is invoked after AI processing completes.

**Section sources**
- [ServiceLocator.cs:107-118](file://src/SiliconLife.Core/ServiceLocator.cs#L107-L118)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IMManager.cs:109-120](file://src/SiliconLife.Core/IM/IMManager.cs#L109-L120)

## Conclusion
ServiceLocator centralizes service discovery and provides per-being permission isolation through a simple, thread-safe registry. CoreHost and Program coordinate registration and lifecycle, while components like ChatSystem, IMManager, and PermissionManager consume services consistently. Following the recommended patterns ensures predictable behavior, clear ownership, and extensibility via plugins and custom services.

## Appendices

### Best Practices for Service Dependencies
- Prefer constructor injection for immediate dependencies (e.g., IMManager receives ChatSystem and BeingManager).
- Use ServiceLocator only for cross-cutting or late-bound services (e.g., IObjectFactory, AuditLogger).
- Register Func-based factories for resources parameterized by identifiers (e.g., storage paths).
- Keep registrations idempotent; check for existing registrations before adding defaults.
- Always handle null returns from ServiceLocator getters defensively.

[No sources needed since this section provides general guidance]