# Rte / OS 配置详解（RteEventToTaskMapping 与 OSEvent 机制）

> 本文原名 `RteEventToTaskMapping_与_OSEvent机制.md`，现已重命名为 **`Rte_OS_配置详解.md`**（内容范围已扩展到 OS 任务类型）。
>
> 覆盖内容：`RteEventToTaskMapping` 逐项配置 → OSEvent 调用机制 → 异步 CS 调用链 → 跨核（IOC/IPI）→ 基础任务 vs 扩展任务。

> 分析对象：`Config/ECUC/S32K1X_Cfg_Project_Rte_ecuc.arxml`（`/ActiveEcuC/Rte`，定义 `/MICROSAR/Rte`，`VARIANT-PRE-COMPILE`）
> 工程：`S32K1X_Cfg_Project`（S32K148，DaVinci Configurator 5.18.37 SP1）
> 文中"【工程实测】"= 来自本工程文件核实；"【标准】"= AUTOSAR/OSEK 规范；"⚠"= 工程内无法核实处，**不猜**。

---

## 0. 结论速览（先回答"有没有"）

| 问题 | 答案 |
|---|---|
| 本工程**有** `RteEventToTaskMapping` 配置项吗？ | ✅ **有**。【工程实测】共 **21 个** `RteEventToTaskMapping`（在 `RteSwComponentInstance` 下）+ **8 个** `RteBswEventToTaskMapping`（在 `RteBswModuleInstance` 下），合计 29 条映射。 |
| 每条映射有几个配置项？ | 只有 **2 个**：`RteImmediateRestart`（布尔）、`RteEventRef`（指向事件的 external reference）。 |
| 取值情况 | 【工程实测】29 条映射的 `RteImmediateRestart` **全部为 `false`**；事件类型：`OPERATION-INVOKED-EVENT` 19 个、`TIMING-EVENT` 2 个、`BSW-TIMING-EVENT` 8 个。 |
| Task 侧配了吗？ | ⚠【工程实测】**没有任何任务引用**（全文件无 `OS-TASK`/`OsTaskRef` 等）；且 **Os 配置里没有 `OsTask`/`OsEvent`/`OsAlarm`/`OsCounter`**（0 个）。即"事件侧已连好，任务侧还空着"。 |
| 跨核相关？ | 【工程实测】Os 里 `OsPhysicalCoreId = 0`（只有一个物理核）；S32K148 是单核 Cortex-M4F → **跨核机制在本工程不适用**，第 6 章只讲原理。 |

---

## 1. 通俗版：这个名字在配什么

### 1.1 一句话

**`RteEventToTaskMapping` = "门铃 ↔ 开门人"的接线表。**

- **事件（Event）** = 门铃：有人按了（来了一帧报文 / 定时器到点 / 有人调用我的服务 / 模式变了）；
- **任务（Task）** = 开门人：OS 里真正被调度执行的一段代码；
- **这张表** = 哪个门铃响了，该把哪个开门人叫起来（以及"叫起来的方式"）。

### 1.2 为什么必须要有它

RTE 生成的代码里有大量"事件发生 → 激活某任务"的动作，RTE 必须知道**目标是谁**。这张表就是 RTE 的输入：它决定生成代码里 `SetEvent(<哪个任务>, <哪个事件位>)` 的参数。缺了它，RTE 只知道"有事发生了"，不知道该叫谁。

### 1.3 本工程实测盘点

| 宿主 | 实例 | 映射数 | 事件内容 |
|---|---|---|---|
| `RteSwComponentInstance` | `EcuM_EcuSwComposition` | **8** | 1 × `TIMING-EVENT`（`Timer_EcuM_MainFunction`）+ 7 × `OPERATION-INVOKED-EVENT` |
| `RteSwComponentInstance` | `ComM_EcuSwComposition` | **13** | 1 × `TIMING-EVENT`（`Timer_ComM_MainFunction_0`）+ 12 × `OPERATION-INVOKED-EVENT` |
| `RteSwComponentInstance` | `BswM_EcuSwComposition` / `Det_EcuSwComposition` | 0 | — |
| `RteBswModuleInstance` | `Can` | 3 | `Can_MainFunction_BusOff` / `_Wakeup` / `_Mode`（`BSW-TIMING-EVENT`） |
| `RteBswModuleInstance` | `CanSM` | 1 | `CanSM_MainFunction` |
| `RteBswModuleInstance` | `Com` | 2 | `Com_MainFunctionTx` / `Com_MainFunctionRx` |
| `RteBswModuleInstance` | `ComM` | 1 | `ComM_MainFunction_0` |
| `RteBswModuleInstance` | `EcuM` | 1 | `EcuM_MainFunction` |

> 🔍 **一个很有价值的交叉验证**：Can 的映射里**没有** `Can_MainFunction_Read` / `Can_MainFunction_Write`，只有 BusOff / Wakeup / Mode。
> 这与 `Can_配置详解.md` §8 的结论完全吻合：Can 的 Rx/Tx 处理方式是 `INTERRUPT`，所以驱动不生成读写主函数，自然也不需要映射。**配置之间是互相印证的。**

---

## 2. 原理：RTE 与 OS 的分工

| 角色 | 负责什么 | 通俗理解 |
|---|---|---|
| **SWC / BSW 模块** | 提供"事件"（何时该干活）和"runnable/主函数"（干的活） | 门铃 + 干活的人 |
| **RTE** | 把"事件"翻译成"对某个 OS 任务的操作"（`SetEvent`/激活），并管理数据传递 | 接线员 |
| **OS** | 决定"任务什么时候真正开始跑"（调度） | 调度室 |
| **`RteEventToTaskMapping`** | **接线员的通讯录**：事件 → 任务 | 接线表 |

【标准】三者关系：

```
事件发生（ISR / 定时器 / 服务调用 / 数据到达）
        │
        ▼
  RTE 事件处理（Rte_Ev_xxx）
        │  查 RteEventToTaskMapping → 目标任务 + 事件位
        ▼
  SetEvent(OsTask_<X>, <事件掩码>)          ← OS 服务
        │
        ▼
  OS 调度：该任务变 READY → 运行 → 任务体里 WaitEvent/处理 → 调 runnable
```

---

## 3. 逐项配置详解

### 3.1 容器 `RteEventToTaskMapping`

| 项 | 内容 |
|---|---|
| **目标** | 把"一个 RTE 事件"与"一个 OS 任务 + 事件位"绑定，使 RTE 生成代码能精确激活正确任务。 |
| **用途** | ① 服务组件（EcuM/ComM/Det…）的事件映射（本工程 21 条）；② BSW 模块主函数定时事件的映射（本工程 8 条）。普通应用 SWC 的映射一般在"Runnable→Task"层面完成（本工程尚无应用 SWC）。 |
| **设计机制** | 容器本体就是"一条映射记录"；配置项只有两个（3.2 / 3.3）。工具生成 RTE 时把每条记录变成 `SetEvent(任务, 事件掩码)` 的目标参数，并在任务体内生成对应的"事件分发"代码。 |

### 3.2 配置项 ①：`RteEventRef`（事件引用）

| 项 | 内容 |
|---|---|
| **类型** | `ECUC-FOREIGN-REFERENCE-DEF`（指向系统描述 / IB 里的事件，不在 ECUC 内联定义） |
| **目标** | 指定"这条映射管的是哪个事件"。 |
| **作用** | 决定生成代码里这条激活动作的**触发条件**；也决定了该事件属于哪个 runnable / 主函数。 |
| **原理** | 引用目标必须是 `RT-EVENT` 的子类型（见下表）。工具据此取到"事件所属的 runnable"，再与任务绑定；引用不存在的事件会被配置校验拦下。 |

**事件类型一览（本工程出现 3 种，其余为通用知识供对照）**

| 事件类型（ARXML 元素） | 含义 | 本工程 |
|---|---|---|
| `OPERATION-INVOKED-EVENT` | 有人调用了本 SWC 的某个操作（CS 的 **server 侧**事件） | ✅ 19 个（EcuM 7 + ComM 12，均为 `GetInhibitionStatus` / `SelectShutdownTarget` 等查询类操作） |
| `TIMING-EVENT` | 该 runnable 按周期执行（SWC 侧定时） | ✅ 2 个（`Timer_EcuM_MainFunction`、`Timer_ComM_MainFunction_0`） |
| `BSW-TIMING-EVENT` | BSW 模块主函数的定时事件（BSW 侧） | ✅ 8 个（Can×3、CanSM、Com×2、ComM、EcuM） |
| `DATA-RECEIVED-EVENT` | 收到某个 S/R 数据 | ❌ 无 |
| `DATA-SEND-COMPLETED-EVENT` | S/R 数据发送完成（确认） | ❌ 无 |
| `DATA-RECEIVED-ERROR-EVENT` / `DATA-SEND-COMPLETED-ERROR-EVENT` | 数据接收/发送失败 | ❌ 无 |
| `MODE-SWITCH-EVENT` | 组件/端口模式切换 | ❌ 无 |
| `SWC-MODE-SWITCH-EVENT` | SWC 内部模式切换 | ❌ 无 |
| `ASYNC-SERVER-CALL-RETURNS-EVENT` | **异步 CS 调用返回**（server 处理完，通知 client） | ❌ 无（说明本工程没有异步 CS 接口，见第 5 章） |
| `EXTERNAL-TRIGGER-OCCURRED-EVENT` | 外部触发（如诊断触发） | ❌ 无 |
| 背景任务（background）/ `INIT-EVENT` | 优先级最低的后台处理 / 初始化 | ❌ 无 |

> 类型名来自 AUTOSAR RTE 模板规范的事件子类；**本工程实际出现的 3 种已由文件实证**，其余未在工程中出现，仅作对照说明、不做工程内断言。

### 3.3 配置项 ②：`RteImmediateRestart`（立即重启）

| 项 | 内容 |
|---|---|
| **类型** | 布尔（`ECUC-BOOLEAN-PARAM-DEF`） |
| **目标** | 控制"**事件来了，但任务正在跑**"时怎么办：让新一轮处理**立刻插进去**，还是**等这一轮跑完**。 |
| **作用** | 影响 RTE 生成的任务体结构与激活策略；影响实时性与数据一致性。 |
| **原理（两个选项）** | `false`（**本工程全部取此值**）：事件只置起事件位/挂起一轮执行，等当前这轮跑完、回到事件处理点再处理 —— **不打断正在执行的 runnable**，状态完整、无重入风险，代价是新事件处理稍晚一点。<br>`true`：任务正在运行时收到新事件，就**终止当前这轮并立即重新开始一轮**（终止再激活的思想），延迟最小；但**被打断那一轮的上下文会丢**，要求 runnable 可重入/可重启，共享数据必须能承受"半途放弃"。<br>⚠ 该选项在生成代码里的**精确动作**（`TerminateTask + ActivateTask`，还是任务体内"重启循环"）取决于本 MICROSAR Rte 版本；工程内无 BSWMD 可核实，请以工具帮助/生成代码为准。 |
| **本工程取值含义** | 29 条全为 `false` → **一律"不打断、排队处理"**。对 EcuM/ComM 的 `MainFunction` 与查询类操作而言这是正确选择：主函数周期执行、查询幂等，没必要为抢先而破坏一轮执行的完整性。 |

### 3.4 必须指出的现状：Task 侧是空的

【工程实测】

1. 整个 `S32K1X_Cfg_Project_Rte_ecuc.arxml` 中**没有任何任务引用**（无 `OS-TASK` / `OsTaskRef` / `RteTaskRef`）。
2. `S32K1X_Cfg_Project_Os_ecuc.arxml` 中 **没有** `OsTask` / `OsEvent` / `OsAlarm` / `OsCounter` / `OsApplication`（0 个）；只有 48 个 `OsIsr`（如 `CanIsr_0_BusOff`）、`OsHooks`、OS 发布信息与内存区域。

**含义**：这 29 条映射目前只完成了"事件侧接线"，**"门铃响了以后叫谁"还没有目标**。等你在 Os 里建任务、并把任务与 RTE 事件关联后，这些映射才真正闭环；`RteImmediateRestart` 也才有实际作用。

---

## 4. 结合 OS 调用机制：OSEvent 是怎么被用起来的

### 4.1 OS 的事件模型（【标准】OSEK / AUTOSAR OS）

| 概念 | 内容 |
|---|---|
| **目标** | 给"扩展任务"提供一种**低成本通知**：不传数据，只传"某个位被置起"。 |
| **用途** | ① ISR 通知任务"有事了"（中断上下半部拆分）；② 任务间同步；③ RTE 用它来"激活某个 runnable 对应的任务"。 |
| **设计机制** | 每个**扩展任务（EXTENDED）**有一组**事件位**（每任务最多 32 位，实现相关），按任务配置。服务共 4 个：<br>· `SetEvent(TaskID, Mask)` —— 置位（目标必须是扩展任务；只能由本核的任务/ISR 调用）<br>· `ClearEvent(Mask)` —— 清位（任务清自己的）<br>· `WaitEvent(Mask)` —— 等待（任务进入 **WAITING**，直到相应位被置；`WAIT_EVENT` / `WAIT_EVENT_ANY` 语义）<br>· `GetEvent(TaskID, &Event)` —— 查询当前位图 |
| **限制** | **基本任务（BASIC）不能等事件、也不能作为 `SetEvent` 的目标**；事件不能跨 OS-Application / 跨核直接传递（第 6 章）。 |

任务状态与事件的关系：

```
SUSPENDED --ActivateTask--> READY --调度--> RUNNING
                                            │ WaitEvent(mask)
                                            ▼
                                         WAITING
                                            │ SetEvent(TaskID, mask)   ← 任务或 ISR
                                            ▼
                                          READY
```

### 4.2 典型用法：ISR → 任务（中断上下半部）

```c
/* ============ 上半部：ISR 里只做"置事件"，极短 ============ */
ISR(Can0_RxIrqHandler)                 /* 示意名，见 Can_配置详解.md §8.3 */
{
    /* 硬件已把帧收好，通知任务去搬运/解析 */
    (void)SetEvent(OsTask_CanRx, EV_CAN_RX_PENDING);
}

/* ============ 下半部：扩展任务等待事件并处理 ============ */
TASK(Task_CanRx)
{
    EventMaskType ev;

    for (;;)
    {
        (void)WaitEvent(EV_CAN_RX_PENDING);      /* 任务进 WAITING，不占 CPU */
        (void)GetEvent(Task_CanRx, &ev);         /* 取出当前事件位 */

        if ((ev & EV_CAN_RX_PENDING) != 0u)
        {
            (void)ClearEvent(EV_CAN_RX_PENDING);  /* 先清再处理，避免丢事件 */
            App_ProcessCanRx();                   /* 耗时代码放在任务上下文 */
        }
    }
}
```

**要点**：`WaitEvent` 让任务进入 WAITING（**不消耗 CPU**），这是"轮询"与"事件驱动"的本质区别；`ClearEvent` 的时机（先清后处理 vs 先处理后清）决定了会不会丢事件 —— 工程上通常"先清再处理，处理时再取一次状态"。

### 4.3 RTE 生成代码如何与这张表联动

RTE 生成后（示意；**本工程 `Appl/GenData/` 为空，尚无生成物**）：

```c
/* RTE 内部（示意）：事件发生 → 按 RteEventToTaskMapping 找到目标任务与事件位 */
void Rte_Ev_OperationInvoked_GetInhibitionStatus(void)
{
    /* 目标任务与掩码都来自 RteEventToTaskMapping 这条记录 */
    (void)SetEvent(OsTask_<映射到的任务>, Rte_Ev_<事件>_MASK);
}

/* 任务体（示意）：RTE 在任务里插入事件分发代码 */
TASK(<映射到的任务>)
{
    EventMaskType ev;

    (void)WaitEvent(RTE_EV_MASK_ALL);
    (void)GetEvent(<任务自身>, &ev);

    if ((ev & Rte_Ev_<事件>_MASK) != 0u)
    {
        (void)ClearEvent(Rte_Ev_<事件>_MASK);
        Rte_Runnable_<runnable>();      /* 真正调用 SWC 的 runnable */
    }
    /* ... 其它事件 ... */
}
```

> 因此 **`RteEventToTaskMapping` 的两个配置项最终就落在上面两处**：`RteEventRef` 决定 `if ((ev & ...MASK))` 判哪一位、调哪个 runnable；任务归属（以及 `RteImmediateRestart`）决定 `SetEvent` 的目标与重入策略。

---

## 5. 结合异步 CS（Client-Server）接口：事件的完整调用链

### 5.1 同步 CS 与异步 CS 的区别

| 维度 | 同步 CS（默认） | **异步 CS**（本节重点） |
|---|---|---|
| 调用后行为 | 调用者**等着**，server 在**同一任务/上下文**里执行完才返回 | 调用者**立即返回**（`RTE_E_OK` 只表示"已受理"），server 稍后在**别的任务**里执行 |
| 依赖 OS 事件 | 不需要 | **强依赖**：请求入队 + `SetEvent` 叫醒 server 任务 + 结果到达时 `SetEvent` 叫醒 client 任务 |
| RTE 配置 | 无额外映射 | 需要 `OPERATION-INVOKED-EVENT`（server 侧）与 **`ASYNC-SERVER-CALL-RETURNS-EVENT`**（返回通知，client 侧）都能映射到任务 |
| 本工程 | 有（19 个 `OPERATION-INVOKED-EVENT` 全是查询类 Get/Select） | ❌【工程实测】**无** `ASYNC-SERVER-CALL-RETURNS-EVENT` → 当前没有异步 CS 接口 |

### 5.2 异步 CS 的完整链路（谁在什么时候 SetEvent）

```
client 任务                                   server 任务（由 RteEventToTaskMapping 指定）
    │ Rte_Call_<op>(arg)
    │  ├─ 加锁把请求写入 <op> 队列
    │  └─ SetEvent(OsTask_Server, EV_OP_INVOKED) ──────────► 任务 READY
    │ 返回 RTE_E_OK（尚未开始执行！）                        │
    │                                                      ▼ WaitEvent/GetEvent/ClearEvent
    │                                                Rte_<op>_Server()   ← 真正干活
    │                                                      │
    │                                                      └─ 写结果 + SetEvent(OsTask_Client, EV_ASYNC_RETURN)
    ◄──────────────────────────────────────────────────────┘
    ▼ 任务 READY
 Rte_Result_<op>(&result) → 取结果 / 继续处理
```

### 5.3 代码示例（异步 CS 三件套）

```c
/* ---------- 1) Client：发起异步调用 ---------- */
void App_RequestShutdownTargetQuery(void)
{
    Std_ReturnType r;

    r = Rte_Call_RpShutdownTarget_GetShutdownTarget(0u);   /* 示意名 */
    if (r == RTE_E_OK)
    {
        g_QueryPending = TRUE;          /* 结果稍后到，先记状态 */
    }
    else if (r == RTE_E_LIMIT)          /* 队列满：上一次结果还没被取走 */
    {
        App_ReportQueueFull();
    }
}

/* ---------- 2) Client：结果到达（由 ASYNC-SERVER-CALL-RETURNS-EVENT 激活） ---------- */
void Rte_Runnable_App_ShutdownTargetResult(void)   /* 示意 runnable */
{
    uint32 target = 0u;

    if (Rte_Result_RpShutdownTarget_GetShutdownTarget(&target) == RTE_E_OK)
    {
        g_QueryPending = FALSE;
        App_HandleShutdownTarget(target);
    }
}

/* ---------- 3) Server：被 OPERATION-INVOKED-EVENT 激活后执行 ---------- */
void Rte_Runnable_EcuM_ShutdownTarget_GetShutdownTarget(void)   /* 示意 runnable */
{
    EcuM_ShutdownTargetType t;

    if (Rte_Receive_GetShutdownTarget_Arg(&idx) == RTE_E_OK)   /* 从队列取请求参数 */
    {
        t = EcuM_GetShutdownTarget();                          /* BSW 实现 */
        (void)Rte_Send_GetShutdownTarget_Result(&t);           /* 写结果 → 触发返回事件 */
    }
}
```

> 说明：`Rte_Call_` / `Rte_Result_` / `Rte_Receive_*_Arg` / `Rte_Send_*_Result` 属于 AUTOSAR RTE 的标准 API 家族（同步调用时 `Rte_Call_` 内部直接调 server runnable；异步时改为"入队 + 事件 + 结果读取"）。工程内 `Appl/GenData/` 为空，故此处为**示意代码**。

### 5.4 与 `RteEventToTaskMapping` 的对应关系（一句话）

> **异步 CS 的两个事件都必须能落到任务上**：server 侧的 `OPERATION-INVOKED-EVENT`（本工程有 19 个）让 server 跑起来；client 侧的 `ASYNC-SERVER-CALL-RETURNS-EVENT`（本工程 0 个）让 client 知道结果到了。前者缺了 server 永不执行；后者缺了 client 只能自己轮询，或干脆改用同步 CS。

### 5.5 异步 CS 的常见坑

| # | 坑 | 原因 | 现象 |
|---|---|---|---|
| 1 | 队列深度不足 | 请求入队有上限 | 再次调用返回 `RTE_E_LIMIT`；`SetEvent` 后 server 只处理一次 |
| 2 | 只发不取结果 | client 没配/没实现返回事件的 runnable | 结果被下一次覆盖，**悄悄丢结果** |
| 3 | server runnable 不可重入却配了 `RteImmediateRestart=true` | 任务被中途重启 | 数据半更新、状态错乱 |
| 4 | 在 ISR 里调 `Rte_Call_` | ISR 上下文不适合入队/等锁 | 时序与锁风险，一般不允许 |
| 5 | 忘了清事件位 | 事件是"位"，不清就一直处于已置状态 | 任务反复空转（CPU 100%） |

---

## 6. OSEvent 的跨核调用机制（原理与 `SetEvent` 的边界）

### 6.1 本工程前提：单核

【工程实测】Os 配置里 `OsPhysicalCoreId = 0`，只定义一个物理核；S32K148 是**单核 Cortex-M4F**。
**所以本工程不存在跨核事件问题**，本章只解释机制，便于将来迁移到多核平台（如 S32K3、TC3xx）时理解差异。

### 6.2 多核 OS 的基本结构（【标准】AUTOSAR OS 4.x multicore）

| 项 | 内容 |
|---|---|
| **目标** | 让多核 MCU 的每个核各跑一个 OS 实例，同时能协同。 |
| **用途** | 负载分担（通信栈放一个核、应用放另一个核）、隔离与安全分区。 |
| **设计机制** | ① **每核一个 OS 实例**（per-core OS），各有自己的任务/ISR/调度器；<br>② 每个 `OsTask` 明确**归属某个核**（任务不迁移）；<br>③ `OsApplication` 划分保护边界，同一 OS-Application 内才能直接互相操作；<br>④ **`SetEvent` 只能作用于本核任务** —— 跨核"直接 SetEvent 远程任务"在 AUTOSAR OS 中**不被允许**（远程核的调度器状态、事件位存储都在对方内核对象里，直接改会破坏一致性）。 |

### 6.3 跨核如何"通知"：IOC + 跨核中断

| 项 | 内容 |
|---|---|
| **目标** | 在"不能直接 SetEvent 远程任务"的约束下，仍能唤醒另一个核上的任务。 |
| **用途** | 跨核 S/R 数据传递、跨核 CS 调用、跨核事件通知。 |
| **设计机制（IOC：Inter-OS-Application Communicator）** | ① 发送核调 `IocSend_<x>(data)`：把数据写入**共享内存缓冲区**（用 **spinlock** 保护）并置"有新数据"标志；<br>② 通过**跨核中断（IPI）**（或对方核轮询）**叫醒**接收核；<br>③ 接收核的本地 ISR 或接收任务读到数据后，**在本核**调 `SetEvent(本地任务, 本地事件位)` —— 这时才回到第 4 章那套单核机制；<br>④ 需要时用 `IocReceive_<x>()` 取数据（buffered / last-is-best / 队列等模式由配置决定）。 |

```
核0（发送方）                                     核1（接收方）
 任务/ISR
   │ IocSend_CanRxData(&frame)
   │  ├─ spinlock 保护写共享内存
   │  └─ 触发跨核中断（IPI） ─────────────────────► 本地 ISR（核1）
   │                                                 │ 读共享内存（spinlock）
   │                                                 │ SetEvent(OsTask_Rx, EV_RX)  ← 本核事件
   │                                                 ▼
   │                                             OsTask_Rx 变 READY → 处理
```

### 6.4 关键差异（单核 vs 跨核）

| 维度 | 单核（本工程） | 多核 |
|---|---|---|
| `SetEvent` 目标 | 本核任务（受 OS-Application 约束） | **只能本核任务** |
| 唤醒另一核任务 | 不存在 | 必须经 **IOC / IPI**，再由对方核本地 `SetEvent` |
| 保护手段 | 关中断 / OS Resource / SchM 独占区 | 另需 **spinlock**（跨核互斥）+ 内存屏障 |
| 数据可见性 | 天然一致 | **缓存一致性 / 内存屏障**必须显式处理（S32K148 单核无此问题） |
| 时机 | 立即可见 | 有 IPI 延迟与锁竞争，需按最坏情况评估 |
| 配置体现 | `OsTask` / `OsEvent` / `OsApplication` | 另加 `OsIoc` / `OsSpinlock` / 多 `OsPhysicalCore` 等 |

> ⚠【工程实测】本工程 Os 配置中**没有** `OsTask`/`OsEvent`/`OsApplication`/`OsIoc`/`OsSpinlock` 任何一项（0 个）→ 上述两类机制**目前都还无从谈起**；第 4~6 章是"等你建了任务之后会怎么运转"的机制说明。

---

## 7. 本工程现状与建议（清单）

| 项 | 现状 | 建议 |
|---|---|---|
| `RteEventToTaskMapping` | ✅ 21 条（EcuM 8 / ComM 13） | 一般由工具自动生成，**不要手工删**（`RteEventRef` 指向 SIP 里的服务组件事件） |
| `RteBswEventToTaskMapping` | ✅ 8 条（Can×3、CanSM、Com×2、ComM、EcuM） | 同上；Can 的 Read/Write 主函数不在其中，与 INTERRUPT 处理方式一致 |
| `RteImmediateRestart` | 全部 `false` | 保持 `false`（服务组件主函数/查询操作不需要被中途重启） |
| 任务侧 | ❌ 无任务引用；Os 里也没有 `OsTask` | **下一步建任务并把映射闭环**，否则这些事件永远不会被处理 |
| OsEvent | ❌ 未配置 | 随任务一起配置；只有扩展任务才能等事件 |
| 异步 CS | ❌ 无 `ASYNC-SERVER-CALL-RETURNS-EVENT` | 要用异步 CS，需在 RTE 中配出返回事件并映射到 client 任务 |
| 跨核 | ❌ 不适用（单核） | 换多核平台时再引入 IOC / spinlock |

---

## 8. 小结

1. **`RteEventToTaskMapping` 只有 2 个配置项**：`RteEventRef`（哪个门铃）与 `RteImmediateRestart`（正在开门时又来门铃，是"等"还是"重新开"）。
2. 它的价值是给 RTE 一个"事件 → 任务"的落点：RTE 生成代码因此能写出准确的 `SetEvent(任务, 事件位)`，OS 再把任务从 WAITING 拉成 READY。
3. **异步 CS 把这件事放大**：一次调用要靠"server 侧 `OPERATION-INVOKED-EVENT`" + "client 侧 `ASYNC-SERVER-CALL-RETURNS-EVENT`"两次事件驱动；本工程只有前者（且都是查询操作），所以目前没有异步 CS。
4. **跨核时 `SetEvent` 不能跨核**：必须 IOC（共享内存 + spinlock）→ 跨核中断 → 对方核本地 `SetEvent`；本工程单核，不涉及。
5. 本工程最要紧的一条现状：**事件侧已接好 29 条线，任务侧还是空的** —— Os 里没有 `OsTask`，这些映射暂时"有线无人"。

---

## 9. 补充：OS 基础任务（BASIC）与扩展任务（EXTENDED）

> 第 4 章反复提到"**基本任务不能等事件**"、"**只能对扩展任务 `SetEvent`**"。本章把这个区分讲透。

### 9.1 通俗理解

| 类型 | 比喻 | 一句话 |
|---|---|---|
| **基础任务（BASIC）** | **临时工**：被叫来干一件事，干完就走（`TerminateTask`），不"坐着等" | 没有"等待"状态，不会被事件唤醒 |
| **扩展任务（EXTENDED）** | **值班员**：没活时可以"趴着睡"（`WaitEvent`），来事了一个事件就把他叫醒 | 多一个 **WAITING** 状态，可用事件位同步 |

**关键差别就一条**：**能不能"等事件"**。能等 → 必须是扩展任务；不能等 → 基础任务就够。

### 9.2 状态机的差别（最核心的一张图）

```
基础任务（BASIC）：只有 3 个状态
  SUSPENDED --ActivateTask--> READY --调度--> RUNNING
       ▲                                       │
       └──────────── TerminateTask / ChainTask ┘

扩展任务（EXTENDED）：多出 WAITING
  SUSPENDED --ActivateTask--> READY --调度--> RUNNING
       ▲                                       │ WaitEvent(mask)
       │                                       ▼
       │                                    WAITING
       │                                       │ SetEvent(本任务, mask)
       │                                       ▼
       └──────── TerminateTask / ChainTask ── READY
```

### 9.3 逐项对比

| 维度 | 基础任务（BASIC） | 扩展任务（EXTENDED） |
|---|---|---|
| **状态数** | 3（SUSPENDED / READY / RUNNING） | 4（多一个 **WAITING**） |
| **能否 `WaitEvent()`** | ❌ 不能（调用会返回错误 / 触发系统错误） | ✅ 可以，任务进入 WAITING |
| **能否作为 `SetEvent()` 的目标** | ❌ 不能（无事件位） | ✅ 可以（有事件掩码） |
| **能否 `ClearEvent` / `GetEvent`** | ❌ 不适用 | ✅ 可以 |
| **RAM 开销** | 小（只有任务控制块 + 栈） | 略大（额外的事件掩码/等待状态） |
| **结束方式** | 必须 `TerminateTask()` 或 `ChainTask()`；不能"自然返回" | 同样必须显式结束 |
| **典型用途** | 周期性主函数、初始化、一次性的短工；**本工程 ComM/Can/CanSM 的 `MainFunction` 就是典型的基础任务** | 需要睡眠等事件的：报文处理、异步 CS 的 server/client、状态机任务 |
| **实时性/确定性** | 最好（无等待、可预测） | 好，但多一层事件管理 |
| **OSEK 一致性级别** | BCC1 / BCC2（只有基础任务） | ECC1 / ECC2（含扩展任务+事件）【标准】 |

### 9.4 代码对比：同一个功能，两种写法的代价

```c
/* ============ 写法 A：基础任务（轮询式） ============ */
/* 优点：简单、无事件管理；缺点：有轮询开销，最坏延迟 = 一个周期 */
TASK(Task_BasicPeriodic)
{
    for (;;)
    {
        App_PollWork();          /* 每轮都查，即使没活 */
        (void)WaitForNextCycle();/* 或用 OS 计数器/闹钟定周期 */
    }
    /* TerminateTask(); */
}

/* ============ 写法 B：扩展任务（事件驱动） ============ */
/* 优点：没活时 WAITING，不占 CPU，唤醒延迟 = 微秒级；缺点：需要事件掩码/清除逻辑 */
TASK(Task_ExtendedEventDriven)
{
    EventMaskType ev;

    for (;;)
    {
        (void)WaitEvent(EV_WORK_PENDING);        /* 没活 → 睡（WAITING，不占 CPU） */
        (void)GetEvent(Task_ExtendedEventDriven, &ev);

        if ((ev & EV_WORK_PENDING) != 0u)
        {
            (void)ClearEvent(EV_WORK_PENDING);   /* 先清再干，避免丢事件 */
            App_DoWork();
        }
    }
}
```

**选择原则**（很实用）：

| 场景 | 选哪种 | 理由 |
|---|---|---|
| 周期主函数（Com/ComM/Can/CanSM/EcuM 的 `MainFunction`） | **基础任务** | 本来就靠周期驱动，不需要等事件；RAM 更小、时序更确定 |
| 收到报文后处理 | **扩展任务** | 靠 `SetEvent` 唤醒，没报文时不占 CPU |
| 异步 CS 的 server / client | **扩展任务** | 必须能被 `OPERATION-INVOKED-EVENT` / `ASYNC-SERVER-CALL-RETURNS-EVENT` 唤醒（见第 5 章） |
| 初始化 / 一次性任务 | **基础任务** | 干完就 `TerminateTask` |

### 9.5 与 `RteEventToTaskMapping` 的直接关系（回到本文主题）

| RTE 激活任务的方式 | 对任务类型的要求 |
|---|---|
| 用 **`SetEvent(任务, 事件位)`**（事件驱动，本工程这些映射的语义） | 目标任务**必须是扩展任务** |
| 用 **`ActivateTask(任务)`**（按激活计数排队） | 基础/扩展都可以，但受 `OsTaskActivation` 上限约束 |

> 换句话说：**你在 Os 里把这些事件映射到的任务建成"基础任务"，`SetEvent` 就会失败**（无法唤醒）。所以先想清楚“这个任务需要被事件叫醒吗”，再定任务类型。

### 9.6 常见错误与现象

| # | 错误 | 现象 |
|---|---|---|
| 1 | 在基础任务里调 `WaitEvent()` | 返回 `E_OS_ACCESS` / 触发系统错误钩子（`ErrorHook`） |
| 2 | 对基础任务 `SetEvent()` | 返回错误；或工具/生成期直接报配置错误 |
| 3 | 扩展任务忘了 `ClearEvent()` | 事件位一直为 1 → 任务反复空转（CPU 100%） |
| 4 | `OsTaskActivation = 1` 却多次 `ActivateTask()` | 激活计数溢出，返回 `E_OS_LIMIT`（事件被丢掉） |
| 5 | 用扩展任务做纯周期事 | 白白多付事件管理开销（能用基础任务就用基础任务） |
| 6 | 任务体忘了 `TerminateTask()` | 返回时报错/行为未定义（OSEK 要求显式结束） |

### 9.7 本工程现状（【工程实测】）

| 项 | 现状 |
|---|---|
| Os 中的 `OsTask` | **0 个** → 基础/扩展任务都还没建 |
| Os 中的 `OsEvent` | **0 个** → 也就没有扩展任务的事件位可配 |
| 已配置的只有 | 48 个 `OsIsr`（如 `CanIsr_0_BusOff`）+ `OsHooks` + 发布信息/内存区域 |
| 结论 | 第 9 章的选择题（哪个任务用基础、哪个用扩展）**正是本工程下一步要做的设计决策**；具体在工具里通常是“给任务配置事件（`OsEvent`）即意味着它是扩展任务”，具体参数名以工具为准 ⚠ |

> （全文止）
