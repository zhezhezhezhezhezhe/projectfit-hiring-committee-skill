# AI Wrapper Risk Audit Example

## Executive Verdict

- Verdict: `Not resume-ready`
- Confidence level: High
- Reason in one paragraph: The project currently looks like a thin AI wrapper built around an external model API with little proof of original problem solving, weak evidence of technical depth, and high interview fragility. The candidate should not use this project on a resume in its current form. It needs either a serious differentiation layer or replacement.

## Intake Summary

- Target role: AI engineering intern
- Role direction: AI engineering
- Employment target: Internship
- Candidate stage: Self-taught developer
- Education: self-taught
- Career history summary: candidate is relying heavily on this project as a primary AI signal
- Prior internships or work history: not provided
- Compensation target: not provided
- Location or remote preference: not provided
- Target company type: not provided
- Candidate goal: Show AI relevance quickly
- Time budget: 45 days
- Confirmed facts: public repository, chatbot UI, model API integration, landing-page style README, screenshots
- Claimed artifacts: repo, README, screenshots
- Inspected artifacts: landing-page style README and screenshots
- Verified artifacts: none
- Unclear inputs: evaluation method, retrieval pipeline depth, prompt controls, data provenance, deployment reliability
- Missing inputs: tests, architecture diagram, benchmark results, meaningful user workflow, original data work, interview-safe explanation of design choices
- Highest evidence tier reached: `Inspected artifact`
- Next artifact pack to request: architecture notes, evaluation examples, benchmark prompts, one failure-case walkthrough

## Candidate Fit Intake

- Employment target: internship
- Role direction: AI engineering
- Candidate stage: self-taught developer
- Career-history signal: weak because no broader work, research, or internship context is shown
- Compensation target: not provided
- Location or remote preference: not provided
- Target company type: not provided
- Constraints or deal breakers: none stated
- Missing candidate context that materially affects employer judgment: prior experience, employer target, location constraints, and what role level the candidate is actually aiming for

## Employer-Side Fit Summary

- Recruiter-level fit: the AI label may create initial interest, but the project is too generic to create strong confidence
- Hiring-manager-level fit: weak because it does not yet show team-relevant usefulness or differentiated problem solving
- Technical-level fit: weak because the visible system depth is too shallow for AI-intern credibility
- Main reasons an employer would continue: there is at least a built prototype and some visible initiative
- Main reasons an employer would hesitate: weak originality, weak evaluation evidence, and missing broader candidate context

## Role Loading Mode

- Mode: `Full committee mode`
- Loaded roles: recruiter screener, hiring manager, senior engineer, product reviewer, evidence analyst, risk auditor
- Non-run roles: none
- Why this mode was used: the user asked for a full hiring-panel audit of one AI-targeted project

## Target Role Pack Used

- Pack: `AI / ML Engineering`
- Why it was selected: the stated role direction is AI engineering
- Role direction confidence: clear

## Target-Role Fit Analysis

- Target-role fit: `Weak fit`
- Signals that support fit: visible model API integration and at least a complete request-response prototype
- Gaps that reduce fit: no evaluation, no retrieval depth, no data reasoning, and high wrapper risk
- Strongest artifact for this target role: inspected README and screenshots showing a working interface
- Weakest missing artifact for this target role: evaluation evidence and failure analysis
- Best alternative role direction if current target is weak: product engineering only if the workflow becomes more specific and honest

## Hiring Committee Summary

- Recruiter Screener: The word “AI” will attract attention, but the project still looks generic on a fast read.
- Hiring Manager: It is not yet clear why a team would value this over any weekend wrapper around a hosted model API.
- Senior Engineer / Technical Interviewer: The project appears technically shallow and risky to defend live.
- Product / User Value Reviewer: The user problem is vague and the workflow is not differentiated.
- Evidence Analyst: Most important claims are unsupported.
- Risk / Integrity Auditor: High collapse risk under technical questioning.

## Committee Conflict Summary

- Main agreement: the project should not currently anchor AI internship applications
- Main disagreement: the recruiter sees some surface relevance while the technical and risk roles see severe weakness
- Which role is most optimistic: Recruiter Screener
- Which role is most skeptical: Risk / Integrity Auditor
- How the disagreement changes the final recommendation: the project needs a major rebuild or replacement before it is safe for AI-targeted resumes

## Score Breakdown

- Role Fit: `7/15`
  Points added: AI category is relevant to the target role on the surface
  Points subtracted: no clear mapping to specific AI engineering responsibilities beyond API usage
  Score rationale: superficial alignment only
- Technical Signal: `8/25`
  Points added: model API wiring, basic prompt flow, simple UI integration
  Points subtracted: no evaluation, no retrieval depth, no pipeline instrumentation, no testing, no meaningful systems thinking
  Score rationale: very thin technical proof
- Evidence Strength: `7/20`
  Points added: repo and screenshots
  Points subtracted: no demo depth, no architecture, no benchmark, no dataset explanation, weak README
  Score rationale: artifact surface exists but does not support strong claims
- Project Depth: `5/15`
  Points added: there is at least a complete request-response loop
  Points subtracted: shallow workflow, no strong control layer, no domain-specific value
  Score rationale: closer to a wrapper than a product or system
- Communication Quality: `5/10`
  Points added: the project is visually presentable
  Points subtracted: README uses broad claims like “revolutionary learning assistant” without proof
  Score rationale: style exceeds substance
- Differentiation: `2/10`
  Points added: minor custom prompt presets
  Points subtracted: no unique dataset, no niche workflow, no benchmarked advantage
  Score rationale: highly interchangeable
- Risk Control: `1/5`
  Points added: scope is at least small enough to be understandable
  Points subtracted: inflated language, weak originality, and likely inability to defend internals
  Score rationale: high risk
- Total: `35/100`

## Role Target Realism

- Current target realism: `Borderline`
- Reason: AI internship is not impossible, but the current project is too weak to support that target confidently.
- Better target if current target is mismatched: broader software internships or a rebuilt AI project with evaluation depth.

## Compensation / Level Risk

- Compensation target: not provided
- Compensation realism: `Not provided`
- Level target: internship
- Level realism: `Needs stronger proof`
- Reason: the candidate does not yet have enough visible AI depth to justify confident employer-side screening even at the internship layer.

## Internship vs Full-Time Readiness

- Internship readiness: `Not ready`
- Full-time readiness: `Not ready`
- Why: the current project is too generic and under-evidenced to serve as a reliable employer-side signal for either track.

## Role-by-Role Audit

### Recruiter Screener

- Decision this role is making: Does this project look like meaningful AI work or just another chatbot wrapper?
- Evidence this role trusts most: project title, first bullet, problem framing, visible workflow differentiation
- What this role cares about: fast relevance and clarity
- Positive signals: AI label, repo link, screenshots
- Negative signals: project sounds like many other chatbot demos
- Missing information: what specific problem this solves better than a generic assistant
- Fast reject reasons: a generic chatbot summary with no niche, no workflow, and no real reason to care
- What would change this role's mind: narrower problem framing and one sentence showing why the workflow is not commodity
- Likely screening questions: What makes this different? Why is this relevant to the target AI role?
- Score: `4.5/10`
- Concrete upgrade suggestions: rewrite the project around a specific use case and remove broad category claims from the title

### Hiring Manager

- Decision this role is making: Would this project make the candidate look useful to an AI team?
- Evidence this role trusts most: domain problem, system ownership, product usefulness, signs of thoughtful iteration
- What this role cares about: usefulness and ownership
- Positive signals: the candidate assembled a working flow
- Negative signals: little evidence of original product thinking or delivery tradeoffs
- Missing information: who the user is, what pain point exists, and what non-trivial decisions were made
- Fast reject reasons: no evidence the project solves anything beyond “I connected a model API”
- What would change this role's mind: one domain workflow, one tradeoff note, and clearer ownership of the non-trivial pieces
- Likely interview questions: Why should a team care about this? What part was genuinely hard?
- Score: `3.5/10`
- Concrete upgrade suggestions: choose one domain problem, add a measurable workflow, and document what the candidate built beyond API glue

### Senior Engineer / Technical Interviewer

- Decision this role is making: Is there any real AI or systems engineering depth here?
- Evidence this role trusts most: architecture, evaluation notes, retrieval design, reliability controls, tests
- What this role cares about: engineering depth
- Positive signals: there is at least one external model integration
- Negative signals: no evaluation, no retrieval analysis, no prompt versioning, no cost controls, no tests, no fallback behavior
- Missing information: system boundaries, model choice reasoning, error handling, data pipeline
- Fast reject reasons: wrapper-level implementation with no evaluation or system reasoning
- What would change this role's mind: evaluation evidence, clearer architecture, and one defensible technical choice beyond default tooling
- Likely technical questions: Why this model? How is output quality evaluated? What happens when the model fails or hallucinates?
- Score: `3/10`
- Concrete upgrade suggestions: add an evaluation harness, prompt/version tracking, one failure analysis section, and basic reliability controls

### Product / User Value Reviewer

- Decision this role is making: Would anyone choose this over direct access to a general-purpose model?
- Evidence this role trusts most: user problem definition, repeat-use workflow, domain constraints, validation
- What this role cares about: actual user value
- Positive signals: conversational interface is easy to understand
- Negative signals: no specific user problem, no repeat-use reason, no domain constraint
- Missing information: target user, recurring workflow, success criteria
- Fast reject reasons: no clear answer to “Why not just use ChatGPT directly?”
- What would change this role's mind: a constrained user task, domain-specific inputs, and proof the workflow improves something measurable
- Likely product questions: Why would a user choose this instead of ChatGPT directly?
- Score: `2.5/10`
- Concrete upgrade suggestions: narrow the project to one workflow where structured inputs, domain constraints, or retrieval materially matter

### Evidence Analyst

- Decision this role is making: Which AI-related claims are supported, and which ones are branding only?
- Evidence this role trusts most: repo depth, architecture notes, benchmarks, demos, before-and-after examples
- What this role cares about: proof
- Positive signals: screenshots and code repository
- Negative signals: no serious README, no architecture, no benchmark, no walkthrough of outputs, no logs or examples showing quality
- Missing information: almost every claim that matters
- Fast reject reasons: strong AI language with no evaluation, no benchmark, and no visible system detail
- What would change this role's mind: reproducible examples, evaluation notes, and clearer evidence connecting claims to artifacts
- Likely verification questions: What did the model actually improve? Where is the proof?
- Score: `3/10`
- Concrete upgrade suggestions: add before-and-after examples, evaluation notes, architecture diagram, and reproducible test prompts

### Risk / Integrity Auditor

- Decision this role is making: How likely is this project to collapse under credibility pressure?
- Evidence this role trusts most: claim wording, originality, system depth, and consistency across all artifacts
- What this role cares about: fragility under scrutiny
- Positive signals: the project does not pretend to be enterprise-scale yet
- Negative signals: originality is weak, technical depth is weak, and marketing language is stronger than proof
- Missing information: candidate understanding of internals
- Fast reject reasons: generic AI wrapper plus inflated language and no defensible differentiator
- What would change this role's mind: safer framing and materially deeper technical or product substance
- Likely pressure-test questions: What did you build besides the wrapper? Why is this not replaceable by a prompt and a hosted UI?
- Score: `2/10`
- Concrete upgrade suggestions: remove inflated language immediately and either deepen the system or replace the project

## Evidence Gaps

- Unsupported claim: “AI learning platform”
- Missing artifact: domain-specific workflow proof, user results, architecture depth
- Why it matters: the phrase implies more product and system substance than the project currently shows

- Unsupported claim: “Improves student outcomes”
- Missing artifact: evaluation data or user study
- Why it matters: outcome claims without evidence are credibility failures

- Unsupported claim: “Advanced RAG pipeline”
- Missing artifact: retrieval design notes, indexing strategy, benchmark examples
- Why it matters: technical interviewers will test this immediately

## Claim-to-Artifact Map

- Claim: Advanced AI system depth
- Current proof: inspected README style and screenshots, plus claimed model integration
- Evidence tier: `Inspected artifact`
- Confidence: Low
- Safe wording now: Prototype assistant using a hosted language model API and prompt flows
- What artifact would upgrade this claim: retrieval design, evaluation notes, and system architecture details

- Claim: Measurable user benefit
- Current proof: none
- Evidence tier: `Claimed artifact`
- Confidence: Low
- Safe wording now: Narrow assistant prototype with unproven value
- What artifact would upgrade this claim: workflow outcomes, before-and-after examples, or user evaluation evidence

## Missing Candidate Context Questions

- Must-ask before high-confidence employer judgment: Are you targeting AI internship roles specifically, and what prior data, ML, software, or research experience do you have beyond this project?
- Strongly recommended follow-ups: What company types are you targeting, what location constraints do you have, and what part of the AI stack do you want employers to trust you with?
- Optional follow-ups: Do you have compensation or level expectations that assume stronger AI depth, and are there other projects with more defensible signal?

## Employer Objection Map

- Likely employer objection: This is another shallow AI wrapper with no differentiated signal.
- Why it appears: the project has generic workflow, weak evaluation evidence, and little visible technical substance.
- What evidence or change would reduce it: evaluation results, architecture depth, and a more constrained domain workflow.

- Likely employer objection: The candidate may be aiming at AI roles without enough underlying depth.
- Why it appears: no broader candidate-history context and no strong project-level proof.
- What evidence or change would reduce it: prior technical work, deeper system implementation, or a stronger project replacement.

## Red Flags

- Red flag: Generic AI wrapper risk
- Severity: High
- Why it hurts the candidate: it is one of the first patterns experienced reviewers discount

- Red flag: Marketing language outruns evidence
- Severity: High
- Why it hurts the candidate: the project sounds stronger than it is, which increases interview collapse risk

- Red flag: Weak originality
- Severity: Medium
- Why it hurts the candidate: it does not signal strong independent problem solving yet

## Interview Risk Questions

- Recruiter: Why is this more than another chatbot project?
- Hiring manager: What concrete user problem does this solve that direct model access does not?
- Engineer: How do you evaluate output quality and retrieval effectiveness?

## Portfolio Project Ranking

- Project: Generic AI assistant wrapper
- Best target role: Product engineering after major reframing, not AI / ML engineering in current form
- Target-role fit: `Weak fit`
- Hiring signal: very low
- Evidence strength: weak
- Main risk: wrapper-level implementation with inflated AI framing
- Keep / Improve / Reframe / Remove: `Replace`
- Priority: `1`

## Upgrade Plan

### 7-Day Plan

- Task: remove inflated README language, define one narrow user workflow, and rewrite claims around confirmed facts only
- Expected outcome: lower credibility risk

### 30-Day Plan

- Task: add evaluation examples, architecture notes, failure cases, and one domain-specific retrieval or workflow layer
- Expected outcome: move the project from wrapper to system prototype

### 90-Day Plan

- Task: either deepen the project with measurable quality controls and domain-specific value or replace it with a technically stronger project
- Expected outcome: a credible AI portfolio decision instead of a weak placeholder

## Targeted Portfolio Upgrade Plan

### 7-Day Focus

- Project or artifact to prioritize: remove inflated AI language and document the real scope
- Why this matters for the target role: AI hiring punishes wrapper-level overclaiming quickly
- Concrete output: safer README, narrower project summary, explicit limitations section

### 30-Day Focus

- Project or artifact to prioritize: add evaluation and failure-case evidence
- Why this matters for the target role: AI role fit depends on measurable quality and system understanding
- Concrete output: evaluation examples, failure analysis, and architecture notes

### 90-Day Focus

- Project or artifact to prioritize: decide between deepening the engineering layer or replacing the project
- Why this matters for the target role: without retrieval, evaluation, or domain-specific depth, the project remains weak
- Concrete output: either a stronger AI workflow with proof or a different flagship project

## Resume Bullet Rewrite

- Safer bullet: Built a prototype conversational application that integrates a hosted language model API and custom prompt flows for a narrow assistant experience.
- Stronger bullet only if evidence is added: Built an AI assistant prototype with domain-specific retrieval, evaluation examples, and documented failure handling for a defined user workflow.
- Evidence needed before using stronger bullet: retrieval architecture, evaluation results, failure analysis, and proof of domain-specific value

## README / Demo Suggestions

- Exact README additions: add problem statement, model boundary, architecture diagram, evaluation section, and explicit limitations
- Exact demo improvements: show one end-to-end domain workflow and one failure case instead of only polished chat screenshots
- Exact evidence improvements: add benchmark prompts, retrieved-context examples, and notes on what the candidate implemented directly

## Final Recommendation

- Recommendation: `Replace it with a stronger project`
- Reason: In its current form the project produces little differentiated hiring signal and creates high interview risk.
