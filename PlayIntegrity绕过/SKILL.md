---
name: PlayIntegrity绕过
description: Google Play Integrity（设备完整性/应用完整性）分析与应对（2026-12：Classic 与 Standard 请求、MEETS_* 判定含义、硬件证明、SafetyNet 已移除）。当 App 弹出“设备未通过 Play Protect 认证/设备不安全”、root 或自定义 ROM 上无法通过完整性检测、重打包后 App 拒绝运行，或需要分析 App 如何校验 Integrity 结果时使用。root 隐藏见「Root方案与隐藏」技能。
---

# Play Integrity 分析与应对

## 一、先搞清 App 用的是哪种请求

在 jadx 里搜：`IntegrityManager`（Classic）、`StandardIntegrityManager`（Standard）、`requestIntegrityToken`、`MEETS_DEVICE_INTEGRITY`、`appIntegrity`、`deviceIntegrity`。

| 请求类型 | 特点 | 现状（2026-12） |
|---|---|---|
| **Classic**（`IntegrityManager.requestIntegrityToken`） | 返回 `integrityTokenResponse`，App 侧可直接读 `deviceIntegrity` 列表做本地判断 | 官方文档仍并列提供，**未见官方弃用时间表**（不要引用“Classic 已弃用”的说法） |
| **Standard**（`StandardIntegrityManager`） | 返回加密 token，由服务端解密校验；官方推荐（延迟低、防重放由 Play 承担） | 推荐路径 |
| SafetyNet Attestation | — | **2025-01 已彻底移除**，老脚本里的 SafetyNet hook 已无意义 |

## 二、判定含义

| 判定 | 含义 |
|---|---|
| `MEETS_DEVICE_INTEGRITY` | 正版认证设备；Android 13+ 需硬件支持的证据表明 bootloader 已锁定且加载认证的 OEM 镜像 |
| `MEETS_STRONG_INTEGRITY` | 设备认证且近一年内所有分区都打了安全更新（Android 13+） |
| `MEETS_BASIC_INTEGRITY` | 通过基本完整性检查，bootloader 可解锁（root 后通常只剩这个） |
| `MEETS_VIRTUAL_INTEGRITY` | Google Play Games 电脑版模拟器 |
| 列表为空 | 存在 API 挂接、root 或非实体设备迹象 |

## 三、校验链（服务端才是硬门槛）

标准做法是三段校验，任何一段不过都会失败：
1. `requestDetails`：`requestHash` / `nonce`、包名、时间戳（防重放）
2. `appIntegrity`：包名、**证书摘要**、版本号 → **重打包/改签名会直接破坏这一段**
3. `deviceIntegrity`：上面的 MEETS_* 标签

所以：
- 只在**客户端本地判断**的 App → hook 客户端读取结果即可（见第四节）
- **服务端校验 token** 的 App → 本地 hook 无法伪造服务端解出的内容，只能从设备层面让真实判定通过（root 隐藏 + keybox），或放弃绕过改为协议层分析

## 四、应对思路

### 1. 设备完整性：让真实判定通过
- root 设备：先做 root/Zygisk/Frida 隐藏（`Root方案与隐藏` 技能），目标至少恢复 `MEETS_DEVICE_INTEGRITY`
- bootloader 解锁的设备通常只能到 `MEETS_BASIC_INTEGRITY`；要上 DEVICE/STRONG 需要有效的硬件证明（keybox），常用 TrickyStore（闭源）/ TrickyStoreOSS 配合
- 自定义 ROM 上 GMS 自身的完整性问题 → PlayIntegrityFork（v19，2026-11）；Google 持续新增校验，部分设备仅特定指纹可过
- 模拟器：带 Google Play 的镜像不可 root，但通常能通过 DEVICE（视镜像而定）；AOSP 镜像无 GMS 则无法请求

### 2. 应用完整性：别改签名
- 需要过 Play Integrity 的 App，重打包后必然失败；优先用 Frida/Gadget/LSPatch 这类**不改签名的动态方案**（LSPatch 同样会改签名，不适用）

### 3. 仅本地判断的 App：hook 读取点
先定位 App 把 token 发给谁、在哪读取判定，再决定 hook 点。常见 hook 目标：
- `com.google.android.play.core.integrity.IntegrityTokenResponse` → `deviceIntegrity()` / `appIntegrity()` / `accountDetails()`
- `com.google.android.play.core.integrity.StandardIntegrityTokenResponse` → `token()`
- App 自己封装的 `IntegrityManager` / `SafetyCheck` 类

```javascript
// 仅适用于 App 在本地读取 deviceIntegrity 做判断的场景（Frida 17）
Java.perform(function () {
  var Resp = Java.use('com.google.android.play.core.integrity.IntegrityTokenResponse');
  Resp.deviceIntegrity.implementation = function () {
    var list = this.deviceIntegrity();
    console.log('[Integrity] deviceIntegrity=' + list);
    // 本地判断场景下可在此追加期望的标签；服务端校验场景无效
    return list;
  };
});
```

## 五、工作流
1. jadx 搜索 Integrity 相关类，确认 Classic / Standard 以及**校验在本地还是服务端**
2. 本地判断 → hook 读取点验证；服务端校验 → 走设备层方案（root 隐藏 + keybox）并接受可能失败
3. 任何方案都用真实 App 验证：看日志、看服务端返回，不要假设“hook 到了就过了”

## 边界
用于自有 App 的完整性方案评估、授权测试、自有设备的研究。不协助绕过他人服务的安全控制实施欺诈、盗刷或未授权访问。
