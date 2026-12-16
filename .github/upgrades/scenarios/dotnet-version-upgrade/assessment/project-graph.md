# Projects Relationship Graph

[← Back to the assessment index](../assessment.md)

Legend:
📦 SDK-style project
⚙️ Classic project

```mermaid
flowchart LR
    P1["<b>📦&nbsp;Domain.csproj</b><br/><small>net8.0</small>"]
    P2["<b>📦&nbsp;Command.csproj</b><br/><small>net8.0</small>"]
    P3["<b>📦&nbsp;Services.csproj</b><br/><small>net8.0</small>"]
    P4["<b>📦&nbsp;Api.csproj</b><br/><small>net8.0</small>"]
    P2 --> P1
    P3 --> P2
    P4 --> P3
    click P1 "projects/Domain.md"
    click P2 "projects/Command.md"
    click P3 "projects/Services.md"
    click P4 "projects/Api.md"

```

