# Union 2.2 · UniInteractionEngine 常驻交互引擎

**目标版本为 [Union 2.2](https://github.com/Phenol1145/Union/milestone/1)，发布日期待定。** 目前只有设计和议题。2.1 交付并通过验收后才能开工。现在安装 Union 无需为它开启任何权限。

[架构与功能](https://github.com/Phenol1145/Union/wiki/Architecture-and-Features) · [Gemini 实现总单 #146](https://github.com/Phenol1145/Union/issues/146) · [GPT 独立验收 #147](https://github.com/Phenol1145/Union/issues/147)

同版的 [UniGateway 凭据管理](https://github.com/Phenol1145/Union/wiki/Gateway-Credentials)独立运行。交互引擎无权代填主密码、解锁凭据库或读取保存的密钥。

## 为什么单独做一个引擎

如果我只想让桌宠跟着鼠标走，关掉编辑器后它应该还在。让它跟随鼠标也用不着知道屏幕上写了什么，更用不着替我点击。把交互单独放进可选进程，就能分别决定它什么时候运行、能感知什么、能执行什么。

| 组件 | 计划中的分工 |
| --- | --- |
| UniGateway | 管理安装、升级、回退、健康状态和路由。安装组件、登录后启动和开启具体能力是三次独立选择。 |
| UniInteractionEngine | 在当前用户的桌面会话中等待事件，管理交互状态、设备使用提示、确认与停止。关闭 VS Code、工作台或管理界面后仍可待命，断网也可用本地功能。 |
| UniDataEngine | 按授权读取选定资料或保存用户确认的结果。桌宠不会因此得到资料库的完整访问权。 |
| UniFlowEngine | 负责获准的网络、远端模型和代码执行任务。以最少内容提出请求，任务返回后仍需核对本次交互的目标与授权。 |

只有待命所需的部分长期运行。动画、语音处理和窗口观察按需加载。用户可以暂停交互、完全退出或取消自动启动。主动退出后，网关不能把退出当成崩溃再拉起服务。

## 同一个桌宠，四种不同的选择

| 我想做什么 | 需要什么 | 拒绝或停止后会怎样 |
| --- | --- | --- |
| 在桌面显示角色 | 只显示桌宠，可固定位置、隐藏、减少动画 | 不申请麦克风、录屏或输入控制。隐藏后停止绘制。 |
| 跟着鼠标移动 | 可见且启用跟随时接收指针位置，不记录轨迹，不移动系统指针 | 立即退回固定位置，停止接收位置事件。 |
| 说话或听它朗读 | 按住说话时才用麦克风。转写可预览、可取消。朗读只用选定文字，独立开启 | 松开或取消即停止采集。拒绝麦克风仍可朗读。本地不可用时不自动转到云端。 |
| 让它看一扇窗口并帮忙操作 | Computer Use 先单独选择观察目标和时限。每次动作都预览目标及后果，在可信本机界面确认，并在执行前复查 | 只批准观察就不能点击。焦点、目标或授权改变即作废。涉及凭据、付款、对外提交或删除时交回用户。 |

**始终能停下来。** 用户应能在不依赖模型、网关或工作台的情况下紧急停止，释放设备、取消排队动作。锁屏、换用户、断线、撤权或异常重启后，敏感会话不得自动恢复。无法可靠限定目标的平台应禁用对应能力，并说明原因。

这是三个引擎中权限最敏感的一项。现有读写、联网、代码执行和管理权限不能替代设备或控制授权。系统许可和用户对本次操作的同意缺一不可。网页、语音、模型输出、工作流和 MCP 请求都不能替用户同意。日志只保留核查所需的操作类型、时间与结果，排除原始音频、画面、输入正文、指针轨迹和凭据。

## 怎样验证低功耗

**常驻只表示随时可以响应。** 目标是在没有交互时等待系统事件，避免定时轮询指针、连续录音、截屏、后台重绘和无业务的网络心跳。参考 [Apple 的节能设计建议](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/power_efficiency_guidelines_osx/BestPractices.html)。

1. **先测对照。** 在同一台设备上记录 2.1 基线和交互引擎关闭时的功耗，固定系统、电源模式、亮度、时长和负载。先登记预算和允许波动，再测候选版本。
2. **分别测每种状态。** 对比纯待命、桌宠静止和隐藏、鼠标移动与停稳、语音开始与结束、窗口观察和操作。另测休眠唤醒，确认任务结束后能回到待命水平。
3. **同时看耗电和响应。** 比较单位时间能耗增量、CPU 时间、唤醒次数、内存和第 95 百分位响应延迟。保留重复测量结果与误差。没有真机能耗数据时标记缺测，不能只凭 CPU 占用宣称省电。

目前没有测得的功耗数值。各平台的阈值将在[能耗专题](https://github.com/Phenol1145/Union/issues/153)中按实测基线制定。

## 怎样排期

先复核 [2.1 验收总单 #64](https://github.com/Phenol1145/Union/issues/64) 和实际交付版本。通过后才开始下列实现。桌宠和语音可以并行推进，Computer Use 最后开发。各阶段实现与验收分开，独立复验使用隔离桌面和合成资料。

| 专题 | Gemini 实现 | GPT 验收 |
| --- | --- | --- |
| A · 2.1 交付核对与 2.2 开工条件 | [#148](https://github.com/Phenol1145/Union/issues/148) | [#156](https://github.com/Phenol1145/Union/issues/156) |
| B · 独立进程、按需安装和低功耗常驻 | [#149](https://github.com/Phenol1145/Union/issues/149) | [#157](https://github.com/Phenol1145/Union/issues/157) |
| C · 独立授权、紧急停止与隐私保护 | [#150](https://github.com/Phenol1145/Union/issues/150) | [#158](https://github.com/Phenol1145/Union/issues/158) |
| D · 桌宠与鼠标跟随 | [#151](https://github.com/Phenol1145/Union/issues/151) | [#159](https://github.com/Phenol1145/Union/issues/159) |
| E · 按需语音输入和播报 | [#152](https://github.com/Phenol1145/Union/issues/152) | [#160](https://github.com/Phenol1145/Union/issues/160) |
| F · 能耗基线、实机测试和回归限制 | [#153](https://github.com/Phenol1145/Union/issues/153) | [#161](https://github.com/Phenol1145/Union/issues/161) |
| G · Computer Use · 最后开放屏幕观察和受控操作 | [#154](https://github.com/Phenol1145/Union/issues/154) | [#162](https://github.com/Phenol1145/Union/issues/162) |
| H · 跨平台交付、分组 CI 与可回退候选 | [#155](https://github.com/Phenol1145/Union/issues/155) | [#163](https://github.com/Phenol1145/Union/issues/163) |

[返回 Wiki 首页](https://github.com/Phenol1145/Union/wiki) · [协作守则](https://github.com/Phenol1145/Union/blob/main/COLLABORATION.md)
