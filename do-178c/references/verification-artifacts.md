# Mode 2 — Verification artifacts

Covers the life-cycle data verified in Tables A-2 through A-7. Generate with stable identifiers and full bidirectional traceability.

## Requirements

### HLR — High-Level Requirements (from Table A-2 dev; verified in Table A-3)
Derived from system requirements. Each HLR:
- one verifiable shall-statement, unambiguous, testable
- ID `HLR-<subsys>-NNN`, stable
- trace up to system requirement(s); trace down to LLR(s)
- normal **and** robustness behavior described where applicable
- marked normal vs **derived** (derived → give rationale + feed to safety assessment)
- verification method: test / analysis / inspection / review

Table A-3 objectives to satisfy: HLR comply with system reqs; accurate & consistent; compatible with target computer; verifiable; conform to standards; traceable; algorithms accurate.

### LLR — Low-Level Requirements + Architecture (Table A-2; verified in Table A-4)
Enough detail to code from without further interpretation. Same discipline as HLR plus:
- trace up to HLR (every LLR to at least one HLR, or marked derived)
- software architecture defined; data/control flow consistent
Table A-4 objectives: LLR comply with HLR; accurate & consistent; compatible with target; verifiable; conform to standards; traceable; algorithms accurate; architecture compatible/consistent/verifiable/conforms; **partitioning integrity** confirmed if used.

## Source code & integration (Table A-5)
Objectives: source complies with LLR and with architecture; verifiable; conforms to code standards; traceable to LLR; accurate & consistent; output of integration complete & correct. Every line of code traces to an LLR; code with no requirement is either dead code (remove) or deactivated code (justify + control).

## Test cases & procedures — SVCP (Table A-6, verified in A-7)

**SVCP = Software Verification Cases and Procedures.** Requirements-based testing at:
- hardware/software integration level
- software integration level
- low-level (unit) testing
Each test case:
- ID `TC-…`, traces to the requirement(s) it verifies
- normal-range **and** robustness/abnormal inputs (boundary, out-of-range, invalid mode, arithmetic limits, timing/resource extremes)
- expected result derived from the requirement, not from the code
- pass/fail criteria explicit

Table A-6 objectives: executable object code complies with HLR (normal + robustness) and with LLR (normal + robustness); is compatible with target.

## Verification results — SVR (Table A-7)
Objectives — the "verification of verification": test procedures correct; results correct & discrepancies explained; **test coverage of HLR** achieved; **test coverage of LLR** achieved; **structural coverage** achieved to the DAL criterion (MC/DC / decision / statement); data coupling & control coupling coverage; and the requirements-based test coverage is complete.

Structural-coverage gaps must be dispositioned by: (a) shortfall in requirements-based tests → add tests; (b) inadequate/incorrect requirements → fix requirements; (c) dead code → remove; (d) deactivated code → analysis + justification. Never by tests written only to touch code.

## Traceability matrix
Produce as a first-class artifact, not an afterthought. Columns typically:
`System req → HLR → LLR → Source unit → Test case → Test result`.
Auto-flag: orphan requirements (no test), orphan tests (no requirement), HLR with no LLR, LLR with no code, derived items not sent to safety. An unbroken, gap-annotated matrix is itself evidence for the traceability objectives across A-3..A-7.

## Problem reports
Any deviation found in verification → problem report under SCM (Table A-8): ID, artifact affected, DAL impact, severity/classification, disposition, verification of the fix, regression scope.
