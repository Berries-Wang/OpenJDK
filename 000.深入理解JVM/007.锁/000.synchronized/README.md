# synchronized 关键字学习

## 背景
&nbsp;&nbsp;了解 synchronized 实现细节，了解锁更多的知识。本目录以两棵源码树做对照实证：

> - 8u312：`005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src`（下文简写 `hotspot/src/...`）
> - 21：`005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot`（下文简写 `src/hotspot/...`）
> - 所有行号均以 grep -n 在上述两棵树现场核实。

---

## 图 1：两版锁路径对照（灵魂图）

```
                    OpenJDK 8u312 (UseBiasedLocking=true 默认)            OpenJDK 21 (偏向锁已删除)
                    ------------------------------------------            ------------------------
  对象刚创建         匿名偏向 [0|epoch|age|1|01]                          无锁 [header|01]
     |                    | CAS 写入线程指针(可无原子操作重入)                 |
     v                    v                                                | CAS(mark -> LockRecord 指针)
  单线程反复进入     已偏向线程X [X*|epoch|age|1|01]  <== 加锁/解锁零原子    轻量级锁 [ptr|00]  <== 每次仍有 CAS
     |                    | 别的线程来抢 -> revoke_and_rebias               | 竞争: 自适应自旋后 CAS 失败
     v                    v (撤销需 safepoint, VM_RevokeBias STW)            v
  出现竞争           轻量级锁 [ptr|00]  (BasicLock 栈上)                   重量级锁 [ptr|10] ObjectMonitor
     |                    | CAS 失败 + 自旋失败 -> inflate                   | deflate 回收: HandshakeForDeflation
     v                    v   (INFLATING=0 中间态)                          |   (synchronizer.cpp:1711)
  竞争加剧           重量级锁 [ptr|10] ObjectMonitor                        v
     |                    | + 批量重偏向(epoch)/批量撤销(阈值 20/40)         无锁 [header|01]
     v                    v
  class 级熔断       批量撤销后该 class 新对象直接无锁起步 -----------------> 21 无此整套机制
```

两版共同的骨架是"栈上锁优先、膨胀兜底"：轻量级锁靠栈帧里的 Lock Record（[001.偏向锁与LockRecord.md](001.偏向锁与LockRecord.md)），重量级锁靠 ObjectMonitor 三队列（[003.线程挂起与唤醒.md](003.线程挂起与唤醒.md)）。8u 多出的那一层"偏向"及其 class 级熔断机制（[002.批量重偏向和批量撤销.md](002.批量重偏向和批量撤销.md)）在 21 里整体消失。

## LockingMode：21 的接班开关（实证）

偏向锁删除后，21 用一个 `LockingMode` 参数决定加锁路径（`src/hotspot/share/runtime/globals.hpp:1973-1977`，默认 `LM_LEGACY`；枚举定义在 `src/hotspot/share/utilities/globalDefinitions.hpp:1055-1062`）：

| 值 | 枚举 | 含义 |
|---|---|---|
| 0 | `LM_MONITOR` | 只用重量级 ObjectMonitor（等价 8u 的 `UseHeavyMonitors`，8u globals.hpp:2711） |
| 1 | `LM_LEGACY` | 旧式栈上锁（Lock Record + displaced header）+ 重量级兜底，**默认** |
| 2 | `LM_LIGHTWEIGHT` | 新式轻量锁：markWord 保持 `[header\|00]`、重入信息进线程私有 LockStack（21 synchronizer.cpp:510-527），仍以 monitor 兜底 |

21 的 `src/hotspot/share/oops/markWord.hpp` 中 `biased` 出现次数为 0（grep -c 核实），globals.hpp 亦无任何 BiasedLocking* 参数——偏向相关的类（biasedLocking.cpp/.hpp）整组文件不存在。

## 各篇导览

| 篇目 | 内容一句话 |
|---|---|
| [000.synchronized之偏向锁.md](000.synchronized之偏向锁.md) | 8u 偏向锁全貌：markWord 偏向位段、加锁/撤销路径、hashCode 互斥、JEP 374 到 21 删除与 LockingMode 接班 |
| [001.偏向锁与LockRecord.md](001.偏向锁与LockRecord.md) | Lock Record 的帧布局、轻量级加锁/解锁 CAS 流程、重入、膨胀与两架构（x86_64/aarch64）CAS 指令对照 |
| [002.批量重偏向和批量撤销.md](002.批量重偏向和批量撤销.md) | 8u 批量机制：阈值 20/40/25000 真值、Klass 计数器、epoch 批量重偏向与批量撤销的 STW 全过程 |
| [003.线程挂起与唤醒.md](003.线程挂起与唤醒.md) | 两套挂起体系：Parker（LockSupport）与 ObjectMonitor 三队列（_cxq/_EntryList/_WaitSet），park/unpark 许可语义 |

## 源码
+ _monitorenter/_monitorexit # [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/bytecodeInterpreter.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/interpreter/bytecodeInterpreter.cpp)（CPP 解释器路径）
+ 模板解释器 x86_64 # [hotspot/src/cpu/x86/vm/templateTable_x86_64.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/cpu/x86/vm/templateTable_x86_64.cpp) `:3672 monitorenter`
+ 核心运行时 # [hotspot/src/share/vm/runtime/synchronizer.cpp](../../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/synchronizer.cpp) 与 21 [src/hotspot/share/runtime/synchronizer.cpp](../../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/share/runtime/synchronizer.cpp)
+ 前置知识：[Oop-Klass 二分模型](../../004.类和对象/000.Oop-Klass二分模型.md)、[对象内存布局（markWord 位段图）](../../008.JVM内存/000.JVM自动内存管理/006.对象内存布局.md)、[JVM 函数调用的栈帧](../../002.JVM内核/003.JVM函数调用的栈帧.md)、[JavaThread 与线程体系](../../002.JVM内核/004.JavaThread与线程体系.md)
+ Java 层视角：[JDK 之 synchronized 解析](../../../001.深入理解JDK/000.JDK之锁/001.synchronized/008.JDK之synchronized解析.md)、[UnSafe 源码（park/unpark）](../../006.Unsafe/000.UnSafe源码.md)

## 参考资料
1. [JVM Synchronized 锁实现](https://zhuanlan.zhihu.com/p/363838532)  # 仅参考，其中需要自己验证
