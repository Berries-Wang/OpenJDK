# 005.字节码指令：五条 invoke 与一张 def 表

> - 源码树：8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src`；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot`。平台 Linux，x86_64 与 aarch64 并行对照
> - 本目录聚焦**方法调用五指令**与**指令集总览**：每条 invoke 指令一篇专文，走"白话 → 8u 源码走读 → 21 走读 → 对比表"路线，全部锚点现场核实

---

## 1. 目录导览

| 文件 | 主题 | 核心结论 |
|---|---|---|
| [007.字节码指令.md](./007.字节码指令.md) | 指令集总览+分发机制 | 先读这篇：TemplateTable=默认引擎，bytecodeInterpreter 只作参考向导 |
| [001.invokestatic.md](./001.invokestatic.md) | 静态调用 | cpCache f1=Method*，稳态一步 load；类初始化的触发点 |
| [002.invokevirtual.md](./002.invokevirtual.md) | 虚方法分派 | vtable 内嵌 Klass 尾部，稳态一次寻址 `klass+index*8` |
| [003.invokespecial.md](./003.invokespecial.md) | 特殊实例调用 | f1 直存 Method* 绕过 vtable；ACC_SUPER 重查陷阱 |
| [004.invokeinterface.md](./004.invokeinterface.md) | 接口分派 | itable 两级表（offset table 搜索+接口内槽位）；f1=接口Klass、f2=接口Method* |
| [005.继承时有同名字段.md](./005.继承时有同名字段.md) | 字段 vs 方法 | 字段无多态（符号引用定 offset）、方法有多态（vtable 定实现） |
| [006.invokeDynamic.md](./006.invokeDynamic.md) | 动态调用点 | BSM→CallSite→MethodHandle；21 拆 ResolvedIndyEntry |
| [InvokeInterface.cpp](./InvokeInterface.cpp) | 配套实验 | g++ -fdump-class-hierarchy 观察 C++ 虚表（004 篇用） |

阅读顺序建议：007 → 001 → 002 → 003 → 004 → 005 → 006。

## 2. 全景图：五条指令共享的一套骨架

五条 invoke 指令（外加内部的 invokehandle）在解释器里共用 `prepare_invoke` 这副骨架，差异全在 **cpCache 条目三个槽怎么用**：

```
                        ┌─────────────────────────────────────────────┐
                        │  cpCache entry (每个调用点一条)              │
                        │  ┌──────┬────────────────┬───────────────┐  │
                        │  │ f1   │ f2             │ flags         │  │
                        │  ├──────┼────────────────┼───────────────┤  │
   invokestatic    ──→  │  │Method│  (不用)         │ 参数数/返回类型│  │  → 直跳
   invokespecial   ──→  │  │Method│  (不用)         │ +判空receiver │  │  → 直跳
   invokevirtual   ──→  │  │      │ vtable索引/     │ vfinal 位     │  │  → vtable[klass+i*8]
                        │  │      │ vfinal时Method │               │  │    或直跳
   invokeinterface ──→  │  │接口K │ 接口Method*     │ forced_virtual│  │  → itable搜索→跳
   invokedynamic   ──→  │  │adapter│ refs数组下标  │ has_appendix  │  │  → push(CallSite)→跳
                        │  └──────┴────────────────┴───────────────┘  │
                        │  8u: entry 内含 bytecode_1/2 = 已解析标记     │
                        │  21: indy 拆到 ResolvedIndyEntry(method判空) │
                        └─────────────────────────────────────────────┘

  首次执行(冷路径)通用链条:
  resolve_cache_and_index 发现未解析
    → InterpreterRuntime::resolve_invoke (8u interpreterRuntime.cpp:713 / 21 :823)
       → LinkResolver::resolve_invoke (8u :1502 / 21 :1629) 按指令分派
          → 解析符号引用/权限校验/选择方法/触发类初始化
       → 回写 cpCache (f1/f2/flags/bytecode 标记)
  此后每次执行(热路径): prepare_invoke 装填 → jump_from_interpreted
    (8u x86_64 templateTable_x86_64.cpp:2975 / 21 x86 templateTable_x86.cpp:3609)
```

## 3. 源码地图（两版两架构）

| 主题 | 8u312 | 21 |
|---|---|---|
| x86_64/x86 模板 | `cpu/x86/vm/templateTable_x86_64.cpp` | `cpu/x86/templateTable_x86.cpp`（32/64 合一，注意文件名！） |
| aarch64 模板 | `cpu/aarch64/vm/templateTable_aarch64.cpp` | `cpu/aarch64/templateTable_aarch64.cpp` |
| 模板登记表 | `share/vm/interpreter/templateTable.cpp` | `share/interpreter/templateTable.cpp` |
| 解析链 | `share/vm/interpreter/linkResolver.cpp` | `share/interpreter/linkResolver.cpp` |
| cpCache | `share/vm/oops/cpCache.cpp/.hpp` | `share/oops/cpCache.*` + `resolvedIndyEntry.hpp` |
| vtable/itable | `share/vm/oops/klassVtable.cpp/.hpp`（itable 也在这） | `share/oops/klassVtable.cpp/.hpp` |
| vtable/itable 寻址宏 | `cpu/x86/vm/macroAssembler_x86.cpp:4887/4967` | `cpu/x86/macroAssembler_x86.cpp:4230/4424` |
| bytecodeInterpreter | `share/vm/interpreter/bytecodeInterpreter.cpp`（默认不用，仅参考） | 仅 `share/interpreter/zero/bytecodeInterpreter.cpp`（Zero 构建） |

两版 x86 解释器寄存器约定（aarch64 对照）：Method*→rbx（rmethod/r12）、receiver→rcx（r2）、flags→rdx、bcp→r13（rbcp/r22）。

## 4. 相邻目录

- 上游机制：[022.JVM执行引擎/003.执行引擎](../022.JVM执行引擎/003.执行引擎/README.md)（取指译码主循环、栈顶缓存）、[022.JVM执行引擎/004.方法调用与适配器](../022.JVM执行引擎/004.方法调用与适配器.md)（拿到 Method* 之后：i2c/c2i 与 Inline Cache）
- 常量池侧：[008.JVM内存/001.Class常量池和运行时常量池](../008.JVM内存/001.Class常量池和运行时常量池.md)（cpCache 条目生命周期、indy/condy 常量）
- 对象侧：[004.类和对象](../004.类和对象/002.对象创建.md)（new 指令与 <init>）、[006.对象内存布局](../008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md)（字段 offset 从哪来）
- JIT 视角：[028.JIT](../028.JIT/README.md)（编译代码如何实现同样的调用语义）
