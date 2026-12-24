---
name: deslop-changes
description: Review a patch or branch for unnecessary complexity, or simplify it on request. Assess apparent duplication or check whether a cleanup went too far. Skip general PR reviews, lint and debugging.
license: MIT
---

# If we had known the final requirements from day one, what would we never have written?

Start with what the change is meant to accomplish. Read the whole patch against its intended base, including relevant local edits. Look beyond the diff for what the codebase already provides and what others rely on.

Trace a fact or decision in the patch to its consumers. Where is it established more than once? Who can share the result, and who must check it independently?

**What would we gain or lose by changing it now?**

Compare a concrete alternative with leaving the patch alone. What gets easier, and for whom? What does the current design keep people from getting wrong?

Look at what the patch removed. Is the code easier to live with, or merely shorter?

Even if the result is unchanged, what do callers expect not to happen? If any guarantee seems lost, find what still upholds it or the decision that retired it. Rewriting tests and docs to match the implementation doesn't establish intent.

For a review, a bare invocation or an ambiguous request, report without editing. Point to the evidence or say what would settle the question. No findings is a valid result.

When asked to simplify a patch, edit only what it introduced or made obsolete. Get agreement before changing behavior or a public contract.

Uncommitted work can be lost even in tracked files. Check your edits against the state you found, not just the intended base.

Preserve unrelated edits, even in the same file. If you can't separate them from the patch, ask before editing. Never edit or delete the user's untracked files without explicit permission.

Verify the affected behavior and distinguish what you ran from what you inferred. Cleanup doesn't authorize staging, committing or publishing.
