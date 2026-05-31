# ProjectFit Hiring Committee Skill

`projectfit-hiring-committee` is a GitHub-ready Codex Skill that audits a candidate technical portfolio project and employer-side fit the way a real hiring panel would.

It is built for internship and early-career software engineering, data, AI, and adjacent technical job applications. The Skill does not try to motivate the user. It tries to answer a narrower question: does this project create enough hiring signal to survive screening and technical discussion?

## Why this exists

Most portfolio feedback is too vague to be useful. Candidates get praise without evidence, recruiters get generic project blurbs, and technical interviewers end up discovering that the project cannot survive basic questioning.

This Skill fixes that by simulating six reviewers with different incentives:

- Recruiter Screener
- Hiring Manager
- Senior Engineer / Technical Interviewer
- Product / User Value Reviewer
- Evidence Analyst
- Risk / Integrity Auditor

Each role looks for different proof, different risks, and different reasons to reject or advance a project.

## Who it is for

- Students targeting internships
- Early-career technical applicants
- Self-taught developers
- Career switchers building portfolio projects
- Candidates deciding whether to improve, reframe, or replace a project

## How the committee works

The Skill accepts freeform project information, converts it into a standard intake, asks follow-up questions when employer-side context is missing, identifies missing evidence, then runs a role-by-role audit. Scores are evidence-driven and penalties are explicit. Claims are not upgraded without proof.

The final report answers:

- Is the project resume-ready right now?
- What will a recruiter understand in 10 to 20 seconds?
- Does the project prove technical depth or just surface familiarity?
- Is there a real user problem and credible product framing?
- What evidence is missing?
- Which claims will collapse in an interview?

## Required inputs

- Target role
- Role direction
- Employment target
- Candidate stage
- Education or career stage detail
- Career history summary
- Current skills
- Compensation target, if relevant
- Location or remote preference, if relevant
- Target company type, if known
- Project description
- Tech stack
- Project artifacts
- Target job description, optional but recommended
- Time budget
- Candidate goal

## Output report structure

- Executive Verdict
- Intake Summary with evidence tiers and next artifact pack
- Candidate Fit Intake
- Employer-Side Fit Summary
- Hiring Committee Summary
- Score Breakdown
- Role Target Realism
- Compensation / Level Risk
- Internship vs Full-Time Readiness
- Role-by-Role Audit
- Evidence Gaps
- Claim-to-Artifact Map
- Missing Candidate Context Questions
- Employer Objection Map
- Red Flags
- Interview Risk Questions
- Upgrade Plan for 7, 30, and 90 days
- Resume Bullet Rewrite
- README / Demo Suggestions
- Final Recommendation

## Example use case

Example prompt:

```text
Use $projectfit-hiring-committee to audit my portfolio project for backend internship applications.

Target role: Backend engineering intern
Role direction: Backend engineering
Employment target: Internship
Candidate stage: Computer science sophomore
Career history summary: Course projects only, no prior internships
Current skills: Python, FastAPI, PostgreSQL, Docker
Compensation target: Standard summer internship range
Location or remote preference: US remote or Bay Area hybrid
Target company type: Product-focused software companies
Project description: Built a study group scheduling app for university clubs
Tech stack: FastAPI, PostgreSQL, Redis, React, Docker, Render
Project artifacts: GitHub repo, README, deployed demo, screenshots, 42 commits, architecture diagram
Target job description: Optional pasted JD here
Time budget: 30 days
Candidate goal: Decide whether this project is strong enough for internship applications this summer
```

## Repository structure

```text
projectfit-hiring-committee-skill/
├── AGENTS.md
├── LICENSE
├── README.md
├── SKILL.md
├── .gitignore
├── agents/
│   └── openai.yaml
├── docs/
├── examples/
├── references/
├── rubrics/
└── templates/
```

## Roadmap

- v0.1: Instruction-only Skill with templates, rubrics, references, and examples
- v0.2: Tighter examples and more target-role variants
- v0.3: Optional guidance packs for frontend, backend, data, and AI project categories

## Limitations

- This Skill cannot verify hidden work that does not appear in artifacts.
- It is calibrated for internship and early-career hiring, not senior-level evaluation.
- It does not replace an actual recruiter or interviewer.
- It assumes the user is willing to hear critical feedback.
