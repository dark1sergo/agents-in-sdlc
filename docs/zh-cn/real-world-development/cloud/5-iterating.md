---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理代理][previous-lesson] |
|:--|

## 审查工作成果

在整个实验中，你与 GitHub Copilot 协作完成了多个任务，改进用户体验并添加功能。你请 Copilot 为代码添加文档、为设计团队构建相关游戏功能以供迭代，并实现包括高对比度和浅色模式切换开关在内的无障碍访问功能。现在来探索代码更改；必要时也可以向 Copilot 提供反馈，进一步改进结果。

### 场景

如前所述，生成式 AI 并不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码并遵循正常的 DevOps 流程。接下来，先审查 GitHub Copilot 为代码添加文档、创建相关游戏功能和实现无障碍访问功能所做的建议，然后再为团队启用审查。

## 安全和 GitHub Copilot 云智能体

由于 Copilot 云智能体会异步且无人监督地执行任务，因此需要遵循一些安全限制：

- Copilot 只能读取存储库，并且只对用于编写代码的分支具有写入权限。
- 云智能体在 GitHub Actions 中运行，并创建独立的临时环境进行工作。
- GitHub Actions 工作流必须经过人工批准后才能运行。
- [默认情况下，外部资源访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot 云智能体创建的第一个拉取请求（PR）：为代码添加文档。你将在 GitHub.com 上通过标准 PR 界面完成此任务。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器调用。你也可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开 PR 列表。
3. 打开标题类似 **Add missing documentation** 或者描述更详细的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以休息一下，也可以回顾迄今为止学到的内容。

4. PR 准备就绪后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 浏览刚更新的代码，其中包含新建的 TSDoc 文档注释及其他文档。具体更改可能会有所不同。

    查看更改时，留意 TSDoc 文档注释、TypeScript 约定和文件注释标题。这些要求来自练习 2 开始时审查的自定义指令文件。

6. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流在拉取请求的检查部分排队等待运行。如果一切正常，单个 Astro 应用程序的项目检查应该会通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 进行更改

与 Copilot 协作并非单向过程。你可以像对待团队成员一样，在拉取请求评论或代码内联评论中提及 Copilot。Copilot 会读取这些评论并启动新会话来处理请求。由于结果具有非确定性，我们无法提供确切的提示文本。你可以要求 Copilot 更新以下文档内容：

- 在每个代码文件开头添加简短说明文件用途的注释标题；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建 README，介绍 Astro 应用程序的结构。

1. 添加评论，请求 Copilot 更改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的任一示例，也可以提出其他你希望它对代码库文档进行的更改。
2. 选择 **View Session**，观察 Copilot 执行工作。留意 Copilot 如何启动新会话来应用更新。
3. 选择 **Back to pull request** 返回拉取请求。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中应该会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

可以继续迭代，直到满意为止。满意后，可以将 PR 从草稿状态改为就绪，然后合并到 main 分支。

![将 PR 转为就绪状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

现在返回 Copilot 为解决在游戏详情页显示相关游戏的议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 或者描述更详细的 PR。
4. 选择 **Files changed** 选项卡审查生成的代码。
5. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
6. 你应该会看到一些工作流正在等待批准的指示器。
7. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 你应该会看到工作流在拉取请求的检查部分排队等待运行。如果一切正常，单个 Astro 应用程序的项目检查应该会通过。此过程可能需要几分钟。
9. **可选：**你也可以在 Codespace 中切换到此分支，手动测试相关游戏功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已构建相关游戏功能！与之前一样，你可以通过迭代让 Copilot 云智能体改进结果。例如，可以要求 Copilot 调整显示的相关游戏数量，或添加文件注释标题和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义指令！）。与之前一样，可以在 **Conversation** 选项卡中添加评论来提出请求；Copilot 会读取评论并启动新会话。

## 审查无障碍访问功能

最后，审查通过无障碍访问自定义代理实现的功能。此 PR 应同时包含练习 3 中分配的高对比度模式，以及练习 4 在 Mission Control 中提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 或者描述更详细的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现时，特别留意：
   - 用于切换模式的 UI 组件；
   - 用于保存用户偏好的本地存储；
   - 高对比度和浅色模式的 CSS 或样式更改；
   - 无障碍访问属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认符合要求后，返回 **Conversation** 选项卡并向下滚动。
7. 你应该会看到一些工作流正在等待批准的指示器。
8. 如果有工作流等待批准，请选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 你应该会看到工作流在拉取请求的检查部分排队等待运行。如果一切正常，单个 Astro 应用程序的项目检查应该会通过。此过程可能需要几分钟。
10. **可选：**你可以在 Codespace 中切换到此分支，手动测试无障碍访问功能。导航到 Codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换开关，确认功能正常，并且刷新页面后设置仍然有效。

留意无障碍访问自定义代理如何引导 Copilot 按照无障碍最佳实践实现这些功能。如果发现无障碍方面的问题或改进点，可以像处理之前的 PR 一样，在评论中提及 **@copilot** 请求更新。

## 可选练习——继续委派任务

云智能体最适合处理待办事项中的真实任务，让你可以把注意力转移到其他工作。继续练习这种工作方式：在存储库中创建更多议题并分配给 Copilot。可以尝试：

- 在游戏详情页创建支持者兴趣表单；
- 为游戏列表页添加分页；
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体工作环境的全部内容。在这些课程中，你：

- **检查了本存储库自带的自定义指令文件**，以便稍后了解云智能体如何应用这些指令；
- **将议题分配给 Copilot 云智能体**，观察它设置环境、制定计划并异步执行任务；
- **创建并使用自定义代理**来处理无障碍访问，实现高对比度和浅色模式切换开关；
- **使用 Copilot 代理页面作为 Mission Control**，监控并引导无障碍访问会话；
- **审查并迭代改进云智能体创建的拉取请求**，提及 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

你已完成云智能体工作环境的全部内容。想继续探索，可以学习其他工作环境，补充本次实践的内容：

- 🖥️ **[VS Code 工作环境](../../vscode/)**——直接在 IDE 中探索 Copilot Chat 代理模式和 MCP 集成。
- 💻 **[CLI 工作环境](../../cli/)**——从终端交付两个经过审查的更改，体验 Plan 和 Autopilot 模式、代理技能、自定义 QA 代理、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体桥接。

在自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体；
- 为其他领域创建自定义代理；
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 代理][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理代理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
