# Union 架构与功能

*Think and work in a simplest way*

在表格里写一次公式，在导图里引用它，最后把导图交给没有你资料库的人。Union 想让这几步都简单。编辑时可以复用同一份数据，交付时把需要的内容放进文件。

[安装与回退](https://github.com/Phenol1145/Union/wiki/Installation) · [按用途找功能](#按用途找功能) · [发布路线图](https://github.com/Phenol1145/Union/wiki/Roadmap) · [2.2 交互引擎](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine)

## 现在有哪些入口

| 阶段 | 可以从哪里使用 |
| --- | --- |
| [已发布的 2.0.0](https://github.com/Phenol1145/Union/releases/tag/v2.0.0) | Apple 芯片 Mac 的 UniGateway 包含命令行和本机管理网页。VS Code 另装扩展。UniMap 也有独立 Web 前端。 |
| [2.1 计划](https://github.com/Phenol1145/Union/milestone/2) | 从 UniGateway 开始，可只用命令行，也可分别选装管理界面和完整的 Union 独立工作台。VS Code 计划改成一个宿主按需加载子插件。 |
| [2.2 计划](https://github.com/Phenol1145/Union/milestone/1) | [UniGateway 自有钥匙串](https://github.com/Phenol1145/Union/wiki/Gateway-Credentials)管理 API Key 和邮件凭据，可选系统快捷解锁。[UniInteractionEngine](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine) 负责桌宠、指针、语音和受控桌面操作。两者可独立使用。 |
| [2.3 计划](https://github.com/Phenol1145/Union/milestone/3) | [便携主库与证明内核](https://github.com/Phenol1145/Union/wiki/Portable-Library)让图和张量共用版本，按需从个人云盘或移动介质读取分片。支持 Lean 扩展和按库选择的独立内核。[UniGateway Seed 换机引导](https://github.com/Phenol1145/Union/wiki/Gateway-Seed)可在新设备恢复设置与允许导出的凭据。 |
| [2.4 计划](https://github.com/Phenol1145/Union/milestone/4) | [分布式工作流与计算资源管理](https://github.com/Phenol1145/Union/wiki/Distributed-Workflows)让同一工作流按节点选择本地、SSH、远端 UniFlowEngine 或 Slurm。对话与执行分开，受理、计算完成和入库分别确认。 |

## 一次操作由谁处理

下图展示 2.0.0 中已经接入网关的业务操作。比如请求执行一格代码，工作流引擎只读取获准的版本，运行后再请求数据引擎保存结果。

```mermaid
flowchart TB
    UI["已接入的视图、工作流或 UniMCP"] --> GW["UniGateway · 校验授权与路由"]
    GW --> DE["UniDataEngine · 数据与制品"]
    GW --> FE["UniFlowEngine · 联网与执行"]
    DE --> DATA["索引、图、张量与独立文件"]
    FE --> JOBS["获准的网络请求、代码格与后台任务"]
```

- **UniGateway** 管理包的安装、更新、回退、启停与健康检查。管理界面和业务调用使用不同端口。请保留原有 VS Code 兼容服务配置，别把管理网页地址填进 `serverUrl`。
- **UniDataEngine** 管理资源、类型、关系和顺序，检查版本，生成可独立使用的文件。停掉执行端后，已保存的网页快照和计算结果仍能在本机查到。
- **UniFlowEngine** 在获准后发起网络请求、运行代码、管理后台任务和重试。需要数据时，按委托范围经网关读取选区或请求写回。一次操作获准的范围不能在转交时扩大。

两个引擎是独立进程，各有自己的 [Cordis 插件上下文](https://github.com/Phenol1145/Union/blob/v2.0.0/packages/engine-host/README.md)。同一项业务操作可以提供[视图、工作流、UniMCP 等入口](https://github.com/Phenol1145/Union/blob/v2.0.0/packages/operation-entries/README.md)。各入口分别授权，界面中的焦点移动等动作留在前端。原版 VS Code 命令仍有自己的兼容路径。

## 一份资料的三种形态

判断形态时，先看你在对资料做什么。同一个 PDF 放在库中供检索，可以是 Storage 的资源。把它交给别人，离开原库仍能独立阅读，它就是 Unique 制品。

| 形态 | 回答的问题 | 例子 |
| --- | --- | --- |
| **Storage Form** | 资料在哪，怎样找回来？ | 索引本地文件和已取得的网页快照，保留来源、位置和版本。主动联网交给执行端。 |
| **Abstract Form** | 选中了什么，它与别的内容有什么关系，按什么次序排列？ | 指针指向特定内容。GraphDB 表达类型和关系，张量用轴和坐标表示顺序，表格是二维视图。 |
| **Unique Form** | 离开源库还能用吗？ | 在 UniMap 编辑时可以引用单元格，交付时把获准内容固定到 `.um`、HTML 或 SVG 等文件中。只留下回源链接无法独立交付。 |

**摄入 · Storage → Abstract → Unique**

在[可复现的网页样例](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/three-forms.md#L24-L38)里检索“观测”，选中一份网页快照第 3 版，按正文、标题的顺序生成 `report.um`。收件人断网后仍能读到“夜间晴朗”和“观测简报”，看不到内部备注。

**生产 · Unique → Abstract → Storage**

把导图正文改成“离线修订后多云”，只选正文，校验文本类型，预览写入另一集合的结果。确认后检索“多云”就能找回新记录，标题和布局留在导图里。

继续阅读[三种形态的边界](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/superpowers/specs/2026-12-16-three-forms.md)、[固定与实时单元格引用](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/unique-cells.md)和[可选的 Lean 类型校验](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/type-kernel.md)。

## 按用途找功能

2.0.0 有 18 个功能扩展。下表标有「另装」的 5 个未列入 13 个成员的聚合包。离线安装时，聚合包本身不包含成员的 VSIX 文件。

| 想做的事 | 可以用什么 |
| --- | --- |
| 找资料、整理表格 | **UniStorage** 索引资源、编辑表格与公式或代码格。**UniData**（另装）导入和查询结构化数据。 |
| 建模和编辑 | **UniDit** 绑定字段、校验修订。**UniMap** 编辑导图、引用单元格。**UniKeys** 用键盘导航。 |
| 阅读和复习 | **UniSearch** 查找和采集网页。**UniPapers** 摘录与批注文献。**UniAnki** 把摘录做成可追溯来源的复习卡片。 |
| 办公和绘图 | **UniOffice** 编辑工作表、导出 CSV。**UniDesign** 编辑画板、导出 SVG。 |
| 计算和测量 | **UniLab** 提交获准执行的代码格、查回结果。**UniChem**（另装）查看晶体结构、测量距离与角度。 |
| 管理项目与时间 | **UniManager** 管理项目与事项。**UniTime**（另装）计时、查询和取消活动。 |
| 组织 AI 工具 | **UniIdentity**（另装）管理身份片段。**UniSkills**（另装）管理技能。**UniAgents** 组合并调用智能体。**UniMCP** 管理可用工具及调用策略。 |

**安装范围**　网关的默认本机包提供快照检索、图与张量引用、选区与导图交接、单格 JavaScript 试验等。专业视图、网络提供者、模型、Lean 工具链、Activepieces 和 PDF、DOCX 导出等需要另外配置。完整范围见[发行说明与扩展清单](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/union-2.md#L19-L76)和[工作台操作与权限表](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/workflow-platform.md#L3-L23)。

[返回 Wiki 首页](https://github.com/Phenol1145/Union/wiki) · [我和 AI 是怎么开发 Union 的](https://github.com/Phenol1145/Union/wiki/How-Union-Is-Built) · [反馈问题或建议](https://github.com/Phenol1145/Union/issues/new/choose)
