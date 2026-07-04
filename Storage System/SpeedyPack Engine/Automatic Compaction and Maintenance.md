# Automatic Compaction and Maintenance

<cite>
**Referenced Files in This Document**
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [SpeedyPackAutoCompactor.cs](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [DirectoryMap.cs](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs)
- [SpeedyPackOptions.cs](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [SpkFileInfo.cs](file://src/SiliconLife.Speedy/SpkFileInfo.cs)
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
This document explains SpeedyPack compaction and maintenance features, focusing on automatic compaction algorithms, free space reclamation, file defragmentation, temporary file handling, atomic replacement strategies, triggers and scheduling policies, resource management during compaction, manual invocation, progress monitoring, failure handling, performance impact analysis, and production best practices.

## Project Structure
The compaction system spans the core pack implementation and a fast-path auto-compactor:
- Core pack logic and compaction algorithm are implemented in the Speedy package.
- An auto-compactor timer is provided in the Fast storage layer to periodically trigger compaction.

```mermaid
graph TB
subgraph "SiliconLife.Speedy"
SP["SpeedyPack"]
WQ["WriteQueue (Internal)"]
PFW["PackFileWriter (Internal)"]
DM["DirectoryMap (Internal)"]
OPT["SpeedyPackOptions"]
TX["IPackTransaction"]
INFO["SpkFileInfo"]
end
subgraph "SiliconLife.Fast.Storage"
AC["SpeedyPackAutoCompactor"]
end
AC --> SP
SP --> WQ
SP --> PFW
SP --> DM
SP --> OPT
SP --> TX
SP --> INFO
```

**Diagram sources**
- [SpeedyPack.cs:37-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L440)
- [SpeedyPackAutoCompactor.cs:22-54](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L54)
- [WriteQueue.cs:27-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L27-L223)
- [PackFileWriter.cs:34-289](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L34-L289)
- [DirectoryMap.cs:20-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L20-L149)
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)

**Section sources**
- [SpeedyPack.cs:37-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L440)
- [SpeedyPackAutoCompactor.cs:22-54](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L54)

## Core Components
- SpeedyPack: The main entry point for read/write operations and compaction. It coordinates in-memory directory map, entry cache, write queue, WAL, and pack file reader/writer.
- SpeedyPackAutoCompactor: A periodic timer that invokes compaction at a fixed interval.
- WriteQueue: Asynchronous writer pipeline with WAL pre-write, data append, directory commit, and WAL truncation.
- PackFileWriter: Low-level file writer with FreeList allocator and dual-header commit protocol.
- DirectoryMap: In-memory index of entries used by compaction snapshots.
- SpeedyPackOptions: Configuration for cache TTL, max entries, and read-only mode.
- IPackTransaction: Transaction interface for batched writes.
- SpkFileInfo: File header and statistics used for diagnostics and monitoring.

Key compaction-related responsibilities:
- CompactAsync: Defragments the .spk file by rewriting all live entries into a new compacted file and atomically replacing the original.
- Auto-compaction: Scheduled via SpeedyPackAutoCompactor to run periodically.
- Free space reclamation: Achieved through Copy-on-Write allocation and FreeList reuse; compaction eliminates fragmentation holes.

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [SpeedyPackAutoCompactor.cs:22-54](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L54)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)
- [DirectoryMap.cs:130-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L130-L149)
- [SpeedyPackOptions.cs:19-41](file://src/SiliconLife.Speedy/SpeedyPackOptions.cs#L19-L41)
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)

## Architecture Overview
The compaction architecture combines an in-memory snapshot of the directory with a safe, atomic rewrite process:

```mermaid
sequenceDiagram
participant Timer as "SpeedyPackAutoCompactor"
participant Pack as "SpeedyPack"
participant Cache as "EntryCache"
participant Reader as "PackFileReader"
participant Writer as "PackFileWriter"
participant FS as "File System"
Timer->>Pack : "CompactAsync()"
Pack->>Pack : "FlushAsync() to persist pending writes"
Pack->>Pack : "Snapshot = DirectoryMap.Snapshot()"
Pack->>FS : "Create temp file (.compact.tmp)"
loop For each entry in Snapshot
Pack->>Cache : "TryGet(path)"
alt Cache hit
Pack-->>Pack : "Use cached bytes"
else Cache miss
Pack->>Reader : "ReadAt(offset, length)"
Reader-->>Pack : "bytes"
end
Pack->>Writer : "AppendEntryUpdate(path, bytes, contentType, oldEntry)"
Writer-->>Pack : "New DirectoryEntry"
end
Pack->>Writer : "WriteDirectoryAndCommit(newEntries)"
Pack->>Writer : "Flush()"
Pack->>Pack : "Dispose old writer/WAL/reader"
Pack->>FS : "Move(tempPath -> filePath, overwrite=true)"
Pack->>FS : "Delete .wal if exists"
Pack->>Pack : "Load new DirectoryMap from newEntries"
Pack->>Reader : "Open(filePath)"
Pack->>Writer : "Open(filePath, newEntries, activeHeader, slot)"
Pack->>Pack : "Recreate WAL and WriteQueue"
Pack-->>Timer : "Complete"
```

**Diagram sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [DirectoryMap.cs:130-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L130-L149)

## Detailed Component Analysis

### CompactAsync Implementation
- Serializes a consistent snapshot of the directory map.
- Writes all live entries to a temporary file using AppendEntryUpdate to preserve CreatedAt timestamps.
- Commits the new directory and flushes to disk.
- Closes existing handles, atomically replaces the original file, removes stale WAL, reloads readers/writers, and resumes normal operation.

```mermaid
flowchart TD
Start(["CompactAsync Entry"]) --> Flush["FlushAsync()"]
Flush --> Snapshot["DirectoryMap.Snapshot()"]
Snapshot --> CreateTmp["Create temp file (.compact.tmp)"]
CreateTmp --> Iterate{"For each entry?"}
Iterate --> |Yes| GetBytes["Get bytes from cache or reader"]
GetBytes --> Append["AppendEntryUpdate(path, bytes, type, oldEntry)"]
Append --> Iterate
Iterate --> |No| CommitDir["WriteDirectoryAndCommit(newEntries)"]
CommitDir --> FlushWriter["Flush()"]
FlushWriter --> CloseHandles["Dispose old writer/WAL/reader"]
CloseHandles --> AtomicReplace["File.Move(temp -> original, overwrite)"]
AtomicReplace --> CleanWal["Delete .wal if exists"]
CleanWal --> Reload["Reload DirectoryMap + Reader + Writer + WAL + Queue"]
Reload --> End(["Exit"])
```

**Diagram sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

### Temporary File Handling and Atomic Replacement
- Uses a dedicated temporary filename appended with ".compact.tmp".
- On success, performs an atomic move to replace the original file.
- On any error, ensures the temporary file is deleted to avoid leaving artifacts.
- After replacement, deletes the previous WAL since it no longer applies to the compacted state.

**Section sources**
- [SpeedyPack.cs:377-434](file://src/SiliconLife.Speedy/SpeedyPack.cs#L377-L434)

### Free Space Reclamation and Defragmentation
- Normal writes use Copy-on-Write: new data blocks are allocated to new locations; old blocks remain until replaced.
- PackFileWriter maintains a FreeList of 4K-aligned free regions derived from the active directory and header areas.
- Compaction rewrites only live entries into contiguous allocations, eliminating scattered holes and reducing fragmentation.
- Old directories and headers are released back to the FreeList after successful commit.

```mermaid
classDiagram
class PackFileWriter {
+Create(filePath)
+Open(filePath, directory, activeHeader, activeSlot)
+AppendEntry(path, data, contentType, createdAt)
+AppendEntryUpdate(path, data, contentType, oldEntry)
+ReleaseEntry(entry)
+WriteDirectoryAndCommit(entries)
+Flush()
}
class DirectoryMap {
+Snapshot()
+LoadFrom(entries)
}
class SpeedyPack {
+CompactAsync()
}
SpeedyPack --> PackFileWriter : "uses"
SpeedyPack --> DirectoryMap : "reads snapshot"
```

**Diagram sources**
- [PackFileWriter.cs:107-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L233)
- [DirectoryMap.cs:130-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L130-L149)
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

**Section sources**
- [PackFileWriter.cs:107-139](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L107-L139)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

### Concurrency and Resource Management During Compaction
- A per-instance semaphore prevents concurrent compactions.
- Before compaction, pending writes are flushed to ensure a consistent snapshot.
- All file handles are closed before atomic replacement to avoid locks.
- After replacement, resources are recreated safely.

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

### Auto-Compaction Trigger and Scheduling Policy
- SpeedyPackAutoCompactor extends a tick-based timer and calls CompactAsync on each tick.
- The default interval is configured when constructing the auto-compactor.

```mermaid
sequenceDiagram
participant Loop as "MainLoop Tick"
participant Auto as "SpeedyPackAutoCompactor"
participant Pack as "SpeedyPack"
Loop->>Auto : "OnTick(deltaTime)"
Auto->>Pack : "CompactAsync()"
Pack-->>Auto : "Completed or throws"
Auto->>Auto : "Log error if failed"
```

**Diagram sources**
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

**Section sources**
- [SpeedyPackAutoCompactor.cs:22-54](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L22-L54)

### Manual Compaction Invocation
- Obtain a writable SpeedyPack instance (not read-only).
- Call CompactAsync and await completion.
- Optionally monitor progress via periodic checks of SpkFileInfo.FileSize and entry counts.

Example steps:
- Open or create a SpeedyPack instance.
- Invoke CompactAsync().
- Use GetFileInfo() to observe changes over time.

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)

### Monitoring Compaction Progress
- While CompactAsync runs, you can poll SpkFileInfo to track file size reduction and entry statistics.
- Because compaction is single-threaded per instance, there is no built-in progress callback; polling is the practical approach.

**Section sources**
- [SpkFileInfo.cs:19-32](file://src/SiliconLife.Speedy/SpkFileInfo.cs#L19-L32)
- [SpeedyPack.cs:303-333](file://src/SiliconLife.Speedy/SpeedyPack.cs#L303-L333)

### Handling Compaction Failures
- Auto-compactor logs errors without disrupting the main loop.
- If CompactAsync fails mid-process, the temporary file is cleaned up and the original file remains intact due to atomic replacement semantics.
- Ensure your application catches exceptions around CompactAsync when invoked manually.

**Section sources**
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)
- [SpeedyPack.cs:427-434](file://src/SiliconLife.Speedy/SpeedyPack.cs#L427-L434)

### Integration With Transactions and Writes
- Compaction reads from the current snapshot and may use cached entries to avoid extra I/O.
- Pending writes are flushed prior to compaction to guarantee consistency.
- After compaction, the write queue and WAL are recreated to continue normal operation.

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [IPackTransaction.cs:21-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L21-L48)

## Dependency Analysis
The compaction flow depends on several internal components:

```mermaid
graph LR
SP["SpeedyPack.CompactAsync"] --> DM["DirectoryMap.Snapshot"]
SP --> PFW["PackFileWriter.AppendEntryUpdate / WriteDirectoryAndCommit"]
SP --> WQ["WriteQueue.FlushAsync"]
SP --> FS["File System (temp + move)"]
SP --> WAL["WriteAheadLog (delete/recreate)"]
```

**Diagram sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [DirectoryMap.cs:130-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L130-L149)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [WriteQueue.cs:77-88](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L77-L88)

**Section sources**
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)
- [PackFileWriter.cs:190-233](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L190-L233)
- [WriteQueue.cs:77-88](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L77-L88)
- [DirectoryMap.cs:130-149](file://src/SiliconLife.Speedy/Internal/DirectoryMap.cs#L130-L149)

## Performance Considerations
- I/O intensity: Compaction rewrites every live entry; expect high sequential write throughput and moderate random reads for cache misses.
- Disk space: Requires enough free space for a full copy of the compacted file plus overhead for temporary files.
- CPU usage: Serialization/deserialization and compression occur during normal writes; compaction adds additional processing for copying and committing.
- Latency spikes: Compaction is synchronous from the caller’s perspective; schedule during low-traffic windows or throttle frequency.
- Fragmentation benefits: Over time, compaction reduces fragmentation and improves read locality.
- Read-only mode: Compaction is disabled for read-only instances; ensure proper configuration.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Compaction does not start:
  - Verify the instance is not read-only.
  - Confirm the auto-compactor is registered and ticking.
- Frequent failures:
  - Inspect logs from the auto-compactor for exception details.
  - Check available disk space and permissions for creating/deleting temporary files.
- Stuck compaction:
  - Since compaction holds a lock, concurrent calls will wait; consider increasing timeout or reducing frequency.
- Data inconsistency after crash:
  - The system uses WAL replay and dual-header recovery; restart to recover.

**Section sources**
- [SpeedyPackAutoCompactor.cs:41-53](file://src/SiliconLife.Fast/Storage/SpeedyPackAutoCompactor.cs#L41-L53)
- [SpeedyPack.cs:363-440](file://src/SiliconLife.Speedy/SpeedyPack.cs#L363-L440)

## Conclusion
SpeedyPack’s compaction mechanism provides robust defragmentation and free space reclamation through a safe, atomic rewrite process. The auto-compactor offers simple periodic maintenance, while manual invocation allows precise control. Proper scheduling, resource availability, and monitoring are key to maintaining performance and reliability in production environments.