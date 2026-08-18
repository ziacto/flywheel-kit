---
name: flywheel-init
description: Set up the flywheel knowledge base in the current project — scaffold AGENTS.md, CLAUDE.md, docs/solutions|decisions|playbook, enable the compound-engineering plugin, and fill the templates by researching this codebase. Use when the user wants to initialize flywheel / compound engineering in a project.
---

# Flywheel Init

Scaffold the flywheel knowledge base into the current project and fill it with
real content researched from this codebase.

## Steps

1. **Copy templates** from `${CLAUDE_PLUGIN_ROOT}/templates/` into the project
   root: `AGENTS.md`, `CLAUDE.md`, and the `docs/` tree (solutions, decisions,
   playbook — each with its README and `_template.md`).
   - NEVER overwrite an existing file. If `AGENTS.md` or `CLAUDE.md` already
     exists, read it and MERGE the template's missing sections into it instead,
     preserving everything the user already wrote.
2. **Enable the compound-engineering plugin**: merge the contents of
   `${CLAUDE_PLUGIN_ROOT}/templates/.claude/settings.json`
   (`extraKnownMarketplaces` + `enabledPlugins`) into the project's
   `.claude/settings.json`, creating it if absent, preserving existing keys.
3. **Research the codebase and replace every `<PLACEHOLDER>`** in AGENTS.md and
   CLAUDE.md with real content:
   - Project identity: read the manifest (package.json / pubspec.yaml /
     Cargo.toml / go.mod / …), the top-level layout, and recent `git log` for
     what this project is and how it ships.
   - Tier rules: identify the paths whose failure loses money, data, or user
     trust (auth, payments, migrations, signing/release) → Safety-critical.
   - Build/test/run commands: from the manifest scripts, Makefile, CI config.
   - Recurring failure patterns: scan git log for repeated fix themes and seed
     the AGENTS.md checklist with the top 2–3.
   - Conventions: infer commit style and branching from git history.
4. **Don't invent what you can't verify.** A placeholder you cannot fill from
   evidence stays as a placeholder with a `TODO(owner):` note — wrong context
   is worse than missing context.
5. **Report**: list created/merged files, the tier paths chosen, and anything
   left as TODO. Remind the user to restart Claude Code so the
   compound-engineering plugin installs, then verify with `/plugin`.
