# ddm-db

DDM DB is the planned disk-backed database engine for DDM. This repository owns persistent pages, records, the database catalog, transactions, recovery, indexes, the query language, and query execution. A table can select a physical storage profile while keeping the logical types defined by DDM Core. For example, increasing the storage width of a UINT field preserves its logical type and its index ordering.

The first delivery is documentation. This repository has no published engine build, executable database commands, or test results. The SQL and byte sequences in the design illustrate proposed behavior. Check the relevant specification decision before using them in a file or client.

## Reading the repository

- Read the [master engineering architecture](ARCHITECTURE.md) and [open database decisions](docs/OPEN-DECISIONS.md).
- Use the [granular engineering roadmap](ROADMAP.md) for the implementation sequence, dependencies, and evidence required at each milestone.
- Consult the [database design](DESIGN.md) for storage profiles, catalog and query architecture, crash recovery, and maintenance.
- Follow the [contribution instructions](AGENTS.md) when changing a format, an engine guarantee, or its tests.
- Consult the [program roadmap](https://github.com/YoungLionOrganization/ddm-spec/blob/main/ROADMAP-PROGRAM.md) for dependencies on DDM Core and the [decision log](https://github.com/YoungLionOrganization/ddm-spec/blob/main/DECISIONS.md) for format decisions.

The architecture records candidate choices, not ratified wire allocations or engine guarantees. The original design and DB-1–DB-5 milestones remain preserved. A first row-engine milestone follows a record from catalog lookup to a slotted page and a primary-index lookup after a clean reopen. Later milestones add durable commits, repeatable reads under a declared isolation level, and equivalent query results across execution plans. Each milestone identifies its own verification evidence.
