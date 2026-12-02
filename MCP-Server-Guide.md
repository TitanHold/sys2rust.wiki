# MCP Server Guide (`sys2rust-mcp`)

`sys2rust-mcp` exposes **70 MCP endpoints** (**48 read-only diagnostic tools + 22 policy-gated mutating actions**) over JSON-RPC 2.0 `stdio` (`2024-11-05`) via `guap-mcp`, and advertises `capabilities.experimental.guapRollback = true` in `initialize`.

```powershell
sys2rust mcp --tools
sys2rust-mcp --offline --allow-mutating --rollback-dir ./rollbacks
```

### Standalone `sys2rust-mcp` Flags

| Flag | Purpose |
|---|---|
| `--tools` | Print all 70 MCP tool/action JSON schemas and exit |
| `--allow-mutating` | Enable `PolicyMode::AllowMutating` (still requires `confirm_destructive: true` per live mutation or `guap/rollback`) |
| `--dry-run-only` | Enable `PolicyMode::DryRunOnly` (overrides `--allow-mutating`; permits `dry_run: true` previews only) |
| `--offline [PATH]` | Activate offline synthetic backends (bare `--offline` defaults to `.`; optional `PATH` overrides the fixture directory) |
| `--offline-dir <PATH>` | Explicit offline synthetic fixture directory (activates offline mode) |
| `--rollback-dir <PATH>` | Persist `*.rollback.json` `RollbackSnapshot` receipts to disk across server restarts |

## 1. Read-Only Tools (`48` Total, `readOnlyHint: true`)

- **`proc_*` (`13`)**: `proc_activity`, `proc_debug`, `proc_dlls`, `proc_env`, `proc_etw_life`, `proc_gdi`, `proc_handles`, `proc_hang`, `proc_heap`, `proc_list`, `proc_mem`, `proc_open_files`, `proc_threads`
- **`hw_*` (`10`)**: `hw_battery`, `hw_codecs`, `hw_devices`, `hw_drivers`, `hw_firmware`, `hw_services`, `hw_special_folders`, `hw_tasks`, `hw_timezones`, `hw_wmi`
- **`shell_*` (`19`)**: `shell_appcompat`, `shell_appx`, `shell_com`, `shell_desktop_icons`, `shell_env_vars`, `shell_ext_view`, `shell_filetypes`, `shell_legacy_uninst`, `shell_menu`, `shell_menu_new`, `shell_msi`, `shell_mui_ver`, `shell_openwith`, `shell_privacy_audit`, `shell_shellex`, `shell_startup`, `shell_taskmgr_ext`, `shell_uninstall`, `shell_url_proto`
- **`pe_*` (`6`)**: `pe_dotnet`, `pe_exports`, `pe_gac`, `pe_icons`, `pe_info`, `pe_resources`

## 2. Policy-Gated Mutating Actions (`22` Total, `[MUT]`, `-32003` Guarded)

Refused in default `PolicyMode::ReadOnlyOnly` unless explicitly permitted and confirmed (`-32003` policy checks execute **before** `-32602` JSON Schema validation):
- **`proc_*` (`4`)**: `proc_close_handle`, `proc_debug_attach`, `proc_terminate`, `proc_thread_control`
- **`hw_*` (`4`)**: `hw_codec_control`, `hw_device_control`, `hw_service_control`, `hw_task_control`
- **`shell_*` (`14`)**: `shell_appcompat_set`, `shell_com_clean_orphan`, `shell_desktop_icons_restore`, `shell_env_vars_set`, `shell_filetypes_edit`, `shell_menu_new_toggle`, `shell_menu_toggle`, `shell_openwith_toggle`, `shell_privacy_audit_clean`, `shell_shellex_toggle`, `shell_startup_delete`, `shell_startup_toggle`, `shell_uninstall_run`, `shell_url_proto_toggle`

## 3. `guap/rollback` Capability (`16` Restorable / `6` Non-Restorable)

- **Restorable (`16`)**: `hw_service_control`, `hw_device_control`, `hw_task_control`, `hw_codec_control`, `proc_thread_control`, `shell_startup_toggle`, `shell_startup_delete`, `shell_shellex_toggle`, `shell_menu_toggle`, `shell_menu_new_toggle`, `shell_filetypes_edit`, `shell_openwith_toggle`, `shell_url_proto_toggle`, `shell_appcompat_set`, `shell_env_vars_set`, `shell_desktop_icons_restore`.
- **Non-Restorable (`6`, `restorable: false`)**: `proc_terminate`, `proc_close_handle`, `proc_debug_attach`, `shell_uninstall_run`, `shell_com_clean_orphan`, `shell_privacy_audit_clean`. Invoking `guap/rollback` on a non-restorable snapshot fails with `-32602` (after `-32003` policy checks).
