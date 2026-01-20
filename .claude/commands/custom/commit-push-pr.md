---
description: Commit changes, push to remote, and create a PR
allowed-tools: Bash(git add:*), Bash(git commit:*), Bash(git push:*), Bash(gh pr:*)
---

# Commit, Push, and Create PR

## Steps:
1. Run `git status` to see all changes
2. Run `git diff` to review staged and unstaged changes
3. Add relevant files to staging
4. Create a commit with conventional message format:
   - feat: for new features
   - fix: for bug fixes
   - refactor: for code restructuring
   - test: for adding tests
   - docs: for documentation
5. Push to remote with `-u` flag if needed
6. Create PR using `gh pr create` with:
   - Clear title
   - Summary of changes
   - Test plan

Include Co-Authored-By: Claude Opus 4.5 <noreply@anthropic.com>
