---
name: do-178c
description: Produce, review, and reason about DO-178C / ED-12C airborne software certification artifacts. Use this skill whenever the user works on avionics or safety-critical flight software life-cycle data — writing or reviewing planning documents (PSAC, SDP, SVP, SCMP, SQAP), high/low-level requirements, traceability, test cases and procedures, verification results, or accomplishment summaries; checking artifacts against Annex A objectives; or asking anything about DAL levels, structural coverage (statement/decision/MC-DC), independence, tool qualification (DO-330), or the DO-178C supplements (DO-331/332/333). Trigger even when the user says only "178C", "DO178", "DAL A/B/C/D", "PSAC", "MC/DC", "cert artifacts", or names a specific life-cycle data item, and even if they don't say "DO-178C" explicitly.
---

# DO-178C Certification Artifacts

> This skill is a drafting and review aid, not certification advice. The DO-178C/ED-12C document text and the Annex A tables are the sole authority; all output must be verified against them by qualified personnel.

DO-178C (RTCA) / ED-12C (EUROCAE) is objective-based, not prescriptive. It defines *what* must be shown (objectives in Annex A tables A-1..A-10), scaled by Design Assurance Level (DAL A..E). It does **not** dictate a specific process. Every artifact this skill produces exists to satisfy one or more Annex A objectives — always tie output back to objectives, not to a generic template.

## First: establish context before producing anything

Do not emit a document until these are known. Ask only for what is missing; infer the rest from the conversation.

1. **DAL** (A / B / C / D / E). Drives objective count, independence, and structural coverage. See `references/dal-reference.md`.
2. **Mode** — which of the four the user needs (below).
3. **Item scope** — which CSCI / component / build.
4. **Existing baseline** — is this greenfield, or editing/reviewing an existing artifact? If editing, read the existing artifact first and preserve its structure and identifiers.

Default artifact language is **English** (certification norm, including in Korean defense programs). Write explanatory prose / summaries back to the user in the user's language.

## The four modes

Route by intent. A request may span several — handle in order.

| Mode | Trigger | Read next |
|---|---|---|
| **1. Plan generation** | "write the PSAC / SDP / SVP / SCMP / SQAP", "planning docs", standards docs | `references/planning-documents.md` |
| **2. Verification artifacts** | requirements (HLR/LLR), traceability, test cases/procedures (SVCP), results (SVR) | `references/verification-artifacts.md` |
| **3. Objective / artifact review** | "review against 178C", "does this meet DAL x", audit, gap analysis | `references/objectives-review.md` |
| **4. Reference / checklist** | "what objectives apply to…", DAL comparison, coverage/independence rules | `references/dal-reference.md` |

Read the matching reference file before generating — each contains the required structure, field-level content, and the objectives that artifact discharges. Do not reconstruct these from memory; the reference files are authoritative for structure.

## Cross-cutting rules (apply in every mode)

**Traceability is bidirectional and unbroken.** The chain is:
system requirements → HLR → LLR + architecture → source code → executable object code, with test cases/procedures and results tracing back up. Every requirement traces down to code and up to a test; every test traces to a requirement. Flag any orphan (a requirement with no test, a test with no requirement, derived requirements not fed back to the safety assessment).

**Derived requirements** (introduced at design/code, not traceable to a higher requirement) must be explicitly identified and provided to the system safety assessment process. Never bury them.

**Structural coverage is a DAL gate**, not optional polish: A = MC/DC + decision + statement; B = decision + statement; C = statement; D = none; E = none. Coverage is measured on requirements-based tests, and gaps must be resolved (dead/deactivated code analysis, added requirements-based tests, or justified), never closed by writing tests purely to hit coverage.

**Independence** means the verifier ≠ the author. Required at more objectives as DAL rises (heaviest at A/B). When producing review records, state who performed the activity with independence.

**Robustness, not just normal-range.** Requirements-based test cases cover normal *and* abnormal/robustness inputs (boundary, out-of-range, invalid state). A test set that only exercises the happy path is non-compliant at every DAL that requires testing.

**Objectives are not a checklist of the standard.** Annex A tables list objectives, applicability per DAL, independence, and the control-category of the output data — but the standard text (sections 4–12) is the real requirement. Don't claim compliance from a ticked table alone.

**Tool qualification (DO-330).** If a tool's output is relied upon without independent verification (could insert an error, or could fail to detect one), it needs qualification at a Tool Qualification Level (TQL 1–5) derived from tool criteria (1/2/3) × software level. Raise this whenever the user leans on an autocoder, a coverage tool whose output isn't reviewed, or a test-generation tool. See `references/dal-reference.md`.

**Supplements** replace/augment the core when the technology applies: DO-331 (model-based dev & verification), DO-332 (object-oriented & related), DO-333 (formal methods). Apply the supplement's modified objectives in place of the core ones for that technology — note which is in play.

## Output conventions

- Every generated artifact opens with: document identifier, item/CSCI, DAL, revision, and the **Annex A objectives it satisfies** (table + objective number).
- Use stable, unique identifiers for every requirement, test case, and problem report (e.g. `HLR-<subsys>-NNN`, `LLR-…`, `TC-…`). Keep them stable across edits — never renumber.
- Requirements: one shall-statement each, verifiable, unambiguous, no design in a requirement unless it's a derived design requirement. Mark each as normal or derived; give a verification method (test / analysis / review / inspection).
- When unsure whether content is required at the target DAL, say so and cite the objective rather than padding.

## When producing a full document, follow the reference structure exactly

Each `references/*.md` gives the mandated section skeleton for its artifacts (per DO-178C §11 for life-cycle data). Use that skeleton verbatim as headings, then fill with item-specific content. A plan missing a §11-required subsection is a finding against Table A-1.

## If asked to test/iterate this skill

You can self-check by generating a small artifact for a stated DAL and running it through Mode 3 review against the objectives in `references/objectives-review.md`. A good artifact survives its own objective audit with no open findings.
