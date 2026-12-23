# src\PastryWorld.Desktop\PastryWorld.Desktop.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0-windows
- **SDK-style**: True
- **Project Kind:** WinForms
- **Dependencies**: 5
- **Dependants**: 0
- **Number of Files**: 4
- **Number of Files with Incidents**: 1
- **Lines of Code**: 204
- **Estimated LOC to modify**: 0+ (at least 0.0% of the project)

## Related Projects

**Depends on (5)** — projects this one references:

- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Core\PastryWorld.Core.csproj](../projects/PastryWorld.Core.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Editor\PastryWorld.Editor.csproj](../projects/PastryWorld.Editor.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Engine\PastryWorld.Engine.csproj](../projects/PastryWorld.Engine.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Maps\PastryWorld.Maps.csproj](../projects/PastryWorld.Maps.md)
- [E:\myProjects\2026\MonoGame\PastryWorld\src\PastryWorld.Tools\PastryWorld.Tools.csproj](../projects/PastryWorld.Tools.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph current["PastryWorld.Desktop.csproj"]
        MAIN["<b>📦&nbsp;PastryWorld.Desktop.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/PastryWorld.Desktop.md"
    end
    subgraph downstream["Dependencies (5)"]
        P1["<b>📦&nbsp;PastryWorld.Core.csproj</b><br/><small>net8.0</small>"]
        P4["<b>📦&nbsp;PastryWorld.Engine.csproj</b><br/><small>net8.0</small>"]
        P3["<b>📦&nbsp;PastryWorld.Editor.csproj</b><br/><small>net8.0</small>"]
        P5["<b>📦&nbsp;PastryWorld.Maps.csproj</b><br/><small>net8.0</small>"]
        P7["<b>📦&nbsp;PastryWorld.Tools.csproj</b><br/><small>net8.0</small>"]
        click P1 "../projects/PastryWorld.Core.md"
        click P4 "../projects/PastryWorld.Engine.md"
        click P3 "../projects/PastryWorld.Editor.md"
        click P5 "../projects/PastryWorld.Maps.md"
        click P7 "../projects/PastryWorld.Tools.md"
    end
    MAIN --> P1
    MAIN --> P4
    MAIN --> P3
    MAIN --> P5
    MAIN --> P7

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 367 |  |
| ***Total APIs Analyzed*** | ***367*** |  |

