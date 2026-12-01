# Several agents at once

For running Claude Code, Codex, Antigravity (AGY / Gemini), and an autonomous bot fleet on the same machine or checkout.

- **One writer per file.** The hand-off names who owns each shared file. Others don't touch
  it; they send findings to the owner.
- **The owner commits.** Don't commit shared changes while other writers are active. Use
  path-limited commits (`git commit -m "..." -- <files>`) so you never pick up another agent's
  edits.
- **Lock shared targets.** A job that changes a host or a working directory takes a lock
  first, and a second job against the same target waits or refuses.
- **Stop jobs through their tool,** with a reason, never with `kill` on a hand-picked pid.
- **Respect Agent Desk and Rex ownership.** Only message an idle agent you own. A prompt sent
  while a human is typing merges with their text. If another agent is waiting on a human
  approval or permission prompt, tell the human; never answer it for them.
- **Don't rearrange someone else's workspace.** No focusing, closing, restarting, renaming, or
  changing the model of another agent's Rex session or Agent Desk thread.
- **Fleet bots delegate heavy work.** An always-on bot fleet owns routing, briefs, and domain
  folders, and delegates heavy coding, research, or writing to headless coding sessions in
  detached Rex sessions and git worktrees.
- **Don't spawn background agents casually.** Each one can carry its own tool servers and
  outlive the agent that started it. Ask before a large fan-out, and make sure every agent
  you start has exited (and its child processes with it) before you finish.
- **Delegate bounded work** (a parser, a test file, one script) to a smaller model; keep design
  decisions with the orchestrating agent.
- **Cold-start handoffs go to a file.** Write durable multi-step plans with live checklists to
  `_agents/reports/<project>/EXECUTION_PLAN.md` in the shared vault, and a compact handoff brief
  (exact branch/SHAs, next step, invariants, verify commands) to `$TMPDIR/<project>-handoff.md`.
  Keep prompts short.
