# Contributing

When contributing to this repository, please first discuss the change you wish to make via issue,
email, or any other method with the owners of this repository before making a change.

## Pull Request Process

1. Update the README.md with details of changes including example hcl blocks and [example files](../examples) if appropriate.
2. Run pre-commit hooks `pre-commit run -a`.
3. Once all outstanding comments and checklist items have been addressed, your contribution will be merged! Merged PRs will be included in the next release.

## Checklists for contributions

- [ ] Add [semantics prefix](#semantic-pull-requests) to your PR or Commits (at least one of your commit groups)
- [ ] CI tests are passing
- [ ] README.md has been updated after any changes to variables and outputs.
- [ ] Run pre-commit hooks `pre-commit run -a`

## Semantic Pull Requests

To generate changelog, Pull Requests or Commits must have semantic and must follow conventional specs below:

- `feat:` for new features (minor version bump)
- `fix:` for bug fixes (patch version bump)
- `perf:` for performance improvements (patch version bump)
- `revert:` for reverting an earlier change (patch version bump)
- `docs:` for documentation and examples
- `style:` for formatting
- `refactor:` for code refactoring
- `test:` for tests
- `build:` for build tooling
- `ci:` for CI purpose
- `chore:` for chores stuff

Only the types with a version bump create a release and get into the changelog. Add `!` after any type for a breaking change (major version bump), for example `feat!:`. To raise the minimum version of Terraform or a provider, use `feat:` or `feat!:`.
