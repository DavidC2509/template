# 01.01-domain Progress Details

## Changes

- Retargeted `src/Template/Domain/Domain.csproj` from `net8.0` to `net10.0`.
- Updated `AuthPermissions.AspNetCore` to 10.0.0 and `Core.Cqrs.Domain` to 1.0.3, both confirmed compatible by the package version resolver.
- Added resolver-confirmed package version overrides for the vulnerable transitive dependencies: Microsoft.AspNetCore.Identity.EntityFrameworkCore 10.0.16, Microsoft.AspNetCore.WebUtilities 10.0.16, Microsoft.Extensions.Identity.Core 11.0.1, MySqlConnector 3.0.0, NuGet.Packaging/NuGet.Protocol 8.0.1, SQLitePCLRaw.lib.e_sqlite3 3.53.3, and System.Security.Cryptography.Pkcs/Xml 11.0.1.

## Validation

- `dotnet build .\src\Template\Domain\Domain.csproj --verbosity minimal` — passed; 0 warnings and 0 errors.
- `dotnet list .\src\Template\Domain\Domain.csproj package --vulnerable --include-transitive --no-restore` — no vulnerable packages reported from the configured feeds.
- Verified the resolved package versions match the resolver-confirmed versions.
- No test projects or tests were found; no tests were run for this leaf library.

## Issues encountered

- The first solution-wide build after retargeting only Domain failed because the remaining projects still target net8.0 and cannot reference a net10.0 project (NU1201). This is an expected intermediate state and the remaining project tiers are planned next.
- Domain's `TreatWarningsAsErrors` caused restore to fail on vulnerable transitive package advisories. Updated the relevant direct packages and pinned resolver-confirmed patched transitive versions; the standalone restore/build and vulnerability audit now pass.

## Self-Review

- **Quality**: Domain targets the requested framework; updated and override package versions match the resolver, and the standalone build/audit pass with zero warnings.
- **Integrity**: No stubs, warning suppressions, test changes, or unverified package versions were introduced. Changes remain within the Domain task's scope.
- **Verdict**: Clean.
