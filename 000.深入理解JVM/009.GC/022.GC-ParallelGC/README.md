# ParallelGC（Parallel Scavenge / Parallel Old）

&nbsp;&nbsp;JDK8 服务级机器**默认**的垃圾收集器组合（young=Parallel Scavenge 复制、old=Parallel Old 标记-整理），吞吐量优先、全程 STW、停顿内多线程并行；灵魂是**自适应调节（GC Ergonomics）**——只给 `-Xmx` 和一个目标（`MaxGCPauseMillis` 或 `GCTimeRatio`），代边界、survivor、晋升阈值全部由 `PSAdaptiveSizePolicy` 每次 GC 后自动调。前提注意：**"默认"只在 server 级机器（2 CPU + 2G-256M 内存）成立**，小容器会掉进 Serial（见 [001](./001.一次灰度环境压测JVM调优经历.md) §1.1）。

&nbsp;&nbsp;若使用者对于收集器运作不太了解，手工优化存在困难的话，把内存管理的调优任务交给虚拟机去完成也许是一个很不错的选择。

##### 当满足一定条件，对象会在老年代分配内存
![WeChat_20241123162824.jpg](./pics/WeChat_20241123162824.jpg)

## 目录导览

| 文档 | 定位 | 亮点 |
|---|---|---|
| [000.ParallelGC简介](./000.ParallelGC%E7%AE%80%E4%BB%8B.md) | 全景（双版本） | 清理流程图①②、堆布局图 3、**自适应决策闭环图 4**（8u 行号逐环）、执行链、8 vs 21 对比表、参数速查表 |
| [001.一次灰度环境压测JVM调优经历](./001.一次灰度环境压测JVM调优经历.md) | 实战复盘（2023-03） | 1.5G 容器为何默认 Serial、NewRatio=1 正优化论证、"ps_survivor 缩到 3MB"机制、**如果重来：21 怎么做** |
| [002.GC-logs](./002.GC-logs.md) | 日志解读手册 | `PSYoungGen/ParOldGen/Times/AdaptiveSize` 逐字段源码行号、Full GC 两态对照、promotion failed 形态、8u↔21 等价表、jstat、误读清单 |
| [003.ParallelOldGC 辅助数据结构-ParMarkBitMap](./003.ParallelOldGC%20辅助数据结构-ParMarkBitMap.md) | PO 深挖（双版本） | 位图/RegionData 账本、dense prefix、compact 调度、21 shadow region |

## 阅读顺序

- **上手**：本页流程图 → [000](./000.ParallelGC%E7%AE%80%E4%BB%8B.md)（§1 定位/§3.1 自适应）→ [002](./002.GC-logs.md) → [001](./001.一次灰度环境压测JVM调优经历.md)
- **源码向**：000 §3/§4（两版走读）→ [003](./003.ParallelOldGC%20辅助数据结构-ParMarkBitMap.md) → [035 全景](../035.GC清理流程全景-各收集器STW对照.md)
- **线上排障**：[002 §6 误读清单](./002.GC-logs.md) → [001 §1 现象对机制](./001.一次灰度环境压测JVM调优经历.md)

## 紧凑清理流程（细节版见 000 的"清理流程图①/②"，图例 ★=STW、[P]=并行）

```text
Eden 分配失败 → VM_ParallelGCFailedAllocation (8u parallelScavengeHeap.cpp:323 / 21 :339)
    ▼
[PSScavenge::invoke_no_policy]  8u psScavenge.cpp:261 / 21 :358   ★STW, [P]
  根扫描[并行] OldToYoungRootsTask(:410, 卡表分条带) + ScavengeRootsTask(:414-424)
      ▼
  复制/晋升[并行] copy_to_survivor_space (psPromotionManager.inline.hpp:100)
      年龄到/Survivor 满 → 晋升 Old; StealTask(:431) 任务窃取
      ▼
  引用处理(:437-465) → StringTable(:470) → post_scavenge(:478): 换向+自适应决策闭环(000 图4)
    │晋升失败(Old 放不下, psPromotionManager.cpp:307) → clean_up_failed_promotion(8u :480/:711)
    ▼
[Full GC 二选一]  8u parallelScavengeHeap.cpp:426-428 / 21 :441-446(只剩左路)
  UseParallelOldGC=on  → PSParallelCompact 三阶段(mark :2080/summary :2084/compact :2094,
                          8u; 21 = :1767/:1771/:1783)  位图账本见 003
  UseParallelOldGC=off → PSMarkSweep 串行四阶段(仅 8u; 21 已删, JEP 366→JDK-8235860)
```

## 两版差异速览

| 维度 | 8u312 | 21 |
|---|---|---|
| 默认组合 | PS+PO（server 级；arguments.cpp:1598） | **G1**（gcConfig.cpp:101），PS 为显式次选 |
| Full GC 路径 | PO（并行）或 PSMarkSweep（串行）二选一 | 仅 PO 一条（`UseParallelOldGC` flag 已不存在） |
| 并行设施 | GCTaskManager + psTasks.cpp | WorkerThreads（parallelScavengeHeap.hpp:94）+ WorkerTask |
| 自适应 | PSAdaptiveSizePolicy（决策链 停顿>吞吐>footprint） | **机制原样保留**，仅日志换 `-Xlog:gc+ergo` |
| 日志 | PrintGCDetails/PrintAdaptiveSizePolicy | -Xlog:gc / gc+ergo（等价表见 002 §4） |

## 注意事项（默认值考据，源码实证）

### JVM(1.8)在-server 下默认老年代回收是 PS-MarkSweep(Serial-Old)，还是 Parallel Old？
**答案：看版本。** 在 'JDK-6679764' 这次 OpenJDK 修改（2012 年改默认值）之前，即便选了 ParallelGC，默认 Old GC 仍是 PSMarkSweep（Serial Old 适配），需手动 `-XX:+UseParallelOldGC`；之后 Parallel Old 随 PS 默认开启——**指定 `-XX:+UseParallelGC` 即可，无需追加 `-XX:+UseParallelOldGC`**。8u312 的代码形态：该 flag 声明默认值仍是 false（globals.hpp:1434），由 `set_parallel_gc_flags`（arguments.cpp:1640-1646）在"用户未显式设置"时翻真。参考：[JDK-6679764.pdf](./JDK-6679764.pdf)、[DOCS/JDK8-ParallelOldGC作为Parallel默认Old-GC.pdf](./DOCS/JDK8-ParallelOldGC作为Parallel默认Old-GC.pdf)。

## 外部链接

- [035.GC清理流程全景-各收集器STW对照](../035.GC清理流程全景-各收集器STW对照.md) —— 各收集器阶段/STW 大矩阵（本文档的上层地图）
- 源码导读配套：[8u：GC-ParallelScavenge与ParallelOld](../../../005.OpenJDK/002.OpenJDK8u312-GA/004.GC-ParallelScavenge与ParallelOld.md)｜[21：GC-Parallel](../../../005.OpenJDK/007.OpenJDK21-GA/004.GC-Parallel.md)
- [029.GC日志框架](../029.GC日志框架/README.md) —— 统一日志体系（002 的上位篇）

## 资产说明

- PDF：`The Parallel Collector.pdf`（官方调优指南 Parallel Collector 章，目标优先级原文）、`JDK-6679764.pdf`（Parallel Old 转默认的改动单）
- DOCS/：腾讯云开发者社区两篇（Parallel GC 介绍、ParallelOldGC 默认值变更）及原版截图 png
- pics/：压测前后监控截图（`turning-before*.png`、`turning-after*.png`，[001](./001.一次灰度环境压测JVM调优经历.md) 引用）、`WeChat_20241123162824.jpg`（老年代分配条件）

## 参考

1. [006.BOOKs/深入理解Java虚拟机.pdf] 3.5.4~3.5.5（Parallel Scavenge / Parallel Old 收集器）
2. [HotSpot Virtual Machine Garbage Collection Tuning Guide](../docs-en/HotSpot%20Virtual%20Machine%20Garbage%20Collection%20Tuning%20Guide.pdf)
3. [hotspot-virtual-machine-garbage-collection-tuning-guide.pdf](../docs-en/hotspot-virtual-machine-garbage-collection-tuning-guide.pdf)
