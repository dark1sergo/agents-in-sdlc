---
title: "课程 2 - 添加星级评分：快速改进"
description: "在 GitHub Copilot app 中开始第一个代理会话，为游戏卡片进行小幅更改，并将其作为你的第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

浏览工作区并使用快速聊天后，现在可以开始**代理会话**，对项目进行第一次更改了。先从小处着手：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示评分。你将请代理显示评分、审查更改，并将其作为第一个拉取请求合并。

在本课程中，你将：

- 开始代理会话并了解会话结构；
- 请代理对项目进行小幅且有明确目标的更改；
- 在工作区差异视图中审查更改；
- 在本地运行应用，在浏览器中确认更改；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，游戏详情页已经显示了该评分。不过主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身，你将让代理在每张卡片上显示现有评分。这项更改小而独立，非常适合作为你的第一个会话任务。

## 会话的组成

**会话**是与代理进行对话的工作区。每个会话都有专用的 **Git 工作树和分支**，因此可以同时运行多个会话（例如一个添加功能，另一个修复 bug），而不会互相影响。会话按存储库分组显示在侧边栏中；选择任意会话即可切换到该会话。

会话中有三类内容：与代理的**对话**、代理探索和编辑文件时执行的**工具操作**，以及显示差异的**已更改文件**列表。

## 开始会话并请求更改

开始新会话，探索项目并实现功能。在[应用设置][prior-lesson]期间，你已从 GitHub 存储库添加项目。现在为该存储库创建新会话并请求更改。

1. 返回或打开 GitHub Copilot app。
2. 选择侧边栏顶部的 **+**，开始会话。
3. 为存储库选择 `tailspin-toys`。
4. 在提示框下方选择 **new working tree** 和 **Interactive** 模式。然后使用以下提示请求更改：

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. 按 <kbd>Enter</kbd> 将提示发送给 Copilot。

Copilot app 会先创建新的工作树，也就是项目的独立副本。然后探索项目，找到需要修改的文件并编写所需代码。你已使用 Copilot app 添加了一项新功能！

## 审查差异

所有 AI 生成的更改在合并前都应审查，即使更改很小也不例外。现在就在 Copilot app 中检查这些更改。

1. 在 app 的右上角选择 **Toggle review panel**。在打开的面板中选择 **Changes**，查看已更改的文件和差异。

    ![GitHub Copilot app 顶部工具栏，箭头指向 Create PR 右侧的 Toggle review panel 按钮](../../../_images/app-2-review-panel.png)

2. 你应该会看到 `GameCard.astro` 中新增了代码，这是用于显示游戏详情的核心文件。代码应类似以下内容：一个小代码块，在有评分时显示评分，在 `starRating` 为 `null` 时显示 `No rating yet`：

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
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此生成的具体代码可能与上述示例不同，但应该大致相似。

## 检查更改

在打开浏览器前，先审查代理自动检查的结果。确认测试覆盖了数字 `starRating` 和 `null` 备用文本。缺少先决条件或跳过的检查不算通过；批准任何安装请求前请先审查。

当然，不能只阅读代码就假定它能正常工作。让 Copilot 打开网站，以便检查更新后的 UI。我们可以请它启动网站，然后在浏览器画布中打开。

> [!TIP]
> 画布是 Copilot app 中可直接使用的交互式小部件。稍后会了解自定义画布，甚至创建自己的画布；目前先使用内置的浏览器画布。

1. 使用以下提示，请 Copilot 启动 app 并在浏览器画布中打开页面：

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. 片刻之后，app 会启动，Copilot app 中也会打开浏览器窗口。
3. 确认有评分的游戏卡片显示了满分为五分的评分。
4. 完成后，使用以下提示请 Copilot 停止为此会话启动的开发服务器：

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 创建并合并第一个拉取请求

你已完成这项功能！接下来创建拉取请求（PR），将新代码合并到现有代码库。

1. 选择右上角的 **Create PR**。
2. 如果出现提示，请选择 **Sign in with your browser**，并按照说明完成身份验证。
3. 如果 Copilot 说明存储库策略要求先找到匹配议题才能创建 PR，请确认它应遵循该流程。
4. Copilot 会开始创建 PR。
5. 选择聊天上方的 **PR** 气泡，在审查窗格中打开 PR。你可以根据需要在此审查 PR。
6. 准备就绪后，选择 **Ready to merge**。
7. 在新对话框中选择 **Merge pull request**，合并拉取请求！

## 总结和后续步骤

恭喜你！你已使用 GitHub Copilot app 完成并交付第一个更改！具体来说，你：

- 开始了代理会话并了解会话的结构；
- 指示代理对游戏卡片进行小幅且有明确目标的更改；
- 在工作区差异视图中审查更改；
- 在本地运行应用，在浏览器中确认星级评分；
- 创建并审查第一个 PR 的检查，然后明确合并 PR。

接下来，你将[从筛选议题开始，使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [在 GitHub Copilot app 中使用代理会话][agent-sessions]
- [关于 GitHub Copilot app][about-copilot-app]
- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#安装并配置-github-copilot-app
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
