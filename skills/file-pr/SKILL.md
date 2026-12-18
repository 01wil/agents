---
name: file-pr
description: Write and open a pull request. Use when the user asks to file, open or create a PR, and from full-send and full-stop.
---

# file-pr

A PR reads as the user's own work: it explains the problem and the fix the way they would to a
colleague, and nothing in it reveals how it was made (AGENTS.md, "Nothing leaves looking
agent-made").

## Steps

1. Check whether a PR for this branch already exists; if so, update it instead.
2. Read the diff against the base (`git diff origin/<base>...HEAD`) and confirm every hunk serves the
   goal. Done when nothing unrelated is in it.
3. Title: follow the repo's convention (read recent merged PRs and `git log`). Say why it matters,
   not which mechanism changed. "cut websocket frames by 70% with compression" beats "negotiate
   permessage-deflate".
4. Description, in this order, in plain prose:
   - The problem, in one or two sentences, in terms a user of the thing would recognize.
   - The fix, briefly. No inventory of every function touched.
   - **Verification**: how it was proved (repro before and after, command output, a scenario run).
     If no permanent test cleared the repo's bar, write `Tests kept: none` and show the proof.
5. Check title, description and attachments for secrets, internal names, local paths, and any trace
   of the process: no model, agent, harness, review round, council, notes/ or session mentioned. No
   attribution lines or trailers in the PR or its commits.
6. Show the title and description and wait for the user's go before opening
   (`wiki/destructive-operations.md`, sending on the user's behalf). Skip this wait only when
   `full-send` or `full-stop` called this skill.
7. Open a real PR, not a draft, so CI and review bots run. If `gh pr create` fails on a GraphQL rate
   limit, use `gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`.

Do not post follow-up comments unless the user's request needs one; write any comment in the user's
voice (`wiki/writing-style.md`).
