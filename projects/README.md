# Project Registry

AI-Society Laboratory hosts multiple independent research projects under `projects/<slug>/`. Every project is self-contained with its own `README.md`, `HANDOFF.md`, `ETHICS.md` (when empirical or human-facing), source code, and reproducibility artifacts.

> **Visibility policy:** Only projects explicitly approved by the researcher for public listing appear in this registry. Early unpublished brainstorming stays in the private Obsidian vault until approved.

## Lifecycle Stages

| Stage | Meaning |
| --- | --- |
| `ideation` | Publicly approved early proposal or research concept |
| `scoping` | Research questions, methodology, data/ethics plan, and evaluation rubric defined |
| `prototype` | Early runnable pipeline, simulation, or analysis prototype |
| `experiment` | Systematic data collection, simulation runs, or evaluation underway |
| `analysis` | Statistical/qualitative analysis, verification, and write-up |
| `published` | Complete reproducible release or public report/paper |
| `paused` / `archived` | On hold or concluded without active development |

## Public Projects

| Slug | Title | Domain / Method | Status | Last Updated | Entry Point |
| --- | --- | --- | --- | --- | --- |
| *(none yet)* | *First public projects will be added after ideation* | Social Simulation / Discourse / Influence / Meta-Analysis / HCI | `—` | 2026-12-19 | See [`docs/HANDOFF.md`](../docs/HANDOFF.md) |

## Adding a New Public Project

1. Confirm with the researcher that the project is ready for public GitHub listing.
2. Copy the starter template from [`docs/templates/project/`](../docs/templates/project/) (see [`docs/templates/README.md`](../docs/templates/README.md)) into `projects/<lowercase-hyphen-slug>/` and fill in `README.md`, `HANDOFF.md`, and `ETHICS.md`.
3. Create a matching Korean folder under the private Obsidian vault (`20 프로젝트/<프로젝트명>/`) for plain-language working notes.
4. **Top-level orchestrator only:** Register the project in the table above (mirroring the authoritative `Status` field in `projects/<slug>/README.md`) and record its kickoff in [`docs/LOG.md`](../docs/LOG.md) and [`docs/HANDOFF.md`](../docs/HANDOFF.md). Delegated subagents report outcomes back instead of editing root lab state directly.
