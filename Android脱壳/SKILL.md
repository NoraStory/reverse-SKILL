---
name: 安卓脱壳
description: 安卓加固(壳)识别与脱壳手法速查（2026-12 更新：脱壳工具维护状态、Android 13-16 的 libdexfile hook / 内存魔数扫描路线）。当遇到 APK 被加固(360加固/爱加密/梆梆/腾讯乐固/娜迦/顶象/几维/DexGuard/Appdome/Promon 等)、jadx 打开看不到真实代码、dex 是壳的 stub、需要脱壳(dump 真实 dex)时使用。识别厂商特征见「加壳识别」技能。
---

# 安卓加固识别与脱壳速查

面向对**自有或已授权**应用的分析。加固(壳)会把真实 dex 加密/隐藏，jadx 打开只看到壳的加载器 stub。脱壳 = 在运行时把内存中解密后的真实 dex dump 出来。

## 一、先识别是什么壳

1. 用 **APKiD**（3.2.0，2026-10）跑一遍：`apkid target.apk`，输出 `packer/obfuscator` 标签。
2. 对照 `加壳识别` 技能里的 so 名 / assets / 入口 Application / `android:appComponentFactory` 特征表。
3. 不同壳代际脱法不同：

| 代际 | 做法 | 脱壳难度 |
|---|---|---|
| 一代壳 | 整体 dex 加密，运行时在内存解密加载 | 低：内存 dump 即可 |
| 二代壳（抽取壳） | 方法体抽走，运行时调用到才回填 | 中：需主动调用触发回填 |
| DEX 整包加密 + appComponentFactory | 通过 `android:appComponentFactory` 在任何类加载前解密（梆梆/爱加密/Verimatrix apkdefender 等） | 中：壳初始化前 StubApp 阶段无可 dump 内容，需等解密完成 |
| VMP / dex2c | 指令虚拟化或转 native | 高：通常只能分析关键函数，不强求完整脱 |

## 二、脱壳工具与适用范围（维护状态截至 2026-12）

诚实说明：**面向新一代商业壳，没有任何通用脱壳器仍然普遍有效**（arXiv 2509.16340 对 12,341 个应用的测试结论）。多数经典工具已停更，但对老壳/一代壳仍可用。

| 工具 | 原理 | 状态 | 适用 |
|---|---|---|---|
| **FRIDA-DEXDump**（hluwa） | 扫描内存中的 dex magic 并 dump | 2023 年归档，停更；随 Frida 17 仍能跑 | 一代壳，Android 5–16 |
| **BlackDex** | 利用 DexFile cookie 脱壳，免 root（虚拟化） | 停更（2023-11），官方仅支持 Android 5.0–12 | 老系统一代壳 |
| **FART / MikRom** | 定制 ROM 主动调用每个方法触发回填 | 需刷机；MikRom 基于 AOSP 10 | 抽取壳，Android ≤10 |
| **Youpk** | 定制 ROM 主动调用 | 停更，仅 Pixel 1 / Android 7.1.2 | 抽取壳，老系统 |
| **自写 Frida 脚本** | hook `libdexfile.so` 或扫内存魔数 | 活跃路线，按 ART 版本校准 | Android 10–16 |
| **Zygisk-Il2CppDumper** | 运行时 dump Unity IL2CPP 的 dump.cs | 2024 年后低频；**是 Unity 专用，不是 dex 脱壳** | Unity 游戏 |
| **vdexExtractor** + `compact_dex_converter` | 解析 vdex、cdex → dex | 停更（2019），仅 vdex 019/021 | Android 9–10 的 cdex |
| **panda-dex-dumper**（本项目 `DEX内存脱壳` 技能） | ptrace attach + 内存扫描 | 见该技能 | 一代壳；ptrace 方式易被反调试发现 |

## 三、Frida 通用脱壳脚本要点（Android 10–16）

### 1. hook 点随 Android 版本变化
- **Android 10 起**：`DexFile::OpenMemory` 不在 `libart.so`，迁到了 **`libdexfile.so`**（`ArtDexFileLoader::OpenCommon`）。老脚本 hook `libart.so` 的 `OpenMemory` 在新系统上会直接失效。
- hook 该函数时，dex 起始指针所在**参数位置随版本变化**，必须按当前 ART 版本校准（先打印前几个参数，找指向 `dex\n035\0` 的那个）。
- `openDexFileNative` 最终仍走 `OatFileAssistant::OpenDexFilesFromOat`，也可作为备选 hook 点。
- **Android 14+** ART Service 接管 dexopt；**Android 16** 的 ART 内部结构有变更并通过 Mainline 推送到 Android 12+，依赖 ART 内部偏移的脚本要按 ART 模块版本适配。

### 2. 内存魔数扫描（不依赖符号，最通用）
```javascript
// 思路：枚举可读内存段，找 dex magic，校验 header 后整段 dump
// Frida 17 写法
var ranges = Process.enumerateRanges('r--');
ranges.forEach(function (r) {
    try {
        var matches = Memory.scanSync(r.base, r.size, '64 65 78 0a 30 33 ?? 00'); // "dex\n03?"
        matches.forEach(function (m) {
            var fileSize = m.address.add(0x20).readU32();   // header.file_size @0x20
            var headerSize = m.address.add(0x24).readU32();  // header.header_size 应为 0x70
            if (headerSize !== 0x70 || fileSize < 0x70 || fileSize > 64 * 1024 * 1024) return;
            var buf = m.address.readByteArray(fileSize);
            var f = new File('/data/data/<pkg>/files/dump_' + m.address + '.dex', 'wb');
            f.write(buf); f.close();
        });
    } catch (e) {}
});
```
注意：壳可能把 magic 抹掉或把 dex 切片；抽取出错时优先在 **dex 被真实加载的点**（hook libdexfile）取完整 buffer，而不是裸扫。

### 3. CompactDex（cdex）
- cdex 是 ART 内部格式，存放于 vdex（Android 9 起）。
- Android 9–10 的 vdex（019/021）可用 vdexExtractor 附带的 `compact_dex_converter` 转回标准 dex；**Android 11+ 的 vdex 版本没有开源工具支持**。

## 四、脱壳后处理
1. dump 出的可能是多个 dex（classesN.dex），按 `file_size` 去重、去掉被截断的片段。
2. 部分 dex 头/校验被破坏 → 用 `DEX内存脱壳` 技能的方法或手工修 header（magic、file_size、header_size、endian_tag、map_off），再 `baksmali`/jadx 验证。
3. DEX 版本：035–039 为主流；`040` 自 Android 10 引入、`041` 在 Android 16 仍标注为实验性，baksmali/Jadx 对 040/041 的支持未见官方声明，遇到时先看 APKEditor（其 dex 库声称支持到 042）。
4. 若只是要改逻辑：脱壳分析定位 → 在原 APK 的对应 smali/so 上 patch（很多壳允许改 smali 后重打包仍能跑）。

## 五、工作流
1. APKiD + `加壳识别` 特征表 → 确定厂商与代际
2. 一代壳 → FRIDA-DEXDump（老系统）/ 内存魔数扫描（新系统）
3. 抽取壳 → 老系统 FART/MikRom 主动调用；新系统上多改为 hook 关解密回填函数或直接分析关键方法
4. VMP / dex2c → 不强求完整脱，定位关键函数动态分析（配合 `VMP虚拟化还原`、`Frida脚本集`）
5. dump → 修复 dex → jadx 分析

## 边界
用于自有/授权样本的安全研究、恶意软件分析、学习。不协助盗版牟利或未授权侵权。
