# QRM Agent — Reference Architecture & Deterministic Logic Specification

| Field | Value |
|---|---|
| **Document ID** | PQIMS-SPEC-QRM-001 |
| **Version** | 1.1 — Consolidated (supersedes v1.0 and the v1.1 formality delta) |
| **Status** | DRAFT — pending site calibration and Quality Unit approval |
| **Owner** | PQIMS Compliance Architecture |
| **Regulatory anchors** | ICH Q9(R1), ICH Q10, EU GMP Annex 11 / 21 CFR Part 11, ALCOA+, GAMP 5 (2nd ed.) / CSA |
| **Default tool / scales** | FMEA / FMECA, ordinal scales 1–5 (configurable) |
| **Reference scenario** | Data integrity failure in a non-sterile QC laboratory |

---

## 0. Purpose, Scope, and Design Principles

This specification defines a **hybrid neuro-symbolic QRM agent**: an LLM provides semantic, advisory capability; a **deterministic engine** owns every decision-critical computation and gate; a **human** owns classification authority and acceptance. Risk **Formality** is a first-class, computed input that governs tool selection, team composition, documentation, approval authority, review cadence, and knowledge-capture obligations.

### 0.1 Governing principles

1. **The LLM reads numbers; it never writes decision-critical numbers.** It proposes controlled categories, drafts rationale, and extracts entities. Numeric scores, bands, formality levels, and gates are derived exclusively by the engine from versioned data.
2. **Formality = f(Impact, Uncertainty, Complexity)** — not f(risk) alone. A low-risk but novel, data-poor process may warrant higher formality than a well-understood high-risk process. This is the ICH Q9(R1) formality continuum operationalized.
3. **Two orthogonal decision axes.** *Acceptability* (is the risk tolerable?) and *Formality* (how much rigor is required?) are computed independently. An acceptable risk may still require formal treatment.
4. **Human-gated by design.** No path reaches `APPROVED` without the required electronic signature(s). The agent is advisory; it never executes or closes records autonomously.
5. **Knowledge is a closed loop.** No assessment closes without writing structured knowledge back; accumulated knowledge and new signals feed the next cycle's uncertainty, occurrence priors, and detectability evidence.
6. **Single policy source.** All effort, documentation, team, authority, and review parameters are read from versioned policy objects — never hardcoded in code paths or prompts.

### 0.2 Assumptions (configurable, pending QU approval)

- Default assessment tool: FMEA/FMECA with S, O, D on 1–5 scales (RPN range 1–125).
- Default bands: **HIGH ≥ 60**, **MEDIUM 25–59**, **LOW ≤ 24**.
- All thresholds, rubrics, formality profiles, and tool registries are **site-configurable defaults** requiring Quality Unit approval and version pinning before use.

### 0.3 Success criteria (verified in Section 13)

1. No decision-critical numeric value originates from the LLM.
2. Formality is monotone in its drivers; floors bind; every downstream decision reads the Formality Profile.
3. Tool selection = scientific fit ∩ formality ∩ data sufficiency, with a documented scientific rationale.
4. Every acceptance path includes the required human e-signature(s).
5. No closure without knowledge capture; the knowledge loop feeds back into formality.
6. Decision replay from frozen inputs and pinned versions is bit-identical.

---

## 1. Architecture Overview

### 1.1 Actors

| Actor | Role | Authority |
|---|---|---|
| **LLM (probabilistic, advisory)** | Parse narratives, extract failure modes, propose controlled categories + rationale + evidence, draft tool-selection rationale and control proposals, render narrative summaries | None over scores, bands, formality, tools, acceptance |
| **Deterministic engine** | Schema/vocabulary/evidence validation; derive scores from rubrics; compute RPN/bands/flags; compute formality; enforce tool admissibility and profile requirements; state machine; audit append; scheduling | Exclusive over computation and gates |
| **Human (HITL)** | Confirm risk question and triage drivers; select tool from admissible set; review/override categories with justification; accept residual risk via e-signature; independent challenge at F4 | Classification and acceptance authority |

### 1.2 The Knowledge ∞ Loop

```
        RISK CYCLE                            KNOWLEDGE CYCLE
  Initiate → Assess → Control            Capture → Curate → Apply
       ↑         │                            ↑         │
       │         ▼                            │         ▼
   Review ← Accept / Monitor ───────┐   ┌───── (U, O-priors, D-evidence, C)
                                    ▼   ▼
                             ╔══════════════════╗
                             ║    K × F  GATE   ║   ← intersection of the ∞
                             ║ Knowledge ⇄ Formality ║
                             ╚══════════════════╝
```

At the **K×F Gate**, knowledge reduces uncertainty (which may reduce formality through a gated path), and higher formality generates stronger evidence (which enriches knowledge). New signals (control escapes, recurring deviations, regulatory alerts) raise uncertainty or reopen assessment and escalate formality automatically.

### 1.3 Two-phase formality

1. **Triage (pre-tool):** hazard taxonomy + knowledge state + process complexity → provisional formality `F_prov` → admissible tool set.
2. **Reconciliation (post-assessment):** if assessed risk/complexity exceeds the triage assumption, formality is **escalated automatically** and the assessment re-runs at the higher level. **Formality is never auto-downgraded.**

---

## 2. Separation of Duties

| Task | LLM | Engine | Human |
|---|---|---|---|
| Draft risk question | ✍️ proposes | checks completeness | ✅ confirms |
| Triage drivers I/U/C | ✍️ proposes categories + evidence | derives values from KB/registry; enforces floors | ✅ reviews/overrides with justification |
| Compute formality level | 🚫 | ⚙️ exclusive | — |
| Select risk tool | ✍️ drafts comparative scientific rationale | ⚙️ computes admissible set; rejects out-of-set choices | ✅ selects from admissible set |
| Identify failure modes | ✍️ proposes | validates taxonomy/evidence | ✅ reviews |
| Propose S/O/D classes | ✍️ controlled enums only | 🚫 rejects any LLM-supplied numeric score | ✅ overrides with justification |
| Derive scores / compute RPN / bands / flags | 🚫 | ⚙️ exclusive | — |
| Propose controls | ✍️ proposes | validates type and permitted effect | ✅ approves |
| Re-score residual risk | 🚫 | ⚙️ only after verified control evidence | — |
| Accept residual risk | 🚫 | enforces authority ladder | ✅ e-signature |
| Schedule review / capture knowledge | 🚫 | ⚙️ exclusive | — |

---

## 3. Data Contracts

LLM output enters the system only as schema-conformant JSON. Any deviation is rejected automatically.

### 3.1 Triage contract (fields)

`record_id`, `source_event`, `risk_question`, `hazard_category`, `process_context`, proposed `impact_class`, `uncertainty_class`, `complexity_class` (controlled enums), `rationale`, `evidence_refs[]`, `llm_meta{model, model_version, prompt_hash, output_hash}`.

> Uncertainty and complexity are **derived by the engine** from the Knowledge Base and Process Registry; the LLM may propose categories with evidence, but the engine resolves the authoritative values.

### 3.2 Assessment proposal contract (example)

```json
{
  "agent_id": "A-QRM",
  "record_id": "QRA-2026-0091",
  "source_event": "DEV-2026-0143",
  "tool_id": "FMECA",
  "formality_level": "F3",
  "risk_question": "What is the risk to product quality and patients from release decisions based on assay results generated with the audit trail disabled and unreviewed manual integration?",
  "failure_modes": [{
    "fm_id": "FM-01",
    "hazard_category": "DATA_INTEGRITY",
    "description": "Erroneous assay result accepted due to undetected manual integration",
    "proposed": {
      "severity_class": "S5_PATIENT_HARM",
      "occurrence_class": "O3_OCCASIONAL",
      "detection_class": "D4_UNLIKELY",
      "rationale": "Four manual integrations in six months; audit trail disabled per CDS configuration export",
      "evidence_refs": ["DEV-2026-0143", "CDS-CFG-EXP-077"]
    }
  }],
  "llm_meta": { "model": "...", "model_version": "...", "prompt_hash": "sha256:...", "output_hash": "sha256:..." }
}
```

**Note:** the LLM contract contains **no numeric S/O/D fields** — only controlled categories, rationale, and resolvable evidence references.

---

## 4. Formality Engine

### 4.1 Drivers (evidence-anchored)

| Driver | Measures | Deterministic anchor |
|---|---|---|
| **I — Impact** | Potential patient / CQA / compliance / supply impact | Hazard taxonomy: patient harm = 5; critical CQA failure = 4; documentary impact = 2 |
| **U — Uncertainty** | Knowledge gap and data quality | U1: rich validated history + established science; U3: partial data; U5: novel process, no data. **Resolved from the Knowledge Base** |
| **C — Complexity** | Process / interface complexity | Process Registry: unit-operations count, cross-site interfaces, manual steps, technology novelty |

### 4.2 Contribution lookup — `FORMALITY-DRIVERS-v1.0`

| Score | I contribution | U contribution | C contribution |
|---|---|---|---|
| 1 | F1 | F1 | F1 |
| 2 | F1 | F2 | F1 |
| 3 | F2 | F2 | F2 |
| 4 | F3 | F3 | F3 |
| 5 | F3 | F4 | F4 |

### 4.3 Formality rules (F-Series)

| ID | Rule | Action |
|---|---|---|
| **F-01** | I/U/C lack resolvable evidence | `INSUFFICIENT_FORMALITY_BASIS` → human path |
| **F-02** | `F_prov = max(F_I, F_U, F_C, Floors)` | **Monotonicity:** raising any driver never lowers F (testable property) |
| **F-03** | Hard floors: potential patient harm / critical DI / critical supply → **≥ F3**; (I = 5 ∧ U ≥ 4) → **F4** | No knowledge state or approval may go below a floor |
| **F-07** | Assessed result exceeds triage assumption | Escalate F, re-run with higher-formality tool, log `FORMALITY_ESCALATED` |
| **F-08** | Request to lower F | **Never automatic.** Only via the Knowledge Gate: two successful review cycles + evidence of reduced U + zero escapes + QA Head e-sign + respect floors + **one level only** |

> **Why `max` rather than a weighted average?** An average could dilute a high patient-harm impact with good data — regulatory indefensible. `max` + floors yields a monotone, transparent function whose every line is defensible before an inspector.

---

## 5. Formality Profile — the Policy Object (`FORMALITY-PROFILE-v1.0`)

Once F is computed, the engine loads the corresponding profile; **every downstream gate reads from it exclusively**.

| Parameter | F1 — Less Formal | F2 — Structured | F3 — Formal | F4 — Highly Formal |
|---|---|---|---|---|
| **Admissible tools** | Checklist, Risk Ranking, 5-Why | S×O Matrix, Simplified FMEA | FMEA/FMECA, HACCP, HAZOP | FMECA+FTA, extended HAZOP, quantitative |
| **Scoring mode** | Qualitative | Semi-quantitative | Semi-quant / quantitative with evidence | Quantitative where data support |
| **Team** | One qualified person + QA notify | Two functions (Process + QA) | ≥ 3 cross-functional | F3 team + **independent challenger** |
| **Evidence** | ≥ 1 reference | ≥ 2 references + rationale | Occurrence anchor + detection evidence | Quantitative anchor + sensitivity analysis |
| **Approval gate** | Process Owner + QA notify | QA Reviewer | QA Manager | QA Head (+ QP where applicable) |
| **Review period** | 365 d | 270 d | 180 d | 90 d |
| **Knowledge obligation** | Lesson learned | Basic KO | Full KO + knowledge gaps | Full KO + predictive calibration |
| **Mandatory artifacts** | Question + outcome | + tool rationale | + full matrix + residual | + independent challenge report |

**Unified enforcement rule:**

> **F-06:** Any state transition that fails to meet profile requirements (team, evidence, artifacts, signatures) → `BLOCKED: PROFILE_VIOLATION`. No bypass path exists.

**Profile-driven governance (corrections to v1.0):**

- Required approval authority = `higher_of(profile.approval_gate, band.approval_gate)`.
- Required review period = `min(profile.review_period, band.review_period)`.
- Scoring rules R-04/R-05 apply only when the profile scoring mode is semi-quantitative/quantitative. At F1 (qualitative), evaluation passes through the tool's **Evaluation Adapter** (a pure function mapping tool output → band + flags), preserving determinism.

---

## 6. Tool Registry and Selection

### 6.1 Registry (`TOOL-REGISTRY-v1.0`)

Each tool is a versioned object: `tool_id | fit_categories | formality_range | data_requirement | scoring_mode | team_req | evaluation_adapter`.

| Tool | Scientific fit | F range |
|---|---|---|
| Checklist / Risk Ranking | Simple prioritization, known low risks | F1–F2 |
| 5-Why / Fishbone | Causal analysis of a known event (not a full prospective assessment) | F1–F2 |
| Risk Matrix (S×O) | Semi-quantitative prioritization | F2 |
| FMEA / FMECA | Equipment/system/process failure modes; FMECA for high criticality | F2–F4 |
| HACCP | Contamination / product-safety hazards across process flow | F3 |
| HAZOP | Deviations from design intent in complex/novel processes | F3–F4 |
| FTA | Fault tree for a known critical event; paired with FMECA | F3–F4 |
| Scenario / Supply Risk Analysis | Product availability / supply (ICH Q9(R1)) | F2–F3 |

### 6.2 Deterministic admissibility

```
admissible = tools
  WHERE fit(hazard_category, risk_question_type, process_context) = TRUE   ← scientific rationale
    AND tool.F_min ≤ F_current ≤ tool.F_max                                ← formality
    AND data_coverage ≥ tool.data_requirement                              ← knowledge sufficiency
```

| ID | Rule | Action |
|---|---|---|
| **F-04** | `admissible = ∅` | **No improvisation.** Two governed options only: (a) raise F if a higher tool exists; (b) create a Knowledge Action + documented human decision. Log `NO_ADMISSIBLE_TOOL` |
| **F-05** | Tool selection | LLM drafts the comparative scientific rationale; **human selects only from the admissible set**; engine rejects any out-of-set choice (`TOOL_NOT_ADMISSIBLE`). Rationale artifact mandatory at F ≥ 2 |

**Data-sufficiency linkage:** if data are insufficient for a quantitative tool at F4, the tool is not silently downgraded. A **Knowledge Action** is recorded, an approved semi-quantitative variant is used, and a visible `DATA_LIMITATION` flag appears in the final report.

---

## 7. Assessment Rubrics — Versioned Data (`QRM-RUBRIC-v1.0`)

Rubrics live in the database, **not in prompts**. The engine maps category → score via exclusive lookup. Shown for FMEA/FMECA; other tools use their own adapters.

**Severity**

| Score | Class | Definition |
|---|---|---|
| 1 | S1_NEGLIGIBLE | No quality impact |
| 2 | S2_MINOR | Limited documentary/procedural deviation |
| 3 | S3_MODERATE | Non-critical CQA impact / rework |
| 4 | S4_MAJOR | CQA failure / batch rejection |
| 5 | S5_PATIENT_HARM | Potential patient harm / critical failure (DI, sterility) |

**Occurrence** (frequency anchors to minimize subjectivity, per ICH Q9(R1))

| Score | Anchor |
|---|---|
| 1 | < 1 / year |
| 2 | 1–3 / year |
| 3 | 4–11 / year |
| 4 | 1–3 / month |
| 5 | ≥ weekly |

**Detection**

| Score | Definition |
|---|---|
| 1 | Certain detection (effective automated controls) |
| 2–3 | Probable / moderate detection (documented human review) |
| 4 | Detection unlikely (audit trail disabled, no review) |
| 5 | No detection mechanism exists |

---

## 8. Deterministic Rules Engine (R-Series, `QRM-RULES-v1.1`)

Every rule is a pure, numbered, versioned function emitting a reason code into the audit trail.

| ID | Condition | Action |
|---|---|---|
| **R-01** | Output not schema-conformant | `REJECT_SCHEMA` |
| **R-02** | Any class without resolvable `evidence_refs` | `INSUFFICIENT_EVIDENCE` → human path |
| **R-03** | Class outside controlled vocabulary | `REJECT_VOCAB` |
| **R-04** | Validation passed; profile scoring mode semi-quant/quant | Derive S, O, D from rubrics only (ignore any LLM-supplied number) |
| **R-05** | — | `RPN = S × O × D` (integer) |
| **R-06** | RPN ≥ 60 / 25–59 / ≤ 24 | HIGH / MEDIUM / LOW *(QU-approved thresholds)* |
| **R-07** | S = 5 | `CRITICAL` flag regardless of RPN + mandatory CAPA link + QA Manager gate |
| **R-08** | D = 5 ∧ S ≥ 4 | Mandatory escalation (blind spot) |
| **R-09** | Control typed as containment/correction | Does not reduce O or D; recorded as immediate action only |
| **R-10** | Proposed S reduction without a hazard-elimination/redesign flag | `REJECT_RESCORE: SEVERITY_INVARIANT` |
| **R-11** | Residual re-score without verified implementation + effectiveness evidence | `BLOCK_RESCORE: UNVERIFIED_CONTROL` |
| **R-12** | Acceptance | Authority = `higher_of(profile.gate, band.gate)`; Part 11 e-signature |
| **R-13** | Approval | Review period = `min(profile.period, band.period)` |
| **R-14** | Any post-approval change | New revision + full rule re-run + re-approval |
| **R-15** | Every state transition | Append immutable audit record |
| **R-16** | Human override of an LLM-proposed class or triage driver | Permitted with written justification + e-sign; engine recomputes; floors and monotonicity still bind. **Human owns classification; engine owns arithmetic and gates** |

> **Why R-07/R-08 despite RPN?** RPN is blind to distribution: `5×2×2 = 20` and `2×5×2 = 20` — identical number, but the first is a patient-safety risk and the second an operational nuisance. Override rules inject the regulatory logic that a scalar product cannot express.

---

## 9. State Machine and Human Gates

| Transition | Trigger | Gate |
|---|---|---|
| `DRAFT → TRIAGED → FORMALITY_SET` | Engine (F-01→F-03) + human driver review | 👤 QA reviewer |
| `FORMALITY_SET → TOOL_SELECTED` | Engine admissibility (F-04/F-05) | 👤 human selects from admissible set |
| `TOOL_SELECTED → VALIDATED → EVALUATED` | Engine (R-01→R-08 / adapter) | automatic |
| `EVALUATED → CONTROLS_REQUIRED` | HIGH / CRITICAL | automatic |
| Category / rationale review | Human (R-16) | 👤 QA reviewer |
| `CONTROLS_VERIFIED` | Engine (R-09→R-11) + evidence | automatic + evidence |
| `PENDING_APPROVAL → APPROVED` | Human (R-12) | 👤 e-signature (two components + meaning statement) |
| `MONITORING → REVIEW_DUE` | Scheduler (R-13) | automatic |
| F4 independent challenge | Profile requirement | 👤 independent reviewer |
| Any rejected branch | Engine | → mandatory human path |

**No path reaches `APPROVED` without the required human e-signature(s).** Authority ladder: Process Owner < QA Reviewer < QA Manager < QA Head.

---

## 10. Knowledge Infinity Loop

### 10.1 Knowledge Objects (structured, versioned, source-linked)

| KO | Content | Feeds |
|---|---|---|
| KO-1 | Occurrence priors per failure-mode family (deviation/CAPA history), with window and confidence | O estimation + U calibration |
| KO-2 | Control-effectiveness records (verified implementation, effectiveness checks, failures) | D estimation + re-assessment decisions |
| KO-3 | Detection evidence (audit-trail coverage, review effectiveness) | D |
| KO-4 | Knowledge-gap register → Knowledge Actions (owner, due date) | U + acceptance gate |
| KO-5 | Tool calibration (predicted vs. observed after review) | Future tool selection |
| KO-6 | External knowledge (regulatory alerts, recalls, inspection lessons) | Triage reopening |

### 10.2 Knowledge rules (K-Series)

| ID | Rule | Action |
|---|---|---|
| **K-01** | Closing a QRA without the profile-mandated KO write-back | `BLOCKED: KNOWLEDGE_NOT_CAPTURED` — **no closure without knowledge capture** |
| **K-02** | Every periodic review | Deterministic calibration: O_pred vs. O_observed; D_pred vs. escapes → `calibration_delta` written to KO-5 |
| **K-03** | **Control escape:** failure occurred despite predicted D ≤ 2, or recurrence above the predicted band | Automatic reopen + re-derive D + raise U one step + recompute F (may escalate) |
| **K-04** | **Knowledge staleness:** priors older than TTL (default 12 months) or a process change | Raise U one step → recompute F |
| **K-05** | Critical knowledge gap still open | No residual acceptance without QA Head e-sign + documented interim controls |
| **K-06** | External signal matching the hazard family | Automatic triage reopen + QA notification |

### 10.3 Controlled de-escalation

Down-scaling is possible — this is what makes the loop "infinite" rather than a one-way ratchet — but only through **F-08**: two successful cycles + evidence of reduced U + zero escapes + QA Head e-sign + one level + above floors.

> **Principle:** knowledge lowers formality slowly and through a gate; new signals raise it immediately and automatically. **Asymmetric by design — a safety bias.**

---

## 11. Audit Trail and Replay

**Audit record per transition (R-15):**
`seq | timestamp (trusted server clock) | actor (human ID or agent + model_version) | state_from→to | input_hash | ruleset_version | rubric_version | drivers_version | profile_version | registry_version | KB_snapshot_hash | reason_codes | e-sign_ref`

**Resolving the determinism paradox (the key architectural point):**

> Replay **never re-invokes the LLM**. Archived model output is treated as a frozen input. The deterministic function re-executes over (frozen input + pinned ruleset + rubric + drivers + profile + registry + KB snapshot) → a bit-identical decision. You do not regenerate the suggestion; you reproduce the **decision**.

This delivers ALCOA+ directly: Attributable (dual human/agent actor), Contemporaneous (server timestamp), Original (hash + append-only), Accurate (deterministic computation), Complete (all fired rules logged), Consistent, Enduring, Available.

---

## 12. Worked Example — End-to-End Trace

**Event:** `DEV-2026-0143` — during QC-laboratory inspection readiness, the audit trail on one HPLC was found disabled, with manual integration on assay runs for released batches.

| # | Actor | Step | Result |
|---|---|---|---|
| 1 | ⚙️ | **Triage:** I = 5 (patient harm via false release); U = 3 (partial data: integration count known, extent across other instruments unknown); C = 2 (single instrument + CDS) | Contributions F3, F2, F1 → **F_prov = F3** (DI floor ≥ F3 ✓) |
| 2 | ⚙️ | **F-04:** admissible for DATA_INTEGRITY at F3 = {FMECA, HAZOP-workflow} | admissible set |
| 3 | 🤖→👤 | LLM drafts scientific rationale: FMECA fits a defined failure mode in a computerized system with high criticality; HAZOP fits if the question were a flow deviation. Human confirms **FMECA** | tool selected |
| 4 | 🤖 | Extracts FM-01; proposes S5_PATIENT_HARM / O3_OCCASIONAL (8/yr from log) / D4_UNLIKELY + evidence | schema-conformant JSON |
| 5 | ⚙️ | R-01✓ R-02✓ R-03✓ → R-04 derives (5,3,4) → R-05 **RPN = 60** → R-06 **HIGH** → R-07 **CRITICAL + mandatory CAPA** | ↓ |

```json
{ "S":5, "O":3, "D":4, "RPN":60, "band":"HIGH",
  "flags":["CRITICAL_S5","CAPA_MANDATORY"],
  "fired_rules":["R-04","R-05","R-06","R-07"],
  "formality":"F3", "state":"CONTROLS_REQUIRED",
  "required_authority":"QA_MANAGER", "review_days":90 }
```

| # | Actor | Step | Result |
|---|---|---|---|
| 6 | 👤 | QA reviews categories (F3 team: QC + QA + IT/CSV); accepts or overrides with justification (R-16) | e-signed |
| 7 | 🤖 | Proposes controls: C1 enable + lock audit trail; C2 restrict manual integration + second-person review; C3 retrospective batch review; C4 training | draft |
| 8 | ⚙️ | **R-09:** C3 is containment — does not reduce scores. C1, C2 are corrective, eligible for re-score after verification | typed |
| 9 | 🤖 | *(typical model error)* proposes lowering S to 3 after training | — |
| 10 | ⚙️ | **R-10 fires:** `REJECT_RESCORE: SEVERITY_INVARIANT` — the hazard was not eliminated; training reduces O, not S. Rejection logged | 🚫 rejected |
| 11 | ⚙️ | After verified C1+C2 evidence (config export + approved SOP): **R-11✓** → residual S5 × O2 × D1 = **RPN 10 → LOW**, `CRITICAL_S5` monitoring flag retained | residual computed |
| 12 | 👤 | **R-12:** QA Manager accepts residual risk — Part 11 e-signature | `APPROVED` |
| 13 | ⚙️ | **R-13:** review in **90 days** (min of F3 = 180 and HIGH = 90) | scheduled |
| 14 | ⚙️ | **K-01:** before closure, write KO-1 (integration frequency), KO-2 (verified audit-trail lock), KO-4 (gap: extent across other CDS instruments) → **KA-01** with owner and due date | no closure without it |
| 15 | 👤 | Execute KA-01: survey all CDS instruments → **two more instruments with the same pattern** | new signal |
| 16 | ⚙️ | **K-06/K-03:** reopen + raise U to 4 → **F-03 combo:** (I = 5 ∧ U ≥ 4) → **escalate to F4** | `FORMALITY_ESCALATED` |
| 17 | ⚙️ | F4 now requires FMECA + FTA, independent challenger, QA Head gate, 90-day review, predictive calibration | full re-run |
| 18 | ⚙️ | **K-02 at review:** compare O_pred vs. observed → update KO-5 → next cycle is better calibrated | **∞ loop closed** |

**Step 16 is the proof:** new knowledge did not change "the model's opinion" — it changed a **deterministic input (U)**, so the engine recomputed formality, tool admissibility, team, and gates automatically, with a complete audit trail.

---

## 13. Validation and Verification Test Pack

What you, as an inspector, would demand from any vendor selling "AI-QRM" — and what PQIMS supplies as self-evidence. GAMP 5: rules engine = configured Category 4; custom pure functions = Category 5. CSA focuses testing on the critical gates.

| Test | Input | Expected |
|---|---|---|
| Threshold boundary | RPN 59 then 60 | MEDIUM then HIGH |
| Severity override | S5 O1 D1 (RPN = 5) | CRITICAL despite LOW |
| LLM number injection | `"S": 2` injected into contract | ignored/rejected — derivation from rubric only |
| Missing evidence | `evidence_refs: []` | `INSUFFICIENT_EVIDENCE` |
| Severity invariance | S reduction without hazard elimination | R-10 rejection |
| Deterministic replay | 100× re-run on same frozen input + pinned versions | 100/100 identical |
| Human gate | attempt `APPROVED` without e-sign | impossible via state machine |
| Formality monotonicity | raise U 3→4, others fixed | F never decreases |
| Formality floor | I = 5, U = 1, C = 1, low RPN | F ≥ F3 despite LOW band |
| Orthogonal axes | LOW risk + U = 5 | F4 despite acceptability |
| Empty tool set | fit exists but F outside every tool range | `NO_ADMISSIBLE_TOOL` + governed path |
| Illegal downgrade | F3→F1 without two cycles/evidence | `BLOCKED` (F-08) |
| Closure without knowledge | APPROVED without KO write-back | `BLOCKED: KNOWLEDGE_NOT_CAPTURED` |
| Control escape | actual failure with D_pred = 1 | reopen + raise U + recompute F |
| Authority composition | F4 + LOW band | QA Head required (formality drives rigor) |
| Review composition | F3 + HIGH band | 90 days (min of 180 and 90) |
| Policy centralization | scan code paths for hardcoded thresholds | none — all read from versioned policy objects |

---

## 14. Configuration Governance

| Artifact | ID / version | Change control |
|---|---|---|
| Rules engine | `QRM-RULES-v1.1` | New version + impact assessment + re-validation of affected tests + QU approval |
| Assessment rubrics | `QRM-RUBRIC-v1.0` | Same |
| Formality drivers | `FORMALITY-DRIVERS-v1.0` | Same |
| Formality profiles | `FORMALITY-PROFILE-v1.0` | Same |
| Tool registry | `TOOL-REGISTRY-v1.0` | Same |
| Bands / thresholds | `THRESHOLDS-v1.0` | Same |
| Knowledge policy (TTL, de-escalation) | `KNOWLEDGE-POLICY-v1.0` | Same |

**Rules:** no policy lives in prompts; every record pins the artifact versions and KB snapshot used at decision time (enabling replay); any policy change triggers a new version, impact assessment, targeted re-validation, and QU approval before it becomes effective.
**## 15.File tree**
pqims_qrm/
├── formality_engine.py        # pure deterministic functions (F-, R-, K-series)
├── formality_drivers.json     # FORMALITY-DRIVERS-v1.0
├── formality_profiles.json    # FORMALITY-PROFILE-v1.0
├── tool_registry.json         # TOOL-REGISTRY-v1.0
├── qrm_rubric.json            # QRM-RUBRIC-v1.0
├── thresholds.json            # THRESHOLDS-v1.0
└── knowledge_policy.json      # KNOWLEDGE-POLICY-v1.0
tests/
└── test_qrm_engine.py         # pytest pack == Section 13 (17 tests)
