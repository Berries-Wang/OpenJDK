# 005.字节码指令 目录重构方案

## Context

`000.深入理解JVM/005.字节码指令`（8 文件/1089 行）仍是旧笔记形态：内容以 javap 字节码 dump 为主，几乎无 HotSpot 源码锚点，README 还链向已过时的 `000.OpenJDK_8U40` 树；唯一的图片 `004.invokeinterface/pics/getField001.png` 需按约定换成 ASCII 图。按既定双版本规范（8u312 + 21、Linux、x86_64/aarch64 并行对照、白话+ASCII+源码路径+参数四位一体）重构全部 8 篇。

已核实的关键锚点（写作时直接用）：
- 8u312 invoke 家族：x86_64 `templateTable_x86_64.cpp` prepare_invoke:2975 / invokevirtual_helper:3062 / invokevirtual:3108 / invokespecial:3124 / invokestatic:3138 / invokeinterface:3154 / invokehandle:3253 / invokedynamic:3285；aarch64 `templateTable_aarch64.cpp` 3117/3189/3232/3246/3261/3278/3372/3397
- 21：x86 文件已合并为 `cpu/x86/templateTable_x86.cpp`（prepare_invoke:3609 / invokevirtual_helper:3698 / invokevirtual:3742 / invokespecial:3757 / invokestatic:3770 / invokeinterface:3788 / invokedynamic:3956）；aarch64 `templateTable_aarch64.cpp` 3194/3265/3307/3321/3336/3353/3473/3492
- 两版 itable/vtable 都在 `klassVtable.hpp/cpp`（8u share/vm/oops/，21 share/oops/，klassItable 类内嵌其中）；21 `bytecodeInterpreter.cpp` 仅存 `share/interpreter/zero/`，8u 在 `share/vm/interpreter/` 但默认不用
- 21 cpCache：仍是 f1/f2 布局（ConstantPoolCacheEntry:133），但拆出 `ResolvedIndyEntry`（cpCache.hpp:409）并把 `resolved_references` 挪进 cpCache（:403）；8u resolved_references 在 ConstantPool

## 文件逐一处理

**目录拍平**：`004.invokeinterface/004.invokeinterface.md`→`004.invokeinterface.md`、`004.invokeinterface/005.继承时有同名字段.md`→`005.继承时有同名字段.md`、`InvokeInterface.cpp` 一并上移（004 文中 g++ 命令引用它）；删 `pics/getField001.png` 及空目录。无外部引用指向子目录，安全。外部三处引用（001.Class常量池 → README/002/006）文件名不动。

1. **README.md**（23→~130 行）：导览重写。两版源码树/平台声明头；TemplateTable=默认引擎、bytecodeInterpreter=可读向导（8u 默认不用、21 仅 Zero）的读法声明（吸取第十六轮教训）；ASCII 总图：invoke×5 指令 → dispatch table → 模板 → cpCache(f1/f2) 分派全景；文件导览表+阅读顺序；互链 022/004.方法调用与适配器、008/001.Class常量池。

2. **001.invokestatic.md**（35→~200 行）：保留 javap 示例；补冷/热双路径 ASCII（未解析→InterpreterRuntime::resolve_invoke→LinkResolver::resolve_invokestatic→set_f1；已解析→prepare_invoke 直取 f1=Method*→jump_from_interpreted）；x86_64/aarch64 寄存器对照（rbx vs rmethod）；8u/21 对比表。

3. **002.invokevirtual.md**（42→~280 行）：vtable 内嵌 InstanceKlass 尾部的 ASCII 布局图（klassVtable.hpp/cpp，21 `_vtable_len` 上收 Klass 基类的差异）；解释器快路径=prepare_invoke 取 f2=vtable index → 内联 vtable 取 Method*；冷路径=resolve 阶段 select_method（static/private/final 特例直存 f1 不走 vtable）；冷/热路径 ASCII；与 Inline Cache/i2c 互链。

4. **003.invokespecial.md**（99→~230 行）：三类方法；解释器直接 f1=Method*、绕过 vtable 的 ASCII 图；LinkResolver::resolve_invokespecial 的查找规则；"为何不用 invokevirtual"白话；8u/21、双架构锚点。

5. **004.invokeinterface.md**（239→~340 行）：保留 C++ vtable demo + g++ 输出；补真实 HotSpot 结构：itable ASCII 布局（itableOffsetEntry{_interface,_offset}+itableMethodEntry{_method}，klassItable::initialize_itable）；解释器内联线性搜索 itableOffsetEntry 流程 ASCII（两版两架构锚点）；保留 D/E 类 itable 差异表并升级为 ASCII；default methods 一节；invokevirtual vs invokeinterface 总结表。

6. **005.继承时有同名字段.md**（237→~230 行）：删图，换成对象内存 ASCII 布局：[header][Human.name=null][Man.name="Human"] 双 slot；白话"字段无多态（getfield 按符号引用静态类型解析 offset）/方法有多态（invokevirtual 动态分派）"；逐指令执行轨迹表；LinkResolver::resolve_field + InstanceKlass::find_field 锚点；互链 008/000.JVM自动内存管理/006.对象内存布局。

7. **006.invokeDynamic.md**（308→~360 行）：保留三个 Java 示例与 MethodHandle vs Reflection 对比；补 HotSpot 侧冷/热路径 ASCII（resolve_indy→LinkResolver→SystemDictionary::invoke_bootstrap_method（21 :2316）→LambdaMetafactory→CallSite 入 resolved_references；之后直取 target handle 跳转）；8u/21 存储差异（21 ResolvedIndyEntry 拆分、resolved_references 挪家）；CONSTANT_InvokeDynamic_info 结构 ASCII；invokehandle 简述。

8. **007.字节码指令.md**（54→~200 行）：修错（iliad→iload_<n>、"load long"→lload、iconst 家族纠正为 lconst/fconst/dconst、原文"invokedynamic 解析四步"实为前四条 invoke 共用的方法解析流程）；iadd 操作数栈 ASCII 图；补 dispatch 机制（templateTable.cpp 初始化表→templateInterpreterGenerator 逐一生成）与指令分类总表。

## 约定

每篇统一：头部引用块（8u312/21 源码树路径、平台 Linux x86_64+aarch64、前置/互链）；"白话→源码走读（8u→21）→ASCII 图→两版对比表"；行号写作时逐一 grep 现场核实（8u312 树含用户自加调试代码，以本树为准）；ASCII 图放围栏代码块、禁 mermaid、禁图片；链接含空格/括号用 %20/%28%29。

## 验证

1. 每篇的源码行号在写入前现场 grep 核实（不凭记忆）
2. 跑 `/tmp/check_links.sh`（已确认存在）抓死链，新链全部通过
3. `grep -rn "png\|jpg\|<img" 005.字节码指令/` 确认零图片引用；pics/ 与 004.invokeinterface/ 目录已清
4. `git status`/`git diff --stat` 汇报变更清单，不提交（留用户审阅）