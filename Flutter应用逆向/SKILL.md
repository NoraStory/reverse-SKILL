---
name: Flutter应用逆向
description: Flutter 应用逆向快速上手（2026-12 更新）。当拿到一个 Flutter 打包的安卓 App（识别标志：libflutter.so、libapp.so、assets/flutter_assets/）需要快速判断版本、抓包（Flutter 不走系统代理）、定位 Dart 逻辑入口时使用。需要深度恢复类名/函数偏移、dump 快照时转到「Flutter逆向」技能。
---

# Flutter 应用逆向（快速上手）

## 一、识别 Flutter App
- `lib/*/libflutter.so`（引擎本体）
- `lib/*/libapp.so`（**Dart 业务代码编译产物，AOT 快照**）
- `assets/flutter_assets/`；其中 `kernel_blob.bin` 只有 debug 模式才有

## 二、先看版本（决定用什么工具）
- Blutter 运行时会打印 `Dart version / Snapshot hash / flags`，以它为准
- 引擎版本也可用 reFlutter 仓库的 `enginehash.csv` 反查
- Dart AOT 快照格式每个版本都变，工具对不上版本时会直接报错或输出垃圾，**先确认版本再分析**

## 三、抓包（最常见需求）
Flutter 使用自带 BoringSSL，忽略系统证书和代理。三条路线：

1. **reFlutter 抓包模式（推荐，无需写脚本）**
   ```
   pip install reflutter
   reflutter your_app.apk          # 选 traffic interception
   # 输出 release.RE.apk → 重签名安装 → 设备代理指向 Burp（默认 8083）
   ```
   Flutter 3.27 起引擎已移除硬编码代理 IP，设备侧配代理即可生效。
2. **Frida 脚本绕过证书校验**：`httptoolkit/frida-interception-and-unpinning`（活跃，含 Flutter）或自行 pattern scan `ssl_crypto_x509_session_verify_cert_chain`（见 `Flutter逆向` 技能）
3. **iptables / 透明代理 / VPN 抓包（PCAPdroid）**：把流量强制转到抓包机，仍需配合证书校验绕过

## 四、分析 Dart 逻辑
1. 用 **Blutter**（https://github.com/worawit/blutter）处理 `lib/arm64-v8a` 目录：
   ```
   python3 blutter.py app/lib/arm64-v8a out
   ```
   得到 `asm/`（带 Dart 符号的反汇编）、`pp.txt`（对象池常量）、`blutter_fridida.js`
2. 在 `asm/` 里搜关键词（`login`、`sign`、`token`、`Vip`、`verify`）定位函数地址
3. 把地址拿到 IDA/Ghidra 里看上下文，或用 Frida 按偏移 hook
4. Doldrums / Darter / flutter-header 等老工具已不适配新快照，不要再用

## 五、改逻辑
- 定位到 `libapp.so` 关键函数后，在 IDA/Ghidra 中 patch 汇编（配合 `逆向补丁技术`）
- 或 Frida 动态 hook 该偏移（配合 `Frida脚本集`）
- 抓到包后接口若带签名/加密 → 配合 `协议加密分析` 技能

## 边界
用于自有 App、已授权渗透测试、接口联调、学习 Flutter 原理。不协助未授权攻击、侵权或牟利。
