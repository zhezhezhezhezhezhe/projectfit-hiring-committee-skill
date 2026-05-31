# Weak Project Audit Example

## Executive Verdict

- Verdict: `Weak but salvageable`
- Confidence level: Medium
- Reason in one paragraph: The project has some legitimate implementation effort, but it currently reads like an unfinished class assignment rather than a project that materially strengthens an internship application. The biggest problem is not the idea itself. It is weak evidence, thin project framing, and low technical defensibility.

## Intake Summary

- Target role: Full-stack engineering intern
- Candidate stage: Bootcamp graduate
- Candidate goal: Add one project to resume quickly
- Time budget: 21 days
- Confirmed facts: GitHub repository exists, React frontend exists, Express API exists, screenshots exist, 12 commits
- Claimed artifacts: repository, screenshots
- Inspected artifacts: none
- Verified artifacts: none
- Unclear inputs: deployment status, test coverage, database schema quality
- Missing inputs: target JD, clear user problem, architecture explanation, proof of original design choices
- Highest evidence tier reached: `Claimed artifact`
- Next artifact pack to request: README opening, repo tree, one schema or API excerpt, one test artifact, one demo walkthrough note

## Hiring Committee Summary

- Recruiter Screener: The project category is common and the current framing is too generic to stand out.
- Hiring Manager: It is unclear why this project matters or whether the candidate finished the hard parts.
- Senior Engineer / Technical Interviewer: The candidate may struggle to explain architecture and error handling.
- Product / User Value Reviewer: There is no strong user problem or workflow story yet.
- Evidence Analyst: The artifact layer is thin.
- Risk / Integrity Auditor: The project is resume-usable only after it is reframed and documented more honestly.

## Score Breakdown

- Role Fit: `8/15`
  Points added: full-stack stack is relevant in a general sense
  Points subtracted: no clear link to target role or JD, generic project framing
  Score rationale: The project is not irrelevant, but it is not convincingly targeted
- Technical Signal: `12/25`
  Points added: working frontend and API, basic CRUD flow
  Points subtracted: no tests shown, little architecture explanation, no meaningful depth beyond standard app wiring
  Score rationale: Some implementation effort exists, but technical signal is still shallow
- Evidence Strength: `9/20`
  Points added: repo and screenshots
  Points subtracted: no clear demo, sparse README, few commits, no diagrams, no tests, no deployment proof
  Score rationale: Most claims are weakly supported
- Project Depth: `8/15`
  Points added: multiple pages and persistence
  Points subtracted: no advanced workflow, no strong business logic, incomplete finish
  Score rationale: Functional but thin
- Communication Quality: `5/10`
  Points added: readable screenshots
  Points subtracted: vague README and unclear project purpose
  Score rationale: The project is hard to explain quickly
- Differentiation: `4/10`
  Points added: some personal branding around the interface
  Points subtracted: common project category with no specific niche
  Score rationale: It blends into the market
- Risk Control: `3/5`
  Points added: scope is believable
  Points subtracted: current bullet language overclaims “production-ready”
  Score rationale: Manageable risk, but current wording is unsafe
- Total: `49/100`

## Role-by-Role Audit

### Recruiter Screener

- Decision this role is making: Does this project create enough relevance and clarity to survive an initial skim?
- Evidence this role trusts most: project title, first bullet, stack labels, fast project summary
- What this role cares about: fast clarity and direct relevance
- Positive signals: full-stack labels, repo link, screenshots
- Negative signals: generic title, generic feature list, no role-specific framing
- Missing information: target role keywords and why this project matters for that role
- Fast reject reasons: interchangeable CRUD framing and no short explanation of why this project matters
- What would change this role's mind: one role-specific summary, better naming, and clearer mapping to full-stack internship work
- Likely screening questions: What problem does this solve? Why should I care about this over any other bootcamp app?
- Score: `5/10`
- Concrete upgrade suggestions: rewrite the project summary to explain who the user is, what they do, and why the workflow matters

### Hiring Manager

- Decision this role is making: Would this candidate look useful on a real team, or only trained on coursework patterns?
- Evidence this role trusts most: workflow completeness, ownership clarity, signs of prioritization, proof the project was finished intentionally
- What this role cares about: ownership, usefulness, completion
- Positive signals: the candidate shipped enough to show follow-through
- Negative signals: unclear user value and incomplete evidence of decision-making
- Missing information: what tradeoffs were made and what the candidate personally owned
- Fast reject reasons: no clear use case, no ownership clarity, or a project that looks incomplete
- What would change this role's mind: a narrower user problem and a short section explaining what the candidate built and what was deferred
- Likely interview questions: What hard problem did you solve? What did you cut? Why this project?
- Score: `5/10`
- Concrete upgrade suggestions: document scope decisions, add a “what I built myself” section, and define one realistic target user

### Senior Engineer / Technical Interviewer

- Decision this role is making: Is there enough engineering depth here to justify technical discussion?
- Evidence this role trusts most: code structure, tests, architecture notes, validation flow, deployment proof
- What this role cares about: architecture and engineering depth
- Positive signals: API and persistence exist
- Negative signals: no tests, no deployment proof, no error-handling discussion, no data model explanation
- Missing information: schema decisions, API design tradeoffs, debugging examples
- Fast reject reasons: CRUD-only implementation with no visible design reasoning or quality controls
- What would change this role's mind: basic tests, one architecture explanation, and concrete notes on validation and failure handling
- Likely technical questions: How is data validated? What happens on failed requests? Why this backend structure?
- Score: `4.5/10`
- Concrete upgrade suggestions: add validation, basic tests, and one architecture explanation diagram

### Product / User Value Reviewer

- Decision this role is making: Does this project solve a user problem in a way anyone would choose to use?
- Evidence this role trusts most: user definition, workflow description, feature prioritization, any validation notes
- What this role cares about: real user value
- Positive signals: interface is coherent
- Negative signals: no strong user problem, no validation, no niche
- Missing information: who uses this and why existing tools fail
- Fast reject reasons: generic audience and no reason the workflow is better than default alternatives
- What would change this role's mind: one defined user segment and one specific recurring task the app makes easier
- Likely product questions: Why would anyone return to this app after the first use?
- Score: `4/10`
- Concrete upgrade suggestions: define one narrow user segment and rewrite features around one specific workflow

### Evidence Analyst

- Decision this role is making: Which claims survive verification and which ones fall apart?
- Evidence this role trusts most: repo quality, README, demo, screenshots, commit history
- What this role cares about: proof
- Positive signals: repository and screenshots exist
- Negative signals: README is sparse, demo is unclear, commit history is thin, no tests or diagrams
- Missing information: local run steps, deployment proof, outputs
- Fast reject reasons: vague README plus no runnable proof for the strongest claims
- What would change this role's mind: setup steps, a deployed build or walkthrough video, and proof that screenshots reflect the current app
- Likely verification questions: Can this be run today? Are the screenshots current?
- Score: `4/10`
- Concrete upgrade suggestions: add setup steps, an architecture section, and a short walkthrough GIF or video

### Risk / Integrity Auditor

- Decision this role is making: What is the fastest way this project could damage the candidate in an interview?
- Evidence this role trusts most: claim wording, scope realism, consistency between repo and narrative
- What this role cares about: fragile claims
- Positive signals: scope is small enough to be believable
- Negative signals: “production-ready” and “scalable” language is unsupported
- Missing information: evidence behind quality claims
- Fast reject reasons: overclaiming production quality or scale with no matching proof
- What would change this role's mind: deleting unsupported quality language and replacing it with specific implementation facts
- Likely pressure-test questions: What makes this production-ready? What scale did you test?
- Score: `4/10`
- Concrete upgrade suggestions: delete unsupported quality claims and replace them with concrete implementation facts

## Evidence Gaps

- Unsupported claim: “Production-ready full-stack platform”
- Missing artifact: tests, deployment proof, monitoring notes, failure handling notes
- Why it matters: the phrase creates technical interview risk immediately

- Unsupported claim: “Built for real users”
- Missing artifact: user interviews, demos, or usage notes
- Why it matters: the product story currently has no proof

## Claim-to-Artifact Map

- Claim: Production-ready quality
- Current proof: none beyond candidate wording
- Evidence tier: `Claimed artifact`
- Confidence: Low
- Safe wording now: Full-stack application with implemented CRUD flows
- What artifact would upgrade this claim: deployment proof, tests, and failure-handling documentation

- Claim: Real-user relevance
- Current proof: screenshot-level presentation only
- Evidence tier: `Claimed artifact`
- Confidence: Low
- Safe wording now: Project aimed at a defined workflow, pending clearer user validation
- What artifact would upgrade this claim: user notes, workflow evidence, and comparison against alternatives

## Red Flags

- Red flag: Generic project positioning
- Severity: Medium
- Why it hurts the candidate: recruiters see many similar projects and will skip this one quickly

- Red flag: Unsupported quality language
- Severity: High
- Why it hurts the candidate: it invites questions the project cannot answer today

## Interview Risk Questions

- Recruiter: Why is this project more relevant than any other full-stack CRUD app?
- Hiring manager: What problem did this solve for a real user?
- Engineer: What is production-ready about it, specifically?

## Upgrade Plan

### 7-Day Plan

- Task: rewrite README, remove inflated claims, define target user and workflow
- Expected outcome: clearer positioning and lower screening risk

### 30-Day Plan

- Task: deploy the app, add tests for one core flow, document architecture and schema
- Expected outcome: stronger technical signal and evidence

### 90-Day Plan

- Task: redesign one feature based on user feedback or replace the project with a narrower, more defensible problem
- Expected outcome: either a credible portfolio asset or a clear decision to move on

## Resume Bullet Rewrite

- Safer bullet: Built a full-stack web application using React, Express, and a relational database, implementing core CRUD flows and documenting setup and feature scope.
- Stronger bullet only if evidence is added: Built and deployed a full-stack application for a defined user workflow, with tested API flows, documented architecture, and a working public demo.
- Evidence needed before using stronger bullet: deployment link, tests, architecture notes, and proof of a defined user workflow

## README / Demo Suggestions

- Exact README additions: add problem statement, target user, architecture section, schema explanation, and limitations section
- Exact demo improvements: publish one end-to-end workflow video and show failure handling or validation states
- Exact evidence improvements: add deployment proof, test output, and a short ownership summary

## Final Recommendation

- Recommendation: `Improve it first`
- Reason: The base is not worthless, but the current version is too generic and too weakly evidenced to carry a resume safely.
