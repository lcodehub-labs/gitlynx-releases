<p align="center">
  <img src="./assets/gitlynx.png" width="88" height="88" alt="GitLynx 山猫图标">
</p>

<h1 align="center">GitLynx</h1>

<p align="center"><strong>Windows 桌面 Git 客户端</strong> · 多仓库工作空间 · 可视化提交图 · 可选 AI 助手</p>

<p align="center">
  <a href="https://cnb.cool/lcodehub/gitlynx/gitlynx-releases/-/releases"><strong>国内下载 · CNB</strong></a>　·　
  <a href="https://github.com/lcodehub-labs/gitlynx-releases/releases/latest"><strong>GitHub 下载</strong></a>　·　
  <a href="./BETA.md"><strong>申请内测</strong></a>
</p>

在同一个窗口里打开多个仓库，沿着提交图追踪分支，选中两次提交查看差异。切回上一个标签时，可以接着刚才的位置继续看代码。

> **Windows x64 内测中** · 简体中文 / English · 一机一码
>
> 首次使用请将机器码发至 `lcodehub@163.com`，邮件主题填 `GitLynx 内测申请`。**请勿在公开 Issue 或评论里发布机器码和授权码。**

## 安装与激活

1. **准备环境**　在 Windows x64 上安装 [Git for Windows](https://git-scm.com/install/windows)。打开终端运行 `git --version`，确认能看到版本号。如果系统缺少 [WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)，请先安装。
2. **下载安装包**　打开 [CNB 发布页](https://cnb.cool/lcodehub/gitlynx/gitlynx-releases/-/releases) 或 [GitHub 最新版](https://github.com/lcodehub-labs/gitlynx-releases/releases/latest)，展开最新版本的附件，下载文件名以 **`_x64-setup.exe`** 结尾的安装程序。手动安装只需这一个文件。
3. **申请授权**　启动 GitLynx，复制激活页的「本机机器码」。用网页邮箱或手机邮箱按[申请指南](./BETA.md)发信，正文只需粘贴机器码。
4. **离线激活**　收到授权码后，将它粘贴到「内测授权码」输入框并点击「激活」。授权到期日显示在窗口底栏。从 0.8.9 起，点击底栏授权信息可查看剩余时间，再点「申请续期」即可复制机器码。续期邮件发到同一邮箱，主题填 `GitLynx 内测续期`。

已有有效授权可直接升级。首次激活后可以跳过快速上手，之后从底栏「帮助」重新打开，也可在这里查看数据与隐私说明。

## 第一次打开仓库

建议先用熟悉的测试仓库体验。GitLynx 调用本机 Git，暂存、提交、合并和推送会实际修改仓库或远端。

| 想做什么 | 试试这个操作 |
| --- | --- |
| 同时看前端和后端 | 按 `Ctrl+O` 分别打开两个仓库。常用组合可以保存为工作空间。 |
| 找一处改动 | 按 `Ctrl+P` 搜索文件、分支、标签或提交。输入 `>` 可以查找命令。 |
| 看两个版本差在哪 | 点击分支标记固定线路，按住 `Ctrl` 选中两条提交进行对比。 |
| 只提交一部分修改 | 打开工作区文件的差异，按行或按块暂存，再核对「已暂存」列表。 |
| 判断分支能否直接拉取 | 查看当前分支的领先、落后或分叉状态。分叉时先对比本地与上游。 |
| 整理提交历史 | 多选普通提交后预览批量拣选顺序，或用交互式变基整理本地提交。 |

### 可选的 AI 功能

在「全局设置 → AI 助手」配置模型后，可以生成提交说明、审查改动或分析冲突。按 `Ctrl+Shift+P` 可以用自然语言查找提交。打开「工作空间 → AI 工作报告」可勾选多个仓库，按日期和作者生成周报，点击引用跳回来源提交。

AI 默认关闭，日常 Git 操作无需模型服务。使用云端模型前，请核对服务商和待发送内容，确认项目允许分享相关信息。

## 如何更新

在「全局设置 → 应用更新」点击「检查更新」。默认优先使用 GitHub，国内网络可选择 CNB。升级前请保存草稿并完成正在进行的仓库操作。升级会保留已有授权及其有效期。

此仓库用于发布安装包、更新签名和版本说明。`.sig` 与 `latest.json` 供客户端更新使用。请从发布页下载安装程序，仓库的源码压缩包无法用于安装。

## 问题反馈与功能建议

从 0.8.8 开始，点击工作台底栏的「反馈」或激活窗口的「内测反馈」，就能填写问题和建议。核对分享预览后，点击「复制反馈」，再到下方任一平台粘贴并提交。也可导出文本留在本机。

诊断信息默认不附带。勾选后可以查看 Git 版本和本次运行最近的异常分类。请仔细核对文字和截图，确认没有敏感信息后再分享。应用不会自动发帖。

[CNB Issues](https://cnb.cool/lcodehub/gitlynx/gitlynx-releases/-/issues)　·　[GitHub Issues](https://github.com/lcodehub-labs/gitlynx-releases/issues)

请先搜索已有问题，选择一个平台提交即可。遇到 Bug 时，可以复制下面的模板。提出功能建议时，写下你想完成的任务和目前不方便的地方就好。

```text
GitLynx 版本（窗口底栏）
Windows 版本及 Git 版本（git --version）
复现步骤
预期结果
实际结果或脱敏后的错误提示
```

公开前请检查文字和截图，隐藏机器码、授权码、密钥、仓库地址、本机路径和私有代码。授权和续期请查看[内测申请与续期指南](./BETA.md)。
