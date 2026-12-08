---
name: 鸿蒙HarmonyOS逆向
description: HarmonyOS NEXT（纯血鸿蒙 5.x/6.x/7）应用逆向（2026-12：版本与 API Level、HAP/HSP/APP 包结构、ark_disasm 反汇编 abc、abcde/arkdecompiler 反编译、hdc 命令、三层 Hook 思路、hap-sign-tool 重签名）。当拿到 .hap/.hsp/.app 包需要解包、分析 ArkTS 逻辑（ets/modules.abc）、查看 module.json 权限与组件、分析 so、抓包、重打包签名，或在鸿蒙设备上做动态分析时使用。
---

# HarmonyOS NEXT 应用逆向

## 一、版本与 API Level

| HarmonyOS | API | HarmonyOS | API |
|---|---|---|---|
| 5.0.0 | 12 | 5.1.0 | 18 |
| 5.0.1 / 5.0.2 | 13 / 14 | 5.1.1 | 19 |
| 5.0.3 / 5.0.4 | 15 / 16 | 6.0.0（2025-09）| 20 |
| 5.0.5 / 5.1.0 前 | 17 | 6.0.1 / 6.0.2 | 21 / 22 |
| 6.1.0 / 6.1.1 | 23 / 24 | 7（2026-07 Beta）| 26 |

官方版本序列为 5.1.1(19) → 6.0.0(20)，**不存在官方“5.2”开发者版本**。包内没有 `classes.dex` 即为纯血鸿蒙；若有 `config.json` 则是旧 FA 模型。

## 二、包结构

| 文件 | 说明 |
|---|---|
| `.app` | 上架包（ZIP），内含多个 HAP/HSP + `pack.info` |
| `.hap` | 可安装模块（entry / feature） |
| `.hsp` | 动态共享包，结构同 HAP |
| `.har` | 静态库，编译进使用方的 `.abc`，包内不可见 |

HAP 内部：
- `module.json`：由 `module.json5` + `app.json5` 编译合并，相当于 AndroidManifest（abilities、`requestPermissions`、`metadata`、导出组件）
- `resources.index`：二进制资源索引（≈ resources.arsc）
- `ets/modules.abc`：**ArkTS 字节码（PANDA），核心分析目标**
- `libs/arm64-v8a/*.so`：NAPI 原生层（≈ JNI），libc 为 musl，链接器 `ld-musl-aarch64.so.1`
- `resources/base/profile/*.json`：`network_config.json`、`main_pages.json` 等

构建链：hvigor（`hvigorfile.ts`）→ `es2abc` 生成 `.abc`；ArkGuard 做混淆；依赖用 ohpm。

## 三、静态分析流程

1. **解包**：HAP/APP 改后缀为 `.zip` 解压，或用 SDK 自带工具：
   ```powershell
   java -jar app_unpacking_tool.jar --mode hap --hap-path xxx.hap --out-path out
   # SDK 位置：<DevEco SDK>/default/openharmony/toolchains/
   ```
2. **反汇编 abc**：
   ```powershell
   ark_disasm ets\modules.abc modules.pa     # abc → Panda 汇编（.pa）
   ```
3. **反编译为伪代码/TS**（工具状态 2026-12）：
   | 工具 | 仓库 | 状态 |
   |---|---|---|
   | **abcde** | https://github.com/Yricky/abcde | 活跃；`--dump-class` / `--dump-index`，实验性反编译 |
   | **arkdecompiler** | https://github.com/jd-opensource/arkdecompiler | 京东开源，2026-07 仍更新 |
   | abc-decompiler | https://github.com/ohos-decompiler/abc-decompiler | 2024-12 后停更，基于 jadx |
   | ReArk | https://github.com/lkimuk/ReArk | 桌面一体化分析（HAP/APP/ABC），社区称闭源 |
   | 资料索引 | https://github.com/ohos-decompiler/Awesome-HarmonyOS-Reverse-Engineering | 中文教程汇总 |
   反编译结果需与 `modules.pa` 汇编对照核验，不要只信伪代码。
4. **资源**：`module.json` 直接读；`resources.index` 用 abcde 的 `--dump-index` 或 ReArk 导出。
5. **so**：IDA/Ghidra 直接分析。运行时关键库：`libark_jsruntime.so`（ArkTS 运行时）、`libace_napi.z.so`（NAPI），系统 NAPI 库在 `/system/lib/module/*.z.so`。
6. **加密 abc**：应用市场下载的包可能对 abc 加密（PANDA 魔数不符，所有反编译器失败），需换非市场渠道的包。

## 四、hdc 常用命令

```bash
hdc list targets                       # 设备列表
hdc tconn IP:port                      # 无线连接
hdc shell ls / hdc shell hilog | grep -iE 'arkts|bundleName'
hdc file send local remote             # 推文件
hdc file recv remote local             # 拉文件
hdc install -r xxx.hap / hdc uninstall <bundleName>
hdc fport tcp:8080 tcp:8080            # 主机 → 设备
hdc rport tcp:8080 tcp:8080            # 设备 → 主机（设备访问主机代理，抓包用）
hdc fport ls / hdc fport rm tcp:8080 tcp:8080
hdc fport tcp:9222 localabstract:webview_devtools_remote_<pid>   # ArkWeb DevTools
hdc shell aa start -D -a EntryAbility -b com.xxx                   # 调试模式拉起
hdc kill -r                            # hdc 服务异常时重启
```

## 五、抓包
- Network Kit 的 HTTPS **默认信任系统预置 CA 与用户安装的 CA**；用户 CA 目录 `/data/certificates/user_cacerts/{userid}`（userid 从 100 起）
- 抓不到时检查 `resources/base/profile/network_config.json`：`"trust-current-user-ca": false` 关闭了用户 CA，或配置了 `pin-set` 证书锁定
- 主机开代理后用 `hdc rport tcp:PORT tcp:PORT` 让设备访问主机代理

## 六、动态分析与 Hook（前提：可调试环境）
真机 bootloader 锁定且无官方 root，Frida 官方不支持 HarmonyOS。可用路线：
- **root 模拟器**：社区修改版（wuxianlin `harmonyos_next_emulator_mod`，把 `ohos.para` 的 `const.debuggable=1` 打开）
- **Frida**：仅原生层——为 musl 重编译的 frida-gadget（`MnyZhao/HarmonyOs-Frida`），需要 root
- **三层 Hook 思路**（参考 `revalue-o/HarmonyOS-Next-Hook-demo`）：
  1. Native：ptrace 注入 + PLT Hook
  2. NAPI：入口 16 字节 inline patch 跳到汇编桩，伪造返回值
  3. ArkTS：`aa start -D` 调试模式 → Ark Inspector → WebSocket CDP `Debugger.pause` + `callFunctionOn` 注入 es2abc 编译的 `.abc`，monkey-patch `globalThis.requireNapi`

## 七、重打包与签名
签名三件套：`.p12`（密钥库+私钥）、`.cer`（证书）、`.p7b`（Profile，分调试/发布）。设备只接受华为根证书链签发的证书，**不能用自签绕过**；调试签名需用自己账号在 AGC 申请，且只对本人设备有效。

```bash
# 重打包后用自有调试证书签名（bundleName 需与 Profile 一致）
java -jar hap-sign-tool.jar sign-app -mode localSign -signAlg SHA256withECDSA `
  -keystoreFile debug.p12 -keystorePwd <pwd> -keyAlias <alias> -keyPwd <pwd> `
  -profileFile debug.p7b -appCertFile debug.cer -inFile repacked.hap -outFile signed.hap

# 校验并导出证书链 / Profile
java -jar hap-sign-tool.jar verify-app -inFile x.hap -outCertChain c.cer -outProfile p.p7b
```
重新打包时保持 `module.json`、`resources.index`、`ets/` 路径不变；签名信息嵌在 ZIP 中央目录之前（类似 APK v2/v3）。

## 八、工作流
1. 确认版本/API → 解包（zip 或 app_unpacking_tool）
2. 读 `module.json`（组件、权限、入口 ability）
3. `ark_disasm` 反汇编 + abcde/arkdecompiler 看伪代码，搜接口/签名/校验关键词
4. so 用 IDA/Ghidra；接口加密配合 `协议加密分析`
5. 需要动态验证 → 搭可调试环境，按三层 Hook 选层下手
6. 需要改包 → 重打包 + 自有证书签名 + `hdc install`

## 边界
用于自有应用或已授权样本的安全研究、兼容性开发、学习。不协助盗版、绕过他人服务的安全控制或未授权攻击。
