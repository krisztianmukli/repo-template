🇬🇧 [en](PRACTICES.md)&nbsp;&nbsp;|&nbsp;&nbsp;🇭🇺 [hu](PRACTICES.hu.md)

# Project Lifecycle and Practices

## Background

We have several open source repositories, and that number is unlikely to get
smaller over time. Most of these repositories are small, but together they can
take considerable work just to keep them going. Some contain only rough
outlines of early ideas, while others may require more care to remain in good
condition over time.

The goal of this document is to establish how we manage the lifecycle of these
repositories and make that lifecycle clear to everyone who interacts with them.

## Contents

- [Responsibility of the teams](#-responsibility-of-the-teams)
- [Repository states](#-repository-states)
    - [How repositories move from state to state](#-how-repositories-move-from-state-to-state)
    - [Petitioning to unarchive a repository](#-petitioning-to-unarchive-a-repository)
- [Issue triage](#-issue-triage)
    - [Issue triage general practices](#-issue-triage-general-practices)
    - [Issue triage practices with respect to repository states](#-issue-triage-practices-with-respect-to-repository-states)
    - [We reserve the right to close issues](#-we-reserve-the-right-to-close-issues)
- [Pull request triage](#-pull-request-triage)
    - [Pull request triage general practices](#-pull-request-triage-general-practices)
    - [Handling new features and larger pull requests](#-handling-new-features-and-larger-pull-requests)
    - [Acceptance criteria](#-acceptance-criteria)
    - [Acceptance criteria based on the kind of pull request](#-acceptance-criteria-based-on-the-kind-of-pull-request)
    - [Pull request triage practices with respect to repository states](#-pull-request-triage-practices-with-respect-to-repository-states)
    - [We reserve the right to deny a contribution](#-we-reserve-the-right-to-deny-a-contribution)
- [Release cadence](#-release-cadence)
- [Support policy for unsupported versions of languages and frameworks](#-support-policy-for-unsupported-versions-of-languages-and-frameworks)
- [Community health files](#-community-health-files)
    - [Additional project files](#-additional-project-files)
- [Automation](#-automation)
- [Credits](#-credits)

## 👥 Responsibility of the teams

The lifecycle and practices of a repository are ultimately at the discretion
of the team responsible for it. One repository may have circumstances that do
not apply to another. The guidelines in this document allow for exceptions
based on the needs of individual projects.

Most repositories follow these guidelines. The repository owner and
designated code owners (BDFLs) determine the lifecycle state of the project.
Where possible, we indicate this state in the project's README.

## 📊 Repository states

We define the following states for a repository:

1. **Experimental:** The repository may or may not be under active
   development. Software built from the repository is likely to be of limited
   use, and it may not build at all. These are typically early-stage projects
   or initial code sketches that we may suspend, close, or reopen at our
   discretion. Assistance, support, and documentation may be unavailable.
1. **Actively developed:** Regular development activity takes place in the
   repository, such as adding new features or fixing bugs in existing
   features. Changes may affect compatibility with earlier versions. Some
   repositories remain under active development for a long time. Others may
   appear inactive for extended periods but remain in use with further
   development planned.
1. **Maintained:** The repository is considered stable and complete. The
   focus is on fixing existing functionality and maintaining dependencies.
   We welcome security fixes and changes required for dependency updates.
   For new features, we generally recommend forking the repository.
1. **Archived:** The repository has been archived using GitHub's archive
   feature, so contributions are no longer possible. A repository may reach
   this state from any previous state. It may lack usable code or a working
   build. Existing builds may be outdated and unsuitable for use for
   security or other reasons.

### 📈 How repositories move from state to state

An **experimental** repository's future depends on whether it produces a
usable result. We recommend avoiding dependencies on experimental projects.

When a repository reaches the **actively developed** state, it usually has
one or more usable releases and maintained, relevant documentation. The
lifecycle state is independent of the project's version number. Users should
expect changes that may significantly affect or break existing functionality.

Code and releases in a **maintained** repository are generally stable, even
if they have yet to reach the state of a finished product. We have no plans
for substantial changes to functionality, major features, or code
architecture. Such a repository may go a long time without new commits.
Generally, as long as its code can be built using current operating systems,
runtimes, and development tools, we keep it available and suitable for
building upon.

We **archive** an experimental repository if it fails to produce a useful
result, an actively developed or maintained project becomes obsolete, or we
no longer have an interest or requirements that justify maintaining it.
Archived repositories usually remain archived. Changes in requirements may
occasionally lead to a return to active development.

### ♻ Petitioning to unarchive a repository

There is no defined procedure for requesting the unarchiving of a repository.
If you need software produced by an archived codebase, feel free to fork it
and adapt it to your needs. We generally decline requests to perform work in
repositories that have already been archived.

## 🔍 Issue triage

To handle issues effectively and consistently, we define some general
practices and additional practices specific to the repository's state.
Individual projects may also have more specific practices.

### 🐛 Issue triage general practices

We aim to acknowledge or initially assess every new issue within *one month*
of its creation. This is an internal best-effort target. We make no service
commitment or promise of a response or fix by a particular deadline.

Issue templates available in repositories help communicate the expectations
for filing issues. The SUPPORT document explains how to request assistance,
and SECURITY describes how to report security vulnerabilities privately.

When we review an issue, we:

- Apply the appropriate labels.
- Request further information when necessary to understand the issue.
- Optionally rename the issue to improve clarity and searchability.

We do our best to discuss issues in a timely manner.

If we ask for additional information and receive no response within two
months, we close the issue:

- We explain the reason for closing the issue in a comment.
- We mention that we are happy to reopen it when more information is provided.

We actively keep issue lists organized, particularly because we may also
track issues elsewhere, such as private project boards, Kanban boards, or
todo.md files.

In general, we keep an issue open if it meets one or more of these criteria:

- The bug is reproducible or the behavior is clearly incorrect.
- The problem description is clear.
- The issue is relevant to the project or the person who filed it.
- The issue is a productive discussion about the repository or project.
  The team may also convert it into a GitHub Discussion.

If these criteria are not met, we may close the issue as part of regular
issue triage.

We may also close very old issues. The severity and relevance of older bugs
often decrease as the affected area of the software evolves. This may
coincide with a decision to discontinue support for a feature or feature
area. We distinguish between two types of older issues that may be closed:

- Issues that are old and probably no longer relevant. If they still matter
  to you, let us know and we will likely reopen them. We will work with you
  on a pull request that resolves the problem if technically possible.
- Issues closed because of their age, relevance, and a development decision.
  In this case we apply the `wontfix` label and will neither reopen the issue
  nor accept a pull request to fix it. A comment will explain the decision.

### ✅ Issue triage practices with respect to repository states

We apply the following practices according to the repository's state:

**Experimental**

- We cannot guarantee that submitted issues will be reviewed.

**Actively developed**

- We follow the general practices for submitted issues.
- Some issues may be closed when ongoing work will make the reported problem
  irrelevant.

**Maintained**

- We follow the general practices for submitted issues.
- We may close issues that we consider insufficiently important.
  Security vulnerabilities and serious functional defects take priority.

**Archived**

- Issues cannot be submitted.

### ❎ We reserve the right to close issues

Some issues may be closed for reasons including the following:

- A fix for the reported problem is already planned, even if the reason is not
  immediately apparent.
- The issue duplicates another issue, even if this is not immediately apparent.
- The reported problem is valid, but we have decided for strategic reasons
  against pursuing a solution, including accepting a contribution for it.

When closing an issue, we do so respectfully and explain why, provided that
the issue complies with the repository's code of conduct and shows a
reasonable amount of effort. If you take the time to submit a thoughtful
issue, you deserve an explanation of why we closed it.

## 🔁 Pull request triage

As with issue triage, a single set of practices may be difficult to apply to
contributions across all our repositories. The following pull request
practices reflect the same principles used for issue triage.

### 🔀 Pull request triage general practices

We aim to acknowledge or initially review every new pull request within
*one month* of its creation. As with issues, this is an internal target.

Repositories have a pull request template that communicates expectations for
submitting contributions. The project's own
[branching model](BRANCHING_MODEL.md) defines the target branch and merge method.

When we review a pull request, we may:

- Apply appropriate labels, such as fix or new feature.
- Review it in whole or in part, or label it for later review.
- Merge it once reviewed, tested successfully, and agreed upon.
- Make changes to resolve merge conflicts.
- Add comments and labels to tell the contributor what may need changing
  because of conflicts.
- Comment on any follow-up work required for acceptance.

We are committed to being friendly and professional when you submit a pull
request. We appreciate the personal time you invested and will do our best
to acknowledge your effort in our interactions.

If we request further participation (additional information, code changes,
tests, and so on) and receive no response within one month:

- We may make the changes ourselves if the work is valuable enough.
- We may close the pull request with an explanation. We are happy to reopen
  it when you are ready to participate again.

As with issues, we actively keep our pull request lists organized.

We may make exceptions to the one-month guideline when other commitments
prevent us from working on a particular project. Our projects are generally
developed on a non-profit basis, and the necessary people, technical
resources, or other conditions may not always be available.

### 💌 Handling new features and larger pull requests

Please coordinate new features or larger pull requests through an accepted
issue before submitting the implementation.

For new features, file a feature request first if one does not already exist.
We will consider and approve or decline the proposal as part of issue triage.
If it is approved, feel free to submit a pull request.

We generally prefer small, incremental contributions. They are easier to
review and allow us to merge code more quickly.

We recognize that some changes are substantial and cannot reasonably be
divided into smaller ones. For larger changes, such as architectural changes,
open an issue describing what you want to do and why, or use an existing
issue such as a feature request. We will work with you as described in the
issue triage section.

Once we agree that your proposal makes sense, feel free to submit the larger
pull request. If the proposal is declined, a pull request implementing it will
also be closed.

### 👌 Acceptance criteria

Our general acceptance criteria are:

- All available checks and tests applicable to the change pass.
- The code follows the formatting and coding conventions defined in the
  repository, using `.editorconfig` and the configured formatting tools.
- All code-owner feedback has been considered and the required approval
  has been obtained.
- Commit messages follow the Conventional Commits rules defined in the
  project's [Development Guide](docs/DEVELOPMENT.md).

There are a few additional requirements depending on the type of pull request.

### 🔤 Acceptance criteria based on the kind of pull request

**Bug fixes:**

There should be a regression test demonstrating that the bug has been fixed,
or the fix should be small and obvious. We decide whether that condition
has been met.

**New features or enhancements:**

Your code should include one or more tests demonstrating that it handles
potential edge cases. We assess whether the coverage is sufficient.

**Performance improvements:**

An obvious improvement, such as changing an O(n²) routine to O(n), needs no
additional evidence. Such an improvement is usually clear from the code.

If the improvement is less obvious, demonstrate that the pull request
improves performance in some dimension, such as CPU time, memory usage, or
elapsed time. Most languages have benchmarking tools, profilers, or other
means of providing such evidence.

If you are unsure how to demonstrate the improvement, feel free to submit
your pull request and ask what evidence we are looking for. We will try to
suggest the simplest way to obtain it, and may work with you to merge the
change when gathering the evidence is particularly difficult.

**General improvements (e.g. README updates, CI fixes):**

There are no special requirements beyond taking review feedback into account.

### ✔ Pull request triage practices with respect to repository states

We also define additional practices based on the repository's state.

**Experimental**

- We cannot guarantee that submitted contributions will be considered.

**Actively developed**

- We try to follow the general practices for submitted contributions.
- Some contributions may be closed if ongoing work makes them
  unnecessary or redundant.

**Maintained**

- We follow the general practices for submitted contributions.
- Larger features are unlikely to be accepted. Smaller feature requests,
  especially those requiring little additional code, may be accepted.

**Archived**

- Contributions are not possible.

### ❎ We reserve the right to deny a contribution

Some contributions may be unsuitable for a repository for reasons including
the following:

- The repository is in the maintained state.
- The change is too large or complex to maintain over the long term.
- The change conflicts with the goals of the library, tool, or other software
  produced by the repository.
- We plan to stop maintaining the repository and want to limit changes.

We believe that clear expectations are the best way to reduce the likelihood
of a contribution being declined. In particular, it is our responsibility to
communicate considerations such as long-term maintainability and project
goals so that contributors understand the repository's state and the software
it produces.

When closing a pull request, we do so respectfully and explain why, provided
the pull request complies with the repository's code of conduct and shows a
reasonable amount of effort. If you take the time to submit a thoughtful
contribution, you deserve an explanation of why we closed it.

## 📅 Release cadence

Release frequency depends on the repository's state, the changes affecting
users, and the maintainers' decisions. Several months may pass between releases
when there are no changes that warrant one.

Our general criteria for releases are:

- A security fix or bug fix.
- A new feature or a backward-incompatible change.
- A significant performance improvement for users.
- A significant dependency update or one affecting functionality.

We normally accumulate smaller maintenance and documentation changes with no
user-facing release impact until the next release. Maintainers decide when
the stabilized set of changes is ready for release.

We automate recurring release tasks where possible. The
[development guide](docs/DEVELOPMENT.md) describes the technical procedure.

If you believe a new version of a library should be released, open a GitHub
issue. Scheduling releases is the responsibility of the project maintainers.

## 🚮 Support policy for unsupported versions of languages and frameworks

We work with several languages and frameworks and aim to limit the resources
dedicated to supporting old versions. We therefore apply the following rules:

- While the version of the language or framework we use is supported, we
  maintain the software in accordance with the project's lifecycle state and
  the version support described in SECURITY.
- If the version of a language or framework we use reaches end of support,
  security support for the repository may cease until the framework is
  updated, regardless of the repository's development state.
- There may be periods during which we still rely on an unsupported version.
  An issue must track the upgrade to a supported version.

## 🍺 Community health files

The following [community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file#supported-file-types)
must be available to all **actively developed** and **maintained** repositories:

- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- Issue and pull request templates
- `SECURITY.md`
- `SUPPORT.md`

The central `.github` repository can provide the community health files
supported by GitHub. Individual projects may use their own files as needed.

The following files belong in each project's own repository:

- `README.md`, describing the project and its current state.
- `LICENSE`, containing the project's license.
- `.editorconfig`, where applicable.
- `PRACTICES.md` and other development guides used by the project.

Documentation for **experimental** and **archived** repositories may be
incomplete. We provide a license for code we publish as open source.

### 📄 Additional project files

The `repo-template` also contains the following supplementary files.
When starting a new project, review their contents and adapt them to
the project.

- [`AUTHORS.md`](AUTHORS.md) – lists the original authors and principal
  creators of the project.
- [`CONTRIBUTORS.md`](CONTRIBUTORS.md) – records additional contributors,
  including people who contribute code, documentation, translations,
  testing, or bug reports.
- [`ACKNOWLEDGEMENTS.md`](ACKNOWLEDGEMENTS.md) – acknowledges external
  assistance, inspiration, and sources that contributed to the project.
  Preserve the existing attributions in documentation and code.
- [`TODO.md`](TODO.md) – a local, version-controlled task list. The project
  can choose this file or a tool such as GitHub Issues and Projects as its
  primary task tracker. Keep the current status of each task in one primary
  tracker and refer to it from other places where necessary.
- [`CITATION.cff`](CITATION.cff) – machine-readable bibliographic information
  for citing the project. GitHub provides citation options based on this
  file. When creating a new project, update the title, authors, repository
  URL, and license. The version and release date are optional. If included,
  keep them up to date for every release.

The three authorship and acknowledgement documents are part of the shared
template. Each project decides whether to use TODO and CITATION.

## 🤖 Automation

We aim to automate as many processes as possible. Our goal is to focus on
the most important work and automate routine tasks, including project
management on GitHub. This includes:

- Enabling Dependabot in as many suitable repositories as possible, with
  automatic labeling where appropriate.
- GitHub Actions for project checks, automated releases, and repository
  maintenance when needed, such as the
  [Stale bot](https://github.com/actions/stale). Automated closure must
  follow the issue and contribution practices described in this document.
- For public project boards, GitHub Actions that assign issues and pull
  requests to the appropriate states and move them on the board. Private
  boards and repositories may also be used.

## ✒ Credits

*Many of the ideas and expressions in this document are based on or inspired
by the work of the following communities:*

- [Honeycomb OSS Lifecycle and Practices](https://github.com/honeycombio/home/blob/main/honeycomb-oss-lifecycle-and-practices.md)
