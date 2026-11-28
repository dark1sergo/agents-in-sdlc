---
title: "练习 4 - 监控和管理代理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot 云智能体负责了三个独立任务，用于改进用户体验和添加功能。云智能体虽以异步和自主方式工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[代理页面][agents-page]。你可以在此 Mission Control 查看所有有开放拉取请求（PR）的代理任务、探索执行的操作，甚至引导进行中的会话。

在本课程中，你将：

- 浏览代理页面，监控云智能体任务；
- 引导正在进行的会话，请它添加更多功能。

## 场景

将任务分配给代理以实现高对比度模式后，团队意识到也可以顺便添加浅色模式。网站样式和切换功能已经需要更新，因此添加此功能很合理。现在，你将引导代理，确保它同时添加浅色模式和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务的状态。

1. 导航到 [Copilot 代理页面](https://github.com/copilot/agents)。
2. 查看主窗格和左侧窗格中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
   - 更新代码文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一项正在运行的任务，查看 Copilot 已执行的工作。这些操作可能包括：
   - 从存储库检出代码；
   - 为 Copilot 创建环境；
   - 设置 MCP 服务器；
   - 执行完成分配任务所需的各种步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 工作进度和采用的方法而有所不同。

4. 同时留意右侧出现的拉取请求（PR）窗格。你可以在此查看 PR 和已更改的文件，以便进一步监控工作。

## 引导云智能体

了解当前任务后，现在让 Copilot 在实现高对比度模式时也添加浅色模式切换开关。

1. 选择提及添加高对比度模式的会话。确切标题因 Copilot 采用的名称和当前工作状态而异。

    ![Mission Control 中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始工作。此时会开始出现类似以下的消息。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![代理页面中高亮显示的 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 留意 Copilot 如何确认收到提示并将它纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！发送消息时，它可能正在执行某个步骤；完成该步骤后，它会将新请求加入工作流程。

如之前一样，这需要几分钟。你可以利用这段时间回顾迄今为止学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot 代理页面，它是监控和引导 GitHub Copilot 云智能体任务的中心位置。借助此 Mission Control，你可以跟踪所有正在进行和已完成的任务、审查代理执行的工作，甚至重定向正在进行的任务以调整范围或补充指导。

你探索了以下内容：

- 使用 Mission Control 和代理页面监控云智能体任务；
- 重定向正在进行的会话，请它添加更多功能。

Copilot 正在完成无障碍访问功能，现在可以继续[迭代改进它创建的拉取请求][next-lesson]。

## 资源

- [Copilot 代理页面][agents-page]
- [关于自定义代理][custom-agents]

---

| [← 上一课：自定义代理][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
