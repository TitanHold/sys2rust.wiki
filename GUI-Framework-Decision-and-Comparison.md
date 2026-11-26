# GUI Framework Decision & Comparison

- **`sys2rust-win32` (`guap-gui-win32`)**: Built on native Win32 Common Controls (`ComCtl v6` `6.0.0.0` `app.manifest` embedded), scaling cleanly to tens of thousands of kernel handles, loaded DLLs, and Registry shell extensions over elevated RDP sessions with zero GPU/WebView2 overhead.
- **`sys2rust-iced` (`guap-gui-iced`)**: Compiles across **Linux, macOS, and Windows** (`iced 0.14` + `tiny-skia` software fallback), enabling cross-platform offline PE32/PE32+/.NET inspection and synthetic fixture debugging.
