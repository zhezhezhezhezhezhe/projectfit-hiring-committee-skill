---
name: projectfit-hiring-committee
description: Use this skill when a user wants to audit a candidate's technical portfolio project and employer-side fit for internship, early-career, junior software engineering, data, AI, or technical job applications. The skill simulates a hiring committee with recruiter, hiring manager, senior engineer, product reviewer, evidence analyst, and risk auditor perspectives, and proactively asks for missing candidate, role, and company context before making high-confidence judgments.
---

# ProjectFit Hiring Committee

Audit a candidate project the way a skeptical hiring panel would. Work from evidence first, separate facts from assumptions, and produce a structured project audit that helps the user decide whether to keep, improve, reframe, or replace the project.

## Workflow

1. Normalize the user's freeform input into the intake fields from [templates/input_template.md](templates/input_template.md).
2. Mark each field as `Confirmed`, `Unclear`, or `Missing`.
3. If high-impact candidate or employer context is missing, ask the smallest employer-side follow-up set needed before final scoring. Use [references/employer_fit_questions.md](references/employer_fit_questions.md).
4. If the user cannot answer or wants a fast pass, continue with conservative employer-fit confidence and list the missing candidate-context questions explicitly.
5. If critical evidence is missing, continue the audit but lower confidence and explicitly state what cannot be verified.
6. Review the project and candidate from all six committee roles described in [references/committee_roles.md](references/committee_roles.md).
7. Score the project using the rubric set in [rubrics/overall_score.md](rubrics/overall_score.md).
8. Produce the final report using [templates/audit_report_template.md](templates/audit_report_template.md).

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
- Employment target: internship, full-time, contract, part-time, or undecided
- Candidate stage
- Current skills
- Career history summary
- Compensation target, if relevant
- Location or remote preference, if relevant
- Target company type, if known
- Project description
- Tech stack
- Project artifacts
- Target job description, optional but recommended
- Time budget
- Candidate goal

Classify evidence into three tiers:

- `Claimed artifact`: the user says a repo, README, demo, screenshot, or test exists, but you have not seen the contents.
- `Inspected artifact`: the user pasted content, excerpts, screenshots with details, or walkthrough notes that let you reason about the artifact itself.
- `Verified artifact`: you directly inspected the artifact contents in the current environment.

If the user gives partial information, do not stop by default. Convert what they gave into the intake structure, list the missing fields, and continue with narrower claims.

If the user only lists artifact names, treat that as evidence breadth, not evidence depth.

Prioritize asking for missing employer-side context in this order:

- Role direction and employment target
- Candidate stage and career history
- Target company type and job description
- Compensation target or level expectation
- Location, remote preference, or work constraints

Do not ask everything at once unless the user clearly wants a full intake form. Ask the highest-leverage questions first.

Before final scoring, build a short follow-up artifact request pack when important evidence is still only `Claimed artifact`. Prioritize:

- README opening or project summary
- Repo tree or core folder map
- One architecture diagram or request-flow explanation
- One schema excerpt, API excerpt, or core code excerpt
- One test artifact or testing description
- One demo walkthrough note or short recording summary

## Audit Method

Review the same project through these roles:

- Recruiter Screener
- Hiring Manager
- Senior Engineer / Technical Interviewer
- Product / User Value Reviewer
- Evidence Analyst
- Risk / Integrity Auditor

Do not collapse the six roles into generic project feedback. Each role should make a different decision, trust different evidence, and reject the project for different reasons.

Make every role reason from the employer side. They are not coaching the candidate in the abstract; they are deciding whether a company should continue, hesitate, or reject based on role fit, level fit, compensation realism, risk, and project quality.

For each role:

- State the decision this role is trying to make.
- State which evidence this role trusts most.
- State what the role cares about.
- List positive signals and negative signals.
- Call out missing information.
- State the fast-reject conditions if they are present.
- State what would change this role's mind.
- Generate likely screening or interview questions.
- Assign a score with explicit point additions and subtractions.
- Give concrete upgrade actions.

Use the detailed role guidance in [references/committee_roles.md](references/committee_roles.md).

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

This overlay does not change the arithmetic of the project score, but it can change the final recommendation.

## Output Contract

Always include:

1. Executive Verdict
2. Intake Summary
3. Candidate Fit Intake
4. Employer-Side Fit Summary
5. Hiring Committee Summary
6. Score Breakdown
7. Role Target Realism
8. Compensation / Level Risk
9. Internship vs Full-Time Readiness
10. Role-by-Role Audit
11. Evidence Gaps
12. Claim-to-Artifact Map
13. Missing Candidate Context Questions
14. Employer Objection Map
15. Red Flags
16. Interview Risk Questions
17. Upgrade Plan for 7, 30, and 90 days
18. Resume Bullet Rewrite
19. README / Demo Suggestions
20. Final Recommendation

Use the verdict labels exactly as written in [templates/audit_report_template.md](templates/audit_report_template.md).

## References

- Use [references/artifact_checklist.md](references/artifact_checklist.md) to judge whether proof is strong enough.
- Use [references/employer_fit_questions.md](references/employer_fit_questions.md) to decide what to ask before making employer-side judgments.
- Use [references/project_quality_standards.md](references/project_quality_standards.md) when deciding whether the project is shallow, complete, interview-safe, or worth keeping.
- Use [references/committee_roles.md](references/committee_roles.md) to keep each reviewer's information needs, rejection logic, and evidence standards distinct.
- Use [templates/resume_bullet_template.md](templates/resume_bullet_template.md) and [templates/interview_questions_template.md](templates/interview_questions_template.md) for the supporting sections.
