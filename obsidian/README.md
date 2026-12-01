# Obsidian

My Obsidian setup: two git-backed vaults, one that doubles as shared memory for AI agents and one for deep work knowledge, the app settings I use, and the skills agents use to work in them. The rules agents follow are in `rules/obsidian.md`.

## How my two vaults work

I keep two vaults because they answer different questions. The life vault holds everything I study, read and plan, my daily notes, and the memory every agent loads before it touches anything. It is organized by area of life, with numbered top folders and a map of content for each. The work vault holds security knowledge, and there the question is always what a thing is: a technology, a technique under its MITRE tactic, a tool, a concept. Notes start inside the project that produced them and graduate into those type folders once they stand on their own. Mixing the two would bury a reading note under Kerberos write-ups, and the work vault has rules of its own about course material and client data.

Agents work in both, and the main lesson of running a dozen of them against one vault is that their output has to live apart from mine. Each vault has a root `AGENTS.md` that every agent reads first. The life vault has an `_agents/` folder that is theirs: run reports, audits, queues, learning logs, raw research, transcripts, build scripts and the generated daily brief all go there, and Obsidian hides it from search and the graph. What I read stays in the numbered folders as short, linted notes with the same five frontmatter fields, so the vault still reads like something I wrote. When an agent finds something worth my time, it writes a short note in the right place and links into `_agents/` for the detail.

Git holds it all together. Every agent commits its own files the moment it finishes an edit, takes a lock folder so two writers never collide, and pushes right away. A pre-commit hook scans every commit for secrets and oversized files, and a small evening job pushes anything that was committed but missed, and tells me when something is stuck. If an agent ever wrecks a note, the history is one revert away.

## What's here

| Path | What it is |
|---|---|
| `vault-starter/` | The life vault: `AGENTS.md`, `0_MEMORY/` memory files, the `_agents/` workspace, numbered folders, templates, the pre-commit hook and lint config. |
| `work-vault-starter/` | The work vault: type folders (technology, technique by MITRE tactic, research, tool, concept, prompts, projects), its `AGENTS.md`, templates, hook and lint config. |
| `scripts/` | `vault-daily-push`, the evening push backstop, with launchd and systemd schedules. |
| `config/.obsidian/` | App settings: appearance (`Atom` theme), core plugins, hotkeys, daily notes, templates, CSS snippets, core community plugin list, and sanitized `plugins/*/data.json` configs for Git, Linter, Homepage, Calendar, and Templater. |
| `../skills/obsidian-*`, `../skills/build-study-guide` | Agent skills for working in a vault. |

`./setup.sh --only obsidian --vault <folder>` installs the skills, creates the life vault (or adds the missing pieces to an existing one, never overwriting a note) and copies the settings. Add `--work-vault <folder>` for the work vault, and `--skills-dir ~/.agents/skills` if you use Codex or Antigravity. In a vault that is already a git repo it offers to turn on the pre-commit hook.

## Community plugins

`config/.obsidian/community-plugins.json` includes only the lean core set, and `config/.obsidian/plugins/*/data.json` ships sanitized working settings for the five plugins that need configuration (Obsidian Git rebase/autostash, Linter lint-on-save, Homepage opening `Home.md`, Calendar, and Templater). Plugin code itself isn't bundled here, so Obsidian installs the current release from each author.

### Core (included in `community-plugins.json`)

| Plugin | What it does | Config included |
|---|---|---|
| Obsidian Git | Commits and syncs on a timer while the app is open; agents commit their own edits. | Yes (`plugins/obsidian-git/data.json`) |
| Linter | Keeps frontmatter and formatting consistent on save. | Yes (`plugins/obsidian-linter/data.json`) |
| Templater | Runs the templates in `_obsidian/templates`. | Yes (`plugins/templater-obsidian/data.json`) |
| Homepage | Opens `Home.md` on launch. | Yes (`plugins/homepage/data.json`) |
| Calendar | Jumps to daily notes. | Yes (`plugins/calendar/data.json`) |
| Tag Wrangler | Renames and merges tags. | Defaults |
| Recent Files | Quick sidebar for recently opened notes (history is never shared). | Defaults |
| Settings Search | Fast search across Obsidian settings. | Defaults |
| URL into selection | Turns selected text into a link when pasting a URL. | Defaults |

### Optional (drop-in if you want them)

| Plugin | When to add it |
|---|---|
| Text Format | Extra text casing and whitespace helpers. |
| Pandoc / Print | Exporting notes to PDF or Word from the Obsidian GUI. |
| Bible Reference | Scripture lookups in study notes. |

Install the official [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) for agents (Obsidian markdown, Bases, JSON Canvas, the CLI, Defuddle). They are not bundled here, so you get the current release:

```bash
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

For Codex, Antigravity (AGY), and other agents:

```bash
npx skills add https://github.com/obsidianmd/obsidian-skills
```

For headless sync or publish on servers and CI without the desktop app, use Obsidian Headless (`ob`).

`config/.obsidian/app.json` already sets `useMarkdownLinks: false` (`[[Wikilinks]]`) and `userIgnoreFilters: ["_agents/", "_obsidian/"]`, and `core-plugins.json` enables Properties.

## Fonts

`snippets/helton-fonts.css` loads Atkinson Hyperlegible Next from Google Fonts and expects
JetBrainsMono Nerd Font installed locally for code.

Some snippets are adapted from other authors (named in each file's header comment) and stay under their original licenses.
