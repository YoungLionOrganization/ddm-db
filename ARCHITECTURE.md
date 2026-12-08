# DDM DB — Master Database Engineering Architecture

> Baseline `8dda03b876896af41911a24790bbc3ff9f97aa03da69fcb7c1d2fa54f0a76aa1` (2026-12-08). Documentation-only repository; no C++ source, build, executable, test results or database format release observed. This is a detailed engineering contract and candidate design, not a ratified wire format or implementation.

## Targeted context and authority

Read this shared preamble once, select numbered leaf tasks from [ROADMAP.md](ROADMAP.md), then read only linked architecture lines, relevant ancestors, dependency decisions and governing rule. [DESIGN.md](DESIGN.md) preserves historical database design; [legacy roadmap](docs/ROADMAP-LEGACY.md) retains DB-1–DB-5 acceptance. [Open database decisions](docs/OPEN-DECISIONS.md) records stable DBD IDs. Existing wire grammar belongs to [ddm-spec](https://github.com/YoungLionOrganization/ddm-spec/blob/d6da56d4c15e3739cd647eef85d017a6f85b5d0333fe6628e417b7b496ca6a48/ARCHITECTURE.md), including [WD register](https://github.com/YoungLionOrganization/ddm-spec/blob/d6da56d4c15e3739cd647eef85d017a6f85b5d0333fe6628e417b7b496ca6a48/docs/OPEN-WIRE-DECISIONS.md). Reuse the [core public architecture](https://github.com/YoungLionOrganization/ddm-core/blob/b95daa55d08c99e1d4849cb1b823a19d7fcb9f7e2965c090649ff1f1f4288e28/ARCHITECTURE.md) and [independent conformance architecture](https://github.com/YoungLionOrganization/ddm-conformance/blob/1bb6d6289663c4ead147676347944ace490ae85e0de32af05a6b476f18b1d9f1/ARCHITECTURE.md). Pins are inspection baselines, not automatic compatibility approvals. A new persistent page/index/WAL/manifest grammar must be reviewed in spec and independently authored vectors before claiming interoperability. DB owns transaction, query, engine and recovery policies. Do not persist C++ structs, pointers, cache tags or private allocator choices.

## Architecture topology

```text
Embedded public API / CLI / sessions / optional bindings
              |
Lexer -> Parser -> AST -> Binder -> Logical plan -> Optimizer
              |                                       |
              +---------------------> Physical plan / Executor
                                      | typed bounded batches
                     Catalog / schema / constraints / statistics
                                      |
                 Transaction coordinator / visibility / locks
                    |                 |                 |
               Row engine      Columnar / KV / LSM      Graph / time-series
                    |              future engines      event / sparse / tensor
               Record manager / Index manager / engine capability
                    |
      Page manager / allocator / buffer pool / overflow / core values
                    |
           WAL / checkpoint / recovery / root publication
                    |
                 File IO / durable storage / explicit fault model
```

Logical types and stable identities are common. Physical storage engines can differ per table; unsupported cross-engine operations must reject before mutation. Core is a public library dependency, never copy its parsers. Query and storage are bounded; a database larger than RAM is a first-class requirement. Opening a database never executes embedded functions or implicitly resolves external resources.

## Candidate initial implementation decisions (not approved)

- C++20/CMake, installed core package, embedded local database; directory-backed first, single-file and server mode later. Fixed page sizes 4/8/16/32 KiB evaluated, no exact persistent header allocation yet.
- G1 clean-reopen row engine first. G2 candidate redo-only no-steal/no-force WAL: uncommitted writes private, committed redo durable before authoritative home writes, sync commit before ACK, full-page images or reviewed repair for torn pages; compare COW and ARIES-style steal/undo/redo before freezing. Private staging spill allowed only if unreachable and safe. No uncommitted home write.
- One owning process, serialized writer and multiple snapshot readers initially; no claim of multiwriter serializable isolation. Candidate snapshot visibility based on commit sequence intervals; evaluate read committed, snapshot isolation and serializable independently. Write skew is not ruled out by SI alone.
- Stable RecordID separate from physical segment/page/slot/generation; indexes must preserve identity after relocation and version visibility. B+ tree candidate for primary/range, hash for exact lookup later. Comparator versioned and identical to admitted query equality/order.
- Rule-based optimizer and bounded pull batches first, cost model/vectorization/spill later. Exact arithmetic fast path plus arbitrary precision fallback, NULL/MISSING/default distinct. Query grammar SQL-like proposal, not full SQL compliance.
- COLOR/UUID/GRADIENT owner-approved directions are candidates 0x0A/0x0B/0x0C, not activated in existing DDM versions. COLOR reuses existing full LENGTH_WIDTH slot as format selector, UUID true LEN=16 RFC octets, GRADIENT true outer LEN. DB never introduces new logical type IDs or changes legacy wire. Core private packed memory can be reused losslessly.
- Synchronous durability default candidate, explicit relaxed mode only after reviewed guarantee. A durable commit with lost reply is unknown to the client, not automatically aborted. Page checksum detects corruption, not authenticity. No plaintext exposed before authentication.

## Hard invariants and acceptance

One INT and one UINT regardless of physical width. Preserve exact typed values, required raw bits, NULL/MISSING/empty/zero/false, stable IDs, schema/layout revisions and safely bounded opaque bytes. All lengths, counts, offsets and host conversions checked before memory/IO. No silent truncation or loss. A transaction updates row/index/catalog/allocation atomically; every visible index result agrees with a same-snapshot authoritative scan. Reclaim only after snapshots, backups and recovery no longer need data. Acknowledged synchronous commit survives the declared fault model; incomplete transactions have no partial effects; unknown outcomes explicitly resolvable. No automatic external IO/execution. No unbounded materialization, decompression, recursion or task queues. Test data larger than memory budget. Benchmark and fault evidence distinct from grammar conformance. No test, implementation, normative or release claim from a design checkbox.

## Delivery gates and evidence

G0 build/core integration and independent harness; G1 clean reopen, relocation, primary index and bounded buffer; G2 atomic transaction and restart/fault tests; G3 snapshot visibility/concurrency/schema/vacuum; G4 query equivalence; G5 each additional engine and maintenance/restore. Gate order matters: a later operator or profile may be prototyped, but not advertised without prerequisites. Current first-reader core scope and nine-profile evidence do not ratify RowPageDDM/IndexDDM/JournalDDM or a database format. All implementation tasks open. Checked means only baseline documentation or traceability is present.

## Research anchors (design references, not adopted formats)

[SQLite atomic commit](https://www.sqlite.org/atomiccommit.html) and [WAL](https://www.sqlite.org/wal.html) for explicit durability and filesystem boundaries; [PostgreSQL WAL reliability](https://www.postgresql.org/docs/current/wal-reliability.html) for sync/storage failure assumptions; [Apache Arrow columnar format](https://arrow.apache.org/docs/format/Columnar.html) for column buffer/offset/validity design. DDM does not inherit their wire bytes, performance, license obligations from mere reference, or guarantees. Validate selected algorithms under DDM's own versioned rules and fault model.

## 1. Governance, component architecture and milestones

Module-level contracts and independently verifiable engineering obligations.

### 1.1. Authority, scope and compatibility

DDM DB is an engine, not a competing binary type system. The spec owns wire grammar; core owns portable DDM value I/O; conformance independently verifies bytes and DB behavior. Database policy is defined here and reviewed before claiming it.

#### 1.1.1. Record existing documentation-only baseline

README, DESIGN, ROADMAP and AGENTS exist; no implementation, CMake, CI or tests observed.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 1.1.2. Preserve original design and milestone provenance

Keep DESIGN.md and original roadmap; link source requirements rather than overwriting historical examples.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 1.1.3. Define support capability manifest

Machine-readable version/engine/operation/isolation/durability/provider matrix; reject unsupported requests before side effects.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.1.4. Pin dependency revisions

Record spec/core/conformance revisions, public API compatibility and allowed wire versions; verify during build and open.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.1.5. Define compatibility decision protocol

Any durable grammar needs spec review, explicit version and independent vectors; never promote illustrative bytes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.1.6. Define release milestone boundaries

Clean reopen first, then crash-safe atomicity, MVCC, queries, engines; every claim tied to observable evidence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 1.2. Engineering and module topology

Proposed implementation language C++20 to share the public core package; language choice and build dependencies remain reviewable. Modules use acyclic contracts, not cross-module globals.

#### 1.2.1. Create build and package skeleton

CMake, install/export DDM::DB, find_package DDMCore, optional CLI/tests; build with warnings and sanitizers.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.2.2. Define dependency graph and interfaces

base/io -> page/buffer -> catalog/record/index -> txn/recovery -> engine/query -> API/CLI; break cycles through narrow service interfaces.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.2.3. Define public error/result contract

Typed status and contextual diagnostics, no exceptions crossing ABI boundary; preserve underlying core diagnostic.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.2.4. Implement configuration and feature registry

Checked typed settings, explicit read-only and durability mode, memory and IO ceilings, immutable open-time settings.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.2.5. Implement platform abstraction and test injection

Virtual filesystem, clock, randomness and fault hooks; production paths not test-only mocks.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.2.6. Establish incremental CI and release hygiene

Debug/release, Linux/Windows/macOS as available, sanitizers, deterministic test seeds and package smoke; no release until authorized.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 1.3. Milestone dependency gates

G0 foundation; G1 clean reopen row engine; G2 durable atomic transactions; G3 snapshot and concurrency; G4 query; G5 extra engines and maintenance. Capabilities remain disabled until dependencies proven.

#### 1.3.1. Define G0 foundation acceptance

Installed core adapter, independent basic types, IO errors, build and test harness.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.3.2. Define G1 clean reopen acceptance

Stable row identity across relocation/slot reuse, scan versus primary index, bounded buffer, malformed page.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.3.3. Define G2 durability acceptance

Multi-row/index/catalog commit, abort and crash matrix; acknowledge only under declared policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.3.4. Define G3 visibility acceptance

Pinned readers, write conflicts, old/new schema bindings, vacuum safety and anomaly schedules.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.3.5. Define G4 query acceptance

Same snapshot, independent scan and index plan, exact results and parameter typing.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 1.3.6. Define G5 engine release acceptance

Per-engine format/capability, transactional recovery and maintenance/restore evidence; unsupported hybrid rejected.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 2. DDM logical values and database semantics

Module-level contracts and independently verifiable engineering obligations.

### 2.1. Logical value integration and typed identity

Reuse core logical types, views, canonical rules where approved. Database comparison is separately versioned and must not silently reinterpret data after a comparator update.

#### 2.1.1. Integrate public core value views

Read/write field, record, list and generic nested values; preserve type, raw bytes, context and owner lifetime.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.2. Implement arbitrary-width INT/UINT compare

Strip only redundant sign/magnitude extension for logical comparison; native fast path checked against arbitrary precision oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.3. Implement exact decimal operations

Coefficient/exponent compare without unbounded expansion; preserve source scale/raw bits; explicit arithmetic rounding.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.4. Define FLOAT query and index ordering

NaN, signed zero, infinity and cross-width rules; separate raw storage, canonical and SQL-like comparisons; require total comparator for index.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.5. Define string and bytes collation

Default binary UTF-8 byte order candidate; versioned optional collation, no implicit normalization; exact BYTES.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.6. Define temporal and custom value semantics

POSIX nanos and stable custom identity per spec; unknown types explicitly unsupported in predicates/keys.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.1.7. Implement nested typed traversal

Field ID/path, list ordinal, map key and union discriminator; distinguish missing, null and wrong type; bounded depth.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 2.2. NULL, MISSING, defaults and expression semantics

Candidate query rules: WHERE retains TRUE only; comparisons with NULL or MISSING yield UNKNOWN unless explicit predicates. MISSING remains distinguishable in raw results; defaults apply only via resolved access.

#### 2.2.1. Define raw and resolved access

Existing missing field vs null vs empty vs false vs zero; defaults substituted only for missing under bound schema.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.2.2. Specify truth tables

AND/OR/NOT, IS NULL, IS MISSING, IS PRESENT and type predicates; UNKNOWN filtering and short-circuit side effect rules.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.2.3. Specify sorting and grouping

Explicit NULL/MISSING ordering and group identity, stable tie behavior only with total ORDER BY; no silent coercion.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.2.4. Specify uniqueness and foreign-key null rules

Decide null/missing exemptions independently, primary key non-null/non-missing; versioned constraint policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.2.5. Define numeric type promotion

Exact INT/UINT, DECIMAL, FLOAT mixing only approved rules; division/overflow/error behavior; no width-based logical type creation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.2.6. Create independent expression truth-table fixtures

Exhaustively check states, operators, defaults, numeric boundaries and index equivalence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 2.3. COLOR, UUID and GRADIENT integration

Candidate logical IDs 0x0A/0x0B/0x0C not active in legacy DDM. COLOR full existing LEN slot selects format, UUID true LEN=16, GRADIENT true outer LEN. DB stores exact original data; query functions optional and explicit.

#### 2.3.1. Gate proposed logical types on spec/core capability

No on-disk activation or new DDM type codes until reviewed grammar and independent fixtures.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.2. Preserve COLOR exact descriptor and samples

Mixed formats, all zero bytes, hidden RGB, accepted float/padding bits; no automatic conversion during inserts/compaction.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.3. Define COLOR query and key policy

Raw typed identity distinct from perceptual equality; optional explicit conversion and channel predicates; no approximate index equality.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.4. Preserve UUID RFC 16-octet identity

Nil/max not NULL; exact binary compare, lexical order and explicit text/GUID adapter; generation optional.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.5. Define UUID unique and range indexes

Version/variant not separate tag; time locality of v7 not global monotonicity; unique constraints use entire value.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.6. Preserve GRADIENT exact stop semantics

Geometry, order, equal positions, raw numeric precision and mixed color context; derived samples do not replace original.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.7. Define explicit gradient evaluation functions

Sampling may round, needs context/output policy, no automatic execution; not index key until reviewed total identity.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 2.3.8. Verify generic API and packed batch storage

All three use normal column/value API, reuse core private arena; exact reopen and scan/index evidence after activation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 3. Database files, manifest and filesystem

Module-level contracts and independently verifiable engineering obligations.

### 3.1. Database organization and manifest

Single-file and directory modes are proposed; start with directory mode for explicit WAL/data lifetimes. File extension never identifies format. No invented numeric IDs are normative.

#### 3.1.1. Specify database identity and format discovery

Magic/version/required features, database ID, catalog root, metadata bounds and unsupported-version error.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.2. Specify manifest logical fields

Database ID, generation, checkpoint reference, root-set references, segment identities and checksums; exact wire grammar pending spec.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.3. Specify directory mode structure

Manifest/catalog/data/index/WAL/overflow/temp paths; no unsafe user path joins; segment ID distinct from filename.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.4. Specify single-file mode boundary

Section/extent directory, journal location, growth and atomic root publication; gate until independent crash tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.5. Define open/create lifecycle

Exclusive create, no overwrite by default, validate metadata before allocation, read-only clean/recovery policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.6. Define close and destruction lifecycle

Explicit handles, active transaction cancellation/abort policy, no implicit durability claim from destructor, release locks safely.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.1.7. Define feature/version upgrade and downgrade

Read-only inspection where supported, transactional migration or copy, preserve original on failure; unsupported features fail closed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 3.2. Root publication and persistent identities

Candidate root-set manifest with checksummed generation and redundant publication slots or append-only root records. Select one only after filesystem and recovery review. Generation alone does not prove a root is valid.

#### 3.2.1. Define root-set atomicity

Catalog/data/index/free-space roots represent same committed generation; reject mixed epoch roots.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.2.2. Define redundant root validation

Check version, extent, checksum, generation, referenced reachable pages and commit/recovery status; never choose corrupt newest solely by number.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.2.3. Define publication sequence

Persist dependencies before root visibility; sync file and parent directory where needed; specify crash outcomes at every boundary.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.2.4. Define generation and sequence exhaustion

Checked monotonic IDs, no wrap, explicit migration/read-only failure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.2.5. Define segment identity and lifecycle

Active/sealed/retired/orphan, generation and durable references; no unlink before pins/checkpoint allow.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.2.6. Implement orphan discovery without destructive recovery

Report unreachable staging files; reclaim only after validated root/WAL reachability and explicit safe policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 3.3. Filesystem abstraction and multiprocess policy

Initial candidate local filesystem, one owning process with multiple sessions; no NFS/network-filesystem durability guarantee without separate evidence.

#### 3.3.1. Implement exact positional read/write

Handle short IO, EINTR, EOF, checked offset, aligned buffers only where needed; no unchecked casts.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.3.2. Implement file sync and directory sync abstraction

Distinguish data/file/metadata sync, platform guarantees, failure propagation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.3.3. Implement file creation/rename/truncate primitives

Exclusive creation, same-directory staging, atomic rename where supported, no success before durability policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.3.4. Define process ownership and file locking

One process owns writer; read-only/open conflict policy, lock identity and stale lock handling via OS.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.3.5. Define filesystem capability discovery

Sparse files, mmap, direct IO, atomic write and sector assumptions not assumed; unsafe modes refused.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 3.3.6. Implement fault-injectable IO

Deterministic partial write, reorder, disk full, sync fail, dropped writes and crash hooks; record actual simulated vs real faults.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 4. Page manager, allocator and overflow

Module-level contracts and independently verifiable engineering obligations.

### 4.1. Page grammar and safe addressing

Candidate fixed page size selected at database creation (4/8/16/32 KiB to benchmark), versioned header with page identity/generation/kind, used bounds, checksum, pageLSN if WAL policy. Exact offsets/IDs pending RowPageDDM spec. No native struct serialization.

#### 4.1.1. Define page size and header field table

Width, byte order, unit, checksum coverage, reserved bits and exact page extent; independent fixtures.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.2. Define page kinds and admission

Data/index/overflow/catalog/free/LOB/manifest; validate kind before interpreting body.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.3. Define page identity and physical mapping

Page ID separate from file offset, generation checked on reuse, checked page*size and segment offset.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.4. Define page checksum and torn-page policy

Detect corruption, not authentication; repair only from verified WAL/image under approved recovery; fail closed otherwise.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.5. Implement bounded page reader/validator

Read full declared extent, check headers/kind/bounds before interpreting slots or pointers.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.6. Implement page encoder and write staging

Construct exact bytes, deterministic padding and checksum, avoid in-place publication outside transaction policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.1.7. Test page boundaries and malformed cases

Zero/overflow/invalid kind, bad checksum, truncation, stale generation, last page and tiny budgets.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 4.2. Allocation, free space and extent management

Free-space metadata is transactional. A free page must not be reachable from any live root, pinned snapshot or required redo/undo record.

#### 4.2.1. Define allocation and free state machine

Free/reserved/allocated/retired/reclaimable, ownership and generation; only commit publishes changes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.2. Implement transactional allocation map

Bitmap/extent-tree candidate, checked range and duplicate ownership; persist atomically with data/root.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.3. Implement free-space search and coalescing

Size-class or ordered extent selection, deterministic split/merge and fragmentation metrics.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.4. Implement file extension and quota checks

Checked capacity and disk budget, crash after extension leaves unreachable bytes not allocated to live rows.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.5. Implement delayed reuse and generation checks

Reclaim only after snapshot/WAL horizon, increment generation and reject stale location.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.6. Implement free-space rebuild/verify

Compare authoritative reachability, detect double allocation, dangling free entries and orphan extents; repair explicit offline.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.2.7. Test allocator crash and concurrency schedules

Reserve/abort/commit/reuse, disk full, root interruption and repeated recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 4.3. Slotted data page and compaction

Candidate page header + slot directory growing forward and record region growing backward. Slot contains location/length/status/generation; logical RecordID lives above slot. Free regions may be compacted without changing identity.

#### 4.3.1. Specify slot directory and record area grammar

Exact offsets/lengths, slot count, free boundaries, alignment/padding and overlap prohibition.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.2. Implement slot lookup and validation

O(1) indexed slot with checked generation, deleted/missing status, record span bounds.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.3. Implement insertion and slot reuse

Reserve space and slot atomically, reuse increments generation, no stale alias.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.4. Implement in-page update and relocation decision

Same-size overwrite only under approved MVCC/WAL policy; grow if space or relocate.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.5. Implement in-page compaction

Preserve slot identity and logical row, update offsets atomically, zero/unused policy per spec.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.6. Implement page fragmentation/free-space accounting

Total free vs contiguous free, compaction threshold and allocator hint; never trust stale hints for safety.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.3.7. Test slot boundaries, overlap and relocation

Exact end, zero/oversized records, stale slot, reuse and corruption; compare row scan before/after.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 4.4. Overflow, LOB and large values

Record body remains bounded; large value storage uses stable references to approved Blob/overflow representations. Logical value and raw bits preserved.

#### 4.4.1. Define overflow reference and ownership

Stable target ID, length, generation and context; no native pointer, validate cycle/hop limit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.2. Define large-record split strategy

Inline threshold candidate by page size, exact extent, preserve record identity and type.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.3. Implement bounded chain/chunk reading

Cross-chunk range, exact-end, missing/overlap/loop detection; never allocate full huge value unless requested.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.4. Implement transactional overflow allocation and replacement

New chunks staged, references published with row, old chunks retired after horizon.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.5. Integrate BlobDDM codec/auth policy

Approved codecs only, verify authentication before plaintext, bounded decompression and key failures.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.6. Implement streaming large-value API

Bounded input/output, cancellation, exact expected length and digest; rollback on partial source failure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 4.4.7. Test overflow lifecycle

Grow/shrink/relocate/delete, snapshot pin, missing chunk, wrong key/tag and crash during replacement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 5. Buffer pool, caching and IO

Module-level contracts and independently verifiable engineering obligations.

### 5.1. Buffer pool frame lifecycle

Page frames keyed by database/segment/page/generation. Pin prevents eviction; latch protects frame bytes; transaction lock governs logical conflict. Never conflate the three.

#### 5.1.1. Define frame state machine

Empty/loading/clean/dirty/flushing/error, pin count, pageLSN, generation and waiters.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.2. Implement page fetch and duplicate-read suppression

One loader per key, waiters receive same verified frame/error, no IO under global lock.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.3. Implement RAII pin/unpin and read/write guards

Checked lifetime, pin balance, latch release on exceptions/cancel and retained views.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.4. Implement dirty state and WAL-aware flush gate

Dirty only through mutation protocol, pageLSN <= durableLSN before authoritative write; no uncommitted home writes in baseline.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.5. Implement eviction and memory-pressure behavior

Never evict pinned or unsafe dirty frames; explicit budget wait/failure, no unbounded growth.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.6. Implement shutdown and drain

Resolve active guards, flush only allowed frames and preserve recovery contract; no fake success after IO error.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.1.7. Test frame lifecycle concurrency

Parallel miss, stale generation, pin exhaustion, dirty eviction, IO error and cancellation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 5.2. Replacement, prefetch and cache policy

Start CLOCK or simple LRU candidate; benchmark scan resistance and memory budgets. Cache is nonauthoritative and version-aware.

#### 5.2.1. Implement bounded baseline replacement

CLOCK/LRU choice, eligible clean frame selection, deterministic tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.2. Implement scan-resistant admission

Sequential scans use low-priority ring/bypass where appropriate, preserve hot pages.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.3. Implement bounded read-ahead and prefetch

Explicit queue budget, cancel obsolete hints, avoid polluting cache and redundant reads.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.4. Implement cache invalidation by generation/revision

Catalog/schema/index/decoded values/plans/column blocks keyed by immutable revision.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.5. Implement memory accounting

Frame bytes, metadata, pinned/reserved, IO scratch and decoded cache; report retained and peak.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.6. Implement adaptive tuning policy

Optional measured CLOCK-Pro/2Q/LRU variants, no unbounded background worker or permanent duplicate representation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 5.2.7. Benchmark constrained-buffer workloads

Dataset > RAM, sequential/random/mixed, dirty pressure, hit/miss, IO bytes, latency and eviction costs.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 6. Catalog and schema registry

Module-level contracts and independently verifiable engineering obligations.

### 6.1. Catalog logical schema and root

Catalog is authoritative transactional metadata, not a directory name. Candidate records reference stable IDs and separate logical schema revision from physical layout.

#### 6.1.1. Define database/namespace/table identities

Stable IDs, normalized or exact name policy, no accidental ID reuse; rename keeps identity.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.2. Define table metadata

Name, schema ID/revision, engine capability, root reference, indexes, constraints and stats version.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.3. Define system catalog object types

Columns, layouts, indexes, constraints, sequences, views, functions, permissions and stats; explicit versioned schemas.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.4. Define catalog bootstrap

Resolve root without circular dependency; independently validated minimal root and version.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.5. Implement catalog read and namespace resolution

Snapshot-bound lookup, duplicate/unknown handling, checked references.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.6. Implement transactional catalog mutation

Create/drop/rename tables/indexes, same transaction as physical root changes, abort leaves old catalog.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.1.7. Test catalog consistency and reopen

Scan/index root agreement, corrupt root, wrong schema, duplicates, old/new snapshot and crash.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 6.2. Schema registry and layout binding

Schema uses stable field IDs; row's original layout is resolved by its stored schema/layout revision, never current metadata guessed from name.

#### 6.2.1. Integrate core schema catalog interface

Pin supported version, exact descriptor constraints and zero-record metadata validation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.2. Implement logical schema registry

Field IDs/types, optional/nullable/default/constraints and stable revision.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.3. Implement physical layout registry

Mode, field widths, encodings, capacity, growth and profile; independent layout ID/revision.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.4. Implement schema binding for reads/writes

Bind correct row layout, resolve default only in resolved access, no reinterpretation of older bytes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.5. Implement catalog cache and invalidation

Version-aware cache, pinned old descriptors, no stale plan after DDL.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.6. Implement schema dependency graph

Table/index/view/function/foreign key dependencies and explicit drop/restrict/cascade policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 6.2.7. Test schema revisions and mixed layouts

Old/new rows, absent/null/default, width growth, unsupported layout and retained snapshot.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 7. Record manager and stable row identity

Module-level contracts and independently verifiable engineering obligations.

### 7.1. Record identity and row directory

RecordID is stable logical identity. PhysicalLocation is segment/page/slot/generation; neither location nor primary key alone is RecordID. Candidate row directory or indexed indirection maps identity to version/location.

#### 7.1.1. Define RecordID allocation and lifetime

Table scope, monotonic/generation policy, no reuse while references remain, overflow checked.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.2. Define record version descriptor

Schema/layout revision, version/txn visibility metadata, logical identity and exact payload bounds.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.3. Implement RecordID resolution

Snapshot-visible location/version, stale generation detection, no arbitrary pointer interpretation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.4. Implement insert and lookup

Encode with approved core layout, validate field/type/constraints before publish, return stable identity.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.5. Implement update and relocation

Preserve RecordID across width growth and page movement; indexes refer to identity or reviewed indirection.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.6. Implement delete and tombstone lifecycle

Logical deletion visibility, old versions pinned, reclaim only safe horizon.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.7. Implement full independent row scan

Traverse authoritative live rows without using tested index; preserve row multiplicity and exact values.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.1.8. Test clean reopen and identity oracle

UINT width boundary, relocation, delete/reuse, stale slot, tiny buffer and scan/index agreement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 7.2. Record encoding, mutation and streaming

Row storage reuses core approved type/record grammar; DB metadata distinct from value framing. No private color/UUID/gradient layout persisted accidentally.

#### 7.2.1. Implement exact typed record encoding

Descriptor-controlled fixed/inline/offset/capacity layout, preserve arbitrary-width values and presence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.2. Implement field projection without full decode

Resolve stable field IDs, bounded spans and selective values; full verification separately.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.3. Implement partial row update

Validate all changes against snapshot schema, preserve unrelated opaque/typed fields, explicit unsupported mapping.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.4. Implement width-growth and overflow policy

STRICT error or approved grow/relocate; metadata width vs value width separate; no truncation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.5. Implement batch insert/update staging

Checked count/budget, atomic batch or explicit per-item contract; no silent partial success.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.6. Implement streaming scan and cursor lifetime

Bounded batch/page pins, cancellation, stable snapshot and release resources.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 7.2.7. Test mixed typed records and migration

Null/missing/empty/default, huge ints, nested values, raw bits, relocation and exact save/reopen.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 8. Transactions and ACID

Module-level contracts and independently verifiable engineering obligations.

### 8.1. Transaction coordinator and lifecycle

Initial candidate single writer per database and multiple readers in one process; explicit begin/commit/abort, no claim of concurrent-writer serializable isolation. Later multiwriter and cross-engine support gated.

#### 8.1.1. Define transaction state machine

Active/preparing/committing/committed/aborting/aborted/unknown; illegal transitions reject; durable commit cannot be undone by client cancellation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.2. Implement transaction ID and commit sequence

Stable checked counters, monotonic visibility sequence, no wall-clock ordering assumption.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.3. Implement transaction-local write set

Row/index/catalog/allocation changes staged as one unit, read-your-writes and savepoint boundaries.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.4. Implement commit validation and participant coordination

Validate schema, constraints, conflicts and supported engines before durable record; all participant roots atomically visible.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.5. Implement abort and rollback

Discard private writes, release resources and restore prior state, no committed change undone.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.6. Implement savepoints

Ordered undo of private writes/constraint intents, nested release/rollback semantics; no independent durable commit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.7. Define unknown commit outcome and idempotent resolution

On ambiguous sync/response failure report UNKNOWN, use durable transaction token/status query; no blind retry or false abort.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.1.8. Test transaction atomicity and lifecycle

Multi-row/index/catalog/free-space, invalid transition, cancellation, rollback, disk full and ambiguous response.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 8.2. ACID policy and durability modes

Candidate synchronous durability default. Do not label relaxed mode durable against power loss. Define guarantee against process crash, OS crash and power loss separately.

#### 8.2.1. Specify atomicity mechanism

Committed WAL transaction or reviewed root set, all mutations visible together, no half index/catalog.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.2. Specify consistency mechanism

Constraints, validated grammar and index/catalog agreement at commit and recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.3. Specify isolation levels and scope

Initial writer serialization plus snapshot readers; later RC/SI/serializable each explicit anomaly contract.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.4. Specify synchronous durability contract

Commit acknowledgment only after required durable log and publication dependencies, storage assumptions documented.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.5. Review optional relaxed durability mode

Explicit potential loss of acknowledged commits after OS/power crash, never silent fallback from sync.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.6. Implement durability policy validation

Reject unsupported filesystem/provider modes before commit; surface sync errors and unknown outcome.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.2.7. Test external acknowledgment boundary

Harness outside DB records requests/replies and compares acknowledged durable transaction set after recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 8.3. Cross-engine transaction contract

Common interface begin/read/write/prepare/publish/abort/recover. Initial row-only mutation; unsupported engine pair rejected before either mutates. Two-phase commit is not sufficient by itself without durable coordinator decision and recovery.

#### 8.3.1. Define engine capability handshake

Per-engine read/write/txn/snapshot/index/maintenance features, version and atomicity.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.3.2. Define transaction participant registration

Stable engine/table identity, staged writes and deterministic lock ordering.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.3.3. Reject unsupported combinations early

Before mutation, planning/execution preflight; read-only combinations defined separately.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.3.4. Design durable coordinator decision

For future supported hybrid, prepare tokens, durable decision, idempotent recovery and in-doubt policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.3.5. Define participant failure and retry semantics

No partial success, unknown state resolution, resource cleanup and repeated recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 8.3.6. Publish cross-engine atomicity matrix

Pairwise supported combinations, mixed update/crash/rollback/compaction oracle, explicit unsupported cases.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 9. WAL, recovery and checkpoints

Module-level contracts and independently verifiable engineering obligations.

### 9.1. WAL grammar and durable ordering

Candidate G2: redo-only no-steal/no-force with private staged writes and committed redo records. Compare against COW root-set and ARIES steal/undo/redo before freeze. Uncommitted data never overwrites authoritative home pages; staging spill cannot be reachable.

#### 9.1.1. Choose and document recovery/buffer policy

Compare no-steal redo, steal+undo/redo and COW; decide page images vs logical records, write amplification and memory limits; DB decisions remain open.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.2. Specify WAL segment header and record envelope

JournalDDM pending grammar, magic/version/db/segment identity, LSN, txn ID, kind, length, checksum, prev link and bounded extent.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.3. Specify LSN and durable prefix

Monotonic positions, record/segment boundaries, checksum coverage, no wrap; durableLSN only after successful sync.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.4. Specify record kinds and transaction framing

Begin, page/record/index/catalog/allocation redo, commit, abort/checkpoint; commit covers complete required writes and transaction identity.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.5. Implement WAL append and bounded buffering

Exact writes, partial record detection, group flush and bounded queues; never expose unvalidated bytes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.6. Implement write-ahead gate

For committed home page writes, required redo durable first; pageLSN/generation checked; no uncommitted authoritative write.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.7. Implement commit record and acknowledgment

Write all redo then commit, sync under policy, publish visibility; cancellation after durable commit resolves as committed/unknown, not rollback.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.1.8. Test WAL ordering independently

Instrument write/sync/home-write events, short writes, invalid lengths, checksum, duplicate/reordered records and disk full.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 9.2. Recovery state machine and redo

Initial candidate replay complete committed transactions only. Verify contiguous valid log prefix and commit record; never treat arbitrary middle corruption as benign torn tail. Page image repair needs authenticated/validated identity and applicable LSN.

#### 9.2.1. Implement recovery bootstrap and exclusive lock

Discover last valid root/checkpoint, database identity, segment chain, version and required capabilities.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.2. Implement bounded journal scan

Validate lengths/checksum/order/transaction structure before allocating; distinguish incomplete final tail from interior corruption.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.3. Implement transaction analysis

Reconstruct committed/incomplete/aborted state and commit sequence; no partial application of incomplete transaction.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.4. Implement idempotent redo

Match page identity/generation and pageLSN; apply only necessary committed changes; verify full row/index/catalog result.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.5. Define torn-page repair strategy

Full-page image or reviewed double-write/COW recovery; detect bad page checksum and reject if no verified repair.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.6. Implement incomplete transaction discard

Baseline no-steal means private staging unreachable; cleanup only after live roots and required log verified.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.7. Implement restartable recovery and publication

Crash during recovery safe, reopen twice same logical state; no destructive repair without explicit policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.2.8. Test recovery independently

Exact initial image and committed prefix oracle, corrupted WAL middle, truncated tail, repeated crash and missing segment.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 9.3. Checkpoint, log rotation and reclamation

Checkpoint is a durable recovery anchor, not a promise every data page is clean. Candidate simple quiescent checkpoint first; fuzzy checkpoint later with explicit dirty/active metadata.

#### 9.3.1. Define checkpoint record and root dependency

Anchor LSN, consistent root set and dirty/active state as selected policy, exact validation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.2. Implement checkpoint scheduling

Bounded WAL bytes/time/dirty pressure triggers; explicit manual checkpoint, no unbounded latency promise.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.3. Implement flush ordering and publication

Required WAL durable, data/index/catalog/free metadata sync, checkpoint/root sync, then old log eligibility.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.4. Implement WAL segment rotation

Checked segment identity and sequence, durable creation, no gap or accidental overwrite.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.5. Implement reclamation horizon

Minimum required recovery LSN, backup/snapshot/replication pin; replication future optional, no removal of needed records.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.6. Implement checkpoint interruption recovery

Pick last verified anchor; retain previous recoverable state and all required log until new durable.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.3.7. Test checkpoint and rotation faults

Crash before/after data sync, root publish, log deletion, disk full and reopen twice.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 9.4. Group commit, pressure and observability

Group commit only batches durability work, never weakens acknowledgment or per-transaction atomicity.

#### 9.4.1. Implement bounded commit batch queue

Size/time policy, FIFO or documented fairness, cancellation before durable boundary.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.4.2. Implement shared sync completion

Each transaction acknowledged only when its commit LSN <= durableLSN and visibility published.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.4.3. Implement sync failure fan-out

Mark affected transactions unknown or aborted per proven prefix, no false success; recover before new mutation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.4.4. Implement WAL backpressure

Bound outstanding bytes, private staging and log growth; expose busy/resource limit rather than unbounded memory.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.4.5. Implement WAL metrics

Appended/durable/checkpoint LSN, flush count/latency, queue depth, bytes per commit and recovery lag.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 9.4.6. Benchmark durability modes separately

Throughput and p50/p95/p99 commit, group size, sync cost and write amplification; no unsafe comparisons.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 10. MVCC, concurrency and reclamation

Module-level contracts and independently verifiable engineering obligations.

### 10.1. MVCC version representation and visibility

Candidate committed version interval [beginCSN,endCSN), uncommitted creator visible only to self; delete creates tombstone or ends prior version atomically; version chain resolves snapshot. Snapshot sequence distinct from LSN/time.

#### 10.1.1. Define version metadata and committed sequence

Begin/end/creator/deleter or equivalent, version identity and checked infinity sentinel.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.2. Define snapshot creation and lifetime

Pin commit sequence and catalog revision atomically, close releases horizon; no partial root view.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.3. Implement visibility predicate

Own writes, committed interval, uncommitted/aborted exclusion, deleted state and read-your-writes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.4. Implement version chain traversal

Snapshot-visible row, bounded cycles and generation, no unbounded corrupt chain.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.5. Implement index-visible version lookup

Index entries or row recheck honor same snapshot and comparator; old keys retained until safe.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.6. Implement snapshot-safe schema binding

Old layout/catalog available until reader releases pin; explicit DDL conflict or retry.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.1.7. Test visibility schedule oracle

Reader before/after writer, update key, abort, delete, relocation, vacuum and old schema.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 10.2. Isolation and concurrency control

Start single-writer snapshot readers. Candidate multiwriter SI with first-committer-wins later; serializable requires stronger verified predicate/conflict control, not merely MVCC.

#### 10.2.1. Specify READ COMMITTED semantics

Statement snapshot, read-your-writes, allowed nonrepeatable reads; scope and conflict rules.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.2. Specify SNAPSHOT ISOLATION semantics

Transaction snapshot, write-write conflict, write skew allowed unless stronger mechanism; explicit claim.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.3. Specify SERIALIZABLE candidate mechanism

Predicate/range locks or SSI with dangerous-structure detection; no claim until anomaly suite passes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.4. Implement transaction lock manager

Row/key/table locks, compatibility matrix, ordered acquisition, timeout and cancellation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.5. Implement deadlock detection and victim handling

Wait-for graph or reviewed policy, deterministic rollback, no holding page latches across waits.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.6. Implement page/index latches and ordering

Short critical sections, coupling where needed, lock/latch separation and no IO under global latch.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.7. Implement conflict validation and retry protocol

Version checks, schema conflicts, unique-key serialization, retryable vs terminal errors.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.2.8. Test anomaly schedules

Dirty read, lost update, nonrepeatable, phantom, write skew and deadlock; allowed outcomes per level.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 10.3. Version reclamation and vacuum horizon

Oldest pinned snapshot, active transaction and backup/recovery needs constrain reclamation. Logical deletion does not imply immediate physical reuse.

#### 10.3.1. Implement pin registry and oldest visible sequence

Atomic registration before access, release on close/cancel, protect against stale token.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.3.2. Implement obsolete version detection

End version before safe horizon and no other retained root/reference; exact boundary tested.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.3.3. Implement index tombstone/version cleanup

Remove old entries only when no snapshot can observe; preserve uniqueness and scan agreement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.3.4. Implement free-space retirement handoff

Transactional reclaim, generation increment on reuse, no dangling references.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.3.5. Implement bounded vacuum batches

Time/memory/IO budget, cancellation and resumable progress, no long exclusive lock by default.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 10.3.6. Test long readers and vacuum races

Hold snapshot during updates/deletes/relocation, crash during vacuum, repeated recovery and reclaim after unpin.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 11. Index engine

Module-level contracts and independently verifiable engineering obligations.

### 11.1. Index key semantics and comparator

Index comparator must be stable, total for admitted keys and match query equality/range semantics. Canonical hash is not automatically order-preserving. Index stores comparator/version and schema binding.

#### 11.1.1. Define key encoding and logical comparator

Typed identity, arbitrary INT/UINT width equality, decimal exactness, string collation and composite ordering.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.1.2. Define NULL/MISSING and nullable unique policy

Explicit sort order and duplicate exemptions, primary keys non-null; versioned.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.1.3. Define nested path and multivalue key extraction

Missing/wrong type, array expansion semantics and multiplicity; no accidental fan-out.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.1.4. Define comparator versioning and rebuild requirement

Collation/semantic change invalidates index; reject stale comparator until rebuilt.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.1.5. Implement key hash and collision verification

Hash accelerator only, full typed compare on collisions; bounded adversarial input.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.1.6. Implement independent comparator property tests

Antisymmetry/transitivity/totality, equal differing widths, NaN policy, null/missing, nested and huge values.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 11.2. B+ tree index candidate

Default row primary/range index candidate B+ tree with slotted variable-length keys and stable RecordID targets. Exact IndexDDM page grammar pending spec. Do not persist native pointers.

#### 11.2.1. Specify node grammar and invariants

Level, key count, child pointers/identity, leaf links, separators, page bounds and checksum.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.2. Implement search and range cursor

Lower/upper bound, duplicate order, visibility recheck and stable continuation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.3. Implement insertion and split

Byte occupancy not key count alone, separator promotion, root split, transactional allocation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.4. Implement deletion and merge/redistribution

Minimum occupancy policy, root contraction, stable ordering and safe page retirement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.5. Implement large/composite key handling

Key size limit or approved overflow, exact comparator, prefix compression only lossless.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.6. Implement concurrent latch protocol

Initial writer serialized, readers snapshot-safe; future latch coupling and split visibility reviewed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.7. Implement index verification and rebuild

Structural tree checks, reachability, leaf chain and compare every key/RecordID against independent scan.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.2.8. Test tree model and crash boundaries

Random insert/update/delete, root split/merge, duplicate, variable-width and stale target; crash before/after split commit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 11.3. Hash and alternate indexes

Hash exact lookup, bitmap for suitable low-cardinality domains, full-text and spatial/vector extensions not baseline until independent semantics approved.

#### 11.3.1. Define hash bucket/directory grammar

Versioned hash algorithm/seed policy, stable identity, bucket count, overflow and bounds.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.2. Implement hash lookup and collision resolution

Compare full key, no hash-only equality; duplicate and adversarial collision tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.3. Implement hash growth/rehash

Transactional directory split/rebuild, old snapshot retention and recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.4. Define bitmap index semantics

Exact typed value dictionary, visibility and row identity, compressed bitmap losslessness; no implicit NULL conflation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.5. Define full-text index extension boundary

Explicit tokenizer/language/version, normalization and ranking separate from equality; rebuild on change.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.6. Define index type capability and optimizer admission

Only supported equality/range/order/predicate; approximate indexes require explicit semantics, never silently replace exact query.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.3.7. Test alternate index oracle

Collision, resize, low/high cardinality, old snapshot and scan equality.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 11.4. Index maintenance and online build

Every affected row and index change participates in the same transaction. Primary and secondary key changes must be atomic.

#### 11.4.1. Implement index delta extraction

Old visible key, new key, unchanged optimization, nested/multikey exact comparison.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.2. Implement uniqueness and constraint checking

Serialize conflicting keys, account own writes/deletes, verify target snapshot.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.3. Implement atomic row/index mutation

Stage all deltas, commit or abort together with catalog and allocation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.4. Implement offline index build

Scan fixed snapshot, deterministic sort/bulk build, validate against scan before catalog publication.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.5. Design online index build

Snapshot scan + bounded change capture, catch-up and atomic cutover; conflict/cancel and recovery policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.6. Implement index drop/reindex lifecycle

Retire old root after pins, preserve prior index on failure, update catalog transactionally.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 11.4.7. Test index mutation and build faults

Abort changed key, crash during build/cutover, concurrent reader and scan equivalence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 12. Constraints, DDL and schema evolution

Module-level contracts and independently verifiable engineering obligations.

### 12.1. Constraint engine

Logical constraints are not physical widths. A UINT WIDTH 3 may grow; it is not inherently capped at 16,777,215 unless declared constraint.

#### 12.1.1. Implement primary key rules

Non-null/non-missing and unique typed identity, composite keys and stable RecordID mapping.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.2. Implement UNIQUE policy

Explicit null/missing semantics, conflict serialization and existing rows validation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.3. Implement NOT NULL and required field rules

Separate presence and validity, defaults resolved only per declared policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.4. Implement CHECK expression contract

Bound deterministic typed expressions, UNKNOWN policy reviewed, no implicit external IO or untrusted function execution.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.5. Implement FOREIGN KEY constraints

Target key/identity, immediate/deferred policy, update/delete actions, cycle and transaction lock ordering.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.6. Implement DEFAULT and generated value policy

Exact typed value, explicit evaluation and volatility rules; stored vs resolved behavior.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.1.7. Test constraint interactions

Batch inserts, rollback, concurrent duplicate, parent delete, defaults and arbitrary-width boundaries.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 12.2. DDL and schema evolution

Classify metadata-only, rewrite-required and index-rebuild operations. Old readers bind immutable old catalog/schema until safe retirement.

#### 12.2.1. Implement CREATE/ALTER/DROP/RENAME lifecycle

Stable IDs, dependencies, permissions, transactional catalog changes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.2. Implement add/remove/rename field rules

Stable field ID, default/optional semantics, explicit data loss approval, old schema retained.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.3. Implement constraint evolution

Validate existing data or explicit not-yet-validated state, transactional validation and failure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.4. Implement logical type change

Explicit exact/lossy conversion policy, report offending rows; never silently reinterpret.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.5. Implement physical width/encoding/profile change

Same logical identity, checked growth, rewrite and independent equivalence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.6. Design online migration protocol

Snapshot copy, write capture, catch-up, validation, atomic switch and rollback; no unsupported concurrent mutation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.7. Implement migration recovery and cleanup

Durable progress, resumable or abort, old roots until pins/checkpoint, no partial schema publication.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 12.2.8. Test DDL schedules and migration

Pinned old reader, new writer, index rebuild, crash at cutover, incompatible value and exact reopen.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 13. Query language, binder and logical plan

Module-level contracts and independently verifiable engineering obligations.

### 13.1. Query language grammar and AST

SQL-like DDM Query Language candidate, not promised SQL standard compliance. WIDTH/ADAPTIVE/DICTIONARY are physical hints, not logical types.

#### 13.1.1. Specify lexical tokens and encoding

UTF-8 identifiers/strings, quotes, escapes, comments, numeric literal precision, source spans.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.2. Specify statement grammar

SELECT/INSERT/UPDATE/DELETE, CREATE/ALTER/DROP TABLE/INDEX, BEGIN/COMMIT/ROLLBACK, explicit supported subset.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.3. Specify expression grammar and precedence

Boolean, comparisons, arithmetic, nested paths, list/map operations, NULL/MISSING/type predicates.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.4. Implement lexer and bounded parser

Deterministic errors, recursion/token/AST limits, no unbounded backtracking or code execution.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.5. Implement typed AST and source spans

Immutable nodes, parameters and exact numeric literal representation; no lossy host double parse.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.6. Implement parser diagnostics and recovery

Stable error code/location, no partial execution on parse error; multi-statement policy explicit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.1.7. Test grammar fixtures and fuzzing

Valid/invalid syntax, deep nesting, malformed UTF8, numeric boundary and injection-like parameter strings.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 13.2. Binder, type checker and prepared statements

Binding resolves stable catalog/table/field/function identities against a snapshot. Plan invalidation follows schema/comparator/capability revision.

#### 13.2.1. Implement namespace/table/column binding

Ambiguity, aliases and scope, exact catalog IDs and permission checks.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.2. Implement nested path and collection binding

Record fields, list/map path types, missing and wrong-type policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.3. Implement parameter inference and validation

Explicit type or unambiguous inference, arbitrary-width values, no interpolation into SQL source.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.4. Implement expression type checker

Exact promotions, invalid operations, null/missing propagation and output schema.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.5. Implement function resolution and volatility metadata

Built-ins allowlisted, external runtime explicit only, no implicit function execution on open.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.6. Implement prepared statement lifecycle

Bound revision, parameter metadata, reusable plan and invalidation/rebind policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.2.7. Test binding and schema changes

Unknown/ambiguous names, incompatible parameter, stale plan, nested path, permissions and correct error spans.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 13.3. Logical plan and relational semantics

Logical plan independent of storage engine. Preserve bag multiplicity, explicit ordering and snapshot; SQL-like three-valued logic candidate reviewed.

#### 13.3.1. Define logical operators and schemas

Scan/filter/project/join/aggregate/sort/limit/modify; typed output columns and provenance.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.2. Implement expression lowering

Bound IDs and constants, no evaluation of volatile/unsafe expression during rewrite.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.3. Implement join semantics

Inner/left first, duplicate multiplicity, null/missing comparison, outer null extension policy; more joins gated.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.4. Implement grouping and aggregate semantics

COUNT variants, SUM exact width growth, MIN/MAX comparator, AVG rounding/empty behavior.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.5. Implement ORDER BY/LIMIT/OFFSET semantics

Total order only if specified, ties and null/missing ordering, checked offset/limit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.6. Implement subquery/correlation boundaries

Explicit supported forms, scope and cardinality, bounded execution; no unsupported silently accepted.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 13.3.7. Test logical plan against reference evaluator

Small independent data, bags vs order, null/missing, duplicates, nested and arbitrary precision.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 14. Optimizer, statistics and physical planning

Module-level contracts and independently verifiable engineering obligations.

### 14.1. Optimizer rewrite correctness

Rule-based optimizer first; cost-based choices later. Every rule has preconditions and equivalence test. No pushdown that changes NULL/MISSING, errors or volatile evaluation.

#### 14.1.1. Implement predicate pushdown

Only safe deterministic predicates, join/outer semantics preserved and storage capability confirmed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.2. Implement projection pruning

Retain required keys/visibility/constraint columns, nested projections and output schema.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.3. Implement constant folding

Exact typed operations and error policy, no unsafe evaluation or overflow.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.4. Implement index selection and residual predicates

Comparator/coverage/capability match, recheck when required, same snapshot.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.5. Implement partition/zone-map pruning

Conservative metadata, never false negatives; stale or unknown stats fallback to scan.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.6. Implement join ordering and safe rewrites

Inner join reorder candidate, outer restrictions, multiplicity and volatility.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.1.7. Test each rewrite equivalence

Force original and transformed plans, independent expected results and edge cases.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 14.2. Statistics, cost model and plan cache

Costs are estimates, not actual timings. Optimizer never changes correctness; fallback sequential scan when unknown.

#### 14.2.1. Implement table/column statistics

Row count, null/missing, distinct estimates, min/max and distribution with revision and snapshot scope.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.2. Implement sampling and histogram policy

Bounded samples, skew/correlation limitations, exact type/comparator for boundaries.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.3. Implement cardinality estimates

Selectivity, join and group sizes, unknown defaults and saturation-safe arithmetic.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.4. Implement cost model

IO pages, CPU, memory, spill, random/sequential and engine capability; calibrate measured workloads.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.5. Implement plan enumeration and budget

Bounded alternatives/join order, deterministic tie break, fallback plan.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.6. Implement plan cache keys and invalidation

Bound schema/catalog/comparator/engine/stat revision, parameter sensitivity and memory cap.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.7. Implement EXPLAIN and EXPLAIN ANALYZE boundary

Estimate vs actual rows/time/IO, ANALYZE executes only explicit policy; mutation side effects documented.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 14.2.8. Test planner robustness

Stale stats, skew, missing index, disabled engine, alternative plan equivalence and bounded planning.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 15. Query execution and typed kernels

Module-level contracts and independently verifiable engineering obligations.

### 15.1. Execution framework and bounded batches

Candidate pull-based iterator producing record batches, with vectorized column paths. Each operator supports open/next/close, cancellation and memory accounting; no full materialization by default.

#### 15.1.1. Define operator interface and lifecycle

Typed schema, batch ownership, snapshot context, status/end and cancellation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.2. Implement bounded record batch and selection vector

Packed core value buffers, presence/validity, stable row identity, no per-cell heap by default.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.3. Implement sequential and index scans

Same visibility and typed output; index recheck and bounded page pins.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.4. Implement filter and projection

Exact three-state predicates and nested paths, vector/scalar equivalence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.5. Implement limit/offset and streaming output

Backpressure, bounded queue, early close releases pins, no unnecessary full scan.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.6. Implement execution memory reservation

Per-query/operator budget, spill eligibility, cancel and deterministic failure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.7. Implement operator metrics

Rows in/out, batches, IO, memory and timing, estimates distinct.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.1.8. Test execution lifecycle

Empty batches, cancel/early close, memory exhaustion, retained views and exact result oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 15.2. Join, aggregation and sorting operators

Use correct simple algorithms first, then optimized alternatives with spill and independent equivalence.

#### 15.2.1. Implement nested-loop join reference operator

Bounded iterators, duplicate multiplicity, inner/left semantics and NULL/MISSING.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.2. Implement hash join

Exact typed keys, collision checks, build budget and partitioned spill; skew fallback.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.3. Implement merge join

Verified compatible order, duplicate groups, bounded buffering and fallback.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.4. Implement hash aggregation

Exact group keys and arbitrary-width accumulators, overflow-safe counts, spill partitions.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.5. Implement sort aggregation

Ordered grouping, merge across batches, same results as hash.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.6. Implement external sort

Bounded runs, stable comparator version, k-way merge, temp cleanup and disk budget.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.7. Implement top-K optimization

Only valid comparator/limit, tie policy and exact equivalence to full sort.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.2.8. Test operator differential results

Forced physical alternatives, skew, duplicate keys, empty input, huge SUM and constrained spill.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 15.3. Expression execution and DDM-specific functions

Native fast path and arbitrary-precision fallback must be identical for exact arithmetic. No implicit runtime code execution.

#### 15.3.1. Implement exact numeric kernels

Checked small arithmetic then big integer fallback; division, sign and overflow policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.2. Implement comparison and boolean kernels

Type-aware order, null/missing and vector mask semantics.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.3. Implement string/bytes/nested kernels

Bounded contains/path/list/map operations, UTF8 and exact bytes; no unbounded regex by default.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.4. Implement decimal/temporal kernels

Explicit precision/rounding, checked epoch and duration; unsupported conversion returns error.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.5. Implement optional COLOR/UUID/GRADIENT built-ins

Gated on approved types, explicit conversion/sample/generation; never mutate original values.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.6. Implement function execution boundary

Allowlisted pure built-ins, runtime capability explicitly supplied for external functions, resource/cancel policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 15.3.7. Test scalar/vector and native/big fallback

Exact values, raw bits when required, error parity and hostile input budget.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 16. Physical storage engines and hybrid storage

Module-level contracts and independently verifiable engineering obligations.

### 16.1. Row engine — baseline OLTP

RowPageDDM grammar gate; initial engine for clean reopen and durable mutation. Other engines must implement same interface without forcing row-specific assumptions.

#### 16.1.1. Define row engine capability contract

Point/range/scan/insert/update/delete and indexes, supported profile/layout versions.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.1.2. Implement engine open/create and root management

Catalog binding, validated page roots, generation and transactional publication.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.1.3. Implement point lookup and full scan

Stable RecordID, snapshot visibility, bounded page IO and exact core value.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.1.4. Implement insert/update/delete integration

Record manager, allocator, constraints and index deltas staged atomically.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.1.5. Implement batch and range operations

Bounded execution, stable order only declared, conflict and cancellation policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.1.6. Verify row milestone end-to-end

Create, grow/move, delete/reuse, reopen, scan/index, tiny buffer and crash matrix before claims.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.2. Columnar engine — OLAP

ColumnarDDM future grammar. Apache Arrow's separate validity/offset/value buffers are a design reference, not a DDM wire assignment. Preserve missing independently of null.

#### 16.2.1. Define row-group and column directory grammar

Schema/layout revision, count, column identity, offsets/extent, codec/encoding and stats; spec approval.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.2. Implement fixed/variable column buffers

Exact typed values, offset checks, presence/validity and arbitrary widths, no per-row object.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.3. Implement dictionary/adaptive encodings

Approved core codecs, exact typed dictionary, index bounds and lossless decode.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.4. Implement projection and predicate pushdown

Read selected columns, selection vectors and conservative zone maps; scan oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.5. Implement delta updates and delete visibility

Snapshot-visible base+delta merge, stable row IDs and tombstones; no stale statistics correctness issue.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.6. Implement row-group compaction

Merge exact values/deltas into new immutable root, atomic cutover and old snapshot retention.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.7. Implement vectorized aggregates and batch bridge

Same semantics as row engine, checked precision and bounded memory.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.2.8. Verify columnar equivalence and performance

Mixed widths, null/missing, nested, updates, compaction/crash, projection IO and measured latency.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.3. Key-value engine

KeyValueDDM future grammar; exact typed lookup and bounded value storage.

#### 16.3.1. Define key/value record and namespace grammar

Typed keys, version/tombstone, exact payload extent and comparator/hash policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.3.2. Implement put/get/delete and conditional update

Atomic compare-and-set if supported, version conflict and read-your-writes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.3.3. Implement hash or ordered index access

Full equality on collision, stable target and range only if capability.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.3.4. Implement TTL/expiration candidate policy

Explicit logical time/snapshot semantics, tombstone and reclamation; no implicit deletion on read.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.3.5. Implement large value and streaming path

Overflow/Blob reference, bounded read/write and atomic replacement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.3.6. Verify KV model and recovery

Independent map oracle, collision, duplicate/TTL, crash and old snapshot.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.4. LSM engine — write-heavy workloads

SortedRunDDM and JournalDDM future grammar. Memtable and immutable runs, manifest and compaction; tombstones retained until all older overlapping data/snapshots safe.

#### 16.4.1. Define memtable and WAL relationship

Comparator/version, sequence visibility, bounded memory, flush only committed data.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.2. Define immutable sorted run grammar

Block/restart/index/filter/footer, exact key/value/sequence and checksum bounds.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.3. Implement memtable lookup and range merge

Newest visible version, tombstone handling, merge across runs and snapshots.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.4. Implement flush and manifest publication

Durable run before root publish, WAL retention until recovery-safe, orphan cleanup.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.5. Implement Bloom filter as accelerator

No false negatives for actual keys, false positives only increase IO; version/hash and corruption fallback.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.6. Implement leveled/tiered compaction candidate

Select overlapping runs, preserve sequence and tombstones until safe, atomic replacement.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.7. Implement bounded compaction scheduling

IO/memory/disk budgets, cancellation, backpressure and fairness.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.4.8. Verify LSM correctness and amplification

Reference map, overlapping runs, snapshots/tombstones/crash, measured read/write/space amplification denominators.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.5. Graph engine

GraphDDM and IndexDDM future grammar; graph identity separate from physical location, cycle-safe traversal.

#### 16.5.1. Define vertex/edge identity and property grammar

Stable IDs, directedness, adjacency and typed property schema; validate endpoints.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.5.2. Implement vertex and edge CRUD

Atomic adjacency/index updates, explicit dangling/deletion policy and referential constraints.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.5.3. Implement bounded adjacency lookup

In/out neighbors, exact ordering/multiplicity and snapshot consistency.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.5.4. Implement traversal operators

BFS/DFS, visited set and depth/work budget, cycle/shared-target handling.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.5.5. Implement path query integration

Explicit supported pattern syntax, binding and result multiplicity; no arbitrary runtime code.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.5.6. Verify graph oracle and recovery

Independent graph model, cycles, parallel edges, dangling, delete/rollback and crash.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.6. Time-series engine

TimeSeriesDDM + ColumnarDDM future grammar; exact timestamp and value precision, declared late-arrival/duplicate policy.

#### 16.6.1. Define sample/series/partition grammar

Stable series identity, time base/unit, sample schema, bounds and version.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.2. Implement append and out-of-order ingestion

Explicit duplicate and late policy, checked timestamp arithmetic, no silent loss.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.3. Implement range and window scan

Exact inclusive/exclusive time bounds, partition pruning and stable ordering policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.4. Implement delta/restart and compression

Approved lossless timestamp/value encoding, checked base/delta and restart offsets.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.5. Implement retention and compaction

Snapshot-aware expiration, transactional partition/root publication and explicit policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.6. Implement time aggregates and downsampling

Derived results only, exact raw source retained unless explicit retention; rounding policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.6.7. Verify time-series reference oracle

Sorted sample model, late/duplicate, boundary and negative timestamp, retention/crash and range IO.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.7. Event, sparse and tensor engines

Additional profile implementations staged independently; no claim of complete DB support from binary reader capability.

#### 16.7.1. Define EventDDM database operations

Event IDs/order, append/replay, checkpoint and duplicate/late policy; spec approval.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.2. Implement bounded event range and replay

Explicit order and consumer cursor, no implicit external side effect.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.3. Define SparseDDM shape/default and coordinate policy

Implicit default vs missing/null, unique coordinates, checked shape product.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.4. Implement sparse point/range and dense-equivalence oracle

Exact values, coordinate bounds and bounded materialization.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.5. Define TensorDDM shape/stride/tile admission

Logical type, dense/sparse, checked offsets and no native layout assumption.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.6. Implement tensor slicing/projection candidate

Bounded view, exact values, explicit unsupported operations.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.7.7. Verify each engine separately

Event replay, sparse default, tensor shape/stride, snapshot/transaction capability and independent fixtures.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 16.8. Hybrid engine coordinator and migration

Multiple tables may use distinct engines. Initial release need not support cross-engine writes; capabilities fail closed before any mutation.

#### 16.8.1. Implement common engine registry and factory

Versioned engine descriptor, capability discovery and unsupported error.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.8.2. Implement snapshot-bound multi-engine reads

Coherent snapshot only if contract supported; otherwise explicit rejection.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.8.3. Implement hybrid plan selection

Engine-specific scan/projection capabilities, common typed batches and exact result semantics.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.8.4. Implement engine migration staging

Snapshot scan/export, target import, independent exact equivalence, atomic catalog switch.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.8.5. Implement hybrid write gate and eventual coordinator

Preflight pair capability; durable decision and recovery required before enabling.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 16.8.6. Verify cross-engine workload matrix

Same logical dataset, scan/joins, unsupported transaction rejection, migration interruption and restore.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 17. Maintenance, backup and restore

Module-level contracts and independently verifiable engineering obligations.

### 17.1. Maintenance scheduling and safety

Maintenance may run only with explicit capabilities and bounded resource budgets. It must not invalidate active snapshots or make old data unrecoverable.

#### 17.1.1. Define maintenance job state and cancellation

Queued/running/checkpointed/completed/failed, resumable or safely restartable, durable job identity if needed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.2. Implement CHECKPOINT command

Expose policy, progress and outcome; invoke verified checkpoint not implicit stronger durability.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.3. Implement VACUUM command

Safe horizon, bounded batches and reclaim accounting; old readers protected.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.4. Implement COMPACT command

Engine-specific rewrite to new validated root, atomic publication and rollback.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.5. Implement REINDEX and ANALYZE commands

Snapshot-safe index replacement, statistics revision and failure preservation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.6. Implement VERIFY command

Read-only structural/logical checks, no destructive auto-repair; report exact locations and issues.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.1.7. Test maintenance under concurrent reads and faults

Cancellation, crash at cutover, disk full, long reader and repeated recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 17.2. Backup, restore and incremental snapshots

Consistent backup pins snapshot/root and required WAL horizon. ImmutableDDM/DeltaDDM may be used once applicable approved contracts support exact snapshot bytes.

#### 17.2.1. Define backup manifest and identity

DB version, snapshot/commit sequence, root/segment hashes, required log and dependencies, format capabilities.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.2. Implement full consistent backup

Pin snapshot, stream bounded files/chunks, validate hashes and publish manifest last.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.3. Implement incremental backup candidate

Approved immutable blocks/deltas, base identity, exact reconstruction, retention chain and missing-base error.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.4. Implement restore into fresh destination

Validate manifest, version, all segments/digests and log, no overwrite existing DB by default.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.5. Implement recovery and index consistency after restore

Replay required committed log, catalog/table/index verification and exact logical oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.6. Implement backup cancellation and retention

Partial backup not published, pins released, retain required bases and log until safe.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 17.2.7. Test backup/restore interruption

Missing segment, wrong digest/base, crash, disk full, active writer and restore into empty directory.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 18. Security, integrity and trust

Module-level contracts and independently verifiable engineering obligations.

### 18.1. Security, permissions and trust boundary

Local embedded DB baseline does not imply multi-tenant network security. Define permissions for API/session where supported; never execute functions on file open.

#### 18.1.1. Define threat model and trust boundary

Untrusted files/query inputs, local process, trusted keys, OS assumptions and unsupported threat cases.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.2. Implement bounded parser/record/page validation

Counts, arithmetic, UTF8, cycles, lengths and nesting before allocation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.3. Implement permission model candidate

Database/table/schema operations and least privilege, deny by default where enabled; no security claim for raw file access.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.4. Implement parameterized query and safe identifiers

Separate data from syntax, reject injection via bound parameters, path traversal and unsafe file names.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.5. Implement explicit runtime capabilities

No auto execute/network/FS; function metadata inert, opt-in runtime adapter and resource limit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.6. Implement secure diagnostics and logging

Avoid secret/key/value logging by default, redact sensitive parameters, bounded log and structured errors.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.1.7. Verify adversarial cases

Malformed files, query exhaustion, unauthorized ops, corrupt refs, denial-of-service budget and no side effects.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 18.2. Encryption, integrity and key management

Reuse approved DDM transforms; page checksum is corruption detection, not authentication. DB-wide encryption grammar and key lifecycle pending review.

#### 18.2.1. Define encryption scope and threat assumptions

Data/index/catalog/WAL/temp/backup coverage; do not claim at-rest confidentiality if any plaintext component remains.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.2.2. Define key identity and provider boundary

Explicit key lookup, no embedded secrets, key unavailable vs integrity failure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.2.3. Define nonce/AAD binding and replay policy

Unique nonce per key, stable DB/page/segment/generation context, relocation/reuse rules reviewed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.2.4. Implement auth-before-use and bounded decode

No plaintext exposed or parsed before verification, no unauthenticated temp spill.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.2.5. Design key rotation and re-encryption lifecycle

Transactional replacement, old snapshot keys retained, backup compatibility and crash recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 18.2.6. Test crypto/provider matrix

Wrong key/tag/context, provider disabled, nonce uniqueness policy, corruption and no plaintext exposure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 19. Public API, CLI and observability

Module-level contracts and independently verifiable engineering obligations.

### 19.1. Public embedded API, sessions and handles

Proposed API names are not ABI promises. C++ baseline reuses public core; future C API and language bindings separate. Connection/session/transaction/cursor lifetimes explicit.

#### 19.1.1. Define database open/create/options/result API

Typed config and capabilities, read-only, error propagation and no implicit create.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.2. Define session and transaction ownership

Thread-safety contract, explicit begin/commit/abort, unknown outcome status and close.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.3. Define typed statement and parameter API

Prepare/bind/execute, arbitrary-width values, normal DDM value access, no special color storage selection.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.4. Define streaming cursor and batch result API

Output schema, snapshot lifetime, cancellation, ownership and backpressure.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.5. Define metadata and maintenance API

Catalog introspection, capabilities, stats and explicit maintenance, permission checks.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.6. Define optional C ABI/bindings boundary

Stable handles/status/ownership, versioned interface, no exceptions across ABI.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.1.7. Test public API lifecycle

Invalid handles, close during cursor, concurrency, error/cancel, exact values and package install.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 19.2. CLI and observability

CLI is tooling, not wire grammar. Machine-readable output and human-readable presentation kept separate.

#### 19.2.1. Implement CLI database lifecycle

create/open/info/list schemas, explicit file path and read-only policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.2. Implement query shell and script execution

Parameterized statements, transaction control, error exit, no implicit multi-statement partial commit.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.3. Implement maintenance CLI

checkpoint/vacuum/compact/reindex/analyze/verify/backup/restore/recover with explicit destructive flags.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.4. Implement structured output and diagnostics

JSON or stable protocol preserving logical types and raw identity where necessary, no lossy numeric conversion.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.5. Implement metrics and tracing

IO, buffer, WAL, txn, query and compaction counters, bounded and redacted logs.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.6. Implement configuration documentation

Defaults, limits, durability modes, supported capabilities, reproducible examples and caveats.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 19.2.7. Test CLI and package smoke

Exit codes, malformed input, no overwrite, output schema and installed binary on supported platforms.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 20. Memory, IO and performance

Module-level contracts and independently verifiable engineering obligations.

### 20.1. Memory governance and performance

Database must handle data larger than RAM. Unified budget manager tracks persistent caches, query workspace, WAL/private writes, codec scratch and temporary storage; never silently drop data.

#### 20.1.1. Define global and per-query budget model

Retained/reserved/pinned/scratch/peak bytes, checked quotas and fair reservations.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.2. Implement spill manager

Secure temporary files, ownership, disk quota, cleanup after crash and encryption policy.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.3. Implement exact packed data batches

Core packed views, variable-width metadata, shared descriptors and no redundant copies; preserve raw types.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.4. Implement IO and concurrency scheduling

Bounded thread/queue counts, backpressure, cancellation and no uncontrolled task creation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.5. Implement workload-aware cache partition

Page/index/catalog/column/plan budgets, avoid double caching and report mapped residency separately.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.6. Implement memory pressure recovery

Evict/spill or explicit resource error, never unsafe uncommitted home write or lossy conversion.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.1.7. Verify bounded memory with oversized datasets

Dataset 10x budget, peak RSS/accounting, random/scan/join/sort and concurrent queries.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 20.2. Performance benchmark protocol

No theoretical estimate is a benchmark. Baseline correctness oracle runs before measurement; compare configurations with same guarantees.

#### 20.2.1. Define benchmark dataset and seeds

Uniform/skewed, variable width, mixed values, row/column, indexes, read/write ratios and snapshot counts.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.2. Measure OLTP workload

Point/range, insert/update/delete, sync commit p50/p95/p99 and throughput; durability settings disclosed.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.3. Measure OLAP workload

Projection, filter, aggregate, join, spill and vectorization; IO bytes and result equality.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.4. Measure memory and IO amplification

Retained/peak/scratch/RSS, read/write/space amplification with denominators, cache hit and WAL bytes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.5. Measure recovery and maintenance cost

Log length, checkpoint, recovery duration, compaction/vacuum/backup and retained snapshots.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.6. Compare baseline alternatives fairly

Scan vs index, row vs column, raw vs packed, CLOCK/LRU, same platform/durability and dataset.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 20.2.7. Publish reproducible reports

Build commit, hardware/OS/filesystem, compiler/providers, seeds, repetitions and raw results; no unsupported performance claim.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 21. Independent testing, fault and concurrency evidence

Module-level contracts and independently verifiable engineering obligations.

### 21.1. Independent test architecture

Conformance owns independent portable fixtures and results. DB local tests use model oracles and fault injection, not only self-roundtrip.

#### 21.1.1. Build unit and integration test harness

CTest or reviewed runner, isolated temp paths, deterministic seeds and exact expected state.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.2. Build independent logical database model

Simple in-memory reference map/relational evaluator with exact typed semantics independent of production indexes.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.3. Build byte worksheet fixtures

Approved page/catalog/index/WAL grammar, exact hashes, positive/malformed and old/new compatibility.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.4. Build randomized differential workload

Insert/update/delete/DDL/queries, compare model and scan/index across reopen.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.5. Build property tests

Comparator totality, exact raw roundtrip, allocator reachability, transaction atomicity and visibility.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.6. Build fuzz targets

Page/WAL/catalog/index/query parser and nested values, resource limits and minimized regression seeds.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.1.7. Verify public package/API and cross-platform matrix

Installed package, sanitizers, architecture/compiler/provider and documented unsupported configurations.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 21.2. Crash and fault injection harness

Externally recorded operation/ack log, deterministic fault points and independent committed-state oracle. Process kill differs from simulated power loss and real hardware durability.

#### 21.2.1. Define fault taxonomy and event trace

Before/after write, partial write, sync, rename, directory sync, publication, truncation and IO errors.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.2. Implement subprocess crash controller

External supervisor, deterministic event barrier, kill/restart and timeout, capture persisted files and acknowledgments.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.3. Implement filesystem fault simulator

Model partial/dropped/reordered writes and durable prefix explicitly, no claim of physical power-loss equivalence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.4. Implement exhaustive bounded boundary matrix

Commit, row/index/catalog/allocation, checkpoint, recovery, compaction, migration and backup.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.5. Implement recovered state oracle

Durable acknowledged commits survive under policy, incomplete no partial effect, unknown outcome resolved via token.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.6. Implement repeated recovery verification

Reopen twice, compare logical rows/catalog/index/free-space, no additional unintended mutation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.2.7. Publish failure artifacts and reproducibility

Initial image hash, seed, ordered ops, ack log, injection point, OS/filesystem, expected and actual state.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 21.3. Concurrency and isolation testing

Deterministic schedule tests plus stress; claim only allowed outcomes under selected isolation. Stress success cannot establish serializability alone.

#### 21.3.1. Build schedule DSL and barrier harness

Multiple sessions, explicit begin/read/write/commit/abort and snapshot IDs.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.3.2. Encode isolation anomaly oracle

Dirty/nonrepeatable/phantom/lost update/write skew and deadlock outcomes by declared level.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.3.3. Test snapshot and index consistency

Old/new key, row relocation, catalog change and vacuum under pinned reader.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.3.4. Test lock/latch/resource races

Deadlock, cancellation, timeout, pin exhaustion and lock order; sanitizer when supported.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.3.5. Test cross-engine and DDL concurrency

Unsupported preflight, migration/online index cutover and atomic recovery.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 21.3.6. Publish deterministic and stress evidence separately

Schedule, commit order, expected outcomes, observed history and failures.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 22. Release and optional extensions

Module-level contracts and independently verifiable engineering obligations.

### 22.1. Release, migration and interoperability evidence

All implementation tasks remain open at documentation-only baseline; no engine binary or test report fabricated.

#### 22.1.1. Define release gate manifest

Exact spec/core/DB/conformance pins, capabilities, approved format versions, build/providers and required test reports.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.2. Require G1 clean reopen report

Independent stable identity, page/slot generations, scan/index and bounded buffer evidence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.3. Require G2 crash durability report

External acknowledgment log, fault matrix, sync assumptions and recovery oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.4. Require G3 isolation report

Explicit level, allowed schedules, MVCC and reclamation evidence.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.5. Require G4 query and G5 engine reports

Exact reference queries and forced plans, each extra engine capability and maintenance/restore separately.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.6. Define migration/compatibility matrix

Old/new DB, unsupported required features, rollback and exact logical preservation.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.1.7. Publish package and reproducible build only on authorization

No automatic tag/release, signed artifacts if approved, changelog and known gaps.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

### 22.2. Long-term optional capabilities

Not baseline promises. Each extension requires explicit capability, wire/semantic decision and independent tests; no scope expansion by placeholder.

#### 22.2.1. Review embedded versus client/server deployment

Protocol/auth/network isolation, session ownership and resource quotas; baseline embedded only.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.2.2. Review replication and change capture

Durable log position, exactly/at-least-once policy, retention and snapshot transfer; no implicit network.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.2.3. Review distributed transaction/sharding scope

Coordinator failure, consensus/partition semantics and recovery; separate future design.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.2.4. Review extension/plugin ABI

Versioned engine/function interface, sandbox/capabilities and no untrusted auto loading.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.2.5. Review materialized views and advanced query functions

Transactional refresh, visibility and dependency invalidation, exact result oracle.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 22.2.6. Review advanced access/index extensions

Full-text/spatial/approximate/vector only with explicit semantics, no silent exactness loss.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 23. Open decision register

All decisions OPEN; no candidate wire allocation is approved by this inventory.

### 23.1. Persistent database decision register

All DBD identifiers are OPEN at baseline. Candidate choices are not approved persistent bytes or shipping guarantees. Close with reviewed alternatives, rule, compatibility, independent evidence and owner approval.

#### 23.1.1. Resolve DBD-001 — Language/build and public core dependency

Relevant architecture §1.2. C++20/CMake candidate; stable package boundary and version matrix. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.2. Resolve DBD-002 — Database file organization and magic/version

Relevant architecture §3.1. Directory-first candidate; single-file future; no frozen bytes. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.3. Resolve DBD-003 — Manifest and atomic root publication

Relevant architecture §3.2. Choose redundant root slots or append-only root record and validated generation. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.4. Resolve DBD-004 — Filesystem and multiprocess policy

Relevant architecture §3.3. Local FS, one process candidate; lock/sync assumptions explicit. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.5. Resolve DBD-005 — Page size/header/kind and checksum grammar

Relevant architecture §4.1. RowPageDDM WD-015; exact layout and torn page strategy. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.6. Resolve DBD-006 — Allocator and reuse generation

Relevant architecture §4.2. Transactional free map, delayed reuse, no wrap. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.7. Resolve DBD-007 — Slot and relocation grammar

Relevant architecture §4.3,7.1. Stable RecordID vs physical slot; WD-007/015. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.8. Resolve DBD-008 — Overflow and LOB identity

Relevant architecture §4.4. Approved Blob/overflow references and safe bounds; WD-009/029. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.9. Resolve DBD-009 — Buffer replacement and private spill

Relevant architecture §5.1,5.2. CLOCK/LRU candidate; no-steal baseline and budgets. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.10. Resolve DBD-010 — Catalog root and schema identities

Relevant architecture §6.1,6.2. Schema/layout revisions, stable field IDs and transactional catalog. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.11. Resolve DBD-011 — Record identity and version descriptor

Relevant architecture §7.1. Stable row ID, generation and visibility metadata. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.12. Resolve DBD-012 — Recovery/buffer algorithm

Relevant architecture §9.1. No-steal/no-force redo candidate vs COW/ARIES; select before durable claim. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.13. Resolve DBD-013 — WAL framing and LSN

Relevant architecture §9.1. JournalDDM WD-020; record grammar/checksum/commit and durable prefix. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.14. Resolve DBD-014 — Durability modes and ACK semantics

Relevant architecture §8.2,9.4. Sync default candidate; unknown outcome and OS/filesystem assumptions. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.15. Resolve DBD-015 — Torn page repair and recovery policy

Relevant architecture §9.2. Verified full-page redo/double-write/COW; interior corruption fail closed. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.16. Resolve DBD-016 — Checkpoint and reclamation

Relevant architecture §9.3. Recovery/snapshot/backup horizons, durable anchor and rotation. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.17. Resolve DBD-017 — Initial concurrency model

Relevant architecture §8.1,10.2. Single writer, multiple readers candidate; no unsupported multiwriter claims. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.18. Resolve DBD-018 — MVCC version and snapshot semantics

Relevant architecture §10.1. CSN interval, own writes, catalog binding and index visibility. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.19. Resolve DBD-019 — Isolation levels and conflicts

Relevant architecture §10.2. RC/SI/serializable separate; anomaly oracle and lock/SSI choice. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.20. Resolve DBD-020 — Vacuum and snapshot retention

Relevant architecture §10.3,17.1. Safe horizon and transactional reuse. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.21. Resolve DBD-021 — Index comparator and key identity

Relevant architecture §11.1. Arbitrary width, NULL/MISSING, collation, NaN, canonical version. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.22. Resolve DBD-022 — B+ tree and hash physical grammar

Relevant architecture §11.2,11.3. IndexDDM WD-018; exact page/bucket layout and recovery. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.23. Resolve DBD-023 — Index build and schema cutover

Relevant architecture §11.4,12.2. Online snapshot/catch-up/publish, old roots and crash. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.24. Resolve DBD-024 — Constraint NULL and deferred policy

Relevant architecture §12.1. PRIMARY/UNIQUE/FK/CHECK/default, exact semantics. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.25. Resolve DBD-025 — DDL and migration policy

Relevant architecture §12.2. Metadata/rewrite/reindex, old schema snapshots and rollback. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.26. Resolve DBD-026 — Query language and expression semantics

Relevant architecture §2.2,13.1–13.3. SQL-like candidate; missing/default/UNKNOWN, numeric coercion and AST. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.27. Resolve DBD-027 — Planner/statistics and execution model

Relevant architecture §14.1,14.2,15.1. Rule-first, cost and batch candidate; independent equivalence. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.28. Resolve DBD-028 — COLOR/UUID/GRADIENT activation and index policy

Relevant architecture §2.3. Spec WD-031–043; exact types only after approved rule; no auto conversion. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.29. Resolve DBD-029 — RowPage engine grammar

Relevant architecture §16.1. WD-015, first clean-reopen gate. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.30. Resolve DBD-030 — Columnar engine grammar

Relevant architecture §16.2. WD-016; row groups, validity, deltas, compaction. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.31. Resolve DBD-031 — KV and SortedRun engine grammar

Relevant architecture §16.3,16.4. WD-017/019; key identity, tombstones and manifest. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.32. Resolve DBD-032 — Graph and time-series engine grammar

Relevant architecture §16.5,16.6. WD-022/024; identity, time order, late/duplicate. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.33. Resolve DBD-033 — Event/Sparse/Tensor engine scope

Relevant architecture §16.7. WD-021/023/025; independent profile and capability. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.34. Resolve DBD-034 — Hybrid transaction coordinator

Relevant architecture §8.3,16.8. Reject unsupported pair before mutation; durable coordinator if enabled. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.35. Resolve DBD-035 — Backup/restore and retention

Relevant architecture §17.2. Immutable/Delta WD-028; exact manifest and WAL pin. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.36. Resolve DBD-036 — Security/permission and runtime boundary

Relevant architecture §18.1. Embedded threat scope, explicit runtime capability, no auto IO/execute. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.37. Resolve DBD-037 — Encryption and key rotation

Relevant architecture §18.2. WD-014/029; coverage including WAL/temp/backup, nonce/AAD. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.38. Resolve DBD-038 — Public API and ABI contract

Relevant architecture §19.1. Typed sessions, handles and cursor lifetime; optional C/bindings. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.39. Resolve DBD-039 — Memory and spill budget policy

Relevant architecture §20.1. Unified accounting, secure spill, no loss or unsafe flush. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.40. Resolve DBD-040 — Benchmark methodology

Relevant architecture §20.2. Reproducible measurements and matched guarantees. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.41. Resolve DBD-041 — Independent fault model and evidence

Relevant architecture §21.1,21.2. Process kill vs power-loss simulation; external ACK oracle. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.42. Resolve DBD-042 — Concurrency and anomaly gate

Relevant architecture §21.3. Deterministic schedules and observed allowed outcomes. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.43. Resolve DBD-043 — Release capability and migration matrix

Relevant architecture §22.1. No release until approved evidence and owner authorization. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

#### 23.1.44. Resolve DBD-044 — Future server/replication/distributed scope

Relevant architecture §22.2. Explicit separate design, not baseline. Record selected option and alternatives, exact contract, dependencies and independent tests.

**Acceptance:** Provide the exact applicable DBD/spec decision, implementation or reviewed contract, independent expected outcome and observed evidence. Exercise stated positive, boundary, failure and compatibility cases where applicable; no completion by placeholder.

## 24. Historical requirements traceability

Traceability only; preserve the historical source.

### 24.1. Historical design traceability 18–31

Checked means historical source mapping recorded, not engine implementation, approved wire grammar or executed evidence.

#### 24.1.1. Map DESIGN §18 — RowPageDDM

[DESIGN.md L56–L150](DESIGN.md#L56-L150); modern architecture §4.3,16.1. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.2. Map DESIGN §19 — ColumnarDDM

[DESIGN.md L151–L389](DESIGN.md#L151-L389); modern architecture §16.2. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.3. Map DESIGN §20 — KeyValueDDM

[DESIGN.md L390–L439](DESIGN.md#L390-L439); modern architecture §16.3. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.4. Map DESIGN §21 — IndexDDM

[DESIGN.md L440–L517](DESIGN.md#L440-L517); modern architecture §11. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.5. Map DESIGN §22 — SortedRunDDM

[DESIGN.md L518–L573](DESIGN.md#L518-L573); modern architecture §16.4. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.6. Map DESIGN §23 — JournalDDM

[DESIGN.md L574–L624](DESIGN.md#L574-L624); modern architecture §9. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.7. Map DESIGN §24 — EventDDM

[DESIGN.md L625–L669](DESIGN.md#L625-L669); modern architecture §16.7. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.8. Map DESIGN §25 — GraphDDM

[DESIGN.md L670–L736](DESIGN.md#L670-L736); modern architecture §16.5. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.1.9. Map DESIGN §31 — SparseDDM

[DESIGN.md L737–L788](DESIGN.md#L737-L788); modern architecture §16.7. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

### 24.2. Historical design traceability 32–49

Checked means historical source mapping recorded, not engine implementation, approved wire grammar or executed evidence.

#### 24.2.1. Map DESIGN §32 — TimeSeriesDDM

[DESIGN.md L789–L855](DESIGN.md#L789-L855); modern architecture §16.6. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.2. Map DESIGN §33 — TensorDDM

[DESIGN.md L856–L924](DESIGN.md#L856-L924); modern architecture §16.7. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.3. Map DESIGN §43 — DDM Database Engine — Overall vision

[DESIGN.md L925–L979](DESIGN.md#L925-L979); modern architecture §1. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.4. Map DESIGN §44 — Database Catalog

[DESIGN.md L980–L1024](DESIGN.md#L980-L1024); modern architecture §6. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.5. Map DESIGN §45 — DDM DB storage engines

[DESIGN.md L1025–L1139](DESIGN.md#L1025-L1139); modern architecture §16. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.6. Map DESIGN §46 — Page Manager

[DESIGN.md L1140–L1180](DESIGN.md#L1140-L1180); modern architecture §4. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.7. Map DESIGN §47 — Record Manager

[DESIGN.md L1181–L1218](DESIGN.md#L1181-L1218); modern architecture §7. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.8. Map DESIGN §48 — Buffer Pool and Cache

[DESIGN.md L1219–L1256](DESIGN.md#L1219-L1256); modern architecture §5. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.2.9. Map DESIGN §49 — Transaction System

[DESIGN.md L1257–L1300](DESIGN.md#L1257-L1300); modern architecture §8. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

### 24.3. Historical design traceability 50–58

Checked means historical source mapping recorded, not engine implementation, approved wire grammar or executed evidence.

#### 24.3.1. Map DESIGN §50 — WAL and Recovery

[DESIGN.md L1301–L1348](DESIGN.md#L1301-L1348); modern architecture §9. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.2. Map DESIGN §51 — MVCC and Concurrency

[DESIGN.md L1349–L1393](DESIGN.md#L1349-L1393); modern architecture §10. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.3. Map DESIGN §52 — DDM DB Index Engine

[DESIGN.md L1394–L1436](DESIGN.md#L1394-L1436); modern architecture §11. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.4. Map DESIGN §53 — DDM Query Language

[DESIGN.md L1437–L1529](DESIGN.md#L1437-L1529); modern architecture §13. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.5. Map DESIGN §54 — Query Parser, Binder, and Planner

[DESIGN.md L1530–L1594](DESIGN.md#L1530-L1594); modern architecture §13,14. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.6. Map DESIGN §55 — Query Executor

[DESIGN.md L1595–L1631](DESIGN.md#L1595-L1631); modern architecture §15. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.7. Map DESIGN §56 — Database constraints and schema evolution

[DESIGN.md L1632–L1668](DESIGN.md#L1632-L1668); modern architecture §12. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.8. Map DESIGN §57 — Database file organization

[DESIGN.md L1669–L1708](DESIGN.md#L1669-L1708); modern architecture §3. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

#### 24.3.9. Map DESIGN §58 — Database maintenance

[DESIGN.md L1709–L1753](DESIGN.md#L1709-L1753); modern architecture §17. Review historical examples against current spec before approval.

**Acceptance:** Baseline documentation or traceability exists; not an implementation or test result.

## Historical material

DESIGN.md remains unchanged. Its worked examples are historical proposals; exact durable grammar and choices require review. The original roadmap is retained under docs/ROADMAP-LEGACY.md.
