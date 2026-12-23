# repo-template

A starting point for a new repository: conventional-commit PR titles, squash-only merges, release notes grouped by label, and a protected main branch.

## Use it

You need `gh` (signed in, with admin rights on the new repo) and `jq`.

1. Create a repository from this template (**Use this template** on GitHub, or `gh repo create <name> --public --template hamidfzm/repo-template`).
2. Apply the settings a template cannot copy:

   ```
   scripts/setup-repo.sh owner/name
   ```

   Rerun it after adding jobs to `ci.yml`, passing their names so the ruleset requires them: `scripts/setup-repo.sh owner/name "Tests" "Build"`. It is safe to rerun, and checks already required stay required.
3. Add the project's own ecosystems to `.github/dependabot.yml`, fill in the setup and commands in `CONTRIBUTING.md` and the `[INSERT CONTACT METHOD]` in `CODE_OF_CONDUCT.md` (an address that receives conduct reports), and replace this README. The template ships an MIT `LICENSE`; swap it if the project needs another.

## What you get

| Piece | What it does |
|---|---|
| `ci.yml` | Fails a PR whose title is not a [Conventional Commit](https://www.conventionalcommits.org/) (the title becomes the squash commit) and lints workflows with actionlint. |
| `pr-labeler.yml` | Labels each PR from its title type (`feat` is enhancement, `fix` is bug, `docs`, `ci`, `test`, `deps` and `security` scopes), plus `breaking` for a `!`. PRs from forks are labelled by hand. |
| `release.yml` | Run it from the Actions tab with a version: tags `v<version>` on the default branch and publishes a release with notes grouped by `.github/release.yml`. |
| `dependabot.yml` | Weekly updates for the SHA-pinned actions, majors skipped. |
| Community files | `CONTRIBUTING.md` with the conventions above, the Contributor Covenant 2.1 `CODE_OF_CONDUCT.md`, a `SECURITY.md` pointing to private vulnerability reporting, bug and feature issue forms with blank issues off, and a PR template. |
| `setup-repo.sh` | Squash-only merges titled by the PR, auto-merge and update-branch on, branches deleted after merge, wiki, projects and discussions off, the labels above, Dependabot alerts and updates, secret scanning with push protection, private vulnerability reporting, CodeQL for workflows, and a main ruleset requiring PRs, linear history and the CI checks. |

On GitHub Free, rulesets, private vulnerability reporting, secret scanning and CodeQL need a public repository; the script warns and moves on when one is not available.
