---
name: write-comments
description: Write, review or clean up source code comments and docstrings. Check whether a comment is stale, misleading or worth keeping. Not for PR discussions or standalone documentation.
license: MIT
---

# What must stay true, and what just happens to be true today?

An accurate comment can still make a choice look mandatory. Distinguish why this works from why it has to work this way. Sometimes the most useful thing to record is what would make the choice worth revisiting.

What would the next person have to rediscover without this comment? Write for someone who won't have the diff. Preserve the reasoning the code can't show. Don't present a guess about intent as fact.

Put requirements where the people who must meet them will see them. At an interface, distinguish what callers can rely on from how the implementation provides it. For an external constraint, point to its source and say when it applies.

If the comment stopped being true, what would tell us? Consider whether the code can enforce what must stay true. A type, assertion or test can also lock in an incidental choice. Even the right check may not explain why the rule matters.

When code and comment disagree, investigate which is wrong. Rewriting the comment to match the code can hide a regression.

Check what consumes the text before changing it. A comment can be an instruction to a tool, and a docstring can be part of the product.

When reviewing, edit only on request. For comment-only work, propose any changes to the implementation, tests or public contracts separately.
