# Aobus Skills

We write for coding agents that already know most of this. The hard part is thinking of it at the right moment.

A good question can change where you look without telling you what to find.

## Skills

Six independent [Agent Skills](https://agentskills.io/specification) from [Aobus](https://github.com/czrocklee/Aobus). Copy any `skills/<name>/` directory into your agent's skills directory.

- [deslop-changes](skills/deslop-changes/SKILL.md) — Review a patch for unnecessary complexity by default, or simplify it on request.
- [write-tests](skills/write-tests/SKILL.md) — Catch faulty implementations without rejecting valid alternatives.
- [diagnose-issue](skills/diagnose-issue/SKILL.md) — Find the observation that tells competing explanations apart.
- [write-docs](skills/write-docs/SKILL.md) — Write for the reader's task, not the latest patch.
- [write-comments](skills/write-comments/SKILL.md) — Distinguish real constraints from choices future maintainers can revisit.
- [create-skill](skills/create-skill/SKILL.md) — Consider what skills and project instructions bring to mind and what they might obscure.

Keep the [MIT license](LICENSE) with each skill you redistribute.

## Versioning

The collection follows [Semantic Versioning](https://semver.org/). Each skill's name, directory path, purpose and permission boundaries form its public API.
