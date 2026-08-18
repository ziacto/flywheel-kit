---
title: The live system is the source of truth, not docs or old commit messages
date: 2026-08-18
origin: zia/mobile-apps
applies_to: any
category: debugging, external-contracts
---

# Trust live behavior over documentation

## The rule

When observed behavior disagrees with documentation, comments, or an old commit
message, test the LIVE system and treat its behavior as current truth. Then ask
the owner whether the live behavior is intended before calling either side a bug.

## Why (the generic story)

A commit message described an exemption an API was supposed to grant. The live
API refused those requests. Diagnosing from the commit message said "server
bug"; the owner confirmed the policy had simply changed and the refusal was
deliberate. The "fix" would have re-opened a hole on purpose closed.

## How to apply

- Reproduce against the real endpoint/service with curl or a client before
  reading any code: the response you get IS the contract today.
- When live behavior and written intent conflict, present BOTH to the owner as
  a question ("which is current?"), not as a bug report.
- Once answered, record the answer as a decision entry so the next person
  doesn't re-litigate it.
