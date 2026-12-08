# Database engineering roadmap

All milestones below are planned. The current delivery documents the design. There is no published implementation or passing test report. The DB labels below identify planned deliverables within this repository. Program phases and format decisions are maintained in [ddm-spec](https://github.com/YoungLionOrganization/ddm-spec/blob/main/ROADMAP-PROGRAM.md).

## DB-1. Pages, catalog, and clean reopen

**Dependencies.** Pin the Core reader and a versioned specification for the headers, schema references, logical values, physical widths, and stable references that this engine consumes. Document how the catalog identifies its root and how readers handle unsupported versions.

**Delivery.** Implement a bounded file reader and page manager first, then catalog lookup, a record manager with slotted pages, a bounded buffer pool, and primary lookup. Track slot generations when reusing space. Define the mapping from logical record ID to physical location before implementing relocation. Keep an unindexed table scan available as an independent reference.

**Acceptance.** Create a table, insert keys spanning UINT width boundaries, grow a record until it moves, delete a different record, reuse space, and reopen cleanly. Resolve the moved row through its original ID. An obsolete physical reference must fail safely. Compare all live records and values from the table scan with the primary index. Repeat with a buffer budget smaller than the data set to force eviction.

**Evidence.** Record catalog version and root, logical IDs, page/slot generations before and after movement, the logical contents expected after reopen, and the scan/index comparison. Include a truncated page and a bad slot extent with their expected diagnostics.

## DB-2. Atomic mutations, durable commits, and restart

**Dependencies.** DB-1 provides reproducible clean reopen. Select the durability policy, recovery algorithm, page flush policy, checksum coverage, and restart behavior for an incomplete journal tail.

**Delivery.** Treat row, index, space allocation, and catalog mutations as participants in a transaction. Add secondary indexes, unique constraint checks, rollback, restart, checkpoints, and safe log reclamation. Instrument writes and flushes at deterministic boundaries. Record commit acknowledgments outside the process under test.

| Interruption or failure | Acceptance observation |
|---|---|
| A secondary key changes and the transaction aborts | The old key still resolves to the row and the new key yields no entry. |
| A process dies during a journal frame or before the commit becomes durable | Ignore an incomplete trailing frame according to policy. A transaction lacking a valid durable commit leaves no partial row or index effects under the proposed WAL design. |
| A commit becomes durable immediately before the client receives the reply | The transaction survives restart under synchronous durability. Record the client's outcome as unknown. |
| The process dies after acknowledgment while data or index pages are still dirty | The acknowledged transaction survives. Catalog, both indexes, and row scans agree. |
| Disk space runs out during a write, or a flush reports an error | Report the error under the selected policy, suppress a success acknowledgment when durability is unknown, and reconcile the complete transaction at restart. |
| A crash interrupts checkpoint publication or restart itself | Reopening twice yields the same logical rows and catalog. Every log segment needed from the chosen valid checkpoint remains available. |

**Evidence.** For each run publish the initial image identity, ordered operations and acknowledgment log, injection event, persisted file state or reproducible generator, expected result, and recovered scan and index results. State whether the harness models process termination, power loss, partial writes, or other filesystem behavior.

## DB-3. Snapshots, concurrency, and schema changes

**Dependencies.** DB-2 establishes atomic updates across a row and its indexes. Specify the first supported isolation level, the instant at which it takes a snapshot, the conflict rule, and when an old version can be reclaimed.

**Delivery.** Implement version visibility in both scan and index paths. Define transaction conflicts, snapshot pinning, and catalog version binding. Classify each schema change as metadata-only, requiring a rewrite, or requiring index rebuilding.

**Acceptance.** Open a reader, replace an indexed value in a second session, commit the writer, and start a third session. Check each reader's result against its declared isolation contract before and after vacuum. Hold a snapshot across a catalog change and a row relocation. Verify the defined bind, retry, or rejection outcome for that reader. Exercise lost-update and write-skew schedules and compare outcomes with the claimed isolation level.

**Evidence.** Publish the session schedule, isolation level, commit order, observed rows and errors, catalog versions bound to each plan, and the reclamation point for obsolete versions.

## DB-4. Query language and execution

**Dependencies.** DB-1 supplies a scan oracle and DB-3 defines visibility. Pin the Core equality and ordering semantics and settle the query meaning of NULL, MISSING, and default values.

**Delivery.** Start with parameterized scan, filter, projection, and ordering over one row table. After the binder resolves field IDs and types, add index selection, nested paths, aggregates, and joins. Use a physical-plan explanation to expose access method and ordering assumptions.

**Acceptance.** Run the same bound query using a sequential scan and a secondary index at the same snapshot. Compare ordered results under a total ORDER BY and row multiplicities for unordered queries. Include unequal-width encodings of the same integer, absent nested fields, explicit NULLs, duplicate join keys, and a sum wider than its inputs. Capture the operator tree and expected type for each result.

**Evidence.** Publish queries, parameters, schema, data set or seed, snapshot, expected results, and the plans actually exercised. Separate estimates from measured rows and timings.

## DB-5. Additional engines and maintenance

**Dependencies.** DB-2 and DB-3 supply the transaction and snapshot contracts. Introduce one additional engine at a time after documenting its supported operations and crash model.

| Work item | First end-to-end gate |
|---|---|
| Columnar | Compare projected scans with row storage across mixed-width row groups, NULL validity, updates, and compaction. |
| Key-value and sorted runs | Force a hash collision and a run overlap. Resolve keys by logical equality and keep an older snapshot readable across tombstone compaction. |
| Graph and time-series | Traverse a cycle with a shared target under a work budget. Compare range queries over out-of-order samples with a sorted reference set. |
| Other profiles | Before claiming support for EventDDM, SparseDDM, or TensorDDM, identify its DB operations and publish a round-trip with replay, default/missing, or shape/stride checks as applicable. |
| Hybrid transactions | Reject unsupported engine combinations before mutating either participant. A supported combination must recover all participating tables together. |
| Backup, restore, and maintenance | Restore a snapshot into an empty directory. Compare catalog, logical rows, and indexes. Omit a required segment and verify explicit restore failure. Repeat after an interrupted compaction or reindex. |

**Evidence.** Publish an engine capability table and correctness results for the same logical workload before benchmarking. Record data distribution, memory budget, hardware, versions, throughput, latency, and storage cost. For sorted runs, report read, write, and space amplification with their denominators.

## Decisions that gate implementation

| Question | Required before | Evidence for a decision |
|---|---|---|
| How are catalog roots published and how does a reader distinguish an obsolete physical reference after slot reuse? | Freezing DB-1 page/file layout | Reopen and relocation traces including a reused slot. |
| Which flush primitives and filesystem assumptions support each durability mode? What happens on an unknown commit outcome? | Advertising DB-2 durability | Crash matrix and client-visible acknowledgment outcomes on each claimed platform. |
| Which isolation levels are promised, and which schema versions must stay readable while a snapshot is pinned? | DB-3 release | Explicit schedules with allowed outcomes plus a vacuum or online migration trace. |
| How are NULL, MISSING, key collation, and arbitrary-width keys ordered for an index scan? | DB-4 indexed query equivalence | Independently reviewed expected results for equality, range lookup, and sorting. |
| Which engine pairs support a shared atomic commit, and which operations can run during compaction or backup? | Enabling the corresponding DB-5 operations | Capability matrix, interruption tests, and a validated restore. |

## Recording a milestone

Link the implementation commit, specification revision, conformance case IDs and results, applicable operating system and filesystem, and outstanding deviations. If the next milestone depends on this contract, identify that dependency in its pull request. A proposed test case or illustrative byte sequence is a planning artifact until a reproducible execution report exists.
