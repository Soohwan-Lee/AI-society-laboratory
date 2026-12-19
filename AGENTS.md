# AGENTS.md — AI-Society Laboratory

This file is the shared operating manual for every AI agent (Gemini, Claude, Codex, or other tools) working in **AI-Society Laboratory**. Read this file first before making any plan, edit, or delegation.

---

## 1. Lab Identity & Mission

- **What this lab is:** **AI-Society Laboratory** is an AI-driven research laboratory conducting diverse, modular research projects grounded in **social psychology, sociology, HCI, and computational social science**.
- **Core positioning ("AI for Social Science"):** While "AI for Science" typically centers on natural sciences (e.g., protein folding, materials discovery), this laboratory explores how AI can empower **social science inquiry**—generating hypotheses, building interactive simulations, auditing social phenomena, analyzing large-scale discourse, and synthesizing bodies of literature.
- **Principal researcher background:** HCI researcher with broad interdisciplinary curiosity across:
  - Multi-agent social simulation & behavioral modeling
  - Empirical analysis of real-world social phenomena
  - Computational text / NLP analysis & online discourse observation
  - AI-mediated social influence & human-AI interaction dynamics
  - Literature mapping, systematic reviews, and meta-analysis
  - Experimental prototypes, evaluation rubrics, and open datasets
- **Multi-project rule (critical):** **Never assume this repository runs a single project.** This is an umbrella laboratory hosting many small-to-medium projects across different domains, methodologies, and tech stacks. Keep every project cleanly isolated under `projects/<slug>/` so projects can evolve, pause, or publish independently.

---

## 2. Start Here — Continuity, Handoff & Write Ownership

Any AI agent opening this repository must be able to understand the current state and continue smoothly without prior chat history.

### At the start of every session
1. Read `AGENTS.md` (this file).
2. Read [`docs/HANDOFF.md`](docs/HANDOFF.md) for current lab phase, active work, open decisions, and exact next steps, and verify live state with `git status` and `git log -n 5 --oneline`.
3. Read the newest entries at the bottom of [`docs/LOG.md`](docs/LOG.md) and scan [`projects/README.md`](projects/README.md).
4. If working on a specific project, read `projects/<slug>/README.md` and `projects/<slug>/HANDOFF.md`.
5. When private research context is relevant, locate the local Obsidian companion vault via gitignored `docs/LOCAL_PATHS.md` (or `AISL_VAULT_DIR`) without copying private content into this public repo unless explicitly approved.

### Write ownership & parallel work
- **Root lab state (`docs/HANDOFF.md`, `docs/LOG.md`, `projects/README.md`):** Only the **top-level orchestrator** updates these shared files. Delegated subagents must report findings/outcomes back to the orchestrator instead of editing root state concurrently.
- **Project-local state:** Project work records progress in `projects/<slug>/HANDOFF.md`.
- **Parallel code edits:** Prefer isolated Git worktrees when multiple agents edit code simultaneously.

### Before finishing a milestone or handing off
1. Update [`docs/HANDOFF.md`](docs/HANDOFF.md): summarize what changed, what is currently active, open decisions/blockers, last agent/model, and concrete next actions.
2. Append a dated entry (`YYYY-MM-DD`) to [`docs/LOG.md`](docs/LOG.md) with `Author: <model> / Reviewer: <model>`, clearly separating verified facts from planned next work.
3. Update [`projects/README.md`](projects/README.md) whenever a **publicly approved** project is started, updated, paused, or published.
4. Write or update a short, plain-Korean progress note in the private Obsidian companion vault (Section 4) so the researcher can grasp the evolution at a glance.

---

## 3. Repository Structure & Multi-Project Architecture

```text
AI-society-laboratory/
├── AGENTS.md                 # Lab-wide agent instructions (this file; concise English)
├── CLAUDE.md                 # Entry pointer for Claude Code agents
├── GEMINI.md                 # Entry pointer for Gemini CLI / Antigravity agents
├── README.md                 # Public lab front page (polished showcase & project catalog)
├── assets/                   # Public lab logos, banners, illustrations, visual assets
├── docs/
│   ├── HANDOFF.md            # Live state & resume guide for any incoming agent
│   ├── LOG.md                # Chronological milestone, verification, and decision log
│   ├── LOCAL_PATHS.example.md# Safe template for local-only workspace paths
│   ├── LOCAL_PATHS.md        # (gitignored) Local machine paths such as Obsidian vault dir
│   └── templates/            # Reusable project starter templates (create before first project)
├── projects/
│   ├── README.md             # Master registry of publicly approved lab projects
│   └── <project-slug>/       # Self-contained project (README, HANDOFF, ETHICS, src, tests)
└── shared/                   # Cross-project helpers/prompts (create only when reused by 2+ projects)
```

### Project isolation & lifecycle rules
- Use lowercase hyphenated slugs (`projects/discourse-framing-audit/`, `projects/minority-influence-sim/`).
- Keep dependencies, scripts, configs, and tests self-contained inside each `projects/<slug>/` folder unless genuinely shared across 2+ projects (`shared/`).
- Standardize project-local handoff notes on `projects/<slug>/HANDOFF.md` (and include `projects/<slug>/ETHICS.md` for empirical, data-collecting, or human-facing projects).
- Track publicly approved projects in `projects/README.md` with explicit lifecycle statuses:
  - `ideation` (public proposal) → `scoping` → `prototype` → `experiment` → `analysis` → `published` (or `paused` / `archived`).
  - Keep early private ideas in the Obsidian vault until the researcher approves publishing them to `projects/README.md`.
- Keep root `README.md` polished, scannable, and professional—inspired by flagship open-science repositories such as **Sotopia** (`sotopia-lab/sotopia`):
  - Clean lab banner/logo illustration stored in `assets/`
  - Concise mission statement ("AI for Social Science") and visual identity
  - Up-to-date project showcase table linking to active/published sub-projects
  - Clear quick navigation, research ethics note, license, and citation/contribution guidance

---

## 4. Dual Documentation: Public GitHub vs. Private Obsidian Vault

### Environments & cross-platform paths
- Current primary workstation: **Windows (PowerShell 5.1)**, while published docs, code, and workflows must remain cross-platform friendly (macOS/Linux/GitHub Markdown).
- **Never commit OS-specific absolute paths, usernames, personal folder names, or private vault paths** into this public repository.
- Resolve local machine paths (such as the private Obsidian lab folder) via gitignored `docs/LOCAL_PATHS.md` (modeled on `docs/LOCAL_PATHS.example.md`) or the `AISL_VAULT_DIR` environment variable.

### Language policy
- **GitHub repository (`AGENTS.md`, `README.md`, code, public docs):** Write in concise, clear **English** so international collaborators and any AI agent can read effortlessly.
- **User communication & Obsidian vault notes:** Always write in **easy, concise, plain Korean** ("처음 보는 사람도 한눈에 이해할 수 있도록 쉽고 간결하게"). Avoid unnecessary jargon; add a short plain-Korean gloss whenever a technical term is introduced.

### Private Obsidian companion vault workflow (CRITICAL)
- Use the local private Obsidian lab folder (configured in `docs/LOCAL_PATHS.md` / `AISL_VAULT_DIR`) to maintain accessible Korean summaries of ideation, lab flow, intermediate progress, literature memos, and private reflections.
- Keep the Obsidian lab folder cleanly structured with numbered Korean subfolders:
  - `00 시작하기/` — Lab overview (`한눈에 보기.md`) and live plain-Korean status (`진행 현황.md`)
  - `10 아이디어 탐색/` — Research ideation hub & candidate topics
  - `20 프로젝트/` — Per-project Korean notes (`20 프로젝트/<프로젝트명>/`)
  - `30 문헌 및 참고/` — Key papers, open-science lab benchmarks (e.g., Sotopia), literature maps
  - `40 연구 방법과 도구/` — Plain-Korean lab guides, research methods, tooling notes
  - `90 보관함/` — Superseded drafts & archived versions
- **NEVER run `git add`, `git commit`, or `git push` inside the Obsidian vault.** Obsidian Sync handles vault synchronization automatically, and the vault root may contain its own `.git` directory.
- Preserve existing Obsidian frontmatter, stickers, `%% Begin Landmark %%` blocks, and wiki-links (`[[...]]`).
- **Privacy boundary:** Because this GitHub repository is **public**, never copy private Obsidian drafts, unpublished sensitive ideas, personal data, credentials, or raw private datasets into GitHub unless the researcher explicitly approves publishing them.

---

## 5. Git Workflow (GitHub Repository Only)

- Before any Git staging, commit, or push, verify `git rev-parse --show-toplevel` resolves to `AI-society-laboratory` (never the Obsidian vault).
- Break work into small, coherent, verifiable steps.
- **Commit granularly** after each completed step using explicit file staging (`git add <explicit-paths>`) and clear, imperative commit subjects (e.g., `Add lab AGENTS.md and agent entry points`, `Add handoff docs and project registry`).
- **Push frequently (`git push`)** after verified commits so the remote repository continuously reflects progress.
- Never use `git push --force` on `main`.
- Never commit secrets, `.env*`, `docs/LOCAL_PATHS.md`, API keys, credentials, large model weights/caches, raw private data, or unredacted private notes. Always inspect `git status` and `git diff --cached` before committing.

---

## 6. Multi-Agent Delegation, Quota Management & Cross-Model Review

When delegating tasks to subagents (e.g., via Paseo `list_profiles` / `create_agent`, or built-in subagents), strictly follow these rules in order of precedence:

### 6.1 Conserve GPT / Codex agents (HIGHEST PRIORITY — overrides 6.2)
- GPT/Codex profiles run on a **constrained Plus-tier plan** whose weekly token budget depletes rapidly.
- **Strict precedence:** This conservation rule **overrides** reset-timer prioritization (Section 6.2). Never select GPT/Codex for routine work solely because its weekly reset is sooner.
- **Do NOT** use GPT/Codex agents for routine coding, documentation edits, repetitive tasks, routine reviews, or default image generation.
- Reserve **`Strategic Reviewer` (Codex / GPT)** strictly for high-leverage moments: initial architecture/research plans of major projects, key milestone audits, or genuine deadlocks (unless the researcher explicitly approves an exception).
- For logo/banner/illustration generation, prefer **Gemini image generation** (`Image Generator (Gemini)` or built-in `image-generator`) over GPT unless explicitly requested.

### 6.2 Quota & reset-timer prioritization (across non-GPT pools)
- Before spawning external subagents in Paseo, call `list_profiles` to inspect available profiles, profile `notes`, remaining **weekly quota percentages**, and **reset timestamps**.
- Among eligible **non-GPT pools** (e.g., Gemini and Claude), prioritize providers with **healthy remaining quota and the soonest weekly reset time** so expiring weekly budgets are used before burning longer-reset pools.
- **Fallback outside Paseo:** If `list_profiles` or usage reporting is unavailable in the current environment, default to non-GPT profiles/models and apply the cross-model rule below.

### 6.3 Cross-model independent review
- For code, documentation, research design, and methodology reviews, **delegate review to an agent running on a DIFFERENT model family than the primary author**:
  - Primary author is **Gemini** → delegate routine review to **`Reviewer(alt)` (Claude)**.
  - Primary author is **Claude** → delegate routine review to **`Reviewer` (Gemini)**.
  - Primary author is **GPT / Codex** → delegate review to **Gemini (`Reviewer`) or Claude (`Reviewer(alt)`)**.
  - Major strategic milestones only → **`Strategic Reviewer` (Codex / GPT)**.
- **Exhaustion fallback:** If the preferred reviewer pool is exhausted, route to another non-author, non-GPT model family; if no alternative pool is available, notify the researcher instead of silently self-reviewing.
- **Audit trail:** Record `Author: <model> / Reviewer: <model>` in each milestone entry in [`docs/LOG.md`](docs/LOG.md).
- Respect special profile restrictions (e.g., never invoke `Principal Designer` / Claude Fable unless the user explicitly requests it).

---

## 7. Research Rigor, Ethics & Visual Assets

- **Claim hygiene:** Strictly separate (1) ideas/hypotheses, (2) implemented prototypes/tools, and (3) empirically verified results. Never fabricate citations, metrics, statistical tests, or verification outcomes.
- **Online discourse & platform data ethics:** Check platform Terms of Service and API rules before collecting public or online data. Never commit raw identifiable posts, usernames, or re-identifiable personal data to this public repository—publish anonymized aggregates, compliant dehydratable IDs where permitted, or documented synthetic fixtures only.
- **Human-subjects & AI-influence ethics:** Never launch human-participant data collection or AI-mediated persuasion/intervention studies without appropriate IRB/ethics review, informed consent, and debriefing protocols (especially for any deceptive or experimental framing).
- **Social simulation ethics:** Frame LLM-based agents and synthetic personas accurately as computational instruments, hypothesis generators, or audits of model representations—never conflate synthetic outputs with real human populations without empirical validation. Report instability, parsing failures, and stereotype/flattening risks as first-class findings.
- **Project ethics record & reproducibility:** Include `projects/<slug>/ETHICS.md` (data provenance, ToS/consent, anonymization, retention) for every empirical or human-facing project, and log model versions, prompt templates, hyperparameters, random seeds, and evaluation rubrics.
- **Visual identity & assets:** Generate clean, cohesive illustrations, diagrams, and lab branding assets (stored in `assets/` or `projects/<slug>/assets/`) when building public-facing READMEs or visual explanations, preferring non-GPT image generation tools by default.
