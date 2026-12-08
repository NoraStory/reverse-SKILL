---
name: 签名绕过
description: 绕过 APK 签名校验 / 防二次打包检测专项（2026-12 更新：GET_SIGNATURES 与 GET_SIGNING_CERTIFICATES 两条路径、Frida 替换签名、smali/so patch、服务端校验说明，供安全研究/自有应用分析）。当重打包后 App 闪退、提示"签名不一致/请到官方渠道下载/校验失败"，需要过签名校验（PackageInfo.signatures / SigningInfo 比对）、过完整性校验时使用。重打包签名本身见「Android发布签名」。
---

# 绕过签名校验 / 防二次打包检测

重打包（改了代码重新签名）后 App 检测到签名变了就闪退/报警。这是"防二次打包"。

## 一、App 怎么检测签名
1. **Java 层，旧 API**：`PackageManager.getPackageInfo(pkg, GET_SIGNATURES)` → `PackageInfo.signatures[0]`，与内置的正版签名（`toByteArray()`/`toCharsString()`/`hashCode()`）比对。`GET_SIGNATURES` 自 API 28 起废弃但仍返回数据。
2. **Java 层，新 API（API 28+）**：`getPackageInfo(pkg, GET_SIGNING_CERTIFICATES)` → `PackageInfo.signingInfo.getApkContentsSigners()`（及 `getSigningCertificateHistory()`）；注意用这个 flag 时 `signatures` 字段为 null。
3. **native 层**：so 里读 APK 的 `META-INF/*.RSA`，或直接算 dex/apk 的 CRC/MD5/SHA-256
4. **服务端校验**：签名摘要上传服务器比对——改本地没用，需配合协议分析

## 二、绕过方法（按优先级）

### 方法 1：Frida hook（最快，配合 `Frida脚本集`）
同时覆盖新旧两条路径（Frida 17）：
```javascript
Java.perform(function () {
  var Signature = Java.use('android.content.pm.Signature');
  // 正版签名的 DER 字节：从原版 APK 的 META-INF/*.RSA 提取，或在原版上打印
  // signingInfo.getApkContentsSigners()[0].toByteArray() 得到
  var orig = Signature.$new(<正版签名字节数组>);
  var arr = Java.array('android.content.pm.Signature', [orig]);

  // 1) 旧路径：替换 PackageInfo.signatures
  var PM = Java.use('android.app.ApplicationPackageManager');
  PM.getPackageInfo.overloads.forEach(function (m) {
    m.implementation = function () {
      var info = m.apply(this, arguments);
      try { if (info.signatures.value) info.signatures.value = arr; } catch (e) {}
      return info;
    };
  });

  // 2) 新路径：hook SigningInfo 的取值方法
  var SI = Java.use('android.content.pm.SigningInfo');
  SI.getApkContentsSigners.implementation = function () { return arr; };
  SI.getSigningCertificateHistory.implementation = function () { return arr; };
});
```
只 hook `signatures` 字段的话，用 `GET_SIGNING_CERTIFICATES` 的 App 仍然能拿到真实签名——两条都要处理。

### 方法 2：改 smali（永久，配合 `Smali重打包` / `逆向补丁技术`）
1. jadx 定位签名比对代码：搜 `getPackageInfo`、`GET_SIGNATURES`、`GET_SIGNING_CERTIFICATES`、`signatures`、`signingInfo`、`getApkContentsSigners`、`toCharsString`、`hashCode`
2. 找到比对结果的 `if`，把校验方法改成直接返回正版 hash，或把 `if(不一致) 退出` 的跳转 nop 掉
3. 常见：把返回签名 hash 的方法体改成 `return "正版hash"`

### 方法 3：native 校验（改 so）
- 若签名校验在 so 里：用 IDA/Ghidra 定位读取 signatures/算 hash 的函数（见 `IDAPro逆向分析`、`Ghidra逆向`）
- patch 成直接返回预期值，或让比对恒相等（见 `逆向补丁技术`）

## 三、如何拿到"正版签名"
- **摘要比对型**：`apksigner verify --print-certs original.apk` 得到 SHA-256 摘要，直接与 App 内置的 hash 对照
- **字节比对型**：v1 签名的 APK 可从 `META-INF/*.RSA` 提取证书 DER；v2/v3-only 的 APK 用 Frida 在原版 App 上打印 `signingInfo.getApkContentsSigners()[0].toByteArray()` 的 hex，再 `Signature.$new(bytes)` 还原
- `keytool -printcert -jarfile original.apk` 仅对 v1 签名有效

## 四、完整性校验（CRC）绕过
有的 App 还校验 dex/文件 CRC 防止改代码：
- 定位读取自身文件算 CRC 的代码 → hook/patch 让它返回原始 CRC
- 或把改动放到不参与 CRC 的位置
- 加固壳的 .text/dex 自校验见 `内存完整性绕过`

## 五、组合校验
高级 App 同时有：签名校验 + CRC + root 检测 + Frida 检测 + Play Integrity。逐个定位、逐个绕过（配合 `逆向补丁技术`、`Frida脚本集`、`Root方案与隐藏`、`PlayIntegrity绕过`）。建议先用 Frida 全绕通逻辑，再固化成 smali/so patch。

## 边界
用于自有 App 的调试重打包、已授权测试、去除自家应用的调试限制、学习校验原理。不协助盗版分发、破解付费、侵犯他人应用完整性。
