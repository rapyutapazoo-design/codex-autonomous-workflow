# codex-autonomous-workflow

Codex skill for autonomous, end-to-end task execution.

This repository contains the `autonomous-workflow` skill. It carries out authorized code, browser and server work with bounded parallel investigation, evidence-based verification and phase-specific model selection. Git finalization happens only when requested.

The same skill is kept in [rapyu-codex-skills](https://github.com/rapyutapazoo-design/rapyu-codex-skills). Make changes there first, then copy `autonomous-workflow/` here.

## Phases

research → consult → plan → implement → review → push

Phases that add no value, or fall outside the request, are skipped.

## Execution modes

| Mode | How it runs | Limits |
|---|---|---|
| Skill orchestration (default) | Runs in the current task. Independent investigation and verification can be delegated (parent plus at most two child agents by default). | A model switch that the runtime does not support is recorded as not applied or unverified. |
| Strict execution | `scripts/run_workflow.py` drives `codex app-server` and checks the resolved model and effort before each phase. | Sequential and Git-only. Requires a clean Git checkout. |

See [execution.md](autonomous-workflow/references/execution.md) for strict execution.

## Skill

```text
autonomous-workflow/
  SKILL.md
  agents/openai.yaml
  config/model-policy.json
  references/
    browser-operations.md
    execution.md
    model-routing.md
    parallel-execution.md
    phase-handoff.md
    question-policy.md
    server-operations.md
    verification.md
  scripts/
    check_sensitive_diff.py
    codex_runtime.py
    resolve_model.py
    run_workflow.py
    verification.py
  tests/
```

## Requirements

- Codex
- Python 3.9 or later (standard library only) for the scripts
- Git for code work and strict execution

## Usage

Install the skill directory into your Codex skills path:

```text
$CODEX_HOME/skills/autonomous-workflow
```

Then invoke it with prompts such as:

```text
Use $autonomous-workflow to take this from research through validation.
```

Model names and efforts are configured in `autonomous-workflow/config/model-policy.json`.

## Tests

```bash
cd autonomous-workflow
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v
```

## Notes

- The workflow asks only for blocking decisions.
- An implementation request alone does not authorize push, publishing or deletion.
- The secret scan before Git finalization is a heuristic, not proof that no secrets exist.

## License

Licensed under the [Apache License 2.0](./LICENSE). You may use, modify, redistribute and use it commercially. When you redistribute or publish it, include `LICENSE` and keep the attribution in [`NOTICE`](./NOTICE) (author name and repository URL).
