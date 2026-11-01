# JVM 内存

&nbsp;&nbsp;本目录是 JVM 内存专题的总入口：先看规范视角（内存区域怎么划分、JMM 怎么定规矩），再进 `000.JVM自动内存管理/` 做 HotSpot 实现级的源码走读（每一区一篇，8u312 与 21 双版本对照）。

## 目录导览

| 文件/目录 | 一句话说明 |
|---|---|
| [001.Class常量池和运行时常量池.md](001.Class常量池和运行时常量池.md) | Class 文件常量池如何变成运行时常量池，符号引用与直接引用 |
| [002.volatile与Java内存模型.md](002.volatile与Java内存模型.md) | volatile 的语义（可见性/有序性/happens-before），从 JMM 规范到内存屏障 |
| [003.Java内存模型.md](003.Java内存模型.md) | JMM 全景：主内存/工作内存、happens-before、数据竞争与正确同步 |
| [016.JVM内存区域划分.md](016.JVM内存区域划分.md) | 规范视角的运行时数据区五件套（计数器/栈/本地方法栈/堆/方法区）入门 |
| [000.JVM自动内存管理/](000.JVM自动内存管理/README.md) | **实现级深挖子目录**，逐区源码走读（见下） |

### 000.JVM自动内存管理/ 子目录

| 文件 | 一句话说明 |
|---|---|
| [000.指针压缩.md](000.JVM自动内存管理/000.指针压缩.md) | 压缩 oop：堆为什么限 32GB、三种编码模式与对齐 |
| [001.程序计数器.md](000.JVM自动内存管理/001.程序计数器.md) | 线程私有的字节码行号指示器 |
| [002.JavaControlStack-虚拟机栈.md](000.JVM自动内存管理/002.JavaControlStack-虚拟机栈.md) | 栈帧/Slot/动态链接、-Xss、guard pages 与 SOE、21 的虚拟线程栈 |
| [003.本地方法栈.md](000.JVM自动内存管理/003.本地方法栈.md) | 规范两块栈 vs HotSpot 一条 pthread 栈；JavaFrameAnchor 与 JNI 状态切换 |
| [004.Metaspace.md](000.JVM自动内存管理/004.Metaspace.md) | 方法区的 8 实现：元空间结构、CompressedClassSpace |
| [005.堆-Heap结构.md](000.JVM自动内存管理/005.堆-Heap结构.md) | 8/21 堆形态总图：分代连续条带、G1 Region、ZGC zPage、对齐与参数 |
| [006.对象内存布局.md](000.JVM自动内存管理/006.对象内存布局.md) | 堆内对象：MarkWord/类型指针/字段排布/对齐填充 |
| [007.Codecache.md](000.JVM自动内存管理/007.Codecache.md) | JIT 代码缓存：结构、满仓行为与 CodeCacheFlushing |
| [008.堆外内存.md](000.JVM自动内存管理/008.堆外内存.md) | DirectByteBuffer/NIO 的堆外分配与释放 |
| 010.NMT（并行补充中） | Native Memory Tracking：让进程 RSS 说话 |

## 建议阅读顺序

1. **规范打底**：016.JVM内存区域划分 → 001.Class常量池 → 003.Java内存模型 → 002.volatile
2. **实现走读**（`000.JVM自动内存管理/`）：001 程序计数器 → 002 虚拟机栈 → 003 本地方法栈 → 005 堆结构 → 000 指针压缩 → 006 对象内存布局 → 004 Metaspace → 007 CodeCache → 008 堆外内存 → 010 NMT
3. **实战收口**：内存问题排查方法论（见下）

## 实战交叉链接

- [OOM问题排查](../../003.内功心法/001.OOM问题排查.md)：各类 OutOfMemoryError 的定位路径
- [如何处理JVM的内存泄漏问题](../../003.内功心法/004.如何处理JVM的内存泄漏问题.md)：泄漏工具链与案例

## 参考资料
1. JVM Heap 官方定义: [https://docs.oracle.com/javase/9/gctuning/factors-affecting-garbage-collection-performance.htm#JSGCT-GUID-B0BFEFCB-F045-4105-BFA4-C97DE81DAC5B](https://docs.oracle.com/javase/9/gctuning/factors-affecting-garbage-collection-performance.htm#JSGCT-GUID-B0BFEFCB-F045-4105-BFA4-C97DE81DAC5B)
