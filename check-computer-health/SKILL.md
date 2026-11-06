---
name: check-computer-health
description: Use when a user asks for a local computer health check, developer environment audit, disk or memory review, startup item inspection, or recent system error review, including 电脑健康检查. Not for automatic cleanup, repair, malware certification, or remote fleet administration.
---

# Check Computer Health

Produce a dated, evidence-backed assessment of the current computer. Query with current permissions; write only new report artifacts in an authorized workspace. Inspection does not authorize remediation, installation, service changes, privilege expansion, publication, or upload of findings.

## Establish the scope

Identify OS, architecture, timezone, and whether execution is sandboxed, remote, containerized, or native. Inspect relevant workspace instructions and existing reports first. Recheck historical findings; preserve earlier artifacts. Use an OS-appropriate route from [platform probes](references/platform-probes.md), not commands or paths copied from another machine.

Proceed with bounded, ordinary read-only queries. If a probe needs additional rights, record the limit and continue independent checks. Honor existing authorization; do not add blanket confirmation gates. Stop a denied action rather than retrying through another surface. A later retry needs materially new authorization or relevant evidence and a known unexecuted outcome.

## Collect and interpret

Use the [evidence and report contract](references/report-contract.md) while collecting, not after raw dumps have been saved. Record UTC observation time, sanitized source, scope, outcome, and exit code for every attempted check.

| Area | Distinction that changes the conclusion |
| --- | --- |
| Probe outcome | Keep `ok`, `denied`, `unsupported`, `timeout`, `not_found`, and `error` distinct. Successful query is not proof of a healthy component. |
| Developer tools | Discover trusted executables and safe metadata. A miss in a non-login PATH is not proof of no installation; a version query is not a build test. |
| Storage and memory | Preserve native units; use observed page size. Count shared free space once. Cumulative counters, compression, load average, and one snapshot do not establish current pressure or utilization. |
| Startup | Separate registration, intended trigger, executable existence, current state, and exit history. Idle or a single nonzero exit does not establish a restart loop. |
| Logs | Use event time, not copied-file mtime. Exclude simulated/nonfatal records from crash counts; distinguish resource diagnostics and actual termination. Deduplicate validated event identities or exact copies; disclose uncertain matches. |

Keep credentials, history, environment dumps, command arguments, serial numbers, incident identifiers, and private paths out of persisted output. Select safe fields before saving; redaction is additional protection. Do not execute discovered startup scripts, shell profiles, downloaded helpers, or untrusted version wrappers.

## Deliver and verify

Report the main finding first, then rank supported issues by practical impact and evidence strength. Pair each with a proportionate next step and the observation that would confirm resolution. Separate facts, inferences, and unknowns. Failed or inaccessible probes remain unknown, never a clean bill of health.

Check arithmetic, event windows, deduplication, privacy, links, and preservation of prior reports. Cite current official documentation when an interpretation or support-lifecycle claim needs it; retain the local observed version and source date. Do not freeze today's version assumptions into future runs.

Return local artifact links, meaningful verification evidence, and exact remaining blockers. If visual preview is blocked, disclose it and use static content checks; do not publish or serve private material to bypass the restriction.
