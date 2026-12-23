# Union 2.1.0-rc.1 试用指南

本次预览面向 **Apple Silicon Mac**。Intel Mac、Windows 和 Linux 桌面仍待完整安装与回退验证。请使用测试文档或副本，保留原版本和资料备份，避免两个编辑器同时写入同一文档。

## 选择下载物

从 [GitHub Releases](https://github.com/Phenol1145/Union/releases/tag/v2.1.0-rc.1) 取得同一批文件。先下载 CLI，按需添加其余组件。

| 文件 | 用途 |
| --- | --- |
| `unigateway-cli.tar.gz` | UniGateway、Node.js 24、UniDataEngine 和 UniFlowEngine 离线包，内置首次引导 |
| `unigateway-ui.tar.gz` | 可选管理台，查看服务、软件包、授权与日志 |
| `union-workbench.tar.gz` | 可选独立工作台，在本机浏览器编辑文档，无需 VS Code 或管理台 |
| `union.union-2.1.0.vsix` | 可选 VS Code 单扩展，内含 18 个按需加载的模块 |

本次提交为 `eaa9bf8eed2e4debe3475c6d9bec617a3c10fe2f`。组件和 VSIX 内部版本为 `2.1.0`，请按发行标签与摘要识别 RC。试用时请勿覆盖日常安装或用同版本号的不同包原地替换。稳定版仍为 [2.0.0](https://github.com/Phenol1145/Union/releases/tag/v2.0.0)。

## 校验下载

在终端运行 `shasum -a 256 unigateway-cli.tar.gz`，与发行页以及 `SHA256SUMS` 中同名文件的值逐字核对。其他下载物也应逐一检查。如果已下载全部文件，在同一目录运行 `shasum -a 256 -c SHA256SUMS`。不要解压页面底部自动生成的 Source code 来代替安装包。

`split-release.json` 和 `split-release.sig.json` 记录三个分包及其 Union 签名。另附的 `SHA256SUMS.sig` 为校验清单的 Ed25519 二进制签名，覆盖 VSIX 和指南等文件。可用已信任的 Union 2.0.0 发行公钥复核。下方命令使用本机已有的 Node.js 18 或更高版本，仅在自行验签时需要。先核对 `union-publisher.pub` 的文件 SHA-256 与 2.0.0 对应公钥的摘要 `8a05b5aba73d03d6284518fcc946a265ad80e54f85cedac4aaa17f90e692f4ed` 一致。

```sh
shasum -a 256 union-publisher.pub
node -e 'const fs = require("node:fs"), read = fs.readFileSync, verify = require("node:crypto").verify; if (!verify(null, read("SHA256SUMS"), read("union-publisher.pub"), read("SHA256SUMS.sig"))) throw Error("Invalid signature"); console.log("OK")'
```

本次发行没有 Apple Developer ID 应用签名或公证。来源不明、校验失败或系统阻止运行时请暂停并保留错误提示。不要关闭系统保护。

## 第一次启动

在固定的空目录存放已核对的下载物，并在该目录打开终端。每个归档都包含自己的 `payload` 和校验清单，务必分别解压。保留完整目录结构。

```sh
mkdir unigateway-cli
tar -xzf unigateway-cli.tar.gz -C unigateway-cli
export UNI_CONSOLE_STATE_DIR="$HOME/.union/rc-2.1.0-rc.1/console"
```

这个环境变量让本次试用使用独立的网关状态目录。**新开终端时，回到同一目录并重新执行上面的 export 命令**，再操作试用实例。

**只用命令行**。运行以下命令，选择仅 CLI、安装两个引擎，确认计划并完成示例。

```sh
./unigateway-cli/payload/unigateway quickstart --cli
```

**试用图形界面**。若已下载两个可选包，可直接走以下路径。只选装其中一个时，去掉另一个包的解压命令及对应参数，只创建需要的目录。

```sh
mkdir unigateway-ui union-workbench
tar -xzf unigateway-ui.tar.gz -C unigateway-ui
tar -xzf union-workbench.tar.gz -C union-workbench
./unigateway-cli/payload/unigateway quickstart --gui \
  --ui-dir "$PWD/unigateway-ui/payload" \
  --workbench-dir "$PWD/union-workbench/payload"
```

工作台限用支持 File System Access 的 Chromium 浏览器，请一次只让一个编辑器写入副本。工作台备份为明文，限 32 MiB，只覆盖已保存的资料，不包含草稿、会话与授权。请将需要保留的修改另行保存。

在引导页核对安装目录、组件和权限，确认后可打开管理台或独立工作台。使用工作台期间请保留引导进程。再次运行 `quickstart --gui` 可从已有安装进入。安装成功后执行以下命令检查两个引擎和可用能力。若引导仍占用终端，另开终端并按上面的说明设置状态目录。

```sh
./unigateway-cli/payload/unigateway status
./unigateway-cli/payload/unigateway probe
```

## 可选的 VS Code 试用

若终端已有 `code` 命令，可将试用配置和扩展与日常窗口分开。新窗口请打开文档副本。

```sh
code --user-data-dir "$PWD/rc-profile" --extensions-dir "$PWD/rc-extensions" \
  --install-extension "$PWD/union.union-2.1.0.vsix"
code --user-data-dir "$PWD/rc-profile" --extensions-dir "$PWD/rc-extensions" --new-window
```

在测试工作区中启用所需模块。试用 PDF 批注时请另存重要记录，部分状态仅在会话中保留。内置模块无需绑定。VS Code 1.151.1 可直接运行随包的动态插件管理程序。1.85.0 管理动态插件前需从可信 CLI 目录运行 `./unigateway link-vscode --dry-run` 预览，再用 `./unigateway link-vscode --yes` 绑定。**绑定作用于当前操作系统用户，包含日常 VS Code 窗口**。只想隔离试用时请跳过绑定。1.85.0 曾有一次退出崩溃，后续两轮未复现。

## 停止与回退

1. 保存文档，导出需要保留的工作台资料与草稿，关闭试用窗口。浏览器本地数据和文档文件需要单独备份。
2. 回到解压目录，确认 `UNI_CONSOLE_STATE_DIR` 仍指向试用目录，执行 `./unigateway-cli/payload/unigateway stop`。关闭引导页面后后台服务仍可能在运行。
3. 若本次首次绑定了 CLI，在其 `payload` 目录执行 `./unigateway unlink-vscode --yes`。若之前绑定过旧版本，请从旧版目录重新绑定。保留试用目录，恢复使用原网关和原 VS Code 配置。独立试用无需覆盖或删除旧资料。

遇到问题，请在 [Issues](https://github.com/Phenol1145/Union/issues/new/choose) 附上系统版本、芯片、下载文件名、复现步骤和脱敏后的错误信息。请勿粘贴一次性启动链接、密钥或私人文档。
