# .NET Version Upgrade Instructions

## Confirmed Parameters

- Target framework: `net10.0`
- Scope: all .NET projects discovered under `E:\myProjects\2026\MonoGame\PastryWorld`
- Assessment mode: guided
- Source branch: `main`
- Working branch: `main` (no new branch)
- Commit strategy: create one commit after successful completion

## Source Control

- Source branch: `main`
- Working branch: `main`
- Commit strategy: one commit after successful completion
- Preserve the pre-existing modification to `src/PastryWorld.Desktop/imgui.ini`; do not edit or stage it.
- Include only files changed for this upgrade in the final commit.

## User Preferences

- Keep the user involved at stage boundaries (guided mode).
- Include security fixes identified by the assessment unless the user says otherwise.

## Upgrade Options

### Strategy
- Upgrade Strategy: All-at-Once

### Reliability
- Test Coverage: Skip

## Strategy
**Selected**: All-at-Once
**Rationale**: Seven net8.0 SDK-style projects, with all packages compatible and no high-risk incompatible API changes; one atomic .NET 10 retarget avoids unnecessary phasing.

### Execution Constraints
- Upgrade all seven projects together; do not sequence by dependency tier.
- Verify the installed .NET 10 SDK and global.json compatibility before project edits.
- Keep package updates limited to issues justified by assessment or restore/build failures.
- Review the four System.Text.Json behavioral-change notices as advisory risks; do not assume they require code changes.
- Build the full solution and run the existing test suite after the atomic changes.
