# OpenJDK21-GA


## 注意事项
1. 字符串存储由char[] 修改为 byte[] ,  始于OpenJDK9
   + 参考代码: [005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/java.base/share/classes/java/lang/String.java](../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/java.base/share/classes/java/lang/String.java)
   + 参考资料: JEP 254: Compact Strings：https://openjdk.org/jeps/254 OR [JEP 254: Compact Strings](../../018.OpenJDK_FUTURE/002.JEP%20254:%20Compact%20Strings/002.JEP%20254:%20Compact%20Strings.md)

## 深度研究文档（源码路径均相对本仓库根，基于 21-GA 源码树逐一验证）
1. [JVM内存模型](001.JVM内存模型.md) —— 运行时数据区/逻辑分代 vs Region·Page 布局/Metaspace 新架构(JEP 387)/markWord/压缩指针/BarrierSet 家族 + JMM(VarHandle·acquire-release·aarch64)
2. [GC收集器总览](002.GC收集器总览.md) —— 21 收集器矩阵(CMS 已删·ZGC 分代 opt-in)/gcConfig 选择逻辑/统一日志 -Xlog:gc*/8u→21 日志迁移对照表
3. [GC-Serial](003.GC-Serial.md) —— SerialHeap/DefNew 复制/mark-sweep-compact/Serial 字符串去重
4. [GC-Parallel](004.GC-Parallel.md) —— PS 复制+任务窃取/PO 标记-摘要-压缩/自适应/8u→21 差异
5. [GC-G1](005.GC-G1.md) —— Region·G1CardSet 四层容器/SATB·refinement/停顿预测/并发标记周期·Mixed/并行 Full GC/31 参数表
6. [GC-ZGC](006.GC-ZGC.md) —— 着色指针·三视图多映射/读屏障 self-healing/页式堆/非分代(gc/x)与分代(gc/z·JEP 439)双实现/参数与日志
7. [GC-Shenandoah](007.GC-Shenandoah.md) —— 转发指针(复用 markWord)/load reference barrier/SATB·IU 模式/heuristics/degenerated 降级
8. [GC-Epsilon](008.GC-Epsilon.md) —— 无操作收集器(JEP 318)/适用场景/内存耗尽行为
9. [Java与C++的交界](009.Java与C++的交界.md) —— JNI + FFM/Panama(downcall·upcall)/handshake·增量栈扫描/OopStorage/虚拟线程 StackChunk/8u vs 21 对照
