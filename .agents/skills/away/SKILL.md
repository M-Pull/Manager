---
name: away
description: >-
  Plain-language name for /afk.
  Use when the captain explicitly invokes /away: invoke the `afk` skill at once, in this same turn and before any other work, and follow it exactly.
user-invocable: true
metadata:
  internal: true
---

# away

`/away` is an added name for `/afk` and has no behavior of its own.

1. Invoke the `afk` skill through this harness's skill mechanism, passing any words unchanged; where that mechanism is unavailable, read [`../afk/SKILL.md`](../afk/SKILL.md).
2. Follow that skill exactly, reading every `/afk` invocation it names as also covering `/away`.

The `afk` skill is the single owner of the away posture and its entry and return procedure; never restate or vary them here.
