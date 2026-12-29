---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你让 Copilot cloud agent 处理了三项任务，目标是改善用户体验并添加功能。Cloud agent 虽然以异步、自主的方式工作，但监控任务仍然很重要。

GitHub 提供了多种工具来管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 Mission Control 中，可以查看所有包含未关闭 PR 的智能体任务，了解已执行的操作，甚至引导进行中的会话。

本课将学习如何：

- 使用智能体页面监控 cloud agent 任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也可以添加浅色模式。由于网站样式和切换功能正在更新，增加这一功能也很合理。现在引导智能体，要求它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态：

1. 转到 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到分配给 Copilot 的任务，包括：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 列出的具体步骤会根据 Copilot 当前的工作状态和执行方式而变化。

4. 同时查看右侧显示的拉取请求（PR）面板。这里可以查看 PR 和已更改的文件，以便进一步监控。

## 引导 cloud agent

现在已经了解当前任务，可以要求 Copilot 在实现高对比度模式的同时添加浅色模式。

1. 选择实现高对比度模式的会话。具体标题会因 Copilot 采用的名称和当前工作状态而异。

    ![Mission Control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。此时会出现类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot agents 页面中突出显示“Steer active session while Copilot is working”对话框的任务截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

与之前一样，Copilot 会继续处理更新后的任务。在收到新消息时，它会先完成当前步骤，再将新请求纳入工作流程。

这同样需要几分钟，可以借此回顾迄今为止学到的内容。

## 总结和后续步骤

本课介绍了 Copilot agents 页面，这是监控并引导 GitHub Copilot cloud agent 任务的中心位置。可以在这里跟踪所有进行中和已完成的任务、审查已执行的工作，并引导进行中的任务以调整范围或补充说明。

你探索了以下概念：

- 使用 Mission Control 和智能体页面监控 cloud agent 任务。
- 引导正在进行的会话，请求添加其他功能。

Copilot 正在完成无障碍功能。接下来[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
