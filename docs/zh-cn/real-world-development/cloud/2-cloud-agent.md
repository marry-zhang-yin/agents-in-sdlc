---
title: "练习 2 - GitHub Copilot 云端代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都面临技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot 云端代理可以自主执行更新代码和添加功能等任务。完成后，它会创建草稿 PR，供开发人员审查。这样可以将繁琐任务委派出去，加快开发流程，让开发人员专注于更重要的工作。

本课将使用云端代理探索以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下完善的文档，事实上项目完全缺少文档。团队希望首先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验。他们想在每款游戏的详情页展示同一类别中的其他游戏，让用户可以继续浏览。现在不需要完善的实现，只需要能用于用户体验验收测试的版本。该工作目前并非优先事项，但还有更紧急的 issue。

这类任务很容易被不断推迟，适合分配给 Copilot 云端代理。它可以异步处理任务，开发人员则可以继续处理其他工作，稍后再回来审查结果。

## 认识 GitHub Copilot 云端代理

[GitHub Copilot 云端代理](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。您可以通过多种方式启动任务，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置环境并开始工作。您可以在任务进行中或完成后查看 Copilot 会话。解决方案准备好供您审查时，Copilot 会在拉取请求中通知您。

## 明确指令范围的重要性

GitHub Copilot 并非魔法，您仍然需要思考。看似简单的操作也可能包含复杂细节，因此请注意合理界定云端代理任务范围，参阅[云端代理最佳实践][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、试验并根据结果调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 此存储库中的自定义指令

前面的练习介绍了自定义指令以及它们如何引导 Copilot。如果已完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的实际效果；否则，现在正适合快速查看。在将工作分配给云端代理前，以只读方式检查存储库中已有的指令文件，稍后就能辨认它们的作用。

在 GitHub 网页界面或已启动的 Codespace 中打开以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它会将这些指令限定在 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给云端代理时，请留意 PR 中的 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自上述指令文件，后续练习还会在审查 PR 时再次说明。

## 为 Copilot 云端代理设置开发环境

无论由谁编写代码，通常都需要准备特定环境并运行一些设置脚本，确保项目处于良好状态。将任务分配给 Copilot 时也一样，因为它会以类似软件工程师的方式工作。

云端代理使用 [GitHub Actions][github-actions] 执行任务。可以创建特殊的设置工作流，在代理开始工作之前运行。该工作流配置在 `.github/workflows/copilot-setup-steps.yml` 中，可安装所需开发工具和依赖项。实验室已预先配置好工作流，让学习流程更顺畅。它会为 Copilot 安装 Node.js、项目依赖、端到端测试所需的浏览器，以及迁移和填充数据后的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅设置步骤实际需要的最低权限。Copilot 会获得自己的操作令牌。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果未在设置步骤中克隆，Copilot 会在步骤结束后自动执行此操作。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端和应用设置：Node.js（整个应用现在都是 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这与其他 GitHub 工作流文件类似，但有几点值得留意：

- 它包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会先运行此作业。
- 其中的 `workflow_dispatch` 触发器可让您从存储库的 **Actions** 选项卡手动运行工作流。这有助于在等待 Copilot 运行前验证工作流。

## 添加文档

虽然每个人都知道文档的重要性，但大多数项目的信息都已过时或根本缺失。这类技术债务经常无人处理，会拖慢开发速度，也会增加维护代码库或引导新开发人员的难度。Copilot 擅长生成文档，因此很适合将这类 issue 分配给云端代理。它会在后台生成所需文档，之后您可以回来审查。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
   
  ![Copilot issue 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求（PR），其标题类似 `[WIP]: Code lacks documentation`。如果列表中没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，您应该会看到 Copilot 创建的待办事项清单。

> [!NOTE]
> Copilot 的待办事项清单可能需要几分钟才会显示在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看待办事项和计划执行的任务。
14. 向下滚动 PR 时间线，查看 Copilot 开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![查看 Copilot 会话](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码和理解项目状态、暂停思考并选择合适计划，以及编写代码。

此过程可能需要几分钟。Copilot 云端代理的主要目标之一是异步执行任务，让我们可以专注于其他工作。接下来会利用这一点：先为云端代理分配另一项任务，然后转而为应用编写代码。

## 在游戏详情页添加相关游戏

GitHub Copilot 云端代理的一大优点是能够分工：您可以处理一组任务，同时让它处理另一组。即使为设计团队添加相关游戏可能不需要很长时间，节省下来的时间仍可用于其他工作。现在将此任务分配给 Copilot 云端代理。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，您会看到 issue 的第一条评论中出现一组 👀，表示 Copilot 已开始处理。

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此您不需要持续监控，而是在完成后审查结果。现在转而了解如何创建和使用自定义代理。

## 总结和后续步骤

本课探索了 [GitHub Copilot 云端代理][copilot-agents]。可以将 issue 分配给云端代理，让它异步工作。您可以用 Copilot 处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课中，您探索了以下内容：

- 自定义代码生成环境。
- 确保操作安全。
- 明确界定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

云端代理正在后台工作，现在可以转而创建和使用自定义代理。[Copilot 云端代理也可以使用 MCP 服务器][cloud-agent-mcp]，并可使用之前课程中介绍的自定义指令。

## 资源

- [关于 Copilot 云端代理][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云端代理设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义代理 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
