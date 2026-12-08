# Database open decisions

2026-12-08. All entries OPEN. These DBD identifiers belong to ddm-db; shared wire WD identifiers belong to ddm-spec. Initial candidate choices are recommendations, not approved database file grammar, runtime guarantees or implementation evidence.

| ID | Decision | Architecture | Required closure | Status |
| --- | --- | --- | --- | --- |
| DBD-001 | Language/build and public core dependency | 1.2, 23.1.1 | C++20/CMake candidate; stable package boundary and version matrix. | OPEN |
| DBD-002 | Database file organization and magic/version | 3.1, 23.1.2 | Directory-first candidate; single-file future; no frozen bytes. | OPEN |
| DBD-003 | Manifest and atomic root publication | 3.2, 23.1.3 | Choose redundant root slots or append-only root record and validated generation. | OPEN |
| DBD-004 | Filesystem and multiprocess policy | 3.3, 23.1.4 | Local FS, one process candidate; lock/sync assumptions explicit. | OPEN |
| DBD-005 | Page size/header/kind and checksum grammar | 4.1, 23.1.5 | RowPageDDM WD-015; exact layout and torn page strategy. | OPEN |
| DBD-006 | Allocator and reuse generation | 4.2, 23.1.6 | Transactional free map, delayed reuse, no wrap. | OPEN |
| DBD-007 | Slot and relocation grammar | 4.3,7.1, 23.1.7 | Stable RecordID vs physical slot; WD-007/015. | OPEN |
| DBD-008 | Overflow and LOB identity | 4.4, 23.1.8 | Approved Blob/overflow references and safe bounds; WD-009/029. | OPEN |
| DBD-009 | Buffer replacement and private spill | 5.1,5.2, 23.1.9 | CLOCK/LRU candidate; no-steal baseline and budgets. | OPEN |
| DBD-010 | Catalog root and schema identities | 6.1,6.2, 23.1.10 | Schema/layout revisions, stable field IDs and transactional catalog. | OPEN |
| DBD-011 | Record identity and version descriptor | 7.1, 23.1.11 | Stable row ID, generation and visibility metadata. | OPEN |
| DBD-012 | Recovery/buffer algorithm | 9.1, 23.1.12 | No-steal/no-force redo candidate vs COW/ARIES; select before durable claim. | OPEN |
| DBD-013 | WAL framing and LSN | 9.1, 23.1.13 | JournalDDM WD-020; record grammar/checksum/commit and durable prefix. | OPEN |
| DBD-014 | Durability modes and ACK semantics | 8.2,9.4, 23.1.14 | Sync default candidate; unknown outcome and OS/filesystem assumptions. | OPEN |
| DBD-015 | Torn page repair and recovery policy | 9.2, 23.1.15 | Verified full-page redo/double-write/COW; interior corruption fail closed. | OPEN |
| DBD-016 | Checkpoint and reclamation | 9.3, 23.1.16 | Recovery/snapshot/backup horizons, durable anchor and rotation. | OPEN |
| DBD-017 | Initial concurrency model | 8.1,10.2, 23.1.17 | Single writer, multiple readers candidate; no unsupported multiwriter claims. | OPEN |
| DBD-018 | MVCC version and snapshot semantics | 10.1, 23.1.18 | CSN interval, own writes, catalog binding and index visibility. | OPEN |
| DBD-019 | Isolation levels and conflicts | 10.2, 23.1.19 | RC/SI/serializable separate; anomaly oracle and lock/SSI choice. | OPEN |
| DBD-020 | Vacuum and snapshot retention | 10.3,17.1, 23.1.20 | Safe horizon and transactional reuse. | OPEN |
| DBD-021 | Index comparator and key identity | 11.1, 23.1.21 | Arbitrary width, NULL/MISSING, collation, NaN, canonical version. | OPEN |
| DBD-022 | B+ tree and hash physical grammar | 11.2,11.3, 23.1.22 | IndexDDM WD-018; exact page/bucket layout and recovery. | OPEN |
| DBD-023 | Index build and schema cutover | 11.4,12.2, 23.1.23 | Online snapshot/catch-up/publish, old roots and crash. | OPEN |
| DBD-024 | Constraint NULL and deferred policy | 12.1, 23.1.24 | PRIMARY/UNIQUE/FK/CHECK/default, exact semantics. | OPEN |
| DBD-025 | DDL and migration policy | 12.2, 23.1.25 | Metadata/rewrite/reindex, old schema snapshots and rollback. | OPEN |
| DBD-026 | Query language and expression semantics | 2.2,13.1–13.3, 23.1.26 | SQL-like candidate; missing/default/UNKNOWN, numeric coercion and AST. | OPEN |
| DBD-027 | Planner/statistics and execution model | 14.1,14.2,15.1, 23.1.27 | Rule-first, cost and batch candidate; independent equivalence. | OPEN |
| DBD-028 | COLOR/UUID/GRADIENT activation and index policy | 2.3, 23.1.28 | Spec WD-031–043; exact types only after approved rule; no auto conversion. | OPEN |
| DBD-029 | RowPage engine grammar | 16.1, 23.1.29 | WD-015, first clean-reopen gate. | OPEN |
| DBD-030 | Columnar engine grammar | 16.2, 23.1.30 | WD-016; row groups, validity, deltas, compaction. | OPEN |
| DBD-031 | KV and SortedRun engine grammar | 16.3,16.4, 23.1.31 | WD-017/019; key identity, tombstones and manifest. | OPEN |
| DBD-032 | Graph and time-series engine grammar | 16.5,16.6, 23.1.32 | WD-022/024; identity, time order, late/duplicate. | OPEN |
| DBD-033 | Event/Sparse/Tensor engine scope | 16.7, 23.1.33 | WD-021/023/025; independent profile and capability. | OPEN |
| DBD-034 | Hybrid transaction coordinator | 8.3,16.8, 23.1.34 | Reject unsupported pair before mutation; durable coordinator if enabled. | OPEN |
| DBD-035 | Backup/restore and retention | 17.2, 23.1.35 | Immutable/Delta WD-028; exact manifest and WAL pin. | OPEN |
| DBD-036 | Security/permission and runtime boundary | 18.1, 23.1.36 | Embedded threat scope, explicit runtime capability, no auto IO/execute. | OPEN |
| DBD-037 | Encryption and key rotation | 18.2, 23.1.37 | WD-014/029; coverage including WAL/temp/backup, nonce/AAD. | OPEN |
| DBD-038 | Public API and ABI contract | 19.1, 23.1.38 | Typed sessions, handles and cursor lifetime; optional C/bindings. | OPEN |
| DBD-039 | Memory and spill budget policy | 20.1, 23.1.39 | Unified accounting, secure spill, no loss or unsafe flush. | OPEN |
| DBD-040 | Benchmark methodology | 20.2, 23.1.40 | Reproducible measurements and matched guarantees. | OPEN |
| DBD-041 | Independent fault model and evidence | 21.1,21.2, 23.1.41 | Process kill vs power-loss simulation; external ACK oracle. | OPEN |
| DBD-042 | Concurrency and anomaly gate | 21.3, 23.1.42 | Deterministic schedules and observed allowed outcomes. | OPEN |
| DBD-043 | Release capability and migration matrix | 22.1, 23.1.43 | No release until approved evidence and owner authorization. | OPEN |
| DBD-044 | Future server/replication/distributed scope | 22.2, 23.1.44 | Explicit separate design, not baseline. | OPEN |

Closure template: DBD ID / date / owner; candidate alternatives and rationale; status; affected DB and DDM versions; dependency WD ID; exact durable grammar or observable policy; old/new compatibility; resource and failure semantics; independent positive/negative/fault/schedule cases; implementation and report pins; remaining gaps. Retain rejected/superseded decisions. No silent wire allocation or activation. See [spec WD register](https://github.com/YoungLionOrganization/ddm-spec/blob/d6da56d4c15e3739cd647eef85d017a6f85b5d0333fe6628e417b7b496ca6a48/docs/OPEN-WIRE-DECISIONS.md).
