---
title: "课程 0 - 先决条件"
description: "为 GitHub Copilot app 课程做好准备：为 Tailspin Toys 项目安装 Node.js，并从模板创建自己的存储库副本。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

GitHub Copilot app 是一款桌面应用，是你使用 Copilot 和 GitHub 的中心平台。它可以快速访问议题和拉取请求，当然也能让你使用 GitHub Copilot 构建项目。本研讨会中，你将在本地使用 GitHub Copilot app 更新基于 Astro 构建的 Tailspin Toys 应用。开始前，先确认本地已安装 Node.js，然后安装 Copilot app。

在本课程中，你将：

- 安装 Node.js，以便在计算机上运行项目测试；
- 从模板创建自己的 Tailspin Toys 项目副本。

## 安装 Node.js

多节课程会请代理在本地构建功能并运行 Tailspin Toys 测试套件，这需要安装 **[Node.js][nodejs]**——它是该项目唯一需要的运行时。请安装当前的 **LTS** 版本。

所有平台上最简单的安装方式是使用官方安装程序：

1. 在操作系统中打开终端窗口，例如 Windows Terminal、macOS 终端或你通常使用的终端。
2. 运行以下命令，检查已安装的 Node.js 版本：

    ```shell
    node --version
    npm --version
    ```

3. 如果两个命令都能成功运行，并且 Node.js 满足项目 README 和 `package.json` 中的要求，可以跳到下一节。

> [!TIP]
> 仅当尚未安装 Node.js 或需要更新时，才需要完成以下步骤。

4. 打开 [Node.js 下载页面][node-download]。
5. 下载适用于你的操作系统的 **LTS** 版本。
6. 运行安装程序并接受默认选项。在 Windows 上，请保持选中 **Add to PATH** 选项。
7. 安装完成后，打开一个新的终端窗口。
8. 在新终端窗口中运行以下命令，确认安装成功：

    ```bash
    node --version
    npm --version
    ```

9. 你应该能看到已安装的 Node.js 和 npm 版本。

> [!IMPORTANT]
> Copilot app 的代理也必须能够运行 `node --version` 和 `npm --version`。在常用终端中成功运行命令，并不能保证 app 能运行这些命令。安装 Node.js 或更改 PATH 后，请完全退出并重新打开 app。如果会话中仍无法运行其中任一命令，请按照[会话环境故障排除步骤][session-environment]操作，然后再继续。

> [!IMPORTANT]
> 每个工作树也都需要项目依赖项和用于端到端检查的 Playwright Chromium。准备工作树时，请遵循 Tailspin Toys 存储库 README 中的说明，并在批准任何安装请求前先审查请求内容。

## 设置实验室存储库

你将在自己的 Tailspin Toys 项目副本中工作。现在从[模板存储库][template-repository]创建副本。新存储库包含实验所需的所有文件，安装 app 时会连接到该存储库。

1. 在新的浏览器窗口中，导航到本实验的 GitHub 存储库：`https://github.com/github-samples/tailspin-toys`。
2. 在实验室存储库页面中选择 **Use this template** 按钮，创建自己的存储库副本。然后选择 **Create a new repository**。

    ![Use this template 按钮，且从下拉菜单中选择了 Create a new repository](../../../_images/app-0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 举办的活动，请遵循导师提供的说明。否则，可以在你有权使用 GitHub Copilot 的组织中创建新存储库。

    ![Create a new repository 表单，已将 github-samples/tailspin-toys 设为模板并填写存储库名称](../../../_images/app-0-create-repository.png)

4. 记下新建存储库的路径（**organization-or-user-name/repository-name**），稍后在实验中会用到。

> [!NOTE]
> 从模板创建存储库时，系统会自动为你创建一组 GitHub 议题。整个研讨会都会围绕这些议题开展，无需自行创建。

请使用研讨会模板的新副本。它包含存储库指令、应用程序代码、测试、quality-checks 技能和现有的画布扩展。你将在研讨会中自定义技能并创建 QA 代理。如果使用的是较早的副本，请咨询导师，确认其中包含所需文件。

## 总结和后续步骤

环境已准备就绪！在本课程中，你：

- 安装了 Node.js，以便在计算机上构建和测试项目；
- 从模板创建了自己的 Tailspin Toys 存储库副本。

接下来，[安装 GitHub Copilot app][next-lesson]、连接刚刚创建的存储库，并熟悉工作区。

## 资源

- [下载 Node.js][node-download]
- [从模板创建存储库][template-repository]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../1-install-copilot-app/
[nodejs]: https://nodejs.org/
[node-download]: https://nodejs.org/en/download
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[session-environment]: ../3-agent-modes/#从议题开始会话
