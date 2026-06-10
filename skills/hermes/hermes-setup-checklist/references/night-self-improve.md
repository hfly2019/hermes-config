# Nova 夜间自优化脚本 (2026-06-05)

来源：用户嘱托"夜晚自行反思、优化能力"

## 脚本路径
```
~/.hermes/workspace/scripts/nova_night_self_improve.py
```

## 定时任务
```
job_id: 2e59976947f5
schedule: 0 2 * * * (每天凌晨2点)
deliver: local (只写日志，不推送)
```

## 检查项目 (nova_night_self_improve.py 审计维度)

| 项目 | 优先级 | 检查内容 |
|------|--------|----------|
| Context Monitor | P0 | 是否有 memory flush 机制 |
| task_state.json | P1 | 任务状态持久化文件是否存在且最新 |
| Skill 审计 | P2 | 统计 skills 数量，标记重复/待退役 |
| health_checker | P1 | 是否有自动修复逻辑(report-only → 升级建议) |
| MCP Server 盘点 | P2 | config.yaml 中 mcp_servers 配置 |
| GitHub Backup | P2 | workspace .git + remote 是否正常 |
| 插件状态 | P2 | 关键 evey-* 插件是否在线 |

## 日志输出
```
~/.hermes/workspace/archive/nova-nightly.log
```

## 关键路径 (用于脚本内 Path.resolve)
- MEMORY.md: `~/.hermes/memories/MEMORY.md`
- Skills: `~/.hermes/skills/`
- Config: `~/.hermes/config.yaml`
- Workspace: `~/.hermes/workspace/`
- Plugins: `~/.hermes/plugins/`

## 已知发现 (2026-06-05 首次运行)
- context_monitor.py 不在 workspace/scripts/，可能是 cron 内置
- task_state.json ✅ 已存在
- 112 个 skills（需要定期审计）
- health_checker 只有报告无自动修复
- GitHub backup ✅ 正常（remote: https://github.com/hfly2019/hermes-backup.git）
- 35 个插件，34 个是 evey-*，关键4个全部在线
- 56 个 MCP servers（含重复配置）