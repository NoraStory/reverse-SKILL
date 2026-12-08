---
name: Ghidra逆向
description: Ghidra 静态逆向（12.x，2026-12 更新：headless/PyGhidra 脚本化、Go/Rust/Swift 分析器、BSim 相似度对比、GhidraMCP 接入 LLM）。当没有 IDA 许可证或需要开源、可批量自动化的反编译器，要反编译 ELF/so、Mach-O、PE、dex，做 headless 批处理、二进制相似度对比，或希望让 AI 通过 MCP 直接操作 Ghidra 时使用。IDA 路线见「IDAPro逆向分析」。
---

# Ghidra 逆向

## 一、版本与环境（截至 2026-12）
- 最新 **12.2**（2026-10），要求 **JDK 25**；12.1 要求 JDK 21；12.0（2025-12）起默认脚本引擎改为 **PyGhidra**（旧 Jython 脚本首行加 `# @runtime Jython` 仍可运行）
- 下载：https://github.com/NationalSecurityAgency/ghidra/releases ，解压即用；Windows 启动 `ghidraRun.bat`
- 相关能力版本：Go 分析器 11.4 起支持闭包/泛型与按 API 快照套用核心库签名；Rust demangler 12.1 起移植官方实现；Swift demangler 11.1 起内置（12.1.3 起要求 `swift-demangle` 在 PATH）

## 二、GUI 基本流程
1. 新建项目 → **Import File**（ELF `.so`、Mach-O、PE、DEX 等）
2. **Analysis → Auto Analyze**：按样本勾选分析器（Go / Rust / Swift / C++ / DWARF / PDB）
3. CodeBrowser 常用操作：`g` 跳转地址、`l` 重命名、`;` 注释、`Ctrl+Shift+F` 搜索内存/字节、`Search → For Strings`、`Window → Function Call Graph` / `Call Tree`
4. 导入 IDA/Il2CppDumper 等产出的脚本时用 **Script Manager → Run Script**（如 Il2CppDumper 的 `ghidra.py`）

## 三、脚本化：PyGhidra 与 headless

### analyzeHeadless（批量/自动化）
```powershell
# Windows：support\analyzeHeadless.bat；Linux/macOS：support/analyzeHeadless
.\support\analyzeHeadless.bat E:\proj demo -import target.so -analysisTimeoutPerFile 900 `
  -scriptPath E:\ghidra_scripts -postScript ExportFunctions.java -deleteProject
```
- `-import` 支持目录与通配符；`-postScript` 在分析后执行脚本；`-deleteProject` 用完即删
- 12.0 起可加 `-mirror`；12.2 提供 `bsim_ctl` 与 `support/updateServerAllowList`

### PyGhidra（在 Python 里直接调用 Ghidra API）
```python
import pyghidra
pyghidra.start()  # 需 GHIDRA_INSTALL_DIR 指向 Ghidra 安装目录
with pyghidra.open_program("target.so", project_location="E:/proj", project_name="demo", analyze=True) as api:
    program = api.getCurrentProgram()
    print(program.getName(), program.getImageBase())
    # 之后可直接使用 ghidra.* 的 Java API，例如 ghidra.app.decompiler.DecompInterface
```

## 四、Go / Rust / Swift 样本
- **Go**：Auto Analysis 勾选 Go 分析器；Go 1.26 样本的 pclntab/`moduledata` 布局有变（见 `Go逆向` 技能），旧脚本可能失效
- **Rust**：勾选 Rust 分析器（Rust String Analyzer + demangler）；版本识别与 FLIRT 见 `Rust逆向` 技能
- **Swift / iOS**：Mach-O 加载器内置；Swift 相对指针、`__swift5_*` 段可用 Swift 分析器标注元数据

## 五、BSim：函数相似度与批量对比
- 11.4 起默认安装；用于把目标与已知版本/开源库比对，快速定位改动函数
- 命令行 `bsim_ctl`（12.2）可建库、签名、查询；GUI：`File → Add Programs to BSim Database` / `Search BSim`

## 六、GhidraMCP：让 LLM 直接操作 Ghidra
仓库：https://github.com/LaurieWired/GhidraMCP（面向 Ghidra 12.1.4，支持 headless）

```bash
# GUI 模式
# 1) Ghidra: File → Install Extensions → 选 ghidra_12.1.4_PUBLIC_*_GhidraMCP.zip → 重启
# 2) File → Configure → Developer 勾选 GhidraMCPPlugin（默认监听 127.0.0.1:8080）
uvx --from git+https://github.com/LaurieWired/GhidraMCP ghidra-mcp --ghidra-server http://127.0.0.1:8080/

# headless 模式（PyGhidra，需 GHIDRA_INSTALL_DIR）
uvx --python 3.13 --from "ghidra-mcp[headless] @ git+https://github.com/LaurieWired/GhidraMCP" ghidra-mcp --headless --binary /path/to/target --project E:\proj
```
在 MCP 客户端里添加该命令作为服务器后，即可让 AI 反编译函数、重命名、查交叉引用、列出字符串。

## 七、与 IDA 的分工
| 场景 | 选择 |
|---|---|
| 商业支持、Hex-Rays 反编译质量、FLIRT 2.0、官方 MCP | IDA（见 `IDAPro逆向分析`、`IDA反编译`） |
| 免费、开源、headless 自动化、BSim、Go/Rust 分析器、MCP | Ghidra |

## 边界
用于自有/授权样本的静态分析、恶意软件分析、兼容性研究与学习。
