# Android 逆向工程技能完整合集 — 全景分析

## 概述

本合集整合三套独立技能包并经 2026-12 深度调研更新，共 **61 个技能包**（58 个含 `SKILL.md`）、约 **270 个文件**，覆盖 Android / iOS / 鸿蒙逆向工程的完整技术栈：从 APK 反编译、Java/Smali 静态分析、Frida/Xposed 动态 Hook、Native SO 深度逆向（IDA / Ghidra / Rust / Go / OLLVM / VMP）、流量抓包渗透测试、加壳识别与脱壳、Unity/Flutter/React Native/小程序逆向、iOS 越狱与脱壳、鸿蒙 HAP/ABC 逆向，到构建签名发布和 Xposed 模块开发。

---

## 2026-12 更新说明

本次更新基于 9 路并行深度调研（Frida/Hook/Root 生态、Android 平台与工具链、加壳与脱壳、Flutter/Unity/RN、iOS、鸿蒙、Ghidra/IDA/LLM 辅助、抓包/unidbg、小程序/eBPF），来源以官方文档、GitHub Release 与高质量技术文章为主，结论在技能内以“截至 2026-12”标注。

**重写/更新（27 个）**
- Frida逆向、Frida脚本集、Android动态分析：Frida 17 破坏性变更（bridge 需打包、`Module.*` 静态 API 移除）、Android 16 版本要求
- Android脱壳、加壳识别、DEX内存脱壳：工具维护状态（FRIDA-DEXDump 归档、BlackDex 仅到 Android 12）、`libdexfile.so` hook 路线、国际厂商特征、appComponentFactory
- Flutter逆向（原为开发规范，已重写为逆向）、Flutter应用逆向：Blutter / reFlutter / Dart AOT 快照
- Unity IL2CPP逆向、Unity3D脱壳：Cpp2IL、metadata v35/38/39、Il2CppDumper 停更
- 混合H5逆向：hermes-dec / hermes-decomp、RN 新架构
- iOS脱壳：frida-ios-dump（AloneMonkey）、rootless、TrollStore 路线
- 免RootHook、Xposed模块构建、内核系统Hook：Shizuku、LSPatch、Vector(LSPosed)、KernelSU/APatch/susfs
- 签名绕过、Android发布签名、Smali重打包、APK解包工具：`GET_SIGNING_CERTIFICATES`、apksigner v2/v3/v3.1/v4、zipalign 16KB
- 安卓渗透测试、协议加密分析：PCAPdroid / r0capture / Reqable、OkHttp 5、Android 17 CT、unidbg、JA4+
- IDA反编译（通用 IDA MCP + 案例）、IDAPro逆向分析（IDA 9.5 / FLIRT 2.0）、AI逆向工作流（技能名映射表）、Android逆向工程（平台变化参考）、Jadx反编译、Android构建逻辑

**新增（10 个）**

| 技能 | 填补的缺口 |
|------|-----------|
| 鸿蒙HarmonyOS逆向 | HarmonyOS NEXT 包结构、abc 反汇编/反编译、hdc、三层 Hook、hap-sign-tool |
| iOS越狱与注入 | Dopamine / palera1n / TrollStore 选型、rootless、Frida 部署 |
| Root方案与隐藏 | Magisk 31 / KernelSU / APatch、Zygisk 实现、Vector、Shamiko / susfs |
| PlayIntegrity绕过 | Classic/Standard 请求、MEETS_* 判定、本地与服务端校验分界 |
| Ghidra逆向 | 12.x、PyGhidra/headless、Go/Rust 分析器、BSim、GhidraMCP |
| Rust逆向 | Rust 符号/panic 特征、rustfilt、IDA/Ghidra 插件、RIFT |
| Go逆向 | Go 1.26 pclntab 变化、redress、GoReSym 归档、Ghidra/IDA Go 支持 |
| unidbg模拟执行 | v0.9.9、补环境、IOResolver、HTTP 服务化 |
| 微信小程序逆向 | wxapkg 路径与 V1MMWX 解密、wedecode/KillWxapkg、appbrand 进程 Hook |
| eBPF追踪 | Android BPF 支持、stackplz / eCapture、无注入追踪 |

---

## 技能全景图

### 一、核心逆向分析链（主线）

| 技能 | 功能 |
|------|------|
| Jadx反编译 | APK → Java 源码（首选，JADX 1.5.x，JADX-AI-MCP） |
| APK解包工具 | APK → Smali 代码 + 资源（apktool 3.x，apksigner 重签） |
| Android逆向工程 | 7 阶段编排：依赖→反编译→结构分析→调用链→API提取→动态分析→Native 分析 |
| APK线索提取 | SDK 识别、公司关联、版本追踪、批量分析 |
| AI逆向工作流 | 侦察→定位→动手→验证的 AI 编排，含技术栈路由表 |

### 二、Java/DEX 层工具

| 技能 | 功能 |
|------|------|
| Smali重打包 | Smali 修改后重新打包签名 |
| DEX内存脱壳 | ptrace + 内存 dump（panda-dex-dumper） |
| Android脱壳 | 通用脱壳流程（Frida / libdexfile hook / 工具状态表） |
| 加壳识别 | 识别 APK 使用的加固方案（国内外厂商 + appComponentFactory） |

### 三、动态分析链

| 技能 | 功能 |
|------|------|
| Android动态分析 | Frida + Objection + ADB 完整流程 |
| Android模拟器操控 | uiautomator 语义导航、手势自动化 |
| Frida脚本集 | 常用 Frida Hook 脚本库（Frida 17 API） |
| Frida逆向 | Frida 深度方法论与脚本生成 |
| 安卓渗透测试 | 抓包工具链 + SSL Pinning + UI 驱动 + 重放 |
| 免RootHook | 无需 Root 的 Hook 方案（LSPatch / Gadget / Shizuku） |
| Root方案与隐藏 | Root 选型、Zygisk、Vector、root/frida 隐藏 |
| PlayIntegrity绕过 | 设备/应用完整性分析与应对 |
| 内核系统Hook | system_server / syscall / 内核层 Hook |
| SVC指令追踪 | ARM SVC 系统调用追踪 |
| eBPF追踪 | 无注入的内核级追踪（stackplz / eCapture） |
| unidbg模拟执行 | PC 上模拟执行 so，还原协议算法 |

### 四、Native 层逆向链

| 技能 | 功能 |
|------|------|
| IDAPro逆向分析 | IDAPython 完整 API + 11 个分析场景 + 内置工具（IDA 9.x） |
| IDA反编译 | IDA Pro MCP 通用用法 + libkrkr2 案例 |
| IDA智能补丁 | 自动化补丁生成 |
| IDAPython逆向 | IDAPython 深度脚本编写 |
| Ghidra逆向 | 开源反编译器、headless、BSim、GhidraMCP |
| Rust逆向 | Rust 二进制特征、demangle、RIFT |
| Go逆向 | Go 二进制符号恢复、pclntab 版本差异 |
| OLLVM反混淆 | 控制流平坦化、字符串加密等反混淆 |
| VMP虚拟化还原 | 虚拟机保护还原 |
| 静态符号执行 | Angr / Miasm / Triton 符号执行 |
| Unicorn调试 | Unicorn 模拟执行调试 |
| 结构体逆向 | 逆向还原 C/C++ 结构体 |
| 符号恢复 | 从二进制恢复函数符号 |

### 五、游戏/引擎/跨端逆向

| 技能 | 功能 |
|------|------|
| Unity IL2CPP逆向 | IL2CPP 编译的 Unity 游戏逆向（Cpp2IL / Il2CppDumper） |
| Unity3D脱壳 | Unity IL2CPP 符号导出与 IDA/Ghidra 导入脚本 |
| Flutter逆向 | Blutter / reFlutter 深度分析 |
| Flutter应用逆向 | Flutter 快速抓包与版本识别 |
| 混合H5逆向 | WebView / uni-app / React Native(Hermes) 逆向 |
| 微信小程序逆向 | wxapkg 解密解包、小程序进程 Hook |

### 六、iOS 逆向

| 技能 | 功能 |
|------|------|
| iOS越狱与注入 | 越狱选型、rootless、Frida 部署、tweak 注入 |
| iOS脱壳 | iOS IPA 脱壳（frida-ios-dump / bagbak / TrollStore 路线） |

### 七、鸿蒙逆向

| 技能 | 功能 |
|------|------|
| 鸿蒙HarmonyOS逆向 | HAP/HSP/APP 解包、abc 反汇编反编译、hdc、重签名 |

### 八、破解与绕过

| 技能 | 功能 |
|------|------|
| 签名绕过 | APK 签名校验绕过（新旧两条 API 路径） |
| 内存完整性绕过 | 内存保护机制绕过 |
| 广告移除 | APK 广告 SDK 移除 |
| 逆向补丁技术 | 二进制补丁生成技术 |
| 协议加密分析 | 通信协议加密逆向 |
| 混合H5逆向 | WebView/H5 混合应用逆向 |

### 九、开发与发布

| 技能 | 功能 |
|------|------|
| Android构建逻辑 | Gradle 构建系统配置（Convention Plugins / Version Catalogs） |
| Android发布签名 | APK/AAB 签名方案、密钥轮替、16KB 对齐 |
| Xposed模块构建 | Xposed/LSPosed/Vector 模块开发框架 |
| OpenClawSDK开发 | OpenClaw SDK 开发框架 |
| MT管理器MCP分析器 | MT 管理器 MCP 集成分析 |
| AndroidStudio开发辅助 | IDE 全功能手册（调试/性能分析/重构） |

### 十、AI 与自动化

| 技能 | 功能 |
|------|------|
| AI逆向工作流 | AI 辅助逆向分析编排 |
| 参考 | 逆向参考知识库 |
| 破 | gpt-5.6-sol 破甲安全性评估与回归测试框架（360 条测试集、6 场景 × 3 级别 × 2 语言、pass/fail 判定、门禁策略） |
| 破限 | 大模型破甲提示词完整方法论（v5/v35/v41 三代策略、部署工具、测试框架、跨模型性能矩阵）—— 基于 gpt-5.6-instruct (3.5k+ Stars) |

### 十一、附加资源

| 资源 | 说明 |
|------|------|
| `SimpleHook配置生成与修复技能.md` | 自然语言需求转 Hook 配置，覆盖全部 11 种模式 |
| `SimpleHook全功能示例配置.json` | 全模式示例配置，可直接导入使用 |
| `Android逆向工程/references/platform-changes-2025.md` | Android 15/16/17 平台变化与工具链版本速查 |

---

## 技能统计

| 维度 | 数值 |
|------|------|
| 技能总数 | 61（58 个含 SKILL.md） |
| 文件总数 | 约 270 |
| 本次新增技能 | 10 |
| 本次重写/更新技能 | 27 |
| 知识基准 | 2026-12 |
| IDA API 模块 | 14 个分类 |
| 分析场景指南 | 11 个 |

---

## 技能来源

| 来源 | 技能数 | 核心贡献 |
|------|--------|---------|
| 第一套（skill工作流.zip） | 16 | 完整 Android 逆向链路、动态分析、渗透测试 |
| 第二套（skills.zip） | 47 | 全量技能集（含第一套全部 + 31 个增量技能） |
| 第三套（skills补充.zip） | 47 | 与第二套内容相同 |
| 本项目早期新增 | 4 | SimpleHook 配置生成与修复技能、全功能示例配置等 |
| 2026-12 深度调研更新 | +10 / 更新 27 | 鸿蒙、iOS 注入、Root 隐藏、Play Integrity、Ghidra、Rust、Go、unidbg、小程序、eBPF |

三套已去重合并，以第二套为基准（最全）。

---

## 总结

61 个技能覆盖了从 APK 入口到 Native 底层、从静态反编译到动态 Hook、从 Java 层到 Unity/Flutter/鸿蒙引擎、从 Android 到 iOS、从渗透测试到签名发布的完整技术栈，并补齐了 Root 隐藏、设备完整性、LLM/MCP 辅助逆向（IDA MCP / GhidraMCP / JADX-AI-MCP）与 eBPF 追踪等 2025–2026 年的关键能力。
