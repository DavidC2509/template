# .NET Version Upgrade Plan

## Overview

**Target**: Upgrade the complete Template solution to .NET 10.
**Scope**: Four SDK-style projects, 16 code files, and approximately 544 lines of code.

## Upgrade Options

| Option | Selected | Why |
|--------|----------|-----|
| Upgrade Strategy | All-at-Once | Four projects target .NET 8 and form a small, straightforward upgrade. |
| Package Management | Per-Project (defer CPM to post-migration) | The assessment found no package-version conflicts, so package centralization is outside the focused framework upgrade. |
| Unsupported Packages | Resolve Inline | The single incompatible package is small enough to investigate and resolve in this upgrade. |
| Unsupported API Handling | Fix Inline | The two assessed API incompatibilities should be resolved without temporary stubs or follow-up tasks. |

### Selected Strategy
**All-At-Once** — All projects upgraded simultaneously in a single operation.
**Rationale**: Four projects, all currently on .NET 8, with a clear dependency structure.

## Tasks

### 01-upgrade-solution: Upgrade all projects to .NET 10

Retarget the SDK-style projects `Api`, `Command`, `Domain`, and `Services` from .NET 8 to .NET 10 together. Verify the .NET 10 SDK and repository SDK constraints as part of the task; the assessment found no `global.json`.

Resolve the incompatible `Microsoft.VisualStudio.Azure.Containers.Tools.Targets` reference in `Api` while preserving intended container tooling. Upgrade vulnerable AutoMapper 13.0.1 to the assessment-recommended 17.0.0, then address the assessed `AddMediatR` and `AddAutoMapper` incompatibilities in `Services\DependencyInjection.cs` without changing service-registration behavior. Run the existing tests, and include the deferred CPM recommendation as required by the selected package-management approach: "Once projects are SDK-style and on a single TFM, CPM can be added without migration-time VersionOverride friction."

**Done when**: All four projects target `net10.0`; the incompatible container-tools dependency is resolved without losing required container functionality; AutoMapper is upgraded to a non-vulnerable compatible version and the flagged dependency-injection registrations work; the complete solution restores and builds with zero errors and warnings; all existing solution tests pass (or the absence of test projects is recorded); and the deferred CPM recommendation is documented with the rationale above.
