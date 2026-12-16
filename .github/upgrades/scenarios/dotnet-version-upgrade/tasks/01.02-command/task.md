# 01.02-command: Retarget Command to .NET 10

## Objective
Retarget Command to .NET 10 after its Domain dependency has been upgraded.

## Scope and research
- Project: `src/Template/Command/Command.csproj`, SDK-style, currently targeting `net8.0`; it references Domain, which is already on `net10.0`.
- Direct package references are owned by this project: Autofac 8.1.1, Autofac.Extensions.DependencyInjection 10.0.0, and Core.Cqrs.CommandAndQueryHandler 1.0.2. The package resolver confirms 1.0.3 is supported on net10.0.
- Although the assessment only reported `Project.0002`, the package audit initially found transitive vulnerabilities in Microsoft.Extensions.Caching.Memory 8.0.0 (high) and OpenTelemetry.Api 1.9.0 (moderate). After the Core.Cqrs package update, the cache warning disappeared; OpenTelemetry.Api 1.9.0 remains vulnerable. The resolver confirms OpenTelemetry.Api 1.21.0 is supported on net10.0.
- No imported package/property files were found. Command is the next dependency tier after Domain.

## Steps
1. Change the existing single `TargetFramework` to `net10.0` without introducing multi-targeting.
2. Update Core.Cqrs.CommandAndQueryHandler to 1.0.3 and add a direct OpenTelemetry.Api reference at the resolver-confirmed 1.21.0 to override the vulnerable transitive version.
3. Build Command with its upgraded Domain dependency; confirm the security advisories are removed and fix any migration-related warnings without suppressions.

**Done when**: Command targets `net10.0`, uses Core.Cqrs.CommandAndQueryHandler 1.0.3, has no vulnerable package warnings, and builds without errors or warnings.
