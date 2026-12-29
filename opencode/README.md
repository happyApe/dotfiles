# OpenCode multi-agent setup

A lean, opt-in multi-agent coding workflow for [OpenCode V2](https://opencode.ai/docs/) — five agent definitions, two commands, two skills, plus a project-level example. No plugins required.

## What's in the bundle

```
opencode/
├── .stow-local-ignore              # keeps README/examples out of $HOME when stowed
├── .config/opencode/               # stow target: ~/.config/opencode/
│   ├── agents/
│   │   ├── orchestrator.md         # primary coordinator (opencode-go/glm-5.3-flash)
│   │   ├── researcher.md           # read-only research (deepseek-v4.1-flash)
│   │   ├── builder.md              # implementation (deepseek-v4-pro)
│   │   ├── reviewer.md             # defect-first review (glm-5.4)
│   │   └── preflight.md            # build/test verification (deepseek-v4.1-flash)
│   ├── commands/
│   │   ├── orchestrate.md          # /orchestrate <task> — turn orchestration on
│   │   ├── ship.md                 # /ship <task> — generic workflow command (all projects)
│   │   └── solo.md                 # /solo [task] — turn it off, back to Build
│   └── skills/
│       ├── karpathy-guidelines/    # behavioral guidelines (MIT, from Karpathy)
│       └── review-agent/           # defect-first review rubric
└── examples/
    └── boonie/.opencode/           # example project-level setup (copy into a repo root)
        ├── commands/ship.md        # /ship <task> — repo-tailored orchestration
        └── skills/boonie-checks/   # repo-specific build/test/verification commands
```

### What each agent does

| Agent | Mode | Model | Role |
|---|---|---|---|
| `orchestrator` | primary | `opencode-go/glm-5.3-flash` | Ask questions → plan → parallel research → approval → phased build → review/verify → commit/PR flow. Never edits code (except the living plan markdown) and never runs shell. |
| `researcher` | subagent | `opencode-go/deepseek-v4.1-flash` | Read-only investigation of the codebase, docs, and the web; returns cited findings. |
| `builder` | subagent | `opencode-go/deepseek-v4-pro` | Implements one approved phase at a time, runs build/format/test commands, makes commits/PRs only after the user approves delivery. |
| `reviewer` | subagent | `opencode-go/glm-5.4` | Independent read-only defect-first review; PR review mode (`gh pr view/diff`); whole-repo dead-code sweep mode. |
| `preflight` | subagent | `opencode-go/deepseek-v4.1-flash` | Read-only verification pass (build/tests); reports READY / NOT READY with evidence. |

The workflow preferences baked into the prompts:

- **Question-first**: asks every clarifying question before planning.
- **Plan-first** with a **living plan markdown** (`PLAN.md` at repo root, or the project's own plan doc) updated after every change.
- **Atomic phases**: after each phase passes review, asks whether to test live or continue.
- **Web research**: proactive searching for new ideas, alternatives, projects, libraries, and current docs.
- **Approval gates**: launching `builder` pops a permission prompt; each commit/push asks the user; orchestrator asks PR vs push and never pushes to the default branch or force-pushes unasked.
- **Dead-code sweep**: reviewer can do a whole-repo review for dead code, unused exports, over-abstraction, and stale docs.
- **Right-sized gates (token-saving)**: builder runs focused checks per phase; `preflight` + `reviewer` run once on the cumulative diff before commit/PR (not after every phase); fix loop is capped at 2 rounds on P0–P2 findings only; reviewer is skipped for docs/typos/format-only changes; researcher fan-out is capped (max 2 in parallel, concise reports).
- **Karpathy guidelines** + `verification-planning` skills are loaded and followed.

## Requirements

- OpenCode V2 (built for v2.7+; uses agent Markdown, `permissions` rules, background subagents).
- A provider with the models used above. This setup uses OpenCode Go (`opencode-go/...`) model IDs:
  `glm-5.3-flash`, `glm-5.4`, `deepseek-v4-pro`, `deepseek-v4.1-flash`.
  If your provider differs, edit the `model:` line in each `agents/*.md` (format `provider/model`).
- If your OpenCode org blocks models hosted in China, either enable **"Allow models hosted in China"** in console privacy settings or swap `deepseek-*` / `glm-*` for allowed models.
- Optional: `gh` CLI authenticated (`gh auth login`) for the PR flow, and `git`.
- macOS/Linux shell; GNU Stow if installing through the dotfiles bootstrap.

Nothing personal is included here: no `opencode.json` (secrets/MCP tokens), no `cli.json`, no themes or plugins. Those stay in your own `~/.config/opencode/`.

## Install

### Through this dotfiles repo (recommended)

From the dotfiles repo root, either run the full bootstrap `./setup.sh` (it stows `opencode` too) or stow just this package:

```sh
stow --restow --target="$HOME" opencode
```

This links the bundle into `~/.config/opencode/{agents,commands,skills}`. Stow leaves your other files in `~/.config/opencode/` (config, plugins, themes) untouched.

Then install OpenCode and sign in to your provider:

```sh
npm i -g opencode-ai@latest   # or: brew install anomalyco/tap/opencode
opencode auth login
```

If you already have files with the same names, back them up first or `stow --adopt` (it moves the conflicting target files into the package). Restow with `stow --restow --target="$HOME" opencode` after pulling updates.

### Manual copy (no Stow)

```sh
mkdir -p ~/.config/opencode
cp -R opencode/.config/opencode/agents ~/.config/opencode/
cp -R opencode/.config/opencode/skills ~/.config/opencode/
cp -R opencode/.config/opencode/commands ~/.config/opencode/
```

(If `~/.config/opencode/commands` already exists, copy just `orchestrate.md` and `solo.md` into it so you don't overwrite other commands.)

## Use

OpenCode discovers commands and skills live — no restart needed (`/reload` forces a full reload).

- **Turn orchestration on** in any session: `/orchestrate <task>` or `/ship <task>` (generic workflow command that reads the current project's docs and checks).
  Switches the session to the `orchestrator` agent; the session stays on it until you switch back.
- **Boonie override**: the Boonie repo's `.opencode/commands/ship.md` replaces the generic `/ship` when your session is rooted there, adding Boonie docs, `boonie-checks`, and Boonie conventions.
- **Turn it off**: `/solo` (or `/solo <task>` to run the next task directly on the normal Build agent).
- **Manual switch**: `Shift+Tab` cycles agents, or the agent list keybind (default `<leader>a`) lets you pick `orchestrator` or `Build`.

Default sessions still start in built-in Build mode — the setup is opt-in per session.

### What a run looks like

1. Orchestrator asks clarifying questions and reads the project's `AGENTS.md` / docs.
2. Launches `researcher` subagents in parallel (codebase and web).
3. Presents a phased plan and waits for your approval (also updates the living plan markdown).
4. You approve → launching `builder` shows a permission prompt → builder implements the phase and runs checks.
5. Builder runs focused checks for each phase; after each phase you choose: test live or continue.
6. Before commit/PR (or when you ask), `preflight` + `reviewer` run once on the cumulative diff; P0–P2 findings go back to builder, max 2 rounds, re-checking only the affected failure.
7. Before committing it asks PR vs push. PR gets a concise-but-detailed description via `gh pr create`; the single review pass covers the PR diff.

## Project-level example (`examples/boonie/`)

The `examples/boonie/.opencode/` tree shows how to tailor the setup to a repo. Copy it to a repository root (it must be the repo you open opencode in; project config is discovered from the session directory up through ancestors):

```sh
cp -R opencode/examples/boonie/.opencode /path/to/repo/.opencode
```

- `commands/ship.md` → `/ship <task>`: the orchestrated workflow with repo-specific context (docs to read, areas to research, verification commands, Boonie conventions). Adapt the wording to your project's docs and commands.
- `skills/boonie-checks/SKILL.md` → a project skill holding that repo's build/test/verification commands, known caveats, and conventions. Agents load it when relevant.
- Note: the example skill's first line still references the Boonie repo path; update it (and commands) for your own project.

With the example in place, `/ship <task>` works from sessions rooted in that repo; `/orchestrate` and `/solo` remain global.

## Customizing

- **Change a model**: edit `model: opencode-go/...` in the relevant `agents/*.md`.
- **Permissions**: rules are ordered and the **last matching rule wins** (`allow`, `ask`, `deny`). Keep broad `ask`/`deny` rules first and narrower allows after them. Example: the orchestrator may only edit `PLAN.md` / `current-plan.md`; builder's `git commit`/`git push` are `ask`; preflight/reviewer are read-only.
- **Add an agent**: drop a new `agents/<id>.md` with `mode: subagent` and add a `subagent` allow rule in `orchestrator.md`.
- **Turn the setup off globally**: remove/rename `~/.config/opencode/agents/{orchestrator,researcher,builder,reviewer,preflight}.md` and the two command files, or unstow: `stow --delete opencode` (only if installed through Stow).

## Troubleshooting

- **`/ship` or `boonie-checks` not showing**: project `.opencode/` only applies when the session directory is the repo root (or below it). Session at a parent folder won't see it; move the session into the repo.
- **"This OpenCode Go model is hosted outside Europe and the United States…"**: enable "Allow models hosted in China" in your OpenCode console privacy/regions settings, or swap those agents to allowed models.
- **Builder/Preflight shell prompts in a project**: add the project's exact build/test commands (including `cd ...` prefixes when needed) to the shell allow rules in `builder.md` and `preflight.md`. The shell scanner checks every subcommand, so `cd` has its own allow rule.
- **Orchestrator says "No tool named shell"**: expected — orchestrator is read-only and delegates shell work; use `/solo` for direct commands or ask it to delegate to `preflight`/`builder`.
