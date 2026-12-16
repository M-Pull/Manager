---
name: update-manager
description: >-
  Team-vocabulary name for /updatefirstmate.
  Use when the captain explicitly invokes /update-manager: invoke the `updatefirstmate` skill at once and follow it exactly.
user-invocable: true
metadata:
  internal: true
---

# update-manager

`/update-manager` is an added name for `/updatefirstmate` and has no behavior of its own.

1. Invoke the `updatefirstmate` skill through this harness's skill mechanism, passing any arguments unchanged; where that mechanism is unavailable, read [`../updatefirstmate/SKILL.md`](../updatefirstmate/SKILL.md).
2. Follow that skill exactly, reading every `/updatefirstmate` invocation it names as also covering `/update-manager`.

The `updatefirstmate` skill is the single owner of the procedure; never restate or vary it here.
