# Committee Orchestration

Use this file to decide which modules to load and how to combine them.

## Default Mode

- Default to `Full committee mode`.
- Load all six role modules.
- If `Role direction` is known, load one target-role pack from `references/target_roles/`.

## Supported Modes

### Full committee mode

- Use when the user asks for a full audit or gives no narrower instruction.
- Run all six roles.
- Run project scoring and employer-fit overlay.
- Include portfolio ranking when more than one project is supplied.

### Role-only mode

- Use when the user explicitly asks for one named role.
- Load only that role file plus the target-role pack if role direction is known.
- Keep the final report structure, but mark non-run roles as `Not run in this mode`.

### Evidence-only mode

- Center the Evidence Analyst.
- Use when the user mainly wants claim checking, resume-safe wording, or artifact gaps.

### Risk-only mode

- Center the Risk / Integrity Auditor.
- Use when the user mainly wants pressure testing, red flags, or interview-failure risks.

### Follow-up-question mode

- Use when role direction, employment target, candidate stage, or main evidence is too weak for a responsible audit.
- Ask the smallest set of high-value questions before loading the full committee.

## Loading Order

1. Normalize input with `templates/input_template.md`.
2. Determine whether the user supplied one project or multiple projects.
3. Determine role direction.
4. If role direction is known, load exactly one target-role pack.
5. Choose audit mode.
6. Load the relevant role modules.
7. Run scoring and overlays.
8. Summarize conflicts before the final recommendation.

## Role Conflict Handling

- Preserve meaningful disagreements across roles.
- Summarize conflicts in `Committee Conflict Summary`.
- Do not smooth over disagreement just to produce a cleaner final recommendation.
- Let target-role pack judgments override vague optimism from generic committee roles.

## Multi-Project Rules

- When the user gives multiple projects, rank them for the stated role direction.
- Choose one primary project for resume emphasis.
- Mark each project as `Keep`, `Improve`, `Reframe`, or `Remove`.
- Use portfolio ranking to shape the final recommendation and the 30-day upgrade plan.

## Question Discipline

- Ask for role direction before loading a target-role pack when the role target is ambiguous.
- Ask for artifact excerpts before making strong technical or evidence claims.
- Ask no more than 3 to 7 high-value questions in one pass unless the user explicitly wants a full intake form.
