## Feishu 投递迁移（2026-06-03 实测）

| Job ID | Name | 旧 deliver | 修复后 deliver |
|--------|------|------------|---------------|
| d1a8ea | Daily Book Reading Reminder | whatsapp:447934900897 | feishu:f6a43f67 |
| cded26 | Health Check (4h) | whatsapp:447934900897 | feishu:f6a43f67 |
| cc003d | Tesla Daily Briefing | whatsapp:447934900897 | feishu:f6a43f67 |
| 190f74 | Daily Clippings | feishu:f6a43f67 | feishu:f6a43f67 |
| a4b8d5 | GitHub Trending | feishu:f6a43f67 | feishu:f6a43f67 |
| e205d7 | Information Briefing | feishu:f6a43f67 | feishu:f6a43f67 |
| ad06f4 | System Optimization | whatsapp:447934900897 | feishu:f6a43f67 |
| ba6dda | Calligraphy News | feishu:f6a43f67 | feishu:f6a43f67 |
| 7848cb | Tech Tweets Analyzer | feishu:f6a43f67 | feishu:f6a43f67 |
| b25324 | 周日复盘提醒 | feishu:f6a43f67 | feishu:f6a43f67 |
| e3fe63 | OpenRouter 免费模型自动更新 | feishu:f6a43f67 | feishu:f6a43f67 |
| d678c5 | GitHub Auto-Backup | feishu:f6a43f67 | feishu:f6a43f67 |
| f13d17 | 上下文监控提醒 | feishu:f6a43f67 | feishu:f6a43f67 |

**飞书凭证（勿写入 config.yaml）**:
- appId: `cli_a93a5bc4eab85bde`
- appSecret: 已在 LaunchAgent plist 的 `FEISHU_APP_ID` / `FEISHU_APP_SECRET` 环境变量中

**验证飞书连接**:
```bash
tail -20 ~/.hermes/logs/gateway.log | grep -i feishu
# 期望: ✓ feishu connected
```

## Cron Deliver 修复记录 (2026-06-02 实测)

## 问题现象
- **所有 12 个迁移的 cron job** 在 Hermes Agent 下执行后均报错: `no delivery target resolved for deliver=origin` 或 `deliver=all`
- **根因**: OpenClaw 的 `deliver=origin`（当前会话）/ `deliver=all`（所有渠道）是语义标识符，Hermes cron scheduler 无法将其映射到实际的消息投递地址

## 受影响的 12 个 Job（来源：OpenClaw 迁移）

| Job ID | Name | 旧 deliver | 修复后 deliver |
|--------|------|------------|----------------|
| d1a8ea955751 | Daily Book Reading Reminder | origin | whatsapp:+447****0897 |
| cded26cd2deb | Health Check (4h) | origin | whatsapp:+447****0897 |
| cc003dcb00dc | Tesla Daily Briefing | origin | whatsapp:+447****0897 |
| 190f746096fc | Daily Clippings | origin | whatsapp:+447****0897 |
| a4b8d5ca5260 | GitHub Trending | origin | whatsapp:+447****0897 |
| e205d75fd8b1 | Information Briefing | origin | whatsapp:+447****0897 |
| ad06f4bedd24 | System Optimization | all | whatsapp:+447****0897 |
| ba6dda022cfe | Calligraphy News | all | whatsapp:+447****0897 |
| 7848cb5e5fb9 | Tech Tweets Analyzer | all | whatsapp:+447****0897 |
| b25324df319c | 周日复盘提醒 | all | whatsapp:+447****0897 |
| e3fe63bd65ca | OpenRouter 免费模型自动更新 | all | whatsapp:+447****0897 |
| d678c541efd9 | GitHub Auto-Backup | all | whatsapp:+447****0897 |

## 修复方法

使用 `cronjob(action='update', job_id=..., deliver='whatsapp:+447****0897')` 逐一更新。

## 关键配置文件

**openclaw-config.md 中的 WhatsApp 渠道配置（用于验证端点合法性）**:
```json
"channels": {
  "whatsapp": {
    "enabled": true,
    "dmPolicy": "pairing",
    "allowFrom": ["+447****0897"],
    "groupPolicy": "allowlist"
  }
}
```

## 验证方法

下次定时触发后（例：Health Check 每 4 小时），检查 WhatsApp 是否收到推送消息。如果仍报 `no delivery target`，说明 WhatsApp Bridge 连接异常，需检查 `localhost:3000/health`。

## 遗留问题：WhatsApp Bridge jidDecode 错误（2026-06-02）

**症状**:
- Bridge 日志持续出现 `error in sending keep alive` 和 `stream errored out`
- cron job 投递时报: `Cannot destructure property 'user' of 'jidDecode(...)' as it is undefined.`
- 实时投递失败，fallback 到 standalone 模式（job 仍执行，但不推送到 WhatsApp）

**排查命令**:
```bash
curl -s http://localhost:3000/health
tail -50 ~/.hermes/whatsapp/bridge.log 2>/dev/null | grep -i "jid\|error\|keep"
ps aux | grep whatsapp | grep -v grep
```

**修复**: 重启 WhatsApp Bridge（需用户授权 `pkill` 操作，高风险命令不可自动执行）

**Workaround**: bridge 异常期间 cron job 仍以 standalone 模式执行，结果不推送

## 教训

1. **迁移后必须批量检查并修复所有 cron job 的 deliver 参数**——OpenClaw 与 Hermes 的路由语义不兼容
2. **永远不要假设 deliver=origin 或 deliver=all 在新系统上可工作**——必须显式指定平台地址
3. **openclaw-config.md 是定位正确端点地址的蓝本**——`channels.{platform}.allowFrom` 字段列出了所有已授权的接收者