---
title: Every input (gesture, event, callback) needs exactly one owner
date: 2026-08-18
origin: zia/mobile-apps
applies_to: mobile, frontend
category: races, ui
---

# One owner per input

## The rule

For any user input or async event, exactly one component may handle it. Two
live handlers over the same surface (two gesture recognisers, two listeners,
two finish callbacks) means which one wins is a coin toss — and it will pass
testing, then fail in the field.

## Why (the generic story)

A video screen had its own vertical-swipe handler AND the player library's
built-in one; volume gestures worked "only sometimes". A download's delete
raced three separate completion paths; deletes undid themselves. Same disease:
shared state, multiple uncoordinated writers.

## How to apply

- Adding a handler? First search for an existing one on the same
  surface/event — and disable the library default if it has one.
- Any "sometimes works" input bug: assume a second handler exists until proven
  otherwise.
- For completion/finish paths: route them through ONE function that checks
  state, rather than N callbacks that each assume they're alone.
