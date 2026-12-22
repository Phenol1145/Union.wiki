# UniGateway 凭据管理 · Union 2.2 设计

**计划功能，当前版本尚未提供。** [2.2 里程碑](https://github.com/Phenol1145/Union/milestone/1) · [实现 #181](https://github.com/Phenol1145/Union/issues/181) · [独立验收 #182](https://github.com/Phenol1145/Union/issues/182)

假设你想让一个工作流读取学校邮箱中的通知。你希望它能收信，不能发信，也不希望打开工作台时总有一个原因不明的密码弹窗。设计上，这需要把**保存凭据、解锁凭据库、允许某个操作使用凭据**分成三步。

## 在哪里设置

计划在 UniGateway 的本机管理界面提供「凭据」页，纯命令行用户也能完成相同的操作。无需安装桌宠、独立工作台或 VS Code。

1. **创建本机库。** 设置一条专用于 Union 的主密码。默认使用自有加密库，系统快捷解锁关闭。主密码只用于在本机解锁，不能填成邮箱密码。
2. **添加条目。** 给 API Key 选定服务商和允许的请求目标。给邮箱填写账号、服务器、端口和认证方式。按服务商允许的方式使用密码、应用专用密码或令牌。已保存的值可以替换，不提供通用的明文读取接口。
3. **限制用途。** 选择工作区、调用方和允许的操作。邮箱的验证连接、收取和发送分别授权。验证连接只检查连接和认证，不读取邮件正文，也不发测试邮件。
4. **按需开启快捷解锁。** 先用主密码解锁，再由你决定是否绑定本机系统凭据库。可以随时关闭。关掉快捷解锁后，仍可用主密码打开同一份库。

如果你把工作流分享给别人，对方只能看到一个引用，须在自己的环境中重新绑定获准的凭据。复制引用不能复制授权。

## 自有库里存什么

| 位置 | 内容与限制 |
| --- | --- |
| 用户私有目录下的加密库 | 仅保留打开文件所需的非敏感格式信息。条目名称、账号、服务地址、密钥、备注和用途策略都受加密保护。不放入工作区、资料库、Git 或设置同步。 |
| 主密码解锁信息 | 使用成熟密码库从主密码和独立随机盐派生用于保护库密钥的密钥。只保存必要的算法参数、盐和受保护的库密钥，不保存主密码。 |
| 可选的系统凭据库 | 只在用户授权后保留本设备快捷解锁所需的材料。业务凭据不逐条复制到系统库。设备绑定不随备份或工作区迁移。 |
| 项目与工作流 | 只保存不透明的 `credentialRef`。实际使用时重新核对当前用户、调用方、工作区、任务、服务目标和操作。 |
| 审计和诊断 | 只保留必要的时间、操作类型、脱敏标识和结果。禁止保存明文、认证头、录音、邮件正文、完整账号或可重放的授权。 |

自有库由 Union 管理格式、条目和生命周期。加密、完整性校验和口令派生采用维护中的成熟库。实现评审可参考 [OWASP 凭据管理指南](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)及 [libsodium 密码派生接口](https://doc.libsodium.org/password_hashing/default_phf)。具体依赖和资源参数须经过目标平台验证。

## 系统钥匙串什么时候会出现

**启动、查看列表和健康检查不读取系统钥匙串。** 锁定时显示库状态，不探测每一条密钥。用户主动启用、使用或撤销快捷解锁前，UniGateway 先说明请求方、用途、所用系统服务及取消后的选择。

| 平台 | 计划接入 | 不可用时 |
| --- | --- | --- |
| macOS | [Keychain](https://developer.apple.com/documentation/security/keychain-services)，独立的 Union 标识和本机范围 | 缺失或锁定时说明具体条目，允许改用主密码。无需重置登录钥匙串。 |
| Windows | 评估当前用户范围的 [Credential Manager](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credwritew) 或 [DPAPI](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) | 无法满足用户与设备隔离条件时关闭快捷解锁。 |
| Linux | [Secret Service](https://specifications.freedesktop.org/secret-service/latest/)，适配可用的桌面凭据服务 | 无桌面、服务缺失或集合锁定时保留手动解锁。非交互任务返回可识别的锁定状态。 |

例如，点击快捷解锁后若系统条目已不存在，计划显示这样的说明。

> UniGateway 无法找到这台设备上用于解锁 Union 凭据库的条目。可以改用 Union 主密码，解锁后再重新绑定。取消后本次操作将停止。

取消后不自动重试。多个请求同时到达时只提示一次。系统授权与每条业务凭据的使用授权分别管理。

## 谁能使用

UniGateway 管理解锁与授权。UniFlowEngine 的受信连接器在获准的请求边界使用凭据，目标改变、锁定或授权过期时停止。普通插件、UniDataEngine、模型、MCP 和 UniInteractionEngine 都不接收明文。桌宠、语音和 Computer Use 不能代为输入主密码、截取解锁界面或替用户批准。

## 换电脑、改密码或找不到密钥

- **换电脑**时导出加密备份，用主密码在新机恢复。重新绑定本机快捷解锁并检查每项授权。不要复制系统凭据文件。
- **更换 API Key 或邮件密码**时更新对应条目，撤销旧授权。删除 Union 本地条目和在服务商处吊销旧密钥是两项操作，需要分别确认。
- **迁移旧配置**时由用户主动选择来源，预览范围并逐项验证。拒绝或中断不删除原记录。不会自动扫描系统钥匙串、环境变量或旧配置。
- **忘记主密码**且没有其他有效解锁方式时，单有加密备份也无法保证恢复。创建库和改密前应说明这一点。不要在 Issue、聊天或诊断报告中粘贴密码、密钥或备份。

### 与 2.3 换机引导的关系

2.2 提供凭据备份与恢复。2.3 的[UniGateway Seed 换机引导](https://github.com/Phenol1145/Union/wiki/Gateway-Seed)在此基础上加入用户设置、软件清单和主库入口。可一键选择全部符合条件的凭据，使用独立迁移口令保护导出文件。系统解锁绑定、本机授权和信任仍需在新设备上单独确认。

## 开发与验收入口

| 范围 | 议题 |
| --- | --- |
| 自有库 | [存储模型 #183](https://github.com/Phenol1145/Union/issues/183) · [加密与锁定 #184](https://github.com/Phenol1145/Union/issues/184) |
| 可选系统适配 | [macOS #185](https://github.com/Phenol1145/Union/issues/185) · [Windows #186](https://github.com/Phenol1145/Union/issues/186) · [Linux #187](https://github.com/Phenol1145/Union/issues/187) |
| 设置与使用 | [管理界面及 CLI #188](https://github.com/Phenol1145/Union/issues/188) · [API Key #189](https://github.com/Phenol1145/Union/issues/189) · [邮箱 #190](https://github.com/Phenol1145/Union/issues/190) |
| 交付 | [迁移与恢复 #191](https://github.com/Phenol1145/Union/issues/191) · [联调与回归 #192](https://github.com/Phenol1145/Union/issues/192) · [独立验收 #182](https://github.com/Phenol1145/Union/issues/182) |

[发布路线图](https://github.com/Phenol1145/Union/wiki/Roadmap) · [架构与功能](https://github.com/Phenol1145/Union/wiki/Architecture-and-Features) · [2.2 交互引擎](https://github.com/Phenol1145/Union/wiki/UniInteractionEngine)
