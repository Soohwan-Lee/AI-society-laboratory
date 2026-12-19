# Lab Activity & Decision Log

Chronological log of major lab milestones, structural decisions, and verified changes. Append newest entries at the bottom.

---

## 2026-12-19 — Lab Bootstrap (Phase 0)

- **Audit trail:** Author: Gemini / Reviewer: Claude Opus (`Reviewer(alt)`)
- **Decision:** Established **AI-Society Laboratory** as an umbrella multi-project repository focused on **AI for Social Science** (social psychology, sociology, HCI, computational social science), keeping every project isolated under `projects/<slug>/`.
- **Decision:** Adopted dual public/private documentation:
  - Public GitHub repo (`AI-society-laboratory`): concise English governance/engineering docs, granular step-by-step commits and pushes, with machine-local private paths isolated in gitignored `docs/LOCAL_PATHS.md`.
  - Private Obsidian companion vault: easy, plain Korean summaries and structured folders (`00 시작하기/` – `90 보관함/`), synced exclusively by Obsidian Sync (no Git operations).
- **Decision:** Codified multi-agent delegation rules with strict precedence: GPT/Codex (`plus` plan) conservation overrides reset-timer prioritization; non-GPT pools are prioritized by soonest weekly reset; cross-model independent review is required with explicit fallback and audit logging.
- **Decision:** Added three-pillar research ethics rules covering online discourse ToS/PII hygiene, human-subjects IRB/consent/debriefing, and synthetic simulation framing (with per-project `ETHICS.md`).
- **Verified:** Cross-model review by Claude Opus surfaced 3 High, 6 Medium, and 5 Low items; resolved all High and Medium items (removed private vault path from public docs, clarified 6.1/6.2 precedence, added human/data ethics, added `GEMINI.md`, tightened `.gitignore`, clarified public registry boundary and write ownership) before initial commits.
- **Created:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.gitignore`, `docs/LOCAL_PATHS.example.md`, `docs/HANDOFF.md`, `docs/LOG.md`, `projects/README.md` (plus gitignored `docs/LOCAL_PATHS.md` and local Obsidian folder structure).
- **Next:** Begin AI for Social Science project ideation in Obsidian and design the polished Sotopia-style public `README.md` + Gemini-generated lab branding assets.

---

## 2026-12-19 — Open-Science Licensing, Project Templates & Ideation Round 1

- **Audit trail (Licensing & Templates):** Author: Gemini / Reviewer: Claude Opus 5.5 (`Reviewer(alt)`)
- **Audit trail (Strategic Ideation — Private Vault):** Author: Gemini + GPT-6.3-Astra (`Strategic Reviewer`, used under explicit one-day researcher permission ahead of OpenAI quota reset)
- **Decision:** Adopted dual open-science licensing: canonical **MIT** (`LICENSE`) for executable code/scripts/tests and **CC BY 4.0** (`LICENSE-DOCS`) for non-code documentation, standalone prompts, rubrics, illustrations, and lab-authored public datasets, with MIT taking precedence on mixed files and an explicit non-relicensing clause for third-party data/sources.
- **Decision:** Standardized project-level kickoff templates under `docs/templates/project/` (`README.md`, `HANDOFF.md`, `ETHICS.md`), making `projects/<slug>/README.md` the single authoritative source for project `Status`, embedding a 5-point Pre-Launch Rigor Gate in `HANDOFF.md`, and extending `ETHICS.md` with external LLM API data-transfer checks, dual-use prompt assessment, and explicit retention/deletion fields.
- **Verified:** Claude Opus 5.5 cross-model review found 0 High, 5 Medium, and 7 Low items across `LICENSE`, `LICENSE-DOCS`, `CITATION.cff`, `docs/templates/*`, and `projects/README.md`; all Medium and Low items were resolved before commit (write-ownership alignment, dual-license path precedence, third-party non-relicensing, retention fields, external LLM API ethics, CFF dual-license list, root `README.md` license note, reproducibility columns, and status single-source-of-truth).
- **Created / Updated (GitHub):** `LICENSE`, `LICENSE-DOCS`, `CITATION.cff`, `README.md`, `docs/templates/README.md`, `docs/templates/project/README.md`, `docs/templates/project/HANDOFF.md`, `docs/templates/project/ETHICS.md`, `projects/README.md`, `docs/HANDOFF.md`, `docs/LOG.md`.
- **Private Companion Vault (Obsidian, not committed to GitHub):** Completed Round 1 of "AI for Social Science" ideation across 5 methodological tracks (12 candidate concepts, starter portfolio recommendation, and 3 common validity traps) in `10 아이디어 탐색/`.
- **Next:** Researcher reviews the Round 1 ideation candidates in Obsidian to pick the first 1–2 starter projects (and optionally kick off the Sotopia-style public `README.md` + Gemini lab logo).
