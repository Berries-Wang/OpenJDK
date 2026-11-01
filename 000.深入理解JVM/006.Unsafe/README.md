# 006.Unsafe 导览

> 主题：`sun.misc.Unsafe` / `jdk.internal.misc.Unsafe` 的源码级解析——JDK 自用的"后门"API：
> 免锁原子操作（CAS）、堆外内存、字段裸偏移访问、线程挂起（park/unpark）。
> 对照版本：OpenJDK 8u312 与 OpenJDK 21，Linux 平台，x86_64 与 aarch64 双架构并行。

## 文档清单

| 文档 | 内容 |
|---|---|
| [000.UnSafe源码.md](000.UnSafe%E6%BA%90%E7%A0%81.md) | 主文档：Unsafe 存在理由 → API 地图 → 内存访问族 → CAS 与内存屏障（两架构汇编）→ park/unpark（Parker）→ 对象与字段族 → 8u vs 21 对比 → 观察手段 |

## 阅读路线

1. **先看 §1-§2**：谁在用 Unsafe（juc/atomic/NIO 使用者清单）、方法分组地图；
2. **重点啃 §4**：CAS 全链（Java→JNI→Atomic→`lock cmpxchg` / `ldaxr·stlxr·casal`）、引用字段 CAS 的写屏障真相、三档 fence 落到 `dmb ishld/ishst/ish`；
3. **按需选 §3/§5/§6**：堆外内存走读、Parker 挂起唤醒、字段偏移与 defineAnonymousClass→defineHiddenClass；
4. **收尾 §7**：JEP 260 模块迁移、方法改名、FFM 替代路线的一张总表。

## 相关主题

- 堆外内存（allocateMemory 的上层）→ `../008.JVM内存/000.JVM自动内存管理/008.堆外内存.md`
- Parker/park/unpark 与锁阻塞 → `../007.锁/000.synchronized/003.线程挂起与唤醒.md`
- 类加载与 hidden class → `../010.类加载/002.从源代码角度了解类加载.md`

## 源码树

- 8u312：`005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（`hotspot/src/share/vm/prims/unsafe.cpp` + `jdk/src/share/classes/sun/misc/Unsafe.java`）
- 21：`005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（`src/hotspot/share/prims/unsafe.cpp`；Java 侧两份——`src/jdk.unsupported/share/classes/sun/misc/Unsafe.java` 兼容外壳与 `src/java.base/share/classes/jdk/internal/misc/Unsafe.java` 内部实现）
