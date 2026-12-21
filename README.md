# rattle-csv

**RFC 4180** CSV and TSV parser, header-indexed `CsvTable`, and escape-safe `CsvWriter` written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **Strict RFC 4180 State Machine**: Quoted fields, multiline embedded `\r\n`/`\n` values, escaped `""`, custom delimiters (`,`, `\t`, `|`), and unclosed-quote detection.
- **Header-Indexed `CsvTable`**: Typed column lookup by header name (`get_field(row_idx, "price")`) with optional rectangular arity validation.
- **Formula-Safe `CsvWriter`**: Automatic RFC 4180 quoting plus optional spreadsheet formula-injection sanitization (`=`, `+`, `-`, `@`).
