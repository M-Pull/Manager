---
name: pending
description: >-
  Team-vocabulary name for /ahoy.
  Use when the captain explicitly invokes /pending: invoke the `ahoy` skill at once and follow it exactly.
user-invocable: true
metadata:
  internal: true
---

# pending

`/pending` is an added name for `/ahoy` and has no behavior of its own.

1. Invoke the `ahoy` skill through this harness's skill mechanism, passing any arguments unchanged; where that mechanism is unavailable, read [`../ahoy/SKILL.md`](../ahoy/SKILL.md).
2. Follow that skill exactly, reading every `/ahoy` invocation it names, current or previous, as also covering `/pending`.

The `ahoy` skill is the single owner of the procedure; never restate or vary it here.
