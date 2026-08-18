# docs/decisions/

One file per significant decision — anything a future reader (or a future
Claude session) might look at and think "this is wrong, let me fix it" when it
is actually deliberate.

Classic candidates: behavior that looks like a bug but is policy, a rejected
"obvious" approach, a security/business rule enforced in a surprising place,
a dependency chosen over a more popular one.

Use `_template.md`. When a decision is reversed, don't delete the file — update
its status and say what replaced it, so the history of WHY survives.
