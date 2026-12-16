# src\Template\Services\Services.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 1
- **Number of Files**: 4
- **Number of Files with Incidents**: 2
- **Lines of Code**: 75
- **Estimated LOC to modify**: 2+ (at least 2,7% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [D:\Proyectos\GithubDavid\templatev2\template\src\Template\Command\Command.csproj](../projects/Command.md)

**Depended on by (1)** — projects that reference this one:

- [D:\Proyectos\GithubDavid\templatev2\template\src\Template\Api\Api.csproj](../projects/Api.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P4["<b>📦&nbsp;Api.csproj</b><br/><small>net8.0</small>"]
        click P4 "../projects/Api.md"
    end
    subgraph current["Services.csproj"]
        MAIN["<b>📦&nbsp;Services.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/Services.md"
    end
    subgraph downstream["Dependencies (1)"]
        P2["<b>📦&nbsp;Command.csproj</b><br/><small>net8.0</small>"]
        click P2 "../projects/Command.md"
    end
    P4 --> MAIN
    MAIN --> P2

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 2 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 100 |  |
| ***Total APIs Analyzed*** | ***102*** |  |

## NuGet Package Issues

| Package | Current Version | Suggested Version | Severity | Issue |
| :--- | :---: | :---: | :---: | :--- |
| AutoMapper | 13.0.1 | 17.0.0 | 🔵 Optional | El paquete NuGet contiene una vulnerabilidad de seguridad. |

Every project affected by these packages, and the versions the repository settles on: [aggregate NuGet packages](../nuget/aggregate-packages.md).

