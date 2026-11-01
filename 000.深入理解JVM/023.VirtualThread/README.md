# VirtualThread（虚拟线程 / Project Loom）

> - 源码基准：OpenJDK 21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（JEP 425 预览 → JEP 444 于 21 正式定稿）
> - 对照 8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`——开篇实证：8u312 里
>   `find hotspot/src -iname "*continuation*"` 与 `find src/java.base -iname "*VirtualThread*" -o -iname "*Continuation*"` 均无输出，
>   **整套机制 21 才有**
> - 平台：Linux 为主；x86_64 与 aarch64 汇编并行对照（001 §6/§7）

## 一句话本质

**VirtualThread = Scheduler（Java 类库）+ Continuation（VM）**。

平台线程执行的基础就是堆栈和寄存器——虚拟线程通过**切换载体线程上安装的堆栈**达到用少量平台线程执行海量虚拟线程的目的：

- freeze 把栈从线程栈搬进堆上的 StackChunk，thaw 再搬回来（001）；
- mount/unmount 只切换"当前线程"身份，不换内核线程（002）；
- 挂起的虚拟线程只是一份普通的堆数据：本体几百字节 + 装着栈的 chunk——百万级因此成立（003）。

## 篇目导览（建议按序阅读）

| 顺序 | 篇 | 层次 | 回答什么 |
|---|---|---|---|
| 1 | [001.Continuation实现原理](001.Continuation实现原理.md) | VM 层 | 一个 Continuation 的生死：`doYield`→`freeze_internal`→`recurse_freeze` 从栈顶向栈底逐帧搬进堆；指针相对化（abs→rel）；ContinuationEntry"户口页"压在哪；`enterSpecial`→`cont_thaw`→返回屏障怎么读档续命；x86_64/aarch64 汇编行号实证 |
| 2 | [002.虚拟线程调度与挂载](002.虚拟线程调度与挂载.md) | 类库层 | `VirtualThread.java` 走读：runContinuation / mount / unmount / park 二分支 / yieldContinuation；状态机与 Thread.State 映射；默认调度器 ForkJoinPool 的全部系统属性；**pin 专节**（原因清单、代价、FJP 补偿、观测、JEP 491 演进） |
| 3 | [003.StackChunk与GC](003.StackChunk与GC.md) | GC 层 | 栈成为堆对象：chunk 内存布局（header + 帧区 + 位图）；GC 怎么逐帧扫 oop（解释帧按槽位、编译帧按 pc 反查 oopmap）；chunk 被 GC 搬家后相对化指针为何天然免疫；宽限期与 chunk 链 |

参考资料（`001.REFS/`）：

- [JEP 444 Virtual Threads](001.REFS/JEP%20444_%20Virtual%20Threads.pdf)
- [java-core-libraries-developer-guide](001.REFS/java-core-libraries-developer-guide.pdf)
- 动手体验：[ContinuationDemo.java](../../005.OpenJDK/003.prictice-code/ContinuationDemo.java)
  （21 下 `--add-exports java.base/jdk.internal.vm=ALL-UNNAMED` 编译运行，观察 `continuation.run()` 与主循环交替打印——yield 并没有丢上下文）

## 本目录沉淀的核心认知（学习笔记存档）

1. **两把锁解耦**：Scheduler 只看见 `runContinuation` 这个 Runnable 的排队出队；Continuation 只管栈的进出。
   mount/unmount 只改身份（VM 侧即 `JVM_SetCurrentThread` 改 `JavaThread::_vthread`，jvm.cpp:3095），
   真正搬栈发生在 yield 时刻（002 图 2 泳道时序）。
2. **GC Roots 枚举与虚拟线程栈**（原 Q&A 笔记经 003 §7 源码实证后的精确版）：
   - 平台线程栈是 GC root——线程数不多，扫得过来（8 时代一直如此）；
   - **挂起中的虚拟线程没有 JavaThread，其栈不是 per-thread root**：整条栈住在堆上的 StackChunk 里，
     GC 当普通对象经 `InstanceStackChunkKlass::oop_oop_iterate → iterate_stack` 逐帧解释
     （解释帧按槽位、编译帧按 pc 反查 nmethod oopmap）——笔记里"GC 通过解析 StackChunk 获取 oop"的源码落点；
   - **挂载中的虚拟线程是例外**：载体线程栈本身是 root，且栈上 ContinuationEntry 的 `cont/chunk` 字段
     被 `JavaThread::oops_do_no_frames`（javaThread.cpp:1388-1393）显式当 root 扫。
     故"虚拟线程栈不是 GC root"精确版 = 挂起态不是 root、挂载态随载体走；
   - **惰性 thaw**：每次只 thaw 一两帧 + 返回屏障按需续搬（屏障链可以一直接力到 chunk 末帧）；
     挂起的 chunk 永不 thaw 也能被 GC 全量扫描，无需唤醒。
3. **StackChunk 设计取舍**（原 Q&A 笔记 → 003 §4 源码对应）：
   - "每帧一个对象"（plenty of allocations, still need to walk stack）被否，改为**多帧共居一个 chunk**；
   - chunk 在被 GC"看见"（transform 进 GC 模式）之前可变（可继续追加帧），之后固定——即笔记里的"宽限期（grace period）"；
   - 固定后再 freeze 就**新开 chunk 挂 parent 链**（add a new StackChunk if the previous one is fixed）；
   - 拷贝在缓存里做几乎免费：fast path 一把 memcpy（continuationFreezeThaw.cpp:656-720），
     摊销预算 100~150ns/次（:75-93 文件头注释）。
4. **pin 现状与演进**：21 里 `synchronized`（MONITOR）、native/JNI 帧（NATIVE）、VM critical section（CS）
   三类原因钉住虚拟线程（freeze 失败枚举 `freeze_pinned_cs/native/monitor` 实证）；
   观测 `-Djdk.tracePinnedThreads=full|short` + JFR `jdk.VirtualThreadPinned`；
   JDK 24 JEP 491 修复 synchronized pinning，native pin 仍在。

## 相关链接

- 前置：[../002.JVM内核/003.JVM函数调用的栈帧](../002.JVM内核/003.JVM函数调用的栈帧.md)（freeze/thaw 搬的就是这些帧）
- 前置：[../002.JVM内核/004.JavaThread与线程体系](../002.JVM内核/004.JavaThread与线程体系.md)（平台线程与 GC root 扫描的底座）
- 栈的演进：[../008.JVM内存/000.JVM自动内存管理/002.JavaControlStack-虚拟机栈](../008.JVM内存/000.JVM自动内存管理/002.JavaControlStack-虚拟机栈.md)
  ——从"每线程一根固定栈"到"栈是堆对象"，本目录是这条线的终点
- 本目录 `002.vmSymbols_hpp宏展开.md` 为空占位，暂无内容
