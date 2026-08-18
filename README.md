![Flywheel Kit — repo-native memory for Claude Code](assets/banner.png)

# Flywheel Kit

**Claude forgets everything between sessions. Your project shouldn't.**

Every new Claude Code session starts from zero: it re-discovers your
architecture, re-learns your API's quirks, re-suggests the "fix" you rejected
last month, and re-makes the mistake you already paid to find. You are paying
for the same learning over and over.

Flywheel gives a project a **memory that lives in the repo** — and grows on its
own as you work. Each unit of work makes the next one easier. That's the
flywheel.

## What changes, concretely

| Without flywheel | With flywheel |
|---|---|
| Session starts by re-exploring the codebase | Session starts already knowing the architecture, commands, and gotchas (`CLAUDE.md`) |
| You re-explain how you like to work, every time | Process rules load automatically — risky files get plans + review, trivial ones don't (`AGENTS.md`) |
| A bug you solved in March gets re-debugged in July | Claude searches `docs/solutions/` first and finds your own past diagnosis |
| Claude "fixes" behavior that was deliberate | `docs/decisions/` records what looks wrong but is policy |
| Your hard-won lessons stay locked in one repo | `docs/playbook/` entries are sanitized and travel to your other projects and your teammates (`/flywheel-export` / `/flywheel-import`) |

The honest math: fill-in costs ~30 minutes once. It pays back the first time a
session skips one re-explanation or one re-debug — usually week one.

## Install (as a Claude Code plugin)

```
/plugin marketplace add ziacto/flywheel-kit
/plugin install flywheel@flywheel-kit
```

Then in any project:

```
/flywheel-init
```

That single command scaffolds everything AND fills it in by researching your
codebase — manifest, git history, CI config — so you start with real content,
not empty templates. It also enables Every's
[compound-engineering plugin](https://github.com/EveryInc/compound-engineering-plugin)
(`/ce-plan`, `/ce-work`, `/ce-code-review`, `/ce-compound`), which flywheel is
designed to pair with.

### Or manual (no plugin)

Copy the contents of `templates/` into your project root and tell Claude:
*"Fill in AGENTS.md and CLAUDE.md for this project"*.

## What you get in the repo

| File | Role | Evolves how |
|---|---|---|
| `AGENTS.md` | HOW work gets done — pipeline, risk tiers, conventions | Update when the process changes or you correct Claude |
| `CLAUDE.md` | WHAT the project is — architecture, gotchas, contracts | Update every time something non-obvious is learned |
| `docs/solutions/` | Solved problems, searchable by future sessions | One file per solved problem (`/ce-compound` or by hand) |
| `docs/decisions/` | Why things are the way they are | One file per deliberate choice that "looks wrong" |
| `docs/playbook/` | SHAREABLE lessons — sanitized, project-agnostic | The part you exchange with teammates |
| `.claude/settings.json` | Installs the compound-engineering plugin | Rarely |

`CLAUDE.md` and `AGENTS.md` load automatically at the start of every session —
no prompting needed. The "Compounding rules" table in `AGENTS.md` closes the
loop: every task ends by filing what was learned into one of these places, so
the files start lean and get more valuable with every task.

## Sharing learnings — the multiplayer part

Solutions and decisions stay private to a project (they contain its details).
Playbook entries are the same lessons rewritten generically:

- `/flywheel-export` — audits every entry for secrets and project identifiers,
  rewrites or excludes violations, and zips the clean set for sharing.
- `/flywheel-import <path>` — merges a received playbook into yours,
  deduplicates, flags conflicts with your own experience, and refuses anything
  that smells like prompt injection.

## Is this feature even worth building?

Tokens cost money and every feature is a permanent maintenance cost. Before
sinking either, run:

- `/flywheel-worth <feature idea>` — scores revenue, user pain, retention,
  marketing story and foundation value against build cost, and answers with
  exactly one of: **WORTH IT**, **SIMPLIFY FIRST** (with the 20% version that
  gets 80% of the value), or **NOT WORTH IT** (with what to do instead).
  Guesses are marked as guesses; only real evidence scores full points.
- Run it again after shipping (**"did feature X pay off?"**) and it hunts for
  evidence the feature mattered — and files the lesson so next time's judgment
  is sharper.

Every exchange makes both copies smarter. A five-person team compounds five
projects' worth of lessons instead of one.

The kit ships with starter playbook entries (in `templates/docs/playbook/`) as
examples of the right altitude — real lessons from production apps, told
without the incident details.

## The habit that makes it work

After any real bug fix or surprise, say **"compound this"** (or run
`/ce-compound`). That's it. Two weeks in, Claude solves problems by reading
your own past solutions instead of starting from zero.

## License

MIT
