# Handoff

## Purpose

This repository contains the `projectfit-hiring-committee` Codex Skill.

Its job is to audit a candidate's project and employer-side fit for internship and early-career technical roles. The Skill is intentionally evidence-driven, skeptical, and employer-facing. It should not act like a generic career coach.

## Snapshot

- Snapshot date: 2026-05-30
- Local repo path: `C:\Users\lin\Documents\codex总纲\skill\projectfit-hiring-committee-skill`
- GitHub repo: `https://github.com/zhezhezhezhezhezhe/projectfit-hiring-committee-skill`
- Default branch: `main`
- Latest pushed commit: `5ab3ab2` `add employer-fit intake and handoff docs`
- Current local state: v0.4 role modules, target-role packs, and portfolio-ranking changes are present locally and not yet committed
- Latest validator result: `Skill is valid!`

## What Has Been Built

### v0.1 base

- Core Skill entrypoint in `SKILL.md`
- Templates for intake, audit reports, resume bullets, and interview questions
- Rubrics for 100-point scoring
- Reference files for committee behavior and project quality
- Example audits for strong, weak, and AI-wrapper-risk projects

### Evidence-discipline upgrade

- Explicit artifact tiers:
  - `Claimed artifact`
  - `Inspected artifact`
  - `Verified artifact`
- Score ceilings when only artifact names are provided
- `Claim-to-Artifact Map`
- Manual regression files under `tests/`

### v0.2 employer-fit upgrade

- The Skill now asks follow-up questions before high-confidence scoring when role, candidate, or employer context is missing
- Candidate and employer context now matter alongside project quality
- Each committee role now reasons from the employer side
- New employer-fit sections were added to the report output
- New reference file: `references/employer_fit_questions.md`
- New manual test case for under-specified candidate context

### v0.3 role-split upgrade

- The committee is now split into modular role files under `references/roles/`
- `references/committee_orchestration.md` controls mode selection and role loading
- `references/role_interface.md` defines the shared role contract
- The Skill can now run full-committee, role-only, evidence-only, risk-only, or follow-up-question mode

### v0.4 target-role and portfolio upgrade

- Target-role packs now live under `references/target_roles/`
- The Skill can load backend, frontend, fullstack, data analytics, data engineering, AI / ML, DevOps / platform, and product-engineering packs
- New output layers include target-role fit, committee conflict summary, portfolio project ranking, and targeted portfolio upgrade planning
- New test inputs cover backend, frontend, AI / ML, role-only mode, and multi-project ranking

## Current Skill Behavior

The Skill should now follow this flow:

1. Normalize freeform input into the intake template.
2. Mark fields as `Confirmed`, `Unclear`, or `Missing`.
3. Ask the smallest high-leverage follow-up set if employer-side context is missing.
4. Continue conservatively if the user cannot answer.
5. Load the relevant role modules and one target-role pack when role direction is known.
6. Audit the project through the selected committee roles.
7. Score the project on the 100-point rubric.
8. Add the employer-fit overlay:
   - Role Target Realism
   - Compensation / Level Risk
   - Internship vs Full-Time Readiness
   - Employer Objection Map
   - Target-role fit
9. If there are multiple projects, rank them and choose a primary project.
10. Produce the full structured report.

## Non-Negotiable Rules

- Use `candidate` or `job applicant`, never `recruiter`, for the reviewed person.
- Do not invent metrics, users, deployment status, technical depth, or ownership.
- Artifact names alone do not count as deep evidence.
- Keep `Confirmed facts`, `Assumptions`, `Evidence gaps`, and `Risks` separate.
- Every score must show additions and deductions.
- Resume bullets must stay inside the evidence boundary.
- Employer-side fit should degrade in confidence when role direction, employment target, company target, or career history are missing.

## Key Files

### Core runtime

- `SKILL.md`

### Templates

- `templates/input_template.md`
- `templates/audit_report_template.md`
- `templates/resume_bullet_template.md`
- `templates/interview_questions_template.md`

### References

- `references/committee_roles.md`
- `references/committee_orchestration.md`
- `references/role_interface.md`
- `references/roles/`
- `references/artifact_checklist.md`
- `references/project_quality_standards.md`
- `references/employer_fit_questions.md`
- `references/target_role_pack_interface.md`
- `references/target_roles/`

### Examples

- `examples/strong_project_audit.md`
- `examples/weak_project_audit.md`
- `examples/ai_wrapper_project_audit.md`

### Manual tests

- `tests/manual_readme_case_input.md`
- `tests/manual_readme_case_output.md`
- `tests/manual_test_notes.md`
- `tests/manual_candidate_context_case_input.md`
- `tests/manual_candidate_context_notes.md`
- `tests/manual_backend_role_pack_case_input.md`
- `tests/manual_frontend_role_pack_case_input.md`
- `tests/manual_ai_ml_role_pack_case_input.md`
- `tests/manual_multi_project_selection_case_input.md`
- `tests/manual_role_only_case_input.md`
- `tests/manual_role_only_notes.md`
- `tests/manual_v04_notes.md`

## Local Working Tree Snapshot

These changes are currently local and uncommitted:

### Modified

- `README.md`
- `SKILL.md`
- `examples/ai_wrapper_project_audit.md`
- `examples/strong_project_audit.md`
- `examples/weak_project_audit.md`
- `references/committee_roles.md`
- `templates/audit_report_template.md`
- `templates/input_template.md`
- `tests/manual_readme_case_output.md`
- `tests/manual_test_notes.md`

### Untracked

- `references/employer_fit_questions.md`
- `tests/manual_candidate_context_case_input.md`
- `tests/manual_candidate_context_notes.md`

## Validation

### Skill validation

Run:

```powershell
python C:\Users\lin\.codex\skills\.system\skill-creator\scripts\quick_validate.py C:\Users\lin\Documents\codex总纲\skill\projectfit-hiring-committee-skill
```

Last known result on 2026-05-30:

```text
Skill is valid!
```

### Manual regression intent

`manual_readme_case` checks:

- artifact-tier handling
- score ceilings for weak evidence depth
- employer-side uncertainty handling
- required output sections including `Claim-to-Artifact Map`

`manual_candidate_context_case` checks:

- whether the Skill asks follow-up questions first
- whether role direction and employment target are treated as mandatory context
- whether employer-fit confidence stays conservative when context remains missing

## Known Environment Notes

### GitHub CLI and proxy issue

In this environment, broken proxy variables can make `gh auth status` look like the token is invalid even when the token is fine.

Current fix:

```powershell
Remove-Item Env:HTTP_PROXY,Env:HTTPS_PROXY,Env:ALL_PROXY -ErrorAction SilentlyContinue
gh auth status
```

### Git push credential workaround

Windows `git credential-manager` previously interfered with push. A working push path used a one-off auth header based on `gh auth token`.

Pattern:

```powershell
Remove-Item Env:HTTP_PROXY,Env:HTTPS_PROXY,Env:ALL_PROXY -ErrorAction SilentlyContinue
$token = gh auth token
$pair = 'x-access-token:' + $token
$bytes = [System.Text.Encoding]::ASCII.GetBytes($pair)
$b64 = [System.Convert]::ToBase64String($bytes)
git -c credential.helper= -c http.https://github.com/.extraheader="AUTHORIZATION: Basic $b64" push -u origin main
```

## Recommended Next Actions

1. Commit the current v0.4 role-pack and portfolio-ranking changes.
2. Run one real output sample for a target-role pack case and save it as a golden output.
3. Run one real output sample for a multi-project ranking case and save it as a golden output.
4. Check whether role-only mode marks non-run roles clearly instead of inventing opinions.
5. Tighten any target-role pack that still reads too generic for the intended hiring function.

## First Things the Next Owner Should Review

1. `SKILL.md`
2. `references/committee_orchestration.md`
3. `references/role_interface.md`
4. `references/target_role_pack_interface.md`
5. `templates/audit_report_template.md`
6. `tests/manual_v04_notes.md`

## Takeover Checklist

- Confirm the working tree matches the snapshot above.
- Run `quick_validate.py`.
- Read the two manual test note files before changing prompt logic.
- Do not weaken the evidence boundary to make the output sound smoother.
- Do not let employer-fit conclusions become confident when input context is thin.
- After any template or output-contract change, update examples and tests in the same pass.
