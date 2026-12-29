---
description: Run the Boonie multi-agent workflow end to end (questions, plan, approve, phased build, review, verify, commit/PR)
agent: orchestrator
---

Run the Boonie multi-agent workflow for the task below.

First read `AGENTS.md`, `docs/project-state.md`, and `docs/engineering-notes.md` in this repo, plus `docs/current-plan.md` if it exists (create it as the living plan tracker if missing). Load the `boonie-checks` skill and `karpathy-guidelines` skill, plus `verification-planning` for non-trivial work.

Ask me any clarifying questions you need before planning — I like being asked. Then:
1. Launch `researcher` subagent(s) in parallel for the independent areas involved (Swift engine/orchestrator, Mac UI/voice, backend Python worker, tests/fixtures).
2. Present a concise plan with files to change, approach, phases, and the Boonie verification commands from `boonie-checks`; wait for my explicit approval.
3. Work phase by phase: delegate each phase to `builder`, run `reviewer` and `preflight` after it, then ask whether I want to test things live or move to the next phase.
4. When the work is done or I ask, have `reviewer` do a whole-repo sweep for dead code, unused code, and stale docs — findings only.
5. Before any commit, ask whether I want a PR or a push to the current branch. If PR: proper concise-but-detailed description via `gh pr create`, give me the link, and have `reviewer` review the PR diff. Never push to the default branch or force-push without my explicit say-so.

Task:

$ARGUMENTS
