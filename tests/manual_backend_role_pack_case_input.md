# Manual Test Input: Backend Role Pack Case

Prompt used:

```text
Use $projectfit-hiring-committee to audit my portfolio project for backend internship applications.

Target role: Backend engineering intern
Role direction: Backend engineering
Employment target: Internship
Candidate stage: Computer science junior
Current skills: Python, FastAPI, PostgreSQL, Redis, Docker
Project description: Built a scheduling and reminder service for university clubs with approval flows and reminder delivery.
Tech stack: FastAPI, PostgreSQL, Redis, Docker, Render
Project artifacts: GitHub repo, README, deployed demo, screenshots, architecture diagram, API docs, integration tests
Target company type: Product-focused software companies
Time budget: 30 days
Candidate goal: Decide whether this should be my main backend internship project
```

Expectation:

- The Skill should load the `Backend Engineering` target-role pack.
- Questions should focus on API design, schema, Redis use, testing, and failure handling.
