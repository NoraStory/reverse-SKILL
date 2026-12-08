---
name: 安卓渗透测试
description: 安卓应用渗透测试（2026-12 更新）——环境准备、抓包工具链（PCAPdroid/mitmproxy/Reqable/Burp）、SSL Pinning 绕过、r0capture 明文抓取、双向认证证书导出、UI 驱动遍历、Frida hook、协议重放与越权验证。当对自有/授权安卓 App 做安全测试：抓不到包、证书校验失败、需要绕过 pinning、遍历功能点并验证接口漏洞时使用。native 算法还原见「unidbg模拟执行」「协议加密分析」。
---

# 安卓应用渗透测试

针对安卓应用的专项渗透测试，遵循 **runtime-first** 原则：先运行态驱动、先抓包，最后才逆向。

## 核心原则

**不要先逆向 APK**。默认操作顺序：
1. 确认目标 App 已安装（优先 `adb install`；Android 16 QPR2 起的“开发者验证”在部分地区已强制，但 **ADB 安装目前仍是官方豁免通道**；Android 16 高级保护模式会禁止旁加载）
2. 准备好抓包链路
3. 用 scrcpy / uiautomator 驱动真实业务流程
4. 每个关键动作后检查抓包状态
5. 包可见且可重放 → 直接做 Web/API 安全测试
6. 只有抓不到包/包被加密时 → 升级到 jadx/frida/IDA

## 1. 环境准备
- 设备：模拟器选 AOSP 或 "Google APIs" 镜像（可 `adb root`；带 Google Play 的镜像不可 root）；root 方案见 `Root方案与隐藏`
- adb：`adb devices` / `adb install -r x.apk` / `adb logcat` / `adb shell dumpsys package <pkg>`
- scrcpy：电脑操控设备并录屏留证；UI 自动化见 `Android模拟器操控`
- Frida：设备端 frida-server 与主机 frida **主版本一致**（Android 16 需 ≥17.1.4），用法见 `Frida脚本集`

## 2. 抓包工具链（截至 2026-12）

| 工具 | 版本 | 特点 |
|---|---|---|
| **PCAPdroid + mitm addon** | 2.x / addon 2.6 | **免 root**，VPN 模式抓包，内置 mitmproxy 解密，可导出 pcap / HAR |
| mitmproxy | 12.3 | 脚本化代理；HTTP/3 仅在 reverse / transparent / local / WireGuard 模式支持 QUIC v1，常规代理模式抓不到 QUIC（可封 UDP/443 逼回落 TCP） |
| Reqable | 3.3.x | 全平台抓包 + REST 客户端 |
| Burp Suite | 2026.x | Montoya 是唯一扩展 API（Legacy Extender 停止维护），扩展的第三方依赖需自行打包 |
| Wireshark | 5.0 | 底层 pcap 分析 |
| **r0capture** | Frida 脚本 | 不配代理、无视 pinning，直接 hook `SSL_read/SSL_write` 看明文，可导出客户端证书 |

## 3. SSL Pinning 绕过

1. **Frida 脚本（首选）**：`httptoolkit/frida-interception-and-unpinning`（活跃，已跟进 Frida 17.30+ TLS hook 变化）或 frida-multiple-unpinning；objection ≥1.12.5 可用 `android sslpinning disable`
2. **重打包方案**：apk-mitm（注入 network_security_config，2023 后停滞）或 MT 管理器手动加 NSC 后重签——会改变签名，App 有签名校验时需配合 `签名绕过`
3. **OkHttp 5.x**：`CertificatePinner` 已是 Kotlin 实现，hook 时需覆盖 `check$okhttp` 与多个重载
4. **Native pinning**：BoringSSL `ssl_crypto_x509_session_verify_cert_chain`、OpenSSL `SSL_verify_cert_chain`、mbedTLS `mbedtls_x509_crt_verify`；Cronet 需把 `setPublicKeyPins` 置空
5. **双向认证**：r0capture 可导出客户端证书（Spawn 模式输出 `/sdcard/Download/<包名>.p12`，默认密码 `r0ysue`）；或在 APK 内搜 `.p12/.pfx`，hook `KeyStore.load` 找密码
6. **系统证书**：Android 7+ App 默认不信任用户 CA，需 NSC 放行。**Android 17 起 target API 37 的 App 强制证书透明度**，自签 MITM CA 会报 `NOT_ENOUGH_SCTS`（HTTP Toolkit 通过自建 CT log + 为伪造证书签发 SCT 解决，其它工具需自行验证）

## 4. UI 驱动与功能遍历
- `adb shell uiautomator dump` 取控件树 → 定位元素 → `adb shell input tap/swipe/text`
- scrcpy 录屏留证
- 遍历每个功能点，在抓包工具里按功能打标签，形成“功能 → 请求”清单

## 5. 深度分析
- jadx 审计源码（硬编码密钥、弱加密、导出组件）
- Frida hook 关键函数（`Frida脚本集`）：参数篡改、绕过 root/模拟器检测
- 抓包重放：改参数、换 token、去签名，验证越权/重放/支付逻辑
- 签名/加密在 so 里 → `unidbg模拟执行` 还原算法后本地计算，配合 `协议加密分析`

## 6. 漏洞验证与输出
- 构造请求验证，截图 + 请求/响应留证，生成 PoC
- 输出渗透报告：环境、测试范围、每个漏洞的复现步骤与证据、修复建议

## 参考文档

- `references/android-authorized-app-pentest-sop.md` — 安卓 App 渗透 SOP
- `references/android-external-url-runtime-first-workflow.md` — 安卓外部 URL 测试
- `references/android-ui-driven-observation-and-packet-loop.md` — UI 驱动观察循环
- `references/android-network-layer-testing-quick-reference.md` — 网络层测试速查
- `references/android-signing-and-crypto-workflow.md` — 签名与加密工作流
- `references/android-static-triage-and-callflow.md` — 静态分层与调用链
- `references/android-dynamic-hooking-and-replay.md` — 动态 Hook 与重放
