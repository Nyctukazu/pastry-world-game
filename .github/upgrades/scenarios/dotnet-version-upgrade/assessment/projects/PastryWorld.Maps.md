# src\PastryWorld.Maps\PastryWorld.Maps.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 2
- **Dependants**: 2
- **Number of Files**: 4
- **Number of Files with Incidents**: 2
- **Lines of Code**: 168
- **Estimated LOC to modify**: 1+ (at least 0.6% of the project)

## Related Projects

**Depends on (2)** — projects this one references:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Core\PastryWorld.Core.csproj](../projects/PastryWorld.Core.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Engine\PastryWorld.Engine.csproj](../projects/PastryWorld.Engine.md)

**Depended on by (2)** — projects that reference this one:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Desktop\PastryWorld.Desktop.csproj](../projects/PastryWorld.Desktop.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Editor\PastryWorld.Editor.csproj](../projects/PastryWorld.Editor.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (2)"]
        P2["<b>📦&nbsp;PastryWorld.Desktop.csproj</b><br/><small>net8.0</small>"]
        P3["<b>📦&nbsp;PastryWorld.Editor.csproj</b><br/><small>net8.0</small>"]
        click P2 "../projects/PastryWorld.Desktop.md"
        click P3 "../projects/PastryWorld.Editor.md"
    end
    subgraph current["PastryWorld.Maps.csproj"]
        MAIN["<b>📦&nbsp;PastryWorld.Maps.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/PastryWorld.Maps.md"
    end
    subgraph downstream["Dependencies (2)"]
        P1["<b>📦&nbsp;PastryWorld.Core.csproj</b><br/><small>net8.0</small>"]
        P4["<b>📦&nbsp;PastryWorld.Engine.csproj</b><br/><small>net8.0</small>"]
        click P1 "../projects/PastryWorld.Core.md"
        click P4 "../projects/PastryWorld.Engine.md"
    end
    P2 --> MAIN
    P3 --> MAIN
    MAIN --> P1
    MAIN --> P4

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 1 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 114 |  |
| ***Total APIs Analyzed*** | ***115*** |  |

