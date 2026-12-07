# ComM 模块配置详解（DaVinci Configurator / MICROSAR ComM on S32K148）

> 分析对象：`Config/ECUC/S32K1X_Cfg_Project_ComM_ecuc.arxml`（`/ActiveEcuC/ComM`，定义 `/MICROSAR/ComM`，`VARIANT-PRE-COMPILE`）
> 文中"【工程实测】"= 来自本工程文件的核实结论；"【标准】"= AUTOSAR 规范；"⚠"= 工程内无法核实、需你用工具/B S WMD 确认，**不猜**。
> 行文顺序：先通俗 → 再原理 → 再逐项详解 → 再跨模块联动 → 再实测问题清单。

---

## 1. 通俗版：ComM 到底管什么

CAN 驱动的"收发室"（见 `Can_配置详解.md`）只管发和收。真正的问题是：

> **"这台 ECU 现在到底该不该保持通信？谁来喊'开始通信'、'停止通信'？"**

这个"喊话的人"就是 **ComM（Communication Manager）**。它像一个**通信总闸**：

- 上层（应用 SWC、诊断 Dcm、BswM）向 ComM 提交**请求**：我要通信 / 我不要通信；
- ComM 汇总所有请求（"有人要就不许关"），算出这个通道最终应该是什么状态；
- 然后**向下**告诉 CanSM（"去，把 CAN 控制器启动起来"/"去睡"），CanSM 再驱动 CAN 控制器；
- 同时可以协调 **Nm（网络管理）**，让整个网络一起睡/一起醒。

ComM 的通道只有三种状态（【标准】）：

| 状态 | 含义 | 通俗理解 |
|---|---|---|
| `COMM_NO_COMMUNICATION` | 不通信 | 闸门全关，控制器可停/睡眠 |
| `COMM_SILENT_COMMUNICATION` | 只收不发 | "听但不说话"（比如收到了唤醒，先听着确认） |
| `COMM_FULL_COMMUNICATION` | 正常通信 | 闸门全开，能收能发 |

【工程实测】本工程 ComM 只有 **7 个容器 / 23 个参数 + 1 条引用**，只有 **1 个通道（CAN1）** 和 **1 个用户（User 0）**：

```
ComM
├─ ComMGeneral                          ← 全局策略（10 参数）
│  └─ ComMGeneration                    ← 生成优化（2 参数）
└─ ComMConfigSet                        ← 配置集（1 参数：ComMPncEnabled）
   ├─ CN_CAN1_06c72675 (ComMChannel)    ← 通道 CAN1（6 参数）
   │  ├─ CN_CAN1_a66ced04 (UserPerChannel)   ← 通道↔用户映射（1 引用）
   │  └─ ComMNetworkManagement          ← 该通道的网络管理策略（2 参数）
   └─ CN_CAN1_d32cea4f (ComMUser)       ← 用户 0（2 参数）
```

---

## 2. 原理：ComM 的工作机制

### 2.1 关键概念：User 与 Channel

| 项 | 内容 |
|---|---|
| **目标** | 把"谁想要通信"（User）和"在哪个总线上通信"（Channel）解耦，实现 N 个用户共享 1 个通道、1 个用户使用 N 个通道。 |
| **用途** | User = 请求方（应用 SWC、Dcm、BswM…）；Channel = 物理网络（CAN1、CAN2、LIN…）。 |
| **设计机制** | `ComMUser` 发起 `ComM_RequestComMode(user, mode)`；ComM 把该请求通过 `ComMUserPerChannel` 的映射**汇总到通道**；通道对所有用户请求取"最大值"（FULL > SILENT > NO_COM）作为通道期望状态；通道再通过 BusSM（对 CAN 就是 **CanSM**）落实。**因此：一个用户取消请求，不会让通道关闭——除非所有用户都不再需要。** |

### 2.2 状态流转链路（谁通知谁）

```
 应用 / Dcm / BswM
        │ ComM_RequestComMode(User, MODE)
        ▼
     ComM(User)  ──汇总──►  ComM(Channel)
        │                        │
        │                        ├─ ComM_BusSM_ModeRequest(Channel, FULL)  ──► CanSM ──► Can(CT_CAN1) ──► FlexCAN
        │                        │                                     ◄── ComM_BusSM_ModeIndication(实际模式)
        │                        └─ Nm 协调（若 NmVariant 不是 NONE）
        ▼
  ComM_MainFunction_<Channel>()   ← 周期推进：超时、重试、延迟状态、TMinFullCom 计时
```

**要点**：`ComM_RequestComMode` 只是"记一笔请求"；真正的硬件动作要通过 BusSM（CanSM）异步完成，并且要靠 **ComM 主函数周期** 推进超时与确认逻辑。

### 2.3 与"最小全通信时长"、"模式限制"等高级机制

| 机制 | 目标 |
|---|---|
| `TMinFullComModeDuration` | 防止通信被频繁开关（避免总线上电/掉电抖动、PDU 组反复启停） |
| 模式限制（Mode Limitation） | 让诊断/编程会话临时**禁止**某通道或整车通信 |
| 唤醒抑制（Wakeup Inhibition） | 临时禁止某通道的唤醒能力（如维修工位） |
| PNC（Partial Network Coordinator） | 部分网络：只唤醒"需要的"那部分节点与 ECU，省电 |
| NmVariant | 决定 ComM 对网络管理是"主动指挥"还是"被动跟随" |

---

## 3. `ComMGeneral`（10 个参数，逐项）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `ComMDevErrorDetect` | **true** | 开发期自检总开关 | 参数/状态检查（NULL、非法 user/channel、非法模式）→ `Det_ReportError` | `true`：检查代码编入，调试期能立刻发现"用了不存在的 user"这类错误；`false`：省 ROM/指令，量产常关。本工程 Det 已配置 → `true` 合理。 |
| 2 | `ComMSafeBswChecks` | **false** | 安全域的额外检查 | 功能安全场景对安全相关输入做冗余检查 | `true`：插入安全断言/冗余校验（付 ROM/CPU）；`false`：不生成。本工程非安全项目 → `false` 合理。 |
| 3 | `ComMVersionInfoApi` | **false** | 要不要 `ComM_GetVersionInfo()` | 诊断/产线读模块版本 | `true`：生成版本结构体与 API（占少量 ROM）；`false`：不生成。**建议与全工程其它模块统一**。 |
| 4 | `ComMTMinFullComModeDuration` | **5**（秒） | 进入"全通信"后至少要待多久才能退出 | 目标：防抖。避免"刚开就关、关了又开"把总线和 PDU 组折腾坏；也给对端 ECU 稳定的通信窗口 | 单位秒（【标准】，`0` 表示不限制）。本工程 5 s 偏保守：**正常收发不受影响，但关机/休眠会被推迟最多 5 s**。调试期建议改小（或 0）以便快速观察 NO_COM ↔ FULL_COM 切换，量产再按网络规范设定。<br>⚠ 单位与 `0=禁用` 的约定建议在工具提示中确认一次。 |
| 5 | `ComMModeLimitationEnabled` | **true** | 要不要"临时禁止通信"的能力 | 目标：支持诊断/编程会话、产线模式临时压制通信。作用：生成 `ComM_LimitChannelToNoComMode()` / `ComM_LimitECUToNoComMode()` 一类 API | `true`：可以运行时把通道/整 ECU 限到 NO_COM（可带"超时自动解除"选项）；`false`：不生成，无法临时禁通信。**做诊断/UDS 的工程通常需要 true**。 |
| 6 | `ComMSynchronousWakeUp` | **true** | 唤醒过程是"同步"完成还是"异步"完成 | `true`：在当前调用上下文里同步执行唤醒校验/流程（`EcuM_CheckWakeup`/CanSM 唤醒确认在栈内完成）；`false`：唤醒走异步（置请求，由主函数推进） | 同步：唤醒结论"立刻可知"，逻辑简单，但**调用者上下文会被拉长**（不可在 ISR 内调用）；异步：响应更平滑，代码更复杂。<br>本工程 `CanWakeupSupport=false`（唤醒未启用）→ **此项当前无实际作用**。⚠ 语义细节建议对照 SWS ComM 确认。 |
| 7 | `ComMWakeupInhibitionEnabled` | **false** | 要不要"临时禁止唤醒"的能力 | `true`：生成 `ComM_PreventWakeUp()` 一类 API（维修/产线模式禁止被总线唤醒）；`false`：不生成 | 本工程无唤醒需求 → `false` 正确。 |
| 8 | `ComMPncSupport` | **false** | 是否支持"部分网络（PNC）" | `true`：生成 PNC 协调逻辑（按 PNC 位图唤醒/休眠子网），是 **Com 模块 PNC 参数与 Nm PNC 位**的前置 | `false`：完全不带 PNC 代码。本工程单通道小网络 → `false` 合理。 |
| 9 | `ComMPncIdCounting` | **COMM_PNC_ID_COUNT_FROM_NM_MESSAGE** | PNC ID 怎么编号 | 决定 PNC ID 是"由 Nm 报文里的位序推导"还是"独立配置编号" | 仅在 `ComMPncSupport=true` 时有意义。本工程 PNC 关闭 → **无效参数**。⚠ 枚举完整取值需查 BSWMD（此处只解释当前取值语义）。 |
| 10 | `ComMEcuGroupClassification` | **3** | ECU 分组分类编号 | 目标：在多 ECU 组 / 多分区（多核）工程里，把 ComM 实例归到某个"ECU 组分类"，用于区分哪些组一起被限制/唤醒 | ⚠【不确定】该参数在本 MICROSAR 版本中的精确语义（是"组编号"还是"位掩码"）**工程内无 BSWMD 可核实**。单 ECU 单组工程一般取默认值即可、不产生行为差异。**若你做多核/多分区或要与 EcuM 的组配置对齐，请务必查工具帮助确认。** |

### 3.1 `ComMGeneration`（2 个参数：代码生成优化）

> 定位：与 BswM 的 `BswMGeneration` 同类——**不改功能语义，只改生成代码形态**。

| # | 参数 | 当前值 | 目标 | 作用 / 原理 | 取舍 |
|---|---|---|---|---|---|
| 1 | `ComMOutOfBoundsWriteSanitizer` | **false** | 防止生成代码**写**数组越界 | 生成期在数组写入处插入边界判断，越界走安全路径而不是踩内存 | `true`：更安全（功能安全常用），付 ROM+比较指令；`false`：省资源，依赖配置正确 |
| 2 | `ComMOutOfBoundsReadSanitizer` | **false** | 防止生成代码**读**数组越界 | 同 #1，作用于读取路径 | 同上 |

---

## 4. `ComMConfigSet`（1 个参数）

| 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|
| `ComMPncEnabled` | **false** | 这个配置集里要不要启用 PNC | 与 `ComMGeneral/ComMPncSupport` 是"总开关 / 本配置集开关"的关系 | 两者都 `true` 才真正生成 PNC 逻辑。本工程两者皆 `false` → **自洽，无 PNC**。 |

> `ComMConfigSet` 也是"每个配置集一份"的容器（与 `BswM_问题分析.md` 第 2 章的 `MULTIPLICITY-CONFIGURATION-CONTAINER` 概念同源）；本工程 `VARIANT-PRE-COMPILE` + 单配置集，故只有 1 份。

---

## 5. `ComMChannel`：`CN_CAN1_06c72675`（6 个参数 + 2 个子容器）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `ComMBusType` | **COMM_BUS_TYPE_CAN** | 这个通道是哪种总线 | 决定向哪个 BusSM（总线状态管理器）下发请求：CAN→**CanSM**，LIN→LinSM，FR→FrSM，ETH→EthSM | 本工程唯一通道连 CAN1 → `COMM_BUS_TYPE_CAN` **正确**。改它等于换下层驱动，必须与 CanSM/EcuC 同步。 |
| 2 | `ComMChannelId` | **0** | 通道在 ComM 内的编号 | 上层 API 与生成的主函数用它定位通道（如 `ComM_MainFunction_0`） | 必须唯一、从 0 连续。⚠【工程实测】系统描述里 CAN1 的 `NM-CHANNEL-ID=0`，与此一致。 |
| 3 | `ComMFullCommRequestNotificationEnabled` | **false** | 通道进入"全通信"时要不要**通知上层** | `true`：生成"全通信请求"通知通路，让上层（如 BswM/Dcm）在通道真正可通信时得到回调；`false`：不生成，上层只能主动查询 | 本工程 `false`。**若 BswM 要按"通信已建立"做决策，通常需要这条通知**（也可用轮询 `ComM_GetCurrentComMode` 代替）。 |
| 4 | `ComMMainFunctionPeriod` | **0.02 s** | 该通道主函数被调用的周期 | 决定 ComM 内部状态机的推进粒度：请求延迟处理、模式切换超时、TMinFullCom 计时、唤醒流程推进 | **必须与 Os 里 `ComM_MainFunction_0` 的实际调度周期一致**。⚠【工程实测】当前 Os 配置中**没有任何 ComM 引用** → 该主函数尚未映射到任务（见 §7 P3）。<br>另外与邻模块周期不一致（Can 10 ms、CanSM 10 ms、ComM 20 ms），跨模块时序分析时要记住这个差异。 |
| 5 | `ComMNoCom` | **true** | 🔴 "该通道不做通信" | 【标准】`true` 表示该通道**不支持/不参与通信**：ComM **不会**为它发起通信请求，通道恒定处于 NO_COMMUNICATION 语义 | 用于"停用某个通道"（如硬件未装、法规禁止）。**🔴 但本工程明明要收发 CAN 报文，此项却为 `true`** → 即使应用请求 FULL_COM，ComM 也不会向 CanSM 请求通信，总线不会启动。**这是"通信不通"的直接原因之一**（见 §7 P1）。**若要通信必须改为 `false`**。 |
| 6 | `ComMNoWakeup` | **false** | "该通道不参与唤醒" | `true`：忽略/禁止该通道的唤醒处理；`false`：允许（需 MCU+Can 唤醒支持） | 本工程 `false`（允许），但 `CanWakeupSupport=false`、`ComMSynchronousWakeUp` 实配为 true 而唤醒能力未启用 → 唤醒链路实际不存在（见 §7 P4）。 |

### 5.1 子容器 `CN_CAN1_a66ced04`（`ComMUserPerChannel`，只有引用）

| 项 | 值 | 说明 |
|---|---|---|
| 引用 `ComMUserChannel` | → `/ActiveEcuC/ComM/ComMConfigSet/CN_CAN1_d32cea4f` | 建立"通道 ↔ 用户"的多对多映射。**这是把用户请求接入通道的唯一途径**；漏了它，用户的 `ComM_RequestComMode` 不会影响任何通道。本工程已正确指向 User 0。 |

### 5.2 子容器 `ComMNetworkManagement`（2 个参数）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `ComMNmVariant` | **PASSIVE** | ComM 对"网络管理"的姿态 | 决定 ComM 是否/如何调用 Nm 来协调整个网络一起睡/一起醒：<br>· **主动类（FULL）**：ComM 调 Nm 请求/释放网络，是"指挥官"<br>· **轻量类（LIGHT）**：不用完整 Nm 机制，ComM 自己控制总线睡眠<br>· **PASSIVE**（本工程）：ComM **不主动请求**网络，只"跟随/监听"Nm 的状态——网络的保持与释放由别人决定<br>· **NONE**：完全不用网络管理 | `PASSIVE` 时 ComM 不会因为"用户不想要通信了"就让网络睡眠，也不会主动发 Nm 报文。**⚠ 本工程 Nm / CanNm 模块并未激活**（见 §6），此时"被动跟随 Nm"实际上没有对象可跟随 → 网络睡眠/唤醒逻辑等于不存在。**建议明确意图**：不打算用网络管理 → 选 NONE；要用 Nm 管睡眠 → 配 Nm 模块并改为主动类。<br>⚠ 上述四类取值的**枚举字面量名称**需在工具下拉中确认（工程内无 BSWMD），此处只解释语义。 |
| 2 | `ComMPncNmRequest` | **false** | 是否让 Nm 参与 PNC 请求 | `true`：把 PNC 请求位交给 Nm 报文承载（跨 ECU 协调部分网络） | `ComMPncSupport=false` → **无效参数**。 |

---

## 6. `ComMUser`：`CN_CAN1_d32cea4f`（2 个参数）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理与取值效果 |
|---|---|---|---|---|---|
| 1 | `ComMUserIdentifier` | **0** | 用户的编号（句柄） | 上层调用 `ComM_RequestComMode(0, COMM_FULL_COMMUNICATION)` 时用它指定"谁在请求" | 必须唯一、从 0 连续。本工程只有 1 个用户 = 0。**句柄在代码里是硬编码的**，删除/重排用户会破坏上层代码。 |
| 2 | `ComMUserModeNotification` | **false** | 该用户的"模式变化通知"要不要生成 | `true`：生成该用户的模式变化回调（上层能被动知道"你要的模式已经生效"）；`false`：不生成，上层只能查询 | 本工程 `false`。⚠ 若上层逻辑依赖"模式已切换完成"的异步通知，需要打开。 |

> **实测提示**：本工程只有 1 个用户（id 0），且没有任何容器引用"这个用户属于哪个 SWC / Dcm / BswM"。即：**当前没有任何应用在发通信请求**。将来接入应用后，应确认用同一个 user（0）还是新增用户（新增后 `ComMUserIdentifier` 会变，上层代码要用新句柄）。

---

## 7. 跨模块联动（【工程实测】）

| 联动对象 | 实测证据 | 结论 |
|---|---|---|
| **CanSM** | `CanSM_ecuc.arxml` 中 `CanSMComMNetworkHandleRef` → `/ActiveEcuC/ComM/ComMConfigSet/CN_CAN1_06c72675` | ✅ CanSM 正确挂在 ComM 通道 CAN1 上，链路"ComM → CanSM"存在 |
| **Can** | CanSM 的 `CanSMControllerId` → `/ActiveEcuC/CanIf/CanIfCtrlDrvCfg_7d254554/CT_CAN1_a48a0788`；Can 控制器 ID = 0 | ✅ 链路"CanSM → Can(CT_CAN1)"存在 |
| **EcuC 初始化** | `EcuC/EcucGeneral/BswInitialization/ComM_Init`、`ComM_InitMemory` 已登记（头文件 `ComM.h`，配置引用 `/ActiveEcuC/ComM`） | ✅ 启动阶段会调用 `ComM_Init()` |
| **Os 调度** | `S32K1X_Cfg_Project_Os_ecuc.arxml` 中**没有任何 ComM 引用** | 🔴 `ComM_MainFunction_0` **未映射到任何任务** → ComM 状态机不会被周期推进（只靠请求时的同步处理） |
| **Nm / CanNm** | 无 `*_Nm_ecuc.arxml` / `*_CanNm_ecuc.arxml`，且 `ECUC-VALUE-COLLECTION` 未引用 Nm/CanNm | ⚠ Nm 未激活 → `ComMNmVariant=PASSIVE` 无对象可跟随 |
| **系统描述 NM** | `Config/System/Communication.arxml` 中含 `NmConfig`（`NM-CHANNEL-ID=0`、`NM-MSG-CYCLE-TIME=0.1`、`NM-MSG-REDUCED-TIME=0.05`、`NM-NETWORK-TIMEOUT=1`、`NM-REPEAT-MESSAGE-TIME=0.4`、`LOWER-CAN-ID=1024`） | 系统侧曾规划过 CAN 网络管理参数，但 ECU 侧未落地 → 需确认是否有意省略 |
| **BswM** | `BswMGeneral/BswMComMEnabled=true`，但 BswM 无任何 Rule/ActionList；`ComMFullCommRequestNotificationEnabled=false`、`ComMUserModeNotification=false` | ⚠ BswM 现在无法按 ComM 状态做仲裁；若将来要做，需补规则并按需开通知 |

---

## 8. 【工程实测】发现的问题清单（按影响排序）

| # | 级别 | 发现 | 依据 | 影响 | 建议 |
|---|---|---|---|---|---|
| **P1** | 🔴 严重 | **`ComMNoCom = true`：该通道被声明为"不通信"** | `ComMChannel/ComMNoCom` | 与 `Can_配置详解.md` 的 P1（Port 无 CAN 引脚）、P2（波特率不符）并列，是"总线完全不通"的**第三个独立原因**：即使请求 FULL_COM，ComM 也不会向 CanSM 请求通信 | 改为 **`false`** |
| **P2** | 🟠 中 | `ComMNmVariant = PASSIVE` 但 **Nm/CanNm 未激活**（系统描述里却有 NM 通道 0 的参数） | 无 Nm 配置文件、`ECUC-VALUE-COLLECTION` 未引用 | "被动跟随 Nm"没有跟随对象 → 网络睡眠/唤醒策略实际不存在；总线可能永远不睡 | 明确意图：不用 Nm → 选 NONE；要网络管理 → 配 Nm/CanNm 并改为主动类 |
| **P3** | 🟠 中 | **`ComM_MainFunction_0` 未映射到 Os 任务** | Os 配置中 ComM 引用数 = 0 | 请求的超时、重试、`TMinFullCom` 计时、唤醒推进都不会运行 → 状态迁移可能卡住 | 建周期任务（**周期必须 = `ComMMainFunctionPeriod = 20 ms`**）调用 `ComM_MainFunction_0()` |
| **P4** | 🟡 低 | 唤醒相关配置"半套"：`ComMSynchronousWakeUp=true`、`ComMNoWakeup=false`，但 `CanWakeupSupport=false`（Can 侧） | 三个模块各自配置 | 唤醒链路不可用，参数互相无意义 | 不做唤醒 → 保持即可；要做 → 同步打开 Can / EcuM / Mcu 低功耗相关配置 |
| **P5** | 🟡 低 | `ComMTMinFullComModeDuration = 5 s` 偏长 | `ComMGeneral` | 关机/休眠最多被推迟 5 s；调试期看不到快速切换 | 调试期改 0~1 s，量产按网络规范设定 |
| **P6** | 🟡 低 | 两个通知开关均 `false`，且**只有 1 个用户、无任何 SWC/Dcm 引用它** | `ComMFullCommRequestNotificationEnabled=false`、`ComMUserModeNotification=false`；ComMUser 容器无外部引用 | 当前没有任何"请求通信"的来源，也没人被告知模式变化 | 接入应用/Dcm/BswM 后，按需打开通知并分配 user |
| **P7** | 🟡 低 | `ComMEcuGroupClassification = 3` 语义未核实 | 工程内无 BSWMD | 若做多核/多组对齐可能出错 | 查工具帮助；单组工程可暂不动 |
| ✅ | 一致项 | `ComMBusType=COMM_BUS_TYPE_CAN` ↔ CanSM ↔ `CT_CAN1`；`ComMChannelId=0` ↔ 系统 `NM-CHANNEL-ID=0`；`ComMPncSupport=false` ↔ `ComMPncEnabled=false` ↔ `ComMPncNmRequest=false` 三者一致；`ComMDevErrorDetect=true` ↔ Det 已配置；`ComMUserPerChannel` 引用已正确建立 | — | — | 这些不需要改 |

---

## 9. 枚举型参数：取值含义一览

| 参数 | 本工程取值 | 本工程取值的含义 | 其它取值（语义） | 完整字面量可否在工程内核实 |
|---|---|---|---|---|
| `ComMBusType` | `COMM_BUS_TYPE_CAN` | 走 CAN 总线的 BusSM（CanSM） | LIN / FlexRay / Ethernet 对应的 BusSM | ✅ 标准族值，语义明确 |
| `ComMNmVariant` | `PASSIVE` | ComM 不主动请求网络，只跟随 Nm 状态 | 主动类（FULL）、轻量类（LIGHT）、无（NONE）——见 §5.2 | ⚠ 字面量需查 BSWMD |
| `ComMPncIdCounting` | `COMM_PNC_ID_COUNT_FROM_NM_MESSAGE` | PNC ID 由 Nm 报文的位序推导 | 另一类：按独立配置编号 | ⚠ 需查 BSWMD（且本工程 PNC 未启用，无实际作用） |
| `ComMNoCom` / `ComMNoWakeup` / `ComMPncSupport` / `ComMPncEnabled` / `ComMModeLimitationEnabled` / `ComMWakeupInhibitionEnabled` / `ComMSynchronousWakeUp` / `ComMDevErrorDetect` / `ComMSafeBswChecks` / `ComMVersionInfoApi` / `ComMFullCommRequestNotificationEnabled` / `ComMUserModeNotification` / `ComMPncNmRequest` / `ComMOutOfBounds*Sanitizer` | 布尔值 | 见 §3 / §5 / §6 各行 | `true` / `false` 两种，逐项效果已在表格中给出 | ✅ |

> 为什么不写全所有枚举字面量：枚举的**定义**在外部 SIP 的 BSWMD 里（`.dpa` 中 `SIP` 指向 `…\MICROSAR\CBD1800257_D01_S32K1xx`）。按"只在本工程目录内操作"的要求我没有读 SIP，因此**凡工程内无法核实的取值集合一律标 ⚠，不猜**。你在 DaVinci 里点该参数的下拉框即可看到完整列表。

---

## 10. 配置项 ↔ API 对照表（配了这个参数，代码里能用到什么）

| 配置项 | 对应 API / 生成物 | 说明 |
|---|---|---|
| 任意（初始化） | `ComM_Init(const ComM_ConfigType*)` | 已在 `EcuC/BswInitialization` 登记 |
| `ComMMainFunctionPeriod` | `ComM_MainFunction_0()` | 必须由 Os 周期调用（本工程未映射，§8 P3） |
| `ComMUserIdentifier` | `ComM_RequestComMode(user, mode)` / `ComM_GetRequestedComMode()` / `ComM_GetCurrentComMode()` | `user` 传的就是这个编号（本工程 = 0） |
| `ComMModeLimitationEnabled` | `ComM_LimitChannelToNoComMode()` / `ComM_LimitECUToNoComMode()` | `true` 才生成 |
| `ComMWakeupInhibitionEnabled` | `ComM_PreventWakeUp()` 一类 | `true` 才生成（本工程 false → 不生成） |
| `ComMChannelId` / `ComMBusType` | `ComM_BusSM_ModeIndication()`（CanSM→ComM 的回调）/ `ComM_BusSM_ModeRequest()` 内部调用 | 通道与 BusSM 的绑定 |
| `ComMFullCommRequestNotificationEnabled` | 全通信请求通知回调 | `false` → 只能靠 `ComM_GetCurrentComMode()` 轮询 |
| `ComMUserModeNotification` | 用户模式变化回调 | `false` → 无通知 |
| `ComMNmVariant` | `ComM_Nm_NetworkMode()` / `ComM_Nm_BusSleepMode()` 等 Nm 协调接口 | `PASSIVE` / `NONE` 时不主动调用 |
| `ComMDevErrorDetect` | `Det_ReportError(ComM_...)` | `true` 才生成检查 |
| `ComMVersionInfoApi` | `ComM_GetVersionInfo()` | `false` → 不生成 |

---

## 11. 小结

> ComM 配置 = **1 个全局策略集（`ComMGeneral`）+ 1 个配置集（`ComMConfigSet`）+ 1 个通道（CAN1）+ 1 个用户（User 0）+ 该通道的网络管理策略**，共 23 个参数、1 条引用。
> 结构完全正确，链路「User → Channel → CanSM → Can(CT_CAN1)」在配置层面是通的；但目前有 **3 个独立原因会让总线完全不通**：
> 1. `ComMNoCom = true`（本文件，§8 P1）
> 2. Port 未配置 CAN 引脚（`Can_配置详解.md` P1）
> 3. 波特率参数与 500 kbit/s 不自洽（`Can_配置详解.md` P2）
>
> 另外 `ComM_MainFunction_0` 尚未映射到 Os 任务、`ComMNmVariant=PASSIVE` 而 Nm 未激活 —— 这两条决定了「通信就算通了，也不会自己睡/醒、也不会自己关闭」。
