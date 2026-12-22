# Union 2.4 · 分布式工作流与计算资源管理

**开发计划，尚未交付。** [2.4 里程碑](https://github.com/Phenol1145/Union/milestone/4) · [Gemini 实现 #228](https://github.com/Phenol1145/Union/issues/228) · [GPT 独立验收 #229](https://github.com/Phenol1145/Union/issues/229) · [版本路线图](https://github.com/Phenol1145/Union/wiki/Roadmap)

在笔记本上选择一份材料数据，把计算交给自己获准使用的工作站或集群，回来后能看清用了哪份数据、运行到哪一步、结果保存在哪里。对话可以继续，退出编辑器也不会被误解为取消计算。

开工条件为 2.3 实际交付、[#196](https://github.com/Phenol1145/Union/issues/196) 通过，且本轮开工复核明确放行。当前只安排设计和验收，发布日期待定。议题本身不授权访问个人设备、使用真实账户或分配付费资源。

## 第一条要跑通的路径

1. 在 UniLab 选中一个已保存的三原子测量任务。用 A(0,0,0)、B(1,0,0)、C(1,1,0) 作为合成坐标，单位 Å。
2. 选择本地或一台已登记的 SSH 工作站。预览目标、账号、实际动作、输入版本、需要传输的内容、计算上限和结果位置。SSH 目标无需安装完整 Union，但须具备所选计算的运行环境。
3. 用户确认后，UniFlowEngine 按独立操作号派发任务。关掉编辑器，再从 CLI 查回同一项工作。中途可以继续聊天或执行另一项互不干扰的任务。
4. 两条路径分别得到 AB = 1 Å、BC = 1 Å、∠ABC = 90°。对照误差、单位和来源。TensorDB 保存有序结果，GraphDB 记录输入修订、动作版本与来源。写回独立结果，不覆盖用户后来修改的输入。
5. 刻意在计算完成后阻断入库。再次恢复时只补传缺失内容或重试入库。若直连任务的执行结果无法核实，显示“结果未知”，禁止静默再算一次。

这条路径是第一个独立验收点。随后并行验证持久作业与多入口交互。首版按工作流节点显式选择一个执行位置。自动挑选最便宜的集群、多人资源市场和无人审批的通用远程终端不在本次范围。

## 谁负责什么

```mermaid
flowchart TB
    U["UniLab · CLI · 工作台 · VS Code · Activepieces · MCP"] --> P["可预览的任务计划"]
    C["人格化对话"] -->|"选定目标与材料"| P
    P --> W["UniGateway 核对身份、范围与授权"]
    W --> F["UniFlowEngine 独立执行会话"]
    F --> L["本地受限执行"]
    F --> S["SSH 直连工作站"]
    F --> R["远端 UniFlowEngine"]
    F --> Q["Slurm 调度"]
    F -->|"经网关取固定输入、提交结果"| D["UniDataEngine"]
    D --> T["TensorDB 结果与 GraphDB 来源"]
    F -->|"按权限返回状态和结果引用"| C
```

[2.2 交互原则](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine#设计原则)在这一版继续适用。人格化对话可提出任务，不接管执行权限。一个任务拥有自己的操作号、输入范围和生命周期。点开结果时重新验证权限。皮肤只显示必要状态，不接收主机凭据、原始日志或整个工作区。

| 执行位置 | 适合的工作 | 断线后如何处理 |
| --- | --- | --- |
| 本地 | 受限代码格、轻量计算、离线对照 | 查询本机任务和回执。关闭视图与停止工作进程是两种事件 |
| SSH 直连 | 已登记工作站上的短命令与有界计算 | 不承诺跨休眠续跑。没有可信终态时保留未知，不能只凭连接断开判定失败或成功 |
| 远端 UniFlowEngine | 需要长时间运行、可查回的独立任务 | 远端持久受理后可按能力继续。重连核对两端任务号和计划，不重新派发 |
| Slurm | 需要配额、排队与调度的科研作业 | 按集群、账户、作业号与提交记录核对。调度器受理、排队、重新排队、完成和结果入库分别展示 |

SSH 是与已授权主机通信的途径，Slurm 是作业调度器。通过 SSH 提交给 Slurm 的作业仍按调度器的记录判断状态。[Slurm 提交文档](https://slurm.schedmd.com/sbatch.html)说明拿到作业号时任务可能仍在等待资源。需结合[作业状态](https://slurm.schedmd.com/job_state_codes.html)与[记账记录](https://slurm.schedmd.com/sacct.html)核对。实际能力由目标声明和验收记录决定。

## 任务从提出到入库

| 阶段 | 持久记录与检查 | 出错时的处理 |
| --- | --- | --- |
| 计划与批准 | 用户、工作区、目标身份、用途、动作及参数、输入修订、输出位置、预算和期限 | 任何影响范围的变化使原确认失效。资源不可用时回到选择页 |
| 提交与受理 | 提交前持久记录操作号与计划。远端受理后附上远端任务身份 | 同号同计划查原记录，同号换计划拒绝。响应遗失时先核对，不能以新号自动重投 |
| 计算 | 以执行方真实证据更新排队、运行、完成、失败或取消 | 超时或查不到记录可能只是暂时失联。保留最后已知阶段，单列未知原因 |
| 回收 | 按输出清单核对内容、完整性、来源、体积及允许类型 | 部分传输保留已核实进度。远端内容作为数据处理，不解释为新的命令 |
| 入库 | 复核授权和输入版本，结果、来源与回执共同生效 | 已计算但未保存单列。只恢复未完成阶段，重复回执不产生第二份结果 |

“已提交”“计算完成”和“结果已入库”在界面上分别可见。取消同样区分“已请求”和“已确认”。如果任务在取消到达前自然完成，展示实际结论。查询失联作业时只能查回，不得调用执行入口。对无法确认且需要重跑的任务，必须由用户看清重复执行和额外费用风险，明确创建新任务并保留原记录。

**停止范围。** 结束对话只结束本轮交流和未派发意图。本机交互急停释放当前设备并清空交互动作。取消某个计算任务需要明确的目标、操作号和独立权限。远程撤权会阻止新的访问，已经运行的作业仍需由执行方确认最终状态。

## 资源、授权和换机

- **资源由用户登记。** 启动、查看列表和健康检查不进行网络扫描，不尝试解锁密钥。只对明确选择的目标进行已批准的连接测试。区分未核验、身份变更、凭据锁定、平台不支持和暂时不可达。
- **身份与动作分别授权。** 首次使用须核对可信来源的主机身份，发生变化时停止。选择本机 SSH 密钥引用或本机代理，默认关闭转发。无人值守任务缺凭据或缺确认时返回可解释的状态，不能无故弹出钥匙串。可参考 [OpenSSH 主机校验](https://man.openbsd.org/ssh_config#StrictHostKeyChecking)和[非交互运行](https://man.openbsd.org/ssh_config#BatchMode)。
- **执行边界独立。** 查看资源、连接、传输、运行、查询、取消及本地写回分别检查。使用获准目录、受限账号、版本化命令和显式参数。对话、文档、MCP、Activepieces 模板和远端输出均不能替换已批准的执行内容或改变目标。
- **数据按需传递。** 复用 [2.3 主库](https://github.com/Phenol1145/Union/wiki/Portable-Library)的版本与按需分片。发送前展示缺片、接收方和预估传输量。远端不持有整库路径或写权限。按任务控制时长、并发、数据量和资源上限。无法估价时明确标注未知，不能默认免费。
- **换机先重建信任。** [Seed](https://github.com/Phenol1145/Union/wiki/Gateway-Seed) 只保留允许迁移的资源偏好和逻辑标识，凭据遵守原有可导出策略。安装新机不能自动连接、派发或接管。重新授权后从受信的持久记录查回原作业。无可核实身份时不允许取消或绑定到同名资源。

## 在现有工程上怎样推进

规划基线为集成分支提交 [7271949](https://github.com/Phenol1145/Union/commit/7271949969b6aead7e585d145ebb6c1d916afa38)。开工时必须以 2.3 实际交付版本重新核对。

| 现状 | 本版需要新增的能力 |
| --- | --- |
| [任务服务](https://github.com/Phenol1145/Union/blob/7271949969b6aead7e585d145ebb6c1d916afa38/packages/uniflowengine/README.md) 已有提交、运行、查询、取消、查回与审计 | 增加目标、资源预算、受理记录、远端任务身份和分阶段回执。保留旧任务语义 |
| [现有操作契约](https://github.com/Phenol1145/Union/blob/7271949969b6aead7e585d145ebb6c1d916afa38/packages/uniflowengine/src/index.mjs#L26-L54) 的普通委托范围有限，[代码格](https://github.com/Phenol1145/Union/blob/7271949969b6aead7e585d145ebb6c1d916afa38/packages/uniflowengine/LAB.md) 使用受限 JavaScript | 独立的远程执行契约与受控执行端。保留旧代码格的隔离和授权，不把查看数据等同于可运行远程命令 |
| [远端网关](https://github.com/Phenol1145/Union/blob/7271949969b6aead7e585d145ebb6c1d916afa38/packages/gateway-console/src/remote.mjs#L4-L26) 已可向指定远端转发 RPC | 远端任务需要持久受理和查回。SSH 直连与 Slurm 有各自的状态来源和能力限制 |
| [Activepieces 票据](https://github.com/Phenol1145/Union/blob/7271949969b6aead7e585d145ebb6c1d916afa38/deploy/activepieces/flow-engine.md#L12-L14) 限定已批准输入 | 流程节点只传限时引用，身份、目标和获准命令保留在受信服务内。授权撤销后不能继续使用旧票据 |

## 开发顺序与可验收结果

| 阶段 | 开发安排 | 通过条件 |
| --- | --- | --- |
| 开工核对 | A 核实 2.3，B 定义执行计划 | 可复现数据、容差与资源上限已登记，原有授权不扩大 |
| 先跑通本地与 SSH | C、D、E 并行。C 和 D 完成后接入 F。E 和 F 完成后做 G | 两种后端算出同一组测量值，验证传输范围、失败恢复和不重复入库 |
| 扩展并行任务 | G 经独立验收后，H、I、J 并行。H 与 I 完成后 K 做换机查回 | 两种持久执行环境实际跑通。关闭界面、换机与取消不会串任务或造成重复派发 |
| 联测与交付 | J 和 K 完成后 L 分组复验，M 汇总同一候选 | 平台支持表、故障记录、资源开销、升级及回退可复核。验收和发布分别决定 |

每个实现专题须由对应验收单明确通过。前置关系用 GitHub 原生依赖表示，两棵树分别维护。R4 是协作轮次，发布日期不预设。

下图用同一个字母表示一对实现和复验议题。箭头表示先完成左侧工作再开始右侧工作。

```mermaid
flowchart LR
    A["A 交付核对"] --> B["B 执行计划"]
    B --> C["C 资源与身份"]
    B --> D["D 本地基线"]
    B --> E["E 数据交接"]
    C --> F["F SSH"]
    D --> F
    E --> G["G 首次跨机验算"]
    F --> G
    G --> H["H 远端服务"]
    G --> I["I Slurm"]
    G --> J["J 多入口"]
    H --> K["K 换机查回"]
    I --> K
    J --> L["L 分组复验"]
    K --> L
    L --> M["M 候选交付"]
```

| 专题 | Gemini 实现 | GPT 独立验收 | 前置专题 |
| --- | --- | --- | --- |
| A · 核实 2.3 交付与冻结对照用例 | [#230](https://github.com/Phenol1145/Union/issues/230) | [#231](https://github.com/Phenol1145/Union/issues/231) | 2.3 交付 |
| B · 定义执行计划、后端能力与分权接口 | [#232](https://github.com/Phenol1145/Union/issues/232) | [#233](https://github.com/Phenol1145/Union/issues/233) | A |
| C · UniGateway 资源登记、身份核对与凭据引用 | [#234](https://github.com/Phenol1145/Union/issues/234) | [#235](https://github.com/Phenol1145/Union/issues/235) | B |
| D · 持久化任务与本地执行基线 | [#236](https://github.com/Phenol1145/Union/issues/236) | [#237](https://github.com/Phenol1145/Union/issues/237) | B |
| E · 按需传递输入与原子接收结果 | [#238](https://github.com/Phenol1145/Union/issues/238) | [#239](https://github.com/Phenol1145/Union/issues/239) | B |
| F · SSH 直连执行短任务 | [#240](https://github.com/Phenol1145/Union/issues/240) | [#241](https://github.com/Phenol1145/Union/issues/241) | C、D |
| G · 首条可用路径 · UniLab 与 CLI 跨机计算 | [#242](https://github.com/Phenol1145/Union/issues/242) | [#243](https://github.com/Phenol1145/Union/issues/243) | E、F |
| H · 远端 UniFlowEngine 持久执行与重连 | [#244](https://github.com/Phenol1145/Union/issues/244) | [#245](https://github.com/Phenol1145/Union/issues/245) | G |
| I · Slurm 调度与集群回执 | [#246](https://github.com/Phenol1145/Union/issues/246) | [#247](https://github.com/Phenol1145/Union/issues/247) | G |
| J · 人格化对话、工作台与 Activepieces 的任务交接 | [#248](https://github.com/Phenol1145/Union/issues/248) | [#249](https://github.com/Phenol1145/Union/issues/249) | G |
| K · 跨设备查回、Seed 与凭据撤销 | [#250](https://github.com/Phenol1145/Union/issues/250) | [#251](https://github.com/Phenol1145/Union/issues/251) | H、I |
| L · 分组 CI、成本、可靠性与安全复验 | [#252](https://github.com/Phenol1145/Union/issues/252) | [#253](https://github.com/Phenol1145/Union/issues/253) | J、K |
| M · 同一候选交付、平台清单与回退 | [#254](https://github.com/Phenol1145/Union/issues/254) | [#255](https://github.com/Phenol1145/Union/issues/255) | L |

## 必须给出的验收证据

引擎本体与插件基本功能分别测试，性能和安全单独复验。客户端按 macOS、Windows、Linux 和实际架构登记，执行端另列系统、连接方式、远端服务与调度器版本。SSH 使用隔离工作站，远端 UniFlow 使用独立实例，Slurm 需要真实控制器与执行节点。模拟器、无法测试和已验证的组合分开列示。

同一候选要包含完整 SHA、软件包摘要、输入及结果修订、分阶段耗时与传输量、派发和入库次数、取消与恢复证据。分别注入断线、目标变更、重复回执、撤权、预算耗尽和写回失败。性能比较固定工作负载与网络，调度排队耗时单列。不得在公共日志出现真实主机详情、凭据、私人材料和原始输出。

发现未经授权的执行、重复收费任务、错取消、结果误绑、泄密或不能安全回退时停止放行。缺少平台或真实后端的必要证据，不能宣称已通过。未完成任务要能在升级或回退后安全查回或保留可核查状态。
