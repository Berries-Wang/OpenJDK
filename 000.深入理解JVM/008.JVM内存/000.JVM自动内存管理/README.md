# JVM 自动内存管理

&nbsp;&nbsp;重新学习一下自动内存管理，而不是之前的"浏览式"学习，要更深刻，更深入的去理解,能够在实际场景中应用。每篇均为 **8u312 / 21 双版本源码走读**（结构：§JDK8 → §JDK21 → §对比表 → §相关文档），**JDK 21 的差异不单独立篇，全部拆进各区域文章内部对照**。

## JVM(JDK1.8)内存划分

### 1. 程序计数器
- 参考[001.程序计数器.md](./001.程序计数器.md)

### 2. 虚拟机栈
- 参考: [002.JavaControlStack-虚拟机栈.md](./002.JavaControlStack-虚拟机栈.md)
- 栈帧组成/Slot/动态链接/-Xss；扩写补充：guard pages（黄页/红页）与 StackOverflowError、-Xss 两版默认值、线程栈与 pthread 栈的关系、**21 虚拟线程栈在堆上（StackChunk）**

### 3. 本地方法栈
- 参考[003.本地方法栈.md](./003.本地方法栈.md)
- 规范列为独立运行时数据区，**HotSpot 实际与虚拟机栈共用同一条线程栈**：JNI 状态切换（_thread_in_Java→_thread_in_native）、JavaFrameAnchor 锚点与 GC 回溯、21 的 Handshake 差异

### 4. 堆
- 参考[005.堆-Heap结构.md](./005.堆-Heap结构.md)
- 8u：GenCollectedHeap/ParallelScavengeHeap 分代连续布局、NewRatio/SurvivorRatio、reserve_heap 与对齐（x86_64 vs aarch64 页大小差异）
- 21：Serial/Parallel/G1/ZGC/Shenandoah 五种堆形态（Region 网格、zPage 三粒度）、G1 region 尺寸表、堆参数速查

#### 4.1 堆的细化专题
- 对象在堆里长什么样：[006.对象内存布局.md](./006.对象内存布局.md)（MarkWord/类型指针/字段排布/对齐填充）
- 堆地址为什么限 32GB：[000.指针压缩.md](./000.指针压缩.md)（压缩 oop 三种编码模式）

### 5. 元空间
#### 运行时常量池(Runtime Constant Pool)
  1. Class文件中除了有类的版本、字段、方法、接口等描述信息之外，还有一项是常量池表(Constant Pool Table),用来存放编译期间生成的各种字面量和符号引用，这部分信息将在类加载后存放到方法区的运行时常量池中。
  2. 除了保存Class文件中描述的符号引用，还会将由符号引用翻译出来的直接引用也存储在运行时常量池中。
  3. 参考[004.Metaspace.md](./004.Metaspace.md)

### 6. 直接内存
+ JDK1.4中新加入了NIO，引入了一种基于通道与缓冲区的I/O方式，使用Native函数库直接分配堆外内存，然后通过一个存储在Java堆里面的DirectByteBuff对象作为这块内存的引用进行操作。
+ 参考[008.堆外内存.md](./008.堆外内存.md)

### 7.CodeCache
+ Codecache最大的用户: JIT,JIT将编译后的方法存放到codecache中，codecache空间不足会导致JIT停止编译方法
+ 参考[007.Codecache.md](./007.Codecache.md)

### 8. NMT（Native Memory Tracking）
+ `-XX:NativeMemoryTracking` 把 JVM 各内存区用量记账，用于解释"Xmx 之外 RSS 去哪了"（Metaspace/CodeCache/线程栈/GC 辅助结构都在账上）
+ 参见本目录 010.NMT（并行补充中）

---

## 学习目标
1. 深入了解JVM内存的各个组成部分
2. 每个部分的功能，大小计算规则，JVM参数

---

## 参考资料
1. 《深入理解Java虚拟机:JVM高级特性与实践 第3版 周志明》
2. [Oracle](https://docs.oracle.com/javase/specs/jvms/se7/html/jvms-2.html#jvms-2.5.5)
