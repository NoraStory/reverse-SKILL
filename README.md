# 逆向SKILL

Android / iOS / 鸿蒙逆向工程技能合集（Agent Skills 格式），共 61 个技能包（58 个含 `SKILL.md`），每个技能目录下含 `SKILL.md` 及配套脚本/参考文档。知识基准：**2026-12**（Frida 17、Android 15–17、iOS 15–26、HarmonyOS 5–7、Unity 6、Flutter 3.3x）。

来源整理自 [Forinxy/-skills · Android逆向工程技能完整合集](https://github.com/Forinxy/-skills/tree/main/Android%E9%80%86%E5%90%91%E5%B7%A5%E7%A8%8B%E6%8A%80%E8%83%BD%E5%AE%8C%E6%95%B4%E5%90%88%E9%9B%86)，全景分析见 [Android逆向工程技能完整合集全景分析.md](./Android逆向工程技能完整合集全景分析.md)。

## 技能目录

### 综合与工作流
- AI逆向工作流（含旧技能名 → 实际目录映射表）
- Android逆向工程（含 `references/platform-changes-2025.md` 平台变化速查）
- 安卓渗透测试

### APK 处理 / 脱壳 / 重打包 / 签名
- APK线索提取
- APK解包工具
- 加壳识别
- Android脱壳
- DEX内存脱壳
- Unity3D脱壳
- iOS脱壳
- Smali重打包
- 逆向补丁技术
- 签名绕过
- Android发布签名
- 广告移除

### 反编译 / 静态分析
- Jadx反编译
- IDA反编译（IDA Pro MCP 通用用法 + libkrkr2 案例）
- IDAPro逆向分析
- IDAPython逆向
- IDA智能补丁
- Ghidra逆向（新增：headless/PyGhidra、GhidraMCP）
- Rust逆向（新增）
- Go逆向（新增）
- OLLVM反混淆
- 符号恢复
- 结构体逆向
- 静态符号执行
- SVC指令追踪

### 动态分析 / Hook / 调试 / 环境
- Android动态分析
- Frida逆向（Frida 17 迁移表）
- Frida脚本集
- 免RootHook
- Root方案与隐藏（新增：Magisk / KernelSU / APatch / Vector / susfs）
- PlayIntegrity绕过（新增）
- SimpleHook配置生成技能包
- Xposed模块构建
- 内核系统Hook
- Unicorn调试
- unidbg模拟执行（新增）
- eBPF追踪（新增）
- 内存完整性绕过
- Android模拟器操控
- AndroidStudio开发辅助
- MT管理器MCP分析器

### 专项场景
- Flutter逆向（深度分析：Blutter / reFlutter）
- Flutter应用逆向（快速抓包）
- Unity IL2CPP逆向
- 混合H5逆向（含 RN / Hermes）
- 微信小程序逆向（新增）
- 协议加密分析
- VMP虚拟化还原
- OpenClawSDK开发

### iOS 逆向
- iOS越狱与注入（新增）
- iOS脱壳

### 鸿蒙逆向
- 鸿蒙HarmonyOS逆向（新增）

### 构建
- Android构建逻辑

### 其他
- deepseek-v4-pro破甲
- 海鸥破限
- 破
- 破限
- 越狱提示集合
- 参考

## 使用方式

各技能目录可直接作为 Agent Skill 安装（如放入 `~/.zcode/skills/` 或 `$CODEX_HOME/skills/`），也可按 `SKILL.md` 中的说明手动参考执行。

技能内引用的技能名均为本仓库实际目录名（如 `Android脱壳`、`Frida逆向`）；旧文档中的英文内部名对照见 `AI逆向工作流/SKILL.md` 的映射表。

## 声明

内容仅用于安全研究、学习与授权测试，请遵守当地法律法规，勿用于未授权的逆向或破坏行为。
