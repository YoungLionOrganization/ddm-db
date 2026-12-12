# Contributing to ddm-db

Before making changes, inspect the repository layout, Git history, working tree, the relevant section of the design, and the acceptance criterion in the roadmap. Identify the first observable behavior that the change will deliver, such as resolving a moved record after reopening a table.

- Complete one coherent change at a time. Verify directly related code, tests, and documentation together. Commit each completed step promptly using a short English Conventional Commits message. Keep unrelated edits, temporary output, and secrets out of the commit.
- Use a separate branch for substantial development. Respect branch protection and preserve the incremental history in the pull request. Rewrite history only at the user's request or when repository policy requires it.
- For a change to on-disk behavior, link the specification decision first and the corresponding conformance case second. Describe how an older reader or database file will behave. Document unresolved policy choices in the decision log.
- Before opening a pull request, record the relevant test and build results, affected targets, versions, and evidence. For a recovery fix, identify the durability policy and exact write or flush boundary exercised. For a planner change, include the reference result and competing plan. Clearly identify any check that remains unexecuted.

Reference the [engineering roadmap](ROADMAP.md), the [program decision log](https://github.com/YoungLionOrganization/ddm-spec/blob/main/DECISIONS.md), and the [conformance repository](https://github.com/YoungLionOrganization/ddm-conformance).

## Mandatory targeted architecture context

Read the [shared preamble](ARCHITECTURE.md#L1-L56) once, select stable roadmap IDs and fetch only linked architecture lines, relevant ancestors, applicable [DBD decisions](docs/OPEN-DECISIONS.md), approved spec and core public API. Do not read all historical DESIGN.md or master architecture by default. The baseline is documentation-only. Do not activate proposed wire IDs or page/WAL grammar before ddm-spec review; never serialize private memory layout. Preserve exact logical/raw values and stable RecordID; no uncommitted home write under the proposed no-steal baseline; no ACK without selected durability guarantee; unsupported cross-engine mutation fails before side effects. Verify actual independent test/fault/schedule evidence before checking implementation tasks. Run `python3 tools/sync_roadmap_refs.py` and `python3 tools/sync_roadmap_refs.py --check` after architecture changes, commit synchronized files together. No tag/release without owner authorization.

## Owner workflow · Atomic & Incremental Commits

These defaults apply to every personal and organization project unless the owner explicitly changes them. Keep repository-specific constraints in force. Inspect the tree, working changes, history, relevant policies and nearest instructions before editing. Preserve unrelated work. Break the task into observable increments with a check for each.

- Review the diff, run relevant checks and commit each meaningful increment promptly during development. Never save the entire task for a final batch. Prefer a single file when independent. Keep coupled changes together so each commit remains coherent, reviewable, traceable, reversible, testable and buildable. Never split just to increase the count.
- Separate features (`feat`), fixes (`fix`), architecture and restructuring (`refactor`), formatting and visual changes (`style`), optimization (`perf`), tests (`test`), documentation (`docs`), build and packaging (`build`), automation (`ci`), maintenance (`chore`) and reversions (`revert`) when independent. Isolate dependencies, cleanup, security, platform compatibility and newly discovered defects by purpose. Update tests and documentation alongside behavior.
- Use short, specific English Conventional Commits. Add a scope, explanation of why or breaking change notice where useful. Check staged files for unrelated edits, secrets, temporary files and unnecessary build output.
- Use a suitable branch for substantial changes. Respect permissions and branch protections. Before a PR review changes, build status and relevant test results. Preserve the incremental history in review. Avoid unnecessary squash. Rewrite history only on explicit request or when repository policy requires it.

## Working with the engineering plugins

Apply each practice within its scope. Follow the project's own release, compatibility and review rules even when a tool is unavailable.

- **GitHub** · Confirm owner, repository, branch and revision. Read applicable issues, reviews and checks. Link changes to requirement IDs and evidence. Separate local results from remote CI. Never infer permission to publish, merge or change protection from write access.
- **Superpowers** · Select relevant skills first. Clarify material design choices and acceptance criteria before substantial implementation. Plan small verifiable steps. Reproduce bugs and trace the cause before fixing. For behavior changes, run a failing test, make it pass, then refactor. Check review feedback against the source. Run fresh verification and read its output before claiming completion.
- **Ponytail** · Question speculative scope. Reuse local code, then standard library and native capabilities before adding dependencies or custom machinery. Choose the smallest maintainable change that meets the contract. Preserve error handling, security, accessibility and tests. Measure before optimizing.
- **No AI Slop** · Keep the author's voice, vocabulary, uncertainty and meaning. Make minimal edits. Replace generic claims, filler and canned contrasts with concrete behavior, paths and results. Never invent citations, numbers or endorsements. For detection alone, quote the pattern and suggest a fix without rewriting or guessing authorship.
- **Elephant-Goldfish Model** · As builder, capture goals, assumptions, decisions and evidence. As reviewer, check the artifact against requirements with fresh context, looking for counterexamples, omissions and drift. Resolve findings with evidence and repeat affected checks. Distinguish self-review from independent review. When a phased protocol is invoked, respect its explicit checkpoints and approval boundaries.

## Security and evidence

Use the YoungLion security review approach within authorized scope. Trace data across trust boundaries, check permissions, dependency provenance, logs and CI exposure. Use synthetic fixtures, redact sensitive data and report private findings privately. Separate verified impact from hypotheses. Record the affected path, conditions, minimal fix, regression check and remaining risk. Keep credentials and personal data out of examples.

## Service and data changes · YoungLion backend

Trace the real entry point, contract, identity, domain rules, persistence and deployment limits first. Keep the existing stack and provider choices. Validate inputs and enforce resource ownership server-side. Preserve client compatibility and explicit error semantics. Use bounded timeouts, retries only for safe operations, idempotency for repeated delivery and transactions for coupled writes. Plan migrations, backup and recovery before changing durable data. Test denied access, invalid input, concurrency and dependency failures with isolated data. Measure query and resource costs before caching. Document configuration names, operational checks and rollback without secret values.
