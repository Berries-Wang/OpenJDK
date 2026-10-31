# OpenJDK1.8
1. fork form : http://hg.openjdk.java.net/jdk8u/jdk8u/hotspot/tags
2. 版本: openJDK1.8-8u312-GA 可以在Arm64上编译

## 深度研究文档（源码路径均相对本仓库根，基于 8u312 源码树逐一验证）
1. [JVM内存模型](001.JVM内存模型.md) —— 运行时数据区/堆分代/TLAB/Metaspace/对象内存布局(oop·markOop·压缩指针)/卡表 + JMM(happens-before·volatile·内存屏障·aarch64)
2. [GC收集器总览](002.GC收集器总览.md) —— 7 收集器矩阵/搭配图/arguments+collectorPolicy 选择逻辑/VMThread+VM_Operation/GC 日志参数
3. [GC-Serial与ParNew](003.GC-Serial与ParNew.md) —— DefNew 复制算法逐步流程/晋升担保/Serial Old 标记压缩/ParNew 多线程差异
4. [GC-ParallelScavenge与ParallelOld](004.GC-ParallelScavenge与ParallelOld.md) —— PS 复制+GCTaskManager/PO 标记-摘要-压缩·dense prefix/自适应 ergonomics/NUMA
5. [GC-CMS](005.GC-CMS.md) —— 七阶段并发周期/卡片表+mod union/free list 碎片/并发失败降级/参数全集/日志详解
6. [GC-G1](006.GC-G1.md) —— Region/RSet 三级结构/SATB 双写屏障/Young·Mixed·并发标记周期/停顿预测模型/参数与日志
7. [Java与C++的交界](007.Java与C++的交界.md) —— JNI 全链路/InterpreterRuntime·SharedRuntime 慢路径/intrinsic/safepoint 与线程状态/JavaCalls 反向调用/Handle·JNI 引用/JIT 边界(nmethod·OopMap·deopt)