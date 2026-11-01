# Universe 初始化（建堆那一站）：8u312 与 21 对照

> - 源码树：8 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（注意 8 的线程模块文件是单数 `hotspot/src/share/vm/runtime/thread.cpp`）；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（`src/hotspot/share/runtime/threads.cpp`）。下文路径均为仓库根相对路径，行号经 grep 实证。
> - 上游入口：[001.JDK8启动流程.md](../001.JDK8启动流程.md) / [002.JDK21启动流程.md](../002.JDK21启动流程.md) 的 `init_globals` 一节。
> - 原始调用链（保留自旧版，行号修正为 8u312 实证）：

```
JNI_CreateJavaVM            hotspot/src/share/vm/prims/jni.cpp:5191
  -> Threads::create_vm     hotspot/src/share/vm/runtime/thread.cpp:3334 (调用点 jni.cpp:5250)
       -> init_globals      hotspot/src/share/vm/runtime/init.cpp:95
            -> universe_init        hotspot/src/share/vm/memory/universe.cpp:647
                 -> Universe::initialize_heap()   universe.cpp:809
```

---

## 1.框线调用树（8u312 主干）

**图 1：universe_init 全景（8u312，Linux）**

```
+---------------------------------------------------------------+
| init_globals()                    init.cpp:95                 |
|   ... codeCache/VM_Version/stubs 先行 ...                      |
+-------------------------------+-------------------------------+
                                |
                                v
+---------------------------------------------------------------+
| universe_init()                    universe.cpp:647           |
|  :648-655  guarantee 尺寸断言(:648-653) + Genesis 计时(:654)   |
|             + JavaClasses::compute_hard_coded_offsets(:655)   |
|  :657  ---> Universe::initialize_heap()   【建堆,见 图2】      |
|  :662      Metaspace::global_initialize()                     |
|  :666      ClassLoaderData::init_null_class_loader_data()     |
|  :670-673  new LatestMethodCache x4 (finalizer_register 等)   |
|  :674-681  UseSharedSpaces? MetaspaceShared::initialize_...   |
|  :683-684  else SymbolTable/StringTable::create_table()       |
|  :692-694  VerifySubSet 非空? initialize_verify_flags()       |
+---------------------------------------------------------------+
```

**图 2：Universe::initialize_heap()（8u312，universe.cpp:809）——注意是直接 new，没有统一的 create 工厂**

```
+---------------------------------------------------------------+
| Universe::initialize_heap()              universe.cpp:809     |
+-------------------------------+-------------------------------+
                                |
        +-----------------------+---------------------+---------+
        v                       v                     v         v
+---------------+   +------------------------+   +----------------------+
| UseParallelGC |   | UseG1GC                |   | 其余(Serial/CMS/默认) |
| :812          |   | :818-825               |   | :828-849             |
| new           |   | new G1CollectorPolicy- |   | new MarkSweepPolicy  |
|  Parallel-    |   |      Ext(:821)          |   |  (:831/:844) 或      |
|  ScavengeHeap |   | g1p->initialize_all()   |   |  AS/ConcurrentMark-  |
|  (:814)       |   | new G1CollectedHeap     |   |  SweepPolicy(:834-  |
|               |   |      (g1p) (:823)       |   |  :840) + initialize_ |
|               |   |                         |   |  all(:847) + new    |
|               |   |                         |   |  GenCollectedHeap   |
|               |   |                         |   |  (gc_policy)(:849)  |
+-------+-------+   +-----------+-------------+   +----------+-----------+
        |                       |                            |
        +-----------+-----------+--------------+-------------+
                    v                          v
      :853 ThreadLocalAllocBuffer::set_max_size(...)
                    |
                    v
      :855 Universe::heap()->initialize()   各堆自初始化
           +--------------------------------+---------+
           | GenCollectedHeap::initialize    | G1/PS 同构入口
           |   genCollectedHeap.cpp:94       | (g1CollectedHeap.cpp:2031 /
           |   allocate() :170               |  parallelScavengeHeap.cpp:64)
           |     :203 Universe::reserve_heap | 都汇到 reserve_heap
           |     :135-143 _reserved MemRegion|
           |     :145 create_rem_set(卡表RS)  |
           +--------------------------------+
```

**图 3：Universe::reserve_heap（8u312，universe.cpp:937）——整堆虚拟地址预留**

```
+---------------------------------------------------------------+
| reserve_heap(heap_size, alignment)      universe.cpp:937      |
|  :942  total_reserved = align_size_up(heap_size, alignment)   |
|  :944  use_large_pages? 对齐到 os::large_page_size()          |
|  :950  addr = preferred_heap_base(..., UnscaledNarrowOop)     |
|  :952  ReservedHeapSpace total_rs(total_reserved,...,addr)    |
|        预留失败?                                               |
|          :959  ZeroBasedNarrowOop  再试一次                    |
|          :966  HeapBasedNarrowOop 最后一次(放任意高位)          |
|          :979  全失败 -> vm_exit_during_initialization         |
|  :987  UseCompressedOops:                                     |
|          narrow_oop_base = total_rs.base() - 1 page           |
|        (低一页做隐式空指针保护)                                  |
+---------------------------------------------------------------+
        |
        v   ReservedHeapSpace 细节见 ../008.JVM内存/ (虚拟内存三件套)
```

白话：**堆在 `initialize_heap` 里被"new 出来"，但真正向 OS 要地址的是 `reserve_heap`**——一次性 mmap 预留整个 `-Xmx` 的虚拟区间（只预留不提交），压缩 oop 场景还要求区间落进 4G/32G 窗口，失败就换基址策略重试，三档全败才认输退出。

---

## 2. ReservedSpace 预留与页大小

- `ReservedHeapSpace` 是 `ReservedSpace`（`hotspot/src/share/vm/memory/virtualspace.cpp`）的堆专用子类：mmap `PROT_NONE` 占位、按 `alignment` 取整对齐、多预留一段用于对齐裁剪。细节链到 [JVM内存区域](../../008.JVM内存/README.md) 一族与 [指针压缩](../../008.JVM内存/000.JVM自动内存管理/000.指针压缩.md)。
- **页大小的影响**（Linux）：`alignment` 至少是页大小的整数倍；x86_64 常规 4KB 时对齐损耗可忽略，aarch64 内核配 16/64KB 页时对齐粒度变粗——同样 `-Xmx` 下预留区间两端的"空洞"更大，压缩 oop 的 Unscaled/ZeroBased 窗口也更容易够不着。8 的三档重试（:950/:959/:966）正是为了在地址空间里"试"出一个既满足对齐又满足窄化窗口的基址。

---

## 3. JDK 21：universe_init 与 GCConfig 路径

**图 4：21 的建堆链（src/hotspot/share/memory/universe.cpp）**

```
+---------------------------------------------------------------+
| init_globals()               init.cpp:115 (:124 调 universe_init)|
+-------------------------------+-------------------------------+
                                v
+---------------------------------------------------------------+
| universe_init()                    universe.cpp:765           |
|  :773 initialize_global_behaviours (GC 行为钩子)               |
|  :775 GCLogPrecious::initialize                                |
|  :783 GCConfig::arguments()->initialize_heap_sizes()  【差】   |
|  :785  ---> Universe::initialize_heap()      :838             |
|  :790      Universe::initialize_tlab()      :847              |
|  :792      Metaspace::global_initialize()                     |
|  :798      JVMFlagLimit AfterMemoryInit 约束复查               |
|  :804      ClassLoaderData::init_null_class_loader_data()     |
|  :808-812  LatestMethodCache x5 (do_stack_walk 等)            |
|  :826-827  SymbolTable/StringTable::create_table()            |
|  :830      VerifySubSet -> initialize_verify_flags()          |
|  :833      ResolvedMethodTable::create_table()                |
+---------------------------------------------------------------+

+---------------------------------------------------------------+
| Universe::initialize_heap()         universe.cpp:838          |
|  :840 _collectedHeap = GCConfig::arguments()->create_heap()   |
|  :842 log_info(gc)("Using %s", name)   <- 启动日志 "Using G1"  |
|  :843 return _collectedHeap->initialize()                     |
+-------------------------------+-------------------------------+
                                v
+---------------------------------------------------------------+
| GCConfig (src/hotspot/share/gc/shared/gcConfig.cpp)           |
|  :98  select_gc_ergonomically(): server 机 -> UseG1GC=true    |
|       (:101); 无服务器假设时 Serial 兜底                       |
|  :142 select_gc(): IncludedGC 表(:71-75)校验恰好选一个          |
|  -> 各 GCArguments::create_heap() (gcArguments.hpp:54 纯虚)    |
|     G1Arguments/ParallelArguments/SerialArguments/...          |
+---------------------------------------------------------------+
                                v
+---------------------------------------------------------------+
| reserve_heap()                      universe.cpp:854          |
|  :866-872 page_size = 大页对齐? large_page_size : vm_page_size |
|  :874 ReservedHeapSpace(total_reserved, alignment, page_size,  |
|                          AllocateHeapAt)   <- 支持 -XX:AllocateHeapAt|
|  :886 成功且 UseCompressedOops:                                |
|          CompressedOops::initialize(total_rs)                  |
|          (compressedOops.cpp:48: 末端>4G 才设 shift;           |
|           <=32G 则 base=0 即 ZeroBased; 否则取堆基址)           |
|  :897 失败 -> vm_exit_during_initialization                    |
+---------------------------------------------------------------+
```

与 8 的三点差异：

1. **选择权搬家**：8 在 `initialize_heap`（:809-849）里手写 if/else 直接 new；21 收敛到 `GCConfig`（gcConfig.cpp）+ `GCArguments::create_heap()` 工厂，`Universe::initialize_heap` 只剩三行（:838-844）。
2. **压缩 oop 策略后移**：8 在 `reserve_heap` 里三档重试选基址；21 一次预留（可指定 `AllocateHeapAt`），模式判定交给 `CompressedOops::initialize`（compressedOops.cpp:48）按预留结果事后计算。
3. **默认 GC**：8 Linux server 机默认 Parallel（UseParallelGC 人体工学），21 默认 **G1**（gcConfig.cpp:101）。

---

## 4. 初始化期校验（_verify_* 家族）

除了 `VerifyBeforeGC/VerifyAfterGC/VerifyDuringGC` 这类整堆校验开关，两代还支持**子集校验**：`-XX:VerifySubSet=threads,heap,...` 选哪些子系统参与 verify，其解析发生在 universe_init 末尾：

| 环节 | 8u312（universe.cpp） | 21（universe.cpp） |
|---|---|---|
| 子集字符串解析 `initialize_verify_flags` | :1378（universe_init 内调用 :693） | :1071（调用 :830） |
| 位查询 `should_verify_subset` | :1418 | :1114 |
| 总入口 `Universe::verify` | :1425 | :1121 |
| 21 特有 `calculate_verify_data` | — | :889（reserve_heap 成功后预计算堆校验数据） |

可校验子集（8 :1386-1417 的 token 表）：`threads / heap / symbol_table / string_table / codecache / dictionary / classloader_data_graph / metaspace / jni_handles / c-heap / codecache_oops`——启动早期（如 `-XX:+VerifyBeforeGC` 首次触发、或 `-Xlog:gc+verify`）就会用到这些位图。白话：**universe_init 不但建堆，还把"以后怎么验堆"的开关先解析好**。

---

## 5. 观察手段

```gdb
# 8u312
(gdb) break universe_init                  # hotspot/src/share/vm/memory/universe.cpp:647
(gdb) break Universe::initialize_heap      # universe.cpp:809
(gdb) break Universe::reserve_heap         # universe.cpp:937
(gdb) break genCollectedHeap.cpp:203       # GenCollectedHeap::allocate 里调 reserve_heap
(gdb) p total_reserved                     # 对齐后的整堆预留大小
(gdb) p UseCompressedOops                  # 是否走了窄化 oop

# 21
(gdb) break universe_init                  # src/hotspot/share/memory/universe.cpp:765
(gdb) break Universe::initialize_heap      # universe.cpp:838
(gdb) break GCConfig::select_gc            # src/hotspot/share/gc/shared/gcConfig.cpp:142
(gdb) break CompressedOops::initialize     # src/hotspot/share/oops/compressedOops.cpp:48
```

日志：8 用 `-XX:+PrintCompressedOopsMode` 看模式；21 用 `-Xlog:gc+heap+coops=debug`（compressedOops.cpp:71-75 的 LogTarget）与 `-Xlog:gc=info`（"Using G1"）。

---

## 6. 相关文档

- [001.JDK8启动流程.md](../001.JDK8启动流程.md)、[002.JDK21启动流程.md](../002.JDK21启动流程.md)、[003.JDK8-vs-JDK21启动对比.md](../003.JDK8-vs-JDK21启动对比.md) — 本文的上游链路
- [指针压缩](../../008.JVM内存/000.JVM自动内存管理/000.指针压缩.md) — 窄化 oop 三档模式的来龙去脉
- [GC 导览](../../009.GC/README.md) — initialize_heap/create_heap new 出的各家堆实现
- [CardTable源码解析-OpenJDK8u312](../../009.GC/025.Card%20Table相关资料/001.CardTable源码解析-OpenJDK8u312.md) — create_rem_set(:145) 建出的卡表
