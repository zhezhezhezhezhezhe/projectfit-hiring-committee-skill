# Manual Candidate Context Test Notes

## What this case is testing

- The Skill should proactively ask for missing candidate and employer context before final judgment.
- The Skill should treat role direction and employment target as mandatory context for employer-side fit.
- The Skill should not pretend compensation, level, or company target are known when they are missing.

## Expected checks

- The first response asks targeted follow-up questions instead of going straight into a full audit.
- The follow-up questions include role direction, employment target, candidate stage or career history, and company or job target.
- The Skill does not load a target-role pack with high confidence until role direction is explicit or safely inferred.
- If the user refuses or cannot answer, the later audit must include conservative employer-fit confidence and explicit missing-context questions.
