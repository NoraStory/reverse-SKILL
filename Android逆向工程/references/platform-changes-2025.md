# Android 平台变化速查（2025–2026，截至 2026-12）

> 面向逆向/调试场景的要点整理，来源以 developer.android.com 官方文档为主；日期以官方页面现行版本为准。

## 1. 版本与 API Level

| 版本 | API | 与逆向相关的要点 |
|---|---|---|
| Android 15 | 35 | Private Space（独立加密 profile，应用归属独立 user，枚举需指定 `--user`）；16KB 页支持 |
| Android 16 | 36 | 高级保护模式（AAPM）；ART 内部结构变更经 Mainline 推送到 Android 12+；DEX 041 仍为实验性 |
| Android 16 QPR2 | — | 开发者验证（安装期校验），2026-09-30 起在巴西、印尼、新加坡、泰国强制，2027 年起扩展；**ADB 安装豁免** |
| Android 17 | 37 | 2026-06 稳定版；据多家媒体报道，应用读取"开发者选项/USB 调试"状态恒返回 0（未见官方文档，使用前自行验证）；据 HTTP Toolkit 报道，target API 37 的 App 强制证书透明度 |

targetSdk 要求：2026-08-31 起新应用与更新必须 target API 36+。

## 2. 16KB 页大小
- Google Play 现行要求：target API 35+ 的应用需在 64 位设备支持 16KB 页，**截止 2027-02-01**
- `.so` 的 ELF LOAD 段需 16KB 对齐（NDK r28+ 默认，r27 及以下需链接器参数）；ZIP 内对齐用 `zipalign -P 16`（AGP 8.5.1+）
- 对 hook 的影响：按 4KB 计算的 `mprotect` 区间、硬编码 `PAGE_SIZE=4096` 的内存池在 16KB 设备上会出错，inline hook 框架与自写 patch 需用 `sysconf(_SC_PAGESIZE)`
- 自检：`zipalign -c -P 16 4 app.apk`、`llvm-readelf -l libxxx.so` 看 LOAD 对齐

## 3. ART / DEX
- DEX 版本：035–039 主流；`040` 自 Android 10 引入；`041` 在 Android 16 仍为实验性（容器格式，`header_size=0x78`）
- CompactDex（cdex）：ART 内部格式，存于 vdex；Android 11+ 的 vdex 无开源解包工具
- Android 10 起 `DexFile::OpenMemory` 位于 `libdexfile.so`（见 `Android脱壳`）
- Android 14 起 ART Service 接管 dexopt；`dexdump`/`oatdump` 自 Android 12 起移出 `/system/bin`

## 4. 调试与安装限制
- **高级保护模式（Android 16）**：开启后禁止旁加载、锁屏时 USB 仅充电等；无法通过 adb 绕过
- **开发者验证（Android 16 QPR2）**：安装时校验开发者身份；ADB 安装豁免；高级用户可开"允许未验证开发者应用"（需重启并等待 24 小时）
- 模拟器：带 Google Play 的镜像不可 root；`adb root` 用 AOSP 或 Google APIs 镜像；16KB 测试用 "Google APIs Experimental 16 KB Page Size" 镜像

## 5. 完整性与证明
- SafetyNet Attestation 已于 2025-01 彻底移除，只剩 Play Integrity（见 `PlayIntegrity绕过`）
- APK 签名 v3.1 支持密钥轮替，v4 用于增量安装（见 `Android发布签名`）

## 6. 工具链版本（2026-12）

| 工具 | 版本 | 备注 |
|---|---|---|
| JADX | 1.5.7 | 1.5.6/1.5.7 含安全修复 |
| apktool | 3.0.3 | 3.x 线 |
| google/smali（baksmali） | 3.0.6 | 原仓库已不维护，命名空间 `com.android.tools.smali` |
| bundletool | 1.18.3 | 1.17.0 起默认 16KB 对齐 |
| APKEditor | V1.4.9 | 免 aapt 资源编辑 |
| Androguard | 4.1.4 | Python 静态分析 |
| uber-apk-signer | 1.3.0 | 2023 后停滞，仍可用 |
| MT 管理器 | 2.26.12 | 移动端 |

## 来源
- https://developer.android.com/guide/practices/page-sizes
- https://developer.android.com/about/versions/16/summary
- https://developer.android.com/about/versions/16/qpr2/release-notes
- https://developer.android.com/privacy-and-security/advanced-protection-mode
- https://source.android.com/docs/core/runtime/dex-format
- https://developer.android.com/google/play/requirements/target-sdk
- https://developer.android.com/google/play/integrity/verdicts
- https://developer.android.com/privacy-and-security/safetynet/deprecation-timeline
- https://github.com/skylot/jadx/releases ｜ https://apktool.org/blog/tags/release/ ｜ https://github.com/google/bundletool/releases ｜ https://github.com/REAndroid/APKEditor/releases
