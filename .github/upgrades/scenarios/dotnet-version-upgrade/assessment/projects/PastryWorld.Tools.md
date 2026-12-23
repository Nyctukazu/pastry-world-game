# src\PastryWorld.Tools\PastryWorld.Tools.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 3
- **Number of Files**: 11
- **Number of Files with Incidents**: 4
- **Lines of Code**: 534
- **Estimated LOC to modify**: 3+ (at least 0.6% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Core\PastryWorld.Core.csproj](../projects/PastryWorld.Core.md)

**Depended on by (3)** — projects that reference this one:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Desktop\PastryWorld.Desktop.csproj](../projects/PastryWorld.Desktop.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Editor\PastryWorld.Editor.csproj](../projects/PastryWorld.Editor.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Engine\PastryWorld.Engine.csproj](../projects/PastryWorld.Engine.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (3)"]
        P2["<b>📦&nbsp;PastryWorld.Desktop.csproj</b><br/><small>net8.0</small>"]
        P3["<b>📦&nbsp;PastryWorld.Editor.csproj</b><br/><small>net8.0</small>"]
        P4["<b>📦&nbsp;PastryWorld.Engine.csproj</b><br/><small>net8.0</small>"]
        click P2 "../projects/PastryWorld.Desktop.md"
        click P3 "../projects/PastryWorld.Editor.md"
        click P4 "../projects/PastryWorld.Engine.md"
    end
    subgraph current["PastryWorld.Tools.csproj"]
        MAIN["<b>📦&nbsp;PastryWorld.Tools.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/PastryWorld.Tools.md"
    end
    subgraph downstream["Dependencies (1)"]
        P1["<b>📦&nbsp;PastryWorld.Core.csproj</b><br/><small>net8.0</small>"]
        click P1 "../projects/PastryWorld.Core.md"
    end
    P2 --> MAIN
    P3 --> MAIN
    P4 --> MAIN
    MAIN --> P1

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 3 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 682 |  |
| ***Total APIs Analyzed*** | ***685*** |  |

