---
name: iOS越狱与注入
description: iOS 越狱环境选型与动态注入（2026-12：Dopamine 3.x / palera1n / TrollStore、rootless、Frida 部署、tweak 注入）。当需要在 iPhone 上搭建逆向环境、选择越狱方案、部署 frida-server、注入 frida-gadget 或 tweak、处理注入冲突时使用。砸壳见「iOS脱壳」技能。
---

# iOS 越狱与注入

## 一、先按设备/系统选方案

| 设备 / 系统 | 推荐 | 说明 |
|---|---|---|
| A14–A17 / M1–M2，iOS 15.0–17.3.1 | **Dopamine 3.x** | rootless 半越狱（重启后需重新越狱），Procursus bootstrap + ElleKit |
| A8–A13，iOS 15.0–18.7.1 | **Dopamine 3.x** | 同上 |
| A12/A13，iOS 26.0–26.0.1 | Dopamine 3.x | 3.0 起支持，稳定性自行评估 |
| A8–A11 / T2，任意 iOS 15+ | **palera1n** | checkm8 引导型 |
| iOS 14.0–17.0，仅需要永久签名安装 IPA | **TrollStore** | 不是越狱；可配合 TrollFools 注入 tweak/gadget |
| A14+ 且 iOS ≥17.4 | 无公开越狱 | SPTM 限制；可考虑重签 + Developer Disk Image 的非越狱 Frida 路线 |

截至 2026-12：Serotonin、KFD、landa 已停更或受限于已修复漏洞，只对旧系统有意义。

## 二、rootless 越狱要点
- Dopamine / palera1n 新版均为 **rootless**：文件系统前缀 `/var/jb/`，tweak 安装到 `/var/jb/Library/MobileSubstrate/DynamicLibraries/`（ElleKit 兼容该路径）
- 包管理器 Sileo / Zebra；注入框架 **ElleKit**（提供 Substrate/libhooker 兼容 API）
- **Choicy** 可按 App 禁用 tweak 注入，是排查“Frida 与 tweak 冲突导致进程退出”的首选工具
- SSH 工具用 Procursus 的 OpenSSH；默认账户 mobile/alpine（建议改密码）

## 三、Frida 部署

### 越狱设备
1. Sileo 添加源 `https://build.frida.re`，安装 **Frida**
2. 主机 `pip install frida-tools`，主版本与设备端一致
3. 验证：`frida-ps -U`（USB）或 `frida-ps -H <ip>`
4. iOS 26 及以上需 Frida ≥ 17.19（Dopamine 3.0.10 起暴露 hookd 内存 hook API）

### 非越狱设备
1. 用 `get-task-allow` 重签 IPA 并安装（Sideloadly / AltStore / Xcode 免费 provisioning）
2. 挂载对应版本的 Developer Disk Image（iOS 17 走 personalized DDI）
3. Frida 12.7.12+ 会自动向带 `get-task-allow` 的 App 注入 Gadget，可直接 `frida -U -f <bundle_id>`

### TrollStore 设备
- 用 **TrollFools** 向已安装的 IPA 原地注入 frida-gadget 或 tweak（支持范围随 TrollStore：≤ iOS 17.0）

## 四、Frida 17 在 iOS 上的变化
- ObjC / Swift bridge 不再内置于 GumJS：REPL 与 `frida-trace` 仍可直接用 `ObjC`；**Gadget / Python `create_script` / frida-compile agent** 必须 `import ObjC from 'frida-objc-bridge'`（Swift 用 `frida-swift-bridge`）并用 frida-compile 打包
- 静态 `Module.findExportByName` / `findBaseAddress` 等已移除，改用 `Process.getModuleByName().getExportByName()` / `.base`（详见 `Frida逆向` 技能）

## 五、写 tweak（需要时）
- 构建系统 **Theos**：rootless 已内建，设置 `THEOS_PACKAGE_SCHEME=rootless`，安装前缀 `/var/jb/`，安装名用 `@rpath`
- 新项目模板：`nic.pl` 选 iphone/tweak
- 调试：`make package install`，设备上用 `oslog` / `NSLog` 看 Console

## 六、越狱/注入检测的应对思路
- 先用 Choicy 排除无关 tweak，确认是不是注入冲突
- 检测面常见：`/var/jb`、`/Applications/Cydia.app`、`fork()`、`statfs`、越狱相关 URL scheme、可疑 dylib（Frida/gadget/loading）
- 应对：按检测点逐个 hook（文件路径、canOpenURL、dyld 列表）；通用隐藏插件在新系统上经常失效，需要实测

## 边界
用于自有设备的安全研究、App 兼容性测试、学习越狱与注入原理。不协助攻击他人设备、绕过他人系统的安全控制、盗版或侵权。
