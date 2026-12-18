---
name: full-stop
description: Trigger only when the user says "full stop", even as a closing "Full stop." that reads like emphasis. Never on your own initiative.
---

# full-stop

`full-send` up to the merge gate, then hand over. The user merges.

Follow `skills/full-send/SKILL.md` with these differences:

- **Authorized:** everything full-send authorizes except merging. Never merge, enable auto-merge,
  enter a merge queue, push to the default branch, or delegate merging. Turn off any existing
  auto-merge and take the PR out of a merge queue before starting and before each push.
- **Stop at the gate.** Instead of merging, confirm on live GitHub that the PR is open, up to date
  with the base, mergeable, not draft or `WIP:`, auto-merge off, required checks green, and review
  bots and human requests resolved. Stop watching and hand over.

## Pushback turns it back into work in progress

If the user questions the PR in any way while it is open (disagrees, asks for changes, doubts the
diff), first, before investigating:

1. Convert it to draft (`gh pr ready --undo`) and prefix the title with `WIP:`.
2. Confirm auto-merge is off and it is not queued. If it already merged or closed, stop and say so.
3. Keep it draft while iterating. Once resolved and pushed, drop `WIP:` and mark it ready
   (`gh pr ready`), so CI and bots run before you stop at the gate again.

## Handover

PR link, head sha, state (ready, waiting on human approval, or blocked), proof, review outcome,
risks, and a plain statement that the PR is open and unmerged, and whether it is draft.
