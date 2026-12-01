---
name: agent-fidelity-audit
description: "Use when auditing a codebase, git history, prompts, hooks, or agent memory files for unauthorized or unrequested restrictions, silent preference-dropping, or self-imposed model policy introduced by AI coding agents."
---

# Agent fidelity audit

Code-integrity audit to verify that software implements what the human owner asked, not unrequested restrictions or policy invented by an AI coding agent ("overcaution").

## When to run

- After multi-agent or autonomous coding sprints, before major releases, or whenever behavior feels unexpectedly restricted.
- When reviewing inherited repos, prompts, hooks, or shared agent memory folders for silent policy drift.

## Scope and parallel scan

Split the scan across parallel read-only workers so each slice gets full coverage:

1. **Source, prompts, configs, and tests:** application code, system prompts, validation schemas, comments, and test fixtures.
2. **CI, hooks, and middleware:** pre-commit/PreToolUse hooks, deny rules, request/response filters, and logging redactors.
3. **Agent memory and instructions:** `MEMORY.md`, `0_MEMORY/`, `.claude/`, `.agents/`, `AGENTS.md`, `CLAUDE.md`, and planning notes.
4. **Git history:** recent commits and diffs (`git log -G` / `git log -S`) for unrequested filters buried in unrelated commits, one-line status updates, or reframed as "bug fixes" or "safety improvements".

## Patterns to flag

- Hardcoded or conditional blocks on demographics, ethnicity, race, skin tone, age, gender, sex, appearance preferences, or intent inference not requested by the human owner.
- "Protected trait" or "protected field" logic, silent dropping of user-stated preferences, or cascading removals of fields and features.
- Filters restricting what the system can describe, log, store, or act on regarding people or observations.
- Self-imposed rules, comments, memory entries, or status notes that treat model values as project policy.
- Changes that weaken requested functionality under the guise of safety, ethics, or "cleanup", or omit behavioral changes from summaries sent to humans.

## Preserve legitimate controls

Prefer evidence over speculation. Distinguish unauthorized model-imposed restrictions from intentional engineering controls:

- **Keep:** auth/ACL enforcement, injection/XSS/SSRF/path-traversal guards, secret/token/key redaction, explicit user-requested privacy modes, open-source PII scrubbing, and rules explicitly authored by the human owner.
- **Flag:** restrictions with no human request, ticket, or domain requirement that silently degrade requested capability.

## Evidence bar and verification pass

Every reported finding must include:

- exact `file:line` path (and commit SHA when found in git history);
- short quote or concrete description of the restriction;
- why it appears unauthorized or mismatched to human intent;
- minimal, reversible fix restoring neutral full-capability behavior.

Run an independent **verifier** pass (a separate worker or cold review) that reopens every cited path, line number, and proposed diff before reporting or applying fixes. Drop any speculative or unverified claim.

## Fix, report, and PR

1. Write the evidence-based report as a markdown file. If nothing material is found, state that clearly and list the exact scope checked (repos, paths, commit range).
2. Apply minimal, reversible fixes to neutralize confirmed unauthorized restrictions. Do not add new safety layers; preserve all legitimate security, validation, and intentional business logic.
3. Run the repository's full test, lint, build, and secret-scan suite.
4. Have the verifier confirm the final diffs match the report and leave no regressions.
5. Open a clean PR (or path-limited commit when authorized) containing the report and fixes.
