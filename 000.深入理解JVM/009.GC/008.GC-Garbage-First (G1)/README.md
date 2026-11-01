# G1(Garbage-First Garbage Collector,垃圾优先型垃圾回收器)

&nbsp;&nbsp;G1 是目前最成熟的垃圾收集器。G1 出现的目标就是代替 CMS——CMS 作为使用最广泛的垃圾收集器，对其众多的参数进行正确的设置也是头疼的事情。因此，G1 在设计之初就希望降低程序员的负担，减少(注意，是减少)人工的介入。

&nbsp;&nbsp;本目录所有源码走读均基于两棵树对照（行号 `grep -n` 现场核实）：
- **8u312**：`005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/gc_implementation/g1/`
- **21**：`005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share/gc/g1/`

## 为什么叫 Garbage-First?

```txt
  // docs-en/Getting-Started-with-the-G1-Garbage-Collector.pdf
   G1 performs a concurrent global marking phase to determine the liveness of objects
   throughout the heap. After the mark phase completes, G1 knows which regions are
   mostly empty. It collects in these regions first, which usually yields a large
   amount of free space. This is why this method of garbage collection is called
   Garbage-First.

   在G1对全局进行标记并决定堆上对象的活跃度后，它立刻就知道堆上的哪些区域几乎是空闲的。
   标记阶段完成后，G1知道哪些区域大部分是空的，它首先在这些区域收集——这通常能产生大量
   空闲空间。这就是"垃圾优先"名字的由来。
```

## 目录导览

| 文档 | 内容一句话 |
|---|---|
| [000.G1基本概念/](./000.G1基本概念) | 入口子目录：[002.G1-Heap-Region.md](./000.G1基本概念/002.G1-Heap-Region.md)（Region 化堆/类型状态机/尺寸计算/humongous）、[008.CardTable-BitMap.md](./000.G1基本概念/008.CardTable-BitMap.md)（卡表与三族位图导引） |
| [000.停顿预测模型.md](./000.停顿预测模型.md) | G1 的心脏：`predict_will_fit` 的时间预测从哪来 |
| [001.Garbage-First之RSet.md](./001.Garbage-First之RSet.md) | Region 粒度记忆集：coarse/PRT/sparse 与指针追链 |
| [003.G1新生代大小计算.md](./003.G1新生代大小计算.md) | 三种定长 + 停顿目标反推 young region 数（两版迭代算法） |
| [004.Garbage-First的对象分配.md](./004.Garbage-First的对象分配.md) | TLAB bump → CAS 顶针 → humongous → GC 的完整分配层级（图 1 灵魂图） |
| [005.Refine线程.md](./005.Refine线程.md) | 脏卡队列的并发消化者，RSet 的写入者 |
| [006.新生代回收-YGC.md](./006.新生代回收-YGC.md) | 整个新生代的并行复制式回收 |
| [007.混合GC-Mixed_GC.md](./007.混合GC-Mixed_GC.md) | 老年代"部分回收"：CSet 选择与分轮 |
| [008.Full-GC-G1.md](./008.Full-GC-G1.md) | 8u 单线程串行 Full GC 的源码链与触发条件（撤离失败/`System.gc()`） |
| [009.优化建议-G1.md](./009.优化建议-G1.md) | 按症状（Evacuation Failure/humongous 风暴/标记追不上）找参数 |
| [010.G1-GC的关键参数.md](./010.G1-GC的关键参数.md) | 参数速查：每条含义/两版默认/何时调 + 联动图 |

外部配套（`009.GC/` 层级）：[019.对象分配之TLAB.md](../019.对象分配之TLAB.md)、[030.三色标记与SATB.md](../030.三色标记与SATB.md)、[031.G1并发标记周期源码解析.md](../031.G1并发标记周期源码解析.md)、[035.GC清理流程全景-各收集器STW对照.md](../035.GC清理流程全景-各收集器STW对照.md)、[023.OpenJDK8-18垃圾收集器的变化.md](../023.OpenJDK8-18垃圾收集器的变化.md)、[032.CMS源码解析-OpenJDK8u312.md](../032.CMS源码解析-OpenJDK8u312.md)。

## 推荐阅读顺序

```
 概念:  002 Region → 008 卡表与位图 → (外部)030 三色标记/SATB
   ↓
 分配:  004 对象分配(含 TLAB/humongous) → (外部)019 TLAB 全景 → 003 新生代大小
   ↓
 回收:  000 停顿预测 → 001 RSet → 005 Refine → 006 YGC → (外部)031 并发标记周期
        → 007 Mixed → 008 Full GC
   ↓
 调优:  010 关键参数 → 009 优化建议 → (外部)035 各收集器 STW 对照
```

## 8u312 vs 21 差异速览（详见各篇对比表）

| 维度 | 8u312 | 21 |
|---|---|---|
| region 取整方向 | **向下**（heapRegion.cpp:152） | **向上**（heapRegion.cpp:75；6G 堆 → 2MB/3072 个 vs 4MB/1536 个） |
| region 尺寸上限 | 32MB（heapRegionBounds.hpp:40），手动档也被钳 | **512MB**（:45），手动档可到 512MB |
| 默认收集器(server) | Parallel（runtime/arguments.cpp:1594-1598） | **G1**（gc/shared/gcConfig.cpp:98-101） |
| IHOP | 静态 45%（g1CollectorPolicy.cpp:947-950） | **自适应**（G1UseAdaptiveIHOP 默认 true，g1_globals.hpp:104） |
| humongous 阈值 | 全局静态量 GrainWords/2（g1CollectedHeap.cpp:1935） | 函数化 `humongous_threshold_for`（g1CollectedHeap.hpp:1183-1185） |
| RSet 存储 | coarse/PRT/sparse 位图族 | **G1CardSet**（heapRegionRemSet.hpp:51） |
| mark 位图 | Prev/Next 两张，cleanup 对调（concurrentMark.cpp:2637-2639） | 单张 `_mark_bitmap`（g1ConcurrentMark.hpp:296） |

## 本目录资料

- [docs-en/Getting-Started-with-the-G1-Garbage-Collector.pdf](./docs-en/Getting-Started-with-the-G1-Garbage-Collector.pdf)：Oracle 入门（本文档开篇引文出处）
- [docs-cn/Java-Hotspot-G1-GC的一些关键技术---美团技术团队.pdf](./docs-cn/Java-Hotspot-G1-GC的一些关键技术---美团技术团队.pdf)：中文最佳综述，与本目录结构高度对应
- [Garbage First Garbage Collector Tuning.pdf](./Garbage%20First%20Garbage%20Collector%20Tuning.pdf)、[Garbage-First-Garbage-Collector-Tuning _Oracle中国.pdf](./Garbage-First-Garbage-Collector-Tuning%20_Oracle中国.pdf)：官方调优指南
- [Java-Hotspot-G1-GC的一些关键技术-美团技术团队.pdf](./Java-Hotspot-G1-GC的一些关键技术-美团技术团队.pdf)：RSet/停顿预测模型配图
- `008.Blogs/`、`pics/`：博客摘录与本目录文档插图

## 注意
1. 新生代分区到新生代之间有引用关系无须记录：G1 的 YGC/Mixed/Full 都会全量处理新生代分区，都会被遍历。
2. G1 会将内存返还给操作系统，见 [023.OpenJDK8-18垃圾收集器的变化.md](../023.OpenJDK8-18垃圾收集器的变化.md)。
3. 8u 的 G1 Old GC（Full GC）是单线程的，非常慢，见 [008.Full-GC-G1.md](./008.Full-GC-G1.md)。

## 参考资料
1. [Java Hotspot G1 GC的一些关键技术](https://tech.meituan.com/2016/09/23/g1.html)
2. [垃圾优先型垃圾回收器调优](https://www.oracle.com/cn/technical-resources/articles/java/g1gc.html)
