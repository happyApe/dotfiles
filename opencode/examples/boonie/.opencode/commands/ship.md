---
description: Run the Boonie multi-agent workflow end to end (questions, plan, approve, phased build, review, verify, commit/PR)
agent: orchestrator
---

Run the Boonie multi-agent workflow for the task below.

First read `AGENTS.md`, `docs/project-state.md`, and `docs/engineering-notes.md` in this repo, plus `docs/current-plan.md` if it exists (create it as the living plan tracker if missing). Load the `boonie-checks` skill and `karpathy-guidelines` skill, plus `verification-planning` for non-trivial work.

Ask me any clarifying questions you need before planning — I like being asked. Then:
1. Launch up to 2 `researcher` subagents in parallel for the independent areas involved (Swift engine/orchestrator, Mac UI/voice, backend Python worker, tests/fixtures); one focused researcher is fine for small tasks.
2. Present a concise plan with files to change, approach, phases, and the Boonie verification commands from `boonie-checks`; wait for my explicit approval.
3. Work phase by phase: delegate each phase to `builder` with its focused checks, then ask whether I want to test things live or move to the next phase. Do not fan out reviewer/preflight after every phase.
4. Right-sized gate before commit/PR or when I ask: run `preflight` once plus `reviewer` once on the cumulative diff (the same review covers the PR); skip `reviewer` for docs/typos/format-only changes. Send only P0–P2 findings back to builder, max 2 fix rounds, re-checking only the affected failure.
5. When the work is done or I ask, have `reviewer` do a whole-repo sweep for dead code, unused code, and stale docs — findings only.
6. Before any commit, ask whether I want a PR or a push to the current branch. If PR: proper concise-but-detailed description via `gh pr create`, give me the link. Never push to the default branch or force-push without my explicit say-so.

Task:

$ARGUMENTS
