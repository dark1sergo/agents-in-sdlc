---
title: "练习 2 - 使用 Copilot 代理模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。作为开发人员，通常需要找到所有相关文件、进行更改、运行测试、调试、找出遗漏的文件并再次更新……如此反复。

这正是 Copilot 代理模式的用武之地。

Copilot 代理模式旨在让你在 IDE 中更自主地工作。它的行为类似开发人员：先探索现有项目结构，执行所需更新，运行测试等任务，并自动修复发现的问题。接下来看看如何使用代理模式为网站添加新功能。

> [!NOTE]
> 名称相似，但代理模式和云智能体适用于两种不同的体验。代理模式在 IDE 中执行任务，支持快速反馈和交互。云智能体则像团队中的同伴开发人员一样异步工作，通过议题和拉取请求与你协作。

在本练习中，你将了解：

- Copilot 代理模式如何探索项目、识别相关文件并协调更改。
- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能。
- 如何在将代码合并到代码库之前审查 Copilot 代理模式生成的更改和测试。

## 场景

随着游戏列表不断增长，你希望让用户按类别和发行商筛选。上一练习已添加发行商辅助函数，现在将使用 Copilot 代理模式完成其余数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

进行任何更改前，先探索 Tailspin Toys 网站，了解它当前的功能。

该网站是一个以开发人员为主题的棋盘游戏众筹平台。它允许用户列出游戏并显示游戏详情。网站是一个 Astro 应用，会在构建时将页面呈现为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数位于 `src/lib/`，交互功能则通过使用标准 DOM API 的精简、局部 Astro `<script>` 添加。

### 启动网站

项目提供了 `npm run dev` 任务，启动单个 Astro 开发服务器，让网站更容易运行。在 GitHub Codespace 中按以下步骤操作：

1. 返回 codespace。上一练习结束后，你应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端窗口。
3. 创建并切换到筛选工作的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似以下内容的横幅，其中包含 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现提示你打开 `http://localhost:4321` 浏览器窗口的对话框，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），同时选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中，选择终端里的 localhost URL 后，系统会自动将你重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是一个通往 codespace 的私有隧道，网站服务器由 codespace 托管！

### 浏览网站

网站运行后，可以探索它的功能。主要功能包括：

- **主页**：显示棋盘游戏列表，包括标题、图片和描述。
- **游戏详情页**：选择游戏后会打开详情页，其中包含更多信息，例如标题、描述、发行商和类别。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始干净的对话。不同练习所用的模式和模型可能不同；每个步骤会在相关处说明。

网站初始版本可以正常运行，但我们希望添加新功能来改进它。先从浏览待办事项开始。你从模板设置项目时，系统已自动创建一组议题；请 GitHub Copilot 展示这些议题。

1. 在 Chat 视图的代理下拉菜单中选择 **Agent**。**Agent** 代理会自主规划并跨文件实现更改、运行终端命令并调用工具。

   ![Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个模型。编写本研讨会时，我们使用了 Claude Sonnet 4.5，因此在说明中也使用该模型，希望由此获得相对一致的代码建议。但由于 LLM 具有概率性，你收到的建议可能与研讨会中的说明不同。这完全正常，也在预期之中。

> [!NOTE]
> 由于 LLM 具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问待办事项中的议题：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```
4. 选择 **Continue**，运行列出所有议题的命令。
5. 审查生成的议题列表。

你会看到 Copilot 甚至根据它认为对用户最有用的程度，为这些事项排定了优先级。

## 审查指令文件

让代理生成代码前，先审查用于向 Copilot 提供上下文的指令文件。我们将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件，其中包含了如何为网站添加功能的上下文。

1. 在 codespace 中导航到 `.github/instructions/ui.instructions.md`。
2. 留意其中关于如何添加功能的整体指导，包括：
   - 架构概述；
   - 组件设计、可测试性和无障碍访问原则；
   - 指向各类文件专用指令的链接，包括：
     - Astro；
     - Tailwind CSS；
     - Drizzle。

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于当前指令文件的位置。这样可以复用内容、将复杂指导拆分成更容易管理的小文件，并提供示例和模板。

## 实现筛选功能

完成筛选功能至少需要对应用进行三项独立更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页面，添加筛选 UI。

此外，合并前还需要运行测试并确认全部通过。Copilot 代理模式可以帮你完成这些任务！现在来添加此功能。

1. 可以继续使用当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui** 作为指令文件。

   ![选择 UI 指令文件示例的屏幕截图](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的代理下拉菜单中仍选中 **Agent**。

   ![Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

4. 确认模型仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据待办事项中的相关议题实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 如何先探索项目、找到与该功能相关的文件。你会看到它找到数据层辅助函数、UI 和测试，然后开始修改文件并运行测试。

   ![Copilot 正在探索项目文件的屏幕截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂度，这可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有更改都会提供 **Keep** 或 **Undo** 选项，因此不需要在工作进行时选择。

7. 按照 Copilot 的提示，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格提示用户确认运行测试的屏幕截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 此过程中可能会有几次暂停，甚至出现测试失败。这没有关系！Copilot 会反复生成代码和运行测试，直到任务完成且未检测到错误。

   ![显示 Copilot 代理模式完整 Chat 会话的屏幕截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查找潜在问题。

> [!CAUTION]
> 请记住，始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，体验新功能！
11. 确认一切正常并完成代码审查后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜你！在本练习中，你了解了如何使用 GitHub Copilot 代理模式为 Tailspin Toys 网站添加新功能。你学会了：

- GitHub Copilot 代理模式如何跨 UI 和数据层实现新功能；
- Copilot 代理模式如何探索项目、识别相关文件并协调更改；
- 如何在将代码合并到代码库之前审查 Copilot 代理模式生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 奖励探索练习——实现分页

随着游戏列表不断增长，网站需要支持分页。运用本练习中学到的技能，请 Copilot 更新网站以实现分页。编写代码时可考虑：

- 遵循现有最佳实践，包括使用已有的指令文件；
- 考虑分页方式，例如是否允许用户选择页面大小，或者将页面大小固定；
- 编写提示时，向 Copilot 提供必要指导，使实现符合你的要求；
- 可能需要与 GitHub Copilot 反复交互，要求它更改代码并补充上下文。这是使用 Copilot 的正常工作流程！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的代理模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
