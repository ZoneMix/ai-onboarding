---
name: agent-text-to-code
description: "Use when asked to audit, slim or prove the value of a repo's agent-facing text (AGENTS.md, CLAUDE.md, skills, cursor rules, spec docs), or to replace instructions with code, types, lints and tests."
---

# Agent text to code

Unstructured text in a repo is a liability. Agents read it every session, it rots, and it can
make them worse. Move every rule a machine can check into code, types, lints or tests, delete
the prose it replaces, then run an eval to keep only the text that measurably helps.

Source: @poteto's post "here's a prompt you can try" (x.com/poteto/status/2128595523787431957),
a reply to the post "increasingly feel like most if not all of the unstructured text you have
in your codebase is a liability ... much better to make it obvious in code so no text is
needed". The prompt below is quoted exactly.

## When to use it

- A repo's `AGENTS.md`, rules or skills have grown long, or agents keep breaking a rule anyway.
- Before adding a new instruction: check whether a lint, type or test can carry it instead.
- Not for prose-only repos (notes vaults, writing). With no code or tests there is little to
  encode and no objective rubric; run `instruction-audit` there instead.

## The prompt

> Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.
>
> 1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
>    - Restates code or types (delete)
>    - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
>    - Irreducible judgment call (candidate to keep, only if concise)
>
> 2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.
>
> 3. Run a blinded ablation eval before keeping any remaining instructions/skills:
>    - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
>    - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
>    - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
>      - A: full current instructions/skills
>      - B: domain-only instructions
>      - C: minimal root instructions only (0 skills/extra docs)
>    - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
>    - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.
>
> 4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.

## Procedure

Work on a branch (`agent-text-to-code/<date>`) in a worktree. One repo per run.

1. **Inventory.** Run `scripts/inventory.sh <repo>` (add `--summary` for one line). It lists
   tracked agent-facing files by kind, lines and bytes, largest first, plus code and test
   file counts. Add anything it misses (nested docs, user-level files the repo depends on).
2. **Classify every claim.** One row per rule or statement, with `file:line`:

   | Class | Action |
   |---|---|
   | RESTATES | Restates code, types, config or a command's `--help`. Delete. |
   | ENFORCEABLE | A linter, compiler or type check, typed API, test, hook or script can catch it. Encode, then delete the prose. |
   | JUDGMENT | Irreducible judgment a check cannot catch. Keep only if short, with one example of the failure it prevents. |
   | STALE | Wrong today. Fix the code or delete the line; say which. |

   Spell the class out in every row; never rely on color or icons.
3. **Encode first, then delete.** For each ENFORCEABLE row, add the check, show it failing on a
   violation and passing on the current tree, wire it into the existing test or CI entry
   point, then delete the prose. Leave at most a one-line pointer (`Enforced by <check>`) when
   an agent needs to know the check exists. One commit per rule or small group, each green.
4. **Shrink the root file.** `AGENTS.md` keeps only setup commands, the verify command and the
   JUDGMENT rows. Everything else goes or moves behind a pointer.
5. **Prove the rest earns its place.** Run the step 3 ablation from the prompt. Write the task,
   rubric and prune rule to `.scratch/agent-text-eval/plan.md` and commit it before the first
   run. A run needs fresh agents, three per condition, and a judge on a different model from
   the runners. Delete what fails the rule. If you cannot meet those conditions, stop after
   step 4 and report the eval as not run; don't substitute a smaller eval and call it proof.
6. **Feed failures back as checks.** A failure mode seen in two or more replicates becomes a
   test or lint, not a sentence.

## Guardrails

- Never run this on employer or client code without that owner's OK.
- Branch per repo; never on `main`. The repo's own tests, lints and hooks pass on every commit;
  never skip hooks.
- Deleting prose is the goal, but never delete a rule the owner wrote unless a check now
  enforces it or the eval says it doesn't help. List every deleted rule in the report.
- Keep secrets, hosts and personal data out of new tests and fixtures.

## Report

- Inventory before and after: files, lines, bytes.
- The claim table with class and action per row.
- Checks added: name, what it enforces, the command that runs it, and proof it fails on a violation.
- Eval scorecard per condition (median and spread), the prune rule, files never opened, and
  where text helped or hurt. Or "eval not run" and why.
- Branch, commits, and anything left for the owner to decide.
