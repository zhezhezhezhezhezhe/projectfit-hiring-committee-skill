# Role Interface

Every role module in `references/roles/` must use this structure.

## Required Sections

### Role Mission

State the role's place in a hiring process and the employer-side outcome it owns.

### Employer Decision

State the exact continue, hesitate, or reject decision this role is trying to make.

### Required Inputs

List the highest-leverage candidate, role, project, and artifact inputs this role needs.

### Trusted Evidence

List the artifacts and signals this role trusts most.

### Fast Reject Reasons

List the conditions that cause a quick reject or strong hesitation.

### Role Questions

List the questions this role asks when information is missing or weak.

### Scoring Lens

Explain which parts of the 100-point model or employer-fit overlay this role should influence most.

### Output Block

Each role should write its section in this format:

```text
### {Role Name}

- Employer decision:
- Current stance:
- Evidence trusted:
- Positive signals:
- Negative signals:
- Missing information:
- Fast reject reasons:
- Questions this role would ask:
- Score or risk effect:
- What would change this role's mind:
- Concrete upgrade actions:
```

### Mind Changers

List the specific evidence, artifact, or explanation that would improve the role's judgment.

## Constraints

- Each role must reason from the employer side, not from generic coaching language.
- Each role must look for different signals and ask different questions.
- Each role may disagree with other roles.
- Each role should stay inside the evidence boundary and must not invent missing proof.
