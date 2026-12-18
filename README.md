# do-178c

An [Agent Skill](https://code.claude.com/docs/en/skills) for producing, reviewing, and reasoning about **DO-178C / ED-12C** airborne software certification artifacts.

DO-178C is objective-based: it defines *what* must be shown (the Annex A objectives, scaled by Design Assurance Level), not a fixed process. This skill keeps every artifact tied back to the objectives it discharges, instead of filling in a generic template.

Works in Claude Code, Claude Cowork, the Claude apps, and any tool that reads the Agent Skills open standard.

## What it does

Four modes, routed by intent:

| Mode | For |
|---|---|
| **Plan generation** | PSAC, SDP, SVP, SCMP, SQAP + the three standards (SRS/SDS/SCS), per §11 structure |
| **Verification artifacts** | HLR/LLR, bidirectional traceability, test cases & procedures (SVCP), results (SVR) |
| **Objective / artifact review** | Gap analysis against the applicable Annex A objectives, with classified findings |
| **Reference / checklist** | DAL comparison, structural coverage, independence, tool qualification (DO-330), supplements |

Cross-cutting rules enforced in every mode: unbroken bidirectional traceability, derived-requirement safety feedback, DAL-correct structural coverage (A=MC/DC, B=decision, C=statement), independence, robustness testing, and DO-330 tool qualification.

## Example review

Try this fictional requirement and test record after installation.

> Review the trace from HLR-12 to TC-07. HLR-12 requires a stale-data flag when sample age exceeds 500 ms. TC-07 supplies a 600 ms sample and expects the flag to be set. No execution record is attached. What evidence is missing?

An illustrative review separates test design from execution evidence.

| Item | Finding | Next action |
| --- | --- | --- |
| HLR-12 → TC-07 | The test exercises one value above the threshold. | Add checks at 500 ms and just above it using the system’s time resolution. Clarify the expected state at the boundary if unspecified. |
| TC-07 → result | The expected value is documented. Actual behavior is unknown. | Record the build, inputs, observed flag and verdict before claiming a pass. |

A trace link alone cannot establish that a test passed. Confirm the applicable software level and review objectives with the project’s approved plans.

## Install

### As a Claude Code plugin (recommended)

This repo is its own [plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). In Claude Code:

```
/plugin marketplace add SungJaeYu/do-178c-skill
/plugin install do-178c@do-178c-skill
```

Updates come through `/plugin` from then on.

### As a plain skill folder

The skill itself is `skills/do-178c/` (`SKILL.md` plus a `references/` directory). Copy that folder into a skills directory:

```
git clone https://github.com/SungJaeYu/do-178c-skill.git
cp -r do-178c-skill/skills/do-178c ~/.claude/skills/     # personal (all projects)
# or, project-scoped:
cp -r do-178c-skill/skills/do-178c .claude/skills/       # commit to your repo
```

Final layout must be `~/.claude/skills/do-178c/SKILL.md` — `SKILL.md` sits directly inside the `do-178c/` folder, not nested a level deeper. Start a new Claude Code session so it picks up the skill, then ask "what skills do you have?" to confirm.

**Other tools** — the same `do-178c/` folder works under `.agents/skills/` (vendor-neutral), `.cursor/skills/`, etc.

## Structure

```
.claude-plugin/
├── plugin.json                       # plugin manifest
└── marketplace.json                  # makes this repo an installable marketplace
skills/do-178c/
├── SKILL.md                          # mode routing + cross-cutting rules
└── references/
    ├── planning-documents.md         # Mode 1 — plans & standards (§11 skeletons)
    ├── verification-artifacts.md     # Mode 2 — requirements, traceability, tests, results
    ├── objectives-review.md          # Mode 3 — review procedure & finding classification
    └── dal-reference.md              # Mode 4 — DAL table, coverage, DO-330, supplements
```

## Language

Certification artifacts are generated in **English** by default (the norm even in non-English programs). Explanatory prose is returned in the user's language.

## Disclaimer

This skill is a drafting and review aid, **not** certification advice or a compliance guarantee. The DO-178C/ED-12C document text and the Annex A tables are the sole authority. All output must be reviewed against the standard by qualified personnel. Objective counts and independence marks should be confirmed against the official Annex A tables for your target DAL.

## License

MIT — see [LICENSE](LICENSE).
