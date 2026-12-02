# Changelog & Architectural Release Lineage (`CHANGELOG.md`)

All notable architectural enhancements, security invariants, and showcase updates for **teddymwai** are documented in this file.

- **Release Nomenclature**: Strictly governed by the Ptarmigan (*Lagopus*) taxonomic specification ([`docs/releases/LAGOPUS_NOMENCLATURE_SPEC.md`](docs/releases/LAGOPUS_NOMENCLATURE_SPEC.md)).
- **Release Index**: Canonical tags, branches, and commit SHAs are synchronized in [`docs/RELEASE_REGISTER.md`](docs/RELEASE_REGISTER.md).

---

## [v1.0.4 — 2026-12-02] Lagopus (Local Harness Isolation & SDLC Guide Synchronization)

| Field | Value |
| :--- | :--- |
| **Taxonomic Identifier** | `Lagopus_v1.0.4` |
| **Stage / Branch** | `GA` (`beta/unstable-nightly` -> `staging` -> `main`) |
| **Primary Subsystems** | `.gitignore`, `docs/push2git.md`, `docs/RELEASE_REGISTER.md`, `docs/releases/` |
| **Validation Status** | `compileall -q tools`, `build.py --selftest --check-links`, `build.py --check`, `unittest` (5/5), `xmllint`, and TedRedCraft Tier 1 (`pre-commit`) / Tier 2 (`pre-push`) passed with 0 confirmed findings. |

### Governance & Hygiene Updates
- **Local-Only Harness Isolation (`.gitignore`)**: Untracked local Antigravity harness scaffolding (`AGENTS.md`, `GEMINI.md`, `.agents/`) and ignored local telemetry (`reports/`, `*.session_cache.json`, `*.har`, `.redcraft/blackboard.db*`) while preserving local disk enforcement.
- **SDLC & Nomenclature Alignment (`docs/push2git.md`, `docs/releases/`)**: Added canonical `docs/push2git.md` guide, standardized `teddymwai` scope naming in `LAGOPUS_NOMENCLATURE_SPEC.md` and `PR_REVIEW_TEMPLATE.md`, and synchronized `docs/RELEASE_REGISTER.md`.

---

## Historical Releases (Paginated Archive)

<details>
<summary><strong>[v1.0.1 — v1.0.3 — 2026-11-25] Lagopus (Copy Tweaks & GitLab SHA-256 Mirror)</strong></summary>

### Updates
- `Lagopus_v1.0.1` (`bdd8c7b`): Set hero location to Nairobi, Kenya and refine beyond line.
- `Lagopus_v1.0.2` (`d6f65aa`): Add clean GitLab CI and GitHub-to-GitLab mirror workflow.
- `Lagopus_v1.0.3` (`4ba2fc7`): Sync working tree via `rsync` in GitLab mirror for SHA-1 to SHA-256 compatibility.

</details>

<details>
<summary><strong>[v1.0.0 — 2026-11-25] Lagopus (Ted Mwai × Edulis SSH Profile Rewrite)</strong></summary>

### Architectural Updates
- Replaced legacy CV-style `readme.md` and unconfigured `tedtencent.yml` boilerplate with a deterministic profile generator backed by `data/profile.json`.
- Structured works into **Shipped** (past), **In Flight** (present), and **On the Horizon** (future) lanes with strict `PRIVATE` labelling and zero private repository hyperlinks.
- Embedded the **Edulis Secure Systems Hub Limited** institutional charter and **TedCraft** publication attribution (`TedCraft, a publication of Edulis Secure Systems Hub Limited`).
- Added `.github/workflows/profile-ci.yml` (drift, selftest, unit tests, SVG XML, secret scan) and `.github/workflows/tedcraft-feed.yml` (weekly Monday 06:00 UTC RSS refresh).

</details>
