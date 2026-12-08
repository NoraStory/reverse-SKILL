---
name: Unity IL2CPP逆向
description: Unity 游戏逆向专项（IL2CPP / Mono，2026-12 更新：Cpp2IL 为 Unity 6 首选、Il2CppDumper 停更、metadata v35/38/39）。当分析 Unity 引擎打包的安卓/iOS 游戏应用（识别标志：assets/bin/Data/、libil2cpp.so、libunity.so、global-metadata.dat）需要还原 C# 逻辑、导出符号、改数值时使用。需要带地址的 IDA/Ghidra 导入脚本时配合「Unity3D脱壳」技能。
---

# Unity 游戏逆向（IL2CPP / Mono）

## 一、先判断是 Mono 还是 IL2CPP
- **Mono**：`assets/bin/Data/Managed/*.dll`（标准 .NET 程序集）→ 用 ILSpy / dnSpyEx 直接反编译 C#，最简单
- **IL2CPP**：`lib/*/libil2cpp.so` + `assets/bin/Data/Managed/Metadata/global-metadata.dat` → C# 已编译成 native，需还原符号

## 二、先看 metadata 版本（决定工具）

```bash
# 文件头 4 字节 magic + 4 字节版本号（小端）
xxd -l 8 assets/bin/Data/Managed/Metadata/global-metadata.dat
# af1b b1fa 2700 0000 → magic 正确，version = 0x27 = 39
# magic 不是 af1b b1fa → 被加密/篡改，见「四、常见反制」
```

| metadata 版本 | Unity 版本 | 推荐工具 |
|---|---|---|
| 24 / 27 / 29 | Unity 2018–2021 | Il2CppDumper（原版）或 Cpp2IL |
| 31 | Unity 2022.x | Il2CppDumper 部分可用，Cpp2IL 更稳 |
| 35 / 38 / 39 | Unity 6（6000.x，6000.4 起 v39） | **Cpp2IL**；要带地址的 `script.json` 用 Il2CppDumper 的 v39 分支（见 `Unity3D脱壳`） |

## 三、还原符号

### 方案 A：Cpp2IL（活跃，Unity 6 首选）
仓库：https://github.com/SamboyCoding/Cpp2IL（2022.1.0-pre-release.21，2026-02；支持 metadata 35/38/39 及 104–106 实验版本）

```bash
# dummy DLL：给 ILSpy 看类/方法签名
Cpp2IL --game-path <解包后的游戏目录> --output-as dummydll
# IL 恢复：尽量还原方法体
Cpp2IL --game-path <游戏目录> --output-as dll_il_recovery
```
- 分析默认关闭；要尽量还原方法体用 `--output-as dll_il_recovery`，其余参数以 `--help` 为准
- 产出用 ILSpy / dnSpyEx 打开，搜索类名、方法名

### 方案 B：Il2CppDumper（已停更，老版本 Unity）
- 原版 v6.7.46（2024-07）：README 标称支持 Unity 5.3–2022.2；metadata v31 部分可用，**v39 会报 `Metadata file supplied is not a supported version [39]`**
- 产出 `dump.cs`（所有类/方法/字段定义含 RVA）、`script.json` / `il2cpp.h`、`ida_with_struct_py3.py`
- Il2CppInspector 已官方停更，不再推荐

### 方案 C：运行时 dump（对付加密/混淆，最省事）
**Zygisk-Il2CppDumper**（需 KernelSU/APatch/Magisk + Zygisk）：目标进程启动时在内存里 dump 解密后的 metadata 与 il2cpp，输出到 `/data/data/<pkg>/files/dump.cs`，可绕过 metadata 加密与 so 混淆。注意它输出的是 dump.cs，不含 `script.json` 地址表。

## 四、定位关键逻辑
- 在 `dump.cs` 里搜关键词：`Gold`、`Coin`、`Hp`、`Damage`、`IsVip`、`CheckPurchase`、`Verify`
- 找到方法的 `RVA`（相对虚拟地址）→ 到 IDA 对应偏移看反汇编
- 把 `script.json` 导入 IDA（Il2CppDumper 的 `ida_py3.py`）或 Ghidra（`ghidra.py`）自动命名函数
- 数值类：找 get_/set_ 属性方法；校验类：找返回 bool 的 Check/Verify/Validate 方法

## 五、修改手段
1. **Frida 动态 hook**（推荐，配合 `Frida脚本集`）：
   ```javascript
   // Frida 17 写法：libil2cpp.so 基址 + dump.cs 里的 RVA
   var base = Process.getModuleByName('libil2cpp.so').base;
   var target = base.add(0x1234560);
   Interceptor.attach(target, {
     onLeave: function (ret) { ret.replace(ptr(1)); } // 校验恒为真
   });
   ```
2. **改 so 汇编**：定位方法，patch 汇编（如把校验函数改成 `mov w0, #1; ret`）→ 用 `逆向补丁技术` 的方法，重打包
3. **改 global-metadata.dat**：改字符串常量（部分版本有 XOR 加密头，需先解密）

## 六、常见反制
- **metadata 加密**：头部 magic 被改 → 从 libil2cpp.so 的初始化函数里找解密逻辑，或直接用 Zygisk-Il2CppDumper 运行时 dump
- **字符串加密**：dump.cs 里字符串是密文 → 运行时 hook 解密函数
- **Unity 6000 结构变化**：CodeRegistration 由扁平 `methodPointers[]` 改为 per-module `codeGenModules[] → methodPointerCount / methodPointers[]`，老工具直接失效，需 Cpp2IL 等新版本

## 边界
用于自有游戏、已授权测试、学习引擎原理、单机存档研究。不协助破坏在线游戏公平性、外挂牟利、侵犯他人版权。
