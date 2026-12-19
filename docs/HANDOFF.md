# Lab Handoff — Start Here

> **Last updated:** 2026-12-19
> **Last updated by:** Gemini (cross-model reviewed by Claude Opus)
> **Current phase:** Lab Bootstrap (Phase 0 — Governance, Continuity Scaffold & Ideation Readiness)
> **Active public projects:** None yet (entering research ideation next)
> **Verify live state first:** Run `git status` and `git log -n 5 --oneline`

---

## 1. Current State Summary

AI-Society Laboratory has been initialized as a multi-project **AI for Social Science** research laboratory.

### Completed
- Established lab-wide operating manual in [`AGENTS.md`](../AGENTS.md) covering multi-project architecture, continuity/write-ownership rules, public GitHub vs. private Obsidian separation, granular Git workflow, GPT-conservation-first quota management, cross-model independent review, and social science research ethics (online discourse ToS/PII, human-subjects IRB/consent/debriefing, and synthetic simulation framing).
- Added multi-agent entry pointers: [`CLAUDE.md`](../CLAUDE.md) and [`GEMINI.md`](../GEMINI.md).
- Added research-grade [`.gitignore`](../.gitignore), [`docs/LOCAL_PATHS.example.md`](LOCAL_PATHS.example.md) (plus gitignored local `docs/LOCAL_PATHS.md`), [`docs/HANDOFF.md`](HANDOFF.md), [`docs/LOG.md`](LOG.md), and [`projects/README.md`](../projects/README.md).
- Completed independent cross-model review (Author: Gemini / Reviewer: Claude Opus) and resolved all High/Medium findings before initial commits.
- Initialized the private Korean Obsidian companion workspace (`00 시작하기/` through `90 보관함/`) locally without touching Git inside the vault.

### Not Yet Started
- Polished public [`README.md`](../README.md) (Sotopia-inspired layout with custom lab banner/logo in `assets/`).
- First round of **AI for Social Science** project ideation (kept in private Obsidian `10 아이디어 탐색/` until approved for public projects).
- Reusable project starter template under `docs/templates/project/` (`README.md`, `HANDOFF.md`, `ETHICS.md`).
- Repository license (`LICENSE`) and citation metadata (`CITATION.cff`).

---

## 2. Open Decisions (For Researcher)

1. **Public license choice:** Decide whether to adopt dual open-science licensing (e.g., **MIT** for code + **CC BY 4.0** for docs/datasets) and add `CITATION.cff` when publishing the polished `README.md`.
2. **Next immediate track:** Start **AI for Social Science** project ideation first, or build the Sotopia-style public `README.md` + lab logo/banner first?
3. **First project selection criteria:** Preferred balance for our first 1–2 mini-projects (e.g., quick weekend computational prototype vs. publishable CHI/CSCW/CSS pilot).

---

## 3. Immediate Next Steps

1. **Research Ideation (User's stated next focus):**
   - Brainstorm diverse, tractable, high-interest **AI for Social Science** mini-projects across social simulation, online discourse / NLP, AI-mediated social influence, empirical phenomenon analysis, and literature synthesis / meta-analysis.
   - Record ideas in plain Korean inside the private Obsidian vault (`10 아이디어 탐색/아이디어 창고.md`), then promote user-approved projects into `projects/<slug>/`.
2. **Public Lab Front Page & Visual Branding:**
   - Generate a clean lab logo/banner illustration via Gemini image generation (save in `assets/`).
   - Upgrade root [`README.md`](../README.md) into a polished, Sotopia-style open-science lab homepage (including mission, ethics summary, project catalog, license, and citation).
3. **Project Starter Template:**
   - Before spinning up the first project, create `docs/templates/project/` (`README.md`, `HANDOFF.md`, `ETHICS.md`) so every project starts clean and consistent.

---

## 4. Reminders for Next Agent

- **Language:** Concise English in GitHub docs/code; **easy, concise, plain Korean** in chat and Obsidian notes.
- **Privacy:** Never commit `docs/LOCAL_PATHS.md`, private Obsidian paths, or unpublished private ideas to this public repo.
- **Git safety:** Always check `git rev-parse --show-toplevel` points to `AI-society-laboratory` before staging/committing/pushing. Never run Git inside Obsidian.
- **Write ownership:** Only the top-level orchestrator updates root `docs/HANDOFF.md`, `docs/LOG.md`, and `projects/README.md`.
- **Model/Quota discipline:** Check `list_profiles` before delegating. GPT conservation overrides reset-timer priority. Use a different model family from the author for routine reviews.
