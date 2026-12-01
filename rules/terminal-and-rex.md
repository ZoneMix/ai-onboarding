# Terminal and Rex

Agents run terminal sessions in **Rex** (`rex`) inside kitty, replacing `tmux` and `herdr`. Never use Terminal.app for agent work.

- **Read the live skill before driving Rex:** install or refresh the bundled Rex skill with `rex skill setup`, or read `rex __internal skill --feature-session-naming=false` (`rex skill show`).
- **Vocabulary:** Rex uses **sessions**, **windows** (tabs), and **blocks** (panes).
- **Target explicitly with `$REX_BLOCK`:** pass `-s "$REX_BLOCK"` when creating windows, splitting panes, capturing output, or sending input (`rex window new`, `rex split`, `rex capture`, `rex send`) so commands never land in the human's focused tab.
- **Interactive secrets open a fresh tab for the human:** any command needing a hardware token PIN, passphrase, or 2FA opens in a new window (`rex new --window NAME`) inside a Rex session you started, focused for the human. Never reuse an existing tab or a human-owned session, and never type, read, or log the secret.
- **Strict non-interference:** never send input to, rename, close, focus, or stop a Rex session or block you did not start.
- **Clean up throwaway sessions:** test in dedicated throwaway Rex sessions and folders, and close them when done.
- **No broad `pkill`:** kill only specific PIDs you started, or stop a job cleanly through its own tool.
