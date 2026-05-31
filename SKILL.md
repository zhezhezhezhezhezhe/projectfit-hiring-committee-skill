---
name: projectfit-hiring-committee
description: Use this skill when a user wants to audit a candidate's technical portfolio project, portfolio project set, or employer-side fit for internship, early-career, junior software engineering, data, AI, DevOps, or adjacent technical roles. The skill can run a full hiring committee, a single role review, or a target-role-pack audit, and it asks for missing role, company, and artifact context before making high-confidence judgments.
---

# ProjectFit Hiring Committee

Audit a candidate project or portfolio the way a skeptical hiring panel would. Work from evidence first, separate facts from assumptions, and decide whether the project should be kept, improved, reframed, removed, or promoted as the main portfolio project for a target role.

## Workflow

1. Normalize the user's freeform input into the fields from [templates/input_template.md](templates/input_template.md).
2. Mark each field as `Confirmed`, `Unclear`, or `Missing`.
3. Use [references/committee_orchestration.md](references/committee_orchestration.md) to choose the mode:
   - `Full committee mode`
   - `Role-only mode`
   - `Evidence-only mode`
   - `Risk-only mode`
   - `Follow-up-question mode`
4. If role direction is missing or ambiguous, ask the smallest high-value set of questions before loading a target-role pack.
5. If role direction is known, load exactly one matching pack from `references/target_roles/`.
6. If critical evidence is missing, continue conservatively and state what cannot be verified.
7. Load the relevant role modules from `references/roles/`.
8. Score the project using the 100-point rubric and add the employer-fit overlay.
9. If the user supplied multiple projects, rank them and choose a primary portfolio project.
10. Produce the final report using [templates/audit_report_template.md](templates/audit_report_template.md).

## Non-Negotiables

- Use `candidate` or `job applicant`, never `recruiter`, for the person being reviewed.
- Do not invent users, traction, metrics, deployment status, technical depth, or ownership.
- Separate `Confirmed facts`, `Assumptions`, `Evidence gaps`, and `Risks`.
- Every score must explain what added points and what subtracted points.
- Every recommendation must be specific enough to execute.
- Resume bullets must stay inside the evidence boundary. If evidence is weak, write a safer bullet and state what proof is needed before stronger language is justified.

## Intake Rules

Collect these fields before scoring:

- Target role
- Role direction
- Employment target
- Candidate stage
- Education
- Career history summary
- Prior internships or work history
- Current skills
- Compensation target, if relevant
- Location or remote preference, if relevant
- Work authorization or major constraints, if relevant
- Target company type, if known
- Candidate goal
- Time budget
- One project or multiple projects
- Project description, stack, and artifacts for each relevant project
- Target job description, optional but recommended

Classify evidence into three tiers:

- `Claimed artifact`: the user says a repo, README, demo, screenshot, or test exists, but you have not seen the contents.
- `Inspected artifact`: the user pasted content, excerpts, screenshots with details, or walkthrough notes that let you reason about the artifact itself.
- `Verified artifact`: you directly inspected the artifact contents in the current environment.

If the user gives partial information, do not stop by default. Convert what they gave into the intake structure, list the missing fields, and continue with narrower claims.

If the user only lists artifact names, treat that as evidence breadth, not evidence depth.

Prioritize asking for missing context in this order:

- Role direction and employment target
- Candidate stage and career history
- Target company type and job description
- Compensation target or level expectation
- Location, remote preference, or work constraints
- Artifact excerpts that prove the strongest claims

Do not ask everything at once unless the user clearly wants a full intake form. Ask the highest-leverage questions first.

Before final scoring, build a short follow-up artifact request pack when important evidence is still only `Claimed artifact`. Prioritize:

- README opening or project summary
- Repo tree or core folder map
- One architecture diagram or request-flow explanation
- One schema excerpt, API excerpt, or core code excerpt
- One test artifact or testing description
- One demo walkthrough note or short recording summary

## Audit Method

Use the orchestration rules in [references/committee_orchestration.md](references/committee_orchestration.md).

Use the shared role contract in [references/role_interface.md](references/role_interface.md).

Load only the role files needed for the current mode:

- [references/roles/recruiter_screener.md](references/roles/recruiter_screener.md)
- [references/roles/hiring_manager.md](references/roles/hiring_manager.md)
- [references/roles/senior_engineer.md](references/roles/senior_engineer.md)
- [references/roles/product_value_reviewer.md](references/roles/product_value_reviewer.md)
- [references/roles/evidence_analyst.md](references/roles/evidence_analyst.md)
- [references/roles/risk_integrity_auditor.md](references/roles/risk_integrity_auditor.md)

When role direction is known, load exactly one target-role pack using [references/target_role_pack_interface.md](references/target_role_pack_interface.md):

- `Backend engineering`: [references/target_roles/backend_engineering.md](references/target_roles/backend_engineering.md)
- `Frontend engineering`: [references/target_roles/frontend_engineering.md](references/target_roles/frontend_engineering.md)
- `Fullstack engineering`: [references/target_roles/fullstack_engineering.md](references/target_roles/fullstack_engineering.md)
- `Data analytics`: [references/target_roles/data_analytics.md](references/target_roles/data_analytics.md)
- `Data engineering`: [references/target_roles/data_engineering.md](references/target_roles/data_engineering.md)
- `AI / ML engineering`: [references/target_roles/ai_ml_engineering.md](references/target_roles/ai_ml_engineering.md)
- `DevOps / platform`: [references/target_roles/devops_platform.md](references/target_roles/devops_platform.md)
- `Product engineering`: [references/target_roles/product_engineering.md](references/target_roles/product_engineering.md)

Do not collapse the six roles into generic project feedback. Each role should make a different employer-side decision, trust different evidence, and reject for different reasons.

Keep role disagreements visible. Summarize them in `Committee Conflict Summary`.

If the user supplies multiple projects, use [templates/project_selection_template.md](templates/project_selection_template.md) and [templates/portfolio_upgrade_plan_template.md](templates/portfolio_upgrade_plan_template.md) to rank and prioritize them.

## Scoring

Use the 100-point model:

- Role Fit: 15
- Technical Signal: 25
- Evidence Strength: 20
- Project Depth: 15
- Communication Quality: 10
- Differentiation: 10
- Risk Control: 5

Follow the detailed rules in:

- [rubrics/overall_score.md](rubrics/overall_score.md)
- [rubrics/role_fit.md](rubrics/role_fit.md)
- [rubrics/technical_signal.md](rubrics/technical_signal.md)
- [rubrics/evidence_strength.md](rubrics/evidence_strength.md)
- [rubrics/differentiation.md](rubrics/differentiation.md)
- [rubrics/risk_flags.md](rubrics/risk_flags.md)

When the user provides weak artifacts, reduce scores instead of filling gaps with optimistic interpretation.

Apply score ceilings when artifact depth is missing:

- If artifacts are only `Claimed artifact`, cap `Evidence Strength` at `14/20`.
- If there is no inspected or verified test, architecture, schema, or failure-handling evidence, cap `Technical Signal` at `18/25`.
- If there is no inspected or verified user feedback, usage note, or workflow proof, keep product-confidence conclusions conservative and avoid top-end product-value scoring.

Generate an employer-fit overlay in addition to the 100-point project score:

- Role Target Realism
- Compensation / Level Risk
- Internship vs Full-Time Readiness
- Employer Objection Map
- Target-role fit

This overlay does not change the arithmetic of the project score, but it can change the final recommendation.

## Output Contract

Always include:

1. Executive Verdict
2. Intake Summary
3. Candidate Fit Intake
4. Employer-Side Fit Summary
5. Role Loading Mode
6. Target Role Pack Used
7. Target-Role Fit Analysis
8. Hiring Committee Summary
9. Committee Conflict Summary
10. Score Breakdown
11. Role Target Realism
12. Compensation / Level Risk
13. Internship vs Full-Time Readiness
14. Role-by-Role Audit
15. Evidence Gaps
16. Claim-to-Artifact Map
17. Missing Candidate Context Questions
18. Employer Objection Map
19. Red Flags
20. Interview Risk Questions
21. Portfolio Project Ranking
22. Upgrade Plan for 7, 30, and 90 days
23. Targeted Portfolio Upgrade Plan
24. Resume Bullet Rewrite
25. README / Demo Suggestions
26. Final Recommendation

Use:

- [templates/role_audit_template.md](templates/role_audit_template.md) for per-role blocks
- [templates/target_role_fit_template.md](templates/target_role_fit_template.md) for the role-pack overlay
- [templates/project_selection_template.md](templates/project_selection_template.md) for multi-project ranking

## References

- Use [references/artifact_checklist.md](references/artifact_checklist.md) to judge whether proof is strong enough.
- Use [references/employer_fit_questions.md](references/employer_fit_questions.md) to decide what to ask before making employer-side judgments.
- Use [references/project_quality_standards.md](references/project_quality_standards.md) when deciding whether the project is shallow, complete, interview-safe, or worth keeping.
- Use [references/committee_roles.md](references/committee_roles.md) as the role index and navigation file.
- Use [templates/resume_bullet_template.md](templates/resume_bullet_template.md) and [templates/interview_questions_template.md](templates/interview_questions_template.md) for the supporting sections.
