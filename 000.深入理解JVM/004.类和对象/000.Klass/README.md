# Klass(C++) 和 Class(Java)

> - 源码树：8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src`（下文简写 `hotspot/src/...`）；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share`（下文简写 `src/hotspot/share/...`）。均为仓库根相对路径，行号 `grep -n` 实证
> - 配套：[../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md)（二分动机与 klass↔mirror 三角）、[000.InstanceKlass类.md](000.InstanceKlass类.md)（InstanceKlass 详解）、[../001.Oop/README.md](../001.Oop/README.md)（oop 侧）
> - 本文下半部分为源码级深化：§继承体系全树 → §Klass 基类成员走读（含内嵌 vtable）→ §JDK8 走读 → §JDK21 走读 → §8u vs 21 对比表

> 阅读[深入剖析Java虚拟机#第二章](../../../006.BOOKs/深入剖析Java虚拟机.epub) & [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/klass.hpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/klass.hpp)

## 摘要
+ HotSpot 使用Klass<sub>通过Klass完成方法调用并获取类型信息，Klass基于C++的虚函数提供Java多态支持</sub>表示Java类；使用oop表示Java对象<sub>不提供任何虚函数功能,oop实例保存了对应Klass的指针</sub>;
+ Java类中可能定义了静态或非静态字段，因此将非静态字段值存储在oop中，静态字段值存储在表示[当前Java类的java.lang.Class对象]中
   ```txt
      静态字段值存储在java.lang.Class(与Java类对应的)对应的oop对象中. 2.1.3 InstanceKlass的子类
   ```
+ 静态字段如何保存的？[klass.hpp#_java_mirror;](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/klass.hpp)
+ 数组的元组类型和元素类型:[005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/arrayKlass.hpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/arrayKlass.hpp)
   ```txt
      元素类型: 数组元素类型（Element Type）指的是数组去掉所有维度的类型
      元组类型: 而数组的组件类型（Component Type）指的是数组去掉一个维度的类型
   ```
+ 数组类创建
   ```c++
        // openjdk/hotspot/src/share/vm/oops/klass.hpp
        Klass* array_klass(int rank, TRAPS) 
        
        // 多维数组类创建逻辑
        Klass* InstanceKlass::array_klass_impl(instanceKlassHandle this_oop, bool or_null, int n, TRAPS);

   ```

+ Klass继承体系中涉及的C++类主要提供两个功能: 001. 提供C++层面的Java类型(包括Java类和Java数组)表示方式,也就是用C++类来描述Java类型； 002.方法分派(根据Java虚函数表和Java接口函数表来完成)；

---

## Klass继承体系
Klass继承体系中涉及的C++类主要提供两个功能:
+ 提供C++层面的Java类型(包括Java类和Java数组)表示方式,也就是用C++类来描述Java类型
+ 方法分派(根据Java虚函数表和Java接口函数表来完成)
```txt
MetaspaceObj
|
Metadata
|
Klass (抽象基类)
├─ InstanceKlass (普通类)
│   ├─ InstanceRefKlass (引用类)
│   ├─ InstanceClassLoaderKlass (类加载器)
│   └─ InstanceMirrorKlass (Class对象)
└─ ArrayKlass (抽象基类)
    ├─ TypeArrayKlass (基本类型数组)
    └─ ObjArrayKlass (对象数组)
```

###  Klass(C++) VS Class(Java) 
|C++ Klass|Java Class||
|-|-|-|
|Klass||Klass相当于java.lang.Class对象|
|InstanceMirrorKlass|java.lang.Class||
|InstanceRefKlass|java.lang.ref.Reference|通过_reference_type可以将普通类与引用类型区分开，因为引用类型需要垃圾收集器进行特殊处理。|
|InstanceKlass|一个具体的Java类型（这里的Java类型不包括Java数组类型）||
|InstanceClassLoaderKlass|java.lang.ClassLoader|InstanceClassLoaderKlass类没有添加新的字段，但增加了新的oop遍历方法，在垃圾回收阶段遍历类加载器加载的所有类来标记引用的所有对象|
|ArrayKlass||ArrayKlass类继承自Klass类，是所有数组类的抽象基类|
|TypeArrayKlass||表示数组组件类型是Java基本类型|
|ObjArrayKlass||ObjArrayKlass是ArrayKlass的子类，其属性用于判断数组元素是类还是数组|


## QA
### 一个Java类,在C++的世界中，有几个Klass与之对应
```txt
    + 1 个 InstanceKlass（元数据核心）。
    + 1 个 java.lang.Class 对象（Java 层镜像）。

    # Java类对象如何访问静态属性: 005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/klass.hpp
    /**
     * java/lang/Class instance mirroring this class
     * 
     * 这个字段指向 该Java类静态字段的oop对象，就是Java类对应的java.lang.Class的oop对象
     * > 答案在:[深入剖析Java虚拟机.epub#2.1.3　InstanceKlass类的子类中]
     */
    oop       _java_mirror;
```

### Java类与一维、二维数组之间的关系
![wechat_2025-04-28_072137_463.png](../999.IMGS/wechat_2025-04-28_072137_463.png)


## 参考资料
+ [深入剖析Java虚拟机.epub](../../../006.BOOKs/深入剖析Java虚拟机.epub)

---

# 深化篇：Klass 继承体系全树与基类走读（8u312 vs 21）

## 继承体系全树（两版文件与行号实证）

上面原文的继承树在两棵源码树里的对应 C++ 声明如下（格式：`8u行号 / 21行号`，路径均相对各自 oops 目录）。

**图 1：Klass 继承体系全树（8u312 与 21）**

```
MetaspaceObj  (memory/allocation.hpp)              ← 所有"住在 Metaspace"的 C++ 对象根基
└── Metadata  (oops/metadata.hpp :40 / :33)        ← 元数据身份, 比 MetaspaceObj 多 id/打印等
    └── Klass (oops/klass.hpp :97 / :66)           ← 抽象基类: 布局/镜像/类层次/内嵌vtable
        │
        ├── InstanceKlass (instanceKlass.hpp :153 / :132)     "一个具体 Java 类"的元数据
        │   ├── InstanceRefKlass         (instanceRefKlass.hpp :55 / :50)      java.lang.ref.Reference 子类
        │   │      覆写 oop 遍历: GC 按引用类型(Soft/Weak/Phantom)特殊处理 discover/_referent
        │   ├── InstanceMirrorKlass      (instanceMirrorKlass.hpp :43 / :43)  java.lang.Class 实例的 Klass
        │   │      新增 _offset_of_static_fields(两版均 :51): 静态字段区偏移, GC 要遍历 mirror 里的静态 oop
        │   ├── InstanceClassLoaderKlass (instanceClassLoaderKlass.hpp :37 / :47) java.lang.ClassLoader 子类
        │   │      不加字段, 只覆写 oop 遍历: GC 沿类加载器遍历其加载的所有类
        │   └── InstanceStackChunkKlass  (instanceStackChunkKlass.hpp -- / :102)   ★ 仅 21: Loom 虚拟线程栈 chunk
        │
        └── ArrayKlass (arrayKlass.hpp :36 / :35)  "数组类型"的抽象基类
            ├── ObjArrayKlass  (objArrayKlass.hpp :38 / :35)   元素为对象/数组: [LPoint; [[I
            └── TypeArrayKlass (typeArrayKlass.hpp :34 / :35)  元素为基本类型: [I [J [Z ...

8u 特例(不在 Klass 树内, 但常被一起画): markOopDesc : public oopDesc (markOop.hpp :109)
   -- 它混在 *oop 树*里, 却不描述任何对象实例: mark word 只是"一个字", 出于历史原因被塞进 oop
      继承树(源码注释原话: "not a real oop but just a word, placed in the oop hierarchy
      for historical reasons"), 全局原型 markOopDesc::prototype()(:363) 给所有对象头提供出厂值.
   -- 21 里这个"伪装者"被请出 oop 树: 改为独立值类 markWord(markWord.hpp :71), 原型 markWord::prototype()(:251).
```

三个 InstanceKlass 子类的存在理由都是同一个：**GC 的 oop 遍历策略**（Reference 的发现与清理、mirror 里静态字段的遍历、ClassLoader 图的遍历、21 里 stackChunk 的遍历）。它们在数据布局上与 InstanceKlass 完全一致（除 MirrorKlass 的静态区偏移静态量），只覆写 `oop_oop_iterate` 系列虚函数——这本身就是 "Klass 承载 C++ 虚分发" 的活例子。

### 职责速查：哪些东西住 Klass，哪些住 oop

| 信息 | 住哪里 | 承载字段/形态 |
|---|---|---|
| 方法表/字节码 | Klass | `_methods`/`_default_methods`（InstanceKlass） |
| 字段布局元信息 | Klass | 8u `_fields`(instanceKlass.hpp:372) / 21 `_fieldinfo_stream`(:273) + `_layout_helper` |
| 常量池 | Klass | `_constants`（8u :210 / 21 :173） |
| 静态**非 oop** 字段值 | mirror（堆） | mirror 实例的尾部区域（InstanceMirrorKlass 定位） |
| 静态 **oop** 字段值 | mirror（堆） | 同上，GC 由 MirrorKlass 遍历 |
| 实例字段值 | oop（堆） | 对象头之后按布局顺序连续排布，偏移访问 |
| 类型指针 | oop | 对象头 `_metadata`（12B/16B 处） |
| mark word | oop | 对象头第 1 个字（8u markOop / 21 markWord） |
| 数组长度 | oop（数组） | 对象头内的 length 字段（arrayOop.hpp:91 读取） |

## Klass 基类成员走读

klass.hpp 头部的 "Klass layout:" 注释（8u `klass.hpp:60-96`）给出了字段排列顺序：`[C++ vtbl ptr][layout_helper][super_check_offset][name][secondary_super_cache][secondary_supers][primary_supers 0..7][java_mirror][super][subklass][next_sibling][...modifier_flags/access_flags]`。逐个看：

### _layout_helper：一个 int 编码"这个类的对象怎么分配"（8u :148 / 21 :118）

白话：分配器拿到一个 Klass，只看这**一个 jint** 就知道对象该给多大内存、是不是数组、元素多宽——不用再查别的字段。三种编码：

| 值域 | 含义 | 细节 |
|---|---|---|
| > 0（InstanceKlass） | 实例大小（字节，已 align_object_size 对齐） | 最低位=1 表示不能用 TLAB fastpath 直接分配 |
| < 0（ArrayKlass） | 4 字节打包的数组描述 `MSB:[tag,hsz,ebt,log2(esz)]:LSB` | tag：0x80=元素是 oop / 0xC0=非 oop；hsz=数组头字节数；ebt=元素 BasicType；esz=log2(元素字节数)，可直接给移位指令用 |
| = 0 | 既非实例也非数组（如顶层抽象用法） | 数组 tag 在实例类上呈现为 0x00（实例字节长度 < 24MB） |

21 侧的解包函数：`layout_helper_size_in_bytes`（klass.hpp:419）、`layout_helper_is_array`（:430）、`layout_helper_to_size_helper`（:485）。8u 同名函数也在 klass.hpp 中（`instance_size`/`layout_helper_is_array` 等）。注释里特别说明它排在 C++ vtbl 之后**第一个字段**位置——因为分配路径查得最频繁。

### _access_flags 与 _modifier_flags（8u :204-205 / 21 :126,166）

+ `_access_flags`（8u :205 / 21 :166）：类访问标志（ACC_INTERFACE/ACC_ABSTRACT/ACC_FINAL...），**class 与 interface 的区分就存在这里**。
+ `_modifier_flags`（8u :204 / 21 :126）：给 `Class.getModifiers()` 用的加工后修饰符。两版都保留在 Klass 基类。

### _primary_supers[8] / _secondary_supers / _secondary_super_cache：快速类型检查

`_primary_super_limit = 8`（8u :102 / 21 :90）：每个 Klass 把**深度 0..7 的祖先链**内联缓存在 `_primary_supers[8]`（8u :176 / 21 :145）里。做 `instanceof`/`checkcast` 时：若目标类的 `super_check_offset` 落在 primary 区（说明目标在 8 层以内），一次内存加载 + 一次比较即完成子类型判定；更深/接口形态的祖先放进 `_secondary_supers` 数组（8u :170 / 21 :143），用线性/缓存查找，最近命中存 `_secondary_super_cache`（8u :168 / 21 :141）。这就是"8 大内置 secondary supers"的真实含义：**前 8 层祖先内联，其余进二级表**（多数类层次深度 ≤ 8，接口才走二级）。

**图 2：Klass 内存布局——虚函数表内嵌在 Klass 尾部**

```
8u: 一个 InstanceKlass 在 Metaspace 中是一整块连续内存 (instanceKlass.hpp:55-80 注释):
+-------------------------------------------------+  <- this (InstanceKlass*)
| [C++ vtbl ptr]                                  |  Klass 自身虚函数(分配/遍历/...)的 C++ vtable
| Klass 基类字段                                    |  _layout_helper/_name/_java_mirror/
|                                                 |  _subklass/_next_sibling/_access_flags...
| InstanceKlass 字段                                |  _constants/_methods/_fields/...
|                                                 |  _vtable_len(:296)/_itable_len(:303)/_init_state(:326)
+-------------------------------------------------+  <- start_of_vtable() (:1023) = this + header
| [EMBEDDED Java vtable]   长度 vtable_len 字       |  klassVtable(this, start_of_vtable(), len)
+-------------------------------------------------+  <- start_of_itable() (:1024)
| [EMBEDDED Java itable]   长度 itable_len 字       |  接口方法分派表
+-------------------------------------------------+  <- start_of_nonstatic_oop_maps() (:1032)
| [EMBEDDED nonstatic oop-map blocks]              |  (offset,length) 对: 实例内 oop 字段位置
+-------------------------------------------------+
| [EMBEDDED implementor(接口) / host klass(匿名)]  |  可选尾部
+-------------------------------------------------+

要点: ① Java vtable 不是指针, 是"长在 Klass 身上"的内嵌数组 → 省 - 次间接跳转
      ② klassVtable 只是个"视图"对象: 构造时传 (klass, 起始地址, 长度)
         8u instanceKlass.cpp:482 / 21 klass.inline.hpp:58
      ③ 21 把 _vtable_len 上收到 Klass 基类(klass.hpp:162), start_of_vtable 统一为
         Klass::start_of_vtable() = this + InstanceKlass::header_size()*wordSize
         (klass.inline.hpp:67-73), ArrayKlass 分配时补齐到该尺寸(arrayKlass.cpp static_size)
```

内嵌（EMBEDDED）而非指针引用的原因：vtable/itable/oop-map 的长度**因类而异**，作为变长尾随数组直接长在 Klass 分配块尾部，一次分配、缓存友好；`klassVtable`（klassVtable.hpp:60/54）只是包着 `(klass, base, length)` 的临时视图，负责按索引读写 vtableEntry。

### _super / _subklass / _next_sibling：类层次链表（8u :191,193,195 / 21 :149,151,153）

Java 单继承，HotSpot 用"父指针 + 子类单链表"把整个类层次织成森林：每个 Klass 有 `_super`（父），父类的 `_subklass` 指向**第一个子类**，兄弟之间用 `_next_sibling` 串链。遍历某类的全部子类 = `for (k = super->_subklass; k != NULL; k = k->_next_sibling())`。类加载时把新 Klass 挂链（挂链动作 = `Klass::append_to_sibling_list()`，8u klass.cpp:395 / 21 klass.cpp:424；入口 8u 是自由函数 `SystemDictionary::add_to_hierarchy`，systemDictionary.cpp:1733；21 改为成员 `k->add_to_hierarchy(THREAD)`，systemDictionary.cpp:835/1419 调用），类卸载时摘链——这条链也是"活着的类"清单（配合 ClassLoaderData）。

**图 3：类层次链表——父子与兄弟如何把类织成森林**

```
          (Object 的 InstanceKlass)                     ClassLoaderData 持有的类字典
        _super=NULL  _subklass ──┐
                         +-------v--------+     +--------------------------------------+
                         | Number IK      |     |  loader1 的字典: {Foo, Bar, ...}      |
                         | _super ──> Obj |     +--------------------------------------+
                         | _subklass ──┐  |
                         | _next_sib ──┼──┼──> (String IK, ...)   <- Object 的其他子类
                         +-------------^--v---+
                        +--------------+  +--------------+
                        | Integer IK   |  | Long IK      |   <- 兄弟链: _next_sibling
                        | _super->Num  |  | _super->Num  |
                        | _next_sib ───┼─>| _next_sib... |
                        +--------------+  +--------------+

   新类加载: parse 完 -> append_to_sibling_list() 把自己插到 _super->_subklass 链头
   类卸载:   从链上摘除; 整条链也是遍历"该类 loader 下所有活类"的物理基础
```

补充一个跨类的引用类型标记：`u1 _reference_type`（8u instanceKlass.hpp:331 / 21 :228）——普通类为 0（REF_NONE），`java.lang.ref.Reference` 子类记录 Soft/Weak/Phantom/Final 档位，GC 据此决定发现与清理策略。这就是原文表格里 "通过_reference_type可以将普通类与引用类型区分开" 的字段实体。

## JDK8 走读（8u312）

+ `class Klass : public Metadata`（klass.hpp:97）；"A Klass provides: 1: language level class object; 2: provide vm dispatch behavior... Both functions are combined into one C++ class."（klass.hpp:47-50）—— Klass 的两大职责一句话定调。
+ 分配视角：`_layout_helper`（:148）三态编码如上表；`Klass::decode_klass_not_null/encode_klass_not_null`（klass.inline.hpp:46/63）要求 Klass 8 字节对齐（`check_klass_alignment` :42-44）。
+ vtable：`_vtable_len` 分散在两个子类里——InstanceKlass（instanceKlass.hpp:296）与 ArrayKlass（arrayKlass.hpp:42，数组只需 `Universe::base_vtable_size()` 长度），`start_of_vtable` 也各自实现（instanceKlass.hpp:1023 / arrayKlass.hpp:125）。
+ mirror：`oop _java_mirror`（:183）裸指针直存堆上 java.lang.Class 实例。
+ mark 原型：`markOopDesc::prototype()`（markOop.hpp:363）——含偏向锁位（UseBiasedLocking 默认 true，globals.hpp:1284）。

## JDK21 走读（21-GA）

+ `class Klass : public Metadata`（klass.hpp:66），头部职责注释与 8u 逐字相同（:40-43）。
+ vtable **统一上收**：`int _vtable_len` 进入 Klass 基类（klass.hpp:162），`Klass::start_of_vtable()` 统一实现为 `this + InstanceKlass::header_size()*wordSize`（klass.inline.hpp:67-73）。代价是 ArrayKlass 分配时被**补齐**到 InstanceKlass 头尺寸再接 vtable（arrayKlass.cpp `static_size` 里 `header_size = InstanceKlass::header_size()`，断言 "bad header size"）——用少量对齐浪费换全体系一个偏移公式。
+ mirror：`OopHandle _java_mirror`（klass.hpp:147），通过 `klass.inline.hpp:56` 的 `resolve()` 取值——mirror 的持有句柄化，配合 OopStorage 让"哪些 VM 结构引用了堆对象"可枚举、可批量处理。
+ 新增子类 `InstanceStackChunkKlass : public InstanceKlass`（instanceStackChunkKlass.hpp:102），描述 `stackChunkOopDesc : public instanceOopDesc`（stackChunkOop.hpp:46）——Loom 虚拟线程的栈快照本体是堆对象，其 Klass 只覆写遍历/大小逻辑。
+ mark 原型：`markWord::prototype()`（markWord.hpp:251），无偏向位段（偏向锁整体删除）。
+ `_modifier_flags` 仍在（klass.hpp:126），`_access_flags` 在 :166，`_primary_super_limit=8` 不变（:90）。

## 8u312 vs 21 对比表

| 维度 | 8u312 | 21 GA |
|---|---|---|
| Klass 声明 | klass.hpp:97 | klass.hpp:66 |
| 职责注释 "Both functions are combined..." | klass.hpp:47-50 | klass.hpp:40-43（逐字相同） |
| `_layout_helper` | klass.hpp:148（三态编码） | klass.hpp:118（同三态；解包函数 :419/:430/:485） |
| `_vtable_len` 位置 | InstanceKlass:296 与 ArrayKlass:42 **各自持有** | **上收 Klass 基类**:162，全树统一 |
| `start_of_vtable` | InstanceKlass:1023 / ArrayKlass:125 两套 | Klass::start_of_vtable 一套（klass.inline.hpp:67-73） |
| ArrayKlass 分配 | 自身尺寸 + 自己的 vtable | 补齐到 InstanceKlass::header_size()（arrayKlass.cpp static_size） |
| klassVtable 视图 ctor | klassVtable.hpp:60（KlassHandle） | klassVtable.hpp:54（裸 Klass*） |
| mirror 字段 | `oop _java_mirror`（klass.hpp:183） | `OopHandle _java_mirror`（klass.hpp:147），resolve() 取值 |
| mark 原型 | markOopDesc::prototype()（markOop.hpp:363，含偏向位） | markWord::prototype()（markWord.hpp:251，无偏向） |
| InstanceKlass 子类 | Ref/Mirror/ClassLoader（:55/:43/:37） | 同左（:50/:43/:47）+ **InstanceStackChunkKlass:102** |
| 快速类型检查 | primary_supers[8]+secondary（:102,168,170,176） | 结构不变（:90,141,143,145） |
| oop 树里的"伪装者" | markOopDesc 混入 oop 树（markOop.hpp:109） | 已移除：markWord 独立值类（markWord.hpp:71） |

## 相关文档

+ 总览与三角关系：[../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md)
+ InstanceKlass 字段级详解：[000.InstanceKlass类.md](000.InstanceKlass类.md)
+ oop 侧（对象树与对象头）：[../001.Oop/README.md](../001.Oop/README.md)
+ 实例字段布局如何被 _layout_helper 消费：[008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md](../../008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md)
- 指针压缩与 Klass 8 字节对齐：[008.JVM内存/000.JVM自动内存管理/000.指针压缩.md](../../008.JVM内存/000.JVM自动内存管理/000.指针压缩.md)
+ 实例 oop-map 的消费方（GC）：[009.GC/011.OopMap/000.OopMapBlock.md](../../009.GC/011.OopMap/000.OopMapBlock.md)
- Klass 生命周期：[010.类加载/002.从源代码角度了解类加载.md](../../010.类加载/002.从源代码角度了解类加载.md)
- vtable/itable 与方法调用：[022.JVM执行引擎/004.方法调用与适配器.md](../../022.JVM执行引擎/004.方法调用与适配器.md)
+ 源码：`../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/`（klass.hpp / klass.inline.hpp / klassVtable.hpp / instanceKlass.hpp / arrayKlass.hpp / markOop.hpp）、`../../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share/oops/`（klass.hpp / klass.inline.hpp / instanceStackChunkKlass.hpp / stackChunkOop.hpp / markWord.hpp）
