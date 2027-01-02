# duckdb

English | [简体中文](README.zh-CN.md)

DuckDB C API FFI bindings for Lin loaded dynamically via `dynload >=0.1.7` (no C linker dependency at build time), with a `db.DbConn` adapter.

> **Note (`(ffi)` package)**: Requires `libduckdb` installed on the host machine (or `LIN_DUCKDB_LIB=/path/to/libduckdb.dylib|.so|.dll`). Unit tests and benchmarks run completely headless when `libduckdb` is absent.

## Installation

```toml
[dependencies]
"lin-community/duckdb" = "0.1.4"
```

Requires Lin `>=0.22.0`.

## Features

- **Unified `dynload >=0.1.7` loader**: `dynload.SafeRegistry`, `LIN_DUCKDB_LIB` override, platform defaults (`libduckdb.dylib` / `libduckdb.so` / `duckdb.dll`), zero hand-rolled `dlopen`/`LoadLibrary`, zero `std.alloc`.
- **DuckDB C API wrapper**: `Database` (`:memory:` or file), `Connection` (`Query`/`Exec`/`Begin`/`Commit`/`Rollback`), `PreparedStatement` (1-based typed binding), and `Appender` bulk row writer.
- **`db.DbConn` adapter**: `DuckDbConn` plugs directly into `lin-community/db` unified queries and transactions.
- **Strict validation & limits**: path NUL/control rejection, SQL size & NUL guards, identifier regex validation (`^[A-Za-z_][A-Za-z0-9_]{0,127}$`), 1-based bind index checks, and result row/column/cell budgets.

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`):

| Benchmark | `0.1.4` Median | B/op / allocs |
| :--- | ---: | ---: |
| `BenchCandidateLibraryPaths` | `710.1 ns` | `225 B / 4a` |
| `BenchCandidateLibraryPathsOverride` | `641.8 ns` | `224 B / 4a` |
| `BenchValidateSqlAndIdentifier` | `88.1 ns` | `0 B / 0a` |
| `BenchValueRoundTripDb` | `20.6 ns` | `0 B / 0a` |
| `BenchDuckDbTypeName` | `7.1 ns` | `0 B / 0a` |
