---
name: plan-check
description: Play the user's instruction back and check it before acting. Use when the user ends a message with "plan", or sends "plan" alone (then check their previous message). Never on your own initiative. Read-only - restates the instruction, lists every detail, parks side remarks, checks the logic against the real files, suggests a better plan if one exists, then waits.
---

# plan-check

The user has just written an instruction and wants it played back before anything happens: what
they asked, everything they said along the way, and whether the plan holds up.

Trigger: "plan" as the last word of a message checks that message. "plan" on its own checks the
user's previous message. Nothing else.

## Steps

1. Take the instruction apart: the ask, each concrete detail (names, paths, numbers, constraints),
   and every side remark that is not part of the ask. Done when every sentence of the message maps
   to one of those three.
2. Check it against reality. Read the files, code, `notes/state.md` and `notes/requirements.md`
   the instruction touches. Look for contradictions, assumptions the files disprove, missing
   information, and risks or consequences the user did not mention. Done when each finding cites
   a file you read, or is marked as an assumption.
3. Decide whether a better plan exists. Only propose one that is clearly better on a point you can
   name. If the plan holds, say so.
4. Write the output below and stop. Read-only: no code, no file edits, nothing run that changes
   state, until the user confirms.

## The shape

Blank line between blocks. Plain formatting: bold labels, hyphen bullets, no tables, no nesting.

```markdown
**You want** <1-3 lines: the instruction as understood>

**Details**
- <every concrete item the user gave, so nothing gets lost>

**Parked**
- <things the user mentioned that are not part of this task, kept for later>

**Check**
- <contradiction, wrong assumption, gap or risk> — <file it comes from, or "assumption">

**Better** <the alternative and a one-line tradeoff, or "Your plan holds.">

**Next** <one question: go, or adjust?>
```

## Rules for the content

- Quote the user's own words where the meaning depends on them.
- Parked covers what the user said but is out of scope. Check covers what the user did not say but
  should have considered. One item goes in one block, never both.
- Omit Parked or Check when empty; never pad. Better is always present.
- Do not invent concerns to fill Check, and do not invent an alternative to fill Better.
- Parked items go to `notes/state.md` only when the user says "state".
