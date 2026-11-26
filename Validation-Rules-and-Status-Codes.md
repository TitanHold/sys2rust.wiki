# Validation Rules & Status Codes (`sys2rust`)

- **Hostile PE / Corrupt Binary Handling**: Truncated PE32, PE32+, `.rsrc` resource trees, icon headers, and `BSJB` `.NET` metadata return structured parser diagnostics without panicking.
- **Filter & Sort Validation**: Invalid `--filter` expressions or unknown `--sort` columns fail cleanly with structured diagnostics and non-zero exit codes.
- **Mutation Confirmation**: Running `action <ID>` without `--dry-run` requires **both** `-y`/`--allow-mutating` and `--confirm-destructive`.
- **MCP Error Codes**: Rejects unpermitted mutations with **`-32003`** (`SAFETY REFUSAL`), parse errors with `-32700`, unknown methods/tools with `-32601`, and invalid parameters with `-32602`.
