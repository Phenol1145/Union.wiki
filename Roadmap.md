# Union 发布路线图

[返回首页](https://github.com/Phenol1145/Union/wiki) · [安装已发布的 2.0.0](https://github.com/Phenol1145/Union/wiki/Installation) · [实现总览 #63](https://github.com/Phenol1145/Union/issues/63) · [独立验收 #64](https://github.com/Phenol1145/Union/issues/64)

**主版本计划按 2.1、2.2、2.3、2.4 的顺序交付。** 次版本的维护任务单独管理。 先复核上个版本的实际交付，再开始下一版实现。 在 [GitHub 里程碑](https://github.com/Phenol1145/Union/milestones)中跟踪版本范围与议题完成率。已发布的安装包请看[正式发行版](https://github.com/Phenol1145/Union/releases)，当前功能见[架构与功能](https://github.com/Phenol1145/Union/wiki/Architecture-and-Features)。

每个计划版本各有一份里程碑，包含 Gemini 实现与 GPT 独立验收的所有层级。[常开总览 #63](https://github.com/Phenol1145/Union/issues/63) 跨版本保留。详见[版本管理规则](https://github.com/Phenol1145/Union/blob/main/COLLABORATION.md#每个版本使用一个里程碑)。

## 当前发行状态

- 日常使用请选 [2.0.0 稳定版](https://github.com/Phenol1145/Union/releases/tag/v2.0.0)。Apple Silicon Mac 可选 [2.1.0-rc.1 预发行](https://github.com/Phenol1145/Union/releases/tag/v2.1.0-rc.1) · [隔离试用与回退](https://github.com/Phenol1145/Union/wiki/RC-2.1.0-rc.1)。下载物复验见 [#260](https://github.com/Phenol1145/Union/issues/260)。
- 依据[发行规则](https://github.com/Phenol1145/Union/blob/main/docs/guide/release-policy.md)，Alpha 核对构建、安装、运行与基本数据保护。Beta 和 RC 须通过范围内的核心路径、安装和安全回退验证，披露已知限制。Stable 需对承诺组合执行真实升级、数据保留与回退验证。预发行继续使用 2.1 里程碑，保留 2.2 的正式交付前置。
- 数据、越权、凭据和安全恢复问题阻断受影响范围。单轮性能波动或额外 CI 入口缺少演练须记录跟踪。未验证的平台暂不公布为受支持。

## Union 2.1 · 从 UniGateway 开始

[2.1 里程碑](https://github.com/Phenol1145/Union/milestone/2) · [独立验收 #64](https://github.com/Phenol1145/Union/issues/64)

2.0.0 已有命令行和本机管理网页，两者随同一个包交付。用户在 VS Code 中仍按需安装多个扩展。2.1 将首次下载、组件选择和后续恢复连起来，让用户只安装自己要用的部分。

| 入口 | 2.1 计划支持的工作 |
| --- | --- |
| [UniGateway CLI #98](https://github.com/Phenol1145/Union/issues/98) | 无需图形环境即可安装、运行、诊断和回退两个引擎 |
| [UniGateway 管理 UI #99](https://github.com/Phenol1145/Union/issues/99) | 单独选装管理界面，查看软件包、服务、健康、路由及授权 |
| [Union 独立工作台 #110](https://github.com/Phenol1145/Union/issues/110) | 延续 OneLook 的独立应用定位，无需 VS Code 或管理 UI 就能打开工作区，使用导图、表格、文献和计算等 18 个模块 |
| [VS Code 单宿主 #65](https://github.com/Phenol1145/Union/issues/65) | 在编辑器中只装一个 Union 扩展，按工作区选择子插件，按需加载功能 |

两个界面互相独立。用户可以只用 CLI、加装任一界面，或同时安装两者。工作台使用业务权限，管理界面使用管理权限。关闭或移除界面时，后台任务应继续运行。

[首次引导 #112](https://github.com/Phenol1145/Union/issues/112) 覆盖用户手中只有初始下载物的情况，包括离线、已有实例、中途退出和恢复。[分包交付 #100](https://github.com/Phenol1145/Union/issues/100) 负责验证旧版迁移与回退。[多平台适配 #113](https://github.com/Phenol1145/Union/issues/113) 汇总支持矩阵与 Apple Silicon Mac 实机记录，扩展平台见 2.1.1。

### 验证顺序

[GitHub Actions 分组测试 #114](https://github.com/Phenol1145/Union/issues/114) 先建立两个可以分别运行的基本功能子组，再接入性能与安全测试。操作系统和处理器架构作为各组的运行维度。

| 测试组 | 独立核查内容 |
| --- | --- |
| [基本功能 · 引擎本体](https://github.com/Phenol1145/Union/issues/123) | 网关、命令行、管理界面、双引擎运行和跨引擎交接 |
| [基本功能 · 插件](https://github.com/Phenol1145/Union/issues/124) | 18 个模块、独立工作台、VS Code、工作流与 MCP 入口 |
| [性能](https://github.com/Phenol1145/Union/issues/119) | 相同环境下比较启动、响应、吞吐和资源占用 |
| [安全](https://github.com/Phenol1145/Union/issues/120) | 授权与撤销、工作区隔离、包完整性、日志脱敏和自动化权限 |

计划按同一提交和候选包核对必要测试。未运行、被跳过或没有真实宿主的项目须注明原因。Gemini 可直接提交并用完整 SHA 回链议题，负责实现和自测。GPT / Codex 负责独立复验、修复及复测，在验收单记录实际结果。

## Union 2.1.1 · 兼容性与可靠性维护

[2.1.1 维护版](https://github.com/Phenol1145/Union/milestone/5) · [Gemini 实现 #258](https://github.com/Phenol1145/Union/issues/258) · [GPT 独立验收 #259](https://github.com/Phenol1145/Union/issues/259)

接续 2.1.0 正式版交付。扩展平台须各自通过原生安装、升级与恢复验收。维护项若影响承诺的数据安全、权限或核心功能，立即回到 [#64](https://github.com/Phenol1145/Union/issues/64) 重新裁决。

| 维护项 | 实现 | 复验 |
| --- | --- | --- |
| Intel Mac、Windows、Linux | [#261](https://github.com/Phenol1145/Union/issues/261)、[#143](https://github.com/Phenol1145/Union/issues/143)、[#144](https://github.com/Phenol1145/Union/issues/144) | [#268](https://github.com/Phenol1145/Union/issues/268) |
| macOS 下 UniFlowEngine 的轮询吞吐量 | [#262](https://github.com/Phenol1145/Union/issues/262) | [#269](https://github.com/Phenol1145/Union/issues/269) |
| CI 手动、定时和共享契约变更演练 | [#263](https://github.com/Phenol1145/Union/issues/263) | [#270](https://github.com/Phenol1145/Union/issues/270) |
| VS Code 1.85 偶发退出异常 | [#264](https://github.com/Phenol1145/Union/issues/264) | [#271](https://github.com/Phenol1145/Union/issues/271) |
| 窗口交互、文档批注与离线重试 | [#265](https://github.com/Phenol1145/Union/issues/265) | [#272](https://github.com/Phenol1145/Union/issues/272) |
| 工作台跨端交接与备份范围 | [#266](https://github.com/Phenol1145/Union/issues/266) | [#273](https://github.com/Phenol1145/Union/issues/273) |
| 磁盘不足与远端恢复演练 | [#267](https://github.com/Phenol1145/Union/issues/267) | [#274](https://github.com/Phenol1145/Union/issues/274) |

## Union 2.2 · 交互引擎、凭据管理与前端选择

[2.2 里程碑](https://github.com/Phenol1145/Union/milestone/1) · [独立验收 #147](https://github.com/Phenol1145/Union/issues/147)。发布日期待定。只有 2.1 完成交付、[首轮验收 #64](https://github.com/Phenol1145/Union/issues/64) 明确通过并核对交付记录后，以下工作才进入实现。

- **UniGateway 前端选择**　在交互式启动时，如果尚未安装图形前端，即使引擎已经就绪，也会提示一次。可以选择管理 UI、Union 独立工作台、VS Code 扩展，或选择“继续使用命令行，不再提示”。之后可主动改选。安装前会请求确认。无桌面环境、脚本和健康检查不会等待输入。[实现 #193](https://github.com/Phenol1145/Union/issues/193) · [专题验收 #194](https://github.com/Phenol1145/Union/issues/194)。
- **[UniGateway 凭据管理](https://github.com/Phenol1145/Union/wiki/Gateway-Credentials)**　自有加密库存储 API Key 与邮箱凭据，用户按设备选择是否使用系统快捷解锁。没有交互引擎也能管理凭据。[实现 #181](https://github.com/Phenol1145/Union/issues/181) · [专题验收 #182](https://github.com/Phenol1145/Union/issues/182)。
- **[UniInteractionEngine](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine)**　先验证低功耗待命和权限隔离，再提供桌宠、鼠标跟随与语音，最后验证 Computer Use。[人格化对话与执行会话分开](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine#设计原则)，本机急停、结束对话与取消任务分别处理。交互引擎不能替用户解锁凭据库。[实现 #146](https://github.com/Phenol1145/Union/issues/146) · [专题验收入口](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine#怎样排期)。

## Union 2.3 · 便携分片主库与自定义证明内核

[2.3 里程碑](https://github.com/Phenol1145/Union/milestone/3) · [Gemini 实现 #195](https://github.com/Phenol1145/Union/issues/195) · [GPT 独立验收 #196](https://github.com/Phenol1145/Union/issues/196) · [便携主库与证明内核](https://github.com/Phenol1145/Union/wiki/Portable-Library)

计划在 2.2 完成交付且 [#147](https://github.com/Phenol1145/Union/issues/147) 通过后推进，发布日期待定。

- **[UniGateway Seed 换机引导](https://github.com/Phenol1145/Union/wiki/Gateway-Seed)。** 在旧设备一键选择全部可导出凭据，统一确认后将设置和所选凭据存入单个加密文件。新设备只需安装 UniGateway 即可先离线恢复，再重连主库。[实现 #223](https://github.com/Phenol1145/Union/issues/223) · [独立验收 #224](https://github.com/Phenol1145/Union/issues/224)。
- **主库可放在自己的云盘、移动硬盘或 U 盘，采用「先主动、后被动」两级分片。** L1 主动分片以仓库为单位（默认单文件即对应一个分片），直接划定查询范围、独立提交头与离线边界，跨库引用采用显式版本指针按需解析；仅当单个仓库体积过大时，才在库内自动触发 L2 被动分片（小根索引、分页目录与不可变图/张量/证据块）。按对象取片与普通同步目录分别验收。
- **GraphDB 与 TensorDB 共用一个提交。** 自建图查询和张量分块，与成熟后端对照，实测通过后再决定默认启用范围。
- **两类证明扩展。** 可以用 Lean 复核领域规则，也可按库显式指定独立内核。库中记录的默认选择不会在新设备上自动执行。

## Union 2.4 · 分布式工作流与计算资源管理

[2.4 里程碑](https://github.com/Phenol1145/Union/milestone/4) · [Gemini 实现 #228](https://github.com/Phenol1145/Union/issues/228) · [GPT 独立验收 #229](https://github.com/Phenol1145/Union/issues/229) · [分布式工作流与计算资源管理](https://github.com/Phenol1145/Union/wiki/Distributed-Workflows)

在 2.3 实际交付、[#196](https://github.com/Phenol1145/Union/issues/196) 通过并核准开工记录后开发。发布日期待定。

- **先验算一次短任务。** 在 UniLab 或 CLI 固定输入，选择本地或已授权 SSH 工作站。对照数据、传输范围和回执。[首条路径 #242](https://github.com/Phenol1145/Union/issues/242) · [独立复验 #243](https://github.com/Phenol1145/Union/issues/243)。
- **再支持长任务。** 并行接入[远端 UniFlowEngine](https://github.com/Phenol1145/Union/issues/244)、[Slurm 调度](https://github.com/Phenol1145/Union/issues/246)和[多入口交互](https://github.com/Phenol1145/Union/issues/248)。远端受理、计算完成与结果入库分别显示，失联不自动重派。
- **最后验证跨设备与回退。** 新设备重新核对目标和权限，再查回可追溯的作业。按平台和后端分别登记实测范围、资源开销与恢复结果。

## 参与反馈

任何用户都可以[提交 Issue](https://github.com/Phenol1145/Union/issues/new/choose) 反馈。目前仅仓库协作者可以提交 Pull Request，暂不接受外部 PR。请阅读[协作守则](https://github.com/Phenol1145/Union/blob/main/COLLABORATION.md)。如果建议已有对应议题，直接在原单描述使用场景和期望行为即可。
