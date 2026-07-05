---
name: autonomous-workflow
description: Use when the user asks for autonomous or end-to-end execution such as 「自律実行して」「自動で最後まで進めて」「オートフロー」「auto-flow」「調査から実装まで」「チェックしてコミットまで」. Orchestrates research, consultation, planning, implementation, validation, safety review, and optional git finalization while minimizing user interruptions and selecting the cheapest capable model profile for each phase. If ambiguity would materially change the outcome, batch questions through request_user_input / AskUserQuestion before proceeding.
---

# Autonomous Workflow

Run an end-to-end task workflow with minimal interruptions while preserving user control at meaningful risk points.

Inspired by the phase structure in:

- `rapyutapazoo-design/claude-auto-flow`
- `rapyutapazoo-design/claude-skills`

Adapt the pattern for Codex: ask only when blocked, batch questions, use existing skills when they fit, and select the cheapest capable model profile per phase.

## Trigger

Use this skill for requests containing:

- 「自律実行して」
- 「自動で最後まで進めて」
- 「全自動で進めて」
- 「オートフロー」
- `auto-flow`
- 「調査から実装まで」
- 「チェックしてコミットまで」

Do not use this skill when the user only asks for consultation, planning, review, or research. In those cases, use the narrower skill.

## Core Rules

- Stay goal-directed: complete the requested workflow end to end when feasible.
- Ask questions only when the answer materially changes implementation, safety, cost, or irreversible actions.
- Batch questions with `request_user_input` / AskUserQuestion. Prefer one checkpoint with up to three concise questions over repeated interruptions.
- If a question is helpful but non-blocking, state the working assumption and continue.
- Use existing local skills for phases when available:
  - `researcher` or ordinary web/file research for research.
  - `consultant-mode` only inside the consultation phase.
  - `implementation-plan-writer` for planning when a handoff-quality plan is useful.
  - GitHub/Gmail/document/spreadsheet skills when the task domain clearly triggers them.
- Do not bypass platform permission prompts. Shell, network, git, and destructive actions still follow Codex approval and sandbox rules.
- Never auto-push, send email, publish, delete, or expose secrets unless the user explicitly asked for that class of action and all safety checks pass.

## Phase Pipeline

Default pipeline:

```text
[Intake] -> [Research if needed] -> [Consult] -> [Plan] -> [Implement] -> [Validate] -> [Safety Review] -> [Finalize]
```

Skip phases that add no value. For example, a tiny deterministic code fix may go straight from intake to implementation and validation.

## Intake

Extract:

- Goal and success criteria.
- Scope and non-scope.
- Whether external research is needed.
- Whether git finalization is requested.
- Risk level: low, medium, high.

If the goal is missing or multiple incompatible outcomes are possible, use `references/question-policy.md`.

## Model Routing

Read `references/model-routing.md` before delegating to subagents or selecting explicit model profiles.

Summary:

- Use the cheapest available model for simple research, repo inspection, formatting, safety scanning, and summaries.
- Use a standard coding model for implementation.
- Use a high-reasoning model only for architecture, ambiguous tradeoffs, security-sensitive decisions, or multi-system plans.
- Prefer sequential local execution over spawning multiple expensive agents when the task is small.

## Phase Instructions

### 1. Research

Run only when the task depends on current facts, external docs, unfamiliar libraries, product behavior, law, prices, APIs, or repository-specific discovery.

Output: concise facts, source links or file paths, and unresolved facts.

### 2. Consult

Use when the task has meaningful design choices. Produce two or three approaches, choose one, and state assumptions. Do not stop for approval unless the choice is high-risk or user preference would materially change the work.

### 3. Plan

Create a compact implementation plan unless the task is trivial. Include target files, ordered steps, validation, rollback or fallback, and open assumptions.

### 4. Implement

Make scoped changes following repo conventions. Preserve unrelated user changes. Before editing, tell the user what kind of files will change.

### 5. Validate

Run the narrowest meaningful checks first. Expand only when risk warrants it. If checks cannot run, report why and provide the best available verification.

### 6. Safety Review

Before git finalization or external publication:

1. Inspect `git status --short`.
2. Review the diff.
3. Run `scripts/check_sensitive_diff.py` if this skill is available locally.
4. Block finalization if secrets, private keys, `.env` files, certificates, or other excluded files appear in staged or unstaged changes.

### 7. Finalize

If the user requested git finalization:

- Stage only intended files.
- Use a concise Conventional Commits message.
- Commit and push only when explicitly requested and permitted by the environment.
- If no remote exists, commit locally and report that push was skipped.

If the user did not request git finalization, stop after validation and summarize changed files and checks.

## Failure Handling

- Retry a failed phase once when the failure is likely transient or due to missing context you can gather.
- If the same blocker remains, ask a batched question or report the blocker with the completed phase outputs.
- If a safety review finds high-risk content, stop and explain exactly what must be fixed before continuing.

## Completion Report

Keep the final response short:

- What changed.
- What was validated.
- Any skipped phase or unresolved risk.
- Commit/push details only when performed.
