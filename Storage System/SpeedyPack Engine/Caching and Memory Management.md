# Caching and Memory Management

<cite>
**Referenced Files in This Document**
- [EntryCache.cs](file://src/SiliconLife.Speedy/Internal/EntryCache.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [SpeedyStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs)
- [architecture.md](file://docs/en/architecture.md)
- [troubleshooting.md](file://docs/en/troubleshooting.md)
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
This document explains the EntryCache system used by the Speedy storage stack to provide TTL/LRU caching with pinning support for recently written data. It covers eviction policies, memory pressure handling, cache invalidation strategies, synchronization mechanisms, configuration options, performance tuning, and practical guidance for debugging and troubleshooting. The goal is to help both developers and operators understand how the cache behaves under different workloads and how to optimize it for throughput and memory usage.

## Project Structure
The EntryCache implementation lives within the Speedy storage subsystem and integrates with the write pipeline and public API:

- EntryCache: In-memory TTL/LRU cache with pinning semantics.
- WriteQueue: Asynchronous batch writer that coordinates WAL, main file writes, header commit, and cache unpinning.
- SpeedyPack: Public entry point composing DirectoryMap, EntryCache, WriteAheadLog, PackFileReader/Writer.
- SpeedyPackOptions: Configuration for cache TTL and maximum entries.
- SpeedyStorage: Adapter exposing IStorage backed by SpeedyPack.

```mermaid
graph TB
A["SpeedyPack (public API)"] --> B["DirectoryMap (in-memory index)"]
A --> C["EntryCache (TTL/LRU + pin)"]
A --> D["WriteQueue (async batch writer)"]
D --> E["WriteAheadLog (WAL)"]
D --> F["PackFileWriter (main .spk)"]
A --> G["PackFileReader (main .spk)"]
H["SpeedyStorage (IStorage adapter)"] --> A
```

**Diagram sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [SpeedyStorage.cs:30-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L48)

**Section sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [architecture.md:659-691](file://docs/en/architecture.md#L659-L691)

## Core Components
- EntryCache: Thread-safe dictionary-backed cache with per-entry TTL and LRU ordering. Supports pinning to keep entries alive until persistence completes.
- WriteQueue: Background consumer that batches operations, persists via WAL and main file, commits atomically, truncates WAL, and unpins cached entries.
- SpeedyPack: Orchestrates reads/writes, uses EntryCache for fast access, and delegates durable writes to WriteQueue.
- SpeedyPackOptions: Exposes EntryCacheTtl and MaxCacheEntries.
- SpeedyStorage: Maps application keys to normalized paths and delegates to SpeedyPack.

Key behaviors:
- Writes: Set pinned entry immediately; enqueue async write.
- Reads: Try cache first; if miss, read from disk and set non-pinned cache entry.
- Deletes: Invalidate cache entry synchronously; enqueue delete operation.
- Unpin: After successful flush, unpins entries so they become subject to TTL/LRU again.

**Section sources**
- [EntryCache.cs:21-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L151)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [SpeedyPack.cs:204-290](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L290)
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)
- [SpeedyStorage.cs:50-98](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L50-L98)

## Architecture Overview
The cache participates in a layered architecture ensuring low-latency reads, asynchronous durability, and crash consistency.

```mermaid
sequenceDiagram
participant App as "Caller"
participant SP as "SpeedyPack"
participant EC as "EntryCache"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PK as "PackFileWriter"
App->>SP : Write(path, data)
SP->>EC : Set(pinned=true)
SP->>WQ : Enqueue(WriteEntry)
Note over SP,WQ : Return immediately to caller
par Background processing
WQ->>WAL : AppendBatch(finalOps)
WQ->>PK : AppendEntry(...)
WQ->>PK : WriteDirectoryAndCommit(snapshot)
WQ->>WAL : Truncate()
WQ->>EC : Unpin(path)
end
```

**Diagram sources**
- [SpeedyPack.cs:204-241](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L241)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [EntryCache.cs:55-63](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L55-L63)

## Detailed Component Analysis

### EntryCache: TTL/LRU with Pinning
- Data structure: Dictionary keyed by normalized path; each value holds data bytes, ExpiresAt, LastAccessed, and Pinned flag.
- Synchronization: All public methods are guarded by a lock object.
- TTL behavior:
  - On Set: ExpiresAt = now + ttl; Pinned can be true or false.
  - On TryGet: If not pinned and expired, lazily remove and return miss; otherwise reset LastAccessed and ExpiresAt on hit.
- LRU eviction: EvictIfNecessary scans all entries to find the oldest non-pinned LastAccessed and removes it while count exceeds max.
- Pinning:
  - Set(..., pinned=true): Keeps entry immune to TTL expiration and LRU eviction.
  - Unpin(path): Clears pin, resets timestamps, and triggers potential eviction.
  - Invalidate(path): Removes entry regardless of pin state.

```mermaid
classDiagram
class EntryCache {
-int _maxEntries
-TimeSpan _ttl
-Dictionary~string, CacheEntry~ _cache
-object _lock
+Set(normalizedPath, data, pinned=false) void
+TryGet(normalizedPath, out data) bool
+Invalidate(normalizedPath) void
+Unpin(normalizedPath) void
-EvictIfNecessary() void
}
class CacheEntry {
+byte[] Data
+DateTime ExpiresAt
+DateTime LastAccessed
+bool Pinned
}
EntryCache --> CacheEntry : "contains"
```

**Diagram sources**
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [EntryCache.cs:28-42](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L28-L42)

**Section sources**
- [EntryCache.cs:55-151](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L55-L151)

#### Eviction Flow
```mermaid
flowchart TD
Start(["EvictIfNecessary"]) --> CheckCount{"_cache.Count > _maxEntries?"}
CheckCount --> |No| End(["Exit"])
CheckCount --> |Yes| Scan["Scan entries<br/>skip Pinned ones"]
Scan --> FindLRU{"Found non-pinned oldest?"}
FindLRU --> |No| Break["Break loop (all pinned)"]
FindLRU --> |Yes| Remove["Remove LRU key"]
Remove --> CheckCount
Break --> End
```

**Diagram sources**
- [EntryCache.cs:126-150](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L126-L150)

### WriteQueue: Batch Processing and Cache Coordination
- Consumer loop: Waits for items, processes batches, signals FlushAsync completions.
- Batch processing:
  - Deduplicate by path to reduce I/O.
  - WAL pre-write for durability.
  - Append entries to main file and update DirectoryMap.
  - Atomically switch dual Header slots.
  - Truncate WAL.
  - Unpin dirty paths to allow normal TTL/LRU reclamation.

```mermaid
sequenceDiagram
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PK as "PackFileWriter"
participant DM as "DirectoryMap"
participant EC as "EntryCache"
WQ->>WQ : Dequeue ops and deduplicate
WQ->>WAL : AppendBatch(finalOps)
loop For each op
alt WriteEntry
WQ->>PK : AppendEntry(path, data, contentType, createdAt?)
WQ->>DM : Set(path, entry)
else DeleteEntry
WQ->>PK : Release old entry
WQ->>DM : Remove(path)
WQ->>EC : Invalidate(path)
end
end
WQ->>PK : WriteDirectoryAndCommit(snapshot)
WQ->>WAL : Truncate()
WQ->>EC : Unpin(dirtyPaths)
```

**Diagram sources**
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)

**Section sources**
- [WriteQueue.cs:90-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L90-L206)

### SpeedyPack: Integration Points
- Open/Create: Constructs EntryCache using SpeedyPackOptions.MaxCacheEntries and EntryCacheTtl.
- Write APIs: Immediately Set pinned entry into EntryCache, then enqueue write operation.
- Read APIs: TryGet from EntryCache; if miss, read from disk and Set non-pinned entry.
- Exists: Checks EntryCache first, then DirectoryMap.
- Delete: Invalidates EntryCache, updates DirectoryMap, enqueues delete.
- ApplyTransactionBatch: Sets pinned entries for writes and invalidates deletes before batching.

```mermaid
sequenceDiagram
participant Client as "Client"
participant SP as "SpeedyPack"
participant EC as "EntryCache"
participant WQ as "WriteQueue"
Client->>SP : Write(path, data)
SP->>EC : Set(pinned=true)
SP->>WQ : Enqueue(WriteEntry)
Client-->>SP : Returns immediately
Client->>SP : Read(path)
SP->>EC : TryGet(path)
alt Hit
EC-->>SP : data
SP-->>Client : data
else Miss
SP->>SP : Read from disk
SP->>EC : Set(pinned=false)
SP-->>Client : data
end
```

**Diagram sources**
- [SpeedyPack.cs:204-257](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L257)
- [SpeedyPack.cs:268-290](file://src/SiliconLife.Speedy/SpeedyPack.cs#L268-L290)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)

**Section sources**
- [SpeedyPack.cs:99-173](file://src/SiliconLife.Speedy/SpeedyPack.cs#L99-L173)
- [SpeedyPack.cs:204-290](file://src/SiliconLife.Speedy/SpeedyPack.cs#L204-L290)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)

### SpeedyPackOptions: Configuration
- EntryCacheTtl: Default 5 minutes; controls TTL for cache entries.
- MaxCacheEntries: Default 100,000; caps number of entries; LRU evicts least-recently-used non-pinned entries when exceeded.
- ReadOnly: Disables write path; no EntryCache pinning/unpinning occurs.

**Section sources**
- [SpeedyPackOptions.cs:19-40](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L40)

### SpeedyStorage: Adapter Behavior
- Normalizes keys and maps to SpeedyPack paths.
- Uses SpeedyPack.Read/Write/Delete/Exists/ListKeys.
- No direct cache control; relies on SpeedyPack’s internal caching.

**Section sources**
- [SpeedyStorage.cs:50-145](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L50-L145)

## Dependency Analysis
- EntryCache depends only on standard collections and DateTime; it is self-contained and thread-safe via locking.
- WriteQueue depends on EntryCache, DirectoryMap, PackFileWriter, and WriteAheadLog.
- SpeedyPack composes EntryCache, DirectoryMap, PackFileReader/Writer, WriteAheadLog, and WriteQueue.
- SpeedyStorage depends on SpeedyPack and abstracts path mapping.

```mermaid
graph LR
EC["EntryCache"] --> |used by| WQ["WriteQueue"]
WQ --> PK["PackFileWriter"]
WQ --> WAL["WriteAheadLog"]
SP["SpeedyPack"] --> EC
SP --> WQ
SP --> PK
SP --> PR["PackFileReader"]
SS["SpeedyStorage"] --> SP
```

**Diagram sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [SpeedyStorage.cs:30-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L48)

**Section sources**
- [SpeedyPack.cs:37-90](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L90)
- [WriteQueue.cs:27-55](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L55)
- [EntryCache.cs:21-48](file://src/SiliconLife.Speedy/Internal/EntryCache.cs#L21-L48)
- [SpeedyStorage.cs:30-48](file://src/SiliconLife.Fast/Storage/SpeedyStorage.cs#L30-L48)

## Performance Considerations
- TTL tuning:
  - Shorter TTL reduces memory footprint but increases disk reads.
  - Longer TTL improves hit rate at the cost of higher memory usage.
- Capacity tuning:
  - Increase MaxCacheEntries for high-throughput read-heavy workloads.
  - Decrease for constrained environments to avoid GC pressure.
- Pinning lifecycle:
  - Entries remain pinned until WriteQueue successfully persists and calls Unpin.
  - Ensure WriteQueue is healthy; otherwise pinned entries may accumulate.
- Eviction strategy:
  - Only non-pinned entries are evicted; pinned entries protect pending writes.
  - If many entries are pinned, LRU cannot reclaim space until they are unpinned.
- Read path optimization:
  - Hot keys benefit from TTL refresh on access; consider workload locality.
- Write batching:
  - WriteQueue merges duplicate writes per path; large bursts are efficient.
- Compaction:
  - Compaction reads from cache when available; pinned entries ensure correctness during compaction.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies related to caching and memory management:

- High memory usage:
  - Symptoms: Elevated process memory, potential OutOfMemoryException.
  - Actions:
    - Reduce MaxCacheEntries or shorten EntryCacheTtl.
    - Verify WriteQueue is running and unpins entries after flush.
    - Monitor for long-lived pinned entries due to stalled writes.
- Slow response times:
  - Symptoms: Increased latency on reads.
  - Actions:
    - Increase MaxCacheEntries or lengthen TTL for hot datasets.
    - Ensure directory map and pack files are healthy.
- Data inconsistency after crash:
  - Symptoms: Missing recent writes.
  - Actions:
    - Confirm WAL replay occurred on startup.
    - Validate dual header slot switching completed.
- Storage corruption:
  - Symptoms: Cannot load .spk files.
  - Actions:
    - Use manager tool to check/repair .spk files.
    - Rebuild index if corrupted.
- Auto-compaction failures:
  - Symptoms: File growth without reclaiming space.
  - Actions:
    - Check compactor status and thresholds.
    - Trigger manual compaction.

Operational tips:
- Enable verbose logging to trace cache interactions and write queue progress.
- Use Web UI monitoring where available to observe memory and storage metrics.
- Periodically clean up old data to free memory and improve cache effectiveness.

**Section sources**
- [troubleshooting.md:286-309](file://docs/en/troubleshooting.md#L286-L309)
- [troubleshooting.md:145-173](file://docs/en/troubleshooting.md#L145-L173)

## Conclusion
EntryCache provides a robust TTL/LRU mechanism with pinning to guarantee that recently written data remains accessible until persisted. Its integration with WriteQueue ensures atomicity and crash consistency through WAL and dual-header commits. By tuning TTL and capacity, and by monitoring write queue health, operators can balance memory usage and read performance effectively. The provided diagrams and references should aid in understanding the flow and diagnosing issues.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Workload Patterns and Expected Behavior
- Write-heavy burst:
  - Expect many pinned entries temporarily; memory spikes possible until WriteQueue unpins.
  - Tune MaxCacheEntries upward if sustained bursts occur.
- Read-hot dataset:
  - Long TTL and larger cache improve hit rates; monitor memory.
- Mixed read/write:
  - Balanced TTL and moderate cache size; ensure WriteQueue keeps up to avoid pin accumulation.

[No sources needed since this section doesn't analyze specific source files]