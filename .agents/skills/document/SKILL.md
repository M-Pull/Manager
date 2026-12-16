---
name: document
description: >-
  Team-vocabulary name for /stow.
  Use when the captain explicitly invokes /document: invoke the `stow` skill at once and follow it exactly.
user-invocable: true
metadata:
  internal: true
---

# document

`/document` is an added name for `/stow` and has no behavior of its own.

1. Invoke the `stow` skill through this harness's skill mechanism, passing any arguments unchanged; where that mechanism is unavailable, read [`../stow/SKILL.md`](../stow/SKILL.md).
   Prefer the skill mechanism, because `bin/fm-stow-guard.sh` recognizes a completed pass by the `stow` skill invocation itself.
2. Follow that skill exactly, reading every `/stow` invocation it names as also covering `/document`.

The `stow` skill is the single owner of the procedure; never restate or vary it here.
