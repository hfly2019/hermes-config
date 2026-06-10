# hermes config set YAML 损毁模式参考

本文档记录所有已知的 `hermes config set` 导致 YAML 配置损坏的形态及修复方法。

## 已知损毁模式

### 模式 1：列表字段写入为字符串（最常见）

```bash
# 触发方式：hermes config set 一个 YAML 列表值
hermes config set plugins.enabled '["rtk-rewrite", "hermes-lcm"]'
```

**后果：**
```yaml
# config.yaml 中变成：
plugins:
  enabled: '["rtk-rewrite", "hermes-lcm"]'   # ← 字符串，不是列表！
```

**影响：** Gateway 启动失败或插件不加载。

---

### 模式 2：Heredoc 输入破坏整个配置节

```bash
# 触发方式：hermes config set <key> - << 'EOF'（今天遇到的情况）
hermes config set custom_providers - << 'EOF'
- name: omlx
  base_url: http://127.0.0.1:8080/v1
  api_key: ''
  api_mode: chat_completions
EOF
```

**后果：**
```yaml
# config.yaml 中变成：
custom_providers: '-'    # ← 整个节被替换为单字符字符串！
```

**影响：** `yaml.safe_load()` 将其解析为字符串而不是列表，后续 Python 处理报错 `TypeError: string indices must be integers`。

---

## 统一修复方法

使用 Python 直接操作 YAML（绕过 `hermes config set`）：

```python
import yaml

path = '/Users/m4bot/.hermes/config.yaml'
with open(path) as f:
    cfg = yaml.safe_load(f)

# 模式 1 修复（plugins.enabled 列表场景）：
cfg['plugins']['enabled'] = ['rtk-rewrite', 'hermes-lcm']

# 模式 2 修复（custom_providers 列表场景）：
cfg['custom_providers'] = [
    {'name': 'omlx', 'base_url': 'http://127.0.0.1:8080/v1', 'api_key': '', 'api_mode': 'chat_completions'},
    {'name': 'nvidia', 'base_url': 'https://integrate.api.nvidia.com/v1', 'api_mode': 'chat_completions', 'extra_body': {'enable_thinking': True}},
    {'name': 'web2api', 'base_url': 'http://127.0.0.1:8083/v1', 'api_key': '', 'api_mode': 'chat_completions'},
]

with open(path, 'w') as f:
    yaml.dump(cfg, f, default_flow_style=False, allow_unicode=True, sort_keys=False)
print('修复完成')
```

**安全检查点（修复后必须验证）：**
```bash
grep -n "custom_providers\|plugins:" ~/.hermes/config.yaml
# 确认值是列表格式（以 - 或 [ 开头），不是 ' 单引号包围的字符串
```

## 防御规则

> **永远不要用 `hermes config set` 写入 YAML 列表、嵌套映射、或复杂结构。**
> `hermes config set` 仅适合：布尔值（`true`/`false`）、单层字符串、单层数字。

修改以下配置字段时，必须用 Python 直接操作：
- `custom_providers`（列表）
- `plugins.enabled`（列表）
- `platforms.*` 下任何列表字段
- `delegation.*` 下的嵌套映射

## 验证脚本

验证 `custom_providers` 是否为合法列表：
```bash
python3 -c "
import yaml
cfg = yaml.safe_load(open('$HOME/..hermes/config.yaml'))
cp = cfg.get('custom_providers')
if not isinstance(cp, list):
    print('❌ custom_providers 损坏:', type(cp), cp)
elif not all(isinstance(p, dict) for p in cp):
    print('❌ custom_providers 元素损坏')
else:
    print('✅ custom_providers OK，', len(cp), '个provider')
    for p in cp:
        print('  -', p['name'], '@', p.get('base_url',''))
"
```