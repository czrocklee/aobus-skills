---
name: create-skill
description: Create, review, simplify or reorganize Agent Skills, SKILL.md files, AGENTS.md, CLAUDE.md and similar agent instructions. Fix missed or unwanted triggers. Not for product or contributor documentation.
license: MIT
---

# Assume competence.

A familiar idea can be worth recalling at the right moment. What would the agent get wrong without this instruction?

And what might go wrong if the agent follows it? A question can smuggle in an answer. An example can become the only thing the agent looks for.

State hard limits directly. Where judgment matters, try the wording on a task where a different answer would be right.

Keep what every task needs in always-loaded instructions. A skill can carry guidance specific to a recognizable task. Leave details in project docs when the agent will know to look them up.

A link isn't a loaded instruction. Put permission limits and warnings about silent failures where the agent will see them before it acts.

Merge skills only when users want the same outcome and the same evidence would establish it. Before retiring a name, trace incoming links and explicit invocations.

Describe the task as the user would, before the answer is known. Given only the available names and descriptions, would the agent choose this skill for an indirect request but not a near miss? Once loaded, does it help without expanding the task?

Check what the client can see before blaming the wording. Distinguish predictions from trial results. Simulated routing doesn't show what the client actually loaded.

When reviewing, edit only on request. Validate the YAML front matter in `SKILL.md`, match `name` to the directory and check bundled links in isolation. Don't alter the user's installation to run a trial.
