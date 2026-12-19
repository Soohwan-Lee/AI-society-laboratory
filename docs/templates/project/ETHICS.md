# Ethics & Responsible Research Record — `<Project Title>`

> **Slug:** `<lowercase-hyphen-slug>`
> **Last reviewed:** `<YYYY-MM-DD>`
> **Researcher review:** `<Draft | Reviewed by researcher>`
> **IRB / ethics approval:** `<Not applicable | Pending | Exempt | Approved (#...)>`

Complete every applicable section below **before** collecting data, transmitting sensitive text to external LLM APIs, launching human-facing studies, or publishing results.

---

## 1. Scope & Applicability

Check all that apply to this project:

- [ ] **Online discourse / public platform data** (e.g., web text, social media, forums, news, public archives)
- [ ] **Human participants or AI-mediated influence / intervention** (e.g., surveys, interviews, interactive experiments, persuasion/nudging)
- [ ] **Synthetic agents / LLM social simulation** (e.g., persona role-play, multi-agent interaction, synthetic probing)
- [ ] **Secondary literature / meta-analysis only** (published papers & bibliographic metadata)
- [ ] **Software / tooling only** (no human data, online discourse collection, or synthetic population claims)

---

## 2. Online Discourse & Platform Data Ethics *(if applicable)*

- **Data sources & provenance:** `<Exact platforms, archives, or public datasets>`
- **Terms of Service / API compliance:** `<Confirm collection method complies with ToS, robots/API limits, and redistribution rules>`
- **De-identification & privacy:** `<How usernames, handles, exact searchable quotes, and re-identifiable attributes are removed or aggregated>`
- **External LLM API transfer:** `<State whether raw or de-identified texts are sent to external LLM APIs, provider data-retention / zero-training policy, and redaction steps applied beforehand>`
- **Public release boundary:** Raw identifiable posts and personal data are **never** committed to GitHub. Only anonymized aggregates, permitted dehydratable IDs, or documented synthetic fixtures are published.

---

## 3. Human-Subjects & AI-Influence Ethics *(if applicable)*

- **IRB / ethics protocol:** `<Required before human data collection; record institution, protocol ID, or exemption rationale>`
- **Informed consent & API disclosure:** `<How participants are informed of AI involvement, whether responses are processed by external LLM APIs, provider retention terms, and right to withdraw>`
- **Deception & debriefing:** `<Required for any experimental framing or AI persuasion/influence manipulation; describe debriefing procedure>`
- **Harm & dual-use mitigation:** `<Potential psychological, social, or reputational harms, plus whether manipulative/persuasive prompt artifacts should be redacted or released with safeguards>`

---

## 4. Synthetic Simulation Framing & Failure Transparency *(if applicable)*

- **Epistemic framing:** Outputs from LLM agents or synthetic personas are framed strictly as **computational instruments, hypothesis generators, or audits of model representations**—never as substitutes for real human populations without empirical human validation.
- **First-class failure reporting:** Prompt sensitivity, repeat-run instability, parsing failures, refusal bias, and demographic/cultural stereotyping or flattening are tracked and reported alongside primary metrics.
- **Human review gate:** Sensitive qualitative coding (e.g., gender, race, age/generation, politics, hierarchy, fairness) includes explicit human inspection.

---

## 5. Data Retention & Public Release Gate

- **Retention period:** `<e.g., Raw local working copies kept for 12 months post-publication, or N/A>`
- **Deletion / purge trigger:** `<e.g., Delete raw scraped/participant files upon anonymization verification or study completion>`
- **Storage location:** `<Local encrypted/gitignored directory only — never public GitHub>`

### Pre-Commit Checklist
- [ ] Raw / private data stored only under gitignored paths (`data/raw/`, `data/private/`, or secure external storage)
- [ ] No secrets, `.env` files, personal paths, or private Obsidian notes staged for commit
- [ ] Model versions, prompt templates, seeds, and known limitations documented in [`README.md`](README.md)
