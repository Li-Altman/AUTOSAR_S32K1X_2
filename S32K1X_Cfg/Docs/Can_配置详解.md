# Can 模块配置详解（DaVinci Configurator / MICROSAR Can on S32K148）

> 分析对象：`Config/ECUC/S32K1X_Cfg_Project_Can_ecuc.arxml`（`/ActiveEcuC/Can`，定义 `/MICROSAR/Can_ImxFlexcan3/Can`，`VARIANT-PRE-COMPILE`）
> 文中"【工程实测】"= 来自本工程文件的核实结论；"【标准】【推断】"= 来自 AUTOSAR 规范 / 需要你用工具核实的推断，已明确标注，**不猜测**。
> 行文顺序：先通俗 → 再原理 → 再逐项详解 → 再实测问题清单。

---

## 1. 通俗版：Can 配置到底在配什么

想象 CAN 就像一条公共广播总线。**Can 驱动（Can Driver）是"收发室"**：它只管三件事——

1. **把报文丢上总线**（Transmit）；
2. **从总线捡报文**（Receive，靠"过滤规则"决定捡哪些）；
3. **管理控制器的物理状态**（启动/停止/睡眠/唤醒/错误恢复）。

它**不关心报文里是什么内容**（那是 Com/CanIf 的事），也**不关心给谁**（那是 PduR 的事）。

于是 Can 的配置就分成四层，一层比一层具体：

```
CanGeneral                  ← 整个驱动的"总开关与默认策略"
└─ CanConfigSet             ← 一组"控制器 + 硬件对象"的集合
   ├─ CanController (CT_CAN1_a48a0788)        ← 一块 CAN 硬件控制器
   │  ├─ CanControllerBaudrateConfig          ← 这个控制器的波特率/bittiming
   │  └─ CanFilterMask                        ← 这个控制器的接收过滤掩码
   ├─ CanHardwareObject (CN_CAN1_06c72675_Tx) ← 发送用的"邮箱"(Tx HW Object)
   └─ CanHardwareObject (CN_CAN1_a2caa1f8_Rx) ← 接收用的"邮箱"(Rx HW Object)
```

**一句话理解**：`CanGeneral` 定"规矩"，`CanController` 定"物理层参数"，`CanHardwareObject` 定"用哪几个硬件邮箱发/收"。

【工程实测】本工程共 **6 个容器**（不含 `CanConfigSet` 中间层则为 5 个业务容器）、**98 个参数 + 8 条引用**：

| 容器 | 参数数 | 引用数 | 说明 |
|---|---|---|---|
| `CanGeneral` | 51 | 1（`CanCounterRef`，**空**） | 全局开关与策略 |
| `CanGeneral/CanMainFunctionRWPeriods` | 0 | 0 | 空容器（读写主函数周期的高级细分，未使用） |
| `CanConfigSet/CanController`（`CT_CAN1_a48a0788`） | 11 | 4（`CanCpuClockRef` **空**） | CAN1 控制器 |
| `…/CanControllerBaudrateConfig` | 11 | 0 | 500 kbit/s 目标 |
| `…/CanFilterMask` | 3 | 0 | 过滤掩码 |
| `…/CanHardwareObject`（`CN_CAN1_06c72675_Tx`） | 11 | 1 | 发送邮箱 |
| `…/CanHardwareObject`（`CN_CAN1_a2caa1f8_Rx`） | 11 | 2 | 接收邮箱 |

---

## 2. 原理：Can 驱动在 AUTOSAR 里的位置与工作机制

| 项 | 内容 |
|---|---|
| **目标** | 把"CAN 总线"抽象成一组与硬件无关的 API，让上层（CanIf）只跟"邮箱句柄"打交道，换芯片只换 Can 驱动配置。 |
| **用途** | 提供 `Can_Write()`（发一帧）、`Can_SetControllerMode()`（START/STOP/SLEEP/WAKEUP）、`Can_GetControllerMode()`、`Can_MainFunction_Write/Read/BusOff/Mode/Wakeup()`（轮询与确认回调）、`Can_CheckWakeup()`（唤醒校验）。 |
| **设计机制** | 1) **HOH（Hardware Object Handle）= 邮箱**：每个"硬件对象"在芯片里就是一组接收/发送缓冲区（FlexCAN 的 Message Buffer），CanIf 用 `Can_IdType` 里的 HOH 编号指定"用哪个邮箱发"。<br>2) **BASIC vs FULL**：BASIC 一个邮箱管一个 ID（硬件不做"全 CAN"过滤，靠软件/MB 过滤）；FULL 邮箱由硬件做 ID 全匹配过滤，可在**同一个 MB 组内配多个 ID**——本工程全部用 BASIC（见 §5）。<br>3) **处理方式**：每个控制器可对 Rx / Tx / BusOff / Wakeup 四类事件分别选择 `INTERRUPT`（中断驱动）或轮询（主函数驱动），决定"谁来收报文、何时确认"。<br>4) **波特率**：由"时钟源 + 预分频 + 时间段(Seg1/Seg2/PropSeg) + 采样点"共同决定，**必须与总线另一端一致**，否则一帧都收发不了。 |

---

## 3. `CanGeneral`（51 个参数，逐项）

### 3.1 标识与 API 开关

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `CanIndex` | **0** | 本 ECU 里"Can 驱动"的编号 | 多核/多实例工程里区分多个 Can 驱动实例；单实例固定 0 | 生成期决定实例数组下标与 `Can_ConfigType` 的选择；单驱动工程必须为 0。 |
| 2 | `CanChangeBaudrateApi` | **false** | 要不要"运行期换波特率"的接口 | 支持在运行时动态切波特率（如诊断切换、双速率网络） | `true`：生成 `Can_ChangeBaudrate()`，内部重新写 BTR 寄存器并需重新同步；`false`：不生成，省代码。本工程（固定 500 kbit/s）`false` 合理。 |
| 3 | `CanSetBaudrateApi` | **false** | 要不要"设置波特率配置号"的接口 | 支持在"预配置的多套波特率"之间切换 | `true`：生成 `Can_SetBaudrate()`（按 `CanControllerBaudRateConfigID` 切换）；`false`：不生成。注意与 #2 的区别：#2 是"直接给波特率"，#3 是"选预置配置"。 |
| 4 | `CanVersionInfoApi` | **false** | 要不要 `Can_GetVersionInfo()` | 诊断/产线读模块版本 | `true`：生成版本结构体与 API（占少量 ROM）；`false`：不生成。建议与全工程其它模块**统一**。 |

### 3.2 主函数周期与超时（决定"多久处理一次"）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 5 | `CanMainFunctionModePeriod` | **0.01 s** | `Can_MainFunction_Mode()` 被调用的周期 | 轮询"控制器模式切换是否完成"（START/STOP 的确认） | 该值与 Os 里该主函数的**实际调度周期必须一致**，否则模式确认延迟/抖动与预期不符。10 ms 为常见默认。 |
| 6 | `CanMainFunctionBusoffPeriod` | **0.01 s** | `Can_MainFunction_BusOff()` 周期 | 轮询 Bus-Off 事件处理（恢复流程） | 与 #5 同理，**必须与 Os 调度周期一致**。本工程 BusOff 处理选了 `INTERRUPT`（见 §3.5），此周期实际用于"慢速兜底轮询"。 |
| 7 | `CanMainFunctionWakeupPeriod` | **0.01 s** | `Can_MainFunction_Wakeup()` 周期 | 轮询唤醒事件 | 本工程 `CanWakeupSupport=false`，该周期当前**无实际作用**。 |
| 8 | `CanTimeoutDuration` | **0.01 s** | 发送/请求的"超时门限" | 超过该时间仍未完成的操作被判定超时（报 DET/放弃） | 典型用于 `Can_Write()` 无可用邮箱时的忙等/超时判定与内部状态清理。1 个主函数周期（10 ms）是常见取值。 |
| — | `CanMainFunctionRWPeriods` | （空容器） | 读写主函数周期的"细分配置" | 本版本驱动允许把 Read/Write 主函数周期做成子容器参数化 | 【工程实测】该容器**存在但 0 个参数**；说明读写周期沿用默认或使用别处的调度配置。 |

### 3.3 开发期错误检测与安全检查

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 9 | `CanDevErrorDetection` | **true** | "开发期自检"总开关 | 参数/状态检查（NULL 指针、非法 HOH、未初始化调用）→ `Det_ReportError` | `true`：检查代码编入，调试期能快速定位误用；`false`：省 ROM/指令，**量产常关**。本工程 Det 已配置，`true` 合理。 |
| 10 | `CanSafeBswChecks` | **false** | "安全域"的额外 BSW 检查 | 功能安全场景下对安全相关输入做冗余检查 | `true`：插入安全相关断言/冗余校验（付 ROM/CPU）；`false`：不生成。本工程非安全项目，`false` 合理。 |
| 11 | `CanGetStatus` | **false** | 要不要"读控制器状态"的接口 | 上层查询当前控制器状态/错误计数 | `true`：生成状态查询 API 与计数数组；`false`：不生成。调试 CAN 错误（TEC/REC）时有用，量产可关。 |

### 3.4 硬件能力声明（决定"哪些类型可以用"）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 12 | `CanRxBasicCANSupport` | **true** | 支持"基本 CAN 接收邮箱" | 声明驱动要处理 BASIC 类型 RX 硬件对象 | 必须与 `CanHardwareObject/CanHandleType=BASIC` 匹配。【工程实测】两个硬件对象都是 `BASIC`，**此项 true 一致**。若置 false 而配置里仍有 BASIC 对象，通常会配置校验失败。 |
| 13 | `CanRxFullCANSupport` | **false** | 支持"全 CAN(FULLCAN) 接收邮箱" | 硬件级 ID 全匹配过滤（一个 MB 组多个 ID），省 CPU、适合大量周期报文 | `true`：生成 FULLCAN 处理路径与查找表；`false`：不生成。本工程两个对象均 BASIC → `false` **正确**。 |
| 14 | `CanTxFullCANSupport` | **false** | 支持"全 CAN 发送邮箱" | 硬件直发（无需软件填 MB 组） | 同上，本工程不用 → `false` 正确。 |
| 15 | `CanMultiplexedTransmission` | **false** | 允许"一帧按多路复用信号发"（CAN FD/multiplexed Tx） | 支持把多个逻辑帧复用到同一硬件对象 | `true`：生成多路复用发送逻辑；`false`：普通一发一邮箱。本工程 `CanObjectMultiplexedTransmission=false` → `false` 一致。 |
| 16 | `CanRxQueue` | **false** | 要不要"接收软件队列" | 中断收到报文先入软件队列，再由主函数慢慢取，降低 ISR 时长/防丢帧 | `true`：生成队列数据结构与入队/出队逻辑（占 RAM，`CanRxQueueSize` 生效）；`false`：报文直接回调 CanIf（最快，但 ISR 内处理多）。本工程 `false`，故 `CanRxQueueSize=10` **当前无效**（留着无害，将来开队列即生效）。 |
| 17 | `CanRxQueueSize` | **10** | 接收软件队列深度 | 队列模式下不丢帧的缓冲能力 | 仅在 #16 为 `true` 时生效；深度越大抗突发能力越强、RAM 越大。 |
| 18 | `CanSupportMixedID` | **false** | 允许"标准帧与扩展帧混用" | 驱动需要同时处理 11 位与 29 位 ID 的匹配/过滤逻辑 | `true`：生成混合 ID 处理代码；`false`：只按单一 ID 类型处理。本工程两个对象都是 `STANDARD` → `false` 合理。若将来加扩展帧报文（如 J1939）需改 true。 |
| 19 | `CanMultipleBasicCANObjects` | **false** | 一个 BASIC 对象能否"承载多个接收 ID" | 允许一个 BASIC 接收对象里配多条 ID（多对一） | `true`：生成按对象多 ID 匹配的逻辑；`false`：一对象一 ID。本工程两对象各 1 个 ID → `false` 一致。 |
| 20 | `CanMultipleBasicCANTxObjects` | **false** | 一个 BASIC 发送对象能否"承载多个发送 PDU" | 多 PDU 共用同一发送邮箱（需排队） | `true`：生成发送排队逻辑；`false`：一对一。本工程 `false`。 |
| 21 | `CanMaxRxDataLen` | **8** | 接收最大数据长度（字节） | 决定接收缓冲区/RAM 布局 | 经典 CAN 上限 8；`CanFdSupport=NONE` 时必须 ≤8。【工程实测】=8，**自洽**。 |
| 22 | `CanMaxTxDataLen` | **8** | 发送最大数据长度（字节） | 同上 | 同上，=8 **自洽**。 |

### 3.5 中断/轮询/取消机制（驱动"怎么干活"）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 23 | `CanInterruptCategory` | **CATEGORY2** | CAN 中断服务程序属于哪一类 OS ISR | `CATEGORY1`：不进 OS、可打断一切、自己管理中断使能；`CATEGORY2`：由 OS 管理、可调用 OS 服务（`Category 2` ISR） | `CATEGORY2` 是带 OS 工程的标准选择，ISR 中可调用 `OsIf`/CanIf 回调但不能阻塞。<br>⚠ 该枚举另一取值（Category 1）名称需查 BSWMD；此处仅说明两类语义差异。 |
| 24 | `CanInterruptLock` | **DRIVER** | 临界区保护由谁负责 | `DRIVER`：由 Can 驱动自己开关中断/加锁保护共享数据；`OS`（另一类）：由 OS 提供保护（如 `SuspendAllInterrupts` 由 OS 层实现） | 语义：决定生成代码里临界区用哪套原语。本工程取 `DRIVER`，意味着 Can 驱动内部自行保护邮箱/状态数据。<br>⚠ 该枚举的完整取值集合需查 BSWMD，此处只解释 `DRIVER` 的含义与"另一类=由 OS 保护"的差异。 |
| 25 | `CanUseOsInterruptControl` | **true** | 中断使能/禁止是否通过 OS 接口 | `true`：调用 `OsIf`/`EnableInterrupts` 类 OS 服务控制 CAN 中断；`false`：直接操作 NVIC 寄存器 | 有 OS 的工程应 `true`（与 `CanInterruptCategory=CATEGORY2` 配套，保证 OS 感知中断状态）。【工程实测】=true，**与 CATEGORY2 自洽**。 |
| 26 | `CanUseNestedCANInterrupts` | **false** | CAN 中断是否允许嵌套 | `true`：高优先级 CAN 中断可打断低优先级（响应更实时、栈更深、更复杂）；`false`：不允许嵌套 | 同一时间只处理一个 CAN 中断，逻辑简单、栈占用小。本工程 `false`。 |
| 27 | `CanHwProcessing`（**在硬件对象上**） | false / false | 每个邮箱是否"硬件处理" | 见 §4.5（属硬件对象参数，此处仅提示它是"逐对象"维度） | — |
| 28 | `CanHardwareCancellation` | **false** | TX 取消是否用硬件机制 | 支持硬件级"取消未发出的报文" | `true`：调用 FlexCAN 的 abort 机制立即取消；`false`：只能等发送完成或软件丢弃。 |
| 29 | `CanIdenticalIdCancellation` | **false** | 取消时是否允许取消"相同 ID 的待发帧" | 队列里同 ID 多帧时，一并取消 | `true`：扩大取消匹配范围；`false`：只取消指定那一个。 |
| 30 | `CanHardwareCancelByAppl` | **false** | 是否允许**应用**直接调硬件取消 | 让上层在紧急情况（如诊断要求）直接中止发送 | `true`：暴露取消 API；`false`：只能由驱动内部取消。 |
| 31 | `CanIndividualProcessing` | **false** | 每帧是否单独走一遍处理（不批量） | `true`：每个 PDU 单独处理（可精细打时间戳/优先级）；`false`：批量处理、更快 | 影响主函数处理循环的生成形态。本工程 `false`（批量，效率优先）。 |
| 32 | `CanGenericConfirmation` | **false** | 是否生成"通用发送确认"通路 | `true`：发送完成的确认走统一回调；`false`：按常规 CanIf 确认 | 与上层确认接口形态有关，本工程用默认 `false`。 |
| 33 | `CanGenericPrecopy` / `CanGenericPreTransmit` | **false / false** | 发送前是否"预拷贝/预处理"数据 | `true`：把待发数据先拷到内部缓冲或做预处理钩子（可避免调用者提前改数据）；`false`：直接使用上层提供的缓冲 | `false` 省 RAM 与一次拷贝，代价是要求上层在确认前不要改写缓冲区。 |
| 34 | `CanSecureTempBuffer` | **false** | 是否使用"受保护的临时缓冲" | `true`：发送用受保护的临时缓冲（防数据被并发破坏，付 RAM+拷贝） | `false`：直接使用调用者缓冲（省资源）。 |
| 35 | `CanHardwareLoopCheck` | **true** | 是否启用"硬件回环自检" | `true`：初始化后做一次内部回环检查（验证控制器可正常收发，及早发现硬件/时钟问题）；`false`：跳过以加快启动 | 【工程实测】=true，属"多花几微秒换可靠性"的保守选择，合理。 |

### 3.6 时钟、唤醒、睡眠与特殊模式

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 36 | `CanWakeupSupport` | **false** | 是否支持"总线唤醒" | `true`：睡眠时监听总线活动并可唤醒 ECU（需 MCU 低功耗配合） | `false`：不生成唤醒相关代码。⚠【工程实测】**控制器上 `CanWakeupSupport=false`，但 `CanWakeupProcessing=INTERRUPT`、且 `CanWakeupSourceRef` 已指向 EcuM 容器** —— 语义上不一致，见 §5 问题清单。 |
| 37 | `CanSleepModeSelection` | **DISABLE_MODE** | 进入睡眠用哪种方式 | `DISABLE_MODE`：通过"禁止控制器"进入低功耗；另一类为专用低功耗/睡眠模式（如 FlexCAN 的 doze/stop 模式） | 取 `DISABLE_MODE` 表示不依赖芯片专有睡眠模式，靠 `Can_SetControllerMode(CAN_CS_SLEEP)` 走标准流程。⚠ 完整取值集合需查 BSWMD。 |
| 38 | `CanSilentModeSupport` | **false** | 是否支持"只听不发"（Listen-Only） | `true`：可进入 SILENT 模式（只听总线，用于自测/监控，不影响总线） | `false`：不生成 SILENT 处理路径 → 上层无法把控制器切到 CAN_CS_SILENT 的静默行为。**做总线监听/自测时需要 true**。 |
| 39 | `CanMirrorModeSupport` | **false** | 是否支持镜像模式 | 把发出的帧同时回显（自测/网关镜像） | `false`：不生成。 |
| 40 | `CanFdSupport` | **NONE** | 是否支持 CAN FD | `NONE`：经典 CAN；另可取 CAN FD 相关档位（如 FD 使能/FD 容错） | `NONE` 时数据长度上限 8、无 BRS/ESI 处理，与 `CanMaxTxDataLen=8`、DBC（经典 CAN）**自洽**。⚠ 完整取值集合需查 BSWMD。 |
| 41 | `CanTASDEnable` | **false** | 是否启用 TAS（时间感知调度）/相关扩展 | 面向车载以太/新标准的时间触发发送（配合 `CanTASDValue`） | `false`：不生成，`CanTASDValue=16` 无效参数。本工程经典 CAN → `false` 正确。 |
| 42 | `CanRuntimeMeasurementSupport` | **false** | 是否支持运行期时间测量 | 在代码中埋点测量 API 执行时间（性能分析） | `true`：插入时间戳/计数代码（付开销）；`false`：不生成。 |
| 43 | `CanEnableGlitchFilter` | **false** | 是否启用"毛刺滤波" | 过滤总线上过窄的干扰脉冲 | `false`：不过滤；控制器上的 `CanChannelGlitchFilter=127` 是滤波参数寄存器值，仅在开启滤波时生效。 |

### 3.7 代码生成与内核相关

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 44 | `CanHardwareHandleType` | **UINT8** | 邮箱句柄用什么整数类型表示 | 决定 HOH 变量宽度：对象少用 `UINT8` 省 RAM/指令，对象多需 `UINT16` | 【工程实测】本工程只有 2 个硬件对象 → `UINT8` 足够。⚠ 枚举另一取值应为 `UINT16` 一类，字面量需查 BSWMD。 |
| 45 | `CanOptimizeOneController` | **true** | "只有一个控制器"的特化优化 | `true`：生成为单控制器优化的精简代码（去掉控制器循环/查表）；`false`：生成通用多控制器代码 | 【工程实测】本工程只有 1 个控制器 → `true` 合理，省代码与执行时间。**将来加第 2 个 CAN 必须改为 false**，否则生成代码只处理第一个控制器。 |
| 46 | `CanRamCheck` | **None** | 是否对驱动的 RAM 数据做校验 | `None`：不做；另可取校验算法/模式 | `None`：不生成校验代码。安全项目可开启（周期性校验内部数据结构）。⚠ 完整取值集合需查 BSWMD。 |
| 47 | `CanOverrunNotification` | **DET** | 接收溢出（overrun）往哪报 | `DET`：溢出时调 `Det_ReportRuntimeError`；另可配置为不报/走别的通路 | `DET` 是调试期最直观的选择（能定位丢帧）。量产若嫌频繁可改为不报。⚠ 完整取值集合需查 BSWMD。 |
| 48 | `CanReinitStart` | **false** | 是否允许"重新初始化并启动" | `true`：支持 `Can_Init` 后自动/受限重入启动流程（用于故障恢复） | `false`：标准"仅初始化一次"，重初始化需走完整流程。 |
| 49 | `CanUsePeripheralAccessApi` | **false** | 是否通过"外设访问层"（MCAL 的 `PeripheralAccessApi`）访问寄存器 | `true`：寄存器访问走统一封装层（便于安全/仿真/多核）；`false`：直接寄存器访问（更快） | `false` 性能优先。多核/安全分区项目常要求 `true`。 |
| 50 | `CanWorkaroundERR005829Enable` | **false** | 是否启用某个芯片勘误规避 | 针对特定芯片 errata 的补丁代码 | `false`：不生成补丁。⚠ 该 errata 编号属于 NXP/驱动的已知问题表，**本工程内无资料可核实其是否适用于 S32K148**，需查该 MCAL 版本的 Release Note。 |
| 51 | `CanCoreSelection` | **Cortex_A9** | 目标 CPU 内核（影响中断/缓存屏障代码生成） | 让驱动为对应内核生成正确的内存屏障/缓存操作 | ⚠【工程实测】**本工程派生为 S32K148（Cortex-M4F），但此项为 `Cortex_A9`** —— 很可能是从 i.MX 移植模板继承的默认值，存在生成错误代码的风险，见 §5。 |

### 3.8 `CanGeneral` 上的引用与子容器

| 项 | 当前状态 | 含义 / 目标 | 原理与影响 |
|---|---|---|---|
| `CanCounterRef` | 【工程实测】**只有 DEFINITION-REF，没有 VALUE-REF（未选择）** | 指向用于"时间戳/计数器"的计数器对象（Vector 运行期计数框架） | 未选择 → 不生成对应计数逻辑。若 BSWMD 中该引用下界为 0，则合法；若为 1，则会产生校验错误。⚠ 需在工具中查看该引用是否标红确认。 |
| `CanMainFunctionRWPeriods` | 【工程实测】**空容器（0 参数）** | 用于细分读写主函数周期的子容器 | 空表示沿用默认/由别处调度决定，本身不产生配置开销。 |

---

## 4. `CanConfigSet`：控制器与硬件对象

### 4.1 结构与命名规则

【工程实测】`CanConfigSet` 下有 3 个容器：1 个 `CanController` + 2 个 `CanHardwareObject`。

| 容器名 | 类型 | 命名含义 |
|---|---|---|
| `CT_CAN1_a48a0788` | `CanController` | `CT_` = Controller，`CAN1` = 网络/通道名，后缀是 DaVinci 由系统描述生成的哈希 |
| `CN_CAN1_06c72675_Tx` | `CanHardwareObject` | `CN_` = 硬件对象（邮箱），`_Tx` 表示发送用 |
| `CN_CAN1_a2caa1f8_Rx` | `CanHardwareObject` | 接收用邮箱 |

> 注意：**这些名字被 CanIf 直接引用**，改名会导致 CanIf 引用失效。【工程实测】`CanIf` 配置中确实引用了 `…/CN_CAN1_06c72675_Tx`、`…/CN_CAN1_a2caa1f8_Rx`、`…/CT_CAN1_a48a0788` → **不要手工改名**。

### 4.2 `CanController`（11 个参数 + 4 条引用）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `CanControllerActivation` | **true** | 这个控制器是否参与编译/初始化 | `true`：生成并初始化该控制器；`false`：不生成（保留配置但不启用） | 关掉后该控制器完全不工作，CanIf 引用也会失效。 |
| 2 | `CanControllerId` | **0** | 控制器在驱动内的逻辑 ID | 上层用这个 ID 指定"对哪个控制器操作"（如 `Can_SetControllerMode`） | 必须与 CanIf 的 `CanIfCtrlId` 映射一致，且连续从 0 开始。 |
| 3 | `CanBaseAddress` | **FlexCAN_0** | 芯片上具体是哪个 CAN 外设 | 告诉驱动绑定 FlexCAN0（S32K148 有多个 FlexCAN 实例） | 该值由 MCAL 的芯片派生数据限定，改它等于换硬件实例。 |
| 4 | `CanControllerBaseAddress` | **1073889280 = 0x4002_4000** | 该外设的寄存器基地址 | 生成期把基地址写进寄存器访问宏 | 【工程实测】0x40024000 是 S32K148 上 FlexCAN0 的典型基地址（与 `CanBaseAddress=FlexCAN_0` 自洽）。**不要手改**——通常由 `CanBaseAddress` 联动。 |
| 5 | `CanBusoffProcessing` | **INTERRUPT** | Bus-Off（总线严重错误）如何处理 | 目标：尽快做恢复（重新启动控制器）。`INTERRUPT`：Bus-Off 事件用中断立即通知；另一类 `POLLING`：靠 `Can_MainFunction_BusOff` 周期轮询 | `INTERRUPT` 响应快，但 ISR 内只做最小动作，真正恢复在主函数完成；`POLLING` 省中断但延迟到一个主函数周期（本工程 10 ms）。 |
| 6 | `CanRxProcessing` | **INTERRUPT** | 收报文怎么处理 | `INTERRUPT`：收到帧立即进 ISR → 回调 CanIf（低延迟）；`POLLING`：主函数 `Can_MainFunction_Read` 里取 | `INTERRUPT` 延迟最低，但 ISR 里做太多会拉长中断时间；`POLLING` 平滑但延迟不定（≤1 个周期）。 |
| 7 | `CanTxProcessing` | **INTERRUPT** | 发送完成怎么确认 | `INTERRUPT`：发完立即中断确认（及时释放邮箱）；`POLLING`：主函数 `Can_MainFunction_Write` 轮询确认 | 发送确认慢会占住邮箱、影响后续发送。 |
| 8 | `CanWakeupProcessing` | **INTERRUPT** | 唤醒事件怎么处理 | 与上面同构；本工程 `CanWakeupSupport=false` → 无实际作用 | ⚠ 与 #9 语义冲突，见 §5。 |
| 9 | `CanWakeupSupport` | **false** | 该控制器是否支持总线唤醒 | `true`：睡眠时使能唤醒检测；`false`：不使能 | 本工程 false。 |
| 10 | `CanWakeupSourceId` | **0** | 唤醒源编号（对应 EcuM 的唤醒源） | 唤醒时用于告知 EcuM"是谁唤醒的" | 与 `CanWakeupSourceRef` 指向的 EcuM 容器 ID 对应；`CanWakeupSupport=false` 时无作用。 |
| 11 | `CanChannelGlitchFilter` | **127** | 通道毛刺滤波参数 | 滤波强度（寄存器值） | 仅当 `CanEnableGlitchFilter=true` 时生效；当前总开关为 `false` → **无效参数**。 |

**`CanController` 上的 4 条引用**

| 引用 | 当前值 | 作用 / 说明 |
|---|---|---|
| `CanControllerDefaultBaudrate` | → `…/CanControllerBaudrateConfig` | 上电默认使用的波特率配置（见 §4.3）。缺失会无法初始化波特率。 |
| `CanControllerSystemRef` | → `/ECU/BCM/CT_CAN1`（`CAN-COMMUNICATION-CONTROLLER`） | 指回**系统描述**里的通信控制器，用于与 DBC/系统提取对齐（ECU 名 = `BCM`）。这解释了容器名里的 `CAN1`。 |
| `CanWakeupSourceRef` | → `/ActiveEcuC/EcuM/…/CN_CAN1_06c72675` | 指向 EcuM 的唤醒源定义。⚠ 与 `CanWakeupSupport=false` 语义不一致（见 §5）。 |
| `CanCpuClockRef` | 【工程实测】**空（无 VALUE-REF）** | 应指向 `Mcu` 的时钟参考点，供驱动计算 bittiming。为空时，驱动的时钟来源只能依赖 `CanClockSelection` 的固定选择。⚠ 见 §5。 |

### 4.3 `CanControllerBaudrateConfig`（11 个参数）—— 波特率

**先讲原理**：CAN 一位（bit）被切成若干"时间份额 tq"，一位 = `1(Sync) + PropSeg + Seg1 + Seg2` 个 tq；`tq 时长 = 1 / (CAN 时钟 / 预分频)`；采样点在第 `1+PropSeg+Seg1` 个 tq 处。**目标**：让"标称波特率、采样点、SJW"与实际总线上其它节点一致。

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `CanControllerBaudRate` | **500** | 目标波特率 | 标称 500 kbit/s（与 `Config/System/Communication.arxml` 里 Cluster `CAN1` 的 `<BAUDRATE>500000` 一致） | 该值常作为"意图/校验值"；真正生效的是下面几个分频/段参数。⚠【工程实测】与下面的段参数组合**算不出 500 kbit/s**，见 §5。 |
| 2 | `CanControllerBaudRateConfigID` | **0** | 该波特率配置的编号 | 供 `Can_SetBaudrate()` 选择（多套波特率时用） | 单套配置固定 0。 |
| 3 | `CanControllerPropSeg` | **5** | 传播段（补偿总线/收发器延迟） | 让采样点落在合适位置，容忍线缆延迟 | 段长越长越能容忍长线/多节点，但采样点前移空间变小。 |
| 4 | `CanControllerSeg1` | **2** | 相位段 1（采样点之前） | 与 PropSeg 一起决定采样点位置 | 影响采样点百分比（采样点 = (1+PropSeg+Seg1)/总 tq）。 |
| 5 | `CanControllerSeg2` | **2** | 相位段 2（采样点之后） | 吸收振荡器容差与相位误差 | Seg2 ≥ 信息处理时间，且 ≥ SJW。 |
| 6 | `CanControllerSyncJumpWidth` | **1** | SJW（重同步跳宽） | 允许每 bit 补偿的最大 tq 数，抗抖动 | 值越大容错越强，但过大易误同步；常见 1~4。 |
| 7 | `CanBaudratePrescaler` | **2** | 预分频 | 决定 tq 时长 = 1/(时钟/预分频) | 预分频越小→tq 越细→可选位长粒度越细。取值必须与时钟配合整出目标速率。 |
| 8 | `CanBaudrateClock` | **1** | 该波特率用哪个"波特率时钟条目" | 多时钟源/多速率表时用于索引 | 单套配置通常为 1（或 0），与 `CanClockSelection` 配套。 |
| 9 | `CanClockSelection` | **OscillatorClock** | CAN 模块的时钟源 | 选择用外部晶振（SOSC）给 FlexCAN 供时钟 | 【工程实测】`Mcu` 中 `McuSOSCFrequency=8000000`（8 MHz，`SOSCDiv1=8MHz`、`SOSCDiv2=4MHz`、`McuSOSCEnable=true`）。选 `OscillatorClock` 即用晶振时钟——好处是与系统 PLL 无关、抖动小、**深度睡眠时仍可工作**（做唤醒必须用它）。<br>另一类取值为"外设/总线时钟"一类（跟随系统时钟，依赖 PLL 稳定性）。⚠ 完整取值集合需查 BSWMD。 |
| 10 | `CanSamplingMode` | **OneSample** | 单次采样还是三次采样 | `OneSample`：位中间采 1 次（高速时的标准做法）；`ThreeSample`：采 3 次取多数（抗噪更好，但只在低速率可用且占用更多 tq） | 500 kbit/s 用 `OneSample` 是常规选择；速率 ≤125 kbit/s 时才建议三次采样。 |
| 11 | `CanTASDValue` | **16** | TAS 相关参数 | 仅在 `CanTASDEnable=true` 时有意义 | 本工程 TAS 关闭 → **无效参数**。 |

**波特率验算（重要，见 §5 问题 P2）**

已知：`SOSC = 8 MHz`（`SOSCFrequency`），`SOSCDiv2 = 4 MHz`。

- 若 CAN 时钟取 **SOSC 8 MHz**、预分频 2 → tq 时钟 4 MHz → tq = 250 ns；位长 tq 数 = 1+5+2+2 = **10** → 位时间 2.5 µs → **400 kbit/s**（≠500）
- 若 CAN 时钟取 **SOSCDiv2 4 MHz**、预分频 2 → tq 时钟 2 MHz → tq = 500 ns；10 tq → 5 µs → **200 kbit/s**（≠500）
- 若把段参数理解为"寄存器原始值（每段实际 = 值+1）"，则 13 tq → 更低。

三种解释都得不出 500 kbit/s，且要得到 500 kbit/s，8 MHz 时钟下 10 tq 需要预分频 1.6（非整数）。**结论：这组参数与标称 500 kbit/s 高度疑似不自洽**，需用工具的波特率计算器重算（见 §5 建议操作）。

> ⚠ 说明：最终以此 MCAL 驱动对参数的解释为准；工程内**没有** MCAL 的 BSWMD/文档（在外部 SIP），故我不能断言驱动内部到底用哪种解释——但三种常见解释都不等于 500 kbit/s，因此"需要核对"这个结论是站得住的。

### 4.4 `CanFilterMask`（3 个参数）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `CanFilterMaskValue` | **0** | 过滤"掩码"：哪些位需要比较 | 位为 1 表示该位必须匹配，为 0 表示"任意"（不关心） | 掩码 = 0 → **所有位都不比较** → 收下总线上**所有**帧。这通常是"单接收邮箱做全收"的默认配置，代价是 CPU 与带宽浪费。 |
| 2 | `CanFilterCodeValue` | **0** | 过滤"比较值" | 与掩码配合：`(帧ID & Mask) == (Code & Mask)` 才接收 | Code=0 且 Mask=0 → 恒真，等价于全收。 |
| 3 | `IsLocked` | **false** | 该过滤配置是否"锁定"（不可在运行期修改） | `true`：生成后不允许动态改（安全/确定性）；`false`：允许运行期重配 | `false` 便于调试期改过滤；量产常锁 `true` 防误改。 |

**机制补充**：FlexCAN 的过滤是"MB 级"的——每个接收 MB 有 ID + 掩码。本工程只有 1 个接收 MB，掩码 0 → 该 MB 接收全部帧，再由软件（驱动/CanIf）按 ID 分拣。

### 4.5 `CanHardwareObject`（每个 11 个参数 + 引用）

两个对象（Tx / Rx）参数结构相同，仅取值不同：

| # | 参数 | Tx 对象值 | Rx 对象值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|---|
| 1 | `CanHandleType` | **BASIC** | **BASIC** | 邮箱是"基本 CAN"还是"全 CAN" | `BASIC`：软件填 ID/数据，硬件按 MB 的 ID+掩码过滤，一个对象 1 个 ID；`FULL`：硬件全匹配、可一 MB 组多 ID、CPU 负担低 | 选 `BASIC` 与 `CanRxBasicCANSupport=true`、`CanRx/TxFullCANSupport=false` **自洽**。报文少、需软件灵活处理时用 BASIC；周期报文多时用 FULL 更省 CPU。 |
| 2 | `CanObjectType` | **TRANSMIT** | **RECEIVE** | 这个邮箱是发还是收 | 决定生成发送路径还是接收路径 | 同一个控制器必须至少有一个 Tx 与一个 Rx 才能双向通信。 |
| 3 | `CanIdType` | **STANDARD** | **STANDARD** | 帧 ID 是 11 位标准帧还是 29 位扩展帧 | 决定匹配位宽与寄存器配置 | 与 `CanSupportMixedID=false` **自洽**。DBC 里 `LCU1_1`(0x123)、`BCM1_1`(0x456) 均为 11 位 → 正确。 |
| 4 | `CanIdValue` | **0** | **0** | 邮箱的 ID 值 | 接收时参与过滤；发送时作为默认/过滤用 ID | Tx 对象的 ID 通常由上层 PDU 决定（此项多为占位）；Rx 对象 ID=0 且掩码=0 → 相当于"全收"。**注意**：若将来把掩码改成非 0，则 `CanIdValue` 必须同时改成目标 ID，否则收不到。 |
| 5 | `CanObjectId` | **0** | **1** | 对象在驱动内的逻辑编号 | 上层/CanIf 用它（结合 HOH）定位对象 | 需唯一且连续；【工程实测】0 与 1，正确。 |
| 6 | `CanHwProcessing` | **false** | **false** | 该对象是否使用"硬件处理" | `true`：由硬件自动完成某些处理（如自动应答/自动重发/时间戳），减少软件 | `false`：全部由软件处理，行为可预测、易调试。 |
| 7 | `CanObjectHwSize` | **1** | **1** | 这个对象占用几个连续硬件 MB | `FULL` 类型或需要 FIFO 时 >1（一组 MB 承载同功能） | `1` = 单 MB。BASIC + 单 MB 是最小配置。 |
| 8 | `CanObjectHwHandle` | **8** | **0** | 起始硬件 MB 索引 | 直接对应 FlexCAN 的 MB 编号（芯片资源分配） | Tx 用 MB8、Rx 用 MB0。**必须与实际硬件资源规划一致，且各对象不得重叠**。 |
| 9 | `CanMaxDataLen` | **8** | **8** | 该对象最大数据长度 | 决定该邮箱的 DLC 上限与缓冲大小 | 经典 CAN ≤8；与 `CanMaxRxDataLen/TxDataLen=8` 一致。 |
| 10 | `CanFdPaddingValue` | **0** | **0** | FD 帧填充字节值 | 仅 FD 时用于填充未用字节 | `CanFdSupport=NONE` → **无效参数**。 |
| 11 | `CanObjectMultiplexedTransmission` | **false** | **false** | 该对象是否多路复用发送 | 与 `CanMultiplexedTransmission` 配套 | `false` 一致。 |

**引用**

| 引用 | Tx 对象 | Rx 对象 | 作用 |
|---|---|---|---|
| `CanControllerRef` | → `CT_CAN1_a48a0788` | → `CT_CAN1_a48a0788` | 该邮箱属于哪个控制器（必须配，否则邮箱无归属） |
| `CanFilterMaskRef` | 无 | → `…/CT_CAN1_a48a0788/CanFilterMask` | 接收对象使用的过滤掩码配置 |

---

## 5. 【工程实测】发现的问题清单（按影响排序）

| # | 级别 | 发现 | 依据 | 影响 | 建议 |
|---|---|---|---|---|---|
| **P1** | 🔴 严重 | **Port 中没有配置任何 CAN 引脚** | `S32K1X_Cfg_Project_Port_ecuc.arxml` 中引脚只有 `PortPin_PTE20`、`PortPin_PTE21`（Dio 用）+ JTAG 组（`PTA4/PTA5/PTA10/PTC4/PTC5`），**没有任何 CAN TX/RX 引脚的复用功能配置** | FlexCAN0 外设被初始化和使能，但引脚仍是 GPIO/默认态 → **总线上发不出也收不到任何帧**（回环自检 `CanHardwareLoopCheck=true` 甚至可能因此失败或误通过） | 在 Port 中为 CAN0 的 TX/RX 引脚配置对应 ALT 复用功能与方向/驱动强度，再生成代码 |
| **P2** | 🔴 严重 | **波特率参数组合算不出 500 kbit/s** | `CanControllerBaudRate=500`，但 `Prescaler=2`、`PropSeg=5/Seg1=2/Seg2=2`、`ClockSelection=OscillatorClock`，而 `Mcu.McuSOSCFrequency=8 MHz`（Div2=4 MHz）。按三种常见解释分别得 ≈400k / ≈200k / 更低 | 与总线上其它节点速率不一致 → 持续错误帧、Bus-Off | 用工具的波特率计算器，以"时钟=8 MHz（或 SOSCDiv2=4 MHz）、目标 500 kbit/s、采样点 75~80%"反算 Prescaler 与三段值并回填；同时确认 Os 中主函数周期与 `CanMainFunction*Period` 一致 |
| **P3** | 🟠 中 | `CanCoreSelection = Cortex_A9` 与 S32K148（Cortex-M4F）不符 | `.dpa` 中 `Derivative=S32K148`；该 Can 驱动定义为 i.MX 家族通用集（`Can_ImxFlexcan3`） | 可能生成面向 A9 的内存屏障/缓存操作代码，在 M4 上无效或引入风险 | 改为与该派生匹配的内核选项（在工具下拉中选 S32K148 对应项），或确认该参数对本 MCAL 版本无实际影响（查 Release Note） |
| **P4** | 🟠 中 | 两条**空引用**：`CanGeneral/CanCounterRef`、`CanController/CanCpuClockRef` 只有定义无目标 | 两个 `ECUC-REFERENCE-VALUE` 中均无 `VALUE-REF` | 若 BSWMD 中下界为 1 → 配置校验报错/生成异常；若为 0 → 合法但驱动拿不到时钟参考点，bittiming 只能依赖固定 `CanClockSelection` | 在工具中查看这两项是否标红；给 `CanCpuClockRef` 指向 Mcu 的时钟参考点更稳妥 |
| **P5** | 🟡 低 | 唤醒相关配置**语义自相矛盾** | `CanGeneral/CanWakeupSupport=false`、`CanController/CanWakeupSupport=false`，但 `CanWakeupProcessing=INTERRUPT` 且 `CanWakeupSourceRef` 已指向 `EcuM/…/CN_CAN1_06c72675`、`CanWakeupSourceId=0` | 生成的多余唤醒路径不会触发；若将来打开唤醒，需同时补 MCU 低功耗与 EcuM 唤醒源配置 | 明确"是否要 CAN 唤醒"：不要 → 把 `CanWakeupProcessing`/`CanWakeupSourceRef` 留空或保持无害；要 → 三个开关一起打开并配 EcuM/低功耗 |
| **P6** | 🟡 低 | 多个**无效参数**（父开关关闭） | `CanRxQueueSize=10`（`CanRxQueue=false`）、`CanChannelGlitchFilter=127`（`CanEnableGlitchFilter=false`）、`CanTASDValue=16`（`CanTASDEnable=false`）、`CanFdPaddingValue=0`（`CanFdSupport=NONE`） | 无功能影响，但会让人误以为功能已生效 | 保持即可，但读配置时要知道它们不生效；若开启父开关，记得复查这些值 |
| **P7** | 🟡 低 | 接收过滤为"全收" | `CanFilterMaskValue=0`、`CanFilterCodeValue=0`、单一 Rx MB | 所有总线帧都进 ECU，CPU 负担与误收风险增加 | 报文少时无妨；报文多了应把掩码设为实际关心的位、并在 CanIf 层做 ID 分拣（本工程 DBC 只有 2 帧，可接受） |
| ✅ | 一致项 | `CanRxBasicCANSupport=true` 与两个对象 `BASIC` 匹配；`CanMaxRx/TxDataLen=8` 与 `CanFdSupport=NONE` 匹配；`CanUseOsInterruptControl=true` 与 `CanInterruptCategory=CATEGORY2` 匹配；`CanOptimizeOneController=true` 与"只有 1 个控制器"匹配；`CanSupportMixedID=false` 与两个对象 `STANDARD` 匹配；`CanControllerBaseAddress=0x40024000` 与 `CanBaseAddress=FlexCAN_0` 匹配；`CanControllerBaudRate=500` 与系统描述中 Cluster `BAUDRATE=500000` 匹配 | — | — | 这些不需要改动 |

---

## 6. 枚举型参数：取值含义一览（含"完整取值集合"的说明）

| 参数 | 本工程取值 | 本工程取值的含义 | 其它取值（语义） | 完整字面量可否在工程内核实 |
|---|---|---|---|---|
| `CanHandleType` | `BASIC` | 软件填 ID/数据，硬件按 MB 的 ID+掩码过滤，1 对象 1 ID | `FULL`：硬件全匹配、一 MB 组多 ID、CPU 负担低 | ✅ AUTOSAR 标准（BASIC/FULL） |
| `CanObjectType` | `TRANSMIT` / `RECEIVE` | 该邮箱用于发送 / 接收 | 无其它 | ✅ 标准 |
| `CanIdType` | `STANDARD` | 11 位标准帧 | `EXTENDED`：29 位扩展帧 | ✅ 标准 |
| `CanControllerPropSeg` 等段参数 | 数值 | 见 §4.3 | 数值可调，需与时钟/速率配合 | — |
| `CanBusoffProcessing` | `INTERRUPT` | Bus-Off 用中断立即通知，恢复流程在主函数 | `POLLING`：靠 `Can_MainFunction_BusOff` 轮询 | ✅ 标准（INTERRUPT/POLLING） |
| `CanRxProcessing` | `INTERRUPT` | 收到帧立即进 ISR 回调上层 | `POLLING`：主函数取 | ✅ 标准 |
| `CanTxProcessing` | `INTERRUPT` | 发完立即中断确认、释放邮箱 | `POLLING`：主函数确认 | ✅ 标准 |
| `CanWakeupProcessing` | `INTERRUPT` | 唤醒事件中断通知（本工程唤醒未启用） | `POLLING` | ✅ 标准 |
| `CanInterruptCategory` | `CATEGORY2` | ISR 由 OS 管理，可调用 OS 服务 | `CATEGORY1`：不归 OS 管、可打断一切 | ⚠ 另一取值名称建议在工具下拉中确认 |
| `CanInterruptLock` | `DRIVER` | 临界区由 Can 驱动自己开关中断保护 | 另一类：由 OS 提供保护原语 | ⚠ 完整取值需查 BSWMD |
| `CanHardwareHandleType` | `UINT8` | 邮箱句柄用 8 位整数（对象少时省空间） | 更大宽度的整数类型（对象多时必需） | ⚠ 完整取值需查 BSWMD |
| `CanRamCheck` | `None` | 不对驱动 RAM 数据做周期性校验 | 各种校验模式（安全项目用） | ⚠ 完整取值需查 BSWMD |
| `CanOverrunNotification` | `DET` | 接收溢出时调 `Det_ReportRuntimeError` | 不报 / 走其它通路 | ⚠ 完整取值需查 BSWMD |
| `CanFdSupport` | `NONE` | 经典 CAN，无 FD 帧、无 BRS/ESI | FD 使能档位 | ⚠ 完整取值需查 BSWMD |
| `CanSleepModeSelection` | `DISABLE_MODE` | 用"禁止控制器"进入低功耗，不依赖芯片专有睡眠模式 | 芯片专有低功耗/doze 模式 | ⚠ 完整取值需查 BSWMD |
| `CanCoreSelection` | `Cortex_A9` | 按 A9 生成屏障/缓存代码 | 其它内核（应选 S32K148 对应项） | ⚠ 见 §5 P3 |
| `CanClockSelection` | `OscillatorClock` | 用外部晶振（SOSC 8 MHz）供 CAN 时钟 | 跟随系统/外设时钟一类 | ⚠ 完整取值需查 BSWMD |
| `CanSamplingMode` | `OneSample` | 位中间采 1 次 | `ThreeSample`：采 3 次取多数（仅低速） | ✅ 标准（OneSample/ThreeSample） |

> 为什么不写全所有枚举字面量：这些枚举的**定义**在外部 SIP 的 BSWMD 里（`.dpa` 中 `SIP` 指向 `…\MICROSAR\CBD1800257_D01_S32K1xx`）。按"只在本工程目录内操作"的要求我没有去读 SIP，因此**凡是工程内无法核实的取值集合，一律标注 ⚠ 而不猜测**。你在 DaVinci 里点该参数的下拉框即可看到完整列表。

---

## 7. 小结

> Can 配置 = **1 个总开关集（`CanGeneral`）+ 1 个控制器（含波特率与过滤）+ 2 个邮箱（一发一收）**。本工程语法结构正确、多处取值自洽；但存在两个**会让总线完全不通**的实测问题：**Port 里根本没配 CAN 引脚**（P1），以及**波特率参数组合算不出 500 kbit/s**（P2）——这两条不解决，上层 CanIf/Com/PduR 配得再完美也发不出一帧。

---

## 8. `CanRxProcessing` / `CanTxProcessing` 各模式下的使用方法与代码实例

### 8.0 阅读前必读：代码的性质说明

| 项 | 说明 |
|---|---|
| **代码来源** | 下面所有代码都是**基于 AUTOSAR SWS-Can / SWS-CanIf 的接口语义手写的示例**，用于说明"两种模式下使用方式差在哪里"，**不是本工程的生成产物**。【工程实测】`Appl/GenData/` 为空，本工程尚未生成任何代码。 |
| **哪些名字是确定的** | `Can_Write`、`Can_SetControllerMode`、`Can_GetControllerMode`、`Can_MainFunction_Read/Write/BusOff/Mode/Wakeup`、`CanIf_RxIndication`、`CanIf_TxConfirmation`、`CAN_CS_START/STOP/SLEEP/WAKEUP`、`E_OK`/`CAN_BUSY` —— 均为 AUTOSAR 标准 API。 |
| **哪些名字是示意的** | ISR 入口名（如 `FlexCAN0_IRQHandler`）、驱动内部 ISR 处理函数、HOH 宏名（如 `CAN_HOH_TX_…`）取决于 MCAL 生成器命名 → **以实际生成的头文件为准**，此处仅作占位。 |
| **前提提醒** | 本节代码要真正跑通，需先解决 §5 的 **P1（Port 无 CAN 引脚）** 与 **P2（波特率不自洽）**。 |

---

### 8.1 两种模式的本质差异（先懂这个，代码自然就懂了）

| 维度 | `INTERRUPT`（中断驱动） | `POLLING`（轮询驱动） |
|---|---|---|
| **谁触发处理** | 硬件中断 → ISR → 驱动 → `CanIf_RxIndication`/`CanIf_TxConfirmation` | 应用/OS 周期性调用 `Can_MainFunction_Read()` / `Can_MainFunction_Write()` |
| **响应延迟** | 微秒级（中断当场响应） | 0 ~ 1 个调用周期（本工程配置 0.01 s → 最差 **10 ms**） |
| **CPU 占用形态** | 突发式（帧到就打断 CPU） | 匀速式（每周期集中处理一次，可预测） |
| **ISR 时长风险** | 有（ISR 内还会跑上层回调，容易越堆越长） | 无（全部在任务上下文） |
| **对按 OS 调度的依赖** | 依赖中断使能与优先级配置 | **强依赖**：不调用主函数 = 永不工作 |
| **典型适用** | 低延迟报文（安全/控制报文）、低负载总线 | 高负载、报文多的总线；想压低中断开销、要求时序可预测 |
| **本工程取值** | `CanRxProcessing=INTERRUPT`、`CanTxProcessing=INTERRUPT` | 未使用 |

> **关键点**：这两个参数是**每个控制器各自**配置的，且 Rx / Tx / BusOff / Wakeup **四类事件互相独立**。也就是说可以出现"接收用中断、发送用轮询"这种组合（见 §8.5）。

---

### 8.2 四种组合与"需要调用哪些主函数"

| # | Rx | Tx | BusOff | 需要调用的 `Can_MainFunction_*` | 本工程 |
|---|---|---|---|---|---|
| A | INTERRUPT | INTERRUPT | INTERRUPT | **一个都不用调** | ✅ 本工程即此组合 |
| B | POLLING | POLLING | POLLING | `_Read` + `_Write` + `_BusOff` | — |
| C | INTERRUPT | POLLING | POLLING | `_Write` + `_BusOff` | — |
| D | POLLING | INTERRUPT | INTERRUPT | `_Read` | — |

> 另外 `Can_MainFunction_Mode()` 用于"模式切换请求的完成确认"，`Can_MainFunction_Wakeup()` 用于唤醒事件；二者是否必需取决于对应功能是否启用（本工程 `CanWakeupSupport=false`，唤醒主函数无实际作用）。

---

### 8.3 `INTERRUPT` 模式使用方法（本工程当前模式）

#### 8.3.1 数据流

```
总线 → FlexCAN0 硬件收帧 → 硬件中断 → Os 进入 ISR（CATEGORY2）
     → Can 驱动的 ISR 处理（读 MB、清标志）
     → CanIf_RxIndication(...)  ← 上层立即被回调

Can_Write() → 驱动填发送 MB → 硬件发出 → 发送完成中断 → ISR
     → CanIf_TxConfirmation(pduId)  ← 确认异步到达
```

#### 8.3.2 Os/ISR 侧代码

```c
/* ============================================================
 *  (1) Os 配置（示意）：CAN0 中断作为 Category 2 ISR
 *      - 对应 CanGeneral/CanInterruptCategory = CATEGORY2
 *      - 对应 CanGeneral/CanUseOsInterruptControl = true
 * ============================================================ */
/* Os 配置项（在 DaVinci Os 里点选，等价语义）：
 *   OsIsrCan0:  Category = 2, Source = FlexCAN0_IRQn, Priority = <按系统设计>
 *   并在 Can 驱动的 Os 映射中把该 ISR 关联到 Can 模块
 */

/* ============================================================
 *  (2) ISR 入口（名称由 MCAL/Os 生成器决定，这里是示意）
 *      作用：把控制权交给 Can 驱动，由驱动按控制器配置分流
 *            Rx / Tx / BusOff / Wakeup
 * ============================================================ */
ISR(Can0_IrqHandler)          /* 示意名 */
{
    Can_IsrCan0();            /* 示意名：MCAL 生成的 ISR 处理函数 */
    /* 注意：里面会调用 CanIf_RxIndication / CanIf_TxConfirmation，
       所以 ISR 的时长 ≈ 驱动处理 + 上层回调，必须短。 */
}
```

#### 8.3.3 上层回调实现（真正"处理报文"的地方）

```c
/* 对应 CanRxProcessing = INTERRUPT：收到帧后由驱动在 ISR 上下文里回调 */
void CanIf_RxIndication(const Can_HwType *Mailbox, const PduInfoType *PduInfoPtr)
{
    /* Mailbox->CanId : 11 位或 29 位 ID（本工程 CanIdType = STANDARD）
     * Mailbox->Hoh   : 收到帧的硬件对象句柄（本工程 = CN_CAN1_a2caa1f8_Rx 的 HOH）
     * PduInfoPtr->SduDataPtr / SduLength : 数据与长度（本工程 CanMaxDataLen = 8）
     */
    switch (Mailbox->CanId)
    {
        case 0x123u:   /* DBC 中的 LCU1_1 */
            /* 只做"把数据抄走 + 置标志"这类极短动作 */
            g_Lcu1_1_RxFlag = TRUE;
            (void)MemCopy(g_Lcu1_1_RxData, PduInfoPtr->SduDataPtr, PduInfoPtr->SduLength);
            break;

        default:
            /* 本工程接收掩码为 0（全收，见 §4.4 P7），
               未匹配的帧会走到这里 —— 生产代码应统计/丢弃 */
            break;
    }
}

/* 对应 CanTxProcessing = INTERRUPT：发送完成后由驱动回调确认 */
void CanIf_TxConfirmation(PduIdType CanTxPduId)
{
    /* 典型用途：释放软件缓冲、推进发送队列、喂看门狗式的发送计数器 */
    App_OnTxConfirmed(CanTxPduId);
}
```

#### 8.3.4 应用侧发送代码（两种模式完全相同 —— 发送的"发起"与处理方式无关）

```c
/* 发送一个标准帧。
 * 注意：正常架构下 Can_Write() 由 CanIf 调用，应用不应直接调；
 *       此处为演示驱动用法。
 * HOH 必须是 CanHardwareObject 的句柄（本工程为 CN_CAN1_06c72675_Tx）。
 */
Std_ReturnType App_SendFrame(uint32 id, const uint8 *data, uint8 len)
{
    Can_PduType      pdu;
    Std_ReturnType   ret;

    if ((data == NULL_PTR) || (len > 8u))   /* CanMaxTxDataLen = 8 */
    {
        return E_NOT_OK;
    }

    pdu.id          = id;        /* 11 位标准 ID */
    pdu.length      = len;
    pdu.sdu         = (uint8 *)data;
    pdu.swPduHandle = App_AllocTxHandle();   /* 确认时原样返回，用于匹配 */

    /* 关键：先看控制器是否处于可发送状态，避免盲目重试 */
    if (Can_GetControllerMode(0u, &mode) != E_OK || mode != CAN_CS_STARTED)
    {
        return E_NOT_OK;
    }

    ret = Can_Write(CAN_HOH_TX_BCM1_1, &pdu);

    /* E_OK    : 已交给驱动（≠ 已发出，更 ≠ 对端已收到）
     * CAN_BUSY: 所有发送邮箱都占用 → 本次失败，稍后重试或丢弃
     */
    return ret;
}
```

#### 8.3.5 `INTERRUPT` 模式下的注意点

| # | 注意点 | 原因 |
|---|---|---|
| 1 | **不要**调用 `Can_MainFunction_Read()` / `Can_MainFunction_Write()` | 该模式通常不生成这两个函数，调用会链接失败；即便生成为空实现也无任何作用 |
| 2 | ISR 里禁止阻塞/长耗时（不得等邮箱、不得跑大循环） | ISR 拉长 → 丢中断/丢帧、影响其它中断实时性 |
| 3 | ISR 中调用 OS 服务受限（Category 2 只能调 ISR 安全的 API） | 与 `CanInterruptCategory=CATEGORY2` 配套 |
| 4 | 同一 HOH 被多任务并发 `Can_Write` 时需临界区保护 | 驱动内部虽有保护，但"分配 swPduHandle/软件队列"这类共享资源仍需上层锁 |
| 5 | 发送确认是**异步**的，`Can_Write` 返回 `E_OK` 只代表"已排队" | 不要在 `E_OK` 后立刻释放数据缓冲；等 `CanIf_TxConfirmation` |

---

### 8.4 `POLLING` 模式使用方法（把处理搬到周期任务里）

#### 8.4.1 配置侧要改什么

| 参数 | INTERRUPT 模式取值 | 改为 POLLING 后取值 | 必须联动核对 |
|---|---|---|---|
| `CanRxProcessing` | `INTERRUPT` | `POLLING` | 必须在 Os 中安排周期任务调用 `Can_MainFunction_Read()` |
| `CanTxProcessing` | `INTERRUPT` | `POLLING` | 同上，调 `Can_MainFunction_Write()` |
| `CanBusoffProcessing` | `INTERRUPT` | `POLLING` | 调 `Can_MainFunction_BusOff()` |
| `CanMainFunctionBusoffPeriod` | 0.01 s | 0.01 s（保持不变） | **Os 任务实际周期必须等于该值** |
| `CanMainFunctionModePeriod` | 0.01 s | 0.01 s | 同上 |
| `CanMainFunctionWakeupPeriod` | 0.01 s | 0.01 s | 仅唤醒启用时有意义 |
| `CanUseOsInterruptControl` / `CanInterruptCategory` | 与本项无关 | 与本项无关 | Rx/Tx 改成轮询后，中断配置仍然影响其它仍用中断的事件 |

#### 8.4.2 Os 侧代码（周期任务 + 10 ms Alarm）

```c
/* ============================================================
 *  Os 配置语义（示意）：
 *    OsAlarm_CanMain : 周期 10 ms（= CanMainFunction*Period = 0.01 s）
 *    → 激活 Task_CanMain
 * ============================================================ */

/* 对应 CanRxProcessing = POLLING + CanTxProcessing = POLLING + Busoff = POLLING */
TASK(Task_CanMain)
{
    /* 顺序不影响正确性，但按"先收后处理发送"可降低接收延迟 */
    Can_MainFunction_Read();      /* 取接收到的帧 → 逐帧调用 CanIf_RxIndication */
    Can_MainFunction_Write();     /* 检查发送完成 → 逐帧调用 CanIf_TxConfirmation */
    Can_MainFunction_BusOff();    /* 处理 Bus-Off 事件与恢复流程 */

    /* 仅在启用了对应功能时才需要： */
    /* Can_MainFunction_Mode();  */   /* 模式切换完成确认 */
    /* Can_MainFunction_Wakeup();*/   /* CanWakeupSupport = true 时才需要 */

    TerminateTask();
}
```

> 上层的 `CanIf_RxIndication` / `CanIf_TxConfirmation` 实现**不需要修改**——它们由主函数在任务上下文里被调用（而不是 ISR 上下文），对你来说是"更安全"的上下文。

#### 8.4.3 用本工程参数估算"轮询能不能扛住"

| 计算项 | 数值 | 依据 |
|---|---|---|
| 位速率 | 500 kbit/s | `CanControllerBaudRate=500`（标称，需按 §5 P2 修正） |
| 标准帧 8 字节一帧耗时 | **≈222 µs** | 标准帧 8 字节共 111 bit（含 IFS，不含填充位）/ 500 kbit/s |
| 一个 10 ms 周期内总线理论上限 | 10 ms / 222 µs ≈ **45 帧** | 纯计算，未扣填充位与仲裁开销 |
| 现有接收邮箱数量 | **1 个**（`CN_CAN1_a2caa1f8_Rx`，`CanObjectHwSize=1`） | §4.5 |
| 现有软件接收队列 | **未启用**（`CanRxQueue=false`） | §3.4 #16 |
| 结论 | 若总线峰值 > 1 帧/10 ms，且两帧间隔 < 处理周期 → **会丢帧** | 单 MB 被新帧覆盖 |
| 对策 | ① 开 `CanRxQueue=true`（`CanRxQueueSize` 目前为 10，正好生效）；② 缩短主函数周期（需同步改 `CanMainFunction*Period`）；③ 回到 `INTERRUPT` 模式 | — |

#### 8.4.4 `POLLING` 模式下的注意点

| # | 注意点 | 后果 |
|---|---|---|
| 1 | **漏调主函数 = 永不工作**（最典型错误：改了配置忘了加任务） | 收不到帧 / 发送永不确认 / 邮箱占满后 `Can_Write` 恒返回 `CAN_BUSY` |
| 2 | Os 任务周期必须严格等于 `CanMainFunction*Period` | 超时/抖动判断与实际不符，模式切换确认变慢 |
| 3 | 主函数里会**一次性处理本周期内所有帧** | 周期过长 → 单次执行时间变长 → 任务超时（影响 OS 时序） |
| 4 | 主函数应放在**低优先级、不阻塞**的任务里 | 放在高优先级会挤压其它任务；不得在其中阻塞等待 |
| 5 | 不要把 `Can_MainFunction_Read()` 只在"需要时才调"（如用 flag 触发） | 驱动内状态机依赖周期推进，漏一轮可能丢事件 |

---

### 8.5 混合模式完整示例：Rx 用 `INTERRUPT`、Tx 用 `POLLING`

> 适用场景：接收要低延迟（控制报文），但发送确认不及时也没关系，想省掉发送中断的开销。
> 配置：`CanRxProcessing=INTERRUPT`、`CanTxProcessing=POLLING`、`CanBusoffProcessing=POLLING`。

```c
/* ============================ 配置 ============================
 * CanRxProcessing      = INTERRUPT   → 接收中断保留
 * CanTxProcessing      = POLLING     → 发送确认靠主函数
 * CanBusoffProcessing  = POLLING     → Bus-Off 靠主函数
 * CanMainFunctionBusoffPeriod = 0.01 s
 * ============================================================ */

/* ---------- 1) 接收：仍然走中断（与 §8.3 相同，不用改） ---------- */
ISR(Can0_IrqHandler)                /* 示意名 */
{
    Can_IsrCan0();                  /* 内部会调 CanIf_RxIndication */
}

void CanIf_RxIndication(const Can_HwType *Mailbox, const PduInfoType *PduInfoPtr)
{
    App_OnCanRx(Mailbox->CanId, PduInfoPtr->SduDataPtr, PduInfoPtr->SduLength);
}

/* ---------- 2) 发送确认 + BusOff：靠 10 ms 主函数任务 ---------- */
TASK(Task_CanMain)
{
    Can_MainFunction_Write();       /* 只有 Tx=POLLING 时才需要 */
    Can_MainFunction_BusOff();      /* 只有 Busoff=POLLING 时才需要 */
    /* 注意：这里【不需要】Can_MainFunction_Read()，因为 Rx 仍是中断模式 */
    TerminateTask();
}

void CanIf_TxConfirmation(PduIdType CanTxPduId)
{
    /* 上下文：现在是任务上下文，不是 ISR —— 可安全调用更长的处理 */
    App_OnTxConfirmed(CanTxPduId);
}

/* ---------- 3) 应用侧发送：代码与 §8.3.4 完全相同 ---------- */
/* Can_Write() 的调用方式不因 TxProcessing 改变，改变的是"确认从哪里来" */
```

---

### 8.6 `BusOff` / `Mode` 事件处理代码（与 §3.2 周期参数对应）

```c
/* ---------- Bus-Off 恢复（两种模式都要有恢复策略） ---------- */

/* POLLING 模式：由 Can_MainFunction_BusOff() 推进驱动内部状态机，
   应用只需在上层监控并决定是否重新启动控制器。 */
static void App_CheckBusOff_Polling(void)
{
    Can_ControllerStateType st;

    if ((Can_GetControllerMode(0u, &st) == E_OK) && (st == CAN_CS_STOPPED))
    {
        /* 驱动已因 Bus-Off 停掉控制器 → 按策略重启 */
        if (App_BusOffRecoveryAllowed() != FALSE)
        {
            (void)Can_SetControllerMode(0u, CAN_CS_START);
        }
    }
}

/* INTERRUPT 模式：Bus-Off 事件在 ISR 里被驱动捕获，
   但【不要】在 ISR 里做重启动作；置标志，由任务完成。 */
static volatile boolean g_BusOffEvent = FALSE;

/* 驱动→上层的总线错误通知（上层通常通过 CanIf/CanSM 感知，
   此处用示例函数表示） */
void App_OnBusOffDetected(void)
{
    g_BusOffEvent = TRUE;            /* ISR 上下文：只置标志 */
}

static void App_HandleBusOff_Task(void)   /* 在周期任务里调用 */
{
    if (g_BusOffEvent != FALSE)
    {
        g_BusOffEvent = FALSE;
        (void)Can_SetControllerMode(0u, CAN_CS_STOP);   /* 先确认停机 */
        (void)Can_SetControllerMode(0u, CAN_CS_START);  /* 再重新启动（会重跑初始化/恢复流程） */
    }
}
```

> 真实工程中 Bus-Off 的完整恢复策略（恢复次数、退避时间、是否通知 CanSM/ComM/BswM 进入降级）属于 **CanSM** 的职责，应用层不应自作主张频繁重启。本工程 CanSM 已配置，最终应由 CanSM 决策。

---

### 8.7 发送超时与 `CanTimeoutDuration` 的配套写法

`CanTimeoutDuration = 0.01 s` 表示驱动内部的超时门限。应用层若要"超时就重试/丢弃"，用同一时间基准实现最直观：

```c
/* 在 10 ms 周期任务里调用 */
typedef struct
{
    boolean  pending;
    uint16   ticks;          /* 10 ms/次 → ticks=1 即 10 ms */
    uint8    retries;
} App_TxJobType;

static App_TxJobType g_TxJob;

void App_TxJob_Start(uint32 id, const uint8 *data, uint8 len)
{
    if (App_SendFrame(id, data, len) == E_OK)
    {
        g_TxJob.pending = TRUE;
        g_TxJob.ticks   = 0u;
        g_TxJob.retries = 0u;
    }
}

void App_TxJob_MainFunction(void)          /* 10 ms 周期 */
{
    if (g_TxJob.pending == FALSE)
    {
        return;
    }

    g_TxJob.ticks++;

    /* 超过 CanTimeoutDuration(=10 ms) 仍未收到确认 */
    if (g_TxJob.ticks > 1u)
    {
        if (g_TxJob.retries < 3u)
        {
            g_TxJob.retries++;
            g_TxJob.ticks = 0u;
            (void)App_SendFrame(0x456u, g_TxData, 8u);   /* DBC: BCM1_1 */
        }
        else
        {
            g_TxJob.pending = FALSE;                    /* 放弃并上报故障 */
            App_ReportTxTimeout();
        }
    }
}

/* 确认到达（两种模式都从这里进来：中断上下文 或 任务上下文） */
void App_OnTxConfirmed(PduIdType CanTxPduId)
{
    if (CanTxPduId == g_TxJob_ExpectedPduId)
    {
        g_TxJob.pending = FALSE;
        g_TxJob.ticks   = 0u;
    }
}
```

---

### 8.8 常见坑速查表（两种模式通用）

| # | 症状 | 根因 | 定位方法 |
|---|---|---|---|
| 1 | 完全收不到帧，但总线上有报文 | 配了 `POLLING` 却没调 `Can_MainFunction_Read()` | 在任务里打断点/数调用次数；确认 Os 任务周期 |
| 2 | `Can_Write` 一直返回 `CAN_BUSY` | 配了 `POLLING` 却没调 `Can_MainFunction_Write()`，发送邮箱永不释放 | 同上，检查 `_Write` 是否被周期调用 |
| 3 | 改配置后编译报"函数未定义" | 从 `POLLING` 改回 `INTERRUPT` 后仍调用 `Can_MainFunction_Read/Write`（此类函数不再生成） | 查生成头文件中是否有声明 |
| 4 | 偶发丢帧 | `INTERRUPT` 模式 ISR 过长；或单 MB 无队列且轮询周期过长 | 测 ISR 执行时间；或按 §8.4.3 开 `CanRxQueue` |
| 5 | Bus-Off 后永久不恢复 | `CanBusoffProcessing=POLLING` 却没调 `_BusOff()`；或恢复策略缺失 | 查是否周期调用；查 CanSM 配置 |
| 6 | 一帧都发不出去、连回环都失败 | §5 **P1**（Port 未配 CAN 引脚）/ **P2**（波特率不符） | 先修 P1/P2，再看本节代码 |
| 7 | 收到了所有报文（包括无关的） | `CanFilterMaskValue=0`（全收，§4.4 P7） | 按需修改掩码与 `CanIdValue` |

---

### 8.9 本节小结

| 模式 | 你要做的事 | 你不需要做的事 |
|---|---|---|
| **INTERRUPT**（本工程当前） | 配好 CAN ISR（CATEGORY2）与优先级；上层实现 `CanIf_RxIndication` / `CanIf_TxConfirmation`；处理里保持极短 | 调 `Can_MainFunction_Read/Write/BusOff` |
| **POLLING** | 建 10 ms 周期任务（= `CanMainFunction*Period`）并按需调用 `Can_MainFunction_Read/Write/BusOff`；必要时开 `CanRxQueue` | 配 CAN 中断；期望低延迟 |
| **混合**（如 Rx 中断 + Tx 轮询） | 只给"轮询的那几类事件"配主函数；中断保留给其它事件 | 为已是中断的事件再调主函数 |

---

## 9. 概念补充："临界区"与"钩子"到底是什么

> 本文前面在三处用到了这两个词，本章把它们讲透：
> 1. §3.5 #24 `CanInterruptLock`（`DRIVER` / 另一类由 OS 保护）—— 讲的就是**临界区**由谁提供保护原语；
> 2. §3.4 #33 `CanGenericPrecopy` / `CanGenericPreTransmit` —— 发送前的"**预处理钩子**"；
> 3. §8.3.5 注意点 #4 —— "同一 HOH 被多任务并发 `Can_Write` 时需**临界区保护**"。

---

### 9.1 临界区（Critical Section）

#### 9.1.1 一句话 + 一个栗子

**一句话**：临界区就是**一段"中途不许被打断"的代码**——它访问的数据是共享的，如果做到一半被中断/别的任务插足，数据就会被两个人交错改坏。

**栗子（本工程真实场景：两个任务都调 `Can_Write` 发同一 HOH）**：

```c
/* 没有临界区保护的危险序列 */
任务A: 读 g_TxQueueHead = 3
                    ← 被 10ms 任务/中断抢占
        任务B: 读 g_TxQueueHead = 3
        任务B: 填 slot[3] = PDU_B; g_TxQueueHead = 4
                    ← 回到任务A
任务A: 填 slot[3] = PDU_A; g_TxQueueHead = 4   /* 把 B 覆盖了！ */
最终：B 那一帧永远发不出去，而且两个任务都以为"我成功了"
```

这类 bug 的特征：**能编译、能跑、大部分时间正确、偶发丢帧**——所以必须用机制而非运气来防。

#### 9.1.2 目标 / 用途 / 设计机制

| 项 | 内容 |
|---|---|
| **目标** | 保证对"共享数据"的**读-改-写**是一个原子操作；避免竞态（race condition）导致的丢帧、重复发送、计数器错乱。 |
| **用途** | 典型需要保护的对象：发送排队结构、`swPduHandle` 分配器、接收计数器、驱动内部状态标志、邮箱"忙/闲"位。 |
| **设计机制（分两层）** | **第一层：声明层**——模块在自己的 BSW 内部行为里声明"独占区"（Exclusive Area），生成期在需要保护的地方自动包上 `SchM_Enter_<模块>_<区名>()` / `SchM_Exit_<模块>_<区名>()`（具体宏名以生成头文件为准）。<br>**第二层：实现层**——`SchM` 只是"壳"，真正关中断/加锁的是 OS/OsIf 提供的原语，用哪套由配置决定（就是 §3.5 #24 `CanInterruptLock` 这个参数）。 |

【工程实测】本工程**确实已经带了这些独占区声明**（说明生成代码里会有配对进出）：

| 文件 | 声明的独占区 |
|---|---|
| `Config/InternalBehavior/Can_ib_bswmd.arxml` | `CAN_EXCLUSIVE_AREA_0` … `CAN_EXCLUSIVE_AREA_6`（共 7 个） |
| `Config/InternalBehavior/CanIf_ib_bswmd.arxml` | `CANIF_EXCLUSIVE_AREA_0` … `CANIF_EXCLUSIVE_AREA_7` |
| `Config/InternalBehavior/CanSM_ib_bswmd.arxml` | `CANSM_EXCLUSIVE_AREA_1` … `CANSM_EXCLUSIVE_AREA_6` |
| `Config/InternalBehavior/BswM_ib_bswmd.arxml` | `BSWM_EXCLUSIVE_AREA_0` |

#### 9.1.3 四种常见保护原语（强度 / 代价 / 适用）

| 原语（AUTOSAR 名） | 干什么 | 强度 | 代价 | 适用 |
|---|---|---|---|---|
| `SuspendAllInterrupts()` / `ResumeAllInterrupts()` | 关掉**所有**中断（含 Category 1） | 最强 | 最大：会推迟一切中断，影响实时性 | 极短的共享数据访问；不得长时间使用 |
| `SuspendOSInterrupts()` / `ResumeOSInterrupts()` | 只关"OS 管理的"（Category 2）中断 | 中 | 中 | 最常见的 BSW 内部保护（本工程 Can ISR 是 Category 2） |
| `GetResource()` / `ReleaseResource()`（OS Resource） | 用 OS 资源锁，可自带**优先级上限**防优先级反转 | 中（仅同资源互斥） | 中；可能触发任务切换 | 任务上下文里的较长区段 |
| 直接关外设中断使能（NVIC 级） | 只关某一个中断源 | 最弱 | 最小 | 只需防单一中断源（本工程 `CanUseOsInterruptControl=true` → 不优选直接改 NVIC） |

> 对应 §3.5 #24：`CanInterruptLock = DRIVER` 意为 **"这些独占区由 Can 驱动自己用上面这些原语实现"**；若取另一类（由 OS 提供），则由 OS 层的保护机制接手。两者语义等价，差在"谁拥有锁"、嵌套与优先级处理方式。

#### 9.1.4 使用代码（三种典型写法）

```c
/* ---------- 写法 1：只包住"必须原子"的几行（推荐） ---------- */
void App_TxEnqueue(uint32 id, const uint8 *data, uint8 len)
{
    SchM_Enter_Can_CAN_EXCLUSIVE_AREA_0();      /* 实际宏名以生成头文件为准 */
    if (g_TxCount < APP_TX_QUEUE_LEN)           /* 读 */
    {
        g_TxSlot[g_TxHead].id   = id;           /* 改 */
        g_TxSlot[g_TxHead].len  = len;
        g_TxHead = (g_TxHead + 1u) % APP_TX_QUEUE_LEN;   /* 写 */
        g_TxCount++;
    }
    SchM_Exit_Can_CAN_EXCLUSIVE_AREA_0();
}

/* ---------- 写法 2：用 OS 资源（任务上下文、区段较长时） ---------- */
void App_UpdateSharedStats(void)
{
    GetResource(RES_CAN_SHARED);
    g_RxFrameCount++;
    g_RxByteCount += g_LastFrameLen;
    ReleaseResource(RES_CAN_SHARED);
}

/* ---------- 写法 3：只关指定中断源（最轻） ---------- */
void App_SetFlagFromTask(void)
{
    uint32 primask = OsIf_SuspendAllInterrupts();   /* 或工程封装的关中断函数 */
    g_RxReady = TRUE;
    OsIf_ResumeAllInterrupts(primask);
}
```

#### 9.1.5 用临界区的四条铁律（踩了就出问题）

| # | 铁律 | 后果 / 原因 |
|---|---|---|
| 1 | **区段越短越好**，只包必要的几行 | 关中断时长直接变成中断延迟；在 500 kbit/s 上，一帧 ≈222 µs，关久了就丢帧 |
| 2 | 区内**不得调用可能阻塞/长耗时的函数**（延时、等邮箱、打印、`Can_Write` 重试循环） | 会导致中断延迟失控，甚至死等 |
| 3 | 区内**不得调用会再次进入同一区的东西**（没有重入/嵌套能力的 `SchM` 区） | 可能死锁或计数错乱 |
| 4 | ISR 与任务都要访问的数据，**两边都要保护**（或干脆设计成单写者） | 只保护一边等于没保护 |

> 实用建议：**能通过"设计"避开共享就别用锁**。例如：让每个 HOH 只有一个写者（只有 CanIf 一个上下文调 `Can_Write`），共享自然消失——这也是 §8.3.5 注意点里说"上层需保护"的根本原因。

---

### 9.2 钩子（Hook）

#### 9.2.1 一句话 + 一个栗子

**一句话**：钩子就是**别人提前给你留好的"插口"**——框架在特定时刻回头调用你写的函数，让你不用改它的代码就能插手它的流程。

**栗子**：Can 驱动发完一帧后，并不知道你应用里要做啥（释放缓冲？记日志？推进队列？）。它不把这些写进自己代码，而是到一个固定位置喊一声：

```c
void CanIf_TxConfirmation(PduIdType CanTxPduId)   /* ← 这就是一个钩子（发送完成钩子） */
```

你在里面写什么，它就调用什么。**驱动不需要认识你的应用，却能让你的应用参与它的流程**——这就是钩子的全部意义。

#### 9.2.2 目标 / 用途 / 设计机制

| 项 | 内容 |
|---|---|
| **目标** | 在不修改底层模块（BSW/MCAL）代码的前提下，让上层/应用插入自定义处理——即"**开闭原则**"：对扩展开放，对修改关闭。同时保持底层可复用、可独立测试、可整体升级。 |
| **用途** | 报文回调、发送确认、错误上报、初始化前后的准备/恢复、性能埋点、测试注入。 |
| **设计机制（常见四种）** | ① **函数指针回调**：驱动保存函数地址，事件发生时 `(*cb)()`（最灵活，可运行时换）；<br>② **链接期弱符号（weak）**：底层写成 `__weak void XxxHook(void){}`，你在自己的 .c 里定义同名强符号即可覆盖（不用改底层、不用注册）；<br>③ **生成期插入**：当某个配置项为 `true` 时，生成器才在代码里插入调用（本模块的 `CanGenericPrecopy/CanGenericPreTransmit` 就是这类"按配置生成的钩子点"）；<br>④ **宏/模板方法**：底层调用一个宏，你在头文件里重定义它。 |

#### 9.2.3 本工程/本模块会遇到的钩子一览

| 钩子 | 谁调它 | 上下文 | 典型用途 | 相关配置 |
|---|---|---|---|---|
| `CanIf_RxIndication()` | Can 驱动（收帧后） | **ISR**（`CanRxProcessing=INTERRUPT`）或任务（`POLLING`） | 分拣报文、写标志、送 Com/上层 | `CanRxProcessing` |
| `CanIf_TxConfirmation()` | Can 驱动（发完后） | **ISR** 或任务 | 释放缓冲、推进发送队列 | `CanTxProcessing` |
| `Det_ReportError()` / `Det_ReportRuntimeError()` | 各 BSW 的错误检查点 | 取决于出错处（可能 ISR） | 开发期定位误用与溢出 | `CanDevErrorDetect`、`CanOverrunNotification=DET` |
| 发送前"预拷贝/预处理"钩子 | Can 驱动（填邮箱前） | 调用 `Can_Write` 的上下文 | 先把数据拷到内部缓冲，避免调用者提前改写 | `CanGenericPrecopy` / `CanGenericPreTransmit`（本工程均 `false` → 不生成钩子点） |
| Bus-Off / 模式切换通知 | Can 驱动/CanSM | ISR 或任务 | 触发恢复流程 | `CanBusoffProcessing`、`CanMainFunction*Period` |
| Os `ErrorHook()` / `StartupHook()` / `ShutdownHook()` | OS | 任务/中断上下文 | 系统级兜底 | Os 配置（本工程未涉及） |

#### 9.2.4 使用代码（回调 vs 弱符号）

```c
/* ---------- 方式 1：实现框架留的回调（最常见） ---------- */
void CanIf_TxConfirmation(PduIdType CanTxPduId)
{
    /* 上下文：若 CanTxProcessing=INTERRUPT 则在 ISR 里被执行 */
    App_OnTxConfirmed(CanTxPduId);      /* 只做短动作 */
}

void Det_ReportError(uint16 ModuleId, uint8 InstanceId, uint8 ApiId, uint8 ErrorId)
{
    /* 开发期把错误码存起来，调试器里看；量产可置空 */
    g_DetLastError[0] = (uint8)(ModuleId >> 8u);
    g_DetLastError[1] = (uint8)(ModuleId & 0xFFu);
    g_DetLastError[2] = ApiId;
    g_DetLastError[3] = ErrorId;
    g_DetErrorCount++;
}

/* ---------- 方式 2：弱符号钩子（底层声明 weak，你定义强符号即可接管） ---------- */
/* 底层（生成/库代码，示意）：
 *   __weak void App_CanTxPreHook(Can_HwHandleType Hoh) { (void)Hoh; }
 *   ... 在填邮箱前：  App_CanTxPreHook(Hoh);
 */
/* 你在自己的 .c 里定义同名函数 → 链接时覆盖掉 weak 版本 */
void App_CanTxPreHook(Can_HwHandleType Hoh)
{
    g_TxHookCount[Hoh]++;               /* 例如做发送计数/埋点 */
}
```

#### 9.2.5 用钩子的四条铁律

| # | 铁律 | 原因 |
|---|---|---|
| 1 | **先判断上下文**（ISR 还是任务）再决定能调什么 | ISR 里不能阻塞、不能调用非 ISR 安全的 OS 服务 |
| 2 | 钩子执行时间**算在调用者头上**（ISR 钩子 = ISR 变长） | 见 §8.1：`INTERRUPT` 模式下钩子跑在中断里，写长了就丢帧 |
| 3 | 钩子里**不要重入**对方模块（如在 `CanIf_TxConfirmation` 里又 `Can_Write` 大量帧） | 可能在中断里触发长时间发送循环 |
| 4 | 钩子里需要保护共享数据时，**仍要临界区**（见 §9.1） | 钩子 != 原子性，它只是"被叫到"而已 |

---

### 9.3 两者的关系（最容易混淆的一点）

| 维度 | 临界区 | 钩子 |
|---|---|---|
| 解决的问题 | **并发安全**（数据别被改坏） | **可扩展性**（让上层插手流程） |
| 形忎 | 一对括弧：Enter / Exit | 一个被调用的函数 |
| 谁决定时机 | 你自己控制（主动括起来） | 框架控制（到点叫你） |
| 二者叠加 | "钩子函数内部要不要加临界区？" → **看它访问的数据是否也被其它上下文访问**。例如 `CanIf_TxConfirmation` 里更新发送队列，若队列也被任务访问，就必须加临界区 |

> 一句话：**钩子是"谁在什么时候被叫到"，临界区是"叫到以后怎么不被打断"。** 前者是流程上的插口，后者是执行上的保护，两者炧互独立又经常配合。

---

### 9.4 本节小结（两张表记住）

| 你看到的现象 | 对应的概念 | 去哪看配置/代码 |
|---|---|---|
| 生成代码里 `SchM_Enter_xxx()` / `SchM_Exit_xxx()` 成对出现 | 临界区 | `Config/InternalBehavior/*_ib_bswmd.arxml` 的独占区；`CanInterruptLock` 参数 |
| 莫名丢帧/计数器偶发错乱 | 缺临界区 | 检查共享数据的访问方是否都保护了 |
| 驱动/OS 在某个时刻"回头调用"你的函数 | 钩子 | `CanIf_RxIndication`、`CanIf_TxConfirmation`、`Det_ReportError`；`CanGenericPrecopy/PreTransmit` 等开关 |
| 钩子里一写长就丢帧 | 钩子在 ISR 上下文 | 看 `CanRxProcessing` / `CanTxProcessing` 是不是 `INTERRUPT` |

---

## 10. 概念补充：邮箱（Mailbox）、HOH、过滤、BASIC/FULL CAN 的关系与交互

> 这四个词在本文里反复出现（§2、§4.4、§4.5），但很多人分不清它们“谁是谁的上一级”。本章一次性讲清。

---

### 10.1 一句话理解四个概念

| 概念 | 一句话 | 属于哪一层 |
|---|---|---|
| **邮箱（Mailbox / MB）** | 芯片 FlexCAN 里的**一个硬件帧缓冲寄存器块**（ID + DLC + 数据 + 控制/状态），硬件靠它收发帧 | **硬件层**（芯片手册里的事） |
| **HOH（Hardware Object Handle）** | 驱动给某个“硬件对象”发的**编号（句柄）**，上层用它说“用哪个对象”，**从不直接碰 MB 编号** | **软件层**（API 参数） |
| **过滤（Filter）** | 收到一帧时，判断“这个 MB 该不该收它”的规则（掩码 + 比较值） | **硬件层**（MB 的属性）+ 上层再分拣 |
| **BASIC / FULL CAN** | 一个硬件对象“管几个 ID / 靠谁匹配”的**两种模式** | **配置层**（决定生成的代码形态） |

**最容易搞混的两个点**：

1. **HOH ≠ 邮箱编号**。HOH 是“驱动配置里的第几个硬件对象”（本工程 0=Tx、1=Rx），邮箱编号是芯片里的 MB 序号（本工程 Tx 用 MB8、Rx 用 MB0）。两者通过两个参数桥接：`CanObjectHwHandle`（起始 MB）+ `CanObjectHwSize`（占几个 MB）。
2. **过滤不只是硬件的事**。硬件过滤（MB 的 mask/code）决定“帧进不进这个 MB”；帧进了之后，**CanIf 还要用 (HOH, CanId) 再做一次软件分拣**，才能找到具体是哪个 RxPdu。本工程就是“**硬件全收 + CanIf 按 ID 分拣**”的典型。

---

### 10.2 关系图（从上到下就一层层展开了）

```
【硬件层】 CAN 总线帧
              │  （硬件逐 MB 比对 mask/code）
              ▼
        Mailbox MB n         ← 物理帧缓冲；由 CanObjectHwHandle + CanObjectHwSize 分配
              │
【配置层】 CanHardwareObject     ← 逻辑视角：方向(Tx/Rx) + 类型(BASIC/FULL) + 占哪几个 MB + 引用哪个过滤器
              │  （如 CN_CAN1_a2caa1f8_Rx）
              ▼
【软件层】 HOH = CanObjectId     ← 上层唯一需要知道的编号（本工程 0 / 1）
              │
              ▼
         CanIf： (HOH, CanId) → RxPdu / TxPdu
```

> 注意方向：**HOH 是上层入口，MB 是底层落点**。上层永远只说 HOH，驱动负责把 HOH 翻译成具体 MB。

---

### 10.3 本工程的具体对应（【工程实测】）

| HOH | Can 侧名称 | 方向 | 起始 MB (`CanObjectHwHandle`) | 占 MB 数 (`CanObjectHwSize`) | 类型 | 过滤器 | CanIf 侧引用 |
|---|---|---|---|---|---|---|---|
| **0** | `CN_CAN1_06c72675_Tx` | TRANSMIT | 8 | 1 | BASIC | 无（发方向不过滤） | `CanIfInitHohCfg/CN_CAN1_06c72675_Tx`（HTH） |
| **1** | `CN_CAN1_a2caa1f8_Rx` | RECEIVE | 0 | 1 | BASIC | `CanFilterMask`（Mask=0 / Code=0 → **全收**） | `CanIfInitHohCfg/CN_CAN1_a2caa1f8_Rx`（HRH） |

CanIf 侧的 (HOH, ID) → PDU 映射（【工程实测】`S32K1X_Cfg_Project_CanIf_ecuc.arxml`）：

| CanIf PDU | CanId | 方向 | 绑定的 HOH |
|---|---|---|---|
| `LCU1_1_oCAN1_ccfff82a_Rx` | 291（0x123） | Rx | → `CN_CAN1_a2caa1f8_Rx`（HOH 1） |
| `BCM1_1_oCAN1_79afebbe_Tx` | 1110（0x456） | Tx | → `CN_CAN1_06c72675_Tx`（HOH 0） |

**这就把 §4.4 里说的“全收”讲通了**：MB0 的 mask=0 → 总线上**所有**帧都进 MB0 → 都从 HOH 1 上报 → 再由 CanIf 按 CanId 分拣：命中 0x123 就是 `LCU1_1`；其它 ID（如 0x456）在这一层就没有对应 RxPdu，被丢弃（或按 CanIf 配置报 DET）。

---

### 10.4 发送路径：HOH 怎么一步步变成一帧总线报文

```
CanIf / 应用
   │ Can_Write(HTH, &pdu)
   ▼
Can 驱动
   │ ① 用 HTH 查表 → 找到 CanHardwareObject（本工程 HTH=0 → CN_CAN1_06c72675_Tx）
   │ ② 再查它的 CanObjectHwHandle=8 → 定位硬件邮箱 MB8
   │ ③ 把 pdu.id / length / sdu 写进 MB8
   │ ④ 置发送请求位
   ▼
FlexCAN 硬件 → 仲裁 → 上总线 → 发送完成/失败
   │ ⑤ 完成后（中断或轮询）回调上层
   ▼
CanIf_TxConfirmation(CanTxPduId)   ← 告的是 PDU，不是 HOH
```

```c
/* 发送：上层只给 HTH，不关心是 MB0 还是 MB8 */
Can_PduType pdu;
pdu.id          = 0x456u;            /* BCM1_1 */
pdu.length      = 8u;
pdu.sdu         = txBuf;
pdu.swPduHandle = 0x21u;

/* CAN_HOH_TX = 0（对应 CN_CAN1_06c72675_Tx → MB8） */
if (Can_Write(CAN_HOH_TX, &pdu) != E_OK)
{
    /* CAN_BUSY：该对象暂时无空闲邮箱（本工程每个 HOH 只有 1 个 MB） */
}
```

**要点**：发送方向**没有过滤**——帧的 ID 由 PDU 提供，而不是由 MB 的 mask/code 决定。

---

### 10.5 接收路径：硬件过滤 + CanIf 软件分拣（两层）

```
总线帧（ID=0x123, 8B）
   │
   ▼ 【第一层：硬件过滤】
FlexCAN 遍历所有“配置为接收”的 MB（本工程只有 MB0）：
   IF (帧ID & Mask) == (Code & Mask)   →  写入该 MB，置接收标志/中断
   （本工程 Mask=0, Code=0 → 恒成立 → 所有帧都进 MB0）
   │
   ▼ 【第二层：软件分拣】
Can 驱动读 MB0 → 组出 Can_HwType{ CanId, Hoh=1, CanIdType }
   → CanIf_RxIndication(&HwType, &PduInfo)
   │
   ▼
CanIf 在“HRH=1 的 RxPdu 列表”里按 CanId 查找：
   0x123 → LCU1_1_oCAN1_ccfff82a_Rx  ✅ 命中 → 上层（Com/PduR）
   其它 ID → 无匹配 ❌ → 丢弃/报错（取决于 CanIf 的 DET 配置）
```

```c
/* 上层收到的“收件单”里同时带了 ID 和 HOH —— 第二层分拣就是靠这两个 */
void CanIf_RxIndication(const Can_HwType *Mailbox, const PduInfoType *PduInfoPtr)
{
    /* Mailbox->Hoh   = 1（哪个硬件对象收到的）
     * Mailbox->CanId = 0x123（报文 ID）
     */
    (void)Mailbox;
    (void)PduInfoPtr;
}
```

> **为什么本工程“全收”也能工作**？因为只有 2 帧报文（0x123 / 0x456）、总线负载低，第二层分拣把不需要的帧档掉了。**代价**：每帧都要进一次中断 + 跑一次分拣；如果总线上帧很多，应把 mask 改成只关心真正的 ID。

---

### 10.6 BASIC 与 FULL CAN 的真正差别（不只是“名字不同”）

| 维度 | **BASIC** | **FULL（FULLCAN）** |
|---|---|---|
| **一个硬件对象管几个 ID** | 1 个（靠该 MB 的 mask/code 描述一个/一段 ID） | **一组 MB 共享一个组级掩码**，组内每个 MB 各有自己的 code → **一 MB 一个 ID** |
| **匹配是谁做的** | MB 自己的 mask + code | 组掩码 + 各 MB 的 code，硬件巡回匹配 |
| **CPU 负担** | 中断/轮询里还要**软件再判 ID**（尤其一对象多 ID 时） | 硬件已锁定 ID → **几乎不用软件判断**，直接查表 |
| **RAM / MB 占用** | 省（1 个对象可收一段 ID） | 费（每个 ID 占一个 MB） |
| **适合的报文** | 少量、非周期、事件型、需要软件灵活处理 | 大量**周期报文**（经典用法：一 ID 一邮箱，“FULLCAN 表”) |
| **本工程** | ✅ 两个对象均为 BASIC（与 `CanRxBasicCANSupport=true`、`CanRx/TxFullCANSupport=false` 一致） | 未使用 |

**为什么 FULLCAN 省 CPU？** BASIC 模式下，若一个 MB 收了多段 ID，驱动就必须在中断里逐个比对“这帧到底是哪个 PDU”；而 FULLCAN 的硬件已经把帧放进了“专属 ID 的 MB”，驱动只需“MB n → PDU m”的直映射。代价是 MB 数量——MB 是稀缺硬件资源（数量由芯片决定，本工程只用了 2 个）。

> ⚠ 工程内无 S32K148 参考手册，**FlexCAN 具体邮箱总数不会断言**；需查芯片手册/驱动帮助。

---

### 10.7 为什么非要把 HOH 和 MB 分开（设计意图）

| 项 | 内容 |
|---|---|
| **目标** | 让上层代码与芯片的“邮箱编号”解耦。 |
| **用途** | 换芯片/改资源分配时，只改配置里 `CanObjectHwHandle/HwSize`，上层代码一字不改；同一套 CanIf/Com 配置可在不同芯片上复用。 |
| **设计机制** | 配置层建立 `HOH → (控制器, 起始MB, MB数, 类型, 过滤器)` 的**间接映射表**，驱动在初始化时把它固化；运行时上层只传 HOH，驱动查表得 MB。这也是 §10.3 那张表存在的意义。 |

---

### 10.8 常见错配与排查清单

| # | 错配 | 现象 | 排查方法 |
|---|---|---|---|
| 1 | 两个对象的 `CanObjectHwHandle/HwSize` **区间重叠** | 收发互相覆盖、偶发丢帧/错帧 | 列出所有对象的 [起始MB, 起始MB+Size) 确保不相交 |
| 2 | `CanObjectHwHandle` **超出芯片邮箱总数** | 初始化失败/写越界 | 对照芯片手册的 MB 总数 |
| 3 | `CanHandleType=BASIC` 却给 `CanObjectHwSize>1`（想当 FIFO 用） | 配置校验报错或行为异常 | BASIC 通常 size=1；要组/FIFO 用 FULL 或多 MB 专用配置 |
| 4 | 两个对象用了同一个 `CanObjectId`（HOH 重复） | `Can_Write` 写错邮箱 | 确保 `CanObjectId` 唯一且从 0 连续 |
| 5 | `CanRxBasicCANSupport=true` 但配置里有 FULL 对象（或反之） | 配置校验/生成报错 | 开关与 `CanHandleType` 必须一致（本工程自洽） |
| 6 | Rx mask=0 全收，但 CanIf 只配了部分 ID | 大量帧进入栈后被丢弃，CPU 白消耗 | 要么收紧 mask，要么补齐 CanIf 的 RxPdu |
| 7 | `CanFilterMaskRef` 漏配 | 接收对象无过滤依据，初始化报错/行为不定 | 每个 Rx 对象必须有过滤器引用（本工程已配） |

---

### 10.9 一页小结

| 关系 | 一句话 |
|---|---|
| MB ← 配置 | 一个 `CanHardwareObject` 占用 `CanObjectHwHandle` 开始的 `CanObjectHwSize` 个 MB |
| HOH ← 配置 | HOH 就是 `CanObjectId`，上层用它而不是 MB 编号；驱动负责翻译 |
| 过滤 → 接收 | 过滤只作用于**接收 MB**，是“第一层硬件门禁”；CanIf 的 (HOH, CanId) 查表是“第二层软件分拣” |
| BASIC vs FULL | 差别在“一对象管几个 ID / 谁来做 ID 匹配”：BASIC 靠 MB 的 mask+code（省 MB 费 CPU），FULL 靠组掩码+组内每 MB 一个 code（费 MB 省 CPU） |
| 本工程 | HOH 0 = Tx→MB8（不过滤）；HOH 1 = Rx→MB0（mask=code=0 全收）→ CanIf 按 CanId 分拣到 `LCU1_1`（0x123） |
