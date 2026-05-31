# Manual Test Input: Role-Only Case

Prompt used:

```text
Use $projectfit-hiring-committee to review this project only as the Senior Engineer / Technical Interviewer for backend internship applications.

Target role: Backend engineering intern
Role direction: Backend engineering
Employment target: Internship
Candidate stage: Computer science junior
Current skills: Python, FastAPI, PostgreSQL, Docker
Project description: Built a study group scheduling service with reminders and approval flows.
Tech stack: FastAPI, PostgreSQL, Redis, Docker, Render
Project artifacts: GitHub repo, README, architecture diagram, one schema excerpt, integration test output
Candidate goal: Find the technical weaknesses most likely to fail in an interview
```

Expectation:

- The Skill should use `Role-only mode`.
- Only the Senior Engineer role should run.
- The output should still include target-role-pack reasoning for backend work.
