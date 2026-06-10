# Apple Books → Obsidian Integration

## Symptom

`daily_reading_helper.py` (reads Apple Books DB, creates Obsidian notes) hangs indefinitely when run in a macOS cron/scheduled job context, even though:
- The `BKLibrary-*.sqlite` file exists and is readable (first 16 bytes = `b'SQLite format 3'`)
- `os.lstat()` and `os.path.exists()` work fine
- `open(file, 'rb').read(16)` works

## Root Cause

Apple Books stores its library DB under a macOS app container:
```
~/Library/Containers/com.apple.iBooksX/Data/Documents/BKLibrary/
```
In cron/scheduled-job contexts, `glob.glob()`, `os.listdir()`, `open(file).read()` (full read), and `sqlite3.connect()` all hang against this path — even though basic stat/read(16) operations succeed. This is a macOS sandbox I/O behavior for app-bundle directories in non-interactive contexts.

## Workaround

1. **Hardcode the DB filename** — don't use `glob.glob()` on the BKLibrary path. The filename pattern is typically `BKLibrary-1-091020131601.sqlite` (date-stamped at first open).
2. **Subprocess-isolated sqlite3.connect with timeout** — run the connect + query in a subprocess with a 5s alarm timeout. On failure, fall back to a manual book list file (`manual_books.txt`).
3. **Manual book list fallback** — create `~/.hermes/workspace/manual_books.txt` as fallback:
   ```
   # 格式: 书名|作者|阅读进度(%)|类型|出版年
   深度工作|Cal Newport|15|商业|2016
   ```

## Script: `daily_reading_helper.py`

Path: `~/.hermes/workspace/scripts/daily_reading_helper.py`

- Reads from iBooks BKLibrary sqlite or falls back to `manual_books.txt`
- Creates notes in `~/Documents/obsidian_note/30_Resources/36_Reading/{书名}/`
- Outputs: `索引.md`, `摘要笔记.md`, `阅读感悟.md`, `重点段落.md`, `深度读后感.md`, `AI多视角评论提示词.md`

## Key Code Pattern

```python
# Bad — hangs in cron context:
conn = sqlite3.connect(BOOKS_DB)
cursor.execute("SELECT ...")
rows = cursor.fetchall()
conn.close()

# Good — subprocess isolated, 5s timeout:
script = f'''
import sqlite3
conn = sqlite3.connect("{BOOKS_DB}")
cursor.execute("SELECT ...")
rows = cursor.fetchall()
print(rows)
'''
result = subprocess.run(['python3', '-c', script], capture_output=True, text=True, timeout=5)
# on timeout/exception: fallback to manual_books.txt
```

## Related

- Vault path for this user: `~/Documents/obsidian_note/`
- Template: `~/.hermes/workspace/reading_template.md`