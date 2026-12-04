# CAD UI — Command & Agent Dashboard

CAD UI is a local web dashboard for browsing project files, searching Markdown documents, tracking deadlines, and finding the Claude Code agents and skills configured in a workspace.

*English interface preview with sample documents. SQLite FTS5 finds two matches for `inventory` and highlights the matching text.*

<img width="1280" height="632" alt="cad-ui-home-en" src="https://github.com/user-attachments/assets/166bc29c-d505-4489-ae51-94548165b713" />

## Getting started

Install Python 3.11 or later with `pip`. Clone the repository and open its directory.

```sh
git clone https://github.com/Joshimore/cad-ui.git
cd cad-ui
```

### Windows

```powershell
.\start.bat
```

The launcher creates a virtual environment and installs the dependencies on the first run.

### macOS and Linux

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python run_ui.py
```

Open [http://127.0.0.1:8145](http://127.0.0.1:8145). The repository folder is the default workspace. To open another folder, pass its path as the first argument to `run_ui.py`. Use `--port` for an alternate port or `--no-browser` to start without opening a browser.

For workspace configuration and first-run setup, see [the detailed setup guide](INSTRUCTION.md) in Russian.

## Features

- **Dashboard and projects.** See workspace counts, recently updated files, and upcoming deadlines. Projects in `Working directory/` have tasks, due dates, statuses, and colors. Archiving moves a project into `_archive/`. Permanent deletion requires two confirmations.
- **Documents and search.** Browse the file tree, preview Markdown with tables, code, images, and relative links, and search with SQLite FTS5. Narrow results with tags and filters. Reopen recently edited files or save them to Favorites.
- **Knowledge base.** Browse notes with software versions and confidence levels from L0 to L5, and filter by confidence level.
- **Graph.** Explore links between documents, agents, and skills. The graph follows Markdown links, wiki links, and agent-to-skill references.
- **Claude Code tools.** The registry discovers agents in `.claude/agents/` and skills in `.claude/skills/`. The `cvd-docs` agent and document skills provide templates for PDF, Word, PowerPoint, and Excel files. The Windows `>_ Claude` button opens a terminal in the workspace when Claude Code is installed. See [the Claude Code guide](CLAUDE.md) for configuration.

<img width="1280" height="432" alt="cad-ui-search-en" src="https://github.com/user-attachments/assets/6c23b0ef-c500-4013-81ac-5353f84d1acb" />

## Local operation

The dashboard listens on `127.0.0.1`. Browsing and searching use a local workspace and require no cloud account or API key. The optional [Discord status skill](.claude/skills/status/SETUP.md) can post status updates and task reports through a webhook when configured and run from the terminal.

## Project status

`v0.1.0` covers the core workspace, search, project tracking, knowledge base, graph, and Claude Code registry. A session log and report viewer are planned.
