# Oop

> - 源码树：8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src`（下文简写 `hotspot/src/...`）；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share`（下文简写 `src/hotspot/share/...`）。均为仓库根相对路径，行号 `grep -n` 实证
> - 配套：[../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md)（二分模型与访问定位）、[../000.Klass/README.md](../000.Klass/README.md)（Klass 侧）、[../000.Klass/000.InstanceKlass类.md](../000.Klass/000.InstanceKlass类.md)（实例布局的"样板"来源）
> - 本文下半部分为源码级深化：§oop 体系全树 → §操作宏体系 DEF_OOP → §窄 oop 一句 → §GC 期间的 marked/forwarding 形态 → §JDK8 走读 → §JDK21 走读 → §8u vs 21 对比表

Java对象用oop来表示，在Java创建对象的时候创建。也就是说，在Java应用程序运行过程中每创建一个Java对象，在HotSpot VM内部都会创建一个oop实例来表示Java对象。

## 对象属性存储与访问<sub>通过偏移获取</sub>
**Java对象的header信息可以存储在oopdesc类定义的_mark _metadata属性中，而Java对象的fields没有在oopDesc中定义相应的属性来存储，因此，只能申请一块连续的内存空间，然后按照一定的布局规则进行存储。对象字段存放在紧跟着oopdesc实例本身占用的内存空间之后，在获取时只能通过偏移来获取**
```C++
// 005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/oop.inline.hpp
/**
 * 获取字段地址
 * 
 * @param offset 偏移量，通过相对于当前this的内存首地址的偏移量来存取字段的值.
 */
inline void*     oopDesc::field_base(int offset)        const { return (void*)&((char*)this)[offset]; }
```

## 对象头各部分说明
|部分|含义|备注|
|-|-|-|
|identity_hashcode|“占用31个二进制位，用来存储对象的HashCode，采用延时加载技术。调用System.identityHashCode()方法计算HashCode并将结果写入该对象头中。如果当前对象的锁状态为偏向锁，而偏向锁没有存储HashCode的地方，因此调用identityHashCode()方法会造成锁升级，而轻量级锁和重量级锁所指向的lock record或monitor都有存储HashCode的空间。HashCode只针对identity hash code。`用户自定义的hashCode()方法所返回的值不存储在Mark Word中`。`identity hash code 是未被覆写的java.lang.Object.hashCode()`或者`java.lang.System.identityHashCode()方法返回的值`。”|调用 覆盖了 java.lang.Object#hashCode方法后,头部不会存储该值|
|thread|持有偏向锁的线程ID||
|epoch|“偏向锁的时间戳”||
|ptr_to_lock_record|轻量级锁状态下，指向栈中锁记录的指针。”||
|ptr_to_heavyweight_monitor|“重量级锁状态下，指向对象监视器Monitor的指针”||
|age|“占用4个二进制位，存储的是Java对象的年龄。在GC中，如果对象在Survivor区复制一次，则年龄增加1。当对象的年龄达到设定的阈值时，将会晋升到老年代。默认情况下，并行GC的年龄阈值为15，并发GC的年龄阈值为6。由于age只有4位，所以最大值为15，这就是-XX:MaxTenuringThreshold选项最大值为15的原因”||

### Java对象的内存布局
#### instanceOopDesc (除对象数组以外的其他对象)
<img src="../999.IMGS/20250428103034.jpg" alt= "非数组对象对象头格式" style="width:50%;height:50%"/>

+ 对象头
   - 参考: [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/markOop.hpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/markOop.hpp)
   - 参考: [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/oop.hpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/oop.hpp)
+ 对象字段数据
  ```txt
     存储了哪些内容:
       1. Java源代码中定义的各种类型的字段内容
          - 自身定义的
          - 从父类继承的

       这涉及到字段对齐问题,引出相关配置: -XX:+CompactFields
  ```
+ 对齐填充
  ```txt
     为了将地址缩小提供条件。

     这得先研究C/C++内存对齐,JVM中是以8字节对齐，那么所有地址都可以被8整除(右移三位)，
     那么就可以将地址右移三位存储，更节约存储空间
  ```

##### 非数组对象创建源码
```C++
   instanceOop InstanceKlass::allocate_instance(TRAPS);
```

---

#### arrayOopDesc（数组对象）
<img src="../999.IMGS/20250428105729.jpg" alt= "数组对象对象头格式" style="width:50%;height:50%"/>

与Java对象内存布局唯一不同的是，数组对象的对象头中还会存储数组的长度length，它占用的内存空间为4字节。在64位系统下，存放_metadata的空间是8字节，_mark是8字节，length是4字节，对象头为20字节，由于要按8字节对齐，所以会填充4字节，最终占用24字节。64位开启指针压缩的情况下，存放_metadata的空间是4字节，_mark是8字节，length是4字节，对象头为16字节。

##### arrayOopDesc的子类
+ typeArrayOopDesc <sub>组件类型为基本类型</sub>
+ objArrayOopDesc <sub>组件类型为对象类型</sub>

## Oop继承体系
![20250428110820.jpg](../999.IMGS/20250428110820.jpg)


## 参考资料
+ [深入剖析Java虚拟机.epub](../../../006.BOOKs/深入剖析Java虚拟机.epub)

---

# 深化篇：oop 体系全解（8u312 vs 21）

## oop 体系全树与每类布局

**图 1：oop 继承体系全树（左 8u312 / 右 21，行号均为类声明实证行）**

```
        8u312 (oops/oopsHierarchy.hpp)               21 GA (oops/oopsHierarchy.hpp)
        oop = oopDesc* (:45)                          oop = oopDesc* (:47)
        |
     oopDesc (oop.hpp:70)                          oopDesc (oop.hpp:52)
     /   |      \                                  /        \
    /    |       \                                /          \
 ★markOopDesc  instanceOopDesc   arrayOopDesc  instanceOopDesc   arrayOopDesc
  : public      (instanceOop.    (arrayOop.    (instanceOop.    (arrayOop.
  oopDesc        hpp:35)          hpp:45)       hpp:36)          hpp:42)
  (markOop.       |                  |            |     \            /      \
   hpp:109)       |                  |            |   stackChunkOopDesc  objArrayOopDesc
  "伪装者":       |            objArrayOopDesc   |     ★21新增        (objArrayOop.
  不是真对象,     |            (objArrayOop.     |   (stackChunk.     hpp:37)
  是 mark word   |             hpp:33)           |     oop.hpp:46)        |
  的位模式       |                  |            |      "虚拟线程        typeArrayOopDesc
                 |            typeArrayOopDesc   |       栈快照"       (typeArrayOop.
                 |            (typeArrayOop.     |                        hpp:48)
                 |             hpp:36)           |
              普通实例         数组两兄弟      普通实例(含 mirror oop,
                                                其 Klass 为 InstanceMirrorKlass)
 ★ 21 的 markWord(markWord.hpp:71) 是独立值类, 彻底离开 oop 树
```

每类对象的内存形态（与上图一一对应）：

```
instanceOop   [mark 8B][klass 4/8B][实例字段(按 Klass 样板排布)...]         头 12/16B
objArrayOop   [mark][klass][length 4B][pad][引用0][引用1]...               头 16/24B
typeArrayOop  [mark][klass][length 4B][pad][byte/short/int/long 数据...]   头 16/24B
mirror oop    [mark][klass][隐藏 _klass][静态字段区...]   <- Klass._java_mirror 指的就是它
stackChunkOop(21) [instanceOop 头][冻结的栈帧数据...]      <- Loom 虚拟线程的 Continuation 载体
```

数组 length 的存放有个容易踩坑的细节（两版一致）：**`_length` 不是 C++ 声明的字段**——8u `arrayOop.hpp:67-70` 注释明说 "The _length field is not declared in C++. It is allocated after the..."，读取就是裸内存取值（:91 `*(int*)(((intptr_t)this) + length_offset_in_bytes())`）。这样数组头大小才能在"压缩/不压缩"两种模式下都保持紧凑排布，旧图 [arrayOop_instanceOop-001.png](../pics/arrayOop_instanceOop-001.png) 画的正是这层意思。

### 对象头大小速查（x86_64 / aarch64 同值）

| 对象种类 | 压缩类指针开（默认） | 不开 | 锚点 |
|---|---|---|---|
| instanceOop | mark 8 + klass 4 = **12B** | mark 8 + klass 8 = 16B | oop.hpp:70-82 / :52-62 |
| arrayOop（obj/type） | 12 + length 4 = **16B** | 16 + length 4 = 20 → 对齐 **24B** | arrayOop.hpp:54 `header_size_in_bytes()` |
| mirror oop | 同 instanceOop，**尾部还挂静态字段区** | 同左 | instanceMirrorKlass.hpp:51/:77（8u） |
| 对象大小 | 对齐到 8B；由 Klass._layout_helper 一次算好 | 同左 | klass.hpp:148 / :118 |

注意：开压缩时实例头 12B 不是 8 的倍数，**首字段偏移可能未对齐**——这就是 8u `instanceOopDesc::base_offset_in_bytes()`（instanceOop.hpp）注释里 "If compressed, the offset of the fields of the instance may not be aligned" 的由来，字段排布策略要专门兜住这种情况。

### oop 的诞生与死亡

+ 诞生：`new` → `InstanceKlass::allocate_instance`（8u instanceKlass.cpp:1165 / 21 :1436），大小来自 `_layout_helper`；数组走各自 ArrayKlass 的分配函数，同样先算 `header + length*元素大小` 再对齐。
+ 死亡：由 GC 决定——从 GC Roots 出发经引用字段（引用字段的位置由 Klass 的内嵌 oop-map 提供，见 [009.GC/011.OopMap/000.OopMapBlock.md](../../009.GC/011.OopMap/000.OopMapBlock.md)）遍历标记；不可达即回收。**oop 自身没有任何"析构"概念**：它就是一块堆内存 + 一个类型指针。
+ VM 内部临时持有 oop 的安全方式是 Handle（GC 安全点期间对象可能移动）：见 [../05A.操作句柄-Handle.md](../05A.操作句柄-Handle.md)。

QA：数组为什么要单独一个 `arrayOopDesc`？因为数组头比实例头多 4 字节 length、且大小随长度变化（`object_size = header + align(length * esz)`），GC 遍历元素、JIT 边界检查都依赖"length 在头里的固定偏移"这一契约——`instanceOopDesc` 与 `arrayOopDesc` 的分野就是把"定长"与"变长"两种内存契约在类型层面分开。

## 操作宏体系：DEF_OOP 为什么用宏而不用继承

`instanceOop/objArrayOop/typeArrayOop` 这些"子类型"并不来自 C++ 继承，而是宏批量生成的**指针包装类型**（8u oopsHierarchy.hpp:145-169 `DEF_OOP` 宏定义，:171-174 展开 instance/array/objArray/typeArray 四个；21 同宏 :129，:156-160 多展开一个 stackChunk）。宏展开后的 `instanceOop` 形如：

```c++
class instanceOop : public oop {                 // 继承的是"单指针包装类 oop", 不是 oopDesc
  instanceOop() : oop() {}
  instanceOop(const oop& o) : oop(o) {}
  operator instanceOopDesc* () const;            // 隐式转回 Desc*
  instanceOopDesc* operator->() const;           // p->foo() 直接调 Desc 的内联方法
  instanceOop& operator=(const instanceOop& o);  // volatile 版本也生成
};
```

为什么这么拧巴？为了**零开销 + 可检查**：
1. 发布版里 `oop` 就是 `typedef oopDesc* oop`（:45/:47），一切 `xxOop` 都是同一根指针，没有任何虚表/构造开销——对象头必须 12/16B 起步，绝不能被 C++ 包一层。
2. 打开 `CHECK_UNHANDLED_OOPS`（调试构建，8u oopsHierarchy.hpp:51-67 注释）后，`oop` 变成只含一个 `oopDesc* _o` 的包装类，非法的空指针/误用数值转换会在编译期被拦下——宏生成的转型运算符同时保证两种模式源码兼容。
3. 因此 oop 体系里**没有任何虚函数**：多态全部转发给 Metaspace 里的 Klass（二分模型的另一半），这正是 [../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md) 里 "klass.hpp 注释" 说的那件事。

访问器的组织两版不同：8u 把 `klass()`、`field_base()` 等内联在 `oop.inline.hpp`（:77 klass()、:195 field_base()），读写引用走 `oopDesc::_bs` 静态屏障指针（oop.hpp:86）；21 同样有 `oop.inline.hpp`（:89-116 一组 klass 访问器），但屏障从"静态指针"升级为 **`oops/access.hpp` 的 `Access<DecoratorSet>` 模板体系**（access.hpp:93-110），所有 oop 读写按装饰器（IN_HEAP/ON_STRONG_OOP_REF/AS_NO_KEEPALIVE...）在编译期选路——`oopDesc` 里的 `_bs` 静态成员在 21 已删除。

## 窄 oop（narrowOop）：一句话

堆超过 4GB 时引用改存 4B 偏移（`narrowOop = uint32_t`），读时 `base + (v << shift)` 解码回 64 位指针——编码/解码 API：21 `CompressedOops::encode/decode`（compressedOops.hpp:124-133）；类指针侧 8u 是 `Klass::encode/decode_klass`（klass.inline.hpp:46/63，要求 Klass 8 字节对齐），21 是 `CompressedKlassPointers::decode_not_null`（compressedOops.hpp:187）。详见 [008.JVM内存/000.JVM自动内存管理/000.指针压缩.md](../../008.JVM内存/000.JVM自动内存管理/000.指针压缩.md)。

## GC 期间的 oop 特殊形态：marked 位与 forwarding 指针

先给一个反直觉的实证结论：**"`markedOop` 这个类型"在 8u312 和 21 的源码树里都不存在**（全树 grep 无命中；21 亦然）。"打了标记的 oop"不是新类型，而是 **mark word 的一种位态**：

+ 8u：`marked_value = 3`（markOop.hpp:159），`set_marked()`（:343）把低两位置成 11；CMS/Serial 的标记阶段用它表示"已标记"。更妙的用法是 `encode_pointer_as_mark(void* p)`（:374）——把一个指针编码进 mark word 再打上 marked 位，对象头原地变成**转发指针**。
+ 21：同样的 `marked_value = 3`（markWord.hpp:125）与 `set_marked()`（:231），配合 `decode_pointer()`（:262 附近）取回。

**图 2：复制式 GC 中 mark word 复用为转发指针（forwarding）**

```
 复制开始前:   [mark|klass|字段...]        老对象 (from-space)
                   |
      forward_to(new_copy)  8u oop.inline.hpp:712 / 21 :272
      (并发场景 cas_forward_to  8u :723 / 21 :278)
                   v
 复制进行中:   [转发指针(新地址)+marked=11|klass|...]   <- mark word 被复用!
                   |
                   v
               [mark|klass|字段...]      新对象 (to-space)
 到达引用者时: forwardee()  8u oop.hpp:341/21 oop.hpp:269
               读出转发指针, 引用改指新家; 之后恢复新对象的正常 mark

 21 源码注释原话(oop.inline.hpp:289-290):
   "The forwardee is used when copying during scavenge and mark-sweep."
```

副作用：转发期间 mark word 里存不下 hash/分代年龄，所以这些信息在复制时由 GC 另行搬运/恢复（这正是 8u `has_displaced_mark()`，oop.hpp:388，与轻量级锁 displaced header 共用的思想）。GC 全流程见 [009.GC/README.md](../../009.GC/README.md)。

## JDK8 走读（8u312）

+ `oopDesc`（oop.hpp:70-86）：`volatile markOop _mark`（:76）+ `_metadata` 联合（:78-82）+ 静态 `BarrierSet* _bs`（:86，不计入对象大小）。`sizeof(oopDesc)=16`；开压缩类指针后对象头 12B。
+ `markOopDesc : public oopDesc`（markOop.hpp:109）——mark word 伪装成 oop（"not a real oop but just a word"，源码注释），原型 `markOopDesc::prototype()`（:363）出厂值含偏向位（UseBiasedLocking 默认 true，globals.hpp:1284）。
+ 五态枚举（markOop.hpp:156-160）：locked/unlocked/monitor/marked/biased——biased 态借第三位区分（对应原文对象头表格里的 thread/epoch 位段）。
- `klass()`（oop.inline.hpp:77-84）：按 UseCompressedClassPointers 选择解码路径；`field_base`（:195）是所有字段访问的地基。

## JDK21 走读（21-GA）

+ `oopDesc`（oop.hpp:52-62）：`volatile markWord _mark`（:58）+ `_metadata`（:59-62）；`_bs` 已删（屏障进 `Access<>` 模板，access.hpp:93-110）；加 `NONCOPYABLE`。
+ `markWord` 独立值类（markWord.hpp:71）：不含偏向位段；lock 语义 6 态注释（:53-58，locked×2/unlocked/monitor/marked/inflating），常量 `locked/unlocked/monitor/marked`（:122-125），行为由 `LockingMode`（globals.hpp:1977，默认走轻量级锁 + monitor）。
+ oop 树新增 `stackChunkOopDesc : public instanceOopDesc`（stackChunkOop.hpp:46；oopsHierarchy.hpp:157 `DEF_OOP(stackChunk)`）：虚拟线程挂起时把栈拷成堆对象，其 Klass 是 `InstanceStackChunkKlass`（instanceStackChunkKlass.hpp:102）。
+ `klass()`（oop.inline.hpp:89-95）走 `CompressedKlassPointers::decode_not_null`；另有 `klass_or_null/_acquire/_raw`（:97-116）一组并发友好的变体。
- forwarding API 同名保留：`forward_to/forward_to_atomic/forwardee`（oop.hpp:261-269，oop.inline.hpp:272-286）。

## 8u312 vs 21 对比表

| 维度 | 8u312 | 21 GA |
|---|---|---|
| oop 基类 | oopDesc（oop.hpp:70），`markOop _mark` | oopDesc（oop.hpp:52），`markWord _mark` |
| mark 类型 | markOopDesc 伪装进 oop 树（markOop.hpp:109） | 独立值类 markWord（markWord.hpp:71），脱离 oop 树 |
| 偏向锁 | 默认开（globals.hpp:1284），头里有 thread/epoch 位段 | 删除；LockingMode 控制（globals.hpp:1977） |
| 锁状态 | 5 态（markOop.hpp:156-160） | 6 态（markWord.hpp:53-58） |
| oop 树成员 | instance/array/objArray/typeArray | 同左 + stackChunk（oopsHierarchy.hpp:157） |
| DEF_OOP 宏 | oopsHierarchy.hpp:145，展开 4 类（:171-174） | 同宏 :129，展开 5 类（:156-160） |
| 屏障 | `oopDesc::_bs` 静态指针（oop.hpp:86）+ oop.inline.hpp | `Access<DecoratorSet>` 模板（access.hpp:93-110），_bs 删除 |
| 压缩类指针 API | `Klass::decode_klass_not_null`（klass.inline.hpp:63） | `CompressedKlassPointers::decode_not_null`（compressedOops.hpp:187） |
| 数组 length | 非声明字段，裸偏移读（arrayOop.hpp:67-70, :91） | 机制相同（arrayOop.hpp:42 起） |
| forwarding | forward_to/cas/forwardee（oop.hpp:330-341；inline :712/723） | 同名 API（oop.hpp:261-269；inline :272/278） |
| markedOop 类型 | **不存在**（全树 grep 实证） | **不存在**（同左） |
| sizeof(oopDesc) | 16B（压缩后头 12B） | 相同；x86_64 与 aarch64 一致 |

### GC 怎么"走进"一个 oop：OopClosure 协议

GC 不认识"字段名"，它按 Klass 给的图纸遍历。协议核心是双槽位的 `do_oop`：

```c++
// 任何 oop 遍历者(OopClosure)都要实现这两个重载(示例: 8u cardTableExtension.cpp:61-62)
virtual void do_oop(oop* p);        // 宽引用槽: 8B
virtual void do_oop(narrowOop* p);  // 窄引用槽: 4B(压缩)
```

流程：GC 拿到对象 → 对象头取 Klass → 按 Klass 的**实际子类**（Instance/Ref/Mirror/ClassLoader/StackChunk/ObjArray/TypeArray）分发到对应的 `oop_oop_iterate`（虚分发回到了 Klass 身上，这正是二分模型的意义）→ 遍历内嵌 oop-map（实例引用字段）或数组元素 → 对每个槽位调用 `do_oop`。7 个 Klass 子类各有定制遍历这件事，在 [../000.Klass/README.md](../000.Klass/README.md) 的继承树里已逐个标注。

### mark word 里的 GC 记号（呼应原文对象头表格的 age 行）

分代年龄 4 位（8u markOop.hpp 位格式注释 :33-58 / 21 markWord.hpp:104 `age_bits = 4`，:110-112 `age_shift/age_mask`），每次对象在 Survivor 间复制 +1，达到 `-XX:MaxTenuringThreshold`（≤15，正因 4 位上限）晋升老年代——原文表格里"并行 GC 阈值 15 / 并发 GC 阈值 6"就是对这个位段的消费差异。注意 identity hash 与 age 同住 mark word：对象一旦算过 identity hash，偏向锁（8u）/部分锁优化就不再适用，因为位段被占用——这也是原文 hashcode 行提到"锁升级"的根源。

### 与 Klass 侧文档的分工

本文管"对象这半边"（对象头/字段内存/oop 树与遍历协议）；"类型这半边"——`_layout_helper` 怎么算大小、内嵌 vtable/itable 怎么长在 Klass 尾部、mirror 怎么持有静态字段——见 [../000.Klass/README.md](../000.Klass/README.md) 与 [../000.Klass/000.InstanceKlass类.md](../000.Klass/000.InstanceKlass类.md)；两半怎么合拢成"一个 Java 对象"见 [../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md)。

## 相关文档

+ 总览：[../000.Oop-Klass二分模型.md](../000.Oop-Klass二分模型.md)；Klass 侧：[../000.Klass/README.md](../000.Klass/README.md)、[../000.Klass/000.InstanceKlass类.md](../000.Klass/000.InstanceKlass类.md)
+ 对象字段排布细节：[008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md](../../008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md)
+ 指针压缩：[008.JVM内存/000.JVM自动内存管理/000.指针压缩.md](../../008.JVM内存/000.JVM自动内存管理/000.指针压缩.md)
+ 转发指针/标记的使用场景：[009.GC/README.md](../../009.GC/README.md)、[009.GC/011.OopMap/000.OopMapBlock.md](../../009.GC/011.OopMap/000.OopMapBlock.md)
+ 源码：`../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/oops/`（oopsHierarchy.hpp / oop.hpp / oop.inline.hpp / markOop.hpp / arrayOop.hpp）、`../../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share/oops/`（oopsHierarchy.hpp / oop.hpp / oop.inline.hpp / markWord.hpp / stackChunkOop.hpp / access.hpp）
