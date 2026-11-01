# 004.类和对象 —— 目录导览

HotSpot 的对象世界：一个 Java 对象在 JVM 眼里是"oop 实例 + Klass 元数据"的二分结构；本目录沿"模型 → 元数据 → 实例 → 创建 → 引用"的主线展开，全部结论以 8u312 与 21 两棵源码树的 grep 实证行号为底。

> 源码树约定：8u312 = `../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（hotspot 前缀 `hotspot/src/...`）；21 = `../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（前缀 `src/hotspot/...`）。

## 文件清单

| 文件 | 一句话 |
|---|---|
| [000.Oop-Klass二分模型.md](000.Oop-Klass二分模型.md) | 总纲：为什么要把"对象实例"与"类元数据"拆成 oop/Klass 两半 |
| [000.Klass/](000.Klass/README.md)（[000.InstanceKlass类.md](000.Klass/000.InstanceKlass类.md)） | Klass 侧：InstanceKlass 的字段布局与状态机（类的"户口本"） |
| [001.Oop/](001.Oop/README.md) | oop 侧：oopDesc 家族（instanceOop/objArrayOop/...）与对象头 |
| [002.对象创建.md](002.对象创建.md) | `new Foo()` 全链：TLAB bump-the-pointer → 慢路径 → 零初始化 → 对象头 |
| [003.类加载模式.md](003.类加载模式.md) | 类从哪来：两版加载器层次（rt.jar/ext vs java.base/Platform）与双亲委派 |
| [05A.操作句柄-Handle.md](05A.操作句柄-Handle.md) | VM 的 C++ 代码如何安全持有 oop：HandleArea 槽位 + HandleMark 水位成批回收 |

## 建议阅读顺序

```
000.Oop-Klass二分模型   先立骨架：什么是 oop、什么是 Klass
        |
        v
000.Klass/             往上看元数据：类信息的家与状态
        |
        v
001.Oop/               往下看实例：对象头与各 oop 子类
        |
        v
002.对象创建           动态视角：一个对象如何诞生（快/慢路径 + 8 vs 21）
        |
        v
05A.操作句柄-Handle     C++ 视角：诞生的对象如何被 VM 代码安全引用
        |
        v
003.类加载模式          延伸：对象诞生的前提——类已就位（层次与委派）
```

## 外部关联

- 对象创建的产物长什么样：[对象内存布局](../008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md)、堆的户型图：[堆-Heap结构](../008.JVM内存/000.JVM自动内存管理/005.堆-Heap结构.md)
- 分配细节专题：[对象分配之TLAB](../009.GC/019.对象分配之TLAB.md)、[对象创建源码分析](../009.GC/003.对象创建源码分析.md)
- 类怎么被找到并定义：[从源代码角度了解类加载](../010.类加载/002.从源代码角度了解类加载.md)、[打破双亲委派模型](../010.类加载/005.打破双亲委派模型.md)
- 另一套句柄（JNI）：[本地方法执行](../022.JVM执行引擎/005.本地方法执行.md)；GC 根与 HandleArea 的现场：[课程笔记-SafePoint-Markus-Grönlund](../016.SafePoint/002.课程笔记-SafePoint-Markus-Grönlund.md)

## 图片资产

- `pics/`：本目录文档用图（对象创建流程 `instance-create-01.png`、双亲委派 `Shuang_Qin_Wei_Pai_New-001.png`、二分模型/对象头/oop-klass 访问机制等）。
- `999.IMGS/`：外部引入的截图与扫描件（含 `Handle-Area_001.png`：Handle 与 HandleArea 关系图，被 05A 引用）。
