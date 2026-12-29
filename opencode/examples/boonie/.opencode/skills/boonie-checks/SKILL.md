---
name: boonie-checks
description: Build, test, and verification commands and conventions for the Boonie Swift/macOS project. Use when planning, building, reviewing, or verifying changes in Boonie.
---

# Boonie checks and conventions

The active repo is the Boonie Swift repo (a Swift 6.2 macOS 14+ package). Commands run from the repo root. Read `AGENTS.md`, `docs/project-state.md`, and `docs/engineering-notes.md` before changing behavior.

## Build

- Debug build: `swift build`.
- Full app bundle: `BOONIE_SIGN_IDENTITY=- ./scripts/build_app.sh` produces `build/Boonie.app` (the env prefix is required for an unsigned local build).
- Backend Python worker: see `backend/README.md`; requires Python 3.12 and its `uv` env.

## Tests

- Swift tests: `swift test` — target `BoonieTests`; focus with `swift test --filter <TestName>`.
- Voice regression fixtures (no mic/model needed): `build/Boonie.app/Contents/MacOS/Boonie --voice-regression` (from the repo root, after building the app bundle).
- Backend: `cd backend && uv run --extra test pytest`. Plain `python -m pytest` requires installing the `test` extra first (`uv sync --extra test` or similar); `pytest` is only under `[project.optional-dependencies].test`.
- Read-only local lab check: `./scripts/opendive-lab.sh decide` (after a one-time `./scripts/opendive-lab.sh setup`; needs the prepared references/opendive venv and model cache; runs offline and posts no input events).
- Three pre-existing unrelated test failures are known and documented (`AgentCoreResilienceTests`, `SettingsSearchTests`, `SettingsSimplificationTests` per `docs/current-plan.md`). For change-scoped verification prefer `swift test --filter <TestName>`, and don't attribute those known failures to new changes; a fully green `swift test` is not currently expected.

## Conventions worth preserving

- Follow the `karpathy-guidelines` skill: simple, surgical changes that reuse existing code; no speculative abstractions or unrelated cleanup.
- The product is the single Swift repo; the engine is `Sources/Boonie/Brain/BoonieOrchestrator.swift`. Add a separate component only when a specific workflow needs it; discuss architecture changes with the user first.
- Preserve local speech, the visible Stop control, confirmation behavior, and the rule that outdated proposals/actions are discarded after Stop or a correction.
- Keep text-only providers free of screenshot payloads; use Accessibility context first when sufficient.
- Commits are allowed only after the user approves the delivery choice (PR vs push). Keep commit messages concise; PR descriptions should be small, concise, and detailed via `gh pr create`; never force-push. Pushing to the default branch requires explicit user instruction. `preflight` and `reviewer` never commit or push.

## Verification expectations

- Run focused tests relevant to the change first, then `swift build`/`swift test`; rebuild the app bundle when app UI or resources changed.
- Some behavior needs live verification (microphone, permissions, provider sign-in, real app actions); list those as manual checks instead of claiming they passed.
- Update `docs/project-state.md` when a handoff/state change is meaningful.
