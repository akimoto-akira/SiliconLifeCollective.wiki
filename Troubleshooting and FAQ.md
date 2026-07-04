# Troubleshooting and FAQ

<cite>
**Referenced Files in This Document**
- [troubleshooting.md](file://docs/en/troubleshooting.md)
- [security.md](file://docs/en/security.md)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document provides comprehensive troubleshooting and frequently asked questions for Silicon Life Collective. It covers installation, configuration, runtime errors, performance tuning, memory optimization, debugging strategies, security and permissions, audit log analysis, diagnostic tools usage, log interpretation, system health monitoring, plugin development, agent customization, and system administration. The content is grounded in the repository’s logging, configuration, security, and tooling subsystems.

## Project Structure
Silicon Life Collective organizes functionality into layered modules:
- Core services (logging, configuration, security, runtime monitoring)
- Default and Fast implementations (storage-backed logging providers)
- Tools for diagnostics and auditing
- Plugin interface and examples

```mermaid
graph TB
subgraph "Core"
A["LogManager"]
B["Config"]
C["AuditLogger"]
D["PerformanceMonitor"]
end
subgraph "Providers"
E["FileSystemLoggerProvider"]
F["SpeedyLoggerProvider"]
end
subgraph "Tools"
G["LogTool"]
end
subgraph "Security"
H["Security Design Docs"]
end
subgraph "Plugins"
I["IPlugin Interface"]
end
A --> E
A --> F
B --> A
C --> A
G --> A
G --> C
D --> A
H --> C
I --> G
```

**Diagram sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [FileSystemLoggerProvider.cs:1-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L1-L151)
- [SpeedyLoggerProvider.cs:1-135](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L1-L135)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [security.md:1-382](file://docs/en/security.md#L1-L382)
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)

**Section sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [security.md:1-382](file://docs/en/security.md#L1-L382)

## Core Components
- Logging pipeline: LogManager centralizes provider registration, global minimum level control, and distribution to providers that implement ILoggerProvider and optionally ILogReader.
- Configuration: Config singleton manages loading/saving and exposes data; it updates the global minimum log level after initialization or reload.
- Audit logging: AuditLogger persists permission decisions with time-indexed storage and logs informational entries.
- Diagnostics: LogTool exposes actions to query operations, tool calls, conversations, export logs, and get system info.
- Performance monitoring: PerformanceMonitor records execution times per operation and computes rolling statistics.

Key responsibilities and interactions are implemented across core classes and providers.

**Section sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

## Architecture Overview
The logging architecture uses a manager-providers model with pluggable backends. Providers can also read logs via ILogReader.

```mermaid
classDiagram
class LogManager {
+AddProvider(provider)
+RemoveProvider(provider) bool
+GetLogger(category) ILogger
+Flush() void
+ReadLogs(startTime,endTime,beingId,systemOnly,levelFilter,maxCount) LogEntry[]
-DistributeLog(entry) void
}
class ILoggerProvider {
<<interface>>
+WriteLog(entry) void
+IsEnabled(level) bool
+Flush() void
+Dispose() void
}
class ILogReader {
<<interface>>
+ReadLogs(startTime,endTime,beingId,systemOnly,levelFilter,maxCount) LogEntry[]
}
class FileSystemLoggerProvider {
+Name string
+MinimumLevel LogLevel
+WriteLog(entry) void
+ReadLogs(...) LogEntry[]
}
class SpeedyLoggerProvider {
+Name string
+MinimumLevel LogLevel
+WriteLog(entry) void
+ReadLogs(...) LogEntry[]
}
LogManager --> ILoggerProvider : "manages"
FileSystemLoggerProvider ..|> ILoggerProvider
FileSystemLoggerProvider ..|> ILogReader
SpeedyLoggerProvider ..|> ILoggerProvider
SpeedyLoggerProvider ..|> ILogReader
```

**Diagram sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [FileSystemLoggerProvider.cs:1-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L1-L151)
- [SpeedyLoggerProvider.cs:1-135](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L1-L135)

## Detailed Component Analysis

### Logging and Log Reading
- Global minimum level is cached and refreshed from configuration to avoid lock recursion during logging.
- Providers filter by their own MinimumLevel and the global threshold.
- ReadLogs supports filters for time range, being ID, system-only, level, and max count.

Operational guidance:
- Increase verbosity by setting the global minimum log level to Debug or Trace.
- Use ReadLogs with filters to isolate issues by being or time window.
- Ensure providers are registered before attempting to read logs.

**Section sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [LogLevel.cs:1-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L1-L62)
- [FileSystemLoggerProvider.cs:1-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L1-L151)
- [SpeedyLoggerProvider.cs:1-135](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L1-L135)

### Configuration Management
- Config loads and saves configuration files and updates the global minimum log level on load/reload.
- DefaultConfigData resolves config path and deserializes settings including data directory and AI client type.

Operational guidance:
- If configuration fails to load, check file existence and JSON validity.
- After changing MinimumLogLevel, reload configuration to apply changes.

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [DefaultConfigData.cs:1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

### Audit Logging and Permission Decisions
- AuditLogger persists permission decisions with caller identity, resource, result, and reason.
- Logs include informational entries and optional persistence to time-indexed storage.

Operational guidance:
- Use LogTool to query operations and export audit-related logs.
- Investigate denied requests by reviewing reasons and timestamps.

**Section sources**
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [security.md:1-382](file://docs/en/security.md#L1-L382)

### Diagnostic Tool: LogTool
- Actions: query_operations, query_tool_calls, query_conversations, export, get_system_info.
- Supports filtering by time ranges, success/failure, tool names, keywords, and exporting in JSON or text formats.

Operational guidance:
- Use export to collect evidence for incidents.
- Use get_system_info to verify IDs, language, AI client type, and minimum log level.

**Section sources**
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)

### Performance Monitoring
- PerformanceMonitor maintains rolling samples per operation name and computes average/min/max and counts.

Operational guidance:
- Record critical paths using Record(name, elapsed).
- Retrieve snapshots via GetRecord or GetAllRecords for dashboards.

**Section sources**
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

### Security and Permissions
- Executors enforce permission checks; outcomes are Allowed, Denied, or AskUser.
- Frequency cache reduces repetitive prompts; curator vs non-curator flows differ.
- Global ACL defines rules evaluated in order.

Operational guidance:
- For denied operations, review audit logs and adjust ACL or frequency cache as appropriate.
- Curator workflows may require interactive confirmation.

**Section sources**
- [security.md:1-382](file://docs/en/security.md#L1-L382)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)

### Plugin Development and Customization
- Plugins implement IPlugin with lifecycle methods OnLoad, OnStart, OnStop, OnUnload.
- Security sandbox restricts references; capabilities can be declared to allow specific namespaces.

Operational guidance:
- Validate plugin assembly references against allowed sets.
- Use capability attributes where supported to enable required access.

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [MinimalPlugin README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [security.md:316-356](file://docs/en/security.md#L316-L356)

## Dependency Analysis
High-level dependencies among key components:

```mermaid
graph LR
Config["Config"] --> LogManager["LogManager"]
LogManager --> FSProv["FileSystemLoggerProvider"]
LogManager --> SPDProv["SpeedyLoggerProvider"]
AuditLogger["AuditLogger"] --> LogManager
LogTool["LogTool"] --> LogManager
LogTool --> AuditLogger
PerfMon["PerformanceMonitor"] --> LogManager
```

**Diagram sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [FileSystemLoggerProvider.cs:1-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L1-L151)
- [SpeedyLoggerProvider.cs:1-135](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L1-L135)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

**Section sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Performance Considerations
- Adjust MinimumLogLevel to reduce overhead in production; use Debug/Trace only when diagnosing.
- Prefer SpeedyLoggerProvider for high-throughput environments; ensure compaction runs if using SpeedyPack-backed storage.
- Monitor performance metrics via PerformanceMonitor for hot paths.
- Clean up old logs and memories to prevent growth.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Installation and Build
- Missing dependencies: restore and rebuild the project.
- .NET SDK not found: install the required SDK and verify version.

Resolution steps:
- Run dependency restore and build commands.
- Install the correct .NET SDK and confirm availability.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### AI Connection Issues
- Ollama connection refused: ensure service is running and reachable.
- Model not found: pull the required model and list available models.
- Bailian 404: verify API key, model name, regional endpoint, and account access.
- Volcengine Ark failures: validate credentials, endpoint URL format, inference endpoint ID, and access.

Resolution steps:
- Check service status and connectivity.
- Pull missing models and verify endpoints.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Runtime Issues
- Port already in use: identify and terminate conflicting processes or change port.
- Being fails to start: verify soul file validity, AI client configuration, and inspect logs.
- Out of memory: increase heap size, reduce concurrent beings, clean old data, or switch to lower-memory variant.

Resolution steps:
- Free ports or reconfigure.
- Validate configuration and restart.
- Tune GC and cleanup resources.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Permission and Security
- Permission denied: list current permissions, grant via API or Web UI, and verify expiration behavior.
- Tool operation denied: update tool permissions at being or project level and reconcile conflicts.
- Security breach response: stop beings, revoke permissions, review audit logs, and restart with restricted permissions.

Resolution steps:
- Inspect and adjust ACL and per-being/project permissions.
- Use audit logs to trace decisions and reasons.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)
- [security.md:1-382](file://docs/en/security.md#L1-L382)

### Web UI and SSE
- Cannot access Web UI: verify server status, URL, firewall, and startup logs.
- SSE not working: check browser support, disable proxy buffering, and test network stability.
- Broken UI: clear cache, try different skin, check console errors, and disable extensions.

Resolution steps:
- Confirm server accessibility and browser compatibility.
- Clear caches and test alternative skins.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Storage and Data Integrity
- Cannot read/write data: check file permissions, storage path existence, disk space, and run with appropriate privileges.
- Data corruption: restore from backup, run storage checks, and repair corrupted files.
- SpeedyPack issues: use manager tool to check/repair .spk files, ensure index consistency, and trigger compaction if needed.

Resolution steps:
- Validate filesystem permissions and integrity.
- Use provided tools to repair and compact.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Tools and Plugins
- Tool not found: verify tool name, presence in Tools directory, rebuild, and implementation correctness.
- Tool returns error: check tool logs, input parameters, independent tests, and permissions.
- Plugin load failure: check forbidden references, declare capabilities, trusted whitelist, and interface implementation.
- Plugin tools not registered: ensure ITool implementation, public visibility, scanning invocation, and restart.

Resolution steps:
- Rebuild and validate tool/plugin contracts.
- Adjust capabilities and references per security policy.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)
- [security.md:316-356](file://docs/en/security.md#L316-L356)
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)

### Work Notes and Knowledge Network
- Cannot create work note: verify being state, write permissions, non-empty content, and logs.
- Note search no results: check spelling, case sensitivity, and increase max results.
- Knowledge query empty: verify subjects/predicates, add knowledge, and use fuzzy search.
- Knowledge validation failure: ensure triple format, confidence range, and duplicates.

Resolution steps:
- Validate inputs and permissions.
- Expand knowledge graph and refine queries.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Project Management and Workflow
- Cannot create project: ensure non-empty unique name, write permissions, and logs.
- Project data loss: verify directories, restore backups, and repair JSON files.
- Role assignment failure: confirm being membership, valid role, curator operator, and logs.
- Workflow cannot start: define template, set initial state, bind template to project, and check workflow logs.

Resolution steps:
- Fix naming and permissions.
- Restore data and validate templates.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)

### Debugging and Logs
- Enable verbose logging by adjusting minimum log level.
- Locate logs under the configured data directory and view in real time.
- Attach debugger to Default or Fast variants in Debug configuration.

Resolution steps:
- Set MinimumLogLevel to Debug/Trace.
- Tail logs and attach IDE debugger.

**Section sources**
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)

### System Health Monitoring
- Use LogTool to export logs and gather system information.
- Review audit logs for permission decisions and reasons.
- Track performance metrics for critical operations.

Resolution steps:
- Export logs for analysis.
- Correlate performance spikes with logs and audits.

**Section sources**
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

## Conclusion
Use the logging and audit subsystems to diagnose issues quickly, tune performance by adjusting log levels and storage backends, and secure operations through permissions and ACLs. For plugin and agent customization, adhere to security constraints and capability declarations. Employ diagnostic tools to export and analyze logs, and monitor performance to maintain system health.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Frequently Asked Questions

- How do I increase log verbosity?
  - Set MinimumLogLevel to Debug or Trace and reload configuration.

- Where are logs stored?
  - Under the configured data directory in the logging provider’s folder structure.

- How can I export logs for analysis?
  - Use LogTool export action in JSON or text format with optional time range.

- Why are some operations denied?
  - Check audit logs for reasons and adjust ACL or frequency cache accordingly.

- How do I fix plugin load failures?
  - Remove forbidden references, declare required capabilities, and ensure trusted assemblies only.

- How do I handle out-of-memory conditions?
  - Increase heap size, reduce concurrency, clean old data, or switch to a lower-memory variant.

- How do I monitor performance?
  - Record timings with PerformanceMonitor and review snapshots for hotspots.

- How do I reset or recover from a crash?
  - Restart the application, restore from backup if necessary, and verify configuration.

**Section sources**
- [LogManager.cs:1-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L408)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [LogTool.cs:1-699](file://src/SiliconLife.Common/Tools/LogTool.cs#L1-L699)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [security.md:1-382](file://docs/en/security.md#L1-L382)
- [troubleshooting.md:1-746](file://docs/en/troubleshooting.md#L1-L746)