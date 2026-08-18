---
title: <symptom in one line, as a user/developer would describe it>
date: <YYYY-MM-DD>
category: <comma-separated tags, e.g. networking, auth, build>
components:
  - <file or service involved>
status: <resolved | workaround-only | fix-pending>
---

# <Symptom>

## Symptom

<What was observed, exactly. Error text verbatim — that's what gets searched.>

## Diagnosis path (reusable)

<The steps that located the cause, as commands where possible. This section is
often more valuable than the fix — it teaches the next session how to look.>

## Root cause

<Why it happened. If something LOOKED like the cause but wasn't, say so.>

## Fix

<What was changed, where. Include the workaround separately if there is one.>

## Prevention

<Optional: what would catch this class of problem earlier — a check to add to
AGENTS.md's recurring-patterns list, a test, an assertion.>
