# Project Starter Templates

Use `docs/templates/project/` whenever spinning up a new, publicly approved project under `projects/<slug>/`.

## How to Start a New Project

1. **Confirm visibility:** Verify with the researcher that the project is approved for the public GitHub repository (early private brainstorming stays in the private Obsidian vault until approved).
2. **Copy the starter template:**
   - Choose a clear lowercase hyphenated slug (e.g., `discourse-framing-audit`, `norm-emergence-sim`, `meta-claim-mapper`).
   - Copy all files from `docs/templates/project/` into `projects/<slug>/` and replace `<PLACEHOLDER>` fields.
3. **Create companion Korean notes (private Obsidian vault):**
   - Create `20 프로젝트/<프로젝트명>/` in the local Obsidian folder (see gitignored `docs/LOCAL_PATHS.md`) for easy, plain-Korean working summaries.
4. **Register & commit (write-ownership rule):**
   - **Only the top-level orchestrator** updates root lab state files ([`projects/README.md`](../../projects/README.md), [`docs/LOG.md`](../LOG.md), and [`docs/HANDOFF.md`](../HANDOFF.md)). Delegated subagents create the project-local files and report back to the orchestrator instead of editing root state concurrently.
   - Commit the project scaffold to GitHub and push.

## Included Starter Files

| File | Purpose |
| --- | --- |
| [`project/README.md`](project/README.md) | Public overview, research questions, claim hygiene (hypotheses vs. implemented vs. verified), setup, and reproducibility metadata *(authoritative source for project `Status`; relative links target destination `projects/<slug>/`)* |
| [`project/HANDOFF.md`](project/HANDOFF.md) | Project-local continuity guide, pre-launch rigor checklist, and verification audit trail |
| [`project/ETHICS.md`](project/ETHICS.md) | Three-pillar ethics record covering online data/ToS, external LLM API transfer, human-subjects/IRB, synthetic simulation framing, and data retention |
