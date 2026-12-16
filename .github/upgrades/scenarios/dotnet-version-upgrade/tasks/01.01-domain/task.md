# 01.01-domain: Retarget Domain to .NET 10

## Objective
Retarget the leaf Domain project to .NET 10 and update its dependencies to eliminate the security advisories surfaced by restore.

## Scope and research
- Project: `src/Template/Domain/Domain.csproj`, SDK-style, with `TargetFramework` defined directly. Domain is a leaf referenced by Command; `get_project_dependencies` found no imported props/targets.
- Direct package updates are resolver-confirmed: `AuthPermissions.AspNetCore` 8.0.0 -> 10.0.0 and `Core.Cqrs.Domain` 1.0.0 -> 1.0.3. `ExampleAggregate/Example.cs` only consumes the Core.Cqrs.Domain entity base/interface.
- The first vulnerability audit found transitive moderate/high advisories. After the direct packages were updated, `dotnet list package --vulnerable --include-transitive --no-restore` narrowed the current Domain list to: `Microsoft.AspNetCore.Identity.EntityFrameworkCore` 10.0.0, `Microsoft.AspNetCore.WebUtilities` 2.3.0, `Microsoft.Extensions.Identity.Core` 10.0.0, `MySqlConnector` 2.3.5, `NuGet.Packaging`/`NuGet.Protocol` 6.12.1, `SQLitePCLRaw.lib.e_sqlite3` 2.1.11, and `System.Security.Cryptography.Pkcs` 9.0.4 / `System.Security.Cryptography.Xml` 9.0.0. Domain sets `TreatWarningsAsErrors`; these must be fixed, not suppressed.
- `get_supported_package_version` confirmed net10.0-compatible versions: Microsoft.AspNetCore.Identity.EntityFrameworkCore 10.0.16; Microsoft.AspNetCore.WebUtilities 10.0.16; Microsoft.Extensions.Identity.Core 11.0.1; MySqlConnector 3.0.0; NuGet.Packaging 8.0.1; NuGet.Protocol 8.0.1; SQLitePCLRaw.lib.e_sqlite3 3.53.3; System.Security.Cryptography.Pkcs 11.0.1; System.Security.Cryptography.Xml 11.0.1.
- The initial full-solution build also reported expected `NU1201` errors because the downstream projects still target net8.0. Those will be retargeted in later subtasks; validate this leaf project independently here.

## Steps
1. Set Domain's existing single `TargetFramework` to `net10.0`.
2. Update its two direct package references to the resolver-confirmed versions above.
3. Add resolver-confirmed package version overrides for the remaining vulnerable transitives, then restore/build Domain and confirm the advisory warnings are gone without suppressions.

**Done when**: Domain targets `net10.0`, its direct and transitive packages resolve to the confirmed versions, and a standalone Domain restore/build succeeds without warnings or errors.
