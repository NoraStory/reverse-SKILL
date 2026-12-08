---
name: Go逆向
description: Go 二进制逆向（含 gomobile 编译的 Android so / libgojni.so，2026-12：Go 1.26 pclntab 变化、redress、Ghidra/IDA Go 分析器、GoReSym 已归档）。当 native so 或可执行文件由 Go 编译（出现 runtime.goexit、go.buildid、.gopclntab magic F1 FF FF FF），符号被 strip 需要恢复函数名/类型/源码行，或需要分析 goroutine 与 cgo 边界时使用。
---

# Go 逆向

## 一、识别 Go 二进制
- 字符串/符号：`runtime.goexit`、`runtime.gopanic`、`runtime.mallocgc`、`runtime.newproc`、`go.buildid`、`Go build ID`、`runtime/`
- 节：`.gopclntab`（magic `F1 FF FF FF`，自 Go 1.20 起不变）、`.go.buildinfo`
- Android：gomobile 产物常见 `libgojni.so` 并导出 `ANativeActivity_onCreate`

## 二、版本差异（直接决定工具能否用）

| Go 版本 | 变化 |
|---|---|
| 1.20+ | pclntab magic 改为 `0xFFFFFFF1` |
| 1.25（2025-08） | 默认生成 DWARF5，影响依赖 DWARF 的旧脚本 |
| 1.26（2026-02） | `moduledata` 移入独立 `.go.module` 节；`pcHeader.textStart` **恒为 0**；`.gopclntab` 不再含重定位并从 relro 迁到 rodata；`.gosymtab` 删除 → 依赖 `textStart` 定位 pclntab 的旧脚本会失效，需按节名/特征码扫描 |

## 三、恢复符号与类型
| 工具 | 状态 | 说明 |
|---|---|---|
| **redress** | 活跃（1.2.103，2026-11） | 对 stripped Go 二进制提取包/函数/类型/源码行信息，参数以 `--help` 为准 |
| GoReSym（mandiant） | **已归档**，解析支持到 Go 1.24 | `GoReSym -t -d -p target.so > syms.json`，Go 1.26 样本可能失败 |
| Ghidra Go 分析器 | 11.4+ 支持闭包/泛型、按 API 快照套核心库签名；12.1 可处理部分混淆、支持 Windows 下 Go DLL | Auto Analysis 勾选即可 |
| IDA Golang 插件 | 9.2+ 完整支持 Go 栈式 ABI、识别 `runtime.convT`/`duffcopy`/`duffzero`/`growslice` 惯用法、字符串池解析 | 需提供 Go 版本/类型信息 |

## 四、阅读要点
- 两套调用约定：`abiinternal`（寄存器传参，Go 1.17+ 默认）与 `abi0`（栈传参，runtime/汇编），反编译器需要 Go 感知才能正确显示参数
- 数据结构：string = (ptr, len)；slice = (ptr, len, cap)；interface = (type ptr, data ptr)
- goroutine 由 `runtime.newproc` 创建；`gopanic` / `recover` 对应 defer/recover 逻辑
- 运行时噪声函数（`mallocgc`、`growslice`、`convT*`、`duffcopy`）大量出现，先识别并折叠，再读业务函数

## 五、Android 上的边界 hook
- 导出函数通常是 cgo 导出的 `Java_xxx` 或 gomobile 生成的 `Java_go_...`，Frida 直接按导出名 hook 即可（见 `Frida脚本集`）
- 需要内部函数时，用 redress / 分析器恢复的名字到 Ghidra/IDA 中定位，再按偏移 hook

## 六、工作流
1. strings 确认 Go 与版本（`go.buildid` / `runtime.` 符号）
2. 选工具：redress（首选）或 Ghidra/IDA 的 Go 分析器
3. 恢复包/函数/类型 → 导入反编译器
4. 从导出 JNI 函数或 HTTP handler 入手阅读业务逻辑
5. 动态验证用 Frida 按名 hook 导出函数

## 边界
用于自有/授权样本的静态分析、恶意软件分析、兼容性研究与学习。
