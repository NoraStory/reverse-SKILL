---
name: Rust逆向
description: Rust 二进制逆向（含 Android/iOS 上用 Rust 编写的 so/dylib，2026-12：符号特征、rustfilt、IDA 9.x Rust 插件、Ghidra Rust 分析器、微软 RIFT）。当 native 库由 Rust 编译（出现 _R 开头的符号、core::panicking、/rustc/ 路径、alloc::raw_vec 等），反编译结果满是 Result/Option/panic 包装难以阅读，或需要识别 Rust 版本与 std 库函数时使用。
---

# Rust 逆向

## 一、识别 Rust 二进制
- 字符串：`/rustc/<commit-hash>/library/core/src/...`、`panicked at`、`called \`Option::unwrap()\` on a \`None\` value`、`.rs` 源文件名、`rustc version 1.xx.x (<hash> <date>)`
- 符号：v0 mangling 以 `_R` 开头（Rust 1.7x 起默认），或 legacy `_ZN...`（`_ZN4core3fmt...`）
- 常见运行时符号：`__rust_alloc` / `__rust_dealloc`、`core::ptr::drop_in_place`、`alloc::raw_vec`、`core::result::unwrap_failed`
- 最新稳定版 Rust 1.100.x（2026-11）；Android 上常见 `lib*_lib.so`、`libstd-<hash>.so`

## 二、demangle
```bash
# rustfilt 0.2.2（2026-11）
rustfilt < symbols.txt
```
- **IDA**：内置 Rust 插件（默认调用 `librustdemangle`，可换库，`-Orust:on|off`）；9.1 起自动识别 Rust 版本并生成版本专属 FLIRT 签名，9.5 改进 Rust 反编译输出
- **Ghidra**：Auto Analysis 勾选 Rust 分析器（Rust String Analyzer + demangler，12.1 起为官方 demangler 的移植）

## 三、反编译结果阅读要点
- `Result<T, E>` / `Option<T>` 是普通结构体（判别 tag + payload）；错误分支往往通向 `core::result::unwrap_failed` / `core::option::expect_failed`，**定位这两个函数的调用点就能找到错误处理与业务判断**
- panic 会带源码位置（文件/行/列）——即使符号被 strip，也能从 panic 字符串推断函数语义
- 泛型单态化导致大量相似函数；`core::fmt::Arguments`、`<&str>::fmt` 调用链是日志/格式化点，常能顺藤摸到业务数据
- 内存布局：`&str` = (ptr, len)，`String` / `Vec<u8>` = (ptr, cap, len)，`Vec<T>` 同理；切片是 fat pointer
- 字符串字面量**不以 `\0` 结尾**，长度由编译期常量给出，`strings` 能提取但引用方式与 C 不同

## 四、工具链
| 工具 | 用途 |
|---|---|
| **RIFT**（微软，需 IDA ≥ 9.0） | Static Analyzer 导出 rustc commit → Generator 下载对应工具链生成版本专属 FLIRT → Diff Applier 回填 Diaphora 结果，自动命名 std 库函数 |
| IDA Rust 插件 / Ghidra Rust 分析器 | demangle + 库函数识别 |
| rustfilt | 命令行批量 demangle |
| Diaphora / BinDiff | 与已知 Rust 库做函数级对比 |

## 五、工作流
1. `strings` 确认 Rust 与版本（`rustc version ...`）
2. demangle 全部符号（IDA/Ghidra 自动，或 rustfilt 批量）
3. 用 RIFT / FLIRT 识别 std 库函数，去掉运行时噪声
4. 从 panic location、错误字符串、日志格式化点定位业务函数，再逐个阅读
5. Android 上动态验证：Frida 按导出符号名 hook（demangle 后的名字），或用 `Stalker` 跟踪（见 `Frida脚本集`）

## 边界
用于自有/授权样本的静态分析、恶意软件分析、兼容性研究与学习。
