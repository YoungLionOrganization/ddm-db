# Contributing to ddm-db

Before making changes, inspect the repository layout, Git history, working tree, the relevant section of the design, and the acceptance criterion in the roadmap. Identify the first observable behavior that the change will deliver, such as resolving a moved record after reopening a table.

- Complete one coherent change at a time. Verify directly related code, tests, and documentation together. Commit each completed step promptly using a short English Conventional Commits message. Keep unrelated edits, temporary output, and secrets out of the commit.
- Use a separate branch for substantial development. Respect branch protection and preserve the incremental history in the pull request. Rewrite history only at the user's request or when repository policy requires it.
- For a change to on-disk behavior, link the specification decision first and the corresponding conformance case second. Describe how an older reader or database file will behave. Document unresolved policy choices in the decision log.
- Before opening a pull request, record the relevant test and build results, affected targets, versions, and evidence. For a recovery fix, identify the durability policy and exact write or flush boundary exercised. For a planner change, include the reference result and competing plan. Clearly identify any check that remains unexecuted.

Reference the [engineering roadmap](ROADMAP.md), the [program decision log](https://github.com/YoungLionOrganization/ddm-spec/blob/main/DECISIONS.md), and the [conformance repository](https://github.com/YoungLionOrganization/ddm-conformance).

## Mandatory targeted architecture context

Read the [shared preamble](ARCHITECTURE.md#L1-L56) once, select stable roadmap IDs and fetch only linked architecture lines, relevant ancestors, applicable [DBD decisions](docs/OPEN-DECISIONS.md), approved spec and core public API. Do not read all historical DESIGN.md or master architecture by default. The baseline is documentation-only. Do not activate proposed wire IDs or page/WAL grammar before ddm-spec review; never serialize private memory layout. Preserve exact logical/raw values and stable RecordID; no uncommitted home write under the proposed no-steal baseline; no ACK without selected durability guarantee; unsupported cross-engine mutation fails before side effects. Verify actual independent test/fault/schedule evidence before checking implementation tasks. Run `python3 tools/sync_roadmap_refs.py` and `python3 tools/sync_roadmap_refs.py --check` after architecture changes, commit synchronized files together. No tag/release without owner authorization.
