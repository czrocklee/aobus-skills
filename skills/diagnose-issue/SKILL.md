---
name: diagnose-issue
description: Diagnose unexpected behavior, build failures, failing or flaky tests, crashes, hangs and sanitizer reports. Verify a fix against the original failure. Not for static review, test design or routine runs.
license: MIT
---

# What observation would distinguish the likely causes?

Preserve the original reproducer, logs and failing build. Establish what actually ran, with which inputs and how far it got. Even the right test can pass without encountering the condition it was meant to exercise.

Probe where plausible explanations first predict different results. Consider what the act of observing might change.

A passing retry gives you a second outcome to explain. If you suspect timing, show how the order of events could account for each result.

When progress stops, distinguish waiting from work that makes no headway. What needs to happen next, and who can still make it happen?

If the evidence is inconclusive, run the smallest safe experiment within scope that could rule out a cause. If you can't, say what's missing and what the experiment would distinguish. Keep experiments isolated. Diagnosis alone doesn't authorize changes to the project.

Verify a fix against the original trigger and configuration. Could the same check have passed with the bug intact?

Distinguish what you observed from what you inferred.
