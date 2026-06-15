# Handoff Skill

维护项目内的 agent 上下文记录，用于长任务接续、上下文压缩、换会话、任务交接和状态恢复。

## 安装

### 方式 A：直接复制

```bash
cp -r handoff-skill /path/to/project/.agents/skills/handoff/
```

### 方式 B：Git Submodule

```bash
cd /path/to/project
git submodule add https://github.com/GreatZack/handoff.git .agents/skills/handoff/
```

### 方式 C：Symlink

```bash
ln -s /path/to/handoff-skill /path/to/project/.agents/skills/handoff/
```

## 使用

在 opencode 对话中输入：

- `$handoff` — 更新当前状态快照和操作日志
- `$handoff resume` — 恢复上下文后继续

支持 slash command 的客户端：

- `/handoff` — 更新当前状态快照和操作日志
- `/handoff-resume` — 恢复上下文后继续

## 依赖

- [opencode](https://opencode.ai) 环境

## 许可证

MIT
