# 002.JVM内核

> HotSpot C++ 内核模块的源码级走读，基于 **OpenJDK 8u312**（`../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`，前缀 `hotspot/src/`）与 **OpenJDK 21 GA**（`../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`，前缀 `src/hotspot/`）双版本对照；平台相关内容 x86_64 与 aarch64 并列，操作系统以 Linux 为主。所有行号经 `grep -n` 实证。

## 目录导览

| 文档 | 主题 | 一句话 |
|---|---|---|
| [000.JVM内核全景.md](000.JVM内核全景.md) | 总纲 | 六大子系统鸟瞰 + share/cpu/os 平台抽象层 + 一次方法调用串场 |
| [001.VMThread模块.md](001.VMThread模块.md) | VMThread / VM_Operation | 管家线程、VMOperationQueue 优先级、loop() 主循环；21 的 Handshake 化（JEP 312） |
| [002.字节码解释器.md](002.字节码解释器.md) | 解释器双实现 | CppInterpreter switch 大循环 vs TemplateInterpreter 模板汇编；双平台寄存器绑定表 |
| [003.JVM函数调用的栈帧.md](003.JVM函数调用的栈帧.md) | 栈帧 | 解释器帧/编译帧布局、`_last_Java_sp` 锚 |
| [004.JavaThread与线程体系.md](004.JavaThread与线程体系.md) | 线程体系 | Thread↔JavaThread↔OSThread↔pthread 四层、状态机、ThreadSMR、虚拟线程边界 |
| [005.JVM内存分配与管理.md](005.JVM内存分配与管理.md) | 内存原语 | reserve/commit 两级模型（mmap PROT_NONE）、C++ 对象六家族、页大小平台差异 |

## 建议阅读顺序

1. **[000 全景](000.JVM内核全景.md)** 先建立地图：知道 Threads / Interpreter / JIT / Runtime / GC / Memory 六块怎么咬合、`share` 与 `cpu/`、`os/` 目录怎么配合。
2. **[005 内存](005.JVM内存分配与管理.md)** 打底：reserve/commit 是堆、元空间、CodeCache 共同的地基。
3. **[002 解释器](002.字节码解释器.md) → [003 栈帧](003.JVM函数调用的栈帧.md)**：字节码怎么被逐条执行、帧怎么摆。
4. **[004 线程体系](004.JavaThread与线程体系.md) → [001 VMThread](001.VMThread模块.md)**：谁在执行（JavaThread/状态机），以及需要全局一致性的活怎么排队（VMOp/安全点/握手）。

## 写作约定

- 每篇结构统一：§JDK8 源码走读 → §JDK21 源码走读 → §8 vs 21 对比表 → §相关文档。
- 平台相关内容（寄存器、汇编、调用约定、OS 绑定）x86_64 与 aarch64 并列给出，均引对应 `cpu/x86`、`cpu/aarch64` 源码并配对比表；操作系统一律以 Linux 为主（`os/linux/`）。
- 源码路径为仓库根相对路径 + `grep -n` 实证行号，可直接跳转核对。
- 术语首次出现给白话解释；ASCII 图示均编号加标题。

延伸：启动链见 [../003.JVM启动/](../003.JVM启动/001.JDK8启动流程.md)；安全点见 [../016.SafePoint/000.安全点-SafePoint.md](../016.SafePoint/000.安全点-SafePoint.md)；JIT 见 [../028.JIT/](../028.JIT/001.晚期%28运行期%29优化.md)；执行引擎概念见 [../022.JVM执行引擎/003.执行引擎/README.md](../022.JVM执行引擎/003.执行引擎/README.md)；GC 见 [../009.GC/README.md](../009.GC/README.md)。
