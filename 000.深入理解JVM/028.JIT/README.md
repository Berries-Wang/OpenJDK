# 028.JIT —— 即时编译（Java 运行期优化）

HotSpot 在运行期把热点字节码编译成机器码的那套机器：什么时候编、谁来编、怎么内联、怎么省分配、编坏了怎么退、怎么观察。全部源码级结论基于两棵树 grep 实证：8u312 与 21（见文末约定）。

## 文件清单（三层递进）

**第一层：理论与书摘**

| 文件 | 类型 | 一句话 |
|---|---|---|
| [001.晚期%28运行期%29优化.md](001.晚期%28运行期%29优化.md) | 书摘+对照 | 《深入理解 Java 虚拟机》晚期优化章节笔记；**文末附"书摘观点的两版实证对照"**——逐条论断标注 8u312/21 现状（仍真/部分过时/已过时） |
| [002.JVM后端编译和优化-Java原理解析及实战.md](002.JVM后端编译和优化-Java原理解析及实战.md) | 转载/实战 | 美团风格后端编译实战文（JDK8 时代，头部有时效注记链到 21 的差异） |

**第二层：机制与观测（003-006）**

| 文件 | 一句话 |
|---|---|
| [003.分层编译与CompileBroker.md](003.分层编译与CompileBroker.md) | 0-4 五级编译阶梯、Tier3/4 阈值 flag、计数器、编译队列与编译线程（8u312 vs 21） |
| [004.去优化-Deoptimization.md](004.去优化-Deoptimization.md) | uncommon trap → vframeArray 栈帧重建 → nmethod 状态机（not_entrant/zombie） |
| [005.OSR-栈上替换.md](005.OSR-栈上替换.md) | 正在跑的热循环如何"原地换发动机"：回边计数器 → OSR nmethod → osr_entry_point 一跳 |
| [006.JIT观测工具.md](006.JIT观测工具.md) | PrintCompilation/PrintInlining/LogCompilation/-Xlog/JFR/hsdis 清单、两版等价命令 |

**第三层：编译器内部（007-010）**

| 文件 | 一句话 |
|---|---|
| [007.C1内部-HIR与LIR.md](007.C1内部-HIR与LIR.md) | C1 的 HIR/LIR 两级中间表示、三段式流水线、平台后端（8u312 vs 21） |
| [008.C2内部-IdealGraph与优化.md](008.C2内部-IdealGraph与优化.md) | C2 的 Ideal Graph、Sea-of-Nodes、各优化 phase 与 .ad 机器描述 |
| [009.内联决策.md](009.内联决策.md) | InlineTree 决策器：大小/热度/深度阈值（MaxInlineSize 35→热点 325、MaxInlineLevel 9→15）、虚方法单态/双态/多态去虚化 |
| [010.逃逸分析与标量替换.md](010.逃逸分析与标量替换.md) | ConnectionGraph 三级逃逸（NoEscape/ArgEscape/GlobalEscape）、标量替换路径、锁消除与偏向锁删除后的价值重估 |

## 阅读顺序（两条路线）

1. **按机制学**（推荐首次阅读）：001 建概念 → 003 弄清"谁在什么时候编译" → 005（OSR）/004（deopt）两条分支 → 009（内联）/010（逃逸分析）两级优化 → 007/008 下到两个编译器肚子里 → 全程用 006 的命令实测。
2. **按编译器学**（适合对照源码）：003 先看分层骨架 → 007（C1：HIR/LIR，快而糙）与 008（C2：Ideal Graph，慢而狠）并行 → 009/010 是 C2 独占的两件武器（C1 只有便宜内联、无逃逸分析）→ 004 收尾看假设破产的代价。

## 相关目录

- [008.JVM内存/000.JVM自动内存管理/007.Codecache.md](../008.JVM内存/000.JVM自动内存管理/007.Codecache.md) —— 编译产物（nmethod）住哪、Code Cache 分段与回收；内联膨胀的账单寄到这里
- [022.JVM执行引擎](../022.JVM执行引擎/) —— 解释器与字节码执行（JIT 的另一端）；[004.方法调用与适配器.md](../022.JVM执行引擎/004.方法调用与适配器.md) 的 IC 三态是 009 虚方法内联决策的另一面
- [016.SafePoint](../016.SafePoint/) —— deopt/OSR 都发生在安全点语义下；010 的标量替换必须维护 safepoint debug 契约
- [026.自动内存管理机制](../026.自动内存管理机制/) —— 与 JIT 无直接耦合，但 Code Cache 压力与 GC 联动（21 的清理并入 GC）

## 目录杂项

- `images/`：001/002 引用的截图（解释器-编译器交互图、运行模式输出等）
- 外部工具：JITWatch（LogCompilation XML 可视化）、hsdis（PrintAssembly 反汇编后端），获取方法见 [006.JIT观测工具.md](006.JIT观测工具.md)
- 各篇源码行号基于上述两棵源码树的具体 tag，若换树行号会漂移，但函数名/结构稳定

> 源码约定：8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（`hotspot/src/...`）；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（`src/hotspot/...`）。图与行号均实证自上述源码树。
