---
description: Run the multi-agent workflow end to end (questions, plan, approve, phased build, review, verify, commit/PR)
agent: orchestrator
---

Run the multi-agent workflow for the task below.

First read the project's `AGENTS.md` and any docs it points to (README and plan/status docs), and load the `karpathy-guidelines` and `verification-planning` skills. If the project has its own check/verification skill, load it; otherwise derive the build and test commands from the project docs (README, Makefile, package.json, etc.). If the project defines its own plan doc, use it as the living plan; otherwise use `PLAN.md` at the repo root.

Ask me any clarifying questions you need before planning — I like being asked. Then:
1. Launch `researcher` subagents in parallel for the independent areas involved (codebase, tests, docs, and web research for new ideas, alternatives, and current library docs).
2. Present a concise plan with phases, files to change, approach, verification commands, and risks; write it to the living plan markdown and wait for my explicit approval.
3. Work phase by phase: delegate each phase to `builder`, run `reviewer` and `preflight` in parallel after it, then ask whether I want to test things live or move to the next phase.
4. When the work is done or I ask, have `reviewer` do a whole-repo sweep for dead code, unused code, and stale docs — findings only.
5. Before any commit, ask whether I want a PR or a push to the current branch. If PR: proper concise-but-detailed description via `gh pr create`, give me the link, and have `reviewer` review the PR diff. Never push to the default branch or force-push without my explicit say-so.

Task:

$ARGUMENTS
