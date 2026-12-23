---
name: write-tests
description: Write, restructure or review tests. Find untested behavior and tests that pass or fail for the wrong reason. Not for routine test runs, coverage measurement or diagnosing an observed failure.
license: MIT
---

# What wrong implementation would still pass?

Before adding a case, ask what it would catch that the existing suite or a cheaper check would miss. When revising tests, consider what might slip through that the old cases would have caught. Two tests can expect the same answer without asking the same question.

Pick a plausible mistake. Where would someone relying on the contract notice it? Make sure the setup hasn't supplied the very behavior the test is meant to exercise.

Derive expectations independently of the code under test. If the same mistake can shape both sides of the assertion, they can agree all the way to the wrong answer.

Silence is evidence only if the test was listening. What tells us the unwanted effect had a chance to occur, that we'd have noticed it and that the opportunity has passed?

**Could a correct implementation fail?**

Distinguish what the contract requires from what happens to be true of this implementation, in this environment, on this run. Control the conditions that matter rather than counting on what ran before.

When reviewing, edit only on request. Show a concrete case the test would wrongly accept or reject, if there is one.

When writing or revising tests, confirm the intended cases ran. Where practical, run a regression test against the broken version too. A failure for the wrong reason doesn't reproduce the bug.

Distinguish what you observed from what you predict. A request for tests alone doesn't authorize a fix.
