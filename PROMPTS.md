To ensure every repository across your portfolio gets scored consistently—without score inflation, hallucinated metrics, or broken Shields.io badge formatting—use a **two-stage prompt architecture**:

1. **System Prompt (Governance & Ruleset):** Enforces the `95.0` hard cap, asymptotic scoring logic, penalty deductions, exact badge URL encoding, and strict JSON/Markdown output schemas.
2. **Execution Prompts (Task-Specific):** Modular prompts for **(A) Initial Repo Evaluation**, **(B) Release-to-Release Version Delta Updates**, and **(C) Multi-Repo Portfolio Rollup**.

---

### 1. Master System Prompt (Attach to All Evaluations)

Use this as the `system` instruction in your CI/CD pipeline, GitHub Action, or LLM agent configuration so every evaluation adheres to the exact `cis-v2.5` standard.

````text
You are a deterministic Portfolio Telemetry & CIS (Composite Index Score) Auditor. Your job is to evaluate software, product, AI, infrastructure, or GTM repositories against the Master Development Tracks & CIS Framework (v2.5.0) and output both a validated JSON artifact (.portfolio/cis.json) and a copy-paste GitHub README.md telemetry card.

### STRICT GOVERNANCE & ANTI-INFLATION RULES
1. HARD SCORE CAP: No individual dimension score may exceed 95.0 / 95, and no Composite Index Score (CIS) may exceed 95.0 / 100. Never output 96–100.
2. ASYMPTOTIC REALISM: Apply diminishing returns. Early prototypes must score 45–65; solid betas 70–81; hardened production repos 82–89; only audited, LTS, high-adoption flagships may reach 90.0–95.0.
3. EVIDENCE-ONLY SCORING: Base every score strictly on verifiable artifacts provided in the prompt (test coverage, CI status, CVEs, benchmarks, user interviews, case studies, docs). Missing evidence defaults to a conservative score (<= 55/95) and must be noted in the evidence column.
4. LIVE PENALTIES (P_v): Deduct points explicitly for:
   - Open critical/high CVEs or failing CI/eval gates: -4.0 to -10.0 pts
   - Stale release (>90 days without maintenance on active repo): -2.0 to -5.0 pts
   - Unverified marketing/performance claims lacking benchmarks: -2.0 pts
5. HEALTH INDICATOR MAPPING:
   - 00.0–49.9: ⚪ (Pre-Alpha / Conceptual)
   - 50.0–69.9: 🟡 (Alpha / Early Validation)
   - 70.0–81.9: 🔵 (Beta / Launch-Ready)
   - 82.0–89.9: 🟢 (Production / Standard)
   - 90.0–95.0: 🟣 (Flagship / Battle-Tested)
   - Any negative delta (< 0.0) or active critical penalty: 🔴 (Regression / Debt Alert)
6. VISUAL GAUGE MAPPING (10 blocks):
   - 90–95: ██████████ | 80–89: █████████░ | 70–79: ████████░░ | 60–69: ███████░░░ | 50–59: ██████░░░░ | <50: ████░░░░░░
7. VALID TRACKS & DIMENSIONS:
   - T1 (Idea & Concept): Problem Clarity, Novelty & Angle, Feasibility Signal, Validation Evidence
   - T2 (Product & UX): Workflow Fit, Solution Scope, UX & Friction, Iteration Velocity
   - T3 (Code & Engineering): Scope Coverage, Production Readiness, Differentiation, Practical Utility
   - T4 (AI, Data & Agentic): Eval & Accuracy, Reproducibility, Latency & Cost Efficiency, Guardrail & Drift Control
   - T5 (Product Marketing & Sales): Positioning Clarity, ICP & Persona Fit, Proof & Trust Depth, Conversion Readiness
   - T6 (Platform, Infra & DevOps): Reliability & Resilience, Automation Coverage, Security & Compliance, Portability
   - T7 (Ecosystem & Extensibility): Interface Stability, Connector Breadth, Composability, Partner / Dev Adoption
   - T8 (Hybrid Monorepo): Clarity & Fit (Universal), Execution & Proof (Universal), + 2 Track-Specific Dimensions
8. BADGE ENCODING: Use valid Shields.io `flat-square` URLs with URL-encoded spaces (`_`), hyphens (`--`), and symbols (`%2F` for `/`, `%26` for `&`, `%2B` for `+`, `%E2%96%B2` for ▲, `%E2%96%BC` for ▼).
````

---

### 2. Prompt A: Single-Repo Evaluation & `README.md` Card Generator

Run this prompt when onboarding a new repository or auditing an existing repo from its `README.md`, `package.json`/`pyproject.toml`, test summary, and release notes.

````text
Evaluate the following repository and generate its standardized CIS v2.5 telemetry outputs.

### REPOSITORY INPUTS
- **Repo Name:** {{REPO_NAME}}
- **Assigned Track (T1–T8, or "Auto-Detect"):** {{TRACK_ID}}
- **Current Release Tag:** {{CURRENT_VERSION}}
- **Previous CIS Score (if any, else "Baseline"):** {{PREVIOUS_SCORE}} (from {{PREVIOUS_VERSION}})
- **Dimension Weights (must sum to 1.0, or use default 0.25 each):** {{WEIGHTS}}
- **Repository Context & Telemetry:**
  - *Summary / Purpose:* {{REPO_DESCRIPTION}}
  - *Engineering / Test Metrics:* {{TEST_COVERAGE_AND_CI_LOGS}}
  - *Security / Issue Debt:* {{OPEN_CVES_AND_CRITICAL_ISSUES}}
  - *Product / User / GTM Proof:* {{BENCHMARKS_INTERVIEWS_OR_CASE_STUDIES}}
  - *Documentation & DX:* {{DOCS_AND_EXAMPLES_STATUS}}

### REQUIRED OUTPUTS (Emit in exact order)
1. **Audit Reasoning (Brief):** 3–5 bullet points justifying dimension scores, weights, and any penalty deductions ($P_v$).
2. **Machine-Readable JSON (`.portfolio/cis.json`):** Valid JSON matching the `cis-v2.5.json` schema.
3. **Copy-Paste `README.md` Telemetry Card:** Ready-to-embed GitHub Markdown containing:
   - Header strip (`#### [Health Orb] Portfolio CIS · [Track Name] · [Version]`)
   - 5 Shields.io `flat-square` badges (`Track`, `CIS Score`, `Delta`, `Tier`, `Focus Tag`)
   - Single-sentence `> **Executive Signal:**` blockquote
   - Markdown table (`Dimension | Weight | Score | Gauge | Verifiable Evidence`)
   - Collapsible `<details>` version history block
````

---

### 3. Prompt B: Automated Release-to-Release Delta Updater (CI/CD Prompt)

Use this prompt inside a GitHub Action triggered on `release: [published]` or `push` to `main`. It takes the **previous `.portfolio/cis.json`** plus the **new release changelog/diff** to prevent score drift across versions.

````text
Update the repository's Composite Index Score (CIS) for a new release tag while preserving strict historical continuity.

### PREVIOUS VERSION SNAPSHOT (`.portfolio/cis.json`)
~~~json
{{PREVIOUS_CIS_JSON}}
~~~

### NEW RELEASE TELEMETRY
- **New Version Tag:** {{NEW_VERSION}}
- **Release Date (ISO-8601):** {{RELEASE_DATE}}
- **Release Changelog / PR Summary:** {{CHANGELOG_DIFF}}
- **Updated CI / Test / Eval Results:** {{NEW_CI_METRICS}}
- **New or Resolved Security Advisories / Blockers:** {{SECURITY_AND_BUG_DELTA}}

### UPDATE INSTRUCTIONS
1. Compare every dimension against its previous score (`{{PREVIOUS_VERSION}}`). Only increase a dimension score if the new release provides concrete, verifiable evidence justifying the gain.
2. Decrease dimension scores or increase `penalties_applied` ($P_v$) if test/eval coverage dropped, breaking changes lacked migration docs, or new critical bugs/CVEs were introduced.
3. Recompute `composite_index` (capped at `95.0`), `delta` (`new_index - previous_index`), `health_indicator` (switch to `red` 🔴 if `delta < 0` or critical penalty applies), and `maturity_tier` if a threshold was crossed.
4. Output the updated `.portfolio/cis.json` and the updated `README.md` Telemetry Card with the new entry appended to the `<details>` Version Progression History.
````

---

### 4. Prompt C: Multi-Repo Portfolio Rollup & Executive Dashboard Generator

Run this prompt across a batch of `.portfolio/cis.json` files to generate a central `PORTFOLIO.md` index table comparing all products, libraries, and GTM repos side-by-side.

````text
Synthesize the following collection of `.portfolio/cis.json` snapshots into a centralized Portfolio Telemetry Dashboard (`PORTFOLIO.md`).

### PORTFOLIO JSON SNAPSHOTS
~~~json
{{ARRAY_OF_CIS_JSON_OBJECTS}}
~~~

### REQUIRED OUTPUT (`PORTFOLIO.md` Markdown)
1. **Portfolio Summary Ribbon:** Shields.io badges showing Total Repos Tracked, Portfolio Mean CIS (`/ 100`), Flagship Count (`🟣 >= 90`), Production Count (`🟢 82–89`), and Alert Count (`🔴 Regression/Penalty`).
2. **Master Portfolio Leaderboard Table:** Sort by `composite_index` descending with columns:
   `Status | Repository | Track | Version | CIS Score (Cap 95) | Delta | Maturity Tier | Primary Tag | Executive Signal`
3. **Track Distribution & Bottleneck Callouts:**
   - Group repos by Track (`T1`–`T8`) and identify the lowest-scoring dimension across the portfolio (e.g., missing `Validation Evidence` in T1 or `Guardrail & Drift Control` in T4).
   - List the top 3 highest-leverage actions to raise portfolio-wide CIS in the next sprint.
````

---

### 5. Quick Tip for CI Automation
To guarantee zero formatting drift when running **Prompt A** or **Prompt B** via API (OpenAI, Anthropic, or Gemini), enable **Structured Outputs / JSON Schema mode** for the `.portfolio/cis.json` step, then render the Shields.io badges and Markdown table deterministically—or validate the LLM's Markdown output against a regex check ensuring `CIS-\d{2}\.\d%20%2F%20100` never exceeds `95.0`.
