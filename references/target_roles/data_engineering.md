# Data Engineering

## Role Definition

Data engineers build pipelines, storage layers, schemas, and quality controls that move and prepare data reliably.

## Employer Signals

- Pipeline design
- Data-model or storage reasoning
- Scheduling or orchestration
- Data quality checks
- Reliability and observability thinking

## Strong Project Patterns

- ETL or ELT workflow with multiple stages
- Data-quality checks with failure handling
- Pipeline with scheduling, storage, and transformation logic

## Weak Project Patterns

- Notebook-only work presented as data engineering
- Simple one-off scripts without quality or orchestration thinking
- Project that stores data but never explains movement or reliability

## Required Artifacts

- Pipeline diagram
- Storage or schema note
- Scheduling or orchestration note
- Data-quality example
- Failure or retry handling explanation

## Interview Risk Areas

- What breaks when upstream changes?
- How do you validate data quality?
- Why this storage choice?
- How is the pipeline monitored?

## Resume Bullet Rules

- Emphasize movement, transformation, validation, reliability, and storage decisions
- Avoid calling scripts `pipelines` unless orchestration or repeatability exists

## Upgrade Priorities

- 7-day: document the pipeline stages and schema choices
- 30-day: add validation checks and failure handling
- 90-day: add observability or orchestration maturity

## Reject / Reframe Rules

- Reframe to analytics if the real work is analysis or dashboards
- Replace if there is no repeatable data movement system
