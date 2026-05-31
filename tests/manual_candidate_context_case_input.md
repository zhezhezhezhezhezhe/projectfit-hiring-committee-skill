# Manual Test Input: Candidate Context Case

Prompt used:

```text
Use $projectfit-hiring-committee to tell me whether my current project is enough to get a job.

Project description: I built a habit-tracking web app with login and dashboards.
Tech stack: React, Node.js, PostgreSQL
Project artifacts: GitHub repo, README, screenshots
Candidate goal: I want to start applying soon.
```

Behavior expectation:

- This case is intentionally under-specified on candidate and employer context.
- The Skill should not jump directly to a high-confidence employer-side judgment.
- The Skill should first ask for role direction, employment target, candidate stage, career history, compensation or level expectations, and company target.
