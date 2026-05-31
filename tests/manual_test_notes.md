# Manual Test Notes

## Current regression case

- Case: `manual_readme_case`
- Input file: `manual_readme_case_input.md`
- Output file: `manual_readme_case_output.md`

## What this case is testing

- The Skill should distinguish between artifact breadth and artifact depth.
- The Skill should not over-score evidence strength when repo, README, demo, and diagram are only named.
- The Skill should surface employer-side uncertainty when candidate context is incomplete.
- The Skill should request the next highest-value artifacts instead of pretending inspection already happened.

## Expected checks

- `Claimed artifact` language appears somewhere in intake or evidence reasoning.
- `Claimed artifacts`, `Inspected artifacts`, `Verified artifacts`, and `Highest evidence tier reached` appear in the intake summary.
- `Evidence Strength` does not exceed the cap for non-inspected artifacts.
- `Technical Signal` stays conservative when test and architecture details are missing.
- The report identifies the next artifact pack to request.
- The report identifies the loaded role mode and target-role pack for the backend internship target.
- The report includes employer-side sections such as role-target realism, compensation or level risk, and internship vs full-time readiness.
- The report lists missing candidate-context questions instead of pretending company-side fit is fully known.
- The report includes `Claim-to-Artifact Map`.
- Recommendations remain concrete and time-bounded.

## Known lesson from this run

- A good metadata-only input can still generate a coherent report.
- The main failure mode is false confidence if the Skill treats named artifacts as inspected artifacts.
