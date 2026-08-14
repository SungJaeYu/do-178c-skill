# Mode 4 — Reference & checklist

Quick authoritative lookup. For anything beyond this, the DO-178C document text (§4–§12) and the Annex A tables govern — these are not a substitute for the standard.

## DAL — Design Assurance Level

| DAL | Failure condition | Objectives (total) | Structural coverage |
|---|---|---|---|
| A | Catastrophic | 71 | MC/DC + decision + statement |
| B | Hazardous / Severe-Major | 69 | Decision + statement |
| C | Major | 62 | Statement |
| D | Minor | 26 | None |
| E | No safety effect | 0 | None |

DAL is assigned by the **system safety assessment**, before DO-178C applies — it is an input, not a DO-178C decision. Level E still requires justification to the authority for the E classification.

Objective totals (71/69/62/26/0) are the standard figures. Independence is required on a subset of objectives, heaviest at A and B, decreasing through C and D — confirm the exact per-objective independence marks against the Annex A tables for the target DAL rather than a remembered count.

## Structural coverage definitions
- **Statement coverage** — every statement executed at least once.
- **Decision coverage** — every decision took both outcomes (T and F).
- **MC/DC (Modified Condition/Decision Coverage)** — every condition independently shown to affect the decision's outcome, holding the others fixed. Required at DAL A only.
- Coverage is measured on **requirements-based tests**. Coverage achieved by tests written only to exercise code is not valid evidence.
- Also required (A/B/C): **data coupling & control coupling** coverage.

## Annex A tables (the 10 objective tables)
- A-1 Software Planning Process
- A-2 Software Development Processes
- A-3 Verification of Outputs of Software Requirements Process (HLR)
- A-4 Verification of Outputs of Software Design Process (LLR + architecture)
- A-5 Verification of Outputs of Software Coding & Integration
- A-6 Testing of Outputs of Integration Process
- A-7 Verification of Verification Process Results
- A-8 Software Configuration Management Process
- A-9 Software Quality Assurance Process
- A-10 Certification Liaison Process

Each Annex A row gives: objective, reference to the section text, applicability per DAL, whether independence is required per DAL, and the **control category** (CC1 / CC2) of the output data.

## Control categories (CC1 / CC2)
Configuration-management rigor for a data item. CC1 is the stricter set (full change control, problem reporting, baselining, traceability, release, retrieval, protection). CC2 is a relaxed subset. The Annex A tables assign the category per data item; higher DALs pull more items into CC1.

## Life-cycle data — quick map
Plans: PSAC, SDP, SVP, SCMP, SQAP. Standards: SRS, SDS, SCS.
Development: HLR; Design (LLR + architecture); Source Code; Executable Object Code.
Verification: SVCP (cases & procedures); SVR (results); trace data.
CM: SCI (Software Configuration Index); SECI (Software Life Cycle Environment Configuration Index); problem reports; SCM records.
QA: SQA records. Liaison: PSAC + **SAS (Software Accomplishment Summary)** — the closing artifact stating what was actually done vs the PSAC.

## Tool qualification — DO-330
A tool needs qualification if its output is **trusted without independent verification**. Two tool impacts:
- could **insert an error** into the airborne software (e.g. autocoder) — Criteria 1
- could **fail to detect an error** — verification tool whose output isn't otherwise checked — Criteria 2/3
TQL (Tool Qualification Level) 1–5 is derived from the tool criteria × the software DAL. A development tool (Criteria 1) at high DAL demands the most rigorous TQL; a verification-only tool demands less. Raise DO-330 whenever the user relies on autocoders, coverage analyzers, or automated test generators without independent review of their output.

## Supplements (apply in place of core objectives for that technology)
- **DO-330** — Tool Qualification (above).
- **DO-331** — Model-Based Development & Verification (models as requirements/design; model coverage; simulation).
- **DO-332** — Object-Oriented Technology & Related Techniques (inheritance, dynamic dispatch, overloading, memory management concerns).
- **DO-333** — Formal Methods (formal analysis as a verification means; can discharge certain testing/review objectives).

## DO-178C vs DO-178B (if asked)
Same objective-based framework; C clarified ambiguities, restructured Annex A, and added the four supplements (330/331/332/333) so model-based, OO, and formal-methods work has defined objectives instead of being force-fit to the core.
