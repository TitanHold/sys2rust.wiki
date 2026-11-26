# Reports & Forensic Exports (`sys2rust-report`)

`sys2rust` exports every tabular view across all **7 `guap-export` formats** (`csv`, `tsv`, `json`, `jsonl`, `html`, `html-vertical`, `markdown` *(default)*) and generates cryptographic SHA-256 / SHA-512 Merkle `CustodyManifest` records:

```powershell
sys2rust --offline pe info --format csv --export .\out\pe_info.csv --custody .\out\pe_custody.json
```

All CSV/TSV outputs neutralize spreadsheet formula triggers (`=`, `+`, `-`, `@`, `\t`, `\r`), and HTML exports enforce strict offline Content-Security-Policy (`default-src 'none'`).
