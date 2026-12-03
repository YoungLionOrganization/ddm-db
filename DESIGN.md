# ddm-db design requirements and engineering notes

The worked guidance below expands the architecture brief for this component. The numbered sections that follow preserve its requirements, examples and draft alternatives. Consult the [decision report](https://github.com/YoungLionOrganization/ddm-spec/blob/main/DECISIONS.md) before treating a proposed allocation or encoding as stable.

## Database engineering notes

These workflows describe proposed implementation contracts and test oracles. Numeric page IDs, generations, and log positions below identify events in examples. The specification owns wire encodings and ID assignments. The database roadmap identifies the evidence needed to claim each capability.

### Following one row through a relocation

Consider a table with logical record R17, a UINT primary key of 256, and a secondary key of `west`. A catalog entry maps a table ID and schema version to storage and index roots. At snapshot S, both indexes resolve to R17, whose current physical address is page 8, slot 2, generation 4.

1. A writer replaces a short field with a longer value and changes the secondary key to `north`. Resolve R17 through the same snapshot used for constraint checks. Estimate encoded length using checked arithmetic before reserving storage.
2. If the payload no longer fits, allocate a suitable page or overflow chain. Keep the record ID stable. Stage a new version and location, update the mapping, and stage removal/addition of the relevant index keys under the same transaction. The old version must remain reachable for any reader still entitled to it.
3. Publish the transaction according to the chosen recovery protocol. A new reader can query `north`; under snapshot isolation a reader pinned at S can still query `west`. A full scan provides the expected row set for each view.
4. Reclaim old storage after its snapshot and recovery obligations expire. Reusing the slot changes its generation. Resolving the old physical address must give a stale-reference outcome even if its payload bytes happen to decode successfully.

Growth without a primary-key change, failed unique checks, repeated growth through multiple pages, and rollback after allocation exercise different points in this workflow. Page verification checks header bounds, slot directory fit, slot extents, and overflow links before reading payloads. Record a failure with its page identity and reproducible image.

### Durability and the acknowledgment boundary

For the proposed synchronous WAL model, the engine must make the necessary journal records durable before flushing dependent data pages. A successful commit reply requires a durable commit decision. The storage policy still needs to specify which flushes and ordering guarantees satisfy those rules on each supported platform.

| Last event known to be durable | What a restart should establish under this model |
|---|---|
| Updates for A, no valid commit for A | Discard or undo A according to the recovery algorithm. A previously flushed uncommitted update cannot become visible. |
| Commit for A, no client acknowledgment observed | Recover all of A. The client may need to determine the outcome before retrying a non-idempotent operation. |
| Commit and acknowledgment for A, data page still old | Replay the necessary journal records and restore all table, index, and catalog mutations for A. |
| New data pages written during checkpoint, checkpoint publication incomplete | Select the last valid recovery metadata and retain enough journal history to replay from it. |
| Recovery interrupted partway through replay | A subsequent recovery returns the same committed logical contents as an uninterrupted recovery. |

Construct crash fixtures from a known durable base image and a workload with an external transaction ledger. Keep the event order, acknowledged transaction IDs, and the precise classes of writes guaranteed persistent by the simulated failure. Check visibility using an independent expected-state calculation. Index/table agreement alone would miss a bug that drops the same acknowledged row from both. A process kill can leave operating-system buffers intact, so record the failure model alongside each report.

A truncated last journal frame and an invalid checksum in the middle of a claimed durable sequence require separate treatment. The second can invalidate the chain leading to a known commit. Validate the segment sequence and checkpoint dependency before selecting a recovery point. Publish a diagnostic and preserve the original image when a promised durable state cannot be reconstructed.

### Reading through an index under MVCC

Test the reader, index, and garbage collector with a pair of keys and two simultaneous snapshots. Start a snapshot transaction R1, update key A to B in writer W, commit W, then open R2. R1 must see A and R2 must see B under the proposed snapshot contract. The index may carry versioned entries or locate candidates that the executor rechecks against visible records. In either design, the scan and index must agree on both snapshots, including during compaction. Keep a record of the oldest pinned snapshot before reclaiming versions. Supply separate expected outcomes for statement-scoped read committed if the engine offers it.

When planning a migration, classify the observable change. A field rename can keep its logical ID if the schema contract permits it. Widening a UINT can require new row bytes while preserving numeric equality. Changing collation can require an index rebuild even when the row bytes stay identical. Bind a prepared query to the schema and comparator revisions it used. Define how a subsequent execution rebinds, continues against an old revision, or reports an incompatible change.

### Query equivalence and capability negotiation

For an example query returning IDs where a nested attribute is absent, build rows that cover an omitted field, explicit NULL, an empty string, and duplicate nonempty strings. Publish the expected logical rows under the selected presence rules. On the same snapshot, run a full scan, an index candidate plan with visibility and predicate rechecks, and a column projection if available. Compare multiplicity, declared result types, and ordered values when a total ordering was requested. Equal UINT values can occupy different widths in separate row groups. Hashing, range lookups, group keys, and joins must use equivalent logical semantics across those groups.

A table's engine descriptor should identify the operations it can execute, its snapshot model, and its ability to join a coordinated transaction. Bind the complete set of participants before the first write. For example, if a row engine and an experimental sorted-run engine cannot commit atomically together, reject their multi-table write and verify that neither table, index, nor catalog changed. Check support for reads separately so a valid read-only plan can still be selected.

### Restoring and verifying a backup

Start from a declared consistent snapshot and capture the catalog version, reachable segment identities, checksums, and any required journal range. While copying, pin the segments and versions the snapshot needs. Restore into an empty location and verify the manifest and required segments before exposing the restored database. Complete any required journal replay. Compare row counts, primary keys, secondary lookups, and catalog references with a logical inventory taken at the snapshot. A write committed after that snapshot must have the visibility specified by the backup contract.

Exercise restore with a missing segment, a mismatched incremental base, and a retained but damaged journal range. Record which check rejected each image and whether opening the original database still succeeds. For an interrupted restore, document how a retry identifies an incomplete destination. File organization, incremental chain identity, and publication of an entire restored database remain decisions for the format and storage owners.

---

# 18. RowPageDDM
Optimize RowPageDDM for disk-based record management and the OLTP storage engine of DDM DB.

Use slotted pages.

```text
PAGE START
+---------------------------+
| Page Header               |
+---------------------------+
| Slot Directory            |
| Slot 0: Offset, Length    |
| Slot 1: Offset, Length    |
+---------------------------+
| Free Space                |
+---------------------------+
| Record Payloads           |
+---------------------------+
PAGE END
```

Page size must be configurable.

Example page sizes

```text
4 KiB
8 KiB
16 KiB
32 KiB
64 KiB
```

Support sizes beyond these examples.

A page header may contain the following information.

```text
PAGE_ID
PAGE_TYPE
PAGE_VERSION
PAGE_GENERATION
SLOT_COUNT
FREE_SPACE_START
FREE_SPACE_END
PAGE_LSN
CHECKSUM
FLAGS
```

Slot directory:

```text
RECORD_OFFSET
RECORD_LENGTH
SLOT_GENERATION
SLOT_FLAGS
```

Record:

```text
SCHEMA_REFERENCE
RECORD_METADATA
FIELD_PAYLOAD
```

Simplified 32-byte page example

```text
0000: 01 01 02 00 10 00 16 00
0008: 16 00 05 00 1B 00 05 00
0010: 00 00 00 00 00 00
0016: 01 00 01 00 14
001B: 01 01 01 00 19
```

The first 8 bytes form the header. The next 8 bytes form the slot directory.

Slot identity must survive record relocation.

When a STRING or UINT grows, follow these steps.

1. Check the current slot capacity.
2. Check the free space on the page.
3. Relocate the record if necessary.
4. Update the slot offset.
5. Use an overflow page if needed.
6. Preserve referential integrity.
7. Update transaction and recovery metadata.

Develop mechanisms for page compaction, fragmentation management, free-space maps, and vacuuming.

---

# 19. ColumnarDDM
ColumnarDDM must organize physical storage by column.

Example data

```text
id       name      age
1        Ali       20
256      Ece       NULL
65536    Çağ       21
```

Logical schema

```text
id:   UINT
name: STRING
age:  UINT, nullable
```

Physical column descriptors:

```text
id:
    TYPE = UINT
    ENCODING = FIXED_WIDTH
    WIDTH = 3

name:
    TYPE = STRING
    ENCODING = OFFSET_TABLE

age:
    TYPE = UINT
    ENCODING = FIXED_WITH_VALIDITY
    WIDTH = 1
```

If the schema determines TYPE, the column directory may omit it.

A self-describing column section may include an independent TYPE definition. Determine whether one is needed from the context in which the section must be read.

## 19.1. Columnar layout

```text
COLUMNAR HEADER

SCHEMA_REFERENCE
COLUMN_COUNT
ROW_COUNT

COLUMN_DIRECTORY
    FIELD_ID
    ENCODING
    WIDTH
    OFFSET
    LENGTH

COLUMN_BLOCKS
```

A column descriptor may include TYPE or TYPE_REFERENCE when needed.

## 19.2. UINT column

```text
TYPE = UINT
WIDTH = 3
COUNT = 3

01 00 00
00 01 00
00 00 01
```

The payload occupies 9 bytes.

Individual values omit TYPE and WIDTH.

## 19.3. STRING column

```text
VALUES:
    Ali
    Ece
    Çağ
```

Offset table:

```text
00 00 03 00 06 00 0B 00
```

Data:

```text
41 6C 69
45 63 65
C3 87 61 C4 9F
```

The offset table occupies 8 bytes and the STRING data occupies 11 bytes.

The total is 19 bytes.

## 19.4. Nullable UINT column

```text
VALUES:
    20
    NULL
    21
```

Validity bitmap:

```text
00000101
```

Hexadecimal:

```text
05
```

Data:

```text
14 00 15
```

Complete payload

```text
05 14 00 15
```

The `00` in the NULL slot must never be interpreted as a VALUE.

## 19.5. Complete ColumnarDDM binary example

Each column descriptor in this example includes a TYPE field so that it can be read independently.

Local encoding codes

```text
01 = FIXED_WIDTH
02 = OFFSET_TABLE
03 = FIXED_WITH_VALIDITY
```

Column header:

```text
01
03 00
03 00
```

Column directory:

```text
01 03 01 03 00 20 00 09 00
02 05 02 00 00 29 00 13 00
03 03 03 01 00 3C 00 04 00
```

Each directory entry has this layout.

```text
FIELD_ID | TYPE | ENCODING | WIDTH | OFFSET | LENGTH
```

Payload:

```text
0000: 01 03 00 03 00 01 03 01 03 00 20 00 09 00 02 05
0010: 02 00 00 29 00 13 00 03 03 03 01 00 3C 00 04 00
0020: 01 00 00 00 01 00 00 00 01 00 00 03 00 06 00 0B
0030: 00 41 6C 69 45 63 65 C3 87 61 C4 9F 05 14 00 15
```

The total is 64 bytes.

This size excludes the global header and registries.

An optimized, schema-dependent version of this example may omit the TYPE fields from the column directory as well.

## 19.6. Row groups

It must be possible to store one million records across multiple column blocks.

```text
ROW_GROUP 0
    id WIDTH = 1

ROW_GROUP 1
    id WIDTH = 2

ROW_GROUP 2
    id WIDTH = 3

ROW_GROUP 3
    id WIDTH = 4
```

The logical column type remains UINT across all groups.

Each row group may carry its own encoding and compression metadata.

ColumnarDDM must support the following features.

- Column projection.
- Predicate pushdown.
- Zone maps.
- Block-level minimum and maximum.
- Null counts.
- Dictionary statistics.
- Vectorized scanning.
- Late materialization.
- Column pruning.
- Adaptive integer width.
- Variable-width STRING.
- Nested columns.
- List columns.
- Optional field bitmap.
- Block compression.
- Immutable column blocks.
- Update delta blocks.
- Compaction.

For nested LIST and RECORD columns, define the parent-child relationships for offsets, presence, and validity.

Updating a variable-width STRING must be possible without rewriting the entire file. Evaluate block-level replacement or delta storage.

---

# 20. KeyValueDDM
KeyValueDDM must optimize direct access to a VALUE by key.

A key can have types other than STRING.

Valid key types may include:

```text
STRING
INT
UINT
BYTES
TUPLE
Supported custom canonical types
```

Example of a heterogeneous key-value entry:

```text
KEY_TYPE | KEY_LENGTH | KEY
VALUE_TYPE | VALUE_LENGTH | VALUE
```

Binary:

```text
05 01 00 61 | 03 01 00 FF
05 01 00 62 | 03 02 00 00 01
```

Omit TYPE when a shared descriptor determines the key and VALUE types.

KeyValueDDM may include the following components:

```text
HASH_DIRECTORY
BUCKETS
KEY_VALUE_BLOCKS
OVERFLOW_STORAGE
FREE_SPACE_MANAGER
```

Resolving a hash collision requires checking logical key equality as well as comparing hashes.

When a value grows, the implementation may relocate it or use an append-only update.

Develop a persistent hash table with dynamic resizing, bucket splitting, and collision management.

---

# 21. IndexDDM
IndexDDM must represent persistent index data structures.

Evaluate the following index types and integrate them into a common Index Profile infrastructure:

```text
BTree
BPlusTree
Hash
Inverted
Bitmap
Composite
Prefix
Spatial
Vector
NestedPath
Unique
```

Example of a B+ tree leaf:

```text
KEY_TYPE = UINT
KEY_WIDTH = 3
ENTRY_COUNT = 3

01 00 00 | 01
00 01 00 | 04
00 00 01 | 06
```

Each entry has this layout:

```text
KEY | RECORD_REFERENCE
```

The metadata specifies the common key type and width, so individual keys carry no TYPE or LENGTH prefix.

Variable-width keys may use an offset table or length-prefixed entries.

IndexDDM must support:

- Internal nodes.
- Leaf nodes.
- Node splitting.
- Node merging.
- Root replacement.
- Range scans.
- Duplicate keys.
- Unique keys.
- Composite keys.
- Prefix compression.
- Posting lists.
- Stable record references.
- Index checksums.
- Index versioning.
- Transaction visibility.
- Recovery.

Do not sort integers by directly comparing their little-endian byte sequences lexicographically.

The comparator must understand the logical data type.

Different physical widths for the same UINT value must compare as logically equal.

Example:

```text
01
01 00
01 00 00
```

All three encodings represent the UINT value 1.

---

# 22. SortedRunDDM
SortedRunDDM is an immutable sorted segment format for LSM trees and log-structured storage engines.

Architecture:

```text
Mutable MemTable
        |
        v
Immutable MemTable
        |
        v
SortedRunDDM Segment
        |
        v
Compaction
```

Each segment may contain:

```text
RUN_HEADER
DATA_BLOCKS
SPARSE_INDEX
BLOOM_FILTER
BLOCK_STATISTICS
FOOTER
```

Example entry:

```text
KEY_LENGTH | KEY | SEQUENCE | OPERATION
VALUE_TYPE | VALUE_LENGTH | VALUE
```

The key type may come from a shared descriptor.

Support both PUT and DELETE operations.

A delete may use a tombstone.

Define version ordering explicitly.

Compaction must:

- Merge older versions.
- Preserve versions required by active snapshots.
- Avoid discarding tombstones prematurely.
- Be crash-safe.
- Update the manifest atomically.

Prepare benchmarks for read amplification, write amplification, and space amplification.

---

# 23. JournalDDM
Use JournalDDM for DDM DB's crash recovery and durability infrastructure.

Use append-only, framed journal records.

Example:

```text
LSN | TX_ID | OPERATION | LENGTH | PAYLOAD | CHECKSUM
```

Operation types:

```text
BEGIN
INSERT
UPDATE
DELETE
COMMIT
ABORT
CHECKPOINT
PAGE_UPDATE
COMPENSATION
```

Simplified binary fragment:

```text
64 00 00 | 07 | 01 | 00 00
65 00 00 | 07 | 02 | 05 00 | 2A 03 01 00 14
66 00 00 | 07 | 03 | 00 00
```

The implementation must precisely define:

- Record framing.
- Journal version.
- Transaction identity.
- Target record or page identity.
- Undo and redo information.
- Checksums.
- Truncated record detection.
- Segment sequence.
- Flush ordering.

JournalDDM alone provides no transaction guarantees.

Design the recovery algorithm in conjunction with the transaction manager, the durable commit policy, and the operating system's flush behavior.

---

# 24. EventDDM
EventDDM stores the application's logical events.

Keep JournalDDM and EventDDM separate.

JournalDDM serves physical or logical database recovery.

EventDDM records domain event history.

Example:

```text
InitialValue = 100
ValueAdded   = 20
ValueRemoved = 5
```

Binary event fragment:

```text
EVENT_ID | OBJECT_REF | TYPE | LENGTH | VALUE

01 01 03 01 00 64
02 01 03 01 00 14
03 01 03 01 00 05
```

Omit TYPE when the event schema specifies the event payload type in advance.

EventDDM must be able to support:

- Event ordering.
- Event ID.
- Aggregate identity.
- Timestamp.
- Event schema version.
- Snapshot.
- Replay.
- Idempotency metadata.
- Retention policy.

Replay must avoid arbitrary external side effects.

---

# 25. GraphDDM
GraphDDM must represent data as an object graph.

Objects must be able to reference each other, and GraphDDM must support cyclic graphs.

```text
OBJECT 01 -> OBJECT 02
OBJECT 02 -> OBJECT 01

OBJECT 01 -> OBJECT 03
OBJECT 02 -> OBJECT 03
```

Object Registry:

```text
01 = Object A
02 = Object B
03 = Shared Object C
```

Edge Registry:

```text
01 = FRIEND
02 = MEMBER_OF
```

Edge payload:

```text
01 01 02
02 01 01
01 02 03
02 02 03
```

Entry:

```text
SOURCE_REF | EDGE_TYPE | TARGET_REF
```

Evaluate the following features for GraphDDM:

- Directed edges.
- Undirected edges.
- Edge properties.
- Node properties.
- Shared object identity.
- Cyclic references.
- Adjacency lists.
- Adjacency blocks.
- CSR/CSC-style layouts.
- Reverse adjacency index.
- Graph traversal.
- Referential integrity.
- Deleted object policy.
- Lazy reference resolution.
- Garbage collection.

To construct a cyclic graph, the decoder may establish object identities first and then resolve references.

Reference resolution must avoid exhausting the stack through recursion.

---

# 31. SparseDDM
Develop SparseDDM for data structures in which most values are default or empty.

Example:

```text
[0, 0, 0, 256, 0, 0, 0, 1000, 0, 0]
```

Descriptor:

```text
TYPE = UINT
VALUE_WIDTH = 2
LOGICAL_COUNT = 10
STORED_COUNT = 2
DEFAULT_VALUE = 0
```

Payload:

```text
03 00 | 00 01
07 00 | E8 03
```

Each entry has this layout:

```text
INDEX | VALUE
```

Evaluate the following layouts for SparseDDM:

```text
COORDINATE
BITMAP
CSR
CSC
RUN_BASED
DEFAULT_EXCEPTIONS
SPARSE_TENSOR
```

Distinguish DEFAULT VALUE, MISSING VALUE, and NULL.

Select sparse encoding only when it saves space.

The optimizer must analyze cost using density, index width, and VALUE width.

---

# 32. TimeSeriesDDM
TimeSeriesDDM must optimize time-based measurements and events.

Example:

```text
Timestamp   Value

1000        20
1060        21
1120        25
1180        22
```

Descriptor:

```text
TIME_UNIT = SECOND
BASE_TIMESTAMP = 1000
INTERVAL = 60
COUNT = 4
VALUE_TYPE = UINT
VALUE_WIDTH = 1
```

Value payload:

```text
14 15 19 16
```

Timestamp:

```text
timestamp(i) = base + i * interval
```

Irregular time intervals may use deltas:

```text
BASE = 1000
DELTAS = [60, 70, 60]
```

Evaluate the following features for TimeSeriesDDM:

- Fixed interval.
- Irregular interval.
- Delta timestamps.
- Delta-of-delta timestamps.
- Time partitioning.
- Time range queries.
- Block statistics.
- Out-of-order insertion.
- Retention.
- Downsampling.
- Missing samples.
- Multiple measurements.
- Adaptive integer width.
- Floating-point compression.

Explicitly define the metadata for the timestamp unit and epoch.

Support signed timestamps and pre-epoch values.

---

# 33. TensorDDM
Develop TensorDDM for multidimensional numerical data structures.

Keep the element type independent of its physical width.

Example matrix:

```text
1  256   2
3  1000  4
```

Descriptor:

```text
ELEMENT_TYPE = UINT
ELEMENT_WIDTH = 2
RANK = 2
SHAPE = [2, 3]
LAYOUT = ROW_MAJOR
```

Payload:

```text
01 00 00 01 02 00
03 00 E8 03 04 00
```

TensorDDM must be able to support these layouts:

```text
ROW_MAJOR
COLUMN_MAJOR
STRIDED
TILED
BLOCK_ADAPTIVE
SPARSE
RAGGED
```

Each tile may use a different physical width.

The logical element type must remain the same.

Tensor metadata may include:

- Shape.
- Rank.
- Stride.
- Element type.
- Element width.
- Layout.
- Alignment.
- Quantization metadata.
- Scale.
- Zero point.
- Tile shape.
- Sparse index.
- Compression.

Use safe arithmetic for tensor shape products and stride calculations.

DDM can store arbitrary-width integers. Do not assume that hardware can process every width directly.

GPU interoperability must use a separate physical compatibility layer.

---

# 43. DDM Database Engine — Overall vision
DDM DB must be a standalone database engine.

Its responsibilities must extend beyond opening a large StandardDDM file and loading every record into RAM.

It must have a full database engine architecture.

```text
DDM DATABASE
    |
    +-- Query Layer
    |     Parser
    |     Binder
    |     Optimizer
    |     Planner
    |     Executor
    |
    +-- Transaction Layer
    |     Transaction Manager
    |     Lock Manager
    |     MVCC
    |     Recovery
    |
    +-- Catalog Layer
    |     Databases
    |     Tables
    |     Schemas
    |     Indexes
    |     Functions
    |
    +-- Storage Engines
    |     Row Engine
    |     Columnar Engine
    |     Key-Value Engine
    |     LSM Engine
    |     Graph Engine
    |     Time-Series Engine
    |
    +-- Storage Foundation
          Page Manager
          Record Manager
          Buffer Pool
          Journal
          Free Space Manager
          File Manager
```

DDM DB must preserve the logical type system of DDM Core.

Do not introduce new logical types such as UINT8, UINT16, or INT64 specifically for DDM DB.

Each table must be able to select its physical storage profile.

---

# 44. Database Catalog
The Database Catalog must be persistent and versioned.

Store the following metadata.

```text
DATABASE_ID
TABLE_ID
TABLE_NAME
SCHEMA_ID
SCHEMA_VERSION
STORAGE_ENGINE
ROOT_REFERENCE
INDEX_REFERENCES
CONSTRAINTS
STATISTICS
```

The catalog itself may use SchemaDDM, RowPageDDM, or other suitable DDM profiles.

The System Catalog must represent the following concepts.

```text
Databases
Namespaces
Tables
Columns
Logical types
Physical layouts
Indexes
Constraints
Sequences
Transactions
Functions
Views
Permissions
Statistics
```

Catalog changes must be transaction-safe.

The catalog and stored data must remain consistent with each other after a database crash.

---

# 45. DDM DB storage engines
## 45.1. Row Storage Engine

Base storage profile

```text
RowPageDDM
```

Optimize this engine for OLTP workloads.

Required operations

```text
INSERT
UPDATE
DELETE
POINT LOOKUP
RANGE SCAN
PRIMARY INDEX
SECONDARY INDEX
```

## 45.2. Columnar Storage Engine

Base storage profile

```text
ColumnarDDM
```

Optimize this engine for OLAP, aggregation, and analytical scans.

Required capabilities

```text
Column projection
Predicate pushdown
Vectorized execution
Row groups
Dictionary encoding
Zone maps
Delta updates
Compaction
```

## 45.3. Key-Value Storage Engine

Base storage profile

```text
KeyValueDDM
```

Target low-latency exact lookups.

## 45.4. LSM Storage Engine

Base storage profiles

```text
SortedRunDDM
JournalDDM
```

Optimize this engine for write-heavy workloads.

It may use a memtable, immutable segments, Bloom filters, and compaction.

## 45.5. Graph Storage Engine

Base storage profiles

```text
GraphDDM
IndexDDM
```

Use this engine to traverse nodes, edges, and relationships.

## 45.6. Time-Series Storage Engine

Base storage profiles

```text
TimeSeriesDDM
ColumnarDDM
```

Support timestamp range queries, retention, and time partitioning.

## 45.7. Hybrid storage

Different tables in a single database must be able to use different storage engines.

Example

```text
users         -> RowPageDDM
analytics     -> ColumnarDDM
sessions      -> KeyValueDDM
event_logs    -> SortedRunDDM
relationships -> GraphDDM
measurements  -> TimeSeriesDDM
attachments   -> BlobDDM
```

The first release need not deliver transaction support for every storage engine at once.

Design the common storage interface and transaction contract from the outset.

An unsupported cross-engine transaction must never silently proceed with partial atomicity.

---

# 46. Page Manager
The Page Manager manages physical pages on disk.

Responsibilities

```text
Allocate page
Read page
Write page
Free page
Extend file
Validate checksum
Resolve page identity
Manage page generation
Track free space
```

A page ID can differ from its physical offset.

A page directory or page mapping can support relocation.

Page types

```text
DATA_PAGE
INDEX_PAGE
OVERFLOW_PAGE
CATALOG_PAGE
FREE_PAGE
LOB_PAGE
MANIFEST_PAGE
```

Page allocation and free-space management must be crash-safe.

A generation number can reduce the risk of stale references when a page is reused.

Handle torn pages, partial writes, and checksum mismatches.

---

# 47. Record Manager
The Record Manager manages logical record identities and physical storage locations.

Required operations

```text
INSERT RECORD
UPDATE RECORD
DELETE RECORD
READ RECORD
RELOCATE RECORD
SCAN RECORDS
RESOLVE RECORD_ID
```

Give records stable identities.

Example

```text
RecordID
    Logical object identity

PhysicalLocation
    File / Segment
    Page ID
    Slot ID
    Generation
```

A growing record may move to a different page.

Preserve its logical identity so indexes and references remain valid.

Manage the row schema and the physical layout version separately.

---

# 48. Buffer Pool and Cache
DDM DB must be able to operate without loading all data into RAM.

The Buffer Pool must manage disk pages in memory.

Features

```text
Page frames
Pin / unpin
Dirty page tracking
Eviction policy
Prefetch
Background flushing
Memory budget
Read-ahead
```

Evaluate LRU, CLOCK, or other suitable replacement algorithms.

Cache categories

```text
Page cache
Schema cache
Catalog cache
Index cache
Decoded value cache
Query plan cache
Column block cache
```

Define explicit rules for cache invalidation.

Flushing dirty pages must respect WAL ordering rules.

---

# 49. Transaction System
DDM DB must provide working transaction mechanisms.

Transaction lifecycle

```text
BEGIN
ACTIVE
PREPARE, if required
COMMIT
ABORT
RECOVERY
```

ACID properties

```text
Atomicity
Consistency
Isolation
Durability
```

Document in detail which mechanism provides each property.

Test the following scenarios in particular.

- Multiple record mutations.
- Updating a record and its index.
- Catalog mutation.
- Constraint enforcement.
- A transaction left incomplete by a crash.
- Rollback.
- Savepoints.
- Commit failure.
- Disk full.
- Interrupted write.

If cross-engine transactions are required, design a common transaction coordinator.

Each storage engine must have an explicit contract for commit and rollback.

---

# 50. WAL and Recovery
DDM DB may use write-ahead logging (WAL) based on JournalDDM.

Write-ahead rule

Before writing a change to a persistent data page, make the WAL record required for that change durable.

Acknowledge a commit only after the commit record is durable as required by the selected durability policy.

Recovery

```text
Open database
    |
Read recovery metadata
    |
Validate journal
    |
Identify relevant transactions
    |
Redo required operations
    |
Undo or discard incomplete work
    |
Restore consistency
```

Depending on the chosen algorithm, recovery may use undo/redo or copy-on-write.

Document the decisions on steal/no-steal and force/no-force buffer policies.

Consider ARIES-style recovery if appropriate.

A checkpoint may include the following information.

```text
Checkpoint LSN
Active transactions
Dirty pages
Durable state information
```

Rotate or truncate the WAL only after verifying that recovery, snapshots, and replication no longer require the old records.

Crash recovery tests must be able to interrupt the process at every possible write boundary.

---

# 51. MVCC and Concurrency
DDM DB must support multiple readers and writers.

If MVCC is implemented, each record version may carry an appropriate subset of the following metadata.

```text
BEGIN_VERSION
END_VERSION
CREATING_TRANSACTION
DELETING_TRANSACTION
PREVIOUS_VERSION_REF
```

Define snapshot visibility rules precisely.

Evaluate each isolation level separately.

```text
READ COMMITTED
SNAPSHOT ISOLATION
SERIALIZABLE
```

Distinguish snapshot isolation from serializable isolation.

Test concurrency anomalies such as write skew, phantom reads, lost updates, and dirty reads.

Concurrency mechanisms may include the following.

```text
Transaction locks
Row locks
Page latches
Index latches
Deadlock detection
Lock timeout
Version visibility
```

MVCC must allow old versions to be reclaimed.

Vacuum or garbage collection must preserve versions that active snapshots still need.

---

# 52. DDM DB Index Engine
Build the database index system on IndexDDM.

Supported logical index types

```text
PRIMARY
SECONDARY
UNIQUE
COMPOSITE
NESTED_PATH
FULL_TEXT
RANGE
HASH
BITMAP
```

Example path for a nested index

```text
profile.address.city
```

Preserve DDM's nested data model in the database.

Index keys must support arbitrary-precision INT and UINT.

Physical width differences must preserve logical equality.

When updating a record, follow these steps.

1. Identify the old index key.
2. Compute the new index key.
3. Check the constraints.
4. Update the affected index entries.
5. Manage the record mutation and index mutation in the same transaction.

Keep the index current.

Define rules for index rebuilding, online or offline index creation, and recovery.

---

# 53. DDM Query Language
Develop a SQL-like language or a suitable independent DDM Query Language for DDM DB.

The query language must work directly with DDM's logical type system.

Example

```sql
CREATE TABLE users (
    id UINT WIDTH 3 GROW,
    name STRING VARIABLE,
    age UINT WIDTH 1,
    balance INT VARIABLE,

    PRIMARY KEY (id)
)
USING ROW_PAGE;
```

This syntax is an initial proposal.

`WIDTH` does not select a Type ID.

`UINT WIDTH 3` and `UINT WIDTH 8` have the same logical type, UINT.

Columnar example

```sql
CREATE TABLE analytics (
    event_id UINT ADAPTIVE,
    timestamp TIMESTAMP,
    event_name STRING DICTIONARY,
    duration UINT ADAPTIVE
)
USING COLUMNAR;
```

Basic operations to support

```text
CREATE TABLE
ALTER TABLE
DROP TABLE
INSERT
UPDATE
DELETE
SELECT
CREATE INDEX
DROP INDEX
BEGIN
COMMIT
ROLLBACK
```

Consider the following query language features.

- Nested path access.
- LIST operations.
- MAP operations.
- NULL checks.
- MISSING checks.
- Type predicates.
- Arithmetic.
- Comparison.
- Sorting.
- Grouping.
- Aggregation.
- Joins.
- Subqueries.
- Parameterized statements.
- Prepared statements.
- Query limits.
- Transactions.
- Schema introspection.
- Explain plans.

Example nested query

```sql
SELECT
    name,
    profile.address.city,
    inventory.item_id
FROM users
WHERE
    tags CONTAINS 'premium'
    AND balance > 1000;
```

Define distinct query semantics for NULL and MISSING.

---

# 54. Query Parser, Binder, and Planner
Queries must pass through the following stages.

```text
Lexer
Parser
Abstract Syntax Tree
Binder
Semantic Validation
Logical Plan
Optimizer
Physical Plan
Executor
```

The binder must perform these tasks.

- Table resolution.
- Column resolution.
- Nested path resolution.
- Function resolution.
- Type checking.
- Schema validation.

The logical plan can represent operators such as the following.

```text
Scan
Filter
Projection
Join
Aggregate
Sort
Limit
```

The physical plan can select storage-aware operators such as the following.

```text
SequentialScan
IndexScan
ColumnarScan
HashJoin
NestedLoopJoin
MergeJoin
HashAggregate
SortAggregate
```

The optimizer may apply the following techniques.

```text
Predicate pushdown
Projection pruning
Index selection
Join ordering
Constant folding
Partition pruning
Cost estimation
```

Base planning decisions on actual statistics and measurements.

---

# 55. Query Executor
The executor must be able to process data without materializing everything at once.

Evaluate these execution models.

```text
Iterator-based execution
Batch execution
Vectorized execution
Streaming execution
```

The row engine must be able to use record batches and the columnar engine must be able to use column vectors.

Arbitrary-width integer operations must use the following.

- A native fast path for small values.
- An arbitrary-precision fallback for large values.
- Checked aggregation.
- Safe comparison.

For example, a SUM can exceed the width of its source column.

```text
Column element:
    UINT WIDTH = 1

SUM result:
    UINT WIDTH = 5
```

The result is still UINT.

Aggregate operations must never silently produce incorrect results on overflow.

---

# 56. Database constraints and schema evolution
Constraints to support

```text
PRIMARY KEY
UNIQUE
NOT NULL
CHECK
FOREIGN KEY
DEFAULT
```

Keep constraints on arbitrary-precision integers distinct from their physical storage width.

A UINT field stored in three bytes need not have a logical maximum of 16,777,215. Its growth policy determines the limit.

Schema migration must distinguish the following operations.

```text
ADD FIELD
REMOVE FIELD
RENAME FIELD
CHANGE CONSTRAINT
CHANGE LOGICAL TYPE
CHANGE PHYSICAL WIDTH
CHANGE ENCODING
CHANGE STORAGE PROFILE
```

Some migrations may affect only metadata.

Others may require rewriting records or rebuilding indexes.

If online migration is implemented, define the rules for concurrent access and transactions across the old and new layouts.

---

# 57. Database file organization
DDM DB may support single-file or multi-file operation.

## Single-file mode

```text
database.ddmdb

    Database Header
    Catalog
    Table storage sections
    Index sections
    Overflow sections
    Manifest
```

If a journal is required, it may reside in a separate durable file or in a dedicated crash-safe segment.

## Multi-file mode

```text
database/
    manifest
    catalog
    data segments
    index segments
    journal segments
    overflow segments
```

All components may use suitable DDM profiles.

Define file extensions and the physical directory layout in the specification.

The proposed `.ddm` and `.ddmdb` extensions are provisional.

Format identification must validate the magic bytes and header. The file extension alone is insufficient.

---

# 58. Database maintenance
Design the following maintenance operations.

```text
CHECKPOINT
VACUUM
COMPACT
REINDEX
ANALYZE
VERIFY
BACKUP
RESTORE
RECOVER
```

Vacuum must perform or support these tasks.

- Remove obsolete record versions.
- Preserve active snapshots.
- Reclaim free space.

Compaction must meet these requirements.

- Reduce fragmentation.
- Support merging SortedRun segments.
- Support merging column deltas.
- Remain crash-safe.

Backup must provide the following capabilities.

- Produce a consistent snapshot.
- Support incremental backups.
- Be able to use ImmutableDDM and DeltaDDM.
- Verify integrity.

Restore must perform the following tasks.

- Check the database version.
- Verify the manifest.
- Detect missing segments.
- Replay the journal if necessary.
- Check catalog and index consistency.

---
