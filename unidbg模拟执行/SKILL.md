---
name: unidbg模拟执行
description: 用 unidbg 在 PC 上模拟执行 Android/iOS 的 so（还原协议签名/加密算法、补 JNI 环境、无设备批量跑算法），2026-12 更新：v0.9.9、补环境套路、IOResolver、boot-server。当 App 的签名/加密在 native so 里、想脱离手机批量计算、需要还原算法做协议复现，或用 Unicorn 手工补环境太繁琐时使用。Unicorn 手动模拟见「Unicorn调试」技能，抓包与协议分析见「协议加密分析」。
---

# unidbg 模拟执行

## 一、定位
- 仓库：https://github.com/zhkl0228/unidbg ；**v0.9.9**（2026-03），仓库 2026-11 仍有提交；Maven Central 停在 0.9.6，新特性（MCP 调试、内存泄漏检测、WorkerPool）需用 GitHub Release 或 `0.9.10-SNAPSHOT`
- 基于 Unicorn / Dynarmic / Qiling 等后端，自带 Android/iOS 模拟环境（JNI、libc、linker、文件 IO）
- 与 Unicorn 手写模拟的区别：unidbg 已补好大部分 JNI 与 libc 环境，加载 so 后直接 call JNI 函数，省掉从零搭环境的工作

## 二、最小可用示例（Java）
```java
AndroidEmulator emulator = AndroidEmulatorBuilder.for64Bit().build();
emulator.getMemory().setLibraryResolver(new AndroidResolver(23));   // SDK 23 的 libc
VM vm = emulator.createDalvikVM(new File("test.apk"));              // 提供包名/签名等上下文
vm.setJni(this);                     // 当前类继承 AbstractJni，按需覆写
vm.setVerbose(true);                 // 打印 JNI 调用
DalvikModule dm = vm.loadLibrary(new File("libxxx.so"), true);
dm.callJNI_OnLoad(emulator);
DvmClass c = vm.resolveClass("com/x/Sign");
String ret = c.callStaticJniMethod(emulator,
        "sign(Ljava/lang/String;)Ljava/lang/String;", "abc");
System.out.println(ret);
```

## 三、补环境（最常见的工作量）
- 原则：**缺什么补什么**，不要预先全补。首次运行抛 `UnsupportedOperationException` 时，按异常里的类/字段/方法在 `AbstractJni` 覆写：
  - `getStaticObjectField` / `getIntField` 等静态字段（常见第一个就是 `android/os/Build->MODEL`）
  - `callStaticObjectMethod` / `callObjectMethod` / `callIntMethod` 等方法调用
- 文件 IO：so 读 `/proc/self/maps`、`/data/data/<pkg>/xxx` → 实现 `IOResolver`，把这些路径映射到宿主目录
- SSL：so 内部用 BoringSSL 校验服务端证书 → hook 校验函数返回成功，或 patch `X509_verify_cert` 相关分支，不要真联网
- 调试：`emulator.attach()` 启动远程调试（IDA 连接），配合 `vm.setVerbose(true)` 看 JNI 调用；0.9.9+ 支持 MCP 调试

## 四、HTTP 服务化（批量调用）
- 参考 unidbg-boot-server（https://github.com/anjia0532/unidbg-boot-server ，作者声明近两年不主动维护，建议自建）：`mvn package -T10 -DskipTests` 后 `java -jar target\unidbg-boot-server-0.0.1-SNAPSHOT.jar`，默认 9999 端口，示例 `/api/tt-encrypt/encrypt`
- 多线程默认关闭（`async` 开关）；高并发下每个请求用独立 emulator 或加锁，先压测再上线

## 五、Android 15/16 上的新 so
- unidbg 是 ELF 级模拟，与设备系统版本解耦，新 so 通常可直接加载
- 依赖新 libc 符号或新 JNI 行为时仍需补环境；16KB 页大小兼容性未见官方说明，遇到对齐相关报错再处理

## 六、工作流
1. jadx 找到 `native` 方法声明与 `System.loadLibrary` → 从 APK 提取对应 so
2. unidbg 加载 so → 按异常逐个补环境
3. call JNI 方法拿到输出，与真机 Frida hook 的输入输出比对
4. 一致后封装为 HTTP 服务/CLI，供协议复现与批量计算

## 边界
用于自有/授权应用的算法还原、协议兼容开发、安全研究与学习。不协助攻击他人服务、未授权数据获取。
