---
name: Flutter逆向
description: Flutter 应用逆向专项（2026-12 更新：Blutter 静态分析、reFlutter 动态 dump、Dart AOT 快照结构、Frida hook 与 SSL 绕过）。当分析 Flutter 引擎打包的 Android/iOS App（识别标志：libflutter.so、libapp.so、assets/flutter_assets/、kernel_blob.bin）需要分析 Dart 逻辑、恢复类名/函数偏移、dump 快照、动态 hook 时使用。只需抓包时可直接看「Flutter应用逆向」技能。
---

# Flutter 应用逆向（深度分析）

## 一、识别 Flutter App 与运行模式
- `lib/*/libflutter.so`：引擎本体（含 Dart VM + BoringSSL）
- `lib/*/libapp.so`：**Dart 业务代码的 AOT 快照**（release/profile 模式）
- `assets/flutter_assets/`
- `assets/flutter_assets/kernel_blob.bin`：只有 **debug 模式**才有，是 Dart 内核字节码，可直接用 `dart` 工具链或字符串分析；没有它说明是 release AOT

## 二、核心难点（决定工具选择）
1. **Dart AOT 快照没有稳定格式**：每个 Dart 版本的 cluster 索引、ObjectPool 布局都会变（Dart VM 源码的 MD5 就是版本标识），任何解析器都必须按检测到的 Dart 版本重建/重编译。所以“一个通吃所有版本的 Flutter 反编译器”不存在，工具滞后是常态。
2. **Flutter 不走系统代理**：自带 BoringSSL，忽略系统证书与代理设置；Flutter 3.27 起引擎移除了硬编码代理 IP，**设备侧配置代理即可生效**（旧版需 reFlutter patch）。
3. **release 引擎是 strip 过的**：`libflutter.so` 没有导出符号，hook 内部函数要靠 pattern scan。

## 三、静态分析 libapp.so：Blutter（首选）
仓库：https://github.com/worawit/blutter（无语义版本，main 分支持续跟进新 Dart 版本）

```bash
git clone https://github.com/worawit/blutter
python3 blutter.py path/to/apk/lib/arm64-v8a out_dir
# 需要 g++ >= 13 或 Clang >= 16；首次运行会下载对应版本的 Dart SDK 源码并编译，耗时较长
```
- 输入目录必须同时含 `libapp.so` 与 `libflutter.so`（只支持 Android arm64；其它架构先看 reFlutter）
- 脚本会打印识别到的 **Dart version / Snapshot hash / flags**，先确认版本再信结果
- 产出：
  | 文件 | 用途 |
  |---|---|
  | `asm/` | 带 Dart 类名/函数名的反汇编，可直接阅读或在 IDA/Ghidra 里作命名参考 |
  | `blutter_fridida.js` | Frida 辅助：Dart 函数偏移、对象池读取、hook 辅助函数 |
  | `pp.txt` / `objs.txt` | Object Pool 与对象信息（常量、字符串、关键数据） |
- 支持 Dart 2.15+；compressed-pointers 变体会影响二进制布局，Blutter 用 `_no-compressed-ptrs` 后缀区分输出

其它工具的现实状态：**Doldrums**、**Darter** 基于旧 dart-sdk，README 自述已过时，对现代快照基本不可用；`r2flutter`（radare2 插件）可用于 ObjectPool/字符串分类；`flutter-spy` 只做浅层信息提取。

## 四、动态 dump 快照：reFlutter
仓库：https://github.com/Impact-I/reFlutter（0.9.8，活跃）

```bash
pip install reflutter
reflutter your_app.apk      # 按提示选择：traffic interception（抓包）或 snapshot dump
# 输出 release.RE.apk → 重签名安装（配合「签名绕过」技能）
```
- 覆盖范围以仓库的 `enginehash.csv` 为准（Android arm64/arm32/x64，x64 需 Flutter ≥3.41；iOS arm64）
- **dump 模式**：运行 App 后从 `/data/data/<pkg>/dump.dart` 拉取；用 `dump2disasm.py` 生成 IDA/Ghidra 命名脚本。注意 dump 中的偏移相对 **instructions image**（新引擎导出 `_kDartSnapshotText`，旧为 `_kDartIsolateSnapshotInstructions`），**不是** ELF 基址。
- 包含 Shorebird 运行时 dump 能力
- **Android 15/16 上动态分析必须用 frida-server 17.x**（16.x 会导致 system_server 崩溃）

## 五、Frida 动态 hook
- 函数偏移来源：Blutter 的 `asm/` 输出；加载 `blutter_fridida.js` 后可按名字取地址
- **SSL pinning 绕过**（release 引擎无符号）：
  1. 首选社区脚本 `httptoolkit/frida-interception-and-unpinning`（含 Flutter 支持，跟进 Frida 17.30+ TLS hook 变化）
  2. 自己写：对 `libflutter.so` 做 pattern scan 定位 `ssl_crypto_x509_session_verify_cert_chain`，把校验结果改为 0（SensePost 2025 方案）；有符号的引擎可直接按符号 hook
- Frida 17 API 注意：`Module.findBaseAddress` 已移除，用 `Process.getModuleByName('libapp.so').base`；脚本跑在 Gadget 里需 `frida-compile`（见 `Frida逆向` 技能）

## 六、改逻辑
- 定位到 `libapp.so` 中的关键函数（Blutter 给出的地址）→ 在 IDA/Ghidra 里 patch 汇编（配合 `逆向补丁技术`），重打包重签
- 或 Frida 按偏移 hook，运行时改返回值
- Dart 层字符串/常量多在 Object Pool，改常量优先在 `pp.txt` 里定位再 patch

## 七、边界
用于自有 App、已授权渗透测试、接口联调、学习 Flutter 原理。不协助未授权攻击、侵权或牟利。
