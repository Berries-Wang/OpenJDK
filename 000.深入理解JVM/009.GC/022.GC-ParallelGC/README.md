# ParallelGC
&nbsp;&nbsp;JDK8默认的垃圾收集器。[下面的注意事项 需要读一读](#注意事项)

&nbsp;&nbsp;若使用者对于收集器运作不太了解，手工优化存在困难的话，使用Parallel Scavenge收集器配合自适应调节策略，把内存管理的调优任务交给虚拟机去完成也许是一个很不错的选择。只需要把基本的内存数据设置好（如-Xmx设置最大堆），然后使用-XX:MaxGCPauseMillis参数（更关注最大停顿时间）或-XX:GCTimeRatio更关注吞吐量）参数给虚拟机设立一个优化目标，那具体细节参数的调节工作就由虚拟机完成了。

---

##### 当满足一定条件，对象会在老年代分配内存
![WeChat_20241123162824.jpg](./pics/WeChat_20241123162824.jpg)

## 清理流程图

> 图例约定（全仓库 GC 图统一）：**★ = STW（全局停顿）**、**~ = 并发（与用户线程并发执行）**、`[P]` = 阶段内多线程并行。
> 源码：OpenJDK8u312 `hotspot/src/share/vm/gc_implementation/parallelScavenge/`。细节版（含任务队列拆解与源码行号）见 [000.ParallelGC简介.md](./000.ParallelGC简介.md) 的"清理流程图①/②"两节。

```text
图 1: Parallel Scavenge 新生代回收(标记-复制) —— 整体 ★STW, 内部 [P] 并行

  Eden 分配失败 → VM_ParallelGCFailedAllocation(parallelScavengeHeap.cpp:323) → VM 线程 STW
      │
      ▼
┌─ PSScavenge::invoke_no_policy (psScavenge.cpp:261) ─────────────────────┐
│  根扫描[任务并行] ──┬─ OldToYoungRootsTask :410   (卡表分条带)          │
│                    └─ ScavengeRootsTask :414-424 (JNI/线程栈/代码缓存)  │
│        │                                                                │
│        ▼                                                                │
│  复制/晋升[并行] ─ copy_to_survivor_space (psPromotionManager.          │
│        │              inline.hpp:100); Survivor 满/年龄到 → Old         │
│        │              (StealTask :431 任务窃取, 深度优先)               │
│        ▼                                                                │
│  引用处理(:437-465): 软/弱/虚/FinalReference —— Finalizer 顺带处理      │
│  StringTable 清理(:470) → post_scavenge(:478) 收尾                      │
└─────────────────────────────────────────────────────────────────────────┘
      │ 晋升失败(Old 放不下, psPromotionManager.cpp:307)
      ▼
  clean_up_failed_promotion(psScavenge.cpp:711) → 转入 Full GC(图 2)
```

```text
图 2: Parallel Old 老年代回收(标记-整理三阶段) —— 整体 ★STW, 内部 [P] 并行
       (与 ParNew+CMS 退化的"单线程 Serial Old"对比: 这里的 Full GC 是并行的)

  Full GC 触发 → PSParallelCompact::invoke_no_policy (psParallelCompact.cpp:2002)
      │
      ▼
  阶段1 标记 mark      :2080/:2350  存活对象记入 ParMarkBitMap(每字1bit)
      │                (根: MarkFromRootsTask :2375-2385)
      ▼
  阶段2 汇总 summary   :2084/:1850  按块累计存活量, 算出滑动后的新地址,
      │                            dense prefix 之前不整理
      ▼
  阶段3 压缩 compact   :2091 调整根指针(:2445) → :2094 compact(:2686),
                   多线程搬移(偷任务 :2636/:2702), 存活对象滑向堆底, 无碎片
      │
      ▼
  post_compact :2098/:1025 ── 重建分配指针/自适应策略收尾

  位图结构精读: [003.ParallelOldGC 辅助数据结构-ParMarkBitMap.md](./003.ParallelOldGC%20辅助数据结构-ParMarkBitMap.md)
  对照: UseParallelOldGC=false 时同一入口走 PSMarkSweep::invoke
  (parallelScavengeHeap.cpp:426-428 二选一; PSMarkSweep 即 Serial Old 的 PS 堆适配, 单线程)
```

## 参考
1. [006.BOOKs/深入理解Java虚拟机.pdf] 3.5.5 Parallel Old收集器
2. [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/HotSpot%20Virtual%20Machine%20Garbage%20Collection%20Tuning%20Guide.pdf)
3. [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/hotspot-virtual-machine-garbage-collection-tuning-guide.pdf)

----

## 注意事项
### JVM(1.8)在-server下默认老年代回收是 PS-MarkSweep(Serial-Old)，还是Parallel Old？
答案： 看版本

“在'这个改变'<sup>[000.ParallelGC简介.md# -XX:+UseParallelOldGC ](./000.ParallelGC简介.md)</sup>之前，即便选择了ParallelGC，默认情况下ParallelOldGC并不会随即开启，而是要自己通过 -XX:+UseParallelOldGC 去选定。
  + ‘这个改变’ 指的是 -XX:+UseParallelOldGC 的应用里面的 [JDK8-ParallelOldGC作为Parallel默认Old-GC.pdf](./DOCS/JDK8-ParallelOldGC作为Parallel默认Old-GC.pdf) 的这一次OpenJDK的修改<sup>通过commit信息发现，是2012年改变的默认值</sup>，将 ’Parallel Old‘ 作为 Parallel Scavenge 搭配的Old GC
     - 在这个改变之前，即便选择了ParallelGC，默认情况下ParallelOldGC并不会随即开启，而是要自己通过 -XX:+UseParallelOldGC 去选定。
     - 参考:[JDK-6679764.pdf](./JDK-6679764.pdf)
