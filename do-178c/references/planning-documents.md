# Mode 1 — Planning documents & standards

DO-178C §11 fixes the content of each life-cycle data item. The five plans + three standards below discharge **Table A-1 (Software Planning Process)**. Generate the exact section skeleton, then fill.

## The five plans

### PSAC — Plan for Software Aspects of Certification (§11.1)
The top-level agreement with the certification authority. Objectives: A-1 #1–#7 as applicable; the certification-liaison anchor (Table A-10).
Required sections:
1. System overview (functions, architecture, allocation to hardware/software)
2. Software overview (functions, DAL of each component + basis from the safety assessment)
3. Certification considerations (means of compliance, applicant proposal, prior approvals reused)
4. Software life cycle (the chosen processes and their interaction)
5. Software life-cycle data (which artifacts, control category CC1/CC2 for each)
6. Schedule / project milestones
7. Additional considerations (alternative methods, tool qualification list, previously developed software, COTS, supplements in use, deactivated code, user-modifiable software, field-loadable software)

### SDP — Software Development Plan (§11.2)
Objectives: A-1. Defines the development processes (requirements, design, coding, integration).
Sections: standards to be used (ref the three standards docs); development environment; development methods; language(s) and compiler(s); traceability approach; how derived requirements are handled and fed to safety.

### SVP — Software Verification Plan (§11.3)
Objectives: A-1; sets up all of Tables A-3..A-7. The most scrutinized plan.
Sections: verification organization + **independence** approach (who verifies what, separation from authors); review methods (checklists per artifact); analysis methods; test environment and its qualification/representativeness; requirements-based test methods (normal + robustness); **structural coverage** method and criteria for the DAL (state MC/DC / decision / statement); transition criteria between activities; how coverage gaps are resolved; regression strategy.

### SCMP — Software Configuration Management Plan (§11.4)
Objectives: Table A-8. Sections: configuration identification; baselines & traceability; change control + problem reporting; **change review**; configuration status accounting; release, archive, retrieval, load control; **control categories** (CC1 vs CC2 data); environment control.

### SQAP — Software Quality Assurance Plan (§11.5)
Objectives: Table A-9. Sections: SQA authority & independence; process assurance activities; conformity review; records; transition criteria audits; **SQA records** and their retention.

## The three standards (§11.6–11.8)
- **SRS — Software Requirements Standards** (§11.6): rules HLR must follow (form, notation, constraints, verifiability).
- **SDS — Software Design Standards** (§11.7): design constraints, complexity limits, naming, permitted/prohibited constructs.
- **SCS — Software Code Standards** (§11.8): language subset, prohibited constructs, style, defensive-coding rules.
These exist so reviews (Tables A-3/A-4/A-5) have an objective yardstick — "conforms to standards" is a review objective, so the standard must be concrete and checkable.

## Consistency check across plans
The plans must agree with each other and with the PSAC. Before finishing a plan set, verify: DAL is identical everywhere; every data item named in the PSAC has a home in one of the plans; the SVP's independence claims match the SQAP's; control categories in the SCMP match the PSAC's data list. Cross-plan contradiction is a Table A-1 finding.
