---
name: write-docs
description: Write, revise, move, review or audit product and contributor documentation, even in mixed patches. Skip agent instructions, skill files and tasks limited to building docs, linting them or checking links.
license: MIT
---

# What could a reader get wrong without misreading a word?

Start where the reader would look, with what they know at that point. Let their task, not the latest patch, decide what belongs on the page.

Would you include this detail if you were writing the page from scratch for the same reader? Before extending an inventory, ask what readers use it for.

State the rule as it stands, not as a series of amendments. Keep history when it helps answer the reader's question.

Give a rule one home, but don't make readers follow a link to discover that it applies to them. Put a warning before the decision it changes. Where the outcome isn't obvious, show how to recognize success.

Read the deletions, including your own. For each removed prerequisite, exception or guarantee, find its new home or the evidence for dropping it. Could the new wording be true even if the old promise were broken?

Check that each claim holds across the versions it appears to cover. Follow the reader's route from the stated starting point. A feature can exist without being available to that reader. If code and docs disagree, establish which is wrong before changing the promise. A docs-only request doesn't authorize a code fix.

Look beyond the diff for pages the change may have made inaccurate. After a move, search for the old path even in inline code and comments.

When reviewing, edit only on request. Point to the passage or omission and explain where a reader could go wrong or get stuck. Even a true statement can bury a rule or make an implementation choice look like a promise. Distinguish what you inspected from what you tried. In an audit, report any unread pages in scope and claims you couldn't verify.
