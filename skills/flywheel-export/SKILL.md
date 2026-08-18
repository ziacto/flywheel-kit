---
name: flywheel-export
description: Export this project's docs/playbook/ as a shareable bundle after verifying every entry is sanitized (no secrets, no project identifiers). Use when the user wants to share learnings/playbook with teammates or other projects.
---

# Flywheel Export

Package `docs/playbook/` for sharing — after proving it leaks nothing.

## Steps

1. If `docs/playbook/` is missing or has no entries beyond `_template.md` and
   `README.md`, say so and stop — nothing to export.
2. **Sanitization audit — every entry, no exceptions.** Scan each entry for:
   - Secrets: API keys, tokens, passwords, signing details, internal URLs/IPs.
   - Identifiers: product/company names, customer names, internal hostnames,
     endpoint paths, real device serials. Cross-check against this repo's own
     name, bundle IDs, and domains found in its config files.
   - Business logic specific enough to identify or harm the project
     (pricing rules, licence schemes, rate limits).
3. For each violation: rewrite the line generically if the lesson survives it,
   otherwise EXCLUDE the entry from the export and tell the user why. Never
   silently ship a violation.
4. Create the bundle: copy clean entries plus the playbook `README.md` and
   `_template.md` into a temp folder, then zip as
   `playbook-export-<YYYY-MM-DD>.zip` in the project root (or a destination
   the user named).
5. **Report**: entries included, entries excluded (and why), what was rewritten,
   and the zip path. Show the recipient instruction: unzip into their project's
   `docs/playbook/` (or run `/flywheel-import <path>`).
