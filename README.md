<p align="center"><img src="assets/logo-mark.svg" width="72" alt=""></p>

<h1 align="center">praxis</h1>

<p align="center">A personal study platform where an AI builds your roadmap, writes your exercises, grades them and schedules your reviews.</p>

---

praxis is focused on **programming and mathematics**.

From the Greek *praxis*, "practice". You describe what you want to learn, and praxis turns it into a roadmap of concepts that you master by doing: exercises, code, diagrams and real hands-on labs. Each concept comes back for spaced repetition, Anki-style, at growing intervals.

It runs as a **Claude artifact**: a single page (`index.html`) with its own database and access to Claude. There is no server and no API key, and the AI runs on the user's own Claude plan.

> The interface and generated content are in Brazilian Portuguese.

## Screenshots

| | |
|---|---|
| ![Today: daily spaced-repetition session](docs/screenshots/praxis-01-today.png) | ![Subjects organized in folders](docs/screenshots/praxis-02-subjects-and-folders.png) |
| ![Subject roadmap by module](docs/screenshots/praxis-03-subject-roadmap.png) | ![Exercise in focus mode with the exercise AI](docs/screenshots/praxis-04-exercise.png) |
| ![AI grading with feedback and next review](docs/screenshots/praxis-05-ai-grading.png) | ![Cross-subject project that targets weak spots](docs/screenshots/praxis-06-cross-subject-project.png) |
| ![Assistant answering what to review today](docs/screenshots/praxis-07-assistant.png) | |

## Features

- **Subjects and roadmaps.** Describe a goal ("containerize a Node API with Postgres") or import a book (PDF or EPUB). The AI builds modules, items with prerequisites, and items that combine several others.
- **Two phases per item.** *Learning*: progressive exercises until the AI judges the item mastered. *Review*: spaced repetition with an SM-2-style scheduler, run in code rather than by the AI.
- **Exercises in any format.** Answers can be text, code (17 languages, with SQL executed in the browser) and hand-drawn architecture diagrams, in any combination.
- **Exercise AI.** A chat beside each exercise that can give hints, explain, rewrite the prompt, swap the exercise or reveal the solution. Every use is recorded and adjusts the grade.
- **Assistant (Ctrl+K).** Ask in plain language ("I want to study software architecture with hands-on system design exercises"). It acts through the platform's own tools, and anything that changes progress waits for your confirmation.
- **Recommended materials.** Web search through the Exa connector. The AI picks the best links and explains why each one is worth it.
- **Portuguese or English.** Switch the whole interface, and what the AI writes, between Portuguese and English.
- **Projects.** Three project ideas per subject (small, medium and portfolio), with milestones and AI review of what you built.
- **Cross-subject projects.** A global Projects page maps your strengths and weak spots across every subject and suggests projects that combine them: your strong skills carry the project while it targets what you need to improve, within your stated priorities and limits.
- **Labs.** The AI writes a real project to a folder on your computer through a local MCP server: an experiment, a guided mini-project with tests, or a legacy refactoring. When you hand it in, the AI reads your files and grades them.
- **Reference books.** Attach a book to any subject. Exercises then draw on the relevant chapters.

## How the scheduling works

Each review grade `g` (0–5) comes from the AI and is adjusted by how hard the exercise felt, the time taken, hints used and whether the solution was revealed.

| Grade | Next interval | Ease |
|---|---|---|
| `g < 3` | 1 day (lapse) | −0.2 (min 1.3) |
| `g = 3` | interval × 1.2 | unchanged |
| `g ≥ 4` | max(interval + 1, interval × ease) | +0.1 when `g = 5` (max 3.2) |

The full rules and data model are in [`docs/dados.md`](docs/dados.md).

## Architecture

| Piece | What it does |
|---|---|
| `index.html` | The whole app: HTML, CSS and vanilla JS, hash routing, string-rendered views |
| `db` capability | The artifact's document database (Firestore-like), one per artifact |
| `sample` capability | Calls Claude from the page on the user's plan, including tool use for the assistant and the exercise AI |
| `mcp` capability | The Exa connector for web search and `host:playground` for labs (`@modelcontextprotocol/server-filesystem` running in Claude Desktop) |
| Libraries (CDN) | sql.js, pdf.js, JSZip, Mermaid, CodeMirror 5 |

## Environments

| Environment | Purpose | Artifact |
|---|---|---|
| Production | Real use, real progress | `230d1b97-6f2b-44e6-aead-053855330cfc` |
| Test | Validate changes before release. Separate database, safe to wipe | see [`ENVIRONMENTS.md`](ENVIRONMENTS.md) |

Each artifact has its **own database**, so publishing code never touches data.

## Workflow

Everything happens on `main`, with no branches.

1. An idea or bug becomes a line in `BACKLOG.md`, or a GitHub issue.
2. The change is committed to `main`, with `CHANGELOG.md` updated under "Não lançado" (Unreleased).
3. The build is published to the **test** artifact for validation.
4. If the data shape changes, production is backed up to `backups/` and the change is logged in `docs/migracoes.md`.
5. To release, the Unreleased section becomes the version, the commit is tagged `vX.Y.Z`, and the build is published to **production**.
6. Finally, `git push` and `git push --tags`.

Versions follow [SemVer](https://semver.org/): MAJOR when data needs a migration, MINOR for features, PATCH for fixes.

## Rolling back

```bash
git checkout v1.0.0 -- index.html   # take the code from that version
```

Then publish that `index.html` to the artifact. Data is not touched; if the old version cannot read newer data, restore the matching backup.

## Repository layout

```
index.html                the whole app (HTML, CSS and JS)
docs/dados.md             data model and scheduling rules
docs/migracoes.md         log of data-shape changes
docs/contexto-para-ia.md  full platform context to hand to an AI
backups/                  production database exports (JSON)
assets/                   logo (SVG mark)
CHANGELOG.md              what changed in each version
BACKLOG.md                ideas and requests not yet done
ENVIRONMENTS.md           artifact ids, links and declared capabilities
```

The docs inside `docs/` and the changelog are written in Portuguese.

## Credits

Technology logos come from [Simple Icons](https://simpleicons.org) (CC0 1.0). Each logo is a trademark of its owner, shown only to label a subject.
