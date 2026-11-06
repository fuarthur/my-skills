# Platform probes

These are candidate native queries, not a script to run wholesale or a claim that every OS route has been executed. Detect available capabilities and consult installed help or current official documentation for changed flags. Adapt paths to the host and select only fields needed for the request.

## Shared execution rules

- Run trusted OS binaries or verified installed tools with explicit arguments, a short timeout, and bounded output. Avoid shell interpolation and arbitrary working-directory executables. No package installation or network calls are needed for the basic audit.
- Use a non-login, non-interactive shell without sourcing user profiles. Record that PATH scope. Discover likely installation metadata if a tool is absent; do not recursively search private folders or run arbitrary wrappers to prove a negative.
- Runtime launchers, package managers, `doctor` commands, IDEs, and compilers can perform initialization or create caches even for apparently harmless checks. Prefer metadata or a documented query. State what was actually tested; do not promise forensic zero writes from all system internals.
- Keep arguments, environment variables, users, serials, and raw log messages out of output. Capture only the allowlisted fields in the report contract. A version query may execute code, so inspect unfamiliar entry points first.
- Bound log collection by event window, count, and size. Do not collect core dumps, complete system profiles, browser data, terminal history, keys, or `sysdiagnose` bundles. Never launch unknown startup programs to test them.

## macOS

**Identity and resources:** `sw_vers`, `uname -m`, selected `system_profiler` hardware fields, `df -k` for relevant local mounts, `memory_pressure -Q`, and `vm_stat`. Filter hardware output before saving; serials and machine identifiers are unnecessary. Use the page size printed by `vm_stat`, not an assumed 4 KiB. The compressor's occupied pages represent its physical footprint; stored pages describe different quantities. Swap-in/out totals are cumulative. `sysctl -n vm.swapusage` is optional when accessible. `memory_pressure` free percentage is not the Activity Monitor pressure color. Root and Data often share APFS container space; do not sum their available figures.

**Developer tools:** Resolve executable locations and selected installation metadata. Examples include `xcode-select -p`, Xcode bundle/version metadata, native compiler version queries, and package metadata. For a trusted Python executable, `-I -S -B` isolates imports from user customization and suppresses bytecode writes. Do not import third-party packages to perform a basic audit. Java registration, Docker CLI presence, and package-manager metadata establish narrower facts than functional runtime or daemon tests. Sandbox temporary-directory or event-stream warnings must not automatically become host faults.

**Startup:** Inspect scoped plist metadata in user and global LaunchAgents and global LaunchDaemons. Allowlist label, first executable, target existence, trigger metadata, and permission context; omit arguments and environment. Query selected `launchctl print` domains and retain state, runs, and last exit only. Absence from the queried domain can mean unloaded or invisible. An empty updater placeholder is not automatically corrupt. `sfltool dumpbtm` may need rights not available to the current user; a denial limits modern Login Items coverage. Do not change its authorization or run privileged retries by default.

**Logs:** Inspect accessible DiagnosticReports and its Retired directory. Decode `.ips` header/body carefully. Check `isSimulated`, `isNonFatal`, and textual simulated/nonfatal notes before crash classification. `.diag` CPU or disk-write events are resource observations; record any termination or action separately. Use the original event timestamp and offset, not filename/mtime alone. A bounded `log show` error/fault query may be unavailable in a sandbox; a small legacy system.log tail does not replace it. Extract metadata and relevant classification, not raw stacks or message bodies.

## Linux

**Identity and resources:** Select OS ID/version from `/etc/os-release`, architecture from `uname -m`, and capacity from `df -Pk` for relevant local filesystems. Select numeric `/proc/meminfo` fields such as MemTotal, MemAvailable, SwapTotal, and SwapFree; their `kB` counters use KiB scale. MemFree alone is not available memory. If converting page counters, query `getconf PAGESIZE` on that host. Distinguish host and cgroup/container limits; a container's visible filesystem or RAM is not necessarily the physical host's allocation. Keep cumulative `/proc/vmstat` totals separate from sampled rates.

**Developer tools:** Discover trusted executables plus distro/package or runtime metadata when accessible. Do not run package updates, cache cleanup, build hooks, or automatic toolchain downloads. Tools managed by user profiles may be missing from the audit PATH despite an existing installation.

**Startup:** On a systemd host, inspect system and user managers separately. Prefer selected properties via `systemctl --no-pager --no-ask-password show <unit> --property=ActiveState,SubState,Result,ExecMainStatus,NRestarts`. Avoid whole property dumps, which can expose commands or environment. Service state is a measured result; it is not the collector's outcome. For example, `is-failed` returns zero when a unit is failed. A system without systemd needs its own init route; missing systemctl is not evidence of no startup tasks. Desktop autostart entries, timers, and cron may be separate coverage areas; inspect metadata without executing them.

**Logs:** When permitted, use a bounded local `journalctl` query for the requested event window and priorities. Filter its structured output before persisting. Distinguish user/system journals, boot scope, and retention. Lack of membership or permission is `denied`, not zero errors. Do not use sudo, alter journal access, or invoke repair tools to complete this route.

## Windows

Use trusted PowerShell with `-NoProfile -NonInteractive`; do not change execution policy or load remote scripts. Detect available cmdlets and modules instead of installing them. Use selected properties, not `Format-List *` or full object serialization.

**Identity and resources:** Selected Win32_OperatingSystem properties can include Caption, Version, OSArchitecture, TotalVisibleMemorySize, and FreePhysicalMemory. CIM memory fields use documented KiB units. `Get-Volume` can return DriveLetter, Size, SizeRemaining, HealthStatus, and OperationalStatus; size fields are bytes. Volume health is not SSD wear or full physical hardware health. Deduplicate underlying/shared storage before any total. `Get-Process` CPU is cumulative processor time, not instantaneous utilization; omit command lines and user data.

**Developer tools:** `Get-Command` in the non-profile session establishes discovery only; inspect trusted installation/registry metadata when needed. Avoid starting IDEs, package installers, application repair, or network-enabled toolchain managers just to inspect versions.

**Startup:** Select Name, State, StartMode, and ExitCode from Win32_Service when accessible; omit PathName. Inspect scheduled task names/states separately without exposing action arguments. Win32_StartupCommand may need privileges; select Name and coarse Location only, omitting Command, User, and UserSID. This class is not full scheduled-task/service coverage. Record denied queries without elevation or registry changes.

**Logs:** `Get-WinEvent` supports a bounded local FilterHashtable for System/Application log, StartTime, and Level, plus MaxEvents. Select TimeCreated, ProviderName, Id, and LevelDisplayName; raw Message and XML can contain private paths, identities, and arguments. A missing log, unsupported cmdlet, access denial, timeout, and successful query with no matching events are different outcomes. No chkdsk repair, SFC/DISM remediation, registry edits, or service changes belong in this inspection.

## Interpretation sources

Check the source applicable to the current platform/version rather than treating these links as permanently current behavior. References checked 2026-11-06; local evidence remains the source for observed facts.

- [Apple crash-report fields](https://developer.apple.com/documentation/xcode/examining-the-fields-in-a-crash-report): simulated/nonfatal notes and exception information.
- [Apple memory metrics](https://support.apple.com/guide/activity-monitor/view-memory-usage-actmntr1004/mac): pressure, compression, and swap.
- [Linux proc documentation](https://docs.kernel.org/filesystems/proc.html): memory fields and overlapping counters.
- [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html): selected properties, manager scope, and exit semantics.
- [Win32_StartupCommand](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-startupcommand): coverage, privilege requirements, and sensitive command/user fields.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent): event filtering and query scope.
- [Get-Volume](https://learn.microsoft.com/en-us/powershell/module/storage/get-volume): volume properties and availability.
