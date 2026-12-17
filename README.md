# Software engineering skills

Six independent [Agent Skills](https://agentskills.io/specification) for writing documentation, reviewing changes, and investigating runtime behavior. Each skill works with the target project's own commands, conventions, and evidence.

## Choose a skill

| Skill | Example request |
| --- | --- |
| [technical-writing](skills/technical-writing/SKILL.md) | Review the startup guide against the loader. Does it distinguish a missing hash from a mismatched one? |
| [simplification-review](skills/simplification-review/SKILL.md) | Can we merge the live configuration and the acceptance snapshot without losing historical evidence? |
| [change-verification](skills/change-verification/SKILL.md) | Check whether the passing tests loaded the candidate configuration or the production default. |
| [failure-recovery-review](skills/failure-recovery-review/SKILL.md) | A client timed out after the server committed a write. Under what conditions can the caller retry safely? |
| [test-reliability](skills/test-reliability/SKILL.md) | Reproduce the port allocation race between independent test workers and check the fix. |
| [performance-investigation](skills/performance-investigation/SKILL.md) | Did lazy loading reduce time to the first usable result or move startup work into the first request? |

## Use a skill

For a one-off review, give an agent that can read both checkouts the path to the skill and the target task. For example, replace the path below with your checkout location.

> Read `/path/to/checkout/skills/technical-writing/SKILL.md`. Review the changed API comments against the implementation. Report only descriptions that could lead a caller to misuse the API. Include evidence and leave the files unchanged.

For repeated use, copy the selected directory under `skills/` into your agent's skill directory. Keep the whole folder together so relative links such as the [anti-slop checklist](skills/technical-writing/references/anti-slop.md) resolve. The skills are written in English. Follow the target project's language when editing its files.

## Validate the collection

From the repository root, run the [Agent Skills reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref) with [uv](https://docs.astral.sh/uv/).

```sh
for skill in skills/*; do
  uvx --from skills-ref==0.1.1 agentskills validate "$skill" || exit 1
done
```

The validator checks skill structure and metadata. To evaluate behavior, try a request above on a known case and compare the agent's evidence with the actual outcome.
