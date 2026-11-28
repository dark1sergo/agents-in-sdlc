---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债问题，例如尚未解决的安全问题、需要更新的旧代码，或长期滞留在待办事项中的功能请求。GitHub Copilot 云智能体可以自主执行更新代码和添加功能等任务。代理完成工作后，会创建一个草稿 PR，供开发人员审查。这样可以将繁琐任务交给代理，加快开发流程，让开发人员专注于更重要的工作。

你将在 Copilot 云智能体中探索以下内容：

- 自定义代码生成环境；
- 确保安全地执行操作；
- 明确界定议题范围的重要性；
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债需要处理。最初受雇开发网站的承包商没有留下完善的文档，事实上，你会发现项目完全缺少文档。团队希望首先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队也准备改进游戏发现体验。他们希望每款游戏的详情页都显示相关游戏，也就是属于同一类别的其他游戏。目前不需要精致的实现，只需要能进行用户体验验收测试的版本。此需求目前是一个阻碍，但还有优先级更高的议题需要处理。

这两项任务都可能很快被推迟处理，因此很适合分配给 Copilot 云智能体。Copilot 云智能体可以异步处理它们，让开发人员专注于其他任务，稍后再回来审查 Copilot 的工作并确认结果符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可以像开发人员一样在后台执行任务。就像与开发人员协作一样，你可以通过多种方式与它合作，包括[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求来跟踪进度、设置工作环境并开始处理任务。你可以在 Copilot 会话进行中或完成后查看详情。建议的解决方案准备好接受审查时，Copilot 会在拉取请求中标记你！

## 明确界定指令范围的重要性

GitHub Copilot 没有魔法，使用它不代表你可以跳过思考。即使是看似简单的操作，深入分析后也会发现其复杂性，因此请[谨慎确定分配给 Copilot 云智能体的任务范围][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、试验并逐步调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

在前面的练习中，你了解了自定义指令及其如何引导 Copilot。如果已经完成自定义指令练习，就会看到 `.github/copilot-instructions.md` 的作用；如果尚未完成，现在正好可以快速浏览。在向 Copilot 云智能体分配工作之前，只需阅读本存储库自带的指令文件，了解其影响即可，无需进行更改。

在存储库的 GitHub Web 界面中，或在已运行的 codespace 中，只读查看以下文件：

- `.github/copilot-instructions.md`：查看 **Code standards** 章节，尤其留意 TypeScript 约定和 TSDoc 文档注释的要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将这些指令限定为 `**/*.test.ts` 文件。

在下一节中，将标题为 `Code lacks documentation` 的议题分配给云智能体。留意随后创建的拉取请求是否包含 TSDoc 文档注释、TypeScript 约定和文件注释标题——这些内容来自上述指令文件。稍后练习中审查 PR 时还会再次说明。

## 为 Copilot 云智能体设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，以确保环境正常。将任务分配给以类似软件工程师方式工作的 Copilot 时也是如此。

云智能体使用 [GitHub Actions][github-actions] 执行任务。你可以创建一个[专用设置工作流][setup-workflow]，并在 `.github/workflows/copilot-setup-steps.yml` 文件中配置，让它在 Copilot 开始工作前运行。这能确保它可以使用所需的开发工具和依赖项。实验室已预先配置好此工作流，以确保练习顺利并提供学习机会。它会为 Copilot 安装 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及单个 Astro 应用程序所需的已迁移和填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限限制为执行*这些步骤*所需的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不在设置步骤中克隆存储库，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用程序设置 - Node.js（整个应用现在都是 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

此文件看起来与其他 GitHub 工作流相同，但有几个关键点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求之前，GitHub Actions 会运行此作业。
- 留意 `workflow_dispatch` 触发器。它允许你在存储库的 **Actions** 选项卡中手动运行工作流。这有助于测试工作流是否成功，而不必等待 Copilot 触发它。

## 添加文档

尽管每个人都明白文档的重要性，但大多数项目的信息都已过时或完全缺失。这类技术债经常得不到处理，会降低工作效率，也让维护代码库或引入新团队成员变得更加困难。幸运的是，Copilot 擅长创建文档，因此非常适合将此议题分配给 Copilot 云智能体。它会在后台生成所需的文档。稍后的练习中，你会回来审查它的工作。

1. 在新的浏览器标签页中，导航到 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 创建新议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

    ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

    ![Copilot 议题分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的拉取请求（PR），其标题类似 `[WIP]: Code lacks documentation`。如果列表中还没有新 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建了一个待办事项列表。

> [!NOTE]
> Copilot 生成待办事项列表可能需要几分钟。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方法。

13. 查看列表和它计划完成的任务。
14. 向下滚动拉取请求时间线，你应该会看到 Copilot 已开始处理此议题的更新。
15. 选择 **View session** 按钮。

    ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 你可能需要刷新页面才能看到已更新的指示器。

16. 留意你可以滚动查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并确定合适计划，以及编写代码。

整个过程可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让我们可以专注于其他工作。现在就利用这一点：再分配一个任务给 Copilot 云智能体，同时开始编写代码，为应用添加功能。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot 云智能体的一大优势在于能够划分工作，让你可以专注于一组任务，而它处理另一组。为设计团队添加相关游戏部分可能不会花很长时间，但这段时间仍可用于其他工作。现在将这项任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新议题对话框。
4. 选择 **Blank issue** 使用空白模板。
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

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

    ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后你会在议题的第一条评论中看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在认真处理第二项请求！Copilot 云智能体的工作方式类似软件工程师，因此你不需要一直监控它，完成后再审查即可。现在来创建并使用自定义代理。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将议题分配给云智能体，让它异步处理。可以让 Copilot 处理技术债、创建新功能，或帮助将代码从一种框架迁移到另一种框架。

你探索了以下内容：

- 自定义代码生成环境；
- 确保安全地执行操作；
- 明确界定议题范围的重要性；
- 将议题分配给 Copilot。

云智能体正在后台处理任务，现在可以开始创建和使用自定义代理。[Copilot 云智能体也可以使用 MCP 服务器][cloud-agent-mcp]，还可以使用自定义指令；我们已在前面的模块中介绍了这些内容。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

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
