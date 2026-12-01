# Agent Skills Stack: Matt Pocock Skills and pstack

`ai-onboarding` gives your agents guardrails, terminal rules, and shared Obsidian memory. On top of that foundation, two public engineering skill packs handle alignment, codebase design, and rigorous autonomous execution:

- **Matt Pocock's `mattpocock/skills`** ([github.com/mattpocock/skills](https://github.com/mattpocock/skills)): alignment interviews, domain modeling, deep-module architecture surveys, retros, and cross-agent handoffs.
- **Lauren Tan's (`@poteto`) `pstack`** ([github.com/cursor/plugins](https://github.com/cursor/plugins)): rigorous autonomous engineering, zero-slop verification, adversarial diff review, and parallel exploration.

## How the three layers fit together

| Layer | Pack | Best used for | Key commands |
|---|---|---|---|
| **Guardrails & Memory** | `ai-onboarding` | Safety hooks, Obsidian `0_MEMORY/` + `_agents/`, Rex rules, canonical `AGENTS.md` | `./setup.sh` |
| **Alignment & Deep Design** | `mattpocock/skills` | Interviews, domain glossaries and ADRs, visual deepening surveys, retros, handoffs | `/setup-matt-pocock-skills`, `/grill-with-docs`, `/to-spec`, `/to-tickets`, `/improve-codebase-architecture`, `/retro`, `/handoff` |
| **Rigorous Execution** | `pstack` (`cursor/plugins`) | Deep-first autonomous shipping, zero-slop verification, adversarial review, parallel exploration | `/setup-pstack`, `/poteto-mode`, `/poteto-help`, `unslop`, `interrogate`, `arena`, `how`/`why` |

## Installing both packs across your agents

**Context-budget rule:** install each pack via **one** method per agent so skills never load twice.

### Claude Code

```bash
claude plugin install mattpocock-skills@claude-plugins-official
claude plugin marketplace add cursor/plugins
claude plugin install pstack@cursor-plugins
```

Then run `/setup-pstack` inside Claude Code once to choose your reasoning budget (writes `~/.claude/rules/pstack-models.md`).

### Codex

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
codex plugin marketplace add cursor/plugins
codex plugin add pstack@cursor-plugins
```

### Antigravity (AGY / Gemini)

Clone or install both plugins into `~/.gemini/config/plugins/` (where Antigravity auto-discovers directories containing `plugin.json` and `skills/*/SKILL.md`):

```bash
git clone https://github.com/mattpocock/skills.git ~/.gemini/config/plugins/mattpocock-skills
```

For `pstack`, copy `plugins/pstack` from `https://github.com/cursor/plugins` into `~/.gemini/config/plugins/pstack`. Add lightweight tool-mapping rules under `~/.gemini/config/rules/` if your runtime uses different tool names for subagents or user questions.

### Cursor and Grok Bot

- **Cursor:** install `pstack` from the Cursor Marketplace (`cursor.com/marketplace`) or add `mattpocock/skills` via `npx skills add mattpocock/skills`.
- **Grok Bot:** enable `pstack` directly from the Grok Bot plugin link in the UI.

## Per-project bootstrap

1. **Once per machine:** run `/setup-pstack` to pick your budget profile.
2. **Once per repo:** run `/setup-matt-pocock-skills` to wire that repo's issue tracker (`docs/agents/issue-tracker.md`) and domain docs (`docs/agents/domain.md`, `GLOSSARY.md`, `docs/adr/`).

## Combined daily engineering loop

1. **Align before writing code (`mattpocock/skills`):**
   - Run `/grill-me` or `/grill-with-docs` to resolve requirements and update `GLOSSARY.md` / ADRs inline.
   - Turn the result into a spec with `/to-spec`, then into vertical slices with `/to-tickets` (or `/wayfinder` for multi-session initiatives).
2. **Execute rigorously (`pstack` or `mattpocock/skills`):**
   - Prefix high-stakes prompts with `/poteto-mode` to activate `pstack`'s rigorous playbooks (`autopilot-full`, `eval`, `session-pickup`, `shipping`, `arena` parallel exploration, `unslop`, `interrogate`).
   - Or run `/implement` / `/implement-spec` paired with `/tdd` and `/code-review`.
   - Unsure which skill to invoke? Ask `/poteto-help` (for `pstack`) or `/ask-matt` (for `mattpocock/skills`) for low-cost routing.
3. **Fight software entropy (`mattpocock/skills`):**
   - Run `/improve-codebase-architecture` periodically to surface shallow modules, tight seams, and deepening opportunities.
4. **Close and hand off (`mattpocock/skills`):**
   - Ship with `/pr`, capture lessons into `AGENTS.md` or hooks with `/retro`, and hand off state cleanly to another agent with `/handoff`.

## Context-budget hygiene and overlapping skills

Both packs include a `tdd` skill and review helpers. Keep them from competing by following two habits:

- **Invoke the orchestrator explicitly:** start with `/poteto-mode` when you want `pstack`'s full verification and review pipeline, or `/implement` / `/tdd` when you want Matt Pocock's red-green-refactor loop.
- **Keep project workflows user-invoked:** any repo-specific workflow skill in `.agents/skills/` should set `disable-model-invocation: true` so it consumes zero context until called.
