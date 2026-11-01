# JVM 自动内存管理

&nbsp;&nbsp;重新学习一下自动内存管理，而不是之前的"浏览式"学习，要更深刻，更深入的去理解,能够在实际场景中应用。每篇均为 **8u312 / 21 双版本源码走读**（结构：§JDK8 → §JDK21 → §对比表 → §相关文档），**JDK 21 的差异不单独立篇，全部拆进各区域文章内部对照**。

本篇是这组文章的**总览入口**，组织为"总览图 → 职责表 → 深入各篇"：先用两张"内存模块概览图"回答 **JVM 一共有哪些内存部分、每个部分承担什么功能**（8u 与 21 不一样的地方拆成两张图，差异用 ◆【差】 标出），再给一张职责速查表，最后沿原来的"七区划分"学习框架挂上各篇深入文章。

> **源码锚点约定**（图中/表中每条事实都带锚，格式 `锚：文件:行号`，均已在源码树 grep 复核）：
> - **8u 树** = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`，锚简写 `8u: hotspot/src/...`
> - **21 树** = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`，锚简写 `21: src/hotspot/...`

---

## 一、图 1：JDK 8（8u312）内存模块总览

**图 1：JVM 进程 = 一个 OS 进程——JDK 8（8u312）全部内存模块**

```
+------------------------------------------------------------------------------------------------------------+
|[线程私有区: 每线程一份, 随线程创建/销毁]                                                                   |
|                                                                                                            |
|  +--------- 线程 1 ----------+  +--------- 线程 2 ----------+                                              |
|  | (1) 程序计数器 = bcp      |  | (1) 程序计数器 = bcp      |    ... x N                                   |
|  | (2) 虚拟机栈   [-Xss]     |  | (2) 虚拟机栈   [-Xss]     |    (重复符号: 每线程一份)                    |
|  | (3) 本地方法栈(与(2)共用) |  | (3) 本地方法栈(与(2)共用) |                                              |
|  +---------------------------+  +---------------------------+                                              |
|                                                                                                            |
|(1) 程序计数器: 记录当前线程执行到哪条字节码(解释执行即 bcp); 无大小参数, 规范中唯一不抛 OOM 的区           |
|(2) 虚拟机栈 [-Xss]: Java 方法调用的栈帧容器, 一次调用压入一帧; -Xss 默认 Linux x86_64 1M / aarch64 2M      |
|    +------------------- 一个栈帧(方法的一次调用) --------------------+                                     |
|    | locals 局部变量表 | operand stack 操作数栈 | monitor 区(锁记录) |                                     |
|    +-----------------------------------------------------------------+                                     |
|(3) 本地方法栈: native 方法执行用; 规范列为独立区, HotSpot 不单独建栈, 与 (2) 共用同一条线程栈(JNI 帧也在内)|
|========================================== 线程共享区(全线程可见) ==========================================|
|(4) Java 堆 [-Xms/-Xmx]: 对象实例与数组的家, GC 主战场(server 级机器默认 Parallel)                          |
|    +-------------------+-------+-------+---------------------------+                                       |
|    |       Eden        |  S0   |  S1   |        Old 老年代         |                                       |
|    | <------ 新生代 Young ------       |     存活对象晋升至此      |                                       |
|    +-------------------+-------+-------+---------------------------+                                       |
|    比例: NewRatio=2(老:新=2:1), SurvivorRatio=8(Eden:S0:S1=8:1:1)                                          |
|    旁注: 卡表 512B/卡, 全堆约 堆/512 字节, 随堆分配在堆外(属 (8) GC 辅助结构)                              |
|                                                                                                            |
|(5) 元空间 Metaspace [MetaspaceSize/MaxMetaspaceSize]: 存类元数据, 取代永久代, 用堆外 native 内存           |
|    +----------------- metaspace = non-class 区 + CCS -----------------+                                    |
|    | non-class 区: Method/ConstMethod/运行时常量池等元数据            |                                    |
|    | Compressed Class Space [CompressedClassSpaceSize 默认 1G]: Klass |                                    |
|    +------------------------------------------------------------------+                                    |
|    注记: 运行时常量池在类加载后落在 metaspace 内(每类一份, 见职责表)                                       |
|                                                                                                            |
|(6) CodeCache [ReservedCodeCacheSize]: JIT 编译产物 + 解释器/运行时 stub; 8u 单段不分段                     |
|========================= 进程级内存(不属于任何线程; 解释 -Xmx 之外的 RSS 去哪了) ==========================|
|(7) 堆外/直接内存 [MaxDirectMemorySize]: Unsafe/DBB 直接分配, 不受 -Xmx 限制, 由堆内 DBB 对象引用并记账     |
|(8) GC 辅助结构(注记): 卡表/位图/记忆集, 随堆分配在堆外, 占 native 内存                                     |
|(9) native 库与 JVM 自身(注记): libc/动态库/线程内核栈等, NMT 记账                                          |
+------------------------------------------------------------------------------------------------------------+
```

图 1 事实锚点（均自 8u 树复核）：

- 锚（PC 与栈帧三件套）：8u: hotspot/src/share/vm/runtime/frame.hpp:266-268（interpreter_frame_bcp）/ :251（locals）/ :297（操作数栈 expression stack）/ :325（monitor 区）；bcp 常驻寄存器 x86_64=r13（cpu/x86/vm/interp_masm_x86_64.cpp:196 起 `Address(r13, bcp_offset)`）、aarch64=r22（cpu/aarch64/vm/assembler_aarch64.hpp:136）
- 锚（Java 栈与本地方法栈共用）：8u: runtime/thread.hpp:546-547（JavaThread 只有一对 _stack_base/_stack_size，没有第二套 native 栈字段）；-Xss 默认：os_cpu/linux_x86/vm/globals_linux_x86.hpp:33（1024K）/ os_cpu/linux_aarch64/vm/globals_linux_aarch64.hpp:32（2048K）
- 锚（默认收集器与分代比例）：8u: runtime/arguments.cpp:1594-1598（server 级机器 ergo 设 UseParallelGC）；runtime/globals.hpp:3250（SurvivorRatio=8）/ :3253（NewRatio=2）
- 锚（卡表）：8u: memory/cardTableModRefBS.hpp:270-271（card_shift=9，即 512B/卡，编译期固定）
- 锚（metaspace 分区与参数）：8u: memory/metaspace.hpp:92-95（MetadataType: ClassType/NonClassType）；MetaspaceSize 真值约 5.2M=align(4M x 13/10)（runtime/globals.hpp:205 + utilities/globalDefinitions.hpp:196-197，LP64 才乘 13/10）；MaxMetaspaceSize 默认无上限（globals.hpp:3263）、CompressedClassSpaceSize 默认 1G（:3266）
- 锚（运行时常量池住 metaspace）：8u: oops/constantPool.hpp:87（ConstantPool : Metadata）+ oops/metadata.hpp:40（Metadata : MetaspaceObj）
- 锚（CodeCache 单段）：8u 全树 grep 无 SegmentedCodeCache（该开关 21 才有，见下）；x86_64 c2 默认 48M（cpu/x86/vm/c2_globals_x86.hpp:87），tiered 下默认再乘 5（runtime/arguments.cpp:1163-1168）
- 锚（直接内存默认约 -Xmx）：8u: jdk/src/share/classes/sun/misc/VM.java:288（未设 MaxDirectMemorySize 时取 Runtime.maxMemory()）

> **平台注记**：页大小 x86_64=4K、aarch64 依内核配置 16K/64K——它决定堆预留对齐（卡表约束 = 512B x 页大小，锚：8u: memory/cardTableModRefBS.cpp:650-652；4K 页对齐 2M、64K 页对齐 32M，详见 [005.堆-Heap结构.md](005.堆-Heap结构.md)）以及 CCS/线程栈的预留粒度。

---

## 二、图 2：JDK 21（GA）内存模块总览（与图 1 同布局，◆【差】= 与 8u 不同）

**图 2：JVM 进程 = 一个 OS 进程——JDK 21（GA）全部内存模块**

```
+------------------------------------------------------------------------------------------------------------+
|[线程私有区: 每平台线程一份; 虚拟线程不占这里, 见 (3) 的差]                                                 |
|                                                                                                            |
|  +------- 平台线程 1 --------+  +------- 平台线程 2 --------+                                              |
|  | (1) 程序计数器 = bcp      |  | (1) 程序计数器 = bcp      |    ... x N                                   |
|  | (2) 虚拟机栈   [-Xss]     |  | (2) 虚拟机栈   [-Xss]     |    ◆【差】虚拟线程的栈见 (3)                 |
|  | (3) 本地方法栈(与(2)共用) |  | (3) 本地方法栈(与(2)共用) |                                              |
|  +---------------------------+  +---------------------------+                                              |
|                                                                                                            |
|(1) 程序计数器: 同 8u, 解释执行即 bcp(x86_64 r13 / aarch64 r22)                                             |
|(2) 虚拟机栈 [-Xss]: 帧结构同 8u; -Xss 默认 Linux x86_64 1M / aarch64 2040K                                 |
|(3) 本地方法栈: 仍与 (2) 共用同一条平台线程栈                                                               |
|    ◆【差】虚拟线程(Loom): park/让出时把活跃栈帧冻结成 StackChunk(堆上 oop), 不占平台线程的 -Xss 栈         |
|========================================== 线程共享区(全线程可见) ==========================================|
|(4) Java 堆 [-Xms/-Xmx]: 对象实例与数组的家, GC 主战场                                                      |
|    ◆【差】默认收集器 G1: 分代是 Region 的角色不再是连续块, 堆切成 Region 网格(目标约 2048 个)              |
|    +------------------- G1: Region 网格(E/S/O/H) -------------------+                                      |
|    |   E | E | S | O | O | O | O | H====================H | E | ... |                                      |
|    | E=Eden  S=Survivor  O=Old  H=Humongous(连续多个 Region)        |                                      |
|    +----------------------------------------------------------------+                                      |
|    ◆【差】Region 1~32M 自适应(硬顶 512M); 大于 Region/2 的对象按 humongous 占连续多个 Region               |
|    旁注: 卡表仍 512B/卡, 但 21 可用 -XX:GCCardSizeInBytes 调(8u 编译期固定)                                |
|                                                                                                            |
|(5) 元空间 Metaspace: 仍分 non-class 区 + CCS, 存类元数据(职责同 8u)                                        |
|    ◆【差】Elastic 重构: root chunk=16M 逐级分裂, 空闲 chunk 按 64K 粒度归还 OS(8u 只借不还)                |
|    ◆【差】StringTable 改并发哈希表(interned 字符串本体仍在堆)                                              |
|    +----------------------- metaspace = non-class 区 + CCS -----------------------+                        |
|    | non-class 区: Method/ConstMethod/运行时常量池(职责同 8u)                     |                        |
|    | CCS [CompressedClassSpaceSize 默认 1G]: Klass 专享; aarch64 选址尽量 4G 对齐 |                        |
|    +------------------------------------------------------------------------------+                        |
|    注记: 运行时常量池仍在 metaspace 内(每类一份)                                                           |
|                                                                                                            |
|(6) CodeCache [ReservedCodeCacheSize]: 职责同 8u(JIT 编译产物 + 解释器/运行时 stub)                         |
|    ◆【差】默认三段(segmented): non-method | 非画像(层1/4) | 画像(层2/3); 开启: tiered 且 >=240M            |
|========================= 进程级内存(不属于任何线程; 解释 -Xmx 之外的 RSS 去哪了) ==========================|
|(7) 堆外/直接内存 [MaxDirectMemorySize]: Unsafe/DBB 仍可用(默认上限约 -Xmx)                                 |
|    ◆【差】新增 FFM/MemorySegment(preview, 需 --enable-preview)                                             |
|(8) GC 辅助结构(注记): 同 8u, 卡表/位图/记忆集随堆分配在堆外                                                |
|(9) native 库与 JVM 自身(注记): 同 8u, NMT 记账                                                             |
+------------------------------------------------------------------------------------------------------------+
```

图 2 差异事实锚点（均自 21 树复核；未标 ◆【差】 的模块与 8u 相同）：

- 锚（默认收集器 G1）：21: src/hotspot/share/gc/shared/gcConfig.cpp:98-101（server 级机器 ergo 设 UseG1GC）
- 锚（Region 边界）：21: share/gc/g1/heapRegionBounds.hpp:36（最小 1M）/ :39（ergonomics 上限 32M）/ :45（硬上限 512M）/ :49（目标约 2048 个）；8u 对照 heapRegionBounds.hpp:33/:40（1~32M，无 512M 档）
- 锚（humongous 阈值=Region/2，严格大于即算）：21: share/gc/g1/g1CollectedHeap.hpp:1173-1178（is_humongous，注释明确 strictly greater-than）/:1183-1185（humongous_threshold_for=region_size/2）；8u 对照 g1CollectedHeap.cpp:1935（GrainWords/2）
- 锚（Metaspace Elastic）：21: share/memory/metaspace/chunklevel.hpp:64（MAX_CHUNK_BYTE_SIZE=16M）/:98（CHUNK_LEVEL_16M=ROOT_CHUNK_LEVEL）；归还粒度 64K（metaspace/metaspaceSettings.hpp:38）；purge 逐 chunk uncommit（metaspace/chunkManager.cpp:333-357）；MetaspaceSize 默认 21M（share/runtime/globals.hpp:1398）；CCS 选址 aarch64 尽量 4G 对齐（share/memory/metaspace.cpp:589/:594-596）
- 锚（CodeCache 三段）：21: share/code/codeBlob.hpp:45-48（CodeBlobType: MethodNonProfiled/MethodProfiled/NonNMethod）；默认开条件 tiered+ReservedCodeCacheSize>=240M+至少 8 页（share/compiler/compilerDefinitions.cpp:318-322）
- 锚（虚拟线程栈）：21: share/oops/stackChunkOop.hpp:46（stackChunkOopDesc : instanceOopDesc，堆上 oop）；VirtualThread 21 已转正（src/java.base/share/classes/java/lang/VirtualThread.java 无 @PreviewFeature）
- 锚（StringTable 并发哈希）：21: share/classfile/stringTable.cpp:108（ConcurrentHashTable）；8u 对照 classfile/symbolTable.hpp:258（StringTable : RehashableHashtable）
- 锚（FFM preview 与可调卡表）：21: src/java.base/share/classes/java/lang/foreign/MemorySegment.java:439（@PreviewFeature(feature=FOREIGN)）；卡大小可调 share/gc/shared/cardTable.cpp:50（_card_size=GCCardSizeInBytes，8u 无此参数）
- 锚（-Xss 与直接内存）：21: os_cpu/linux_x86/globals_linux_x86.hpp:34（1024K）/ os_cpu/linux_aarch64/globals_linux_aarch64.hpp:41（2040K）；直接内存默认约 -Xmx（src/java.base/share/classes/jdk/internal/misc/VM.java:261）。页大小注记同图 1：21 的 CCS 在 aarch64 上还会主动挑 4G 对齐的地址（锚：metaspace.cpp:594-596）

---

## 三、图 3：8 vs 21 差异索引（图 1/图 2 的差异对照）

**图 3：JDK 8（8u312）与 JDK 21（GA）内存模块差异对照**

```
+--------------------+----------------------+----------------------------------+
| 模块               | JDK 8 (8u312)        | JDK 21 (GA)                      |
+--------------------+----------------------+----------------------------------+
| 堆默认收集器       | Parallel(分代连续)   | G1(Region 网格)                  |
| G1 Region 上限     | 32M                  | 512M 硬顶(ergonomics 仍 32M)     |
| 元空间结构         | chunk 只借不还       | root chunk 16M + 64K 粒度归还 OS |
| MetaspaceSize 默认 | 约 5.2M(=4M x 13/10) | 21M                              |
| CodeCache          | 单段                 | 三段(默认开: tiered + >=240M)    |
| 虚拟线程栈         | 无                   | StackChunk 挂堆(Loom)            |
| 直接内存 API       | Unsafe/DBB           | + FFM MemorySegment(preview)     |
| StringTable        | RehashableHashtable  | ConcurrentHashTable              |
| 直接内存 OOM 文案  | Direct buffer memory | Cannot reserve N bytes...        |
| aarch64 -Xss 默认  | 2048K                | 2040K                            |
+--------------------+----------------------+----------------------------------+
```

---

## 四、职责速查表（JDK 8 基线；"21"差异见图 3，深入链接即本目录 000~010 各篇）

| 模块 | 职责一句话 | 大小与参数 | 溢出表现 | 详见 |
|---|---|---|---|---|
| 程序计数器 | 记录当前线程执行到的字节码地址（=bcp） | 无独立参数（常驻寄存器+帧槽位） | 规范中唯一无 OOM 的区 | [001.程序计数器.md](001.程序计数器.md) |
| 虚拟机栈 | 方法调用的栈帧容器（locals+操作数栈+monitor 区） | -Xss：Linux x86_64 默认 1M；aarch64 8u=2048K、21=2040K | StackOverflowError | [002.JavaControlStack-虚拟机栈.md](002.JavaControlStack-虚拟机栈.md) |
| 本地方法栈 | native 方法执行；HotSpot 与虚拟机栈共用一条线程栈 | 同 -Xss（不单独设栈） | 同上（跨 JNI 深递归同样爆栈） | [003.本地方法栈.md](003.本地方法栈.md) |
| Java 堆 | 对象实例/数组分配，GC 主战场 | -Xms/-Xmx、NewRatio=2、SurvivorRatio=8；21 默认 G1（Region 1~32M 自适应、硬顶 512M、humongous 大于 Region/2） | OOM: Java heap space | [005.堆-Heap结构.md](005.堆-Heap结构.md)、[006.对象内存布局.md](006.对象内存布局.md)、[000.指针压缩.md](000.指针压缩.md) |
| 运行时常量池 | 每类一份：字面量+符号引用+翻译出的直接引用 | 随类元数据，无独立参数 | 随元空间：OOM: Metaspace | [004.Metaspace.md](004.Metaspace.md) |
| 元空间 | 类元数据（Klass/Method/常量池），取代永久代 | MetaspaceSize（8u 约 5.2M/21 默认 21M）、MaxMetaspaceSize（默认无上限）、CompressedClassSpaceSize=1G | OOM: Metaspace / OOM: Compressed class space | [004.Metaspace.md](004.Metaspace.md) |
| CodeCache | JIT 编译产物+解释器/运行时 stub | ReservedCodeCacheSize（x86_64 c2 默认 48M，tiered 默认再乘 5）；21 三段默认开 | 不抛 OOM，打日志 "CodeCache is full. Compiler has been disabled."，JIT 停摆 | [007.Codecache.md](007.Codecache.md) |
| 堆外/直接内存 | Unsafe/DBB 直接分配（21 另有 FFM preview） | MaxDirectMemorySize（默认约 -Xmx）；不受 -Xmx 限制 | 8u: OOM: Direct buffer memory；21: OOM: Cannot reserve N bytes of direct buffer memory | [008.堆外内存.md](008.堆外内存.md) |
| NMT（记账工具，非内存区） | 把以上各区用量记账，解释 Xmx 之外 RSS 去哪了 | -XX:NativeMemoryTracking=summary/detail | — | [010.NMT-原生内存追踪.md](010.NMT-原生内存追踪.md) |

溢出文案锚：`Java heap space`（8u: gc_interface/collectedHeap.inline.hpp:181；21: memory/universe.cpp:691）；`Metaspace`/`Compressed class space`（8u: memory/metaspace.cpp:3677；21: memory/metaspace.cpp:987）；`Direct buffer memory`（8u: jdk/src/share/classes/java/nio/Bits.java:695；21 改文案为 `Cannot reserve N bytes of direct buffer memory`，src/java.base/share/classes/java/nio/Bits.java:176-177）；`CodeCache is full. Compiler has been disabled.`（8u: compiler/compileBroker.cpp:2172；21: code/codeCache.cpp:1460）。

---

## 五、七区划分学习框架 → 深入各篇

### 1. 程序计数器
- 参考[001.程序计数器.md](001.程序计数器.md)：解释执行=bcp 常驻寄存器（x86_64 r13/aarch64 r22）、JIT 执行=bci、native=undefined
### 2. 虚拟机栈
- 参考: [002.JavaControlStack-虚拟机栈.md](002.JavaControlStack-虚拟机栈.md)
- 栈帧组成/Slot/动态链接/-Xss；扩写补充：guard pages（黄页/红页）与 StackOverflowError、-Xss 两版默认值、线程栈与 pthread 栈的关系、**21 虚拟线程栈在堆上（StackChunk）**
### 3. 本地方法栈
- 参考[003.本地方法栈.md](003.本地方法栈.md)
- 规范列为独立运行时数据区，**HotSpot 实际与虚拟机栈共用同一条线程栈**：JNI 状态切换（_thread_in_Java 与 _thread_in_native）、JavaFrameAnchor 锚点与 GC 回溯、21 的 Handshake 差异
### 4. 堆
- 参考: [005.堆-Heap结构.md](005.堆-Heap结构.md)
- 8u：GenCollectedHeap/ParallelScavengeHeap 分代连续布局、NewRatio/SurvivorRatio、reserve_heap 与对齐（x86_64 vs aarch64 页大小差异）
- 21：Serial/Parallel/G1/ZGC/Shenandoah 五种堆形态（Region 网格、zPage 三粒度）、G1 region 尺寸表、堆参数速查
#### 4.1 堆的细化专题
- 对象在堆里长什么样：[006.对象内存布局.md](006.对象内存布局.md)（MarkWord/类型指针/字段排布/对齐填充）
- 堆地址为什么限 32GB：[000.指针压缩.md](000.指针压缩.md)（压缩 oop 三种编码模式）
### 5. 元空间
#### 运行时常量池(Runtime Constant Pool)
  1. Class 文件中除了类的版本、字段、方法、接口等描述信息外，还有常量池表(Constant Pool Table)存放编译期生成的字面量与符号引用，类加载后存入方法区的运行时常量池
  2. 除符号引用外，还存储由符号引用翻译出来的直接引用
  3. 参考[004.Metaspace.md](004.Metaspace.md)：non-class 区/CCS 分流、8u 只借不还 vs 21 root chunk+granule 归还、MetaspaceSize 触发机制
### 6. 直接内存
+ JDK1.4 新加入 NIO，引入基于通道与缓冲区的 I/O 方式：Native 函数直接分配堆外内存，通过存储在 Java 堆里的 DirectByteBuffer 对象作为这块内存的引用进行操作
+ 参考[008.堆外内存.md](008.堆外内存.md)：Bits.reserveMemory 记账、MaxDirectMemorySize 默认约 -Xmx、两版 OOM 文案差异
### 7. CodeCache
+ JIT 将编译后的方法存放到 codecache；codecache 空间不足会导致 JIT 停止编译新方法
+ 参考[007.Codecache.md](007.Codecache.md)：8u 单段 vs 21 三段、ReservedCodeCacheSize 与 tiered 乘 5、code cache full 后的行为
### 8. NMT（Native Memory Tracking）
+ `-XX:NativeMemoryTracking` 把 JVM 各内存区用量记账，用于解释"Xmx 之外 RSS 去哪了"（Metaspace/CodeCache/线程栈/GC 辅助结构都在账上）
+ 参考[010.NMT-原生内存追踪.md](010.NMT-原生内存追踪.md)

---

## 学习目标
1. 深入了解JVM内存的各个组成部分
2. 每个部分的功能，大小计算规则，JVM参数

---

## 相关文档与参考资料
- 旧版总览（姊妹篇）：[../016.JVM内存区域划分.md](../016.JVM内存区域划分.md)；JVM 内核视角：[../../002.JVM内核/005.JVM内存分配与管理.md](../../002.JVM内核/005.JVM内存分配与管理.md)
- GC 视角：[../../009.GC/035.GC清理流程全景-各收集器STW对照.md](../../009.GC/035.GC清理流程全景-各收集器STW对照.md)；卡表深挖：[../../009.GC/025.Card Table相关资料/001.CardTable源码解析-OpenJDK8u312.md](../../009.GC/025.Card%20Table相关资料/001.CardTable源码解析-OpenJDK8u312.md)
- OOM 排查实操：[../../../003.内功心法/001.OOM问题排查.md](../../../003.内功心法/001.OOM问题排查.md)

1. 《深入理解Java虚拟机:JVM高级特性与实践 第3版 周志明》
2. [Oracle](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-2.html#jvms-2.5.5)
