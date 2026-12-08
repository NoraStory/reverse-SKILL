---
name: 微信小程序逆向
description: 微信小程序逆向（2026-12：wxapkg 获取路径、PC 端 V1MMWX 加密与解密、wedecode/KillWxapkg/wxapkg 解包还原、分包处理、app-service.js 结构、小程序进程 Hook 与调试）。当需要分析微信小程序的前端代码与接口（拿到 wxapkg 解包、还原 WXML/WXSS/JS）、在 Android 上 hook 小程序 JSBridge、或开启正式版调试时使用。混合 App 内的 H5/JS 分析见「混合H5逆向」技能。
---

# 微信小程序逆向

## 一、获取 wxapkg

| 平台 | 路径 |
|---|---|
| Android（需 root） | `/data/data/com.tencent.mm/MicroMsg/<用户hash>/appbrand/pkg/` |
| iOS（越狱） | `/var/mobile/Containers/Data/Application/<UUID>/Library/WechatPrivate/<hash>/WeApp/LocalCache/release/<appid>/` |
| PC 微信 | `Documents\WeChat Files\Applet\<appid>\<n>\__APP__.wxapkg`（PC 微信 4.x 缓存目录可能不同，优先用工具自动扫描） |

- 主包为 `__APP__.wxapkg`，同目录其它 `.wxapkg` 是**分包**；分包必须与主包一起还原，否则产物大量是默认模板
- 小程序需先在微信里打开过一次才会落盘

## 二、PC 端加密（V1MMWX）
PC 端缓存的 wxapkg 可能带 6 字节头 **`V1MMWX`**（注意不是 V1MMPP），解密算法：
1. `PBKDF2(appid, salt="saltiest", iter=1000)` 派生 32 字节 key
2. AES-256-CBC 解密前 1024 字节（IV = `the iv: 16 bytes`）
3. 其余字节用 appid 倒数第 2 个字符作 XOR key（appid 少于 2 位时用 `0x66`）
4. 去掉 6 字节头即为标准 wxapkg

参考实现：https://github.com/BlackTrace/pc_wxapkg_decrypt
```bash
pc_wxapkg_decrypt.exe -wxid <appid> -in __APP__.wxapkg -out dec.wxapkg
```

## 三、wxapkg 格式与还原产物
- 明文格式：Header + Index + Data；首字节 `0xBE`，索引段前 `0xED`；头含 indexInfoLength / bodyInfoLength / fileCount，索引项为 nameLen + name + offset + size
- 还原后的核心文件：
  - `app-service.js`：逻辑层汇总（`define/require` 模块表 + `__wxAppCode__`）
  - `page-frame.html`：WXML/WXS 编译产物
  - `app-wxss.js` / 页面 `.wxss`：`setCssToHead` + `_C` 数组
  - `app-config.json`：app.json 与页面配置汇总

## 四、解包工具（状态截至 2026-12）

| 工具 | 仓库 | 状态 | 用途 |
|---|---|---|---|
| **wedecode** | https://github.com/biggerstar/wedecode | 0.10.6，活跃（约 3.5k★） | 解密 + 解包 + 还原 WXML/WXSS/WXS/JS/JSON，支持分包/插件，有 GUI |
| **KillWxapkg** | https://github.com/Ackites/KillWxapkg | 活跃（约 6k★），Go 单文件 | 自动解密/解包/工程还原/重打包/强开 F12（Hook 仅 Windows） |
| **wxapkg** | https://github.com/wux1an/wxapkg | 活跃（约 4.5k★） | Wails GUI，扫描 + 解密 + 解包 |
| unveilr | — | 仓库 404，已闭源转付费（unveiler） | 仅历史参考 |
| wxappUnpacker | https://github.com/qwerty472123/wxappUnpacker | 2021-09 归档 | 老牌 Node 解包，仅历史参考 |

```bash
# wedecode：自动识别加密包与 wxid
wedecode ./ -o out
wedecode ./pkg --out ./out            # 解包 + 还原
wedecode ./pkg --out ./out --unpack-only   # 只解包
```

## 五、Android 运行时与 Hook
- 小程序运行在独立进程 `com.tencent.mm:appbrand0`～`appbrand4`（最多 5 个）；attach 主进程 `com.tencent.mm` 看不到小程序调用
- 逻辑层为 **V8 独立 isolate**，视图层为 **XWeb**（自研 Chromium）
- JS → Java 桥：`com.tencent.mm.appbrand.commonjni.AppBrandJsBridgeBinding`；native 桥在 `libwxa-runtime-binding.so`（`NativeGlobal`）
- Frida：
  ```bash
  frida-ps -U | grep appbrand            # 找到小程序进程
  frida -U -f com.tencent.mm:appbrand0 -l hook.js
  ```
  优先 hook `AppBrandJsBridgeBinding` 看 JS 调了哪些原生能力；Frida 17 的 API 变化见 `Frida逆向` 技能
- 调试：开发版/体验版右上角「打开调试」可开 vConsole；正式版无入口，需预埋 `wx.setEnableDebug`，或 PC 端用 KillWxapkg 的 Hook 强开 DevTools

## 六、工作流
1. 定位并复制 wxapkg（主包 + 全部分包）
2. 有 `V1MMWX` 头 → 解密；再用 wedecode / KillWxapkg 解包还原
3. 在 `app-service.js` 里搜接口域名、`wx.request`、签名/加密关键词
4. 接口加密 → 配合 `协议加密分析`；需要运行时数据 → Frida hook 小程序进程

## 边界
用于自有小程序或已授权样本的安全研究、接口联调、学习。不协助未授权数据获取、绕过他人服务的安全控制或侵权。
