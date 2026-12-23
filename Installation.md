# Union 2.0.0 安装与回退

[返回首页](https://github.com/Phenol1145/Union/wiki) · [查看正式发行版](https://github.com/Phenol1145/Union/releases/tag/v2.0.0) · [发布路线图](https://github.com/Phenol1145/Union/wiki/Roadmap)

> 本页适用于稳定版 v2.0.0。Apple Silicon Mac 用户另可试用 [2.1.0-rc.1 预发行](https://github.com/Phenol1145/Union/releases/tag/v2.1.0-rc.1) · [隔离试用与回退](https://github.com/Phenol1145/Union/wiki/RC-2.1.0-rc.1)。请保留原安装和个人资料。

**适用平台**　UniGateway 2.0.0 的预构建下载包适用于 Apple 芯片 Mac（macOS arm64）。本版没有发布 Intel Mac、Windows 或 Linux 的网关二进制包。运行时与两个引擎的签名离线包已经随附，无需预装 Node.js、开发工具或 VS Code。启动程序尚无 Apple Developer ID 签名或公证，请遵循本机运行策略。

## 1. 选择并校验下载包

- [UniGateway-2.0.0-macos-arm64.zip](https://github.com/Phenol1145/Union/releases/download/v2.0.0/UniGateway-2.0.0-macos-arm64.zip) 包含命令行和本机管理页面。
- [Union-VSIX-2.0.0.zip](https://github.com/Phenol1145/Union/releases/download/v2.0.0/Union-VSIX-2.0.0.zip) 供需要 VS Code 扩展的用户另行下载。
- [SHA256SUMS](https://github.com/Phenol1145/Union/releases/download/v2.0.0/SHA256SUMS) 和下载包放在同一目录。

只下载 UniGateway 时，在该目录运行以下命令。

```sh
grep 'UniGateway-' SHA256SUMS | shasum -a 256 -c -
```

两个包都下载时运行 `shasum -a 256 -c SHA256SUMS`。确认所选文件均显示 `OK` 后再解压。请保留解压目录的完整结构。

## 2. 启动网关并选择用途

双击 `UniGateway.command`，或在解压后的 UniGateway 目录打开终端，运行以下命令。使用期间保留启动终端。

```sh
./unigateway serve --open
```

浏览器打开本机管理台后，选择用途，核对计划并确认安装。

![UniGateway 2.0.0 首次设置](https://raw.githubusercontent.com/Phenol1145/Union/v2.0.0/docs/guide/images/union-2-install.png)

| 用途 | 将运行的引擎 |
| --- | --- |
| 知识管理 | UniDataEngine |
| 科研计算 | UniDataEngine 和 UniFlowEngine |
| 自动化 | UniFlowEngine |

首次试用建议用测试资料。安装引擎不会扫描个人 Vault，也不会自动授予业务权限。可选的 UniStorage、UniMap 面板需由兼容的视图宿主挂载，安装面板不会改动 VS Code。

## 3. 检查状态与重新打开管理台

在“服务与健康”查看各引擎和具体能力。没有安装 Lean 4.36.0 时，数据端可能显示“部分能力不可用”，仍可处理本地资源与制品。Activepieces、联网提供者、模型账户和部分文档工具需要另行配置。

在另一个终端进入同一目录。先查看状态，再按已安装的引擎选择探测命令。

```sh
./unigateway status
./unigateway probe unidataengine
./unigateway probe uniflowengine
```

- **服务已经运行但找不到页面**　执行 `./unigateway link` 取得新的单次登录链接，及时在本机打开。请勿分享该链接。
- **想停止服务**　在启动终端按 Control+C。再次启动时会恢复已安装的本地引擎，临时授权和会话需重新建立。
- **需要隔离试用**　默认状态目录为 `~/.union/console`。如用 `UNI_CONSOLE_STATE_DIR` 指定独立目录，请在所有相关终端使用同一个值。
- **VS Code 连不上服务**　管理页面与业务 RPC 端口不同。保留原有兼容服务配置，切勿把扩展的 `serverUrl` 指向管理页面。

## 4. 按需安装 VS Code 扩展

2.0.0 仍是多包发行。升级前保存编辑内容，备份现有 VSIX、相关设置和停止写入后的工作区，先在副本上试用。

1. 解压扩展合集，在解压目录运行 `shasum -a 256 -c SHA256SUMS`，确认 19 项全部通过。
2. 在 VS Code 的“扩展”视图，打开右上角菜单，选择“从 VSIX 安装”。只需个别功能时，选择相应的 VSIX。
3. 如需完整聚合包，先离线安装 13 个成员，最后安装 `union.union`，避免尝试从市场补装。UniChem、UniData、UniIdentity、UniSkills 和 UniTime 可分别另装。详见[扩展清单](https://github.com/Phenol1145/Union/blob/v2.0.0/scripts/platform/vsix/INSTALL.md)。
4. 旧插件仍在运行时，保存编辑后执行 `Developer: Reload Window`。在测试文档中检查命令、文件打开、保存与重开。

## 出错时如何回退

暂停写入，另存升级后新增的文件、草稿和任务回执，避免用旧快照直接覆盖它们。

- **引擎**　在管理台的“更新”中选择保留的上一版本。首次安装可能没有旧版本。如管理程序损坏，可从重新校验后的同版目录启动，保持原状态目录不变。
- **扩展**　从自己保存的旧版 VSIX 恢复相应版本。若回退到存在重复注册问题的旧版 UniData 和 UniStorage，仅启用其中一个。
- **数据**　将快照恢复到新目录并逐项检查。软件降级不会自动还原工作区数据。

[完整兼容与回退说明](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/union-2.md) · [管理命令与授权](https://github.com/Phenol1145/Union/blob/v2.0.0/packages/gateway-console/README.md) · [反馈问题](https://github.com/Phenol1145/Union/issues/new/choose)
