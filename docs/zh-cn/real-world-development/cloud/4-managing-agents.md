---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：自定义代理][previous-lesson]

前两项练习中，您让 Copilot 云端代理执行了三个独立任务，用于改进用户体验和添加功能。云端代理虽然是异步、自主运行的，但监控任务仍然很重要。

您可以使用多种工具管理分配给云端代理的任务，包括 GitHub.com 上的[代理页面][agents-page]。在这个 mission control 中，可以查看有未关闭拉取请求（PR）的代理任务、探索代理执行的操作，并指导正在运行的会话。

本课将学习如何：

- 浏览代理页面并监控云端代理任务。
- 指导正在运行的会话，要求添加额外功能。

## 场景

将任务分配给代理以创建高对比度模式后，团队意识到也应该添加浅色模式。由于代理已经在更新网站样式并添加切换功能，将这项功能一并加入是合理的。现在指导代理同时实现浅色模式和高对比度模式。

## 查看 Copilot 云端代理任务

查看当前分配给 Copilot 云端代理的所有任务状态。

1. 打开 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务。您应该能看到已分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 生成用于修改游戏的 API。
    - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的步骤，例如：
    - 从存储库检出代码。
    - 为 Copilot 创建工作环境。
    - 设置 MCP 服务器。
    - 执行完成任务所需的操作。

> [!NOTE]
> 显示的具体步骤会因 Copilot 的工作状态和执行方式而异。

4. 同时留意右侧的拉取请求（PR）面板。您可以在这里查看 PR 和更改的文件，以便进一步监控。

## 指导云端代理

了解当前任务后，现在要求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择与添加高对比度模式相关的会话。确切标题会因 Copilot 使用的名称和当前工作状态而异。

    ![mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。出现类似下方的消息时，就表示代理已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中突出显示“Steer active session while Copilot is working”对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会开始处理更新后的任务。它会在完成您发送提示时正在执行的步骤后，将新要求加入工作流程。

这同样需要几分钟。等待时，可以停下来回顾目前学到和探索的内容。

## 总结和后续步骤

本课介绍了 Copilot 代理页面，这是监控和指导 GitHub Copilot 云端代理任务的中心位置。使用 mission control 可以跟踪所有进行中和已完成的任务、审查代理执行的工作，也可以在任务进行中重定向它们。

本课中，您探索了以下内容：

- 使用 mission control 和代理页面监控云端代理任务。
- 重定向正在运行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，[迭代审查 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
