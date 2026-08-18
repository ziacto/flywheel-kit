---
title: Every paid/gated action must be enforced server-side, at every endpoint
date: 2026-08-18
origin: zia/mobile-apps
applies_to: any
category: security, licensing
---

# Gates live on the server, at every door

## The rule

A client-side check is UX, not enforcement. Anything paid or restricted must be
verified server-side on EVERY endpoint that touches it — including the
"secondary" ones (download URLs, share links, admin pages, status checks), not
just the main flow.

## Why (the generic story)

Repeated pattern across licensed apps: the main flow checks entitlement, but a
share link hands out the licensed resource directly; an update gate blocks the
version CHECK while the file URL itself serves anyone; an admin page is
reachable without the check its UI implies. Attackers (and curious friends
with an APK) use the side doors.

## How to apply

- List every URL/endpoint that can reach the gated resource; test each one
  unauthenticated with curl. The main flow passing means nothing.
- Client bypass attempts should change nothing in server responses — if
  patching the client gets the resource, the gate is decorative.
- Re-run the unauthenticated-curl sweep after any change to auth, sharing, or
  distribution code.
