# OpenClaw → Hermes 脚本迁移模式

*last updated: 2026-06-02*

---

## 迁移决策树

```
脚本有 openclaw 专有命令或配置？
│
├─ 是
│  ├─ 读取 ~/.openclaw/openclaw.json 或类似配置文件？
│  │  └─ 是 → ❌ 无法迁移，暂停 cron + 保留脚本，等待手动处理
│  └─ 调用 openclaw CLI（gateway/cron/models 等子命令）？
│     └─ 是 → 检查 Hermes 等价命令，见下表
│
└─ 否 → ✅ 路径替换 + 语法检查
```

---

## OpenClaw → Hermes 命令对照表

| OpenClaw | Hermes | 备注 |
|----------|--------|------|
| `openclaw gateway status` | `hermes gateway status` | ✅ 等价 |
| `openclaw gateway restart` | `hermes gateway restart` | ✅ 等价 |
| `openclaw cron list` | `hermes cron list` | ✅ 等价 |
| `openclaw cron update` | — | ❌ 无等价命令 |
| `openclaw models scan` | — | ❌ 无等价命令 |

> ⚠️ 如果脚本调用 `openclaw cron update` 或 `openclaw models scan`，说明它是 OpenClaw 管理类脚本，不能简单迁移到 Hermes。

---

## 路径迁移规则

| OpenClaw 路径 | Hermes 路径 | 备注 |
|-------------|------------|------|
| `~/.openclaw/` | `~/.hermes/` | 根配置目录 |
| `~/.openclaw/workspace/` | `~/.hermes/workspace/` | 工作区 |
| `~/.openclaw/workspace/scripts/` | `~/.hermes/workspace/scripts/` | 脚本目录 |
| `~/.openclaw/workspace/logs/` | `~/.hermes/logs/` | 日志目录 |
| `~/.openclaw/workspace/book_cache/` | `~/.hermes/workspace/book_cache/` | 缓存目录 |
| `/tmp/openclaw/` | `/tmp/hermes/` | 临时日志目录 |

### 批量路径替换

```bash
# 在已复制的 hermes workspace 脚本中全局替换路径
sed -i '' 's|openclaw/workspace|hermes/workspace|g' ~/.hermes/workspace/scripts/*.py
sed -i '' 's|openclaw/workspace|hermes/workspace|g' ~/.hermes/workspace/scripts/*.sh
```

---

## 典型迁移步骤

1. **复制脚本到 hermes workspace**
   ```bash
   mkdir -p ~/.hermes/workspace/scripts
   cp ~/.openclaw/workspace/scripts/<script>.py ~/.hermes/workspace/scripts/
   ```

2. **检查 openclaw 专有依赖**（command + path）
   - `grep -n "openclaw" script.py` — 查找 openclaw CLI 调用
   - `grep -n "\.openclaw/" script.py` — 查找硬编码路径

3. **根据检查结果选择路径**
   - 有 openclaw CLI 调用 → 检查是否有 Hermes 等价命令
   - 有 `~/.openclaw/openclaw.json` 读写 → ❌ 无法迁移
   - 仅路径问题 → 替换后验证

4. **更新 cron job prompt 路径**
   ```bash
   hermes cron update <job_id> --prompt "exec /Users/m4bot/.hermes/workspace/scripts/<script>.py"
   ```

---

## 不可迁移脚本的处理

**特征：**
- 直接读写 `~/.openclaw/openclaw.json`
- 调用 `openclaw models scan` 或类似管理 CLI
- 依赖 OpenClaw 的 model/fallback 配置结构

**处理方式：**
1. **暂停** cron job（不删除脚本）
   ```bash
   hermes cron pause <job_id>
   ```
2. **保留** 原始脚本（不删除文件）
3. **记录** 到本文件的「待手动处理」章节

### 待手动处理脚本（2026-06-02）

| 脚本 | 原因 | 建议 |
|------|------|------|
| `openrouter_free_model_updater.py` | 读写 `~/.openclaw/openclaw.json`，调用 `openclaw models scan` CLI | 需重新设计实现，不建议迁移 |

---

## 删除操作的安全规则

> ⚠️ 涉及删除文件时，如果用户阻止删除操作，改为**暂停 cron 任务 + 保留脚本文件**。不要绕过用户的确认偏好。

---

## 验证清单（迁移后必检）

- [ ] 脚本已复制到 `~/.hermes/workspace/scripts/`
- [ ] 所有 `~/.openclaw/` 路径替换为 `~/.hermes/`
- [ ] 所有 `openclaw` CLI 调用已替换或确认无等价实现
- [ ] 脚本语法检查通过 `python3 -m py_compile <script>.py`
- [ ] cron job prompt 路径已更新为新路径
- [ ] 脚本有执行权限 `chmod +x <script>.sh`（shell 脚本）

---

*本文件作为 `devops/dual-system-maintenance` 技能的参考文档*