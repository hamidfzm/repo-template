# Contributing

Thanks for your interest in contributing!

## Development Setup

<!-- Prerequisites, then the commands to clone, install and run the project. -->

## Development Commands

<!-- The commands CI runs (tests, lint, type check), so a change that passes them here passes in CI. -->

## Conventions

- **Commits and PR titles**: [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`). PRs are squash merged, so the PR title becomes the commit on `main`; CI checks the title and labels the PR for the release notes (PRs from forks are labelled by hand). Mark a breaking change with `!` (e.g. `feat!:`); the labeler adds the `breaking` label for it.

## Workflow

1. Check the issues for open tasks, or open one first for a larger change.
2. Create a branch from `main` (e.g. `fix/short-description`).
3. Make your changes and run the checks above.
4. Open a pull request using the [PR template](.github/PULL_REQUEST_TEMPLATE.md) and include `Closes #N` when it fixes an issue.

`main` only accepts changes through pull requests, with a linear history, after the CI checks pass.

## Releases

The maintainer runs the **Release** workflow from the Actions tab with a version. It tags the default branch and publishes a GitHub release with notes generated from the merged PRs, grouped by label.

## Reporting Issues

- **Bugs**: use the [bug report template](.github/ISSUE_TEMPLATE/bug_report.yml).
- **Features**: use the [feature request template](.github/ISSUE_TEMPLATE/feature_request.yml).
- **Security**: see [SECURITY.md](SECURITY.md); do **not** open public issues for vulnerabilities.

## License

By contributing, you agree that your contributions will be licensed under the project's [license](LICENSE).
