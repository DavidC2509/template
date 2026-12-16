# 01.04-api: Retarget API and validate containers

## Objective
Retarget the API to .NET 10, resolve the container-tools compatibility finding based on verified restore/build evidence, and validate the complete solution.

## Scope and research
- Project: `src/Template/Api/Api.csproj`, SDK-style, currently targeting `net8.0`, references Services (now `net10.0`); no inherited package/TFM overrides were reported by dependency inspection. It directly references `Core.Cqrs.ControllerCqrs` 1.0.0, `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` 1.21.0, and Swashbuckle.AspNetCore / .Swagger 6.9.0.
- The current `net8.0` API -> `net10.0` Services mismatch reproduces the reported NU1201 and project-reference target-framework error in Visual Studio; this is expected until Api is retargeted.
- Assessment reports `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` 1.21.0 as incompatible and no compatible version. The version resolver remained unresolved after nuget.org was confirmed reachable and the current project restored. Do not invent a package version or remove the dependency merely to silence restore; validate by building after retargeting and keep/remove/update only based on concrete evidence.
- `src/Template/Api/Api.csproj` uses repository-root `DockerfileContext`. Its `Dockerfile` uses .NET 7 base/SDK images and COPYs projects under `core/` and `src/Template/Query/`, but the repository contains only four project files: Api, Services, Command and Domain. The valid project-reference chain is Api -> Services -> Command -> Domain, so the Docker build COPY set must match those existing four project files.
- The API `Properties/launchSettings.json` has a Docker profile; `Api.csproj` points `DockerComposeProjectPath` at a missing root `docker-compose.dcproj`. Preserve the Dockerfile path and do not claim the Compose workflow is validated.

## Steps
1. Retarget API to `net10.0` without multi-targeting.
2. Verify whether the existing container-tools reference actually blocks net10.0 restore/build; resolve it only with verified compatibility/removal evidence.
3. Update the Dockerfile runtime and SDK images to .NET 10 and verify the referenced project paths before changing container setup.
4. Build the API and then the full solution; run available solution tests and fix warnings/errors.

**Done when**: API targets `net10.0`; container dependency handling is supported by evidence and does not fabricate a version; the Dockerfile uses compatible .NET 10 images; the full solution restores and builds without errors or warnings; and all available tests pass (or the absence of tests is recorded).
