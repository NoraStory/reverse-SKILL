---
name: Root方案与隐藏
description: Android Root 方案选型与 Root/Frida 痕迹隐藏（2026-12：Magisk 31、KernelSU / KernelSU-Next、APatch、Zygisk Next/ReZygisk/NeoZygisk、Vector(LSPosed)、Shamiko、susfs、TrickyStore）。当需要给设备/模拟器搭建 root 环境、选择 Magisk 还是 KernelSU/APatch、让 Xposed 模块在 KernelSU 上运行、隐藏 root 与 frida 以通过 App 检测时使用。免 root 方案见「免RootHook」技能。
---

# Root 方案与隐藏

## 一、Root 方案选型（截至 2026-12）

| 方案 | 最新版本 | 原理 | 适合 | 注意 |
|---|---|---|---|---|
| **Magisk** | v31.1（2026-10） | 修改 boot 镜像 + Zygisk 内置 | 通用；模拟器（google_apis / AOSP 镜像可 `adb root`，带 Play 的镜像不可 root） | 31.1 起移除“隐藏 Magisk App”与交互式 su 弹窗：**su 权限必须在 Superuser 页预授权**；配置完建议直接卸载 Magisk App。Kitsune 分支原仓库已不可访问，社区分支续更 |
| **KernelSU** | v3.3.1（2026-10） | 内核态 su（需支持 GKI 或自行编译内核） | 设备内核受支持时首选，模块化 | 不内置 Zygisk，需配 Zygisk 实现 |
| **KernelSU-Next** | v3.4.2（2026-10） | KernelSU 分支 | 需要集成 susfs LKM 的场景 | — |
| **APatch** | 11289（2026-11） | 直接 patch 内核 + KPM 内核模块 | 不想换内核又想内核级能力 | KPM 适配仍有问题，按设备实测 |

**模拟器提示**：需要 `adb root` 用 AOSP 或 "Google APIs" 镜像；带 Google Play 的镜像为 release 签名无法 root。

## 二、Zygisk 实现（LSPosed/Vector、Shamiko 等模块依赖）

| 实现 | 版本 | 说明 |
|---|---|---|
| Magisk 内置 Zygisk | 随 Magisk | Magisk 用户直接开启 |
| **Zygisk Next** | 1.5.3（2026-11） | KernelSU / APatch 上使用 |
| ReZygisk | 1.0.0（2026-05） | 已移除对 Kitsune/Alpha 的支持 |
| NeoZygisk | 2.4（2026-08） | JingMatrix 维护 |

## 三、Xposed 实现

| 实现 | 状态 |
|---|---|
| 原版 LSPosed | 停滞在 v1.9.2（2023-10），README 仅到 Android 14 |
| **Vector**（原 JingMatrix/LSPosed） | v2.2（2026-08），支持 Android 8.1–17 Beta；v2.1 起引入新的 libxposed API（破坏性变更），经典 `IXposedHookLoadPackage` API 仍兼容 |

模块开发见 `Xposed模块构建` 技能。

## 四、隐藏：让 App 检测不到 root / Zygisk / Frida

| 模块 | 版本/状态 | 作用 |
|---|---|---|
| **Shamiko** | 1.2.5（2025-06，低频） | DenyList 之外提供 root 隐藏；修复过 Frida 兼容与 16K page 问题 |
| **Zygisk Assistant** | 2.1.4 | 隐藏 Zygisk 注入痕迹 |
| **susfs** | 独立 tag 停更（2024-11），已并入 KernelSU-Next / APatch | 内核级隐藏（挂载、文件属性、进程等） |
| **TrickyStore** | 1.4.1（闭源，2025-11）；社区 TrickyStoreOSS 3.1.0 | 伪造 Key Attestation（keybox），用于提升 Play Integrity 判定 |
| **PlayIntegrityFork** | v19（2026-11） | 自定义 ROM 上修复 GMS 的 Play Integrity；Google 持续新增校验，部分设备仅特定指纹可过 |

### 常见检测面与对策
- `su` 二进制 / `which su` / `Build.TAGS` 含 test-keys → Shamiko/susfs + Magisk DenyList（或 KernelSU 的 umount 模块）
- `/proc/self/maps` 出现 frida-agent、`frida-server` 端口（27042）、`re.frida.server` 等 → 改 frida-server 文件名与端口、用 Gadget 注入、或 ZygiskFrida 类方案；注意 App 可能直接走 syscall 读文件（见 `SVC指令追踪`）
- Zygisk 注入痕迹（`libzygisk`、注入的 so 名）→ Zygisk Assistant
- Play Integrity / Key Attestation → `PlayIntegrity绕过` 技能

## 五、搭建工作流
1. 确定设备/模拟器与可用的 root 方案 → 刷入或 `adb root`
2. Magisk 用户开 Zygisk；KernelSU/APatch 用户装 Zygisk Next（或 ReZygisk/NeoZygisk）
3. 装 **Vector**（或仍在维护的 LSPosed 分支）→ 装 Xposed 模块 → 在管理器里勾选作用域
4. 装 Shamiko / Zygisk Assistant（需要时 susfs），把目标 App 加入 DenyList
5. 验证：`frida-ps -U` 正常、目标 App 不闪退；再跑一遍检测 App（如各类 root 检测工具）确认隐藏效果
6. Magisk 31.1+：su 权限先在 Superuser 页预授权，再做隐藏

## 边界
用于自有设备的安全研究、兼容性测试、隐私保护与反检测机制学习。不协助绕过他人系统的安全控制去实施侵害、盗版或欺诈。
