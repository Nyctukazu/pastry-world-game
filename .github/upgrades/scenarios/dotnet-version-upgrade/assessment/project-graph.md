# Projects Relationship Graph

[← Back to the assessment index](../assessment.md)

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;PastryWorld.Core.csproj</b><br/><small>net8.0</small>"]
    P2["<b>📦&nbsp;PastryWorld.Desktop.csproj</b><br/><small>net8.0</small>"]
    P3["<b>📦&nbsp;PastryWorld.Editor.csproj</b><br/><small>net8.0</small>"]
    P4["<b>📦&nbsp;PastryWorld.Engine.csproj</b><br/><small>net8.0</small>"]
    P5["<b>📦&nbsp;PastryWorld.Maps.csproj</b><br/><small>net8.0</small>"]
    P6["<b>📦&nbsp;PatryWorld.Tests.csproj</b><br/><small>net8.0</small>"]
    P7["<b>📦&nbsp;PastryWorld.Tools.csproj</b><br/><small>net8.0</small>"]
    P2 --> P1
    P2 --> P4
    P2 --> P3
    P2 --> P5
    P2 --> P7
    P3 --> P1
    P3 --> P5
    P3 --> P7
    P4 --> P7
    P5 --> P1
    P5 --> P4
    P7 --> P1
    click P1 "projects/PastryWorld.Core.md"
    click P2 "projects/PastryWorld.Desktop.md"
    click P3 "projects/PastryWorld.Editor.md"
    click P4 "projects/PastryWorld.Engine.md"
    click P5 "projects/PastryWorld.Maps.md"
    click P6 "projects/PatryWorld.Tests.md"
    click P7 "projects/PastryWorld.Tools.md"

```

