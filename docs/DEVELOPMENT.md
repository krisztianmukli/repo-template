🇬🇧 [en](DEVELOPMENT.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](DEVELOPMENT.hu.md)

# 🚀 Development guide

This document describes the Node-based development tooling, commit conventions,
Git hooks, formatting, and the planned automated release workflow using
**semantic-release** and **GitHub Actions**. The
[Simplified Git-flow](../BRANCHING_MODEL.md) defines the branching model.
The [Project Lifecycle and Practices](../PRACTICES.md) guide describes how
we handle issues, contributions, and releases.

> **Setup status:** the release configuration is being finalized. The current
> template still requires a committed lockfile, a supported Node.js version,
> corrected semantic-release configuration loading, consistent commit parsing
> for commitlint and the release plugins, and verification of the release token
> and branch permissions. Use the release commands below once these
> prerequisites have been configured and tested.

---

## 📦 1. Initial setup (after cloning)

Use the Node.js version specified in `.nvmrc` and the supported version range
in `package.json`. Install the development tools after cloning:

```bash
npm ci
```

This installs the versions recorded in `package-lock.json` and configures the
local Git hooks through the `prepare` script. If the lockfile is being created
for the first time, or dependencies are intentionally updated, run
`npm install` and commit the updated manifest and lockfile.

The tools are local development dependencies. Global installations of Husky,
commitlint, Prettier, and semantic-release are unnecessary.

When starting from the template, adapt the repository metadata to the new
project and create the `develop` branch from `main` if it does not yet exist.

---

## ✏️ 2. Commit message rules (Conventional Commits)

The project uses [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
commitlint checks the format of development commit messages. The release
plugins must use the same commit parsing conventions.

The structure of a commit message is:

```text
<type>[(<scope>)][!]: <description>

[optional body]

[optional footers]
```

- Use a lowercase type. An optional scope identifies the affected component,
  for example `fix(parser):`.
- Start the description with a lowercase letter, use the imperative mood,
  and omit the final period. Aim for a short subject, preferably around
  50 characters. The default commitlint header limit is 100 characters.
- Separate an optional body and footers with blank lines. Use the body to
  explain the reason for a change, and wrap its lines preferably around
  72 characters.
- Add an issue reference when useful, for example `Refs: #123`.
- Follow the branching model for merge commits. The development commits
  retained by merge commits are used for release analysis.

| Type | Meaning | Release impact |
| --- | --- | --- |
| `feat:` | New feature | Minor |
| `fix:` | Bug fix | Patch |
| `perf:` | Performance improvement | Patch |
| `revert:` | Revert a previous commit | Patch if a published change is reverted and the revert is recognized |
| `build:` | Build system or dependency change | None by default |
| `chore:` | Maintenance | None by default |
| `ci:` | CI configuration or scripts | None by default |
| `docs:` | Documentation update | None by default |
| `refactor:` | Refactoring without behavior changes | None by default |
| `style:` | Formatting or style change without behavior changes | None by default |
| `test:` | Test changes | None by default |

A backward-incompatible change is indicated with a `!` after the type or
scope, a `BREAKING CHANGE:` footer containing a description, or both.
This requires a major version increase regardless of the commit type.
Use the footer when a more detailed explanation is needed.

When reverting a commit, use its original subject after `revert:` and include
`This reverts commit <hash>.` in the body, with the full SHA of the original
commit. This allows the release analyzer to recognize the revert. A change and
its revert within the same unreleased set can cancel each other out for release
analysis. Verify the selected parser's handling of both cases during
configuration.

Examples:

```text
feat: add user authentication
fix(parser): correct null reference crash
chore: update development dependencies
```

```text
feat(api)!: replace the authentication API

BREAKING CHANGE: The legacy authentication endpoint has been removed.
```

A dependency update that fixes a user-visible bug or security issue can be
classified according to its actual impact, for example `fix(deps):`. A
routine development dependency update can use `chore(deps):`.

The version effects listed above apply to the selected release rules after
the first release has been established. The release analyzer selects the
highest applicable impact across the commits.

---

## 🔧 3. Automatic Git hook checks

After the hooks are installed, Husky runs the configured checks at the
appropriate stage of a local commit.

### ✔ Prettier (via lint-staged)

The `pre-commit` hook formats staged files of the configured types.
lint-staged includes successful formatting changes in the commit automatically.
If a check fails, fix the reported problem and retry the commit.

### ✔ Commitlint (via Husky)

The `commit-msg` hook validates the commit message. Invalid development
commit messages are rejected when the hook runs. GitHub Actions can also
validate commit messages and formatting before a release merge.

---

## 🤖 4. Automated releases (semantic-release)

A release begins when approved changes are merged into `main` and pushed to
GitHub. The version is derived from Git tags and commit messages.

1. semantic-release analyzes commits since the last release tag.
2. It selects the highest required version increase (patch, minor, or major).
   If no commit requires a release, no new version is published.
3. The configured release plugins update `CHANGELOG.md` and, when used,
   `CITATION.cff`, and include them in the release commit.
4. semantic-release creates a Git tag, such as `v1.4.0`.
5. The GitHub plugin publishes the corresponding GitHub Release.

A repository with no previous release tag starts at `v1.0.0` by default when
the first release-worthy change is published. The `version` field of the
private Node tooling package does not set the project version.

For projects using this workflow, keep the change descriptions in their
Conventional Commits messages. The changelog, tag, and release notes are
generated automatically. After a successful release, bring the release
commit containing the generated release files back into `develop`.

### Example: merge a feature locally and open a release PR

After cloning a repository created from the template, start `develop` from
the initial commit on `main` if the `develop` branch does not exist yet.
Create a feature branch for the initial project setup.

```bash
git switch -c develop main
git push -u origin develop
git switch -c feature/project-setup
```

Adapt the template metadata to the project. Make a separate commit for each
logical change. For example, after updating the README and citation metadata:

```bash
git add -- README.md CITATION.cff
git commit -m "docs: personalize project metadata"
git switch develop
git merge --no-ff feature/project-setup
git push origin develop
```

Use the same local merge process for the first working feature, for example
a feature with the commit `feat: add the first command`. With the default
release rules, setup commits such as `docs:` and `chore:` stay on `develop`
until there is a release-worthy change to include.

When `develop` is ready for release, open a pull request on GitHub with
`develop` as the source branch and `main` as the target. Describe what the
release adds and why it is ready. Once the `Checks` job passes, select
**Create a merge commit** to preserve the `--no-ff` history.

The update to `main` runs `Checks` again. The release job starts after
those checks pass. If semantic-release finds a release-worthy change and
there is no previous release tag, it publishes `v1.0.0` by default.
After a successful release, fetch the updated `origin/main` and merge it
back into `develop` with `--no-ff`.

### Example: contribute from a fork

To contribute to a project created from the template, fork the project
repository on GitHub. In this example, `maintainer/example-project` is the
original project and `alice/example-project` is the contributor's fork.

In a clone of the fork, the remote names have these roles.

- `origin` points to the fork. Push the feature branch there.
- `upstream` points to the original project. Fetch `develop` from there.

```bash
git clone https://github.com/alice/example-project.git
cd example-project
git remote add upstream https://github.com/maintainer/example-project.git
git fetch upstream
git switch --no-track -c feature/usage-example upstream/develop
```

After adding a usage example to `README.md`, commit the change locally and
push the feature branch to the fork.

```bash
git add -- README.md
git commit -m "docs: add a usage example"
git push -u origin feature/usage-example
```

Open a pull request on GitHub. Set the **base repository and branch** to
`maintainer/example-project:develop` and the **head fork and compare branch**
to `alice/example-project:feature/usage-example`.

After review and successful checks, the maintainer selects
**Create a merge commit** to merge the PR into `develop`. A later
`develop → main` PR follows the release process described above.

---

## ☁️ 5. GitHub Actions release workflow

The workflow in [release.yml](../.github/workflows/release.yml) runs `Checks`
for pull requests targeting `develop` or `main` and for pushes to `main`.
The release job runs on `main` pushes after successful checks. It requires
full Git history, any existing release tags, and a working semantic-release
configuration.

### 🔐 About the GITHUB_TOKEN

The workflow can use the GitHub Actions token:

```yaml
env:
  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

GitHub provides this token for each workflow run. The release job requires
`contents: write` to create tags and releases and push the release commit.
If issue and pull request comments are enabled, the job needs the corresponding
write permissions as well.

Branch protection and repository rules must allow the release bot to push its
generated release commit to `main`. Verify this when configuring a new
project. If a release fails after merging, inspect the workflow log and check
whether the release commit, tag, and GitHub Release already exist before
retrying.

---

## 🧪 6. Optional: test the release system locally

With a verified configuration, on the `main` branch configured for releases
and with the necessary repository credentials, preview the release:

```bash
npm run release -- --dry-run
```

Dry-run mode previews the version and release notes without publishing a
release. It may still verify Git push authorization and the configured
plugins' prerequisites.

---

## 📄 7. Maintaining project files

The following table defines how the supplementary project files are maintained.
The role of each file and the choice of a primary task tracker are explained
in [Project Lifecycle and Practices](../PRACTICES.md).

| File | Maintenance method |
| --- | --- |
| [`AUTHORS.md`](../AUTHORS.md) | Manually |
| [`CONTRIBUTORS.md`](../CONTRIBUTORS.md) | [All Contributors](https://allcontributors.org/en/) |
| [`ACKNOWLEDGEMENTS.md`](../ACKNOWLEDGEMENTS.md) | Manually |
| [`TODO.md`](../TODO.md) | Manually |
| [`CITATION.cff`](../CITATION.cff) | semantic-release (version and release date); other metadata manually |

All Contributors will be configured to update `CONTRIBUTORS.md` and record
both code and non-code contributions.

When `CITATION.cff` is used, semantic-release will update its `version` and
`date-released` fields and validate the file before including it in the
release commit alongside `CHANGELOG.md`. The remaining citation metadata
must be maintained manually.

The All Contributors integration and citation file updates are planned
and must be configured and tested before use.

---

## ✔ Summary

- Use the configured Node.js version and install dependencies with `npm ci`
  when a lockfile is available.
- Follow Conventional Commits and the Simplified Git-flow.
- Keep the local Husky hooks enabled and run the project's checks.
- Merge approved release changes into `main` with `--no-ff`.
- Let semantic-release generate the version, changelog, tag, and GitHub Release.
- Merge the successful release back into `develop`.

If you contribute to this repository or build upon this template, please
read this document before committing or creating releases.
