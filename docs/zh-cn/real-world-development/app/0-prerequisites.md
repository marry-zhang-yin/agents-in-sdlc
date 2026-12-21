---
title: "第 0 课 - 先决条件"
description: "为 GitHub Copilot 应用课程做好准备：安装 Tailspin Toys 项目所需的 Node.js，并从模板创建自己的存储库副本。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot 应用是一款桌面应用，可作为 Copilot 和 GitHub 的中心工作区。本工作坊将在本机使用 GitHub Copilot 应用更新基于 Astro 构建的 Tailspin Toys 应用。开始之前，先确认本机已安装 Node.js，然后再安装 Copilot 应用。

本课将学习如何：

- 安装 Node.js，以便在本机运行项目测试。
- 根据模板创建自己的 Tailspin Toys 项目副本。

## 安装 Node.js

多节课程会让代理在本机开发功能并运行 Tailspin Toys 测试套件，这需要项目唯一的运行时 **[Node.js][nodejs]**。请安装当前的 **LTS** 版本。

所有平台最简单的方式都是使用官方安装程序：

1. 在操作系统中打开终端，例如 Windows Terminal、macOS 终端或常用终端。
2. 运行以下命令，检查已安装的 Node.js 版本：

    ```shell
    node --version
    npm --version
    ```

3. 如果两个命令都能成功运行，并且 Node.js 满足项目 README 和 `package.json` 中的要求，可以跳到下一节。

> [!TIP]
> 只有尚未安装 Node.js 或需要更新时，才需要完成以下步骤。

4. 打开 [Node.js 下载页面][node-download]。
5. 下载适用于操作系统的 **LTS** 版本。
6. 运行安装程序并接受默认设置。在 Windows 上，保持选中 **Add to PATH**。
7. 安装完成后，打开一个新的终端窗口。
8. 在新终端窗口中运行以下命令，确认安装成功：

    ```bash
    node --version
    npm --version
    ```

9. 应该会显示已安装的 Node.js 和 npm 版本。

> [!IMPORTANT]
> Copilot 应用中的代理也必须能够运行 `node --version` 和 `npm --version`。常用终端中运行成功，不代表应用也能访问这些命令。安装 Node.js 或更改 PATH 后，请完全退出并重新打开应用。如果会话中仍无法运行命令，请按照[会话环境故障排除步骤][session-environment]处理后再继续。

> [!IMPORTANT]
> 每个 worktree 也需要项目依赖项和用于端到端检查的 Playwright Chromium。准备 worktree 时，请遵循 Tailspin Toys 存储库 README，并在批准安装请求前先审查请求内容。

## 设置实验室存储库

您将在自己的 Tailspin Toys 项目副本上完成练习。现在从[模板存储库][template-repository]创建副本。新存储库包含实验所需的所有文件，安装应用后即可连接。

1. 在新的浏览器窗口中打开实验室的 GitHub 存储库：`https://github.com/github-samples/tailspin-toys`。
2. 在实验室存储库页面选择 **Use this template**，然后选择 **Create a new repository**。

    ![Use this template 按钮，下拉菜单中已选择 Create a new repository](../../../_images/app-0-use-template.png)

3. 如果您参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可在您有权使用 GitHub Copilot 的组织中创建新存储库。

    ![Create a new repository 表单，已将 github-samples/tailspin-toys 设为模板并填写存储库名称](../../../_images/app-0-create-repository.png)

4. 记下您创建的存储库路径（**organization-or-user-name/repository-name**），稍后会用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动创建一组 GitHub issue。整个工作坊都会使用这些 issue，不需要自行创建。

请使用全新的工作坊模板副本。它包含存储库指令、应用代码、测试、`quality-checks` 技能和现有画布扩展。工作坊中会自定义该技能并创建 QA 代理。若使用旧副本，请向活动导师确认其中包含所需文件。

## 总结和后续步骤

准备工作已完成！本课中，您：

- 安装了 Node.js，以便在本机构建和测试项目。
- 根据模板创建了自己的 Tailspin Toys 存储库副本。

接下来，[安装 GitHub Copilot 应用][next-lesson]、连接刚创建的存储库，并熟悉工作区。

## 资源

- [下载 Node.js][node-download]
- [根据模板创建存储库][template-repository]
- [关于 GitHub Copilot 应用][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#start-a-session-from-the-issue
