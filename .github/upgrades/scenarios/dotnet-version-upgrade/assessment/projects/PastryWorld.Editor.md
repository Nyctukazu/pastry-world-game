# src\PastryWorld.Editor\PastryWorld.Editor.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 3
- **Dependants**: 1
- **Number of Files**: 31
- **Number of Files with Incidents**: 1
- **Lines of Code**: 3552
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (3)** — projects this one references:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Core\PastryWorld.Core.csproj](../projects/PastryWorld.Core.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Maps\PastryWorld.Maps.csproj](../projects/PastryWorld.Maps.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Tools\PastryWorld.Tools.csproj](../projects/PastryWorld.Tools.md)

**Depended on by (1)** — projects that reference this one:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Desktop\PastryWorld.Desktop.csproj](../projects/PastryWorld.Desktop.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P2["<b>📦&nbsp;PastryWorld.Desktop.csproj</b><br/><small>net8.0</small>"]
        click P2 "../projects/PastryWorld.Desktop.md"
    end
    subgraph current["PastryWorld.Editor.csproj"]
        MAIN["<b>📦&nbsp;PastryWorld.Editor.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/PastryWorld.Editor.md"
    end
    subgraph downstream["Dependencies (3)"]
        P1["<b>📦&nbsp;PastryWorld.Core.csproj</b><br/><small>net8.0</small>"]
        P5["<b>📦&nbsp;PastryWorld.Maps.csproj</b><br/><small>net8.0</small>"]
        P7["<b>📦&nbsp;PastryWorld.Tools.csproj</b><br/><small>net8.0</small>"]
        click P1 "../projects/PastryWorld.Core.md"
        click P5 "../projects/PastryWorld.Maps.md"
        click P7 "../projects/PastryWorld.Tools.md"
    end
    P2 --> MAIN
    MAIN --> P1
    MAIN --> P5
    MAIN --> P7

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 4139 |  |
| ***Total APIs Analyzed*** | ***4139*** |  |

