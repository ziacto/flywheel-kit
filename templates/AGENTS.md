# AGENTS.md — How work gets done here

Read this before anything else. Codebase context lives in CLAUDE.md; this file
is the process. When these files disagree with reality, reality wins — then fix
the file.

## Before starting any task

1. Check `docs/solutions/` for a past solution to the same class of problem,
   and `docs/decisions/` before proposing to change something that looks wrong —
   it may be deliberate.
2. Pick the tier below from the files the task touches; follow its pipeline.

## Tier rules (by path — deterministic, not advisory)

<!-- Replace the example paths with this project's real ones. Rule of thumb:
     Safety-critical = anything whose failure loses money, data, or user trust
     (auth, payments, licensing, migrations, data deletion, release/signing).  -->

**Safety-critical** — full pipeline: `/ce-plan` (approved by <OWNER> before any
code) → `/ce-work` → `/ce-code-review` → `/ce-compound`. Test-first where a
test can exist. Never skip review.
- `<path/to/auth-or-licensing>`
- `<path/to/payments>`
- `<path/to/data-migrations>`
- Release/signing configuration

**Standard** — plan → work → review (brainstorm optional):
- New features, new screens/routes/modules
- Changes to external API contracts (see CLAUDE.md → External contracts)

**Routine** — direct `/ce-work`, review optional:
- UI tweaks, copy, colors, spacing
- Log messages, comments, docs

## Compounding rules (what makes this repo get easier over time)

Every task ends by filing what was learned. Nothing stays only in the chat:

| What happened | Where it goes |
|---|---|
| Solved a bug / found a gotcha | `docs/solutions/<slug>.md` (use `_template.md`, or `/ce-compound`) |
| Learned something non-obvious about the codebase or its APIs | `CLAUDE.md`, in the matching section |
| Made a judgment call that future readers might undo | `docs/decisions/<slug>.md` |
| The lesson would help someone who has never seen this codebase | ALSO write a sanitized `docs/playbook/<slug>.md` — no secrets, no project identifiers (see its README) |
| <OWNER> corrected how Claude should work | This file — add or amend the rule |
| Something in these files turned out to be wrong | Fix it immediately; a wrong entry is worse than none |

For Safety-critical work the solutions entry is mandatory, not optional.

## Verification before "done"

- <HOW THIS PROJECT PROVES A CHANGE WORKS — e.g. "run on the real device/
  staging env, exercise the changed flow, not just tests">.
- If tests exist, they pass. If they don't exist for a Safety-critical change,
  write one.

## Conventions

- Commits: <STYLE — e.g. "plain descriptive subject, story in the body; no
  conventional-commit prefixes">.
- Branching: <e.g. "single main, no PR flow" / "feature branches + PR">.
- Releases: <STEPS>.
- Never commit/push unless <OWNER> asks.

## Recurring failure patterns to check in every review

<!-- Seed with 2-3 you already know; append every time a bug class repeats.
     This list is the cheapest bug-prevention you will ever write. -->
1. <PATTERN — e.g. "races on shared state">
2. <PATTERN — e.g. "client/server contract drift — verify against the LIVE
   endpoint, not assumptions or old commit messages">
