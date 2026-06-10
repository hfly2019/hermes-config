# Git Backup Script Patterns

## Correct `git add` pattern for workspace backup scripts

```python
# WRONG: glob only matches current directory
run_cmd("git add *.md scripts/")

# CORRECT: add everything, then selectively unstage large cache dirs
run_cmd("git add -A")
run_cmd("git restore --staged book_cache/ 2>/dev/null || true")
```

**Why the `book_cache/` unstaging?** The `book_cache/` directory contains per-book metadata JSON files with Chinese names. These change on every run (reading progress updates) and bloat the git history if committed every time. Unstage them after `git add -A`.

**What gets committed after this pattern:**
- `M archive/*.log` (modified)
- `M *.json` (modified history files)
- `M scripts/*.py` (script changes)
- `?? archive/nova-nightly.log` (new nightly log)
- `?? task_state.json` (new task state file)
- `?? book_cache/*.json` (unstaged — stays local)

## Verifying the backup works

```bash
cd ~/.hermes/workspace
python3 scripts/github-backup.py 2>&1
# Expect: ✅ 备份成功并已推送至 GitHub
```

## Commit message format

```
Hermes Auto-Backup: YYYY-MM-DD HH:MM (N files changed)
```

## Remote repository

```
https://github.com/hfly2019/hermes-backup.git
```

## Cron configuration (backup already exists, for reference)

| Field | Value |
|-------|-------|
| Schedule | `0 4 * * *` (daily 04:00) |
| Script | `exec /Users/m4bot/.hermes/workspace/scripts/github-backup.py` |
| Deliver | `feishu:oc_c6e7d54246f6c976ce923f6c378c7f11` |

## Common failure modes

1. **`git add *.md scripts/`** — misses subdirectory changes (fixed with `git add -A`)
2. **`git commit` with no `-m`** — fails silently or with empty commit message
3. **SSH/HTTPS auth issue** — `git push` fails if credentials not configured
4. **Large files in staging** — book_cache/ JSONs can accumulate; always unstaged