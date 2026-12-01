# Multi-Agent Architecture

How Claude Code, Codex, Antigravity (AGY / Gemini), and an autonomous bot fleet (such as Grok Bot) share one machine, one Obsidian memory vault, and the same repositories without stepping on each other.

```mermaid
flowchart TB
    H["Human Operator"] --> C["Claude Code (CLAUDE.md -> @AGENTS.md + Guard Hooks)"]
    H --> X["Codex (AGENTS.md + ~/.agents/skills + Plugins)"]
    H --> G["Antigravity / AGY (Global GEMINI.md + AGENTS.md + ~/.agents/skills)"]
    H --> B["Autonomous Bot Fleet (Chief of Staff + Specialists)"]

    B -- "delegates heavy coding, research, writing" --> R["Rex Terminal Sessions (kitty)"]
    C & X & G --> R

    C & X & G & B --> M["Shared Obsidian Vault (0_MEMORY/ + _agents/ + .git/memory.lock)"]
    C & X & G & B --> S["Shared Skills (~/.agents/skills) & Canonical Repo AGENTS.md"]
    C & X & G & B --> D["Agent Desk (github.com/ZoneMix/agent-desk): Live Status & Non-Interference"]
```

## Two tiers of agents

Separating interactive coding agents from an always-on bot fleet keeps each tier fast and predictable.

| Tier | Examples | Owns | Hands off to |
|---|---|---|---|
| **Coding agents** | Claude Code, Codex, Antigravity (AGY) | Deep code changes, architecture refactors, test suites, debugging, git hygiene, PR reviews | Each other via `EXECUTION_PLAN.md` and `$TMPDIR/` handoff docs |
| **Autonomous bot fleet** | Chief of Staff + domain bots (e.g. Grok Bot) | Routing, daily briefs, check-ins, scheduling, reading queues, domain-specific folders | Headless coding sessions launched in Rex for heavy coding, long research, or deep writing |

## Instruction precedence and repo layout

Every repo speaks one shared language so switching agents mid-task never loses context:

1. **`AGENTS.md` is canonical** at the root of every repo (and subfolder when needed). Every agent reads it.
2. **`CLAUDE.md` is a one-line shim** containing `@AGENTS.md`, plus Claude-only notes when strictly necessary.
3. **Never create per-repo `GEMINI.md` files.** Antigravity / Gemini uses its user-global `~/.gemini/GEMINI.md` plus each repo's `AGENTS.md`.
4. **Human docs vs agent docs:** human guides live in `README.md` and `docs/`; deep agent operational specs, issue-tracker notes, and domain glossaries live in `docs/agents/`.
5. **Hooks beat prose.** Claude Code guard hooks (`claude/hooks/`) enforce hard stops in code; other runtimes enforce the same rules via `rules/`.

## Shared skills and plugin packs

Avoid duplicating skills across agents or bloating context windows:

- **Cross-agent user skills** live in `~/.agents/skills/` (discovered by Codex, Antigravity, and compatible CLIs) or `~/.claude/skills/` for Claude Code. Pass `--skills-dir ~/.agents/skills` to `./setup.sh` to install `ai-onboarding` skills into the shared folder.
- **Tool-native plugins** (such as `mattpocock/skills`, `pstack`, and `obsidianmd/obsidian-skills`) are installed via each agent's native plugin manager. Pick **one** install method per pack per agent so skills never load twice.
- **Project-local workflows** go in `.agents/skills/` (or `.claude/skills/`) with `disable-model-invocation: true` when they should only run on explicit user invocation.
- **Claude-only config** (PreToolUse hooks, `settings.json` deny rules) stays in `.claude/`.

See [AGENT_SKILLS_STACK.md](AGENT_SKILLS_STACK.md) for the full skill stack and daily loop.

## Shared memory in Obsidian

Platform-hosted agent memory locks you into one vendor. Storing durable facts in a git-backed Obsidian vault gives every agent the same memory:

- **`0_MEMORY/`** holds durable facts, rules, preferences, decisions, and the agent roster. Every line carries a date and author (`- Fact. [YYYY-MM-DD, AgentName]`), and newest wins.
- **`_agents/`** holds agent-generated reports, queues, feeds, dashboards, and project build trees, hidden from Obsidian search and graph.
- **Human folders** stay short, readable, and linted with `markdownlint-cli2`.
- **Serialization:** every writer acquires `.git/memory.lock`, checks `git status --porcelain`, makes a path-limited commit, runs `git pull --rebase --autostash origin main && git push origin main`, and removes the lock.
- **Pinned automation CLIs:** folders owned by a bot (such as daily feeds or reading queues) are written only through that bot's pinned CLI.

See [../obsidian/README.md](../obsidian/README.md) and [../rules/obsidian.md](../rules/obsidian.md).

## Terminal sessions and Agent Desk

Agents run inside **Rex** sessions (windows = tabs, blocks = panes) in kitty, retiring `tmux` and `herdr`.

- **Agent Desk** ([github.com/ZoneMix/agent-desk](https://github.com/ZoneMix/agent-desk)) watches live Claude Code, Codex, Antigravity (`agy`), and Grok sessions over localhost (`127.0.0.1:47321`), giving the human one desktop and TUI control center.
- **Strict non-interference:** an agent never answers another agent's permission prompt, never sends input to a session it did not start, and never stops, closes, or renames another agent's Rex window or Agent Desk thread.
- **Interactive secrets stay human-only:** any command needing a hardware token PIN, passphrase, or 2FA opens in a new Rex tab (`rex new --window NAME`) inside an agent-started session focused for the human.

See [../rules/terminal-and-rex.md](../rules/terminal-and-rex.md) and [../rules/multi-agent.md](../rules/multi-agent.md).

## Cold-start handoffs between agents

When handing a multi-step project from one coding agent to another (or resuming after rate limits):

1. Write a durable plan with a live status checklist in the shared vault (`_agents/reports/<project>/EXECUTION_PLAN.md`) and commit it under `.git/memory.lock`.
2. Write a compact handoff brief (exact git branch/SHAs, completed steps, next step, invariants, verification commands) to `$TMPDIR/<project>-handoff.md`.
3. Never leave half-merged branches or uncommitted files behind without documenting them explicitly in the handoff brief.
