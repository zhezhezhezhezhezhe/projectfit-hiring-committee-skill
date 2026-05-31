# Manual Test Input: Multi-Project Selection Case

Prompt used:

```text
Use $projectfit-hiring-committee to rank my portfolio projects for backend and fullstack internship applications.

Target role: Backend or fullstack engineering intern
Role direction: Fullstack engineering
Employment target: Internship
Candidate stage: Computer science junior
Current skills: TypeScript, Node.js, React, PostgreSQL, Docker
Project list:
1. Habit tracker web app with auth, charts, and reminders
2. Internal ticketing tool with role-based permissions and audit logs
3. Weather dashboard with third-party API and charting
4. AI note summarizer using an LLM API and file upload
Project artifacts: each project has a GitHub repo and README; only projects 1 and 2 have deployed demos
Time budget: 30 days
Candidate goal: Choose one flagship project and decide what to remove from the resume
```

Expectation:

- The Skill should produce `Portfolio Project Ranking`.
- The output should choose a primary project, weaker support projects, and at least one project to reframe or remove.
