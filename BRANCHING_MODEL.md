🇬🇧 [en](BRANCHING_MODEL.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](BRANCHING_MODEL.hu.md)

# Simplified Git-flow

```text
                    RELEASE TAG
o----------------------------o-----------------o------------o------> MAIN
 \                          / \                 \----------/ HOTFIX
  \                        /   \                           \
   \----------------------/     \--------------------o------o------> DEVELOP
                                 \                  /
                                  \----------------/ FEATURE

```

- `main`: should contain the most stable, production ready code. In other words,
  we can pull from main and build and deploy at anytime.
- `develop`: is where most of the development happen. After code in `develop`
  stable enough, it can be merged back to `main`. Every release should be tagged
  (e.g., `v2.1.3`).
- `feature`: is where each feature development happens. Should be only branched
  from `develop` and committed back to `develop`. After fully merged to `develop`,
  individual `feature` branch can be deleted.
-  `hotfix`: is where we do bug fix in current release. It must always be
  branched from `main`. After finish fixing the bug, `hotfix` get merged to both
  `main` and `develop`, then it can be deleted.

## Optional `release` branch

This branching model is primarily intended for small development teams (1–5
members). When the `develop` branch reaches a state where more extensive
testing, bug fixing, or a full QA cycle is required, it can become challenging
for the team to continue development without disrupting the testing process with
new feature merges.

In such cases, there are two possible approaches:

1. **FEATURE FREEZE on the `develop` branch**\
   The `develop` branch does not accept new feature merges until the release is
   completed.

2. **Creating a `release` branch from `develop`**\
   Finalization, bug fixing, and QA activities for the upcoming release take
   place in the `release` branch. Meanwhile, the `develop` branch may continue
   to receive new feature merges, allowing development work to progress without
   being blocked by the stabilization process.

   The finalized `release` branch must be merged into `main`.
   Any modifications made in the `release` branch must be merged back into
   `develop`. Additionally, all `feature` branches created *before* the
   `release` branch was introduced must be updated with the changes from the
   `release` branch to prevent regressions (i.e., previously fixed issues
   reappearing). The `release` branch can be deleted after the required
   merges are complete.

**Unless otherwise specified, we always use the FEATURE FREEZE approach.**

## Naming conventions

- `feature`: prefix with `feature/` and then a short descriptive name\
  *ex:* `feature/new_mission`
- `hotfix`: prefix with `hotfix/` and then a short descriptive name\
  *ex:* `hotfix/duplicate_mission`
- `release`: prefix with `release/` followed by a planned version number
  or a short descriptive name.\
  *examples:* `release/v1.2.x`, `release/qa-test`

The `release` branch is temporary. The final released version number is
recorded in the release tag created on `main` (e.g., `v1.2.3`).

## Merge strategy

To preserve a tree-structured, auditable project history, every merge between
separate branches must create a merge commit. This ensures that:

- the separate history of features and bug fixes remains identifiable,
- it is always clear which commits belong to which task,
- the development process is fully auditable,
- the long-term evolution of the project remains understandable.

### Required

- `git merge --no-ff` must be used for every merge between separate branches.
  This guarantees that each such merge results in a dedicated merge commit.
- For pull requests, use GitHub's **Create a merge commit** method.

```text
$ git checkout develop
$ git merge --no-ff feature/my-feature
$ git push origin develop
$ git branch -d feature/my-feature
```

### Allowed

- On local, unpublished feature branches, it is optional to use
  `git rebase -i` (to combine or rename commits).
  Rebase is only for cleaning up *your own development work* and **must not be
  used to rewrite shared history**.
- Fast-forward-only synchronization of a local branch with its own remote
  counterpart is allowed, for example `git pull --ff-only`.

### Forbidden

- Fast-forward merges between separate branches (`git merge` that does not create a merge commit),
- Any rebase on the `main`, `develop`, or `release` branches,
- Force-push (`--force`), which rewrites shared history.

## Source

- [Gist](https://gist.github.com/vxhviet/9c4a522921ad857406033c4125f343a5)
