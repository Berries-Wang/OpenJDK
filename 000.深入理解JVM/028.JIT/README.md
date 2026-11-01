# 028.JIT —— 即时编译（Java 运行期优化）

HotSpot 在运行期把热点字节码编译成机器码的那套机器：什么时候编、谁来编、编坏了怎么退、怎么观察。

## 文件清单

| 文件 | 类型 | 一句话 |
|---|---|---|
| [001.晚期%28运行期%29优化.md](001.晚期%28运行期%29优化.md) | 书摘 | 《深入理解 Java 虚拟机》晚期优化章节笔记：JIT 动机、热点探测、编译优化技术（理论基础篇） |
| [002.JVM后端编译和优化-Java原理解析及实战.md](002.JVM后端编译和优化-Java原理解析及实战.md) | 转载/实战 | 美团技术博客风格的后端编译与优化实战文 |
| [003.分层编译与CompileBroker.md](003.分层编译与CompileBroker.md) | 源码级 | 0-4 五级编译阶梯、Tier3/4 阈值 flag、计数器、编译队列与编译线程（8u312 vs 21） |
| [004.去优化-Deoptimization.md](004.去优化-Deoptimization.md) | 源码级 | uncommon trap → vframeArray 栈帧重建 → nmethod 状态机（not_entrant/zombie），21 的 continuation 影响 |
| [005.OSR-栈上替换.md](005.OSR-栈上替换.md) | 源码级 | 正在跑的热循环如何"原地换发动机"：回边计数器 → OSR nmethod → osr_entry_point 一跳 |
| [006.JIT观测工具.md](006.JIT观测工具.md) | 源码级+实操 | PrintCompilation/LogCompilation/-Xlog/JFR/hsdis 清单、两版等价命令、示例输出解读 |

## 阅读顺序建议

1. 先读 [001](001.晚期%28运行期%29优化.md) 建立概念（解释器/C1/C2、热点代码、逃生门），可跳读 [002](002.JVM后端编译和优化-Java原理解析及实战.md) 看工程视角；
2. 再按 003 → 005 → 004 的顺序下源码：**003** 讲清楚"什么时候编、谁来编"；**005** 讲"循环怎么编"（OSR 是 003 回边那条箭头的展开）；**004** 讲"编错了怎么退"（deopt 是 003 降级那条箭头的展开）；
3. 最后用 **006** 的工具对照前三篇里的每个机制做实测；想深挖编译产物的存放与回收，接 [007.Codecache](../008.JVM内存/000.JVM自动内存管理/007.Codecache.md)。

## 相关目录

- [008.JVM内存/000.JVM自动内存管理/007.Codecache.md](../008.JVM内存/000.JVM自动内存管理/007.Codecache.md) —— 编译产物（nmethod）住哪、Code Cache 分段与回收（sweeper/GC 清理）
- [022.JVM执行引擎](../022.JVM执行引擎/) —— 解释器与字节码执行（JIT 的另一端）
- [016.SafePoint](../016.SafePoint/) —— deopt/OSR 都发生在安全点语义下
- [026.自动内存管理机制](../026.自动内存管理机制/) —— 与 JIT 无直接耦合，但 Code Cache 压力与 GC 联动（21 的清理并入 GC）

## 目录杂项

- `images/`：001/002 引用的截图（解释器-编译器交互图、运行模式输出等）
- 外部工具：JITWatch（LogCompilation XML 可视化）、hsdis（PrintAssembly 反汇编后端），获取方法见 [006.JIT观测工具.md](006.JIT观测工具.md)
- 各篇源码行号基于上述两棵源码树的具体 tag，若换树行号会漂移，但函数名/结构稳定

> 源码约定：8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（`hotspot/src/...`）；21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（`src/hotspot/...`）。图与行号均实证自上述源码树。
