---
name: AI逆向工作流
description: AI 辅助逆向的标准工作流（2026-12 更新，供安全研究/自有应用分析，尤其适合零基础）。当用户丢来一个 APK/HAP/IPA/so/小程序包说"帮我分析/看看/改一下"但没说清怎么做时，用这套流程系统地推进：先侦察→再定位→后动手→最后验证，并说明每步该调哪个技能/MCP 工具。
---

# AI 辅助逆向工作流（零基础也能跟）

当用户给一个模糊任务（"分析这个 App""帮我改改""看看怎么回事"），别乱试，按这套标准流程推进。**每一步先想调哪个工具/技能**。

## 阶段 0 · 明确目标（先问清或先推断）
- 用户到底要什么？分析 / 去广告 / 去校验 / 抓包 / 改数值 / 学习原理？
- 目标是自有 App 还是授权样本？（默认按授权/学习处理）
- 目标不清时，先做"侦察"给出发现，再让用户确认方向。

## 阶段 1 · 侦察（搞清这是个什么 App）
1. **加固识别**：`apkid target.apk` + 看 lib/ 下的 so、assets、入口 Application、appComponentFactory → 用 `加壳识别` 技能判断有没有壳。
   - 有壳 → 先脱壳（`Android脱壳`，一代壳可配合 `DEX内存脱壳`），否则 jadx 看到的是壳代码。
2. **技术栈识别**（按包内特征路由到对应技能）：

   | 特征 | 技术栈 | 技能 |
   |---|---|---|
   | `libil2cpp.so` + `global-metadata.dat` | Unity IL2CPP | `Unity IL2CPP逆向`、`Unity3D脱壳` |
   | `libapp.so` + `libflutter.so` | Flutter | `Flutter应用逆向`（抓包）/ `Flutter逆向`（深度） |
   | `assets/index.android.bundle` | React Native | `混合H5逆向`（Hermes 反编译） |
   | `assets/apps/__UNI__xxx/` + `app-service.js` | uni-app | `混合H5逆向` |
   | `libgojni.so`、`runtime.goexit` 等符号 | Go | `Go逆向` |
   | `_R` 开头符号、`core::panicking`、`/rustc/` 路径 | Rust | `Rust逆向` |
   | `.hap` + `ets/modules.abc` | HarmonyOS NEXT | `鸿蒙HarmonyOS逆向` |
   | `__APP__.wxapkg` / `V1MMWX` 头 | 微信小程序 | `微信小程序逆向` |
   | 无上述特征 | 原生 Java/Kotlin（± native so） | `Jadx反编译` + `APK解包工具` |

3. 用 **MT 管理器 MCP**（`MT管理器MCP分析器` 技能）开包、看结构、看权限、看 lib/；命令行用 `APK解包工具` 或 APKEditor。

## 阶段 2 · 定位（找到要改/要分析的那段）
- **Java/Kotlin 层**：用 `Jadx反编译` 搜关键词定位：
  - 会员/VIP：`isVip`/`isMember`/`checkPro`（自有应用调试用）
  - 广告：`loadAd`/`showAd`/`Splash`（用 `广告移除`）
  - 校验：`verify`/`check`/`sign`/`getPackageInfo`/`signingInfo`（自有应用/授权测试）
  - 网络：`OkHttp`/`Retrofit`/接口 URL
  - 需要让 AI 直接在 jadx 里导航/搜索 → JADX-AI-MCP（zinja-coder，活跃）
- **native 层（.so）**：
  - IDA MCP（`IDA反编译`）或 Ghidra MCP（`Ghidra逆向`）反编译、查交叉引用、批量重命名；IDAPython 深度脚本见 `IDAPython逆向`、`IDAPro逆向分析`
  - Rust / Go 编写的 so 先按 `Rust逆向` / `Go逆向` 恢复符号再阅读
  - 混淆/虚拟化 → `OLLVM反混淆`、`VMP虚拟化还原`、`静态符号执行`
- **静态看不明白 → 动态**：Frida hook 打印参数/返回/堆栈（`Frida逆向`、`Frida脚本集`），或 `Unicorn调试` 模拟跑一段；App 检测 Frida 时可改用 `eBPF追踪`
- **要看网络请求** → 抓包（`安卓渗透测试`）+ `协议加密分析` 分析签名/加密；算法在 so 里 → `unidbg模拟执行` 离线复现
- **环境问题**（root / 隐藏 / 设备完整性）：`Root方案与隐藏`、`PlayIntegrity绕过`、`免RootHook`、`内核系统Hook`、`SVC指令追踪`
- **iOS**：越狱与 Frida 部署见 `iOS越狱与注入`，砸壳见 `iOS脱壳`

## 阶段 3 · 动手（改 / 提取 / 生成）
- 改 Java 层逻辑 → 改 smali（`Smali重打包`）+ MT 管理器/apktool 回编；签名用 `Android发布签名`，过签名校验用 `签名绕过`
- 改 native → `IDA智能补丁` / `逆向补丁技术`（patch 汇编/字节）；壳有自校验时配合 `内存完整性绕过`
- 动态改（不改文件）→ Frida hook / 免 root（`免RootHook`）
- 生成 Xposed/Vector 模块 → `Xposed模块构建`
- 手法不确定 → 查 `逆向补丁技术`（去校验/改返回值/绕过总表）

## 阶段 4 · 验证 & 复盘
- 改完回编、重签，装真机走一遍；装不上先看 `Android发布签名` 的常见问题表。
- 崩了看 logcat / 安全模式崩溃报告，定位是签名校验没过、完整性校验还是改错了。
- 完成后按 systemPrompt 里的"任务复盘"模板输出结构化总结。

## 技能名映射（旧文档里的内部名 → 本仓库实际目录）

| 旧内部名 | 实际技能目录 | 旧内部名 | 实际技能目录 |
|---|---|---|---|
| packer-identification | 加壳识别 | android-unpacking | Android脱壳 |
| rev-dex-dumper | DEX内存脱壳 | flutter-reverse | Flutter应用逆向 / Flutter逆向 |
| unity-il2cpp-reverse | Unity IL2CPP逆向 | hybrid-h5-reverse | 混合H5逆向 |
| frida-scripts | Frida脚本集 | rev-frida | Frida逆向 |
| signature-bypass | 签名绕过 | smali-repack | Smali重打包 |
| noroot-hook | 免RootHook | xposed-module-builder | Xposed模块构建 |
| reverse-patch-techniques | 逆向补丁技术 | deobfuscation-ollvm | OLLVM反混淆 |
| devirtualization-vmp | VMP虚拟化还原 | static-symbolic-execution | 静态符号执行 |
| rev-unicorn-debug | Unicorn调试 | kernel-system-hook | 内核系统Hook |
| svc-instruction-trace | SVC指令追踪 | ida-decompile | IDA反编译 |
| rev-idapython | IDAPython逆向 | rev-symbol | 符号恢复 |
| protocol-crypto-analysis | 协议加密分析 | ad-removal | 广告移除 |
| client-reverse | Android逆向工程 | SOMCP | （无此目录）用 IDA MCP / Ghidra MCP / MT 管理器 MCP |

## 通用原则
- **一次一步，每步交代用了什么工具、看到了什么、下一步干嘛**，别跳步。
- 优先"改动小、可回滚"的方案（Frida 动态 > smali patch > so patch）。
- 遇到具体场景先调对口技能，按标准套路做，别凭记忆瞎试。
- 卡住就换 track：静态卡了上动态、Java 层没有就去 native、单点难就抓包看全局、Frida 被检测就上 eBPF。
- 版本相关的结论以技能里标注的"截至 2026-12"为准，遇到工具报错先核对工具版本。

## 边界
用于自有 App / 已授权样本的分析、学习、研究。不协助盗版牟利、破解他人付费服务、侵权。
