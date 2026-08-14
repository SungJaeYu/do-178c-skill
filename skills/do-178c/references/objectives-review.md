# Mode 3 — Objective / artifact review

Reviewing an artifact (or a project) against DO-178C. Output a **findings-based gap analysis**, never a bare "looks compliant."

## Review procedure

1. **Pin the DAL and the applicable objectives.** From `dal-reference.md`, list which Annex A objectives apply at this DAL, which need independence, and the required structural-coverage criterion. Objectives not applicable at the DAL are out of scope — don't flag their absence.
2. **Identify which table(s)** the artifact under review is evidence for (a PSAC → A-1/A-10; an HLR set → A-3; test results → A-7; etc.).
3. **Check each applicable objective**, one at a time, against the artifact. For each, record: `objective (table + #) | applies? | satisfied? | independence met? | evidence | finding`.
4. **Run the cross-cutting checks** (below).
5. **Classify findings** and give the disposition path.

## Finding classification
- **Nonconformity** — an applicable objective is not satisfied. Blocks the objective. State the exact gap and the minimum artifact change to close it.
- **Observation** — satisfied but weak (ambiguous requirement, thin robustness set, unstable IDs). Won't block certification but will draw scrutiny.
- **Not applicable** — objective out of scope at this DAL; note why so the reviewer isn't left guessing.

Never soften a nonconformity into an observation to be agreeable. An artifact that misses an applicable objective is non-compliant; say so plainly and give the fix.

## Cross-cutting checks (independent of which table)
- **Traceability**: bidirectional, unbroken; no orphan requirements/tests; derived requirements identified and sent to safety.
- **Robustness**: requirements-based tests include abnormal/boundary inputs, not just normal range.
- **Structural coverage**: measured on requirements-based tests; meets the DAL criterion (A=MC/DC, B=decision, C=statement); gaps dispositioned legitimately (not coverage-only tests).
- **Independence**: for objectives requiring it, verifier ≠ author, and the record shows it.
- **Data & control coupling** coverage addressed (A/B/C).
- **Standards conformance**: reviews check against the actual SRS/SDS/SCS, which must be concrete.
- **Tool reliance**: any tool whose output is trusted without independent verification → flag for DO-330 qualification.
- **Deactivated/dead code**: dead code removed; deactivated code justified + controlled.
- **Consistency**: DAL, IDs, and control categories consistent across artifacts.

## Common real findings (watch for these)
- Requirements that embed design, or that aren't verifiable ("system shall be fast").
- Test cases whose expected results were derived from the code, not the requirement.
- Coverage closed by tests with no requirement behind them.
- Derived requirements present but never fed to the safety assessment.
- Independence claimed in the SVP but not evidenced in the review records.
- MC/DC reported where only decision coverage was actually achieved.
- Requirement IDs renumbered between revisions, breaking trace history.

## Output format for a review
```
# DO-178C Review — <artifact>, DAL <x>
## Scope: Annex A table(s) <…>
## Findings
| # | Objective (Tbl-#) | Applies | Satisfied | Indep | Evidence | Class | Finding & fix |
## Cross-cutting summary
## Disposition: open nonconformities <n>, observations <n>
```
The disposition line is the headline — lead with it when reporting back.
