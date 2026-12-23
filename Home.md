<img align="right" src="https://raw.githubusercontent.com/Phenol1145/Union/main/docs/public/union.svg" width="88" height="88" alt="Union">

# Union 使用指南

Union 把资料检索、表格、导图、文献批注和计算任务放在同一个工作区中。**第一次使用，请先看 [2.0.0 安装与回退](https://github.com/Phenol1145/Union/wiki/Installation)**。想找某项功能，可以从[架构与功能](https://github.com/Phenol1145/Union/wiki/Architecture-and-Features)开始。

| 我想做什么 | 从这里开始 |
| --- | --- |
| 在 Apple 芯片 Mac 上单独试用新版本 | [2.1.0-rc.1 预发行](https://github.com/Phenol1145/Union/releases/tag/v2.1.0-rc.1) · [隔离试用与回退](https://github.com/Phenol1145/Union/wiki/RC-2.1.0-rc.1) |
| 在 Apple 芯片 Mac 上启动两个引擎 | [下载 UniGateway 2.0.0](https://github.com/Phenol1145/Union/releases/tag/v2.0.0)，解压后双击 `UniGateway.command`，选择“科研计算” |
| 在 VS Code 里编辑导图、使用表格或恢复草稿 | [安装 VSIX](https://github.com/Phenol1145/Union/wiki/Installation) · [日常编辑](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/vscode-editing.md) |
| 了解一份资料如何变成可独立打开的文件 | [三种数据形态](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/three-forms.md) · [单元格与制品](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/unique-cells.md) |
| 配置工作流、预览修改后再写回 | [双向工作流试点](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/workflow-pilot.md) · [Activepieces 联调](https://github.com/Phenol1145/Union/blob/v2.0.0/deploy/activepieces/transfer.md) |
| 核对发行标准与已知问题 | [发行规则](https://github.com/Phenol1145/Union/blob/main/docs/guide/release-policy.md) · [2.1.1 维护版](https://github.com/Phenol1145/Union/milestone/5) |
| 了解独立工作台、可选界面和多平台计划 | [Union 发布路线图](https://github.com/Phenol1145/Union/wiki/Roadmap) · [2.1 里程碑](https://github.com/Phenol1145/Union/milestone/2) |
| 了解如何保管 API Key 和邮箱凭据，何时会使用系统钥匙串 | [UniGateway 凭据管理 · 2.2 规划](https://github.com/Phenol1145/Union/wiki/Gateway-Credentials) |
| 了解桌宠、鼠标跟随、语音和 Computer Use 的权限设计 | [Union 2.2 · UniInteractionEngine](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine) · [2.2 里程碑](https://github.com/Phenol1145/Union/milestone/1) |
| 把偏好和允许迁移的凭据带到新设备 | [UniGateway Seed 换机引导](https://github.com/Phenol1145/Union/wiki/Gateway-Seed) · 2.3 规划 |
| 将库放入个人云盘或移动硬盘，按需取片并为不同库选择证明内核 | [便携主库与证明内核](https://github.com/Phenol1145/Union/wiki/Portable-Library) · [2.3 里程碑](https://github.com/Phenol1145/Union/milestone/3) |
| 从本机提交科研计算，断线后查回远程作业 | [分布式工作流与计算资源管理](https://github.com/Phenol1145/Union/wiki/Distributed-Workflows) · [2.4 里程碑](https://github.com/Phenol1145/Union/milestone/4) |
| 了解一个大学生和 AI 如何一起做这个项目 | [我和 AI 是怎么开发 Union 的](https://github.com/Phenol1145/Union/wiki/How-Union-Is-Built) |

## 先分清管理和编辑

在 2.0.0 中，**UniGateway** 负责安装、启动、授权和检查服务。**UniDataEngine** 管理资源、图、类型、表格和制品。**UniFlowEngine** 负责获准的联网、代码执行和工作流任务。两端可以分别启动。

日常编辑可以使用 VS Code 扩展。仓库里也有 UniMap 独立前端和工作流试点。管理台用于检查和配置服务，覆盖全部 18 个模块的独立 Union 工作台仍在规划中。

## 反馈与协作

欢迎通过 **Issue** 提交反馈。目前仅仓库协作者可以提交 Pull Request，暂不接受外部 PR。请先[检索现有议题](https://github.com/Phenol1145/Union/issues)，同一问题可在原单补充。新问题请附版本、系统和处理器架构、最短复现步骤、预期与实际结果。不要公开私人文档、访问令牌或一次性管理链接。

[提交 Issue](https://github.com/Phenol1145/Union/issues/new/choose) · [协作守则](https://github.com/Phenol1145/Union/blob/main/COLLABORATION.md) · [许可与来源](https://github.com/Phenol1145/Union/blob/v2.0.0/THIRD_PARTY_NOTICES.md)
