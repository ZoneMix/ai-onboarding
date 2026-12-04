# ai-onboarding

My AI coding setup, packaged so you can take all of it or just the parts you like: the
working rules I give coding agents, hooks that stop the mistakes they make most, a couple of
skills, and a simple way to set up instruction files in each project.

## Quick start

```bash
git clone https://github.com/ZoneMix/ai-onboarding.git
```

```bash
cd ai-onboarding && ./setup.sh
```

The menu lets you import everything, pick and choose, or read through what's here first.
Nothing is replaced without a backup, and an existing `CLAUDE.md` is never overwritten unless
you say so.

Prefer to let an agent do it? Open Claude Code (or another coding agent) in the cloned folder
and say:

> Read AGENTS.md and set up my machine from it.

It will show you the options, preview the changes and install what you choose.

## What's inside

- **Rules** (`rules/`): how a coding task runs from plan to pull request, how to review code,
  how to work with GitHub and CI, how to drive **Rex** terminal sessions (`rules/terminal-and-rex.md`),
  multi-agent coordination, plus communication, git, shell, secrets, deploys, writing,
  design and accessibility. `rules/languages/` adds Python, Rust, TypeScript and shell.
- **Guard hooks** (`claude/hooks/`): block heredocs, force-pushes, `git add -A`, skipped git
  hooks, risky `rm -rf`, reading private SSH keys, and secrets in edits or commits.
- **Settings** (`claude/settings.example.json`): matching deny rules, merged into yours.
- **Skills** (`skills/`): `pr-review` reviews a PR or branch with severity and
  `file:line`; `lean-audit` keeps out dead code and junk tests; `instruction-audit` checks
  that `AGENTS.md` still matches the code; `agent-fidelity-audit` audits codebases, git
  history, and agent memory for unauthorized or model-invented restrictions;
  `agent-text-to-code` moves agent-facing rules into code, lints and tests and evals what text is left;
  `frontend-craft` encodes visual token systems, WCAG contrast ledgers, non-spring CSS
  motion, modal/popover focus systems, clean UI copy, and mechanical regression guards. Pass
  `--skills-dir ~/.agents/skills` to install skills into the shared directory used by Codex
  and Antigravity.
- **Multi-agent & skill stack guides** (`docs/`): how Claude Code, Codex, Antigravity (AGY),
  and an autonomous bot fleet share one machine with **Rex** and
  [Agent Desk](https://github.com/ZoneMix/agent-desk) (`docs/MULTI_AGENT_ARCHITECTURE.md`),
  plus how to pair `ai-onboarding` with **Matt Pocock's `mattpocock/skills`** and **Lauren Tan's
  `pstack`** (`docs/AGENT_SKILLS_STACK.md`).
- **Obsidian** (`obsidian/`, `rules/obsidian.md`): how I run two git-backed vaults (a life
  vault that doubles as memory shared by every agent, and a type-based work vault), with a
  starter for each, an `_agents/` workspace that keeps agent output out of the human notes, a
  safe multi-agent git protocol, a pre-commit hook, a daily push backstop, sanitized app and
  core plugin settings (`obsidian-git`, `obsidian-linter`, `homepage`, `calendar`,
  `templater-obsidian`), CSS snippets, and skills for working in a vault. `obsidian/README.md`
  explains the setup.
- **Project starter** (`templates/`): `AGENTS.md` as the single source of truth, a one-line
  `CLAUDE.md` that imports it, and a GitHub kit: PR template, Dependabot, a CI workflow with
  pinned actions, and a pre-push hook.

## Useful flags

```bash
./setup.sh --help
```

```bash
./setup.sh --all --dry-run
```

```bash
./setup.sh --only rules,hooks,settings
```

```bash
./setup.sh --project ~/code/my-app
```

```bash
./setup.sh --only obsidian --vault ~/Documents/Vault
```

```bash
./setup.sh --only skills --skills-dir ~/.agents/skills
```

## Requirements

macOS or Linux, bash, Python 3.9+, `jq` and `git`. Claude Code for the hooks, settings and
skills; the rules work with any agent that reads `AGENTS.md`. `gitleaks` for secret scans:
optional for the Claude hooks, required by the vault pre-commit hook (the installer only turns
that hook on when gitleaks is installed).

## License

MIT. See `LICENSE`.

## Documentation

- Human guide index: [docs/README.md](docs/README.md) and [obsidian/README.md](obsidian/README.md)
- Multi-agent architecture (Rex, Agent Desk, Obsidian): [docs/MULTI_AGENT_ARCHITECTURE.md](docs/MULTI_AGENT_ARCHITECTURE.md)
- Engineering skills stack (Matt Pocock + `pstack`): [docs/AGENT_SKILLS_STACK.md](docs/AGENT_SKILLS_STACK.md)
- Agent entry point: [AGENTS.md](AGENTS.md) and [docs/agents/architecture.md](docs/agents/architecture.md)
