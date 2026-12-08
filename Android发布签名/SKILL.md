---
name: Android发布签名
description: Android APK/AAB 构建、对齐与签名通用流程（2026-12 更新：apksigner v1/v2/v3/v3.1/v4、密钥轮替、zipalign 与 16KB 页对齐、AAB 用 jarsigner、Play App Signing）。当需要给重打包/自建的应用签名、验证签名方案、做密钥轮替、准备 APK 或 AAB 发布，或排查“签名不一致/INSTALL_FAILED_...”时使用。绕过 App 内签名校验见「签名绕过」技能。
---

# Android 发布签名（APK / AAB）

## 1. 签名方案速查

| 方案 | 引入版本 | 说明 |
|---|---|---|
| v1（JAR 签名） | Android 1.0 | 基于 `META-INF/*.RSA/.SF`，仅校验文件内容；minSdk ≥ 24 时可只用 v2+ |
| v2 | Android 7.0 | APK 签名块，校验整个 APK，防篡改 |
| v3 | Android 9.0 | 支持**密钥轮替谱系**（key rotation） |
| v3.1 | Android 9（Google Play 场景） | `apksigner rotate` 生成轮替谱系，用于 Key upgrade / 不同版本 lineage |
| v4 | Android 11 | 增量安装（`.apk.idsig`），需 v2/v3 同时存在 |

`apksigner` 默认按 minSdk 自动启用合适的方案；`--v1-signing-enabled/--v2-signing-enabled/--v3-signing-enabled/--v4-signing-enabled` 可手动控制。

## 2. APK：先对齐再签名

```bash
# 1) 对齐（zipalign 必须在 apksigner 之前；16KB 页对齐用 -P 16）
zipalign -v -P 16 4 app-unsigned.apk app-aligned.apk

# 2) 签名（密码交互输入，不要写进命令行历史）
apksigner sign --ks release.jks --ks-key-alias myalias --out app-signed.apk app-aligned.apk
#   --ks-pass pass:... / --key-pass pass:... 仅限自动化流水线，注意泄露风险

# 3) 验证（打印方案与证书）
apksigner verify --verbose --print-certs app-signed.apk
```

- 16KB 页要求：target API 35+ 的应用需在 64 位设备支持 16KB 页（Google Play 现行截止 **2027-02-01**）；`zipalign -P 16` 处理 ZIP 内对齐，`.so` 的 LOAD 段对齐需 NDK r28+ 或链接器参数，自检 `zipalign -c -P 16 4 app.apk`
- minSdk ≥ 24 且不需要 v1 时，`apksigner` 默认会跳过 v1；若 App 依赖 v1 读取 `META-INF`（例如老式签名校验），注意重打包后文件会变化

## 3. AAB：用 jarsigner

AAB 是 JAR 式 bundle，不用 apksigner，也不需要 zipalign：

```bash
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 -keystore release.jks app-release.aab myalias
jarsigner -verify -verbose app-release.aab
```

上传 Play Console 后，由 **Play App Signing** 托管最终签名密钥；`bundletool build-apks` 本地生成的 APK 需用上传密钥签名，与商店分发签名可能不同。

## 4. 生成密钥库

```bash
keytool -genkeypair -v -keystore release.jks -alias myalias -keyalg RSA -keysize 2048 -validity 10000
```

- 密钥丢失无法恢复；启用 Play App Signing 可降低风险
- **密钥轮替**：`apksigner rotate --old-signer ... --new-signer ... --out ...`（v3.1），轮替后旧版本仍能校验新包的 lineage

## 5. 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | 与已安装版本签名不同 | 卸载旧版，或用相同密钥签名 |
| `INSTALL_PARSE_FAILED_NO_CERTIFICATES` | 未签名 / 只做了 v1 但 minSdk ≥ 24 且关闭 v1 | 用 apksigner 重签 |
| `INSTALL_FAILED_INVALID_APK: Failed to extract native libraries` | `.so` 未按页对齐或压缩方式不对 | `zipalign -P 16`，AGP 8.5.1+ 打包 |
| 签名校验失败（App 自检） | App 比对证书摘要 | 见 `签名绕过`（仅限自有/授权 App） |

## 6. 一键工具

- uber-apk-signer（v1.3.0，2023 后停滞，内置 apksigner，支持 v3.1/v4）：`java -jar uber-apk-signer.jar --apks app.apk`
- MT 管理器 / APKEditor（REAndroid，V1.4.9）：手机端或免 aapt 的签名与资源编辑

## 边界
用于自有应用的发布、授权测试与兼容性研究。不协助盗版分发或冒用他人签名。
