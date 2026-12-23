# Aobus Skills

We write for coding agents that already know most of this. The hard part is thinking of it at the right moment.

A good question can change where you look without telling you what to find.

## Skills

Six independent [Agent Skills](https://agentskills.io/specification) from [Aobus](https://github.com/czrocklee/Aobus). One Markdown file each.

- [deslop-changes](skills/deslop-changes/SKILL.md) — Weigh what a simpler patch would save against what it might lose.
- [write-tests](skills/write-tests/SKILL.md) — Catch faulty implementations without rejecting valid alternatives.
- [diagnose-issue](skills/diagnose-issue/SKILL.md) — Find the observation that tells competing explanations apart.
- [write-docs](skills/write-docs/SKILL.md) — Write for the reader's task, not the latest patch.
- [write-comments](skills/write-comments/SKILL.md) — Distinguish real constraints from choices future maintainers can revisit.
- [create-skill](skills/create-skill/SKILL.md) — Consider what an instruction brings to mind and what it might obscure.

## Installation

Copy or symlink a chosen `skills/<name>/` directory into `.agents/skills/` for one project or `~/.agents/skills/` for all projects. For Claude Code, use `.claude/skills/` or `~/.claude/skills/`. Avoid same-name installs across scopes.

[MIT](LICENSE)
