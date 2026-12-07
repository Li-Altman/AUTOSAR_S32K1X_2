# BswM 问题分析：`This container is a MultipleConfigurationContainer …`

> 分析对象：DaVinci Configurator 工程 `S32K1X_Cfg`（S32K148，DaVinci Configurator 5.18.37 SP1，SIP `CBD1800257_D01`）
> 本文只做分析与方案，**未修改工程**。文中"【工程实测】"标注的内容均来自本工程目录内文件核实。
> 行文顺序：**先通俗结论 → 再原理与设计机制 → 再本工程实测 → 再解决方案 → 最后逐项详解配置**（第 7 章；每项均含含义/目标/原理/作用/取值）。
> 文档位置：本文存放于 `S32K1X_Cfg/Docs/`，文中引用的工程文件路径均**相对于工程根目录 `S32K1X_Cfg/`**。相关文档：[`Answer.md`](./Answer.md)（问答总记录）。

---

## 1. 通俗版：这句话到底在说什么

打个比方。BswM 就像车上的"驾驶模式仲裁员"：CAN 通不通、ECU 是睡还是醒、诊断能不能进来，都由它按一张"规则表"来决定。

现在这张规则表允许"一次做好几套副本"——比如"出厂模式一套、售后模式一套"。**AUTOSAR 管这种"同一份配置的多套副本"叫配置集（Configuration Set）**。

那你看到的那句英文的意思就是：

> "`BswM` 这个东西属于**多副本容器**——有 N 个配置集，它就存在 N 份；它的所有下级内容（General、Rule、ActionList…）也跟着各存在 N 份。"

**所以它不是"你某个参数填错了"**。它是工具把 BswM 这个容器在标准里的"户口性质"（可以有多份副本）念给你听，同时顺带提示一句："请确保副本数量和你的工程配置集数量对得上。"

你的工程是"只做一套"（单配置集），BswM 也确实只有 1 份，**对得上，不矛盾**。

**一句话：这是一条定义说明 + 数量一致性提示，通常确认(Acknowledge)即可；只有它显示为红色 Error 时，才需要去查"是不是多出来/少了副本"。**

---

## 2. 深入原理（含目标、用途、设计机制）

### 2.1 ECU 配置与"配置集 / Configuration Set"

| 项 | 内容 |
|---|---|
| **目标** | 让**同一套 BSW 二进制**能承载**多套参数**，在产线/售后通过选择不同的配置集切换行为，而不必重新刷不同软件。 |
| **用途** | 典型场景：Post-Build Loadable（运行期/启动期加载某个配置集）、Post-Build Selectable（编译出多个变体，链接期选一个）、法规/车型衍生配置。 |
| **设计机制** | ECU 配置（`ECUC-VALUE-COLLECTION`）内部可划分出多个"配置集"；每个 ECUC 元素被寻址时采用 **(容器定义, 配置集)** 作为键。AUTOSAR 用 `EcucVariant`/变体句柄（Variant Handle）在运行时指定"用哪一套"。若工程只声明一个配置集，则"每配置集一份"退化为"全局唯一一份"，行为与普通配置完全一致。 |

三种变体形态（与本问题关系最直接）：

| 工程形态 | 标志（.dpa / 配置） | 配置集数量 | 多副本容器的合法份数 |
|---|---|---|---|
| Pre-compile（编译前裁剪） | `PostBuildLoadableSupport=false`、`PostBuildSelectableSupport=false` | 1 | **1** |
| Post-build loadable | `PostBuildLoadableSupport=true` | N（≥1） | N，每集必须有 |
| Post-build selectable | `PostBuildSelectableSupport=true` | N | N，每集必须有 |

### 2.2 `MULTIPLICITY-CONFIGURATION-CONTAINER` 属性

| 项 | 内容 |
|---|---|
| **目标** | 在 ECUC 元模型里明确标注：**这个容器是"跟着配置集走"还是"全 ECU 共享一份"**。 |
| **用途** | 让配置工具、生成器、校验器知道"该容器该被实例化几次、引用该在哪一层解析"。 |
| **设计机制** | 它是 `EcucContainerDef` 的一个布尔属性，ARXML 中写作 `<MULTIPLICITY-CONFIGURATION-CONTAINER>true</MULTIPLICITY-CONFIGURATION-CONTAINER>`。语义有四条（ECUC 规范的核心约束）：<br>1) 该容器**每个配置集各有一份实例**；<br>2) **所有子容器隐式继承**该语义（这正是描述里 "and its sub-containers" 的由来）；<br>3) 容器内部的 ECUC 引用**必须在同一配置集内解析**，禁止跨配置集引用；<br>4) 未标该属性的容器是全 ECU 共享一份，与配置集无关。 |

注意你看到的那段英文是**工具从 BSWMD 自动拼出来的两句话**，逐字对应两个定义项：

- `"This container includes the configuration parameters and sub containers of the AUTOSAR BswM module."` → 模块定义（`/MICROSAR/BswM`）的自动生成描述；
- `"This container is a MultipleConfigurationContainer, i.e. this container and its sub-containers exist once per configuration set."` → 上述属性的自动生成描述。

**它不是针对你的参数值生成的报错文案**，这是判断"严重程度"的关键。

### 2.3 为什么偏偏是 BswM 有这个标记

| 项 | 内容 |
|---|---|
| **目标** | 让 BswM 的"模式仲裁规则集合"可以随变体切换（不同车型/不同法规 → 不同的通信使能策略、不同的唤醒策略）。 |
| **用途** | BswM 掌管 CAN 通信使能、EcuM 状态迁移、ComM 请求、Nm 协调等"整车行为"，这些在不同变体里往往不同，因此被设计成"可随配置集切换"的模块。同类还有 `Os`、`Rte`、部分 `EcuM`/`CanIf` 容器。 |
| **设计机制** | MICROSAR 的 BSWMD 把模块级 ECUC 容器声明为多副本容器，于是**任何导入 MICROSAR BswM 的工程都会看到这句话**——它是"定义的固有属性"，不是本工程独有的错误。 |

> 说明：本工程目录内没有 BSWMD 副本（BSWMD 位于 `.dpa` 指向的外部 SIP 路径；按"只在 `S32K1X_Cfg` 下操作"的要求我没有去读 SIP）。"BswM 顶层容器带该标记"这一点，我以**工具报出该文案**为事实依据，未额外打开 SIP 核对。

### 2.4 工具为什么会"报"出来（校验机制）

| 项 | 内容 |
|---|---|
| **目标** | 防止"配置集数量"和"多副本容器实例数量"错位——这种错位编译期不报错，但运行期按变体句柄会取到空配置或错配置。 |
| **用途** | 在生成前用 Validation/Consistency Check 把它拦住；同时对容器定义给出说明，方便工程师理解语义。 |
| **设计机制** | 工具以 **(容器定义, 配置集)** 为键做存在性/唯一性校验：<br>· 缺少某配置集下的实例 → 报错；<br>· 同一配置集下出现多份 → 报"重复/歧义"；<br>· 单配置集工程里出现变体句柄或跨配置集引用 → 报错；<br>· 数量对得上 → 仅显示定义说明（Info/Warning 级）。 |

---

## 3. 本工程实测（结论的依据）

### 3.1 工程是单配置集

【工程实测】`S32K1X_Cfg_Project.dpa`：

```xml
<Platform>Canoeemu</Platform>
<Derivative ...>S32K148</Derivative>
<TargetType>Real Target</TargetType>
<UseCases/>
<PostBuildLoadableSupport>false</PostBuildLoadableSupport>
<PostBuildSelectableSupport>false</PostBuildSelectableSupport>
```

→ 对应 2.1 表格第一行：**单配置集**，多副本容器只允许 1 份。

### 3.2 BswM 恰好只有 1 份实例

【工程实测】`Config/ECUC/S32K1X_Cfg_Project_BswM_ecuc.arxml`：

- `ECUC-MODULE-CONFIGURATION-VALUES` 数量：**1**，`SHORT-NAME = BswM`，`DEFINITION-REF = /MICROSAR/BswM`；
- `Config/ECUC/S32K1X_Cfg_Project.ecuc.arxml` 的 `ECUC-VALUE-COLLECTION` 里，`/ActiveEcuC/BswM` 也只被引用 **1** 次。

→ "单配置集 ↔ 1 份实例"，**数量对得上**，语义合法。

### 3.3 最近一次生成没有任何 BswM 错误

【工程实测】`Log/GenerationReport_202611252354/GenerationReport.xml`：`fatalerrors=0 errors=0 warnings=20`，条目为

| Id | Message | Origin |
|---|---|---|
| 00034 | Deviation from Published Information Default（Mcu） | AR-BSWMD |
| 09000 | No McData available | ArxmlToA2l |
| 95353 | EcuC module not active | Cfg |
| 01055 / 79007 / 79009 | Tresos 生成器消息 | Tresos |

→ **没有**与 BswM 配置集相关的错误。进一步支持"你在 UI 上看到的多为定义层面的提示（Info/Warning）"。

### 3.4 ⚠️ 一个必须承认的不确定点（不猜）

这句文案既可能是 `Info/Warning`（定义说明 + 一致性提示），也可能是某条 `Error` 的**附加描述**。它属于哪一类，**只能看问题列表里该条目的 Severity / Message Id / Origin**。请按第 4 章核对一次。

---

## 4. 先确认它属于哪一类（改工程前必做，30 秒）

在 DaVinci Configurator 的 **Validation / Problems 视图**，看三列：

| 观察 | 含义 | 去向 |
|---|---|---|
| `Severity = Info / Warning` | 定义说明 / 一致性提示 | **方案 A** |
| `Severity = Error`，Message 含 `configuration set` / `Multiplicity` / `must exist` | 实例数与配置集数不匹配 | **方案 B** |
| `Origin = Cfg`，Id 形如 `95xxx` | DaVinci 自带一致性检查（非模块生成器） | **方案 B** |
| `Origin = AR-BSWMD`（如 00034）/ `Tresos` | 与发布默认值、生成器相关，**与本问题无关** | 不要与本题混淆 |

---

## 5. 解决方案（每项含目标 / 用途 / 机制）

### 5.1 方案 A（本工程推荐）：保持单配置集，确认提示

| 项 | 内容 |
|---|---|
| **目标** | 在不改变任何配置语义的前提下，让这条提示不再干扰工作。 |
| **用途** | 适用于"提示为 Info/Warning + 工程为单配置集 + BswM 只有 1 份"（即本工程现状）。 |
| **设计机制** | 单配置集工程里"每配置集一份"退化为"全局一份"，实例数=1 已满足唯一性/存在性校验；Acknowledge 只是把该条结果标记为"已知悉"，不修改 ECUC 数据。 |

操作：

1. Validation 视图右键该条目 → **Acknowledge**。
2. 顺手核对：`Config/ECUC/` 下 BswM 只有 1 个 `ECUC-MODULE-CONFIGURATION-VALUES`（【工程实测】成立）。
3. **不要**为 BswM 建 variant handle，**不要**引入配置集切换引用——单配置集工程里这些只会引入新错误。

### 5.2 方案 B：提示是 Error（实例缺失/重复）→ 修正实例数量

| 项 | 内容 |
|---|---|
| **目标** | 让"多副本容器实例数 = 配置集数量"，消除键冲突。 |
| **用途** | 适用于 Error 且文案指向存在性/重复性（多次 Import/Update 合并残留、导入他人工程带入第二个配置集、误开 Post-Build 后只配了一份）。 |
| **设计机制** | 校验以 `(容器定义, 配置集)` 为键；任一侧数量错位即报错。修正即"把键补齐或删掉多余键"，再让工具重建引用（Update ECU configuration / Consistency Check）。 |

按顺序排查（均可在工程内查）：

1. **重复实例**：是否存在多于一个 `DEFINITION-REF = /MICROSAR/BswM` 的模块配置。【工程实测】当前只有 1 个 → 此项不成立。
2. **残留配置集**：检查 EcuC 中是否残留 `EcucConfigSet` / variant handle 类容器，或 `Config/System/FlatExtract.arxml`、`SystemExtract.arxml` 是否带入了"另一配置集"的 BswM 引用。
3. **误开 Post-Build**：若 `PostBuild*Support` 被改为 true 而 BswM 只有 1 份 → 必然报"实例不足"。【工程实测】当前均为 `false` → 此项不成立。
4. 处理：使实例数 = 配置集数（单配置集 = 1 份）；或把 Post-Build 选项改回 `false` 并清掉多余配置集，然后执行 **Update ECU configuration** + **Consistency Check**。

### 5.3 方案 C：确实需要多配置集（变体）时

| 项 | 内容 |
|---|---|
| **目标** | 一套二进制支持多套 BswM 行为（产线/售后/车型变体切换）。 |
| **用途** | S32K148 上一般用不到，除非做参数集切换、Bootloader 变体、多车型衍生。 |
| **设计机制** | 开启 Post-Build 后变体句柄机制被激活，工具要求所有多副本容器在**每一个**配置集下都存在实例，否则运行期按句柄取配置会落空。 |

操作：启用 `Post-Build Loadable` / `Post-Build Selectable` → 为**每个**配置集各提供一份 BswM 实例（规则/动作列表按配置集分别给值）→ 生成时选择下发哪个配置集，并确认每个配置集都有 BswM 产物。

---

## 6. 与本次提示无关、但工程里确实存在的 BswM 问题（务必区分）

【工程实测】`Config/ECUC/S32K1X_Cfg_Project_BswM_ecuc.arxml` 中 BswM 只有 3 个容器：

| 容器 | 内容 |
|---|---|
| `BswMGeneral` | 20 个 `BswMxxxEnabled` 开关 + `BswMModeCheck` + `BswMActionListQueueSearchAlgorithm` |
| `BswMCommonData` | 空 |
| `BswMGeneration` | 5 个生成优化参数（Sanitizer、ReduceDataByStreaming 等） |

即：**没有任何** `BswMModeRequestPort` / `BswMModeCondition` / `BswMRule` / `BswMActionList`。

| 项 | 内容 |
|---|---|
| **目标** | BswM 的作用就是"规则仲裁"：监听模式请求源（CanSM 通信模式、ComM 请求、EcuM 状态、Nm、Dcm…），在条件满足时执行动作列表（启停 CAN 通信、切 EcuM 状态、控制 PDU Group…）。 |
| **用途** | 没有 Rule/ActionList，BswM 就是"空壳"：它能编译、能跑，但**不做任何模式仲裁**。 |
| **设计机制** | `ModeRequestPort`（输入，订阅某模块的模式）→ `ModeCondition`（逻辑组合）→ `Rule`（条件→动作列表的映射，按优先级排序）→ `ActionList`（调用 `BswM_*`/`ComM_*`/`EcuM_*` 等服务）。缺任一环链路即断开。 |

结论：即使本提示消除/确认，生成的 BswM 仍是空壳，需按 COM/CanSM/ComM/EcuM 的实际需求补配 Rules 与 ActionLists。这是**独立问题**，不要与 `MultipleConfigurationContainer` 混为一谈。

---

## 7. BswM 配置项详解（逐项：含义 / 目标 / 原理 / 作用 / 取值）

### 7.0 先建立全局认知

#### 7.0.1 BswM 配置的三层结构

| 层 | 内容 | 回答什么问题 | 本工程是否有 |
|---|---|---|---|
| **第一层：开关层** `BswMGeneral` | 21 个布尔开关 + 1 个枚举 + `BswMCommonData` + `BswMGeneration` | "BswM 要跟哪些模块打交道？开发期检查开不开？生成代码怎么优化？" | 【工程实测】**有**（22 个参数 + 2 个子容器） |
| **第二层：数据层** 模式请求端口 / 数据类型 | 谁把模式值送进来、值域是什么 | "输入从哪里来？" | 【工程实测】**无** |
| **第三层：逻辑层** ModeCondition / Rule / ActionList | 条件怎么组合、什么条件下做什么 | "什么情况干什么事？" | 【工程实测】**无** |

**关键理解**：第一层只是"预埋管道"——它只决定"要不要为某个模块留接口"，**不决定任何行为**。真正干活的是第三层。所以本工程现在把 `BswMCanSMEnabled`、`BswMComMEnabled`、`BswMEcuMEnabled` 都打开为 `true`，但因为没有任何 Rule/ActionList，这些"管道"通到空气里，不会产生任何仲裁动作。

#### 7.0.2 `BswMxxxEnabled` 这一类开关的统一原理（先看懂一个，其余全是同类）

| 项 | 内容 |
|---|---|
| **目标** | 把"BswM 与某个 BSW 模块之间的耦合"做成**编译期可裁剪**的选项，避免为一个没用到的模块白付 ROM/RAM/CPU 代价。 |
| **用途** | 工程里用了哪个模块、需要 BswM 参与它的模式仲裁，就把对应开关置 `true`；没用到的必须置 `false`。 |
| **设计机制** | 取 `true` 时，生成期会为该模块生成：(a) 一组**模式请求端口**（把该模块的状态/请求接进 BswM）；(b) 模块状态变化时**回调进 BswM 的入口**；(c) 允许在 ActionList 中调用该模块服务的**动作项**。取 `false` 时，上述代码、回调、配置数组**全部不生成**，`BswM.h` 中相关宏为 `STD_OFF`，链接后器件里根本不存在这段逻辑。 |
| **副作用（必须知道）** | 一个模块的开关为 `false`，即使你事后在 Rule 里写了以它为条件的规则，也**无法编译/无法生效**——因为端口不存在。所以开关层的取值必须**先于**规则层确定。 |

> 生成物说明：本工程 `Appl/GenData/` 为空，尚未生成代码，因此这里不列具体生成文件名（不同 MICROSAR 版本命名可能不同）。

---

### 7.1 `BswMGeneral` 容器：21 个布尔开关 + 1 个枚举

所在路径：`/ActiveEcuC/BswM/BswMGeneral`（【工程实测】`Config/ECUC/S32K1X_Cfg_Project_BswM_ecuc.arxml`）

#### 7.1.1 模式通道开关（决定"跟谁打交道"）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理（生成期 / 运行期） |
|---|---|---|---|---|---|
| 1 | `BswMCanSMEnabled` | **true** | "要不要听 CanSM 的 CAN 通信状态" | 目标：让 BswM 能按"CAN 能否通信"做仲裁（如通信就绪后才允许全通信）。作用：启用 CanSM 模式请求端口 + CanSM→BswM 的通知入口。 | 生成期：为 CanSM 生成端口与回调，`BswM.h` 中相关开关为 `STD_ON`。运行期：CanSM 状态机（NO_COMMUNICATION / SILENT / FULL_COMMUNICATION）变化 → 回调 BswM → BswM 重新评估受该端口影响的 Rule。置 `false`：BswM 完全感知不到 CAN 通信状态，相关 Rule 无法建立。 |
| 2 | `BswMComMEnabled` | **true** | "要不要跟 ComM 打交道" | 目标：让 BswM 参与"通信模式"的仲裁。作用：启用 ComM 模式请求端口，BswM 可接收 ComM 的模式请求，也可在 ActionList 中调用 ComM 的服务控制通道通信模式。 | 生成期：生成 ComM 端口 + `BswM_<...>ComM...` 回调/动作项。运行期：ComM 在"用户请求通信"时把状态告知 BswM；BswM 判定允许后再由动作列表下发。置 `false`：ComM 与 BswM 之间无耦合，通信模式只能由 ComM 自行决定。 |
| 3 | `BswMDcmEnabled` | **false** | "要不要让诊断参与仲裁" | 目标：诊断进入时（如默认会话→扩展会话）可改变通信行为（如抑制周期发送、进入编程会话前准备）。作用：启用 Dcm 模式请求端口。 | 生成期：为 Dcm 生成端口与回调。运行期：Dcm 会话/通信模式变化 → 通知 BswM。本工程【工程实测】EcuC 中**没有 Dcm 模块配置**，故此值 `false` **与现状一致**；将来加诊断栈时须改 `true`。 |
| 4 | `BswMDevErrorDetect` | **true** | "开发期要不要做自检" | 目标：开发/调试期尽早暴露调用错误（空指针、非法模式值、未初始化调用）。作用：BswM 的 API 前置参数/状态检查代码被编译进去，出错时调 `Det_ReportError`。 | 生成期：受此开关控制生成/裁剪 DET 检查代码（`STD_ON/STD_OFF`）。运行期：命中错误 → `Det_ReportError(BswM_...)` → Det 钩子（本工程 Det 已配置）。置 `false`：错误被静默忽略，**量产常置 false 省代码，但调试期必须 true**。 |
| 5 | `BswMEcuMEnabled` | **true** | "要不要跟 EcuM 状态机联动" | 目标：让 BswM 按 EcuM 的启动/运行/睡眠/关机阶段决策。作用：启用 EcuM 模式请求端口（UP/RUN/WAKEUP/SLEEP/SHUTDOWN 等）。 | 生成期：生成 EcuM 端口 + 回调。运行期：EcuM 状态迁移 → 通知 BswM → BswM 触发对应 Rule（例如 RUN 阶段才允许 CAN 通信、SHUTDOWN 前先停通信）。本工程 EcuM 已配置 → 取值合理。置 `false`：BswM 与 ECU 生命周期脱耦，无法按启动/关断阶段调度。 |
| 6 | `BswMEthIfEnabled` | **false** | "要不要听以太网链路状态" | 目标：按 EthIf 端口链路状态决定上层通信是否允许。作用：启用 EthIf 模式请求端口。 | S32K148 无以太网外设，工程内也无 EthIf 配置 → 置 `false` **正确**；若置 `true` 会生成无用端口，且通常伴随链接/配置错误。 |
| 7 | `BswMEthSMEnabled` | **false** | "要不要跟以太网状态管理联动" | 目标：以太网链路睡眠/唤醒仲裁。作用：启用 EthSM 模式请求端口。 | 同 #6，无以太网 → `false` **正确**。 |
| 8 | `BswMFrSMEnabled` | **false** | "要不要跟 FlexRay 状态管理联动" | 目标：FlexRay 通信调度与 BswM 联动。作用：启用 FrSM 模式请求端口。 | S32K148 无 FlexRay → `false` **正确**。 |
| 9 | `BswMGenericRequestEnabled` | **false** | "要不要开放一个万能的 `BswM_RequestMode()` 给人用" | 目标：允许 SWC/应用代码（或测试脚本）直接用"模块+模式"发请求，把外部事件引入仲裁。作用：生成通用请求 API。 | 生成期：生成 `BswM_RequestMode()` 及其参数校验（与 #4/#21 联动）。运行期：调用者传入 `(module, mode)` → BswM 更新对应端口 → 触发 Rule 重评估。置 `false`：该 API 不存在，只有配置好的模块自己能影响 BswM。**学习/调试阶段建议打开**，否则无法从应用层挑动 BswM。 |
| 10 | `BswMJ1939DcmEnabled` | **false** | "要不要接 J1939 诊断状态" | J1939 诊断（重型车协议）的通信状态参与仲裁。 | 本工程不用 J1939 → `false` **正确**。 |
| 11 | `BswMJ1939NmEnabled` | **false** | "要不要接 J1939 网络管理状态" | J1939 Nm 的状态参与仲裁。 | 同上，`false` **正确**。 |
| 12 | `BswMLinSMEnabled` | **false** | "要不要听 LIN 状态管理" | LIN 睡眠/唤醒状态参与仲裁。 | S32K148 工程内无 LinSM 配置 → `false` **正确**。 |
| 13 | `BswMLinTPEnabled` | **false** | "要不要接 LIN 传输层状态" | LIN 诊断传输层就绪状态参与仲裁。 | 同上，`false` **正确**。 |
| 14 | `BswMNmEnabled` | **false** | "要不要让网络管理参与睡眠/唤醒仲裁" | 目标：由 Nm 的网络请求决定 ECU 是否保持唤醒（典型"总线有请求就不睡"）。作用：启用 Nm 模式请求端口。 | 生成期：生成 Nm 端口 + 回调。运行期：Nm 收到网络请求/释放 → 通知 BswM → BswM 决定是否允许 EcuM 睡眠。本工程【工程实测】`Nm`/`CanNm` 只出现在模板文件 `ecuc.Initial.arxml`，既没有独立 `*_Nm_ecuc.arxml`，也未被 `ECUC-VALUE-COLLECTION` 引用 → 视为**未激活**，故 `false` 可接受；但若后续启用 CanNm/Nm，**必须同步改 `true`**，否则网络请求无法阻止 ECU 睡眠。 |
| 15 | `BswMNvMEnabled` | **false** | "要不要把 NVM 作业状态纳入仲裁" | 目标：关机前等 NvM 写完成（典型的"先存再睡"）。作用：启用 NvM 作业模式请求端口。 | 运行期：NvM 有写作业/写完成/写失败 → 通知 BswM → BswM 决定是否推迟睡眠或触发关机序列。本工程未配 NvM → `false` 合理。 |
| 16 | `BswMPduREnabled` | **false** | "要不要按 PDU 路由组控制收发" | 目标：按 PDU Group 批量启停通信（部分网络/按需通信）。作用：启用 PduR 模式请求端口，使 BswM 能整体启停某个路由路径组。 | 生成期：生成 PduR 端口 + 动作项。运行期：BswM 动作列表调用 PduR 启停组 → PduR 打开/关闭整组 PDU 的收与发。本工程【工程实测】PduR 已配置（80 个参数）却把此开关置 `false` → **需按需求确认**：若需要"按组启停通信"必须改 `true`；若只做整体通信开关则由 ComM 层面完成，可暂不打开。 |
| 17 | `BswMRuleControlEnabled` | **false** | "要不要允许运行期开关某条规则" | 目标：运行期动态启用/禁用某条 Rule（如标定/测试时临时屏蔽某策略）。作用：生成规则控制 API。 | 生成期：为每条规则生成可控句柄与 API。运行期：调用后该规则不再被评估。置 `false`：规则一旦生成就是静态生效，只能靠重新配置/重新编译改变。**量产一般 `false`，标定/调试可开**。 |
| 18 | `BswMSdEnabled` | **false** | "要不要接服务发现状态" | SOME/IP 服务发现状态参与仲裁（以太网场景）。 | 无以太网 → `false` **正确**。 |
| 19 | `BswMVersionInfoApi` | **false** | "要不要生成读版本号的函数" | 目标：支持 `BswM_GetVersionInfo()`，供诊断/产线读取模块版本（AUTOSAR 标准要求可选提供）。作用：生成版本信息结构体与 API。 | 生成期：`BswM_GetVersionInfo` 与其常量数据被编入；置 `false` 则完全不存在。**建议与全工程其它模块保持统一**（若其它模块都开了版本 API，这里也建议开）。 |
| 20 | `BswMWdgMEnabled` | **false** | "要不要接看门狗监督结果" | 目标：监督失败时由 BswM 做收尾（如先停止通信再复位）。作用：启用 WdgM 模式请求端口。 | 运行期：WdgM 报本地/全局监督失败 → 通知 BswM → BswM 触发"进入安全/复位"动作列表。本工程未配 WdgM → `false` 合理。 |

#### 7.1.2 行为与实现开关（不是"通道"，而是"BswM 自身怎么工作"）

| # | 参数 | 当前值 | 通俗含义 | 目标 / 作用 | 原理 |
|---|---|---|---|---|---|
| 21 | `BswMModeCheck` | **true** | "别人送进来的模式值要不要验一遍再收" | 目标：拦住非法模式值，避免错误仲裁（错误仲裁比不仲裁更危险）。作用：在模式请求处理处插入合法性检查，不合法则报告/忽略。 | 生成期：在端口处理代码中插入"值是否属于该端口允许集合"的判断（与 `BswMDevErrorDetect` 配合上报）。取 `true`：多几个比较指令、更安全，**推荐开发与小工程开启**；取 `false`：完全信任调用方，省指令，适合已充分验证且追求极致效率的场合。 |
| 22 | `BswMActionListQueueSearchAlgorithm` | **LINEAR_SEARCH** | "待执行动作列表排队时，用什么方式找位置/查重" | 目标：在"多个模式请求几乎同时到达"时，把待执行的动作列表排成队列并合并重复项，用合适的查找算法平衡"代码体积 vs 执行时间"。 | 机制：BswM 内部维护动作列表队列；新请求到来时要在队列中查找是否已有同一动作列表（需合并/升级优先级）。`LINEAR_SEARCH`=**逐个线性比较**：代码最小、无需额外索引结构、规则/动作列表数量少时最快也最简单；规则数量多（经验上几十条以上）时，队列查找会成为 `BswM_MainFunction` 的固定开销，此时应改用带索引/排序的查找实现（如哈希或有序二分）。**本工程规则数为 0，线性查找是唯一合理选择**。<br>⚠ 说明：该枚举的完整字面量集合需查 SIP 里的 BswM BSWMD；工程内不含 BSWMD，故此处只对实际使用值 `LINEAR_SEARCH` 与"另一类索引式查找"做原理级对比，不虚构其它枚举名。 |

#### 7.1.3 `BswMCommonData`（子容器，当前 0 个参数）

| 项 | 内容 |
|---|---|
| **目标** | 提供一个"公共/共享数据区"，让各端口、规则、动作列表之间共享的状态（如上一轮评估结果、队列头尾指针、公共运行标志）集中存放，便于生成器统一布局。 |
| **作用** | 生成期把 BswM 内部共享变量归到一处，方便按需裁剪、便于对齐/优化；配置期允许你为共享数据指定参数（本版本工程中该容器下无参数）。 |
| **原理** | 它是 `BswMGeneral` 的子容器（`/MICROSAR/BswM/BswMGeneral/BswMCommonData`），本身不含业务逻辑；【工程实测】当前为空 = 没有需要显式配置的共享数据（因为还没有任何规则，也就没有共享状态需求）。 |

#### 7.1.4 `BswMGeneration`（代码生成优化开关，6 项）

> 定位：这一组**不是功能配置**，而是"生成器怎么把配置变成 C 代码"的策略开关（MICROSAR 通用生成选项）。改它不改变 BswM 行为语义，只改变**生成的代码形态**（体积/速度/可调试性/安全性）。

| # | 参数 | 当前值 | 目标 | 作用 / 原理 | 取舍（true vs false） |
|---|---|---|---|---|---|
| 1 | `BswMOutOfBoundsWriteSanitizer` | **false** | 防止生成代码**写**数组越界 | 生成期在数组写入处插入边界判断；越界时走安全路径（上报/忽略）而不是踩内存。 | `true`：更安全（功能安全常用），付 ROM + 若干比较指令；`false`：省资源，依赖配置本身正确。**调试期建议 `true`，量产按安全等级决定**。 |
| 2 | `BswMOutOfBoundsReadSanitizer` | **false** | 防止生成代码**读**数组越界 | 同 #1，作用于读取路径。 | 同上。 |
| 3 | `BswMReduceConstantData2Define` | **true** | 把只读常量数据从"数组"改成"宏常量" | 生成期输出 `#define` 而非 `const` 数组，编译器可在编译期直接折叠；省 RAM、常省 ROM、访问更快。 | `true`：省空间、速度快、但调试器里看不到变量、不能取地址、改值需重编；`false`：保留数组，便于调试/在线标定，占空间。**量产推荐 `true`，调试可临时 `false`**。 |
| 4 | `BswMReduceDataByStreaming` | **false** | 用"流式生成"替代大静态表，压缩 ROM | 生成期把大块静态配置数据改为按需展开（流式输出）形式，显著减小 ROM 占用。 | `true`：ROM 更省，但执行路径变复杂、可读性/可调试性下降；`false`：数据以静态表直出，直观、易调试、占 ROM。**小工程保持 `false` 最省心**。 |
| 5 | `BswMBoolDataInArrayOfStructStrategy` | **BITMASKING** | 决定"结构体数组里的布尔成员怎么存" | `BITMASKING`：把同一结构体中的多个布尔量**压缩进同一字节的不同 bit**，用掩码读写，节省 RAM。与之相对的策略是不打包（每个布尔独占一个域），代码直观但更占空间。 | 当前 `BITMASKING`：省 RAM，代价是每次读写都要"与/或掩码"，且调试器里看不到独立变量。<br>⚠ 该枚举完整字面量集合需查 SIP BSWMD（工程内无 BSWMD），此处不虚构替代项名称，只说明两类策略的本质差异。 |
| 6 | `BswMInterfacesForDeactivatedData` | **false** | 已关闭/未使用的数据要不要也生成访问接口 | `true`：即使某端口/规则被关闭，也保留其接口与数据结构（API 稳定、便于"关掉再打开"而不改动上层代码）；`false`：彻底不生成，最小化代码与数据。 | 当前 `false`，与本工程"大量模块开关为 false"的现状自洽；若做产品化且需频繁切换功能开关，可改 `true` 以保持接口稳定。 |

---

### 7.2 开关取值与工程实际模块的一致性核对（【工程实测】）

| 开关 | 当前值 | 对应模块是否在本工程 EcuC 中激活 | 一致性判断 |
|---|---|---|---|
| `BswMCanSMEnabled` | true | CanSM 有独立配置文件 | ✅ 一致 |
| `BswMComMEnabled` | true | ComM 有独立配置文件 | ✅ 一致 |
| `BswMEcuMEnabled` | true | EcuM 有独立配置文件 | ✅ 一致 |
| `BswMDevErrorDetect` | true | Det 有独立配置文件 | ✅ 一致 |
| `BswMDcmEnabled` | false | 无 Dcm 配置 | ✅ 一致 |
| `BswMEthIf/EthSM/FrSM/LinSM/LinTP/J1939Dcm/J1939Nm/Sd` | false | 均无对应模块配置 | ✅ 一致 |
| `BswMNvMEnabled` | false | 无 NvM 配置 | ✅ 一致 |
| `BswMWdgMEnabled` | false | 无 WdgM 配置 | ✅ 一致 |
| `BswMNmEnabled` | false | `Nm`/`CanNm` 仅出现在模板 `ecuc.Initial.arxml`，无独立配置文件、未被 `ECUC-VALUE-COLLECTION` 引用 → 未激活 | ✅ 一致（但启用 CanNm/Nm 时必须同步改 true） |
| `BswMPduREnabled` | false | **PduR 已激活**（`S32K1X_Cfg_Project_PduR_ecuc.arxml`，80 个参数） | ⚠ **需确认**：若要"按 PDU 组启停通信"须改 true |
| `BswMGenericRequestEnabled` | false | —（与模块无关） | ⚠ 学习/调试建议改 true |
| `BswMRuleControlEnabled` / `BswMVersionInfoApi` | false | —（与模块无关） | ◻ 视产品需求 |

---

### 7.3 尚未配置的容器（真正"干活"的部分）：角色与机制

> 【工程实测】以下容器在本工程 BswM 中**实例数均为 0**。且工程内不含 BSWMD（定义位于外部 SIP），**无法核对参数级定义**，因此本节只讲每个容器的角色与设计机制，不虚构具体参数名。

| 容器 | 角色 | 目标 | 设计机制 |
|---|---|---|---|
| **模式请求端口**（各模块专用，如 CanSM/ComM/EcuM/Nm/Dcm 端口） | 输入 | 把"某个模块当前处于什么模式/在请求什么模式"变成 BswM 可判断的输入量 | 由 7.1.1 的开关决定是否生成；端口值由被订阅模块在状态变化时更新（回调驱动），或由 BswM 周期性查询；端口更新后标记"需要重评估规则"。 |
| **模式条件（ModeCondition）** | 判断 | 把一条规则所需的"条件"表达为可求值表达式 | 引用某个端口 + 比较方式（等于/不等于/大于等）+ 参考值，并可做"取反"；多条条件之间按 AND/OR 组合成一条规则的前置条件。 |
| **规则（Rule）** | 决策 | 定义"条件成立 → 执行哪些动作"，并用优先级解决冲突 | 规则带有**优先级**（高优先级先评估，命中即抑制低优先级以免互相打架）和**初始化是否执行**标记；当条件由"不成立"变为"成立"（边沿触发）时排队执行其动作列表，而不是每轮都执行。 |
| **动作列表（ActionList）+ 动作项（ActionListItem）** | 输出 | 把决策落成对其它 BSW 的实际调用 | 动作项按顺序执行，内容形如"请求 ComM 全通信""禁止 CanSM 通信""启停 PDU 组""请求 EcuM 睡眠""触发另一条规则"等；动作列表排队执行（与 7.1.2 #22 的查找算法直接相关）。 |
| **数据类型（模式值类型）** | 约束 | 限定每个端口可接受的模式取值范围，让工具能做取值校验 | 为端口定义枚举/取值范围，供 `BswMModeCheck`（#21）在运行期做合法性判断。 |

**本工程缺口的实际后果（【工程实测】）**

| 观察 | 含义 |
|---|---|
| `BswM_Init` / `BswM_InitMemory` 已在 `Config/ECUC/S32K1X_Cfg_Project_EcuC_ecuc.arxml` 的 `EcucGeneral/BswInitialization` 中登记（头文件 `BswM.h`、配置类型 `BswM_ConfigType`、配置指针 `BswM_Config_Ptr`） | 启动阶段会被初始化，但初始化的是"空配置" |
| Os 配置（`S32K1X_Cfg_Project_Os_ecuc.arxml`）中**没有任何 `BswM` 引用** | **`BswM_MainFunction` 尚未映射到任何 OS Task** → 即使以后配了规则，也不会被周期调度执行 |
| 模块配置的 `IMPLEMENTATION-CONFIG-VARIANT = VARIANT-PRE-COMPILE` | 与第 2/3 章的"单配置集"结论互相印证（编译前裁剪，无需运行时加载配置集） |

---

### 7.4 正确的配置顺序（推荐做法 + 为什么）

| 步 | 做什么 | 为什么必须这个顺序 |
|---|---|---|
| 1 | 按"EcuC 里实际激活了哪些模块"决定 7.1.1 的 20 个开关 | 开关决定端口是否存在；先定开关，后面才不会白配 |
| 2 | 建模式请求端口（7.3 第一行） | 端口是条件的输入，没有端口就写不出条件 |
| 3 | 定义模式值数据类型 | 端口值域要能被 `BswMModeCheck` 校验 |
| 4 | 写模式条件 | 条件依赖端口 + 值域 |
| 5 | 写规则（含优先级、初始化执行标记） | 规则依赖条件；优先级决定冲突时的胜负，**必须显式设计** |
| 6 | 写动作列表与动作项 | 动作是规则的"出口"，要调用哪些 BSW 服务在此确定 |
| 7 | 在 Os 中把 `BswM_MainFunction` 映射到周期任务 | BswM 是"周期性评估"的模块，不调度 = 不工作 |
| 8 | 生成 + 校验（Consistency Check） | 验证端口↔条件↔规则↔动作的引用闭合，以及本章第 7.2 的一致性核对表 |

> 小结：**7.1 的 28 个参数只决定"BswM 长什么样、能连到谁"，7.3 才是"BswM 干什么"。** 你现在改动 7.1 里的任何开关都不会改变 ECU 行为，因为还没有规则去使用它们。

---

## 8. 一句话回答

> 该提示说的是"BswM 的模块容器在 BSWMD 里被定义为**每个配置集一份**"，本质是**定义说明 + 配置集数量一致性提示**，不是参数取值错误。你的工程是单配置集（Post-Build 关闭、BswM 只有 1 份实例），**保持现状、确认(Acknowledge)即可**；只有当它升级为 Error 时，才需检查重复实例 / 残留配置集 / 被误开的 Post-Build 选项。另外别忘了：当前 BswM 还没有任何 Rule/ActionList，属于另一件待办。

（若需更精确定性，请把 Validation 视图里该条目的 **Severity + Message Id + Origin** 三列内容发我。）
