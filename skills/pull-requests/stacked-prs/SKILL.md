---
name: stacked-prs
description: 'My conventions for stacked PRs, layered on the official gh-stack skill: lane/ branch names, layer-plan approval, conventional commits, PR template bodies, Jira transition, and per-layer review fixes. Use alongside gh-stack whenever creating, updating, or merging a stack of dependent PRs.'
argument-hint: 'Optional: Jira ticket (e.g. DT-1234) and/or a description of the change to split into layers'
---

# Stacked PRs

**Follow the `gh-stack` skill for all `gh stack` mechanics** — commands, non-interactive flags, rebasing, conflicts, syncing, merging. It's maintained upstream and installed by `setup`. This skill only adds my conventions on top; where they overlap, these win.

If the `gh-stack` skill isn't available, stop and tell the user to run `./setup` in ai-config.

## Before you start

- **Same repository only.** Cross-fork stacks aren't supported — with only fork access, use a single PR via `ship` instead.

## Plan the layers — and get approval

Plan layers by dependency order as `gh-stack` describes, with one addition: put anything **optional or contentious at the top**, so it can't block the layers below.

Name branches with the repo convention plus a layer slug, so ticket detection keeps working:

| Has ticket | Layer branch names |
|---|---|
| Yes | `lane/<TICKET>-<layer-slug>` (e.g. `lane/DT-1234-schema`, `lane/DT-1234-api`, `lane/DT-1234-ui`) |
| No | `lane/<layer-slug>` |

Present the plan as an ordered list (bottom first): branch name, what goes in it, and why it sits at that height. **Do not touch git until the user confirms.**

## Build each layer

- Get every commit message from the `conventional-commit` skill — it returns an approved message without committing — then commit with plain `git add <paths>` / `git commit -m`.
- Keep each layer independently buildable. Mid-stack PRs run CI on their own, so a layer that only passes with the one above it shows red checks.

## Submit

- Submit as ready for review (`gh stack submit --auto --open`), matching `ship`. Only leave drafts if the user asks.
- `--auto` titles are taken from the commit subject, so they're already conventional. Fill each new PR's body from the repo PR template the same way the `github-pr` skill does, scoped to that layer's diff, and apply it with `gh pr edit <number> --body-file <file>`.
- Report each layer's PR URL to the user, bottom to top.
- If a ticket is known (from the branch names or the user), follow the `jira-transition` skill targeting **"In Code Review"**.

## Revise

- Review feedback on a layer: follow the `address-pr-comments` skill on that layer's branch, then `gh stack rebase --upstack` and re-submit.
- Fixes go in the layer that owns the code, never patched at the top — that hides the fix from that layer's reviewer.
- Never hand-edit a stacked PR's base branch or force-push a single layer branch. `gh stack` owns targeting and pushes.

## Merge

- Only merge when the user explicitly asks.
- Pass the merge method explicitly — without one, `gh stack merge` reuses the last-used method. Match what the repo allows:
  ```bash
  gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed
  ```
