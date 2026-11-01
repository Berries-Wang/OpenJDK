# ParNew + CMS
&nbsp;&nbsp;对于ParNew + CMS 的组合，实际案例分析请参考资料 [从实际案例聊聊Java应用的GC优化.pdf](./从实际案例聊聊Java应用的GC优化.pdf) 以及 [Java中9种常见的CMS-GC问题分析与解决.pdf](./Java中9种常见的CMS-GC问题分析与解决.pdf)。

&nbsp;&nbsp;以上资料详细讲述了GC的案例以及分析与解决方案，那么在这里，主要是通过源代码了解理论知识，如CMS的过程，Concurrent Mode Failure、碎片化

## 源码分析路径
&nbsp;&nbsp;当对象内存分配失败了，就会触发GC。以此作为分析的切入点,开始分析ParNew + CMS 源代码
```c
    
```
## 内存分区(OpenJDK1.8)
- <img src = "./pics/jsgct_dt_006_prm_gn_sz_new.png"/>
- + Virtual 即虚拟内存(未使用的内存，在初始化JVM堆或者元空间时进行的预留空间操作就是申请虚拟地址空间，即虚拟内存)，即UnCommit的内存。虚拟内存之前的是已经使用的内存，即commited的内存。
    -  [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/HotSpot%20Virtual%20Machine%20Garbage%20Collection%20Tuning%20Guide.pdf)
    - [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/hotspot-virtual-machine-garbage-collection-tuning-guide.pdf)

## 关于CMS-Full GC
1. 阅读[CMS介绍](./001.CMS（Concurrent%20Mark%20Sweep）介绍.md)可知，当并发失败,CMS会退化为单线程的Ful GC，性能会更差
2. [/深入理解Java虚拟机.pdf](../../../006.BOOKs/深入理解Java虚拟机.pdf) 中 CMS 小节另有表述，容易让人以为"CMS 的 Full GC 不是单线程的"，不要弄混了。<!-- 修订: 8u312 源码实证——并发失败退化路径 CMSCollector::do_compaction_work(concurrentMarkSweepGeneration.cpp:2028) 调 GenMarkSweep::invoke_at_safepoint(memory/genMarkSweep.cpp:55)，该文件无任何并行 worker 逻辑，全程单线程，即 Serial Old 式 Full GC(CMS:MSC)，与第 1 点一致。容易混淆的点：ParNew 的 Minor GC 是并行多线程；CMS 正常并发周期的初始/重新标记也可并行(CMSParallelInitialMarkEnabled/CMSParallelRemarkEnabled)；但退化 Full GC 是单线程。 -->

---

## CMS 清理周期流程图

> 图例约定（全仓库 GC 图统一）：**★ = STW（全局停顿）**、**~ = 并发（与用户线程并发执行）**、`[P]` = 阶段内多线程并行。
> 源码树：OpenJDK8u312（`005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/gc_implementation/concurrentMarkSweep/`，下称 `cms/`）。逐行精读见 [../032.CMS源码解析-OpenJDK8u312.md](../032.CMS源码解析-OpenJDK8u312.md)。

```text
图 1: ParNew + CMS 清理周期全景（含 concurrent mode failure 退化箭头）

  老年代占用 ≥ 启动阈值(未显式设置时按公式推导: (100-MinHeapFreeRatio)
  + CMSTriggerRatio×MinHeapFreeRatio/100 = (100-40)+80×40/100 = 92%,
  init_initiating_occupancy cms/concurrentMarkSweepGeneration.cpp:290-296)
        │  ConcurrentMarkSweepGeneration::should_concurrent_collect :1646
        ▼
┌─ CMS 后台线程(CMSThread) 状态机: CMSCollector::collect_in_background :2256 ────────┐
│                                                                                    │
│  ① InitialMarking 初始标记 ★[P]  VM_CMS_Initial_Mark(cms/…Generation.cpp:2368)     │
│     └─ 只标记 GC Roots 直接关联对象, 不复制; 新生代整体当作"根源"                  │
│        (MarkRefsIntoClosure, checkpointRootsInitialWork :3684)                     │
│                 │                                                                  │
│                 ▼                                                                  │
│  ② Marking 并发标记 ~  markFromRoots :3792                                         │
│     └─ 沿对象图遍历并闭包染色; 用户线程照常运行, 改动写进脏卡→modUnionTable        │
│                 │                                                                  │
│                 ▼                                                                  │
│  ③ Precleaning 预清理 ~  preclean :4522                                            │
│  ④ AbortablePreclean 可中止预清理 ~  abortable_preclean :4559                      │
│     └─ 提前消化脏卡, 目的是缩短 ⑤ 的 STW 时间(可提前溜走)                          │
│                 │                                                                  │
│                 ▼                                                                  │
│  ⑤ FinalMarking 重新标记 ★[P]  VM_CMS_Final_Remark(:2412)                          │
│     └─ checkpointRootsFinal :5035 增量更新: 修正 ②~④ 期间引用变动的对象标记        │
│                 │                                                                  │
│                 ▼                                                                  │
│  ⑥ Sweeping 并发清除 ~  sweep :6346                                                │
│     └─ 标记-清除: 只把死亡对象的空间归还空闲列表, 不移动存活对象 → 留下碎片        │
│                 │                                                                  │
│                 ▼                                                                  │
│  ⑦ Resizing ~ compute_new_size  →  ⑧ Resetting 并发重置 ~ reset :6571 → Idling     │
│     └─ 清空标记位图/工作栈, 为下一轮周期做准备                                     │
└────────────────────────────────────────────────────────────────────────────────────┘
   ▲   │ 并发期间(②~⑥)用户线程仍在分配、晋升
   │   │ 若 CMS 预留的老年代空间被耗尽(晋升/分配失败):
   │   │   ParNewGeneration::collect(parNew/parNewGeneration.cpp:923)
   │   │   → handle_promotion_failed :888
   │   │   日志打印 " (concurrent mode failure)"
   │   │   (report_concurrent_mode_interruption cms/…Generation.cpp:1736-1746)
   │   ════════════════════▼═══ 退化(degrade) ═══════════════════════
┌─ Serial Old 式 Full GC("CMS:MSC") ★ 单线程, 整个收集周期报废重来 ────────────────────┐
│  CMSCollector::do_compaction_work :2028                                              │
│    → GenMarkSweep::invoke_at_safepoint :2087 (memory/genMarkSweep.cpp:55)            │
│  标记-清除-整理一次做完, 单线程全停顿; 结束后 CMS 状态机从头开始新周期               │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

- 浮动垃圾：②~⑥ 期间新产生、本轮标记已经覆盖不到的对象，只能等下一轮（① 重新开始）。
- 碎片堆积 + `CMSFullGCsBeforeCompaction` 控制多少次退化 Full GC 做一次整理（配合 `-XX:+UseCMSCompactAtFullCollection`）。

---

## CMS 收集器参数
### 1. -XX:+UseCMSCompactAtFullCollection
-XX:+UseCMSCompactAtFullCollection 是 JVM 的一个参数，用于控制 CMS（Concurrent Mark-Sweep）垃圾收集器 的行为。具体来说，它决定了在发生 Full GC 时，是否对老年代（Old Generation）的内存空间进行压缩整理（Compaction）

CMS 垃圾收集器在并发清理阶段不会对内存进行压缩，这可能导致内存碎片问题。内存碎片会使得老年代虽然有足够的空闲内存，但无法分配连续的大对象，从而触发不必要的 Full GC。启用内存压缩可以解决这个问题，但会增加 Full GC 的停顿时间

### 2. -XX:+UseConcMarkSweepGC
启用 CMS 垃圾收集器

### 3. -XX:CMSFullGCsBeforeCompaction=5
设置在执行多少次 Full GC 后才进行一次内存压缩。默认值为 0，表示每次 Full GC 都进行压缩。

示例：

-XX:CMSFullGCsBeforeCompaction=5 表示每 5 次 Full GC 才进行一次内存压缩

### 4. -XX:CMSInitiatingOccupancyFraction
该参数用于设置老年代内存使用率的阈值。当老年代的内存使用率达到这个百分比时，CMS 垃圾收集器会启动并发收集周期。

例如，-XX:CMSInitiatingOccupancyFraction=75 表示当老年代内存使用率达到 75% 时，触发 CMS 并发收集。

默认情况下，-XX:CMSInitiatingOccupancyFraction 的值是 -1，这意味着 JVM 会根据运行时的实际情况自动选择一个合适的值。

如果没有显式设置该参数，JVM 通常会使用一个保守的默认值（例如 92%）。

### 5. -XX:+CMSParallelRemarkEnabled 
-XX:+CMSParallelRemarkEnabled 是 JVM 的一个参数，用于控制 CMS（Concurrent Mark-Sweep）垃圾收集器 的行为。具体来说，它决定了在 CMS 垃圾收集器的 重新标记阶段（Remark Phase） 是否启用并行化处理。

### 6. -XX:+CMSClassUnloadingEnabled
-XX:+CMSClassUnloadingEnabled 是 JVM 的一个参数，用于控制 CMS（Concurrent Mark-Sweep）垃圾收集器 是否支持 类卸载（Class Unloading）。具体来说，它决定了在 CMS 垃圾收集周期中，是否可以卸载不再使用的类及其元数据。
- 在 JDK 8 及更早版本中，-XX:+CMSClassUnloadingEnabled 默认是 禁用的。

### 7. -XX:-UseParNewGC 
-XX:-UseParNewGC 是 Java 虚拟机（JVM）中的一个命令行参数，用于禁用 ParNew GC（Parallel New Garbage Collector）。ParNew GC 是一种并行的垃圾回收器，通常与 CMS（Concurrent Mark-Sweep）垃圾回收器一起使用，特别是在多处理器环境下，能够提高新生代垃圾回收的并行性。

---

## 参考
1. [006.BOOKs/深入理解Java虚拟机.pdf] 3.5.6 CMS收集器
2. [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/HotSpot%20Virtual%20Machine%20Garbage%20Collection%20Tuning%20Guide.pdf)
3. [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/hotspot-virtual-machine-garbage-collection-tuning-guide.pdf)