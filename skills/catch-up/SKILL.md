---
name: catch-up
description: Trigger only when the user says "catch up" or "catch me up". Never on your own initiative.
---

# catch-up

The user is coming back to work they have not thought about for a while. Put them back in flow with
the least reading possible, or show them that the work is no longer needed.

`brief` trusts `notes/state.md`. This skill does not: everything in the notes was true when it was
written, and the world has moved since. Re-check first, then summarize.

## What "catch up" authorizes

Reading anything, `git fetch`, `gh` reads, and appending the result to `notes/state.md`. Closing a
PR or issue, rebasing, deleting a branch, stopping a process, or dropping a todo is proposed, not
done: list them in the report and wait for the user's go (AGENTS.md, "STOP — Destructive
Operations").

## 1. Gather

Read `notes/state.md` and `notes/requirements.md`. Note the date of the last log entry. If the work
has a branch or PR: `git fetch`, then compare the branch with the current default branch and read
the PR's live state, checks and review comments. Done when you know what the notes claim and what
changed upstream since the last log entry.

## 2. Re-check every claim

Take each open todo, blocker, waiting-on item, and each assumption in the requirements, and check it
against reality now: the code on the default branch, the PR, the table or file it names, the
person or ticket it waits on where you can see it. Mark each one:

- **holds**: still true, with what you looked at.
- **changed**: true in a different way; say how.
- **obsolete**: already done, fixed elsewhere, removed, or superseded; cite the evidence.
- **unknown**: cannot be checked from here; say who or what could settle it.

Done when every item has a mark and evidence. For docs that may have drifted, use `drift-report`.

## 3. Decide: drop or continue

**Drop** only when the evidence is clear that the whole piece of work is no longer needed (merged,
fixed on the default branch, replaced by newer design, someone else further along, or no longer
worth the user's attention). A borderline call is **continue**.

- Drop: list the cleanup for the user to confirm in one word: PRs and issues of this work to close,
  each with its one-line reason, branches to delete, processes this work started (by recorded PID or
  task ID, never by port or name), and the todos to strike. Leave shared data and the user's
  uncommitted files alone and name them.
- Continue: if the work has a branch or PR, run `modernize` steps 1 and 2 without rebasing or
  pushing, and report its disposition (modernize, rework, close). Rebase only after the user says
  go.

## 4. Report

Use the `brief` shape, with one extra block after **Now**:

```markdown
**Changed since you left**
- <item> — holds / changed / obsolete / unknown: <evidence in a few words>
```

List changed, obsolete and unknown items; collapse the rest into "N items still hold". The extra
block counts toward the brief's ten-line ceiling; if it does not fit, keep the top three and point
at `state.md` for the rest. End with
**Next**: one action or one decision, your recommendation first. On drop, **Next** is the cleanup
list awaiting a go.

Then append a log entry to `notes/state.md` with the re-check result and strike nothing until the
user confirms.
