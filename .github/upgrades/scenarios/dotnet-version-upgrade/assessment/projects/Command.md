# src\Template\Command\Command.csproj

[← Back to the assessment index](../../assessment.md)

## Project Info

- **Current Target Framework:** net8.0
- **Proposed Target Framework:** net10.0
- **SDK-style**: True
- **Project Kind:** ClassLibrary
- **Dependencies**: 1
- **Dependants**: 1
- **Number of Files**: 7
- **Number of Files with Incidents**: 1
- **Lines of Code**: 288
- **Estimated LOC to modify**: 0+ (at least 0,0% of the project)

## Related Projects

**Depends on (1)** — projects this one references:

- [D:\Proyectos\GithubDavid\templatev2\template\src\Template\Domain\Domain.csproj](../projects/Domain.md)

**Depended on by (1)** — projects that reference this one:

- [D:\Proyectos\GithubDavid\templatev2\template\src\Template\Services\Services.csproj](../projects/Services.md)

## Dependency Graph

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart TB
    subgraph upstream["Dependants (1)"]
        P3["<b>📦&nbsp;Services.csproj</b><br/><small>net8.0</small>"]
        click P3 "../projects/Services.md"
    end
    subgraph current["Command.csproj"]
        MAIN["<b>📦&nbsp;Command.csproj</b><br/><small>net8.0</small>"]
        click MAIN "../projects/Command.md"
    end
    subgraph downstream["Dependencies (1)"]
        P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net8.0</small>"]
        click P1 "../projects/Domain.md"
    end
    P3 --> MAIN
    MAIN --> P1

```

## API Compatibility

| Category | Count | Impact |
| :--- | :---: | :--- |
| 🔴 Binary Incompatible | 0 | High - Require code changes |
| 🟡 Source Incompatible | 0 | Medium - Needs re-compilation and potential conflicting API error fixing |
| 🔵 Behavioral change | 0 | Low - Behavioral changes that may require testing at runtime |
| ✅ Compatible | 310 |  |
| ***Total APIs Analyzed*** | ***310*** |  |

