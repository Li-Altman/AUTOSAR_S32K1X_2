# S32K1X_Cfg 文档索引（Docs）

> 本目录存放本工程的**全部分析/问答文档**。
> 文中引用的工程文件路径（如 `Config/ECUC/xxx.arxml`）均**相对于工程根目录 `S32K1X_Cfg/`**。
> 约定：新文档一律写入本目录，并在下表登记。

## 文档列表

| 文档 | 主题 | 状态 |
|---|---|---|
| [`Answer.md`](./Answer.md) | 工程现状核对 + 问题问答总记录（按提问顺序追加，文档内预留"待回答的问题"章节） | 持续更新 |
| [`BswM_问题分析.md`](./BswM_问题分析.md) | Q1：BswM 报出 *This container is a MultipleConfigurationContainer …* 的性质分析与解决方案（通俗解释 + ECUC 原理/目标/用途/设计机制）；**第 7 章逐项详解 BswM 全部 28 个参数**（`BswMGeneral` 22 个 = 21 布尔 + 1 枚举；`BswMGeneration` 6 个 = 5 布尔 + 1 枚举）及未配置容器 | 已完成 |
| [`Rte_OS_配置详解.md`](./Rte_OS_配置详解.md) | **RteEventToTaskMapping 详解**（本工程存在：21 + 8 = 29 条；仅 2 个配置项 `RteEventRef` / `RteImmediateRestart`）；**OSEvent 调用机制**（SetEvent/WaitEvent/ClearEvent/GetEvent、任务状态机、ISR 上下半部）；**异步 CS 调用链**；**跨核机制**（SetEvent 不能跨核 → IOC/spinlock/IPI）。实测：无 OsTask/OsEvent、单核、无异步 CS；**第 9 章：基础任务（BASIC）vs 扩展任务（EXTENDED）**（状态机、服务可用性、代码对比、与 SetEvent 的强约束） | 已完成 |
| [`ComM_配置详解.md`](./ComM_配置详解.md) | ComM 模块配置逐项详解：`ComMGeneral` 10 + `ComMGeneration` 2 + `ComMConfigSet` 1 + `ComMChannel` 6 + `ComMNetworkManagement` 2 + `ComMUser` 2 = **23 参数 / 1 引用 / 7 容器**；含 User-Channel-BusSM 原理、跨模块联动实测、**P1~P7 问题清单**（`ComMNoCom=true` 等）、参数↔API 对照表 | 已完成 |
| [`Can_配置详解.md`](./Can_配置详解.md) | Can 模块配置逐项详解：`CanGeneral` 51 参数 + `CanController` 11 + `CanControllerBaudrateConfig` 11 + `CanFilterMask` 3 + 2 个 `CanHardwareObject` 各 11（共 98 参数 / 8 引用）；含枚举取值含义表 + **P1~P7 实测问题清单**（Port 未配 CAN 引脚、波特率不自洽、CoreSelection=A9 等）；**第 8 章：`CanRxProcessing`/`CanTxProcessing` 在 INTERRUPT / POLLING / 混合模式下的使用方法与完整代码实例**（ISR/任务/上层回调/发送超时/BusOff 恢复 + 坑速查表）；**第 9 章：概念补充——临界区（Critical Section）与钩子（Hook）**（含本工程独占区实测、四种保护原语、回调与弱符号写法、两者关系与铁律）；**第 10 章：邮箱（Mailbox）/ HOH / 过滤 / BASIC vs FULL CAN 的关系与交互**（含本工程 HOH↔MB↔CanIf 映射实测、收发两条路径逐步骤、二层过滤机制、常见错配排查） | 已完成 |

## 工程事实基线（供各文档共用）

| 项 | 值 | 出处 |
|---|---|---|
| 工程 | `S32K1X_Cfg_Project` 1.0 | `S32K1X_Cfg_Project.dpa` |
| 芯片/派生 | S32K148 | `.dpa` → `Derivative` |
| 工具 | DaVinci Configurator 5.18.37 SP1（x86_64）、Developer 4.6 | `.dpa`、`Log/UpdateWorkflow.log` |
| SIP | `CBD1800257_D01` | `.dpa` → `SipIds` |
| 变体支持 | `PostBuildLoadableSupport=false`、`PostBuildSelectableSupport=false`（单配置集） | `.dpa` |
| CAN 输入 | `ImputFiles/Comfort_CAN.dbc`：`LCU1_1`(0x123,8B,LCU)、`BCM1_1`(0x456,8B,BCM) | DBC `BO_` 行 |
| MCAL 输入 | `ImputFiles/S32K1X_MCAL.arxml`：Port / Dio / Mcu | 文件内容 |
| 空目录 | `Config/McData/`、`Config/ApplicationComponents/`、`Appl/GenData*`、`Appl/Source` | 目录实况 |
