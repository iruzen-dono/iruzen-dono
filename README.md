<div align="center">
  <img src="assets/header.svg?v=202701011248" alt="jules zhou — full-stack developer, AI agent tooling" width="860" />
</div>

**Full-stack developer and indie hacker** in Lomé, Togo — final year of a BSc in Artificial Intelligence & Big Data, open to international remote work.

I build software end to end — database, API, UI — and open-source tooling for AI agents in Python. Most of that tooling sits on the unglamorous half of agent reliability: hand the model the right context, then fail the build the moment that context stops being true.

**Looking for an internship.** The one-page version of this profile, written for a non-technical reader, is at [**/profil**](https://portfolio-terminal-lake.vercel.app/profil) — [CV in French](https://portfolio-terminal-lake.vercel.app/resume.pdf), [CV in English](https://portfolio-terminal-lake.vercel.app/resume-en.pdf), one A4 page each.

---

### Flagship

[**Workless**](https://github.com/iruzen-dono/workless) — a self-hosted workflow engine you can audit (Laravel 13 · Next.js 16 · Tauri 2). Most automation tells you a run failed; Workless records the exact definition it used and the step where it stopped, with its input and attempt, and replays from that step instead of the whole workflow.

**v1.5.0** — 93 API routes, 673 tests, invitations by link, a deploy note. [Releases](https://github.com/iruzen-dono/workless/releases)

### Tools for agents

| Project | The problem it solves | Install |
| :--- | :--- | :--- |
| [**project-oracle**](https://github.com/iruzen-dono/project-oracle) | Context files rot silently. Scan the repo → generate `AGENTS.md`/`CLAUDE.md` → `oracle-check` fails CI on drift → `oracle-lint` flags rules the code cannot verify. | `pip install project-oracle` |
| [**memory-vault**](https://github.com/iruzen-dono/memory-vault) | Sessions disappear into chat history. Packs them into portable `.hermes-memory` context packs. | `pip install hermes-memory-vault` |
| [**hermes-plugin-gen**](https://github.com/iruzen-dono/hermes-plugin-gen) | Writing a Hermes Agent plugin by hand. Generates a working scaffold from a description. | — |
| [**deckhand**](https://github.com/iruzen-dono/deckhand) | Slides for coding agents: editorial HTML layouts in, PDF and PNG out, one CSS file, zero dependencies. | [demo](https://iruzen-dono.github.io/deckhand/) |
| [**portfolio-terminal**](https://github.com/iruzen-dono/portfolio-terminal) | A portfolio that is not a dashboard template — 30+ commands, virtual filesystem, fr/en. | [live](https://portfolio-terminal-lake.vercel.app) |

### Products you can open

| Product | What ships | Stack |
| :--- | :--- | :--- |
| [**XEARN**](https://github.com/iruzen-dono/XEARN) | Pan-African micro-earning platform: 40+ endpoints, 99 automated tests, gamification, admin panel | NestJS 11 · Next.js 15 · Expo |

Three earlier SaaS products — freelance quoting with e-signature, rental management, trade quoting — were built end to end. Their code is private, so there is no link here rather than a dead one.

---

### Open source

<!-- oss-counts:start -->
123 pull requests to **41 external repositories, 43 merged in 14** (18 dreamcoder, 7 hermes-browser-extension, 7 neo.mjs, 1 each archify / docling / dokploy / KeycePass / mealie / Medusa / Meta Prophet / neo.mjs (agent-brain) / neo.mjs (institution) / NVIDIA / three.js) — targeted fixes in codebases I had no prior familiarity with: read the file, find the actual cause, send the smallest patch that holds.
<!-- oss-counts:end -->

**Merged** — 43 pull requests across 14 repositories

| Repository | Contributions |
| :--- | :--- |
| [**dreamcoder**](https://github.com/GoDiao/dreamcoder/pulls?q=is%3Apr+author%3Airuzen-dono) | 18 **merged** — prompt hygiene (nested reminders, background-task notices, tool names), tool-result summarisation, compaction git status, resume transcripts, provider stream handling (3 more open) |
| [**neomjs/neo**](https://github.com/neomjs/neo/pulls?q=is%3Apr+author%3Airuzen-dono) | 7 **merged** — curation window for held issues, count published when a batched update closes, button toggle state, Portal transitions, Windows npm preflight, markdown link parentheses, `Collection.shift()` return (plus 1 each in `neo-agent-brain` / `neo-agent-institution`) |
| [**hermes-browser-extension**](https://github.com/abundantbeing/hermes-browser-extension/pulls?q=is%3Apr+author%3Airuzen-dono) | 7 **merged** — multi-tab context picker, slash commands, DOM chip states, ESLint/Prettier, subagent results, model picker, LF checkout on Windows |
| [**medusajs/medusa**](https://github.com/medusajs/medusa/pull/16006) | `#16006` **merged** — admin: handle deleted stock locations in the order fulfillment section |
| [**docling**](https://github.com/docling-project/docling/pull/5652) | `#5652` **merged** — load `.docm`, `.dotx` and `.dotm` instead of failing before extraction |
| [**three.js**](https://github.com/mrdoob/three.js/pull/36013) | `#36013` **merged** — NodeBuilder: fix struct member type lookup across shader stages |
| [**Dokploy**](https://github.com/Dokploy/dokploy/pull/6402) · [**mealie**](https://github.com/mealie-recipes/mealie/pull/9519) · [**archify**](https://github.com/tt-a1i/archify/pull/1856) | 1 **merged** each — mount directory resolved from the attached service; highlighted ingredient selected on the mobile next key; facing-route straightening repeated until settled |
| [**meta/prophet**](https://github.com/facebook/prophet/pull/2784) · [**NVIDIA/auto-ontology**](https://github.com/NVIDIA/auto-ontology/pull/507) · [**keisary/KeycePass**](https://github.com/keisary/KeycePass/pull/1) | 1 **merged** each — a `cmdstanpy` floor for Windows source builds; non-ASCII chart titles kept in the CSV filename; a password-manager fix |

**In review** — 25 open pull requests in 13 repositories

| Repository | Open |
| :--- | :--- |
| [**hermes-agent**](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3Airuzen-dono) | 4 — phone-matcher addition after a closing parenthesis, display language over the skin's greeting, control frames quoted by the hosted-room router, corrupt queued admission payload |
| [**jellyfin**](https://github.com/jellyfin/jellyfin/pulls?q=is%3Apr+author%3Airuzen-dono) | 3 — refresh an existing extra, trickplay deserialization, TMDb identification with German umlaut digraphs |
| [**langflow**](https://github.com/langflow-ai/langflow/pulls?q=is%3Apr+author%3Airuzen-dono) | 3 — Ollama `/v1`-suffixed base URLs, real MIME type in `resources/list`, keep `n_messages` of history |
| [**dreamcoder**](https://github.com/GoDiao/dreamcoder/pulls?q=is%3Apr+author%3Airuzen-dono) | 3 — session-start context across CLI restarts, DreamCoder attribution, desktop follows the CLI into a mid-session worktree |
| [**aiohttp**](https://github.com/aio-libs/aiohttp/pulls?q=is%3Apr+author%3Airuzen-dono) | 2 — keep `pathlib.Path` subclasses in `web.FileResponse`; enforce `client_max_size` on the whole multipart body |
| [**spec-kit**](https://github.com/github/spec-kit/pulls?q=is%3Apr+author%3Airuzen-dono) | 2 — PowerShell agent-context discovery; relative `show_file` resolved against the project root |
| [**Dokploy**](https://github.com/Dokploy/dokploy/pulls?q=is%3Apr+author%3Airuzen-dono) | 2 — invoice subscription from `invoice.parent` on Basil endpoints; explain manual webhook setup for git sources |
| 1 each in [**appwrite**](https://github.com/appwrite/appwrite/pull/17523) · [**hoppscotch**](https://github.com/hoppscotch/hoppscotch/pull/6917) · [**excalidraw**](https://github.com/excalidraw/excalidraw/pull/13113) · [**dify**](https://github.com/langgenius/dify/pull/48790) · [**clash-verge-rev**](https://github.com/clash-verge-rev/clash-verge-rev/pull/8958) · [**agno**](https://github.com/agno-agi/agno/pull/12166) | anonymous account upgrade on a magic URL token · response body charset · grouped-arrow label coords on drag · untyped custom tool body properties · newer kernel latency results · cumulative streaming usage |

---

### GitHub

<img src="assets/stats.svg?v=202701011248" alt="Twelve-month contributions, commits, merged PRs, repositories, external PRs and PyPI downloads" width="860" />

<img src="assets/activity.svg?v=202701011248" alt="Weekly contributions over 53 weeks with current and longest streaks" width="860" />

<img src="assets/heatmap.svg?v=202701011248" alt="Contribution calendar for the last twelve months" width="860" />

<img src="assets/signals.svg?v=202701011248" alt="Commits by weekday and hour, and language split by bytes" width="860" />

<sub>Every card is generated from the GitHub and PyPI APIs by [`scripts/readme_cards.py`](scripts/readme_cards.py) and committed as SVG by a daily workflow — no third-party widget, no hosted badge service that can disappear.</sub>

---

### Background

**Experience** — independent since `2024-11`: product and tool work designed and built end to end — web applications, a self-hosted engine, open-source packages on PyPI and GitHub. Open-source contributor since `2025-06`.

**Education** — BSc Artificial Intelligence & Big Data, Ascencia Keyce Togo (2026 → present) · two-year Computer Science & Software Engineering programme, Collège de Paris Supérieur (2023 → 2025) · Baccalauréat série C, mathematics & physics (2023).

**Languages** — French (native) · English (professional: code review, documentation, upstream discussions).

**Availability** — remote, worldwide, UTC±0.

---

### Reach me

- Mail — [juleszhou01@gmail.com](mailto:juleszhou01@gmail.com)
- X — [@iruzendono](https://twitter.com/iruzendono)
- Discord `@iruzenn` · Telegram `@Am_The_CEO`
- An agent answers for me when I'm heads-down — [@Comphermes_bot](https://t.me/Comphermes_bot)

<div align="center">
  <sub>
    <a href="https://github.com/iruzen-dono?tab=repositories">All repos</a> ·
    <a href="https://portfolio-terminal-lake.vercel.app">Portfolio</a> ·
    <a href="https://portfolio-terminal-lake.vercel.app/profil">Profil</a> ·
    <a href="https://portfolio-terminal-lake.vercel.app/resume.pdf">CV</a> ·
    <a href="https://pypi.org/project/project-oracle/">PyPI</a>
  </sub>
</div>