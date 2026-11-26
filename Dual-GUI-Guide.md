# Dual-GUI Guide (`sys2rust-win32` & `sys2rust-iced`)

`sys2rust` ships native Win32 (`sys2rust-win32`) and cross-platform Iced (`sys2rust-iced`) applications sharing **`guap-gui-win32`** and **`guap-gui-iced`**:

| Surface | `sys2rust-win32` | `sys2rust-iced` |
| :--- | :--- | :--- |
| **Stack** | Native Win32 virtual `SysListView32` (`LVS_OWNERDATA`) | Pure-Rust `iced 0.14` (`wgpu` + `tiny-skia` CPU fallback) |
| **OS Coverage** | Windows (`x86_64`) | Windows, Linux, macOS |
| **Tool Coverage** | All 48 read-only utilities (`proc`, `hw`, `shell`, `pe`) + `guap-export` | Category/tool switcher + offline PE/.NET/fixture inspection |
| **Filtering & Detail** | `GuapQuery` filter bar, sortable columns, detail JSON + raw hex pane | Paginated `IcedDataGrid`, sort/filter bar, JSON/hex inspector |

```powershell
sys2rust gui          # Native Win32 on Windows; Iced on Linux/macOS
sys2rust gui --iced   # Force Iced 0.14 UI on Windows
```
