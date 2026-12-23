# Projects and dependencies analysis

This document provides a comprehensive overview of the projects and their dependencies in the context of upgrading to .NETCoreApp,Version=v10.0.

Detailed findings live alongside this file in `assessment/`. This page is the index: read it first, then open only the documents you need.

## Table of Contents

- [Executive Summary](#executive-summary)
  - [Highlevel Metrics](#highlevel-metrics)
  - [Projects Compatibility](#projects-compatibility)
  - [Package Compatibility](#package-compatibility)
  - [API Compatibility](#api-compatibility)
- [Top API Migration Challenges](#top-api-migration-challenges)
  - [Technologies and Features](#technologies-and-features)
  - [Most Frequent API Issues](#most-frequent-api-issues)
- [Detailed Reports](#detailed-reports)
  - [Projects Relationship Graph](assessment/project-graph.md)
  - [Aggregate NuGet packages details](assessment/nuget/aggregate-packages.md)
  - [Most Frequent API Issues (complete list)](assessment/api-issues/most-frequent-api-issues.md)
  - [Project Details](#project-details)

## Executive Summary

### Highlevel Metrics

| Metric | Count | Status |
| :--- | :---: | :--- |
| Total Projects | 7 | All require upgrade |
| Total NuGet Packages | 14 | All compatible |
| Total Code Files | 67 |  |
| Total Code Files with Incidents | 11 |  |
| Total Lines of Code | 5367 |  |
| Total Number of Issues | 11 |  |
| Proposed Target Framework | net10.0, net10.0-windows |  |
| Estimated LOC to modify | 4+ | at least 0.1% of codebase |

### Projects Compatibility

| Project | Target Framework | Difficulty | Test Coverage | Package Issues | API Issues | Binding Issues | Est. LOC Impact | Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| [src\PastryWorld.Core\PastryWorld.Core.csproj](assessment/projects/PastryWorld.Core.md) | net8.0 | 🟢 Low | — | 0 | 0 | 0 |  | ClassLibrary, Sdk Style = True |
| [src\PastryWorld.Desktop\PastryWorld.Desktop.csproj](assessment/projects/PastryWorld.Desktop.md) | net8.0 | 🟢 Low | — | 0 | 0 | 0 |  | WinForms, Sdk Style = True |
| [src\PastryWorld.Editor\PastryWorld.Editor.csproj](assessment/projects/PastryWorld.Editor.md) | net8.0 | 🟢 Low | — | 0 | 0 | 0 |  | ClassLibrary, Sdk Style = True |
| [src\PastryWorld.Engine\PastryWorld.Engine.csproj](assessment/projects/PastryWorld.Engine.md) | net8.0 | 🟢 Low | — | 0 | 0 | 0 |  | ClassLibrary, Sdk Style = True |
| [src\PastryWorld.Maps\PastryWorld.Maps.csproj](assessment/projects/PastryWorld.Maps.md) | net8.0 | 🟢 Low | 🧪 Recommended | 0 | 1 | 0 | 1+ | ClassLibrary, Sdk Style = True |
| [src\PastryWorld.Tests\PatryWorld.Tests.csproj](assessment/projects/PatryWorld.Tests.md) | net8.0 | 🟢 Low | — | 0 | 0 | 0 |  | ClassLibrary, Sdk Style = True |
| [src\PastryWorld.Tools\PastryWorld.Tools.csproj](assessment/projects/PastryWorld.Tools.md) | net8.0 | 🟢 Low | 🧪 Recommended | 0 | 3 | 0 | 3+ | ClassLibrary, Sdk Style = True |

🧪 **Test Coverage** — projects risky enough to add behavior-locking tests before upgrading, to catch regressions the upgrade may introduce. Requires the **dotnet-test** plugin.

### Package Compatibility

| Status | Count | Percentage |
| :--- | :---: | :---: |
| ✅ Compatible | 14 | 100.0% |
| ⚠️ Incompatible | 0 | 0.0% |
| 🔄 Upgrade Recommended | 0 | 0.0% |
| ***Total NuGet Packages*** | ***14*** | ***100%*** |

### API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 4 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 6292 |  |
| ***Total APIs Analyzed*** | ***6296*** |  |

## Top API Migration Challenges

### Technologies and Features

| Technology | Issues | Percentage | Migration Path |
| :--- | :---: | :---: | :--- |

### Most Frequent API Issues

| API | Count | Percentage | Category |
| :--- | :---: | :---: | :--- |
| M:System.Text.Json.JsonSerializer.Deserialize''1(System.IO.Stream,System.Text.Json.JsonSerializerOptions) | 2 | 50.0% | Behavioral Change |
| M:System.Text.Json.JsonSerializer.Deserialize''1(System.String,System.Text.Json.JsonSerializerOptions) | 2 | 50.0% | Behavioral Change |

The table above is the top 10. See [the complete list](assessment/api-issues/most-frequent-api-issues.md) for every affected API.

## Detailed Reports

- [Projects Relationship Graph](assessment/project-graph.md)
- [Aggregate NuGet packages details](assessment/nuget/aggregate-packages.md)
- [Most Frequent API Issues (complete list)](assessment/api-issues/most-frequent-api-issues.md)

### Project Details

- [src\PastryWorld.Core\PastryWorld.Core.csproj](assessment/projects/PastryWorld.Core.md)
- [src\PastryWorld.Desktop\PastryWorld.Desktop.csproj](assessment/projects/PastryWorld.Desktop.md)
- [src\PastryWorld.Editor\PastryWorld.Editor.csproj](assessment/projects/PastryWorld.Editor.md)
- [src\PastryWorld.Engine\PastryWorld.Engine.csproj](assessment/projects/PastryWorld.Engine.md)
- [src\PastryWorld.Maps\PastryWorld.Maps.csproj](assessment/projects/PastryWorld.Maps.md)
- [src\PastryWorld.Tests\PatryWorld.Tests.csproj](assessment/projects/PatryWorld.Tests.md)
- [src\PastryWorld.Tools\PastryWorld.Tools.csproj](assessment/projects/PastryWorld.Tools.md)


