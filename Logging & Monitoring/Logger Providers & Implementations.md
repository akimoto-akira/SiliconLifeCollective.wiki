# Logger Providers & Implementations

<cite>
**Referenced Files in This Document**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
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
This document explains the logger provider implementations and how to build custom providers in the project. It covers:
- ConsoleLoggerProvider: formatting, color coding, and output redirection
- FileSystemLoggerProvider: file rotation, retention policies, log file management, and disk space considerations
- Practical examples for implementing custom ILoggerProvider derivatives
- Provider lifecycle management, error handling, and performance optimization techniques

## Project Structure
The logging subsystem is composed of:
- Core interfaces and runtime: ILogger, ILoggerProvider, LogEntry, LogLevel, LogManager
- Default providers: ConsoleLoggerProvider, FileSystemLoggerProvider
- Storage backend: FileSystemTimeStorage (used by FileSystemLoggerProvider)
- Application bootstrap: Program registers providers at startup
- Web UI: LogController reads and renders logs from the file system

```mermaid
graph TB
subgraph "Core Logging"
IL["ILogger"]
IP["ILoggerProvider"]
LE["LogEntry"]
LL["LogLevel"]
LM["LogManager"]
end
subgraph "Default Providers"
CLP["ConsoleLoggerProvider"]
FLPP["FileSystemLoggerProvider"]
end
subgraph "Storage"
FTS["FileSystemTimeStorage"]
end
subgraph "App Bootstrap"
PRG["Program"]
end
subgraph "Web UI"
LCTRL["LogController"]
end
IL --> LM
IP --> LM
LE --> LM
LL --> LM
LM --> CLP
LM --> FLPP
FLPP --> FTS
PRG --> LM
LCTRL --> FTS
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [ConsoleLoggerProvider.cs:22-170](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L170)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [Program.cs:23-138](file://src/SiliconLife.Default/Program.cs#L23-L138)
- [LogController.cs:18-215](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L215)

**Section sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConsoleLoggerProvider.cs:22-170](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L170)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [Program.cs:23-138](file://src/SiliconLife.Default/Program.cs#L23-L138)
- [LogController.cs:18-215](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L215)

## Core Components
- ILogger: Logger interface with typed convenience methods for each LogLevel and formatting support.
- ILoggerProvider: Provider contract with Name, MinimumLevel, WriteLog, IsEnabled, Flush, and Dispose.
- LogEntry: Immutable container for timestamp, level, category, message, and optional exception.
- LogLevel: Ordered enumeration of severity levels.
- LogManager: Singleton that manages providers, distributes logs, and applies global minimum level filtering.

Key behaviors:
- GlobalMinimumLevel is taken from configuration and applied before provider-level checks.
- WriteLog failures are isolated per provider to avoid affecting others.
- Flush and Dispose are invoked per-provider with guarded calls.

**Section sources**
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [LogManager.cs:191-211](file://src/SiliconLife.Core/Logging/LogManager.cs#L191-L211)
- [LogManager.cs:216-243](file://src/SiliconLife.Core/Logging/LogManager.cs#L216-L243)

## Architecture Overview
The logging pipeline:
- Application code obtains an ILogger from LogManager by category/type.
- ILogger.Log constructs a LogEntry and delegates to LogManager.
- LogManager filters by global minimum level and per-provider IsEnabled, then calls WriteLog on each provider.
- ConsoleLoggerProvider writes to console with optional color coding.
- FileSystemLoggerProvider serializes LogEntry to JSON and writes via FileSystemTimeStorage into a time-indexed directory structure.

```mermaid
sequenceDiagram
participant App as "Application"
participant Logger as "ILogger"
participant Manager as "LogManager"
participant Console as "ConsoleLoggerProvider"
participant FS as "FileSystemLoggerProvider"
participant Store as "FileSystemTimeStorage"
App->>Logger : Log(level, message[, exception])
Logger->>Manager : DistributeLog(entry)
Manager->>Console : WriteLog(entry) [if IsEnabled]
Manager->>FS : WriteLog(entry) [if IsEnabled]
FS->>Store : Write(key, timestamp, bytes)
Note over Console,FS : Exceptions in one provider do not affect others
```

**Diagram sources**
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [FileSystemLoggerProvider.cs:46-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L46-L61)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

**Section sources**
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)

## Detailed Component Analysis

### ConsoleLoggerProvider
Responsibilities:
- Writes formatted log entries to console with optional color coding based on LogLevel.
- Supports toggling colors via a property.
- Thread-safe via a private lock object.
- Implements ILoggerProvider lifecycle: IsEnabled, Flush (no-op), Dispose.

Formatting and color coding:
- Uses level-specific colors for console output.
- Prints timestamp, level, category, and message.
- When an exception is present, prints exception details in red (if colors enabled).

Output redirection:
- Uses Console.WriteLine for output. To redirect, configure console redirection at process or host level.

Lifecycle and error handling:
- Uses a disposed flag to guard against repeated disposal.
- Uses try/finally to restore console foreground color after writing.

```mermaid
classDiagram
class ILoggerProvider {
+string Name
+LogLevel MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
class ConsoleLoggerProvider {
-object _lock
-bool _disposed
-bool _useColors
+string Name
+LogLevel MinimumLevel
+bool UseColors
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
-GetLevelColor(level) ConsoleColor
-FormatEntry(entry) string
}
ILoggerProvider <|.. ConsoleLoggerProvider
```

**Diagram sources**
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ConsoleLoggerProvider.cs:22-170](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L170)

**Section sources**
- [ConsoleLoggerProvider.cs:22-170](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L170)

### FileSystemLoggerProvider
Responsibilities:
- Serializes LogEntry to a compact JSON DTO and writes to FileSystemTimeStorage under a default key.
- Uses a configurable minimum level and excludes None level.

Log file management:
- Uses a time-indexed directory layout under a “Log” subfolder of the configured data directory.
- Each second becomes a separate file, enabling precise time-based retrieval and deletion.

Retention and rotation:
- No automatic rotation or retention policy is implemented in the provider.
- Retention is managed by deleting or pruning directories/time ranges in FileSystemTimeStorage.

Disk space considerations:
- Time-indexed files are small single-line JSON records.
- Deleting entire key directories removes all logs for that key.
- Use the storage’s DeleteRange and directory cleanup helpers to manage disk usage.

```mermaid
classDiagram
class FileSystemLoggerProvider {
-FileSystemTimeStorage _storage
-JsonSerializerOptions _jsonOptions
+string Name
+LogLevel MinimumLevel
+FileSystemLoggerProvider(config)
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
class FileSystemTimeStorage {
+Write(key, timestamp, data)
+DeleteRange(key, range) int
+Query<T>(key, range) List<TimeEntry<T>>
+Search<T>(key, keyword, maxCount) List<TimeEntry<T>>
-CleanEmptyDirs(rootDir)
}
FileSystemLoggerProvider --> FileSystemTimeStorage : "writes records"
```

**Diagram sources**
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

**Section sources**
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)
- [FileSystemTimeStorage.cs:349-378](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L349-L378)
- [FileSystemTimeStorage.cs:567-576](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L567-L576)

### Web Log Viewer (LogController)
The LogController reads logs from the file system and presents them via an API endpoint:
- Lists logs under the “Log/default” directory.
- Applies date range and level filters.
- Parses JSON entries and converts numeric/log level enums to strings.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "LogController"
participant FS as "FileSystemTimeStorage"
participant Store as "File System"
Client->>Ctrl : GET /api/logs/list?level&startDate&endDate&page&pageSize
Ctrl->>FS : Read files under Log/default
FS-->>Ctrl : JSON entries per second file
Ctrl->>Ctrl : Filter by level/date range
Ctrl-->>Client : JSON { logs, page, pageSize, total, totalPages }
```

**Diagram sources**
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

**Section sources**
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)

### Provider Lifecycle Management
- Registration: Program registers ConsoleLoggerProvider and FileSystemLoggerProvider at startup.
- Distribution: LogManager maintains a thread-safe list of providers and distributes logs to all enabled providers.
- Flush: LogManager iterates providers and calls Flush with guarded exceptions.
- Dispose: LogManager clears providers and disposes them with guarded exceptions.

```mermaid
flowchart TD
Start(["Startup"]) --> RegConsole["Add ConsoleLoggerProvider"]
RegConsole --> RegFS["Add FileSystemLoggerProvider(config)"]
RegFS --> Run["Application Runtime"]
Run --> Log["Logger.Log(...)"]
Log --> Distribute["LogManager.DistributeLog(entry)"]
Distribute --> Enabled{"Provider IsEnabled?"}
Enabled --> |Yes| Write["provider.WriteLog(entry)"]
Enabled --> |No| Skip["Skip provider"]
Write --> End(["Done"])
Skip --> End
```

**Diagram sources**
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

**Section sources**
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)
- [LogManager.cs:71-102](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L102)
- [LogManager.cs:191-211](file://src/SiliconLife.Core/Logging/LogManager.cs#L191-L211)
- [LogManager.cs:216-243](file://src/SiliconLife.Core/Logging/LogManager.cs#L216-L243)

## Dependency Analysis
- ConsoleLoggerProvider depends on Console APIs and LogEntry formatting.
- FileSystemLoggerProvider depends on FileSystemTimeStorage and JSON serialization.
- LogManager depends on configuration for GlobalMinimumLevel and coordinates provider distribution.
- LogController depends on FileSystemTimeStorage to enumerate and parse log files.

```mermaid
graph LR
LM["LogManager"] --> CLP["ConsoleLoggerProvider"]
LM --> FLPP["FileSystemLoggerProvider"]
FLPP --> FTS["FileSystemTimeStorage"]
LCTRL["LogController"] --> FTS
PRG["Program"] --> LM
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConsoleLoggerProvider.cs:22-170](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L170)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [Program.cs:23-138](file://src/SiliconLife.Default/Program.cs#L23-L138)
- [LogController.cs:18-215](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L215)

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [ConfigDataBase.cs:66-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L66-L70)

## Performance Considerations
- Console output:
  - Color changes and Console.ForegroundColor switching are lightweight but still introduce overhead. Disable colors in high-throughput environments.
  - Console I/O is synchronous; consider batching or offloading to reduce contention.
- File system logging:
  - Single-line JSON writes per second are efficient. Avoid excessive small writes by aggregating when appropriate.
  - Time-indexed directories scale well; however, very high-frequency writes can still create many files. Monitor directory depth and consider external log aggregation if needed.
- Provider isolation:
  - LogManager catches exceptions per provider to prevent cascading failures. Keep providers minimal and robust.
- Global minimum level:
  - Configure GlobalMinimumLevel to filter early and reduce unnecessary work across providers.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- No logs appear in console:
  - Verify provider registration and that MinimumLevel allows the desired levels.
  - Ensure UseColors is set appropriately; disable colors if output is redirected.
- File logs missing:
  - Confirm the Log folder exists under the configured data directory.
  - Check that FileSystemLoggerProvider is registered and not filtered by IsEnabled.
  - Use LogController to verify files exist under Log/default and are readable.
- Disk space concerns:
  - Use FileSystemTimeStorage.DeleteRange to prune old logs by time range.
  - Periodically clean empty directories with CleanEmptyDirs semantics.
- Provider exceptions:
  - LogManager isolates provider exceptions; check provider-specific logs or enable verbose logging for that provider.

**Section sources**
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [FileSystemLoggerProvider.cs:46-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L46-L61)
- [FileSystemTimeStorage.cs:349-378](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L349-L378)
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [LogManager.cs:172-185](file://src/SiliconLife.Core/Logging/LogManager.cs#L172-L185)

## Conclusion
The logging system provides a flexible, extensible foundation:
- ConsoleLoggerProvider offers immediate visibility with color-coded output.
- FileSystemLoggerProvider delivers durable, time-indexed logs suitable for diagnostics and auditing.
- LogManager ensures robust distribution, filtering, and lifecycle management.
- Custom providers can be built by implementing ILoggerProvider and registering them with LogManager.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples: Implementing Custom Providers
- Minimal provider template:
  - Implement ILoggerProvider with Name, MinimumLevel, WriteLog, IsEnabled, Flush, and Dispose.
  - Apply IsEnabled(entry.Level) checks to honor provider-level thresholds.
  - Optionally integrate with external sinks (e.g., databases, remote APIs).
- Configuration options:
  - Expose properties for connection strings, categories, or formatting preferences.
  - Bind to configuration via constructor parameters (as seen with FileSystemLoggerProvider).
- Integration patterns:
  - Register providers in Program or a DI container before application runtime.
  - Use LogManager.AddProvider to add providers dynamically if needed.
- Lifecycle and error handling:
  - Wrap external I/O in try/catch blocks; log provider failures without crashing the app.
  - Implement Flush to ensure pending writes are committed.
  - Implement Dispose to release unmanaged resources.

**Section sources**
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
- [Program.cs:30-50](file://src/SiliconLife.Default/Program.cs#L30-L50)