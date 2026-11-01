# OpenJDK(JVM)学习
&nbsp;&nbsp;对着源码 && 数据 && 官方文档 && 博客来学习总结的，特此记录。

## 目录导览（2026-11 双版本重构后的阅读地图）

> 全部机制类文档统一为「8u312 源码 + 21 源码 + 8 vs 21 对比 + ASCII 图 + 白话术语」五位一体；源码树：8u312 = [../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/](../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/)，21 = [../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/](../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/)；平台约定：Linux + x86_64/aarch64 双架构对照。

| 入口问题 | 推荐阅读顺序 |
|---|---|
| JVM 怎么启动的？ | [003.JVM启动/](./003.JVM启动/)：JDK8 流程 → JDK21 流程 → 对比 |
| 启动之后的内核世界 | [002.JVM内核/000.JVM内核全景.md](./002.JVM内核/000.JVM内核全景.md) → VMThread/JavaThread/字节码解释器/栈帧 |
| 内存怎么布局？ | [008.JVM内存/README.md](./008.JVM内存/README.md)：堆/对象布局/元空间/CodeCache/NMT/堆外 |
| GC 怎么工作？ | [009.GC/README.md](./009.GC/README.md) 顶部导览：三色/SATB → G1 并发标记 → CMS → ZGC → Shenandoah |
| 代码怎么被执行？ | [022.JVM执行引擎/README.md](./022.JVM执行引擎/README.md)（取指/译码/适配器/本地方法）→ [028.JIT/README.md](./028.JIT/README.md)（分层编译/deopt/OSR） |
| 安全点是什么？ | [016.SafePoint/000.安全点-SafePoint.md](./016.SafePoint/000.安全点-SafePoint.md)（含 21 Handshake） |
| 虚拟线程怎么回事？ | [023.VirtualThread/README.md](./023.VirtualThread/README.md)：Continuation → 调度与 pin → StackChunk 与 GC |

---

## C/C++代码如何进入Java代码执行
> [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/javaCalls.cpp](../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/javaCalls.cpp)
```c
   void JavaCalls::call_helper(JavaValue* result, methodHandle* m, JavaCallArguments* args, TRAPS);
```
  + 结合源码 + [揭秘Java虚拟机](../006.BOOKs/Unlocking-The-Java-Virtual-Machine)<sup>从资料中(第二章)可以知道‘边界’在哪里</sup>进行学习调试

---

## 附录
### 1. 如何查看Java Native代码
在Java中有的代码使用native标识，这种代码是用非Java语言编写，通常实现在本地的动态链接库中，无法直接查看源代码，比如以下代码
``` 
private native final Class<?> findLoadedClass0(String name); //  是 java.lang.ClassLoader 类中的 native方法
```
#### 01.下载源代码并进入指定目录
解压进入根目录,再次进入：jdk/src/share/native/ 目录中，根据类的全路径名去查找类的native实现
#### 02. 查找并阅读对应源代码
即java.lang.ClassLoader 的native实现在jdk/src/share/native/java/lang/ClassLoader.c中，native中对应方法的声明为 Java_java_lang_ClassLoader_defineClass0 即可查看native的具体实现