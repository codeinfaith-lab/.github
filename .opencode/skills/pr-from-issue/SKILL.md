---
name: pr-from-issue
description: Create a branch, commit, push, and open a PR linked to a GitHub issue when explicitly requested.
compatibility: opencode
---

## When To Apply

- Apply only when a human explicitly asks to create a PR for an issue number (for example: `create a PR for issue 135`).
- Use after implementation changes are ready to ship.

## Required Flow

- Resolve the issue number from the request and use the current repository remote as the target repo.
- If currently on the default branch, create a dedicated feature branch for the issue (`issue-<number>-<short-slug>`).
- Stage relevant changes, create one non-empty commit, and include the issue reference (`Resolve #<number>` or `Refs #<number>`).
- Push the branch with upstream tracking (`git push -u origin <branch>`).
- Create a PR with `gh pr create` that includes:
  - a concise summary of the change
  - validation/testing notes
  - `Fixes #<number>` in the PR body
  - reviewer `ozexpert` unless the human requests a different reviewer
- Return the created PR URL.

## Guardrails

- Do not create empty commits or PRs with no file changes.
- Do not include secrets or credentials.
- Do not use destructive git commands or force push.
- If issue number is missing or ambiguous, ask one focused question.
- If push/PR creation fails due permission, report the exact failure and stop.
