---
name: flywheel-worth
description: Blunt value audit of a feature or task BEFORE building it (or after shipping it) — scores business, marketing, sales and user-help impact against its real cost in tokens, time and maintenance, and answers plainly whether it's worth it or waste. Use when the user asks "is this worth building?", wants to prioritize a backlog, or wants a post-ship review of whether a feature paid off.
---

# Flywheel Worth

Answer one question honestly: **if we spend the tokens, time and maintenance on
this, does anything real come back?** The user is paying for every token — act
like it's your money.

## Mode A — before building (the gate)

Given a proposed feature/task:

1. **Restate the claim.** One sentence: who benefits and how. If you cannot
   name the beneficiary, that is already the answer.
2. **Score impact, 0–5 each, with a one-line justification:**
   - **Revenue** — does anyone pay, upgrade, or stop churning because of this?
   - **User pain** — does it kill a real complaint or support burden?
     (Check docs/solutions/ and the issue tracker for evidence.)
   - **Retention/engagement** — will people use the product more because of it?
   - **Marketing story** — can it be announced? Would a screenshot of it sell?
   - **Foundation** — does it make future work cheaper (the flywheel test)?
3. **Estimate cost:** build size (S/M/L in sessions), NEW code to maintain
   forever, risk surface (does it touch Safety-critical paths in AGENTS.md?),
   and ongoing costs (server, support, content).
4. **Evidence rule:** a score backed by real signal (user message, analytics,
   sales data, support ticket) counts full; a guess counts half and is marked
   *(guess)*. This stops wishful scoring.
5. **Verdict — one of exactly three, stated first:**
   - **WORTH IT** — say which single dimension carries it.
   - **SIMPLIFY FIRST** — name the 20% version that captures 80% of the value.
   - **NOT WORTH IT** — say what to do instead with the same effort.
6. Offer to file the verdict as `docs/decisions/<slug>.md` — especially when
   the user proceeds AGAINST the verdict, so hindsight has a record.

## Mode B — after shipping (the reckoning)

Given a shipped feature (a release, a diff range, or a feature name):

1. Reconstruct what it cost: sessions/commits spent, code added, bugs it
   caused afterwards (search git log for fixes touching its files).
2. Hunt for evidence it mattered: usage/analytics if available, support
   messages, user feedback, revenue events. Absence of evidence after real
   looking IS a finding.
3. Verdict: **PAID OFF / TOO EARLY TO TELL / DID NOT PAY OFF**, with the
   evidence beside it.
4. File the lesson: what predicted the outcome? Add it to Mode A's judgment
   next time via a `docs/playbook/` or `docs/decisions/` entry.

## Tone rules

- Be blunt. "This helps nobody and adds a permanent maintenance cost" is a
  valid, complete finding.
- Never inflate a score to be agreeable; the flywheel only compounds if the
  filings are true.
- Small honest features beat big impressive ones: weight USER PAIN above
  MARKETING STORY when they conflict.
