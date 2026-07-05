# Model Routing

Choose the cheapest capable model profile for each phase. Avoid hard-coding vendor model names in the workflow because model catalogs and pricing change; map these profiles to the currently available models in the runtime.

## Profiles

| Profile | Use For | Avoid For |
|---|---|---|
| `low-cost` | repo inspection, straightforward research, summarization, formatting, safety scanning, checklist execution | architecture choices, subtle code edits, ambiguous failures |
| `standard-coding` | scoped implementation, tests, refactors, bug fixes, UI work with existing patterns | broad architecture decisions, high-stakes security design |
| `high-reasoning` | architecture, complex tradeoffs, security-sensitive decisions, multi-system plans, unclear requirements | routine file reads, simple edits, final summaries |

## Default Phase Map

| Phase | Default Profile | Escalate When |
|---|---|---|
| Intake | `low-cost` | requirements conflict or risk is high |
| Research | `low-cost` | sources disagree or technical judgment is needed |
| Consult | `high-reasoning` | keep as `standard-coding` for narrow implementation choices |
| Plan | `standard-coding` | use `high-reasoning` for multi-system or security-sensitive work |
| Implement | `standard-coding` | use `high-reasoning` only for difficult debugging or architecture refactors |
| Validate | `low-cost` | test failures require deep diagnosis |
| Safety Review | `low-cost` | suspected secret exposure or supply-chain risk |
| Finalize | `low-cost` | unusual git history or release coordination |

## Cost Discipline

- Do not spawn subagents for phases that can be completed cheaply in the main thread.
- When subagents are useful, give each one only the phase input and required local context.
- Summarize phase outputs before passing them forward.
- Prefer deterministic scripts for repetitive checks.
- Escalate model profile for reasoning difficulty, not for output length.
