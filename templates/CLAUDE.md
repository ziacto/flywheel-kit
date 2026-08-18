# CLAUDE.md — <PROJECT NAME> codebase context

Process and tier rules are in AGENTS.md. This file is what the code can't tell
you on its own — keep it to non-obvious facts; don't duplicate what a directory
listing or the code itself already says.

> Maintenance rule: whenever a session uncovers something here that is wrong or
> missing, update this file in the same session. Entries carry no history —
> state current truth only.

## What this is

<ONE PARAGRAPH: what the product is, who uses it, how it's distributed,
what repos/services it talks to and where they live.>

## Architecture map

<THE 5-10 LOAD-BEARING FILES/MODULES and what each owns. Not a full tree —
just where a new session should look first for each kind of change.>

## Domain gotchas (hard-won, don't re-learn)

<THE EXPENSIVE LESSONS. API quirks, formats that lie, things that look like
bugs but are intentional, invariants every change must respect. This is the
highest-value section — start with whatever you already know and append
forever. Examples of the right altitude:
- "<external API> returns X as a STRING — parse, don't cast."
- "Every result path must pass <filter> — a new code path that skips it is a bug."
- "<seemingly broken behavior> is INTENTIONAL — see docs/decisions/<slug>.md.">

## External contracts

<EVERY EXTERNAL SERVICE this code depends on: endpoint, who owns it, where its
code lives, auth model, and the parts of the contract that have bitten before.
When app behavior and documentation/commit messages disagree, the LIVE service
is the source of truth — test it, then ask <OWNER> which is current.>

## Build / test / run

<EXACT COMMANDS: build, test, lint, run locally. Real device/staging details
(serials, URLs, credentials location — never the credentials themselves).
Rough timings for slow steps so sessions budget for them.>

## Known traps

<THINGS THAT FAIL MYSTERIOUSLY AND WHY: signing mismatches, cache locations,
environment quirks, "if you see error X it actually means Y".>
