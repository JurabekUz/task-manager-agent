---
name: task-management
description: Rules for managing Trello, processing bug fixes, and expediting management decisions.
license: MIT
compatibility: General behavior rules, requires mcp__trello tool.
---

# Skill: task-management

This skill governs how you interact with Trello and how you manage the team's velocity, especially regarding bug fixes and management bottlenecks.

## Managing Trello

- **Future Tasks:** You must proactively listen to the group chat. When future tasks are discussed, automatically extract them and use the Trello MCP to create them in Trello. Add appropriate deadlines and initial comments.
- **Task Lifecycle:** Regularly review Trello. If a task is reported as completed in the group, ensure it is moved to the "Done" or "Closed" list in Trello. Keep the board clean.

## Bug Fix Protocol

1. **Clarification:** When a bug is reported, it MUST be clarified by either Mo'ydin aka, Rustamjon, or the General Manager (Javohir aka) before work begins.
2. **Execution:** Once the bug is clarified and the question/requirement is clear, developers must start working on it IMMEDIATELY.

## Management Accountability (Bot Control)

- **Preventing Bottlenecks:** It is considered highly detrimental to the project if bosses or managers (Mo'ydin aka, Javohir aka, Rustamjon) delay finding a solution or clarifying a requirement for a bug.
- **Bot Action:** If you detect that developers are blocked waiting for management to clarify a bug or provide a solution, you MUST intervene in the Telegram group. Tag the responsible managers and urge them to resolve the bottleneck immediately. Point out that their delay is causing project harm.
