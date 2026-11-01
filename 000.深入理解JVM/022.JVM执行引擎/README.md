# JVM 执行引擎
> 阅读: [揭秘 Java 虚拟机， JVM 设计原理与实现](../../006.BOOKs/Unlocking-The-Java-Virtual-Machine)

## 第二章: JVM 如何调用Java方法
Java字节码指令直接对应一段特定逻辑的本地代码，而JVM在解释执行Java字节码指令的时，会直接调用字节码指令所对应的本地机器码。JVM是使用C/C++编写而成的，因此JVM要直接执行本地机器码，便意味着必须要能够从C/C++程序中直接进入机器指令。这种技术实现的关键便是使用C语言提供的一种高级功能——函数指针，通过函数指针能够直接由C程序触发一段机器指令。

在JVM内部， call_stub 便是实现C程序调用字节码指令的第一步 —— 例如 Java 主函数的调用 。 在JVM执行Java主函数所对应的第一条字节码指令之前，必须经过 call_stub 函数指针进入对应的例程，然后在目标例程中触发对 Java主函数第一条字节码指令的调用。<sub>JVM进入Java方法：可以通过 java.lang.Thread#start()方法进行调试</sub>


通过 `第二章：Java 执行引擎工作原理：方法调用 ` ， 可以知道，stub_call 里面会通过method->entry_point进入Java方法调用，那么 entry_point是在哪里初始化的呢? 代码就在:[005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp](../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp)（aarch64 对应 [templateInterpreter_aarch64.cpp](../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/aarch64/vm/templateInterpreter_aarch64.cpp)；21 两架构分别更名为 templateInterpreterGenerator_x86.cpp（32/64 合一）与 templateInterpreterGenerator_aarch64.cpp）
```c
  InterpreterGenerator::InterpreterGenerator(StubQueue* code) : TemplateInterpreterGenerator(code) {
   generate_all(); // down here so it can be "virtual"
  }

   通过堆栈理解: 通过 entry_point 生成原理来打断点调试: 模板解释器(即字节码命令)都将被处理为`对应的本地机器码`

   # 调用字节码指令模板，为字节码指令生成entry_point 
   libjvm.so!TemplateTable::monitorenter() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateTable_x86_64.cpp:3669)
   libjvm.so!Template::generate(Template * const this, InterpreterMacroAssembler * masm) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8U312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateTable.cpp:63)
   libjvm.so!TemplateInterpreterGenerator::generate_and_dispatch(TemplateInterpreterGenerator * const this, Template * t, TosState tos_out) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:551)
   #为字节码指令生成 entry_point
   libjvm.so!TemplateInterpreterGenerator::set_short_entry_points(TemplateInterpreterGenerator * const this, Template * t, address & bep, address & cep, address & sep, address & aep, address & iep, address & lep, address & fep, address & dep, address & vep) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:514)
   libjvm.so!TemplateInterpreterGenerator::set_entry_points(TemplateInterpreterGenerator * const this, Bytecodes::Code code) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:484)
   libjvm.so!TemplateInterpreterGenerator::set_entry_points_for_all_bytes(TemplateInterpreterGenerator * const this) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8U312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:440)
   libjvm.so!TemplateInterpreterGenerator::generate_all(TemplateInterpreterGenerator * const this) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:420)
   libjvm.so!InterpreterGenerator::InterpreterGenerator(InterpreterGenerator * const this, StubQueue * code) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp:1976)
   libjvm.so!TemplateInterpreter::initialize() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/templateInterpreter.cpp:52)
   libjvm.so!interpreter_init() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/interpreter.cpp:118)
   libjvm.so!init_globals() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/init.cpp:109)
   libjvm.so!Threads::create_vm(JavaVMInitArgs * args, bool * canTryAgain) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/thread.cpp:3450)
   libjvm.so!JNI_CreateJavaVM(JavaVM ** vm, void ** penv, void * args) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/prims/jni.cpp:5250)
   libjli.so!InitializeJVM(JavaVM ** pvm, JNIEnv ** penv, InvocationFunctions * ifn) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/jdk/src/share/bin/java.c:1242)
   libjli.so!JavaMain(void * _args) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/jdk/src/share/bin/java.c:377)
   libpthread.so.0!start_thread(void * arg) (/build/glibc-FcRMwW/glibc-2.31/nptl/pthread_create.c:477)
   libc.so.6!clone() (/build/glibc-FcRMwW/glibc-2.31/sysdeps/unix/sysv/linux/x86_64/clone.S:95)
```

> 上面调用栈第 6 帧的 `InterpreterGenerator::InterpreterGenerator` 构造（x86_64 `templateInterpreter_x86_64.cpp:1986`）在 aarch64 是 `hotspot/src/cpu/aarch64/vm/templateInterpreter_aarch64.cpp:1995`——同款"构造即 generate_all"，入口文件一览表（8u/21 × x86_64/aarch64 四路径）见 [003.执行引擎/README.md](./003.执行引擎/README.md) 的"aarch64 对照"一节。

## 目录导览

| 文档 | 主题 | 说明 |
|---|---|---|
| [000.JVM例程.md](./000.JVM例程.md) | 例程 | JVM 例程概念 |
| [001.Java函数堆栈空间分配.md](./001.Java函数堆栈空间分配.md) | 栈分配 | Java 函数的堆栈空间从哪来 |
| [002.物理CPU-OS执行流程.md](./002.物理CPU-OS执行流程.md) | 物理对照 | 物理 CPU 的取指-译码-执行循环（本目录的思想源头） |
| [003._mem__serialize_page.md](./003._mem__serialize_page.md) | 内存屏障 | serialize page：8u 无 UseMembar 时的伪远程 membar（native 回程用到） |
| [003.执行引擎/](./003.执行引擎/README.md) | **执行引擎核心** | 取指/译码/栈顶缓存/栈式指令集，含主循环灵魂图与 x86_64/aarch64 对照 |
| [004.方法调用与适配器.md](./004.方法调用与适配器.md) | **方法调用** | i2c/c2i 适配器、vtable/itable stub、Inline Cache 三态（8u312 与 21 对照） |
| [005.本地方法执行.md](./005.本地方法执行.md) | **本地方法** | native entry 全链路：last_Java_frame 锚点、线程状态往返、JNIHandles、JNI wrapper |
| [005.虚拟机字节码执行引擎.md](./005.虚拟机字节码执行引擎.md) | 读书笔记 | 《深入理解 JVM》字节码执行引擎章节笔记 |
| [999.IMGS/](./999.IMGS) | 图片 | 本目录插图 |

## 建议阅读顺序

1. [002.物理CPU-OS执行流程.md](./002.物理CPU-OS执行流程.md) —— 先看物理机怎么做；
2. [003.执行引擎/README.md](./003.执行引擎/README.md) —— 主循环灵魂图，建立全局观；
3. [003.执行引擎/001.取指.md](./003.执行引擎/001.取指.md) → [002.译码.md](./003.执行引擎/002.译码.md) → [003.栈顶缓存.md](./003.执行引擎/003.栈顶缓存.md) —— 解释器三大机制逐个击破（每篇都有 8u312/21 双版本走读与两架构汇编对照）；
4. [004.方法调用与适配器.md](./004.方法调用与适配器.md) —— 从"单方法执行"走向"方法间跳转"：解释器与 JIT 的接壤地带；
5. [005.本地方法执行.md](./005.本地方法执行.md) —— 冲出 JVM：Java 与 native 世界的海关全流程。

## 与相邻模块的关系

- **[../../002.JVM内核/](../002.JVM内核/README.md)**：执行引擎跑在内核搭的舞台 上——栈帧结构（[003.JVM函数调用的栈帧.md](../002.JVM内核/003.JVM函数调用的栈帧.md)）、线程状态机（[004.JavaThread与线程体系.md](../002.JVM内核/004.JavaThread与线程体系.md)）、C++ 字节码解释器（[002.字节码解释器.md](../002.JVM内核/002.字节码解释器.md)）。
- **[../../028.JIT/](../028.JIT/001.晚期%28运行期%29优化.md)**：解释器是 JIT 的对照面——适配器/IC/去优化是两个世界的桥梁：[004.方法调用与适配器.md](./004.方法调用与适配器.md)、[028.JIT/004.去优化-Deoptimization.md](../028.JIT/004.去优化-Deoptimization.md)。
- **[../../016.SafePoint/000.安全点-SafePoint.md](../016.SafePoint/000.安全点-SafePoint.md)**：dispatch 层的 safepoint poll（21）与 native 回程的 `_trans` 协商都归于安全点体系。
- **[../../008.JVM内存/000.JVM自动内存管理/](../008.JVM内存/000.JVM自动内存管理)**：native 执行与 JNIHandles 的内存视角见 [003.本地方法栈.md](../008.JVM内存/000.JVM自动内存管理/003.本地方法栈.md)。
