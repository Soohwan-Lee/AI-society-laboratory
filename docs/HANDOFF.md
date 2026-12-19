# Lab Handoff — Start Here

> **Last updated:** 2026-12-19
> **Last updated by:** Gemini (Templates & licensing reviewed by Claude Opus 5.5; strategic ideation co-developed with GPT-6.3-Astra on user-approved pre-reset allowance)
> **Current phase:** Phase 1 — Research Ideation & Project Selection (Infrastructure Ready)
> **Active public projects:** None selected yet (12 private candidate concepts drafted in companion Obsidian vault)
> **Verify live state first:** Run `git status` and `git log -n 5 --oneline`

---

## 1. Current State Summary

AI-Society Laboratory now has its public governance, dual open-science licensing, citation metadata, and reusable project starter templates in place, and has completed **Round 1 of AI for Social Science research ideation** in the private companion Obsidian vault.

### Completed (Verified)
- **Lab Governance & Continuity (Phase 0):** [`AGENTS.md`](../AGENTS.md), [`CLAUDE.md`](../CLAUDE.md), [`GEMINI.md`](../GEMINI.md), research-grade [`.gitignore`](../.gitignore), [`docs/LOCAL_PATHS.example.md`](LOCAL_PATHS.example.md), [`docs/HANDOFF.md`](HANDOFF.md), [`docs/LOG.md`](LOG.md), and [`projects/README.md`](../projects/README.md).
- **Open-Science Licensing & Citation:** Added canonical MIT [`LICENSE`](../LICENSE), CC BY 4.0 [`LICENSE-DOCS`](../LICENSE-DOCS) (with explicit path-based precedence and third-party non-relicensing clauses), [`CITATION.cff`](../CITATION.cff) (`[MIT, CC-BY-4.0]`), and minimal dual-license notice in [`README.md`](../README.md).
- **Reusable Project Starter Templates:** Added [`docs/templates/README.md`](templates/README.md) and [`docs/templates/project/`](templates/project/) (`README.md` with authoritative status & reproducibility table, `HANDOFF.md` with 5-point pre-launch rigor gate, `ETHICS.md` with 3-pillar ethics, external LLM API transfer checks, and retention fields).
- **Cross-Model Review:** Claude Opus 5.5 reviewed all licensing, citation, and template files; all 5 Medium and Low items were resolved before commit.
- **Private Ideation Round 1:** Generated and organized 12 diverse "AI for Social Science" project candidates across 5 methodological tracks in the private Obsidian vault (`10 아이디어 탐색/2026-12-19 1차 연구 아이디어 탐색.md` and `10 아이디어 탐색/아이디어 창고.md`), including a recommended 3-project starter sequence and 3 common validity traps. *(Kept private in Obsidian until the researcher approves publishing specific projects.)*

### Not Yet Started
- Researcher selection of the first 1–2 project(s) to promote from private Obsidian ideation into `projects/<slug>/`.
- Polished public showcase [`README.md`](../README.md) (Sotopia-inspired layout with custom Gemini-generated lab logo/banner in `assets/`).

---

## 2. Open Decisions (For Researcher)

1. **First starter project(s):** Which candidate(s) from Obsidian `10 아이디어 탐색/2026-12-19 1차 연구 아이디어 탐색.md` should we spin up first (e.g., quick simulation prototype, literature synthesis tool, online discourse pilot, or another custom topic)?
2. **Public visibility timing:** Should the first selected project be developed publicly under `projects/<slug>/` from scoping onward, or drafted privately in Obsidian first until prototype v0 works?
3. **Public README & visual branding timing:** Upgrade root [`README.md`](../README.md) + Gemini-generated lab banner before starting Project #1, or alongside Project #1 so the project showcase table already has a live entry?

---

## 3. Immediate Next Steps

1. **Confirm & Scope First Project(s):**
   - Review the Round 1 ideation map with the researcher, refine or replace candidate concepts, and pick the first starter project.
   - Once publicly approved, copy [`docs/templates/project/`](templates/project/) into `projects/<slug>/`, complete the 5-point pre-launch rigor gate and `ETHICS.md`, and start the smallest verifiable first experiment.
2. **Public Lab Homepage & Branding (when ready):**
   - Generate a cohesive lab banner/logo via Gemini image generation (`assets/`).
   - Upgrade root [`README.md`](../README.md) to a Sotopia-inspired open-science showcase with mission, methodology tracks, project table, ethics summary, license, and citation.

---

## 4. Reminders for Next Agent

- **Language:** Concise English in GitHub docs/code; **easy, concise, plain Korean** in chat and Obsidian notes.
- **Privacy:** Never commit `docs/LOCAL_PATHS.md`, private Obsidian paths, or unapproved private research ideas into this public repo.
- **Git safety:** Always check `git rev-parse --show-toplevel` resolves to `AI-society-laboratory` before staging/committing/pushing. Never run Git inside Obsidian.
- **Write ownership:** Only the top-level orchestrator updates root `docs/HANDOFF.md`, `docs/LOG.md`, and `projects/README.md`.
- **Model/Quota discipline:** Check `list_profiles` before delegating. GPT conservation strictly overrides reset-timer priority (today's GPT use was a one-day user-approved exception before OpenAI reset—revert to strict GPT conservation unless explicitly approved again). Use a different model family from the author for routine reviews.
