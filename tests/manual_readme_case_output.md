# Manual Test: README Case

## Test Input

Prompt used to invoke the skill:

```text
Use $projectfit-hiring-committee to audit my portfolio project for backend internship applications.

Target role: Backend engineering intern
Candidate stage: Computer science sophomore
Current skills: Python, FastAPI, PostgreSQL, Docker
Project description: Built a study group scheduling app for university clubs
Tech stack: FastAPI, PostgreSQL, Redis, React, Docker, Render
Project artifacts: GitHub repo, README, deployed demo, screenshots, 42 commits, architecture diagram
Target job description: Not provided
Time budget: 30 days
Candidate goal: Decide whether this project is strong enough for internship applications this summer
```

## Output

# Hiring Committee Project Audit Report

## Executive Verdict

- Verdict: `Promising but needs work`
- Confidence level: Medium
- Reason in one paragraph: The project already points in the right direction for backend internship hiring because it shows a concrete use case, a backend-centered stack, visible build artifacts, and a believable scope for a sophomore candidate. It still falls short of fully resume-safe strength because the evidence layer is incomplete: there is no pasted job description, no explicit proof of testing depth, no visible user validation, and the artifact summary is broad rather than specific. The project is keepable, but it should be tightened before being treated as a flagship project.

## Intake Summary

- Target role: Backend engineering intern
- Role direction: Backend engineering
- Employment target: Internship
- Candidate stage: Computer science sophomore
- Education: not provided beyond sophomore status
- Career history summary: student-level candidate with no other history provided
- Prior internships or work history: not provided
- Compensation target: not provided
- Location or remote preference: not provided
- Target company type: not provided
- Candidate goal: Decide whether this project is strong enough for internship applications this summer
- Time budget: 30 days
- Confirmed facts: backend-oriented target role, study-group scheduling use case, FastAPI/PostgreSQL/Redis/React/Docker/Render stack, artifact claims covering repo/README/demo/screenshots/42 commits/architecture diagram
- Claimed artifacts: GitHub repo, README, deployed demo, screenshots, 42 commits, architecture diagram
- Inspected artifacts: none
- Verified artifacts: none
- Unclear inputs: who the real users were, whether the app was actually used, what testing exists, what the candidate personally implemented, how reminders or scheduling conflicts are handled, whether the deployed demo still works
- Missing inputs: target JD, README depth, code structure details, test evidence, demo walkthrough, failure handling notes
- Highest evidence tier reached: `Claimed artifact`
- Next artifact pack to request: README opening, repo tree, one architecture or request-flow excerpt, one schema or API excerpt, one testing artifact, one demo walkthrough note

## Candidate Fit Intake

- Employment target: internship
- Role direction: backend engineering
- Candidate stage: computer science sophomore
- Career-history signal: early-stage candidate with no stated internships, work history, or team delivery experience
- Compensation target: not provided
- Location or remote preference: not provided
- Target company type: not provided
- Constraints or deal breakers: not provided
- Missing candidate context that materially affects employer judgment: prior experience, company target, geography, work constraints, and compensation expectations

## Employer-Side Fit Summary

- Recruiter-level fit: plausible for internship screening because the role target and project direction are aligned, but the profile is still thin.
- Hiring-manager-level fit: potentially useful as an internship candidate, but ownership and maturity signals need stronger proof.
- Technical-level fit: enough to justify backend-intern discussion, not enough yet for stronger level claims.
- Main reasons an employer would continue: relevant stack, believable project scope, concrete problem category.
- Main reasons an employer would hesitate: no clear ownership boundary, no experience context, no inspected technical artifacts.

## Role Loading Mode

- Mode: `Full committee mode`
- Loaded roles: recruiter screener, hiring manager, senior engineer, product reviewer, evidence analyst, risk auditor
- Non-run roles: none
- Why this mode was used: the prompt asked for a general hiring-committee audit of one project

## Target Role Pack Used

- Pack: `Backend Engineering`
- Why it was selected: the stated target role and stack point to backend internship evaluation
- Role direction confidence: inferred from the target role and stack

## Target-Role Fit Analysis

- Target-role fit: `Partial fit`
- Signals that support fit: backend-heavy stack, concrete scheduling workflow, and a believable internship target
- Gaps that reduce fit: only claimed artifacts, no inspected testing, no schema excerpt, and no failure-handling proof
- Strongest artifact for this target role: claimed architecture diagram and backend stack summary
- Weakest missing artifact for this target role: README architecture excerpt plus one schema or API example
- Best alternative role direction if current target is weak: fullstack internship if the frontend contribution is also meaningful

## Hiring Committee Summary

- Recruiter Screener: Relevant enough to earn a second look, but the project still needs sharper backend framing.
- Hiring Manager: Scope is believable and useful, but ownership and completion quality need clearer proof.
- Senior Engineer / Technical Interviewer: There may be real technical depth here, but the current material does not prove it strongly enough.
- Product / User Value Reviewer: The workflow is plausible, though user validation is currently assumed rather than shown.
- Evidence Analyst: Artifact coverage is decent on paper, but several important claims are still unsupported by concrete examples.
- Risk / Integrity Auditor: Main risk is overstating completeness or adoption without enough evidence.

## Committee Conflict Summary

- Main agreement: the project is directionally promising for backend internships but still under-evidenced
- Main disagreement: the recruiter sees enough relevance to continue, while the evidence and technical roles want more proof before strong confidence
- Which role is most optimistic: Recruiter Screener
- Which role is most skeptical: Evidence Analyst
- How the disagreement changes the final recommendation: keep the project, but do not treat it as fully resume-ready without the next artifact pack

## Score Breakdown

- Role Fit: `12/15`
  Points added: direct backend internship alignment, backend-heavy stack, concrete scheduling workflow
  Points subtracted: no target JD mapping, React may blur the backend-first story
  Score rationale: Strong enough relevance, but not yet tightly translated into hiring language
- Technical Signal: `18/25`
  Points added: service stack includes API, database, cache, deployment, multi-component architecture
  Points subtracted: no explicit testing proof, no stated architecture decisions, no failure-mode evidence, no proof that Redis is used for a meaningful engineering problem
  Score rationale: Better than a toy CRUD claim, but the strongest technical claims are still under-evidenced
- Evidence Strength: `14/20`
  Points added: repo, README, demo, screenshots, commit history, architecture diagram
  Points subtracted: artifacts are listed but not inspected, no video walkthrough, no test output, no sample API docs, no visible claim-to-artifact mapping
  Score rationale: Good artifact breadth, only moderate artifact depth
- Project Depth: `11/15`
  Points added: real user workflow, scheduling domain, likely persistence and reminder logic
  Points subtracted: unclear conflict logic, unclear admin flows, unclear edge cases, unclear completeness
  Score rationale: Potentially solid, but not yet demonstrated at interview-safe depth
- Communication Quality: `7/10`
  Points added: one-sentence project description is understandable, stack is clearly listed
  Points subtracted: project story is still generic, no strong one-line backend value framing, no README quality evidence in the prompt itself
  Score rationale: Clear enough to start, not yet polished enough to win on presentation
- Differentiation: `7/10`
  Points added: scheduling for university clubs is more specific than a todo app
  Points subtracted: student scheduling is still a familiar project category unless conflict logic or operational decisions are made more distinctive
  Score rationale: Moderately differentiated, not yet memorable
- Risk Control: `3/5`
  Points added: scope seems believable for candidate stage
  Points subtracted: adoption, ownership, testing, and production-readiness could easily be overstated
  Score rationale: Manageable risk if wording stays conservative
- Total: `72/100`

## Role Target Realism

- Current target realism: `Strong`
- Reason: backend internship is a believable target for a sophomore with a backend-oriented project and realistic time horizon.
- Better target if current target is mismatched: n/a

## Compensation / Level Risk

- Compensation target: not provided
- Compensation realism: `Not provided`
- Level target: internship
- Level realism: `Realistic`
- Reason: the project can support internship positioning, but there is no basis for stronger compensation or level claims.

## Internship vs Full-Time Readiness

- Internship readiness: `Borderline`
- Full-time readiness: `Not ready`
- Why: the project is directionally strong for an internship candidate, but the evidence and experience layer are still too thin for high-confidence full-time positioning.

## Role-by-Role Audit

### Recruiter Screener

- Decision this role is making: Does the project read as relevant to backend internship hiring within a fast skim?
- Evidence this role trusts most: title, first bullet, stack summary, deployed-demo mention, README opening
- What this role cares about: quick relevance, clean backend wording, no generic fluff
- Positive signals: FastAPI, PostgreSQL, Redis, deployed app, specific scheduling problem
- Negative signals: project description is still broad, backend contribution is not separated from frontend work
- Missing information: exact one-line resume framing, role-specific keywords from a target JD
- Fast reject reasons: sounds like a class project with generic wording or unclear backend ownership
- What would change this role's mind: one strong backend-first bullet and a sharper project title
- Likely screening questions: What does the app do? What backend problems did you solve? What did you personally build?
- Score: `8/10`
- Concrete upgrade suggestions: rewrite the project summary around API design, persistence, scheduling logic, and deployment rather than “app” language

### Hiring Manager

- Decision this role is making: Would this candidate look useful and finish work on an intern team?
- Evidence this role trusts most: end-to-end completeness, ownership cues, believable scope, evidence of iteration
- What this role cares about: follow-through, clarity of ownership, practical usefulness
- Positive signals: believable candidate-stage scope, concrete user group, signs of iteration through 42 commits
- Negative signals: no proof of what was cut, what was learned, or whether users actually tried it
- Missing information: features deferred, candidate-owned components, maintenance or polish decisions
- Fast reject reasons: feels like a stitched demo without real understanding or ownership
- What would change this role's mind: explicit ownership statement and one documented tradeoff
- Likely interview questions: Why this problem? What was hardest? What did you defer?
- Score: `7.5/10`
- Concrete upgrade suggestions: add a short README section on ownership, tradeoffs, and what the next milestone would be

### Senior Engineer / Technical Interviewer

- Decision this role is making: Can the candidate survive technical follow-up?
- Evidence this role trusts most: architecture notes, schema, tests, request flow, deployment reasoning
- What this role cares about: data modeling, tradeoffs, validation, failure handling
- Positive signals: multi-service stack, likely persistence layer, probable background-work use case for Redis, deployed architecture
- Negative signals: no visible tests, no proof of scheduling logic complexity, no failure-path explanation
- Missing information: schema choices, Redis purpose, auth model, reminder flow, monitoring, testing
- Fast reject reasons: candidate cannot explain why these technologies were chosen or how the system behaves when something fails
- What would change this role's mind: architecture walkthrough, sequence diagram, test evidence, failure-mode notes
- Likely technical questions: Why Redis? How are conflicts detected? What happens if reminder delivery fails? How would you debug production issues on Render?
- Score: `7/10`
- Concrete upgrade suggestions: add one sequence diagram, one schema excerpt, and one test/demo artifact showing non-happy-path behavior

### Product / User Value Reviewer

- Decision this role is making: Is there a real user problem or only a portfolio shell?
- Evidence this role trusts most: user problem statement, workflow, alternatives, observed friction
- What this role cares about: why this workflow matters and why the chosen features exist
- Positive signals: target user is identifiable, coordination pain is believable, scheduling is a recurring workflow
- Negative signals: no stated evidence that club organizers actually struggled with this enough to adopt a new tool
- Missing information: user interviews, observed pain points, comparison against group chat/spreadsheets/forms
- Fast reject reasons: product story depends on generic startup language or no real user behavior
- What would change this role's mind: three concrete user observations or one pilot story
- Likely product questions: Why not Google Forms plus group chat? What exact scheduling pain were you solving?
- Score: `7/10`
- Concrete upgrade suggestions: add a “why this exists” section with one concrete before/after workflow story

### Evidence Analyst

- Decision this role is making: Which claims are truly supported?
- Evidence this role trusts most: repo, README, live demo, screenshots, commit history, diagrams, docs, tests
- What this role cares about: claim-to-proof linkage
- Positive signals: the artifact set names several strong categories
- Negative signals: the prompt names categories, but not the content quality inside them
- Missing information: repo quality, demo state, architecture-diagram usefulness, commit-history pattern, README depth
- Fast reject reasons: strong claims but weak or generic artifacts once opened
- What would change this role's mind: concrete artifact excerpts and a short walkthrough video
- Likely verification questions: Does the demo still work? Does the architecture diagram match the code? Do commits show real iteration?
- Score: `7.5/10`
- Concrete upgrade suggestions: attach one screenshot of test output, one screenshot of the deployed flow, and one concise architecture explanation

### Risk / Integrity Auditor

- Decision this role is making: What could damage credibility under pressure?
- Evidence this role trusts most: consistency across resume/README/demo, believable scope, conservative claim wording
- What this role cares about: inflated language, thin wrapper risk, undefendable claims
- Positive signals: project scope sounds believable and not obviously inflated
- Negative signals: easy to overclaim production quality or user adoption from the current evidence summary
- Missing information: authorship boundaries, external usage, security/privacy considerations
- Fast reject reasons: claiming impact, scale, or robustness without proof
- What would change this role's mind: tighter wording and explicit limitations
- Likely pressure-test questions: Did real clubs use this? What did you build yourself? What breaks first if usage increases?
- Score: `7/10`
- Concrete upgrade suggestions: add a limitations section and keep resume bullets inside what artifacts actually prove

## Evidence Gaps

- Unsupported claim: that the project is already strong enough for internship use without more artifact inspection
- Missing artifact: test output or testing description
- Why it matters: testing is one of the easiest ways for interviewers to separate real backend work from surface assembly

- Unsupported claim: that the scheduling logic is technically interesting
- Missing artifact: schema excerpt, conflict-resolution explanation, sequence diagram, or code walkthrough
- Why it matters: backend differentiation depends on concrete implementation detail

- Unsupported claim: that the project solves a real user pain in practice
- Missing artifact: user notes, trial feedback, or even one observed workflow story
- Why it matters: product credibility and hiring-manager confidence stay capped without this

## Claim-to-Artifact Map

- Claim: The project has enough backend depth to support internship discussion
- Current proof: candidate-provided stack summary and named artifacts only
- Evidence tier: `Claimed artifact`
- Confidence: Medium-low
- Safe wording now: Backend-oriented scheduling project with likely API, persistence, and deployment work
- What artifact would upgrade this claim: README architecture section, repo tree, one schema or API excerpt, and one testing artifact

- Claim: The scheduling logic is technically interesting
- Current proof: scheduling domain description plus Redis in the stack
- Evidence tier: `Claimed artifact`
- Confidence: Low
- Safe wording now: Scheduling project that may include conflict handling or reminder logic
- What artifact would upgrade this claim: sequence diagram, conflict-resolution explanation, schema excerpt, or code walkthrough

- Claim: The project solves a real user pain in practice
- Current proof: candidate narrative only
- Evidence tier: `Claimed artifact`
- Confidence: Low
- Safe wording now: Project aimed at a believable coordination problem for university clubs
- What artifact would upgrade this claim: user notes, pilot feedback, or one concrete before-and-after workflow story

## Missing Candidate Context Questions

- Must-ask before high-confidence employer judgment: What exact backend role family are you targeting, what company types are you applying to, and what prior internship or team experience do you have?
- Strongly recommended follow-ups: What did you personally build versus the frontend or deployment layer, what locations are you targeting, and what level or compensation expectations do you have?
- Optional follow-ups: Are there work-authorization constraints, and are you optimizing more for brand, learning, compensation, or speed of landing interviews?

## Employer Objection Map

- Likely employer objection: The candidate may be too early-stage to stand out beyond a generic project-based internship application.
- Why it appears: no experience context, no inspected artifact depth, and no explicit ownership boundary.
- What evidence or change would reduce it: clearer ownership, stronger technical artifacts, and any prior team-based or internship signal.

- Likely employer objection: The project sounds promising, but the company cannot tell whether the backend depth is real.
- Why it appears: the stack is named, but the architecture and testing evidence were not inspected.
- What evidence or change would reduce it: README architecture section, schema excerpt, test artifact, and one demo walkthrough.

## Red Flags

- Red flag: Artifact list is stronger than the evidence detail currently shown
- Severity: Medium
- Why it hurts the candidate: interviewers may expect more depth than the candidate can immediately prove

- Red flag: Backend ownership is implied rather than stated
- Severity: Medium
- Why it hurts the candidate: mixed frontend/backend stacks often blur what the candidate actually understands

- Red flag: Production-readiness could be overstated from a deployed demo alone
- Severity: Low
- Why it hurts the candidate: weak claim discipline creates unnecessary credibility risk

## Interview Risk Questions

- Recruiter: Explain this project in one sentence without using “platform” or “solution.”
- Hiring manager: What did you learn about real scheduling pain from the target users?
- Engineer: Why did you add Redis, and what fails if that component becomes unavailable?

## Portfolio Project Ranking

- Project: Study group scheduling app
- Best target role: Backend engineering intern
- Target-role fit: `Partial fit`
- Hiring signal: medium
- Evidence strength: medium-low
- Main risk: strong backend claims without inspected artifacts
- Keep / Improve / Reframe / Remove: `Improve`
- Priority: `1`

## Upgrade Plan

### 7-Day Plan

- Task: Rewrite the README opening, add an ownership section, and tighten the resume bullet language
- Expected outcome: clearer backend positioning and lower screening risk

### 30-Day Plan

- Task: Add one architecture walkthrough, one schema or sequence artifact, and one testing artifact
- Expected outcome: stronger technical defensibility in interviews

### 90-Day Plan

- Task: Collect lightweight user feedback and ship one improvement based on it
- Expected outcome: better product credibility and stronger differentiation

## Targeted Portfolio Upgrade Plan

### 7-Day Focus

- Project or artifact to prioritize: README opening, repo tree, and backend-first summary
- Why this matters for the target role: backend screening depends on fast clarity and visible architecture
- Concrete output: tighter project title, one-sentence backend summary, and README architecture excerpt

### 30-Day Focus

- Project or artifact to prioritize: schema, testing, and failure-handling proof
- Why this matters for the target role: backend differentiation comes from defensible implementation details
- Concrete output: one schema excerpt, one test artifact, and one failure-mode note

### 90-Day Focus

- Project or artifact to prioritize: stronger runtime and user-validation evidence
- Why this matters for the target role: better artifact depth improves both technical and hiring-manager confidence
- Concrete output: demo walkthrough, limited pilot notes, and operational follow-up

## Resume Bullet Rewrite

- Safer bullet: Built and deployed a study-group scheduling application for university clubs using FastAPI, PostgreSQL, Redis, React, Docker, and Render, with backend workflows for event coordination and data persistence.
- Stronger bullet only if evidence is added: Built and piloted a scheduling application for university clubs, implementing backend APIs, persistence, and reminder workflows with documented user feedback and deployed infrastructure.
- Evidence needed before using stronger bullet: proof of pilot use or feedback, explicit testing/deployment evidence, and clearer authorship boundaries

## README / Demo Suggestions

- Exact README additions: add “Why this exists,” “Architecture and tradeoffs,” “What I built,” and “Testing and limitations” sections
- Exact demo improvements: record a 60 to 90 second walkthrough that shows event creation, conflict handling, reminder flow, and one admin or moderation path
- Exact evidence improvements: add one test artifact, one diagram tied to request flow, and one short note describing a real or simulated user workflow

## Final Recommendation

- Recommendation: `Improve it first`
- Reason: The project is worth keeping, but it should not yet be treated as a top-tier internship project until the candidate proves more of the technical and evidence layer.

## Output Check

- Template coverage: Pass. The output covers the current required sections from `templates/audit_report_template.md`, including `Claim-to-Artifact Map`.
- Evidence boundaries: Pass. Confirmed facts, unclear inputs, missing inputs, unsupported claims, and missing artifacts are separated.
- Evidence tiering: Pass. Named artifacts are treated as `Claimed artifact`, not inspected proof.
- Employer-fit overlay: Pass. The report stays conservative on role, level, and full-time readiness because candidate context is incomplete.
- Target-role-pack overlay: Pass. The report names the backend pack and keeps fit judgment below strong confidence because artifacts are only claimed.
- Scoring discipline: Pass. The report explains additions and subtractions for each scoring category and stays inside the 100-point rubric.
- Recommendation quality: Pass. Recommendations are concrete and time-bounded rather than generic encouragement.
- Main weakness in this run: The test input is still summary-level. The skill can produce a coherent audit, but stronger validation needs actual repo/demo/README contents, not only metadata about them.
