# Performance Optimization

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
- [Crc32.cs](file://src/SiliconLife.Speedy/Internal/Crc32.cs)
- [PathNormalizer.cs](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs)
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [PackFileReader.cs](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs)
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [FreeList.cs](file://src/SiliconLife.Speedy/Internal/FreeList.cs)
- [FlexibleEnumConverter.cs](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs)
- [IncompleteDateJsonConverter.cs](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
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
This document provides comprehensive performance optimization guidance for the SpeedyPack storage engine. It covers storage engine tuning, caching strategies, monitoring, and configuration options. It also explains CRC32 integrity checks, path normalization, entry caching, JSON serialization optimizations, and performance monitoring. Practical benchmarking, regression testing, and capacity planning guidance are included, along with memory and disk I/O tuning recommendations and concurrent access performance tips.

## Project Structure
SpeedyPack is implemented in the SiliconLife.Speedy assembly with a layered design:
- Public API: SpeedyPack and SpeedyPackOptions
- Internal subsystems: DirectoryMap, EntryCache, WriteQueue, WriteAheadLog, PackFileWriter, PackFileReader, FreeList, PathNormalizer, Crc32
- JSON serialization helpers: FlexibleEnumConverter, IncompleteDateJsonConverter
- Monitoring: PerformanceMonitor

```mermaid
graph TB
subgraph "Public API"
SP["SpeedyPack"]
OPT["SpeedyPackOptions"]
end
subgraph "Internal Engine"
DM["DirectoryMap"]
EC["EntryCache"]
WQ["WriteQueue"]
WAL["WriteAheadLog"]
PFW["PackFileWriter"]
PFR["PackFileReader"]
FL["FreeList"]
PN["PathNormalizer"]
CRC["Crc32"]
end
subgraph "Serialization"
FEC["FlexibleEnumConverter"]
IDC["IncompleteDateJsonConverter"]
end
SP --> DM
SP --> EC
SP --> WQ
SP --> PFR
SP --> PFW
WQ --> WAL
WQ --> PFW
WQ --> DM
WQ --> EC
PFW --> FL
PFR --> CRC
WAL --> CRC
SP --> PN
SP --> FEC
SP --> IDC
```

**Diagram sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [DirectoryMap.cs:20-148](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L148)
- [EntryCache.cs:21-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L151)
- [WriteQueue.cs:27-222](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L222)
- [WriteAheadLog.cs:42-377](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L377)
- [PackFileWriter.cs:34-288](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L288)
- [PackFileReader.cs:22-118](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L118)
- [FreeList.cs:28-151](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L151)
- [PathNormalizer.cs:22-102](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L102)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [IncompleteDateJsonConverter.cs:24-101](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L101)

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)

## Core Components
- SpeedyPack: Public entry point integrating DirectoryMap, EntryCache, WriteQueue, and WAL for crash-consistent, high-throughput reads/writes.
- SpeedyPackOptions: Tunable cache limits, TTL, and read-only mode.
- DirectoryMap: In-memory directory index for O(log n) path lookups.
- EntryCache: TTL/LRU cache with pinned entries to protect in-flight writes.
- WriteQueue: Asynchronous batch processor coordinating WAL pre-write, main file writes, atomic commit, and WAL truncation.
- WriteAheadLog: Persistent record of pending operations with CRC integrity and commit markers.
- PackFileWriter: 4K-aligned allocator with dual-header atomic commit protocol.
- PackFileReader: Dual-header selection and directory loading.
- FreeList: Fragmentation-aware free-space management.
- PathNormalizer: Canonical path normalization for consistent lookups.
- Crc32: IEEE 802.3 CRC for integrity checks.
- JSON converters: FlexibleEnumConverter and IncompleteDateJsonConverter for robust serialization.

**Section sources**
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)
- [DirectoryMap.cs:20-148](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L148)
- [EntryCache.cs:21-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L151)
- [WriteQueue.cs:27-222](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L222)
- [WriteAheadLog.cs:42-377](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L377)
- [PackFileWriter.cs:34-288](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L288)
- [PackFileReader.cs:22-118](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L118)
- [FreeList.cs:28-151](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L151)
- [PathNormalizer.cs:22-102](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L102)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [IncompleteDateJsonConverter.cs:24-101](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L101)

## Architecture Overview
The engine uses a write-behind pipeline with crash-consistency guarantees:
- Reads: EntryCache → DirectoryMap → PackFileReader
- Writes: EntryCache (pinned) → WriteQueue → WAL → PackFileWriter → DirectoryMap update → WAL truncate → EntryCache unpinned
- Atomic commit: dual-header slots, fsync ordering, and CRC validation

```mermaid
sequenceDiagram
participant App as "Caller"
participant SP as "SpeedyPack"
participant EC as "EntryCache"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PFW as "PackFileWriter"
participant DM as "DirectoryMap"
App->>SP : Write(path,data,contentType)
SP->>EC : Set(normalizedPath, data, pinned=true)
SP->>WQ : Enqueue(WriteEntry)
WQ->>WAL : AppendBatch(ops)+fsync
WQ->>PFW : AppendEntry()+WriteDirectoryAndCommit()
PFW-->>DM : Snapshot() and update
WQ->>WAL : Truncate()
WQ->>EC : Unpin(normalizedPath)
```

**Diagram sources**
- [SpeedyPack.cs:204-241](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L241)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-110](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L110)
- [PackFileWriter.cs:190-237](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L237)
- [EntryCache.cs:107-120](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L107-L120)

## Detailed Component Analysis

### Storage Engine Tuning
- Dual-header atomic commit: Ensures at least one valid header is always available; reduces recovery complexity.
- Copy-on-Write data writes: Prevents blocking reads and avoids head-of-line blocking during compaction.
- 4K alignment and FreeList: Reduces fragmentation and improves sequential I/O locality.
- WAL pre-write: Guarantees crash recovery by replaying committed batches.

Optimization levers:
- Increase MaxCacheEntries and tune EntryCacheTtl for hot-path throughput vs. memory usage.
- Adjust ReadOnly mode for read-heavy workloads.
- Use CompactAsync to reclaim space and reduce directory churn.

**Section sources**
- [PackFileWriter.cs:34-237](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L237)
- [WriteAheadLog.cs:42-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L183)
- [FreeList.cs:28-151](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L151)
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)

### Caching Strategies
- EntryCache: TTL-based eviction with LRU among non-pinned entries; pinned entries survive until persisted.
- DirectoryMap: Fast lookup for persisted entries; combined with EntryCache for hybrid read performance.
- PathNormalization: Canonical paths minimize cache misses and improve hit rates.

Recommendations:
- Size cache to match hot-set frequency; increase MaxCacheEntries for bursty workloads.
- Tune EntryCacheTtl to balance freshness and memory pressure.
- Normalize all paths at write/read boundaries to maximize cache hits.

**Section sources**
- [EntryCache.cs:21-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L151)
- [DirectoryMap.cs:20-148](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L148)
- [PathNormalizer.cs:22-102](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L102)
- [SpeedyPack.cs:244-278](file://src/SiliconLife.Speedy/SpeedyPack.cs#L244-L278)

### Performance Monitoring
- PerformanceMonitor: Rolling window statistics for named operations with average/min/max execution times and counts.
- Use it to track read/write latencies, compaction overhead, and WAL replay costs.

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### SpeedyPack Configuration Options
- EntryCacheTtl: Controls per-entry TTL; default 5 minutes.
- MaxCacheEntries: Upper bound for cache size; default 100,000.
- ReadOnly: Disables writes and enables read-only optimizations.

Tuning guidelines:
- Higher MaxCacheEntries for higher concurrency and larger working sets.
- Shorter EntryCacheTtl for stricter freshness; longer TTL for lower CPU overhead.
- Enable ReadOnly for read-dominant scenarios.

**Section sources**
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)

### CRC32 Integrity Implementation
- Used for header slots and WAL records to detect corruption and discard incomplete writes.
- Computed over record bodies and validated on read.

Operational impact:
- Robust crash recovery by skipping invalid records.
- Minimal CPU overhead due to precomputed lookup table.

**Section sources**
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [WriteAheadLog.cs:258-352](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L258-L352)
- [PackFileReader.cs:49-62](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L62)

### Path Normalization
- Lowercase, forward-slash separators, trim leading/trailing slashes, collapse duplicates.
- Ensures consistent internal representation and improves cache locality.

**Section sources**
- [PathNormalizer.cs:22-102](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L102)
- [SpeedyPack.cs:208-208](file://src/SiliconLife.Speedy/SpeedyPack.cs#L208-L208)

### Entry Caching for Frequently Accessed Data
- Pin entries during write to prevent eviction until persistence completes.
- Unpin after successful commit to allow TTL/LRU eviction.

**Section sources**
- [EntryCache.cs:55-120](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L55-L120)
- [WriteQueue.cs:204-205](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L204-L205)

### JSON Serialization Optimizations
- FlexibleEnumConverter: Accepts string or numeric enum values during deserialization; serializes as strings for readability.
- IncompleteDateJsonConverter: Handles readonly structs without parameterless constructors.

Benefits:
- Backward compatibility for enum values.
- Reliable serialization of complex temporal types.

**Section sources**
- [FlexibleEnumConverter.cs:25-70](file://src/SiliconLife.Default/Storage/FlexibleEnumConverter.cs#L25-L70)
- [IncompleteDateJsonConverter.cs:24-101](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L101)
- [SpeedyPack.cs:39-57](file://src/SiliconLife.Speedy/SpeedyPack.cs#L39-L57)

### File Statistics and Metadata
- SpkFileInfo exposes file size, header info, and entry counts by content type.

Use cases:
- Capacity planning and growth monitoring.
- Detecting content-type skew impacting compression and access patterns.

**Section sources**
- [SpkFileInfo.cs:19-31](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L31)
- [SpeedyPack.cs:303-333](file://src/SiliconLife.Speedy/SpeedyPack.cs#L303-L333)

## Dependency Analysis
```mermaid
classDiagram
class SpeedyPack {
+Open(filePath, options)
+Create(filePath, options)
+Write(path, data, contentType)
+Read~T~(path)
+Delete(path)
+FlushAsync()
+CompactAsync()
+GetFileInfo()
}
class SpeedyPackOptions {
+EntryCacheTtl
+MaxCacheEntries
+ReadOnly
}
class DirectoryMap
class EntryCache
class WriteQueue
class WriteAheadLog
class PackFileWriter
class PackFileReader
class FreeList
class PathNormalizer
class Crc32
class SpkFileInfo
SpeedyPack --> SpeedyPackOptions
SpeedyPack --> DirectoryMap
SpeedyPack --> EntryCache
SpeedyPack --> WriteQueue
SpeedyPack --> PackFileReader
SpeedyPack --> SpkFileInfo
WriteQueue --> WriteAheadLog
WriteQueue --> PackFileWriter
WriteQueue --> DirectoryMap
WriteQueue --> EntryCache
PackFileWriter --> FreeList
PackFileReader --> Crc32
SpeedyPack --> PathNormalizer
```

**Diagram sources**
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)
- [DirectoryMap.cs:20-148](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L148)
- [EntryCache.cs:21-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L151)
- [WriteQueue.cs:27-222](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L222)
- [WriteAheadLog.cs:42-377](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L377)
- [PackFileWriter.cs:34-288](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L288)
- [PackFileReader.cs:22-118](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L22-L118)
- [FreeList.cs:28-151](file://src/SiliconLife.Speedy/Internal/FreeList.cs#L28-L151)
- [PathNormalizer.cs:22-102](file://src/SiliconLife.Speedy/Internal/PathNormalizer.cs#L22-L102)
- [Crc32.cs:21-49](file://src/SiliconLife.Speedy/Internal/Crc32.cs#L21-L49)
- [SpkFileInfo.cs:19-31](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L31)

**Section sources**
- [SpeedyPack.cs:37-584](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L584)

## Performance Considerations

### Memory Usage Optimization
- Tune MaxCacheEntries to fit hot-set; monitor cache hit rate and evictions.
- Use pinned entries sparingly; rely on TTL/LRU to reclaim memory.
- Consider ReadOnly mode to reduce write-side memory overhead.

### Disk I/O Optimization
- 4K alignment and contiguous writes improve sequential throughput.
- FreeList minimizes fragmentation; compact periodically to reduce directory churn.
- Prefer batched writes via transactions to reduce WAL and directory writes.

### Concurrent Access Tuning
- WriteQueue uses a single-threaded consumer loop; batching reduces contention.
- Merge duplicate writes to the same path to cut I/O and directory updates.
- Use transactions to group related operations and reduce WAL overhead.

### Compression and Serialization
- MessagePack compression is enabled globally; ensure it aligns with payload characteristics.
- JSON options preserve references and set depth limits to mitigate abuse.

**Section sources**
- [PackFileWriter.cs:36-288](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L36-L288)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [SpeedyPack.cs:39-57](file://src/SiliconLife.Speedy/SpeedyPack.cs#L39-L57)

## Troubleshooting Guide
- Recovery from invalid headers: Reader selects the valid header with the larger sequence; if both are invalid, manual intervention may be required.
- WAL recovery: Committed batches are replayed on open; incomplete or corrupt records are skipped.
- Compaction failures: Temporary file is cleaned up; retry after addressing disk errors.

Operational checks:
- Verify file size and entry counts via GetFileInfo.
- Monitor cache hit rate and eviction frequency.
- Inspect WAL truncation after commits.

**Section sources**
- [PackFileReader.cs:49-99](file://src/SiliconLife.Speedy/Internal/PackFileReader.cs#L49-L99)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:366-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L366-L440)

## Conclusion
SpeedyPack’s design balances high throughput, strong consistency, and operational simplicity. Effective tuning focuses on cache sizing, WAL batching, periodic compaction, and normalization. Monitoring execution times and file statistics enables proactive optimization and capacity planning.

## Appendices

### Benchmarking Methodologies
- Microbenchmarks: Measure read/write latency distributions under varying cache sizes and payload sizes.
- Mixed workloads: Combine random reads, sequential writes, and compaction cycles.
- Concurrency: Scale threads/processes to identify saturation points.

### Performance Regression Testing
- Track rolling averages and p95/p99 latencies for critical operations.
- Compare metrics across versions to detect regressions.

### Capacity Planning Calculations
- Estimate total entries, average entry size, and growth rate.
- Factor in WAL overhead and directory expansion.
- Plan for compaction windows and peak concurrency.

[No sources needed since this section provides general guidance]