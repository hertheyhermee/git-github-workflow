# Git & GitHub Workflow Project

**Repository:** https://github.com/hertheyhermee/git-github-workflow

This project demonstrates core Git and GitHub workflows: repository setup,
staging, atomic commits, branching, merge-conflict resolution, Pull Requests,
Issues, tags, Releases, and repository hygiene.

## Project Status

| Requirement | Status | Evidence |
|---|---|---|
| Public repository | Complete | [GitHub repository](https://github.com/hertheyhermee/git-github-workflow) |
| Git identity and repository initialization | Complete | [Initial commit](https://github.com/hertheyhermee/git-github-workflow/commit/c9d516f) |
| Staging and descriptive commits | Complete | [Commit history](https://github.com/hertheyhermee/git-github-workflow/commits/main) |
| Feature branch workflow | Complete | [Feature branch](https://github.com/hertheyhermee/git-github-workflow/tree/feature/add-workflow-guide) |
| Merge conflict resolved | Complete | [Conflict resolution commit](https://github.com/hertheyhermee/git-github-workflow/commit/ef7ed83) |
| Pull Request merged into `main` | Complete | [Merged Pull Request #1](https://github.com/hertheyhermee/git-github-workflow/pull/1) |
| `.gitignore` configured | Complete | [.gitignore](.gitignore) |
| GitHub Issue | Complete | [Issue #2](https://github.com/hertheyhermee/git-github-workflow/issues/2) |
| Tag and Release | Complete | [Tag v1.0.0](https://github.com/hertheyhermee/git-github-workflow/releases/tag/v1.0.0) |
| Branch protection | Remaining setup | Configure protection in **Settings > Branches** for `main` |
| Fork-and-cross-repository PR | Complete | [Fork repository](https://github.com/hertheyhermee/sftw-pkg) and [open PR #1](https://github.com/fykio/sftw-pkg/pull/1) |

## Repository Setup

The project was initialized with `git init` after configuring the Git identity:

```bash
git config --global user.name "hertheyhermee"
git config --global user.email "tiamiyuhayzed@gmail.com"
git init
git branch -M main
```

Git identity is the name and email attached to local commits. `git init`
creates the local `.git` metadata, and `git branch -M main` sets the primary
branch name to `main`.

The initial commit created the project structure, README, `.gitignore`,
documentation, and source file. It is visible at
[c9d516f](https://github.com/hertheyhermee/git-github-workflow/commit/c9d516f).

## Staging and Atomic Commits

The index, or staging area, is the intermediate state between working files
and the next commit. Selective staging was performed with `git add`, followed
by `git diff --cached` to review the exact staged changes before committing.

```bash
git status
git diff
git add <specific-file>
git diff --cached
git commit -m "A descriptive atomic change"
```

An atomic commit contains one focused change that can be understood and
reverted independently. Major commits in this project include:

| Commit | Purpose |
|---|---|
| [`9705986`](https://github.com/hertheyhermee/git-github-workflow/commit/9705986) | Add project overview and ignore files |
| [`a9e4f31`](https://github.com/hertheyhermee/git-github-workflow/commit/a9e4f31) | Add project documentation feature |
| [`ef7ed83`](https://github.com/hertheyhermee/git-github-workflow/commit/ef7ed83) | Resolve the feature-versus-main conflict |
| [`ea542eb`](https://github.com/hertheyhermee/git-github-workflow/commit/ea542eb) | Document feature branch workflow |
| [`bee7230`](https://github.com/hertheyhermee/git-github-workflow/commit/bee7230) | Document conflict resolution |

## Remote Synchronization

The local repository was connected to GitHub with `origin`:

```bash
git remote add origin git@github.com:hertheyhermee/git-github-workflow.git
git push -u origin main
git pull origin main
git status
```

`git remote -v` verifies configured remote URLs. `git push -u origin main`
publishes local `main` commits and creates an upstream relationship.
`git pull origin main` fetches and integrates the remote branch. `git status`
then confirms whether the working tree and local branch are synchronized.

This project also demonstrated remote synchronization while publishing a
feature branch and merging changes:

```bash
git push -u origin feature/add-workflow-guide
git switch main
git pull origin main
git push origin main
```

## Repository Structure

```text
git-github-workflow/
├── README.md
├── .gitignore
├── docs/
│   ├── branching-strategy.md
│   └── conflict-resolution.md
├── src/
│   └── app.txt
└── screenshots/
```

## Branching Strategy

The project uses a feature-branch workflow:

- `main` is the stable, integration branch.
- `feature/` branches are used for new functionality.
- `bugfix/` branches are used for fixes.
- `docs/` branches are used for documentation changes.
- Work is committed in small, atomic commits.
- A Pull Request is opened for review before changes enter `main`.

See [branching strategy](docs/branching-strategy.md) for the full workflow.

## Merge Conflict Resolution

A merge conflict was deliberately created by changing `src/app.txt` in both
`main` and a feature branch. The conflict was resolved by:

1. Running `git merge feature/add-project-documentation`.
2. Using `git status` to locate the conflicted file.
3. Reviewing both branch versions.
4. Removing all `<<<<<<<`, `=======`, and `>>>>>>>` markers.
5. Preserving the intended content from both branches.
6. Running `git add src/app.txt`.
7. Creating a merge-resolution commit.

See [conflict resolution](docs/conflict-resolution.md) for details.

## Version Control Workflow

```bash
# Configure identity
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Create or update a repository
git init
git add .
git commit -m "Describe the change"
git remote add origin <repository-url>
git push -u origin main

# Isolate and publish a feature
git switch -c feature/my-feature
git add <file>
git commit -m "Add a focused feature change"
git push -u origin feature/my-feature

# Update and merge
git pull origin main
git switch main
git merge feature/my-feature
git push origin main

# Tag a release
git tag -a v1.0.0 -m "Initial Git and GitHub workflow project release"
git push origin v1.0.0
```

## Repository Hygiene

The [.gitignore](.gitignore) excludes secrets, environment files, dependencies,
build output, Python caches, editor files, operating-system files, logs, and
temporary files. Sensitive values should be stored outside the repository.

Use short, descriptive commit subjects that state one change, such as:

- `docs: document merge conflict resolution`
- `fix: preserve main branch content during merge`
- `feat: add project documentation`

## GitHub Collaboration

Pull Request [#1](https://github.com/hertheyhermee/git-github-workflow/pull/1)
demonstrates same-repository collaboration:

1. The feature branch was pushed to `origin`.
2. GitHub compared `feature/add-workflow-guide` against `main`.
3. The PR showed five commits and three changed files for review.
4. GitHub confirmed that the branches had no merge conflicts.
5. The PR was merged and closed.
6. `main` was pulled locally so the merge commit matched the remote branch.

The result is merge commit
[`3ecc614`](https://github.com/hertheyhermee/git-github-workflow/commit/3ecc614).
The feature branch was successfully integrated into `main`.

Issue [#2](https://github.com/hertheyhermee/git-github-workflow/issues/2)
tracks repository documentation work and its acceptance criteria.

Release [v1.0.0](https://github.com/hertheyhermee/git-github-workflow/releases/tag/v1.0.0)
publishes the first project release. It was created after the annotated tag
was pushed to GitHub.

## Fork-and-Pull-Request Collaboration

The fork-and-Pull-Request model was also demonstrated with the
[software package repository](https://github.com/fykio/sftw-pkg):

- [My fork](https://github.com/hertheyhermee/sftw-pkg)
- Forked repository: `hertheyhermee/sftw-pkg`
- Contribution: added a README
- Contribution commit:
  [`ad66091`](https://github.com/hertheyhermee/sftw-pkg/commit/ad66091)
- Pull Request:
  [fykio/sftw-pkg#1](https://github.com/fykio/sftw-pkg/pull/1)
- Pull Request status: open
- Source: `hertheyhermee:main`
- Target: `fykio:sftw-pkg/main`

The contribution was performed by forking the upstream repository, adding the
fork as a remote, committing the README change in the fork, pushing `main` to
the fork, and opening a Pull Request from `hertheyhermee:main` to `fykio:main`.

## Branch Protection

Branch protection is documented as a remaining repository setting. In
**Settings > Branches**, add a rule for `main` and require Pull Requests,
appropriate approvals, and passing status checks before merging. This prevents
unauthorized or unreviewed direct merges from bypassing the review workflow.

## Evidence

The [screenshots directory](screenshots/) contains terminal and GitHub evidence
for repository setup, identity configuration, commits, branching, conflict
resolution, Pull Requests, the Issue, and the Release.

Key evidence:

- [Repository creation](screenshots/Screenshot%202026-12-07%20at%2022.04.59.png)
- [Repository initialization](screenshots/Screenshot%202026-12-07%20at%2022.13.48.png)
- [Global Git identity configuration](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)
- [Main branch setup](screenshots/Screenshot%202026-12-07%20at%2022.27.53.png)
- [Remote origin and first push](screenshots/Screenshot%202026-12-07%20at%2022.52.26.png)
- [Staging and `.gitignore`](screenshots/Screenshot%202026-12-07%20at%2022.59.00.png)
- [Committed project overview](screenshots/Screenshot%202026-12-07%20at%2023.00.31.png)
- [Feature branch workflow](screenshots/Screenshot%202026-12-07%20at%2023.03.45.png)
- [Merge conflict](screenshots/Screenshot%202026-12-07%20at%2023.10.45.png)
- [Conflict resolved and committed](screenshots/Screenshot%202026-12-07%20at%2023.14.32.png)
- [Feature branch pushed and PR created](screenshots/Screenshot%202026-12-07%20at%2023.29.59.png)
- [Remote `main` synchronized](screenshots/Screenshot%202026-12-07%20at%2023.34.43.png)
- [Pull Request creation](screenshots/Screenshot%202026-12-07%20at%2023.30.59.png)
- [Merged Pull Request](screenshots/Screenshot%202026-12-07%20at%2023.31.46.png)
- [Annotated tag and merge release flow](screenshots/Screenshot%202026-12-07%20at%2023.53.19.png)
- [GitHub Issue](screenshots/Screenshot%202026-12-07%20at%2023.43.07.png)
- [Release v1.0.0](screenshots/Screenshot%202026-12-07%20at%2023.49.01.png)

### Fork Contribution Evidence

- [Create a fork](screenshots/Screenshot%202026-12-08%20at%2000.09.25.png)
- [Forked repository](screenshots/Screenshot%202026-12-08%20at%2000.10.00.png)
- [Contribution commit in the fork](screenshots/Screenshot%202026-12-08%20at%2000.20.59.png)
- [Pull Request comparison](screenshots/Screenshot%202026-12-08%20at%2000.21.59.png)
- [Open Pull Request](screenshots/Screenshot%202026-12-08%20at%2000.22.30.png)
