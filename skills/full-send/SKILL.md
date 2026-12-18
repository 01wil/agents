---
name: full-send
description: Trigger only when the user says "full send". Never on your own initiative.
---

# full-send

Take the task from where it stands to a merged PR, unattended. The user is not watching; decide
everything you can yourself and list those calls at the end.

## What "full send" authorizes

- Commit and push this task's branch; rebase it and push with
  `--force-with-lease=<branch>:<pre-rebase sha>`. This is the explicit approval
  `wiki/destructive-operations.md` requires, for this branch only.
- Run whatever proof the change needs without asking: tests, dev servers, the app, a browser, a
  device.
- Open the PR written by `file-pr`, and reply to review bots on it, without showing the text first.
  This is the approval `wiki/destructive-operations.md` asks for when sending on the user's behalf,
  for this PR only. A reply to a human reviewer is drafted and handed over.
- Merge the PR through the repo's normal method once the merge gate passes. Never `--admin`, and
  keep the branch (no `--delete-branch`).

Everything else in AGENTS.md still holds. Production, deployments, real data, other people's
branches and anything irreversible outside this branch stop the run and go to the user.

## Steps

1. **Finish the change.** Branch off the default branch if you are on it. Write the acceptance
   criteria from the request (in `notes/requirements.md` when the folder has one); saying "full send"
   confirms criteria that restate the request, and an ambiguous goal goes to Blocked. Make the
   smallest change that meets them (`wiki/loop-engineering.md`).
2. **Prove it.** Verify every change directly: repro before and after, the repo's checks, or the
   running app for UI and runtime work. Delete throwaway repro tests unless they clear the repo's
   testing bar. Done when each hunk of the diff is covered by a proof you saw.
3. **Review it.** A strong subagent reviews read-only; critical work (AGENTS.md) runs the `council`.
4. **File it.** Run `modernize` against the latest default branch, then `file-pr`.
5. **Babysit to green.** In T3 Code, handle current checks and comments, then
   `watch_pull_request` and end the turn; `unwatch_pull_request` before handing off or asking.
   Elsewhere, re-check `gh pr checks` and `gh pr view` on each wake from the harness's background
   wait, never a sleep loop. Act only on checks and comments newer than the last push. Verify every
   bot finding against the code; fix real ones with proof, decline the rest with a reason in the
   user's voice. Tell real failures from flakes.
6. **Merge** when the gate passes. With a merge queue or auto-merge, wait until GitHub shows it
   merged.
7. **Report**: PR link, merge commit, proof, and the decisions you made on the user's behalf.

## Hold scope

Review fixes stay small: prove each one, prefer deleting or narrowing code over adding helpers or
options, and add a permanent test only when it clears the repo's bar. If review changes start
growing the diff meaningfully, stop and ask the user before doing more.

## Merge gate

All true on the latest commit:

- Proof covers every change in the diff.
- Required checks green; review bots finished, each finding fixed or declined with a reason.
- No human review still requests changes.
- Branch is up to date with the default branch and mergeable. `BEHIND` or `DIRTY` means rebase and
  prove again.
- The merge triggers no deployment or release. Read the CI and CD config for what runs on a push to
  the default branch; if it deploys or publishes, that is a production write and goes to Blocked.

## Blocked

When the change cannot be proved, the gate cannot pass, the goal is ambiguous, the PR turns out
obsolete, or the next step is out of bounds: stop watching, then ask with the question tool, giving
the PR link, the blocker, and options with your recommendation first.
