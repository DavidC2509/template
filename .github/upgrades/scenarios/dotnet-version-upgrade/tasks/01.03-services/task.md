# 01.03-services: Retarget and repair Services dependencies

## Objective
Retarget Services to .NET 10 and resolve its assessed AutoMapper security and API compatibility issues.

## Scope and research
- Project: `src/Template/Services/Services.csproj`, SDK-style, currently targeting `net8.0`; references Command, now targeting `net10.0`. Package versions are defined directly in this project; `get_project_dependencies` found no imported package/property files.
- Direct package: AutoMapper 13.0.1. The assessment records three high-severity advisories and recommends 17.0.0; `get_supported_package_version` confirmed 17.0.0 is supported on net10.0.
- Assessment flags two binary-incompatible registration call sites in `DependencyInjection.cs`: `services.AddMediatR(...)` at line 14 and `services.AddAutoMapper(...)` at line 15. Preserve the assembly scanning and registration behavior while resolving any compiler findings.
- First build after retargeting and updating AutoMapper found CS1503 on `AddAutoMapper(Assembly.GetExecutingAssembly())`: AutoMapper 17 resolves an overload whose second parameter is `Action<IMapperConfigurationExpression>`. The package XML documents the extension's assembly scan for `Profile` types and service registrations; pass a no-op configuration callback before the executing assembly to retain the existing scan.
- The initial vulnerability audit also found transitive Microsoft.Extensions.Caching.Memory 8.0.0 and OpenTelemetry.Api 1.9.0 advisories. Domain and Command have since been upgraded and their audits are clean; Services' audit after retargeting reports no vulnerable packages.

## Steps
1. Retarget Services to `net10.0` and update AutoMapper to the resolver-confirmed 17.0.0.
2. Resolve compiler/compatibility issues at the two service registration calls while preserving registration behavior.
3. Build Services and its project dependencies; verify its transitive vulnerability audit is clear and fix warnings without suppressions.

**Done when**: Services targets `net10.0`, AutoMapper is 17.0.0, the flagged registrations compile with their intended behavior, and the project builds without errors or warnings.
