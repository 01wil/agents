---
name: drift-report
description: Check whether a document still matches the code it describes. Use when asked whether docs are current, when a doc's claim is about to drive a consequential step and may be stale, when doc and code visibly disagree, or after a change that may have outdated a design doc, README, ARCHITECTURE or runbook.
---

# Drift Report

A document that describes code is a claim about that code, and claims rot. This finds where a doc
and the source have drifted apart, so a reader knows which lines to trust.

## Method

1. **Extract the claims.** Read the document and pull out every checkable statement about the code:
   file and module names, function and endpoint names, config keys, flags, commands, data shapes,
   "X calls Y", version numbers. A claim you cannot check against the source is noted as such, not
   graded.
2. **Check each against the source.** Verify against the current code, not memory. Grep for the
   symbol, open the file, run `--help`. The environment is the source of truth; the document is a
   cache of it.
3. **Classify each claim:**
   - **matches** — the code still does what the doc says.
   - **drifted** — the thing still exists but the code changed, so the doc now describes it
     wrongly. Cite the doc location and the `file:line` that contradicts it.
   - **stale** — describes something removed entirely.
   - **unverifiable** — intent or rationale with no code to check against; left for a human.
4. **Report.** List the drifted and stale claims first, each with the doc reference, the
   contradicting `file:line`, and what the code actually does now. Matches get a count, not a
   recital.

## Rules

- **Read-only.** Do not edit the document or the code as part of the report. Finding the drift and
  fixing it are two decisions; the fix — update the doc, or update the code — is the user's, because
  which side is wrong is a judgement the diff cannot make.
- **Evidence per claim.** Every "drifted" verdict cites the line of code that proves it. A verdict
  with no citation is a guess.
- **Scope to what was asked.** One document, or one folder of documents — do not expand into a
  full-repo audit unless that is the request.
