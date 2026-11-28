---
title: "练习 4 - 自定义代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义代理？

GitHub Copilot 中的[自定义代理][custom-agents-concept]是针对开发工作流程中的特定任务或领域定制的专用 AI 助手。你可以通过存储库 `.github/agents` 文件夹中的 Markdown 文件定义代理，为 Copilot 提供具体指令、最佳实践、编码模式和领域知识，帮助它更高效地完成特定类型的工作。团队可以将专业知识编写成可复用代理，例如确保符合 [WCAG][wcag] 规范的无障碍访问代理、遵循安全编码实践的安全代理，或保持测试模式一致的测试代理。

自定义代理由项目 `.github/agents` 文件夹或全局 `~/.copilot/agents` 目录中的 Markdown 文件定义。每个文件都包含 YAML frontmatter，至少包含 `name` 和 `description` 字段，后续 Markdown 提示则定义代理的行为、专业知识和指令。

### 自定义代理与代理技能

自定义代理和[代理技能][agent-skills-concept]存在一些逻辑上的重叠。两者主要通过 Markdown 文件定义，并告诉 AI 如何执行操作。最简单的区分方式是：**自定义代理**是执行工作的角色，而**技能**是工具。

自定义代理拥有独立的上下文窗口，能够协调技能（甚至其他代理）来完成任务。在本实验中，无障碍访问自定义代理会依据无障碍指南审查并更新网站；在此过程中，它可以调用拉取请求工作流程技能，或运行和管理测试的技能。

> [!NOTE]
> 编写自定义代理没有唯一的“正确”方式。与 AI 的其他应用一样，应针对自己的环境和场景反复测试和改进。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys 致力于让所有用户都能使用其众筹平台，无论用户的视觉能力或偏好如何。近期用户反馈指出，一些用户觉得当前深色主题难以阅读，因为文本和背景颜色的对比度不足。为解决此无障碍访问问题，设计团队要求实现可由用户开启或关闭的高对比度模式。

无障碍访问至关重要，因此你希望尽快实现此功能。接下来使用自定义代理生成所需功能。

在本练习中，你将：

- 审查现有的无障碍访问自定义代理；
- 在 Copilot Chat 中使用无障碍访问代理实现高对比度模式。

## 审查无障碍访问自定义代理

已经为你创建了无障碍访问自定义代理。先审查其内容，了解它将如何引导 Copilot。

返回 codespace，打开终端并从 `main` 创建新分支，用于无障碍访问工作（筛选 PR 会与练习 3 的工作分开）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> `name` 和 `description` frontmatter 是自定义代理的必需项。

3. 接下来浏览并审查以下内容：
   - 为无障碍网站生成代码时的核心职责；
   - 无障碍访问最佳实践；
   - HTML、CSS 和 JavaScript 代码示例；
   - 常见陷阱和错误清单。

## 在 Copilot Chat 中使用自定义代理

在 VS Code 中，Copilot Chat 视图底部的代理下拉菜单会显示 `.github/agents` 中定义的所有自定义代理。你可以选择自定义代理，让 Chat 会话遵循该代理的指令和工具配置。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，请返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始干净的对话。不同练习所用的模式和模型可能不同；每个步骤会在相关处说明。

1. 如果代理下拉菜单中尚未选择 **Agent**，请选择它。

   ![Chat 视图中代理选择器的屏幕截图。](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的代理下拉菜单（它会显示当前代理，默认为 **default**）。
3. 从可用代理列表中选择 **Accessibility agent**。
4. 向无障碍访问代理发送以下提示：

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat 会开始工作——探索代码库、提出更改建议并将编辑应用到项目文件。每次编辑都会在聊天中内联显示文件路径和差异，以便审查。
6. 随着编辑应用，**Files changed** 指示器会更新，让你查看代理修改了哪些文件。

> [!NOTE]
> 这可能需要几分钟。Copilot 会实际更改存储库，例如编辑 Astro 组件、CSS 和相关测试。

下一练习会审查并引导这项正在进行的工作。

## 总结和后续步骤

本课程介绍了 GitHub Copilot 中的[自定义代理][custom-agents]，即针对特定任务和领域定制的专用 AI 助手。借助自定义代理，可以将团队专业知识和标准编写成可复用代理，指导 Copilot 更有效地完成特定类型的工作。

你探索了以下内容：

- 自定义代理的定义方式；
- 在 Copilot Chat 代理模式中使用自定义代理。

接下来，你将[监控并引导代理的工作][next-lesson]，实时审查更改，并在同一会话中添加浅色模式切换开关。

## 资源

- [关于自定义代理][custom-agents]
- [在 IDE 中创建自定义代理][creating-custom-agents-ide]
- [VS Code 中的自定义代理][custom-agents-vscode]
- [自定义代理配置][custom-agents-config]
- [awesome-copilot 上的自定义代理][awesome-copilot-agents]

---

| [← 上一课：使用 Playwright MCP 服务器测试功能][previous-lesson] | [下一课：监控和管理代理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
