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
