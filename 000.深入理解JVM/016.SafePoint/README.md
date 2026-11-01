# JVM 安全点
## 简要
1. 编译代码执行线程是通过信号处理函数来到达安全点的： 阅读 [深入剖析Java虚拟机](../../006.BOOKs/深入剖析Java虚拟机.epub)
2. 本篇只讲一件事：**从 SIGSEGV 到线程挂起的那条信号链**（安装 → 进入 → 分流 → 改写 PC → handler blob → block）。机制全景、四类线程到达路径、8u/21 对比见 [000.安全点-SafePoint](./000.安全点-SafePoint.md)。
3. 平台：Linux；x86_64 与 aarch64 并行对照（源码树前缀见下）。

> 源码树：
> - 8u312 = `005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA`（前缀 `hotspot/src/...`）
> - 21 = `005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA`（前缀 `src/hotspot/...`）

### JVM 信号处理函数
> [005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os_cpu/linux_x86/vm/os_linux_x86.cpp](../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os_cpu/linux_x86/vm/os_linux_x86.cpp)
```c
extern "C" JNIEXPORT int
JVM_handle_linux_signal(int sig,
                        siginfo_t* info,
                        void* ucVoid,
                        int abort_if_unrecognized);

  // Q1. 信号处理函数如何注册
  // 02. 异常处理函数如何调用(进入安全点)

  // 内存访问异常会产生 SIGSEGV  信号

  // 仔细分析代码，发现针对于安全点的信号处理逻辑
```

实证（8u312，x86_64）：
- `JVM_handle_linux_signal` 函数头：`os_linux_x86.cpp:221`；
- 安全点分流核心：`:369` `if (sig == SIGSEGV && os::is_poll_address((address)info->si_addr))` → `:371` `stub = SharedRuntime::get_poll_stub(pc)`；
- `get_poll_stub`（`hotspot/src/share/vm/runtime/sharedRuntime.cpp:554`）按重定位信息区分 poll / poll_return / wide-vector，返回对应 handler blob 入口；
- 处理器把 `ucontext` 里的 RIP 改写为 stub 后返回，线程恢复执行时直接落入 handler blob → `SafepointSynchronize::handle_polling_page_exception`（`safepoint.cpp:892`）→ `block()`。

aarch64 对应（8u312）：
- `JVM_handle_linux_signal`：`hotspot/src/os_cpu/linux_aarch64/vm/os_linux_aarch64.cpp:189`；
- poll 分流：`:327-328` `sig == SIGSEGV && os::is_poll_address(...)` → `get_poll_stub(pc)`（与 x86 同构，前一分支 :321-326 先处理 zombie nmethod 的 SIGILL/SIGTRAP）；
- 触发信号的指令不同（见下"两架构轮询指令"），但 `si_addr` 判定逻辑完全一致。

##### 信号处理函数安装调用流程
```txt
# 使用的信号处理函数：sigaction() 是一个 POSIX 标准 的系统调用（UNIX/Linux），用于更精细地控制进程对信号（signal）的处理方式。它比传统的 signal() 函数更强大、更灵活，是现代 Linux/UNIX 编程中推荐的信号处理方式。
libjvm.so!os::Linux::set_signal_handler(int sig, bool set_installed) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os/linux/vm/os_linux.cpp:4726)
libjvm.so!os::Linux::install_signal_handlers() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os/linux/vm/os_linux.cpp:4796)
libjvm.so!os::init_2() (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os/linux/vm/os_linux.cpp:5176)
libjvm.so!Threads::create_vm(JavaVMInitArgs * args, bool * canTryAgain) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/runtime/thread.cpp:3390)
libjvm.so!JNI_CreateJavaVM(JavaVM ** vm, void ** penv, void * args) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/share/vm/prims/jni.cpp:5250)
libjli.so!InitializeJVM(JavaVM ** pvm, JNIEnv ** penv, InvocationFunctions * ifn) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/jdk/src/share/bin/java.c:1242)
libjli.so!JavaMain(void * _args) (/home/wei/OPEN_SOURCE/OpenJDK/005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/jdk/src/share/bin/java.c:377)
libpthread.so.0!start_thread(void * arg) (/build/glibc-FcRMwW/glibc-2.31/nptl/pthread_create.c:477)
libc.so.6!clone() (/build/glibc-FcRMwW/glibc-2.31/sysdeps/unix/sysv/linux/x86_64/clone.S:95)
```

安装链逐行实证（8u312 本仓库源码树，与上面调试器栈是同一调用链；行号以本树 grep -n 为准，与调试机构建存在 ±数行差异）：

| 环节 | 位置（8u312） | 说明 |
|---|---|---|
| sigaction 真正发生处 | `hotspot/src/os/linux/vm/os_linux.cpp:4757` | `struct sigaction sigAct;` 后 `:4766` `sigAct.sa_sigaction = signalHandler;`，flags `SA_SIGINFO|SA_RESTART`（:4761/:4771），`sigaction(sig,&sigAct,&oldAct)` 在 :4777 |
| C 包装 `signalHandler` | `os_linux.cpp:4609-4614` | 只做 errno 保存/恢复，转调 `JVM_handle_linux_signal(sig, info, uc, true)` |
| 装哪些信号 | `os::Linux::install_signal_handlers()` `os_linux.cpp:4789`，`:4816` 起 | SIGSEGV(:4816)/SIGPIPE/SIGBUS/SIGILL/SIGFPE/SIGTRAP/SIGXFSZ |
| 触发点 | `os::init_2()`（`os_linux.cpp:5163`）内 `:5196` 调 `install_signal_handlers()` | 同一函数 `:5168` mmap 出全局轮询页（PROT_READ），`:5171` `set_polling_page` |
| 更上层 | `Threads::create_vm`（`thread.cpp:3390` 调 `os::init_2()`）→ `JNI_CreateJavaVM`（`jni.cpp`）→ java.c `JavaMain` | 与上面调试器栈一致 |

### 从 SIGSEGV 到安全点：完整时序图（8u312，x86_64 为主，aarch64 同构）

```
图 1: 编译代码线程踩中武装轮询页的完整信号时序 (8u312, 行号=本仓库源码树)
================================================================================================
 [VMThread 早已做完]                                                    [JIT 线程正在跑 nmethod]
 SafepointSynchronize::begin()
   safepoint.cpp:295
   os::make_polling_page_unreadable()
     os_linux.cpp:5319 -> guard_memory :3403
     -> linux_mprotect(poll_page, 4K, PROT_NONE)   [全局轮询页变"雷区"]
                                                                          |
   nmethod 循环回跳/返回前:                                                 v
   x86_64:  testl rax, [rip + #poll_off]      (x86_64.ad:11613 :987-996)
   aarch64: adrp rscratch1, poll_page          (aarch64.ad:13581
            ldrw zr, [rscratch1, off]           macroAssembler_aarch64.cpp:3992)
                                                                          |
   CPU 读 PROT_NONE 页 => 页错误 => Linux 内核投递 SIGSEGV                  v
                                                                          v
 内核: 保存 ucontext(含 RIP/通用寄存器) 到该线程信号栈, 查 sigaction 表
                                                                          |
   命中 JVM 安装的 handler: signalHandler (os_linux.cpp:4609)              v
     └-> JVM_handle_linux_signal (os_linux_x86.cpp:221 / os_linux_aarch64.cpp:189)
          ├ :225  ThreadLocalStorage::get_thread_slow()   [找到当前 JavaThread]
          ├ :283  pc = ucontext_get_pc(uc)                 [出错指令地址]
          ├ :290  is_safefetch_fault? -> Safefetch 单独处理
          ├ :310  栈溢出判定(si_addr 在线程栈内?) -> 黄页/红页逻辑
          └ :369  sig==SIGSEGV && os::is_poll_address(si_addr)   ★安全点分流
                └ :371 stub = SharedRuntime::get_poll_stub(pc)
                     sharedRuntime.cpp:554:
                       CodeCache::find_blob(pc) + is_at_poll_or_poll_return(pc)
                       -> polling_page_return_handler_blob (poll_return)
                       |  polling_page_vectors_safepoint_handler_blob (向量)
                       |  polling_page_safepoint_handler_blob      (循环poll)
                └ 改写 uc_mcontext.gregs[RIP] = stub; return 1
                          [信号处理器返回, 内核用改过的 ucontext 恢复线程]
                                                                          v
 线程"落地"在 handler blob (generate_handler_blob, sharedRuntime_x86_64.cpp:3806起)
   ├ RegisterSaver::save_live_registers + OopMap     [寄存器上下文进栈可遍历]
   ├ :3841 取 JavaThread::_saved_exception_pc
   │      把栈上的假返回地址改回真实 poll 点 (恢复帧链)
   └ call SafepointSynchronize::handle_polling_page_exception
          safepoint.cpp:892 -> ThreadSafepointState::handle_polling_page_exception :1103
            ├ nm->is_at_poll_return? (:1135) 返回值是 oop 则 Handle 保护
            └ SafepointSynchronize::block()  (:1153/:1171, 函数头 :757)
                 ├ :775 frame_anchor()->make_walkable()   [★发布 _anchor/本地GC根]
                 ├ 状态 -> _thread_blocked (+ Full Fence)
                 └ 在 Safepoint_lock 上等待 (8u) / WaitBarrier (21)
                                                                          v
 [VMThread] 所有线程到齐 -> _state=_synchronized -> evaluate_operation(GC...)
 SafepointSynchronize::end()  safepoint.cpp:522
   ├ :551 make_polling_page_readable()  [PROT_NONE->PROT_READ, 排雷]
   └ :598 Threads_lock->unlock()        [唤醒阻塞线程, 原地继续执行]
================================================================================================
```

要点：
1. **同一个 SIGSEGV 处理器服务多种目的**：安全点 poll（:369）、空指针隐式异常（:420-423，`needs_explicit_null_check` 在 :421）、除零（SIGFPE :385）、栈溢出（:310-353）、unsafe 访问（:372-380/:425-428）。判定顺序很重要——栈溢出判定在 poll 判定**之前**（si_addr 在线程栈内优先按溢出处理）。
2. `_saved_exception_pc` 的写入不在信号处理器里，而在 handler blob 里回填栈帧返回地址时消费（`sharedRuntime_x86_64.cpp:3841-3842`）；字段定义 `thread.hpp:871`。信号处理器只改 ucontext 的 PC。
3. 解释器线程不走这条信号链（8u 靠换派发表），所以"编译代码执行线程是通过信号处理函数来到达安全点的"这句话在 8u 是严格的：只有 JIT 代码 + wide-vector 场景踩页。

### 两架构轮询指令对照（8u312，JIT 编译代码）

| | x86_64 | aarch64 |
|---|---|---|
| 循环回边 poll（C2） | `testl rax, [rip+off]`（near）/ `lea rscratch1; testl rax,[rscratch1]`（far）— `x86_64.ad:11613-11645` | `adrp r,page; ldrw zr,[r,off]` — `aarch64.ad:13581-13592`，`macroAssembler_aarch64.cpp:3992-3996` |
| 返回前 poll | `x86_64.ad:987-996`（MachEpilog 的 emit，`AddressLiteral polling_page` :989，`testl` :993/:995） | `aarch64.ad:1589-1591`（`MachEpilogNode::emit` :1582 起，`read_polling_page` :1590） |
| 指令语义 | test 一次内存读，只看权限不取值 | load 到零寄存器 zr，丢弃数据只留权限副作用 |
| 是否需要页地址寄存器 | near 版不需要（rip 相对） | 必须（adrp 先物化地址，`needs_polling_address_input()==true`，`aarch64.ad:1422`） |
| C1 对应 | `c1_LIRAssembler_x86.cpp:607-636` | `c1_LIRAssembler_aarch64.cpp:543-567` |

### JDK21 的信号路径 diff

21 把"每 OS 一份"的信号安装代码上提到 POSIX 公共层，处理器入口改名；**安全点分流逻辑本身几乎没变**：

| 环节 | 8u312 | 21 | 差异说明 |
|---|---|---|---|
| 安装函数 | `os::Linux::set_signal_handler`（`os_linux.cpp:4729`，sigaction :4758-4775） | `set_signal_handler`（`src/hotspot/os/posix/signals_posix.cpp:1246`，安装 :1271-1273，SIGSEGV :1313） | 移入 `os/posix/signals_posix.cpp`，Linux/BSD/AIX 共用 |
| C 包装 | `signalHandler`（`os_linux.cpp:4609`） | `javaSignalHandler`（`signals_posix.cpp:663`） | 改名+搬公共层 |
| 处理器入口 | `JVM_handle_linux_signal`（x86 `os_linux_x86.cpp:221` / aarch64 `:189`） | `PosixSignals::pd_hotspot_signal_handler`（x86 `os_linux_x86.cpp:207` / aarch64 `os_linux_aarch64.cpp:172`，poll 分流 :221-222） | 8u 的 extern "C" 入口改为 PosixSignals 命名空间的 per-CPU 函数 |
| poll 地址判定 | `os::is_poll_address(si_addr)` | `SafepointMechanism::is_poll_address(si_addr)`（`safepointMechanism.hpp:66`） | 判定者从 os 换成 SafepointMechanism（因为 21 的页属于它，:58-76 初始化 bad/good 两页） |
| poll stub 选择 | `SharedRuntime::get_poll_stub`（`sharedRuntime.cpp:554`） | 同名同位置（21 `sharedRuntime.cpp:554-594`） | 逻辑一致：poll_return/向量/普通三选一 |
| 信号触发频率 | 每次全局安全点武装都触发（全局页） | 只有编译代码的 poll_return/向量 poll 仍读 `_polling_page`（指向 per-thread bad page）；解释器/循环 poll 改读线程内 `_polling_word` 位（`testb`/`ldr+tbnz`，见主文档 §JDK21），**不产生信号** | 21 走信号路径的轮询显著变少 |

21 与 8u 信号链逐段的对应关系（详细机制讲解在主文档）：
- 触发指令：21 JIT `MacroAssembler::safepoint_poll`（x86 `macroAssembler_x86.cpp:3070-3081` `testb [r15+polling_word],poll_bit`；aarch64 `macroAssembler_aarch64.cpp:553-568` `ldr/ldar tmp,[rthread,#polling_word]; tbnz`）——**不再读全局页，无信号**；仍会 SIGSEGV 的只剩 at_return 的 `cmpptr rsp, polling_word` 栈水位线慢路径与 wide-vector poll 读 `_polling_page`。
- 挂起等终点：8u `Safepoint_lock->wait` → 21 `WaitBarrier`（`safepoint.cpp:341/515`）。

### 延伸阅读
- 主文档：[000.安全点-SafePoint](./000.安全点-SafePoint.md)（安全点全景、时间线泳道图、四类线程到达路径、Handshake/TTSP、8u vs 21 总表）
- [../002.JVM内核/001.VMThread模块.md](../002.JVM内核/001.VMThread模块.md)（VMThread：谁在调用 `begin()/end()`）
- [../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os_cpu/linux_x86/vm/os_linux_x86.cpp](../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os_cpu/linux_x86/vm/os_linux_x86.cpp) / [os_linux_aarch64.cpp](../../005.OpenJDK/002.OpenJDK8u312-GA/OpenJDK8U312-GA/hotspot/src/os_cpu/linux_aarch64/vm/os_linux_aarch64.cpp)
- [../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/os/posix/signals_posix.cpp](../../005.OpenJDK/007.OpenJDK21-GA/OpenJDK21-GA/src/hotspot/os/posix/signals_posix.cpp)（21 安装层）
