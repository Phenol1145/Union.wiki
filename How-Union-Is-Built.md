# 我和 AI 是怎么开发 Union 的

我是个大学生，Union 是我和 AI 一起做的。有些功能的起点很小。比如，我在表格里按下 `Tab` 时，想让右边多出一列。要把这句话变成一个用起来顺手的功能，我和 AI 来回聊了好几轮。

<p align="center">
  <img src="https://raw.githubusercontent.com/Phenol1145/Union/main/docs/public/union.svg" width="128" height="128" alt="蓝色与青绿色的两笔合成 U，一道椭圆形星环从前后绕过">
</p>

就连[首页的标识](https://github.com/Phenol1145/Union/blob/main/docs/public/union.svg)也是这样一轮轮改出来的。第一稿的 U 像一本翻开的书。我又请 AI 加一道星环，让它看起来和字母所在的平面垂直。要让人一眼看出它绕着 U 转，前半圈就得从两笔上方越过，后半圈则要被两笔挡住，只从中间和两侧露出来。

## 一次按键，得说清楚多少事？

在 UniStorage 里，我希望把方向键留给移动，`Tab` 用来插列，`Enter` 用来插行。可插入之后，光标应该落在哪里？如果这时候还在打字呢？

拿一张只有 A、B 两列的表试试。在 A 列的单元格里输入“样品 1”，还没退出编辑就按 `Tab`。我希望“样品 1”留在原地，A、B 之间多一列，光标落在同一行的新空格里。按 `Shift+Tab` 则往左插。再移到表格的右下角，继续按方向键，表格也不该自己长大。

把这些细节说清楚，AI 就能把它们写成一组可以反复运行的测试。以后改动表格时，我们能再检查输入有没有丢、列的次序对不对、焦点去了哪里。

[查看 2.0.0 的键盘操作说明](https://github.com/Phenol1145/Union/blob/v2.0.0/vscode-unimaterials/README.md#L30-L43) · [查看对应的测试](https://github.com/Phenol1145/Union/blob/v2.0.0/vscode-unimaterials/tests/tableKeyboard.test.mjs#L166-L226)

## 自动保存之前关了窗口，会怎样？

测 UniMap 的时候，我们发现，刚改完导图就在自动保存前关页，或者编辑器突然退出，最后的修改可能丢失。我决定让插件在本机单独留一份恢复草稿。重新打开时，先让我看见草稿，把原件留在原处，由我决定要不要覆盖。

这次我们用临时配置启动真正的 VS Code，在测试导图里输入一段文字。确认草稿已经写到本机、原文件还没变，再强制结束测试实例。重开后要能找回那段文字，等一会儿也不能自动覆盖原件。选择另存副本后，还要检查副本里有新内容、原件没变、对应的草稿已清除。

这个办法有局限。刚敲下去、还没传到插件或还没写到磁盘的字，仍有可能丢失。

[查看草稿的存放位置和恢复范围](https://github.com/Phenol1145/Union/blob/v2.0.0/docs/guide/vscode-editing.md#L40-L55) · [查看强退与恢复测试](https://github.com/Phenol1145/Union/blob/v2.0.0/vscode-unimap/test/dailyHost.py#L448-L493)

## 现在怎样分工

上面两个例子都能在 2.0.0 的源码里找到。到了 2.1，我把写代码和检查结果分给了不同的 AI。

- **我**负责提出需求，决定哪些功能值得做，试用后再调整。涉及数据怎么保存、什么版本可以发布，由我做决定。
- **Gemini** 负责快速实现和首轮自测。它可以直接提交代码，在议题里留下完整的提交编号、复现步骤、测试结果和已知限制。
- **GPT / Codex** 帮我拆分议题、写清验收条件，再对着同一份代码独立复验，记录通过和未通过的项目，也会直接修复问题、注明改动并复测。

每次按[发行规则](https://github.com/Phenol1145/Union/blob/main/docs/guide/release-policy.md)核对具体平台和安装方式。我决定哪些范围可以试用或正式发布。数据和权限风险会阻断受影响范围，非阻断问题会转入下一个维护版，给出新的验收单。

比如，想知道独立工作台准备做什么，可以看[实现单 #110](https://github.com/Phenol1145/Union/issues/110)。想知道它要怎样才算做完，可以对照[验收单 #111](https://github.com/Phenol1145/Union/issues/111)。列进计划的功能可能还用不上，已经发布的内容请看[发行记录](https://github.com/Phenol1145/Union/releases)。

## 如果你也在用 Union

我还在上大学，能拿来做 Union 的时间有多有少。更新没有固定周期，我的代码也有不少粗糙的地方。AI 能帮我很快写出一个版本，也可能把我的话理解错。两次检查都可能漏掉你恰好遇到的情况。

如果你愿意帮忙，欢迎[提一个 Issue](https://github.com/Phenol1145/Union/issues/new/choose)。告诉我你用了哪个版本、做了哪几步、原本希望看到什么、实际发生了什么。举例时请用虚构的表格或导图，把私人资料留在本机。暂时不接收外部 PR。

Union 也受益于其他开源作者的工作。UniMap 在 OneLook 的基础上开发，相关项目、作者和许可列在[来源与许可说明](https://github.com/Phenol1145/Union/blob/v2.0.0/THIRD_PARTY_NOTICES.md)里。

[返回 Wiki 首页](https://github.com/Phenol1145/Union/wiki) · [发布路线图](https://github.com/Phenol1145/Union/wiki/Roadmap) · [协作守则](https://github.com/Phenol1145/Union/blob/main/COLLABORATION.md)
