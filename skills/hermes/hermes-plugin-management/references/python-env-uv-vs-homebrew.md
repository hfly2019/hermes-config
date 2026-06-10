# Python 环境：UV vs Homebrew 版本冲突

## 问题场景

外部服务（如 gemini-web2api）使用 `python3.11` 运行，其 site-packages 在 UV 管理目录下：

```
/Users/m4bot/.local/share/uv/python/cpython-3.11.15-macos-aarch64-none/
```

但 `pip3.11` 是 Homebrew 安装的，指向不同的 Python 环境：

```
/opt/homebrew/bin/pip3.11   →  Homebrew Python 3.11 → /opt/homebrew/.../site-packages
```

两者共享同一个 `python3.11` 可执行文件，但通过不同的 site-packages 目录解析 imports。

## 症状

```
python3.11 -c "import httpx"
# ModuleNotFoundError: No module named 'httpx'

pip3.11 show httpx
# Name: httpx, Version: 0.28.1   ← pip3.11 认为 httpx 已安装
```

pip3.11 报告 httpx 已安装，但 python3.11 运行时找不到——因为它们在不同的 site-packages 目录。

## 修复方法

使用 `uv` 给正确的 Python 安装包：

```bash
uv pip install httpx --python python3.11 --system
```

如果遇到 `No virtual environment found`，加 `--system`：
```bash
uv pip install httpx --python python3.11 --system
```

## 诊断命令

```bash
# 查看 python3.11 的实际 site-packages 路径
python3.11 -c "import sys; print(sys.path)"

# 查看 pip3.11 实际指向哪个 Python
pip3.11 -c "import sys; print(sys.executable)"

# 对比：pip3.11 的 site-packages vs python3.11 的
pip3.11 -c "import site; print(site.getsitepackages())"
```

## 防御规则

- 永远不要用 `pip3.11` 安装依赖给 UV 管理的 Python 使用
- 永远用 `uv pip install --python python3.11 --system` 安装到 UV Python
- 对于其他版本的 Python（python3.12, python3.10 等），同样检查是 UV 管理还是 Homebrew 管理：
  ```bash
  which python3.12
  # 如果路径含 uv 或 .local/share/uv，用 uv pip install --python python3.12 --system
  ```