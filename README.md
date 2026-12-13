# Alan‑Wake‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-7c3aed?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-2563eb?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-ea580c?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-16a34a?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

*Your go‑to reference for in‑game information, strategy tips, and community‑driven data for **Alan Wake** (and its expansions).*

---

## 🎯 Design Goals

The repository was created with a handful of concrete objectives in mind, each of which guides every contribution and every line of documentation that lives here.

| Goal | Why it matters | How we achieve it |
|------|----------------|-------------------|
| **Clarity** | Players of all skill levels should be able to locate the information they need without wading through jargon. | Every page follows a consistent structure, uses plain‑language headings, and includes concise summaries before deep dives. |
| **Accuracy** | The lore, mechanics, and hidden details of *Alan Wake* are rich and occasionally contradictory across sources. | All statements are backed by citations to the official game files, developer interviews, or verified community research. |
| **Extensibility** | The series will continue to evolve with DLCs, patches, and community‑created challenges. | The repository layout is modular, allowing new sections to be added without disturbing existing content. |
| **Collaboration‑Friendly** | A vibrant community can keep the guide up‑to‑date far better than a single author. | Clear contribution guidelines, a linting pipeline for markdown, and a simple issue template lower the barrier to entry. |
| **Offline Usability** | Not every player has reliable internet while playing. | All assets are stored in the repo (text, images, JSON data), so a cloned copy works without external dependencies. |

These goals are revisited regularly during each release cycle to make sure the documentation stays relevant, reliable, and easy to navigate.

---

## 📂 Project Layout

Below is a high‑level view of the repository’s folder hierarchy. The tree is deliberately shallow to keep navigation intuitive, yet deep enough to separate concerns.

```
Alan-Wake-Cheats/
├─ .github/
│ ├─ ISSUE_TEMPLATE/
│ │ └─ bug_report.md
│ │ └─ feature_request.md
│ └─ workflows/
│ └─ markdown_lint.yml
├─ assets/
│ ├─ images/
│ │ ├─ screenshots/
│ │ └─ concept-art/
│ └─ data/
│ ├─ weapons.json
│ └─ locations.json
├─ docs/
│ ├─ 00‑Introduction.md
│ ├─ 01‑Story‑Overview.md
│ ├─ 02‑Gameplay‑Mechanics/
│ │ ├─ 02‑Combat.md
│ │ ├─ 03‑Light‑System.md
│ │ └─ 04‑Inventory.md
│ ├─ 03‑Walkthrough/
│ │ ├─ Chapter‑1.md
│ │ ├─ Chapter‑2.md
│ │ └─ … (one file per chapter)
│ ├─ 04‑Collectibles/
│ │ ├─ Manuscripts.md
│ │ ├─ Audio‑Logs.md
│ │ └─ Hidden‑Objects.md
│ ├─ 05‑Tips‑&‑Tricks/
│ │ ├─ Combat‑Tips.md
│ │ ├─ Puzzle‑Solutions.md
│ │ └─ Speedrun‑Advice.md
│ └─ 06‑Appendix/
│ ├─ Glossary.md
│ └─ FAQ.md
├─ scripts/
│ ├─ generate‑toc.py
│ └─ validate‑links.sh
├─ .markdownlint.json
├─ LICENSE
└─ README.md
```

* **`.github/`** – Contains issue templates that guide reporters to provide the right level of detail, and GitHub Actions that enforce markdown style.
* **`assets/`** – All visual and data‑driven resources that the documentation references. Images are compressed for fast cloning; JSON files are machine‑readable for potential tooling.
* **`docs/`** – The heart of the project. Each major topic lives in its own markdown file, and sub‑folders further separate chapters, mechanics, and optional content.
* **`scripts/`** – Small utilities that keep the repository tidy: a table‑of‑contents generator and a link validator. They are optional but encouraged for contributors.

The layout makes it trivial to locate a specific piece of information—just open the relevant folder and you’ll find a file named after the subject you’re interested in.

---

## ⚙️ How It Works

### 1. Content Generation

All textual content is authored directly in markdown. When a pull request (PR) is opened, the following automated steps run:

1. **Markdown Linting** – The `.markdownlint.json` configuration checks for heading hierarchy, line length, trailing spaces, and other style rules.
2. **Link Validation** – `scripts/validate‑links.sh` scans the PR for broken internal links or missing image references.
3. **Table‑of‑Contents Update** – The CI job executes `scripts/generate‑toc.py`, which inserts an up‑to‑date TOC at the top of each major document.

If any step fails, the CI status turns red, and the contributor receives a clear report in the PR comments. This feedback loop guarantees that the repository never drifts into an inconsistent state.

### 2. Data‑Driven Sections

The `assets/data/` folder holds JSON files that are consumed by a few markdown includes (via the `{{#include}}` syntax supported by the static site generator we use for the GitHub Pages preview). For example, `weapons.json` contains a list of all firearms, their damage values, and recommended upgrades. When the JSON is updated, the corresponding markdown file automatically reflects the new numbers after the next CI run.

This approach reduces duplication, makes bulk updates painless, and ensures that numeric values stay synchronized across the guide.

### 3. Rendering for the Web

While the repository is primarily a source of truth for developers and power users, we also expose a polished HTML version through GitHub Pages. The site generator (a lightweight Node‑based pipeline) reads the `docs/` tree, applies a custom CSS theme that matches the game’s aesthetic, and produces a responsive, searchable site.

All assets are served from the same repository, so the site works offline when the repository is cloned locally.

---

## 🚀 Extending the Guide

The project is deliberately built to accommodate new content without requiring a major restructuring. Below are the recommended pathways for common extensions.

### Adding a New Chapter or DLC

1. **Create a folder** under `docs/03-Walkthrough/` named after the new chapter (e.g., `Chapter‑X‑The‑Lost‑Signal`).
2. **Add a markdown file** inside that folder (e.g., `Chapter‑X‑The‑Lost‑Signal.md`). Use the existing chapter files as a template for headings, spoiler tags, and image placement.
3. **Update the TOC** – The CI pipeline will automatically insert the new entry into the master table of contents.
4. **Commit JSON updates** if the DLC introduces new weapons or items, adding them to `assets/data/weapons.json` or `assets/data/locations.json`.

### Contributing New Strategies

*Open a feature request* using the provided template, then open a PR that adds a new file under `docs/05-Tips-&-Tricks/`. Ensure you:

* Cite the source of the strategy (developer commentary, in‑game observation, or reputable community analysis).
* Mark any spoilers with the `{% spoiler %}` tag so readers can choose whether to reveal them.

### Adding Visual Assets

All images belong in `assets/images/`. Follow these naming conventions:

* Use lowercase, hyphen‑separated filenames (e.g., `bright‑sawblade.png`).
* Keep the resolution at 1920 × 1080 or lower to keep the repo size manageable.
* Add a short description in the image’s front‑matter comment block (`<!-- description: … -->`).

After committing the image, reference it in markdown with the relative path, e.g.:

```markdown
![Bright Sawblade](/assets/images/screenshots/bright-sawblade.png)
```

The CI will automatically verify that the image exists and is correctly linked.

---
