# Building, Testing & CI/CD (`sys2rust`)

Requires **Rust `1.88+`** (`edition = "2024"`) and sibling `../guap-kit` checkout:

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --offline -- -D warnings
cargo check --workspace --offline
cargo test --workspace --offline

# Verify 48-tool / 22-action list & 70-endpoint MCP schema
cargo run --offline -p sys2rust-cli -- list
cargo run --offline -p sys2rust-cli -- mcp --tools
```

Cross-workspace E2E & R4 gate via `guap-e2e`:

```powershell
cargo run --offline --bin guap-e2e -- --all --r4-check --target sys2rust --json
```
