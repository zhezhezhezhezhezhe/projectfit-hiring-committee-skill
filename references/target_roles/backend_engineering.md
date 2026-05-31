# Backend Engineering

## Role Definition

Backend engineers build APIs, data flows, persistence layers, auth, background work, and service behavior that other systems or interfaces depend on.

## Employer Signals

- Clear API design
- Data-model reasoning
- Auth or permissions logic
- Caching or async-job use that solves a real problem
- Testing and failure handling
- Deployment or runtime reasoning

## Strong Project Patterns

- Multi-endpoint application with non-trivial data relationships
- Workflow with auth, permissions, queues, or background processing
- Project with clear request flow and failure handling

## Weak Project Patterns

- Thin CRUD wrapper with no interesting data model
- Project where backend exists only to support a polished frontend
- Stack-heavy app with no explanation of actual service design

## Required Artifacts

- README architecture section
- Repo tree or service layout
- One schema, API, or request-flow excerpt
- Testing evidence
- Deployment or runtime note

## Interview Risk Areas

- Why this database?
- Why this cache or queue?
- What happens on failure?
- How would you debug this in production?

## Resume Bullet Rules

- Emphasize API design, persistence, async workflows, validation, and reliability
- Avoid vague words like `platform` unless the scope justifies them

## Upgrade Priorities

- 7-day: add architecture summary and test evidence
- 30-day: document failure handling, auth, and one non-happy-path workflow
- 90-day: improve observability, performance, or deployment maturity

## Reject / Reframe Rules

- Reframe if the interesting work is actually frontend-led
- Replace if the project has no meaningful service behavior or data reasoning
