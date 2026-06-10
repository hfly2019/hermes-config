---
name: github
description: "Complete GitHub operations: authentication, repository management, PR workflow, code review, and issues. Covers gh CLI, git, and curl."
version: 1.1.0
author: Hermes Agent (absorbed from github-auth, github-issues, github-code-review, github-pr-workflow, github-repo-management)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [GitHub, Authentication, Repositories, Pull-Requests, Code-Review, Issues, Git, CI/CD, gh-cli]
    related_skills: [codebase-inspection]
---

# GitHub Operations

Complete reference for working with GitHub repositories, pull requests, issues, code review, and CI. Every section shows `gh` first, then the `git` + `curl` fallback for machines without `gh` installed.

## Umbrella Structure

This skill absorbs the following narrower skills as labeled subsections:
- **§1 Authentication** — from `github-auth` (setup, HTTPS tokens, SSH keys, gh login)
- **§2 Repository Management** — from `github-repo-management` (clone, create, fork, releases, secrets, Actions)
- **§3 Pull Request Workflow** — from `github-pr-workflow` (branch, commit, open, CI, merge)
- **§4 Code Review** — from `github-code-review` (local diff review, PR review, inline comments, formal review)
- **§5 Issues Management** — from `github-issues` (create, triage, label, assign, comment, close)

**Support files** (migrated from absorbed skills):
- `scripts/gh-env.sh` — auth detection helper script
- `references/ci-troubleshooting.md` — CI failure diagnosis patterns
- `references/conventional-commits.md` — commit message conventions
- `references/github-api-cheatsheet.md` — REST API quick reference
- `references/review-output-template.md` — structured review output format
- `templates/bug-report.md` — bug report issue template
- `templates/feature-request.md` — feature request issue template
- `templates/pr-body-bugfix.md` — PR body template for bug fixes
- `templates/pr-body-feature.md` — PR body template for features

---

## §1 Authentication

### Detection Flow

When a user asks you to work with GitHub, run this check first:

```bash
git --version
gh --version 2>/dev/null || echo "gh not installed"
gh auth status 2>/dev/null || echo "gh not authenticated"
git config --global credential.helper 2>/dev/null || echo "no git credential helper"
```

**Decision tree:**
1. If `gh auth status` shows authenticated → use `gh` for everything
2. If `gh` is installed but not authenticated → use "gh auth" method below
3. If `gh` is not installed → use "git-only" method below (no sudo needed)

Alternatively, source the helper script:
```bash
source ~/.hermes/skills/github/scripts/gh-env.sh
```

### Method 1: Git-Only Authentication (No gh, No sudo)

Works on any machine with `git` installed. No root access needed.

#### Option A: HTTPS with Personal Access Token (Recommended)

**Step 1:** Tell the user to go to **https://github.com/settings/tokens** and create a classic PAT with scopes: `repo` (full repo access), `workflow` (manage Actions), `read:org` (org repos).

**Step 2:** Configure git to store the token:
```bash
git config --global credential.helper store
# Then trigger auth with a test operation
# Username: <github-username>
# Password: <personal-access-token>
```

**Alternative — cache helper (8-hour timeout):**
```bash
git config --global credential.helper 'cache --timeout=28800'
```

**Step 3:** Configure git identity:
```bash
git config --global user.name "Their Name"
git config --global user.email "their-email@example.com"
```

#### Option B: SSH Key Authentication

```bash
# Check for existing keys
ls -la ~/.ssh/id_*.pub 2>/dev/null || echo "No SSH keys found"

# Generate if needed
ssh-keygen -t ed25519 -C "their-email@example.com" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub  # Tell user to add at https://github.com/settings/keys

# Test
ssh -T git@github.com

# Configure git to use SSH for GitHub
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

### Method 2: gh CLI Authentication

```bash
# Interactive browser login
gh auth login

# Token-based login (headless)
echo "<THEIR_TOKEN>" | gh auth login --with-token
gh auth setup-git

# Verify
gh auth status
```

### ⚠️ Pitfall: gh Manages Git Credentials Automatically

When `gh auth status` shows "Logged in", `gh` transparently handles git HTTPS credentials — no `GITHUB_TOKEN` env var needed. Git push/fetch via HTTPS works automatically.

### ⚠️ Pitfall: New Git Repo Needs user.name/email Before Commit

Always set identity **before** the first commit:
```bash
git init
git config user.email "nova@hermes.local"
git config user.name "Nova Backup"
git add -A && git commit -m "..."
```

### Using the GitHub API Without gh

When `gh` is not available, use `curl` with a PAT:

```bash
export GITHUB_TOKEN="<token>"

# Extract token from git credentials if already configured
grep "github.com" ~/.git-credentials 2>/dev/null | head -1 | sed 's|https://[^:]*:\([^@]*\)@.*|\1|'

# Helper: detect auth method
if command -v gh &>/dev/null && gh auth status &>/dev/null; then
  echo "AUTH_METHOD=gh"
elif [ -n "$GITHUB_TOKEN" ]; then
  echo "AUTH_METHOD=curl"
elif grep -q "github.com" ~/.git-credentials 2>/dev/null; then
  export GITHUB_TOKEN=$(grep "github.com" ~/.git-credentials | head -1 | sed 's|https://[^:]*:\([^@]*\)@.*|\1|')
  echo "AUTH_METHOD=curl"
fi
```

---

## §2 Repository Management

### Setup

```bash
if command -v gh &>/dev/null && gh auth status &>/dev/null; then
  AUTH="gh"
else
  AUTH="git"
  # Ensure $GITHUB_TOKEN is set (see §1)
fi
```

### Cloning Repositories

Pure `git` — works identically either way:
```bash
git clone https://github.com/owner/repo-name.git
git clone --depth 1 https://github.com/owner/repo-name.git  # shallow
git clone --branch develop https://github.com/owner/repo-name.git

# With gh
gh repo clone owner/repo-name
```

### Creating Repositories

**With gh:**
```bash
gh repo create my-project --public --clone
gh repo create my-project --private --description "A useful tool" --license MIT --clone
cd /path/to/existing/project && gh repo create my-project --source . --public --push
```

**With curl:**
```bash
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/user/repos \
  -d '{"name": "my-project", "description": "A useful tool", "private": false, "auto_init": true}'
```

### Forking Repositories

```bash
# With gh
gh repo fork owner/repo-name --clone

# With curl
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/owner/repo-name/forks
sleep 3 && git clone https://github.com/$GH_USER/repo-name.git
git remote add upstream https://github.com/owner/repo-name.git

# Keep fork in sync
git fetch upstream && git checkout main && git merge upstream/main && git push origin main
```

### Repository Settings

```bash
# With gh
gh repo edit --description "Updated description" --visibility public
gh repo edit --default-branch main --enable-auto-merge

# With curl
curl -s -X PATCH \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO \
  -d '{"description": "Updated description", "allow_auto_merge": true}'
```

### Branch Protection

```bash
curl -s -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/branches/main/protection \
  -d '{
    "required_status_checks": {"strict": true, "contexts": ["ci/test", "ci/lint"]},
    "enforce_admins": false,
    "required_pull_request_reviews": {"required_approving_review_count": 1}
  }'
```

### Secrets Management (GitHub Actions)

```bash
# With gh (dramatically simpler)
gh secret set API_KEY --body "your-secret-value"
gh secret list
gh secret delete API_KEY

# With curl — requires PyNaCl encryption (prefer gh)
# See the absorbed skill's full reference for the encryption steps
```

### Releases

```bash
# With gh
gh release create v1.0.0 --title "v1.0.0" --generate-notes
gh release create v2.0.0-rc1 --draft --prerelease
gh release list

# With curl
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/releases \
  -d '{"tag_name": "v1.0.0", "name": "v1.0.0", "body": "## Changelog", "draft": false}'
```

### GitHub Actions Workflows

```bash
# With gh
gh workflow list
gh run list --limit 10
gh run view <RUN_ID> --log-failed
gh run rerun <RUN_ID>

# With curl
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/actions/workflows \
  | python3 -c "import sys,json; [print(w['id'], w['name']) for w in json.load(sys.stdin)['workflows']]"
```

### Gists

```bash
# With gh
gh gist create script.py --public --desc "Useful script"
gh gist list

# With curl
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/gists \
  -d '{"description": "Useful script", "public": true, "files": {"script.py": {"content": "print(1)"}}}'
```

---

## §3 Pull Request Workflow

### Quick Auth Detection

```bash
if command -v gh &>/dev/null && gh auth status &>/dev/null; then
  AUTH="gh"
else
  AUTH="git"
  # Ensure $GITHUB_TOKEN is set
fi

# Extract owner/repo from git remote
REMOTE_URL=$(git remote get-url origin)
OWNER_REPO=$(echo "$REMOTE_URL" | sed -E 's|.*github\.com[:/]||; s|\.git$||')
OWNER=$(echo "$OWNER_REPO" | cut -d/ -f1)
REPO=$(echo "$OWNER_REPO" | cut -d/ -f2)
```

### Branch Creation (pure git)

```bash
git fetch origin && git checkout main && git pull origin main
git checkout -b feat/add-user-authentication

# Naming: feat/, fix/, refactor/, docs/, ci/, chore/, perf/
```

### Making Commits

```bash
git add src/auth.py src/models/user.py tests/test_auth.py
git commit -m "feat: add JWT-based user authentication

- Add login/register endpoints
- Add User model with password hashing"

# Conventional commits: type(scope): short description
# Types: feat, fix, refactor, docs, test, ci, chore, perf
```

### Pushing and Creating a PR

```bash
git push -u origin HEAD

# With gh
gh pr create \
  --title "feat: add JWT-based user authentication" \
  --body "## Summary\nAdds login and register API endpoints.\n\nCloses #42" \
  --reviewer user1,user2 --label "enhancement"

# With curl
BRANCH=$(git branch --show-current)
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/pulls \
  -d "{\"title\": \"feat: add JWT-based user authentication\", \"head\": \"$BRANCH\", \"base\": \"main\"}"
```

### Monitoring CI Status

```bash
# With gh
gh pr checks
gh pr checks --watch  # poll every 10s

# With curl — combined status
SHA=$(git rev-parse HEAD)
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/commits/$SHA/status \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(d['state'])"
```

### Auto-Fixing CI Failures

```bash
# Step 1: Get failure details
BRANCH=$(git branch --show-current)
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/$OWNER/$REPO/actions/runs?branch=$BRANCH&per_page=5"

# Step 2: Fix with file tools, then
git add <fixed_files> && git commit -m "fix: resolve CI failure" && git push

# Step 3: Wait and re-check
# Use the CI polling loop from above
```

**Auto-fix loop:** Check CI → diagnose → patch → commit/push → re-check. Up to 3 attempts, then ask the user.

### Merging

```bash
# With gh — squash merge + delete branch
gh pr merge --squash --delete-branch
gh pr merge --auto --squash --delete-branch  # auto-merge when checks pass

# With curl
curl -s -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/pulls/$PR_NUMBER/merge \
  -d '{"merge_method": "squash", "commit_title": "feat: add user authentication (#$PR_NUMBER)"}'

git push origin --delete $BRANCH  # clean up remote branch
```

---

## §4 Code Review

### Reviewing Local Changes (Pre-Push)

Pure `git` — works everywhere, no API needed:

```bash
# Staged changes
git diff --staged

# All changes vs main
git diff main...HEAD
git diff main...HEAD --name-only
git diff main...HEAD --stat

# Check for common issues
git diff main...HEAD | grep -n "print(\|console\.log\|TODO\|FIXME\|HACK\|XXX\|debugger"
git diff main...HEAD | grep -in "password\|secret\|api_key\|token.*=\|private_key"
git diff main...HEAD | grep -n "<<<<<<\|>>>>>>\|======="
```

### Review Strategy

1. Get the big picture: `git diff main...HEAD --stat` and `git log main..HEAD --oneline`
2. Review file by file with `read_file` on changed files for full context
3. Apply the checklist in §4 (below)
4. Present findings in structured format

### Reviewing a Pull Request on GitHub

```bash
# View PR details
gh pr view 123
gh pr diff 123
gh pr diff 123 --name-only

# Check out PR locally
git fetch origin pull/123/head:pr-123 && git checkout pr-123
gh pr checkout 123  # equivalent with gh

# View diff against base
git diff main...pr-123
```

### Leaving Comments

```bash
# General comment with gh
gh pr comment 123 --body "Overall looks good, a few suggestions below."

# With curl — general comment
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/issues/$PR_NUMBER/comments \
  -d '{"body": "Overall looks good."}'
```

### Leaving Inline Review Comments

```bash
HEAD_SHA=$(gh pr view 123 --json headRefOid --jq '.headRefOid')

# With gh
gh api repos/$OWNER/$REPO/pulls/123/comments \
  --method POST -f body="Simplify with list comprehension." \
  -f path="src/auth/login.py" -f commit_id="$HEAD_SHA" -f line=45 -f side="RIGHT"

# With curl
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/pulls/123/comments \
  -d "{\"body\": \"Simplify with list comprehension.\", \"path\": \"src/auth/login.py\", \"commit_id\": \"$HEAD_SHA\", \"line\": 45, \"side\": \"RIGHT\"}"
```

### Submitting a Formal Review

```bash
# With gh
gh pr review 123 --approve --body "LGTM!"
gh pr review 123 --request-changes --body "See inline comments."
gh pr review 123 --comment --body "Suggestions, nothing blocking."

# With curl — atomic review with multiple inline comments
HEAD_SHA=$(curl -s -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/pulls/$PR_NUMBER \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['head']['sha'])")

curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/pulls/$PR_NUMBER/reviews \
  -d "{
    \"commit_id\": \"$HEAD_SHA\",
    \"event\": \"REQUEST_CHANGES\",
    \"body\": \"## Review\n\nFound issues, see inline.\",
    \"comments\": [
      {\"path\": \"src/auth.py\", \"line\": 45, \"body\": \"Use parameterized queries.\"},
      {\"path\": \"src/models.py\", \"line\": 23, \"body\": \"Hash passwords with bcrypt.\"}
    ]
  }"

# Event values: "APPROVE", "REQUEST_CHANGES", "COMMENT"
```

### Review Checklist

**Correctness** — Does the code do what it claims? Edge cases handled?
**Security** — No hardcoded secrets? Input validation? No SQL injection, XSS?
**Code Quality** — Clear naming? No unnecessary complexity? DRY?
**Testing** — New code paths tested? Happy path and error cases?
**Performance** — No N+1 queries? Appropriate caching?
**Documentation** — Public APIs documented? README updated?

### Pre-Push Review Workflow

1. `git diff main...HEAD --stat` — see scope of changes
2. `git diff main...HEAD` — read the full diff
3. `read_file` on changed files for context
4. Apply the checklist above
5. Present findings: Critical / Warnings / Suggestions / Looks Good
6. If critical issues found, offer to fix before the user pushes

### Full PR Review Workflow

1. Source auth detection: `source ~/.hermes/skills/github/scripts/gh-env.sh`
2. Gather PR context: `gh pr view 123`, `gh pr diff 123 --name-only`
3. Check out PR: `git fetch origin pull/123/head:pr-123 && git checkout pr-123`
4. Read the diff + full context: `git diff main...HEAD`, `read_file` on key files
5. Run automated checks locally: `pytest tests/ -q` or equivalent linter
6. Apply the review checklist
7. Post review to GitHub as formal review + summary comment
8. Clean up: `git checkout main && git branch -D pr-123`

---

## §5 Issues Management

### Setup (same as other sections)

```bash
if command -v gh &>/dev/null && gh auth status &>/dev/null; then
  AUTH="gh"
else
  AUTH="git"
fi

REMOTE_URL=$(git remote get-url origin)
OWNER_REPO=$(echo "$REMOTE_URL" | sed -E 's|.*github\.com[:/]||; s|\.git$||')
OWNER=$(echo "$OWNER_REPO" | cut -d/ -f1)
REPO=$(echo "$OWNER_REPO" | cut -d/ -f2)
```

### Viewing Issues

```bash
# With gh
gh issue list
gh issue list --state open --label "bug"
gh issue list --assignee @me
gh issue view 42

# With curl
curl -s -H "Authorization: token $GITHUB_TOKEN" \
  "https://api.github.com/repos/$OWNER/$REPO/issues?state=open&per_page=20" \
  | python3 -c "import sys,json; [print(f\"#{i['number']:5}  {i['state']:6}  {', '.join(l['name'] for l in i['labels']):30}  {i['title']}\") for i in json.load(sys.stdin) if 'pull_request' not in i]"
```

### Creating Issues

```bash
# With gh
gh issue create \
  --title "Login redirect ignores ?next= parameter" \
  --body "## Description\nAfter logging in, users always land on /dashboard.\n\n## Steps to Reproduce\n1. Navigate to /settings\n2. Redirected to /login?next=/settings\n3. Log in\n4. Lands on /dashboard instead of /settings" \
  --label "bug,backend" --assignee "username"

# With curl
curl -s -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$OWNER/$REPO/issues \
  -d '{"title": "Login redirect ignores ?next= parameter", "body": "...", "labels": ["bug"], "assignees": ["username"]}'
```

### Managing Issues

```bash
# Labels (gh)
gh issue edit 42 --add-label "priority:high" --remove-label "needs-triage"

# Assignment (gh)
gh issue edit 42 --add-assignee username

# Closing (gh)
gh issue close 42
gh issue close 42 --reason "not planned"
gh issue reopen 42

# Commenting
gh issue comment 42 --body "Investigated — root cause is in auth middleware."
```

### Triage Workflow

1. List untriaged: `gh issue list --label "needs-triage"`
2. Read and categorize each issue
3. Apply labels and priority
4. Assign if owner is clear
5. Comment with triage notes

### Bulk Operations

```bash
# Close all issues with a specific label
gh issue list --label "wontfix" --json number --jq '.[].number' | \
  xargs -I {} gh issue close {} --reason "not planned"
```

### Quick Reference Table

| Action | gh | curl endpoint |
|--------|-----|--------------|
| List issues | `gh issue list` | `GET /repos/{o}/{r}/issues` |
| View issue | `gh issue view N` | `GET /repos/{o}/{r}/issues/N` |
| Create issue | `gh issue create ...` | `POST /repos/{o}/{r}/issues` |
| Add labels | `gh issue edit N --add-label ...` | `POST /repos/{o}/{r}/issues/N/labels` |
| Assign | `gh issue edit N --add-assignee ...` | `POST /repos/{o}/{r}/issues/N/assignees` |
| Comment | `gh issue comment N --body ...` | `POST /repos/{o}/{r}/issues/N/comments` |
| Close | `gh issue close N` | `PATCH /repos/{o}/{r}/issues/N` |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `git push` asks for password | GitHub disabled password auth. Use PAT as password, or switch to SSH |
| `remote: Permission denied` | Token may lack `repo` scope — regenerate with correct scopes |
| `fatal: Authentication failed` | Cached credentials stale — run `git credential reject` then re-authenticate |
| `ssh: connect to host github.com port 22: Connection refused` | Try SSH over HTTPS: add `Host github.com` with `Port 443` and `Hostname ssh.github.com` to `~/.ssh/config` |
| `gh: command not found` + no sudo | Use git-only Method 1 from §1 — no installation needed |