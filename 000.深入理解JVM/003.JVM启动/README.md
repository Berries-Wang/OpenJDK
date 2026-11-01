# 003.JVM启动

`java Hello` 背后发生了什么：从 C 启动器（launcher，`java` 这个可执行文件背后的 C 程序）到 HotSpot 建堆、再到用户 `main()` 执行与 `DestroyJavaVM` 收尾的全链路源码走读。以 Linux（x86_64 / aarch64）为平台主线。

## 文章导览与阅读顺序

| 顺序 | 文档 | 内容 |
|---|---|---|
| 1 | [001.JDK8启动流程.md](001.JDK8启动流程.md) | 8u312 全链路：`jdk/src/share/bin/main.c:93` → `java_md_solinux.c` 的 CreateExecutionEnvironment/LoadJavaVM → `JavaMain` → `Threads::create_vm`（`hotspot/src/share/vm/runtime/thread.cpp:3334`）与 `init_globals` 清单 → LoadMainClass → DestroyJavaVM |
| 2 | [002.JDK21启动流程.md](002.JDK21启动流程.md) | 21 GA 同链路：`src/java.base/share/native/launcher/main.c:57` → 模块化运行时（lib/modules/JIMAGE/jrt）→ `create_vm` → init_globals 拆两段 → System.initPhase1/2/3 模块引导 → GCConfig 默认 G1 |
| 3 | [003.JDK8-vs-JDK21启动对比.md](003.JDK8-vs-JDK21启动对比.md) | 两版逐维度对比表 + 双列对照图 + 演进动机（模块化/启动速度/可维护性） |
| 4 | [001.Universe初始化/README.md](001.Universe初始化/README.md) | 建堆下钻：`universe_init` → `initialize_heap` → `reserve_heap`（ReservedSpace 预留、压缩 oop 三档），8 与 21 对照 |

建议先读 001 建立骨架（8 的链路最"裸"），再读 002 看模块化改造改了哪些环节，然后用 003 对照收束；建堆细节按需下钻 004（Universe）。

## 目录结构

```
003.JVM启动/
  README.md                        <- 本导览
  001.JDK8启动流程.md               <- 8u312 全链路（Linux 为主）
  002.JDK21启动流程.md              <- 21 GA 全链路（模块化运行时）
  003.JDK8-vs-JDK21启动对比.md      <- 两版逐维度对比
  001.Universe初始化/README.md      <- 建堆（universe_init）下钻
  pics/                            <- 插图
```

## 源码树对照（速查）

| | 8（8u312） | 21（GA） |
|---|---|---|
| launcher 入口 | `jdk/src/share/bin/main.c:93` | `src/java.base/share/native/launcher/main.c:57` |
| Unix 平台层 | `jdk/src/solaris/bin/java_md_solinux.c` | `src/java.base/unix/native/libjli/java_md.c` |
| create_vm | `hotspot/src/share/vm/runtime/thread.cpp:3334`（单数） | `src/hotspot/share/runtime/threads.cpp:409`（复数） |
| 全局初始化 | `init.cpp:95` 一段（显式清单） | `init.cpp:115`+`:149` 两段（仍显式，无表驱动） |

## 调试方式

调试版 JDK 构建见 [005.OpenJDK/001.OpenJDK代码调试解决方案.md](../../005.OpenJDK/001.OpenJDK代码调试解决方案.md)；各篇末尾附 gdb 断点示例（行号与源码树一一对应）与启动期日志开关（8：`-verbose:class`、`_JAVA_LAUNCHER_DEBUG=ON`；21：`-Xlog:class+load`、`-Xlog:module`、`-Xlog:os+thread`）。

## 相关目录

- [002.JVM内核](../002.JVM内核/000.JVM内核全景.md) — create_vm 之后 VMThread/解释器如何接力
- [008.JVM内存](../008.JVM内存/README.md) — ReservedSpace/堆布局/指针压缩
- [009.GC](../009.GC/README.md) — 启动期选出的各收集器
