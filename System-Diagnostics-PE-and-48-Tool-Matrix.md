# System Diagnostics, PE & 48-Tool Matrix

`sys2rust` ships **48 read-only diagnostic tools** (`proc` 13, `hw` 10, `shell` 19, `pe` 6) plus **22 policy-gated mutating ActionCommands**.

---

## 1. Processes, Threads, Handles & ETW (`sys2rust proc` — 13 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `proc threads` (`proc_threads`) | `ProcessThreadsView` | Running threads, start addresses, priorities, states, and wait reasons |
| `proc dlls` (`proc_dlls`) | `LoadedDllsView` | Loaded DLL modules across processes with version metadata |
| `proc handles` (`proc_handles`) | `HandleView` | Open kernel handles per process with synchronous pipe deadlock guard |
| `proc open-files` (`proc_open_files`) | `OpenFilesView` | Open file handles across processes with `FILE_TYPE_PIPE` timeout guard |
| `proc activity` (`proc_activity`) | `ProcessActivityView` | Per-file I/O activity via passive ETW `Microsoft-Windows-Kernel-File` |
| `proc heap` (`proc_heap`) | `HeapMemView` | Process heap blocks and ASCII/hex previews via ToolHelp + `ReadProcessMemory` |
| `proc gdi` (`proc_gdi`) | `GDIView` | Per-process GDI and USER object handle counters |
| `proc hang` (`proc_hang`) | `WhatIsHang` | Hung windows via Wait Chain Traversal (`WCT`) and `StackWalk64` |
| `proc debug` (`proc_debug`) | `SimpleProgramDebugger` | Passive debug/module events without DLL injection |
| `proc list` (`proc_list`) | — | Running processes, command lines, memory counters, CPU time, integrity levels |
| `proc mem` (`proc_mem`) | — | Virtual address space regions via `VirtualQueryEx` and `GetMappedFileNameW` |
| `proc env` (`proc_env`) | — | Process PEB `RTL_USER_PROCESS_PARAMETERS` cwd and environment variables |
| `proc etw-life` (`proc_etw_life`) | — | Process start/stop and image loads via passive ETW `Microsoft-Windows-Kernel-Process` |

---

## 2. Hardware, Services, WMI & Firmware (`sys2rust hw` — 10 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `hw services` (`hw_services`) | `ServiWin` | Services, status, startup type, binary path, and account |
| `hw drivers` (`hw_drivers`) | `DriverView` | Loaded kernel-mode device drivers and base addresses |
| `hw devices` (`hw_devices`) | `DevManView` | PnP devices, status, problem codes, hardware IDs, and drivers |
| `hw tasks` (`hw_tasks`) | `TaskSchedulerView` | Windows Scheduled Tasks via TaskScheduler COM and Task XML parser |
| `hw wmi` (`hw_wmi`) | `SimpleWMIView` | WQL queries against WMI namespaces with `SAFEARRAY` & DMTF handling |
| `hw firmware` (`hw_firmware`) | `FirmwareTablesView` | Decode SMBIOS and ACPI firmware tables with checksum validation |
| `hw battery` (`hw_battery`) | `BatteryInfoView` | Smart battery capacities, wear level, voltage, charge rate via `IOCTL_BATTERY` |
| `hw codecs` (`hw_codecs`) | `InstalledCodec` | Installed MFT, `Drivers32`, and `SYSTEM.INI` audio/video codecs |
| `hw timezones` (`hw_timezones`) | `TimeZonesView` | Windows time zones, `REG_TZI_FORMAT` biases, and DST rules |
| `hw special-folders` (`hw_special_folders`) | `SpecialFoldersView` | Known Folders (`FOLDERID_*`) and `CSIDL` path resolution |

---

## 3. Shell, Registry, Uninstall, COM & Privacy (`sys2rust shell` — 19 Tools)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `shell startup` (`shell_startup`) | `WhatInStartup` | Run keys, `StartupApproved` binary states, Startup folders |
| `shell uninstall` (`shell_uninstall`) | `UninstallView` | Installed programs across `HKLM`/`WOW6432Node`/`HKCU` Uninstall keys |
| `shell msi` (`shell_msi`) | `InstalledPackagesView` | MSI products via `MsiEnumProductsExW` / `MsiGetProductInfoExW` |
| `shell appx` (`shell_appx`) | `InstalledAppView` | UWP/MSIX Appx packages via WinRT `PackageManager` & `AppxManifest.xml` |
| `shell legacy-uninst` (`shell_legacy_uninst`) | `MyUninstaller` | Compact installed software uninstaller inventory |
| `shell shellex` (`shell_shellex`) | `ShellExView` | Registered Explorer Shell Extensions and Approved/Blocked status |
| `shell menu` (`shell_menu`) | `ShellMenuView` | Static Explorer context menu verbs under `HKCR` |
| `shell menu-new` (`shell_menu_new`) | `ShellMenuNew` | Explorer `'New'` submenu `ShellNew` templates |
| `shell filetypes` (`shell_filetypes`) | `FileTypesMan` | File extensions, ProgIDs, MIME types, icons, open commands |
| `shell openwith` (`shell_openwith`) | `OpenWithView` | Applications registered in Explorer `'Open With'` dialog |
| `shell com` (`shell_com`) | `RegDllView` | Registered COM/OLE DLLs and missing orphan registrations |
| `shell url-proto` (`shell_url_proto`) | `URLProtocolView` | Custom Windows URI/URL protocol handlers |
| `shell appcompat` (`shell_appcompat`) | `AppCompatibilityView` | `AppCompatFlags\Layers` compatibility shims per executable |
| `shell mui-ver` (`shell_mui_ver`) | — | Shell `MuiCache` enriched with executable `VS_VERSION_INFO` |
| `shell ext-view` (`shell_ext_view`) | `ExtensionView` | Per-extension ShellEx handlers (Thumbnail/Preview providers) |
| `shell env-vars` (`shell_env_vars`) | — | User and System environment variables with expanded values |
| `shell desktop-icons` (`shell_desktop_icons`) | `DesktopOK` | Desktop `SysListView32` icon coordinates & INI backup |
| `shell taskmgr-ext` (`shell_taskmgr_ext`) | `TrayNotify` | `TrayNotify` ROT13 `IconStreams`/`PastIconsStream` & Win11 `NotifyIconSettings` |
| `shell privacy-audit` (`shell_privacy_audit`) | `CleanAfterMe` | Read-only audit of `RunMRU`, `TypedPaths`, `WordWheelQuery`, `Recent`, `Temp` |

---

## 4. Pure-Rust PE32 / PE32+ / .NET Inspection (`sys2rust pe` — 6 Tools, `#![forbid(unsafe_code)]`)

| Subcommand / MCP ID | Equivalent | Description |
| :--- | :--- | :--- |
| `pe exports` (`pe_exports`) | `DLLExportViewer` | Named, ordinal-only, and forwarded DLL exports in pure Rust |
| `pe resources` (`pe_resources`) | `ResourcesExtract` | Embedded `.rsrc` Win32 resources with MIME detection and SHA-256 |
| `pe icons` (`pe_icons`) | `IconsExtract` | Reassemble `RT_GROUP_ICON` / `RT_GROUP_CURSOR` payloads |
| `pe dotnet` (`pe_dotnet`) | `DotNetResourcesExtract` | ECMA-335 .NET assembly metadata (`BSJB` `#~`) and `ManifestResource` streams |
| `pe info` (`pe_info`) | `ExeInfo` | PE32/PE32+ headers, version strings, Authenticode signature presence, compiler hints |
| `pe gac` (`pe_gac`) | `GACView` | .NET Global Assembly Cache (GAC) assemblies and versions |
