---
name: push
description: >-
  Quickly stage all changes, commit (default message "updated"), and push directly
  to origin main for the Deutsch_FrauLoan static site without asking for confirmation.
  Use when the user invokes /push or asks to quickly push their latest changes to GitHub.
---

# Quick Push to Main (`/push`)

Stage all local changes in `D:\Deutsch_FrauLoan`, commit them, and push directly to `origin main` without asking for confirmation.

## Steps

1. **Check for nested `.git` directories** (safety check for Cloudflare Workers deployment):
   - Verify no subdirectory contains a `.git` folder (only root `.git` should exist).
   - If a nested `.git` is found in a subdirectory, stop and notify the user before staging so a `160000` gitlink is not committed.
2. **Check working tree status**:
   - Run `git status --short`.
   - If there are no staged/unstaged/untracked changes and no unpushed local commits, inform the user that everything is already up to date and stop.
3. **Stage all changes**:
   - Run `git add -A`.
4. **Commit**:
   - If the user provided a custom message after `/push` (for example `/push them bai B1`), use that text as the commit message.
   - Otherwise, use `"updated"`.
   - Run `git commit -m "<message>"`.
5. **Push directly to `main`**:
   - Run `git push origin main`.
   - Never use `--force` or change remotes.
6. **Report result**:
   - Output a brief confirmation with the commit hash, commit message, number of changed files, and push status.
