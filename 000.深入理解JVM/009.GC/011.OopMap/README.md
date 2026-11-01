# OopMap(Object-Oriented Pointer <sup>oop:面向对象指针</sup> Map)
&nbsp;&nbsp;在HotSpot中，有个数据结构（映射表）称为「OopMap」。一旦类加载动作完成的时候，HotSpot就会把对象内什么偏移量上是什么类型的数据计算出来，记录到OopMap。在即时编译过程中，也会在「特定的位置」生成 OopMap，记录下栈上和寄存器里哪些位置是引用。
- 在解释执行时就没有必要生成OopMap了，因为此时本地变量表都是已知的，可以直接添加到GC Roots中.

> **读前须知（源码口径，两版均经 grep 实证）**
> - 8u312 源码树：`005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（前缀 `hotspot/src/...`）；21：`005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（前缀 `src/hotspot/...`）。
> - **编译代码侧的 OopMap 在 `compiler/oopMap.hpp`，不在 `code/` 目录**（很多资料写 `code/oopMap.hpp`，两个版本都实证无此文件）；对象字段侧的 OopMapBlock 在 `oops/instanceKlass.hpp`。本文以源码为准。
> - 本文结构：§为什么需要 → §三分类逐一源码走读（承接原文框架）→ §名词消歧表 → §三分类全景 → §8 vs 21 对比 → §相关文档。

---

## OopMap 背景
OopMap 是一种记录`栈帧`或`寄存器`中哪些位置包含对象引用（OOP，Ordinary Object Pointer）的映射表。它告诉垃圾收集器在执行 GC 时，从哪里可以找到所有的对象引用。主要用于垃圾收集（GC）过程中的准确式垃圾收集（Accurate GC）。

### 为什么需要 OopMap：GC 只想扫"是引用的位置"

GC 的处境：**栈、寄存器、对象体里全都混着"指针"和"非指针"（int、float、压缩过的临时值……）**。逐字猜（保守式 GC）会怎样：

- 把 int 值当指针 → 只能"宁可信其有"，**不敢移动任何对象**（那个 int 可能恰好是对象地址）→ 永远做不了整理型 GC；
- 把指针当 int → 漏标 → 活对象被回收 → 程序崩溃。

HotSpot 走的是**准确式（exact/precision）**路线：谁来用栈/寄存器/对象，谁就顺手登记一份"哪些位置是引用"的名单——解释器按字节码现算、JIT 编译时预生成、类加载时对字段布局记账。GC 拿着名单干活，一个字都不用猜。

```
图 1: 没有 OopMap 的逐字猜测 vs 有 OopMap 的精准名单（8u x86_64 示意）

 [编译帧]  r14=?, rsi=?, [sp+16]=?, [sp+24]=?        [对象] header|int|long|ref|ref|byte...
   保守式: 每个槽都"可能是指针" → 全保守处理 → 不能移动对象、可能误标
   准确式: OopMap(name at pc=0x7f123) 说:
            oop      @ r14
            narrowoop@ [sp+16]        对象的 OopMapBlock 说:
            value    @ [sp+24]  (跳过)   引用区 [offset=24, count=2] 连续2个
   ==> GC 只访问名单上的槽位, 其余一概不看; 对象可以放心搬动(指针由GC改写)
```

两个关键收益（与原文"快速根节点枚举/减少 GC 停顿"一致）：
1. **根枚举只需看名单**：不用扫整栈/整个对象，枚举时间与"引用数量"成正比而非与"内存大小"成正比；
2. **对象可以移动**：整理/复制型 GC（PS/PO/G1/ZGC……）全依赖"指针位置全可知 → 全部可改写"。

顺带一提：准确式的代价是**所有会改变引用位置/类型的地方都要维护名单**——栈上 slot 类型随字节码变（解释器麻烦）、编译器优化会把引用挪进寄存器（JIT 麻烦）、字段重排会让偏移变（类加载器麻烦）。OopMap 体系就是这三个"麻烦"的答案，见下面三分类。

**名词速记：为什么叫 oop**。HotSpot 里 `oop` = Ordinary Object Pointer（普通对象指针），即"指向对象头（`oops/oopDesc`）的裸指针"：64 位开压缩时是 4 字节窄指针（`narrowOop`，堆超 32GB 或显式关 `UseCompressedOops` 才回到 8 字节）；"Map" 就是"位置 → 是不是 oop"的映射。所以 `narrowoop_value` 是 OopMapValue 的独立类型（分类 2 表），窄/宽指针在名单上是两类条目。

---

## OopMap 分类
OopMap is a structure that records where object references (OOPs) are located on the Java stack. Its primary purpose is to find GC roots on Java stacks and to update the references whenever objects are moved within the Heap.（OopMap 是一种结构，用于记录对象引用 （OOP） 在 Java 堆栈上的位置。它的主要目的是在 Java 堆栈上查找 GC 根，并在堆内移动对象时更新引用。）

|分类|介绍|备注|
|-|-|-|
|OopMaps for interpreted methods|OopMaps for interpreted methods. They are computed lazily, i.e. when GC happens, by analyzing bytecode flow. The best reference is the source code (with lots of comments), see [generateOopMap.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/generateOopMap.cpp). InterpreterOopMaps are stored in [OopMapCache](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/oopMapCache.hpp).|用于解释方法的 OopMap。它们是通过分析字节码流，在 GC 发生时惰性计算的。最佳参考是源代码（有很多注释），参见  [generateOopMap.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/generateOopMap.cpp)。InterpreterOopMap 存储在 [OopMapCache](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/oopMapCache.hpp) 中。|
|OopMaps for JIT-compiled methods|They are generated during JIT-compilation and kept along with the compiled code so that VM can quickly find by instruction address the stack locations and the registers where the object references are held.|用于 JIT 编译方法的 OopMap。它们在 JIT 编译期间生成，并与编译后的代码一起保存，以便虚拟机可以通过指令地址快速找到保存对象引用的堆栈位置和寄存器。|
|OopMaps for generated shared runtime stubs.|OopMaps for generated shared runtime stubs. These maps are constructed manually by the developers - authors of these runtime stubs.|用于生成的共享运行时存根的 OopMap。这些映射由开发人员（即这些运行时存根的作者）手动构建。|

During GC JVM walks through all thread stacks. Each stack is parsed as a stream of stack frames. The frames are either interpreted or compiled or stubs. Interpreted frames contain information about Java method and bci (bytecode index). OopMapCache helps to find an OopMap corresponding to the given method and bci. The method of a compiled frame is discovered by instruction address lookup.(在 GC 期间，JVM 会遍历所有线程堆栈。每个堆栈都会被解析为堆栈帧流。这些帧要么是解释执行的，要么是编译执行的，要么是存根执行的。解释执行的帧包含有关 Java 方法和字节码索引 (bci) 的信息。OopMapCache 有助于查找与给定方法和字节码索引对应的 OopMap。编译执行的帧的方法是通过指令地址查找发现的。)

上面这张三分类表是原文的框架，下面按"解释器帧 / JIT 编译代码 / 对象内的 oop 字段"逐一落到源码行号。（第三类在原表里没有单列，但开头原文"一旦类加载动作完成的时候，HotSpot 就会把对象内什么偏移量上是什么类型的数据计算出来"说的正是它，本文补齐。）

### 分类 1：解释器帧——不用预生成，按 (method, bci) 惰性算

**为什么不用预生成**：解释帧的布局是**固定模板**（由高到低：locals/参数 → frame header（method/bcp/cache/Method*…）→ monitor 区 → operand stack，见 `frame_x86.hpp:33-55` 的布局注释与 [JVM函数调用的栈帧](../../002.JVM%E5%86%85%E6%A0%B8/003.JVM%E5%87%BD%E6%95%B0%E8%B0%83%E7%94%A8%E7%9A%84%E6%A0%88%E5%B8%A7.md)）——哪个 slot 是本地变量表第几项、哪个是操作数栈第几格，从帧指针就能推出来。真正随时间变化的只有一件事：**当前执行到哪个字节码（bci）决定哪些 slot 此刻装的是引用**（long 占两格、字节码执行一半时栈顶可能是死值……）。

**源码走读**（8u312 `hotspot/src/share/vm/runtime/frame.cpp`）——`frame::oops_interpreted_do`（:919-1003，21 同名 :876-958）：

```cpp
// :924-925  从帧里直接抠出 method 与 bci —— 解释帧自描述
methodHandle m (thread, interpreter_frame_method());
jint      bci = interpreter_frame_bci();
// :935-944  固定结构：monitor 区逐个 oops_do（monitor 对象是引用，位置由帧布局定）
// :961      max_locals = m->is_native() ? size_of_parameters : m->max_locals()
// :993      InterpreterFrameClosure blk(this, max_locals, m->max_stack(), f);
// :996-1002 ★关键三步：按 (method, bci) 拿"哪些槽是 oop"的位掩码
InterpreterOopMap mask;
if (query_oop_map_cache) { m->mask_for(bci, &mask); }        // 查 OopMapCache
else { OopMapCache::compute_one_oop_map(m, bci, &mask); }    // 缓存没有就算一次
mask.iterate_oop(&blk);   // 只把 oop 槽喂给闭包
```

- `InterpreterOopMap`（8u `interpreter/oopMapCache.hpp:64-147`）不是"映射条目"而是**位掩码**：每个 slot 2 个 bit（`bits_per_entry=2`，:76-79——bit0=oop、bit1=dead），小掩码内联在 `_bit_mask[4]`（:88），超过 256 槽才堆上分配；`is_oop(offset)`（:140）就是移位取位。
- 掩码由 `OopMapCacheEntry`/`OopMapForCacheEntry`（`oopMapCache.cpp:36-110`）驱动 `generateOopMap.cpp` 的**字节码数据流分析**算出——原文"computed lazily by analyzing bytecode flow"即此：第一次 GC 用到某 (method,bci) 才算，算完进 `Method::mask_for` 的全局 `OopMapCache`（按 bci 哈希的环形缓存，`oopMapCache.hpp:149`）。
- 并发口径：`OopMapCache::lookup`（oopMapCache.cpp:520-546）全程持 `OopMapCache lock`（`_mut`，:479 "An OopMapCache lock"，:522 `MutexLocker`），未命中就在锁内现算再入表——所以 GC 线程之间不会算重/算半；调用方断言（method.cpp:218 `Method::mask_for` 一带）还要求"只有 VM 线程/并发 GC 线程/GC 任务线程"才能来查，普通业务线程没有机会走到这。
- 类重定义（JVMTI RedefineClasses）后旧 entry 会 `flush_obsolete_entries`（:509-518）清掉，防旧字节码的掩码被新方法误用。
- 所以原文"解释执行时没有必要生成 OopMap"精确含义是：**不需要像 JIT 那样在编译期为每条指令位置预生成**——布局模板免费、slot 语义用惰性位掩码补上，GC 时按需取。

```
图 2: 解释帧的"固定布局 + 惰性位掩码"（frame::oops_interpreted_do, 8u frame.cpp:919;
      帧布局照 frame_x86.hpp:33-55 的注释, 由高到低）

 栈(高地址)
 +----------------+  locals/参数区   ┐
 +----------------+                  │ InterpreterOopMap（每 slot 2bit, oopMapCache.hpp:76-79）
 | frame header   |  method/bcp/     │  bit0=oop bit1=dead; 由 (method,bci) 查/算, :996-1002
 |  Method*/cache |  自描述, :924-925 │  直接读出 method 与 bci
 +----------------+  monitor 区      │
 | monitor #0     |  逐个 oops_do（位置由帧布局公式算出, :935-944）
 +----------------+
 | operand stack  |  同一张位掩码覆盖（max_locals..max_locals+max_stack）
 +----------------+ <- sp
 判断链: 帧 → m,bci → OopMapCache(命中?) → mask.iterate_oop(&blk)
         → 只对 bit0=1 的 slot 调 f->do_oop(slot地址)
```

（操作数栈顶在 invoke 处的参数也按签名处理：`oops_interpreted_arguments_do`，frame.cpp:1006-1009，`InterpretedArgumentOopFinder` 按方法签名逐参数判断。）

### 分类 2：JIT 编译代码——必须预生成，随代码存放在 CodeBlob 里

**为什么必须预生成**：编译后的机器码没有"局部变量表"概念——C1/C2 优化后引用会待在**任意寄存器**（r14、rbx……）或被 spill 到**任意栈槽**，且同一方法内每个安全点的驻留位置都不同。这些位置只有编译器自己知道，编译完就得交账。

**源码走读**（8u312 `hotspot/src/share/vm/compiler/oopMap.hpp`；21 同路径 `src/hotspot/share/compiler/oopMap.hpp`）：

| 类 | 8u 行号 | 21 行号 | 职责 |
|---|---|---|---|
| `OopMapValue` | :54-146 | :54 | **最小条目**：`(VMReg 位置, 类型)` 打包进一个 short——位置是"虚拟寄存器号"（寄存器或栈槽统一编号）；类型 5 bit（`oop_types`，:75-81）：oop / value / narrowoop / callee_saved / derived_oop |
| `OopMap` | :149-210 | :151 | **一个安全点的名单**：`_pc_offset` + 压缩字节流 `_omv_data`（OopMapValue 逐条 write_on，:90-95）；`set_oop/set_xxx` 编译期登记 |
| `OopMapSet` | :213-269 | :216 | **整个方法所有安全点的名单册**：`add_gc_map(pc, map)`（:239）按 pc 排序收集；`find_map_at_offset(pc)`（:246）按返回地址查名单 |
| `OopMapStream` | :272-288 | :362 | 名单的**遍历器**：解压 `_omv_data`，`is_done()/next()/current()`，可按类型掩码过滤 |
| `DerivedPointerTable` | :297-309 | :481 | 派生指针（`obj.field+偏移` 这类地址）登记，GC 后按基址重算（COMPILER2 才有） |
| `ImmutableOopMap(Pair/Set)`、`ImmutableOopMapBuilder` | 无 | :272/:313/:328 | 21 新增：见下"8 vs 21" |

**生成时机**：编译器在**每个可能发生 GC 的指令位置**（= safepoint：方法调用、循环回边、unwind 等）落一条 OopMap。

```
图 3: 一份 OopMap 的诞生（编译期）与消费（GC 期）——以 C2 为例

 [编译期] opto/output.cpp
   ir 里的 MachSafepointNode ──emit──► 机器码 + pc 偏移
        │
        ├─ Process_OopMap_Node(21 output.cpp:935 / 8u :830)
        │     对该 safepoint 的每个 live 值问编译器: 你在哪? 是 oop 吗?
        │     map->set_oop(reg) / set_narrowoop(reg) / set_callee_saved(...) ...
        │
        └─ _oop_map_set->add_gc_map(pc_offset, map)   (21 :1487 / 8u :1375)
                │
                v  nmethod 安装时
   CodeBlob::_oop_maps ──(8u) 深拷贝到 C 堆 codeBlob.cpp:146-154
                     └─(21) ImmutableOopMapBuilder.build() 定格 oopMap.cpp:860
 [GC 期] frame.cpp / compiler/oopMap.cpp
   线程停在这个 nmethod 的某 pc
        │ fr->cb()->oop_map_for_return_address(pc)   ← 按返回地址定位名单
        v
   OopMapStream(名单, mask=oop|narrowoop|value)
        │  fr->oopmapreg_to_location(omv.reg(), reg_map)  ← VMReg → 实际地址
        v
   oop_fn->do_oop(loc)  → 交给 GC（标记/搬运/改指针）
```

- C2：`opto/output.cpp`——`PhaseOutput::Process_OopMap_Node`（21 :935 起；8u `Compile::Process_OopMap_Node` :830 起）在 emit 机器码时为每个 `MachSafepointNode` 写 `_oop_map_set->add_gc_map(current_offset, map)`（21 :1487/1690 一带，8u :1375/1576）；非安全点 poll 的窄化版本由"non-safepoint"版处理（21 :1103，8u :984 注释）。
- C1：`c1/linearScan.cpp` 在线性扫描分配寄存器时同步产出每个 safepoint 的 OopMap（live 区间内是引用的 → set_oop）。
- 运行时 stub（原文表格第 3 行）：`StubGenerator`/`SharedRuntime` 生成代码的作者**手工**构造 OopMapSet（如 x86 的 `Runtime1::generate_handle_exception`，`c1_Runtime1_x86.cpp:643`，靠 `generate_oop_map`/`save_live_registers`（:319-330/:407）按保存动作记账）——因为 stub 没有编译器代劳。

**VMReg：名单里的"地址语言"**。`OopMapValue` 不直接存栈偏移，存的是 `VMReg`（`code/vmreg.hpp`，两版同路径）——把物理寄存器与栈槽统一编号成一个小整数（寄存器 0..n，栈槽从 `VMRegImpl::stack0` 起连续编号，8u vmreg.cpp:30）。这样一份名单同时覆盖"引用在 r14"和"引用 spill 在 [sp+24]"两种情况；消费端 `frame::oopmapreg_to_location(omv.reg(), reg_map)` 按 RegisterMap（`runtime/registerMap.hpp`，记录遍历栈时各被调用者保存寄存器落在哪）把它翻回真实地址。遍历**调用链上多个帧**时，RegisterMap 逐帧上卷（`OopMapSet::update_register_map`，compiler/oopMap.cpp:463），保证 caller 帧里被 callee 保住的引用也不漏。

**存放与消费**：
- 8u：nmethod 构造时把 OopMapSet **深拷贝进 C 堆**挂在 CodeBlob 上——`codeBlob.hpp:77` `OopMapSet* _oop_maps`；`codeBlob.cpp:146-154 set_oop_maps`（`p->copy_to(NEW_C_HEAP_ARRAY(...))`）。
- 21：`ImmutableOopMapBuilder`（compiler/oopMap.cpp:750-870）把编译期临时的 OopMapSet 压成**不可变连续块**（`ImmutableOopMapPair{pc_offset, oopmap_offset}` 数组 + 名单体），CodeBlob 持 `ImmutableOopMapSet*`（codeBlob.hpp:100）。好处：去优化与 GC 共享只读视图、查找无需追逐指针。
- GC 扫编译帧：`frame::oops_code_blob_do`（8u frame.cpp:1011-1014；21 :961-980）→ 8u `OopMapSet::oops_do(fr, reg_map, f)`（compiler/oopMap.cpp:357）→ `all_do`（:363-459）：
  1. `cb->oop_map_for_return_address(fr->pc())` 按 pc 找名单（`find_map_at_offset` 二分，oopMap.hpp:246）；
  2. `OopMapStream` 遍历条目，`fr->oopmapreg_to_location(omv.reg(), reg_map)` 把"虚拟寄存器号"翻译成当前帧上的实际地址（寄存器走 RegisterMap，栈槽按 sp 偏移）；
  3. `oop_fn->do_oop(loc)` 喂给 GC；narrowoop 条目按 4 字节窄指针处理（:444-455；大端机器寄存器内窄指针还要 +4 修正——Linux x86_64/aarch64 均小端，不受影响）；
  4. derived_oop 条目先进 `DerivedPointerTable`（:375-406，必须在基址被改写前登记）；
  5. callee_saved 条目由 `update_register_map`（:463）回填 RegisterMap，供**caller 帧**的遍历把"被 callee 保存在我帧里的引用"也找出来。
- **OopMapBlock 在这里是什么角色？——没有角色**：编译帧侧的最小单位是 `OopMapValue`，`compiler/oopMap.hpp` 里**不存在** OopMapBlock 类（两版均实证）。"OopMapBlock"这个名字专属于对象字段侧（见分类 3 与消歧表）。若在资料里看到"编译帧的 OopMapBlock"，多半是把 OopMapValue 记岔了。

### 分类 3：对象内的 oop 字段——类加载时用 OopMapBlock 记账

**问题**：GC 扫一个对象时，对象体里 int/long/引用混排（还有字段重排，见 [000.OopMapBlock](000.OopMapBlock.md)），总不能每扫一个对象都去解析一遍字段元数据。

**方案**：类解析（classFileParser）排版字段布局时，把"**从偏移 X 开始连续 count 个引用**"压成一个 8 字节的 `OopMapBlock{int _offset; uint _count;}`（8u `oops/instanceKlass.hpp:118-136`；21 `:93-128`），**多个 block 依次嵌在 InstanceKlass 尾部**（itable 之后，`start_of_nonstatic_oop_maps`，8u hpp:1031-1033；21 inline 声明 :949 + `instanceKlass.inline.hpp:52`），块数由 `_nonstatic_oop_map_size`（8u hpp:268）/ 21 `nonstatic_oop_map_count()`（:667）记录。静态字段另有 `java_lang_Class` 镜像对象承担（静态引用挂在 mirror 上，扫 mirror 即可）。

**GC 扫对象就按 block 跳着走**：`InstanceKlass::oop_oop_iterate`（8u instanceKlass.cpp:2353 起的宏族；21 instanceKlass.inline.hpp `oop_oop_iterate_oop_map` :90-124）：

```
图 4: 一个对象按 OopMapBlock 精准扫 4 个引用字段、跳过 5 个原始类型字段

 class Order { int id; long no; Object buyer; String note; double price;
              boolean done; List<Item> items; Date created; int qty; }
   InstanceKlass 排版后(FieldsAllocationStyle=1, 引用垫底):
   对象体: [header][int id][long no][double price][boolean done][int qty]
           [ ref buyer ][ ref note ][ ref items ][ ref created ]
              \________ 引用被排到一起, 一两个 block 就够 ________/
   OopMapBlock[0]: offset=40, count=4   （连续 4 个引用, 一个 block 全覆盖）

 GC 扫描(伪码, 源码 InstanceKlass_OOP_MAP_ITERATE, 8u instanceKlass.cpp:2252):
   for (map = start_of_nonstatic_oop_maps(); map < end; ++map)
       closure.do_oop_range( obj + map->offset(), map->count() )
   ==> 4 个引用一次连续访问, 5 个原始字段零成本跳过(根本不会形成访存)
   若字段没重排(引用与原始交错), block 会变多: 每个连续引用段一个 block
```

这一支也覆盖**继承**：子类的 block 数组以"复制父类 block + 追加自己的"方式拼接（8u `classFileParser.cpp:fill_oop_maps` :4492-4528 先 `*this_oop_map++ = *super_oop_map++`，父类末尾引用与子类开头引用相邻时还能合并；21 由 `OopMapBlocksBuilder::initialize_inherited_blocks/add/compact` 完成，classFileParser.cpp:3972-4050）。所以扫子类实例时父类引用字段一并覆盖，不需要递归上溯 klass 链。

补充两点边界：
- **数组类型的元素**不走 OopMapBlock（数组是 length + 连续 oop 体，由 `ObjArrayKlass::oop_oop_iterate_range`（objArrayKlass.cpp:521-525）直接区间扫描）；
- **静态引用字段**不走 OopMapBlock——静态字段存在 java.lang.Class 的镜像对象（mirror）里，mirror 自身是普通 instance，扫它即覆盖静态引用；`_static_oop_field_count`（8u instanceKlass.hpp:415）只做计数。

---

## 名词消歧表（重点：同名/近名结构各服务谁）

| 名字 | 定义处（8u / 21） | 服务的对象 | 一句话职责 |
|---|---|---|---|
| `OopMapValue` | `compiler/oopMap.hpp:54` / `:54` | **编译帧** | 一个安全点名单里的单条记录：某寄存器/栈槽是什么类型 |
| `OopMap` | `compiler/oopMap.hpp:149` / `:151` | 编译帧 | 一个 pc（安全点）的完整名单 |
| `OopMapSet` | `compiler/oopMap.hpp:213` / `:216` | 编译帧 | 一个 nmethod 的全部名单（按 pc 查找） |
| `ImmutableOopMap(Set)` | 无 / `compiler/oopMap.hpp:272/328` | 编译帧（21） | 21 把 OopMapSet 定格成不可变、连续内存布局，省内存省指针追逐 |
| `InterpreterOopMap` | `interpreter/oopMapCache.hpp:64` / `:65` | **解释帧** | 某 (method,bci) 的 slot 位掩码（每 slot 2 bit），惰性计算+缓存 |
| `OopMapBlock` | `oops/instanceKlass.hpp:118` / `:93` | **堆对象** | 某类实例中"从 offset 起连续 count 个引用"的记账块，嵌在 klass 尾部 |

**同名陷阱澄清**（实证）：两个版本的 `compiler/oopMap.hpp` 里都**没有** `OopMapBlock`；`OopMapBlock` 只在 `instanceKlass.hpp`。它与编译侧 `OopMap` 是**两套不相干的体系**（一个描述对象内的字段引用，一个描述栈/寄存器里的引用），不存在"OopMap 由 OopMapBlock 组成"的包含关系——那是 [000.OopMapBlock](000.OopMapBlock.md) 早期笔记的口径问题，该文已修正并详细展开。

另一个近名混淆是 `code/oopRecorder.hpp` 的 **OopRecorder**：它是编译时给"调试信息/去优化元数据"记录 oop 常量与 jvm 常量编号的账本（按值去重的哈希表），服务于 scope debug 信息，不参与 GC 扫栈；与 OopMapSet 的关系是"同一份编译产物里各管一摊"。

```
图 5: 三分类全景 —— 谁在什么时机、给谁造名单

 类加载/解析                     JIT 编译                      运行期(GC 时)
 classFileParser ──OopMapBlock──► C1/C2 emit ──OopMap/OopMapSet──► OopMapCache 惰性算
 (字段布局, 引用垫底)             (每个 safepoint 一份)           InterpreterOopMap
        │                              │                              │
        v                              v                              v
   InstanceKlass 尾部             CodeBlob::_oop_maps            Method::mask_for(bci)
   [blk0][blk1]...                (21: ImmutableOopMapSet)       (+generateOopMap.cpp)
        │                              │                              │
        ╰──────────────╮               ╰──────────────╮               ╰──────────╮
                       v                              v                          v
                  GC 遍历堆对象               frame::oops_code_blob_do   frame::oops_interpreted_do
                  oop_oop_iterate             OopMapStream 遍历名单      mask.iterate_oop 遍历位掩码
                  (按 block 跳着扫)           (按 pc 找名单)             (按 (m,bci) 找掩码)
```

### 常见误区清单（每条都对过源码）

1. **"OopMap 在 code/oopMap.hpp"** —— 错。两版都在 `compiler/oopMap.hpp`（`code/` 下只有 oopRecorder，那是为调试信息/去优化记录"哪些常量池常量是 oop"的另一套东西，`code/oopRecorder.hpp`）。`code/` 目录里的相关者是消费者：`codeBlob.hpp` 持有 `_oop_maps`。
2. **"编译帧的 OopMapBlock"** —— 不存在这个类；编译侧条目叫 `OopMapValue`。OopMapBlock 只在 `oops/instanceKlass.hpp`（8u :118 / 21 :93）。
3. **"解释帧完全没有 OopMap"** —— 半错。不需要**预生成**，但 GC 时会用 `InterpreterOopMap` 位掩码（按 (method,bci) 惰性算，进 OopMapCache）；原文的"computed lazily"与 `mask_for(bci,&mask)`（frame.cpp:998）互为印证。
4. **"OopMap 只为 GC 服务"** —— 不止。去优化用它重建解释帧（vframeArray 按 OopMap 把编译帧寄存器/栈槽映射回 locals/operand stack）、栈上替换 OSR、以及 JVMTI 弹栈（force_early_return）都依赖同一张名单。
5. **"寄存器里的引用 GC 看不见"** —— 恰恰相反，OopMapValue 的 VMReg 统一编号寄存器与栈槽（`code/vmreg.hpp` 的 `VMRegImpl`），r14 与 [sp+16] 在名单里一视同仁。
6. **"对象头里有 OopMap"** —— 没有。名单在**类**（InstanceKlass 尾部）不在对象里；同类的所有实例共享同一份 block 数组——这也是它能摊薄成本的原因（8 字节/类 vs 每对象一份）。

### 一次 GC 里 OopMap 体系的调用链（8u，自顶向下速查）

```
Threads::oops_do / possibly_parallel_oops_do        (根枚举入口, thread.cpp)
  └ JavaThread::oops_do (thread.cpp:2737)
      └ for(StackFrameStream fst(this); !fst.is_done(); fst.next())  (:2776-2778)
          └ frame::oops_do(f,cld_f,cf,map) → oops_do_internal (frame.cpp:1159)
              ├ 解释帧: frame::oops_interpreted_do (frame.cpp:919)
              │    └ m->mask_for(bci,&mask) → OopMapCache::compute_one_oop_map
              │         (未命中则 generateOopMap.cpp 数据流分析) → mask.iterate_oop
              ├ 编译帧: frame::oops_code_blob_do (frame.cpp:1011)
              │    └ OopMapSet::oops_do (compiler/oopMap.cpp:357) → all_do (:363)
              │         └ oop_map_for_return_address(pc) + OopMapStream + do_oop
              └ 堆对象阶段: InstanceKlass::oop_oop_iterate (instanceKlass.cpp:2353)
                   └ InstanceKlass_OOP_MAP_ITERATE (:2252) 按 OopMapBlock 连续扫引用
（PO/PS 的并行版根扫在 pcTasks.cpp:81 / psScavenge.cpp，闭包不同、OopMap 消费同链）
```


## OopMap功能
### 1. 快速根节点枚举: 在 GC 根节点枚举时，不需要扫描整个栈和寄存器，只需查看 OopMap 即可知道哪些位置存放着引用。
#### 应用1: [11.3:标记普通的根对象](../../../006.BOOKs/深入剖析Java虚拟机.epub)
“Threads::possibly_parallel_oops_do()或Threads::oops_do()：这两个函数会遍历Java的解释栈和编译栈。Java线程在解释执行Java方法时，每个Java方法对应一个调用栈帧，这些栈桢的结构基本固定，栈帧中含有本地变量表。另外，在一些可定位的位置上还固定存储着一些对oop的引用（如监视器对象），垃圾收集器会遍历这些解释栈中引用的oop并进行处理。Java线程在编译执行Java方法时，编译执行的汇编代码是由编译器生成的，同一个方法在不同的编译级别下产生的汇编代码可能不一样，因此编译器生成的汇编代码会使用一个单独的OopMap记录栈帧中引用的oop，以保存汇编代码的CodeBlob通过OopMapSet保存的所有OopMap，可通过栈帧的基地址获取对应的OopMap，然后遍历编译栈中引用的所有oop。”

摘录来自: 马智. “深入剖析Java虚拟机 源码剖析与实例详解(基础卷)。” 

（源码对齐：这段话里的"遍历解释栈和编译栈"在 8u 即 `Threads::oops_do` → 逐帧 `frame::oops_do_internal`（frame.cpp:1159-1168，解释帧走 `oops_interpreted_do`、编译帧走 `oops_code_blob_do`）；根枚举为什么必须 STW，见 [035 全景](../035.GC%E6%B8%85%E7%90%86%E6%B5%81%E7%A8%8B%E5%85%A8%E6%99%AF-%E5%90%84%E6%94%B6%E9%9B%86%E5%99%A8STW%E5%AF%B9%E7%85%A7.md)开头一节与 [005.可达性分析算法](../005.%E5%8F%AF%E8%BE%BE%E6%80%A7%E5%88%86%E6%9E%90%E7%AE%97%E6%B3%95.md)。）

### 2. 安全点（Safepoint）优化：JVM 只在特定位置（如方法调用、循环跳转等）生成 OopMap，这些位置称为安全点。
（深化：反过来才更本质——**正因为只在安全点有名单，GC 线程才能"只在这些点"看到一致的状态**：编译代码在每个安全点埋了读全局轮询页的指令（x86_64 上是访问 `SafepointPolling` 地址的 test；aarch64 同义），页面属性一变、线程便停在那条指令上，此刻它栈/寄存器的形态与该 pc 的 OopMap 严格对应。全局构造：每个编译方法的名单册 + 解释器 `DispatchTable` 的模式切换（`Interpreter::notice_safepoints`，让每条字节码分派前多查一次轮询）共同构成"全线程可停点集合"，机制详见 [000.安全点-SafePoint](../../016.SafePoint/000.%E5%AE%89%E5%85%A8%E7%82%B9-SafePoint.md)。）
### 3. 减少 GC 停顿时间：通过预先生成的 OopMap，GC 可以快速定位所有引用，而不需要全栈扫描。
（补充第 4 项：**支持对象移动**——准确名单让 GC 在搬运对象后能"按名单改写所有指针"（栈上的、寄存器里的、对象字段里的），这是 PS/PO/G1/ZGC 一切整理与复制算法的前提；去优化时同样靠 OopMap 重建解释帧，见 [004.去优化-Deoptimization](../../028.JIT/004.%E5%8E%BB%E4%BC%98%E5%8C%96-Deoptimization.md)。）

---

## OopMap结构
（按前文三分类，结构速查；详细行号见各节。）

```
图 6: 三类结构总览

编译帧侧（compiler/oopMap.hpp）                 解释帧侧（interpreter/oopMapCache.hpp）
OopMapSet  ─ OopMap*[] 按 pc 排序                OopMapCache ─ (Method,bci) 哈希
  └ OopMap  ─ _pc_offset + 压缩流                  └ InterpreterOopMap ─ 每 slot 2bit 位掩码
      └ OopMapValue(short): [reg:11bit|type:5bit]      (bit0=oop, bit1=dead)
对象侧（oops/instanceKlass.hpp）
InstanceKlass: [Klass头|vtable|itable|OopMapBlock[0..n)|implementor...]
                 └ OopMapBlock: int _offset; uint _count   // 连续引用段的起点+个数
```

`OopMapValue` 的位打包细看（8u oopMap.hpp:63-81，21 同）：

```
 一个 short（16 bit）= 类型 5 bit + 位置 11 bit
   type_bits=5: unused=0 / oop=1 / value=2 / narrowoop=4 / callee_saved=8 / derived_oop=16
   register_bits=11: VMReg 编号（寄存器号或 stack0 起的栈槽号）
 是 2 的幂值 ⇒ OopMapStream 可用位掩码一次过滤多种类型（"powers of 2, for masking"，:76 注释）
 callee_saved/derived_oop 还带副寄存器 _content_reg（保存者/基址），所以写流时会多写一个 int（:90-95）
```

## OopMap工作流程
### 出现在汇编代码中
+ 出现在 safepoint 逻辑中:![oopMap-In_safepoint.jpg](./000.REFS/oopMap-In_safepoint.jpg)

（对这张图的源码注脚：编译代码里每个 `poll` 指令（x86_64 `test rax,[rip+off]` 读 SafepointPolling 页；aarch64 用 `safepoint_poll` 同义）落点处，nmethod 的 OopMapSet 必有一份对应 pc 的 OopMap——线程停在 poll 上时，VMThread 才能按名单枚举它的栈。）

---

## 8 vs 21 对比表（文件组织与接口演进，实证）

总基调：**13 年间 OopMap 的"语义"一字未变**（谁在什么位置是引用），变的全是**工程化**——文件目录重排（`share/vm/compiler` → `share/compiler`）、Immutable 化（内存布局连续、只读共享）、宏改模板、字段布局引擎重写。这符合它"GC 基础设施中最底层契约"的地位：动语义等于动所有收集器。

| 维度 | 8u312 | 21 | 备注 |
|---|---|---|---|
| 编译侧文件 | `share/vm/compiler/oopMap.hpp/.cpp` | `share/compiler/oopMap.hpp/.cpp` + 新增 `oopMap.inline.hpp` | 目录重排（`share/vm` → `share`），**都不在 code/ 下** |
| 编译侧最小条目 | `OopMapValue`（short 打包） | 同 | 5 类型位标记一致 |
| nmethod 持有类型 | `OopMapSet*`（C 堆深拷贝，codeBlob.cpp:146-154） | `ImmutableOopMapSet*`（codeBlob.hpp:100） | 21 由 `ImmutableOopMapBuilder`（oopMap.cpp:750-870）把 ResourceObj 的 OopMapSet **压缩定格**为连续 buffer：省去逐条指针，且去优化/堆遍历可共享只读 |
| 帧遍历入口 | `frame::oops_code_blob_do`（frame.cpp:1011）→ `OopMapSet::oops_do/all_do`（compiler/oopMap.cpp:357/363） | 同名（frame.cpp:961）→ `ImmutableOopMap::oops_do`（oopMap.inline.hpp） | 查找逻辑（按返回地址二分 pc）不变 |
| 解释侧 | `InterpreterOopMap` 每 slot 2bit + `OopMapCache` 环形缓存 | 同构（oopMapCache.hpp:65/149） | 21 主要是内部用 `GrowableArray`/指针风格翻新 |
| `mask_for` 数据流分析 | `generateOopMap.cpp`（`GenerateOopMap`，generateOopMap.hpp:290） | 同路径 `oops/generateOopMap.cpp` | 算法基本未动 |
| 对象侧 OopMapBlock | `{offset,count}` 两个访问器 | 增 `increment_count/offset_span/end_offset/is_contiguous/compare_offset`（instanceKlass.hpp:103-123） | 21 给类解析期的"排序+合并"用（配合下一条） |
| 字段布局→block 填充 | classFileParser.cpp `compute_oop_map_count`(:4461)/`fill_oop_maps`(:4492)，手写偏移数组 | `OopMapBlocksBuilder`（classFileParser.hpp:54；add/compact，cpp:3981/4008）+ 全新 `fieldLayoutBuilder.cpp` | 21 字段布局重写为 block 图算法；`FieldsAllocationStyle` 参数被移除，但"原始字段在前、引用垫底"的默认策略保留（fieldLayoutBuilder.cpp:609-627 注释自认是 FieldAllocationStyle 1 的演进） |
| 遍历宏 | `InstanceKlass_OOP_MAP_ITERATE` 宏族（instanceKlass.cpp:2252-2320） | 模板化 `oop_oop_iterate_oop_map`（instanceKlass.inline.hpp:90-124） | 21 用 `OopClosureType` 模板特化替代宏 |

---

## 本文涉及源码文件清单（路径均为仓库根相对）

| 文件（8u312 = `hotspot/src/share/vm/` 前缀；21 = `src/hotspot/share/` 前缀） | 版本差异 | 角色 |
|---|---|---|
| `compiler/oopMap.hpp` / `.cpp` | 21 拆出 `oopMap.inline.hpp`，新增 Immutable 族 | 编译帧 OopMap 全家（OopMapValue/OopMap/OopMapSet/OopMapStream） |
| `code/codeBlob.hpp` / `.cpp`（8u :77/:146-154；21 :100） | 8u 持 OopMapSet*，21 持 ImmutableOopMapSet* | 名单的宿主：随 nmethod 存活 |
| `interpreter/oopMapCache.hpp` / `.cpp` | 两版同构 | InterpreterOopMap 位掩码 + 全局缓存（:520 lookup 持锁） |
| `oops/generateOopMap.cpp` / `.hpp`（8u :290 GenerateOopMap） | 21 同路径 | 字节码数据流分析，惰性算掩码的引擎 |
| `runtime/frame.cpp`（8u :919/:1011/:1159；21 :876/:961） | 签名微调 | 帧遍历三入口（解释/编译/公共） |
| `runtime/thread.cpp`（8u :2737 JavaThread::oops_do） | 21 同名 | 根枚举：StackFrameStream 逐帧 (:2776-2778) |
| `oops/instanceKlass.hpp`（8u :118；21 :93）+ `.cpp`（8u :2252 宏族）/ `.inline.hpp`（21 :90） | 宏 → 模板 | 对象侧 OopMapBlock 与 oop_oop_iterate |
| `classfile/classFileParser.cpp`（8u :4461/:4492） | 21 新增 OopMapBlocksBuilder（hpp :54，cpp :3981/:4008）+ fieldLayoutBuilder.cpp | 类解析期把字段布局折成 block |
| `code/vmreg.hpp`/`.cpp`（stack0，8u cpp:30） | 21 同 | 名单里的统一"地址语言" |

## 相关文档

- [000.OopMapBlock](000.OopMapBlock.md) —— 对象字段视角的 OopMapBlock 逐字段走读（消歧声明在彼处）
- [005.可达性分析算法](../005.%E5%8F%AF%E8%BE%BE%E6%80%A7%E5%88%86%E6%9E%90%E7%AE%97%E6%B3%95.md) —— 名单服务的下游：根枚举与图遍历
- [035.GC清理流程全景-各收集器STW对照](../035.GC%E6%B8%85%E7%90%86%E6%B5%81%E7%A8%8B%E5%85%A8%E6%99%AF-%E5%90%84%E6%94%B6%E9%9B%86%E5%99%A8STW%E5%AF%B9%E7%85%A7.md) —— 根枚举一节：OopMap 名单在哪里被消费
- [000.安全点-SafePoint](../../016.SafePoint/000.%E5%AE%89%E5%85%A8%E7%82%B9-SafePoint.md) —— 名单为什么只挂在安全点上
- [004.去优化-Deoptimization](../../028.JIT/004.%E5%8E%BB%E4%BC%98%E5%8C%96-Deoptimization.md) —— OopMap 的非 GC 用途：按名单重建解释帧
- [003.JVM函数调用的栈帧](../../002.JVM%E5%86%85%E6%A0%B8/003.JVM%E5%87%BD%E6%95%B0%E8%B0%83%E7%94%A8%E7%9A%84%E6%A0%88%E5%B8%A7.md) —— 解释帧固定布局（locals/monitor/operand stack）的底层
- 源码直通：8u [compiler/oopMap.hpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/compiler/oopMap.hpp)、21 [compiler/oopMap.hpp](../../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share/compiler/oopMap.hpp)

## 参考资料
+ [https://stackoverflow.com/questions/26029764/what-does-oop-maps-means-in-hotspot-vm-exactly](https://stackoverflow.com/questions/26029764/what-does-oop-maps-means-in-hotspot-vm-exactly)
+ [https://bbs.huaweicloud.com/blogs/139877](https://bbs.huaweicloud.com/blogs/139877)
+ [深入剖析Java虚拟机](../../../006.BOOKs/深入剖析Java虚拟机.epub)
+ [课程笔记-SafePoint-Markus-Grönlund](../../016.SafePoint/002.课程笔记-SafePoint-Markus-Grönlund.md)

