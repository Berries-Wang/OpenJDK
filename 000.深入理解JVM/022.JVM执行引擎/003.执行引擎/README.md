# JVM 执行引擎 <sup>执行引擎，就是一个运算器，能识别输入的指令，并根据输入的指令执行一套特定的逻辑，最终输出特定的结果</sup>
> 先阅读:[揭秘Java虚拟机#第9章：执行引擎](./../../../006.BOOKs/Unlocking-The-Java-Virtual-Machine/009.Unlocking-The-Java-Virtual-Machine-9.pdf) & [002.物理CPU-OS执行流程.md](./../002.物理CPU-OS执行流程.md)
>>> `JVM执行引擎只是个虚拟系统`，本身不具备真正的运算能力，其内部仍然需要依靠物理CPU才能完成运算功能，而物理CPU仅识别二进制机器指令，JVM执行引擎既然需要依赖物理CPU，就必然需要将字节码指令最终转换为二进制机器指令。

JVM 也完全继承了CPU（OS）的设计思想<sup>取指 -> 译码 -> 执行 -> 继续取指</sup>： a).JVM 有自己的指令集； b).JVM通过软件模拟硬件译码电路来识别JVM指令集；


## 灵魂图：取指-译码-执行主循环

模板解释器把"CPU 的指令周期"搬进了软件：每个字节码对应**一段预先生成好的机器码**（称为 codelet / 模板生成代码），每段机器码的末尾都内联了下一条指令的取指+dispatch 跳转。整个 Java 程序的执行就是在这个环里无限循环。

**图 1：解释器主循环（模板解释器，x86_64 与 aarch64 寄存器对照）**

```
            +--------------------------------------------------------------+
            |            TemplateInterpreter 代码段 (启动时生成)             |
            |                                                              |
   r13/r22  |   +--------+   +---------+   +------------------------+     |
   (bcp) --+-+->| iload_1 |-->| iload_2 |-->| iadd  pop_i/addl(rax)  |--> ... 每个字节码
            |   | codelet |   | codelet |   |     codelet            |     |   一段机器码
            |   +----+----+   +----+----+   +----------+-------------+     |
            |        |             |                   |                   |
            |        |  每段 codelet 末尾都内联了 dispatch_next:             |
            |        v             v                   v                   |
            |   +------------------------------------------------+     |
            |   | 1) 取指: 从 bcp 取 1 字节操作码到 dispatch 索引寄存器    |     |
            |   |    x86_64 : movzbl rbx,[r13+step]  (rbx=索引)          |     |
            |   |    aarch64: ldrb rscratch1,[rbcp,step]! (pre 自增)     |     |
            |   | 2) 推进 PC: bcp += step  (r13 / r22)                   |     |
            |   +------------------------+-------------------------+     |
            |                            |                         |     |
            |                            v                         v     |
            |   3) 查模板跳转表(二级取指): x86_64  lea rscratch1,table     |
            |      jmp [rscratch1+rbx*8]  (表项=8字节地址)                |
            |      aarch64 addw/ldr rscratch2,[rdispatch,idx,uxtw(3)]    |
            |      br rscratch2   (rdispatch=r21 常驻基址)                |
            +--------------------------------------------------------------+
                                        |
                                        +--> 回到某个 codelet 起点 ==> 循环

  两架构解释器专用寄存器(常驻, 不参与分配):
    x86_64 : r13=bcp(字节码PC)  rbx=dispatch索引  rax=栈顶缓存(tos)
    aarch64: r22=rbcp(bcp)      r21=rdispatch(表基址) r0=栈顶缓存(tos)
    跳转表  : DispatchTable _table[number_of_states=10][256]
             (TosState x 字节码 二维 -> 见 003.栈顶缓存.md 图2)
```

一句话：**bcp 指向字节码（一级取指），跳转表把字节码映射为机器码入口（二级取指），codelet 末尾的 dispatch_next 完成下一轮循环**。生成侧的调用链（启动时）为
`TemplateInterpreter::initialize()` → `generate_all()` → `set_entry_points_for_all_bytes()` → `set_entry_points()` → `set_short_entry_points()` → `generate_and_dispatch()`（`t->generate(_masm)` 生成指令体 + `dispatch_epilog` 生成尾部跳转），详见 [002.译码.md](./002.译码.md)。


### 字节码指令定义
> [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/bytecodes.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/bytecodes.cpp)
>> 字节码指令的宽度对于JVM虚拟机完成取指是至关重要的，JVM只有知道了每一个字节码指令所占的宽度，才能完成 "取指 -> 译码 -> 执行 -> 取指" 这种循环，将程序一直运行下去
```c
/**
 * <pre>
 *      format 列记录了操作码和操作数的长度:
 *             b: 总长为1(字节)
 *             bc: 表示操作码后面会跟一个宽度为1字节的操作数,如bipush
 *
 *      ### Java的每个字节码指令都仅占一个字节 ###
 *
 *      ldc 整条指令，操作码和操作数一共只占2字节。
 *      ldc_w ,操作码和操作数一共只占3字节。
 *
 *      字节码指令的宽度对于JVM虚拟机完成取指是至关重要的，JVM只有知道了每一个字节码指令所占的宽度，才能完成
 * "取指 -> 译码 -> 执行 -> 取指" 这种循环，将程序一直运行下去
 * </pre>
 *
 * <pre>
 *     ldc: load constant
 * </pre>
 * JVM启动期间被调用，该函数执行完成之后，各个字节码指令所占的内存宽度便会被JVM所记录，JVM在运行期执行Java程序时会不断读取该函数所维护的表，
 * 计算每个字节码指令的长度
 */
void Bytecodes::initialize() {
  if (_is_initialized) return;
  assert(number_of_codes <= 256, "too many bytecodes");
  // ......
}
```

### 取指
[005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp)（aarch64 对应 [templateInterpreter_aarch64.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/aarch64/vm/templateInterpreter_aarch64.cpp)，dispatch 差异与四路径表见下文"aarch64 对照"）

```cpp
address InterpreterGenerator::generate_normal_entry(bool synchronized) {
  ....
  /**
   * 跳转到目标Java方法的第一条字节码指令，并执行其对应的机器指令
   * > 则，由此，进入到Java的世界中去了
   * > 主要工作: 取指
   */
  __ dispatch_next(vtos);
 
  ....
  
  }

```

> 深入取指的两级机制、dispatch 三宏、x86_64 与 aarch64 的 dispatch 汇编对照、JDK21 的变化 → [001.取指.md](./001.取指.md)

#### aarch64 对照：dispatch 寄存器、取指推进与文件路径（8u312 / 21 实证）

图 1 标了两架构的寄存器名，这里把背后的汇编差异落到源码行号上：

- **dispatch 寄存器分工相反**。x86_64 没有常驻表基址寄存器：字节码号常驻 **rbx**，每次跳转用 `lea rscratch1, 分发表; jmp [rscratch1 + rbx*8]` 现算表基址（8u312 `interp_masm_x86_64.cpp` dispatch_base :473-494，jmp 在 :493；21 `interp_masm_x86.cpp:869`）。aarch64 反过来：表基址常驻 **r21（rdispatch）**——方法入场时 `get_dispatch()` 用 `adrp+lea` 装一次（`interp_masm_aarch64.cpp:165-168`，normal entry 里的调用点 `templateInterpreter_aarch64.cpp:1375`），字节码号则放临时 **rscratch1(r8)**，跳转是 `ldr rscratch2, [rdispatch, rscratch2, uxtw(3)]; br rscratch2`（dispatch_base :431-448，br 在 :447；21 对应 :464-500/:492）。`uxtw(3)` = 索引零扩展后乘 8，与 x86 的 `times_8` 等价。
- **取指推进：一条指令 vs 两步**。x86_64 的 dispatch_next 先 `load_unsigned_byte(rbx, [r13+step])` 再单独 `increment(r13, step)`（:515/:530，注释明言"load 先于推进防 AGI"）；aarch64 一条 `ldrb rscratch1, [rbcp, step]!`（:465）——**pre-index 寻址（`!`后缀）：取字节码的同时把 r22(rbcp) 推进 step**，取指+推进合二为一（21 版 :517）。这也是 [002.译码.md](./002.译码.md) 里 iadd 等模板末尾统一的收尾动作。
- **21 的共同增量**：dispatch_base 内联线程局部 safepoint poll（x86 `testb [r15_thread+poll_word]` :854-861；aarch64 `ldr rscratch2,[rthread+poll_word]; tbnz` :477-481），命中则改跳 `safept_table`——见下方"与其他模块的关系"的安全点一条。

**表：解释器入口文件两版两架构对照（仓库根相对路径，均 ls 实证）**

| 版本 | x86_64 / x86 | aarch64 |
|---|---|---|
| 8u312 | `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateInterpreter_x86_64.cpp`（normal entry :1413，建帧 :568） | `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/aarch64/vm/templateInterpreter_aarch64.cpp`（normal entry :1326，建帧 :597） |
| 21 | `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/cpu/x86/templateInterpreterGenerator_x86.cpp`（32/64 合一；normal entry :1326，建帧 :624） | `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/cpu/aarch64/templateInterpreterGenerator_aarch64.cpp`（normal entry :1569，建帧 :829） |

注意 21 的文件更名：解释器生成器统一加上 `Generator` 后缀并合并 x86 32/64（`templateInterpreter_x86_64.cpp` → `templateInterpreterGenerator_x86.cpp`），aarch64 同步更名。建帧（generate_fixed_frame）的 aarch64 对照走读（stp 成对压栈 vs 逐条 push、寄存器装载时点、monitor/表达式栈预留）见 [JVM函数调用的栈帧 §2.2a](../../002.JVM内核/003.JVM函数调用的栈帧.md)。

### HotSpot —— 栈式指令集虚拟机
HotSpot 是一款基于栈式指令集的虚拟机，栈式指令集虚拟机（Stack-based Instruction Set Virtual Machine）是一种基于栈结构来执行指令的虚拟机设计模型。它与基于寄存器的虚拟机形成对比，是两种主要的虚拟机架构之一。

栈式虚拟机的的设计是将数据压入到栈中，然后运算时弹栈，运算后的结果再压栈，如此反复进行。所以栈式虚拟机相对来说实现起来简单，无需考虑寄存器的分配算法。如JVM主要就是一个栈式虚拟机。<sub>可以将堆栈视为任意大数量的寄存器。</sub>

寄存器虚拟机的设计其实是根据物理机的CPU架构设计是一致的，用寄存器来做数据的存取和运算，所以是一个软CPU的模式，容易实现JIT

Java虚拟机（JVM）主要是一个栈式虚拟机（Stack-based Virtual Machine）。在JVM中，大多数操作都是通过操作栈来进行的，包括算术运算、方法调用、返回值处理等。每个线程在JVM中都有自己的栈，用于存储局部变量、中间计算结果、方法调用的上下文等。

栈式虚拟机的特点是代码简洁、指令少，因为大部分操作都是通过操作栈来完成的。与寄存器虚拟机（Register-based Virtual Machine）相比，栈式虚拟机通常不需要复杂的寄存器分配算法。
`然而，值得注意的是`，JVM并不是纯粹的栈式虚拟机。在JVM的内部实现中，为了优化性能，它也使用了一些寄存器。例如，即时编译器（JIT）在将字节码转换为机器码时，可能会使用寄存器来提高执行效率。此外，Java 7引入的 invokedynamic 指令和 Java 8 引入的 Lambda 表达式等特性，也在某种程度上依赖寄存器操作。
总的来说，虽然JVM在字节码层面上是一个栈式虚拟机，但在底层实现上，它也利用了寄存器的特性来提升性能。

> "不是纯栈机"的最直接证据就是**栈顶缓存**：解释器始终用 rax(x86_64)/r0(aarch64) 缓存操作数栈栈顶 → [003.栈顶缓存.md](./003.栈顶缓存.md)；指令集本身的栈式特征 → [05A.栈式指令集.md](./05A.栈式指令集.md)

## 本目录导航

| 文档 | 主题 | 一句话 |
|---|---|---|
| [001.取指.md](./001.取指.md) | 取指 | bcp → 查跳转表 → codelet；dispatch 三宏；x86_64 `jmp [rscratch1+rbx*8]` vs aarch64 `br rscratch2`（r21 表基址） |
| [002.译码.md](./002.译码.md) | 译码 | TemplateTable::def 如何填 202 个槽位；模板 5 要素；iadd 两架构并排走读 |
| [003.栈顶缓存.md](./003.栈顶缓存.md) | 栈顶缓存 | TosState 10 态；dispatch 表 × TosState 的二维矩阵；tos 寄存器 rax vs r0 |
| [05A.栈式指令集.md](./05A.栈式指令集.md) | 指令集 | 栈式/零地址指令；栈帧重叠 |
| [../004.方法调用与适配器.md](./../004.方法调用与适配器.md) | 方法调用 | invoke 系列落地；i2c/c2i 适配器；vtable/itable stub；IC 三态 |
| [../005.本地方法执行.md](./../005.本地方法执行.md) | 本地方法 | native entry 全链路；last_Java_frame 锚点；线程状态 _thread_in_native 往返 |

### 建议阅读顺序

1. 本文（主循环全局观）→ 2. [05A.栈式指令集.md](./05A.栈式指令集.md)（指令集为什么长这样）→ 3. [001.取指.md](./001.取指.md) → 4. [002.译码.md](./002.译码.md) → 5. [003.栈顶缓存.md](./003.栈顶缓存.md)（三篇构成解释器核心机制闭环）→ 6. [../004.方法调用与适配器.md](./../004.方法调用与适配器.md)（跳出单方法）→ 7. [../005.本地方法执行.md](./../005.本地方法执行.md)（跳出 Java 世界）。

### 亲手观察主循环

这些开关能让"图 1 的循环"现形（均在 8u312 templateInterpreter.cpp `generate_and_dispatch` :540-548 处被织入）：

| flag | 效果 |
|---|---|
| `-XX:+TraceBytecodes` | 每条字节码执行前打印（解释器单步日志） |
| `-XX:StopInterpreterAt=<n>` | 第 n 条字节码处停下（挂调试器） |
| `-XX:+CountBytecodes` | 累计执行的字节码条数（退出时打印） |
| `-XX:+PrintBytecodeHistogram` | 字节码频率直方图（谁在消耗你的 CPU） |

## 与其他模块的关系

- **栈帧**：解释器帧的固定结构（locals/monitor/bcp/oop temp 槽位）由 `generate_fixed_frame` 搭建，细节见 [JVM函数调用的栈帧](../../002.JVM内核/003.JVM函数调用的栈帧.md)
- **JIT**：主循环只覆盖解释执行；编译代码与解释帧互调要靠适配器翻译 → [方法调用与适配器](./../004.方法调用与适配器.md)，去优化回解释器 → [去优化-Deoptimization](../../028.JIT/004.去优化-Deoptimization.md)
- **安全点**：JDK21 起 dispatch_base 内联线程局部 safepoint poll（poll 命中则跳 safepoint 派发表），与 [安全点-SafePoint](../../016.SafePoint/000.安全点-SafePoint.md) 联动
- **线程**：native 执行时的 `_thread_in_Java → _thread_in_native` 状态机 → [JavaThread与线程体系](../../002.JVM内核/004.JavaThread与线程体系.md)
