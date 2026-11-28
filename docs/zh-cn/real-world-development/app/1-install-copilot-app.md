---
title: "课程 1 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，从 GitHub 存储库连接模板项目，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于代理驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此你的存储库、分支和 CI 管道开箱即用。它专为同时指挥多个代理的工作流程设计，每个代理都在独立的工作区中运行；你无需亲自完成所有工作，还可以自动执行重复任务。Node.js 已安装，项目副本也已准备就绪，接下来安装 app 并连接存储库。

在本课程中，你将：

- 安装 GitHub Copilot app 并登录；
- 从 GitHub 存储库将项目添加到 app；
- 熟悉工作区，包括模板为你预先创建的待办事项；
- 尝试快速聊天，了解 app 本身。

## 场景

你的团队正在使用 AI 代理处理不断增长的待办事项。Copilot app 为你提供一个集中工作平台，可以选择议题、运行代理、审查更改并合并拉取请求。本课程会完成安装和连接，并让你熟悉如何围绕项目开始对话。

> [!NOTE]
> 需要使用符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略处于启用状态。

## 安装并配置 GitHub Copilot app

要使用 GitHub Copilot app，第一步自然是安装。Windows、macOS 和 Linux 均提供相应版本。现在安装 app、完成身份验证并将 Tailspin Toys 存储库添加到 app。

1. 在浏览器中打开 [GitHub Copilot app 的介绍页面][download-app]。
2. 下载适用于你平台的 app，并按照介绍页面上的说明安装。
3. 安装后打开 app。
4. 选择 **Sign in to GitHub**，然后按照提示使用 GitHub.com 或 GHE.com 帐户登录。如果使用具有数据驻留功能的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云帐户完成引导设置。然后打开 **Settings**，选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照提示在浏览器中授权 app，如[Enterprise Server 登录指南][ghes-sign-in]所述。

5. 如果引导设置期间出现存储库选择界面，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在引导设置完成后再添加项目。
6. 按照提示选择主题，然后完成引导设置。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，则无需再次添加。
8. 如果尚未连接存储库，请选择 **Sessions** 旁边的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧边栏中。此处采用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，每个存储库下方会列出单独的会话。

## 熟悉工作区

项目已连接，现在花点时间了解各项功能。app 会将内容组织在侧边栏的几个区域中：

- **New**——顾名思义，可以在此开始与 Copilot 的新聊天会话！
- **Pull requests**——通过 app 原生 GitHub 集成显示的拉取请求。你可以在此浏览和筛选拉取请求、查看 CI 状态并审查 PR，无需离开 app。
- **Issues**——同样通过 app 原生 GitHub 集成显示的议题。你可以在此浏览和筛选议题，并从议题开始会话。
- **Automations**——按计划或按需运行的已保存代理任务。你可以用它管理待办事项、定期维护项目，或委派其他繁琐工作。本课程会将自动化作为后续学习内容介绍，而不是另一项研讨会练习。
- **Customize**——以 MCP 服务器、插件、技能和其他组件的形式为 Copilot app 添加功能。你将用它配置 Playwright MCP。
- **Chats**——无需单独分支或工作区的轻量对话，用于提问和头脑风暴。首次开始聊天后，此部分才会显示。如果未显示，请选择 **Sessions** 旁边的 **+** 开始第一次聊天。
- **Sessions**——包含存储库文件夹及其代理会话。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择存储库下的会话可返回对应对话。每个会话都在独立工作区中运行，因此可以同时运行多个会话，而不会互相影响。添加星级评分时，你将开始第一个会话。

随着研讨会继续进行，你会逐步了解工作区！

> [!TIP]
> 不确定如何操作时，可以询问 Copilot！如果不清楚某项功能的用法或是否可行，可以请 Copilot 指引你。

### 查找已创建的待办事项

几乎所有项目都有待办事项，Tailspin Toys 也不例外。现在查看存储库中的待办事项列表。它们是在创建模板时自动生成的。

1. 在侧边栏的 **Sessions** 下选择 Tailspin Toys 存储库文件夹，而不是其下方的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 按标题查找以下议题，不要假定它们的编号固定：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择一个议题阅读详情。每个议题也都可以作为启动代理会话的入口。完成第一个小更改后，你将从筛选议题开始工作。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的相关项。想查看其他存储库中的工作项？将这些存储库也添加到 app！

## 尝试快速聊天

熟悉 app 的一种好方法是用它了解 *app 本身*，而**快速聊天**正适合此用途。快速聊天可以让你提问或头脑风暴，而不会创建分支或工作树；非常适合无需启动会话的临时问题。

1. 在侧边栏中选择 **Chats** 旁边的 **+**，开始新聊天。如果尚未显示 **Chats**，请先选择 **Sessions** 旁边的 **+** 开始首次聊天；之后 **Chats** 就会显示。
2. 询问 app 中的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 阅读对话视图中的响应。你会看到每个会话都在独立的 Git 工作树中运行，因此可以同时运行多个代理而不会互相影响。你可以继续对话，也可以随时开始新聊天。

## 总结和后续步骤

恭喜你！你已安装 GitHub Copilot app、连接项目并探索工作区。你学会了：

- 安装 app 并登录 GitHub；
- 从 GitHub 存储库添加项目；
- 熟悉工作区并在 **Issues** 中查找已创建的待办事项；
- 使用快速聊天提出临时问题。

接下来，你将[开始第一个代理会话][next-lesson]，在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [开始使用 GitHub Copilot app][getting-started]
- [在 GitHub Copilot app 中使用代理会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
