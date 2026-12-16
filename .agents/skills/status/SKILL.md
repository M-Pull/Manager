---
name: status
description: >-
  Team-vocabulary name for /bearings.
  Use when the captain explicitly invokes /status (plain, file, or lavish, with or without include PRs): invoke the `bearings` skill at once and follow it exactly.
user-invocable: true
metadata:
  internal: true
---

# status

`/status` is an added name for `/bearings` and has no behavior of its own.

1. Invoke the `bearings` skill through this harness's skill mechanism, passing any arguments unchanged; where that mechanism is unavailable, read [`../bearings/SKILL.md`](../bearings/SKILL.md).
2. Follow that skill exactly, reading every `/bearings` invocation it names as also covering `/status`.

The `bearings` skill is the single owner of the procedure, its arguments, and its artifacts; never restate or vary them here.
