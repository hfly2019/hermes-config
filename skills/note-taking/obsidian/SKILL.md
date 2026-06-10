---
name: obsidian
description: Read, search, create, and edit notes in the Obsidian vault.
platforms: [linux, macos, windows]
---

# Obsidian Vault

Use this skill for filesystem-first Obsidian vault work: reading notes, listing notes, searching note files, creating notes, appending content, and adding wikilinks.

## Vault path

Use a known or resolved vault path before calling file tools.

The documented vault-path convention is the `OBSIDIAN_VAULT_PATH` environment variable, for example from `~/.hermes/.env`. If it is unset, use `~/Documents/Obsidian Vault`.

File tools do not expand shell variables. Do not pass paths containing `$OBSIDIAN_VAULT_PATH` to `read_file`, `write_file`, `patch`, or `search_files`; resolve the vault path first and pass a concrete absolute path. Vault paths may contain spaces, which is another reason to prefer file tools over shell commands.

If the vault path is unknown, `terminal` is acceptable for resolving `OBSIDIAN_VAULT_PATH` or checking whether the fallback path exists. Once the path is known, switch back to file tools.

## Read a note

Use `read_file` with the resolved absolute path to the note. Prefer this over `cat` because it provides line numbers and pagination.

## List notes

Use `search_files` with `target: "files"` and the resolved vault path. Prefer this over `find` or `ls`.

- To list all markdown notes, use `pattern: "*.md"` under the vault path.
- To list a subfolder, search under that subfolder's absolute path.

## Search

Use `search_files` for both filename and content searches. Prefer this over `grep`, `find`, or `ls`.

- For filenames, use `search_files` with `target: "files"` and a filename `pattern`.
- For note contents, use `search_files` with `target: "content"`, the content regex as `pattern`, and `file_glob: "*.md"` when you want to restrict matches to markdown notes.

## Create a note

Use `write_file` with the resolved absolute path and the full markdown content. Prefer this over shell heredocs or `echo` because it avoids shell quoting issues and returns structured results.

## Append to a note

Prefer a native file-tool workflow when it is not awkward:

- Read the target note with `read_file`.
- Use `patch` for an anchored append when there is stable context, such as adding a section after an existing heading or appending before a known trailing block.
- Use `write_file` when rewriting the whole note is clearer than constructing a fragile patch.

For an anchored append with `patch`, replace the anchor with the anchor plus the new content.

For a simple append with no stable context, `terminal` is acceptable if it is the clearest safe option.

## Targeted edits

Use `patch` for focused note changes when the current content gives you stable context. Prefer this over shell text rewriting.

## Vault Organization — Classify Scattered Files

When asked to organize a vault's root-level scattered files, follow this workflow:

### Step 1 — Read classification rules first
Check if `KNOWLEDGE_BASE_GUIDE.md` exists at vault root. If present, read it to understand the PARA structure, folder purposes, and exclusion rules (`.obsidian`, `assets`, plugin-generated files).

### Step 2 — Enumerate root-level scattered files
```bash
ls -la /path/to/vault/ | grep -v "^total\|^d" | grep -v "^\."
```
Or use `search_files(target="files", path="/path/to/vault", pattern="*.md")` then filter out directories.

**Always exclude**: `.DS_Store`, `.obsidian/`, `assets/`, `copilot/`, `ibooks-highlights/`, `Clippings/`, existing PARA folders.

### Step 3 — Check existing subfolders
List all subdirectories to understand where files belong:
```bash
ls -d /path/to/vault/*/  # top-level dirs only
ls /path/to/vault/SUBFOLDER/  # contents of each dir
```

### Step 4 — Check .Trash for missing files
Files that appear "missing" from the root may be in `~/.Trash/`. Verify and restore before moving:
```bash
find ~/.Trash -name "<filename>" 2>/dev/null
mv ~/.Trash/<filename> /target/directory/
```

### Step 5 — Present classification plan, then execute
Follow user communication style: **one judgment + 2-4 numbered options with pros/cons** → user picks → execute. Never ask follow-up questions.

Use `mv` in terminal for batch file moves. Verify with `ls` after each batch.

---

## Wikilinks

Obsidian links notes with `[[Note Name]]` syntax. When creating notes, use these to link related content.

## Apple Books Integration

When integrating with Apple Books (BKLibrary sqlite → Obsidian notes), be aware of **macOS sandbox I/O constraints** in cron/non-interactive contexts. See `references/apple-books-integration.md` for the workaround pattern (subprocess-isolated sqlite3.connect with timeout, hardcoded DB path, manual book list fallback).
