---
name: hermes-plugin-management
description: Install, enable, configure, and troubleshoot third-party Hermes plugins and skills. Covers plugin discovery, directory layout, hermes config set pitfalls, and gateway restart patterns.
triggers:
  - "安装 plugin"
  - "enable plugin"
  - "hermes config set 格式问题"
  - "hermes plugins"
  - "装 hermes 插件"
---

# Herme​s Plugin Management

Manage third-party plugins and skills for Hermes Agent.

## Plugin vs Skill Distinction

| | Plugin | Skill |
|---|---|---|
| Purpose | Tools / hooks / context engine | Reusable task workflow (SKILL.md) |
| Location | `~/.hermes/plugins/<name>/` or `~/.hermes/plugins/<name>.py` | `~/.hermes/skills/<category>/<name>/SKILL.md` |
| Enable | `hermes plugins enable <name>` + gateway restart | Auto-loaded if in `skills/meta/` |
| Config | `~/.hermes/config.yaml` → `plugins.enabled` | No config needed |

## Install a Plugin (3-step pattern)

**Step 1 — Clone/copy to correct location:**
```
~/.hermes/plugins/<plugin-name>/   ← must contain plugin.yaml at root
```
Not into a subdirectory of plugins — the directory name IS the plugin name.

**Step 2 — Enable:**
```bash
hermes plugins enable <plugin-name>
```
Then check status:
```bash
hermes plugins list
# Status must show "enabled" (not "not enabled")
```

**Step 3 — Restart gateway:**
```bash
hermes gateway restart      # ← correct command
# NOT: hermes restart       # ← wrong, does nothing
```

## ⚠️ hermes config set YAML Bug（完整参考）

> ⚠️ **永远不要用 `hermes config set` 写入 YAML 列表、嵌套映射或复杂结构。**
> 仅适合：布尔值、单层字符串、单层数字。

`hermes config set` 写入 YAML 列表时有多种损毁形态，已整理至
`references/hermes-config-yaml-bugs.md`，包含：模式 1（列表变字符串）、模式 2（heredoc 破坏整个节）、Python 修复脚本、验证检查点。

**模式 1 — 列表值被写成字符串：**
```yaml
# 触发：hermes config set plugins.enabled '["rtk-rewrite", "hermes-lcm"]'
plugins:
  enabled: '["rtk-rewrite", "hermes-lcm"]'   # ← 字符串，YAML 解析失败
```

**模式 2 — Heredoc 输入把整个节变成 `'-'`（本 session 新发现）：**
```bash
# 触发：hermes config set custom_providers - << 'EOF'（今天遇到）
# 结果：custom_providers: '-'（单字符字符串，覆盖了整个节）
```

**统一修复（Python）：**
```python
import yaml
path = '/Users/m4bot/.hermes/config.yaml'
with open(path) as f:
    cfg = yaml.safe_load(f)
# 修改 cfg[...]= ... 后：
with open(path, 'w') as f:
    yaml.dump(cfg, f, default_flow_style=False, allow_unicode=True, sort_keys=False)
```

2. **`install.sh` runs from wrong directory.** Many plugins ship `install.sh` that uses relative paths (e.g. `cp skills/skill-factory/SKILL.md ...`). Always `cd` to the repo root first:
   ```bash
   cd /tmp/hermes-skill-factory && bash install.sh   # ✅ correct
   # bash /tmp/hermes-skill-factory/install.sh       # ❌ wrong — paths resolve from cwd, not from script location
   ```
   Symptom: `cp: skills/skill-factory/SKILL.md: No such file or directory`.

## Install a Skill

Skills in `skills/meta/<name>/` are auto-enabled. For others:

```bash
hermes skills install <name>
```

Skill Factory (meta-skill that auto-generates SKILL.md from repeated workflows):
- Location: `~/.hermes/skills/meta/skill-factory/SKILL.md`
- Runs passively, watches for repeated workflows
- Trigger: `/skill-factory propose` or natural language "save this as a skill"

### Recommended Plugin Sets (references/)

- `references/evey-plugins-recommended.md` — selective enable list from the 23-plugin Evey bundle, with skip rationale
- `references/hermes-config-yaml-bugs.md` — 所有 `hermes config set` YAML 损毁模式汇总（Heredoc 变体 + Python 修复脚本 + 验证检查点）
- `references/python-env-uv-vs-homebrew.md` — UV-managed Python vs Homebrew pip 的环境冲突诊断和修复

## Useful Commands

```bash
hermes plugins list                    # show all plugins + status
hermes plugins enable <name>           # enable a plugin
hermes plugins disable <name>          # disable
hermes gateway restart                 # reload plugins/config
hermes skills list                     # show installed skills
hermes tools list                      # show available tools (plugins add tools here)
hermes status                          # overall system status
```

## Verification Checklist

After installing any plugin:
1. `hermes plugins list` → status = "enabled"
2. `grep -A5 "^plugins:" ~/.hermes/config.yaml` → proper YAML list (not string)
3. `hermes gateway restart`
4. New session → tool available (e.g. `lcm_status`, `lcm_grep` for hermes-lcm)

## Install via uv (PyPI packages into hermes venv)

The hermes venv (`~/.hermes/hermes-agent/venv/`) has **no pip**. Never `pip install` into it directly.

```bash
# Always use uv to target hermes venv Python
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python <package>

# Verify the package is accessible
~/.hermes/hermes-agent/venv/bin/<package-cli> --version
```

**Packages installed this session (examples):**
- `uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermesd`
- `uv pip install --python ~/.hermes/hermes-agent/venv/bin/python rtk-hermes`
- `uv pip install --python ~/.hermes/hermes-agent/venv/bin/python 'markitdown[all]'`

## ⚠️ Pitfall: Hooks-Based Plugins Don't Show in `hermes plugins list`

Some plugins (e.g. `rtk-rewrite`) register via Python `sys.meta_path` hooks, NOT the standard `plugin.yaml` mechanism. They:
- Do **NOT** appear in `hermes plugins list`
- Still function correctly — they're active in the Python runtime
- Are installed via `uv pip install --python ~/.hermes/hermes-agent/venv/bin/python <package>`

**Verification:** If a plugin is pip-installed into the hermes venv and works in practice, don't worry that it's absent from `hermes plugins list`.

## Evey-Plugins Bundle (23-in-1)

Many Evey plugins ship as a single git repo with multiple plugin directories inside. Installation pattern:

```bash
# 1. Clone to temp
cd /tmp && git clone <repo-url> hermes-plugins

# 2. List all available plugins
ls -d /tmp/hermes-plugins/evey-*

# 3. Install selectively (copy dirs + any top-level .py files)
PLUGINS_DIR="$HOME/.hermes/plugins"
cp -r /tmp/hermes-plugins/evey-cost-guard "$PLUGINS_DIR/"
cp -r /tmp/hermes-plugins/evey-memory-consolidate "$PLUGINS_DIR/"
cp -r /tmp/hermes-plugins/evey-learner "$PLUGINS_DIR/"
cp -r /tmp/hermes-plugins/evey-cache "$PLUGINS_DIR/"
cp /tmp/hermes-plugins/evey_utils.py "$PLUGINS_DIR/"

# 4. Enable in config.yaml (Python yaml.dump to avoid hermes config set bug)
~/.hermes/hermes-agent/venv/bin/python3 -c "
import yaml
path = '$HOME/.hermes/config.yaml'
with open(path) as f:
    cfg = yaml.safe_load(f)
cfg['plugins']['enabled'] = [
    'rtk-rewrite', 'hermes-lcm',
    'evey-cost-guard', 'evey-memory-consolidate',
    'evey-learner', 'evey-cache'
]
with open(path, 'w') as f:
    yaml.dump(cfg, f, default_flow_style=False, allow_unicode=True, sort_keys=False)
print('enabled:', cfg['plugins']['enabled'])
"

# 5. Restart
hermes gateway restart
```

See `references/evey-plugins-recommended.md` for the curated enable/disable list with skip rationale.

## One-Shot Recipes (concrete install sequences)

**hermes-lcm** (long-context memory, DAG-based session store):
```bash
git clone https://github.com/stephenschoettler/hermes-lcm.git /tmp/hermes-lcm
cp -r /tmp/hermes-lcm ~/.hermes/plugins/hermes-lcm
hermes plugins enable hermes-lcm
# Fix config.yaml YAML format (see § above)
hermes gateway restart
```

**markitdown** (PDF/Office/images → clean Markdown, for knowledge-base building):
```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python 'markitdown[all]'
~/.hermes/hermes-agent/venv/bin/markitdown --version
# Usage: markitdown file.pdf -o out.md
# Supported: pdf, docx, pptx, xlsx, images (OCR), audio (transcript), YouTube
```

**hermesd** (TUI monitoring dashboard):
```bash
uv pip install --python ~/.hermes/hermes-agent/venv/bin/python hermesd
hermesd --version
hermesd              # live dashboard
hermesd --snapshot   # one-shot text snapshot
```