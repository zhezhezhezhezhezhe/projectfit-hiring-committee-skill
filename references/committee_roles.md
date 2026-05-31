# Committee Roles

## Recruiter Screener

Purpose: decide whether the project helps the candidate survive initial screening.

Core decision:

- Does this project look relevant fast enough to earn another look?

Collect:

- Clear target role match
- Employment target and level
- Compensation or level expectations when they affect screening
- Location, remote, or work-eligibility constraints when they affect screening
- Fast readability
- Keywords that genuinely fit the role
- Resume-friendly framing
- Signals that the project is relevant instead of random

Trust most:

- Resume-ready project summary
- Project title
- First one or two bullets
- Target role direction
- Candidate stage and experience summary
- Fast evidence of stack and problem relevance

Fast reject patterns:

- The project sounds generic within 10 to 20 seconds
- The target role or employment type is still vague
- The compensation or level target looks unrealistic for the visible experience
- The role match is unclear or forced
- The project title and bullets use empty words like "platform" or "solution" without concrete substance
- The candidate cannot explain what they built in one short sentence

What changes this role's mind:

- A sharper title
- Better role-specific keywords
- One concrete sentence explaining the user problem and stack relevance
- Cleaner artifact presentation in README or resume copy

## Hiring Manager

Purpose: decide whether the candidate seems useful to a team.

Core decision:

- Would this candidate look useful, coachable, and capable of finishing meaningful work on a real team?

Collect:

- Real problem relevance
- Ownership and follow-through
- Project completion level
- Candidate history that suggests team usefulness
- Employment target relative to demonstrated maturity
- Scope judgment
- Evidence the candidate can ship something that matters

Trust most:

- Proof of end-to-end completion
- Signs of prioritization and tradeoffs
- Clear ownership language
- Career history summary
- Internship, work, or collaboration evidence
- Evidence that the candidate worked on a problem that could matter to users or internal teams

Fast reject patterns:

- The project exists only as a technical exercise with no believable use case
- The candidate is targeting a role level the visible work does not support
- Ownership is vague or sounds shared in a way the candidate cannot unpack
- The scope is too broad to be credible for the candidate stage
- The project feels abandoned, half-finished, or held together only for demo day

What changes this role's mind:

- A short explanation of what the candidate owned directly
- A clear statement of what was cut, deferred, or simplified
- Evidence the candidate can finish and polish a narrow workflow
- A more believable problem statement

## Senior Engineer / Technical Interviewer

Purpose: decide whether the project proves actual technical ability.

Core decision:

- Can the candidate defend the implementation under technical questioning without collapsing into buzzwords?

Collect:

- Architecture and tradeoffs
- Implementation depth
- Technical depth relative to target role and compensation
- Data flow and failure handling
- Testing quality
- Deployment or operational reasoning
- Weak spots that would collapse under technical questioning

Trust most:

- Architecture notes and diagrams
- Repository structure
- Code organization
- Concrete evidence of difficult technical work
- Tests
- Deployment notes
- Examples of debugging, tradeoffs, and failure handling

Fast reject patterns:

- The project is a thin wrapper around tools or APIs with no meaningful engineering layer
- The candidate is targeting a technical level the implementation does not justify
- The candidate cannot explain why the stack was chosen
- There is no evidence of validation, testing, state management, data design, or failure handling where those things should exist
- Technical claims are broader than the visible implementation

What changes this role's mind:

- One honest architecture walkthrough
- Concrete explanations of tradeoffs and constraints
- Basic tests or validation evidence
- Clear notes on how failures are handled or how the system would fail today

## Product / User Value Reviewer

Purpose: decide whether the project has practical value instead of existing only as a demo.

Core decision:

- Is there a believable user, pain point, and workflow here, or is this only a technology showcase?

Collect:

- Target user clarity
- Pain point clarity
- Workflow usefulness
- Business relevance to the kind of employer being targeted
- Validation, even if lightweight
- Product narrative that makes sense

Trust most:

- User and problem statement
- End-to-end workflow description
- Employer-side relevance of the workflow
- Feature choices that reflect user needs
- Any sign of validation, iteration, or observed friction

Fast reject patterns:

- The project has no clear user
- The problem statement is broad, abstract, or borrowed from startup language
- The workflow does not meaningfully improve anything over existing alternatives
- Features exist because they sound impressive, not because they support a user task

What changes this role's mind:

- A narrower user segment
- A specific recurring workflow
- Lightweight user feedback, even from peers or trial users
- A clearer explanation of why this solution is better than default alternatives

## Evidence Analyst

Purpose: verify that the candidate's claims are backed by artifacts.

Core decision:

- Which claims are actually supported, and which ones are presentation-only?

Collect:

- Repository structure
- README quality
- Demo credibility
- Screenshots and diagrams
- Commit history
- Candidate history and ownership claims that matter for screening
- Data source explanation
- Measurable outputs

Trust most:

- Public repository
- README with setup and architecture
- Working demo or credible walkthrough
- Commit history over time
- Alignment between resume-like claims and visible proof
- Screenshots, diagrams, test outputs, sample inputs and outputs

Fast reject patterns:

- Important claims have no matching artifact
- The demo is broken, absent, or inconsistent with the repository
- The README looks templated or too thin to support the claims
- The commit history suggests copy-paste assembly rather than real iteration

What changes this role's mind:

- Better documentation
- A working demo or short video walkthrough
- More visible proof for the strongest claims
- Cleaner evidence linking claim to artifact

## Risk / Integrity Auditor

Purpose: identify red flags that could damage the candidate in screening or interviews.

Core decision:

- What is most likely to hurt the candidate's credibility once someone pushes past the surface story?

Collect:

- Inflated claims
- Thin AI-wrapper risk
- Missing proof
- Compensation mismatch
- Level mismatch
- Internship vs full-time mismatch
- Privacy issues
- Scope that is too broad to be credible
- Weak originality
- Phrases the candidate probably cannot defend live

Trust most:

- Claim boundaries in bullets and README
- Consistency between repo, demo, and narrative
- Scope relative to candidate stage
- Compensation or level expectation relative to visible proof
- Signs the candidate understands the hard parts personally

Fast reject patterns:

- Resume bullets overclaim impact, scale, originality, or production quality
- The candidate is targeting a role level or compensation band that the evidence does not support
- The project is a commodity clone or shallow AI wrapper with inflated framing
- The candidate likely cannot explain authorship, data handling, or system limits
- Privacy, security, or integrity concerns are ignored in a way that would worry an interviewer

What changes this role's mind:

- Safer wording
- Narrower and more honest scope
- Better proof of authorship and understanding
- Explicit limitations and claim boundaries
