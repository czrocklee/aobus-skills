---
name: deslop-changes
description: Deslop or simplify a patch or branch. Look for unnecessary complexity, assess apparent duplication or check whether a cleanup went too far. Skip general PR reviews, lint and debugging.
license: MIT
---

# If we had known the final requirements from day one, what would we never have written?

Start with what the change is meant to accomplish. Read the whole patch against its intended base, including relevant local edits. Look beyond the diff for what the codebase already provides and what others rely on.

**What would we gain or lose by changing it now?**

Compare a concrete alternative with leaving the change as written. What gets easier, and for whom? What would someone have to get right that the current design takes care of for them?

Look just as closely at what the patch took away. Did it make the code easier to live with, or merely shorter? If a guarantee seems lost, find what still upholds it or the decision that retired it. Rewriting tests and docs to match the implementation doesn't establish intent.

Review by default; edit only when asked to apply changes. Point to the evidence or say what would settle the question. No findings is a valid result.

When editing, limit cleanup to what the patch introduced or made obsolete. Get agreement before changing behavior or a public contract. Leave unrelated work alone, and never edit or delete the user's untracked files without explicit permission.

Verify the affected behavior and distinguish what you ran from what you inferred. Cleanup doesn't authorize staging, committing or publishing.
