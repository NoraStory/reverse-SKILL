---
name: 协议加密分析
description: 安卓 App 网络协议分析与加密算法识别速查（2026-12 更新：r0capture 明文抓取、javax.crypto/Mac hook、RegisterNatives 定位 native 算法、unidbg 还原、protobuf/JA4+）。当需要抓包分析请求、识别加密算法(AES/DES/RSA/MD5/SHA/魔改)、定位加解密/签名函数、分析请求签名(sign)参数、还原协议、处理加密的请求体/响应时使用。
---

# 协议分析与加密算法识别速查

面向对**自有或已授权**应用的协议与加密分析。目标：看懂 App 和服务器怎么通信、请求怎么加密/签名，从而分析、调试或做兼容。

## 一、抓包（先看到流量）
- **代理抓包**：PCAPdroid（+ mitm addon）/ mitmproxy / Reqable / Burp；需要用户 CA 与 SSL Pinning 绕过（见 `安卓渗透测试`）
- **不改包、不配代理**：**r0capture**（Frida 脚本，hook `SSL_read/SSL_write` 直接打印明文，可导出客户端证书）
- **eBPF 路线**：eCapture 在内核 uprobe 读 TLS 明文，适合 App 检测 Frida 的场景（见 `eBPF追踪`）
- **底层/非 HTTP**：tcpdump + Wireshark 5.x；HTTP/3 在常规代理模式下抓不到，需封 UDP/443 逼回落或用 transparent/WireGuard 模式
- **抓不到**：SSL Pinning、Flutter 自带 BoringSSL（见 `Flutter逆向`）、非标准协议 → 换 r0capture，或直接 hook 加密函数看明文

## 二、识别加密算法（看特征）

### 静态特征（jadx/apktool 里搜关键词）
搜这些字符串/类名快速定位：
- `AES` / `Cipher.getInstance` → 看模式 "AES/CBC/PKCS5Padding" "AES/ECB"
- `RSA` / `KeyFactory` / `PublicKey`
- `MessageDigest` `MD5` `SHA-256` → 摘要/签名
- `Mac` `HmacSHA256` → HMAC 签名
- `Base64` → 编码（常和加密配合）
- `DES` `DESede`（3DES）`Blowfish`
- `sign` `signature` `token` `sercet`/`secret` `appkey` `nonce` `timestamp` → 请求签名参数

### 算法指纹（识别魔改）
- **MD5**：输出 16 字节/32 hex；魔改常改初始向量或加盐
- **AES**：16 字节块；看 IV、key、模式；魔改常改 S 盒或轮数
- **RSA**：看 modulus 长度(1024/2048)、指数(常 65537)
- **CRC/自定义**：短输出、查表 → 可能是校验
- native 里的常量：`findcrypt.py`（`IDAPro逆向分析` 技能内置）或 IDA/Ghidra 的常量扫描可直接识别 AES/MD5/SHA 系列的 S 盒与初始向量

## 三、定位加解密函数（动静结合）
1. **静态**：jadx 搜 `Cipher` / `doFinal` / `getInstance`，回溯调用者
2. **动态**：用 `Frida脚本集` hook `javax.crypto.Cipher.doFinal`，打印输入输出 + 算法 + key + IV：
   ```javascript
   Java.perform(function () {
     var Cipher = Java.use('javax.crypto.Cipher');
     Cipher.doFinal.overload('[B').implementation = function (input) {
       var ret = this.doFinal(input);
       console.log('[Cipher] algo=' + this.getAlgorithm());
       console.log('  in =' + bytesToHex(input));
       console.log('  out=' + bytesToHex(ret));
       return ret;
     };
   });
   ```
3. hook `MessageDigest.digest` / `Mac.doFinal` 抓签名计算；hook `SecretKeySpec.$init` 抓 key
4. 看**最终发出的请求**：hook OkHttp 的拦截器链 / `Request.Builder.build`（OkHttp 5.x 为 Kotlin 实现，方法名与重载需在运行时枚举）

## 四、还原请求签名(sign)
App 常见套路：`sign = MD5(参数排序拼接 + secret + timestamp)`。还原步骤：
1. 抓包看请求带哪些参数、哪个是 sign
2. hook 摘要/HMAC 函数，看 sign 计算时喂进去的**原始字符串**（关键！）
3. 分析拼接规则（参数排序、分隔符、salt/secret 位置）
4. 用脚本复现 sign 计算，验证和抓包一致

## 五、native 层加密（.so 里）
逻辑在 so 里时：
1. **建立映射**：hook `RegisterNatives` 记录 Java native 方法 ↔ so 内函数地址（jnitrace 已停更、Frida 17 兼容性未验证，可自写几行 hook）
2. **hook 导出/内部函数**：用 Frida 17 API `Process.getModuleByName('libx.so').getExportByName('Java_xxx_encrypt')` 打印入参/返回
3. **静态分析算法**：IDA/Ghidra（`IDAPro逆向分析`、`Ghidra逆向`）；Rust/Go 编写的 so 见 `Rust逆向` / `Go逆向`
4. **离线复现**：用 unidbg 加载 so 直接调用（`unidbg模拟执行`），补环境后与真机输出比对
5. 需要主动调用 Java 层方法时，用 Frida `Java.choose` / `Java.cast` 调用实例方法

## 六、协议格式与传输层
- **Protobuf 无 proto**：`protoc --decode_raw < msg.bin`（只得字段号与猜测类型）；程序化处理用 blackboxprotobuf
- **TLS 指纹**：JA3 已被扩展乱序打乱，改用 JA4+（FoxIO）
- **WebSocket / gRPC**：mitmproxy 原生支持 WebSocket 与 HTTP/2；gRPC 需自写 addon 反序列化

## 工作流
1. 抓包 → 看哪些字段是加密/签名的（抓不到就 r0capture）
2. jadx 静态搜关键词定位候选函数
3. frida hook Cipher/MessageDigest/Mac/SecretKeySpec 抓明文和 key
4. 分析拼接/算法规则 → 脚本复现验证
5. native 加密 → RegisterNatives 定位 → Frida hook + IDA/Ghidra 分析 + unidbg 离线复现

## 边界
用于自有/授权应用的协议分析、兼容开发、安全研究、学习。不协助攻击他人服务、盗刷、未授权数据获取。
