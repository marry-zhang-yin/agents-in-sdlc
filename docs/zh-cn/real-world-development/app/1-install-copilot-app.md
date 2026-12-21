---
title: "第 1 课 - 安装 GitHub Copilot 应用"
description: "安装 GitHub Copilot 应用，从 GitHub 存储库连接模板项目，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot 应用][about-copilot-app]**是一款用于代理式开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道都可以开箱即用。它适合需要并行指挥多个代理的工作流，每个代理都在独立工作区中运行；应用还可以自动处理重复任务。Node.js 已安装，项目副本也已准备就绪，现在可以安装应用并连接存储库。

本课将学习如何：

- 安装 GitHub Copilot 应用并登录。
- 从 GitHub 存储库将项目添加到应用。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解应用本身。

## 场景

团队正开始使用 AI 代理处理不断增长的待办事项。Copilot 应用提供了一个统一位置来安排这些工作：选择 issue、运行代理、审查更改并合并拉取请求。本课会指导您完成安装、连接，并熟悉如何围绕项目开始对话。

> [!NOTE]
> 使用应用需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略启用。

## 安装并配置 GitHub Copilot 应用

使用 GitHub Copilot 应用的第一步是安装它。Windows、macOS 和 Linux 均提供相应版本。现在安装应用、完成身份验证并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot 应用主页][download-app]。
2. 下载适用于您平台的应用，并按照主页中的说明安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，并按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成引导设置。然后打开 **Settings**，选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照浏览器中的提示授权应用，详细说明请参阅[Enterprise Server 登录指南][ghes-sign-in]。

5. 如果引导设置提供存储库选择，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过此步骤，之后再添加项目。
6. 按提示选择主题，然后完成引导设置。
7. 在侧栏的 **Sessions** 下查找存储库。如果已列出，则无需再次添加。
8. 如果尚未连接存储库，选择 **Sessions** 旁边的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧栏中。此处使用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，每个存储库下方再列出各个会话。

## 熟悉工作区

项目连接后，花些时间了解工作区。应用侧栏将功能分成几个区域：

- **New**：从这里开始与 Copilot 的新聊天会话。
- **Pull requests**：通过应用原生 GitHub 集成显示拉取请求。可以浏览和筛选 PR、检查 CI 状态并审查 PR，无需离开应用。
- **Issues**：以相同方式显示 issue。可以浏览和筛选 issue，并从 issue 启动会话。
- **Automations**：保存按计划或按需运行的代理任务。适合管理待办列表、定期项目维护或其他希望委派的重复工作。总结课程会将其作为后续学习内容，而非额外工作坊练习。
- **Customize**：通过 MCP 服务器、插件、技能和其他组件扩展 Copilot 应用。本工作坊会用它配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量对话，不需要独立分支或工作区。开始首次聊天后才会显示此区域。如果尚未显示，请选择 **Sessions** 旁边的 **+** 开始首次聊天。
- **Sessions**：将存储库文件夹和代理会话归在一起。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择其下的会话可返回对应对话。每个会话都在独立隔离的工作区中运行，因此可以同时运行多个会话而不会互相干扰。添加星级评分时将开始首次会话。

完成工作坊期间，您会逐步了解这些工作区功能。

> [!TIP]
> 不确定如何操作或功能是否可用时，可以直接询问 Copilot，它会帮助您了解。

### 查找预置的待办事项

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在查看创建模板时自动生成的待办事项。

1. 在侧栏的 **Sessions** 下选择 Tailspin Toys 存储库文件夹，而不是其下的某个会话。然后在存储库的顶部导航中选择 **Issues**。
2. 按标题查找以下 issue，不要假设它们的编号：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个 issue 并阅读其详情。每个 issue 都可以作为启动代理会话的入口。完成首次小改动后，您会从筛选 issue 开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 列表会自动筛选，只显示已添加到 Copilot 应用的存储库中的项目。若要查看其他存储库的工作项，请将对应存储库添加到应用。

## 尝试快速聊天

熟悉应用的一种好方法是询问应用本身的问题，而**快速聊天**正适合此用途。快速聊天无需创建分支或 worktree，可用于提问或头脑风暴，无需创建会话。

1. 在侧栏中选择 **Chats** 旁边的 **+**，开始新聊天。如果尚未显示 **Chats**，先选择 **Sessions** 旁边的 **+** 开始首次聊天；之后就会出现 **Chats**。
2. 询问应用中的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 阅读对话视图中的回复。您会了解到每个会话都在独立的 Git worktree 中运行，因此可以同时运行多个代理而不会互相影响。您可以继续对话，也可以随时开始新聊天。

## 总结和后续步骤

恭喜！您已安装 GitHub Copilot 应用、连接项目并探索工作区。您了解了如何：

- 安装应用并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区并在 **Issues** 中查找预置待办事项。
- 使用快速聊天提出临时问题。

接下来，[启动首个代理会话][next-lesson]，在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot 应用][about-copilot-app]
- [开始使用 GitHub Copilot 应用][getting-started]
- [在 GitHub Copilot 应用中使用代理会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
