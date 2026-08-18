# docs/playbook/ — shareable learnings

This folder is the SHAREABLE layer of the knowledge base. Everything else in
`docs/` is about THIS project; playbook entries are lessons that apply to any
project, written so they can be copied to a teammate's repo as-is.

## The rule that decides where a learning goes

Ask: *"Would this help someone who has never seen this codebase?"*

- **Yes** → playbook entry (generic, sanitized) — and usually ALSO a
  solutions/decisions entry with the project-specific details.
- **No** → `docs/solutions/` or `docs/decisions/` only.

## Sanitization (non-negotiable)

A playbook entry must contain NO project secrets: no API keys, internal URLs,
customer names, business logic, licence schemes, or anything that identifies
the codebase. State the pattern, not the incident. If the lesson can't be told
without those details, it isn't playbook material.

## Sharing and receiving

- **Export:** tell Claude *"export the playbook"* — it verifies every entry is
  sanitized and zips this folder for sharing.
- **Import:** drop received entries into your own `docs/playbook/`. On the next
  task, Claude reads them like any other entry. If an imported entry conflicts
  with your experience, edit it — playbooks are living documents, and your copy
  is YOURS.
- Entries carry an `origin` field so a team can trace where a lesson came from
  when copies diverge.

Use `_template.md` for new entries.
