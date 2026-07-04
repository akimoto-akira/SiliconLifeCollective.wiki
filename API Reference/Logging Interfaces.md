# Logging Interfaces

<cite>
**Referenced Files in This Document**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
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
This document provides detailed API documentation for the logging system interfaces and their implementations. It covers:
- ILogger interface with structured logging methods, log level filtering, and message formatting
- ILoggerProvider for custom logger implementations
- ILogReader for log retrieval and querying
- LogEntry structure for log data representation
- Examples of implementing custom providers, configuring log levels, and integrating with external systems
- Guidance on log rotation, performance optimization, and structured log analysis patterns

The logging subsystem is designed to be extensible, performant, and safe under concurrent access, with a central manager that distributes entries to multiple providers and supports reading logs from providers that implement ILogReader.

## Project Structure
The logging interfaces and core logic reside in the Core project, while concrete providers are implemented in Default and Fast packages. The application bootstraps providers during startup and exposes read APIs via controllers and tools.

```mermaid
graph TB
subgraph "Core"
A["ILogger"]
B["ILoggerProvider"]
C["ILogReader"]
D["LogEntry"]
E["LogLevel"]
F["LogManager"]
end
subgraph "Default Provider"
G["ConsoleLoggerProvider"]
H["FileSystemLoggerProvider"]
end
subgraph "Fast Provider"
I["SpeedyLoggerProvider"]
end
subgraph "App Integration"
J["Program (Default)"]
K["Program (Fast)"]
L["LogController"]
M["LogTool"]
end
A --> F
B --> F
C --> F
D --> F
E --> F
G --> B
H --> B
H --> C
I --> B
I --> C
J --> F
K --> F
L --> F
M --> F
```

**Diagram sources**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)

**Section sources**
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)

## Core Components
- ILogger: Defines category-scoped logging with level-specific helpers and IsEnabled checks. Supports beingId scoping and formatted messages.
- ILoggerProvider: Defines where and how logs are written, including per-provider MinimumLevel and Flush/Dispose lifecycle.
- ILogReader: Enables querying logs with time range, beingId, systemOnly, levelFilter, and maxCount.
- LogEntry: Immutable record of a single log event with timestamp, level, category, message, optional exception, and BeingId.
- LogLevel: Enumerates severity levels from Trace to Critical plus None.
- LogManager: Singleton manager that creates category-scoped loggers, enforces global minimum level, distributes entries to providers, flushes providers, and aggregates reads from ILogReader providers.

Key behaviors:
- GlobalMinimumLevel is cached and refreshed from configuration to avoid lock recursion.
- Logger.MinimumLevel can further restrict output per category.
- Providers can independently filter by MinimumLevel.
- ReadLogs merges results from all providers implementing ILogReader, sorts by timestamp descending, and applies maxCount.

**Section sources**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

## Architecture Overview
The logging architecture follows a provider-based design with a central manager:
- Callers obtain an ILogger via LogManager.GetLogger(category or type).
- Log calls construct a LogEntry and pass it to LogManager.DistributeLog.
- LogManager filters by GlobalMinimumLevel and per-provider IsEnabled, then invokes WriteLog on each provider.
- Providers may also implement ILogReader to support querying; LogManager.ReadLogs aggregates and sorts results.

```mermaid
sequenceDiagram
participant Caller as "Caller Code"
participant Logger as "ILogger (LoggerImpl)"
participant Manager as "LogManager"
participant ProviderA as "ConsoleLoggerProvider"
participant ProviderB as "FileSystemLoggerProvider"
participant Reader as "ILogReader"
Caller->>Logger : Info/Debug/Error(...)
Logger->>Logger : IsEnabled(level)?
alt enabled
Logger->>Manager : DistributeLog(LogEntry)
Manager->>Manager : Check GlobalMinimumLevel
loop for each provider
Manager->>ProviderA : IsEnabled(level)?
alt enabled
Manager->>ProviderA : WriteLog(entry)
else disabled
Manager-->>ProviderA : skip
end
Manager->>ProviderB : IsEnabled(level)?
alt enabled
Manager->>ProviderB : WriteLog(entry)
else disabled
Manager-->>ProviderB : skip
end
end
else disabled
Logger-->>Caller : no-op
end
Note over Manager,Reader : Reading path
Caller->>Manager : ReadLogs(filters)
Manager->>ProviderB : if implements ILogReader -> ReadLogs(filters)
Manager->>Manager : Merge + Sort desc + Apply maxCount
Manager-->>Caller : List<LogEntry>
```

**Diagram sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)

## Detailed Component Analysis

### ILogger Interface
Responsibilities:
- Category-scoped logging with helper methods for Trace, Debug, Info, Warn, Error, Critical.
- Overloads for plain messages, formatted strings, and exceptions.
- Per-logger MinimumLevel and IsEnabled(level) to short-circuit expensive operations.
- beingId parameter allows associating logs with specific silicon beings; null indicates system-level logs.

Usage patterns:
- Obtain via LogManager.Instance.GetLogger(typeof(T)) or GetLogger("Category").
- Prefer IsEnabled before building expensive arguments.
- Use formatted overloads to defer string construction until needed.

**Section sources**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

### ILoggerProvider Interface
Responsibilities:
- Name identification and MinimumLevel filtering.
- WriteLog(LogEntry) to persist or emit logs.
- IsEnabled(LogLevel), Flush(), Dispose() lifecycle.

Implementation notes:
- ConsoleLoggerProvider writes colored console output and formats entries.
- FileSystemLoggerProvider persists JSON records using a time-based storage abstraction and implements ILogReader.
- SpeedyLoggerProvider uses a compact pack-backed time storage and implements ILogReader.

**Section sources**
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)

### ILogReader Interface
Responsibilities:
- ReadLogs with filters: startTime, endTime, beingId, systemOnly, levelFilter, maxCount.
- Returns ordered list of LogEntry matching criteria.

Integration:
- LogManager.ReadLogs queries all providers implementing ILogReader, merges results, sorts by timestamp descending, and applies maxCount.

**Section sources**
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

### LogEntry Structure
Fields:
- BeingId, Timestamp, Level, Category, Message, Exception.
- ToString() produces a human-readable line suitable for console/file outputs.

Design considerations:
- Immutable after construction.
- Timestamps are UTC when created by the logger implementation.

**Section sources**
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)

### LogLevel Enumeration
Levels:
- Trace, Debug, Information, Warning, Error, Critical, None.
- Used for filtering at both logger and provider levels.

**Section sources**
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)

### LogManager
Responsibilities:
- Singleton access and provider management (AddProvider, RemoveProvider).
- Category-scoped logger creation and caching.
- Distribution of LogEntry to providers with global and per-provider filtering.
- Flush and Clear lifecycle control.
- Aggregated ReadLogs across ILogReader providers.

Concurrency and safety:
- Thread-safe provider list access with locks.
- GlobalMinimumLevel cached to avoid Config lock recursion during logging.

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

### Concrete Providers

#### ConsoleLoggerProvider
- Writes to console with optional colorization based on level.
- No buffering; Flush is a no-op.
- Implements ILoggerProvider only.

**Section sources**
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)

#### FileSystemLoggerProvider
- Persists logs as JSON records into a directory-based time storage.
- Implements ILogReader with filters applied during query.
- Uses IncompleteDate keys for time-partitioned storage.

**Section sources**
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)

#### SpeedyLoggerProvider
- Stores logs in a shared .spk file via SpeedyTimeStorage.
- Optimizes recent reads using QueryLatest when no time range is specified.
- Implements ILogReader with filters applied post-retrieval.

**Section sources**
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)

### Configuration and Initialization
- Program entry points register providers:
  - Default: ConsoleLoggerProvider and FileSystemLoggerProvider.
  - Fast: SpeedyLoggerProvider.
- GlobalMinimumLevel is updated from configuration during initialization and after loading config.

**Section sources**
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

### Usage in Application
- Controllers and tools consume LogManager.Instance to read logs for UI and automation.
- Example endpoints/tools parse query parameters and call ReadLogs with filters.

**Section sources**
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)

## Dependency Analysis
High-level dependencies:
- LogManager depends on ILoggerProvider and ILogReader contracts.
- Providers depend on storage abstractions (time storage) and optionally JSON serialization.
- Application components depend on LogManager for both writing and reading.

```mermaid
classDiagram
class ILogger {
+string Category
+LogLevel MinimumLevel
+Log(beingId, level, message)
+Log(beingId, level, format, args)
+IsEnabled(level) bool
}
class ILoggerProvider {
+string Name
+LogLevel MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
class ILogReader {
+ReadLogs(startTime, endTime, beingId, systemOnly, levelFilter, maxCount) LogEntry[]
}
class LogEntry {
+Guid? BeingId
+DateTime Timestamp
+LogLevel Level
+string Category
+string Message
+Exception? Exception
}
class LogLevel
class LogManager {
+GetLogger(category/type) ILogger
+AddProvider(provider)
+RemoveProvider(provider)
+Flush()
+Clear()
+ReadLogs(...) LogEntry[]
}
class ConsoleLoggerProvider
class FileSystemLoggerProvider
class SpeedyLoggerProvider
LogManager --> ILogger : "creates"
LogManager --> ILoggerProvider : "uses"
LogManager --> ILogReader : "queries"
ConsoleLoggerProvider ..|> ILoggerProvider
FileSystemLoggerProvider ..|> ILoggerProvider
FileSystemLoggerProvider ..|> ILogReader
SpeedyLoggerProvider ..|> ILoggerProvider
SpeedyLoggerProvider ..|> ILogReader
LogEntry <.. LogManager
LogLevel <.. LogEntry
```

**Diagram sources**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

## Performance Considerations
- Early exits:
  - ILogger.IsEnabled prevents constructing messages and creating LogEntry when below thresholds.
  - Provider.IsEnabled avoids unnecessary IO.
- GlobalMinimumLevel caching:
  - LogManager caches the global threshold to avoid acquiring Config locks during hot paths.
- Concurrency:
  - Provider list is copied under lock before iteration to minimize contention.
  - Provider failures are isolated; exceptions do not affect other providers.
- Storage efficiency:
  - SpeedyLoggerProvider uses QueryLatest for recent reads without time-range filters.
  - FileSystemLoggerProvider partitions by time keys to reduce scan scope.
- Formatting cost:
  - Prefer IsEnabled checks around expensive argument evaluation.
  - Use formatted overloads to defer string interpolation until necessary.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Logs not appearing:
  - Verify GlobalMinimumLevel and per-provider MinimumLevel settings.
  - Ensure providers are registered during startup.
- Missing exceptions:
  - Confirm you use overloads that accept Exception.
- Slow reads:
  - Use time-range filters and maxCount to limit result sets.
  - Prefer SpeedyLoggerProvider for high-throughput scenarios.
- Lock recursion warnings:
  - Avoid logging inside Config write-lock contexts; LogManager.UpdateGlobalMinimumLevel is provided for safe refresh outside locks.

Operational tips:
- Flush providers before shutdown to ensure persistence.
- Use ReadLogs via controller/tool endpoints to validate filtering behavior.

**Section sources**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)

## Conclusion
The logging system provides a clean, extensible interface for structured logging with robust filtering and multi-provider distribution. Implementations cover console output, file-based persistence, and high-performance packed storage. With centralized configuration-driven filtering and safe concurrency, it supports both development-time diagnostics and production-grade observability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary

- ILogger
  - Properties: Category, MinimumLevel
  - Methods: Log(...), Trace(...), Debug(...), Info(...), Warn(...), Error(...), Critical(...), IsEnabled(level)
  - Notes: beingId associates logs with a silicon being; null for system-level.

- ILoggerProvider
  - Properties: Name, MinimumLevel
  - Methods: WriteLog(entry), IsEnabled(level), Flush(), Dispose()

- ILogReader
  - Method: ReadLogs(startTime, endTime, beingId, systemOnly, levelFilter, maxCount)

- LogEntry
  - Fields: BeingId, Timestamp, Level, Category, Message, Exception
  - Behavior: ToString() returns a formatted line.

- LogLevel
  - Values: Trace, Debug, Information, Warning, Error, Critical, None

- LogManager
  - Access: Instance
  - Methods: AddProvider, RemoveProvider, GetLogger(category/type), Flush, Clear, ReadLogs(...)
  - Properties: GlobalMinimumLevel, ProviderCount

**Section sources**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

### Implementation Examples

- Custom provider pattern:
  - Implement ILoggerProvider with Name, MinimumLevel, WriteLog, IsEnabled, Flush, Dispose.
  - Optionally implement ILogReader to enable querying.
  - Register via LogManager.Instance.AddProvider during application startup.

- Configuring log levels:
  - Set MinimumLogLevel in configuration; LogManager updates GlobalMinimumLevel accordingly.
  - Adjust per-provider MinimumLevel for fine-grained control.

- Integrating with external systems:
  - In WriteLog, forward entries to external sinks (e.g., HTTP, queue, metrics).
  - Implement ILogReader to expose external logs through ReadLogs.

- Log rotation:
  - For file-based providers, rotate by time partitioning (as seen with IncompleteDate keys).
  - On rotation, close current writer and open a new one; ensure Flush before switching.

- Structured log analysis patterns:
  - Use ReadLogs filters to slice by time ranges, beingId, and level.
  - Aggregate counts and error rates over windows for dashboards.
  - Export tool-call logs for auditing and correlation.

**Section sources**
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)