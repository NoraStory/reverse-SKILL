---
name: eBPF追踪
description: Android eBPF 追踪（2026-12：bpfloader 与 GKI 内核要求、Android 14–17 的 BPF 变化、bpftrace/stackplz/eCapture 实践）。当 App 检测 ptrace/Frida 导致常规调试与 hook 被发现，需要在不注入、不 attach 的情况下观察 syscall/文件访问/TLS 明文，或要做内核级行为追踪时使用。libc 层 hook 见「Frida脚本集」，直接 svc 的分析见「SVC指令追踪」。
---

# Android eBPF 追踪

## 一、为什么用 eBPF
eBPF 程序跑在内核里，**不注入目标进程、不 ptrace**，目标 App 的反调试/反 Frida 检测基本看不到。代价：需要 root（或特权 shell）和支持 BPF 的 GKI 内核。

## 二、Android 的 BPF 支持
- 系统启动时 `bpfloader` 加载 `/system/etc/bpf/*.o`，程序与映射 pin 到 `/sys/fs/bpf/prog_*`、`/sys/fs/bpf/map_*`；网络侧另有 `netbpfload`（Connectivity 模块）
- GKI 默认开启 `CONFIG_BPF_SYSCALL` / `BPF_JIT` / `CGROUP_BPF` / `KPROBES` / `DEBUG_INFO_BTF`
- 内核版本：Android 14 → 6.1/5.15；Android 15 → 6.6/6.1；Android 16 → 6.12/6.6
- Android 16（kernel 6.12）BPF 工具链转向 CO-RE，并提供“现代 BPF”加载器；Android 17 QPR2 引入统一的内核遥测框架（要求 GKI 6.1+）
- 第三方 App 受 SELinux 限制无法自行加载 BPF，需在 `adb shell su` 下运行工具

## 三、环境检查
```bash
adb shell
su
uname -r                              # 内核 ≥ 5.10（stackplz 要求）
ls /sys/kernel/btf/vmlinux            # BTF 必须存在
ls /sys/fs/bpf/                       # 已 pin 的程序/映射
zcat /proc/config.gz | grep -E 'BPF|KPROBE|FTRACE'   # 部分设备可用
```
syscall tracepoint 依赖 `CONFIG_FTRACE_SYSCALLS`，未开启时用 kprobe 替代。

## 四、工具

| 工具 | 仓库 | 要求 | 用途 |
|---|---|---|---|
| **stackplz** | https://github.com/SeeFlowerX/stackplz | root，内核 ≥5.10 | Android 上的 syscall / uprobe / 硬件断点追踪，输出调用栈 |
| **eCapture** | https://github.com/gojue/ecapture | root，arm64 内核 ≥5.5 | 不 hook SSL 函数，直接用 eBPF 读 TLS 明文（uprobe 定位 OpenSSL/BoringSSL/GnuTLS），参数以 `--help` 为准 |
| bpftrace | https://github.com/bpftrace/bpftrace | 自行交叉编译 | 官方文档支持 Android uprobe 语法：`uprobe:"/system/app/Foo/Foo.apk!/lib/arm64-v8a/libfoo.so"` |

## 五、典型用法
1. **看目标 App 走了哪些 syscall**（代替 ptrace 跟踪，避免触发反调试）：
   ```bash
   adb shell
   su
   stackplz --help        # 按目标 pid/进程名过滤 syscall，并打印调用栈
   ```
2. **抓 TLS 明文但不动 App**：
   ```bash
   su
   ecapture tls --help    # 选择目标进程与 TLS 库，输出明文到文件/终端
   ```
   适合 App 对 `SSL_read/SSL_write` 做了完整性校验或 Frida 检测的场景。
3. **定位直接 `svc` 的调用点**：用 stackplz 记录 syscall 与用户态调用栈，再回到 IDA/Ghidra 看对应地址（见 `SVC指令追踪`）。

## 六、限制与现实
- 必须 root + GKI 内核 + BTF；厂商旧内核（<5.10）基本不可用
- eBPF 只能观察与有限改写（kprobe 改返回值需要 BPF_PROG_TYPE_KPROBE + bpf_override_return，仅对特定错误路径有效），**不是通用 hook 框架**；改行为仍需 Frida/LSPosed（见 `Root方案与隐藏`、`Frida脚本集`）
- 工具链版本与内核耦合，升级系统后需重新验证

## 边界
用于自有设备与授权样本的安全研究、恶意软件分析、反检测机制学习。不协助攻击他人设备或系统。
