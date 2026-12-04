# Master Development Tracks & Composite Index Score (CIS) Framework

[![Framework Version](https://img.shields.io/badge/CIS_Framework-v2.0.0-0969DA?style=flat-square&logo=github)](#)
[![Score Ceiling](https://img.shields.io/badge/Max_Score_Cap-95.0%20%2F%20100-8957E5?style=flat-square)](#)
[![Tracks Supported](https://img.shields.io/badge/Dev_Tracks-8_Domains-2DA44E?style=flat-square)](#)
[![Telemetry Standard](https://img.shields.io/badge/Telemetry-SemVer_%2B_CI_Verified-1F883D?style=flat-square)](#)
[![License](https://img.shields.io/badge/Governance-Portfolio_Standard-57606A?style=flat-square)](#)

A standardized, non-saturating, multi-domain telemetry framework for measuring, tagging, and tracking repository maturity, architectural depth, and commercial/engineering readiness across an entire product portfolio.

---

## Visual Status & Tier Legend

Use consistent visual indicators across all portfolio `README.md` headers so engineering, product, and commercial stakeholders can assess repository health in under 5 seconds.

### 1. Composite Score & Health Indicators

| Indicator | Score Band | Visual Bar | Maturity State | Release Policy & Gate |
| :---: | :---: | :--- | :--- | :--- |
| ⚪ | `00.0 – 49.9` | `████░░░░░░` | **Pre-Alpha / Conceptual** | Exploration, spikes, and unvalidated RFCs; breaking changes expected. |
| 🟡 | `50.0 – 69.9` | `██████░░░░` | **Alpha / Early Validation** | Core hypothesis proven; active iteration; gated or internal pilots only. |
| 🔵 | `70.0 – 81.9` | `████████░░` | **Beta / Launch-Ready** | Feature-complete core scope; automated tests/evals active; early adopters. |
| 🟢 | `82.0 – 89.9` | `█████████░` | **Production / Standard** | Hardened, benchmarked, documented, and proven in live workloads/GTM. |
| 🟣 | `90.0 – 95.0` | `██████████` | **Flagship / Battle-Tested** | Asymptotic ceiling (`95.0` cap); LTS stability, audited compliance, high adoption. |
| 🔴 | `Any (-Δ)` | `⚠️ REGRESSION` | **Penalty / Drift Alert** | Open critical CVE, failing CI/eval gate, or stale release (`>90d` inactive). |

### 2. Innovation & Maturity Spectrum Badges

| Spectrum Tier | Shields.io Badge Markdown | Intended Portfolio Usage |
| :--- | :--- | :--- |
| **Hypothetical** | `![Hypothetical](https://img.shields.io/badge/Tier-Hypothetical-8C959F?style=flat-square)` | Theoretical models, RFCs, and unbenchmarked architectural explorations. |
| **Bleeding-Edge** | `![Bleeding-Edge](https://img.shields.io/badge/Tier-Bleeding--Edge-CF222E?style=flat-square)` | Nightly/experimental APIs, high-churn frontiers, early protocol implementations. |
| **Cutting-Edge** | `![Cutting-Edge](https://img.shields.io/badge/Tier-Cutting--Edge-8250DF?style=flat-square)` | Modern-stack, state-of-the-art approaches with validated stability and benchmarks. |
| **Standard** | `![Standard](https://img.shields.io/badge/Tier-Standard-0969DA?style=flat-square)` | Spec-compliant, idiomatic, SemVer-locked, and safe for default adoption. |
| **Battle-Tested** | `![Battle-Tested](https://img.shields.io/badge/Tier-Battle--Tested-1A7F37?style=flat-square)` | Proven at scale in production with high critical-path coverage and zero critical debt. |

---

## Scoring Methodology & Version Tracking

Every repository declares a **Development Track** in `.portfolio/cis.json`, is evaluated across **4 orthogonal dimensions**, and updates its `README.md` telemetry block automatically on every Git/SemVer release tag.

### Non-Saturating Formula (Hard Cap: `95.0 / 100`)

$$I_v = \min\Big(95.0,\; 100 \cdot \sum_{k=1}^{4} w_k \, \big(1 - e^{-\lambda_k x_{k,v}}\big) - P_v\Big)$$

* **Asymptotic Normalization ($1 - e^{-\lambda_k x_{k,v}}$):** Raw telemetry (test coverage, eval pass rates, user interviews, case studies) approaches `1.0` asymptotically—preventing artificial `100/100` scores.
* **Live Penalty Deduction ($P_v$):** Automatically deducts points for open critical/high bugs, unaddressed security advisories, failing eval/CI gates, or stale documentation.
* **Version Delta ($\Delta$):** Compares $I_v$ against $I_{v-1}$ (`▲ +2.4`, `▶ 0.0`, or `▼ -1.1`) to enforce transparent release accountability.

---

## Master Development Tracks & CIS Matrix

| Development Track | Primary Repo / Artifact Focus | Core CIS Dimensions (4 per Track) | Observable Signals & Scoring Basis (Cap: `95/100`) | Portfolio `README.md` Tags |
| :--- | :--- | :--- | :--- | :--- |
| **1. Idea & Concept Development** | RFCs, discovery notes, feasibility spikes, architecture proposals | 1. **Problem Clarity**<br>2. **Novelty & Angle**<br>3. **Feasibility Signal**<br>4. **Validation Evidence** | Defined pain point & target user; differentiation vs. existing art; technical/economic sanity check; user interviews, survey signals, or spike benchmarks. | `Hypothetical`<br>`Conceptual`<br>`Exploratory`<br>`RFC-Draft`<br>`Validated-Concept` |
| **2. Product Development (Problem–Solution & UX)** | User-facing apps, workflows, prototypes, design systems | 1. **Workflow Fit**<br>2. **Solution Scope**<br>3. **UX & Friction**<br>4. **Iteration Velocity** | End-to-end job-to-be-done completion; core vs. edge-case coverage; onboarding steps & task success rate; release cadence & feedback-loop turnaround. | `Prototype`<br>`Alpha`<br>`Beta`<br>`Cutting-Edge`<br>`User-Validated` |
| **3. Code & Engineering Development** | Libraries, SDKs, CLIs, backend services, core engines | 1. **Scope Coverage**<br>2. **Production Readiness**<br>3. **Differentiation**<br>4. **Practical Utility** | API/feature & doc completeness; CI pass rate, critical-path test coverage & zero critical CVEs; non-boilerplate architecture; setup speed & runnable examples. | `Bleeding-Edge`<br>`Cutting-Edge`<br>`Standard`<br>`Battle-Tested`<br>`Zero-Dependency` |
| **4. AI, Data & Agentic Systems** | Models, eval harnesses, RAG/agent workflows, data pipelines | 1. **Eval & Accuracy**<br>2. **Reproducibility**<br>3. **Latency & Cost Efficiency**<br>4. **Guardrail & Drift Control** | Benchmark/eval pass rates against golden datasets; deterministic seeds & pipeline versioning; token/compute cost per task; hallucination/regression monitoring. | `Experimental`<br>`Benchmarked`<br>`Deterministic`<br>`Guardrailed`<br>`Production-Grade` |
| **5. Product Marketing & Sales Enablement** | Launch kits, positioning docs, pitch repos, demo sandboxes, ROI tools | 1. **Positioning Clarity**<br>2. **ICP & Persona Fit**<br>3. **Proof & Trust Depth**<br>4. **Conversion Readiness** | Crisp value prop & competitive contrast; alignment to buyer roles & use cases; case studies, benchmarks & objection handling; self-serve demo & CTA friction. | `Draft-Messaging`<br>`Field-Tested`<br>`Launch-Ready`<br>`Sales-Enabled`<br>`Proven-GTM` |
| **6. Platform, Infra & DevOps** | IaC modules, CI/CD templates, deployment blueprints, observability stacks | 1. **Reliability & Resilience**<br>2. **Automation Coverage**<br>3. **Security & Compliance**<br>4. **Portability** | Recovery/failover guarantees & uptime track record; zero-touch provisioning & rollback support; least-privilege defaults & policy checks; multi-cloud/env support. | `Hardened`<br>`Zero-Touch`<br>`Multi-Cloud`<br>`Enterprise-Ready`<br>`Battle-Tested` |
| **7. Ecosystem, Integrations & Extensibility** | Plugins, connectors, webhooks, third-party adapters, developer portals | 1. **Interface Stability**<br>2. **Connector Breadth**<br>3. **Composability**<br>4. **Partner / Dev Adoption** | SemVer adherence & backward compatibility; supported platforms/protocols; clean hook/plugin boundaries; active installs, forks, or external extensions. | `Extensible`<br>`Interoperable`<br>`Spec-Compliant`<br>`Plugin-Ready`<br>`Ecosystem-Standard` |
| **8. Portfolio-Wide Hybrid Rule (Multi-Purpose Repos)** | Full-stack products or monorepos spanning code, product, and GTM | 1. **Clarity & Fit** *(Universal)*<br>2. **Execution & Proof** *(Universal)*<br>3. **Track Depth A** *(Domain-specific)*<br>4. **Track Depth B** *(Domain-specific)* | **Universal:** Problem/audience clarity + verified evidence (tests, evals, or user proof).<br>**Domain-specific:** Pulls 2 dimensions from the repo's primary track (e.g., *Production Readiness* for code, *Conversion Readiness* for GTM). | `Hybrid-Alpha`<br>`Full-Lifecycle`<br>`Cutting-Edge`<br>`Standard`<br>`Portfolio-Flagship` |

---

## Drop-In `README.md` Telemetry Templates (One Per Dev Track)

Copy and paste the matching visual block directly below the main title of any repository's `README.md` and update values on each release tag.

---

### Track 1: Idea & Concept Development — `README.md` Template

### 🔵 Portfolio CIS · `v0.3.0` (`Idea & Concept Development`)

![CIS Score](https://img.shields.io/badge/CIS-72.4%20%2F%20100_(cap_95)-0969DA?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B11.4_vs_v0.2.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Validated--Concept-8250DF?style=flat-square)
![Tag](https://img.shields.io/badge/Mode-Exploratory-57606A?style=flat-square)

> **Executive Signal:** Throwaway Rust spike proving sub-2ms merge latency on 50k offline records across simulated packet loss.

| Dimension | Score | Visual Bar | Evidence (`v0.3.0`) |
| :--- | :---: | :---: | :--- |
| **Problem Clarity** | `80 / 95` | `████████░░` | Mobile bandwidth & offline conflict failure modes quantified |
| **Novelty & Angle** | `76 / 95` | `████████░░` | Hybrid delta-compression clock outperforms standard Merkle sync |
| **Feasibility Signal** | `74 / 95` | `███████░░░` | Working throwaway spike benchmarked at `<2ms` merge p95 |
| **Validation Evidence** | `60 / 95` | `██████░░░░` | Validated across 6 external design-partner architecture reviews |

---

### Track 2: Product Development (Problem–Solution & UX) — `README.md` Template

### 🟢 Portfolio CIS · `v1.2.0` (`Product Development`)

![CIS Score](https://img.shields.io/badge/CIS-83.6%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B12.1_vs_v0.7.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Cutting--Edge-8250DF?style=flat-square)
![Tag](https://img.shields.io/badge/Status-User--Validated-0969DA?style=flat-square)

> **Executive Signal:** General-availability multi-currency invoice reconciliation app with rule-based auto-matching and accountant portals.

| Dimension | Score | Visual Bar | Evidence (`v1.2.0`) |
| :--- | :---: | :---: | :--- |
| **Workflow Fit** | `88 / 95` | `█████████░` | 92% end-to-end close task completion across 40+ test teams |
| **Solution Scope** | `82 / 95` | `████████░░` | 12 currencies, multi-entity ledgers, and full audit log shipped |
| **UX & Friction** | `84 / 95` | `█████████░` | Zero-config bank OAuth; median onboarding reduced to 90 seconds |
| **Iteration Velocity** | `80 / 95` | `████████░░` | 10-day release cadence with `<24h` triage on user-reported friction |

---

### Track 3: Code & Engineering Development — `README.md` Template

### 🟢 Portfolio CIS · `v2.4.0` (`Code & Engineering Development`)

![CIS Score](https://img.shields.io/badge/CIS-87.2%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B8.8_vs_v1.1.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Battle--Tested-1A7F37?style=flat-square)
![Tag](https://img.shields.io/badge/Footprint-Zero--Dependency-0969DA?style=flat-square)

> **Executive Signal:** High-throughput JIT-compiled schema validation library with constant-memory streaming mode and strict SemVer guarantees.

| Dimension | Score | Visual Bar | Evidence (`v2.4.0`) |
| :--- | :---: | :---: | :--- |
| **Scope Coverage** | `88 / 95` | `█████████░` | Full JSON Schema Draft 2020-12 parity, streaming API, complete docs |
| **Production Readiness** | `91 / 95` | `██████████` | 96% critical-path test coverage, fuzz-tested, 0 open CVEs (`SECURITY.md`) |
| **Differentiation** | `81 / 95` | `████████░░` | Zero dependencies, `<3kB` gzipped footprint, 4.2x faster than reflection |
| **Practical Utility** | `89 / 95` | `█████████░` | Single-command install, 8 runnable recipes, automated migration codemods |

---

### Track 4: AI, Data & Agentic Systems — `README.md` Template

### 🟢 Portfolio CIS · `v1.6.0` (`AI, Data & Agentic Systems`)

![CIS Score](https://img.shields.io/badge/CIS-84.8%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B7.9_vs_v1.0.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Guardrailed-8250DF?style=flat-square)
![Tag](https://img.shields.io/badge/Evals-Benchmarked_%26_Deterministic-0969DA?style=flat-square)

> **Executive Signal:** Hybrid small-model router and citation-verifier RAG pipeline delivering sub-second enterprise knowledge triage.

| Dimension | Score | Visual Bar | Evidence (`v1.6.0`) |
| :--- | :---: | :---: | :--- |
| **Eval & Accuracy** | `87 / 95` | `█████████░` | 93.1% groundedness pass rate on 500-case golden multi-hop eval suite |
| **Reproducibility** | `85 / 95` | `█████████░` | Pinned model snapshots, prompt hashes, and full OpenTelemetry trace replay |
| **Latency & Cost Efficiency** | `86 / 95` | `█████████░` | 890ms p95 latency; semantic caching cuts token spend by 42% |
| **Guardrail & Drift Control** | `81 / 95` | `████████░░` | Automated citation verifier, PII redaction, and weekly eval drift gates |

---

### Track 5: Product Marketing & Sales Enablement — `README.md` Template

### 🟢 Portfolio CIS · `v1.4.0` (`Product Marketing & Sales Enablement`)

![CIS Score](https://img.shields.io/badge/CIS-83.5%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B8.7_vs_v1.0.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Sales--Enabled-8250DF?style=flat-square)
![Tag](https://img.shields.io/badge/GTM-Launch--Ready_%26_Field--Tested-0969DA?style=flat-square)

> **Executive Signal:** Full GTM launch kit featuring persona battlecards, interactive ROI calculator, security pack, and 15-minute guided POC repo.

| Dimension | Score | Visual Bar | Evidence (`v1.4.0`) |
| :--- | :---: | :---: | :--- |
| **Positioning Clarity** | `85 / 95` | `█████████░` | Unified value narrative validated across 15+ buyer discovery calls |
| **ICP & Persona Fit** | `84 / 95` | `█████████░` | Tailored battlecards and playbooks for DevOps, AppSec, and VP Eng |
| **Proof & Trust Depth** | `81 / 95` | `████████░░` | 4 quantified ROI case studies, SOC2 brief, and reproducible benchmarks |
| **Conversion Readiness** | `84 / 95` | `█████████░` | Zero-signup interactive sandbox + 15-minute self-serve POC template |

---

### Track 6: Platform, Infra & DevOps — `README.md` Template

### 🟢 Portfolio CIS · `v2.0.0` (`Platform, Infra & DevOps`)

![CIS Score](https://img.shields.io/badge/CIS-87.8%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B8.3_vs_v1.3.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Hardened-1A7F37?style=flat-square)
![Tag](https://img.shields.io/badge/Ops-Enterprise--Ready_%26_Zero--Touch-0969DA?style=flat-square)

> **Executive Signal:** Zero-trust GitOps infrastructure blueprint with automated canary rollbacks, OPA policy gates, and chaos-tested DR drills.

| Dimension | Score | Visual Bar | Evidence (`v2.0.0`) |
| :--- | :---: | :---: | :--- |
| **Reliability & Resilience** | `90 / 95` | `██████████` | Verified RPO `<1m`, RTO `<5m` in chaos drills; `<60s` automated canary rollback |
| **Automation Coverage** | `89 / 95` | `█████████░` | Zero-touch bootstrap from bare cloud account to prod + ephemeral PR envs |
| **Security & Compliance** | `88 / 95` | `█████████░` | CIS benchmark enforcement, OPA policy gates, SBOM signing, keyless OIDC |
| **Portability** | `84 / 95` | `█████████░` | Cloud-agnostic OpenTofu/Helm modules verified on AWS, GCP, and local Kind |

---

### Track 7: Ecosystem, Integrations & Extensibility — `README.md` Template

### 🟢 Portfolio CIS · `v2.0.0` (`Ecosystem, Integrations & Extensibility`)

![CIS Score](https://img.shields.io/badge/CIS-85.6%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B8.5_vs_v1.2.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Spec--Compliant-0969DA?style=flat-square)
![Tag](https://img.shields.io/badge/Architecture-Interoperable_%26_Plugin--Ready-8250DF?style=flat-square)

> **Executive Signal:** CloudEvents- and OpenTelemetry-compatible integration runtime with sandboxed plugins, 35+ adapters, and CLI generator.

| Dimension | Score | Visual Bar | Evidence (`v2.0.0`) |
| :--- | :---: | :---: | :--- |
| **Interface Stability** | `89 / 95` | `█████████░` | Strict SemVer, automated contract tests, and backward-compatible v1 bridge |
| **Connector Breadth** | `86 / 95` | `█████████░` | 35+ verified first- and third-party adapters across CRM, auth, and messaging |
| **Composability** | `86 / 95` | `█████████░` | Declarative YAML pipeline chaining + hot-reloadable permission-isolated plugins |
| **Partner / Dev Adoption** | `81 / 95` | `████████░░` | 28+ active community packages and official partner certification program live |

---

### Track 8: Portfolio-Wide Hybrid Rule (Multi-Purpose Repos) — `README.md` Template

### 🟢 Portfolio CIS · `v1.8.0` (`Hybrid · Code + Infra + GTM`)

![CIS Score](https://img.shields.io/badge/CIS-85.9%20%2F%20100_(cap_95)-1A7F37?style=flat-square)
![Delta](https://img.shields.io/badge/Delta-%E2%96%B2_%2B7.7_vs_v1.1.0-1A7F37?style=flat-square)
![Tier](https://img.shields.io/badge/Tier-Portfolio--Flagship-8957E5?style=flat-square)
![Tag](https://img.shields.io/badge/Scope-Full--Lifecycle-0969DA?style=flat-square)

> **Executive Signal:** End-to-end product monorepo unifying the core runtime engine, multi-region IaC deployment stack, and self-serve buyer sandbox.

| Dimension | Score | Visual Bar | Evidence (`v1.8.0`) |
| :--- | :---: | :---: | :--- |
| **Clarity & Fit** *(Universal)* | `88 / 95` | `█████████░` | Cohesive positioning validated across engineering users and enterprise buyers |
| **Execution & Proof** *(Universal)* | `87 / 95` | `█████████░` | 92% critical-path test coverage, audited security posture, 6 ROI case studies |
| **Reliability & Resilience** *(Infra)* | `85 / 95` | `█████████░` | Multi-region active-active IaC blueprints with automated health-check rollback |
| **Proof & Trust Depth** *(GTM)* | `84 / 95` | `█████████░` | Public SLA commitments, third-party benchmarks, and 15-minute self-serve POC |

---

## Machine-Readable Portfolio Config (`.portfolio/cis.json`)

Store a versioned snapshot in every repository so GitHub Actions can validate score caps (`≤ 95.0`), compute deltas, and auto-update `README.md` badges on release tags.

```json
{
  "$schema": "[https://portfolio.internal/schemas/cis-v2.json](https://portfolio.internal/schemas/cis-v2.json)",
  "repo": "core-schema-validator",
  "track": "code-engineering",
  "version": "2.4.0",
  "previous_version": "1.1.0",
  "score_cap": 95.0,
  "composite_index": 87.2,
  "delta": 8.8,
  "status_indicator": "green",
  "tier": "Battle-Tested",
  "tags": ["Standard", "Battle-Tested", "Zero-Dependency"],
  "penalties_applied": 0.0,
  "dimensions": [
    { "name": "Scope Coverage", "weight": 0.25, "score": 88.0, "max": 95.0 },
    { "name": "Production Readiness", "weight": 0.30, "score": 91.0, "max": 95.0 },
    { "name": "Differentiation", "weight": 0.20, "score": 81.0, "max": 95.0 },
    { "name": "Practical Utility", "weight": 0.25, "score": 89.0, "max": 95.0 }
  ]
}
```
