---
name: write-tests
description: Write, revise or review tests. Find untested behavior and tests that pass or fail for the wrong reason. Not for routine runs, coverage measurement or requests only to diagnose a failure.
license: MIT
---

# What wrong implementation would still pass?

Before adding a case, ask what it would catch that the existing suite or a cheaper check would miss. When revising tests, consider what might slip through that the old cases would have caught. Two tests can expect the same answer without asking the same question.

What distinction might a change or shortcut erase? Pick a plausible mistake. Where would someone relying on the contract notice it? Make sure the setup hasn't supplied the very behavior the test is meant to exercise.

Recording current behavior can reveal a change. To establish correctness, you need independent evidence. If the same mistake can shape both sides of the assertion, they can agree all the way to the wrong answer.

Before updating an expectation, check whether the mismatch is the regression the test was meant to catch.

Could the right result hide reads, writes or calls that the contract rules out? Silence is evidence only if the test was listening. What tells us the unwanted effect had a chance to occur, that we'd have noticed it and that the opportunity has passed?

**Could a correct implementation fail?**

Distinguish what the contract requires from what happens to be true of this implementation, in this environment, on this run. Control the conditions that matter rather than counting on what ran before.

When reviewing, edit only on request. Show a concrete case the test would wrongly accept or reject, if there is one.

When writing or revising tests, confirm the intended cases ran. Where practical, also run a regression test against an isolated copy of the broken version. Don't stash or revert the user's work to do this. A failure for the wrong reason doesn't reproduce the bug.

Distinguish what you observed from what you predict. A request for tests alone doesn't authorize a fix.
