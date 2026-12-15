# `sys2rust` Project Wiki

> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** This project is under active pre-release development; APIs, CLI flags, schemas, and packaging may change without notice.

Welcome to the official documentation hub for **`sys2rust` (`v0.1.0`)** — a **48-tool Windows process/ETW (`proc`), hardware/SMBIOS/ACPI/WMI/services (`hw`), shell/registry/uninstall/COM/privacy (`shell`), and pure-Rust PE32/PE32+/.NET inspection (`pe`) suite**, exposing **70 policy-gated MCP endpoints (`48` read-only + `22` mutating actions)** alongside Dual Native GUIs (`sys2rust-win32` & `sys2rust-iced`).

- **Repository:** <https://github.com/TitanHold/sys2rust>
- **Ecosystem Hub:** <https://guap.ca/sys2rust/>
- **Current Version:** `0.1.0` (`Rust 2024 Edition`, 10 crates, integrated with `guap-kit`)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release & Screenshots

- **Initial v1 Alpha Release (`2026.12.15-a062`)**: [Sys2Rust v1 Alpha (2026.12.15-a062)](https://github.com/TitanHold/sys2rust/releases/tag/2026.12.15-a062) *(Windows `x86_64` static CRT + Linux `x86_64`; macOS not currently supported; Windows Sandbox verified `20/20`)*.

| Native Win32 (`sys2rust-win32.exe`) | Cross-Platform Iced 0.14 (`sys2rust-iced`) |
| :---: | :---: |
| ![sys2rust Win32 GUI](https://raw.githubusercontent.com/TitanHold/sys2rust/main/docs/screenshots/sys2rust-win32.png) | ![sys2rust Iced GUI](https://raw.githubusercontent.com/TitanHold/sys2rust/main/docs/screenshots/sys2rust-iced.png) |
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Zero DLL Injection + Passive Observation:** Reads threads, handles (with synchronous pipe deadlock guards), loaded DLLs, heaps, virtual memory regions, WCT hung windows, passive ETW (`Kernel-File`, `Kernel-Process`), and passive debug events without injecting threads or API hooks.
2. **Cross-Platform Pure-Rust PE32/PE32+/.NET Engine (`sys2rust-pe`):** Parses DLL exports, `.rsrc` Win32 resources (MIME + SHA-256), `RT_GROUP_ICON`/`RT_GROUP_CURSOR`, ECMA-335 .NET metadata (`BSJB` `#~`), PE headers/Authenticode presence, and `.NET` GAC cleanly in `#![forbid(unsafe_code)]` on Windows and Linux.
3. **Policy-Gated System Actions (`22` Mutating Endpoints, `16` Rollback-Capable):** Process termination, handle close, service/task/driver/codec controls, startup/context-menu/ShellEx toggles, and privacy cleanup are strictly gated behind `-y --allow-mutating --confirm-destructive` (with `--dry-run` preview) and MCP `PolicyMode::ReadOnlyOnly` (`-32003` refusal before `-32602` JSON Schema validation). Sixteen mutating actions support compensating `guap/rollback` (`capabilities.experimental.guapRollback = true`) with optional `--rollback-dir <PATH>` persistence on `sys2rust-mcp`, while 6 irreversible actions fail closed (`restorable: false`).
4. **Offline Synthetic Mode (`--offline`, `--offline-dir`):** Full deterministic execution on non-Windows CI hosts and test suites.

---

## Wiki Directory

- **[Architecture](Architecture)** — 10-crate workspace layout (`core`, `proc`, `hw`, `shell`, `pe`, `report`, `mcp`, `cli`, `win32`, `iced`) and `guap-kit` wiring.
- **[System Diagnostics, PE & 48-Tool Matrix](System-Diagnostics-PE-and-48-Tool-Matrix)** — All 48 read-only utilities and 22 mutating ActionCommands.
- **[CLI Reference](CLI-Reference)** — Global policy/filter flags (`--offline`, `--pid`, `--dry-run`, `--allow-mutating`, `--confirm-destructive`, `--custody`) and commands.
- **[Dual-GUI Guide (Win32 & Iced)](Dual-GUI-Guide)** — `sys2rust-win32` and `sys2rust-iced` tabs, filters, and inspectors.
- **[GUI Framework Decision & Comparison](GUI-Framework-Decision-and-Comparison)** — Tradeoffs between WinSafe Win32 and Iced `0.14`.
- **[MCP Server Guide](MCP-Server-Guide)** — JSON-RPC 2.0 `stdio` setup (`2024-11-05`) and all 70 MCP endpoints (`48` ro + `22` mut).
- **[Reports & Forensic Exports](Reports-and-Forensic-Exports)** — 7-format `guap-export` outputs and SHA-256/512 Merkle `CustodyManifest`.
- **[Validation Rules & Status Codes](Validation-Rules-and-Status-Codes)** — Malformed PE/fixture handling, filter validation, and `-32003` gates.
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Rust toolchain setup, offline builds, and `guap-e2e` M6 gate.
- **[Security & Stability](Security-and-Stability)** — `#![forbid(unsafe_code)]` PE parser, synchronous pipe deadlock protection, and non-hooking invariants.
