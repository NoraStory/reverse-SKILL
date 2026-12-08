---
name: iOS脱壳
description: 从越狱设备 dump 已解密的 iOS 应用二进制（砸壳），2026-12 更新：frida-ios-dump（AloneMonkey，适配 Frida 17）、rootless 越狱、TrollStore 路线、bagbak/dumpdecrypted 现状。当用户需要解密 iOS App、从设备导出 IPA、提取解密后的 Mach-O 做静态分析时使用。越狱环境与 Frida 部署见「iOS越狱与注入」技能。
---

# rev-ios-dump - iOS App Decryption（砸壳）

Dump decrypted iOS application binaries for security analysis and reverse engineering.

---

## Overview

App Store 分发的 iOS 应用带有 FairPlay DRM 加密。要做静态分析（IDA/Ghidra/Hopper），必须先在运行时把解密后的 Mach-O 从内存 dump 出来——俗称“砸壳”。本技能以 Frida 附加到运行进程 dump 为主，并给出替代路线。

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| 越狱设备（推荐）或可重签的环境 | 越狱选型见下表；非越狱走“重签 + Developer Disk Image”路线 |
| frida-server | 越狱设备在 Cydia/Sileo 添加 `https://build.frida.re` 源安装；rootless 越狱下二进制位于 `/var/jb/` 前缀下 |
| Python 3 + frida-tools | `pip install frida-tools`，**主版本需与设备端 frida-server 一致** |
| USB 或网络访问 | `usbmuxd`（`frida-ps -U`）或 SSH |

### 越狱/注入环境选型（截至 2026-12）

| 方案 | 支持范围 | 说明 |
|------|----------|------|
| **Dopamine 3.x** | iOS 15.0–17.3.1（A14–A17 / M1–M2）；15.0–18.7.1（A8–A13）；26.0–26.0.1（仅 A12/A13） | rootless、Procursus、ElleKit；≥17.4 的 SPTM 设备（A14+）尚无公开越狱 |
| **palera1n** | iOS 15+，A8–A11 / T2 | checkm8 引导，稳定版 2.x |
| **TrollStore** | 14.0 beta 2–16.6.1、16.7 RC、17.0 | 永久签名安装 IPA，不是越狱；17.0.1+ 不支持 |
| Serotonin / KFD / landa | 16.0–16.6.1 | 已停更或受限于已修复漏洞，仅旧系统可用 |

### Verify frida-server is Running

```bash
# 设备端（rootless 越狱）
ssh mobile@<device_ip> "ps aux | grep frida-server"

# 主机端验证
frida-ls-devices
frida-ps -U            # 走 USB
frida-ps -H <device_ip>  # 走 SSH/网络
```

---

## Tool: frida-ios-dump

Repo: `https://github.com/AloneMonkey/frida-ios-dump`（活跃，目标 Frida 17.x，使用 `frida.Compiler` 自带打包 `frida-objc-bridge`）

### Installation

```bash
git clone https://github.com/AloneMonkey/frida-ios-dump.git
cd frida-ios-dump
pip3 install -r requirements.txt
# 修改过 dump.ts 的话需要重新编译 agent（Frida 17 下 ObjC bridge 不再内置）
npm install --ignore-scripts
npx frida-compile dump.ts -o dist/dump.js
```

---

## Step-by-Step Workflow

### Step 1: Identify Target App Bundle ID

```bash
# 列出已安装应用
python3 dump.py -l
# 或
frida-ps -U -a
```

### Step 2: Ensure Target App is Running

目标 App **必须正在运行**（frida-ios-dump attach 到活进程 dump 解密后的内存）。设备保持解锁、App 在前台。

### Step 3: Execute Dump

```bash
python3 dump.py <bundle_id>          # USB
python3 dump.py -H <ip> -u mobile -P alpine <bundle_id>   # SSH
```

### Step 4: Verify Output

```bash
unzip -o <app>.ipa -d dumped_app/
otool -l dumped_app/Payload/<AppName>.app/<Binary> | grep -A4 LC_ENCRYPTION_INFO
# cryptid 0 → 已解密；cryptid 1 → 仍加密，dump 失败需重试
```

---

## 替代路线

| 工具 | 适用 | 状态（2026-12） |
|------|------|-----------------|
| **bagbak** | 越狱设备，Frida 注入 | v5 需 Frida 17，测试于 Dopamine iOS 15 / palera1n iOS 16 |
| **TrollDecrypt** | 有 TrollStore 的设备（≤ iOS 17.0） | 1.2.4，维护中 |
| **TrollFools** | 向已安装 IPA 原地注入 tweak/frida-gadget（TrollStore 环境） | 维护中 |
| **bfdecrypt** | 越狱设备 | 有 rootless 分支源码 |
| **dumpdecrypted** | 越狱设备 | 2014 年后无更新，遗留工具 |
| **iMazing / CrackerXI 等** | 非越狱下载 IPA | 下载到的 IPA 仍是 FairPlay 加密，**不能替代运行时脱壳** |

非越狱 Frida 路线：用 `get-task-allow` 重签 IPA 并挂载 Developer Disk Image 后，Frida（12.7.12+）可自动向 App 注入 Gadget，再执行 dump。

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Failed to spawn` / 找不到 Bundle ID | App 未安装或 ID 错误 | `python3 dump.py -l` 核对 |
| `Unable to connect to remote frida-server` | frida-server 未运行 / 版本不匹配 | 启动 frida-server，保证主版本一致 |
| `SSH connection refused` | 未装 OpenSSH 或凭据错误 | 在 Sileo 安装 OpenSSH，核对用户名密码 |
| `cryptid 1` in output | App 在 dump 前被杀或未完全启动 | 先手动启动 App 再试；有越狱检测的先绕过 |
| 进程在 attach 后立即退出 | Frida 与 ElleKit/其它 tweak 注入冲突 | 用 Choicy 对目标 App 关闭第三方 tweak 注入（社区经验） |

---

## Output Usage

1. **Static analysis** — 解密后的 Mach-O 载入 IDA / Ghidra / Hopper
2. **Class dump** — `ipsw class-dump` / `ktool` 提取 ObjC 头（旧 class-dump 不支持 dyld shared cache 与 Swift）
3. **Swift 分析** — `swift-demangle` 还原符号，Ghidra 12.x 自带 Swift demangler（需 `swift-demangle` 在 PATH）
4. **Frida hooking** — 配合 `Frida逆向` 技能做动态分析

---

## Notes

- 设备需保持解锁且 App 在前台，直到 dump 完成。
- 含多个 Framework 的 App 会一并 dump 所有加密的 framework。
- 有强越狱检测的 App 可能在 dump 完成前自杀——先绕过越狱检测再 dump。
