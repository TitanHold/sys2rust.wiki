# Workspace Architecture (`sys2rust`)

`sys2rust` is a **10-crate Cargo workspace** (`edition = "2024"`, resolver `2`) layered on **`guap-kit`** (`guap-table`, `guap-export`, `guap-mcp`, `guap-gui-win32`, `guap-gui-iced`).

```mermaid
flowchart LR
    CORE["sys2rust-core<br/>Provider & Action Traits, Policy Gates, Offline Routing"]
    PROC["sys2rust-proc<br/>13 Process, Thread, Handle, Heap, WCT & ETW Tools"]
    HW["sys2rust-hw<br/>10 Services, Drivers, PnP, Tasks, WMI, SMBIOS/ACPI & Battery Tools"]
    SHELL["sys2rust-shell<br/>19 Startup, Uninstall, MSI/Appx, ShellEx, COM & Privacy Tools"]
    PE["sys2rust-pe<br/>6 Pure-Rust PE32/PE32+/.NET/Resource/Icon/GAC Tools"]
    REP["sys2rust-report<br/>guap-export Bundling & Merkle Custody"]
    MCP["sys2rust-mcp<br/>70 MCP Endpoints (48 ro + 22 mut)"]
    CLI["sys2rust-cli<br/>CLI + Policy Dispatcher + GUI Launcher"]
    WIN32["sys2rust-win32<br/>Native WinSafe Virtual List GUI"]
    ICED["sys2rust-iced<br/>Cross-Platform Iced 0.14 GUI"]

    PROC --> CORE
    HW --> CORE
    SHELL --> CORE
    PE --> CORE
    REP --> CORE
    MCP --> CORE
    CLI --> CORE
    CLI --> PROC
    CLI --> HW
    CLI --> SHELL
    CLI --> PE
    CLI --> REP
    CLI --> MCP
    WIN32 --> CORE
    WIN32 --> REP
    ICED --> CORE
    ICED --> REP
```

---

## Memory-Safety Boundary

- **`#![forbid(unsafe_code)]`**: `sys2rust-pe` (hostile binary PE32/PE32+/.NET/icon parser), `sys2rust-report`, `sys2rust-mcp` (`lib.rs` & `main.rs`), `sys2rust-cli` (`main.rs`), and `sys2rust-iced` (`main.rs`).
- **Audited OS Bindings**: `sys2rust-core`, `sys2rust-proc`, `sys2rust-hw`, `sys2rust-shell`, and `sys2rust-win32` encapsulate Win32 / ToolHelp / WMI / SetupAPI / TaskScheduler COM FFI cleanly while preserving pure-Rust offline synthetic backends (`--offline`).
- **Pre-Execution Schema Validation & Compensating Rollback (`guap-mcp`)**: `sys2rust-mcp` delegates JSON-RPC 2.0 (`2024-11-05`) dispatch to `guap-mcp`, enforcing `-32003` policy gates ahead of `-32602` `validate_against_schema` checks, advertising `capabilities.experimental.guapRollback = true`, persisting `RollbackSnapshot` receipts when `--rollback-dir <PATH>` is configured, and wiring **16** compensating `ActionCommand::rollback()` handlers (`hw`: 4, `proc`: 1, `shell`: 11) alongside **6** explicitly non-restorable actions.
