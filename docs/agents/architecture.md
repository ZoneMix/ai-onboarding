# Architecture and Maintainer Rules (Agent Reference)

- `rules/` is the canonical source for behavioral rules; `templates/global-CLAUDE.md` condenses it. Keep both updated together.
- Every Claude Code hook under `claude/hooks/` fails closed on unparseable JSON and gets a matching regression case in `claude/hooks/test-hooks.sh`.
- All shell scripts stay compatible with macOS bash 3.2 and must pass `shellcheck -x`.
- Keep this public repository generic: zero secrets, internal hostnames, IPs, private domains, or personal identifiers.
- Run before committing:
  - `./scripts/install-hooks.sh --test-only`
  - `shellcheck -x setup.sh scripts/*.sh scripts/lib/*.sh`
  - `gitleaks dir .`
