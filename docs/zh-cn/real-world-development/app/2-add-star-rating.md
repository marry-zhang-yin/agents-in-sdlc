---
title: "第 2 课 - 添加星级评分：快速改进"
description: "在 GitHub Copilot 应用中启动首个代理会话，为游戏卡片添加小改动，并将其作为首个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

熟悉工作区并尝试快速聊天后，现在可以启动**代理会话**，首次修改项目了。我们先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。让代理展示评分、审查更改，并将其作为首个拉取请求合并。

本课将学习如何：

- 启动代理会话并了解会话结构。
- 让代理对项目进行小而聚焦的修改。
- 在工作区差异视图中审查更改。
- 在本机运行应用，并在浏览器中确认更改。
- 创建并合并您的第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，详情页已经显示评分。但主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，让代理在每张卡片上显示现有评分。这项小而独立的修改很适合作为首次会话的练习。

## 会话的组成

**会话**是与代理进行的对话，它会在独立的工作区中运行。每个会话都有专用的 **Git worktree 和分支**，因此可以同时运行多个会话，例如一个添加功能，另一个修复缺陷，而不会互相影响。侧栏会按存储库分组显示会话，选择任一会话即可切换。

会话中有三类内容：与代理的**对话**、代理探索和编辑文件时的**工具活动**，以及显示差异的**已更改文件**列表。

## 启动会话并请求修改

开始新会话，探索项目并实现功能。在[应用设置][prior-lesson]期间，您已从 GitHub 存储库添加项目。现在为该存储库创建新会话并提出修改请求。

1. 返回或打开 GitHub Copilot 应用。
2. 选择侧栏顶部的 **+**，启动会话。
3. 为存储库选择 `tailspin-toys`。
4. 在提示框下方选择**新工作树**和 **Interactive** 模式。然后使用以下提示请求修改：

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot 应用会先创建新的 worktree，也就是项目的隔离副本。然后它会探索项目，找到需要修改的文件并编写所需代码。您已使用 Copilot 应用添加了新功能。

## 审查差异

所有 AI 生成的更改在合并前都应审查，即使更改很小也不例外。现在就在 Copilot 应用中检查更改。

1. 选择应用右上角的 **Toggle review panel**。在打开的面板中选择 **Changes**，查看已更改文件及其差异。

    ![GitHub Copilot 应用顶部工具栏截图，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 您应该会看到 `GameCard.astro` 中添加了代码，该文件用于显示游戏详情。代码应类似以下内容：在有评分时显示评分；当 `starRating` 为 `null` 时显示 `No rating yet`：

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Copilot 和其他生成式 AI 工具一样具有概率性，因此实际代码可能有所不同，但整体实现应该相近。

## 检查更改

打开浏览器前，先审查代理自动检查的结果。确认测试覆盖了数值 `starRating` 和 `null` 时的回退状态。缺少先决条件或被跳过的检查不算通过；批准任何安装请求前，请先审查请求内容。

不能只阅读代码就假定它能正常工作。让 Copilot 打开网站，以便在浏览器中检查更新后的 UI。可以让它启动网站，并在浏览器画布中打开。

> [!TIP]
> 画布是 Copilot 应用中内置的交互式小组件。稍后会探索自定义画布，甚至创建自己的画布；现在先使用内置浏览器画布。

1. 使用以下提示，让 Copilot 启动应用并在浏览器画布中打开页面：

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 片刻之后，应用会启动，浏览器窗口会在 Copilot 应用中打开。
3. 确认有评分的游戏卡片显示了满分为五分的评分。
4. 检查完成后，使用以下提示让 Copilot 停止此会话启动的开发服务器：

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 创建并合并首个拉取请求

您已完成功能开发！现在创建拉取请求 (PR)，将新代码合并到现有代码库。

1. 选择右上角的 **Create PR**。
2. 如果出现提示，选择 **Sign in with your browser**，并按提示完成身份验证。
3. 如果 Copilot 说明存储库策略要求先找到匹配的 issue 才能创建 PR，请确认它应遵循该流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查面板中打开 PR，并根据需要进行审查。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并 PR。

## 总结和后续步骤

恭喜！您已使用 GitHub Copilot 应用交付首个更改。具体来说，您：

- 启动代理会话并了解会话结构。
- 引导代理对游戏卡片进行小而聚焦的修改。
- 在工作区差异视图中审查更改。
- 在本机运行应用，并在浏览器中确认星级评分。
- 创建并审查 PR 1 的检查结果，然后明确授权合并。

接下来，从筛选 issue 入手，使用 [Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [在 GitHub Copilot 应用中使用代理会话][agent-sessions]
- [关于 GitHub Copilot 应用][about-copilot-app]
- [使用 GitHub Copilot 应用管理 issue 和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#install-and-configure-the-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
