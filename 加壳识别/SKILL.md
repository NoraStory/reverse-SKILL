---
name: 加壳识别
description: 安卓加固壳精准识别特征库（2026-12 更新，基于 APKiD 规则与公开样本整理，供安全研究/自有应用分析）。当需要判断一个 APK 用了哪家加固/壳/保护/混淆（看 lib 里的 so 名、assets 特征、入口 Application、appComponentFactory、类名特征）时使用，识别后再配合「Android脱壳」技能选对应脱壳方法。
---

# 安卓加固壳识别特征库

通过 APK 里的 **so 文件名、assets 路径、入口 Application、appComponentFactory、类名** 精准识别加固厂商。识别对了才能选对脱壳方法（配合 `Android脱壳` 技能）。

先用 **APKiD**（3.2.0，2026-10）自动打标签：`apkid target.apk` → 输出 `packer/obfuscator/protector` 分类。APKiD 未覆盖的国产壳（如几维、顶象、Virbox）再对照下表手工核对；据社区反馈 NP 管理器对国产壳命名更准（未官方验证）。

## 一、国内厂商

| 厂商 | 特征 so | assets / 类名 / 其它线索 |
|---|---|---|
| **360 加固** | `libjiagu.so` / `libjiagu_art.so` / `libjiagu_x86.so` | `assets/jiagu_data.bin`、`assets/qihoo/`；入口 `com.stub.StubApp`；可见类通常只剩 4 个左右 |
| **梆梆 Bangcle/SecNeo** | 免费版 `libsecexe.so` / `libsecmain.so`；企业版 `libDexHelper.so` / `libDexHelper-x86.so`；`libSecShell.so` | `assets/bangcleplugin/`、`assets/secData0.jar`、`bangcleclasses.jar`；入口 `com.secneo.apkwrapper.ApplicationWrapper`；appComponentFactory `com.secneo.apkwrapper.AP` |
| **爱加密 iJiami** | `libexec.so` / `libexecmain.so`，`assets/ijm_lib/` | `assets/ijiami.dat`、`ijiami.ajm` / `ijiami3.ajm`；入口 `s.h.e.l.l.S` / `com.shell.SuperApplication`；appComponentFactory `s.h.e.l.l.A` |
| **腾讯乐固 / 御安全** | `libshella-<版本>.so` + `libshellx-<版本>.so`，旧版 `libshellx-super.2019.so` / `libtup.so` / `libtprt.so` | 入口 `com.tencent.StubShell.TxAppEntry`，meta-data `TxAppEntry`；2023 后版本会扫描 frida-gadget 模块 |
| **百度加固** | `libbaiduprotect.so` | `assets/baiduprotect*`、`baiduprotect1.jar`；`com.baidu.protect.*` |
| **娜迦 Nagain** | `libddog.so` / `libchaosvmp.so`（VMP） / `libnagain*.so` | — |
| **网易易盾** | — | `com.netease.nis.wrapper.*` |
| **通付盾** | `libegis.so` / `libNSaferOnly.so`，旧版 `libtongfudun.so` | `libapp-xxx.so` + `libtosprotection` |
| **阿里聚安全（旧）** | `libmobisec.so` | — |
| **几维 Kiwi（历史特征）** | `libkwscmm.so` / `libkwsgmain.so` | 特征来自历史样本，新版可能变化 |
| **顶象（历史特征）** | `libx3g.so` | 同上 |
| **网秦** | `libnqshield.so` | — |
| **AppSealing（DoveRunner）** | `libapssec.so` | `assets/appsealing*` |
| **Virbox Protector** | **so 名随机化**，无固定文件名 | 版本 3.6.x（2026-07 的 3.6.1 起支持 Android 17 并增强反注入）；需结合 ELF 节名/字符串和运行时行为判断 |

## 二、国际厂商

| 厂商 | 识别特征 |
|---|---|
| **DexGuard（Guardsquare）** | APKiD `packer/obfuscator : DexGuard`；DEX 中出现 `dexguard.util.*` / `dexguard.runtime.*`、大量单字符类名、加密的 assets；无固定 so 名（“libdexguard.so”说法未核实） |
| **Verimatrix XTD / apkdefender（原 InsideSecure）** | APKiD `protector : InsideSecure`；`libencryption_<arch>.so`、`com.insidesecure.core`；自 API 28 起通过 `android:appComponentFactory` 做整包 DEX 加密（2026-02 该业务被 Guardsquare 收购） |
| **Promon SHIELD** | 旧版 `libshield.so`，新版 `lib[a-z]{10,12}.so`（文件名随机化）；ELF 节 `.ncc` / `.ncd` / `.ncu` |
| **Arxan** | DEX 中含 `com/arxan/guardit`；保护逻辑主要注入在 native 层 |
| **Appdome** | APKiD `protector : Appdome`；`libloader.so` + 额外的 classes.dex |
| **DexProtector（商业）** | `libDexProtector` 相关 so |

## 三、看 appComponentFactory（整包 DEX 加密的壳）

Android 9（API 28）起 `android:appComponentFactory` 会在任何类加载前被调用，梆梆、爱加密、Verimatrix apkdefender 等都用它做壳入口：

| appComponentFactory | 厂商 |
|---|---|
| `com.secneo.apkwrapper.AP` | 梆梆 |
| `s.h.e.l.l.A` | 爱加密 |
| `com.insidesecure.*` / 厂商自定义 | Verimatrix apkdefender 等 |

看到 Manifest 里这个属性指向非 Google/非常规类，基本可判定有整包加密壳，且**壳初始化完成前内存里没有完整 dex**。

## 四、识别流程
1. `apkid target.apk` 取标签
2. 解包看 `lib/arm64-v8a/` 下的 so 名 → 对照上表
3. 看 assets/ 特殊文件、Manifest 的入口 Application 与 appComponentFactory
4. 确定厂商与代际 → 用 `Android脱壳` 技能选对应脱壳法（一代壳内存 dump，抽取壳主动调用，VMP 动态分析）

## 五、加固级别判断
- **一代壳（整体 dex 加密）**：内存 dump 即可，FRIDA-DEXDump / 魔数扫描
- **二代壳（方法抽取/抽取 dex）**：需主动调用或 hook 回填（FART/Youpk 仅老系统）
- **VMP 壳（指令虚拟化，如娜迦 chaosvmp、腾讯 legu VMP）**：极难，通常只动态调试关键逻辑

## 边界
用于对自有或已授权样本的安全研究、恶意软件分析、兼容性研究、学习。不协助盗版牟利或未授权侵权。
