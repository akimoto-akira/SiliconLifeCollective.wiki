# Write-Ahead Log Implementation

<cite>
**Referenced Files in This Document**
- [WriteAheadLog.cs](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs)
- [SpeedyTransaction.cs](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs)
- [IPackTransaction.cs](file://src/SiliconLife.Speedy/IPackTransaction.cs)
- [WriteQueue.cs](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [PackFileWriter.cs](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs)
- [WriteOperation.cs](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs)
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
This document explains the Write-Ahead Log (WAL) implementation used by the Speedy storage subsystem to guarantee atomic batch writes and crash recovery. It covers:
- WAL record structure and integrity checks
- Batch operation grouping and commit protocol
- Transaction support via SpeedyTransaction
- Crash recovery, committed batch detection, and replay logic
- Usage patterns, error handling strategies, and performance implications
- WAL file management, truncation policies, and cleanup procedures

## Project Structure
The WAL is integrated into the Speedy pack system as follows:
- SpeedyPack orchestrates open/create, transaction creation, flush, compaction, and disposal
- SpeedyTransaction buffers operations and commits them atomically
- WriteQueue batches and persists operations asynchronously
- WriteAheadLog provides append, truncate, and recovery APIs
- PackFileWriter implements dual-header commit for the main .spk file

```mermaid
graph TB
SP["SpeedyPack"] --> ST["SpeedyTransaction"]
SP --> WQ["WriteQueue"]
WQ --> WAL["WriteAheadLog"]
WQ --> PFW["PackFileWriter"]
ST --> SP
```

**Diagram sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [WriteQueue.cs:147-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L223)
- [WriteAheadLog.cs:42-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L183)
- [PackFileWriter.cs:186-194](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L194)

**Section sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [WriteQueue.cs:147-223](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L223)
- [WriteAheadLog.cs:42-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L42-L183)
- [PackFileWriter.cs:186-194](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L194)

## Core Components
- WriteAheadLog: Implements WAL records with magic/version/type/batchId headers, payloads per operation type, and CRC32 checksums. Provides AppendBatch, Truncate, and RecoverCommittedBatches.
- SpeedyTransaction: Buffers Write/Delete operations and applies them atomically via SpeedyPack.ApplyTransactionBatch on Commit; supports Rollback and auto-rollback on Dispose.
- WriteQueue: Asynchronous worker that merges duplicate writes, performs WAL pre-write, updates directory and data blocks, switches header slots, then truncates WAL.
- PackFileWriter: Dual-header commit protocol ensuring safe switching of active directory and header after fsync.
- WriteOperation types: WriteEntry and DeleteEntry represent individual operations.

Key responsibilities:
- Atomicity: Only a complete sequence ending with a Commit record is considered committed.
- Durability: WAL entries are fsynced before proceeding to main file writes.
- Recovery: On startup, committed batches are detected and replayed idempotently.

**Section sources**
- [WriteAheadLog.cs:18-41](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L18-L41)
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [PackFileWriter.cs:186-194](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L194)
- [WriteOperation.cs:19-63](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L63)

## Architecture Overview
The write path ensures durability and consistency through a strict ordering:
1. Transaction buffers operations
2. ApplyTransactionBatch updates in-memory cache/directory and enqueues batch
3. WriteQueue processes batch:
   - WAL pre-write (AppendBatch + fsync)
   - Data block writes and directory updates
   - Header switch via dual-header commit
   - WAL truncation

```mermaid
sequenceDiagram
participant Client as "Client"
participant TX as "SpeedyTransaction"
participant SP as "SpeedyPack"
participant WQ as "WriteQueue"
participant WAL as "WriteAheadLog"
participant PFW as "PackFileWriter"
Client->>TX : BeginTransaction()
Client->>TX : Write/Delete(...)
Client->>TX : Commit()
TX->>SP : ApplyTransactionBatch(ops)
SP->>WQ : EnqueueBatch(ops)
WQ->>WAL : AppendBatch(ops)
WAL-->>WQ : fsync OK
WQ->>PFW : Write data blocks + Directory snapshot
PFW-->>WQ : Header slot switched (fsync)
WQ->>WAL : Truncate()
WQ-->>SP : FlushAsync completes
SP-->>Client : Commit returns
```

**Diagram sources**
- [SpeedyTransaction.cs:64-74](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L64-L74)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [PackFileWriter.cs:186-194](file://src/SiliconLife.Speedy/Internal/PackFileWriter.cs#L186-L194)

## Detailed Component Analysis

### WAL Record Structure
- Header fields: Magic, Version, Type, BatchId
- Types: Write, Delete, Commit
- Payloads:
  - Write: Path length + UTF-8 path + ContentType length + ASCII content type + Data length + Data
  - Delete: Path length + UTF-8 path
  - Commit: Empty payload
- Integrity: Each record ends with CRC32 over preceding bytes
- Constraints: Max sane data length enforced; path length limited to uint16; content type limited to byte length

```mermaid
flowchart TD
Start(["Read next record"]) --> ReadHdr["Read 14-byte header<br/>Magic/Version/Type/BatchId"]
ReadHdr --> CheckHdr{"Valid magic & version?"}
CheckHdr --> |No| Fail["Return null (skip)"]
CheckHdr --> |Yes| SwitchType{"Type?"}
SwitchType --> |Write| ReadWrite["Read path len/path, ct len/ct, data len/data"]
SwitchType --> |Delete| ReadDel["Read path len/path"]
SwitchType --> |Commit| ReadComm["No payload"]
ReadWrite --> BuildBody["Assemble body for CRC"]
ReadDel --> BuildBody
ReadComm --> BuildBody
BuildBody --> ReadCRC["Read trailing CRC32"]
ReadCRC --> Verify{"Stored CRC == Computed CRC?"}
Verify --> |No| Fail
Verify --> |Yes| Return["Return (type, batchId, op?)"]
```

**Diagram sources**
- [WriteAheadLog.cs:257-352](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L257-L352)

**Section sources**
- [WriteAheadLog.cs:18-41](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L18-L41)
- [WriteAheadLog.cs:187-253](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L187-L253)
- [WriteAheadLog.cs:257-352](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L257-L352)

### Batch Operation Grouping and Commit Protocol
- A batch is a list of Write/Delete operations followed by a single Commit record sharing the same BatchId
- AppendBatch writes all ops, then Commit, then fsyncs the stream
- RecoverCommittedBatches scans the WAL, groups ops by BatchId, and only considers a batch committed if it has a matching Commit record; incomplete or corrupted sequences are discarded
- After successful header switch in the main file, WAL is truncated

```mermaid
flowchart TD
A["AppendBatch(ops)"] --> B["Write Write/Delete records with BatchId"]
B --> C["Write Commit(BatchId)"]
C --> D["Flush(fsync)"]
D --> E["Main file writes + Header switch"]
E --> F{"Header fsync OK?"}
F --> |Yes| G["Truncate WAL"]
F --> |No| H["Leave WAL intact for recovery"]
```

**Diagram sources**
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [WriteQueue.cs:162-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L162-L206)

**Section sources**
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)

### Transaction Support (SpeedyTransaction)
- BeginTransaction creates a new transaction instance
- Write/Delete buffer operations locally
- Commit calls ApplyTransactionBatch which:
  - Updates EntryCache and DirectoryMap synchronously
  - Enqueues the batch to WriteQueue for persistence
  - Marks transaction as committed
- Rollback clears buffered operations
- Dispose auto-rolls back if not committed

```mermaid
classDiagram
class IPackTransaction {
+Write(path, data)
+Write(path, value)
+Delete(path)
+Commit()
+Rollback()
+IsCommitted bool
}
class SpeedyTransaction {
-_pack : SpeedyPack
-_operations : WriteOperation[]
-_disposed : bool
+IsCommitted bool
+Write(path, data)
+Write(path, value)
+Delete(path)
+Commit()
+Rollback()
+Dispose()
}
IPackTransaction <|.. SpeedyTransaction
```

**Diagram sources**
- [IPackTransaction.cs:16-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L48)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)

**Section sources**
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [IPackTransaction.cs:16-48](file://src/SiliconLife.Speedy/IPackTransaction.cs#L16-L48)
- [SpeedyPack.cs:487-508](file://src/SiliconLife.Speedy/SpeedyPack.cs#L487-L508)

### Crash Recovery Procedures
- On Open, SpeedyPack reads the active header and loads the directory
- Opens WAL and calls RecoverCommittedBatches to find fully committed batches
- Replays pending batches through WriteQueue (idempotent): re-appends to WAL, writes data blocks, switches header, truncates WAL
- If no pending batches but WAL contains fragments, WAL is truncated immediately

```mermaid
sequenceDiagram
participant App as "Application"
participant SP as "SpeedyPack.Open"
participant WAL as "WriteAheadLog"
participant WQ as "WriteQueue"
App->>SP : Open(filePath)
SP->>SP : Load active header + directory
SP->>WAL : Open + RecoverCommittedBatches()
alt Pending committed batches
loop For each batch
SP->>WQ : EnqueueBatch(batch)
end
SP->>WQ : FlushAsync()
else No pending batches
SP->>WAL : Truncate()
end
SP-->>App : Ready
```

**Diagram sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)

**Section sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)

### File Management, Truncation, and Cleanup
- WAL file naming: <filePath>.wal
- WAL truncation occurs after successful header switch in WriteQueue.ProcessBatch
- Create removes any existing .wal before creating a new .spk
- CompactAsync rewrites the .spk and deletes the .wal since its contents become meaningless post-compaction
- Dispose attempts to flush and dispose resources; timeouts are tolerated because committed batches can be recovered later

**Section sources**
- [WriteQueue.cs:200-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L200-L206)
- [SpeedyPack.cs:175-189](file://src/SiliconLife.Speedy/SpeedyPack.cs#L175-L189)
- [SpeedyPack.cs:401-425](file://src/SiliconLife.Speedy/SpeedyPack.cs#L401-L425)
- [SpeedyPack.cs:446-468](file://src/SiliconLife.Speedy/SpeedyPack.cs#L446-L468)

## Dependency Analysis
- SpeedyPack depends on WriteQueue, WriteAheadLog, PackFileWriter, DirectoryMap, and EntryCache
- SpeedyTransaction depends on SpeedyPack.ApplyTransactionBatch
- WriteQueue depends on WriteAheadLog and PackFileWriter
- WriteAheadLog depends on internal CRC32 utility and uses WriteOperation types

```mermaid
graph LR
SP["SpeedyPack"] --> WQ["WriteQueue"]
SP --> WAL["WriteAheadLog"]
SP --> PFW["PackFileWriter"]
WQ --> WAL
WQ --> PFW
ST["SpeedyTransaction"] --> SP
WOps["WriteOperation (WriteEntry/DeleteEntry)"] --> WQ
WOps --> WAL
```

**Diagram sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [WriteOperation.cs:19-63](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L63)

**Section sources**
- [SpeedyPack.cs:121-183](file://src/SiliconLife.Speedy/SpeedyPack.cs#L121-L183)
- [SpeedyTransaction.cs:21-102](file://src/SiliconLife.Speedy/Internal/SpeedyTransaction.cs#L21-L102)
- [WriteQueue.cs:147-206](file://src/SiliconLife.Speedy/Internal/WriteQueue.cs#L147-L206)
- [WriteAheadLog.cs:83-125](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L83-L125)
- [WriteOperation.cs:19-63](file://src/SiliconLife.Speedy/Internal/WriteOperation.cs#L19-L63)

## Performance Considerations
- Batch size trade-offs:
  - Larger batches reduce header switches and WAL overhead, improving throughput
  - Very large batches increase latency and memory usage; consider moderate sizes based on workload
- Duplicate write merging:
  - WriteQueue merges multiple writes to the same path within a batch, reducing disk I/O and directory churn
- WAL fsync cost:
  - Each batch incurs at least one fsync for WAL; batching amortizes this cost
- Cache pinning:
  - Entries written in a transaction are pinned until persistence completes; excessive pinning may delay TTL/LRU reclamation
- Compaction:
  - Compaction rebuilds the file and clears WAL; schedule during low-traffic periods

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- Corrupted or partial WAL:
  - Recovery ignores incomplete batches and CRC failures; only committed batches are replayed
- Header corruption:
  - If both header slots are unreadable, recovery from WAL alone is not supported; an exception is thrown during Open
- Long flush times:
  - FlushAsync may timeout during shutdown or heavy workloads; committed batches remain recoverable on next start
- Disk space pressure:
  - Ensure periodic compaction to reclaim free space and avoid fragmentation

**Section sources**
- [WriteAheadLog.cs:131-183](file://src/SiliconLife.Speedy/Internal/WriteAheadLog.cs#L131-L183)
- [SpeedyPack.cs:127-133](file://src/SiliconLife.Speedy/SpeedyPack.cs#L127-L133)
- [SpeedyPack.cs:446-468](file://src/SiliconLife.Speedy/SpeedyPack.cs#L446-L468)

## Conclusion
The WAL implementation provides strong guarantees for atomic batch writes and crash recovery. By enforcing a strict order—WAL pre-write, main file updates, dual-header commit, and WAL truncation—the system ensures that either a full batch is visible or none at all. Transactions simplify client code while preserving these guarantees. Proper sizing of batches, awareness of fsync costs, and periodic compaction help achieve optimal performance and reliability.