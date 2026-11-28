---
title: "课程 9 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 包含许多斜杠命令，可用于与其交互。这些命令提供高级功能、内部信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令。接下来了解一些其他实用命令。

在本课程中，你将：

- 使用 `/context` 和 `/compact` 探索 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解如何通过 `/share` 导出或共享会话。
- 探索可用于并行工作、工作树以及委派任务给云智能体的可选命令。

## 场景

核心 CLI 工作流程已经完成。现在来了解其他一些功能，例如管理上下文、切换模型、共享会话，以及可选地将工作委派给 [Copilot 云智能体][about-cloud-agent]。

## 查看 Copilot CLI 上下文

处理大型或复杂任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，你也可以使用斜杠命令自行检查或压缩上下文。

1. 返回 Codespace；如果 Copilot CLI 尚未打开，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前 token 用量，以及上下文在系统指令、工具、消息和可用空间之间的分布。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果当前对话较短，变化可能并不明显。

> [!NOTE]
> 随着上下文窗口逐渐填满，Copilot CLI 会自动压缩上下文。想自行控制压缩时机时，可以使用 `/compact`。如果要切换到无关任务并开始全新对话，可以使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有所长，不同开发人员也有不同偏好。Copilot CLI 支持列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 查看可用模型和用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

协作并共享经验有助于团队成员共同提升 AI 工具的使用水平。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享的链接，或发布 GitHub gist。

1. 输入 `/help`，查看你所用版本中的 `/share` 选项。
2. 如果要共享此会话，请选择适合的目标，例如 `/share file`，将会话导出为本地 Markdown 文件。
3. 发送给他人或发布之前，请审查导出的内容。会话导出可能包含提示、响应和项目详情。

发布链接或 gist 是可选操作。不要发布团队并不打算共享的存储库或对话内容。

## 可选：扩展并行工作或委派任务

核心研讨会内容已完成。Copilot CLI 还提供了适用于较大任务的命令：

- `/fleet` 可以将独立子任务分配给多个子代理并行处理。
- `/worktree` 可以为单独任务创建隔离的 Git 工作树。
- `/delegate` 可以将任务发送给异步工作的 Copilot 云智能体，它可能会创建拉取请求。

这些命令是可选的，因为它们可能创建额外工作树或远程工作。尝试之前，先开始一个范围明确的新任务，并通过常规工作流程审查结果。想深入了解异步代理工作，可以继续学习[云智能体研讨会][cloud-workshop]。

## 总结和后续步骤

使用 Copilot CLI 中的斜杠命令，可以配置工具、共享会话并查看内部运行情况。在本课程中，你：

- 使用 `/context` 和 `/compact` 探索 Copilot 如何管理对话上下文。
- 使用 `/model` 查看可用模型。
- 了解如何通过 `/share` 导出或共享会话。
- 探索可用于并行工作、工作树以及委派任务给云智能体的可选命令。

Copilot CLI 还有更多斜杠命令和功能值得探索！接下来，[回顾所学内容][next-lesson]并了解后续学习建议。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
