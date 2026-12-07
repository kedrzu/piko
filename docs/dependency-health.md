# Dependency Health

Last full review: 2026-12-07

Dependencies of this repository's own workspaces (`package.json`, `packages/*`) that were
deprecated, renamed or abandoned, found by the registry `deprecated` check or the monthly full review
of `/dev:update-packages`. The `nzyme` submodule keeps its own log in `nzyme/docs/dependency-health.md`.
The update run never migrates one; it raises each finding until the owner decides. One `###` per
package with the fields below. A decided finding is raised again only when its situation changes; a
`pending` one goes into every run report. Delete an entry once the package is gone from every
`package.json`.

- **Found**: YYYY-MM-DD — registry deprecation | full review
- **Used in**: the workspaces that declare it
- **Evidence**: the deprecation message, archived repo, README notice — quoted or linked
- **Successor**: the package that replaces it, or none
- **Recommendation**: what and why
- **Decision**: pending | migrate (tracker issue) | keep (reason) | remove

## Findings

None. The full review of 2026-12-07 covered all 60 direct dependencies: no registry deprecation, no
archived repository, no README notice. `@typescript/native-preview` is frozen on purpose and tracked
in `nzyme/docs/dependency-health.md`.
