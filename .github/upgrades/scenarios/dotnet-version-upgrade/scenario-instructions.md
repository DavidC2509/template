# .NET Version Upgrade

## Preferences
- **Flow Mode**: Automatic
- **Target Framework**: net10.0

## Source Control
- **Source Branch**: main
- **Working Branch**: upgrade-dotnet-10
- **Commit Strategy**: Single Commit at End
- **Branch Sync**: Auto (Merge)

## Upgrade Options

### Strategy
- Upgrade Strategy: All-at-Once

### Project Structure
- Package Management: Per-Project (defer CPM to post-migration)

### Compatibility
- Unsupported Packages: Resolve Inline (1 incompatible package)
- Unsupported API Handling: Fix Inline

## Strategy
**Selected**: All-At-Once
**Rationale**: Four SDK-style projects target .NET 8, with a straightforward dependency graph and a small set of upgrade issues.

### Execution Constraints
- Upgrade all four projects in one pass; do not introduce tiered or multi-targeted migration.
- Resolve the incompatible package and flagged API changes inline; do not leave stubs or deferred fixes.
- Restore and build the full solution after the changes, fixing compilation errors in a single bounded pass.
- Run all existing solution tests after a successful build and leave the modified projects warning-free.
