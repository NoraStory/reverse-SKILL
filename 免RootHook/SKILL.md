---
name: 免RootHook
description: 免 Root Hook 注入专项（2026-12 更新，供安全研究/自有应用分析）。当设备没 Root 又想动态 hook、修改应用行为时使用——LSPatch 把 Xposed 模块寄生进目标 APK、Frida Gadget 内嵌（含 Frida 17 注意事项）、Shizuku 提供 ADB 特权、虚拟化容器。适合无 root 环境的动态分析。
---

# 免 Root Hook 注入

没 Root 也能动态 hook 的几套方案，按场景选。

## 一、方案总览（按易用度）

| 方案 | 原理 | 适合 | 2026-12 状态 |
|---|---|---|---|
| **LSPatch** | 把 Xposed 模块 + LSPosed 框架寄生进目标 APK，重打包 | 已有 Xposed 模块、想免 root 用 | 上游随 LSPosed 原版停滞，用社区维护分支并自行验证 |
| **Frida Gadget** | 把 frida-gadget.so 内嵌进 APK，随 App 启动 | 想用 Frida 脚本但设备没 root | Frida 17.x 活跃（脚本需 frida-compile 打包 bridge） |
| **Shizuku** | 通过无线调试/ADB 让普通 App 获得部分系统级 API 权限 | 用 App Manager / Hail 等工具做特权操作，**本身不是 hook 框架** | 13.6.0，支持 Android 16 QPR1；root 侧对应物 Sui 已停更 |
| **SimpleHook** | 在 App 里配置 hook 规则（改返回值/参数） | 简单改返回值/常量，不会写代码 | 见本技能第四节 |
| **虚拟化容器**（VirtualApp / BlackBox / VMOS 等） | 在宿主 App 内加载目标，实现 hook | 老系统、老 App | VirtualApp、BlackBox 已停更；VMOS Pro 称支持 Android 14/15 宿主，Android 16 未见验证 |

> 环境提醒：Android 16 的**高级保护模式**会禁止旁加载；Android 16 QPR2 起的**开发者验证**在部分地区强制，但 **ADB 安装目前仍是官方豁免通道**——逆向流程优先走 `adb install`。

## 二、LSPatch（Xposed 模块免 root 化）

最实用——把你写的 Xposed 模块（配合 `Xposed模块构建` 技能生成）用 LSPatch 打进目标 APK：

1. 准备：目标 APK + 你的 Xposed 模块 APK
2. 用 LSPatch（manager 模式或 jar 命令行）：`java -jar lspatch.jar 目标.apk -m 模块.apk -l 2`
3. 产出寄生版 APK，装上即生效（模块随目标启动被加载）
4. 注意：本地模式(-l 2 集成模块) vs manager 模式(需装 LSPatch manager App 管理)
5. 重打包后签名变化 → 目标 App 若有签名校验需配合 `签名绕过` 技能

## 三、Frida Gadget 内嵌（免 root 用 Frida）

设备没 root 时让 Frida 脚本也能跑：

1. 解包目标 APK，把 `frida-gadget.so`（对应 abi，版本与主机 frida 一致）放进 `lib/arm64-v8a/`
2. 在入口 Activity 的 smali 或 native 库里加载它（`System.loadLibrary("gadget")`），或改 Application 让它最早加载
3. 配置文件在 Android 下命名为 **`libgadget.config.so`**，放在 APK 内并随 `extractNativeLibs` 解压，常用字段：`on_load: wait|resume`、`runtime: qjs|v8`、`interaction`（`listen` 监听端口 / `script` 直接加载脚本）
4. 重签打包（配合 `签名绕过` 过签名校验）
5. 装上后 gadget 会加载你的 JS 脚本

省事做法：`objection patchapk -s app.apk`（objection ≥ 1.12.5 已适配 Frida 17）自动注入 gadget 并重签。

**Frida 17 注意**：Gadget 加载的脚本里 `Java`/`ObjC` 不再是全局对象，脚本必须 `import Java from 'frida-java-bridge'` 并用 `frida-compile` 打包；`Module.findExportByName` 等旧 API 已移除。详见 `Frida逆向` 技能。

## 四、SimpleHook（零代码改返回值）

适合不写代码只想改个返回值/开关：
1. 装 SimpleHook（免 root 版），选目标 App
2. 搜方法（如 `isVip`），配置 hook 返回固定值
3. 部分场景需把配置转成模块（见下）

### SimpleHook 配置转 Xposed 模块（无 root 用户）

SimpleHook 导出的 hook 配置可以转成独立 hook 模块，配合 LSPatch 免 root 应用——适合把调试好的 hook 固化下来分发/长期用。配置生成方法见 `SimpleHook配置生成技能包`。

## 五、选择建议
- 只改个返回值/常量 → **SimpleHook** 最快
- 有现成 Xposed 模块 → **LSPatch** 寄生
- 要跑复杂 Frida 脚本 → **Frida Gadget** 内嵌
- 只是需要 ADB 级权限的工具操作（冻结应用、改设置）→ **Shizuku**
- 复杂动态分析且能 root → 直接 root + Zygisk + Vector(LSPosed) / frida-server 最强（见 `Root方案与隐藏`、`Frida脚本集`）

## 边界
用于自有 App / 已授权样本的动态分析、调试、学习 hook 原理、无 root 环境研究。不协助未授权攻击、破解付费、侵权。
