# Validation Rules & Status Codes (`sys2rust`)

- **Hostile PE / Corrupt Binary Handling**: Truncated PE32, PE32+, `.rsrc` resource trees, icon headers, and `BSJB` `.NET` metadata return structured parser diagnostics without panicking.
- **Filter & Sort Validation**: Invalid `--filter` expressions or unknown `--sort` columns fail cleanly with structured diagnostics and non-zero exit codes.
- **Mutation Confirmation**: Running `action <ID>` without `--dry-run` requires **both** `-y`/`--allow-mutating` and `--confirm-destructive`.
- **MCP Error Codes & Precedence**: Policy gates (`-32003` `SAFETY REFUSAL`) are evaluated **before** pre-execution JSON Schema parameter validation (`-32602` `Invalid params`) on both `tools/call` and `guap/rollback`. Parse errors return `-32700`, unknown methods/tools return `-32601`, and non-restorable `guap/rollback` snapshots return `-32602` (once policy permits execution).
