# Artifact Checklist

Use this checklist before trusting a candidate claim.

## Evidence tiers

### Claimed artifact

The user says the artifact exists, but you have not seen the contents.

Examples:

- "There is a GitHub repo"
- "I have a README"
- "There is a deployed demo"

How to use it:

- Count it as evidence breadth only
- Do not treat it as proof of depth, quality, or correctness
- Use conservative scoring caps

### Inspected artifact

The user provides enough content to reason about the artifact itself.

Examples:

- README excerpt
- repo tree
- screenshot with described flow
- copied test output
- architecture diagram text
- short demo walkthrough summary

How to use it:

- Use it to support moderate confidence claims
- Still distinguish between partial and complete inspection

### Verified artifact

You directly inspected the artifact contents in the current environment.

Examples:

- Opened README file
- Read repository structure
- Inspected tests or code excerpts
- Reviewed actual screenshots, diagrams, or logs

How to use it:

- This is the strongest evidence tier
- Use it for the most confident scoring and claim support

## Strong artifacts

Strong artifacts usually need to be `Inspected artifact` or `Verified artifact`, not merely claimed.

- Public GitHub repository with coherent file structure
- README with problem statement, setup, architecture, and usage
- Live demo or recorded walkthrough that matches the written description
- Screenshots tied to real flows, not marketing mockups
- Commit history showing iteration over time
- Tests, logs, notebooks, diagrams, or sample outputs

## Weak artifacts

- Artifact is named but not inspected
- One screenshot with no runnable proof
- A generic README with feature bullets but no setup or architecture
- Empty deployment link
- A repository with a single large initial commit
- Claims about impact or users with no evidence

## Common evidence gaps

- No explanation of data source or seed data
- No proof that the candidate wrote the hard parts
- No deployment, recording, or local run instructions
- No failure cases, tradeoffs, or limitations

## Follow-up artifact pack

When evidence is only claimed, ask for the smallest set of materials that will most improve confidence:

- README opening or full README
- repo tree or main folders
- one architecture or request-flow explanation
- one schema, API, or implementation excerpt
- one testing artifact
- one demo walkthrough note
