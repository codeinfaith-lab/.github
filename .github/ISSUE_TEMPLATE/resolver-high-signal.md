---
name: Resolver Task (High Signal)
about: Structured issue template for higher-quality resolver PRs
title: "Resolver: <short outcome>"
labels: ["ai-ready"]
assignees: []
---

## Outcome

Describe the user-facing result in one or two sentences.

## Why This Matters

- Business or user impact:
- Priority level:
- Deadline (if any):

## Scope

### In Scope

- 

### Out of Scope

- 

## Constraints

- Do not modify:
- Security, billing, or compliance constraints:
- Performance or accessibility constraints:

## File Guidance

- Preferred files or modules to change:
- Files or directories to avoid:
- Existing patterns to follow:

## Reproduction (Bug Fixes Only)

1. 
2. 
3. 

Current behavior:

Expected behavior:

## Acceptance Criteria (Required)

- [ ] Clear, testable criterion 1
- [ ] Clear, testable criterion 2
- [ ] No unrelated refactors
- [ ] Tests or docs updated when behavior changes

## Validation Commands (Required)

List exact commands the resolver must run and report:

```bash
<test-command>
<lint-command>
<build-command>
```

Expected outputs or pass conditions:

- 

## PR Requirements

- Keep the PR focused and minimal.
- Explain why the change is needed, not only what changed.
- Include risk notes and rollback plan if there is production impact.
- Include screenshots or logs when UI or runtime behavior changes.
