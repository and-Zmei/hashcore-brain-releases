# Hashcore Brain — User Guide

**Hashcore Brain** is the team's memory. The app automatically collects everything that happens at work into one local base: AI-agent sessions (Claude Code, Codex, Cursor, Paseo and others), documentation, commits and Notion pages. Every document becomes a short **card** with a summary, facts and tags. You can then search the base, ask it questions in plain language and see where the docs have drifted away from reality.

Everything runs locally on your computer (macOS or Windows): the base is a single SQLite file (`~/.second_brain/brain.db`), and nothing is sent to the internet (except model calls, if you choose a cloud model). Before anything is stored or sent to a model, the text passes a sanitizer: keys, tokens and passwords are replaced with `[REDACTED]`.

> Русская версия: [ru.md](./ru.md)

---

## Contents

1. [Getting started](#getting-started)
2. [The Overview screen: cards](#the-overview-screen-cards)
3. [Search](#search)
4. [Knowledge layers: All / Team / Personal](#knowledge-layers-all--team--personal)
5. [Tasks: types and statuses](#tasks-types-and-statuses)
6. [Ask Brain: questions to the base](#ask-brain-questions-to-the-base)
7. [Knowledge graph](#knowledge-graph)
8. [Analytics and "Needs attention"](#analytics-and-needs-attention)
9. [Optimization and cleanup](#optimization-and-cleanup)
10. [Sources and MCP](#sources-and-mcp)
11. [Agent skills](#agent-skills)
12. [The team layer (team.db)](#the-team-layer-teamdb)
13. [The "who am I" profile](#the-who-am-i-profile)
14. [Projects](#projects)
15. [Settings: language, theme, start screen](#settings-language-theme-start-screen)
16. [FAQ](#faq)

---

## Getting started

**The simplest way is the ready-made app.** Open the **Releases** section of the repository on GitHub and download the build for your system:

- **macOS (Apple Silicon):** a `.dmg` file — drag `Hashcore Brain.app` into Applications.
- **Windows (x64):** an `.exe` or `.msi` installer.

There is no need to install Python, Node.js or anything else — everything is packed inside. On a new computer the app starts with an empty base; to get the team's shared knowledge right away, connect [the team layer](#the-team-layer-teamdb).

The app lives in the menu bar (macOS) or the system tray (Windows). The icon's menu has: "Needs attention: N" (jumps to the list of things to decide), open the app, Ask Brain, sync now, open the data folder, start at login, restart the backend and quit.

**For developers** — running from the Python environment on macOS:

```zsh
.venv/bin/hashcore-brain            # window + menu-bar icon
.venv/bin/hashcore-brain --setup    # install wizard: ~/Applications + autostart
```

In this mode the same interface is also available in the browser at **http://127.0.0.1:8765** (if the port is busy, the app takes a free one). There is also a terminal version — `second-brain-tui` (or the "Open TUI" button in the bottom-right corner).

Good to know:

- Closing the window does not stop the app — the service keeps running in the menu bar or tray.
- The number next to the icon is how many items wait for your decision (the same number as on the Analytics tab).
- **⌥Space** in any application opens a quick-question window to the base (in the macOS app run from the Python environment).
- Sync (collecting new material) runs by itself every 15 minutes. The **Sync** button in the top right runs it immediately with live progress.

## The Overview screen: cards

![Overview](./images/en/01-overview.webp)

The first screen is the card list. The left menu has two groups: **Knowledge base** (Overview, Knowledge graph, Wiki, Analytics, Ask Brain) and **For agents** (Skills, Sources and MCP); the project list sits below them. In a narrow window the menu shrinks to icons — the button left of the page title expands it again — and its right edge can be dragged.

The working area has three columns:

- **Left** — the cards of the current page: title, age, source. The list is paged; new cards appear on their own. Drag the list's right edge to make it wider or narrower; a double click restores the default width.
- **Center** — the selected card: summary, **facts**, questions, keywords, links to other cards and the full source text (expandable at the bottom).
- **Right** — a mini graph around the card ("3D" and "Ring" modes) and cards with shared tags.

What the card header shows:

- **Source and date** — where the card came from and when.
- **Trust 0–100** — how much the card can be trusted: documentation ≈ 90, git ≈ 70, manual notes ≈ 80, Notion ≈ 60, agent conversations ≈ 50; +10 for pinning and +10 for a human edit.
- **Pin** — a pinned card never decays with age and comes first in summaries.
- **Type and status** — on work cards from Notion and GitHub: "Task · Not started", "Story · Testing" and so on. See [Tasks: types and statuses](#tasks-types-and-statuses).

The **"+ Card"** button in the top right adds a note by hand. Editing a title or summary marks the card as "edited" — re-indexing will never overwrite your text. "Delete" moves the card to the trash (restorable in Optimization and cleanup).

## Search

The search bar at the top searches the whole base; ranking is done by the server, not the browser. While you type you see a quick list; after a pause it is refined (a precise pass with the reranker). If an exact phrase in quotes occurs in the texts, those cards rise to the top.

Operators in the search bar:

| Operator | Example | Effect |
| --- | --- | --- |
| `src:` | `src:notion` | only cards from one source |
| `age:` | `age:30d` | not older than N days |
| `len:` | `len:500` | source text at least N characters |
| `#tag` | `#mining` | only cards with this tag |
| `layer:` | `layer:team` | only the team or the personal layer |
| `status:` | `status:open` | only tasks with this status (`st:` for short) |

**⌘K** (or the "Filters ▾" button in the search field) opens the filter panel — the same with the mouse: knowledge layer, task status, decision log (ADR), projects, sources, period and tags. The bottom of the panel lists the keys and the search operators. On the Skills screen ⌘K puts the cursor into the skill search.

## Knowledge layers: All / Team / Personal

![Team layer](./images/en/10-layers.webp)

The whole base is split into two layers, and the switcher shows either of them. On Overview it sits as a separate control to the left of the search field; in Ask Brain it sits in the second row of the composer at the bottom. With one layer only there is no switcher:

- **Team** (blue dot) — what is shared by the team: documentation, Notion, repositories (Git and GitHub) and pinned decisions and rules.
- **Personal** (purple dot) — your AI sessions and notes.
- **All** — both layers together (the default).

The chosen layer is visible at a glance: an accent stripe on top and a faint tint of the header and the left menu, and the highlighted button in the search field (`ESC` resets the layer). The stats line shows the split: `SQLite: 1694 (● 758 / ● 903)` — team and personal. The search bar understands `layer:team` / `layer:personal` / `layer:all`; if nothing is found inside a layer, a "Search the whole base" button appears. Personal repositories and projects can be excluded from the team layer (`BRAIN_TEAM_EXCLUDE_SOURCES` / `BRAIN_TEAM_EXCLUDE_PROJECTS`).

The team layer can be exported to a standalone `team.db` file and given to teammates — see [The team layer (team.db)](#the-team-layer-teamdb).

## Tasks: types and statuses

![Filter panel: knowledge layer and task status](./images/en/14-filters.webp)

Brain understands that some cards are units of work: tasks, user stories, epics and releases from Notion, plus Issues and Pull Requests from GitHub. Such cards have a **type** and a **status**, parsed automatically, without a model.

- **Type**: Task, Story, Epic, Doc (a documentation article), Release, PR, Issue.
- **Status**: in progress, in review, testing, blocked, not started, done, deprecated. The original status from Notion or GitHub is shown alongside (for example "Not started", "Testing").
- **Where you see it**: in the card list — one combined badge, "Task · Not started"; in the open card — type and status separately, plus the assignee, side, approval mark and due date when they are filled in.

How to pick out tasks:

- **The Filters panel** (or ⌘K), the "Task status" section: "Open tasks" (in progress, review, testing, not started), "In progress", "Completed".
- **A search operator**: `status:open`, `status:progress`, `status:review`, `status:testing`, `status:blocked`, `status:todo`, `status:done`.

Statuses are available to agents too: an agent connected over MCP can ask the base for a project's open tasks, and Ask Brain takes the status, assignee and due date into account. Service databases in Notion (meetings, content calendar, staff) are left out of tasks.

## Ask Brain: questions to the base

![Ask Brain](./images/en/02-ask.webp)

The Ask Brain tab (**⌘J**, under **Knowledge base** in the left sidebar) is a full-width chat for plain-language questions. The model answers **only from your cards** and marks every claim with a `[1]`, `[2]` citation. Clicking a citation opens the card in the right-hand source inspector with the relevant passage highlighted. Below each answer are Copy and "Save as card" buttons, followed by the cited sources.

- **Bottom composer** — the first row holds the question input and Ask button; the second row holds the knowledge layer switcher (All / Team / Personal), active project filter, **model** selector (local or cloud; with a local model nothing leaves the computer), and account selector.
- **Conversations** — "+ New conversation" and the **"Conversations"** popover sit in the top right; an answer can be saved as a card linked to the cited sources.
- If the model is unavailable, Brain still answers — with a short extract from the best-matching cards (no generation).
- **⌥Space** from any application opens the same question window without switching to the app.

## Knowledge graph

![Knowledge graph](./images/en/03-graph.webp)

The Knowledge graph tab shows the base as a full-screen network: cards are nodes, links are edges, colors are projects. Modes and tools live in one bar under the search field:

- **3D** — a spatial graph with project clusters; rotates by itself, draggable.
- **Ring** — projects as arcs around a circle, the links between them inside it.
- **Timeline** — cards by date, one lane per project.
- **Bubbles** — every card of the base on a plane, grouped by project.

The **Freshness** slider hides old cards; the "Tag nodes" and "Neighbours" checkboxes control labels. On the right: zoom ("−", "Reset 3D", "+"), the "3D: ON" toggle, "Clusters" and the **"Recompute links by meaning"** button. Clicking a node opens the card. On Overview, the mini-graph has the same zoom tools below the canvas.

Links between cards appear several ways: explicit `[[wiki links]]` in the text, manual ones ("+ Link" in a card), semantic ones — found nightly by the model from content similarity (including cross-project bridges) — and "link in text", when one documentation page references another.

## Analytics and "Needs attention"

![Analytics](./images/en/04-analytics.webp)

The Analytics tab opens on **Overview** — a plain-words summary of the base: how many cards, what was added this week, which sources are quiet, the "To decide" block and growth by month. Sub-tabs: Overview, Needs attention, Optimization and cleanup, Agents.

![Needs attention](./images/en/05-attention.webp)

**Needs attention** is everything waiting for a human decision, in one list. It is the same number you see on the menu-bar icon and next to Analytics. Groups:

- **Docs and code disagree** — the drift radar checks recent commits and sessions against the docs and Notion every night; the **"Check now"** button runs the check right away. Items are split into "Open", "Resolved" and "Dismissed" tabs. Each open item has three buttons: "Suggest edit" (Brain drafts a fix for the document itself — a colored diff for a Markdown file applied safely in one click, or a copyable draft for a Notion page), "Document updated" (resolved) and "Not a disagreement" (false alarm).
- **Fact replacements** — a new decision contradicts an old one; "Correct", "Keep both" or "Restore previous", plus the same "Suggest edit" button for the document. The old fact is never deleted — it is closed with a date and a link to the new one.
- **Weak cards** — built without the model (it was unavailable); they finish themselves at night, or you can speed it up.
- **Outdated briefs** — the project's cards changed since the brief was built; a "Refresh" button.
- **Agent searches with no result** — what agents looked for this week and did not find: a hint at what knowledge the base is missing.
- **Decisions this week** — decisions and rules recorded by agents, for review. Any decision (and any pinned decision or rule card) can be exported to an ADR Markdown file: the "⋯" menu → export, with a preview and saving into a knowledge folder.

Any item can be dismissed in place; dismissed items can be brought back from the hidden list.

**Agents** — the log of AI agents' calls to the base: at the top, calls in the last 7 days, the number of searches, recorded decisions and rules, and skill loads over MCP; below, which tools were called, calls by day and the searches that found nothing.

## Optimization and cleanup

![Optimization and cleanup](./images/en/06-cleanup.webp)

The Optimization and cleanup sub-tab tracks the health of the base: a compact top metrics strip (tidiness score, removable count, base size with a "→ Compact" action, a "Charts ▾" toggle, and "Rescan"), a vertical category list on the left split into **Findings** and **Tools**, and a clean workspace on the right:

- **Findings:** **Fact replacements** (with a "Proposed / Replaced in 30d" toggle), **Short / empty**, **Duplicates**, **Noise (UUID / dates)**, **Old** (over 180 days, shown as "In cleanup" on Analytics Overview), **Broken or unlinked**, **Notion junk** (pages of the "junk" type are hidden from search and agent answers), **Parallel attempts** (with a "Found / Applied" toggle) and **Tag hygiene** (rare and duplicate tags). Candidate lists support bulk selection, optional "AI audit", and moving to trash.
- **Tools:** **Filter** (your own selection of cards by source, project, length and age) and **Trash** (restore deleted cards).

When the base has cards without a model summary or without vectors, the top strip shows how many and a **"Finish now"** button that ripens them right away instead of waiting for the night.

## Sources and MCP

![Sources](./images/en/07-sources.webp)

The Sources and MCP screen has three tabs: **Sources**, **Connect agents** and **Team Layer**. The Sources tab has one card per data source and a summary line above them: how many cards, how many sources work, which are silent and which are not set up. The cards are laid out in two sections:

- **Resources & notes** — what is shared by the team: documentation, Git commits, GitHub Issues & PRs, Notion, manual notes and the "Team layer" card.
- **AI agents & chats** — your sessions: Claude Code, Claude Desktop and claude.ai, Codex CLI, Cursor, ChatGPT (export), Antigravity, Orca, Paseo.

What every card shows:

- **Status** — "Working", "Quiet for N d" (nothing new for a while — maybe the agent is no longer used or the path changed), "Error", "Not set up", "Off".
- How many cards, when the latest arrived, and the source's base **trust** (adjustable).
- **"Settings…"** opens the source's settings window: folders, keys, exclusions. Changes are saved right away — there is no separate Save button.
- The **"in sync"** checkbox removes a source from the shared Sync run; "⟳ Refresh now" in the "⋯" menu pulls new material from that one source only.

Two details about sources:

- **Every documentation folder is its own source.** A file from the `hashcore-docs` folder gets the source `hashcore-docs`, one from `hashcore-strategy` gets `hashcore-strategy`, and so on; each can be filtered and disabled on its own. The umbrella name `docs` still means "all file folders", and the Sources screen keeps a single "Documentation" collector card.
- **GitHub Issues & PRs** is a separate source: issues, pull requests, reviews and comments of the chosen repositories. In "Settings…" set the repositories (`owner/repo`) and a GitHub token; unchanged threads are skipped on sync. Base trust is 75; the cards take part in search and the drift radar, and their statuses feed [tasks](#tasks-types-and-statuses).

### The Projects source: project passport

The **Projects** row is one list of repositories, each with two checkboxes: **Commits** (change history) and **Project passport**. The passport stays off until you switch it on.

- **A folder on disk:** add the repository folder to the list and tick "Project passport".
- **A folder of several repositories:** a folder that is not a repository itself but holds repositories (say, the services of one product) is read as one project: one passport for all of them and the commits of every nested repository under the name `folder/repository`. The folder's own files (an architecture overview, for example) go into the passport too.
- **A GitHub repository:** type `owner/repo` (for example `acme/site`) and tick the same box. There is no need to copy the repository to disk. It needs a GitHub token — the one already set up for the GitHub Issues & PRs source. Commits of a repository that has no local copy are not collected; only the passport is.

The passport is five cards about the project:

1. **Purpose** — from the README and the description in the build file.
2. **Rules for agents** — from `AGENTS.md`, `CLAUDE.md` and similar files.
3. **Stack** — dependencies and versions from build files, language shares.
4. **Structure and how to run** — folders and run commands.
5. **State** — the version, a version tag, the date of the last commit (commits over 30 days are counted only for folders on disk). For a folder on disk the tag is the newest by date; for a GitHub repository it is the first tag GitHub returns, which is not necessarily the newest.

A section with no source files gets no card.

Limits: at most 12,000 characters are taken from one file and 24,000 into one card; the folder tree is 200 lines; at most 8 build files; at most 30 GitHub requests per repository per pass. Every pass starts reading from the same first files, so sections that did not fit into those 30 requests stay incomplete.

How cards are refreshed: a card is rebuilt only when the files it is made from have changed, so a repeated sync with no edits does nothing and does not call the model. If a file is deleted, the box is unticked or the repository is removed from the list, its cards disappear on the next sync. If a file merely could not be read (a network failure, the GitHub limit), the card stays.

A card that names files the repository does not have lands in the **Passport: broken links** group of the "Needs attention" tab.

The passport is shared with the team only when you select it on the Team tab.

### Project wiki: a module map and cards about how the code is built

The passport answers "what is this project". The wiki answers a different question: "what is it made of and what does each part do". An agent starting a task does not walk the repository itself but reads the ready card of the part it needs.

![Project wiki](./images/en/15-wiki.webp)

**How to switch it on.** In the Projects row, an entry with a folder on disk has a third checkbox, **Wiki**. The three checkboxes (Commits, Project passport, Wiki) are independent: switch on any of them. A GitHub entry (`owner/repo`) is built too: Brain downloads the archive of the latest commit of the default branch once, reads it from a temporary folder and deletes the folder after the build. It needs a GitHub token (the one the passport uses); a public repository is read without one, but the anonymous limit is small. A repository over 200 MB (set by `WIKI_GITHUB_MAX_MB`) is refused: build its wiki from a local folder. A folder of several repositories is built as one project.

If the list has two folders with the same name (say `/one/api` and `/two/api`), the wiki is built for the first only; the second shows "такое имя папки уже есть" (the folder name is already used), as the passport does.

**How to build it.** A **Build wiki…** button appears under the entry. The dialog first shows an estimate made without any model call ("Estimating…" while it is computed; for GitHub "Downloading the repository archive from GitHub…", because the estimate downloads the archive the build then reuses).: how many files, modules, model calls and characters. Press **Build**: until you do, no model is called. The build goes in steps: first the module map, then one card per module, last the project overview. You can press Stop; the cards already made stay. While it runs you can close the dialog: progress shows in a **Wiki** card at the bottom right, next to where synchronisation is shown, with the project name, the card number, the seconds and a Stop button. When the build ends, the card shows the result until you close it. Click its text to open the build dialog. If the model fails three times in a row, the build stops by itself and the dialog shows why.

**If a build did not finish.** After a stop or failed cards the button reads **Complete wiki (N)**, N being the cards still missing; it writes only those.

**If everything is built.** The button reads **Wiki is built** and still works: it opens the dialog where "Plan the modules again" asks the model to cut the project into modules afresh. You rarely need it.

**Big modules.** When a module is far too large for one card (much more code than the model reads at once), Brain splits it into parts by sub-folders. Each part gets its own card, and the module keeps a summary card written from its own files and the overviews of its parts. The estimate in the dialog counts these cards up front: "cards: up to N". The summary is rebuilt only when the overview of one of its parts changed. The Projects row counts parts as modules.

**What you get.** A module map: every module has a name, the paths that belong to it and its links to neighbours. Each module gets a card of five sections: Overview, Architecture, Code rules, Running and specifics, Stack, plus the questions it answers and keywords. A separate Overview card describes the whole project. After each section come the sources: a file and line numbers. The program checks that the file exists and that the model was really shown those lines; a wrong source, or a section with no sources at all, goes to "Needs attention".

**What the model reads.** The whole code cannot be read, so each module gets a character budget: first a short listing of all the module's files (path, size, first comment, names), then the full text of the main files: the files a program starts from (such as `main.py` or `index.js`) and the files its neighbours import most. What did not fit is named in the model's input, so it does not write about it with confidence. Some files never reach the model: names starting with a dot (such as `.env`) key files (`*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa`, `id_ed25519`), and data or config files with `secret`, `credential` or `token` in the name (such as `secrets.json` or `api_token.txt`); code and documents with those words in the name are read. From the root of a folder of several repositories only documents (`*.md`, README) and build files (`package.json`, `pyproject.toml`, `Makefile`, `docker-compose.yml` and the like) are read. Default limits: 12 modules per repository, 20 per folder of several repositories, 60,000 characters per module.

**How it is refreshed.** A card is rebuilt only when the files of its module have changed. Pressing the button again with no code changes calls the model zero times. A model is called only by a button press; the one exception is the wiki auto-update, off by default (see below). A sync itself never calls a model and never downloads a GitHub archive (a GitHub wiki finds stale cards from a list of files with their hashes; when the list cannot be had the row says "could not check GitHub for changes" and the marks stay as they were): after a pass over commits or the passport it only marks the cards whose files changed. In Sources the entry shows "wiki: N modules · stale M" and the button becomes **Update wiki (M)**; the dialog says how many cards will be rebuilt and how many model calls that takes. New files outside every module show as "files not covered: N"; plan the modules again to take them in. If you untick Wiki or remove the entry from the list, the wiki of that entry is deleted at the next sync.

**Your own module map: the file `.brain/wiki_plan.yaml`.** If the model split the project into modules badly, put a file `.brain/wiki_plan.yaml` in the root of the repository (or of the folder of repositories). Brain takes the map from it and does not ask the model. Example:

```yaml
modules:
  - key: api                      # short name: latin letters, digits, dashes
    title: Public API
    scope: [pulse-api/]           # folders (with a trailing slash) and files
    brief: What the card should explain  # up to 1,200 characters
    parent: backend               # optional: the key of another module in the file
exclude:                          # optional: what the wiki does not see at all
  - "**/generated/**"
  - docs/legacy/
notes: |                          # optional, up to 2,000 characters: goes into every model request
  The permissions service is spelled "permision" (a typo) — this is not a card error.
```

A repository is read from its latest commit, so commit the file. A folder of several repositories is read from disk. The keys `overview`, `links` and `topic-…` are taken. The key, title, brief, `parent`, `notes`, every scope entry and every `exclude` entry must be real strings; anything else (a number, `on`, `yes`, a list) is not used and the dialog says so. YAML anchors and aliases (`&a`, `*a`) are not supported and such a file is refused. A file may have at most 200 modules, 50 scope entries per module and 200 `exclude` entries.

**How `exclude` is read** (the same as `.gitignore`): an entry without a slash (`*.min.js`, `generated`) matches at any depth; an entry with a slash (`docs/legacy/`, `src/*.py`) is counted from the root; a trailing slash means a folder and everything in it; `**` crosses folders, `*` and `?` do not; backslashes are read as forward slashes.

**Typos in paths.** If the new file lacks a module that already has a card (or none of its scope entries is found), the dialog says before you press Build: "These cards will be deleted: …" (pinned ones are marked). If the paths of more than half of the modules are not found, the file counts as broken: "no more than half of the modules were found in the map file: check the paths". Brain cuts a heavy module into parts by itself; add `split: false` to a module to stop that. The build dialog shows "The module map comes from the file" and a list of small problems, for example "module api: scope pulse-apii/ not found". The button "Download the map as a file" works even without your own file: it gives the stored map in this format.

**If the file changes, disappears or breaks.** Changed: the next build reads it again and rewrites only the cards of changed modules (all of them if `notes` changed) and the overview; a sync only writes "the map file changed" and the button becomes "Update the wiki…". Gone: the previous map stays and nothing is deleted; "Plan the modules again" then asks the model again. Broken: the build does not start and changes nothing, and the dialog says what is wrong.

**Pin and edit a card.** In the wiki reader a card has the buttons **“Pin”** and **“Edit”**. A build never rewrites a pinned card: not a normal one, not “Update”, not “Rebuild all cards”. It can still be marked “stale” when the module's files change, but the “Update wiki” button does not count it, and no model call is made for it. “Edit” opens the card text in a field; “Save” stores it in place of the old one and pins the card so the edit is not lost. The text needs a “## Обзор” section with text. Keys and passwords in the text are removed. Links to files are checked for the file's existence; line numbers are not checked. Press “Pinned” again to unpin; the app warns that the next build may rewrite your edit. If a new module map drops the module of a pinned card, the card is deleted and the result of the build says so. While this wiki is being built, pinning and editing are refused.

**How an agent reads it.** At the start of a session the agent sees the table of contents of the wiki and takes a module card by name or by the path of a file (the `get_project_wiki` tool). The card comes with its parts and with "Decisions and history": decisions and sessions of the project that mention the module's files. The answer always says whether the card is stale; if it is, the agent checks the code.

**The long page of a module.** A module (and a part of one) has two tabs in the reader: Card and Page. There is no page by default: it is written only when you press **Write the page** (one call to the model, about a minute; the model is named beside the button). A page has six sections: Purpose, How it is built, Data flows, How to change it, Pitfalls, Not established; every fact carries its sources in the same line and wrong ones show under the text. The page turns stale when the card is rewritten ("stale: the card changed"); a normal build does not touch it. **Rewrite** writes it again, **Delete the page** removes it (press twice). If the module's files changed, update the wiki first. A page is not a card: search does not find it and it does not travel in the team base. An agent gets it with `get_project_wiki(project, module=…, page=True)`.

**The wiki in the team base.** If the team rules tick the source Project wiki, the module map and the cards go into `team.db`, and a teammate's agent reads them with the same `get_project_wiki`. The answer says that it is the team base and gives the build date: "as of <date>" instead of "fresh", because a teammate cannot check the files. The folder path of your computer does not travel: the wiki is stored under the folder name. If two wikis share a folder name, the newer one goes. When a teammate has no wiki of their own for the project, the start-of-session index shows the team table of contents marked "(team.db)".

**Links between services.** A folder of several repositories gets one more card, "Links between services": who calls whom, shared libraries, data. It is one extra call to the model. It is written from build files and interface descriptions, and the program checks its source references. It is rebuilt when a file it was written from changed (build files, interface descriptions, settings that name neighbouring services) or the overview of any module changed, so the Update dialog counts one more call with a changed module. What the evidence did not establish is written in its section "Не установлено" (not established).

**Topic cards.** The build dialog has a tick "Topic cards: build, configuration, dependencies, errors (+4 model calls)". With it, four cards are written for the whole repository (for a folder of several, grouped by repository): "Сборка и запуск" (build and run), "Конфигурация" (configuration), "Зависимости" (dependencies) and "Обработка ошибок" (error handling), one model call each. They are written from build files, settings, manifests, CI files (`.github/workflows` and `.gitlab-ci.yml` too) and from lines of code that read the environment or handle errors; a real `.env` file is never read. The program checks the source references, and what the evidence did not establish is written in the section "Не установлено" (not established). A card with no evidence (say, a project with no error-handling code) is not written, and the build result says so. A card goes stale when a file it was written from changes; the next build rewrites only those. Untick it and the topic cards are removed at the next build (pinned ones are named in the result). In the wiki tree they sit under the label "Topics". `WIKI_TOPIC_FILES` (40) sets the files per card.

**Where to look.** Wiki cards live in the base as ordinary cards with the source "Project wiki" (trust 80) and are found by search, for you and for agents, a search within a project included. They have no card of their own on the Sources screen: they are counted in the Projects row. "Needs attention" has two groups: **Wiki: stale** (files of the module changed since the build) and **Passport: broken references**, which also takes wiki cards with wrong sources.

**Auto-update of stale cards (optional).** By default a model is called only when you press a button. In Settings → Jobs and schedule → Project wiki you can tick **Update stale cards after a sync**: after a sync Brain then rewrites the cards whose files changed, and the overview when something it is written from changed. At most **Calls per day** (default 10, from 1 to 200; a day is the local calendar day, counted over all wikis together, and a restart does not reset the count); the wiki that went stale earlier goes first. The auto-update never plans the module map again, never rebuilds fresh cards, never touches pinned ones, never writes long pages, never deletes cards and never writes cards that were not built yet (your button builds them). Any change of `.brain/wiki_plan.yaml` waits for your button: that wiki is skipped ("the map in the file changed: a manual build is needed"), and so is a wiki whose map file cannot be parsed. It works in the hours the cloud is allowed for the job Project wiki and does not put the local model in the cloud's place; three failures in a row stop it. Its progress shows in the **Wiki · auto-update** card at the bottom right with a Stop button; while it runs a manual build answers "wiki auto-update is running". The project row shows "auto-update: on" and, when the day's limit is used up and stale cards remain, "today's auto-update limit is used up". Every call is recorded in the cloud usage.

**Which model.** In Settings the job **Project wiki** can have its own model; until it is chosen, it uses the same one as the job "Project briefs".

**Measurement (3 December 2026).** The wiki was built on a copy of the owner's base for the "Second brain" repository with claude-sonnet:

- 11 modules plus the overview: 12 cards;
- 13 model calls (the estimate said 14);
- 663,655 characters sent to the model, 82,965 received;
- 373 seconds, about 6 minutes;
- a second build with no changes: 0 calls, 12 cards unchanged;
- cards that failed: 0;
- wrong sources: 0 (354 source references in 11 cards);
- files outside every module: 2 of 432.

The same day the owner read three cards of that build (the overview, storage and search, model routing) and found it easier to find one's way by them than by the passport. Stage 1 is accepted.

**Settings for those who need them.** The limits and the list of entries live in the settings file: `WIKI_MAX_MODULES`, `WIKI_MAX_MODULES_GROUP`, `WIKI_MODULE_CHARS`, `WIKI_REPOS` (the Wiki checkbox writes it for you).

![Connect agents](./images/en/08-agents.webp)

The **Connect agents** sub-tab — how to give AI agents access to the base:

- **Connect over MCP** — a ready command or config snippet for every client (Claude Code, Claude Desktop, Cursor, Codex, Antigravity, Orca, Paseo). A green line means Brain is already in that client's config. Once connected, the agent searches the base itself ("how did we do this?", "why was it decided?"), looks up a project's open tasks and records decisions.
- **Memory at session start** — a hook for Claude Code (and a paragraph for other agents' `AGENTS.md`): at the start of every session the agent gets a project summary — rules, decisions in force, active tasks, the last 14 days of work. "What the agent sees" previews it.
- **Profile "who am I"** — a summary about you for a new agent, see [below](#the-who-am-i-profile).

The app only reads agent configs and never changes them itself — you run every command by hand.

## Agent skills

![Skills](./images/en/12-skills.webp)

The **Skills** screen lives under **For agents** in the left sidebar and collects built-in, team, project and local agent skills (`SKILL.md`) served to MCP clients via the `io.modelcontextprotocol/skills` extension.

- **Catalog and Analytics:** switched in a single header bar alongside search, the **"Filters ▾"** dropdown, source toggles, disk export, and the **"⋯"** menu (translate descriptions, archive, guide).
- **Skill inspector:** on the right of the Catalog — the "Expose" (over MCP) and "In team.db" (whether the skill goes into the team base) checkboxes, the skill's files as tabs, "Preview", "Code" and edit (✎) modes, and a "Copy" button. It also shows quality warnings, which same-named skill this one overrides, and 30-day usage counts (MCP loads and detected agent sessions).
- **Skill analytics:** active skills, trigger overlaps (pairs of skills competing for the same agent request), quality checks (over or near the MCP size limit, hidden secrets) and 30-day popularity.
- **The left menu on this screen** lists skill categories and skill sources (Team & folders, Projects, From computer, Built-in); the checkbox next to a category exposes or hides the whole category. The skill list's right edge can be dragged, as on Overview.
- **Localized agent descriptions:** MCP responses can serve translated descriptions without altering the underlying `SKILL.md` files on disk.
- **Reversible archive:** unneeded skills can be moved to `~/.second_brain/skills-archive/` from the "⋯" menu and restored later.

## The team layer (team.db)

![Team layer](./images/en/13-team-db.webp)

The team layer is how you share common knowledge with teammates without giving away personal sessions. Everything lives on the **Sources and MCP → Team Layer** tab (the "Settings…" button on the "Team layer" card in "Resources & notes" leads there too). At the top of the tab: a two-mode switch and a "How it works" button.

**"Member (connect)" mode — get the team's base.**

- **From a GitHub Release.** Set the repository (`owner/repo`, or simply a link to it) and the release tag (`team-db-latest` by default). The access token comes from `gh auth login`, or you can paste and save one right here. "Pull & attach" fetches the snapshot in one click with a checksum check; the "Auto-update in background" checkbox keeps it fresh.
- **From a file — no GitHub, no tokens.** If a teammate sent you a ready file, press "Import team.db…" and pick `team.db` or `team.db.gz`: the app copies it into the data folder and connects it.

**"Curator (build & publish)" mode — share your base with the team.** For the primary computer with the full base. The "Snapshot preview" line shows right away how many cards, facts, briefs, projects and skills go into the snapshot and how many are left out. Below are four blocks:

1. **Data sources** — every documentation folder and every connector is ticked separately ("Work sources only (docs, Notion, code)" and "Uncheck all" buttons).
2. **Projects** — which projects go into the snapshot.
3. **Team skills** — skill categories or single skills, plus whether to include full texts and search vectors.
4. **GitHub publishing & schedule** — the repository and auto-publishing; the release is updated only when the snapshot changed.

Buttons: "Save rules", "Build team.db file" (just save a file and hand it over any way you like) and "Publish to GitHub" (a compressed snapshot to a private GitHub Release). Personal sessions never go into the snapshot.

Once connected, Brain reads two layers at once — your personal one and the shared team one: in search, in Ask Brain and in answers to agents over MCP. The team's project structure arrives with the base and is merged into your projects without overwriting anything. Cards from the team snapshot are marked and read-only. When the rules tick Project wiki, the snapshot also carries the project wiki (module map and cards), read by a teammate's agent through `get_project_wiki`; the path to your folder is not included.

## The "who am I" profile

![Profile "who am I"](./images/en/11-profile.webp)

A block at the bottom of the Sources and MCP → Connect agents tab, below the MCP setup and the session-start memory. It is a general summary about you: an "About me" field (edited right here), your rules and active projects with their latest work. The summary is built from the base without a model (up to 6,000 characters). What it is for:

- the **"Copy for a new agent"** button — a quick way to carry your context into a new account or a new agent;
- an agent working in a folder not tied to any project gets this profile at session start instead of a project summary;
- "What the agent sees" previews the final text.

## Projects

Cards are assigned to projects automatically — by paths, repositories and keywords. The sidebar lists the projects with card counts; clicking one filters everything (list, search, graph, Ask Brain).

The gear next to "Projects" opens the manager: create a project, set its color and auto-assignment rules (paths, repositories, keywords) and re-apply them to the whole base. To assign a card by hand, use the "+ Project ▾" button in the card itself. Everything is stored in `~/.second_brain/projects.json`.

## Settings: language, theme, start screen

![Settings](./images/en/09-settings.webp)

The gear in the top right → Settings:

The first section is **Interface and graph**:

- **Color theme** — Grey-green (Sage), Cobalt, Graphite.
- **Interface language** — Russian or English. Only the interface is translated; cards, model answers and project names stay as they are.
- **Start screen** — what opens on launch. "Automatic" = Analytics when something waits for you, otherwise Overview.
- **Card list density and inspector font size** — more compact or larger.
- **Graph and tag settings** — colored tags and sources, tag nodes on the 3D graph, dimming unrelated nodes when a card is selected.
- **Kept between launches:** these settings, panel widths and the chosen tabs; the window opens at the size and place where you closed it.

The other sections on the left: Company and Brain (company name and description — used in model prompts), Projects and rules, Models (connections: the model server on this Mac, Claude accounts, Gemini), Jobs and schedule (how often to check the sources, which model does each job and in which hours, how cards are made, search), Integrations and system (Notion key, folders, backups) and About (version and changelog).

## FAQ

**A source is "quiet for N days" — is that an error?**
No, it means "nothing new for a while". If the agent hasn't been used lately, that's normal. If it has, open "Configure" and check the data path.

**Search says it fell back to word search (fts_fallback)?**
The vector server didn't answer within 2 seconds, so Brain answered with plain word search. Once in a while — harmless; constantly — check that the model server is running (Settings → Models → On this Mac).

**Cards are "weak" or missing vectors?**
The model was unavailable during sync. They finish themselves at night; "Finish now" in Optimization and cleanup does it immediately.

**I edited a card — will re-indexing overwrite it?**
No. A human edit marks the card as "edited", and re-indexing keeps your title, summary and keywords.

**Can I trust Ask Brain answers?**
Every claim carries a citation to a card — one click to verify. A claim without a citation is a reason to check the source list under the answer.

**Can an agent delete my cards?**
No. Over MCP an agent can change or retract only its own notes (and even those go to the trash, with version history). Cards from sources are untouchable for agents.

**How do I share the base with a teammate without giving away personal sessions?**
Through the team layer: Sources and MCP → Team Layer. In "Curator (build & publish)" mode you press "Publish to GitHub" or "Build team.db file"; the teammate, in "Member (connect)" mode, presses "Pull & attach" or "Import team.db…". The snapshot carries only documentation, Notion, repositories, pinned decisions and the project structure — none of your agent conversations.

**How do I install Brain for a teammate, or on Windows?**
Download an installer from the Releases section on GitHub: `.dmg` for macOS, `.exe` or `.msi` for Windows. Python and Node.js are not needed. After the first launch the base is empty — connect the team layer and the shared knowledge appears at once, with no re-indexing.

**Where is the data, and how do I back it up?**
The base is `~/.second_brain/brain.db`. Backups are taken automatically every day (the last 7 are kept) and manually: Settings → Integrations and system → Backups.
