# CLAUDE_safety.md - Critical Safety Rules

> **Navigation**: [Main](CLAUDE.md) | **Safety**

## Command Usage
- **NEVER use `-f` or `--force` flags with any commands.**
- Always use safe, non-destructive command options.
- If a command requires confirmation, handle it appropriately without forcing.

## Git Operations
- Never use `git push --force` or `git push -f`.
- Never use `git checkout -f`.
- Never use `git clean -f`.
- Always use safe git operations that preserve history.
- **NEVER PUSH DIRECTLY TO MAIN** - Always create a feature branch and PR
- **NEVER MERGE PULL REQUESTS WITHOUT EXPLICIT USER PERMISSION**
- **Never use `gh pr merge` unless explicitly instructed by Va**
- **Always wait for Va's review and approval before any merge**

## PR Workflow (Required)
1. Create feature branch: `git checkout -b feat/description`
2. Make changes and commit
3. Push branch: `git push -u origin feat/description`
4. Create PR: `gh pr create`
5. **WAIT** for Va to review and approve
6. Va merges when ready

## File Access Rules
- **NEVER create issues/PRs on upstream repositories**
- All outputs should stay within this repo
- Notify Va before accessing files outside this repo
