---
name: modernize
description: Bring an old branch or PR up to date with its base and decide whether it should still exist. Use when the user says "modernize" or asks to rebase an old PR or branch, and from catch-up, full-send and full-stop.
---

# modernize

A clean rebase proves only that the text still merges. Check whether the idea still fits the code
it lands in.

## Guardrails

Saying "modernize", or asking to rebase this branch or PR, authorizes rebasing it onto its base and
pushing it with `--force-with-lease=<branch>:<pre-rebase sha>`. That is the explicit approval
`wiki/destructive-operations.md` asks for, and it covers this branch only, and only when the user
or this task created it; someone else's branch gets a report, not a push. Merging, closing,
retargeting, deleting and commenting are not included. Use a separate worktree (`using-git-worktrees`) if the
current checkout has uncommitted changes.

## 1. Read the intent and the drift

Fetch the base and the branch, record the pre-rebase head sha, and read the goal, the reviews, and
the full diff. Then read what landed on the base since the branch diverged and answer:

- Was the problem already solved or replaced?
- Did the APIs, types, schemas or ownership this change touches move?
- Was the code it edits deleted, moved, or deliberately simplified?
- Would landing it bring back old behavior or create a second way to do one thing?

Done when each question has an answer with a commit, PR or file as evidence.

## 2. Pick a disposition before pushing

- **Modernize**: goal and shape still fit. Rebase, resolve conflicts in favor of the intent and the
  newer invariants, compare with `git range-diff`, read the final diff, run the checks for the
  touched area, push with lease.
- **Rework**: the goal holds but the design no longer fits. Describe the smallest rewrite and stop.
  Do it only if the user asked for the rework.
- **Close**: superseded, obsolete or not worth it. Give the evidence and stop. Closing waits for the
  user.

If a conflict reveals a design clash mid-rebase, abort the rebase and reconsider the disposition.

## Report

Lead with the disposition and the reason. Then the PR link, the base changes that mattered, the
rebase and push result, the check results, and what remains unverified or undecided.
