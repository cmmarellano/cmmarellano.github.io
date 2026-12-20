# cmmarellano.github.io

Personal site, built with Jekyll on GitHub Pages using the [portfolYOU](https://github.com/YoussefRaafatNasry/portfolYOU) theme (v2.3.0, loaded as `remote_theme`). Anything in this repo overrides the theme file with the same path.

## Where things live

| What | File(s) | Shows up on |
|---|---|---|
| Homepage tagline | `_config.yml` → `description` | Home |
| Research cards | `_projects/*.md` | Research (`/research/`) |
| Notes (posts) | `_posts/YYYY-MM-DD-kind-slug.md` | Notes (`/notes/`) |
| Unfinished notes | `_drafts/*.md` (never published) | – |
| Talks, teaching, schools | `_data/talks.yml` | Talks |
| Timeline | `_data/timeline.yml` | About |
| Skill logos | `_data/skill-logos.yml` + `assets/img/logos/` | About |
| CV | `assets/file/CV_*.pdf`, linked from `pages/cv.md` | CV |
| Images | `assets/img/<section>/...` | – |

## Add a note (the "living" part)
1. Write it in `_drafts/my-topic.md` until it's ready.
2. To publish, move it to `_posts/` as `YYYY-MM-DD-kind-slug.md`, e.g. `2027-02-12-talk-thermal-eo-frascati.md`.
   Kinds in use: `school`. Suggested: `talk`, `paper`, `update`, `field`.
   The URL becomes `/notes/kind-slug`.
3. Front matter:
   ```yaml
   ---
   title: "Lava flow LST at the ESA Thermal EO workshop"
   description: "One line: what it is and why it matters."   # shown in the Notes list
   tags: [Thermal EO, Lava Flows]
   ---
   ```
4. Images go in `assets/img/notes/` and are used as `![alt text](/assets/img/notes/file.jpg)`.
5. If the note belongs to a talk or school, add `note: /notes/kind-slug` to its entry in `_data/talks.yml`.

## Add or edit a Research card
Each file in `_projects/` is one card plus its own page (`/projects/<filename>`).
```yaml
---
name: "Card title"
image: /assets/img/projects/my-figure.jpg   # must live under assets/, not _projects/
group: flagship      # flagship | msc | (leave out = Earlier work)
order: 3             # position within its section, left to right
tools: [Tag 1, Tag 2]
description: "One or two lines shown on the card."
---
```
File name prefixes: `msc-` for MSc work, `early-` for Earlier work, no prefix for flagship.

## Hide vs delete
`published: false` hides a note or card. Deleting is fine too: everything is in git history.

## Preview locally (optional)
`bundle exec jekyll serve`, then open http://localhost:4000. Or just push: GitHub Pages rebuilds in about a minute.
