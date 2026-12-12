# Greenfield development

Apply this policy to implementation, tests, and documentation in projects explicitly designated as greenfield until the developer changes that designation.

- Implement the current agreed design directly. Breaking changes within the requested scope are acceptable. Previous iterations create no compatibility obligation.
- Add compatibility layers, deprecated interfaces, transitional behavior, or legacy data conversions only for a concrete compatibility requirement explicitly identified by the developer.
- Correct the source of malformed developer-generated data and prefer regenerating it over supporting obsolete formats. Existing authorization requirements for database resets and other destructive operations still apply.
- Update affected code, tests, comments, and documentation together, following the project's test-change rules. Describe the current design and rationale without recounting earlier implementations.
- Before finishing, check the affected files for unnecessary compatibility handling, superseded behavior, and stale references. Remove them within the agreed scope.
