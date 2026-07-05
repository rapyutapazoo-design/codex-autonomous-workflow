# codex-autonomous-workflow

Codex skill for autonomous, end-to-end task execution.

This repository contains the `autonomous-workflow` skill. It orchestrates research, consultation, planning, implementation, validation, safety review, and optional git finalization while minimizing unnecessary user interruptions.

## Skill

```text
autonomous-workflow/
  SKILL.md
  agents/openai.yaml
  references/model-routing.md
  references/question-policy.md
  scripts/check_sensitive_diff.py
```

## Usage

Install the skill directory into your Codex skills path:

```text
$CODEX_HOME/skills/autonomous-workflow
```

Then invoke it with prompts such as:

```text
Use $autonomous-workflow to take this from research through validation.
```

## Notes

- The workflow asks only for blocking decisions.
- Model routing is profile-based so the cheapest capable model can be selected per phase.
- Safety review blocks publication when obvious secrets or excluded files appear in git changes.
