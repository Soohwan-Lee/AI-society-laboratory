<!--
Template note: Relative paths such as ../../LICENSE target this file's destination
at projects/<slug>/README.md after copying from docs/templates/project/.
-->
# <Project Title>

> **Slug:** `<lowercase-hyphen-slug>`
> **Domain / Method:** `<e.g., Multi-Agent Social Simulation / Online Discourse NLP / AI Influence / Meta-Analysis>`
> **Status (authoritative):** `scoping` *(ideation | scoping | prototype | experiment | analysis | published | paused | archived — `HANDOFF.md` and root `projects/README.md` mirror this field)*
> **Last updated:** `<YYYY-MM-DD>`

One-paragraph plain-English summary of what social science question this project investigates and how AI is used as a research instrument.

---

## 1. Research Questions

- **RQ1:** `<Primary social science question>`
- **RQ2:** `<Secondary methodological or empirical question>`

---

## 2. Claim Hygiene (What Is Proposed vs. Verified)

Keep claims strictly separated so readers and agents never confuse hypotheses with verified results.

- **Ideas / Hypotheses:** `<Unverified hypotheses or planned mechanisms>`
- **Implemented:** `<Working scripts, prototypes, prompts, or pipelines verified to run>`
- **Empirically Verified:** `<Only metrics, tests, or findings backed by logged runs and verifiable outputs — write "None yet" until verified>`

---

## 3. Directory Structure

```text
projects/<slug>/
├── README.md          # Project overview & reproducibility guide (this file)
├── HANDOFF.md         # Live project state & resume instructions for AI agents
├── ETHICS.md          # Data provenance, ToS/IRB, API transfer, retention & framing record
├── prompts/           # Versioned prompt templates & evaluation rubrics (if applicable)
├── src/               # Self-contained source code
├── tests/             # Automated tests & small synthetic fixtures
└── assets/            # Figures, diagrams, or non-sensitive sample outputs
```

*(Raw, private, or identifiable data must live strictly in gitignored paths such as `data/raw/` or `data/private/`.)*

---

## 4. Setup & Quick Start

Document exact, cross-platform commands (note any Windows PowerShell vs. macOS/Linux differences).

```bash
# Example setup commands
# 1. Create environment / install dependencies
# 2. Run smoke test on synthetic fixture
```

---

## 5. Reproducibility Record

| Component | Details |
| --- | --- |
| **Code version** | `<Git commit SHA or release tag>` |
| **Runtime environment** | `<Python/Node version, OS notes, lockfile path>` |
| **Models & versions** | `<Exact model IDs, provider, and date accessed>` |
| **Prompt templates** | `<Link to prompts/ directory and version tag>` |
| **Parameters & seeds** | `<Temperature, top_p, max_tokens, random seeds>` |
| **Datasets / sources** | `<Public dataset name, version/commit, license, or synthetic fixture>` |
| **Evaluation rubric** | `<Metrics, human validation protocol, baselines, and failure-mode checks>` |
| **Run logs & outputs** | `<Where raw run logs (gitignored) and summary artifacts live>` |

---

## 6. Ethics & License

- **Ethics record:** See [`ETHICS.md`](ETHICS.md) before collecting data, calling external LLM APIs with sensitive text, running human studies, or interpreting synthetic outputs.
- **License:** Inherits the repository dual license unless noted otherwise — **MIT** for code ([`LICENSE`](../../LICENSE)) and **CC BY 4.0** for documentation, standalone prompts, and lab-authored public datasets ([`LICENSE-DOCS`](../../LICENSE-DOCS)).
