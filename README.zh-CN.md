# duckdb

[English](README.md) | 简体中文

基于 `dynload >=0.1.7` 动态加载的 Lin 语言 DuckDB C API 绑定库（编译期无 C 链接依赖），并提供 `db.DbConn` 统一适配。

> **说明（`(ffi)` 包）**：运行时需本机安装 `libduckdb`（或设置环境变量 `LIN_DUCKDB_LIB` 指向动态库路径）。未安装 `libduckdb` 时，无头单测与基准仍 100% 正常运行通过。

## 安装

```toml
[dependencies]
"lin-community/duckdb" = "0.1.4"
```

要求 Lin `>=0.22.0`。

## 核心特性

- **统一 `dynload >=0.1.7` 加载器**：基于 `dynload.SafeRegistry` 并发安全加载，支持 `LIN_DUCKDB_LIB` 覆盖与三平台默认路径解析（`libduckdb.dylib` / `libduckdb.so` / `duckdb.dll`），零手写 `dlopen`/`LoadLibrary`、零 `std.alloc`。
- **完整 C API 封装**：`Database`（`:memory:` / 文件库）、`Connection`（查询/执行/事务）、`PreparedStatement`（1-based 类型化参数绑定）与 `Appender` 批量写入。
- **`db.DbConn` 适配**：`DuckDbConn` 无缝接入 `lin-community/db` 统一查询与事务接口。
- **严格校验与资源预算**：路径/SQL NUL 与控制字节拦截、Appender 标识符白名单校验、1-based 绑定下标越界校验与结果集行列/单元格大小预算。

## 基准测试

实测环境：Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`）：

| 基准项 | `0.1.4` 中位数 | 内存 / 分配 |
| :--- | ---: | ---: |
| `BenchCandidateLibraryPaths` | `710.1 ns` | `225 B / 4a` |
| `BenchCandidateLibraryPathsOverride` | `641.8 ns` | `224 B / 4a` |
| `BenchValidateSqlAndIdentifier` | `88.1 ns` | `0 B / 0a` |
| `BenchValueRoundTripDb` | `20.6 ns` | `0 B / 0a` |
| `BenchDuckDbTypeName` | `7.1 ns` | `0 B / 0a` |
