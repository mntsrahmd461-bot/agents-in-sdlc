---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义配置和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你使用 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到已创建的筛选功能议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求 (PR)。
- 从筛选议题出发，在 Plan 模式中确定方案、使用 Autopilot 模式构建，并在 Interactive 模式中审查。
- 使用自定义说明引导智能体，随后自定义现有的 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，在真实浏览器中探索筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 处理筛选 PR。
- 探索用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 已交付的内容

本研讨会包含两个 PR 里程碑，每个 PR 都基于更新后的 `main` 创建独立分支：

1. **星级评分**：在游戏卡片上显示现有的 `starRating`，并明确显示未评分状态。
2. **筛选功能和质量工作流**：实现筛选、更新说明并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并添加相关测试。

从规划筛选功能到创建 PR，你始终使用同一对话和分支。为简化研讨会流程，这部分工作合并为一个 PR。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自使用浏览器检查，以及通过 MCP 使用 Copilot 的浏览器探索功能。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 创建前汇总这些结果，并审查需求和测试覆盖率。

新增测试应解决真实缺口；QA 运行无需添加测试也可能是正确结果。在授权合并前，请审查代码和证据，并在更改后更新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了说明、自定义技能、创建 QA 配置并设置 MCP 服务器。可以在多个对话中复用这些配置，并根据团队需求调整。说明设定标准，技能描述可重复的任务，自定义智能体定义专门角色，MCP 服务器连接外部工具。请检查实际更改和工具结果，而不只看智能体摘要。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前分析方案，使用 **Interactive** 参与范围明确的更改，使用 **Autopilot** 执行边界清晰的任务。日常编辑可选择响应更快的模型，复杂工作则选择能力更强的模型。

上下文和基础设施同样重要。清晰说明要构建**什么**、**为什么**以及**如何**构建，会显著影响输出。

## 深入探索

你已掌握核心工作流。以下 CLI 功能也值得了解：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种思路。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离一项单独任务。
- `/delegate`：将任务委派给 Copilot 云智能体。

## 后续步骤

提升工具使用能力的最佳方式就是持续练习！可以用它编写生产代码、个人项目，或者多年来一直想构建却没时间动手的小应用。与团队分享经验，也向团队成员学习。别忘了继续探索文档。

如果想在终端中扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。若想比较其他环境，还可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
