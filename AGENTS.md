# Repository Guidelines

## Language

- Write code comments, documentation, pull requests, and commit messages in English.

## Commits

- Use the Conventional Commits specification for every commit.
- Format commit subjects as: `type(scope): short imperative summary`.
- Use a concise, lowercase summary without a trailing period.
- Common types include `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`, and `perf`.

Examples:

```text
feat(auth): add token refresh handling
fix(api): return validation errors consistently
docs(readme): clarify local setup steps
```

## Changes

- Keep changes focused and avoid unrelated refactors.
- Add or update tests when behavior changes.
- Run the relevant checks before handing off a change.
