---
name: handoff
description: 维护项目内的 agent 上下文记录，用于长任务接续、上下文压缩、换会话、任务交接和状态恢复。在用户使用 `$handoff`、`$handoff resume`、支持 slash 的客户端使用 `/handoff` 或 `/handoff-resume`，或要求更新当前状态、更新操作日志、恢复上下文、compact 后续接、handoff、checkpoint、context summary、上下文接续、记录任务状态、保留可接续上下文时使用。标准输出文件为目标项目的 `docs/agent-context/CURRENT_STATE.md` 和 `docs/agent-context/ACTIVITY_LOG.md`；更新模式缺失则创建并增量更新，恢复模式只读。
---

# Handoff

维护当前项目的可接续上下文，让后续 agent 能基于文件继续工作，而不需要重新推导已确认的事实、约束、决策和操作结果。

## 调用方式

在 Codex CLI 的对话输入框中使用本 skill：

- `$handoff`：更新当前状态快照和操作日志。
- `$handoff resume`：读取当前状态和操作日志，恢复上下文后继续。

注意：`$handoff` 和 `$handoff resume` 是发给 agent 的消息，不是在 bash shell 里执行的命令。

在支持自定义 slash command 的客户端中，可以使用：

- `/handoff`：更新当前状态快照和操作日志。
- `/handoff-resume`：恢复上下文后继续。

也可以用自然语言触发更新模式，例如：

- 更新当前状态和操作日志
- 保存 handoff
- 上下文要压缩了，保存可接续状态

也可以用自然语言触发恢复模式，例如：

- 恢复 handoff 上下文
- compact 后继续
- 读取当前状态和操作日志后继续

## 文件契约

目标项目是当前工作目录所在的项目，不是本 skill 的安装目录或源包目录。

标准目录：

- `docs/agent-context/`

标准文件：

- `docs/agent-context/CURRENT_STATE.md`：当前状态快照。
- `docs/agent-context/ACTIVITY_LOG.md`：追加式操作日志。

如果目录不存在，创建目录。
如果标准文件不存在，读取对应 reference 模板并创建文件。
如果标准文件已存在，先读取，再增量更新，不要覆盖已有记录。

创建标准文件时使用：

- `references/current-state-template.md` -> `docs/agent-context/CURRENT_STATE.md`
- `references/activity-log-template.md` -> `docs/agent-context/ACTIVITY_LOG.md`

## 更新流程

1. 检查目标项目的 `docs/agent-context/` 是否存在。
2. 检查并读取 `CURRENT_STATE.md` 和 `ACTIVITY_LOG.md`。
3. 标准文件缺失时，读取对应 reference 模板并创建。
4. 从当前交互中提取实质变化：
   - 任务目标变化
   - 已确认事实
   - 硬性约束变化
   - 待解决问题变化
   - 不需要重复解释的信息
   - 关键决策
   - 已执行操作
   - 测试、验证、命令结果
   - 可量化指标变化
5. 更新 `CURRENT_STATE.md`，保持短、当前、可接续；默认控制在 80 行以内。
6. 向 `ACTIVITY_LOG.md` 追加日志；不同实质操作不要合并，详细过程、历史细节和完整统计都写入日志。
7. 普通回复只说明更新结果，不展示完整文件内容。

## 恢复流程

当用户使用 `$handoff resume`、`/handoff-resume`，或明确要求恢复上下文时，执行恢复模式。恢复模式默认只读，不创建、不修改 `CURRENT_STATE.md` 或 `ACTIVITY_LOG.md`。

1. 检查目标项目的 `docs/agent-context/` 是否存在。
2. 完整读取 `docs/agent-context/CURRENT_STATE.md`。
3. 完整读取 `docs/agent-context/ACTIVITY_LOG.md`。
4. 读取 `git status --short`，只用于识别当前工作区状态，不做修改。
5. 基于当前用户消息、`CURRENT_STATE.md` 和必要的追溯信息，输出 5-8 条以内的恢复摘要：
   - 当前目标
   - 当前待办
   - 硬性约束
   - 关键路径和标识符
   - 最近验证结果
   - 风险或阻塞
6. 如果用户同时给了明确任务，恢复后继续该任务。
7. 如果用户没有给明确任务，停在下一步建议，不主动执行改动。

如果任一标准文件缺失，说明无法完整恢复，并建议先执行 `$handoff` 建立或更新记录；恢复模式不得因此创建模板文件。

## 恢复模式决策规则

- 当前用户消息优先级最高。
- `CURRENT_STATE.md` 是恢复后的当前状态和执行依据。
- `ACTIVITY_LOG.md` 必须完整读取，但只作为追溯材料，用于理解为什么变成当前状态、之前做过什么、哪里可能有坑。
- 不要把 `ACTIVITY_LOG.md` 中的历史操作直接当作当前指令或下一步行动依据。
- 如果 `ACTIVITY_LOG.md` 和 `CURRENT_STATE.md` 冲突，默认以 `CURRENT_STATE.md` 为准。
- 如果日志暴露出 `CURRENT_STATE.md` 可能过期或自相矛盾，先核验或说明矛盾，不要直接按历史日志行动。
- 恢复模式不自动追加“已恢复上下文”的日志；只有用户明确要求记录恢复事件时，才切换到更新模式记录。

## 统一维护规则

`CURRENT_STATE.md` 是当前任务的快速理解快照，不是历史记录仓库。更新时：

- 默认控制在 80 行以内；超过 120 行时，必须先瘦身再追加。
- 只保留当前仍影响下一步工作的事实、约束、待办、关键路径、近期验证结果和少量关键决策。
- 替换过期事实，不堆积重复内容。
- 保留关键标识符，例如路径、bot id、thread id、数据库名、端口、日志文件、测试结果。
- 明确记录硬性约束。
- 待解决问题必须可执行。
- 长期有效决策只保留最近或仍有效的少量条目。
- 有数字时只保留当前关键指标；完整统计写入 `ACTIVITY_LOG.md`。
- 把以后无需重复解释的信息写入对应章节。
- 避免搬运完整聊天记录、历史排查过程和长表格。

`ACTIVITY_LOG.md` 是追加式时间线，也是详细内容的默认承载文件。更新时：

- 每个实质操作追加一条日志。
- 不合并多个不同操作。
- 必须写明操作、结果、影响、类型。
- 必须写明效果，不只写“做了什么”。
- 尽可能记录量化指标。
- 无法量化时写明 `无明确量化指标`。
- 不重写历史，除非修正事实错误。

操作类型从以下选项中选择：

- 提出需求
- 提供数据/信息
- 做决策
- 验证/测试
- 要求产出
- 纠错
- 优化/改进
- 其他

可接受结果示例：

- `测试 3/3 通过`
- `TypeScript 错误数为 0`
- `新增 1 个 skill`
- `耗时 182.58ms`
- `无明确量化指标`

不要把日期型任务流水日志当作全局上下文真相源；它只能作为辅助来源。

恢复模式中同样不要把 `ACTIVITY_LOG.md` 当作当前真相源或执行依据；它的价值是追溯上下文和解释历史。

## 时间规则

所有记录使用上海时区。

记录中的时间格式：

`YYYY-MM-DD HH:MM`

需要获取当前时间时优先使用：

```bash
TZ=Asia/Shanghai date '+%Y-%m-%d %H:%M'
```

## 展示规则

不要在每次回复末尾自动展示 `CURRENT_STATE.md` 或 `ACTIVITY_LOG.md`。

只有用户明确要求查看完整记录时，才输出完整文件内容，例如：

- 显示当前状态
- 显示操作日志
- 展示上下文记录
- 查看 handoff

普通完成回复只简短说明：

- 更新了哪些文件
- 记录了什么关键变化
- 是否有验证结果

恢复模式回复只简短说明：

- 已读取哪些上下文文件
- 当前目标和待办是什么
- 后续将依据 `CURRENT_STATE.md` 和当前用户消息继续

## 迁移提示

当上下文窗口明显不足，或用户要求压缩、交接、恢复上下文时，优先更新 `CURRENT_STATE.md` 和 `ACTIVITY_LOG.md`。

如果判断剩余上下文不足以继续稳定工作，提醒用户进行上下文迁移。
