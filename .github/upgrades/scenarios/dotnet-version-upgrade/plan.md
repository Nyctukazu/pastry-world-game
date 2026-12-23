# .NET 10 Upgrade Plan

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | Seven modern SDK-style projects, all package-compatible, with no high-risk incompatible API changes. |
| Test Coverage | Skip | The assessment recommends coverage for Maps and Tools due to behavioral notices, but generated baseline tests are opt-in. |

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: 7 projects, all on .NET 8, clear dependency structure, 14 compatible NuGet packages, and no CI-green constraint reported.

## Projects

All seven assessed projects are SDK-style and currently target `net8.0`. The desktop application targets `net10.0-windows`; the remaining projects target `net10.0`.

- Libraries and tools: `PastryWorld.Core`, `PastryWorld.Editor`, `PastryWorld.Engine`, `PastryWorld.Maps`, `PastryWorld.Tools`
- Desktop application: `PastryWorld.Desktop`
- Tests: `PatryWorld.Tests`

The assessment found four low-impact System.Text.Json behavioral-change notices: two in Maps and two in Tools. These are review items, not automatic fixes. All 14 NuGet packages are compatible with the target framework; no package upgrades are indicated by the assessment.

### 01-prerequisites: Verify .NET 10 upgrade prerequisites

Confirm the .NET 10 SDK is available and that the solution does not pin an incompatible SDK. The assessment found seven SDK-style projects targeting .NET 8, with no incompatible package requirements. This is a prerequisite check only; no global.json exists, so no SDK pin change is expected.

**Done when**: The .NET 10 SDK is available and SDK selection is compatible with the solution.

### 02-upgrade-projects: Retarget all projects to .NET 10

Update all seven projects in one atomic pass: Core, Desktop, Editor, Engine, Maps, Tests, and Tools. Use `net10.0-windows` for the Windows desktop project and `net10.0` for the other projects. Keep existing package references unless a restore/build issue or assessment finding justifies a change. Review the four System.Text.Json Deserialize behavioral-change call sites in Maps and Tools for applicability; make only evidence-based changes that preserve behavior. Generated test-baseline work was not selected, but the existing test suite remains part of final validation.

**Done when**: Every applicable project targets its .NET 10 TFM, package restore succeeds, the full solution builds with zero errors, and the existing test suite passes.
